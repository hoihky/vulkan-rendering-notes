# 交换链与呈现

> **同步动手里程碑：** 你理解交换链图像数量、surface 格式的选择、呈现模式，以及 Spark 怎样创建图像视图。

**你将学会：**

- 查询一块 surface 的交换链能力。
- 选择格式、呈现模式和范围。
- 为每张交换链图像创建 `VkSwapchainKHR` 和 `VkImageView`。

## 1. 我们要解决的问题

GPU 渲染进**离屏图像**。**交换链**是呈现引擎拿到屏幕上显示的一队图像——通常是双缓冲或三缓冲。你获取一张图像，渲染进去，再把它呈现出来。

创建交换链，是窗口像素尺寸、显示器刷新率和 GPU 能力交汇的地方。范围错了，图像会被拉变形；选 `FIFO` 还是 `MAILBOX`，是在用延迟换撕裂。这一章解释 Spark 在 `VulkanDeviceContext::CreateSwapchainImages` 里的选择。

### 为什么不能直接画到显示器上

GPU 渲染进**内存里的图像**（`VkImage`）。显示器每一帧显示的是**另一张**图像，归操作系统合成器所有。**交换链**是 Vulkan 的桥：

```text
Your app renders → swapchain image N  →  OS compositor  →  monitor pixel
```

通常你有 **2 或 3** 张交换链图像（“双缓冲”或“三缓冲”）：

```text
Image 0: GPU drawing frame 105
Image 1: monitor displaying frame 104
Image 2: waiting in queue
```

每一帧你**获取**一张图像（`vkAcquireNextImageKHR`），渲染进去，然后**呈现**它（`vkQueuePresentKHR`）。第 I 部分第 10 章加上栅栏和信号量，这样你永远不会画进显示器还在读的那张图像。

### 初学者词汇

| 术语 | 大白话 |
|------|-----------------|
| **范围（Extent）** | 以像素计的宽 × 高（与窗口客户区一致） |
| **格式（Format）** | 每个像素怎样存储（例如每通道 8 位 RGBA） |
| **呈现模式（Present mode）** | 垂直同步开或关，延迟与撕裂的取舍 |
| **图像视图（Image view）** | 对 `VkImage` 的带类型视图（渲染用的颜色附件） |
| **OUT_OF_DATE** | 交换链必须重建（窗口改了大小） |

### 每帧的交换链舞步（预告）

这本书剩下的部分，你每一帧都会用到它：

```text
1. vkAcquireNextImageKHR     → "give me an image index to draw into"
2. Record command buffer     → clear, draw, tonemap, UI
3. vkQueueSubmit             → GPU starts work
4. vkQueuePresentKHR         → "show this image on screen"
```

如果用户改变窗口大小，第 1 步可能返回 `VK_ERROR_OUT_OF_DATE_KHR`——销毁并重建交换链（第 XVI 部分讲生产环境里怎么处理）。

## 1b. 概念深挖 —— 把渲染目标接到显示器上

### 交换链是一环图像，不是帧缓冲

交换链是呈现引擎拥有的一池 `VkImage`，不是你的分配器拥有的。你从不对交换链图像单独 `vkDestroyImage`——交换链销毁时它们一起消失。每一帧你**获取**池中的一个索引，经 `VkImageView` 和帧缓冲渲染，再把这个索引**呈现**回合成器。

Spark 对每块物理设备查询一次 surface 能力，然后选择格式（有的话用 `B8G8R8A8` sRGB）、呈现模式（优先 `MAILBOX` 以降低延迟，否则回退到保证垂直同步的 `FIFO`）和范围（帧缓冲像素，夹在 `minImageExtent` / `maxImageExtent` 之间）。图像数量是 `minImageCount + 1`，驱动设了上限时再被 `maxImageCount` 封顶——通常得到双缓冲或三缓冲。

`imageUsage` 包含 `COLOR_ATTACHMENT | TRANSFER_SRC`，这样截图和录像可以直接读交换链，不必再做一个解析目标。图形队列族和呈现队列族不同时，`VK_SHARING_MODE_CONCURRENT` 让两个队列都能访问同一张图像——Spark 在 `CreateSwapchainImages` 里相应地设置族索引。

### 获取 → 渲染 → 呈现（图像索引）

```text
Swapchain images [0] [1] [2]
                    │
    vkAcquireNextImageKHR ──► imageIndex = 1
                    │
    record CB ──► framebuffer(imageView[1])
                    │
    vkQueueSubmit ──► vkQueuePresentKHR(imageIndex=1)
                    │
    compositor ──► monitor
```

