# 用 GLFW 创建窗口

> **同步动手里程碑：** 你明白 Afire 为什么用 `GLFW_NO_API`，surface 扩展是怎么查出来的，以及尺寸回调怎样到达渲染器。

**你将学会：**

- 创建一个能给 Vulkan 用的窗口，而不带 OpenGL 上下文。
- 向 GLFW 查询实例必需的扩展。
- 创建与原生窗口句柄绑在一起的 `VkSurfaceKHR`。

## 1. 我们要解决的问题

Vulkan 不创建窗口——它渲染到操作系统提供的 **surface** 上。GLFW 是 Afire 的跨平台桥：它打开原生窗口、转发输入，并在你创建 `VkInstance` 之后暴露 `glfwCreateWindowSurface`。

这一章只讲**平台层**。还没有 `VkDevice`。里程碑是一个以后能挂上交换链的窗口，提示和扩展查询都正确，这样第 6 章的实例创建才能成功。

### 什么是 surface？（初学者）

Vulkan 不能直接画到“那个窗口”上。它画到 **VkSurfaceKHR**——一个随操作系统而异的对象，代表原生窗口上可绘制的区域（macOS 上的 Cocoa 视图、Windows 上的 HWND、Linux 上的 Wayland / X11）。

```text
GLFW window  →  native window handle  →  VkSurfaceKHR  →  swapchain images
```

GLFW 把平台差别藏起来。你在用 GLFW 要求的扩展创建好 `VkInstance` 之后调用：

```cpp
glfwCreateWindowSurface(instance, window, nullptr, &surface);
```

### 为什么 GLFW_NO_API 要紧

默认情况下 GLFW 会创建一个 **OpenGL** 上下文。Vulkan 是另一套 API——你不希望 OpenGL 和 Vulkan 抢同一个窗口。这条提示：

```cpp
glfwWindowHint(GLFW_CLIENT_API, GLFW_NO_API);
```

告诉 GLFW：“只给我一个原生窗口；Vulkan 我自己挂。”

**Vulkan 窗口的初学者清单：**

1. `glfwInit()`
2. `GLFW_NO_API` 提示
3. `glfwCreateWindow(width, height, title, ...)`
4. 在 `vkCreateInstance` 之前查询 `glfwGetRequiredInstanceExtensions`
5. 实例存在之后，`glfwCreateWindowSurface`
6. 用 `glfwSetFramebufferSizeCallback` 处理尺寸变化（交换链以后再重建）

## 1b. 概念深挖 —— 从原生窗口到 `VkSurfaceKHR`

### GLFW 是一层薄的平台适配

Vulkan 在 API 层面与操作系统无关，在窗口层面则不是——每个平台通过不同扩展暴露 surface（`VK_KHR_win32_surface`、`VK_MVK_macos_surface`、`VK_KHR_wayland_surface` 等）。GLFW 把这张矩阵藏起来：它创建原生窗口，经 `glfwGetRequiredInstanceExtensions` 返回必需的实例扩展列表，并在你有了 `VkInstance` 之后用 `glfwCreateWindowSurface` 建出 `VkSurfaceKHR`。

Afire 的 `Window` 类拥有 GLFW 的生命周期（构造函数里 `glfwInit`，析构函数里 `glfwTerminate`），并强制 `GLFW_NO_API`，这样 GLFW 不会去分配一个你根本不用的 OpenGL 上下文。在 macOS 上，`GLFW_COCOA_RETINA_FRAMEBUFFER` 让帧缓冲尺寸与物理像素一致——交换链范围必须用 `glfwGetFramebufferSize`，不能用逻辑窗口尺寸，否则在 Retina 显示器上画面会发虚。

用户指针模式把 `this` 存在 GLFW 窗口句柄上，这样静态的 C 回调能分发到成员函数（`HandleFramebufferResize`、光标转发）。`Engine` 注册一个 `std::function` 尺寸回调，它调用 `NotifySwapchainResize`，而不必把 GLFW 类型拉进 `Engine.hpp`。

### Afire 使用的平台链

