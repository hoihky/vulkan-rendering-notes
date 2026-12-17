# 顶点着色器基础

> **跟着做的里程碑：** 你能读 `scene.vert`，并解释每一个输入、uniform 来源，以及传到片元阶段的插值变量。

**你将学会：**

- 声明与 C++ 里 `VkVertexInputAttributeDescription` 匹配的顶点输入。
- 把位置从模型空间变换到世界空间，再到裁剪空间。
- 传递法线和切线，供光照和法线贴图使用。
- 用 SSBO 实现可选的 GPU 蒙皮。

## 1. 要解决的问题

第 2 部分创建了图形管线并画出了几何。**顶点着色器**是第一个可编程阶段——它每个顶点跑一次，决定这个顶点落在屏幕何处，以及**片元着色器**经插值收到什么数据。

GLSL 里的顶点 location 和 C++ 顶点布局不一致时，校验可能通过，网格却炸开或塌掉。矩阵乘法顺序错了，物体会转错或滑走。用法线乘模型矩阵而不是它的逆转置，光照会看起来平或者反了。

Spark 的 `scene.vert` 是生产级例子：六个顶点属性、每帧 UBO、每次绘制的推送常量、可选蒙皮，以及九路插值输出。本章逐行走过，让你跟着做的引擎能对齐 Spark 的契约。

### 顶点着色器实际做什么（一段话）

对正在绘制的**每个三角形**的**每个顶点**，GPU 把 `scene.vert` 跑一次。这个程序：

1. 从绑定的顶点缓冲读取顶点属性（位置、法线、UV……）。
2. 应用可选蒙皮（动画角色）。
3. 把位置乘以 **model** 矩阵（物体 → 世界）和 **viewProj**（世界 → 裁剪）。
4. 写出 `gl_Position`——光栅器需要的裁剪空间位置。
5. 经**插值输出**把法线、UV 和其他数据传给片元着色器。

片元着色器**不知道**单个顶点——它只看到三角形内部插值出来的值。

### 矩阵乘法顺序（头号入门 bug）

Spark 用与 GLSL 一致的列主序矩阵：

```glsl
vec4 worldPos = push.model * vec4(inPosition, 1.0);
gl_Position = ubo.viewProj * worldPos;
```

按数学从右往左读：先应用 model，再应用 viewProj。没有在 RenderDoc 里核对过，就**不要**因为“DirectX 不一样”而单边转置。

顺序错了的症状：

| 错误 | 你看到什么 |
|---------|--------------|
| `viewProj * model` 和 model 换到了错误的一侧 | 物体绕错轴转 |
| C++ 行主序矩阵没有转置 | 网格被剪切 / 塌掉 |
| 忘了透视的 w | 一切被裁掉或消失 |

### 插值变量是什么

**插值变量**（顶点着色器的输出、片元着色器的输入）在三角形上被**插值**：

```glsl
// vertex shader
out vec2 vTexCoord;
vTexCoord = inTexCoord;

// fragment shader
in vec2 vTexCoord;  // smooth blend between three corner UVs
```

顶点上的 `vTexCoord` 错了，纹理会在表面上漂。先修顶点布局和 location，再去调试片元着色器里的 `texture()`。

## 1b. 概念深入——scene.vert 的输入、蒙皮与裁剪输出

### 顶点属性契约（location 0–7）

Spark 的正式顶点着色器绑定一条交错流，与 `VulkanSceneVertexLayout` 一致：

```glsl
// shaders/scene.vert (lines 4–11)
layout(location = 0) in vec3 inPosition;
layout(location = 1) in vec3 inNormal;
layout(location = 2) in vec2 inTexCoord;
layout(location = 3) in vec4 inTangent;
layout(location = 4) in vec4 inJointsPacked;
layout(location = 5) in vec4 inWeights;
layout(location = 6) in vec2 inTexCoord1;
layout(location = 7) in vec4 inColor;
```

