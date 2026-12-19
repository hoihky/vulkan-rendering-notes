# GlfwInput

> **跟着做的里程碑：** `GlfwInput::BeginFrame()` 快照键盘和鼠标状态；每个节拍在 `PollEvents` 之后，边沿查询就能工作。

**本章你会学会：**

- 用 GLFW 窗口句柄实现 `IInput`。
- 快照上一份和当前的按键状态，做边沿检测。
- 用重新居中和原始鼠标运动支持光标捕获。
- 累积滚轮增量，并映射 HiDPI 光标坐标。

## 1. 要解决的问题

`IInput` 定义游戏 **问什么**；`GlfwInput` 定义 GLFW **怎么答**。每一帧后端必须：

1. 轮询操作系统事件（在 `BeginFrame` 之外，在引擎循环里）
2. 把 GLFW 状态拷进 `curr` 数组
3. 比较 `curr` 与 `prev` 得到边沿
4. 计算鼠标增量——捕获光标时尤其麻烦

顺序错了就会粘键、连跳，或摄像机猛地一跳。本章实现 Afire 每个演示都带的桌面路径。

### GlfwInput 如何每帧做快照（入门）

GLFW 存的是 **当前** 操作系统状态。游戏需要 **边沿**（这一帧按下）——比较今天和昨天：

```text
BeginFrame():
  prev = curr                    // yesterday's keys
  curr[i] = glfwGetKey(window, i) // today's keys

WasKeyPressed(key):
  return curr[key] && !prev[key]  // down now, up before
```

**捕获光标时的鼠标增量：** 光标被隐藏并每帧重新居中时，原始位置停在窗口中心附近——增量是 `PollEvents` 之后的 `currPos - lastPos`，不是绝对屏幕坐标。

**滚轮：** GLFW 在帧与帧之间触发滚动回调；`GlfwInput` 在 `BeginFrame` 里累积 `scrollDeltaY` 然后清零——摄像机缩放代码每帧读一次。

**HiDPI：** `GetCursorPosition` 返回 **帧缓冲像素**（不是窗口点），于是拾取和 UI 在 Retina 显示器上对齐 Vulkan 交换链尺寸。

**常见 bug：** 在 `BeginFrame` 之前调用 `WasKeyPressed`——边沿用的是过期的 `prev`，会错过第一次按下。

## 1b. 概念深入 — GlfwInput 快照数组

### 平行的 curr/prev 数组

```cpp
// include/afire/engine/GlfwInput.hpp
class GlfwInput final : public IInput {
    void BeginFrame();
private:
    bool curr[GLFW_KEY_LAST + 1U]{};
    bool prev[GLFW_KEY_LAST + 1U]{};
    bool mouseCurr[GLFW_MOUSE_BUTTON_LAST + 1U]{};
    bool mousePrev[GLFW_MOUSE_BUTTON_LAST + 1U]{};
    float mouseDeltaX = 0.0F;
    float mouseDeltaY = 0.0F;
    double scrollAccumY = 0.0;
};
```

`BeginFrame` 推移键盘和鼠标按钮状态，然后轮询 GLFW：

```cpp
// src/afire/engine/GlfwInput.cpp
for (int k = 0; k <= GLFW_KEY_LAST; ++k) {
    prev[k] = curr[k];
    curr[k] = (glfwGetKey(window, k) == GLFW_PRESS || glfwGetKey(...) == GLFW_REPEAT);
}
scrollDeltaThisFrame = static_cast<float>(scrollAccumY);
scrollAccumY = 0.0;
```

`IsKeyPressedThisFrame` 返回 `curr[key] && !prev[key]`。

### 捕获光标时重新居中

`cursorCaptured` 为真时，增量来自位置变化，然后光标被卷到窗口中心——于是鼠标观察可以无限转，不会撞到屏幕边缘。`ThreeDDemo` 用 F1 切换捕获；没有它，偏航会停在边框上。

### 滚动回调的累积

`WireToWindow` 注册 `SetScrollCallback`——滚动事件在帧与帧之间异步到达。`BeginFrame` 把 `scrollAccumY` 排进 `scrollDeltaThisFrame`，供环绕和飞行摄像机做一次性缩放读取。

### 平台光标回调的拆分

