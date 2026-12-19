# 输入抽象

> **跟着做的里程碑：** 玩法代码通过 `IEngineContext::GetInput()` 查询 `IInput&`，不必包含 GLFW 头文件。

**本章你会学会：**

- 为键盘和鼠标定义与平台无关的输入接口。
- 区分按住的键和边沿触发的按下、松开。
- 经引擎上下文注入输入，便于测试和移植。
- 把光标坐标映射到帧缓冲像素，让 HiDPI 正确。

## 1. 要解决的问题

摄像机控制器、角色移动和 UI 都需要知道玩家这一帧按了什么。每个系统直接调用 `glfwGetKey`，会把玩法绑死在 GLFW 上，挡住无头单元测试，也让主机移植变得痛苦。

Afire 用 **`IInput`** 把依赖反过来——游戏依赖的是一个很小的虚接口。桌面构建用 **`GlfwInput`**；测试可以桩键；将来的平台换实现，不必碰 `FlyCamera` 或演示。

本章定义这份契约：有哪些查询、“这一帧”是什么意思，以及上下文如何把输入暴露给 `IGame::OnUpdate`。

### 给初学者的输入抽象

**问题：** 如果每个系统都直接调 GLFW，你就不能：

- 跑无头测试，伪造“W 被按下”
- 移植到主机而不重写每个摄像机
- 换输入后端（SDL、裸 X11）而不碰玩法

**做法：** `IInput` 是一层薄 **接口**——玩法提问，平台代码回答：

| 查询 | 含义 |
|-------|---------|
| `IsKeyDown(Key::W)` | W **此刻** 按住 |
| `WasKeyPressed(Key::Space)` | 只在 **这一帧** 刚按下（边沿） |
| `GetMouseDelta()` | 自上一帧以来的像素移动 |
| `GetCursorPosition()` | 帧缓冲像素里的鼠标位置 |

**边沿与按住：** 跳跃用 `WasKeyPressed(Space)`——如果用 `IsKeyDown`，按住空格会每帧都跳。

```text
Player code:
  if (input.WasKeyPressed(Key::Space)) velocity.y = jumpSpeed;

Engine provides:
  IInput& input = ctx.GetInput();  // GlfwInput on desktop
```

你绝不会在 `FlyCamera` 里 `#include <GLFW/glfw3.h>`——只在 `GlfwInput.cpp` 里包含。

## 1b. 概念深入 — IInput 虚契约

### 给玩法的最小表面积

```cpp
// include/afire/engine/IInput.hpp
class IInput {
public:
    virtual ~IInput() = default;
    [[nodiscard]] virtual bool IsKeyDown(int keyCode) const = 0;
    [[nodiscard]] virtual bool IsKeyPressedThisFrame(int keyCode) const = 0;
    [[nodiscard]] virtual float GetMouseDeltaX() const { return 0.0F; }
    [[nodiscard]] virtual float GetMouseDeltaY() const { return 0.0F; }
    virtual void SetCursorCaptured(bool capture) { (void)capture; }
    virtual void GetCursorFramebufferPixels(float& outX, float& outY, int w, int h) const;
};
```

使用 `GlfwInput` 时，键码是 **GLFW 的值**——`FlyCamera.cpp` 包含 `GLFW/glfw3.h` 只是为了 `GLFW_KEY_W` 常量，不是为了轮询。无头测试桩可以硬编码 `IsKeyDown` 的返回值，而不链接 GLFW。

### 边沿查询需要 BeginFrame

`IsKeyPressedThisFrame` 比较当前快照和上一份快照——在平台后端于 `PollEvents` 之后跑 `BeginFrame()` 之前，它没有意义。第 3 章写了顺序；违反它会产生粘键，或错过第一次按下。

### HiDPI 光标用可绘制像素

`GetCursorFramebufferPixels` 接受交换链宽高，让拾取和 UI 在 Retina 显示器上对齐 Vulkan 帧缓冲像素——窗口点坐标在缩放显示器上会差 2 倍。

### 引擎上下文注入

`IEngineContext::GetInput()` 返回这一帧同一个 `IInput&`。演示在 `OnUpdate` 里取 `IInput& input = ctx.GetInput()`——没有全局单例。UI（`UiInputRouter`）和玩法共享这个引用，但 UI 在帧里更晚才读输入（游戏更新之后）。

## 2. 核心概念

### 输入的适配器模式

