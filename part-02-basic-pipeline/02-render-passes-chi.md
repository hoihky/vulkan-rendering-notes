# 渲染通道与帧缓冲

> **跟着做的里程碑：** 你理解 `VkRenderPass`、附件描述，以及 Spark 如何把交换链或 HDR 图像绑到帧缓冲上。

**你将学会：**

- 在渲染通道里描述颜色附件和深度附件。
- 创建把图像视图和渲染通道配在一起的帧缓冲。
- 在命令缓冲里开始并结束一次渲染通道。

## 1. 要解决的问题

Vulkan 不直接往屏幕上画。你在一块**帧缓冲**上**开始一次渲染通道**——一组图像视图（颜色，可选深度），它们必须与一份**渲染通道**定义兼容。这份定义写明加载/存储操作和布局转换。

渲染通道和帧缓冲的格式对不上，`vkCreateFramebuffer` 就会失败。跳过渲染通道，任何 `vkCmdDraw` 都不合法。本章说明 Spark 在任何网格绘制之前创建的对象——管线往上涂色的画布。

### 把渲染通道看成一份契约（入门）

可以把 `VkRenderPass` 想成一张**印好的表格**，上面写着：

- 有几个附件（颜色、深度）？
- 每个附件是什么格式？
- 通道**开始**时：清空，还是保留已有内容？
- 通道**结束**时：把结果存下来，还是丢掉？
- 下一步操作要求图像处于什么**布局**？

一块**帧缓冲**是填好的一份表格实例——真实的 `VkImageView` 句柄贴在每个附件槽上，对应**这一帧的分辨率**。

```text
Render pass  = recipe for "color + depth target"
Framebuffer  = specific images at 1920×1080 (or HDR float buffer)
```

两者缺一就不能绘制。管线创建时必须与某个渲染通道**兼容**——改 HDR 格式就要重建管线（第 10 部分）。

### 用白话解释加载与存储操作

| 操作 | 入门含义 |
|----|------------------|
| `LOAD_OP_CLEAR` | 通道开始时用清除颜色/深度填满附件 |
| `LOAD_OP_LOAD` | 保留已有像素（透明恢复通道，第 10 部分） |
| `STORE_OP_STORE` | 通道结束时把结果写入内存 |
| `STORE_OP_DONT_CARE` | 丢弃——如果随后会被完全覆盖就没问题（全屏色调映射） |

Spark 的 HDR 通道在帧开始时清除颜色和深度。透明恢复通道会**加载**它们，从而保留不透明几何写下的深度。

## 1b. 概念深入——Spark 的两级渲染通道

### 模板与实例——为什么两个对象都要存在

Vulkan 把**配方**（`VkRenderPass`）和**原料**（`VkFramebuffer`）分开。Spark 在格式已知时创建一次渲染通道对象，交换链范围或图像数量变化时再重建帧缓冲：

```text
VkRenderPass (HDR)          VkFramebuffer[frameInFlight]
  attachment 0: HDR color  ←→  hdrColorImageView[frame]
  attachment 1: depth      ←→  sceneDepthImageView[frame]

VkRenderPass (Present)      VkFramebuffer[swapchainImage]
  attachment 0: swapchain  ←→  swapchainImageView[i]
  attachment 1: depth (opt)←→  presentDepthView[i]
```

管线创建时与某个渲染通道句柄**兼容**——不重建管线就改 HDR 格式，第一次绘制就会触发校验错误。

### 呈现通道的附件描述

`VulkanPresentRenderPass::Create` 构建面向交换链的通道。颜色在开始时清除、结束时存储，并转换到 `PRESENT_SRC_KHR`：

