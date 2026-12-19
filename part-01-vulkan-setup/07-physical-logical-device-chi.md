# 物理设备与逻辑设备

> **同步动手里程碑：** 你能说明 Afire 怎样挑选 GPU、怎样找到队列族，以及怎样用交换链扩展创建逻辑设备。

**你将学会：**

- 枚举物理设备，并测试它是否适合呈现。
- 找到图形队列族和呈现队列族的索引。
- 用必需扩展创建 `VkDevice`，并取出队列。

## 1. 我们要解决的问题

一台机器可能有**多块 GPU**——集成的、独立的、软件光栅器。Vulkan 把每一块都暴露成 `VkPhysicalDevice`。你必须挑一块既能**绘制**、又能**呈现到你窗口的 surface** 的，然后创建一个**逻辑设备**（`VkDevice`），打开你需要的队列。

这一章是从实例级启动跨到设备级资源的桥。没有逻辑设备，你就不能创建交换链、缓冲或管线。

### 给完全的初学者讲 GPU 和队列

你的电脑可能有**不止一块 GPU**：

- **集成 GPU** —— 与 CPU 共享内存（笔记本省电）。
- **独立 GPU** —— 专用显卡（游戏 PC）。
- **软件光栅器** —— CPU 模拟（慢，用来测试）。

Vulkan 把每一块都列成 `VkPhysicalDevice`。你**查询**它们——在创建 `VkDevice` 之前，你并没有“打开”它们。

GPU 暴露**队列**——工作真正跑在上面的提交队列：

```text
Graphics queue  → vkCmdDraw, render passes, compute shaders tied to graphics
Present queue   → vkQueuePresentKHR (show image on monitor)
```

两者常常落在**同一个队列族**（同一个索引）。Afire 用 `vkGetPhysicalDeviceSurfaceSupportKHR` 确认选中的族能呈现到你的 GLFW 窗口。

**Afire 逐步做的事：**

1. `vkEnumeratePhysicalDevices` —— 列出所有 GPU。
2. 给每块 GPU 打分（优先独立显卡，必须支持必需扩展）。
3. 挑出最好的 `VkPhysicalDevice`。
4. 找到带 `VK_QUEUE_GRAPHICS_BIT` 的队列族索引。
5. 确认这个族能呈现到该 surface。
6. `vkCreateDevice`，并启用 `VK_KHR_swapchain` 扩展。
7. `vkGetDeviceQueue` —— 存下图形队列和呈现队列的句柄。

第 6 步成功之前，你不能创建交换链。交换链存在之前，你不能画到屏幕上。

## 1b. 概念深挖 —— 挑选并打开一块 GPU

### 物理设备用来查询，逻辑设备用来拥有

Vulkan 故意把 GPU 访问拆成两个句柄。`VkPhysicalDevice` 是**只读**的：你查询属性、内存堆、队列族和 surface 能力，但从不销毁它。`VkDevice` 是你的**逻辑** GPU——传给 `vkCreateBuffer`、`vkCreateSwapchainKHR` 和 `vkQueueSubmit` 的那个句柄。一块物理设备在一个进程里通常只打开一次；Afire 打开第一块通过 `IsDeviceSuitable` 的设备。

“合适”比“支持 Vulkan”更严。Afire 要求窗口 surface 上图形队列族**和**呈现队列族都齐全，交换链格式和呈现模式列表非空，并且 `VK_KHR_swapchain` 要在**设备**扩展这一层（只有实例扩展不够）。在 Apple 上，为了符合 MoltenVK，还必须有 `VK_KHR_portability_subset`。

队列族索引驱动逻辑设备的创建：图形和呈现共用一个族时，一份 `VkDeviceQueueCreateInfo` 就够了；两者不同时（有些笔记本），Afire 提交两份创建信息，并在稍后的交换链上使用 `VK_SHARING_MODE_CONCURRENT`，这样两个队列都能碰同一张图像，而不必每一帧都做显式的所有权转移。

### 从枚举到打开设备

```text
vkEnumeratePhysicalDevices
        │
        ▼
for each VkPhysicalDevice:
        IsDeviceSuitable? ──no──► try next
        │
       yes
        ▼
FindQueueFamilies (graphics + present indices)
        ▼
vkCreateDevice + VK_KHR_swapchain
        ▼
vkGetDeviceQueue(graphics) , vkGetDeviceQueue(present)
```