```text
OS / GLFW  →  GlfwInput (concrete)  →  IInput (interface)  →  FlyCamera, UI, demos
```

玩法只包含 `afire/engine/IInput.hpp`——绝不包含 `GLFW/glfw3.h`。使用 `GlfwInput` 时，键码被文档化为 GLFW 的值，但接口本身是整数码，签名里没有 GLFW 类型。

### 电平查询与边沿查询

| 查询 | 何时为真 | 用途 |
|-------|-----------|----------|
| `IsKeyDown(code)` | 这一帧按住 | 移动（WASD）、冲刺 |
| `IsKeyPressedThisFrame(code)` | 现在按下，上一帧松开 | 切换捕获、一次性动作 |
| `IsMouseButtonDown(btn)` | 按钮按住 | 瞄准、拖拽 |
| `IsMouseButtonPressedThisFrame(btn)` | 点击开始 | 武器只开一枪 |
| `IsMouseButtonReleasedThisFrame(btn)` | 点击结束 | 松开拖拽 |

**电平** = 状态。**边沿** = 跳变。按下时跳，而不是按住一直跳——用边沿查询。按住 W 就移动——用电平查询。

边沿检测要求后端在 `BeginFrame()` 里快照上一帧状态（第 2 章）。

### IInput 的表面积

```cpp
class IInput {
public:
    virtual bool IsKeyDown(int keyCode) const = 0;
    virtual bool IsKeyPressedThisFrame(int keyCode) const = 0;

    virtual float GetMouseDeltaX() const { return 0.0F; }
    virtual float GetMouseDeltaY() const { return 0.0F; }
    virtual bool IsMouseButtonDown(int button) const { return false; }
    virtual bool IsMouseButtonPressedThisFrame(int button) const { return false; }
    virtual bool IsMouseButtonReleasedThisFrame(int button) const { return false; }
    virtual float GetScrollDeltaY() const { return 0.0F; }

    virtual void GetCursorFramebufferPixels(float& outX, float& outY,
        int drawableWidth = 0, int drawableHeight = 0) const;

    virtual void SetCursorCaptured(bool capture);
    virtual bool IsCursorCaptured() const { return false; }

    virtual bool TryGetClipboardUtf8(Utf8String& out) const { return false; }
    virtual void SetClipboardUtf8(const Utf8String& text) const;
};
```

只有键盘是纯虚函数——鼠标、滚轮、剪贴板有 **默认空操作**，最小桩也能编译。

### 经 IEngineContext 注入

```cpp
class IEngineContext {
public:
    virtual IInput& GetInput() = 0;
    virtual void GetFramebufferSize(int& w, int& h) const = 0;
    // presenter, audio, scene params...
};
```

演示在 `OnUpdate` 里收到上下文：

```cpp
void ThreeDDemo::Simulate(const FrameTiming& timing, IEngineContext& context) {
    IInput& in = context.GetInput();
    if (in.IsKeyPressedThisFrame(GLFW_KEY_F1)) { /* toggle capture */ }
}
```

`EngineContext` 在启动时接上真正的 `GlfwInput`。测试注入一个假的 `IInput` 子类。

### 帧缓冲像素里的光标

`GetCursorFramebufferPixels` 返回可绘制像素坐标——左上角为原点，Y 向下——与交换链范围对齐。在 Retina 显示器上，窗口坐标 ≠ 帧缓冲像素。把 `GetFramebufferSize` 得到的 `drawableWidth/Height` 传进去，UI 命中测试和拾取才能和渲染图像对齐。

### 给 FPS 观察用的光标捕获

`SetCursorCaptured(true)` 隐藏光标并启用相对鼠标运动（实现在 `GlfwInput`）。游戏在应用 `GetMouseDeltaX/Y` 之前检查 `IsCursorCaptured()`——编辑器模式在未捕获时可以用自由光标。

### 键码约定

使用 GLFW 后端时，键码是 `GLFW_KEY_*` 常量（例如 `GLFW_KEY_W = 87`）。在游戏层写进文档——除非你用枚举包一层常量，否则不要写魔数。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 落在哪里。

### 虚接口，而不是回调

**概念：** 适配器模式

**决策：** 每帧轮询的 `IInput` 查询

**原因：** 符合 Afire 的单线程更新循环；对教学引擎来说比事件队列简单。

**Afire 中：** `IInput.hpp`；游戏在 `OnUpdate` 里轮询。

### 可选功能给默认值

