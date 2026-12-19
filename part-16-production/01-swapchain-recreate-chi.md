# 重建交换链

> **跟着做的里程碑：** 游玩中拖动 ThreeDDemo 的窗口，没有校验错误，画面铺满新的范围。

**本节你会学到：**

- 处理获取和呈现返回的 `OUT_OF_DATE`，并且不泄漏。
- 按 Afire 的确定顺序重建依赖范围的资源。
- 用 `framebufferResized` 标志给缩放回调防抖。

## 1. 我们要解决的问题

正式应用要和**窗口缩放**相处很多年，不是启动时只遇一次。把交换链图像当成永生的，用户一拖角落就会刷校验信息，画面也会变黑。

**重建交换链**是一套规程：让 GPU 空闲，拆掉按旧范围分配的依赖，重建交换链，再重建管线和帧缓冲。Afire 在 `VulkanRenderer::RecreateSwapchain` 里把整条链做完。你会照着那份清单做，并接上同样的获取 / 呈现错误处理。

里程碑：校验层开着，拖动 ThreeDDemo 缩放 30 秒。零错误，松手后图像铺满客户区。

### 为什么缩放会把东西弄坏（入门）

交换链图像按**固定的宽和高**分配。拖动窗口一角时：

```text
Old swapchain: 1280×720 images
User resizes window to 1920×1080
Old images are wrong size → VK_ERROR_OUT_OF_DATE_KHR
```

你必须**销毁并重建**交换链，以及一切按旧范围分配的东西：

- 深度缓冲
- HDR 离屏目标
- 帧缓冲
- 依赖视口的管线（有时）
- 命令缓冲录制时的假设

Afire 把这些集中在 `VulkanRenderer::RecreateSwapchain`。缩放时**不要**重建 `VkInstance` 或 `VkDevice`，只动依赖交换链的资源。

### 安全重建清单

```text
1. vkDeviceWaitIdle (or wait fences) — GPU finished using old images
2. Destroy framebuffers, HDR targets, depth images tied to old extent
3. vkDestroySwapchainKHR
4. vkCreateSwapchainKHR with new extent from glfwGetFramebufferSize
5. Recreate image views, framebuffers, HDR flight targets
6. Recreate pipelines if render pass compatibility requires
7. Recreate per-image semaphores if image count changed
8. Resume normal DrawFrame loop
```

跳过第 1 步会出校验错误：还在往已销毁的图像上写。

## 1b. 概念深挖 — RecreateSwapchain 链

### 防抖后的缩放标志，再做完整重建

窗口回调设置 `framebufferResized`；`DrawFrame` 在获取之前把它消费掉：

```cpp
// src/afire/render/core/VulkanRenderer.cpp
void VulkanRenderer::NotifySwapchainResize() {
    framebufferResized = true;
}

void VulkanRenderer::DrawFrame() {
    if (framebufferResized) {
        framebufferResized = false;
        RecreateSwapchain();
        return;
    }
    // ...
    if (acquireResult == VK_ERROR_OUT_OF_DATE_KHR) {
        RecreateSwapchain();
        return;
    }
}
```

防抖避免拖动缩放时重建风暴。每帧最多重建一次。

### RecreateSwapchain 的确定拆除顺序

```cpp
void VulkanRenderer::RecreateSwapchain() {
    deviceContext.WaitDeviceIdle();
    frameCapture.FlushPendingCaptures(...);
    vkFreeCommandBuffers(...);
    CleanupSwapchain();
    deviceContext.RecreateSwapchain();
    frameCapture.RecreateSwapchainResources(...);
    CreateDepthResources();
    CreateRenderPass();
    RecreateHdrFlightTargets();
    scenePipeline.CreateGraphicsPipeline(...);
    CreateFramebuffers();
    frameSync.RecreateSwapchainSync(device(), presentSwapchain().images.GetSize());
}
```

缩放时**不要**销毁 `VkDevice` 或 `VkInstance`，只动依赖范围的资源。跳过 `WaitDeviceIdle` 会在写入已销毁图像时触发校验错误。

### OUT_OF_DATE 是正常情况，不是致命错误

获取和呈现都可能返回 `VK_ERROR_OUT_OF_DATE_KHR`。Afire 重建并跳过这一帧剩下的工作。下一帧会按新范围获取新图像。

## 2. 核心概念

### 交换链什么时候会过期

**交换链**是 `VkSurfaceKHR` 和显示合成器之间的契约：图像数量、格式、范围、呈现模式。下列情况会把它弄坏：

