# 循环中的输入

> **跟着做的里程碑：** 你能画出 Spark 从 `PollEvents` 经 `OnUpdate` 到 `PresentFrame` 的帧顺序，并标出输入在哪里被快照。

**本章你会学会：**

- 把输入轮询和 `BeginFrame` 放在主循环的正确位置。
- 把 `IEngineContext` 传进游戏更新和渲染钩子。
- 在游戏逻辑之前处理引擎级热键。
- 在模拟之后、渲染之前接入 UI 输入。

## 1. 要解决的问题

输入不是后台服务——它 **与帧同步**。在轮询事件之前读键，你看到的是过期状态。UI 在游戏消费捕获之前读输入，焦点就会打架。渲染跑在更新之前，你会用这一帧的摄像机去显示上一帧的世界。

Spark 的 `Engine::Run` 循环固定了一套所有演示都用的规范顺序。本章是第五部分每个摄像机和控制器都假定的 **时间契约**。

### 帧顺序速查（入门）

把一帧游戏想成一条 **管线**——每一步消费上一步的输出：

```text
while (running) {
  PollEvents()              // 1. OS → GLFW queue (MUST be first)
  input.BeginFrame()        // 2. snapshot keys/mouse
  engine.HandleHotkeys()    // 3. F11 fullscreen, etc.
  game.OnUpdate(dt, ctx)    // 4. movement, physics, camera
  ui.BeginFrame()           // 5. ImGui wants input after game
  game.OnRender(ctx)        // 6. build SceneRenderParams
  renderer.PresentFrame()   // 7. GPU + swapchain
}
```

**为什么顺序重要：**

| 错误顺序 | 症状 |
|-------------|---------|
| 在 PollEvents 之前更新 | 输入滞后一帧 |
| 在 PollEvents 之前 BeginFrame | 错过按键松开 |
| 捕获时 UI 在游戏之前 | 摄像机和菜单抢鼠标 |
| 在 Update 之前渲染 | 摄像机比玩家晚一帧 |

**`IEngineContext`** 把同一个 `IInput&` 传进 `OnUpdate`——摄像机代码自己绝不轮询 GLFW。

## 1b. 概念深入 — Engine::Run 的帧顺序

### Engine.cpp 里的规范循环

Spark 的生产循环为每个演示固定输入时序：

```cpp
// src/Engine.cpp (simplified)
while (!window.ShouldClose()) {
    window.PollEvents();
    input->BeginFrame();
    // engine hotkeys (F3 overlay, F9 record, F12 screenshot)
    game->OnUpdate(timing, *engineContext);
    Ui::UiSystem::Get().OnEnginePreRender(window, *input, timing.deltaTimeSeconds);
    game->OnRender(renderFrame, *engineContext);
    Ui::UiSystem::Get().OnEnginePostRender();
    renderer->PresentFrame();
}
```

`PollEvents` **必须** 在 `BeginFrame` 之前——否则 GLFW 队列是过期的，边沿检测会错过自上一帧以来发生的松开。

### 先更新再渲染

在 `OnUpdate` 里算出的摄像机矩阵（或 `OnRender` 期间的场景提交）必须反映 **同一帧** `BeginFrame` 快照里的输入。用这一帧的鼠标增量去渲染上一帧的 `viewProj`，会产生抖动——快速转飞行摄像机时尤其明显。

### UI 在玩法之后读输入

`OnEnginePreRender` 在 `OnUpdate` 之后跑 ImGui，于是捕获了光标的游戏先消费鼠标增量。菜单打开并释放捕获时，UI 拿到干净的光标坐标，摄像机不会把增量抢走。

### 传给 OnUpdate 的 FrameTiming

`FrameTiming` 带着 `deltaTimeSeconds`、`totalTimeSeconds` 和 `frameIndex`——飞行摄像机乘 `moveSpeed * deltaSeconds`；场景提交里的昼夜驱动用同一只时钟的 `sceneTimeSeconds`。

