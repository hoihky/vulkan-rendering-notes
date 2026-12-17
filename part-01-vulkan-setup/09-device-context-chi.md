# RenderDevice —— 集中掌管 GPU

> **同步动手里程碑：** 你能列出 `VulkanDeviceContext` 拥有的一切，并说明为什么 `VulkanRenderer` 把设备生命周期委托给它。

**你将学会：**

- 把实例、surface、设备、队列和交换链集中到一个类里。
- 把设备生命周期和渲染通道的编排分开。
- 在尺寸变化或 `OUT_OF_DATE` 之后安全地调用 `RecreateSwapchain`。

## 1. 我们要解决的问题

到现在你已经把实例创建、设备选择和交换链搭建看成分开的步骤。引擎长大之后，这些句柄会散落到各个文件里，重建逻辑也会重复。Spark 引入 **`VulkanDeviceContext`**，作为 GPU 设备生命周期资源的**唯一主人**。

`VulkanRenderer` 随后专注于通道、命令缓冲和场景绘制——它**使用**设备上下文，但不会在每次尺寸变化时重建实例。这一章讲这个拆分，让你的迷你引擎一直到第 XVI 部分都还能维护。

### 为什么把 DeviceContext 从 Renderer 拆开？

初学者常常把**一切**放进一个巨大的 `VulkanRenderer` 类。教程里能工作，但下面这些情况一来就塌：

- 窗口改大小时要重建交换链，**却不能**拆掉阴影图集。
- 单元测试想要一个无头设备，而不要完整渲染器。
- 你要加第二个窗口，或一条离线捕获路径。

Spark 的拆分：

```text
VulkanDeviceContext  — "I own the GPU connection"
  ├── instance, surface, physical/logical device
  ├── queues
  └── swapchain + image views

VulkanRenderer       — "I own how we draw each frame"
  ├── render passes, pipelines, descriptors
  ├── command buffer recording
  └── scene / post / UI passes
```

**经验法则：** 如果它在窗口尺寸变化后原样活下来，它大概属于渲染器的持久资源或一个专门的池——不属于 DeviceContext。如果它**必须**匹配交换链范围，它就在 `RecreateSwapchain` 里重建。

### Spark 里的构造顺序（第 I 部分完整回顾）

```cpp
// VulkanDeviceContext constructor (conceptual)
CreateInstance();
CreateDebugMessenger();
CreateSurface(window);
SelectPhysicalDevice();
CreateLogicalDevice();
// swapchain deferred until renderer calls RecreateSwapchain

// VulkanRenderer constructor
CreateCommandPool();
CreatePersistentSceneResources();
RecreateSwapchain();  // calls deviceContext.RecreateSwapchain() inside
frameSync.Create();
```

用户改变窗口大小时，只有 `RecreateSwapchain` 和依赖它的东西重建——不是整个实例或逻辑设备。

## 1b. 概念深挖 —— DeviceContext 作为 GPU 服务边界

### 把启动和帧编排拆开

到第 8 章，你已经在导读的各节里看到实例、设备和交换链按顺序创建。生产引擎把这些句柄收成一项**设备服务**，这样重建逻辑、取值访问和销毁顺序都活在同一个地方。Spark 的 `VulkanDeviceContext` 回答每个通道都要问的三个问题：*哪个 `VkDevice`*、*哪些队列*、*现在有哪些交换链图像*。

`VulkanRenderer` 拥有帧怎样被画出来——渲染通道、管线、命令池、场景通道——但把生命周期委托给 `deviceContext`。窗口改大小时，`RecreateSwapchain` 等到空闲，销毁图像视图和旧的 `VkSwapchainKHR`，重新查询帧缓冲范围（最小化为零尺寸时转圈等待），再重建图像。逻辑设备和实例活下来；阴影图集和着色器模块保持已加载。这个范围上的差别，就是拆分存在的主要理由。