```text
glfwInit + GLFW_NO_API
       │
       ▼
glfwCreateWindow ──► native handle (HWND / NSView / wl_surface)
       │
       ├─ glfwGetRequiredInstanceExtensions ──► merged into vkCreateInstance
       │
       └─ glfwCreateWindowSurface(instance, window) ──► VkSurfaceKHR
              │
              ▼
         vkCreateSwapchainKHR (Chapter 8)
```

| 职责 | Afire API | GLFW 调用 |
|----------------|-----------|-----------|
| 不要 GL 上下文 | 构造函数提示 | `GLFW_CLIENT_API, GLFW_NO_API` |
| 像素尺寸 | `GetFramebufferSize` | `glfwGetFramebufferSize` |
| 实例扩展 | `RequiredVulkanInstanceExtensions` | `glfwGetRequiredInstanceExtensions` |
| Surface | `CreateVulkanSurface` | `glfwCreateWindowSurface` |

### 构造函数 —— 提示、窗口、尺寸跳板

```cpp
// src/afire/render/platform/Window.cpp (lines 11–34)
Window::Window() {
    if (!glfwInit()) {
        throw std::runtime_error("glfwInit failed");
    }
    glfwWindowHint(GLFW_CLIENT_API, GLFW_NO_API);
    glfwWindowHint(GLFW_RESIZABLE, GLFW_TRUE);
#if defined(__APPLE__)
    glfwWindowHint(GLFW_COCOA_RETINA_FRAMEBUFFER, GLFW_TRUE);
#endif

    glfwWindow = glfwCreateWindow(DefaultWidth, DefaultHeight, "Afire", nullptr, nullptr);
    // ...
    glfwSetWindowUserPointer(glfwWindow, this);
    glfwSetFramebufferSizeCallback(
            glfwWindow,
            +[](GLFWwindow* w, int width, int height) {
                auto* self = static_cast<Window*>(glfwGetWindowUserPointer(w));
                if (self != nullptr) {
                    self->HandleFramebufferResize(width, height);
                }
            });
}
```

### 扩展查询 —— 喂给实例创建（第 6 章）

```cpp
// src/afire/render/platform/Window.cpp (lines 95–107)
Array<const char*> Window::RequiredVulkanInstanceExtensions() const {
    std::uint32_t count = 0;
    const char** names = glfwGetRequiredInstanceExtensions(&count);
    if (names == nullptr || count == 0) {
        throw std::runtime_error("glfwGetRequiredInstanceExtensions returned no extensions");
    }
    Array<const char*> out;
    out.Reserve(static_cast<std::size_t>(count));
    for (std::uint32_t i = 0; i < count; ++i) {
        out.PushBack(names[i]);
    }
    return out;
}
```

### 实例存在之后再创建 surface

```cpp
// src/afire/render/platform/Window.cpp (lines 109–115)
void Window::CreateVulkanSurface(void* instancePtr, void* outSurface) const {
    const auto vkInstance = static_cast<VkInstance>(instancePtr);
    auto* surfaceOut = static_cast<VkSurfaceKHR*>(outSurface);
    if (glfwCreateWindowSurface(vkInstance, glfwWindow, nullptr, surfaceOut) != VK_SUCCESS) {
        throw std::runtime_error("glfwCreateWindowSurface failed");
    }
}
```

销毁顺序：surface 先于实例，窗口先于 `glfwTerminate`——下游每一个 Vulkan 对象都假定这个文件把平台桥接对了。

## 2. 核心概念

### GLFW_NO_API

OpenGL 和 Vulkan 会抢同一个窗口，除非你退出 GLFW 默认的 OpenGL 上下文：

```cpp
glfwWindowHint(GLFW_CLIENT_API, GLFW_NO_API);
```

没有这条提示，`glfwCreateWindow` 可能创建一个你从不用的 OpenGL 上下文，浪费资源，在 macOS 上有时还会和 MoltenVK 冲突。

### 帧缓冲尺寸与窗口尺寸

在 Retina 显示器上，**窗口尺寸**（逻辑点）和**帧缓冲尺寸**（像素）不一样。Vulkan 交换链范围用的是帧缓冲像素：

```cpp
glfwGetFramebufferSize(window, &width, &height);
```

Afire 的 `Window::GetFramebufferSize` 包了这一步。UI 命中测试和投影矩阵必须使用与交换链相同的像素尺寸。