## 2. 核心概念

### 一帧的时间线

```text
┌─────────────────────────────────────────────────────────────────┐
│ 1. PollEvents()          ← OS → GLFW queue                      │
│ 2. input.BeginFrame()    ← snapshot curr/prev, mouse delta      │
│ 3. Engine hotkeys        ← F12 screenshot, F3/F4 FPS overlay    │
│ 4. game->OnUpdate()      ← simulation, cameras, gameplay      │
│ 5. audio.PumpFrame()                                                 │
│ 6. UiSystem::OnEnginePreRender()  ← UI input + layout           │
│ 7. game->OnRender()      ← build SceneRenderParams              │
│ 8. UiSystem::OnEnginePostRender()                                 │
│ 9. renderer->PresentFrame()                                       │
└─────────────────────────────────────────────────────────────────┘
```

玩法的输入在第 4 步读取。UI 可以在第 6 步用更新后的焦点状态再读一次。

### 引擎构造时的接线

```cpp
Impl::Impl(UniquePtr<IGame> ownedGame)
    : window{}
    , renderer(MakeUnique<VulkanRenderer>(window))
    , input(MakeUnique<GlfwInput>(window.Handle()))
    , engineContext(MakeUnique<EngineContext>(window, *renderer, *input, audio))
    , game(MoveTemp(ownedGame)) {
    input->WireToWindow(window);
}
```

`EngineContext` 持有窗口、渲染器、**输入** 和音频的引用。生命周期：输入随引擎实现一起消亡。

### 传给游戏的 FrameTiming

```cpp
struct FrameTiming {
    float deltaTimeSeconds;
    float totalTimeSeconds;
    std::uint64_t frameIndex;
};
```

摄像机用 `deltaTimeSeconds` 乘移动。鼠标观察常常 **忽略** dt（按像素的原始灵敏度），但也可以缩放以求一致。

`frameIndex > 0` 守卫避免捕获切换后第一帧的鼠标尖峰——演示在 `AddLook` 之前检查。

### IGame 契约

```cpp
class IGame {
public:
    virtual void OnUpdate(const FrameTiming& timing, IEngineContext& context) = 0;
    virtual void OnRender(const RenderFrame& frame, IEngineContext& context) = 0;
};
```

- **OnUpdate** — 输入、物理、ECS 节拍、摄像机积分
- **OnRender** — 填 `SceneRenderParams`，不做模拟

拆开之后，模拟相对该帧的输入快照是确定的。

### 引擎热键（在游戏之前）

`Engine.cpp` 处理全局键：

| 键 | 动作 |
|-----|--------|
| F12 | 截图 |
| F3 / F4 | 切换 FPS 叠加层 |
| F9 | 切换录像 |

在 `BeginFrame` 之后、`OnUpdate` 之前用 `IsKeyPressedThisFrame` 处理——引擎先检查的话，游戏就不会意外吃掉这些键（同一份输入，顺序重要）。

### UI 输入通道

`UiSystem::OnEnginePreRender(window, input, dt)` 跑在游戏更新 **之后**，于是：

- FPS 模式里游戏先拥有捕获
- 未捕获时 UI 仍能处理点击
- 布局用最新的窗口尺寸

把编辑器 UI 和飞行摄像机合在一起的章节，要把这一点写进文档。

### 增量时间的来源

```cpp
const double now = glfwGetTime();
const float deltaSeconds = static_cast<float>(now - lastTime);
lastTime = now;
```

调试器断点上要钳住极端的 dt——可选的生产加固，并非所有演示都有。

### ShouldClose 与退出

循环条件是 `!window.ShouldClose()`——ESC 或关窗口经 GLFW 回调设置标志。除非菜单需要，游戏不必轮询 ESC。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 落在哪里。

### 严格先 Poll 再 BeginFrame

**概念：** 帧时间线

**决策：** 绝不交错；FlyCamera 头文件里写了文档

