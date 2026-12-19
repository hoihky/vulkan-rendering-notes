# 帧同步

> **同步动手里程碑：** 你能画出获取 → 等待 → 录制 → 提交 → 呈现，并说明 Afire 的两帧在飞。

**你将学会：**

- 用栅栏等待 GPU 完成，再复用 CPU 写下的数据。
- 用信号量同步获取、渲染和呈现队列上的操作。
- 实现双缓冲的在飞帧，既不撕裂，也不出验证错误。

## 1. 我们要解决的问题

CPU 录制命令**比** GPU 执行它们**更快**。显示器还在显示**上一批**帧时，你已经在写下一帧。没有同步，你就会：

- 在 GPU 还在读的时候复用 uniform 缓冲（变换闪烁）。
- 呈现一张还在被写的图像（撕裂）。
- 提交的工作引用了另一帧拥有的交换链图像。

这一章完成**第 I 部分**：之后，Afire 每一帧都能用正确的 Vulkan 同步清屏或渲染到交换链。第 II 部分的一切，都是在同一副同步骨架里加绘制。

### 为什么要有同步（现实类比）

想象工厂里有两个工人：

- **CPU 工人**把指令写在夹板上（命令缓冲 + uniform 数据）。
- **GPU 工人**读夹板并上色（执行绘制）。

如果 CPU 在 **GPU 还在读的时候**擦掉并重写夹板，画出来的颜色就是错的——变换闪烁、纹理损坏、崩溃。

**栅栏**让 CPU 能问：“GPU，第 2 号活干完了吗？”
**信号量**让 GPU 自己协调：“获取完成 → 现在可以渲染 → 渲染完成 → 现在可以呈现。”

没有同步，Vulkan 验证层会尖叫。同步做错了，你会得到**海森堡 bug**——在一块 GPU 上能跑，换一块就失败。

### 两帧在飞 —— 简单说明

Afire 使用 **2 帧在飞**（`kMaxFramesInFlight = 2`）：

```text
CPU frame A: writes UBO slot 0, submits work using slot 0
CPU frame B: writes UBO slot 1, submits work using slot 1  (while GPU still on A)
CPU frame C: must WAIT for slot 0 fence before overwriting slot 0 again
```

每帧的 CPU 数据需要**两份**拷贝（uniform 缓冲、按 `frameIndex % 2` 索引的描述符集）。GPU 可能还在读槽 0，同时 CPU 在准备槽 1——这是有意的并行。

**初学者的错误：** 一块 UBO，每帧覆写、也不等待——相机矩阵会在当前帧和上一帧之间闪。

### 每帧三个信号量（概念上）

```text
imageAvailableSemaphore  — swapchain image ready to render into
renderFinishedSemaphore  — rendering done, safe to present
(acquire/present pair per swapchain image in Afire)
```

CPU 在获取发出 `imageAvailable` 之后录制命令。呈现要等 `renderFinished`，才把图像显示出来。

## 1b. 概念深挖 —— 没有竞争的 CPU–GPU 并行

### 两条必须安全会合的时间线

CPU 可以在 GPU 还在执行第 *N* 帧时录制第 *N+1* 帧。这段重叠是想要的——它把 16 ms 的预算填满——但前提是你从不复用 GPU 还在读的资源。Afire 使用**两帧在飞**（`kMaxFramesInFlight = 2`）：两个栅栏槽、两个 `imageAvailable` 信号量，以及后面几部分里按飞行帧索引的 uniform 和描述符。

**栅栏**把 CPU 和 GPU 完成同步起来：`WaitForCurrentFrameFence` 阻塞到标了这个槽的提交结束，然后在再次录制之前 `ResetCurrentFrameFence`。栅栏创建时是**已发出信号**的，这样第一帧的等待不会死锁。**信号量**同步 GPU 阶段：获取发出 `imageAvailable`，提交等待它并发出 `renderFinished[imageIndex]`，呈现等待 `renderFinished`。信号量从不阻塞 CPU——它们把队列操作串起来。