| 检查 | 为什么要紧 |
|-------|----------------|
| `VK_QUEUE_GRAPHICS_BIT` | 渲染通道和绘制 |
| Surface 呈现支持 | `vkQueuePresentKHR` 的目标 |
| 交换链格式 / 模式 | `vkCreateSwapchainKHR` 的输入 |
| `VK_KHR_swapchain` 扩展 | 呈现用的函数指针 |

### 搜索队列族 —— 图形和呈现在同一轮循环里

```cpp
// src/afire/render/gpu/VulkanGpuPhysicalDevice.cpp (lines 21–35)
    for (std::uint32_t i = 0; i < count; ++i) {
        if (props[i].queueFlags & VK_QUEUE_GRAPHICS_BIT) {
            indices.graphicsFamily = i;
            indices.hasGraphicsFamily = true;
        }
        VkBool32 presentSupport = VK_FALSE;
        vkGetPhysicalDeviceSurfaceSupportKHR(physicalDevice, i, surface, &presentSupport);
        if (presentSupport) {
            indices.presentFamily = i;
            indices.hasPresentFamily = true;
        }
        if (indices.Complete()) {
            break;
        }
    }
```

### 合适性把队列和交换链支持绑在一起

```cpp
// src/afire/render/gpu/VulkanGpuPhysicalDevice.cpp (lines 55–72)
bool VulkanGpuPhysicalDevice::IsDeviceSuitable(VkPhysicalDevice physicalDevice, VkSurfaceKHR surface) {
    const QueueFamilyIndices queueFamilies = FindQueueFamilies(physicalDevice, surface);
    if (!queueFamilies.Complete()) {
        return false;
    }
    const SwapchainSupportDetails swapchainSupport = VulkanGpuSwapchain::QuerySwapchainSupport(physicalDevice, surface);
    if (swapchainSupport.formats.IsEmpty() || swapchainSupport.presentModes.IsEmpty()) {
        return false;
    }
    if (!DeviceExtensionSupported(physicalDevice, VK_KHR_SWAPCHAIN_EXTENSION_NAME)) {
        return false;
    }
    return true;
}
```

### 逻辑设备 —— 一份或两份队列创建信息

```cpp
// src/afire/render/core/VulkanDeviceContext.cpp (lines 164–187)
void VulkanDeviceContext::CreateLogicalDevice() {
    Array<VkDeviceQueueCreateInfo> queueCreateInfos;
    constexpr float queuePriority = 1.0F;
    if (queueFamilies.graphicsFamily == queueFamilies.presentFamily) {
        VkDeviceQueueCreateInfo queueCreateInfo{};
        queueCreateInfo.sType = VK_STRUCTURE_TYPE_DEVICE_QUEUE_CREATE_INFO;
        queueCreateInfo.queueFamilyIndex = queueFamilies.graphicsFamily;
        queueCreateInfo.queueCount = 1;
        queueCreateInfo.pQueuePriorities = &queuePriority;
        queueCreateInfos.PushBack(queueCreateInfo);
    } else {
        // separate qGraphics and qPresent create infos ...
    }
```

`vkCreateDevice` 之后，Afire 把两个队列句柄都存下来——获取和提交用图形队列；族不同时，呈现可能用另一条队列。

## 2. 核心概念

### 物理设备与逻辑设备

| 句柄 | 角色 |
|--------|------|
| `VkPhysicalDevice` | 只查询——属性、内存堆、队列族 |
| `VkDevice` | 创建资源、提交工作、拥有队列 |

你从不销毁物理设备——实例销毁时它就消失了。逻辑设备**要**用 `vkDestroyDevice` 销毁。

### 队列族

GPU 暴露一条或多条**队列**，分成族。每个族支持一部分操作（`VK_QUEUE_GRAPHICS_BIT`、`VK_QUEUE_COMPUTE_BIT` 等）。

窗口渲染你需要：

1. 一个支持**图形**的族（绘制命令）。
2. 一个支持向你的 surface **呈现**的族（`vkGetPhysicalDeviceSurfaceSupportKHR`）。

它们可能是同一个索引（独立 GPU 上常见），也可能不同（有些笔记本）。

### 设备合适性