刚体绘制忽略 location 4–5；蒙皮绘制用 `floatBitsToUint` 解码关节索引，因为 MoltenVK 历史上对整数顶点抓取处理不好。每个 location 必须与 `VulkanScenePipeline.cpp` 里步长 **80 字节**的 `VkVertexInputAttributeDescription` 一致。

### 变换链里的帧 UBO 与每次绘制的推送常量

共享布局来自包含文件；顶点阶段两者都读：

```glsl
#include "scene_ubo.glsl"   // set 0 binding 0 — viewProj, cameraPos, invViewProj
#include "scene_push.glsl"  // push_constant — model, material, skyMode, useSkinning
```

非蒙皮路径故意保持最小：

```glsl
// shaders/scene.vert (lines 79–87, rigid branch)
vec4 wp = push.model * vec4(inPosition, 1.0);
worldPos = wp.xyz;
mat3 R = mat3(push.model);
mat3 nMat = (abs(detR) > 1e-8) ? transpose(inverse(R)) : mat3(1.0);
vNormal = normalize(nMat * inNormal);
gl_Position = ubo.viewProj * vec4(worldPos, 1.0);
```

`ubo.viewProj` 由 `VulkanSceneUniformWriter` 每帧写一次；`push.model` 经 `vkCmdPushConstants` 每次绘制都变。

### 蒙皮 SSBO 与加权调色板查找

`push.useSkinning != 0` 时，着色器从绑定 2 混合最多四根骨骼矩阵：

```glsl
// shaders/scene.vert (lines 17–19, 44–58)
layout(std430, set = 0, binding = 2) readonly buffer SkinSSBO {
    mat4 bones[];
} skin;

if (push.useSkinning != 0) {
    for (int k = 0; k < 4; k++) {
        float w = inWeights[k];
        uint ji = inJoints[k];
        if (int(ji) >= push.jointCount) continue;
        mat4 BM = skin.bones[ji];
        sp += w * BM * vec4(inPosition, 1.0);
    }
    vec4 wp = push.model * vec4(sp.xyz, 1.0);
}
```

CPU 在 `VulkanSceneOpaquePass.cpp` 里、蒙皮绘制之前立刻把调色板 memcpy 进映射的 SSBO 内存。

### 十一路插值输出与天空裁剪技巧

顶点输出喂给 `scene.frag`——世界位置、扰动后的法线/切线、材质标量，以及 `flat int vTextureLayer`：

```glsl
// shaders/scene.vert (lines 95–111)
vWorldPos = worldPos;
vAlbedo = push.albedoTint.rgb;
vTextureLayer = push.textureLayer;
vec4 clip = ubo.viewProj * vec4(worldPos, 1.0);
if (push.skyMode != 0) {
    float zw = max(clip.w, 1e-5);
    gl_Position = vec4(clip.x, clip.y, zw * (1.0 - 1e-4), zw);
} else {
    gl_Position = clip;
}
```

天空几何把裁剪 Z 推向远平面，这样其他通道打开深度测试时，穹顶像素仍能活下来。片元着色器再用 `ubo.invViewProj` 重建视线——单靠插值的 `vWorldPos` 会在相机旋转时漂（第 3 章）。

## 2. 核心概念

### 坐标空间与变换链

受光网格的顶点经过这些空间：

```text
Local (mesh)  →  World  →  View  →  Clip  →  NDC  →  Screen
     model         (combined in viewProj)      ÷w    viewport
```

| 空间 | 含义 | Spark 来源 |
|-------|---------|--------------|
| 局部 | 网格文件里的位置 | `inPosition` |
| 世界 | 场景中的放置 | `push.model * vec4(inPosition, 1)` |
| 裁剪 | 齐次裁剪坐标 | `ubo.viewProj * vec4(worldPos, 1)` |
| NDC | 透视除法之后 | GPU 硬件 |
| 屏幕 | 像素坐标 | 视口 + 剪裁 |

Spark 在 CPU 上把视图 × 投影预乘进 `ubo.viewProj`。顶点着色器**不**分别乘视图和投影——uniform 更少，每个顶点少一次矩阵乘法。

