# 引擎架构一览

> **同步动手里程碑：** 你能说出 Spark 的四层，列出 `VulkanRenderer` 组合了什么，并说明为什么要有 `IEngineContext`。

**你将学会：**

- 把 Spark 的模块对应到平台、游戏、渲染前端和渲染后端。
- 用 `IEngineContext` 和 `IFramePresenter` 解释依赖倒置。
- 顺着一帧，从 GLFW 轮询追到 `vkQueuePresentKHR`。

## 1. 我们要解决的问题

第 1 章给出了三层心智模型：模拟 → 描述 → 呈现。这一章补上**模块边界**——用文件夹和类把这个模型钉在代码里。

没有边界的话，一份 Vulkan 教程会塌成单个 `main.cpp`，里面混着 GLFW 回调、玩法和 `vkCreateGraphicsPipeline`。每加一个功能都是一次合并冲突。Spark 把职责拆成包含关系明确的小类型，避开这件事。第 I 部分你的任务不是背下每一个类，而是知道**哪一层拥有哪件事**，这样你在做自己的引擎时还能在仓库里找路。

阅读时把这两个头文件并排打开：

- `include/spark/engine/IEngineContext.hpp` —— 游戏代码可以调用什么
- `include/spark/render/core/VulkanRenderer.hpp` —— GPU 后端拥有什么

它们 `#include` 列表的差别，就是这套架构。

### 给初学者的四层

Spark 把代码分成你应该早点记住的几层：

```text
┌─────────────────────────────────────────────┐
│  Platform (GLFW, files, time)               │
├─────────────────────────────────────────────┤
│  Game / ECS (GameWorld, components, demos)  │
├─────────────────────────────────────────────┤
│  Render frontend (SceneSubmit, snapshots)   │
├─────────────────────────────────────────────┤
│  Render backend (VulkanRenderer, passes)    │
└─────────────────────────────────────────────┘
```

| 层 | 可以包含 Vulkan 头文件吗？ | 例子 |
|-------|----------------------------|---------|
| 平台 | 否 | `Window`、`GlfwInput` |
| 游戏 | 否 | `CharacterCameraDemo`、`MeshComponent` |
| 渲染前端 | 否 | `SceneSubmit`、`SceneRenderParams` |
| 渲染后端 | **可以** | `VulkanRenderer`、`VulkanScenePipeline` |

**依赖规则：** 上层向下调用；后端从不包含游戏示例的头文件。`IEngineContext` 是游戏用来推送 `SceneRenderParams` 的窄接口，这样游戏不必链接每一个 Vulkan 通道。

### 一帧怎样穿过这些层

```text
GLFW poll
  → Engine::Run
      → game->OnUpdate        (Game layer)
      → game->OnRender        (Game builds scene via Submit — frontend)
      → context.SetSceneRenderParams
      → renderer->PresentFrame (VulkanRenderer — backend)
          → DrawFrame → RecordSceneCommandBuffer
```

在一个 3000 行的文件里迷路时，先问：**我在哪一层？** 如果玩法在调 `vkCmdDraw`，架构已经漏了。

## 1b. 概念深挖 —— Spark 怎样守住层边界

### 接口是编译期的防火墙

Spark 的四层不只是文件夹名字，它们是**包含图上的约束**。把 `IGame.hpp` 和 `VulkanRenderer.hpp` 并排打开：游戏头文件列的是 ECS 和数学类型；渲染器头文件拉进十几个通道类和 `<vulkan/vulkan.h>`。如果某个示例直接 `#include` 渲染器，你一改阴影通道，每个玩法 `.cpp` 都要重编，几天之内就会出现循环依赖。

依赖倒置用两个窄端口解决这件事：`IEngineContext`（游戏调用的）和 `IFramePresenter`（循环用来做 GPU 工作的）。`EngineContext` 是一个**门面**，它同时认识 `Window` 和 `IFramePresenter`，但既不暴露 Vulkan 类型，也不暴露内部通道对象。`VulkanRenderer` 实现呈现器，并拥有组合关系——设备上下文、帧同步、不透明通道、色调映射——而不是从游戏代码继承下来。

