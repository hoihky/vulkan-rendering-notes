# VulkanRenderer 帧图

> **跟着做的里程碑：** 你能列出 `RecordSceneCommandBuffer` 里的主要录制步骤，并解释阴影为什么在 HDR 场景通道之前跑。

**你将学会：**

- 把 Spark 每帧的 GPU 顺序读成一张帧图。
- 认出上传、场景通道、后处理、二维和 UI 各在哪里。
- 知道哪些步骤是第 2 部分必需的，哪些是后面才加的。

## 1. 要解决的问题

`VulkanRenderer::DrawFrame` 不只是一次渲染通道。每一帧把**多次通道**录进一份（或少数几份）命令缓冲，并且有顺序约束：

- 采样之前先上传纹理
- 受光着色读取之前先画阴影贴图
- 色调映射之前先画场景 HDR
- UI 叠加之前先做色调映射

这张**帧图**是本书其余部分的路线图。第 2 部分关注 `RecordSceneCommandBuffer` 里的 **HDR 场景子通道**；本章标出这一片在哪里，免得后面迷路。

### 给初学者的帧图

**一帧**是显示器上的一张图。**帧图**是引擎每帧录制的 **GPU 工作有序列表**。可以把它想成钉在 GPU 上方的一张配方卡：

```text
Frame N:
  [Upload new texture pixels]
  [Draw shadow maps]
  [Draw 3D scene into HDR buffer]
  [Draw 2D sprites into same HDR buffer]
  [Tonemap HDR → window]
  [Draw UI on top]
  [Show on screen]
```

顺序有意义。场景还没画就不能做色调映射。阴影贴图还没渲染就不能采样。Spark 把这个顺序编码在一个函数里：`VulkanRenderer::RecordSceneCommandBuffer`——不是花哨的图编辑器，但和 AAA 引擎用更多工具做的是同一件事。

### CPU 与 GPU：每一帧谁做什么

| 阶段 | 跑在 | Spark 入口 | 做什么 |
|-------|---------|-------------------|--------------|
| 玩法 | CPU | `game->OnUpdate` | 移动实体、物理、输入 |
| 收集场景 | CPU | `world.Rendering().SubmitLit` / `FillLit` | 从组件建绘制列表（第 11 章） |
| 设置快照 | CPU | `SetSceneRenderParams` | 把绘制列表交给渲染器 |
| 录制命令 | CPU | `RecordSceneCommandBuffer` | 把 vkCmd* 写进命令缓冲 |
| 执行 | GPU | 队列提交 | 真正跑绘制 |
| 呈现 | GPU + 操作系统 | `vkQueuePresentKHR` | 显示交换链图像 |

初学者常常只分析 GPU，却奇怪为什么掉帧——CPU 可能还在截止时间之后拼 `SceneRenderParams`。垂直同步之前两边都得做完。

### 完整的 Spark 帧（展开）

```text
Engine::Run loop (every frame):
│
├─ OnUpdate()                    ← simulation (CPU)
├─ OnRender() → SceneSubmit      ← build SceneRenderParams (CPU)
├─ PresentFrame()
│    └─ DrawFrame()
│         ├─ WaitForFence        ← don't overwrite GPU-in-use buffers
│         ├─ AcquireSwapchainImage
│         ├─ WriteUniformBuffer  ← camera, lights for this flight index
│         ├─ RecordSceneCommandBuffer:
│         │    ├─ Upload textures/meshes
│         │    ├─ Shadow passes
│         │    ├─ HDR scene opaque (+ rigid mesh instancing batches)
│         │    ├─ Optional opaque color/depth snapshot (water / transmission)
│         │    ├─ Water pass
│         │    ├─ HDR transparent (`transparentDraws`, `pipelineLitTransparent`)
│         │    ├─ 2D composite + particles (in HDR RP)
│         │    ├─ End HDR
│         │    ├─ Scene2D composite capture → tonemap blit to UI atlas (optional)
│         │    ├─ SSAO (optional)
│         │    ├─ Tonemap → swapchain present pass
│         │    └─ UI + ImGui
│         ├─ QueueSubmit
│         └─ QueuePresent
└─ Advance frame index
```

