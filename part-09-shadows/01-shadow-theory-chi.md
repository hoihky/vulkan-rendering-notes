# 阴影贴图原理

> **跟着做的里程碑：** RenderDoc 抓帧能看到方向光阴影深度绘制在 HDR 场景通道开始之前完成。

**你将学到：**

- 把阴影贴图解释成光空间里的两遍深度比较。
- 在帧图里把阴影通道放在 HDR 场景通道之前。
- 认出 Spark 的方向光阴影通道对象和点状光阴影通道对象。
- 把纹素脚印和阴影贴图分辨率、级联数量联系起来。

## 1. 我们要解决的问题

每一种直接光着色模型都问同一个问题：**这个点从光源看得到吗？** 光线追踪用和场景几何求交来回答。准确，但对每帧画几千个网格的前向渲染器太贵。

**阴影贴图**用速度换精确：从光源视角渲染场景，每个纹素存最近的深度，主通道里再把每个着色点的光空间深度和那张纹理比较。答错时会看到块状边缘、痤疮，或脱离表面的阴影。核心做法几十年来在引擎里是稳定的。

前面各部分你已经有带深度测试的不透明网格绘制。第九部分加上离屏深度图像、仅深度管线、`worldToShadowClip` 的矩阵上传，以及太阳项里的可见性乘数。Spark 实现了整条路径。动手写之前，先从上到下把它走一遍。

### 用白话讲阴影

晴天站在户外。地上的**影子**存在，是因为**更靠近太阳的东西挡住了光**，光到不了你。GPU 对每个受光像素问同一个问题：

> 「这个表面点和光源之间有几何体吗？」

有 → 像素更暗（在阴影里）。
没有 → 像素收到完整的直接光。

**光线追踪**朝光源射一条射线来回答。准确，但对有上百万三角形的实时游戏太慢。

**阴影贴图**取巧：

1. **从光源的摄像机渲染场景**——只存深度（每个纹素离光源多远）。
2. **从玩家的摄像机渲染场景**——对每个像素，把世界位置投到光空间并比较深度。

如果像素到光源的深度**大于**阴影贴图里存的值，中间有别的东西 → 阴影。

```text
Light's view (shadow pass)          Player's view (main pass)
┌─────────────────┐                ┌─────────────────┐
│ depth texture   │                │ "Am I farther   │
│ (closest surf)  │──compare────►│  than stored?"  │
└─────────────────┘                └─────────────────┘
```

### 第九部分要做的东西（概览）

| 部件 | 用途 |
|-------|---------|
| 阴影渲染通道 | 离屏、仅深度的目标 |
| 阴影管线 | 深度写入开，颜色写入关 |
| 光的视图投影矩阵 | 放进场景 UBO 上传 |
| scene.frag 里的阴影采样器 | 用 PCF 滤波得到软边 |
| 帧图顺序 | 阴影通道在 HDR 场景通道**之前** |

主通道的深度测试你在第二部分已经有了。阴影贴图再加一块从光源视角来的**第二深度缓冲**。

## 1b. 概念深挖——Spark 的两遍阴影做法

### 帧图：阴影在 HDR 场景之前

```cpp
// src/spark/render/core/VulkanRenderer.cpp — RecordSceneCommandBuffer
RecordShadowMapPass(commandBuffer, frameIndex);   // depth-only, offscreen
hdrTonemapPass.BeginColorAttachmentBarrierIfNeeded(...);
// ... opaque scene pass, sprites, particles ...
```

阴影贴图在 HDR 颜色通道开始**之前**填好。场景片元着色器采样一张只读深度纹理，绑在 `set=0, binding=3`。

### RecordShadowMapPass 分发两种阴影通道

```cpp
// RecordShadowMapPass (lines 717–718)
punctualShadow.Record(commandBuffer, frameIndex, ctx, punctualShadowFrameState);
directionalShadow.Record(commandBuffer, frameIndex, ctx, shadowFrameState);
```

点状光（聚光 / 点光）阴影先渲染，然后是方向光 CSM 级联。两者都用同一条 `shadow_depth.vert` 管线调用 `RecordShadowCastMeshes`，但光的视图投影矩阵不同。

### 仅深度的渲染通道——没有颜色附件