| 选择 | Spark 辅助函数 | 典型结果 |
|--------|--------------|----------------|
| 格式 | `ChooseSwapSurfaceFormat` | `B8G8R8A8_SRGB` |
| 呈现模式 | `ChooseSwapPresentMode` | `MAILBOX` 或 `FIFO` |
| 范围 | `ChooseSwapExtent` | 夹紧后的 `glfwGetFramebufferSize` |
| 图像数量 | `minImageCount + 1` | 2–3 张图像 |

### 事先查询 surface 能力

```cpp
// src/spark/render/gpu/VulkanGpuSwapchain.cpp (lines 22–43)
SwapchainSupportDetails VulkanGpuSwapchain::QuerySwapchainSupport(
        VkPhysicalDevice physicalDevice,
        VkSurfaceKHR surface) {
    SwapchainSupportDetails details;
    vkGetPhysicalDeviceSurfaceCapabilitiesKHR(physicalDevice, surface, &details.capabilities);
    // ... enumerate formats and presentModes ...
    return details;
}
```

设备合适性（第 7 章）复用这次查询——格式或模式列表为空，就早点拒绝这块 GPU。

### 呈现模式偏好 —— 先 MAILBOX，再 FIFO

```cpp
// src/spark/render/gpu/VulkanGpuSwapchain.cpp (lines 56–63)
VkPresentModeKHR VulkanGpuSwapchain::ChooseSwapPresentMode(const Array<VkPresentModeKHR>& presentModes) {
    for (std::size_t i = 0; i < presentModes.GetSize(); ++i) {
        const VkPresentModeKHR presentMode = presentModes[i];
        if (presentMode == VK_PRESENT_MODE_MAILBOX_KHR) {
            return presentMode;
        }
    }
    return VK_PRESENT_MODE_FIFO_KHR;
}
```

### `vkCreateSwapchainKHR` —— 范围、用途、图像数量

```cpp
// src/spark/render/core/VulkanDeviceContext.cpp (lines 229–250)
void VulkanDeviceContext::CreateSwapchainImages() {
    const VulkanRendererGpu::SwapchainSupportDetails swapchainSupport =
            VulkanRendererGpu::QuerySwapchainSupport(physicalDevice, surface);
    const VkSurfaceFormatKHR surfaceFormat = VulkanRendererGpu::ChooseSwapSurfaceFormat(swapchainSupport.formats);
    const VkPresentModeKHR presentMode = VulkanRendererGpu::ChooseSwapPresentMode(swapchainSupport.presentModes);
    const VkExtent2D extent =
            VulkanRendererGpu::ChooseSwapExtent(swapchainSupport.capabilities, boundWindow->Handle());

    std::uint32_t imageCount = swapchainSupport.capabilities.minImageCount + 1;
    // clamp to maxImageCount ...

    VkSwapchainCreateInfoKHR swapchainCreateInfo{};
    swapchainCreateInfo.surface = surface;
    swapchainCreateInfo.minImageCount = imageCount;
    swapchainCreateInfo.imageFormat = surfaceFormat.format;
    swapchainCreateInfo.imageExtent = extent;
    swapchainCreateInfo.imageUsage = VK_IMAGE_USAGE_COLOR_ATTACHMENT_BIT | VK_IMAGE_USAGE_TRANSFER_SRC_BIT;
    vkCreateSwapchainKHR(device, &swapchainCreateInfo, nullptr, &swapchain.khr);
```

第 II 部分把这些图像视图挂到帧缓冲上；第 10 章在每一帧录制之前获取一个索引。

## 2. 核心概念

### 交换链支持查询

对每块物理设备加 surface，问：

| 查询 | 结果用来做什么 |
|-------|-----------------|
| `vkGetPhysicalDeviceSurfaceCapabilitiesKHR` | 最小 / 最大图像数、范围、变换 |
| `vkGetPhysicalDeviceSurfaceFormatsKHR` | 像素格式（例如 `B8G8R8A8_UNORM`） |
| `vkGetPhysicalDevicePresentModesKHR` | `FIFO`、`MAILBOX`、`IMMEDIATE` |

Spark 把这些包在 `VulkanGpuSwapchain::QuerySwapchainSupport` 里。

### 图像数量

至少用 `minImageCount + 1`（常常是三缓冲），如果驱动设了最大值，再夹到 `maxImageCount`：

```cpp
uint32_t imageCount = capabilities.minImageCount + 1;
```

图像更多，帧节奏更平滑，代价是显存。

### Surface 格式

有的话优先 `VK_FORMAT_B8G8R8A8_UNORM` 配 `VK_COLOR_SPACE_SRGB_NONLINEAR_KHR`——和常见显示器一致。HDR 格式在第 X 部分。