`Engine::Impl` 里的构造顺序从依赖图的底部往上：先是窗口（surface 扩展），然后是渲染器（它在内部把 Vulkan 拉起来），再把输入和上下文接到两边。`Engine.cpp` 里没有 Vulkan 调用；渲染器构造函数是触发实例和设备初始化的唯一入口。

### 一帧、四层（包含关系隐含在图里）

```text
  Platform          Game              Frontend                 Backend
  ────────          ────              ────────                 ───────
  Window            IGame::OnUpdate   SceneSubmit              VulkanRenderer
  GlfwInput         components        SceneRenderParams        VulkanDeviceContext
       │                 │                   │                        │
       └─ PollEvents ────┴─ timing ─────────┴─ SetSceneRenderParams ─┴─ DrawFrame
```

| 层 | 是否 `#include <vulkan/vulkan.h>`？ | 调用到哪里 |
|-------|------------------------------|------------|
| 平台 | 否（GLFW surface 扩展只在链接期出现） | 操作系统 / GLFW |
| 游戏 | 从不 | `IEngineContext` |
| 前端 | 从不 | `SceneRenderParams`、提交辅助函数 |
| 后端 | 是 | `VkDevice`、通道、同步 |

### 引擎按依赖顺序把子系统接起来

```cpp
// src/Engine.cpp (lines 98–112)
    explicit Impl(UniquePtr<IGame> ownedGame)
        : window{}
        , renderer(MakeUnique<VulkanRenderer>(window))
        , input(MakeUnique<GlfwInput>(window.Handle()))
        , engineContext(MakeUnique<EngineContext>(window, *renderer, *input, audio))
        , game(MoveTemp(ownedGame)) {
        input->WireToWindow(window);
        renderer->GetImGuiLayer().InstallPlatformCallbacks(window);
        engineContext->BindImGuiLayer(renderer->GetImGuiLayer());
        // ...
        window.SetFramebufferResizeCallback([this](int /*width*/, int /*height*/) {
            renderer->NotifySwapchainResize();
        });
    }
```

### 游戏契约 —— 模拟与快照

```cpp
// include/spark/engine/IGame.hpp
class IGame {
public:
    virtual ~IGame() = default;

    virtual void OnAttach(IEngineContext& context) = 0;
    virtual void OnDetach() = 0;
    virtual void OnUpdate(const FrameTiming& timing, IEngineContext& context) = 0;
    virtual void OnRender(IRenderFrame& frame, IEngineContext& context) = 0;
};
```

### 渲染器组合各个通道；设备上下文是它的成员