```cpp
// VulkanDirectionalShadowPass.cpp — render pass setup (concept)
VkSubpassDescription subpass{};
subpass.pDepthStencilAttachment = &depthRef;  // only depth, no color refs
depthAttachment.loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR;
depthAttachment.finalLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_READ_ONLY_OPTIMAL;
```

阴影通道结束后，深度图像转到 `READ_ONLY_OPTIMAL`，主通道里 `scene.frag` 才能采样。受光管线独立写入 HDR 颜色和摄像机深度。

## 2. 核心概念

### 两遍阴影做法

阴影贴图近似**沿光线的可见性**，不用每个像素追射线。算法拆成两次光栅通道：

| 通道 | 视图矩阵 | 附件 | 回答的问题 |
|------|-------------|------------|-------------------|
| 阴影 | 光的视图投影 | 深度纹理 | 光源在每个纹素上看到的最近表面是什么？ |
| 场景 | 摄像机视图投影 | HDR 颜色 + 深度 | 这个像素离光源是否比存下的深度更远？ |

```text
Eye camera                    Light camera
     \                            /
      \   occluder blocks ray    /
       \-----------------------/
        * P (shaded point)
```

对世界点 **P**，变到光的裁剪空间，除以 **w**，把 XY 映射到 UV，再把 **z** 和 `texture(shadowMap, uv).r` 比较。如果存下的深度**更靠近**光源，**P** 就在阴影里。比较是**离散的纹素查找**，不是连续几何。后面各章的痤疮、彼得潘（阴影脱离表面），以及软边滤波都从这里来。

### 光空间坐标

每次阴影采样都从**写入**贴图时同一条矩阵链开始：

```text
clipLight = worldToShadowClip * vec4(P_world, 1)
ndc       = clipLight.xyz / clipLight.w          // perspective or ortho
uv        = ndc.xy * 0.5 + 0.5                   // [0,1]²
refDepth  = ndc.z                                  // after bias (Ch. 8)
mapDepth  = texture(shadowMap, uv).r
visible   = (refDepth <= mapDepth)                 // Spark: lower Z = closer
```

阴影通道的投影和场景比较的**手性**必须一致。Spark 构建 `worldToShadowClip` 时乘一个线性 Z 翻转矩阵，让 Vulkan 的 `[0,1]` 深度范围和存下的纹素一致。**Y 翻转**取决于视口约定。Spark 看 `ubo.viewportSize.w`，采样时可能翻转 V。

眼睛摄像机永远不会渲染观察者身后、却仍在摄像机**前方**投下阴影的遮挡物。只有光空间深度通道能看见那些剪影。

### 仅深度附件

阴影通道**不需要颜色缓冲**。光栅化把裁剪空间的 **Z** 写入深度图像；片元着色器可以是空的，甚至整个省掉。

| 属性 | Spark 的典型值 | 原因 |
|----------|---------------------|-----|
| 格式 | `VK_FORMAT_D32_SFLOAT` | 比较稳定；调偏移时避免 16 位条带 |
| 用途 | `DEPTH_STENCIL_ATTACHMENT \| SAMPLED` | 通道里写，场景着色器里读 |
| 最终布局 | `DEPTH_STENCIL_READ_ONLY_OPTIMAL` | `sampler2D` 取样的合法布局 |
| 比较采样器 | `compareEnable = false` | 在 GLSL 里手工比较，方便 MoltenVK 移植 |

管线要点：`depthTestEnable = true`，`depthWriteEnable = true`，`depthCompareOp = LESS`，**没有**颜色附件，剔除通常是背面。`vkCmdEndRenderPass` 之后，深度图像必须处于受光通道能采样的布局。Spark 在附件描述的 `finalLayout` 里设好。

### 帧图位置

阴影工作在**上传之后**、HDR 场景子通道**之前**：

```text
vkBeginCommandBuffer
  → deferred uploads / mesh streaming
  → RecordShadowMapPass          ← Part IX
  → vkCmdBeginRenderPass (HDR)   ← Part X color target
       → opaque / transparent / 2D / particles
  → vkCmdEndRenderPass
  → SSAO / tonemap
vkEndCommandBuffer
```

