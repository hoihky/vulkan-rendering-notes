# 摄像机写入 UBO

> **跟着做的里程碑：** `SceneRenderParams::viewProjection` 和 `cameraPositionWorld` 经 `VulkanSceneUniformWriter` 到达 `SceneUniformGpu`，驱动 `scene.vert`、天空射线，以及 `scene.frag` 里的镜面。

**本章你会学会：**

- 把摄像机矩阵放在渲染快照上。
- 把 `viewProj`、`cameraPos` 和 `invViewProj` 上传到场景 UBO。
- 把摄像机数据从任意装置类型追到 GPU 着色器。
- 避开视图矩阵和摄像机位置之间的常见错位。

## 1. 要解决的问题

第 5–9 章在 CPU 上产出了摄像机矩阵——飞行摄像机、角色装置、ECS 解析、二维正交。GPU 仍然从绑定点 0 读取 **`ubo.viewProj`** 和 **`ubo.cameraPos`**。交接是：

```text
Camera rig / resolver  →  SceneRenderParams  →  VulkanSceneUniformWriter  →  SceneUBO  →  shaders
```

本章收束第五部分：写明每个字段、谁写入、着色器如何消费——把输入和摄像机工作接到第三至四部分的着色器代码。

### 从 CPU 上的摄像机到 GPU 上的 `ubo`（入门）

着色器读不到你的 `FlyCamera` 结构体。每一帧你把矩阵 **拷贝** 进 GPU 内存：

```text
FlyCamera / CameraComponent
  → view, proj matrices multiplied → viewProj
  → SceneRenderParams.viewProjection
  → VulkanSceneUniformWriter::Write
  → VkBuffer (UBO binding 0)
  → scene.vert: gl_Position = ubo.viewProj * model * vec4(position, 1)
```

**关键字段：**

| 字段 | 着色器用途 |
|-------|------------|
| `viewProj` | 把顶点变到裁剪空间 |
| `cameraPos` | `scene.frag` 里的镜面、雾、轮廓光 |
| `invViewProj` | 从深度重建世界位置（天空、调试） |

**常见 bug：**

| 症状 | 可能原因 |
|---------|--------------|
| 网格不在中心 | 视图矩阵反了（眼睛和目标对调） |
| 镜面方向不对 | 使用手写视图矩阵时 `cameraPos` 没更新 |
| 天空和场景对不上 | `invViewProj` 过期，或列主序上传错了 |

**列主序：** GLM 和 GLSL 期望列向量——`viewProj * vec4(pos,1)`，不是 `vec4 * viewProj`。

第五部分到此结束：输入 → 摄像机矩阵 → UBO → 第三部分着色器画出这一帧。

## 1b. 概念深入 — SceneUniformGpu 的摄像机字段

### std140 布局（656 字节）

```cpp
// include/afire/render/scene/VulkanSceneUniformGpu.hpp
struct SceneUniformGpu {
    float viewProj[16]{};
    float lightDir[4]{};
    float cameraPos[4]{};
    float lightColor[4]{};
    float ambientColor[4]{};
    float invViewProj[16]{};
    float viewportSize[4]{};
    // shadow cascades, cluster grid, IBL params follow...
};
static_assert(sizeof(SceneUniformGpu) == 656);
```

场景描述符集 0 的绑定点 0——每帧按交换链图像更新，经主机可见或持久映射的内存。

### 写入器从 SceneRenderParams 拷贝

```cpp
// src/afire/render/scene/VulkanSceneUniformWriter.cpp (excerpt)
std::memcpy(u.viewProj, scene.viewProjection.m, sizeof(u.viewProj));
u.cameraPos[0] = scene.cameraPositionWorld.x;
u.cameraPos[1] = scene.cameraPositionWorld.y;
u.cameraPos[2] = scene.cameraPositionWorld.z;
Matrix4 invVp;
if (scene.viewProjection.TryInvert(invVp)) {
    std::memcpy(u.invViewProj, invVp.m, sizeof(u.invViewProj));
}
```

`cameraPositionWorld` 必须和用来建立 `viewProj` 的眼睛一致——`scene.frag` 里的镜面、雾和轮廓光读的是 `ubo.cameraPos`，不是从逆视图平移重算出来的值。

### 着色器消费对照

| UBO 字段 | 消费者 |
|-----------|----------|
| `viewProj` | `scene.vert` 的裁剪变换 |
| `cameraPos` | `scene.frag` 里镜面用的视线向量 V |
| `invViewProj` | 天空、类 SSR 调试、世界重建 |
| `viewportSize` | 屏幕空间效果、簇索引 |

任何摄像机装置——`FlyCamera`、`CharacterCameraRig`、ECS `CameraComponent`、`Camera2D`——都落到同样两个 CPU 字段：`SceneRenderParams::viewProjection` 和 `cameraPositionWorld`。在 `PresentFrame` 之前这两个字段正确，第五部分的输入工作就完成了。

