# 引擎主循环

> **同步动手里程碑：** 你能逐行讲清 Afire 的 `Engine::Run`，并说明为什么 `PresentFrame` 在 `OnRender` 之后。

**你将学会：**

- 按正确顺序实现轮询 → 更新 → 渲染 → 呈现。
- 测量增量时间，并把 `FrameTiming` 传给玩法。
- 把帧缓冲尺寸变化接到延迟的交换链重建上。

## 1. 我们要解决的问题

**引擎循环**是每个实时应用的心跳。游戏不像网页那样靠回调驱动——它们跑一个 `while` 循环，推进模拟时间并提交帧，直到用户关掉窗口。

顺序错了，就会出现很细的 bug：输入晚一帧、GPU 在场景数据写完之前就去读，或者交换链图像在录制中途被重建。Afire 的 `Engine::Run` 是权威参照。这一章把它走一遍，让你的迷你引擎在第 I 部分继续加 Vulkan 对象之前，先和它同形。

打开 `src/Engine.cpp`，阅读时一直留着它。

### 用大白话说游戏循环

每款电子游戏都是一个 `while` 循环：

```cpp
while (window is open) {
    float dt = time since last frame;
    read keyboard/mouse;
    update game world using dt;
    build what to draw this frame;
    tell GPU to draw it;
    show result on screen;
}
```

在应用层，实时渲染**就是**这些。Vulkan 代码活在“告诉 GPU 去画”里面。Afire 把职责拆开：

| 循环阶段 | Afire 函数 | 层 |
|------------|----------------|-------|
| 轮询事件 | `glfwPollEvents` | 平台 |
| 更新 | `game->OnUpdate(dt)` | 玩法 / ECS |
| 构建绘制列表 | `game->OnRender` → `SceneSubmit` | 渲染准备（CPU） |
| GPU + 呈现 | `renderer->PresentFrame()` | Vulkan |

**为什么 `OnRender` 在 `PresentFrame` 之前：** 渲染器在录制命令缓冲之前，需要一份已经完成的 `SceneRenderParams` 快照。如果你先调 `PresentFrame`，GPU 会重画上一帧的场景。

**为什么 `OnUpdate` 在 `OnRender` 之前：** 第 N 帧的相机和物体位置必须反映这一帧已经处理过的输入，而不是上一帧的。

### 给初学者的增量时间（`dt`）

`dt` 是自上一帧以来经过的秒数。60 FPS 时，`dt ≈ 0.0167`。用它移动物体，速度才不随帧率变：

```text
position += velocity * dt;   // meters per second, not per frame
```

Afire 把 `FrameTiming` 传给 `OnUpdate`，这样示例和玩法系统共用同一只钟。

## 1b. 概念深挖 —— `Engine::Run` 内部的阶段顺序

### 为什么循环顺序是契约，不是建议

引擎循环看起来简单得骗人：一个 `while` 里半打调用。每个调用的位置都承重。`PollEvents` 必须最先跑，这样 `BeginFrame` 计算边沿触发按键之前，输入已经反映操作系统状态。`OnUpdate` 必须在 `OnRender` 之前，因为快照描述的是第 *N* 帧，而第 *N* 帧的模拟已经用过这一帧的输入。`PresentFrame` 必须最后，因为命令录制读的是 `OnRender` 期间写下的 `SceneRenderParams`——先呈现的话，显示的会是过期几何。

Afire 用 `std::chrono::steady_clock` 算增量时间，因为 NTP 调整墙钟时 `system_clock` 会跳，物理积分器会被撑爆。`FrameTiming` 把 `deltaTimeSeconds`、`totalTimeSeconds` 和 `frameIndex` 捆在一起，每个子系统共用这一只钟，而不是各自临时去调 `glfwGetTime()`。

尺寸变化是个微妙的例外：在某些平台上，GLFW 可能不在主线程上触发帧缓冲回调，所以 Afire 只把 `framebufferResized = true` 设上，并在下一次 `DrawFrame` 的**开头**、栅栏等待之后重建交换链——绝不在回调自己里面重建。