交换链图像数量常常和在飞帧数不同（三张图像，两个在飞槽）。因此 Afire 用**获取到的图像索引**而不是 `currentFrame` 来索引 `renderFinishedSemaphores`，这样即使图像数 ≠ 2，呈现也始终等待正确的完成信号。

### 每帧的同步原语

```text
CPU                          GPU (graphics queue)              GPU (present)
───                          ────────────────────              ─────────────
WaitForCurrentFrameFence
AcquireNextImage ───────────► imageAvailable signaled
ResetFence
Record + Submit ────────────► wait imageAvailable
                              execute render pass
                              signal renderFinished[i]
Present ─────────────────────────────────────────────────────► wait renderFinished[i]
                                                               show image i
AdvanceFrame (currentFrame ^= 1)
```

| 原语 | CPU 会阻塞吗？ | Afire 数组按什么索引 |
|-----------|-------------|------------------------|
| `inFlightFences` | 会（`vkWaitForFences`） | `currentFrame`（0..1） |
| `imageAvailableSemaphores` | 不会 | `currentFrame` |
| `renderFinishedSemaphores` | 不会 | `imageIndex`（交换链图像） |

### 创建按飞行帧的栅栏（已发出信号）和信号量

```cpp
// src/afire/render/core/VulkanFrameSync.cpp (lines 7–23)
void VulkanFrameSync::Create(VkDevice device) {
    imageAvailableSemaphores.Resize(kMaxFramesInFlight);
    inFlightFences.Resize(kMaxFramesInFlight);

    VkFenceCreateInfo fenceCreateInfo{};
    fenceCreateInfo.sType = VK_STRUCTURE_TYPE_FENCE_CREATE_INFO;
    fenceCreateInfo.flags = VK_FENCE_CREATE_SIGNALED_BIT;

    for (std::size_t i = 0; i < kMaxFramesInFlight; ++i) {
        vkCreateSemaphore(device, &semaphoreCreateInfo, nullptr, &imageAvailableSemaphores[i]);
        vkCreateFence(device, &fenceCreateInfo, nullptr, &inFlightFences[i]);
    }
}
```

### 提交 —— 等待获取，发出渲染完成，附上栅栏

```cpp
// src/afire/render/core/VulkanFrameSync.cpp (lines 127–146)
void VulkanFrameSync::SubmitFrame(
        VkQueue graphicsQueue,
        VkCommandBuffer commandBuffer,
        std::uint32_t imageIndex) const {
    VkSemaphore waitSemaphores[] = {imageAvailableSemaphores[currentFrame]};
    constexpr VkPipelineStageFlags waitStages[] = {VK_PIPELINE_STAGE_ALL_GRAPHICS_BIT};

    VkSubmitInfo submitInfo{};
    submitInfo.waitSemaphoreCount = 1;
    submitInfo.pWaitSemaphores = waitSemaphores;
    submitInfo.pWaitDstStageMask = waitStages;
    submitInfo.commandBufferCount = 1;
    submitInfo.pCommandBuffers = &commandBuffer;
    submitInfo.signalSemaphoreCount = 1;
    submitInfo.pSignalSemaphores = &renderFinishedSemaphores[imageIndex];

    vkQueueSubmit(graphicsQueue, 1, &submitInfo, inFlightFences[currentFrame]);
}
```

### 呈现 —— 等待这张图像的渲染完成信号量

```cpp
// src/afire/render/core/VulkanFrameSync.cpp (lines 153–164)
VkResult VulkanFrameSync::PresentFrame(
        VkQueue presentQueue,
        VkSwapchainKHR swapchain,
        std::uint32_t imageIndex) const {
    VkPresentInfoKHR presentInfo{};
    presentInfo.waitSemaphoreCount = 1;
    presentInfo.pWaitSemaphores = &renderFinishedSemaphores[imageIndex];
    presentInfo.swapchainCount = 1;
    presentInfo.pSwapchains = &swapchain;
    presentInfo.pImageIndices = &imageIndex;
    return vkQueuePresentKHR(presentQueue, &presentInfo);
}
```

