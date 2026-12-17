# Vulkan 实例与验证层

> **同步动手里程碑：** 你能说明 `VkInstance` 做什么、Spark 打开了哪些扩展，以及验证消息怎样到达控制台。

**你将学会：**

- 用应用信息和必需扩展创建 `VkInstance`。
- 在调试构建里启用 Khronos 验证层。
- 安装调试信使，把验证错误打印出来。

## 1. 我们要解决的问题

`VkInstance` 是每个 Vulkan 程序的**根句柄**。它加载函数指针、启用扩展和层，并且比单个设备活得更久。创建错了——缺了 surface 扩展、API 版本不对——下游就全都不能工作。

这一章只讲实例创建。你仍然不会画几何。里程碑是一个有效的实例，外加（在调试构建里）一个调试信使，后面几章你犯错时它会打出有用的错误。

### Vulkan 启动顺序：实例落在哪里

如果没用过 Vulkan，把它想成一叠自上而下创建的句柄：

```text
1. VkInstance        ← YOU ARE HERE (this chapter)
2. VkSurfaceKHR      (connection to OS window — next with GLFW)
3. VkPhysicalDevice  (pick a GPU)
4. VkDevice          (logical GPU handle)
5. VkSwapchainKHR    (images for the screen)
6. Buffers, pipelines, command buffers…
```

第 1 步没有有效实例，下面什么都不会工作。实例加载 Vulkan **加载器**的函数指针，登记你需要哪些**扩展**（窗口 surface 支持），并可选地启用**验证层**，你忘了屏障或用了已销毁的句柄时，它会打出有用的错误。

**类比：** `VkInstance` 像是装上图形驱动 API 并告诉它你的应用名——还没有挑选哪块 GPU，也还没有创建纹理。

### 写代码之前你需要什么

| 前提 | 原因 |
|--------------|-----|
| 已安装 Vulkan SDK | 提供加载器、验证层、`glslangValidator` |
| C++ 编译器 | Spark 是 C++23 |
| GLFW（经 Spark） | 创建窗口和 Vulkan surface |
| 耐心 | 第 I 部分只做启动——第 II 部分之前没有好看的画面 |

## 1b. 概念深挖 —— 把 Vulkan 加载器拉起来

### 实例是 API 入口，不是 GPU 访问

`VkInstance` 常被误解成“GPU 句柄”。它不是——单靠实例你不能分配缓冲，也不能提交绘制。实例把你的进程接到 Vulkan **加载器**上，登记你需要哪些**实例扩展**（surface 支持、调试工具），可选地启用**验证层**，然后才允许你枚举 `VkPhysicalDevice` 句柄。

Spark 把合并逻辑集中在 `VulkanGpuInstance::GetRequiredInstanceExtensions`：从 GLFW 的平台 surface 扩展开始，在 Apple 上为 MoltenVK 加上 `VK_KHR_portability_enumeration`，验证打开时再附上 `VK_EXT_debug_utils`。调试构建还会装一个 `VkDebugUtilsMessengerEXT`，它的回调把 `VUID-...` 消息打到 stderr——在这些字符串变成黑屏的海森堡 bug 之前，它们是学习 Vulkan 隐含契约最快的办法。

发布构建用 `if constexpr (kEnableValidationLayers)` 把验证整个编掉——发行二进制里层的开销为零。所有构建里实例仍然需要 surface 扩展；缺了 `VK_KHR_surface`，`vkCreateInstance` 会成功，随后 `glfwCreateWindowSurface` 失败，这比创建时就失败更难诊断。

### Spark 里创建实例的核对清单

| 步骤 | Spark 函数 | 失败时的症状 |
|------|----------------|-----------------|
| 核对层（调试） | `CheckValidationLayerSupport` | 创建之前就抛出 |
| 合并扩展 | `GetRequiredInstanceExtensions` | 稍后 surface 创建失败 |
| 创建实例 | `VulkanDeviceContext::CreateInstance` | 根本没有 Vulkan |
| 调试信使 | `CreateDebugMessenger` | 验证沉默 |
| Surface | `Window::CreateVulkanSurface` | 不可能有交换链 |

```text
Window.RequiredVulkanInstanceExtensions()
        │
        ▼
GetRequiredInstanceExtensions(window)  ──► + debug_utils (debug)
        │                                    + portability enum (Apple)
        ▼
vkCreateInstance(appInfo, extensions, layers?)
        │
        ▼
CreateDebugUtilsMessenger  →  stderr [Vulkan] VUID-...
```