| 事件 | 结果 |
|-------|--------|
| 窗口缩放 / 最大化 | 范围不匹配 |
| 拖动分割条（编辑器） | 范围反复变化 |
| 显示缩放 / 换显示器 | 次优或过期 |
| 最小化（0×0） | 必须推迟重建 |

图像不再和表面匹配时，`vkAcquireNextImageKHR` 和 `vkQueuePresentKHR` 返回 `VK_ERROR_OUT_OF_DATE_KHR`。置之不理会带来校验错误、黑帧，或者在某些驱动上出现 `VK_ERROR_DEVICE_LOST`。

### RecreateSwapchain 规程

Afire 把重建集中在 `VulkanRenderer::RecreateSwapchain`：

```text
WaitDeviceIdle
  → free command buffers tied to old swapchain
  → CleanupSwapchain (framebuffers, depth, HDR flights, passes...)
  → deviceContext.RecreateSwapchain()
  → rebuild depth, render passes, HDR targets, pipelines, framebuffers
  → reallocate command buffers + swapchain sync + ImGui backend
```

重建之后**绝不要**按上一次的范围录制绘制。这一帧要跳过或重试。获取报告 `OUT_OF_DATE` 时，Afire 从 `DrawFrame` 提前返回。

### 零范围保护

最小化或隐藏的窗口常常报告 **0×0** 的帧缓冲尺寸。用零尺寸创建交换链图像既违反校验，也是白做功。

范围是零时，`VulkanDeviceContext::TryGetDrawableSize` 返回 `false`。推迟重建，并保持 `framebufferResized`，直到出现非零尺寸。0×0 期间跳过呈现，不要在紧循环里空转获取。

### 给缩放风暴防抖

拖窗口边缘时，每秒可能触发**几十次**缩放回调。每次回调都重建完整的 HDR、SSAO 和精灵管线，界面线程会卡住。

Afire 在 `NotifySwapchainResize`（GLFW 回调）里设置 `framebufferResized`，标志为真时**每个 DrawFrame 重建一次**，不在操作系统回调里直接重建。回调线程不能调用 `vkDeviceWaitIdle`。

第十三部分编辑器的停靠分割走的是同一条路径。视口缩放不是特例。

### SUBOPTIMAL 和 OUT_OF_DATE

`VK_SUBOPTIMAL_KHR` 表示图像仍可呈现，但并不理想（常常是合成器缩放变了）。Afire 把呈现时的 `SUBOPTIMAL` 当成待处理的缩放，安排到下一帧重建。

这和获取时硬性的 `OUT_OF_DATE` 不同。Afire 立刻调用 `RecreateSwapchain()` 并**返回**，不提交，避免按过期索引录制。

### 依赖资源清单

凡是尺寸跟 `swapchain.extent` 或交换链图像视图走的，都必须重建：

| 资源 | 原因 |
|----------|-----|
| 深度缓冲 | 像素尺寸要对上 |
| HDR 颜色目标 | 后期栈的分辨率 |
| 帧缓冲 | 附件尺寸 |
| 屏幕空间效果 | SSAO 噪声缓冲的范围 |
| 色调映射 / 界面管线 | 视口裁剪 |
| ImGui 显示尺寸 | 输入命中测试 |

漏掉一项，就会裁切图像、宽高比错误，或者校验报“图像范围不匹配”。

### 缩放复现矩阵

每个里程碑之前都跑一遍：

| 场景 | 通过标准 |
|----------|---------------|
| 慢速拖动（30 秒） | 无校验错误；松手后帧率稳定 |
| 快速最大化 | 只重建一次；图像铺满客户区 |
| 最小化 10 秒 | 不空转；没有 DEVICE_LOST |
| 移到另一台显示器 | 先 SUBOPTIMAL，然后稳定；宽高比正确 |
| 编辑器停靠分割 | 和窗口缩放标志走同一条路径 |

每次运行记下 `RecreateSwapchain` 的耗时。比基线高过 2 倍，说明不小心把整条管线都重建了。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### RecreateSwapchain 单一入口

**概念：** 交换链什么时候会过期

**决策：** 一个函数列出完整的依赖链。

**原因：** 散落的半截重建造成过演示 bug。以后加新的按范围分配的遍，只有这一处要审计。

**在 Afire 中：** `VulkanRenderer.cpp` 里的 `VulkanRenderer::RecreateSwapchain`。

### 销毁之前先 WaitDeviceIdle

**概念：** RecreateSwapchain 规程

**决策：** 第一行就是 `deviceContext.WaitDeviceIdle()`。

**原因：** 尚未结束的命令缓冲可能还引用交换链图像视图，先空闲再拆。

**在 Afire 中：** `VulkanRenderer::RecreateSwapchain` 第 97 行。

### framebufferResized 标志加 NotifySwapchainResize