在 Apple 构建上，`AFIRE_GLFW_USE_CURSOR_CALLBACK` 为 0——光标位置在 `BeginFrame` 里轮询，而不是走回调，以避免源码里记载的 MoltenVK/GLFW 交互怪癖。

## 2. 核心概念

### 构造与接线

```cpp
GlfwInput input(window.Handle());
input.WireToWindow(window);  // scroll callback; cursor callback on non-Apple
```

`WireToWindow` 在 Afire 的 `Window` 包装上注册 GLFW 回调。滚轮在帧与帧之间累积进 `scrollAccumY`。

### BeginFrame 生命周期

```cpp
void GlfwInput::BeginFrame() {
    scrollDeltaThisFrame = static_cast<float>(scrollAccumY);
    scrollAccumY = 0.0;

    for (int k = 0; k <= GLFW_KEY_LAST; ++k) {
        prev[k] = curr[k];
        curr[k] = (glfwGetKey(window, k) == GLFW_PRESS || glfwGetKey(window, k) == GLFW_REPEAT);
    }
    for (int b = 0; b <= GLFW_MOUSE_BUTTON_LAST; ++b) {
        mousePrev[b] = mouseCurr[b];
        mouseCurr[b] = (glfwGetMouseButton(window, b) == GLFW_PRESS);
    }
    // mouse delta + cursor position...
}
```

| 阶段 | 职责 |
|-------|----------------|
| `PollEvents` | GLFW 填操作系统事件队列 |
| `BeginFrame` | 快照进 curr/prev，计算增量 |
| `OnUpdate` | 游戏读取这一帧稳定的状态 |

### 边沿查询的实现

```cpp
bool GlfwInput::IsKeyPressedThisFrame(int keyCode) const {
    return curr[keyCode] && !prev[keyCode];
}

bool GlfwInput::IsKeyDown(int keyCode) const {
    return curr[keyCode];
}
```

鼠标按钮用 `mouseCurr` / `mousePrev`，模式相同。

### 自由光标与捕获光标

**自由光标：** 增量来自上一帧以来的光标位置变化（非 Apple 上也可以来自回调）。

**捕获光标（`GLFW_CURSOR_DISABLED`）：**

```cpp
glfwGetCursorPos(window, &mx, &my);
mouseDeltaX = static_cast<float>(mx - lastMouseX);
mouseDeltaY = static_cast<float>(my - lastMouseY);
// re-center cursor to window midpoint
glfwSetCursorPos(window, midX, midY);
lastMouseX = midX;
lastMouseY = midY;
```

重新居中让旋转不受屏幕边缘限制。小死区（`kCapturedMouseDeadZone = 0.12f`）在光标弹回时滤掉抖动。

### 原始鼠标运动

支持时：

```cpp
if (glfwRawMouseMotionSupported())
    glfwSetInputMode(window, GLFW_RAW_MOUSE_MOTION, GLFW_TRUE);
```

绕过操作系统加速——Windows/Linux 上 FPS 摄像机手感更合适。

### 平台：Apple 与其他

`AFIRE_GLFW_USE_CURSOR_CALLBACK` 在 **Apple 上为 0**，**其他地方为 1**：

- **Apple：** 在 `BeginFrame` 里轮询光标（MoltenVK / Cocoa 的怪癖）
- **其他：** 光标位置回调更新增量

调试 Mac 特有的鼠标问题时，把平台分支写进文档。

### 滚轮累积

滚动回调加到 `scrollAccumY`。`BeginFrame` 把累积值移到 `scrollDeltaThisFrame` 并重置累加器——`GetScrollDeltaY()` 每帧拿到这一帧的滚动量。

### GetCursorFramebufferPixels

把 `glfwGetCursorPos` 经窗口到帧缓冲的缩放映射：

```text
fbX = (windowX - windowOriginX) * (drawableWidth / windowWidth)
```

`drawableWidth/Height` 参数为零时，内部使用 `glfwGetFramebufferSize`。与 UI 的交换链像素网格对齐。

### 剪贴板

`TryGetClipboardUtf8` / `SetClipboardUtf8` 用 UTF-8 的 `Utf8String` 包装 `glfwGetClipboardString` / `glfwSetClipboardString`——供 UI 文本框使用（第十一部分）。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 落在哪里。

### 全键数组快照

**概念：** BeginFrame 生命周期