### `DrawFrame` 编排这一串

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 433–437, abbreviated)
void VulkanRenderer::DrawFrame() {
    if (framebufferResized) {
        RecreateSwapchain();
        return;
    }
    frameSync.WaitForCurrentFrameFence(device());
    // AcquireNextImage → WaitForSwapchainImageFence → ResetCurrentFrameFence
    // record → SubmitFrame → PresentFrame → AdvanceFrame
}
```

第 I 部分在这副骨架跑起来、没有验证同步错误时完成；第 II 部分在复位和提交之间插入绘制调用，而不改变外层的栅栏 / 信号量编排。

## 2. 核心概念

### CPU–GPU 时间线

```text
Frame N (CPU):   write UBO → record CB → submit ───────────────►
Frame N (GPU):                    wait ... execute ... present ─►
Frame N+1 (CPU):                              write UBO → ...
```

在使用槽 `i` 的那次提交的栅栏发出信号之前，CPU 不能覆写 UBO 槽 `i`。

### 栅栏与信号量

| 原语 | CPU 等待？ | GPU 等待？ | Afire 用法 |
|-----------|------------|------------|-------------|
| `VkFence` | `vkWaitForFences` | 工作完成时发出信号 | 每个在飞帧一份 |
| `VkSemaphore` | 可选 | `vkQueueSubmit` / 呈现等待 | 获取 → 渲染 → 呈现 |

栅栏是 **CPU–GPU** 同步。信号量是队列操作之间的 **GPU–GPU** 同步。

### 在飞帧

Afire 使用 **`kMaxFramesInFlight = 2`**：GPU 还在做上一次提交时，CPU 可以并行录两份。帧数更多会增加延迟；一帧更容易调试，但每次呈现都会把 CPU 堵住。

### 交换链图像与帧索引

交换链可能有 **3 张图像**，而你只有 **2 帧在飞**。Afire 追踪：

- `currentFrame` —— 索引按飞行帧的栅栏和 `imageAvailable` 信号量
- `imageIndex` —— 这次提交获取到的是哪张交换链图像
- `renderFinishedSemaphores[imageIndex]` —— **每张交换链图像**一个信号量，给呈现等待用

这样在图像数 ≠ 在飞帧数时，不会给错误的呈现信号量发信号。

### 获取 → 提交 → 呈现

```text
vkAcquireNextImageKHR → imageAvailable semaphore
vkQueueSubmit         → wait imageAvailable, signal renderFinished[imageIndex], signal fence
vkQueuePresentKHR     → wait renderFinished[imageIndex]
```

获取或呈现返回 `OUT_OF_DATE` 时，触发交换链重建（第 8 章）。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 在哪里落实。

### VulkanFrameSync 拥有全部同步对象

**对应概念：** 栅栏与信号量

**决策：** 专门的类；渲染器调用 `WaitForCurrentFrameFence`、`SubmitFrame`、`PresentFrame`

**原因：** `DrawFrame` 已经很长——把同步隔开，避免在各个示例里复制粘贴出错。

**在 Afire 里：** `include/afire/render/core/VulkanFrameSync.hpp`。

### 栅栏创建时已发出信号

**对应概念：** 在飞帧

**决策：** 创建时带 `VK_FENCE_CREATE_SIGNALED_BIT`

**原因：** 否则第一帧的 `WaitForFences` 会永远阻塞——没有先前的提交给这个栅栏发过信号。

**在 Afire 里：** `VulkanFrameSync::Create` —— 栅栏创建信息的标志。

### 每张交换链图像一份 imagesInFlight

**对应概念：** 交换链图像与帧索引

**决策：** 写入获取到的图像之前先 `WaitForSwapchainImageFence`

**原因：** 同一张交换链图像不能在 GPU 还在用它做更早的提交时被获取两次。

**在 Afire 里：** `VulkanFrameSync::TrackSwapchainImageInFlight`。

### 等待之后、录制之前复位栅栏

**对应概念：** CPU–GPU 时间线

**决策：** 等待之后、命令缓冲录制之前 `ResetCurrentFrameFence`

**原因：** 下一次提交到同一个槽，需要一个未发出信号的栅栏挂到 `vkQueueSubmit` 上。

**在 Afire 里：** `VulkanRenderer::DrawFrame` —— 在上传之后、`vkResetCommandBuffer` 之前。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Afire 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/render/core/VulkanFrameSync.hpp`
- `src/afire/render/core/VulkanFrameSync.cpp`
- `src/afire/render/core/VulkanRenderer.cpp` —— `DrawFrame`