学习时挑**一条水平切片**（例如“HDR 场景不透明通道”），在它工作之前先忽略其余部分。用这张图看你的切片坐在哪里。

## 1b. 概念深入——RecordSceneCommandBuffer 的顺序

### 一份命令缓冲里的完整 GPU 时间线

`RecordSceneCommandBuffer` 是写成命令式 C++ 的 Spark 帧图。顺序固定——后面的通道依赖前面的输出：

```text
vkBeginCommandBuffer
  ├─ deferredUploadBatch.Record          (textures, UI atlases)
  ├─ customMeshPool.RecordUploads        (dynamic mesh staging)
  ├─ RecordShadowMapPass                 (directional + punctual)
  ├─ hdrTonemapPass barriers
  ├─ vkCmdBeginRenderPass (HDR)
  │    ├─ sceneOpaquePass.Record         ← Part II focus
  │    ├─ [transparent resume if needed]
  │    ├─ composite2DPass.Record         (tilemaps + sprites)
  │    └─ particlePass.Record
  ├─ vkCmdEndRenderPass (HDR)
  ├─ hdrTonemapPass.TransitionColorToShaderRead
  ├─ screenSpaceEffectsPass (SSAO, optional)
  ├─ hdrTonemapPass.RecordTonemap        (HDR → swapchain)
  └─ screenUi / ImGui overlay
vkEndCommandBuffer
```

第 2 部分只需要上传 + HDR 开始 + 不透明通道 + 结束 + 色调映射这一片；参数里没有阴影投射体或精灵时，阴影和二维层可以空跑。

### 入口——任何渲染通道之前先上传

函数开头做资源上传和阴影录制，再转换深度并开始 HDR 通道：

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 217–290)
void VulkanRenderer::RecordSceneCommandBuffer(
        VkCommandBuffer commandBuffer, std::uint32_t imageIndex, std::uint32_t frameIndex) {
    vkBeginCommandBuffer(commandBuffer, &beginInfo);

    deferredUploadBatch.Record(commandBuffer, device(), sceneTextureUploader, sceneHdrTextureUploader, screenUi);
    customMeshPool.RecordUploads(commandBuffer);
    RecordShadowMapPass(commandBuffer, frameIndex);

    hdrTonemapPass.BeginColorAttachmentBarrierIfNeeded(commandBuffer, frameIndex);
    // ... depth UNDEFINED → DEPTH_STENCIL_ATTACHMENT_OPTIMAL barrier ...
    vkCmdBeginRenderPass(commandBuffer, &renderPassBeginInfo, VK_SUBPASS_CONTENTS_INLINE);
```

纹理必须在片元着色器采样**之前**上传。阴影贴图必须在受光着色读取**之前**渲染——和“场景之后再色调映射”是同一条依赖规则。

### 不透明通道上下文——第 2 部分接在一起的一切

HDR 渲染通道内部，Spark 组装一个结构，带着场景快照、管线、描述符和网格绑定：

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 292–320)
        const VulkanSceneOpaqueRecordContext opaqueCtx{
                .scene = &pendingScene,
                .sceneParamsValid = sceneParamsValid,
                .pipelineLit = scenePipeline.PipelineLit(),
                .pipelineLayout = scenePipeline.PipelineLayout(),
                .descriptorSet = sceneDescriptors.DescriptorSet(frameIndex),
                .meshBindings = { .staticVertexBuffer = vertexBuffer, /* ... */ },
        };
        sceneOpaquePass.Record(commandBuffer, opaqueCtx);
```

如果 `sceneParamsValid` 为假或 `draws` 为空，`Record` 立刻返回——你得到一块清过的 HDR 缓冲，没有几何。

### DrawFrame 外壳——录制之前的 CPU 工作

帧图的 CPU 一半在调用 `RecordSceneCommandBuffer` 之前的 `DrawFrame` 里跑：

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 460–495)
    frameSync.WaitForSwapchainImageFence(device(), imageIndex);
    deferredUploadBatch.Prepare(/* texture upload scheduling */);
    customMeshPool.UpdateFromScene(pendingScene, submittedFrameCounter, kMaxFramesInFlight);
    WriteUniformBuffer(currentFrame);
    RecordSceneCommandBuffer(commandBuffers[imageIndex], imageIndex, currentFrame);
    frameSync.SubmitFrame(graphicsQueue(), commandBuffers[imageIndex], imageIndex);