## 2. 核心概念

### SceneRenderParams 的摄像机字段

```cpp
struct SceneRenderParams {
    Matrix4 viewProjection{};
    Vector3 cameraPositionWorld{};
    // draws, lights, textures...
};
```

| 字段 | 来源示例 |
|-------|-----------------|
| `viewProjection` | 任意摄像机路径的 `proj * view` |
| `cameraPositionWorld` | 飞行的 `position`、装置的 `CameraWorldPosition()`、ECS 变换平移 |

**两者都要**——投影相乘之后，单靠视图矩阵并不能可靠地给着色器编码眼睛位置。

### 设置快照

手动演示：

```cpp
params.viewProjection = proj * view;
params.cameraPositionWorld = camera.position;
context.SetSceneRenderParams(params);
```

自动路径：

```cpp
SubmitStandardLitSceneFromWorldWithCamera(world, context, ...);
// internally TryFillSceneCameraFromWorld + gather
```

渲染器在为该帧槽录制命令时读取快照。

### SceneUniformGpu 布局（摄像机切片）

```cpp
struct SceneUniformGpu {
    float viewProj[16];
    float lightDir[4];
    float cameraPos[4];
    // ...
    float invViewProj[16];
    float viewportSize[4];  // xy = extent, used with invViewProj for sky
};
```

656 字节的 std140 块——第三部分第 4 章。摄像机字段在开头，`invViewProj` 偏移 160。

### VulkanSceneUniformWriter::Write

```cpp
std::memcpy(u.viewProj, scene.viewProjection.m, sizeof(u.viewProj));

Matrix4 invVp;
if (scene.viewProjection.TryInvert(invVp))
    std::memcpy(u.invViewProj, invVp.m, sizeof(u.invViewProj));
else
    std::memcpy(u.invViewProj, Matrix4::Identity.m, sizeof(u.invViewProj));

u.cameraPos[0] = scene.cameraPositionWorld.x;
u.cameraPos[1] = scene.cameraPositionWorld.y;
u.cameraPos[2] = scene.cameraPositionWorld.z;
u.cameraPos[3] = 0.0f;

u.viewportSize[0] = static_cast<float>(swapchainExtent.width);
u.viewportSize[1] = static_cast<float>(swapchainExtent.height);
```

场景提交冻结之后，按在途帧槽运行。

### 着色器消费 — 顶点阶段

```glsl
// scene.vert
vec4 clip = ubo.viewProj * vec4(worldPos, 1.0);
gl_Position = clip;  // or sky Z hack
```

把来自模型 / 蒙皮的 **世界空间** 顶点位置变到裁剪空间。`viewProj` 错了——整个场景错；`model` 推送错了——单个物体错。

### 着色器消费 — 片元阶段

**光照用的视线向量：**

```glsl
vec3 V = normalize(ubo.cameraPos.xyz - vWorldPos);
```

**天空射线重建（等距柱状）：**

```glsl
vec3 cam = ubo.cameraPos.xyz;
vec2 ndc = vec2(sx * 2.0 - 1.0, sy * 2.0 - 1.0);
vec4 farH = ubo.invViewProj * vec4(ndc, 1.0, 1.0);
vec3 farW = farH.xyz / max(farH.w, 1e-5);
vec3 dir = normalize(farW - cam);
```

`invViewProj` **不** 存在 `SceneRenderParams` 里——在上传时计算，既省快照体积，又保证和上传的 `viewProj` 一致。

### 分簇光源用同一台摄像机

CPU 簇构建器（`VulkanClusteredForwardLights`）拿 `viewProj` 和 `cameraPos` 做瓦片分配——局部光照与可见视锥一致（第四部分第 9 章）。

### 阴影通道

方向光阴影矩阵用场景摄像机视锥——UBO 里的 `worldToShadowClip` 来自使用同一快照摄像机的阴影通道（第五部分阴影书）。

### 二维摄像机用同一个 UBO

正交 `viewProj` 以同样方式上传——精灵着色器乘同一个 `ubo.viewProj`。纯二维光照里 `cameraPos` 可能没那么关键，但为了一致仍然填上。

### 端到端清单

```text
□ aspect from framebuffer size this frame
□ PerspectiveVulkan / OrthographicVulkan used
□ viewProj = proj * view (not reversed)
□ cameraPositionWorld matches eye used to build view
□ SetSceneRenderParams before renderer record
□ Uniform writer runs for correct frame index
□ invViewProj invert succeeded (non-singular matrix)
```

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 落在哪里。

### viewProj 在快照上，不只在 UBO 里

**概念：** SceneRenderParams

**决策：** CPU 快照携带矩阵；写入器拷贝

