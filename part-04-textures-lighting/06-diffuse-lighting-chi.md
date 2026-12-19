# 漫反射光照

> **跟着做的里程碑：** 你能把方向光（太阳）项从 `ubo.lightDir` 经 `evalBRDF` 追到 HDR 的 `Lo`，包括包裹漫反射和阴影调制。

**本章你会学会：**

- 用正确的法线和光线方向计算 Lambert 漫反射。
- 在 `evalBRDF` 里合并漫反射和 GGX 镜面。
- 在前向路径里施加太阳阴影和半球补光。
- 在 `scene.frag` 里区分 PBR、卡通和仅环境光的贡献。

## 1. 要解决的问题

带纹理的反照率告诉你 **表面颜色**；光照告诉你 **有多少** 光到达摄像机。最简单的模型是 **Lambert 漫反射**：亮度正比于 `max(dot(N, L), 0)`。

Afire 的受光路径走得更远——Cook-Torrance 镜面、金属能量拆分、户外太阳的包裹漫反射、级联阴影衰减、半球环境光，然后是局部光源（第 9 章）。本章聚焦 **方向光太阳**，以及局部光源会复用的 `evalBRDF` 核心。

### 给完全初学者的光照

没有光照时，每个像素都是 **平的反照率颜色**——像办公室日光灯下没有方向的贴纸。真实表面在光线正对的地方更亮，背对的沟槽里更暗。

最简单的光照模型在每个像素用三个向量：

| 符号 | 名称 | 指向 |
|--------|------|---------------|
| **N** | 表面法线 | 从表面“向上” |
| **L** | 光线方向 | 太阳或灯 |
| **V** | 视线方向 | 摄像机 |

**Lambert 漫反射**（哑光表面）：

```text
brightness = max(dot(N, L), 0) × lightColor × albedo
```

- `dot(N, L) = 1`：表面正对光（最亮）。
- `dot(N, L) = 0`：表面与光线垂直（终结线）。
- 点积为负 → 表面背对光 → 钳到 0（不透明表面没有背光）。

**镜面**（闪亮高光）再加上一项，基于朝向摄像机的 **反射**——Afire 在 `evalBRDF` 里用 GGX 微表面模型。

```text
Fragment shader pipeline (simplified):
  sample albedo texture
  build N from normal map
  Lo = evalBRDF(N, V, L, albedo, metallic, roughness)
  Lo *= shadow visibility (Part IX)
  outColor = Lo  (HDR linear)
```

调试光照先从 **没有纹理** 开始——纯灰反照率，一盏方向光。漫反射对了，再加纹理，然后阴影，然后 PBR 贴图。

## 1b. 概念深入 — evalBRDF 与太阳 UBO 字段

### 方向光太阳住在 SceneUniformGpu 里

帧 UBO 为每次受光绘制打包太阳方向和颜色：

```cpp
// include/afire/render/scene/VulkanSceneUniformGpu.hpp
struct SceneUniformGpu {
    float viewProj[16]{};
    float lightDir[4]{};      // xyz = normalized direction toward sun
    float cameraPos[4]{};
    float lightColor[4]{};    // linear RGB
    float ambientColor[4]{};
    // ...
};
```

`VulkanSceneUniformWriter::Write` 从 `SceneRenderParams` 拷贝 `scene.lightDirectionWorld` 和 `scene.lightColor * scene.lightIntensity`。局部光源 **不在** 这个结构体里——它们用 SSBO 绑定点 4。

### evalBRDF 合并漫反射和镜面

`scene.frag` 对太阳调用 `evalBRDF(N, V, L, albedo, metallic, roughness, ...)`，并在局部光源循环里复用同一函数。GGX 镜面项与 Lambert 漫反射分支共享菲涅尔和几何遮挡——金属表面把漫反射清零，并用反照率给镜面染色。

### 户外太阳的包裹漫反射

户外配置档在方向光漫反射上打开包裹项——稍微背对太阳的表面仍能收到补光，减轻地形上生硬的终结线。这由 `ResolvedSceneLighting` 按配置档驱动，不是逐材质开关。

### 局部光源之前的阴影调制

方向光贡献先乘上级联阴影可见度（第九部分），**然后** 点光 / 聚光循环才累积。关掉绘制项上的阴影标志，就能只调试漫反射——着色看起来是平灰，先修 `lightDir` 和法线；阴影纯黑，就查 UBO 里的级联矩阵。

## 2. 核心概念

### 着色用的向量

在每个片元上构造：