```

分析卡顿？同时量 `FillStandardLitSceneFromWorld`（CPU）和 `RecordSceneCommandBuffer`（CPU 录制 + GPU 执行）。

## 2. 核心概念

### DrawFrame 外壳（第 1 部分）

来自第 1 部分第 10 章：

```text
Wait fence → Acquire image → Wait image fence → Reset fence
→ Uploads / uniform write → Record command buffer → Submit → Present → Advance frame
```

帧图住在录制**里面**。

### RecordSceneCommandBuffer 的高层顺序

Spark 的场景命令缓冲大致如下：

```text
1. Begin command buffer
2. Deferred texture / mesh uploads (barriers)
3. Shadow map passes (Part IX)
4. HDR color attachment barrier (if needed)
5. Depth image layout barrier (first use)
6. Begin HDR render pass (clear color + depth)
7. Scene opaque + transparent draws  ← Part II core
8. End HDR render pass
9. SSAO / post / tonemap (Part X)
10. Present pass / UI / sprites (Parts X–XI)
11. End command buffer
```

第 2 部分：仔细看步骤 6–8；其余当成“预留槽位”。

### 每张交换链图像一份主命令缓冲

Spark 每帧重置并录制 `commandBuffers[imageIndex]`。那一帧的所有通道都追加到同一份缓冲里，图个简单——不是 AAA 引擎那种完整 DAG 调度器，但是你可以自上而下读的**显式顺序**。

### 绘制之前的上传批次

`deferredUploadBatch.Record` 在引用它们的绘制**之前**，把暂存数据拷到 GPU 图像和缓冲。同一帧的绘制不能在上传中途、没有屏障的情况下采样纹理——批次先收集工作，再先录传输。

### 为什么阴影在场景之前

受光片元着色器采样阴影贴图。阴影通道的深度附件必须在主通道把它们当组合图像采样器读取之前完成——所以阴影通道出现在命令缓冲的**更早**位置。

### 消费 pendingScene

`RecordSceneCommandBuffer` 读取游戏在 `PresentFrame` **之前**调用 `SetSceneRenderParams` 时捕获的 `pendingScene` 和 `sceneParamsValid`。这份快照在该帧的整段录制/提交期间保持稳定。

### 引导：第一次绘制之前已经存在什么

Spark 的渲染器构造函数按固定顺序搭建 GPU 基础设施。自己实现 Vulkan 引擎时，把这当成清单：

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 43–54)
VulkanRenderer::VulkanRenderer(Window& inAppWindow) : deviceContext(inAppWindow), boundWindow(&inAppWindow) {
    shaderLoader.SetDevice(device());
    CreateCommandPool();
    CreatePersistentSceneResources();  // descriptors, static geometry, shadow atlases
    RecreateSwapchain();               // swapchain + HDR pass + all pipelines
    frameSync.Create(device());
}
```

`VulkanDeviceContext`（作为第一个成员创建）已经拥有实例、表面、物理/逻辑设备和队列。交换链图像在 `RecreateSwapchain` 里创建，不在设备构造函数里——启动时窗口尺寸可能还在稳定。

`CreatePersistentSceneResources` 分配**不**依赖交换链范围的资源：场景描述符布局和池、统一缓冲、蒙皮 SSBO、静态单位立方体顶点/索引缓冲、阴影贴图图集。缩放时这些不用重建。