### 顶点输入与 `layout(location = N)`

Vulkan 把顶点缓冲绑到 GLSL 声明的 **location** 上：

```glsl
layout(location = 0) in vec3 inPosition;
layout(location = 1) in vec3 inNormal;
layout(location = 2) in vec2 inTexCoord;
layout(location = 3) in vec4 inTangent;
layout(location = 4) in vec4 inJointsPacked;
layout(location = 5) in vec4 inWeights;
```

每个 `location` 必须匹配 `VulkanScenePipeline.cpp` 里的 `VkVertexInputAttributeDescription::location`。Spark 用一个绑定（绑定 0），步长 **80 字节**（20 个浮点）：

| Location | 语义 | C++ 偏移（浮点数） | 格式 |
|----------|----------|---------------------|--------|
| 0 | 位置 | 0 | `R32G32B32_SFLOAT` |
| 1 | 法线 | 3 | `R32G32B32_SFLOAT` |
| 2 | UV | 6 | `R32G32_SFLOAT` |
| 3 | 切线 | 8 | `R32G32B32A32_SFLOAT`（w = 手性） |
| 4 | 关节索引 | 12 | `R32G32B32A32_SFLOAT`（打包的位） |
| 5 | 权重 | 16 | `R32G32B32A32_SFLOAT` |

C++ 里的 `VulkanSceneVertexLayout` 定义同样的偏移——着色器和管线是同一个结构的两种看法。

### 输出（插值变量）与插值

顶点输出变成片元输入：

```glsl
layout(location = 0) out vec3 vWorldPos;
layout(location = 1) out vec3 vNormal;
// ... through location 8: vTangent
```

| 输出 | `flat`？ | 片元用途 |
|--------|---------|--------------|
| `vWorldPos` | 否 | 光照、阴影、IBL |
| `vNormal` | 否 | 漫反射、高光 |
| `vAlbedo` | 否 | 基础颜色色调 |
| `vTexCoord` | 否 | 纹理查找 |
| `vTextureLayer` | **是** | 数组层下标（不插值） |
| `vMetallic`、`vRoughness` | 否 | PBR 参数 |
| `vEmissive` | 否 | 自发光颜色 |
| `vTangent` | 否 | 法线贴图的 TBN |

`flat` 防止整数在三角形上被插值——纹理层在一次绘制内必须保持常数。

### 每帧 UBO 与每次绘制的推送常量

| 数据 | 更新频率 | 绑定 | 例子 |
|------|------------------|---------|----------|
| 场景 UBO | 每帧一次 | 集合 0，绑定 0 | `viewProj`、相机、灯光 |
| 推送块 | 每次绘制 | 推送常量 | `model`、材质、`skyMode` |
| 蒙皮 SSBO | 每次蒙皮绘制 | 集合 0，绑定 2 | 骨骼调色板 |

顶点着色器用 `ubo.viewProj` 做裁剪变换，用 `push.model` 做物体放置。把帧数据和绘制数据分开，可以减少绘制循环里的描述符更新。

### 法线与切线的传递

法线是方向，不是位置——它们用模型左上 3×3 的**逆转置**来变换：

```glsl
mat3 R = mat3(push.model);
mat3 nMat = transpose(inverse(R));
vec3 nW = nMat * inNormal;
vNormal = normalize(nW);
```

均匀缩放与法线变换可交换；非均匀缩放（被拉长的网格）需要逆转置，否则光照会坏。Spark 用行列式检查接近奇异的矩阵，并回退到 `(0, 1, 0)`。

切线用模型矩阵的线性部分变换（蒙皮网格则用混合后的蒙皮矩阵），以便在 `scene.frag` 里建 TBN 基。

### GPU 蒙皮

`push.useSkinning != 0` 时，最多四个骨骼影响混合：

```glsl
for (int k = 0; k < 4; k++) {
    float w = inWeights[k];
    uint ji = inJoints[k];
    mat4 BM = skin.bones[ji];
    sp += w * BM * vec4(inPosition, 1.0);
    acc += w * mat3(BM);
}
```