**原因：** 阴影 / 簇的 CPU 通道在 GPU 上传之前读同一张矩阵。

**Afire 中：** `SceneRenderParams.hpp`。

### cameraPos 是单独字段

**概念：** 着色器视线向量

**决策：** 显式的 Vector3，不从视图矩阵抽出

**原因：** 视图是摄像机变换的逆；世界空间的眼睛是 **摄像机世界** 矩阵的平移列，从视图里抽并不平凡。

**Afire 中：** 所有演示填充路径都设置两者。

### 上传时计算 invViewProj

**概念：** 天空射线

**决策：** 写入器里每帧求逆一次

**原因：** 避免只缓存了 viewProj 时逆过期；处理奇异失败。

**Afire 中：** `VulkanSceneUniformWriter.cpp`。

### viewportSize 放在同一个 UBO

**概念：** 天空 NDC 重建

**决策：** 范围和摄像机相关字段打包在一起

**原因：** 逐像素射线需要 `gl_FragCoord` / 可绘制尺寸，再加上 `invViewProj`。

**Afire 中：** `scene.frag` 的天空块。

### 所有场景绘制共用一个 UBO

**概念：** 端到端

**决策：** 每帧一个绑定点 0

**原因：** 所有网格每帧共享一台摄像机——前向渲染器的基线。

**Afire 中：** `VulkanSceneDescriptors`。

## 4. 实现走读

### 本章会碰到的 Afire 文件

- `include/afire/engine/SceneRenderParams.hpp`
- `include/afire/render/scene/VulkanSceneUniformGpu.hpp`
- `src/afire/render/scene/VulkanSceneUniformWriter.cpp`
- `shaders/scene_ubo.glsl`
- `shaders/scene.vert`、`shaders/scene.frag`

### 步骤 1 — 打印快照

每帧打印合成矩阵平移部分 `viewProj.m[12..14]`——那不是眼睛位置！单独打印 `cameraPositionWorld`。

### 步骤 2 — RenderDoc 里的 UBO

捕获一次绘制——绑定点 0 缓冲的十六进制与写入后的 CPU `SceneUniformGpu` 一致。

### 步骤 3 — 弄坏 cameraPos

故意把 `cameraPositionWorld` 设为零——镜面和天空坏掉；网格仍能变换（只用 viewProj）。

### 步骤 4 — 弄坏 invViewProj

上传单位逆——天空游动；网格正常。

### 步骤 5 — 比较手动与 ECS 解析

同一场景两条路——摄像机等价时 UBO 字节应当一致。

### 步骤 6 — 调整窗口大小

调整交换链大小——宽高比、viewProj、viewportSize 在同一帧全部更新。

## 5. 与引擎其余部分的衔接

第 **五** 部分在 GPU 边界结束。第 **六** 部分的蒙皮网格用同一个 `viewProj`。第 **四** 部分的光照用 `cameraPos`。第 **八** 部分的色调映射可能用光照解析的曝光，而不是摄像机。

摄像机错误会出现在 **每一个** 使用 UBO 的着色器里——用天空或法线调试尽早验证上传。

## 6. 陷阱与调试

- **镜面错了，位置却对** — `cameraPos` 错，但 `viewProj` 对。
- **天空错了，网格却对** — `invViewProj` 或 `viewportSize` 过期。
- **晚一帧** — 调整大小之后快照来自上一帧的摄像机。
- **从视图矩阵抽眼睛** — 改用世界变换的平移。
- **两次 SetSceneRenderParams** — 自动提交之后游戏又覆盖了。

## 7. 练习

1. 加调试模式：在片元着色器里把 `length(cam - vWorldPos)` 可视化成热度。
2. 用数学证明视图矩阵的平移列 ≠ 摄像机世界位置。
3. 用一张图把 `CharacterCameraDemo` 从 `ViewMatrix()` 追到 UBO 字节。
4. 测量每帧一次 4×4 `TryInvert` 的代价——可以忽略？
5. 列出所有读取 `ubo.viewProj` 或 `ubo.cameraPos` 的 Afire 着色器（grep）。

## 小结

摄像机矩阵从装置或 ECS 解析流入 `SceneRenderParams::viewProjection` 和 `cameraPositionWorld`，然后 `VulkanSceneUniformWriter` 拷贝 `viewProj`，求逆得到 `invViewProj`，并在场景 UBO 里设置 `cameraPos`。顶点着色器变换世界位置；片元着色器建立视线向量和天空射线。每帧同时设置矩阵和眼睛位置，使用帧缓冲宽高比，并在 RenderDoc 里验证——第五部分的输入和摄像机工作，就是为了喂这条上传路径。

---

继续阅读 [第六部分 — 模型与动画](../part-06-models-animation/index-chi.md)。