如果阴影跑在受光通道**之后**，场景着色器采样的是过期或已清除的深度。阴影会消失，或滞后一帧。阴影采样用的矩阵在 CPU 的 `WriteUniformBuffer` 里上传，**早于**命令录制。这样同一帧下标的阴影通道推送常量和场景 UBO 共用同一套光变换。

### 分辨率与纹素脚印

阴影质量随着色点处的**世界空间纹素尺寸**变化，也就是每纹素多少米：

```text
texelWorldSize ≈ (orthoWidth_world) / shadowMapResolution
```

一张 2048² 的贴图水平覆盖 500 米，大约 0.24 米/纹素。接触阴影又软又块。**级联阴影贴图**（第 2 章）把视锥切成多片，近处几何得到更高的纹素密度。内存要算：四张 1024² 的 D32 切片，在点状光图集之前，每个飞行目标大约 16 MB。

剖析时，把**填充率**（投射三角形 × 贴图分辨率）和**采样开销**（场景像素 × 第 4 章的 PCF 抽头）分开量。

### 阴影贴图和其他可见性技术

| 技术 | 开销来源 | 强项 | 弱项 |
|-----------|-------------|----------|----------|
| 阴影贴图 | 额外通道 + 纹理采样 | 前向能用；美术可调 | 痤疮、偏移、分辨率上限 |
| 阴影体 | 模板 / 额外几何 | 精确时边缘锐利 | 要提取剪影；填充开销 |
| 光线追踪 | BVH 遍历 | 物理上正确的半影 | 依赖硬件 / 降噪 |

Spark 用**前向 PBR** 加阴影贴图，因为同一套网格缓冲、蒙皮路径和绘制列表同时服务受光通道和阴影通道。光线追踪阴影以后可以换掉比较，但 BRDF 里的**可见性项**还在：直接光乘以 `shadow ∈ [0,1]`。

### RenderDoc 阴影调试流程

用打开阴影的 **ThreeDDemo** 抓一帧。在事件浏览器里展开方向光阴影通道，确认投射体的索引绘制。选一次阴影绘制，核对 `lightViewProj` 的推送常量字节，是否和同一级联下标上传到 UBO 的矩阵一致。

切到 HDR 场景通道，选一次不透明绘制。片元着色器输入里应能看到 UBO 中的 `worldToShadowClip` 数组。绑定 3 的纹理查看器应显示深度图集格子，不是清除后的白。

常见误导：投射体根本没画（阴影通道是空的）却去调 PCF；投影反了（整张阴影贴图在滑）却去调偏移。先确认**通道顺序**和**阴影通道非空**，再看着色器数学。

### 内存与带宽预算

2048² D32 的方向光 CSM 图集，每个飞行目标大约 16 MB。四块 512² 的聚光瓦片再加上两张点光立方体面，点状光内存叠在上面。预算：

```text
bytes ≈ width * height * 4 (D32) * cascades_or_faces * framesInFlight
```

PCF 采样开销随场景分辨率 × 核抽头 × 级联混合带增长。Spark 的 5×5 方向光 PCF 加级联混合，最坏情况每个像素大约多 25–50 次深度取样。上移动端之前先剖析。

降成本：只降低远级联的图集分辨率（需要拆开图集尺寸）、减少点状光阴影槽，或在远处 LOD 材质上用更小的 PCF 核。

### 历史背景与限度

阴影贴图来自经典实时图形。算法是**有偏的**（每个纹素一次深度采样），并且**受分辨率限制**，但在可编程 GPU 上可预测。现代引擎把 CSM、PCF 和斜率偏移当基线；光线追踪阴影在高端路径上补质量。

没有任何一种偏移能在所有表面上同时去掉痤疮**和**彼得潘；也没有任何单一贴图分辨率能同时照顾接触细节和 500 米的绘制距离。把级联和美术侧偏移（第 8 章）当成功能的一部分来规划，不要当成抛光阶段。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 在哪里用它。

### 按光的类别各做一个通道对象

**概念：** 两遍阴影做法

**决定：** 按光的类别各做一个通道对象

**原因：** 方向光 CSM 和点状光的聚光 / 点光贴图，投影、图集布局和槽表都不同。`VulkanDirectionalShadowPass` 和 `VulkanPunctualShadowPass` 各自拥有渲染通道、图像、管线和录制函数。HDR 场景通道是深度目标的消费者，不是生产者。