关节索引存成**浮点位模式**（`floatBitsToUint`），因为某些 MoltenVK 路径对整数顶点属性有问题——这是着色器头里写明的可移植性决定。

CPU 在每次绘制时把关节调色板上传到 SSBO（`VulkanSceneOpaquePass.cpp` 把数据 memcpy 进映射的 SSBO 内存），然后再 `vkCmdPushConstants` 和 `vkCmdDrawIndexed`。

### 天空模式的裁剪空间技巧

天空几何必须画在一切后面。Spark 的天空管线关掉深度测试，顶点着色器还会推动裁剪 Z：

```glsl
if (push.skyMode != 0) {
    float zw = max(clip.w, 1e-5);
    gl_Position = vec4(clip.x, clip.y, zw * (1.0 - 1e-4), zw);
}
```

这把 NDC 深度稍微推到 1.0（远平面）之下，这样其他通道打开深度时天空像素仍能赢。片元着色器随后用 `invViewProj` 重建视线，而不是相信插值的 `vWorldPos` 来做等距柱状天空——避免漂动伪影。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 用在哪里。

### 交错的 20 浮点顶点

**概念：** 顶点输入与 location

**决策：** 单个绑定，80 字节步长，全部属性交错

**原因：** 符合 glTF 风格的打包；每个网格批次一次 `vkCmdBindVertexBuffers`；位置在前，对缓存友好。

**在 Spark 中：** `VulkanSceneVertexLayout.hpp`，`VulkanScenePipeline.cpp` 第 71–102 行。

### UBO 里用合并的 viewProj

**概念：** 坐标空间

**决策：** CPU 把视图 × 投影乘一次；着色器用单个 `mat4`

**原因：** 每帧省一次 `mat4` 乘法和一次 uniform 更新；前向渲染器的常规做法。

**在 Spark 中：** `VulkanSceneUniformWriter::Write` → `u.viewProj`；`scene_ubo.glsl`。

### 模型矩阵用推送常量

**概念：** 每帧 UBO 与每次绘制的推送

**决策：** `model` 和材质字段放在 192 字节推送块里，不用动态 UBO 偏移

**原因：** 推送常量适合小的、每次绘制的数据——没有描述符折腾，RenderDoc 里看得见。

**在 Spark 中：** `VulkanSceneOpaquePass.hpp` 里的 `ModelPushConstants`；顶点与片元里重复的 `Push` 块。

### 关节索引打包成浮点

**概念：** GPU 蒙皮

**决策：** `inJointsPacked` 是浮点 `vec4`，用 `floatBitsToUint` 解码

**原因：** Apple GPU 上的 MoltenVK 兼容性；避开 `R32G32B32A32_UINT` 抓取的怪癖。

**在 Spark 中：** `scene.vert` 第 8–10、58–62 行。

### 世界空间插值变量

**概念：** 输出与插值

**决策：** 传递世界空间的 `vWorldPos`、`vNormal`，不是视图空间

**原因：** `scene.frag` 里的光照、阴影和 IBL 共用一个空间；片元着色器不必为每盏灯做视图变换。

**在 Spark 中：** 模型/蒙皮变换之后 `vWorldPos = worldPos`。

## 4. 实现走读

按顺序做。把 Spark 的 `shaders/scene.vert` 和你的引擎并排打开。

### 本章涉及的 Spark 文件

- `shaders/scene.vert`
- `shaders/scene_ubo.glsl`
- `include/spark/render/scene/VulkanSceneVertexLayout.hpp`
- `src/spark/render/scene/VulkanScenePipeline.cpp`（顶点输入状态）
- `src/spark/render/scene/VulkanSceneOpaquePass.cpp`（推送 + 蒙皮 SSBO）

### 步骤 1——核对顶点布局是否一致

把你的 `VkVertexInputAttributeDescription` 数组和 `VulkanSceneVertexLayout` 常量比一比。一个偏移错了，后面每个属性都会移位——法线指向侧面，UV 滚动。

