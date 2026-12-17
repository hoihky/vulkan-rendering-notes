# 光源类型

> **跟着做的里程碑：** 你能说清方向光、点光和聚光如何从 ECS 组件流到 UBO 或 SSBO，再进入 `scene.frag`。

**本章你会学会：**

- 在帧 UBO 里建模方向光太阳。
- 把点光和聚光打包成与 GLSL 对齐的 GPU SSBO 布局。
- 用内外余弦计算聚光锥衰减。
- 理解点光的范围衰减。

## 1. 要解决的问题

真实场景混用多种光源：

| 类型 | 行为 | 现实类比 |
|------|----------|-------------------|
| **方向光** | 平行光线，无穷远 | 太阳 / 月亮 |
| **点光** | 从一点向所有方向发射 | 灯泡、火焰 |
| **聚光** | 从一个位置加一条轴发出的锥 | 手电筒、舞台灯 |

每种都需要 **CPU 表示**（ECS → `SceneRenderParams`）和 **GPU 表示**（UBO 或 SSBO 字段）。C++ 结构体布局和 GLSL 对不上，光源就会漂移、闪烁或消失。

Spark 在 UBO 里放 **一盏方向光**，在 SSBO 绑定点 4 里放最多 **256 盏点光 + 128 盏聚光**。本章定义这份契约的两侧。

### 用白话讲三种光源

**方向光（太阳）：**

- 场景里到处的光线都是 **平行** 的。
- 没有位置——只有方向和颜色。
- 便宜：每像素一次计算，存在帧 UBO 里。
- 阴影用沿太阳方向的正交投影（第九部分）。

**点光（灯泡）：**

- 从空间中一点向 **所有方向** 发射。
- 随距离变暗（衰减）。
- 存在 SSBO 数组里——片元着色器里循环。

**聚光（手电筒）：**

- 像点光，但限制在一个 **锥** 方向上。
- 内外锥角控制软边衰减。
- 同样在 SSBO 数组里。

```text
Analogy:
  Directional = sun at infinity — same direction at your feet and rooftops
  Point       = candle in a room — brightness falls off with distance
  Spot        = stage spotlight — cone of light from one position
```

**ECS → GPU 路径：**

```text
DirectionalLightComponent on sun entity
  → SceneSubmit fills ubo.lightDir, lightColor, intensity

PointLightComponent / SpotLightComponent on lamps
  → SceneSubmit appends to params.pointLights / spotLights
  → VulkanSceneUniformWriter copies to SSBO binding 4
  → scene.frag loops punctual lights
```

## 1b. 概念深入 — 从 ECS 组件到 GPU 结构体

### CPU 快照结构体镜像着色器 SSBO 布局

```cpp
// include/spark/engine/SceneRenderParams.hpp
struct ScenePointLight {
    Vector3 positionWorld{};
    float range = 8.0F;
    Vector3 color{1.0F, 1.0F, 1.0F};
    float intensity = 1.0F;
    bool castsShadow = false;
};

struct SceneSpotLight {
    Vector3 positionWorld{};
    float range = 12.0F;
    Vector3 directionWorld{0.0F, 0.0F, -1.0F};
    float innerConeRadians = 0.55F;
    float outerConeRadians = 0.85F;
    Vector3 color{1.0F, 1.0F, 1.0F};
    float intensity = 3.0F;
    bool castsShadow = false;
};
```

字段顺序和填充必须对齐 `VulkanClusteredLightGpu` / GLSL std430 结构体——只改一边的成员顺序，光源就会漂移或消失。

### GameObject 上的 ECS 组件

| 组件 | GPU 去向 | 关键字段 |
|-----------|-----------------|------------|
| `DirectionalLightComponent` | UBO 的 `lightDir`、`lightColor` | 方向、颜色、强度 |
| `PointLightComponent` | `params.pointLights[]` | 颜色、强度、范围 |
| `SpotLightComponent` | `params.spotLights[]` | 锥角、来自变换的轴 |

聚光轴来自所属物体的世界矩阵：局部 `-Z` 轴变到世界空间——旋转灯实体就是在瞄准锥体。

### 容量常量

`SceneRenderParams::MaxPointLights`（256）和 `MaxSpotLights`（128）限制 SSBO 大小。满了之后提交就静默停止添加——拥挤场景里多出来的灯需要美术剔除或优先级（以后的工作）。

### GPU 上的衰减

点光在片元着色器里用基于范围的衰减——结构体上的 `range` 定义截止半径。聚光再加上余弦锥测试，用的是 **完整** 锥角的弧度；内外角在热点和边缘之间定义软半影。