`VulkanRenderer` 不是一块整料——它聚合职责集中的子系统，并把启动交给 `VulkanDeviceContext`：

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 43–49)
VulkanRenderer::VulkanRenderer(Window& inAppWindow) : deviceContext(inAppWindow), boundWindow(&inAppWindow) {
    shaderLoader.SetDevice(device());

    CreateCommandPool();
    CreatePersistentSceneResources();
    RecreateSwapchain();
    frameSync.Create(device());
```

以后加功能（粒子、UI）时，加一个通道对象。不要让单个渲染器翻译单元无边界地胀大。

## 2. 核心概念

### 依赖倒置

高层游戏代码依赖**抽象**，不依赖 Vulkan 类：

```text
  IGame ──uses──> IEngineContext ──uses──> IFramePresenter
                      │                         │
                      ▼                         ▼
                 EngineContext            VulkanRenderer
                 (facade)                 (implements)
```

`IGame::OnUpdate` 永远看不到 `VkDevice`。`VulkanRenderer` 从不查询 `GameObject` 组件——它只读 `SceneRenderParams`。两边都依赖声明在 `include/spark/engine/` 下的接口。这就是**依赖倒置原则**：稳定的抽象坐在易变的实现之间。

### Spark 的目录布局

Spark 在仓库里照着四层模型来放代码：

| 层 | Spark 路径 | 可以包含 Vulkan 吗？ |
|-------|------------|---------------------|
| 平台 | `render/platform/Window.hpp`、`engine/GlfwInput.hpp` | 仅 surface 扩展 |
| 游戏 | `ecs/`、`scene/`、`demo/*Demo.cpp` | 从不 |
| 前端 | `engine/SceneRenderParams.hpp`、`scene/SceneSubmit.hpp` | 从不 |
| 后端 | `render/core/`、`render/gpu/`、`render/present/` | 可以 |

给你自己的引擎的规则：只有 `render/backend/` 树下的文件（Spark 用的是 `render/core/` 和 `render/gpu/`）才可以 `#include <vulkan/vulkan.h>`。

### 帧的各个阶段

每一帧都经过代价可以量出来的几个阶段：

| 阶段 | Spark 调用 | 典型工作 |
|-------|-----------|--------------|
| 轮询 | `window.PollEvents()` | GLFW / 操作系统事件 |
| 输入 | `input->BeginFrame()` | 边沿触发的按键 |
| 更新 | `game->OnUpdate(timing, ctx)` | 模拟 |
| 渲染准备 | `game->OnRender(frame, ctx)` | 构建 `SceneRenderParams` |
| GPU | `renderer->PresentFrame()` → `DrawFrame` | 录制 + 提交 + 呈现 |

```text
Poll → BeginFrame → OnUpdate → OnRender → PresentFrame
         ↑ simulation only    ↑ snapshot    ↑ all Vk* work
```

Spark 在主线程上录制命令缓冲。Vulkan 允许工作线程录制（第 XVI 部分）；在那之前，单线程让调试保持简单。

### 初始化依赖图

GPU 对象必须按依赖顺序创建：

```text
Window → VkInstance → VkSurfaceKHR → VkPhysicalDevice → VkDevice
    → VkSwapchainKHR → VkRenderPass → VkPipeline → VkCommandBuffer
```

销毁时走**相反**的顺序。Spark 把左半支集中在 `VulkanDeviceContext` 的构造函数里，交换链重建则放在 `RecreateSwapchain()`。像 `VUID-vkDestroyDevice-device-00378` 这样的验证错误，通常意味着你违反了这张图。

### 组合，而不是一整块

`VulkanRenderer` 不是一个包办一切的巨型类。它**组合**职责集中的子系统：

| 子系统 | 职责 |
|-----------|----------------|
| `VulkanDeviceContext` | 实例、设备、交换链图像 |
| `VulkanFrameSync` | 栅栏、信号量、获取与呈现 |
| `VulkanPresentRenderPass` | 交换链与 HDR 渲染通道 |
| `VulkanSceneOpaquePass` | 受光网格绘制 |
| `VulkanDirectionalShadowPass` | 阴影深度图 |

每个子系统的公开 API 都很窄。加功能（粒子、UI）时，你加一个通道对象，而不是把渲染器文件胀到一万行。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 在哪里落实。

### 游戏代码依赖 IEngineContext，不依赖 VulkanRenderer

**对应概念：** 依赖倒置

**决策：** 向 `IGame` 暴露 `IEngineContext`，而不是 `VulkanRenderer&`

**原因：** 示例和单元测试可以换上一个空的呈现器。游戏头文件里没有 GPU 类型，所以你改着色器时，玩法的编译时间仍然很快。

**在 Spark 里：** `include/spark/engine/IGame.hpp` —— `OnUpdate` 和 `OnRender` 只接收 `IEngineContext&`。

### EngineContext 是一层薄门面

**对应概念：** 四层布局

**决策：** `EngineContext` 把 `SetSceneRenderParams` 转给呈现器，游戏代码不必包含 `VulkanRenderer.hpp`

**原因：** 门面是唯一同时认识 `Window` 和 `IFramePresenter` 的地方。游戏调用一个方法；后端收到快照。

**在 Spark 里：** `src/spark/engine/EngineContext.cpp` —— 通过委托给 `VulkanRenderer` 来实现 `IEngineContext`。

### VulkanRenderer 实现 IFramePresenter

**对应概念：** 帧阶段

**决策：** `PresentFrame()` 是 `Engine::Run` 里唯一的 GPU 入口

**原因：** 循环不该直接调 `DrawFrame`。尺寸变化、截图和录像的挂钩都活在呈现器接口上——所有示例共用一份稳定契约。

**在 Spark 里：** `VulkanRenderer` 继承 `IFramePresenter`；`Engine::Impl` 保存 `UniquePtr<VulkanRenderer>`，并把它传给 `EngineContext`。

### DeviceContext 与 Renderer 分开

**对应概念：** 初始化依赖图

**决策：** `VulkanDeviceContext` 拥有实例、设备和交换链；`VulkanRenderer` 拥有通道和命令缓冲

**原因：** 重建交换链会频繁碰到设备级资源。把 `VulkanDeviceContext` 隔开，重建逻辑就不会混进场景通道的代码。

**在 Spark 里：** `VulkanRenderer` 把 `VulkanDeviceContext deviceContext` 当作成员；构造函数接收 `Window&`，并先建好上下文。

### 示例实现 IGame，不改 Engine

**对应概念：** 组合

**决策：** `Engine` 是封闭的；游戏实现 `IGame`，或继承 `Game`

**原因：** 你不会为了一个新示例去分叉 `Engine.cpp`。`ThreeDDemo`、`SkyDemo` 等只重写虚函数挂钩。

**在 Spark 里：** `src/spark/demo/` —— 每个示例都是 `IGame` 的子类，由 `SparkDemo` 的 main 启动。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Spark 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/engine/Engine.hpp`
- `src/Engine.cpp`
- `include/spark/engine/IEngineContext.hpp`
- `include/spark/engine/IFramePresenter.hpp`
- `include/spark/render/core/VulkanRenderer.hpp`
- `include/spark/render/core/VulkanDeviceContext.hpp`

### 第 1 步 —— 读 Engine 的构造顺序

`Engine::Impl` 按依赖顺序构造子系统：先窗口，再渲染器（它创建 Vulkan），然后是输入和上下文。

```cpp
// src/Engine.cpp (lines 98–113)
    explicit Impl(UniquePtr<IGame> ownedGame)
        : window{}
        , renderer(MakeUnique<VulkanRenderer>(window))
        , input(MakeUnique<GlfwInput>(window.Handle()))
        , engineContext(MakeUnique<EngineContext>(window, *renderer, *input, audio))
        , game(MoveTemp(ownedGame)) {
        input->WireToWindow(window);
        renderer->GetImGuiLayer().InstallPlatformCallbacks(window);
        engineContext->BindImGuiLayer(renderer->GetImGuiLayer());
        Ui::UiSystem::Get().BindImGuiLayer(&renderer->GetImGuiLayer());
        Ui::UiSystem::Get().RegisterSparkNativeBackend();
        Ui::UiSystem::Get().RegisterDearImguiBackend();
        window.SetFramebufferResizeCallback([this](int /*width*/, int /*height*/) {
            renderer->NotifySwapchainResize();
        });
    }