**概念：** 给缩放风暴防抖

**决策：** 操作系统回调只设一个布尔值；GPU 工作留在渲染线程。

**原因：** 从 GLFW 回调里调用 `vkDeviceWaitIdle`，在某些驱动上会死锁。

**在 Afire 中：** `Engine.cpp` 的帧缓冲回调 → `renderer->NotifySwapchainResize()`。

### 交换链之后重建 HDR、后期和二维管线

**概念：** 依赖资源清单

**决策：** 在 `RecreateHdrFlightTargets` 之后重建管线。

**原因：** 渲染遍兼容性取决于范围和格式。管线不能随意跟着缩放。

**在 Afire 中：** `RecreateSwapchain` 第 118–133 行。

### 重建之前先 TryGetDrawableSize

**概念：** 零范围保护

**决策：** 查询可绘制尺寸；为零就推迟。

**原因：** 窗口最小化时不再刷校验信息。

**在 Afire 中：** `VulkanDeviceContext::TryGetDrawableSize`。

### 获取 OUT_OF_DATE 时提前返回

**概念：** SUBOPTIMAL 和 OUT_OF_DATE

**决策：** 获取硬失败时重建并返回，不提交。

**原因：** 避免对着过期的图像索引录制命令缓冲。

**在 Afire 中：** `VulkanRenderer::DrawFrame` 第 417–419 行。

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Afire 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/render/core/VulkanRenderer.cpp`
- `include/afire/render/core/VulkanDeviceContext.hpp`
- `src/Engine.cpp`

### 第 1 步 — 读完整的 RecreateSwapchain

沿着销毁 → 重建 → 管线清单走一遍。和你自己的引擎清单对比。超出第十部分之后，缺的遍补上。

*交换链重建链*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 96–133)
void VulkanRenderer::RecreateSwapchain() {
    deviceContext.WaitDeviceIdle();

    if (!commandBuffers.IsEmpty()) {
        vkFreeCommandBuffers(
                device(),
                commandPool,
                static_cast<std::uint32_t>(commandBuffers.GetSize()),
                commandBuffers.GetData());
        commandBuffers.Clear();
    }

    CleanupSwapchain();

    deviceContext.RecreateSwapchain();

    frameCapture.RecreateSwapchainResources(
            physicalDevice(), device(), presentSwapchain().imageFormat, presentSwapchain().extent);

    sceneDepthFormat = VulkanRendererGpu::FindDepthFormat(physicalDevice());
    CreateDepthResources();
    CreateRenderPass();
    screenSpaceEffectsPass.CreateRenderPass(device());
    RecreateHdrFlightTargets();
    screenSpaceEffectsPass.RecreateFlightTargets(
            physicalDevice(), device(), presentSwapchain().extent, sceneDepthFormat, VulkanFrameSync::kMaxFramesInFlight);
    scenePipeline.CreateGraphicsPipeline(
            device(), hdrTonemapPass.HdrRenderPass(), sceneDescriptors.Layout(), shaderLoader);
    screenUi.CreatePipelines(device(), presentRenderPass.vkPass);
    particlePass.CreateGraphicsPipeline(device(), hdrTonemapPass.HdrRenderPass());
    tilemapPass.CreateGraphicsPipeline(
            device(), hdrTonemapPass.HdrRenderPass(), sceneDescriptors.Layout(), shaderLoader);
    spritePass.CreateGraphicsPipeline(
            device(), hdrTonemapPass.HdrRenderPass(), sceneDescriptors.Layout(), shaderLoader);
    CreateFramebuffers();
    hdrTonemapPass.CreateTonemapPipeline(
            physicalDevice(), device(), presentRenderPass.vkPass, VulkanFrameSync::kMaxFramesInFlight, shaderLoader);
    screenSpaceEffectsPass.CreatePipeline(physicalDevice(), device(), VulkanFrameSync::kMaxFramesInFlight, shaderLoader);
```

注意函数后面还有描述符更新、命令缓冲重新分配、`frameSync.RecreateSwapchainSync` 和 `InitImGuiBackend`。

### 第 2 步 — 接上 GLFW 缩放回调

Afire 在 Engine 构造函数里设置回调。回调只设标志；GPU 工作发生在 DrawFrame。

*NotifySwapchainResize 和 DrawFrame 的缩放分支*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 394–402)
void VulkanRenderer::NotifySwapchainResize() {
    framebufferResized = true;
}