`TryGetDrawableSize` 经 `EngineContext` 把交换链范围暴露给 UI 和相机代码，交换链还没就绪时回退到 GLFW 的帧缓冲尺寸——投影矩阵和命中测试共用一个像素尺寸来源。

### 所有权拆分

```text
VulkanDeviceContext                    VulkanRenderer
─────────────────────                  ────────────────
VkInstance, VkSurfaceKHR               Command pool + buffers
VkPhysicalDevice, VkDevice             Render passes + pipelines
VkQueue (graphics, present)            Scene / shadow / post passes
VulkanPresentationSwapchain            VulkanFrameSync
                                       pendingScene snapshot
```

| 资源 | 交换链重建后还在吗？ | 主人 |
|----------|------------------------------|-------|
| `VkDevice` | 在 | `VulkanDeviceContext` |
| 交换链图像视图 | 不在——会重建 | `VulkanPresentationSwapchain` |
| `VkRenderPass`（场景） | 在（直到格式变化） | `VulkanRenderer` |
| 深度缓冲 | 不在——要匹配新范围 | `VulkanRenderer` |

### 构造函数 —— 先启动，交换链稍后再说

交换链的创建要等到渲染器有了渲染通道的格式兼容性；构造函数在逻辑设备之后就停：

```cpp
// src/spark/render/core/VulkanDeviceContext.cpp (lines 10–22)
VulkanDeviceContext::VulkanDeviceContext(Window& window) : boundWindow(&window) {
    if constexpr (VulkanRendererGpu::kEnableValidationLayers) {
        if (!VulkanRendererGpu::CheckValidationLayerSupport()) {
            throw std::runtime_error("Vulkan validation layers requested but not available");
        }
    }

    CreateInstance();
    CreateDebugMessenger();
    CreateSurface();
    SelectPhysicalDevice();
    CreateLogicalDevice();
}
```

### 重建 —— 空闲、销毁、重建图像

```cpp
// src/spark/render/core/VulkanDeviceContext.cpp (lines 57–72)
void VulkanDeviceContext::RecreateSwapchain() {
    if (boundWindow == nullptr || device == VK_NULL_HANDLE) {
        return;
    }

    int width = 0;
    int height = 0;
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

### 渲染器先构造上下文，再构造帧资源

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 43–49)
VulkanRenderer::VulkanRenderer(Window& inAppWindow) : deviceContext(inAppWindow), boundWindow(&inAppWindow) {
    shaderLoader.SetDevice(device());

    CreateCommandPool();
    CreatePersistentSceneResources();
    RecreateSwapchain();
    frameSync.Create(device());
```

通道代码调用从 `deviceContext` 转发来的 `device()` 和 `presentSwapchain()`——通道类里从不重复存放 `VkDevice`。

### 给 UI 和相机的可绘制尺寸

```cpp
// src/spark/render/core/VulkanDeviceContext.cpp (lines 75–79)
bool VulkanDeviceContext::TryGetDrawableSize(int& outWidth, int& outHeight) const noexcept {
    if (swapchain.khr == VK_NULL_HANDLE || swapchain.extent.width == 0 || swapchain.extent.height == 0) {
        return false;
    }
    outWidth = static_cast<int>(swapchain.extent.width);
```

`EngineContext::GetFramebufferSize` 先试呈现器，再回退到 `Window::GetFramebufferSize`。

## 2. 核心概念

### DeviceContext 拥有什么

| 资源 | 创建于 |
|----------|------------|
| `VkInstance` | `CreateInstance` |
| `VkDebugUtilsMessengerEXT` | `CreateDebugMessenger` |
| `VkSurfaceKHR` | `CreateSurface` |
| `VkPhysicalDevice` | `SelectPhysicalDevice` |
| `VkDevice` | `CreateLogicalDevice` |
| 图形 + 呈现 `VkQueue` | `CreateLogicalDevice` |
| `VulkanPresentationSwapchain` | `CreateSwapchainImages` |

公开的取值函数把句柄暴露给渲染器子系统，而不把它们做成全局。