`RecreateSwapchain` 是缩放的枢纽：深度缓冲、HDR + 呈现渲染通道、HDR 飞帧帧缓冲、场景/精灵/粒子/色调映射管线、呈现帧缓冲，以及每张交换链图像一份的命令缓冲。

### 透明绘制与 HDR 恢复通道

`pendingScene.transparentDraws` 非空时，Spark **提前结束** HDR 渲染通道，把不透明 HDR 颜色拷到 `opaqueBackground`，再用 `LOAD`（不是 `CLEAR`）**恢复** HDR，从而保留不透明几何的深度：

```text
vkCmdBeginRenderPass (HDR, CLEAR)
  → sceneOpaquePass.Record (opaque + sky)
  → vkCmdEndRenderPass
  → copy opaque HDR color → sceneOpaqueColor texture (binding 13)
  → vkCmdBeginRenderPass (HDR resume, LOAD depth + color)
  → sceneOpaquePass.RecordTransparent
  → composite2D + particles
vkCmdEndRenderPass
```

`gltf_pbr_extensions.glsl` 里的透射和屏幕空间折射会采样 `sceneOpaqueColor`——这次拷贝必须发生在不透明录制和透明录制之间。所以透明渲染不是同一子通道里“再来一次绘制调用”；它是与 PBR 扩展绑在一起的、有意的渲染通道拆分。

### 录制时的描述符集 0

场景绘制按**每个在飞帧下标**绑定一个描述符集：

```text
binding 0  — SceneUniformGpu UBO (viewProj, lights, exposure)
binding 1  — sceneTextures (sampler2DArray, LDR materials)
binding 11 — sceneHdrTextures (HDR emissive / float albedo)
binding 13 — sceneOpaqueColor (transmission background)
```

每次绘制的材质选择**不**改描述符——推送常量携带 `textureLayer`、`normalMapLayer`、`metallicRoughnessMapLayer` 和 glTF 扩展字段。见第 4 部分的绑定章节和第 7 部分的材质提交。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 用在哪里。

### RecordSceneCommandBuffer 集中排序

**概念：** 帧图

**决策：** 一个方法按顺序安排上传、阴影、HDR 场景、后处理——由 `DrawFrame` 调用

**原因：** 避免 `vkCmd*` 散落在各个演示里；顺序 bug 在一个文件里修。

**在 Spark 中：** `VulkanRenderer::RecordSceneCommandBuffer`。

### VulkanSceneOpaquePass 作为子录制器

**概念：** HDR 场景子通道

**决策：** 场景网格绘制委托给 `sceneOpaquePass.Record`

**原因：** 让上千行的渲染器文件还能管；场景通道可以用模拟上下文测试。

**在 Spark 中：** `VulkanSceneOpaquePass::Record` / `RecordTransparent`。

### HDR 在呈现通道之前

**概念：** 后处理顺序

**决策：** 受光场景渲染到 HDR 浮点目标；色调映射写入交换链

**原因：** 第 10 部分的线性光照和曝光需要屏幕外的 HDR 缓冲。

**在 Spark 中：** `VulkanHdrTonemapPass` 夹在场景和呈现之间。

### 每张图像一份命令缓冲

**概念：** 每张图像一份主缓冲

**决策：** `commandBuffers` 的大小等于交换链图像数量

**原因：** 获取到的 `imageIndex` 决定录哪一份缓冲——与图像寿命一致。

**在 Spark 中：** `VulkanRenderer` 成员 `commandBuffers`。

## 4. 实现走读

按顺序做。全书都在扩展同一套迷你引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章涉及的 Spark 文件

- `src/spark/render/core/VulkanRenderer.cpp` — `DrawFrame`、`RecordSceneCommandBuffer`
- `src/spark/render/scene/VulkanSceneOpaquePass.cpp`
- `include/spark/render/post/VulkanHdrTonemapPass.hpp`