### 呈现模式

| 模式 | 行为 | 典型用途 |
|------|----------|-------------|
| `VK_PRESENT_MODE_FIFO_KHR` | 开垂直同步——等到垂直消隐 | 默认，不撕裂 |
| `VK_PRESENT_MODE_MAILBOX_KHR` | 三缓冲，支持时延迟低 | 支持时给游戏用 |
| `VK_PRESENT_MODE_IMMEDIATE_KHR` | 可能撕裂 | 只用于基准测试 |

Spark 的 `ChooseSwapPresentMode` 有 `MAILBOX` 就用它，否则用 `FIFO`。

### 范围

`swapchainExtent` 应当匹配当前帧缓冲尺寸，并夹在 `minImageExtent` / `maxImageExtent` 之间。特例：当 `currentExtent` 不是 `0xFFFFFFFF` 时，直接用它（有些平台把范围定死）。

### 图像视图

交换链给你的是 `VkImage` 句柄——在你创建**图像视图**（`VkImageView`）描述颜色切面和 mip 级别之前，它们不能直接绑成帧缓冲附件。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 在哪里落实。

### VulkanPresentationSwapchain 结构体

**对应概念：** 交换链支持查询

**决策：** 把 `khr`、`images`、`imageViews`、`imageFormat`、`extent` 放在一起

**原因：** 创建帧缓冲（第 II 部分）需要格式、视图和范围捆在一起；一个结构体避免状态对不上。

**在 Spark 里：** `include/spark/render/present/VulkanPresentationSwapchain.hpp`。

### 交换链图像带上 TRANSFER_SRC

**对应概念：** 图像数量 / 用途

**决策：** `imageUsage` 包含 `COLOR_ATTACHMENT | TRANSFER_SRC`

**原因：** 截图和录像可以从交换链回读，不必再做一个拷贝目标（见 `VulkanRenderer` 的捕获路径）。

**在 Spark 里：** `CreateSwapchainImages` —— `swapchainCreateInfo.imageUsage`。

### 队列族不同时用 CONCURRENT 共享

**对应概念：** 呈现模式 / 队列

**决策：** 图形 ≠ 呈现时，用 `VK_SHARING_MODE_CONCURRENT` 并带上两个族索引

**原因：** 交换链图像必须能被两个队列读取，而不必每一帧做显式所有权转移。

**在 Spark 里：** `CreateSwapchainImages` —— 共享模式分支。

### RecreateSwapchain 先等到空闲

**对应概念：** 尺寸变化时范围会变

**决策：** 尺寸变化时，销毁 / 创建之前先 `WaitDeviceIdle`

**原因：** 飞行中的帧可能仍引用旧的交换链图像；空闲等待比较粗，但学习阶段是对的。

**在 Spark 里：** `VulkanDeviceContext::RecreateSwapchain`。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Spark 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `src/spark/render/core/VulkanDeviceContext.cpp` —— `CreateSwapchainImages`、`RecreateSwapchain`
- `include/spark/render/present/VulkanPresentationSwapchain.hpp`
- `src/spark/render/gpu/VulkanGpuSwapchain.cpp` —— 格式 / 模式 / 范围辅助函数

### 第 1 步 —— 查询并选择参数

```cpp
// VulkanDeviceContext.cpp (lines 229–235)
void VulkanDeviceContext::CreateSwapchainImages() {
    const VulkanRendererGpu::SwapchainSupportDetails swapchainSupport =
            VulkanRendererGpu::QuerySwapchainSupport(physicalDevice, surface);
    const VkSurfaceFormatKHR surfaceFormat = VulkanRendererGpu::ChooseSwapSurfaceFormat(swapchainSupport.formats);
    const VkPresentModeKHR presentMode = VulkanRendererGpu::ChooseSwapPresentMode(swapchainSupport.presentModes);
    const VkExtent2D extent =
            VulkanRendererGpu::ChooseSwapExtent(swapchainSupport.capabilities, boundWindow->Handle());
```

把选中的格式、模式和范围打一次日志——换显示器或虚拟机时非常有用。

### 第 2 步 —— vkCreateSwapchainKHR