void VulkanRenderer::DrawFrame() {
    if (framebufferResized) {
        framebufferResized = false;
        RecreateSwapchain();
        return;
```

*注册 GLFW 帧缓冲缩放回调*

```cpp
// src/Engine.cpp (lines 110–112)
        window.SetFramebufferResizeCallback([this](int /*width*/, int /*height*/) {
            renderer->NotifySwapchainResize();
        });
```

### 第 3 步 — 处理获取时的 OUT_OF_DATE

看 DrawFrame 在等栅栏、回收队列之后如何提前退出：

*获取 OUT_OF_DATE → RecreateSwapchain*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 413–420)
    std::uint32_t imageIndex = 0;
    const VkResult acquireResult =
            frameSync.AcquireNextImage(device(), presentSwapchain().khr, imageIndex);

    if (acquireResult == VK_ERROR_OUT_OF_DATE_KHR) {
        RecreateSwapchain();
        return;
    }
```

### 第 4 步 — 处理呈现时的 SUBOPTIMAL / OUT_OF_DATE

呈现之后，Afire 把 `presentResult` 和 `framebufferResized` 放在一起检查：

*呈现结果处理*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 462–469)
    const VkResult presentResult =
            frameSync.PresentFrame(presentQueue(), presentSwapchain().khr, imageIndex);
    if (presentResult == VK_ERROR_OUT_OF_DATE_KHR || presentResult == VK_SUBOPTIMAL_KHR || framebufferResized) {
        framebufferResized = false;
        RecreateSwapchain();
    } else if (presentResult != VK_SUCCESS) {
        throw std::runtime_error("vkQueuePresentKHR failed");
    }
```

### 第 5 步 — 拖动缩放测 30 秒

跑 ThreeDDemo，窗口边缘慢拖、快拖都试。校验层应保持干净；松手后图像铺满客户区，不会因为过期视口留下黑边。

### 第 6 步 — 编辑器视口对齐

第十三部分的 SceneEditor3DDemo 嵌了一个视口。确认停靠面板分割时它调用的是同一个 `NotifySwapchainResize`。路径分叉是编辑器独有 bug 里很常见的一类。

### 第 7 步 — 记录重建耗时

调试构建里用 CPU 计时包住 `RecreateSwapchain`：

```cpp
LOG("RecreateSwapchain %ux%u took %.1f ms", w, h, ms);
```

开发笔记本上目标是 50 毫秒以内。更高的话，分别看 `WaitDeviceIdle` 和管线创建。

### 第 8 步 — 最小化 / 恢复测试

窗口图标化 5 秒再恢复。预期不崩溃，恢复时也不刷泄漏。如果重建在循环里打转，确认零范围保护会把工作推迟到可绘制尺寸回来。

## 5. 和引擎其余部分的关系

**第一部分**创建了最初的交换链；**第十部分**的 HDR 和**第十一部分**的二维合成都依赖范围。**第十三部分**的编辑器视口必须走这条路径。附录里的**生命周期**对比的是局部重建和完整关闭。

改完交换链之后跑时间演示（17）。它会把 HDR、SSAO 和阴影的重建一起练到。

## 6. 易错点与调试

- **重建时没有 WaitDeviceIdle** — 仍在飞行中的交换链图像视图被释放后使用。
- **忘了管线动态状态里的静态视口** — 重建之后每帧都要设裁剪矩形。
- **按旧范围录制** — 相机宽高比会错一帧；核对 `pendingScene` 的视口字段。
- **在 GLFW 回调里重建** — 某些平台上有和驱动死锁的风险。
- **忘了 ImGui 的显示尺寸** — 缩放之后命中框会漂，直到 `DisplaySize` 更新。
- **缩放矩阵里漏了编辑器停靠** — 第十三部分分支里一类只出在视口上的 bug。
- **每一帧都因为 SUBOPTIMAL 循环重建** — 要防抖；Afire 在每帧开始时只安排一次。

## 7. 练习

1. 跑完整的缩放复现矩阵，把通过 / 失败表附到 PR 上。
2. 记录慢速拖动和最大化时的 `RecreateSwapchain` 毫秒数，解释差值从哪来。
3. 缩放之后抓一帧 RenderDoc，确认裁剪矩形等于新范围。
4. 把窗口移到第二台显示器，强制出现 `OUT_OF_DATE`，写明 SUBOPTIMAL 和 OUT_OF_DATE 的行为差别。
5. 列出你的分支里每一个依赖 `swapchain.extent` 的资源，确认它们都出现在 `RecreateSwapchain` 里。

## 小结

重建交换链会让 GPU 空闲，重建交换链的依赖，并重建 HDR、后期和二维管线。Afire 用 `framebufferResized` 给缩放防抖，并在获取和呈现时处理 `OUT_OF_DATE`。

---

下一章：[GPU 显存策略](02-memory-chi.md)。
