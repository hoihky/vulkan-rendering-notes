# 飞行摄像机

> **跟着做的里程碑：** `FlyCamera` 用 WASD 和鼠标观察移动；`ThreeDDemo` 用 F1 切换光标捕获，并每帧填入 `viewProj`。

**本章你会学会：**

- 实现带俯仰钳制的偏航 / 俯仰 FPS 朝向。
- 把 WASD 和空格 / Shift 映射到沿摄像机基的世界移动。
- 用 `LookAt` 和避免万向节的 up 向量建立视图矩阵。
- 把飞行摄像机接上 `IInput` 和引擎循环。

## 1. 要解决的问题

编辑器、调试视图和早期三维演示需要一架 **自由飞行的摄像机**——没有物理，没有目标实体，响应即时。`FlyCamera` 是 Spark 最小的 FPS 装置：一个带位置、偏航、俯仰和速度的结构体——不是 ECS 组件。

它期望：

- 使用前先 `PollEvents` 再 `BeginFrame`（第 3 章）
- 鼠标观察时捕获光标（可选，但很典型）
- 在结构体外应用 `PerspectiveVulkan`（第 4 章）

本章实现移动、观察和视图矩阵——大多数人从游戏开发教程里认得的模式，经 Spark 的 `IInput` 抽象接进来。

### 飞行摄像机控制说明（入门）

**飞行摄像机** 像编辑器里的观察者模式——你不是走在地面网格上，而是漂过世界。

**偏航和俯仰：**

- **偏航** — 左右转（绕世界上方旋转，通常是 +Y）。
- **俯仰** — 上下看（钳在 ±89°，这样你永远不会翻过去）。

```text
Mouse moved right → yaw increases → look toward +X
Mouse moved up    → pitch increases → look toward +Y
```

**WASD 移动** 用摄像机的 **前方 / 右方** 向量，而不是盲目用世界轴：

```text
W → move along forward (where you look)
S → backward
A/D → strafe left/right
Space/Shift → up/down in world space (optional)
```

**视图矩阵：** `LookAt(eye, eye + forward, up)`——告诉 GPU“摄像机放在这里，看向那里。”再加上透视投影（第 4 章）→ 给着色器用的 `viewProj`。

**F1 光标捕获：** 不捕获时，鼠标撞到屏幕边缘就停转——捕获隐藏光标并每帧重新居中，观察可以无限转。

## 1b. 概念深入 — FlyCamera 的移动与 LookAt

### 结构体，不是 ECS 组件

```cpp
// include/spark/scene/camera/FlyCamera.hpp
struct FlyCamera {
    Vector3 position{0.0F, 4.2F, 16.0F};
    float yaw = 0.0F;
    float pitch = 0.0F;
    float moveSpeed = 5.0F;
    float mouseSensitivity = 0.12F;
    void ProcessMovement(IInput& input, float deltaSeconds) noexcept;
    [[nodiscard]] Matrix4 ViewMatrix() const noexcept;
};
```

演示把 `FlyCamera` 放在栈上或演示状态里——不需要 `GameObject`。投影（FOV、宽高比、裁剪平面）留在结构体外。

### 由偏航 / 俯仰得到的前方向量

```cpp
// src/spark/scene/camera/FlyCamera.cpp
Vector3 FlyCamera::Forward() const noexcept {
    const float cy = std::cos(yaw), sy = std::sin(yaw);
    const float cp = std::cos(pitch), sp = std::sin(pitch);
    return Vector3{sy * cp, sp, -cy * cp}.Normalized();
}
```

WASD 沿 `forward` 和 `Cross(forward, UnitY)` 移动——即使往下看，平移仍保持水平。

### 只经 IInput 的移动

`ProcessMovement` 查询 `input.IsKeyDown(GLFW_KEY_W)` 等——结构体上没有 GLFW 窗口句柄。鼠标观察在演示更新代码里、捕获开启之后调用 `AddLook(input.GetMouseDeltaX(), input.GetMouseDeltaY())`。

### 用 SnapLookAt 取景

`SnapLookAt(target)` 从方向向量推出偏航 / 俯仰——演示在摆好摄像机之后调用一次，就能框住网格，不必手调角度。

## 2. 核心概念

### FlyCamera 状态

```cpp
struct FlyCamera {
    Vector3 position{0.0F, 4.2F, 16.0F};
    float yaw = 0.0F;
    float pitch = 0.0F;
    float moveSpeed = 5.0F;
    float mouseSensitivity = 0.12F;
};
```