**Spark 中：** `include/spark/render/shadow/VulkanDirectionalShadowPass.hpp` 和 `VulkanPunctualShadowPass.hpp`。

### 单深度附件的渲染通道

**概念：** 仅深度附件

**决定：** 单深度附件的渲染通道

**原因：** 省掉颜色附件，加载 / 存储更简单，也不会意外写颜色。附件描述上 `finalLayout = DEPTH_STENCIL_READ_ONLY_OPTIMAL`，通道结束时把图像转到着色器可读。

**Spark 中：** `VulkanDirectionalShadowPass::CreateResources` 第 104–112 行，深度附件的最终布局是只读。

### HDR 开始之前的 RecordShadowMapPass

**概念：** 帧图位置

**决定：** HDR 开始之前的 RecordShadowMapPass

**原因：** 先完成上传；阴影贴图填好并转移；然后 HDR 子通道采样它们。调用集中在第 213 行，通道顺序一眼能审。

**Spark 中：** `VulkanRenderer::RecordSceneCommandBuffer`，上传录制之后立刻 `RecordShadowMapPass`。

### 经 VulkanShadowRecordContext 共用网格绑定

**概念：** 光空间坐标

**决定：** 经 VulkanShadowRecordContext 共用网格绑定

**原因：** 投射体复用不透明场景通道的静态 / 自定义顶点缓冲、索引缓冲和蒙皮 SSBO。不同的只有管线、推送常量（`lightViewProj`）和剔除状态。CPU 上不复制几何。

**Spark 中：** `RecordShadowMapPass` 用和 `VulkanSceneOpaqueRecordContext` 相同的缓冲构建 `VulkanShadowRecordContext`。

### 固定图集尺寸，上限写在文档里

**概念：** 分辨率与纹素脚印

**决定：** 固定图集尺寸，上限写在文档里

**原因：** 方向光 CSM 打进已知图集；点状光上限（`kMaxSpotShadowMaps = 4`，`kMaxPointShadowMaps = 2`）框住最坏 GPU 内存。写下来的常数让玩法代码能推理阴影槽分配。

**Spark 中：** `punctual_shadows.glsl` 的常数，以及 `VulkanDirectionalShadowPass.cpp` 里方向光的 `kMapSize`。

### GLSL 里手工比较深度

**概念：** 阴影贴图和其他可见性技术

**决定：** GLSL 里手工比较深度

**原因：** Spark 不用 `sampler2DShadow` 的硬件比较，以兼容 MoltenVK / 可移植子集。场景和点状光的 include 用显式的 `refZ <= mapZ` 做 PCF。

**Spark 中：** `scene.frag` 在绑定 3 的注释：深度比较在着色器里，不是阴影采样器。

## 4. 实现走读

按顺序做这些步骤。全书都在扩展同一套小引擎；Spark 是你可以构建、运行、对照差异的参考实现。

### 本章涉及的 Spark 文件

- `src/spark/render/core/VulkanRenderer.cpp`
- `src/spark/render/shadow/VulkanDirectionalShadowPass.cpp`
- `src/spark/render/shadow/VulkanPunctualShadowPass.cpp`
- `src/spark/render/shadow/VulkanDirectionalShadowCascadeMath.cpp`
- `shaders/shadow_depth.vert`
- `shaders/scene.frag`
- `include/spark/render/lighting/SceneLightingProfile.hpp`

### 步骤 1——顺着 Spark 的通道顺序

打开 `VulkanRenderer::RecordSceneCommandBuffer`。延迟上传和自定义网格上传之后，**`RecordShadowMapPass`** 运行，仍在 HDR 渲染通道外面。这一个调用点是整个第九部分的帧图锚点。

*HDR 工作之前的阴影通道槽位*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 211–214)
    deferredUploadBatch.Record(commandBuffer, device(), sceneTextureUploader, screenUi);
    customMeshPool.RecordUploads(commandBuffer);
    RecordShadowMapPass(commandBuffer, frameIndex);