**原因：** 边沿检测和鼠标增量依赖新鲜的轮询。

**Spark 中：** `Engine.cpp` 的 while 循环顶部。

### 先更新再渲染

**概念：** IGame 契约

**决策：** 同一帧先 `OnUpdate` 再 `OnRender`

**原因：** 渲染快照反映模拟之后的变换和摄像机。

**Spark 中：** 全部演示。

### UI 在游戏更新之后

**概念：** UI 输入通道

**决策：** `OnEnginePreRender` 夹在更新和渲染之间

**原因：** 玩法捕获优先；未捕获时 UI 仍收到事件。

**Spark 中：** `UiSystem.cpp` 钩子。

### 上下文捆住输入

**概念：** 引擎构造

**决策：** `EngineContext` 暴露 `GetInput()`

**原因：** 游戏的单一注入点；没有全局。

**Spark 中：** `EngineContext.hpp`。

### 用 frameIndex 做第一帧守卫

**概念：** FrameTiming

**决策：** 从循环开始的单调计数器

**原因：** 跳过启用捕获那一帧的虚假鼠标增量。

**Spark 中：** `ThreeDDemo`、`CharacterCameraDemo`。

## 4. 实现走读

### 本章会碰到的 Spark 文件

- `src/Engine.cpp`
- `include/spark/engine/Engine.hpp`
- `include/spark/engine/IGame.hpp`
- `include/spark/engine/FrameTiming.hpp`
- `src/spark/ui/runtime/UiSystem.cpp`

### 步骤 1 — 跟踪一次迭代

在 `PollEvents`、`BeginFrame`、`OnUpdate`、`PresentFrame` 下断点。单步走一帧。

### 步骤 2 — 打乱顺序的实验

暂时在 `PollEvents` 之前调用 `BeginFrame`——观察一帧的输入滞后。

### 步骤 3 — 测量更新与渲染时间

打印耗时——输入 / 摄像机应当活在更新里，而不是渲染里。

### 步骤 4 — 双消费者测试

同时开 FPS 捕获和 UI 叠加层——切换捕获时确认谁收到鼠标。

### 步骤 5 — 空游戏桩

最小的 `IGame` 只打印 `IsKeyDown(W)`——不卷入 Vulkan 复杂度，确认循环接线。

## 5. 与引擎其余部分的衔接

第 **5–9** 章跑在 `OnUpdate` 内部。第 **10** 章在 `OnRender` 或提交辅助函数里写摄像机矩阵。第 **一** 部分的帧同步（`PresentFrame`）在渲染之后收束循环。

循环顺序是 **基础设施**——改它会弄坏每一章摄像机。

## 6. 陷阱与调试

- **输入滞后一帧** — BeginFrame 在 PollEvents 之前。
- **在 OnRender 里做模拟** — 违反契约；摄像机随垂直同步卡顿。
- **双重更新** — 从渲染路径调用游戏更新。
- **Dt 爆炸** — 断点暂停；钳住增量。
- **UI 抢走按键** — 焦点顺序；检查 UI 预渲染何时运行。

## 7. 练习

1. 画出 Spark 帧的 ASCII 时间线，并加上你的游戏额外系统。
2. 加引擎热键 F5 重载着色器——它该放在循环的哪里？
3. 为什么音频 `PumpFrame` 在更新之后，而不是之前？
4. 只用 `FrameTiming`、只在更新里实现帧时间图。
5. 比较单线程循环和输入线程——一段话写利弊。

## 小结

Spark 的主循环轮询 GLFW 事件，用 `BeginFrame` 快照输入，跑引擎热键，带着 `FrameTiming` 和 `IEngineContext` 更新游戏，泵音频，处理 UI 输入，渲染，然后呈现。游戏只在 `BeginFrame` 之后的 `OnUpdate` 里读输入。加摄像机、物理或网络时，保持这个顺序。

---

下一章：[摄像机数学](04-camera-math-chi.md)。