| 字段 | 含义 |
|-------|---------|
| `position` | 世界空间里的摄像机眼睛 |
| `yaw` | 绕世界 Y 的旋转（弧度） |
| `pitch` | 上下旋转（弧度，已钳制） |
| `moveSpeed` | WASD 的每秒单位 |
| `mouseSensitivity` | 在 `AddLook` 里缩放鼠标增量 |

没有滚转——标准 FPS 约束。

### 由偏航 / 俯仰得到前方

```cpp
Vector3 FlyCamera::Forward() const {
    const float cy = cos(yaw), sy = sin(yaw);
    const float cp = cos(pitch), sp = sin(pitch);
    Vector3 f{sy * cp, sp, -cy * cp};
    return f.Normalized();
}
```

Spark 的前方：偏航 = 0、俯仰 = 0 时是 **−Z**——对齐摄像机和 glTF 约定。

### AddLook — 鼠标积分

```cpp
void AddLook(float deltaX, float deltaY) {
    yaw += deltaX * mouseSensitivity * 0.01f;
    pitch -= deltaY * mouseSensitivity * 0.01f;
    pitch = clamp(pitch, -1.54f, 1.54f);  // ~±88°
}
```

俯仰符号：鼠标 **向上** 移动会减小 Spark 约定里的俯仰（向上看）。按游戏手感调 `mouseSensitivity`。

### ProcessMovement — 键盘

```cpp
void FlyCamera::ProcessMovement(IInput& input, float dt) {
    Vector3 forward = Forward();
    Vector3 right = Cross(forward, UnitY).Normalized();
    float s = moveSpeed * dt;
    if (input.IsKeyDown(GLFW_KEY_W)) position += forward * s;
    if (input.IsKeyDown(GLFW_KEY_S)) position -= forward * s;
    if (input.IsKeyDown(GLFW_KEY_A)) position -= right * s;
    if (input.IsKeyDown(GLFW_KEY_D)) position += right * s;
    if (input.IsKeyDown(GLFW_KEY_SPACE)) position += UnitY * s;
    if (input.IsKeyDown(GLFW_KEY_LEFT_SHIFT)) position -= UnitY * s;
}
```

移动是 **相对摄像机** 的水平，加上世界垂直的飞行。基础结构体没有冲刺——需要时在演示里乘 `moveSpeed`。

### ViewMatrix 与万向节守卫

```cpp
Matrix4 FlyCamera::ViewMatrix() const {
    Vector3 f = Forward();
    Vector3 worldUp = UnitY;
    if (fabs(Dot(f, worldUp)) > 0.92f)
        worldUp = UnitZ;  // near vertical look — avoid degenerate Cross
    return Matrix4::LookAt(position, position + f, worldUp);
}
```

没有备用 up 提示时，直上直下看会弄坏 `LookAt`，并扭曲地平面投影。

### SnapLookAt — 初始化

```cpp
void FlyCamera::SnapLookAt(const Vector3& target) {
    Vector3 d = normalize(target - position);
    pitch = asin(clamp(d.y, -1, 1));
    yaw = atan2(d.x, -d.z);
}
```

摆好 `position` 之后调用，就能对准网格或原点，不必手调偏航 / 俯仰。

### 演示接入模式

```cpp
void ThreeDDemo::Simulate(const FrameTiming& timing, IEngineContext& context) {
    IInput& in = context.GetInput();
    if (in.IsKeyPressedThisFrame(GLFW_KEY_F1))
        in.SetCursorCaptured(!in.IsCursorCaptured());

    if (in.IsCursorCaptured()) {
        if (timing.frameIndex > 0)
            camera.AddLook(in.GetMouseDeltaX(), in.GetMouseDeltaY());
        camera.ProcessMovement(in, timing.deltaTimeSeconds);
    }
}
```

**frameIndex > 0** 跳过启用捕获时那一帧的鼠标尖峰。

### 投影在结构体外

```cpp
int fbW, fbH;
context.GetFramebufferSize(fbW, fbH);
const float aspect = static_cast<float>(fbW) / std::max(fbH, 1);
const Matrix4 proj = Matrix4::PerspectiveVulkan(DegreesToRadians(60.f), aspect, 0.12f, 400.f);
const Matrix4 view = camera.ViewMatrix();
params.viewProjection = proj * view;
params.cameraPositionWorld = camera.position;
```