**概念：** IInput 表面积

**决策：** 鼠标 / 滚轮 / 剪贴板默认零或 false

**原因：** 无头测试替身只需实现 `IsKeyDown` / `IsKeyPressedThisFrame`。

**Afire 中：** `IInput.hpp` 里的内联默认。

### 上下文门面，而不是全局输入

**概念：** 经上下文注入

**决策：** `context.GetInput()`，不是单例

**原因：** 测试里可以有多个引擎实例；`OnUpdate` 签名里依赖是显式的。

**Afire 中：** `IEngineContext`、`EngineContext.hpp`。

### 帧缓冲像素光标 API

**概念：** HiDPI 光标

**决策：** 与原始 GLFW 窗口坐标分开

**原因：** UI 和 Vulkan 视口用的是可绘制尺寸；对不上会在 Mac 上点偏。

**Afire 中：** `GetCursorFramebufferPixels` 的文档注释。

### GLFW 键码作为通用语

**概念：** 键码约定

**决策：** 桌面端文档化 GLFW 的值；暂时没有平行枚举

**原因：** `GlfwInput` 里零翻译层；演示直接抄 GLFW 常量。

**Afire 中：** `IInput.hpp` 头文件注释。

## 4. 实现走读

### 本章会碰到的 Afire 文件

- `include/afire/engine/IInput.hpp`
- `include/afire/engine/IEngineContext.hpp`
- `include/afire/engine/EngineContext.hpp`
- `src/afire/demo/ThreeDDemo.cpp`（消费者示例）

### 步骤 1 — 定义一个测试替身

```cpp
class StubInput : public IInput {
    bool wDown = false;
public:
    bool IsKeyDown(int code) const override { return code == GLFW_KEY_W && wDown; }
    bool IsKeyPressedThisFrame(int) const override { return false; }
    void SetW(bool v) { wDown = v; }
};
```

不需要窗口就能单元测试 `FlyCamera::ProcessMovement`。

### 步骤 2 — 跟踪演示用法

打开 `ThreeDDemo::Simulate`——列出每一次 `IInput` 调用。区分电平与边沿。

### 步骤 3 — 帧缓冲光标

在 Retina 上打印 `GetCursorFramebufferPixels` 与原始 GLFW `glfwGetCursorPos`——观察缩放系数。

### 步骤 4 — 切换捕获

演示里 F1 切换 `SetCursorCaptured`——注意鼠标增量只在捕获时有意义。

### 步骤 5 — 摄像机模块里不要出现 GLFW

确认 `FlyCamera.hpp` 只包含 `IInput.hpp`，不包含 GLFW。

## 5. 与引擎其余部分的衔接

第 **2** 章实现 `GlfwInput`。第 **3** 章排好 `PollEvents` 和 `BeginFrame` 的顺序。第 **5–7** 章在摄像机控制器里消费输入。UI 系统（第十一部分）在游戏更新之后共享同一个 `IInput&`。

输入抽象是操作系统与模拟之间的 **边界**。

## 6. 陷阱与调试

- **边沿从不触发** — 忘了 `BeginFrame` 快照（第 2 章）。
- **按住的键一顿一顿** — 移动用了 `PressedThisFrame`，而不是 `IsKeyDown`。
- **键常量错了** — ASCII 的 `'W'` 对 `GLFW_KEY_W`。
- **UI 点击偏移** — 光标用了窗口坐标，而不是帧缓冲像素。
- **玩法里直接用全局 GLFW** — 会弄坏无头 CI；经 `IInput` 走。

## 7. 练习

1. 实现 `RecordingInput`，包一层 `IInput` 并记录所有边沿事件。
2. 列出 `FlyCamera` 用了哪些 `IInput` 方法（在 Afire 里 grep）。
3. 给 `IInput` 设计手柄扩展，而不破坏现有游戏。
4. 为什么鼠标方法可选并带默认值，键盘却是纯虚函数？
5. 用一段话论证游戏循环里轮询输入与事件驱动输入。

## 小结

`IInput` 用键盘和鼠标的电平查询与边沿查询、可选的滚轮和剪贴板，以及感知帧缓冲的光标位置，把玩法从 GLFW 解耦。游戏通过 `IEngineContext::GetInput()` 访问它。桌面实现 `GlfwInput`，测试用桩——摄像机或 ECS 代码绝不要直接调用窗口 API。

---

下一章：[GlfwInput](02-glfw-input-chi.md)。