### 第 1 步 —— 创建按飞行帧的同步

```cpp
// VulkanFrameSync.cpp (lines 7–23)
void VulkanFrameSync::Create(VkDevice device) {
    imageAvailableSemaphores.Resize(kMaxFramesInFlight);
    inFlightFences.Resize(kMaxFramesInFlight);

    VkSemaphoreCreateInfo semaphoreCreateInfo{};
    semaphoreCreateInfo.sType = VK_STRUCTURE_TYPE_SEMAPHORE_CREATE_INFO;

    VkFenceCreateInfo fenceCreateInfo{};
    fenceCreateInfo.sType = VK_STRUCTURE_TYPE_FENCE_CREATE_INFO;
    fenceCreateInfo.flags = VK_FENCE_CREATE_SIGNALED_BIT;

    for (std::size_t i = 0; i < kMaxFramesInFlight; ++i) {
        vkCreateSemaphore(device, &semaphoreCreateInfo, nullptr, &imageAvailableSemaphores[i]);
        vkCreateFence(device, &fenceCreateInfo, nullptr, &inFlightFences[i]);
    }
}
```

### 第 2 步 —— 按交换链重建信号量

交换链图像数量变化时，重建 `renderFinishedSemaphores` 和 `imagesInFlight`：

```cpp
void VulkanFrameSync::RecreateSwapchainSync(VkDevice device, std::size_t swapchainImageCount) {
    DestroySwapchainSync(device);
    renderFinishedSemaphores.Resize(swapchainImageCount);
    // create one semaphore per image ...
    imagesInFlight.Resize(swapchainImageCount);
    for (auto& fence : imagesInFlight) {
        fence = VK_NULL_HANDLE;
    }
}
```

### 第 3 步 —— DrawFrame 的同步序列

```cpp
// VulkanRenderer.cpp (lines 398–426, 451–471, abbreviated)
void VulkanRenderer::DrawFrame() {
    if (framebufferResized) {
        RecreateSwapchain();
        return;
    }

    frameSync.WaitForCurrentFrameFence(device());

    std::uint32_t imageIndex = 0;
    const VkResult acquireResult =
            frameSync.AcquireNextImage(device(), presentSwapchain().khr, imageIndex);

    if (acquireResult == VK_ERROR_OUT_OF_DATE_KHR) {
        RecreateSwapchain();
        return;
    }

    frameSync.WaitForSwapchainImageFence(device(), imageIndex);
    frameSync.TrackSwapchainImageInFlight(imageIndex);

  frameSync.ResetCurrentFrameFence(device());

    // record command buffer ...

    frameSync.SubmitFrame(graphicsQueue(), commandBuffers[imageIndex], imageIndex);

    const VkResult presentResult =
            frameSync.PresentFrame(presentQueue(), presentSwapchain().khr, imageIndex);

    if (presentResult == VK_ERROR_OUT_OF_DATE_KHR || presentResult == VK_SUBOPTIMAL_KHR) {
        RecreateSwapchain();
    }

    frameSync.AdvanceFrame();
}
```

### 第 4 步 —— 提交与呈现的辅助函数