### 扩展合并 —— GLFW 列表加上平台和调试的额外项

```cpp
// src/spark/render/gpu/VulkanGpuInstance.cpp (lines 40–48)
Array<const char*> VulkanGpuInstance::GetRequiredInstanceExtensions(const Window& appWindow) {
    Array<const char*> extensions = appWindow.RequiredVulkanInstanceExtensions();
#ifdef SPARK_PLATFORM_APPLE
    extensions.PushBack(VK_KHR_PORTABILITY_ENUMERATION_EXTENSION_NAME);
#endif
    if constexpr (VulkanGpuInstance::kEnableValidationLayers) {
        extensions.PushBack(VK_EXT_DEBUG_UTILS_EXTENSION_NAME);
    }
    return extensions;
}
```

### 验证回调 —— 警告和错误打到 stderr

```cpp
// src/spark/render/gpu/VulkanGpuInstance.cpp (lines 12–23)
VKAPI_ATTR VkBool32 VKAPI_CALL VulkanGpuDefaultDebugMessengerCallback(
        VkDebugUtilsMessageSeverityFlagBitsEXT messageSeverity,
        VkDebugUtilsMessageTypeFlagsEXT messageType,
        const VkDebugUtilsMessengerCallbackDataEXT* callbackData,
        void* userData) {
    (void)messageType;
    (void)userData;
    if (messageSeverity >= VK_DEBUG_UTILS_MESSAGE_SEVERITY_WARNING_BIT_EXT && callbackData != nullptr &&
        callbackData->pMessage != nullptr) {
        std::fprintf(stderr, "[Vulkan] %s\n", callbackData->pMessage);
    }
    return VK_FALSE;
}
```

### `vkCreateInstance` —— API 1.3，层可选

```cpp
// src/spark/render/core/VulkanDeviceContext.cpp (lines 180–207, abbreviated)
void VulkanDeviceContext::CreateInstance() {
    VkApplicationInfo appInfo{};
    appInfo.sType = VK_STRUCTURE_TYPE_APPLICATION_INFO;
    appInfo.pApplicationName = "Spark";
    appInfo.apiVersion = VK_API_VERSION_1_3;

    const Array<const char*> extensions = VulkanRendererGpu::GetRequiredInstanceExtensions(*boundWindow);

    VkInstanceCreateInfo createInfo{};
    createInfo.sType = VK_STRUCTURE_TYPE_INSTANCE_CREATE_INFO;
    createInfo.pApplicationInfo = &appInfo;
    createInfo.enabledExtensionCount = static_cast<std::uint32_t>(extensions.GetSize());
    createInfo.ppEnabledExtensionNames = extensions.GetData();
#ifdef SPARK_PLATFORM_APPLE
    createInfo.flags |= VK_INSTANCE_CREATE_ENUMERATE_PORTABILITY_BIT_KHR;
#endif
    if constexpr (VulkanRendererGpu::kEnableValidationLayers) {
        createInfo.enabledLayerCount = 1;
        createInfo.ppEnabledLayerNames = validationLayerNames;
    }
    vkCreateInstance(&createInfo, nullptr, &instance);
}
```

第 III 部分之前一直开着验证——屏障和生命周期错误，用信使文本修，比单靠 RenderDoc 便宜。

## 2. 核心概念

### VkInstance 代表什么

| 职责 | 细节 |
|----------------|---------|
| 入口 | `vkCreateInstance`、全局扩展和层 |
| 还没有 GPU | 物理设备在实例*之后*才枚举 |
| 生命周期 | 最先创建；所有设备和 surface 销毁之后才销毁 |

把实例想成**把 API 启动起来**，而不是**在用 GPU**。

### 应用信息

`VkApplicationInfo` 告诉驱动你的应用名、引擎名，以及你针对的 Vulkan API 版本：

```cpp
appInfo.apiVersion = VK_API_VERSION_1_3;
```

如果你请求的特性超出驱动支持，驱动可能会警告。Spark 针对 1.3，是为了后面用到的现代动态状态和 synchronization2 特性。

### 实例扩展

给 GLFW 开窗口的最低要求：

- `VK_KHR_surface`
- 平台 surface 扩展（来自 GLFW）

调试构建在验证启用时加上 `VK_EXT_debug_utils`——调试信使回调需要它。

在 macOS 上，Spark 还会设置：

