# 角色摄像机装置

> **跟着做的里程碑：** `CharacterCameraRig` 在第一人称和第三人称之间切换；`CharacterCameraDemo` 驱动蒙皮角色，用相对摄像机的移动和 glTF 朝向偏移。

**本章你会学会：**

- 实现第一人称眼睛位置和第三人称环绕摄像机。
- 把角色朝向偏航和摄像机俯仰分开。
- 处理 glTF 绑定朝向和局部前向轴。
- 按摄像机模式用不同方式接入行走输入。

## 1. 要解决的问题

动作游戏需要绑在 **角色** 上的摄像机——不是自由飞行摄像机。第一人称把眼睛放在头部；第三人称在枢轴后方环绕，看向点在上半身。glTF 角色增加复杂度：绑定姿势的前方可能是 −Z，还要额外的四元数修正。

`CharacterCameraRig` 是 Spark 的 **独立** 角色摄像机（非 ECS），用在 `CharacterCameraDemo` 和 `Maze3DDemo`。它和 ECS 的 `SpringArm3D`（第 6 章）互补，与行走输入和蒙皮网格朝向结合得更紧。

### 角色摄像机与飞行摄像机（入门）

| | 飞行摄像机 | 角色摄像机 |
|---|------------|------------------|
| 位置 | 你可以飞到任何地方 | 绑在角色上 |
| 观察 | 鼠标瞄准视图 | 鼠标瞄准 **角色朝向** 或环绕 |
| 移动 | 相对摄像机的 WASD | **角色** 在地面上走；摄像机跟上 |

**第一人称：** 摄像机眼睛在头高——你透过角色的眼睛看。行走输入沿 **投影到 XZ 平面的摄像机前方** 移动（除非另写代码，不会沿斜坡飞上去）。

**第三人称：** 摄像机在肩部枢轴后方环绕——你看见角色网格。行走输入移动的是 **角色**，不是摄像机；摄像机再追上。

**glTF 朝向的坑：** 许多绑定在绑定姿势里面向 **−Z**。Spark 应用 `gltfFacingOffset` 四元数，让代码里的“前方”对齐美术意图——没有它，W 会横着走。

**分开的偏航：** 独立存储 `characterYaw`（身体旋转）和 `cameraPitch`（上下看）——标准第三人称控制。

## 1b. 概念深入 — CharacterCameraRig 的模式

### 第一人称与第三人称字段

```cpp
// include/spark/scene/camera/CharacterCameraRig.hpp
struct CharacterCameraRig {
    CharacterCameraMode mode = CharacterCameraMode::ThirdPerson;
    Vector3 characterPosition{};
    float characterVisualYaw = 0.0F;
    float characterFacingYawOffset = 0.0F;  // glTF bind fix
    Quaternion characterRootBindOrientation{Quaternion::Identity};
    Vector3 characterLocalForward{0.0F, 0.0F, -1.0F};
    float thirdPersonDistance = 4.25F;
    float firstPersonEyeHeight = 1.62F;
    void ProcessWalk(IInput& input, float deltaSeconds) noexcept;
    [[nodiscard]] Matrix4 ViewMatrix() const noexcept;
};
```

第一人称：眼睛在脚 + `firstPersonEyeHeight` + 沿偏航的前向推移。第三人称：摄像机坐在后方 `thirdPersonDistance` 处，看向枢轴高度 + `thirdPersonFocusAhead`。

### 行走输入按模式不同

第一人称的 `ProcessWalk` 相对 **摄像机偏航** 移动（平移 + 前进）。第三人称的 W/S 只沿 **角色朝向** 移动——A/D 有意被忽略；鼠标偏航旋转角色。`CharacterCameraDemo` 把这接到蒙皮 glTF 角色上。

### glTF 朝向偏移

`characterFacingYawOffset` 和 `characterRootBindOrientation` 把代码前方对齐美术绑定姿势——没有它们，面向 −Z 的绑定上 W 会横着走。有效朝向 = 视觉偏航 + 偏移的环绕和，再乘上绑定朝向，供第三人称环绕使用。

### 与 FlyCamera 相同的 UBO 交接