### DeviceContext 不拥有什么

渲染通道、管线、描述符池和每帧命令缓冲活在 **`VulkanRenderer`** 上（或专门的通道类上）。设备上下文回答的是：*哪块 GPU、哪些队列、现在有哪些交换链图像*。

### 构造顺序

构造函数跑完第 2 章那张图上的整条链：

```text
CreateInstance → CreateDebugMessenger → CreateSurface
    → SelectPhysicalDevice → CreateLogicalDevice
```

交换链在渲染器完成渲染通道搭建之后才创建（需要兼容的格式），但重建始终走 `RecreateSwapchain()`。

### TryGetDrawableSize

UI 和相机需要与交换链匹配的像素尺寸：

```cpp
bool TryGetDrawableSize(int& outWidth, int& outHeight) const;
```

交换链有效时返回交换链范围；交换链还没就绪时，`EngineContext` 回退到 GLFW 的帧缓冲尺寸。

### 销毁之前先空闲

销毁交换链或设备之前 `WaitDeviceIdle`，保证没有已提交的工作还引用即将释放的图像。这很重，但是对的——生产引擎在尺寸变化和关机之外，用每帧栅栏（第 10 章），而不是全局空闲。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 在哪里落实。

### 与 VulkanRenderer 分成两个类

**对应概念：** DeviceContext 拥有什么

**决策：** `VulkanDeviceContext` 是成员，不是渲染器的基类

**原因：** 测试可以模拟设备上下文；渲染器代码路径保持可读；设备重建不会重编译着色器模块。

**在 Spark 里：** `VulkanRenderer` 持有 `VulkanDeviceContext deviceContext`。

### 用窗口指针做重建

**对应概念：** RecreateSwapchain

**决策：** 保存 `Window* boundWindow`，供范围查询和零尺寸等待期间的事件轮询

**原因：** 重建需要活的帧缓冲尺寸，而不必把 GLFW 拉进每一个通道类。

**在 Spark 里：** `VulkanDeviceContext::RecreateSwapchain` —— 最小化时轮询窗口。

### 交换链作为子对象

**对应概念：** 交换链所有权

**决策：** `VulkanPresentationSwapchain swapchain` 成员，带 `Destroy()` 方法

**原因：** 图像视图必须在交换链之前销毁；捆在一起就不会留下孤儿视图。

**在 Spark 里：** `DestroySwapchain` 里的 `swapchain.Destroy(device)`。

### 取值函数对交换链返回常引用

**对应概念：** API 表面

**决策：** `GetSwapchain()` 的常与非常重载

**原因：** 帧缓冲搭建读取格式、范围和视图；常正确性能在录制期间抓住意外修改。

**在 Spark 里：** `VulkanDeviceContext.hpp`。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Spark 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/render/core/VulkanDeviceContext.hpp`
- `src/spark/render/core/VulkanDeviceContext.cpp`
- `include/spark/render/core/VulkanRenderer.hpp`

### 第 1 步 —— 读公开 API

```cpp
// include/spark/render/core/VulkanDeviceContext.hpp (abbreviated)
class VulkanDeviceContext {
public:
    explicit VulkanDeviceContext(Window& window);
    ~VulkanDeviceContext();

    [[nodiscard]] VkInstance GetInstance() const noexcept;
    [[nodiscard]] VkPhysicalDevice GetPhysicalDevice() const noexcept;
    [[nodiscard]] VkDevice GetDevice() const noexcept;
    [[nodiscard]] VkSurfaceKHR GetSurface() const noexcept;
    [[nodiscard]] VkQueue GetGraphicsQueue() const noexcept;
    [[nodiscard]] VkQueue GetPresentQueue() const noexcept;

    [[nodiscard]] VulkanPresentationSwapchain& GetSwapchain() noexcept;
    [[nodiscard]] const VulkanPresentationSwapchain& GetSwapchain() const noexcept;