```

注意：**`Engine.cpp` 里没有 Vulkan 调用**。设备初始化是由渲染器构造函数在内部触发的。

### 第 2 步 —— 看 IGame 的挂钩

游戏契约是四个虚方法。模拟和构建快照故意分开。

```cpp
// include/spark/engine/IGame.hpp
class IGame {
public:
    virtual ~IGame() = default;

    virtual void OnAttach(IEngineContext& context) = 0;
    virtual void OnDetach() = 0;
    virtual void OnUpdate(const FrameTiming& timing, IEngineContext& context) = 0;
    virtual void OnRender(IRenderFrame& frame, IEngineContext& context) = 0;
};
```

**同步动手：** 打开 `src/spark/demo/` 里的任意文件，找到它调用 `context.SetSceneRenderParams(...)` 的地方。这个调用属于 `OnRender`，不属于 `OnUpdate`。

### 第 3 步 —— 从呈现器追到 DrawFrame

`PresentFrame` 是公开名字；`DrawFrame` 是内部实现，里面有获取、录制、提交、呈现。

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 386–388, 398–415)
void VulkanRenderer::PresentFrame() {
    DrawFrame();
}

void VulkanRenderer::DrawFrame() {
    if (framebufferResized) {
        framebufferResized = false;
        RecreateSwapchain();
        return;
    }

    frameSync.WaitForCurrentFrameFence(device());

    const std::uint32_t currentFrame = frameSync.CurrentFrameIndex();
    // ... uploads, acquire image, record commands, submit, present ...
```