近 / 远和 FOV 是场景策略——不写死在 `FlyCamera` 里。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 落在哪里。

### 结构体，不是组件

**概念：** FlyCamera 状态

**决策：** `spark/scene/` 里的普通结构体

**原因：** 演示 / 编辑器不必承担 ECS 开销；需要时再拷进场景。

**Spark 中：** `FlyCamera.hpp`。

### 偏航 / 俯仰，而不是四元数

**概念：** 由偏航 / 俯仰得到前方

**决策：** 只有飞行摄像机用欧拉角

**原因：** 鼠标映射直观；俯仰可以显式钳制。

**Spark 中：** `FlyCamera.cpp`。

### ProcessMovement 里用 GLFW 键

**概念：** ProcessMovement

**决策：** `FlyCamera.cpp` 为键常量包含 GLFW

**原因：** 移动绑定是实现细节；以后可以挪到键位映射。

**Spark 中：** 只有 `.cpp` 包含 GLFW，头文件的消费者不包含。

### 垂直移动沿世界 Y

**概念：** 空格 / Shift

**决策：** 俯仰时不沿摄像机的上方向

**原因：** 编辑器风格的“电梯”飞行；和某些 FPS 游戏不同——对玩家要写清楚。

**Spark 中：** `ProcessMovement`。

### LookAt 里的备用 up

**概念：** ViewMatrix 守卫

**决策：** 前方 ≈ ±Y 时改用 UnitZ

**原因：** 从陡角看地面时防止地平线翻转。

**Spark 中：** `ViewMatrix` 的注释块。

## 4. 实现走读

### 本章会碰到的 Spark 文件

- `include/spark/scene/FlyCamera.hpp`
- `src/spark/scene/FlyCamera.cpp`
- `src/spark/demo/ThreeDDemo.cpp`
- `src/spark/demo/SceneEditor3DDemo.cpp`（环绕扩展）

### 步骤 1 — 静态摄像机

设置位置，`SnapLookAt(origin)`，渲染——在启用移动之前先核对取景。

### 步骤 2 — 开启捕获 + 观察

F1，移动鼠标——偏航 / 俯仰变化，立方体在屏幕上转。

### 步骤 3 — WASD

确认 W 朝屏幕中心目标移动，S 后退，A/D 平移。

### 步骤 4 — 俯仰极限

一直向上看直到钳住——不会从顶上翻过去。

### 步骤 5 — 陡俯仰看地面

几乎垂直向下看平面——有 up 提示时没有矩阵奇点。

### 步骤 6 — 速度缩放

把 `moveSpeed` 加倍——同样的 dt 下穿越场景更快。

## 5. 与引擎其余部分的衔接

第 **6** 章加上绕枢轴环绕（编辑器）。第 **7** 章用角色装置替换飞行。第 **8** 章的 ECS `CameraComponent` 是出货场景的生产路径。第 **10** 章从演示填充或自动提交上传矩阵。

`FlyCamera` 是搭建渲染器功能时，到达可导航三维的 **最快路径**。

## 6. 陷阱与调试

- **没有鼠标观察** — 捕获关着，或第 0 帧尖峰没守卫。
- **鼠标 Y 反了** — 如果更喜欢另一种，在 `AddLook` 里翻符号。
- **斜向滑得更快** — 如果把 WASD 合成一个向量，要归一化（Spark 按轴分开移动——斜向可能略快）。
- **头文件里出现 GLFW** — 为了模块边界，键只留在 `.cpp`。
- **前方错了** — 核对 `Forward()` 与 `LookAt` 的目标方向一致。

## 7. 练习

1. 左 Ctrl 冲刺（2 倍速度）。
2. 用四元数朝向实现 `FlyCamera`——和偏航 / 俯仰比较。
3. 直线飞行时每秒打印位置——核对 `speed * dt` 的距离。
4. 把滚轮接到 `moveSpeed` 的变化上。
5. 每帧对移动目标调用 `SnapLookAt`——会坏掉什么？

## 小结

`FlyCamera` 提供 FPS 风格的偏航 / 俯仰观察、WASD+空格/Shift 移动，以及经 `LookAt` 得到的避免万向节的 `ViewMatrix`。演示切换光标捕获，守卫捕获后的第一帧，并在结构体外把 `PerspectiveVulkan` 乘进 `SceneRenderParams`。在投入 ECS 摄像机组件之前，用它做调试导航。

---

下一章：[摄像机跟随](06-camera-follow-chi.md)。