### 必需的实例扩展

GLFW 会告诉你，在当前平台上创建 surface 必须有哪些实例扩展——通常是 `VK_KHR_surface` 再加上一个平台专用扩展（`VK_KHR_win32_surface`、`VK_MVK_macos_surface`、`VK_KHR_xcb_surface` 等）：

```cpp
uint32_t count;
const char** ext = glfwGetRequiredInstanceExtensions(&count);
```

Afire 在 `VulkanGpuInstance::GetRequiredInstanceExtensions` 里把这些和可选的调试扩展合并。

### 用户指针模式

GLFW 回调是 C 函数指针。Afire 把 `this` 存在窗口上：

```cpp
glfwSetWindowUserPointer(glfwWindow, this);
// static callback → cast user pointer → member function
```

这样尺寸、光标和滚轮处理都留在 `Window` 的方法里，而不是全局变量。

### 创建 surface

`vkCreateInstance` 之后，你调用：

```cpp
glfwCreateWindowSurface(instance, glfwWindow, nullptr, &surface);
```

surface 把 Vulkan 实例绑到可绘制区域上。它必须在实例之前销毁（`vkDestroySurfaceKHR` 先于 `vkDestroyInstance`）。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 在哪里落实。

### Window 类拥有 GLFW 的生命周期

**对应概念：** GLFW_NO_API

**决策：** `Window` 构造函数调用 `glfwInit`；析构函数销毁窗口并 `glfwTerminate`

**原因：** 单一主人能防止重复初始化，也能防止多个子系统各自去调 GLFW 时在 terminate 之后还继续使用。

**在 Afire 里：** `src/afire/render/platform/Window.cpp` —— 构造函数 / 析构函数。

### 默认 1280×720、可调整大小的窗口

**对应概念：** 帧缓冲尺寸与窗口尺寸

**决策：** `DefaultWidth` / `DefaultHeight` 常量；`GLFW_RESIZABLE` 为真

**原因：** 对示例来说够大；调整大小会走第 4 章的交换链重建路径。

**在 Afire 里：** `include/afire/render/platform/Window.hpp` —— `DefaultWidth = 1280`。

### RequiredVulkanInstanceExtensions 放在 Window 上

**对应概念：** 必需的实例扩展

**决策：** `Window` 上的方法包住 `glfwGetRequiredInstanceExtensions`

**原因：** 创建实例需要窗口的平台扩展；把查询放在 `Window` 上，平台知识就留在平台模块里。

**在 Afire 里：** `Window.cpp` 中的 `Window::RequiredVulkanInstanceExtensions()`。

### 尺寸回调再转一层

**对应概念：** 用户指针模式

**决策：** `SetFramebufferResizeCallback` 保存 `std::function`；GLFW 跳板调用 `HandleFramebufferResize`

**原因：** `Engine` 注册 `NotifySwapchainResize` 时，`Engine.hpp` 里不必出现 GLFW 类型。

**在 Afire 里：** `Window::SetFramebufferResizeCallback` 加上 `Engine::Impl` 构造函数。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Afire 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/render/platform/Window.hpp`
- `src/afire/render/platform/Window.cpp`
- `src/afire/render/gpu/VulkanGpuInstance.cpp`

### 第 1 步 —— 构造函数提示与窗口创建

```cpp
// src/afire/render/platform/Window.cpp (lines 11–34)
Window::Window() {
    if (!glfwInit()) {
        throw std::runtime_error("glfwInit failed");
    }
    glfwWindowHint(GLFW_CLIENT_API, GLFW_NO_API);
    glfwWindowHint(GLFW_RESIZABLE, GLFW_TRUE);
#if defined(__APPLE__)
    glfwWindowHint(GLFW_COCOA_RETINA_FRAMEBUFFER, GLFW_TRUE);
#endif

    glfwWindow = glfwCreateWindow(DefaultWidth, DefaultHeight, "Afire", nullptr, nullptr);
    if (glfwWindow == nullptr) {
        glfwTerminate();
        throw std::runtime_error("glfwCreateWindow failed");
    }
    glfwSetWindowUserPointer(glfwWindow, this);
    glfwSetFramebufferSizeCallback(
            glfwWindow,
            +[](GLFWwindow* w, int width, int height) {
                auto* self = static_cast<Window*>(glfwGetWindowUserPointer(w));
                if (self != nullptr) {
                    self->HandleFramebufferResize(width, height);
                }
            });
}
```

**同步动手：** 和你的引擎对一下——如果用 SDL 或原生 Win32，把同样三件事映射过去：不要 GL 上下文、查询像素尺寸、尺寸回调。

### 第 2 步 —— 轮询与关闭查询

```cpp
void Window::PollEvents() const { glfwPollEvents(); }