```

### 步骤 2——查看方向光阴影资源创建

`CreateResources` 分配一个比较采样器（留给以后可能用），建一条**单附件**渲染通道，并为每次飞行创建带 `SAMPLED` 用途的深度图像。仔细读附件描述：`storeOp = STORE`，`finalLayout = DEPTH_STENCIL_READ_ONLY_OPTIMAL`。

*仅深度的附件和子通道*

```cpp
// src/spark/render/shadow/VulkanDirectionalShadowPass.cpp (lines 104–120)
    VkAttachmentDescription depthAttachment{};
    depthAttachment.format = depthFormat;
    depthAttachment.samples = VK_SAMPLE_COUNT_1_BIT;
    depthAttachment.loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR;
    depthAttachment.storeOp = VK_ATTACHMENT_STORE_OP_STORE;
    depthAttachment.stencilLoadOp = VK_ATTACHMENT_LOAD_OP_DONT_CARE;
    depthAttachment.stencilStoreOp = VK_ATTACHMENT_STORE_OP_DONT_CARE;
    depthAttachment.initialLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL;
    depthAttachment.finalLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_READ_ONLY_OPTIMAL;

    VkAttachmentReference depthRef{};
    depthRef.attachment = 0;
    depthRef.layout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL;

    VkSubpassDescription subpass{};
    subpass.pipelineBindPoint = VK_PIPELINE_BIND_POINT_GRAPHICS;
    subpass.pDepthStencilAttachment = &depthRef;
```

### 步骤 3——跟着阴影录制分发

描述符集不可用时，`RecordShadowMapPass` 提前返回。然后用和不透明场景路径相同的网格与蒙皮绑定填 `VulkanShadowRecordContext`。**点状光**阴影先录，然后是**方向光** CSM。两者都遍历同一份 `SceneRenderParams::draws` 列表，按投射标志过滤。

*阴影录制入口和上下文*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 624–647)
void VulkanRenderer::RecordShadowMapPass(VkCommandBuffer commandBuffer, std::uint32_t frameIndex) {
    if (frameIndex >= sceneDescriptors.DescriptorSetCount()) {
        return;
    }
    const VulkanCustomMeshPool::Bindings customMesh = customMeshPool.GetBindings();
    VulkanShadowRecordContext ctx{};
    ctx.scene = &pendingScene;
    ctx.sceneParamsValid = sceneParamsValid;
    ctx.vertexBuffer = vertexBuffer;
    ctx.indexBuffer = indexBuffer;
    ctx.customVertexBuffer = customMesh.vertexBuffer;
    ctx.customIndexBuffer = customMesh.indexBuffer;
    ctx.cubeIndexCount = cubeIndexCount;
    ctx.planeIndexCount = planeIndexCount;
    ctx.planeFirstIndex = planeFirstIndex;
    ctx.cubeVertexOffset = cubeVertexOffset;
    ctx.planeVertexOffset = planeVertexOffset;
    ctx.customDrawPacked = &customDrawPacked;
    ctx.skinSsboMapped = &sceneDescriptors.SkinSsboMapped();
    ctx.descriptorSet = sceneDescriptors.DescriptorSet(frameIndex);
    ctx.maxSkinJoints = VulkanSceneDescriptors::kMaxSkinJoints;
    punctualShadow.Record(commandBuffer, frameIndex, ctx, punctualShadowFrameState);
    directionalShadow.Record(commandBuffer, frameIndex, ctx, shadowFrameState);
}
```

### 步骤 4——读级联数学的跟踪注释

改矩阵之前，先读 Spark 写下来的管线：从 `lightDir` 到 CPU 的 `worldToShadowClip`，到阴影推送常量，再到场景 PCF。阴影看起来偏移或在游动时，这条注释是权威清单。

*端到端的阴影数据路径跟踪*

```cpp
// src/spark/render/shadow/VulkanDirectionalShadowCascadeMath.cpp (lines 13–20)
/*
 * Shadow pipeline trace (single directional cascade):
 * 1) VulkanSceneUniformWriter: lightDir = normalize(scene.lightDirectionWorld) — toward sun.
 * 2) ComputeWorldToShadowClip(...) per cascade → worldToShadowClip[i] = ZFlip * lightProj * lightView.
 * 3) VulkanDirectionalShadowPass::Record: same matrix in ShadowPushConstants.lightViewProj.
 * 4) scene.frag: light clip from vWorldPos; depth compare uses slope-scaled bias.
 * 5) scene.vert: transpose(inverse(mat3(model))) * n for non-uniform scale.
 */
```