```cpp
// src/spark/render/present/VulkanPresentRenderPass.cpp (lines 11–19)
    VkAttachmentDescription colorAttachment{};
    colorAttachment.format = swapchainImageFormat;
    colorAttachment.samples = VK_SAMPLE_COUNT_1_BIT;
    colorAttachment.loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR;
    colorAttachment.storeOp = VK_ATTACHMENT_STORE_OP_STORE;
    colorAttachment.stencilLoadOp = VK_ATTACHMENT_LOAD_OP_DONT_CARE;
    colorAttachment.stencilStoreOp = VK_ATTACHMENT_STORE_OP_DONT_CARE;
    colorAttachment.initialLayout = VK_IMAGE_LAYOUT_UNDEFINED;
    colorAttachment.finalLayout = VK_IMAGE_LAYOUT_PRESENT_SRC_KHR;
```

深度是可选的（只做色调映射的通道里 `depthFormat == VK_FORMAT_UNDEFINED`）。有深度时，加载/存储操作不同：如果通道之后没人读深度，可以用 `STORE_OP_DONT_CARE`。

### HDR 场景通道的开始——第 2 部分的绘制发生在这里

场景几何在上传和阴影贴图之后、于 `RecordSceneCommandBuffer` 里录制。Spark 把 HDR 颜色清成黑色（或 `worldClearColor`），深度清成 1.0：

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 263–290)
    VkClearValue clearColors[2]{};
    clearColors[0].color.float32[0] = 0.0F;
    // ... optional worldClearColor from pendingScene ...
    clearColors[1].depthStencil.depth = 1.0F;

    VkRenderPassBeginInfo renderPassBeginInfo{};
    renderPassBeginInfo.renderPass = hdrTonemapPass.HdrRenderPass();
    renderPassBeginInfo.framebuffer = hdrTonemapPass.Flight(frameIndex).framebuffer;
    renderPassBeginInfo.renderArea.extent = presentSwapchain().extent;
    renderPassBeginInfo.clearValueCount = 2;
    renderPassBeginInfo.pClearValues = clearColors;

    vkCmdBeginRenderPass(commandBuffer, &renderPassBeginInfo, VK_SUBPASS_CONTENTS_INLINE);