`ViewMatrix()` 返回 `LookAt(eye, target, up)`——演示赋值 `params.viewProjection = proj * rig.ViewMatrix()`，与 `ThreeDDemo` 的飞行路径相同。输入抽象不变：`ProcessWalk` 和 `AddLook` 接受 `IInput&`。

## 2. 核心概念

### 模式

```cpp
enum class CharacterCameraMode {
    FirstPerson,
    ThirdPerson,
};
```

运行时切换（`ToggleCameraMode`）——演示里通常是一次按键。

### 状态概览

| 字段组 | 用途 |
|-------------|---------|
| `characterPosition`、`groundY` | 脚在地板上 |
| `characterVisualYaw`、`characterFacingYawOffset` | 朝向 + glTF 修正 |
| `characterRootBindOrientation`、`characterLocalForward` | 网格对逻辑前方 |
| `cameraYaw`、`cameraPitch` | 观察（第三人称：环绕；第一人称：视图） |
| `thirdPersonDistance`、`pivotHeight`、`focusAhead`、`cameraLift` | 第三人称取景 |
| `firstPersonEyeHeight`、`firstPersonForwardNudge` | 第一人称眼睛避开网格 |

### AddLook — 随模式变化

**第一人称：** 鼠标调整 `cameraYaw` 和 `cameraPitch`（像飞行摄像机）。

**第三人称：** 鼠标调整 `characterVisualYaw`（转身）和 `cameraPitch`（环绕仰角）——A/D 不用于平移；玩家用鼠标转向。

俯仰钳制与飞行摄像机类似。

### ProcessWalk — 随模式变化

**第一人称：** WASD 相对 **摄像机偏航**（平移 + 前进）。

**第三人称：** W/S 沿 **角色朝向**；A/D 被忽略——用鼠标转向。

演示接线里 Shift 可以提高速度（`runSpeed` 对 `moveSpeed`）。

### ThirdPersonFlatForward

把偏航四元数和绑定朝向合成水平前方，供移动和摄像机放置使用：

```text
effectiveYaw = characterVisualYaw + characterFacingYawOffset
forward = rotate(yaw) * bindOrientation * characterLocalForward
flatten Y for orbit math
```

对 glTF 角色很关键：没有偏移时，网格前方不等于世界 −Z。

### CameraWorldPosition

**第一人称：**

```cpp
return FirstPersonEyeWorld();  // feet + eyeHeight + forward nudge along yaw
```

**第三人称：**

```cpp
Vector3 pivot = characterPosition + UnitY * thirdPersonPivotHeight;
Vector3 flatF = ThirdPersonFlatForward();
float cp = cos(cameraPitch), sp = sin(cameraPitch);
float horiz = cp * thirdPersonDistance;
float vert = sp * thirdPersonDistance;
return pivot - flatF * horiz + UnitY * (vert + thirdPersonCameraLift);
```

摄像机坐在枢轴周围的球壳上——在角色后方，随俯仰升高。

### ViewMatrix

**第一人称：** `LookAt(eye, eye + ForwardWorld(), up)`。

**第三人称：**

```cpp
Vector3 pivot = characterPosition + UnitY * thirdPersonPivotHeight;
Vector3 focus = pivot + flatF * thirdPersonFocusAhead;
Vector3 cam = CameraWorldPosition();
return LookAt(cam, focus, worldUp);
```

看向点略在头前方——过肩的感觉，而不是盯着脚部枢轴。

### 演示接入

```cpp
if (in.IsCursorCaptured() && timing.frameIndex > 0)
    rig.AddLook(in.GetMouseDeltaX(), in.GetMouseDeltaY());
rig.ProcessWalk(in, timing.deltaTimeSeconds);

params.viewProjection = proj * rig.ViewMatrix();
params.cameraPositionWorld = rig.CameraWorldPosition();
// character mesh transform from rig position + yaw
```

物理演示可以从控制器同步 `characterPosition`——摄像机跟着身体。

### 对比 ECS 弹簧臂

| CharacterCameraRig | SpringArm3D + CameraComponent |
|------------------|-------------------------------|
| 单个结构体，演示友好 | 编辑器里的层级 |
| 内建行走 / 观察模式 | 输入另接 |
| glTF 朝向烤进去 | 通用 |

出货内容可以把装置迁到 ECS；学习路径从这里开始。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 落在哪里。