    void WaitDeviceIdle() const;
    void DestroySwapchain() noexcept;
    void RecreateSwapchain();
    [[nodiscard]] bool TryGetDrawableSize(int& outWidth, int& outHeight) const noexcept;
};
```

**同步动手：** 给你的引擎草绘同样的接口——愿意的话可以叫 `RenderDevice` 或 `GpuContext`。

### 第 2 步 —— 构造函数链

```cpp
// VulkanDeviceContext.cpp (lines 10–22)
VulkanDeviceContext::VulkanDeviceContext(Window& window) : boundWindow(&window) {
    if constexpr (VulkanRendererGpu::kEnableValidationLayers) {
        if (!VulkanRendererGpu::CheckValidationLayerSupport()) {
            throw std::runtime_error("Vulkan validation layers requested but not available");
        }
    }

    CreateInstance();
    CreateDebugMessenger();
    CreateSurface();
    SelectPhysicalDevice();
    CreateLogicalDevice();
}
```

还没有交换链——渲染器可能要先有渲染通道的格式。

### 第 3 步 —— 析构顺序

```cpp
VulkanDeviceContext::~VulkanDeviceContext() {
    if (device == VK_NULL_HANDLE) {
        return;
    }
    WaitDeviceIdle();
    DestroySwapchain();
    vkDestroyDevice(device, nullptr);
    // debug messenger, surface, instance ...
}
```

与创建相反——面试和查泄漏时都要记住。

### 第 4 步 —— 渲染器怎样使用上下文

`VulkanRenderer` 转发常见查询：

```cpp
VkDevice device() const { return deviceContext.GetDevice(); }
VkQueue graphicsQueue() const { return deviceContext.GetGraphicsQueue(); }
const VulkanPresentationSwapchain& presentSwapchain() const { return deviceContext.GetSwapchain(); }
```

通道代码从不重复存放 `VkDevice` 句柄——单一事实来源。

### 第 5 步 —— 重建入口

当 `DrawFrame` 看到尺寸变化或 `OUT_OF_DATE`，它在上下文上调用 `RecreateSwapchain()`，后者在空闲销毁之后重新跑 `CreateSwapchainImages`。帧缓冲和深度图像（第 II 部分）必须随后重建——外层由 `VulkanRenderer::RecreateSwapchain` 编排。

## 5. 它和引擎其余部分如何衔接

第 **10** 章从这个类取出设备、队列和交换链，做获取和呈现。第 **II** 部分用 `GetSwapchain().imageViews` 创建帧缓冲。第 **XVI** 部分讨论比每次尺寸变化都 `WaitDeviceIdle` 更细的同步。

以后如果加第二个窗口，你通常会再加一个 surface 和一条交换链——仍然由设备上下文这层抽象拥有。

## 6. 易错点与调试

- **两个类销毁同一个 `VkDevice`** —— 只有 `VulkanDeviceContext` 的析构函数调用 `vkDestroyDevice`。
- **重建了交换链却没重建帧缓冲** —— 下一次渲染通道会验证报错；渲染器必须挂上重建。
- **析构已经开始还调用 GPU 工作** —— 关机顺序：停循环 → `OnDetach` → 销毁渲染器 → 窗口最后。
- **泄漏图像视图** —— 销毁设备之前始终 `DestroySwapchain`。

## 7. 练习

1. 在 `VulkanRenderer.cpp` 里搜 `deviceContext.` —— 有多少处调用？
2. 从尺寸回调追到新的图像视图，把路径上的每个函数列出来。
3. `TryGetDrawableSize` 什么时候为假——UI 代码改做什么？
4. 画一张 UML 风格的框：DeviceContext 与 VulkanRenderer 各负什么责。

## 小结

`VulkanDeviceContext` 把 Vulkan 启动和交换链存储集中起来。`VulkanRenderer` 消费它来绘制。把设备生命周期放在一个类里，能防止重建 bug，也和图生产引擎把“GPU 设备服务”和“帧渲染器”分开的做法一致。

---

下一章：[帧同步](10-frame-sync-chi.md)。