Afire 的 `IsDeviceSuitable` 检查：

- 图形队列族和呈现队列族都齐全
- 交换链格式和呈现模式非空
- 有 `VK_KHR_swapchain` 扩展
- 在 Apple 上：`VK_KHR_portability_subset`

生产引擎还会给显存、独立还是集成、光追特性打分。Afire 挑**第一块**合适的设备——学习时够用；以后你可以加上 GPU 偏好。

### 创建逻辑设备

`vkCreateDevice` 接收：

- 一份或两份 `VkDeviceQueueCreateInfo`（同一族 → 一份；不同 → 两份）
- 启用的设备扩展（`VK_KHR_swapchain`）
- 可选的启用层（验证，与实例呼应）
- `VkPhysicalDeviceFeatures` / 特性链（Afire 启用扩展动态状态）

创建之后：

```cpp
vkGetDeviceQueue(device, graphicsFamily, 0, &graphicsQueue);
vkGetDeviceQueue(device, presentFamily, 0, &presentQueue);
```

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 在哪里落实。

### 第一块合适的设备胜出

**对应概念：** 设备合适性

**决策：** 遍历枚举到的物理设备；第一块 `IsDeviceSuitable` 就停

**原因：** 开发机上通常只有一块 GPU，行为可预期；在你需要多 GPU 之前（第 XVI 部分），不必做复杂打分。

**在 Afire 里：** `VulkanDeviceContext::SelectPhysicalDevice`。

### 队列族辅助结构体

**对应概念：** 队列族

**决策：** 带 `Complete()` 谓词的 `QueueFamilyIndices`

**原因：** 把图形加呈现的检查集中起来；创建交换链时复用同一组索引。

**在 Afire 里：** `VulkanGpuPhysicalDevice.hpp` —— `FindQueueFamilies`。

### 交换链扩展在设备层就是必需的

**对应概念：** 逻辑设备创建

**决策：** 始终启用 `VK_KHR_SWAPCHAIN_EXTENSION_NAME`

**原因：** 没有它，即使实例创建成功，`vkCreateSwapchainKHR` 也不可用。

**在 Afire 里：** `VulkanDeviceContext::CreateLogicalDevice` —— `deviceExtensions` 数组。

### 族不同时复制队列创建信息

**对应概念：** 队列族

**决策：** 图形族 ≠ 呈现族时用两份 `VkDeviceQueueCreateInfo`

**原因：** Vulkan 要求对每个用到的族显式创建队列；交换链上的 `VK_SHARING_MODE_CONCURRENT` 稍后处理跨族图像。

**在 Afire 里：** `CreateLogicalDevice` 按 `graphicsFamily == presentFamily` 分支。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Afire 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/render/gpu/VulkanGpuPhysicalDevice.hpp`
- `src/afire/render/gpu/VulkanGpuPhysicalDevice.cpp`
- `src/afire/render/core/VulkanDeviceContext.cpp`

### 第 1 步 —— 枚举物理设备

```cpp
// VulkanDeviceContext.cpp (lines 140–159)
void VulkanDeviceContext::SelectPhysicalDevice() {
    std::uint32_t deviceCount = 0;
    vkEnumeratePhysicalDevices(instance, &deviceCount, nullptr);
    if (deviceCount == 0) {
        throw std::runtime_error("no Vulkan-capable GPU found");
    }

    Array<VkPhysicalDevice> devices;
    devices.Resize(static_cast<std::size_t>(deviceCount));
    vkEnumeratePhysicalDevices(instance, &deviceCount, devices.GetData());
    for (std::size_t di = 0; di < devices.GetSize(); ++di) {
        VkPhysicalDevice dev = devices[di];
        if (VulkanRendererGpu::IsDeviceSuitable(dev, surface)) {
            physicalDevice = dev;
            break;
        }
    }
    if (physicalDevice == VK_NULL_HANDLE) {
        throw std::runtime_error("no suitable Vulkan physical device");
    }

    queueFamilies = VulkanRendererGpu::FindQueueFamilies(physicalDevice, surface);
}
```

**同步动手：** 在一个草稿程序里用 `vkGetPhysicalDeviceProperties` 打出 `deviceCount` 和属性名。

### 第 2 步 —— 找到队列族

```cpp
// VulkanGpuPhysicalDevice.cpp (lines 21–35, abbreviated)
    for (std::uint32_t i = 0; i < count; ++i) {
        if (props[i].queueFlags & VK_QUEUE_GRAPHICS_BIT) {
            indices.graphicsFamily = i;
            indices.hasGraphicsFamily = true;
        }
        VkBool32 presentSupport = VK_FALSE;
        vkGetPhysicalDeviceSurfaceSupportKHR(physicalDevice, i, surface, &presentSupport);
        if (presentSupport) {
            indices.presentFamily = i;
            indices.hasPresentFamily = true;
        }
        if (indices.Complete()) {
            break;
        }
    }