```cpp
createInfo.flags |= VK_INSTANCE_CREATE_ENUMERATE_PORTABILITY_BIT_KHR;
```

以符合 MoltenVK 可移植子集。

### 验证层

Khronos 验证层（`VK_LAYER_KHRONOS_validation`）拦截 Vulkan 调用并报告：

- 生命周期违规（句柄释放后使用）
- 同步错误（缺屏障）
- 渲染通道附件不匹配

Spark 在 `!NDEBUG` 时启用它：

```cpp
static constexpr bool kEnableValidationLayers = true;  // debug only
```

发布构建不要带层——它们增加 CPU 开销。

### 调试信使

`VkDebugUtilsMessengerEXT` 注册一个回调，接收消息严重级别、类型和文本。Spark 经 `DefaultDebugMessengerCallback` 把警告和错误送到 `stderr`。

没有信使的话，层可能只记到某个你永远看不到的平台调试器里。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 在哪里落实。

### VulkanGpuInstance 静态辅助函数

**对应概念：** VkInstance 代表什么

**决策：** 把层和扩展查询放在 `VulkanRendererGpu::VulkanGpuInstance` 命名空间

**原因：** `VulkanDeviceContext` 保持可读——一行调用 `GetRequiredInstanceExtensions`，而不是把 GLFW 合并逻辑复制一遍。

**在 Spark 里：** `include/spark/render/gpu/VulkanGpuInstance.hpp`。

### constexpr 验证开关

**对应概念：** 验证层

**决策：** `kEnableValidationLayers` 在 Release 里是编译期的假

**原因：** 发行构建运行时开销为零；创建调用里不必散落 `#ifdef`——`if constexpr` 会把层的代码剥掉。

**在 Spark 里：** `VulkanGpuInstance.hpp` —— `#ifndef NDEBUG`。

### 实例之后再 CreateDebugMessenger

**对应概念：** 调试信使

**决策：** 单独的 `CreateDebugMessenger()`，由 `VulkanDeviceContext` 构造函数调用

**原因：** 信使需要有效的 `VkInstance`；实例创建失败时，不该留下半初始化的调试状态。

**在 Spark 里：** `VulkanDeviceContext.cpp` —— 在 `CreateInstance()` 之后。

### 扩展来自 Window，再加上 debug utils

**对应概念：** 实例扩展

**决策：** `GetRequiredInstanceExtensions(const Window&)` 把 GLFW 列表和调试扩展合并

**原因：** 创建时只用这一个函数——不可能在某个平台上忘了 surface 扩展。