| 向量 | 公式 | 含义 |
|--------|---------|---------|
| `N` | `normalize(vNormal)`，或 TBN × 法线贴图 | 着色法线（世界空间） |
| `V` | `normalize(cameraPos - vWorldPos)` | 视线方向 |
| `L` | 方向光用 `normalize(-lightDir)` | 朝向光源 |
| `H` | `normalize(V + L)` | 镜面用的半程向量 |

Afire 的 UBO 把太阳的 `lightDir` 存成 **朝向光源**——着色器用 `Ld = normalize(ubo.lightDir.xyz)`，`evalBRDF(N, V, L, ...)` 里的 `L` 也一致地朝向光源。

### Lambert 漫反射项

```glsl
float NdotL = max(dot(N, L), 0.0);
vec3 diffuse = kD * baseColor / PI;
// contribution: diffuse * NdotL * radiance
```

`kD = (1 - F) * (1 - metallic)`——金属没有漫反射反照率。

### 太阳的包裹漫反射

户外场景把终结线弄软：

```glsl
const float sunDiffuseWrap = 0.22;
float NdotL = max((rawNL + wrapNL) / (1.0 + wrapNL), 0.0);  // when wrapNL > 0
```

包裹把光重新分配到掠射角——假的次表面 / 补光，不必另开通道。**局部光源用 wrapNL = 0**（衰减更硬）。

### GGX 镜面（摘要）

`evalBRDF` 合并：

- `D_GGX` — 法线分布（粗糙度 → 高光大小）
- `G_Smith` — 几何遮挡
- `F_Schlick` — 菲涅尔（随视角变化的镜面颜色）

```glsl
vec3 specular = (D * G * F) / max(4.0 * NdotV * specNL, 1e-6);
return (diffuse * NdotL + specular * specNL) * radiance;
```

粗糙度钳到最低 0.04，避免奇点。完整的微表面理论在第四部分之外展开——这里你实现并调用 `evalBRDF`。

### 来自 UBO 的太阳辐射亮度

```glsl
vec3 sunRad = ubo.lightColor.rgb * ubo.lightColor.w;
vec3 sunBrdf = evalBRDF(N, V, Ld, base, met, rough, sunRad, sunDiffuseWrap);
Lo += sunBrdf * sunShadow;
```

`lightColor.w` 是 **强度** 标量——明亮的太阳可以超过 1。

### 阴影调制

加上太阳 BRDF 之前，Afire 从级联阴影贴图算出 `sunShadow`（第五部分预告）：

```glsl
if (push.skyMode == 0 && ubo.shadowParams.w > 0.5 && (push.shadowFlags & 2) != 0) {
    sunShadow = blendSunShadowCascades(distCam, vWorldPos, N, Ld, sunGracing);
    // distance fade mixes shadow to 1.0 far from camera
}
```

`shadowFlags & 2` = 接收阴影。天空绘制跳过太阳光照。

### 阴影里的天光补光

太阳被挡住时，半球环境光给被阴影的漫反射染色：

```glsl
float skyFill = (1.0 - sunShadow) * (0.11 + 0.14 * sunGracing);
vec3 skyHue = mix(ambGround, ambSkyBase, 0.72);
Lo += base * (1.0 - met) * (1.0 / PI) * ndUp * skyHue * skyFill * max(length(sunRad), 1e-4);
```

户外阴影不会变成纯黑，同时仍有物理动机。

### 半球环境光基底

```glsl
float hemi = clamp(N.y * 0.5 + 0.5, 0.0, 1.0);
vec3 ambTint = mix(ambGround, ambSkyBase, hemi);
vec3 ambient = ambTint * base * mix(1.0, 0.35, met);
ambient += ubo.ambientProbe.rgb * ubo.ambientProbe.w * base * mix(0.35, 0.12, met);
```

`ambientColor`、`ambientSky`、`ambientProbe` 来自 UBO——由光照配置档填入（第 10 章）。

### 卡通着色分支

当 `push.shadingModel == 1`，太阳用 **阶梯漫反射色带**，而不是 `evalBRDF`：

```glsl
float steppedNL = floor(ndl * b + 1e-4) / denom;
vec3 sunDiffuse = base * (1.0 - met * 0.92) * steppedNL * sunRad * sunShadow;
```

另有镜面色带和轮廓光——同一个 `sunShadow`，不同的 BRDF 观感。

### 光照之前的材质解析

反照率 `base` 合并染色、纹理（已解码 sRGB），并从贴图按金属度缩放粗糙度——全部在 `Lo` 累积之前。`main()` 里的顺序：

1. 解析 `base`、`met`、`rough`、`N`（法线贴图）
2. 太阳方向光 + 阴影
3. 局部光源循环（`accumulatePunctualPbr`）
4. 环境光 + IBL 镜面
5. 加上自发光
6. `outColor = vec4(ambient + Lo + emissive, alpha)`

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 落在哪里。