**决策：** 每帧循环 `0..GLFW_KEY_LAST`

**原因：** 简单，足够快；每次查询的边沿检测是 O(1)。

**Afire 中：** `GlfwInput.cpp` 的 `BeginFrame`。

### REPEAT 算作按下

**概念：** IsKeyDown

**决策：** `GLFW_PRESS || GLFW_REPEAT`

**原因：** 按住的键对文本输入持续触发；移动保持活动。

**Afire 中：** 按键快照循环。

### 捕获时重新居中

**概念：** 捕获光标

**决策：** 读完增量后传送到窗口中心

**原因：** 标准 FPS 模式；偏航无限，光标不会撞边。

**Afire 中：** `SetCursorCaptured`，`BeginFrame` 的捕获分支。

### 每帧一批滚轮

**概念：** 滚轮累积

**决策：** 在回调里累积，在 BeginFrame 里消费

**原因：** 帧与帧之间的多次滚动事件会正确相加。

**Afire 中：** `WireToWindow` 的滚动回调。

### Apple 轮询路径

**概念：** 平台拆分

**决策：** Apple 上没有光标回调

**原因：** 避开历史上隐藏光标时 GLFW/Cocoa 的问题。

**Afire 中：** `#if AFIRE_GLFW_USE_CURSOR_CALLBACK`。

## 4. 实现走读

### 本章会碰到的 Afire 文件

- `include/afire/engine/GlfwInput.hpp`
- `src/afire/engine/GlfwInput.cpp`
- `src/Engine.cpp`（构造、`WireToWindow`）
- `include/afire/render/platform/Window.hpp`

### 步骤 1 — 核对循环顺序

在 `Engine::Run` 里：

```cpp
window.PollEvents();
input->BeginFrame();
game->OnUpdate(timing, *engineContext);
```

绝不要对调——边沿依赖 **上一帧** `BeginFrame` 留下的 prev。

### 步骤 2 — 记录边沿检测

按一次空格——`IsKeyPressedThisFrame` 恰好一帧为真；按住期间 `IsKeyDown` 为真。

### 步骤 3 — 捕获测试

在 `ThreeDDemo` 里切换 F1。移动鼠标——增量非零。退出捕获——增量行为改变。

### 步骤 4 — 滚轮测试

滚动 UI 缩放时打印 `GetScrollDeltaY`——每格典型值是 ±1。

### 步骤 5 — Retina 光标

在 MacBook 上比较帧缓冲光标和窗口坐标——缩放约 2.0。

## 5. 与引擎其余部分的衔接

第 **1** 章定义了这个类实现的接口。第 **3** 章把它嵌进主循环。第 **5** 章的 `FlyCamera` 在捕获时读取增量。UI 在游戏更新之后消费同一份输入。

`GlfwInput` 是 **桌面参考实现**——移植时替换这个类，而不是替换玩法。

## 6. 陷阱与调试

- **所有边沿都是 false** — 没调用 `BeginFrame`，或在 `PollEvents` 之前调用了。
- **捕获时摄像机猛跳** — 切换之后只在 `frameIndex > 0` 时应用观察。
- **鼠标按钮粘住** — 失去焦点时没有 `PollEvents`——桌面上少见。
- **滚轮为零** — 忘了 `WireToWindow` 的滚动回调。
- **Mac 上增量不对** — 核对自己平台宏走的是轮询路径还是回调路径。

## 7. 练习

1. 加 `GetMouseDelta` 长度日志——检测捕获切换后的尖峰。
2. 实现 `IsKeyReleasedThisFrame`（与按下对称）。
3. 测量全键循环的 `BeginFrame` 代价——仍然可以忽略？
4. 在 `SceneEditor3DDemo` 里把滚动从回调追到缩放。
5. 如果每帧调用两次 `BeginFrame`，会坏掉什么？

## 小结

`GlfwInput` 在每次 `PollEvents` 之后的 `BeginFrame` 里快照 GLFW 的按键和鼠标状态，从而实现 `IInput`：支持边沿查询、带重新居中和原始运动的捕获光标、每帧滚轮增量，以及按帧缓冲缩放的光标位置。初始化时接好回调，尊重 Apple 的轮询与回调拆分，玩法绝不要直接读 GLFW。

---

下一章：[循环中的输入](03-input-loop-chi.md)。