**跟着做：** 从 CPU 暂存缓冲打出第一个顶点的位置，再用一个临时调试顶点着色器把 `inPosition` 输出成颜色。

### 步骤 2——最小变换路径

先不要蒙皮。实现非蒙皮分支：

```glsl
vec4 wp = push.model * vec4(inPosition, 1.0);
worldPos = wp.xyz;
gl_Position = ubo.viewProj * vec4(worldPos, 1.0);
```

移动相机（UBO 更新）和移动物体（推送 `model` 更新）时，确认网格出现在正确位置。

### 步骤 3——逐步加插值变量

一次加一个输出，在片元着色器里验证：

1. `vTexCoord` → 采样反照率，确认 UV 朝向
2. `vNormal` → `outColor = vec4(vNormal * 0.5 + 0.5, 1.0)` 调试视图
3. `vWorldPos` → 基于距离的灰度

### 步骤 4——法线变换

抄 Spark 带行列式保护的逆转置路径。和“直接用法线乘模型”的受光结果比一比——被拉长的立方体立刻能看出差别。

### 步骤 5——蒙皮（可选里程碑）

静态网格工作之后再开蒙皮：

1. 在描述符布局里创建 SSBO 绑定 2
2. 映射 SSBO，绘制前 memcpy 关节调色板
3. 设置 `push.useSkinning = 1` 和 `push.jointCount`
4. 在着色器里对齐关节索引的解包

### 步骤 6——天空分支

天空绘制绑定 `pipelineSky`（`d.skyMode != None` 时 `VulkanSceneOpaquePass` 切换管线）。确认天空管线关掉了深度，顶点着色器里的裁剪 Z 技巧是活动的。

## 5. 与引擎其余部分的关系

**第 3** 章在 `scene.frag` 里消费每一路插值变量。**第 4** 章记录支撑 `ubo.viewProj` 的 `SceneUBO` 布局。**第 5** 章把推送常量字段扩展到 `model` 之外。**第 6 部分**用动画喂蒙皮 SSBO。

顶点着色器是网格资源和着色之间的**数据契约**——先把 location 和变换做对，再投入 PBR 数学。

## 6. 陷阱与调试

- **绕序 / 剔除让网格看不见**——Spark 使用 `VK_FRONT_FACE_CLOCKWISE`；glTF 常常是逆时针。翻转 `frontFace` 或翻转索引顺序，不要两个都翻。
- **矩阵被转置**——C++ 列主序 `Matrix4` 必须匹配 GLSL `mat4` 的内存布局；用 `static_assert(sizeof(Matrix4) == 64)`。
- **location 下标错了**——校验错误 `VUID-VkGraphicsPipelineCreateInfo-pVertexInput-08930` 表示属性 location 不匹配。
- **蒙皮把网格炸开**——关节索引越界，或当前帧槽的 SSBO 没更新。
- **相机旋转时天空漂**——等距柱状用了插值的 `vWorldPos`；片元着色器必须重建射线（第 3 章）。

## 7. 练习

1. 在片元着色器里用 `outColor = vec4(inTexCoord, 0.0, 1.0)` 画网格——确认 V 翻转与纹理加载器一致。
2. 把 `gl_Position.w` 输出成灰度——可视化透视缩短。
3. 关掉法线重新归一化——大三角形上光照何时坏掉？
4. 比较只用 `push.model` 和完整链条，对子变换层级（第 6 部分预告）。
5. 在 RenderDoc 里抓一次绘制——核对六个顶点属性和偏移 0 处的推送常量字节。

## 小结

`scene.vert` 把六个交错顶点属性经可选蒙皮和模型变换映射到世界空间，再乘以 `ubo.viewProj` 得到裁剪位置。它为 `scene.frag` 导出世界空间法线、切线和材质插值量。与 `VulkanSceneVertexLayout` 精确对齐，把帧 UBO 和绘制推送常量分开，并把天空几何当成深度和射线重建的特例。

---

下一章：[片元着色器基础](03-fragment-shader-chi.md)。