## 2. 核心概念

### 方向光（UBO 路径）

没有位置——只有方向和辐射亮度。实体上的 ECS `DirectionalLightComponent`：

```cpp
// Transform +Z in world = direction TOWARD the light source
Vector3 towardLight = worldMatrix.TransformVector(Vector3{0, 0, 1});
params.lightDirectionWorld = towardLight.Normalized();
params.lightColor = directional->GetColor();
params.lightIntensity = directional->GetIntensity();
```

`scene_ubo.glsl` 里的 GLSL 镜像：

```glsl
vec4 lightDir;   // xyz = toward light, w unused
vec4 lightColor; // rgb = color, w = intensity
```

片元着色器：

```glsl
vec3 Ld = normalize(ubo.lightDir.xyz);
vec3 sunRad = ubo.lightColor.rgb * ubo.lightColor.w;
```

**第一盏启用的方向光胜出**——`ApplyEcsDirectionalLight` 匹配到一盏就停。

### 点光（SSBO 路径）

CPU 结构体：

```cpp
struct ScenePointLight {
    Vector3 positionWorld;
    float range;
    Vector3 color;
    float intensity;
    bool castsShadow;
};
```

`ClusterLightsGpu` 里打包的 GPU 数组：

```glsl
vec4 pointPositionRange[256];   // xyz = position, w = range
vec4 pointColorIntensity[256];  // rgb = color, w = intensity
```

着色器循环：

```glsl
vec3 toL = clusterLights.pointPositionRange[i].xyz - vWorldPos;
float dist = length(toL);
vec3 Lp = toL / max(dist, 1e-4);
float att = sparkPointAttenuation(dist, range);
vec3 rad = color * intensity * att;
Lo += evalBRDF(N, V, Lp, base, met, rough, rad, 0.0);
```

### 点光衰减函数

```glsl
float sparkPointAttenuation(float dist, float range) {
    float att = max(1.0 - dist / max(range, 1e-3), 0.0);
    return att * att;  // squared linear falloff
}
```

在 `dist = range` 处平滑到零。不是物理上的平方反比——对游戏范围更便于美术控制。

### 聚光（SSBO 路径）

CPU 结构体：

```cpp
struct SceneSpotLight {
    Vector3 positionWorld;
    float range;
    Vector3 directionWorld;  // emission axis (world)
    float innerConeRadians;    // full cone angles
    float outerConeRadians;
    Vector3 color;
    float intensity;
    bool castsShadow;
};
```

GPU 把方向和 **cos(外角的一半)** 打包在一起：

```glsl
vec4 spotPositionRange[128];
vec4 spotDirectionCosOuter[128];  // xyz = emission dir, w = cos(outer/2)
vec4 spotColorIntensity[128];
vec4 spotCosInner[128];           // x = cos(inner/2)
```

角度衰减：

```glsl
float sparkSpotAngularAttenuation(vec3 toLightDir, vec3 spotEmissionDir,
                                  float cosOuter, float cosInner) {
    float cosTheta = dot(normalize(toLightDir), normalize(-spotEmissionDir));
    return smoothstep(cosOuter, cosInner, cosTheta);
}
```

注意：`toLightDir` 是片元 → 光源；发射方向 **离开** 灯具——所以用 `-spotEmissionDir`。

### 上限

| 类型 | 最大数量 | 溢出行为 |
|------|-----------|-------------------|
| 方向光 | 实际 1 盏 | 第二盏被忽略 |
| 点光 | 256 | 提交应当钳制 |
| 聚光 | 128 | 提交应当钳制 |

`SceneRenderParams::MaxPointLights` / `MaxSpotLights` 与着色器常量一致——`VulkanClusteredLightGpu.hpp` 里有 `static_assert`。

### 每盏灯的阴影标志

CPU 上的 `castsShadow` 驱动阴影贴图分配（第五部分）。片元侧用网格上的 `push.shadowFlags` 决定是否接收，并用局部光源阴影 SSBO 记录每盏灯的阴影槽。

### ECS 组件

| 组件 | 映射到 |
|-----------|---------|
| `DirectionalLightComponent` | UBO 太阳字段 |
| `PointLightComponent` + 变换 | `ScenePointLight` |
| `SpotLightComponent` + 变换 | `SceneSpotLight`（局部 -Z = 照射方向） |

提交遍历活动物体，追加到 `params.pointLights` / `params.spotLights` 数组。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 落在哪里。

### 方向光在 UBO，局部光源在 SSBO