### 步骤 1——从 DrawFrame 进入

```cpp
// VulkanRenderer.cpp (lines 451–458, abbreviated)
    frameSync.ResetCurrentFrameFence(device());
    WriteUniformBuffer(currentFrame);

    vkResetCommandBuffer(commandBuffers[imageIndex], 0);
    RecordSceneCommandBuffer(commandBuffers[imageIndex], imageIndex, currentFrame);

    frameSync.SubmitFrame(graphicsQueue(), commandBuffers[imageIndex], imageIndex);
```

写 uniform 发生在等栅栏**之后**——这时碰每飞帧的 UBO 是安全的。

### 步骤 2——打开 RecordSceneCommandBuffer

```cpp
// VulkanRenderer.cpp (lines 201–213, abbreviated)
void VulkanRenderer::RecordSceneCommandBuffer(...) {
    vkBeginCommandBuffer(commandBuffer, &beginInfo);

    deferredUploadBatch.Record(commandBuffer, device(), sceneTextureUploader, screenUi);
    customMeshPool.RecordUploads(commandBuffer);
    RecordShadowMapPass(commandBuffer, frameIndex);
```

第 2 部分：没有纹理时上传可以是空操作；阴影关闭时阴影通道跳过。

### 步骤 3——HDR 通道与场景绘制

```cpp
    // depth barrier for sceneDepthResources[frameIndex] ...
    vkCmdBeginRenderPass(commandBuffer, &renderPassBeginInfo, VK_SUBPASS_CONTENTS_INLINE);

    if (frameIndex < sceneDescriptors.DescriptorSetCount()) {
        VulkanSceneOpaqueRecordContext opaqueCtx{ ... };
        sceneOpaquePass.Record(commandBuffer, opaqueCtx);
        sceneOpaquePass.RecordTransparent(commandBuffer, opaqueCtx, customDrawPackedTransparent);
    }

    vkCmdEndRenderPass(commandBuffer);
    // post passes follow ...
```

第 8 章的绘制就在这里执行。

### 步骤 4——在纸上画一张简化图

只保留第 2 部分，擦掉还没做的节点：

```text
Acquire → Record: [ Clear HDR+Depth → Draw meshes ] → Submit → Present
```

后面的部分做完之后，再加阴影、SSAO、精灵节点。

### 步骤 5——追踪一帧演示

在 `sceneOpaquePass.Record` 上打断点。跑 SparkDemo 三维模式。断点命中时确认 `pendingScene.draws` 非空。

## 5. 与引擎其余部分的关系

| 部分 | 加到帧图上的内容 |
|------|---------------------|
| IX | `RecordShadowMapPass` |
| X | SSAO、色调映射 |
| XI | 精灵/瓦片地图通道 |
| XI | 屏幕 UI |

第 2 部分的图节点是 **HDR 场景不透明通道**。其余一切都挂在同一套命令缓冲录制纪律上。

## 6. 陷阱与调试

- **获取图像之前就录制**——图像下标对应的缓冲用错。
- **场景之前做后处理**——色调映射的 HDR 输入未定义。
- **sceneParamsValid 为假**——提前返回；场景是空的。
- **缺少 EndRenderPass**——提交时校验报错。

## 7. 练习

1. 打印 `RecordSceneCommandBuffer` 里每个主要段落的行号。
2. `pendingScene.draws` 为空但 UI 仍活动时，哪些通道会跑？
3. 为什么 `WriteUniformBuffer` 在录制之前调用，而不是之后？
4. 把 Spark 帧图和第 1 部分的三层图对照——GPU 落在哪里？

## 小结

`VulkanRenderer` 每帧在一份命令缓冲里录制有序的一串通道。第 2 部分关心 HDR 渲染通道和 `VulkanSceneOpaquePass`——前面是上传，后面是后处理。后面的部分加上阴影、色调映射和二维时，用完整的图当地图。

---

下一章：[从代码提交场景](10-submitting-scene-chi.md)。