```

所有不透明网格的 `vkCmdDraw*` 都发生在这次开始和对应的 `vkCmdEndRenderPass` **之间**。

### Spark 帧图里的加载/存储操作

| 通道 | 颜色加载 | 颜色存储 | 深度加载 | 说明 |
|------|------------|-------------|------------|-------|
| HDR 场景（第一次） | CLEAR | STORE | CLEAR | 不透明 + 天空 + 二维合成 |
| HDR 恢复（透明） | LOAD | STORE | LOAD | 保留不透明深度 |
| 呈现（色调映射） | CLEAR 或 LOAD | STORE | 可选 | 输出到交换链 |

第 2 部分关注第一对 HDR 的开始/结束。第 10 部分会加上透明恢复和色调映射通道，它们复用同一个渲染通道对象，但加载操作不同。

## 2. 核心概念

### 渲染通道 = 附件契约

`VkRenderPass` 是描述附件的模板：

| 附件 | 常见加载操作 | 存储操作 | 最终布局 |
|------------|-----------------|----------|--------------|
| 颜色 | `CLEAR` 或 `LOAD` | `STORE` | `COLOR_ATTACHMENT_OPTIMAL` 或 `PRESENT_SRC` |
| 深度 | `CLEAR` | `STORE`（SSAO 需要时） | `DEPTH_STENCIL_ATTACHMENT_OPTIMAL` |

子通道标明哪些附件是颜色、哪些是深度。Spark 的 HDR 场景通道在第 2 部分为了简单，只用**一个子通道**，同时带颜色和深度。

### 帧缓冲 = 一帧的图像视图

`VkFramebuffer` 把具体的 `VkImageView` 句柄绑到渲染通道定义的附件下标上。交换链有 **N 张图像**，就有 **N 块帧缓冲**（每张交换链图像一块）。深度可以按交换链图像，也可以按在飞帧，取决于引擎设计。

```text
RenderPass (template)  +  ImageViews (instances)  →  Framebuffer
```

### 加载与清除

`vkCmdBeginRenderPass` 带上清除值时，颜色附件变成你的清除色，深度变成 1.0（Vulkan 里的远平面）。Spark 每帧在不透明绘制之前把 HDR 颜色清成黑、深度清成 `1.0f`。

### Spark 的两级目标

Spark 并不总是直接画到交换链图像上：

1. **HDR 渲染通道**——场景画进浮点颜色 + 深度（`VulkanHdrTonemapPass`）
2. **呈现渲染通道**——色调映射 + UI 合成进交换链（`VulkanPresentRenderPass`）

第 2 部分关注 HDR 通道，`VulkanSceneOpaquePass` 在那里录制绘制。两种级别的模式一样：渲染通道 + 帧缓冲 + `vkCmdBeginRenderPass`。

### 附件布局转换

渲染通道定义为每个附件写明 `initialLayout` 和 `finalLayout`。开始/结束通道时 Vulkan 会插入屏障。在通道之外把 HDR 拷到交换链，仍需要手工屏障——Spark 在色调映射和呈现通道里处理这些。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 用在哪里。

### 单独的 VulkanPresentRenderPass 类

**概念：** 渲染通道作为模板

**决策：** `VulkanPresentRenderPass` 只拥有交换链格式颜色（加可选深度）的 `VkRenderPass`

**原因：** 渲染通道的寿命长于单块帧缓冲。格式不变时，销毁交换链图像不必销毁通道对象。

**在 Spark 中：** `include/spark/render/present/VulkanPresentRenderPass.hpp`。

### 帧缓冲放在专门的类里

**概念：** 帧缓冲实例

**决策：** `VulkanPresentationFramebuffers` 为每个交换链图像视图创建一块帧缓冲

**原因：** 缩放时销毁帧缓冲，格式未变则可以复用渲染通道。

**在 Spark 中：** `VulkanPresentationFramebuffers::Create(device, renderPass, extent, colorImageViews, depthView)`。

### 场景几何走 HDR 通道

**概念：** 两级目标

**决策：** 场景绘制的目标是 HDR 颜色附件，不是交换链本身

**原因：** 线性光照、色调映射和 SSAO 需要浮点颜色。交换链往往是 `sRGB` 或 `UNORM`，不适合累加。

**在 Spark 中：** `RecordSceneCommandBuffer` 使用 `hdrTonemapPass.HdrRenderPass()` 和每飞帧一块的 HDR 帧缓冲。

### 每帧清除颜色和深度

**概念：** 加载与清除

**决策：** 向 `vkCmdBeginRenderPass` 传入两个 `VkClearValue`

**原因：** 避免上一帧残影，又不必用全屏四边形盖一遍。清除深度才能让三维网格正确遮挡。

**在 Spark 中：** `VulkanRenderer::RecordSceneCommandBuffer`——`clearColors[0]` 是颜色，`clearColors[1]` 是深度。

## 4. 实现走读

按顺序做。全书都在扩展同一套迷你引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章涉及的 Spark 文件

- `include/spark/render/present/VulkanPresentRenderPass.hpp`
- `include/spark/render/present/VulkanPresentationFramebuffers.hpp`
- `src/spark/render/core/VulkanRenderer.cpp` — `RecordSceneCommandBuffer`
- `include/spark/render/post/VulkanHdrTonemapPass.hpp`

### 步骤 1——呈现渲染通道 API

```cpp
// include/spark/render/present/VulkanPresentRenderPass.hpp
class VulkanPresentRenderPass {
public:
    VkRenderPass vkPass = VK_NULL_HANDLE;

    /** When depthFormat is VK_FORMAT_UNDEFINED, the pass is color-only (tonemap + UI). */
    void Create(VkDevice device, VkFormat swapchainImageFormat, VkFormat depthFormat = VK_FORMAT_UNDEFINED);
    void Destroy(VkDevice device) noexcept;
};
```

只把全屏三角形贴到交换链上的通道，深度是可选的。

### 步骤 2——帧缓冲创建签名

```cpp
// include/spark/render/present/VulkanPresentationFramebuffers.hpp
class VulkanPresentationFramebuffers {
public:
    Array<VkFramebuffer> buffers;