**概念：** 方向光与点光的存储

**决策：** 太阳是帧全局的；局部光源在 std430 SSBO 里

**原因：** UBO 大小有限；256 盏以上的灯需要 SSBO 打包。

**Spark 中：** 场景布局里的绑定点 0 对 4。

### 平方线性衰减

**概念：** 点光衰减

**决策：** `(1 - d/r)²`，不是 `1/r²`

**原因：** 范围截止可控，没有无穷长的尾巴。

**Spark 中：** `clustered_lights.glsl` 的 `sparkPointAttenuation`。

### CPU 上存完整锥角

**概念：** 聚光锥

**决策：** CPU 存弧度；为 GPU 转成 cos(一半)

**原因：** 美术用锥的度数思考；GPU 比较余弦更高效。

**Spark 中：** `VulkanClusteredForwardLights::BuildAndUpload` 的打包。

### 只要第一盏方向光

**概念：** ECS 方向光

**决策：** `ApplyEcsDirectionalLight` 里只有一颗太阳

**原因：** 一套阴影级联；前向基线里多太阳很少见。

**Spark 中：** `SceneSubmitLighting.cpp`。

### 强度放在 vec4.w

**概念：** 点光 / 聚光颜色打包

**决策：** RGB 颜色 × 标量强度

**原因：** 与方向光 UBO 的模式一致；HDR 局部光源。

**Spark 中：** `pointColorIntensity[i].w`。

## 4. 实现走读

### 本章会碰到的 Spark 文件

- `include/spark/engine/SceneRenderParams.hpp`
- `src/spark/scene/SceneSubmit.cpp`（点光 / 聚光收集）
- `src/spark/scene/SceneSubmitLighting.cpp`
- `include/spark/render/scene/VulkanClusteredLightGpu.hpp`
- `shaders/clustered_lights.glsl`

### 步骤 1 — 只有太阳的场景

一个方向光实体。确认 `lightDir` 随实体旋转（+Z 朝向太阳）。

### 步骤 2 — 加上点光

把点光放在网格附近。强度 5，范围 8。在范围边界衰减到零。

### 步骤 3 — 加上聚光

把聚光对准网格。加大 `outerConeRadians`——地板上能看见锥。收窄内角得到热点。

### 步骤 4 — RenderDoc 里的 SSBO

检查绑定点 4 的缓冲——`numPointLights`、第一条 `pointPositionRange` 与 CPU 一致。

### 步骤 5 — 超出上限测试

生成 300 盏点光——确认钳在 256，不崩溃。

### 步骤 6 — 关掉局部光源

在 CPU 上设 `ubo.clusterDepth.w = 0`——`accumulatePunctualPbr` 提前返回（第 9 章）。

## 5. 与引擎其余部分的衔接

第 **8** 章把 ECS 收集进 `SceneRenderParams`。第 **9** 章上传 SSBO 并建立簇网格。第 **6** 章的 `evalBRDF` 评估每一份局部光源贡献。第 **五** 部分按 `castsShadow` 加阴影贴图。

光源 **类型** 定义数据布局；**收集** 定义每帧谁来填它。

## 6. 陷阱与调试

- **聚光指错方向** — 角度衰减里发射方向与 `toLightDir` 的符号。
- **锥用了度数还是弧度** — Spark 在 CPU 上用弧度。
- **内角大于外角** — 衰减未定义；提交时校验。
- **灯在网格原点** — dist ≈ 0，归一化稳定，但衰减拉满。
- **SSBO std430 填充错了** — 聚光数组错位；用镜像的 C++ 结构体。

## 7. 练习

1. 用 `innerConeRadians` / `outerConeRadians` 画聚光锥的调试辅助体。
2. 直观比较平方反比与 Spark 的平方线性衰减。
3. 记下 `ClusterLightsGpu` 里 `spotCosInner[0]` 的字节偏移。
4. 再加一盏方向光——确认只有第一盏影响场景（Spark 现状）。
5. 写一个 `SceneAreaLight` 桩——它该住在 UBO 还是 SSBO？

## 小结

Spark 的方向光太阳住在帧 UBO（`lightDir`、`lightColor`）。点光和聚光打包进 SSBO 绑定点 4，带位置、范围、颜色、强度，以及聚光锥余弦。点光用平方线性范围衰减，聚光在余弦上做 `smoothstep`。ECS 组件填入 `SceneRenderParams` 数组，再由分簇前向上传路径消费。

---

下一章：[收集光源](08-gather-lights-chi.md)。