### 独立装置结构体

**概念：** 模式

**决策：** 不是 Component——给特定演示用

**原因：** 快速迭代第三人称 / 第一人称，不必走 ECS 仪式。

**Spark 中：** `CharacterCameraRig.hpp`。

### 拆开视觉偏航和朝向偏移

**概念：** glTF 绑定

**决策：** `characterFacingYawOffset` + 绑定四元数

**原因：** 管线修正不必重新导出网格。

**Spark 中：** 头文件注释；`ThirdPersonFlatForward`。

### 第三人称没有 A/D 平移

**概念：** ProcessWalk

**决策：** W/S 只沿朝向

**原因：** 坦克控制 + 鼠标转向——PC 演示上常见的主机风格。

**Spark 中：** `ProcessWalk` 实现。

### 焦点在枢轴前方

**概念：** 第三人称 ViewMatrix

**决策：** `thirdPersonFocusAhead` 偏移

**原因：** 枢轴在胸口高度时，瞄准地平线仍稳定。

**Spark 中：** `CharacterCameraRig.cpp`。

### 运行时切换模式

**概念：** 第一 / 第三人称切换

**决策：** `ToggleCameraMode` 尽量少重置冲突状态

**原因：** 在同一个演示二进制里调试比较两种视角。

**Spark 中：** `CharacterCameraDemo` 的按键绑定。

## 4. 实现走读

### 本章会碰到的 Spark 文件

- `include/spark/scene/CharacterCameraRig.hpp`
- `src/spark/scene/CharacterCameraRig.cpp`
- `src/spark/demo/CharacterCameraDemo.cpp`
- `src/spark/demo/Maze3DDemo.cpp`（第一人称迷宫）

### 步骤 1 — 默认第三人称

跑 `CharacterCameraDemo`——摄像机在角色后方，鼠标转向，W 向前走。

### 步骤 2 — 切换到第一人称

切换模式——偏移不对时眼睛会在头网格内部；调 `firstPersonForwardNudge`。

### 步骤 3 — 第三人称俯仰环绕

上下看——摄像机在球壳上升降，焦点留在上半身。

### 步骤 4 — glTF 朝向

旋转角色网格组件偏移——核对行走方向与视觉一致。

### 步骤 5 — 迷宫第一人称

`Maze3DDemo` 只有第一人称——比较更简单的装置用法，没有第三人称字段。

## 5. 与引擎其余部分的衔接

第 **6** 章的 ECS 跟随是另一种架构。第 **8** 章在不用手动装置填充时，用 `CameraComponent` 自动解析。第 **10** 章上传同样的 `viewProj` / `cameraPositionWorld` 字段。

角色摄像机把 **输入 → 移动 → 视图矩阵 → 蒙皮网格** 连起来。

## 6. 陷阱与调试

- **网格滑向错误方向** — `characterFacingYawOffset` 或局部前方对该资源不对。
- **第三人称摄像机在头里** — 加大 `thirdPersonDistance` 或 `cameraLift`。
- **第一人称裁到脸** — 加大 `firstPersonForwardNudge` / `eyeHeight`。
- **鼠标转错轴** — 第三人称水平方向调的是 `characterVisualYaw`，不是 `cameraYaw`。
- **离地漂浮** — `groundY` 没和物理高度同步。

## 7. 练习

1. 加过肩偏移（在世界空间把枢轴向右移）。
2. 用鼠标增量实现第一人称武器摇摆。
3. 比较 `CharacterCameraRig` 第三人称和 `SpringArm3D`——列出利弊。
4. 在绕圈平移测试里每帧打印 `CameraWorldPosition` 和枢轴。
5. 在 `AddLook` 里支持反转 Y 鼠标选项。

## 小结

`CharacterCameraRig` 提供第一人称和第三人称摄像机：感知 glTF 的朝向、随模式变化的行走和观察输入、绕上半身枢轴的第三人称环绕，以及带前向推移的第一人称眼睛位置。演示从 `ViewMatrix` 和 `CameraWorldPosition` 填 `SceneRenderParams`。按角色调枢轴、距离和绑定偏移；关卡设计需要编辑器层级时，再迁到 ECS 弹簧臂。

---

下一章：[主摄像机解析](08-main-camera-chi.md)。