```

### 第 3 步 —— 合适性，包括交换链

```cpp
// VulkanGpuPhysicalDevice.cpp (lines 55–72)
bool VulkanGpuPhysicalDevice::IsDeviceSuitable(VkPhysicalDevice physicalDevice, VkSurfaceKHR surface) {
    const QueueFamilyIndices queueFamilies = FindQueueFamilies(physicalDevice, surface);
    if (!queueFamilies.Complete()) {
        return false;
    }
    const SwapchainSupportDetails swapchainSupport = VulkanGpuSwapchain::QuerySwapchainSupport(physicalDevice, surface);
    if (swapchainSupport.formats.IsEmpty() || swapchainSupport.presentModes.IsEmpty()) {
        return false;
    }
    if (!DeviceExtensionSupported(physicalDevice, VK_KHR_SWAPCHAIN_EXTENSION_NAME)) {
        return false;
    }
    // Apple portability check ...
    return true;
}
```

### 第 4 步 —— 创建逻辑设备

```cpp
// VulkanDeviceContext.cpp (lines 164–226, structure)
void VulkanDeviceContext::CreateLogicalDevice() {
    // Build queueCreateInfos (one or two families)
    // Enable VK_KHR_SWAPCHAIN_EXTENSION_NAME
    // Optional validation layers on device
    vkCreateDevice(physicalDevice, &deviceCreateInfo, nullptr, &device);
    vkGetDeviceQueue(device, queueFamilies.graphicsFamily, 0, &graphicsQueue);
    vkGetDeviceQueue(device, queueFamilies.presentFamily, 0, &presentQueue);
}
```

Afire 还会串上 `VkPhysicalDeviceExtendedDynamicStateFeaturesEXT`，给后面几部分的管线状态留灵活性。

### 第 5 步 —— 核对队列

AfireDemo 跑起来之后，即使你还没看到绘制，也已经有一个有效的 `VkDevice`。在受支持的 GPU 上，设备创建过程中验证应当保持沉默。

## 5. 它和引擎其余部分如何衔接

第 **8** 章在这个设备上创建交换链，用的就是这里引入的 `queueFamilies` 和交换链支持查询。第 II 部分所有缓冲和图像的创建，都从 `VulkanDeviceContext` 取 `device`。

如果设备创建失败，先修合适性，再去调试交换链代码。

## 6. 易错点与调试

- **笔记本上没有合适的设备** —— 确认用的是独立 GPU；更新驱动；检查 surface 不是空。
- **忘了交换链扩展** —— `vkCreateSwapchainKHR` 入口点为空。
- **队列优先级都是 1.0** —— 教程里没问题；真正的引擎可能把异步计算的优先级放低。
- **选中了集成 GPU** —— 第一块合适的可能是核显；两块都在时，可以加上对独立显卡的偏好。

## 7. 练习

1. 在本地 Afire 构建里，选择之前打印所有物理设备的名字。
2. 在你的机器上，图形族和呈现族是同一个索引吗？
3. 在测试骨架里用 `vkGetPhysicalDeviceSurfaceFormatsKHR` 列出交换链格式。
4. 如果设备扩展里跳过 `VK_KHR_swapchain`，会发生什么？

## 小结

挑一块既能渲染又能呈现的物理设备，记下队列族索引，再创建一个带交换链支持的逻辑设备。Afire 把枚举和合适性包在 `VulkanGpuPhysicalDevice` 里，并在 `VulkanDeviceContext` 里排好创建顺序——实例和 surface 就绪之后，每个 Vulkan 应用都走这条路。

---

下一章：[交换链与呈现](08-swapchain-chi.md)。