第 I 部分关注这个函数的后半段（同步 + 呈现）。第 II 部分填中间（渲染通道 + 绘制）。

### 第 4 步 —— 给 VulkanRenderer 的成员归类

扫一遍 `VulkanRenderer.hpp`，用第 2 节的子系统给每个成员贴标签：

| 成员（概念上） | 层 |
|---------------------|-------|
| `deviceContext` | 后端 —— 设备生命周期 |
| `frameSync` | 后端 —— 每帧同步 |
| `sceneOpaquePass` | 后端 —— 网格渲染 |
| `pendingScene` | 前端快照的拷贝 |

第一天不必认识每一个成员。要紧的是这个模式：**组合通道，不要什么都继承**。

### 第 5 步 —— 画你自己的层图

在纸上画四个框：平台、游戏、前端、后端。为一帧加上箭头：

```text
GlfwInput → IGame::OnUpdate → IGame::OnRender → SceneRenderParams
    → VulkanRenderer::SetSceneRenderParams → DrawFrame → swapchain
```

读第 I、II 部分时，把这张图放在眼前。

## 5. 它和引擎其余部分如何衔接

第 **I** 部分第 5–10 章自底向上实现后端那个框：窗口、实例、设备、交换链、同步。第 **II** 部分把 `SceneRenderParams` 接到 `vkCmdDrawIndexed`。第 **VII** 部分展示 ECS 怎样经 `SceneSubmit` 喂给前端。

以后觉得迷路，就回到这一章的层图，问自己：*这个文件属于哪一个框？*

## 6. 易错点与调试

- **在示例代码里包含 `VulkanRenderer.hpp`** —— 层就破了；只用 `IEngineContext`。
- **在 `OnUpdate` 里调用 `SetSceneRenderParams`** —— 把模拟和渲染数据耦在一起；既难测，又有 GPU 竞争的风险。
- **把玩法写进 `Engine::Run`** —— 该分叉的是示例，不是引擎；`Engine` 应当保持通用。
- **渲染器类变成一整块** —— 如果第 I 部分你的渲染器文件超过大约 800 行，现在就把设备上下文和同步拆出去。

## 7. 练习

1. 列出 `ThreeDDemo.cpp`（或任意示例）里的每一个 `#include`。确认没有一个拉进 `<vulkan/vulkan.h>`。
2. 数一数 `VulkanRenderer.hpp` 里有多少类是通道对象，多少是工具。
3. 在某个示例的 `OnUpdate` 和 `OnRender` 里临时加日志——确认每一帧都是 `OnRender` 在 `OnUpdate` 之后。
4. 找到 `NotifySwapchainResize` —— 解释为什么尺寸变化走一个标志，而不是在 GLFW 回调里直接重建。

## 小结

Spark 的架构是用接口连起来的四层：平台、游戏、渲染前端、渲染后端。`Engine` 把它们接在一起；`IGame` 对 Vulkan 一无所知；`VulkanRenderer` 对 ECS 一无所知。第 I 部分你打开的每一个文件，都应该能放进图上的某一个框。

---

下一章：[编译参考工程](03-building-spark-chi.md)。