### 单帧时间线（Afire）

```text
time ─────────────────────────────────────────────────────────────►

PollEvents   BeginFrame   OnUpdate      OnRender       PresentFrame
    │             │           │             │                 │
    │             │      physics/input  SceneSubmit      acquire/submit/present
    │             │           │             │                 │
    └─ OS events  └─ edges    └─ dt ────────┴─ snapshot ──────┘
```

| 挂钩 | 发生在谁之前 | 不可以 |
|------|-------------|----------|
| `OnUpdate` | `OnRender` | 调用 `SetSceneRenderParams` |
| `OnRender` | `PresentFrame` | 跑与画面无关的重物理 |
| `PresentFrame` | 下一次轮询 | 假定尺寸变化中途交换链仍然有效 |

### `FrameTiming` —— 整帧共用一只钟

```cpp
// include/afire/engine/FrameTiming.hpp (lines 7–11)
struct FrameTiming {
    float deltaTimeSeconds = 0.0F;
    float totalTimeSeconds = 0.0F;
    std::uint64_t frameIndex = 0;
};
```

示例用 `timing.deltaTimeSeconds` 乘速度；叠加层代码用 `frameIndex` 做分析挂钩。

### 核心迭代 —— 只留要点

```cpp
// src/Engine.cpp (lines 132–200, abbreviated)
        while (!window.ShouldClose()) {
            window.PollEvents();
            input->BeginFrame();

            const auto now = Clock::now();
            const float deltaSeconds = std::chrono::duration<float>(now - previous).count();
            previous = now;
            totalSeconds += deltaSeconds;

            const FrameTiming timing{deltaSeconds, totalSeconds, frameIndex};

            game->OnUpdate(timing, *engineContext);
            audio.PumpFrame(timing.deltaTimeSeconds);

            Ui::UiSystem::Get().OnEnginePreRender(window, *input, timing.deltaTimeSeconds);

            game->OnRender(renderFrame, *engineContext);

            Ui::UiSystem::Get().OnEnginePostRender();

            renderer->PresentFrame();
            ++frameIndex;
        }
```

### 延迟重建 —— 回调里只设标志，在 `DrawFrame` 里重建

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 429–437)
void VulkanRenderer::NotifySwapchainResize() {
    framebufferResized = true;
}