**在 Spark 里：** `src/spark/render/gpu/VulkanGpuInstance.cpp`。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Spark 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/render/gpu/VulkanGpuInstance.hpp`
- `src/spark/render/gpu/VulkanGpuInstance.cpp`
- `src/spark/render/core/VulkanDeviceContext.cpp`

### 第 1 步 —— 检查验证层

创建实例之前，Spark 确认层存在（仅调试）：

```cpp
// VulkanDeviceContext.cpp (lines 10–15)
VulkanDeviceContext::VulkanDeviceContext(Window& window) : boundWindow(&window) {
    if constexpr (VulkanRendererGpu::kEnableValidationLayers) {
        if (!VulkanRendererGpu::CheckValidationLayerSupport()) {
            throw std::runtime_error("Vulkan validation layers requested but not available");
        }
    }
    CreateInstance();
    // ...
```

开发机上如果这里抛出，就安装 Vulkan SDK。

### 第 2 步 —— vkCreateInstance

```cpp
// VulkanDeviceContext.cpp (lines 84–112)
void VulkanDeviceContext::CreateInstance() {
    VkApplicationInfo appInfo{};
    appInfo.sType = VK_STRUCTURE_TYPE_APPLICATION_INFO;
    appInfo.pApplicationName = "Spark";
    appInfo.applicationVersion = VK_MAKE_VERSION(0, 1, 0);
    appInfo.pEngineName = "Spark";
    appInfo.engineVersion = VK_MAKE_VERSION(0, 1, 0);
    appInfo.apiVersion = VK_API_VERSION_1_3;

    const Array<const char*> extensions = VulkanRendererGpu::GetRequiredInstanceExtensions(*boundWindow);

    VkInstanceCreateInfo createInfo{};
    createInfo.sType = VK_STRUCTURE_TYPE_INSTANCE_CREATE_INFO;
    createInfo.pApplicationInfo = &appInfo;
    createInfo.enabledExtensionCount = static_cast<std::uint32_t>(extensions.GetSize());
    createInfo.ppEnabledExtensionNames = extensions.GetData();
#ifdef SPARK_PLATFORM_APPLE
    createInfo.flags |= VK_INSTANCE_CREATE_ENUMERATE_PORTABILITY_BIT_KHR;
#endif
    if constexpr (VulkanRendererGpu::kEnableValidationLayers) {
        const char* const validationLayerNames[] = {VulkanRendererGpu::kKhronosValidationLayerName};
        createInfo.enabledLayerCount = 1;
        createInfo.ppEnabledLayerNames = validationLayerNames;
    }

    if (vkCreateInstance(&createInfo, nullptr, &instance) != VK_SUCCESS) {
        throw std::runtime_error("vkCreateInstance failed");
    }
}
```

**同步动手：** 把这个结构抄进你的引擎；把应用名字符串换成你的。

### 第 3 步 —— 调试信使

```cpp
// VulkanDeviceContext.cpp (lines 115–131)
void VulkanDeviceContext::CreateDebugMessenger() {
    if constexpr (!VulkanRendererGpu::kEnableValidationLayers) {
        return;
    }

    VkDebugUtilsMessengerCreateInfoEXT debugCreateInfo{};
    debugCreateInfo.sType = VK_STRUCTURE_TYPE_DEBUG_UTILS_MESSENGER_CREATE_INFO_EXT;
    debugCreateInfo.messageSeverity = VK_DEBUG_UTILS_MESSAGE_SEVERITY_WARNING_BIT_EXT |
                                      VK_DEBUG_UTILS_MESSAGE_SEVERITY_ERROR_BIT_EXT;
    debugCreateInfo.messageType = VK_DEBUG_UTILS_MESSAGE_TYPE_GENERAL_BIT_EXT |
                                  VK_DEBUG_UTILS_MESSAGE_TYPE_VALIDATION_BIT_EXT |
                                  VK_DEBUG_UTILS_MESSAGE_TYPE_PERFORMANCE_BIT_EXT;
    debugCreateInfo.pfnUserCallback = VulkanRendererGpu::DefaultDebugMessengerCallback;
    // CreateDebugUtilsMessenger(...)
}
```

控制台里看到 `VUID-...` 时，去 Vulkan 规范里搜这个 ID——验证是在教你这份契约。

### 第 4 步 —— 析构函数里的销毁顺序

```cpp
// VulkanDeviceContext destructor (abbreviated)
    WaitDeviceIdle();
    DestroySwapchain();
    vkDestroyDevice(device, nullptr);
    DestroyDebugUtilsMessenger(instance, debugMessenger, nullptr);
    vkDestroySurfaceKHR(instance, surface, nullptr);
    vkDestroyInstance(instance, nullptr);
```

实例在 surface 之后，排在最后——和第 2 章的依赖图一致。

## 5. 它和引擎其余部分如何衔接

第 **7** 章从这个实例里选出物理设备。第 **5** 章（窗口）提供了这里传入的扩展。第 III 部分之前一直开着验证——着色器和屏障错误，用信使文本修，比盯着黑屏容易。

## 6. 易错点与调试

- **缺了 surface 扩展** —— `vkCreateInstance` 成功，但 `glfwCreateWindowSurface` 失败；检查 GLFW 的扩展列表。
- **层没装上** —— SDK 提供它们；LunarG 安装器把层的 JSON 加到系统路径。
- **API 版本太高** —— 如果面向更老的硬件，把 `apiVersion` 降到 `VK_API_VERSION_1_2`。
- **忽视验证警告** —— 警告在别的 GPU 上会变成错误；早点修根因。

## 7. 练习

1. 在本地分支里故意漏掉一个扩展——读验证或错误信息。
2. 在一个很小的测试程序里用 `vkEnumerateInstanceLayerProperties` 列出层。
3. 把信使改成也打印 `INFO` 严重级别——一帧有多吵？
4. 在你的引擎笔记里把销毁顺序写成一份核对清单。

## 小结

`VkInstance` 用应用元数据、GLFW 的 surface 扩展和可选的验证层把 Vulkan 启动起来。Spark 把扩展合并集中在 `VulkanGpuInstance`，并在调试构建里接上调试信使。实例创建是第 I 部分其余部分能够继续之前，必须成功的第一次 Vulkan 调用。

---

下一章：[物理设备与逻辑设备](07-physical-logical-device-chi.md)。