```cpp
// VulkanFrameSync.cpp — SubmitFrame (lines 127–146)
void VulkanFrameSync::SubmitFrame(
        VkQueue graphicsQueue,
        VkCommandBuffer commandBuffer,
        std::uint32_t imageIndex) const {
    VkSemaphore waitSemaphores[] = {imageAvailableSemaphores[currentFrame]};
    constexpr VkPipelineStageFlags waitStages[] = {VK_PIPELINE_STAGE_ALL_GRAPHICS_BIT};

    VkSubmitInfo submitInfo{};
    submitInfo.waitSemaphoreCount = 1;
    submitInfo.pWaitSemaphores = waitSemaphores;
    submitInfo.pWaitDstStageMask = waitStages;
    submitInfo.commandBufferCount = 1;
    submitInfo.pCommandBuffers = &commandBuffer;
    submitInfo.signalSemaphoreCount = 1;
    submitInfo.pSignalSemaphores = &renderFinishedSemaphores[imageIndex];

    vkQueueSubmit(graphicsQueue, 1, &submitInfo, inFlightFences[currentFrame]);
}

// PresentFrame (lines 153–165)
VkResult VulkanFrameSync::PresentFrame(
        VkQueue presentQueue,
        VkSwapchainKHR swapchain,
        std::uint32_t imageIndex) const {
    VkPresentInfoKHR presentInfo{};
    presentInfo.waitSemaphoreCount = 1;
    presentInfo.pWaitSemaphores = &renderFinishedSemaphores[imageIndex];
    presentInfo.swapchainCount = 1;
    presentInfo.pSwapchains = &swapchain;
    presentInfo.pImageIndices = &imageIndex;
    return vkQueuePresentKHR(presentQueue, &presentInfo);
}
```

### 第 5 步 —— 第 I 部分里程碑检查

跑 AfireDemo。改变大小、最小化、恢复。控制台里没有验证同步错误，就说明你的骨架和 Afire 一致。第 II 部分会在 `RecordSceneCommandBuffer` 里加绘制调用，而不改变这层外同步。

## 5. 它和引擎其余部分如何衔接

第 **II** 部分在复位和提交之间录制绘制命令。第 **IV** 部分在 `WaitForCurrentFrameFence` 之后写 uniform 缓冲。第 **XVI** 部分可能会加三缓冲和异步计算队列——词汇仍然是同一套栅栏和信号量。

记住获取 / 提交 / 呈现这张图；每个 Vulkan 引擎面试都会出现它。

## 6. 易错点与调试

- **栅栏创建时没有发出信号** —— 第一帧在 `WaitForFences` 里死锁。
- **等待之前就复位栅栏** —— CPU 和 GPU 竞争；始终先等再复位。
- **呈现不等待 renderFinished** —— 闪烁，或 `VUID-VkPresentInfoKHR-pImageIndices-01430`。
- **栅栏发出信号之前就复用 UBO** —— 经典的变换闪烁；把缓冲索引绑到 `currentFrame`。
- **忽视 OUT_OF_DATE** —— 获取失败的无限循环；调用 `RecreateSwapchain`。

## 7. 练习

1. 在正在跑的 Afire 构建里数栅栏、信号量和命令缓冲——再乘以在飞帧数。
2. 临时去掉呈现等待的信号量（看完立刻改回来！）——描述你看到什么。
3. 如果你的 GPU 两种呈现模式都报告了，比较 FIFO 和 MAILBOX 的 FPS。
4. 为两帧在飞、三张交换链图像画一张时间线图。

## 小结

帧同步把 CPU 录制接到 GPU 执行和显示上：栅栏把守按飞行帧的数据，信号量把获取 → 渲染 → 呈现串起来。Afire 的 `VulkanFrameSync` 实现了 `DrawFrame` 每一帧都用的这个模式——这套骨架带着清屏或空通道稳定跑起来，**第 I 部分就完成了**。

---

下一章：[第 II 部分 —— 基础渲染管线](../part-02-basic-pipeline/index-chi.md)。