```cpp
    std::uint32_t imageCount = swapchainSupport.capabilities.minImageCount + 1;
    if (swapchainSupport.capabilities.maxImageCount > 0 && imageCount > swapchainSupport.capabilities.maxImageCount) {
        imageCount = swapchainSupport.capabilities.maxImageCount;
    }

    VkSwapchainCreateInfoKHR swapchainCreateInfo{};
    swapchainCreateInfo.sType = VK_STRUCTURE_TYPE_SWAPCHAIN_CREATE_INFO_KHR;
    swapchainCreateInfo.surface = surface;
    swapchainCreateInfo.minImageCount = imageCount;
    swapchainCreateInfo.imageFormat = surfaceFormat.format;
    swapchainCreateInfo.imageColorSpace = surfaceFormat.colorSpace;
    swapchainCreateInfo.imageExtent = extent;
    swapchainCreateInfo.imageArrayLayers = 1;
    swapchainCreateInfo.imageUsage = VK_IMAGE_USAGE_COLOR_ATTACHMENT_BIT | VK_IMAGE_USAGE_TRANSFER_SRC_BIT;
    // sharing mode, preTransform, compositeAlpha, presentMode, clipped ...
    vkCreateSwapchainKHR(device, &swapchainCreateInfo, nullptr, &swapchain.khr);
```

### 第 3 步 —— 取出图像并创建视图

```cpp
    vkGetSwapchainImagesKHR(device, swapchain.khr, &imageCount, nullptr);
    swapchain.images.Resize(static_cast<std::size_t>(imageCount));
    vkGetSwapchainImagesKHR(device, swapchain.khr, &imageCount, swapchain.images.GetData());

    swapchain.imageFormat = surfaceFormat.format;
    swapchain.extent = extent;

    for (std::size_t i = 0; i < swapchain.images.GetSize(); ++i) {
        VkImageViewCreateInfo imageViewCreateInfo{};
        imageViewCreateInfo.sType = VK_STRUCTURE_TYPE_IMAGE_VIEW_CREATE_INFO;
        imageViewCreateInfo.image = swapchain.images[i];
        imageViewCreateInfo.viewType = VK_IMAGE_VIEW_TYPE_2D;
        imageViewCreateInfo.format = swapchain.imageFormat;
        imageViewCreateInfo.subresourceRange.aspectMask = VK_IMAGE_ASPECT_COLOR_BIT;
        // mip/layer counts = 1
        vkCreateImageView(device, &imageViewCreateInfo, nullptr, &swapchain.imageViews[i]);
    }
```

第 II 部分把这些视图挂到渲染通道的帧缓冲上。

### 第 4 步 —— 尺寸变化时重建

```cpp
void VulkanDeviceContext::RecreateSwapchain() {
    int width = 0, height = 0;
    boundWindow->GetFramebufferSize(width, height);
    while (width == 0 || height == 0) {
        boundWindow->PollEvents();
        boundWindow->GetFramebufferSize(width, height);
    }
    WaitDeviceIdle();
    DestroySwapchain();
    CreateSwapchainImages();
}
```

最小化的窗口会报告零范围——转圈等到恢复，因为 Vulkan 不能创建尺寸为零的交换链。

### 第 5 步 —— 测试尺寸变化

跑 SparkDemo，拖窗口角，最小化再恢复。交换链重建不应当崩溃；第 I 部分里短暂闪一下可以接受。

## 5. 它和引擎其余部分如何衔接

第 **9** 章把交换链放进 `VulkanDeviceContext`，作为集中掌管 GPU 的地方。第 **10** 章每一帧获取交换链图像。第 **II** 部分创建**帧缓冲**，把交换链视图和一张深度图像配在一起。

交换链格式和范围会流进第 V 部分的投影矩阵——让它们能从同一个地方查到。

## 6. 易错点与调试

- **获取时 `OUT_OF_DATE`** —— 范围变了；重建交换链（第 10 章）。
- **范围用错（窗口尺寸对帧缓冲尺寸）** —— Retina 上输出发虚；用 `glfwGetFramebufferSize`。
- **没有传入旧交换链** —— 重建时设置 `oldSwapchain` 才能正确交接（Spark 在空闲销毁之后设成空——完全空闲时可以接受）。
- **到处用 IMMEDIATE 呈现** —— 生产环境会撕裂；优先 FIFO 或 MAILBOX。

## 7. 练习

1. 启动时打印呈现模式——你的 GPU 上有 MAILBOX 吗？
2. 把窗口拉成非标准宽高比——范围和帧缓冲像素一致吗？
3. 数交换链图像——是不是 min+1？
4. 读 Spark 里的 `ChooseSwapExtent` —— 它什么时候直接用 `currentExtent`？

## 小结

交换链把 Vulkan 渲染接到显示器上：查询支持，选择格式、模式和范围，创建图像和视图，尺寸变化时重建。Spark 把存储封在 `VulkanPresentationSwapchain` 里，并在逻辑设备创建之后由 `VulkanDeviceContext` 把它建出来。

---

下一章：[RenderDevice —— 集中掌管 GPU](09-device-context-chi.md)。