### 步骤 5——确认统一缓冲上传顺序

采样用的阴影矩阵在 `WriteUniformBuffer` 期间上传，**早于**该帧的命令缓冲录制。点状光的 `PrepareAndUpload` 先跑；然后 `sceneUniformWriter.Write` 填 `scene.frag` 要用的级联数组。

*GPU 录制之前的 CPU 阴影状态*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 649–668)
void VulkanRenderer::WriteUniformBuffer(std::uint32_t frameIndex) {
    void* const uniformMapped = sceneDescriptors.UniformMapped(frameIndex);
    if (!sceneParamsValid || uniformMapped == nullptr) {
        return;
    }
    punctualShadow.PrepareAndUpload(frameIndex, pendingScene, resolvedLighting, punctualShadowFrameState);
    clusteredForwardLights.BuildAndUpload(
            frameIndex,
            pendingScene,
            resolvedLighting,
            presentSwapchain().extent);
    sceneUniformWriter.Write(
            uniformMapped,
            pendingScene,
            resolvedLighting,
            presentSwapchain().extent,
            directionalShadow,
            frameIndex,
            shadowFrameState);
}
```

### 步骤 6——在 RenderDoc 里验证

打开阴影，跑 **ThreeDDemo** 或 **TerrainDemo**。抓一帧并确认：

1. 方向光阴影通道是仅深度绘制（没有颜色附件）。
2. HDR 场景通道在 set 0 binding 3 绑定 `shadowMap`。
3. 通道顺序：上传 → 阴影 → HDR 不透明 → 后处理。

阴影通道如果是空的，先查 `shadowFlags` / `castsShadow`（第 6 章），再调试投影数学。

### 步骤 7——在你的引擎里镜像这个槽位

在同样的位置加一次 `RecordShadowMaps(cmd, frameIndex)`：资源上传之后、你的 HDR（或交换链）场景通道之前。矩阵准备留在填写场景 UBO 的 CPU 路径上，这样每个飞行中帧下标的阴影通道推送常量和受光着色器 UBO 保持同步。

### 步骤 8——写下你的深度约定

写下来：每种光是正交还是透视、NDC 的 Z 范围、采样时是否翻转 Y，以及比较用 `<=` 还是 `>=`。Spark 的 Z 翻转矩阵和视口标志存在，是因为这里不匹配会让几何明明正确、阴影却**反了或在游**。

## 5. 与引擎其余部分如何衔接

**第四部分**的方向光和点状光代码提供辐射亮度；第九部分把它乘上**可见性**。**第六部分**的蒙皮网格在 `shadow_depth.vert` 里复用骨骼 SSBO（第 7 章）。**第三部分**的 UBO 和推送常量布局持有级联矩阵和 `shadowParams`。**第十部分**的 HDR 色调映射跑在阴影调制线性辐射亮度**之后**。在显示空间里调阴影会把对比问题藏起来。

## 6. 陷阱与调试

- **布局转移之前就采样**——校验错误，或比较值是垃圾；核对阴影附件的 `finalLayout`。
- **阴影通道在场景通道之后**——阴影从不出现，或闪一下、晚一帧。
- **阴影通道输出和场景 UV 数学的投影手性不匹配**——摄像机旋转时阴影游动。
- **开放世界只用一张贴图**——纹素脚印有好几米宽；地形项目要早点规划 CSM（第 2 章）。

## 7. 练习

1. 画出数据流：网格顶点缓冲 → 阴影通道 → 深度图像 → 场景片元着色器比较。
2. 在 ThreeDDemo 上抓 RenderDoc，列出 HDR 不透明绘制之前的每一个通道。
3. 比较管线创建信息：列出场景光照管线和阴影深度管线的三处差别。
4. 按 Spark 的方向光图集尺寸，估算离摄像机 10 米处的世界纹素大小。
5. 用一段话解释：为什么光源必须渲染眼睛看不见的遮挡物。

## 小结

阴影贴图是光空间深度预通道，加上受光着色器里的深度比较。Spark 在 HDR 子通道之前录制方向光和点状光阴影通道，和不透明场景通道共用网格绑定，并在命令缓冲录制之前于 CPU 上上传级联矩阵。

---

下一章：[方向光 CSM](02-directional-csm-chi.md)。