void VulkanRenderer::DrawFrame() {
    if (framebufferResized) {
        framebufferResized = false;
        RecreateSwapchain();
        return;
    }
```

提前 `return` 会跳过向刚刚销毁的交换链图像录制命令——初学者在帧中途重建时，常见的崩溃就出在这里。

## 2. 核心概念

### 标准循环形状

每套引擎的骨架都一样：

```text
while (!window.ShouldClose()) {
    PollEvents();
    BeginFrame();          // input edge detection
    OnUpdate(dt);          // simulation — no Vulkan
    OnRender();            // build SceneRenderParams
    PresentFrame();        // GPU + display
}
```

增量时间：`dt = now - previous`，用**稳定时钟**（`std::chrono::steady_clock`），不用 `system_clock`。帧序号递增，供分析、回放挂钩和确定性噪声种子使用。

### IGame 的生命周期

| 挂钩 | 何时 | 不可以 |
|------|------|----------|
| `OnAttach` | 一次，循环之前 | 调用 Vulkan |
| `OnUpdate` | 每一帧 | 直接填写最终的 GPU 缓冲 |
| `OnRender` | 每一帧，更新之后 | 跑与画面无关的重物理 |
| `OnDetach` | 一次，循环之后 | — |

Afire 在 `EngineContext` 和渲染器都存在之后才调用 `OnAttach`，所以示例可以查询可绘制尺寸并注册输入。

### 尺寸变化的处理

在某些平台上，GLFW 会在另一条线程上触发 `framebuffer size` 回调。Afire 设一个**标志**，而不是在回调里重建交换链：

```text
GLFW resize callback → NotifySwapchainResize() → framebufferResized = true
Next DrawFrame()     → RecreateSwapchain() if flag set
```

在回调里重建，有可能和帧中途的主线程死锁。

### 循环里的子系统挂钩

Afire 为音频和 UI 插入固定点，而不把游戏代码弄脏：

| 调用 | 用途 |
|------|---------|
| `audio.PumpFrame(dt)` | 模拟之后推动音频流 |
| `UiSystem::OnEnginePreRender` | 场景提交之前做 UI 布局 |
| `UiSystem::OnEnginePostRender` | 游戏渲染挂钩之后做 UI |

你的引擎一开始可以没有这些；先放上空调用，后面几部分就能干净地插进来。

### FrameTiming 结构体

传给 `OnUpdate`：

```cpp
struct FrameTiming {
    float deltaTimeSeconds;
    float totalTimeSeconds;
    std::uint64_t frameIndex;
};
```

用 `deltaTimeSeconds` 做移动（`position += velocity * dt`）。用 `totalTimeSeconds` 做周期性效果。**不要**在随便哪个组件里调 `glfwGetTime()`——时间集中在循环里。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 在哪里落实。

### Engine::Run 里只有一个 while 循环

**对应概念：** 标准循环形状

**决策：** 一个循环拥有轮询、更新、渲染、呈现

**原因：** 多个循环（例如内层固定步长、外层渲染）会让输入采样和呈现失步，除非设计得非常小心。Afire 在示例里用可变步长，求的是简单。

**在 Afire 里：** `src/Engine.cpp` —— `Impl::Run` 的 while 循环。

### IGame 上的虚函数挂钩

**对应概念：** IGame 生命周期

**决策：** 示例重写 `IGame`，不重写 `Engine`

**原因：** `Engine` 保持封闭；新游戏作为单独的翻译单元交付。测试可以注入一个模拟的 `IGame`。

**在 Afire 里：** `include/afire/engine/IGame.hpp`。

### 回调 → NotifySwapchainResize

**对应概念：** 尺寸变化处理

**决策：** 把重建推迟到下一次 `DrawFrame`

**原因：** Vulkan 要求在销毁交换链之前 `vkDeviceWaitIdle`；安全点是栅栏等待之后、帧的开头。

**在 Afire 里：** `src/Engine.cpp` 第 110–112 行 —— 尺寸回调；`VulkanRenderer::DrawFrame` 检查 `framebufferResized`。

### 在 OnRender 之后呈现

**对应概念：** 帧阶段

**决策：** `renderer->PresentFrame()` 是这一轮的最后一步

**原因：** GPU 录制去读 `SceneRenderParams` 之前，`OnRender` 必须先把它们写完。

**在 Afire 里：** `src/Engine.cpp` —— 先 `OnRender`，再 `PresentFrame`。

### 用稳定时钟算 dt

**对应概念：** FrameTiming

**决策：** 增量时间用 `std::chrono::steady_clock`

**原因：** 它单调——NTP 调整不会把 `dt` 缩没或撑爆。

**在 Afire 里：** `src/Engine.cpp` —— `using Clock = std::chrono::steady_clock`。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Afire 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `src/Engine.cpp`
- `include/afire/engine/IGame.hpp`
- `include/afire/engine/FrameTiming.hpp`
- `include/afire/render/core/VulkanRenderer.hpp`

### 第 1 步 —— 读循环开头

进入 `while` 之前，Afire 挂上游戏并初始化计时状态：

```cpp
// src/Engine.cpp (lines 115–130)
    void Run() {
        if (!game) {
            return;
        }
        autoRecordPending = !runOptions.autoRecordPath.IsEmpty();
        EmptyRenderFrame renderFrame;
        if (ISceneProvider* sceneHost = dynamic_cast<ISceneProvider*>(game.Get())) {
            engineContext->SetSceneBinding(&sceneHost->GetScene());
        }
        game->OnAttach(*engineContext);
        (void)audio.Startup();

        using Clock = std::chrono::steady_clock;
        auto previous = Clock::now();
        float totalSeconds = 0.0F;
        std::uint64_t frameIndex = 0;
```

`OnAttach` 才是生成实体、加载场景、缓存 `IEngineContext` 指针的地方——不是你的示例类的构造函数。

### 第 2 步 —— 核心迭代体

要点序列（截图和录像的快捷路径已裁掉）：

```cpp
// src/Engine.cpp (lines 132–200, abbreviated)
        while (!window.ShouldClose()) {
            window.PollEvents();
            input->BeginFrame();

            const auto now = Clock::now();
            const float deltaSeconds = std::chrono::duration<float>(now - previous).count();
            previous = now;
            totalSeconds += deltaSeconds;

            const FrameTiming timing{deltaSeconds, totalSeconds, frameIndex};

            game->OnUpdate(timing, *engineContext);
            audio.PumpFrame(timing.deltaTimeSeconds);

            Ui::UiSystem::Get().OnEnginePreRender(window, *input, timing.deltaTimeSeconds);

            game->OnRender(renderFrame, *engineContext);

            Ui::UiSystem::Get().OnEnginePostRender();

            renderer->PresentFrame();
            ++frameIndex;
        }
```

**同步动手：** 在 `PresentFrame` 上设断点，确认它每个垂直消隐周期命中一次（开了垂直同步时）。

### 第 3 步 —— 追踪尺寸变化的接线

构造函数注册回调：

```cpp
        window.SetFramebufferResizeCallback([this](int /*width*/, int /*height*/) {
            renderer->NotifySwapchainResize();
        });
```

`DrawFrame` 在开头处理它：

```cpp
    if (framebufferResized) {
        framebufferResized = false;
        RecreateSwapchain();
        return;
    }
```

如果没有这个提前的 `return`，命令会被录进已经销毁的交换链图像。

### 第 4 步 —— 在你的引擎里写一个最小循环

哪怕还没有 Vulkan，先放上桩：

```cpp
while (!window.ShouldClose()) {
    window.PollEvents();
    float dt = clock.Tick();
    game.OnUpdate(dt);
    game.OnRender();
    renderer.PresentFrame(); // no-op until Part I complete
}
```

先和 Afire 的顺序对齐，再加复杂度。

### 第 5 步 —— 测量帧时间

每 60 帧打一次 `timing.deltaTimeSeconds`。60 FPS 时期望大约 0.0167。尖峰超过 0.033 意味着你错过了一个垂直同步周期——早点开始分别分析 `OnUpdate` 和 `PresentFrame`。

## 5. 它和引擎其余部分如何衔接

第 **I** 部分第 5–10 章实现 `PresentFrame` 内部发生的事。第 **II** 部分让 `OnRender` 填上真正出现在屏幕上的绘制。第 **V** 部分在 `OnUpdate` 里经 `IEngineContext::GetInput()` 读取输入。

循环顺序永远不变——变的只是每个挂钩里面的工作。

## 6. 易错点与调试

- **在 GLFW 回调里写玩法** —— 顺序就破了；把事件排队，在 `OnUpdate` 里处理。
- **`PresentFrame` 调两次** —— 撕裂或验证错误；每一轮循环恰好一次。
- **第一帧增量为零** —— 物理里如果要做除法，自己守住；Afire 在第 1 帧仍然会传入一个很小的 dt。
- **在回调里重建交换链** —— 用 Afire 这种延迟标志的做法。

## 7. 练习

1. 在 AfireDemo 运行时改变窗口大小——确认不崩溃；解释这两步标志路径。
2. 打印 `frameIndex`，确认它每帧加 1。
3. 在本地构建里临时对调 `OnUpdate` 和 `OnRender`——描述画面上什么坏了。
4. 找到 `ISceneProvider` 用在哪里——哪些示例继承了它？

## 小结

`Engine::Run` 是轮询 → 输入 → 更新 → 渲染 → 呈现，外加延迟的交换链重建和集中的 `FrameTiming`。学 Vulkan 细节之前，先把这个形状抄进你的引擎——循环是其余一切挂上去的脊梁。

---

下一章：[用 GLFW 创建窗口](05-window-glfw-chi.md)。