### 太阳和局部光源共享 evalBRDF

**概念：** GGX 镜面

**决策：** 一个函数；辐射亮度和包裹按光源变化

**原因：** 能量一致；局部光源传入已衰减的辐射亮度。

**Afire 中：** `scene.frag` 的 `evalBRDF`，由太阳和 `accumulatePunctualPbr` 调用。

### 只有方向光做包裹

**概念：** 包裹漫反射

**决策：** `sunDiffuseWrap = 0.22`；局部光源 `wrapNL = 0`

**原因：** 太阳给户外场景补光；局部光源保持锐利。

**Afire 中：** 太阳调用对局部光源循环里的 `evalBRDF(..., 0.0)`。

### 太阳在 UBO 里，不在 SSBO 里

**概念：** 太阳辐射亮度

**决策：** `lightDir`、`lightColor` 放在帧 UBO

**原因：** 每帧一颗太阳；不需要索引循环。

**Afire 中：** `scene_ubo.glsl`、`VulkanSceneUniformWriter`。

### 阴影是单独的乘数

**概念：** 阴影调制

**决策：** 用 `sunShadow` 乘 BRDF 结果，而不是把辐射亮度清零

**原因：** 允许 PCF 的部分半影；天光补光用 `(1 - sunShadow)`。

**Afire 中：** `scene.frag` 第 492–558 行。

### HDR 线性输出

**概念：** 材质解析顺序

**决策：** 色调映射之前 `outColor` 可以超过 1.0

**原因：** 明亮的太阳加上镜面高光需要余量。

**Afire 中：** HDR 渲染目标。

## 4. 实现走读

### 本章会碰到的 Afire 文件

- `shaders/scene.frag`（`evalBRDF`、太阳块、环境光）
- `shaders/scene_ubo.glsl`
- `src/afire/render/scene/VulkanSceneUniformWriter.cpp`

### 步骤 1 — 只有漫反射

把 `evalBRDF` 的返回改成 `diffuse * NdotL * radiance`（镜面为零）。确认终结线随光线方向旋转。

### 步骤 2 — 翻转光线方向

在 CPU 上对 `ubo.lightDir` 取负——如果着色反了，你的 `L` 约定就是错的。

### 步骤 3 — 法线调试

用法线贴图的 `N` 对比顶点法线——比较镜面高光形状。

### 步骤 4 — 阴影开 / 关

切换 `push.shadowFlags` 的接收位——关掉时 `sunShadow` 应为 1.0。

### 步骤 5 — 卡通模式

给一次绘制设 `shadingModel = 1`——球上应看见分带的漫反射。

### 步骤 6 — 扫强度

把 `lightIntensity` 从 1 提到 10 再提到 100——HDR 缓冲只在极端值之后才裁切；显示交给色调映射。

## 5. 与引擎其余部分的衔接

第 **7** 章用同一个 `evalBRDF` 加上点光和聚光。第 **8** 章从 ECS 填 UBO。第 **9** 章循环局部光源 SSBO。第 **五** 部分加深阴影采样。第 **八** 部分对 `Lo` 做色调映射。

漫反射是要验证的 **第一项** 光照——`N·L` 错了，别的都帮不上。

## 6. 陷阱与调试

- **平涂着色** — 插值之后忘了 `normalize(N)`。
- **内外反的光照** — `L` 背离光源；检查 UBO 的符号约定。
- **到处都黑** — `lightIntensity` 为零，或纹理缺失后反照率为零。
- **镜面萤火虫** — 分母没钳制；Afire 用 `1e-6` 下限。
- **金属仍有漫反射** — 金属度 → 1 时 `kD` 应趋向 0。

## 7. 练习

1. 只对方向光，把 `NdotL` 可视化成灰度。
2. 画出 `wrapNL = 0, 0.22, 0.5` 时包裹漫反射与硬漫反射的对比。
3. 在 `evalBRDF` 里关掉镜面——测 FPS 变化（往往很小）。
4. 解释为什么金属在 `evalBRDF` 里用 `F0 = baseColor`。
5. 让太阳方向对齐编辑器里画的调试箭头（ECS 的 +Z 朝向光源）。

## 小结

Afire 用 `evalBRDF` 给方向光太阳着色——Lambert 漫反射加上 GGX 镜面、金属能量守恒、可选的户外柔化包裹，以及阴影调制。半球环境光和探针填补阴影区域。卡通模式用阶梯色带替换 BRDF。先解析线性反照率和法线，再在 HDR 里累积 `Lo`，最后才色调映射。

---

下一章：[光源类型](07-light-types-chi.md)。