    void Create(
            VkDevice device,
            VkRenderPass renderPass,
            VkExtent2D extent,
            const Array<VkImageView>& colorImageViews,
            VkImageView depthImageView = VK_NULL_HANDLE);
};
```

`buffers` 里的每一项对应一张交换链图像下标。

### 步骤 3——在命令缓冲里开始渲染通道

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 247–269, abbreviated)
    VkClearValue clearColors[2]{};
    clearColors[0].color = { {0.0F, 0.0F, 0.0F, 1.0F} };
    clearColors[1].depthStencil = {1.0F, 0};

    VkRenderPassBeginInfo renderPassBeginInfo{};
    renderPassBeginInfo.sType = VK_STRUCTURE_TYPE_RENDER_PASS_BEGIN_INFO;
    renderPassBeginInfo.renderPass = hdrTonemapPass.HdrRenderPass();
    renderPassBeginInfo.framebuffer = hdrTonemapPass.Flight(frameIndex).framebuffer;
    renderPassBeginInfo.renderArea.offset = {0, 0};
    renderPassBeginInfo.renderArea.extent = presentSwapchain().extent;
    renderPassBeginInfo.clearValueCount = 2;
    renderPassBeginInfo.pClearValues = clearColors;

    vkCmdBeginRenderPass(commandBuffer, &renderPassBeginInfo, VK_SUBPASS_CONTENTS_INLINE);
```

场景的全部 `vkCmdDraw` 都发生在这次开始和对应的 `vkCmdEndRenderPass` **之间**。

### 步骤 4——创建管线时对齐格式

图形管线创建时带上一个**兼容的渲染通道**句柄。改 HDR 格式就要重建管线——这也是渲染通道要早创建、并保持稳定的原因。

### 步骤 5——心智模型图

```text
Swapchain image view[i] ──► Present framebuffer[i] ──► Present render pass (tonemap/UI)
HDR color view[frame]   ──► HDR framebuffer[frame]  ──► HDR render pass (scene draws)
Depth view[frame]       ──► attached to HDR FB
```

## 5. 与引擎其余部分的关系

**第 3** 章创建与 HDR 渲染通道兼容的图形管线。**第 7** 章在这里开始的通道内部发出绘制。**第 10** 部分在场景子通道结束之后加上后处理子通道。

第 1 部分给你交换链**图像**；本章把它们（或 HDR 等价物）绑进用于绘制的**帧缓冲**。

## 6. 陷阱与调试

- **渲染通道格式与图像视图格式不一致**——创建帧缓冲失败；检查 `VkFormat` 枚举是否相同。
- **在开始/结束之外绘制**——校验错误 `VUID-vkCmdDraw-renderPass-02684`。
- **帧缓冲下标用错**——呈现图像 2 却画到帧缓冲 0，画面会损坏。
- **通道里忘了深度附件**——深度测试被静默关掉，或校验抱怨图像布局。

## 7. 练习

1. 草拟一个通道的附件描述：一个颜色附件、一个深度附件。
2. 3 张交换链图像，再加每飞帧一块 HDR 缓冲，Spark 需要多少块帧缓冲？
3. 窗口缩放时 `RenderPassBeginInfo` 里哪些字段会变？
4. 读 Vulkan 规范里的 `initialLayout`——为什么 `UNDEFINED` 的图像第一次使用必须清除？

## 小结

渲染通道规定附件怎么用；帧缓冲把具体图像视图绑到那份模板上。Spark 每帧开始一次 HDR 渲染通道，清除颜色和深度，再录制场景绘制。先掌握开始/结束，再去操心着色器细节。

---

下一章：[图形管线基础](03-graphics-pipeline-chi.md)。