bool Window::ShouldClose() const { return glfwWindowShouldClose(glfwWindow) != 0; }
```

第 4 章的主循环每一轮都会调用它们。

### 第 3 步 —— 扩展查询

```cpp
// src/afire/render/platform/Window.cpp (lines 95–107)
Array<const char*> Window::RequiredVulkanInstanceExtensions() const {
    std::uint32_t count = 0;
    const char** names = glfwGetRequiredInstanceExtensions(&count);
    if (names == nullptr || count == 0) {
        throw std::runtime_error("glfwGetRequiredInstanceExtensions returned no extensions");
    }
    Array<const char*> out;
    out.Reserve(static_cast<std::size_t>(count));
    for (std::uint32_t i = 0; i < count; ++i) {
        out.PushBack(names[i]);
    }
    return out;
}
```

开发时把 `count` 和扩展名打一次日志——换一个操作系统、实例创建失败时，能省下好几个小时。

### 第 4 步 —— 创建 surface

```cpp
// src/afire/render/platform/Window.cpp (lines 109–115)
void Window::CreateVulkanSurface(void* instancePtr, void* outSurface) const {
    const auto vkInstance = static_cast<VkInstance>(instancePtr);
    auto* surfaceOut = static_cast<VkSurfaceKHR*>(outSurface);
    if (glfwCreateWindowSurface(vkInstance, glfwWindow, nullptr, surfaceOut) != VK_SUCCESS) {
        throw std::runtime_error("glfwCreateWindowSurface failed");
    }
}
```

`VulkanDeviceContext::CreateSurface` 在实例创建之后立刻调用它（第 9 章）。

### 第 5 步 —— 在你的机器上验证

跑 AfireDemo，改变窗口大小，最小化再恢复。不崩溃，就说明回调和 `PollEvents` 与延迟重建路径配合正常。

## 5. 它和引擎其余部分如何衔接

第 **6** 章把 `GetRequiredInstanceExtensions(window)` 传进 `vkCreateInstance`。第 **8** 章用帧缓冲尺寸作为交换链范围。第 V 部分的第 **5** 章把 `GlfwInput` 接到同一个 `GLFWwindow*` 上。

窗口是第 2 章那张初始化图的根。

## 6. 易错点与调试

- **忘了 GLFW_NO_API** —— 会静默创建一个 OpenGL 上下文；在 macOS 上出现古怪失败。
- **用窗口尺寸做交换链** —— Retina 上画面发虚或被裁切；用 `glfwGetFramebufferSize`。
- **实例还活着就调用 `glfwTerminate`** —— 未定义行为；先销毁 Vulkan 的 surface 和设备。
- **全局尺寸回调** —— 用用户指针；多个窗口需要各自的状态。

## 7. 练习

1. 在你的操作系统上打印必需扩展——有几个，平台 surface 扩展是哪一个？
2. 把 AfireDemo 最大化——记录前后的帧缓冲尺寸。
3. 草绘销毁顺序：窗口、surface、实例、GLFW terminate。
4. 读 `VulkanGpuInstance::GetRequiredInstanceExtensions` —— 它在 GLFW 的列表之外还加了什么？

## 小结

Afire 的 `Window` 用适合 Vulkan 的提示、扩展查询、surface 创建和尺寸回调包住 GLFW。先把这个文件吃透，再去创建实例——下游每一个 Vulkan 对象都假定有一个有效的 surface，绑在一个还活着的原生窗口上。

---

下一章：[Vulkan 实例与验证层](06-vulkan-instance-chi.md)。
