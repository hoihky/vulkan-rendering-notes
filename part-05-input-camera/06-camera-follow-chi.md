# 摄像机跟随

> **跟着做的里程碑：** 你理解 Spark 的三种跟随模式：编辑器在 `FlyCamera` 上环绕、ECS 的 `SpringArm3DComponent`，以及平滑的 `CameraFollow3DComponent`。

**本章你会学会：**

- 让飞行摄像机绕世界枢轴环绕，做编辑器风格的导航。
- 把摄像机放在角色枢轴后方的弹簧臂上。
- 平滑跟随目标，并可选地看向它。
- 在独立装置和 ECS 组件节拍之间做选择。

## 1. 要解决的问题

自由飞行摄像机（第 5 章）不会跟着玩家。游戏需要 **跟踪目标** 的摄像机——平滑、带偏移，有时手臂会因碰撞缩短。Spark 在三个层次实现跟随：

| 模式 | 用途 | Spark 类型 |
|---------|----------|------------|
| 环绕枢轴 | 场景编辑器、检视网格 | `OrbitFlyCameraAroundPivot` |
| 弹簧臂 | 第三人称，在角色 ECS 后方 | `SpringArm3DComponent` |
| 平滑跟随 | 过场摄像机、简单跟踪 | `CameraFollow3DComponent` |

本章解释每种数学模型和更新顺序——不只是一句话“对摄像机做 lerp”。

### 给初学者的跟随摄像机

**飞行摄像机** = 你直接控制位置。**跟随摄像机** = 摄像机追别的东西（玩家、枢轴）。

**环绕（编辑器风格）：**

```text
Pivot at mesh center
  Mouse drag → rotate camera on sphere around pivot
  Scroll → zoom distance
  Result: always looking at the object
```

**弹簧臂（第三人称游戏）：**

```text
Character at origin
  Arm extends backward from character forward
  Camera at end of arm
  Optional: shorten arm if wall blocks line of sight
```

**平滑跟随（简单跟踪）：**

```text
camera.position = lerp(camera.position, target.position + offset, smoothness * dt)
camera looks at target
```

| 模式 | 谁在动？ | Spark |
|---------|------------|-------|
| 环绕 | 摄像机在球面上 | `OrbitFlyCameraAroundPivot` |
| 弹簧臂 | 摄像机在 ECS 角色后方 | `SpringArm3DComponent` |
| 平滑跟随 | 摄像机 lerp 到目标 | `CameraFollow3DComponent` |

工具用环绕，动作游戏用弹簧臂，过场或简单 2.5D 用平滑跟随。

## 1b. 概念深入 — 环绕、弹簧臂与平滑跟随

### FlyCamera 上的编辑器环绕

`SceneEditor3DDemo` 用枢轴环绕包住 `FlyCamera`——Alt+拖拽在绕世界点的球面上旋转，滚轮调整半径。飞行摄像机结构体不变；环绕数学每帧用枢轴 + 球坐标写出 `position`。同一条 `ViewMatrix()` 路径填进 `params.viewProjection`。

### ECS 的 SpringArm3DComponent

第三人称角色把 `SpringArm3DComponent` 挂在玩家实体上，把 `CameraComponent` 挂在子摄像机物体上。每个节拍手臂：

- 从角色前方向后伸出 `armLength`
- 可选地做射线检测，几何挡住视线时缩短手臂
- 把子摄像机放在手臂末端

变换层级提供世界矩阵——提交读取摄像机子物体的 `CameraComponent::ViewMatrix`。

### CameraFollow3DComponent 的平滑跟踪

更简单的追逐摄像机用 `CameraFollow3DComponent`：把所属变换 lerp 向 `target` + 偏移，并可选地每帧 `LookAt` 目标。比弹簧臂简单——适合过场和没有碰撞响应的俯视跟随。

### 何时选哪种模式

| 需求 | Spark 类型 |
|------|------------|
| 在编辑器里检视静态网格 | `FlyCamera` 上的环绕 |
| 带墙碰撞的动作第三人称 | `SpringArm3DComponent` |
| 没有手臂逻辑的平滑追逐 | `CameraFollow3DComponent` |

三者都产出一张 `Matrix4` 视图矩阵，被 `SceneRenderParams::viewProjection` 以同样方式消费——跟随风格是 CPU 更新的选择，不是另一条渲染路径。

## 2. 核心概念

### FlyCamera 上的编辑器环绕

`SceneEditor3DDemo` 里的 Alt+拖拽环绕保持与枢轴的距离：

```cpp
void OrbitFlyCameraAroundPivot(FlyCamera& cam, const Vector3& pivot,
    float& orbitDistance, float deltaX, float deltaY) {
    cam.AddLook(deltaX, deltaY);
    orbitDistance = std::max(1.5f, orbitDistance);
    const Vector3 f = cam.Forward();
    cam.position = pivot - f * orbitDistance;
}
```

**枢轴固定**，摄像机在由偏航 / 俯仰和距离定义的球壳上滑动。滚轮调整 `orbitDistance`。把飞行观察和 **位置约束** 合在一起。

```text
position = pivot - forward(distance)
LookAt implicit in forward direction from pivot
```

### SpringArm3DComponent

弹簧臂把摄像机挂到 **枢轴实体**（玩家躯干）：

```cpp
void SpringArm3DComponent::Tick(...) {
    Vector3 pivotPos = PivotWorld(pivot, socketOffset);
    Vector3 back = BackVectorFromYawPitch(arm.yaw, arm.pitch);
    float length = arm.length;
    // optional ground probe shortens length
    Vector3 cameraPos = pivotPos + back * length;
    cameraTransform->SetTranslation(cameraPos);
    cameraTransform->SetRotation(Quaternion::FromShortestArc(-Z, normalize(pivotPos - cameraPos)));
}
```

| 参数 | 作用 |
|-----------|------|
| `socketOffset` | 目标上的枢轴（肩高） |
| `yaw`、`pitch` | 绕枢轴的环绕角 |
| `length` | 手臂距离 |
| 地面探测 | 向下射线，缩短手臂以免穿进地板 |

鼠标通常调手臂上的偏航 / 俯仰，而不是玩家朝向——经典的第三人称 ECS 拆分。

### CameraFollow3DComponent

指数平滑到目标位置 + 偏移：

```cpp
Vector3 desired = TargetWorldPosition(*target, targetOffset);
float t = clamp(followSmoothRate * deltaSeconds, 0, 1);
current += (desired - current) * t;
transform->SetTranslation(current);

if (lookAtTarget) {
    Vector3 toTarget = targetPos - current;
    Quaternion look = Quaternion::FromShortestArc(-Z, normalize(toTarget));
    transform->SetRotation(look);
}
```

| 字段 | 效果 |
|-------|--------|
| `followSmoothRate` | 越高跟得越利落 |
| `targetOffset` | 过肩偏移 |
| `lookAtTarget` | 摄像机始终对准目标 |

更新优先级 **300**——在目标移动之后跑（有些设置里弹簧臂 295 先放置摄像机——核对演示接线）。

### 二维跟随（相关）

`Camera2DRigComponent` 的模式：

- **FollowTarget** — 平滑跟踪 XY
- **BoundedFollow** — 把摄像机钳在关卡边界内
- 可选地经 `Rigidbody2DComponent` 做速度前瞻

第 9 章会写——在正交平面上是同一个 **跟随** 心智模型。

### 手臂与跟随组合

生产第三人称常常串起来：

```text
Player moves → Spring arm computes camera position → CameraComponent builds view/proj
```

只需要松散跟踪、没有环绕输入时，`CameraFollow3D` 更简单。

### 平移与环绕（编辑器）

`PanFlyCamera` 在摄像机右方和摄像机上方构成的平面里移动位置，不改偏航 / 俯仰——编辑器里的中键平移。环绕既改朝向，**也** 在球面上重算位置。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 落在哪里。

### 环绕作为 FlyCamera 辅助函数

**概念：** 编辑器环绕

**决策：** `SceneEditor3DDemo_detail.hpp` 里的自由函数

**原因：** 复用 `AddLook` / `Forward`；不重复偏航 / 俯仰状态。

**Spark 中：** 内联辅助头文件。

### 弹簧臂作为 ECS 组件

**概念：** SpringArm3D

**决策：** 节拍更新子摄像机变换

**原因：** 设计者在层级里放置手臂 + 摄像机物体；偏航来自输入系统。

**Spark 中：** `SpringArm3DComponent.cpp`。

### 指数平滑跟随

**概念：** CameraFollow3D

**决策：** `t = rate * dt` 的 lerp，不是固定时间常数的弹簧

**原因：** 与帧率无关的一阶滞后；调起来简单。

**Spark 中：** `CameraFollow3DComponent::Tick`。

### 用四元数最短弧做 LookAt

**概念：** lookAtTarget

**决策：** 把摄像机 −Z 对齐 `toTarget`

**原因：** 对齐 `CameraComponent` 的前方约定。

**Spark 中：** `FromShortestArc({0,0,-1}, toTarget)`。

### 手臂上的地面探测

**概念：** 弹簧臂长度

**决策：** 碰到地板时缩短手臂

**原因：** 减少摄像机穿进地形，而不必上完整碰撞求解器。

**Spark 中：** `SpringArm3DComponent` 的探测逻辑。

## 4. 实现走读

### 本章会碰到的 Spark 文件

- `include/spark/demo/SceneEditor3DDemo_detail.hpp`
- `include/spark/ecs/components/camera/SpringArm3DComponent.hpp`
- `src/spark/ecs/components/camera/SpringArm3DComponent.cpp`
- `include/spark/ecs/components/camera/CameraFollow3DComponent.hpp`
- `src/spark/ecs/components/camera/CameraFollow3DComponent.cpp`

### 步骤 1 — 编辑器环绕

跑 `SceneEditor3DDemo`，Alt+左键拖拽——网格在视图里环绕，距离不变。

### 步骤 2 — 弹簧臂场景

生成玩家 + 手臂 + 摄像机实体。调整 `length` 和 `socketOffset`——摄像机坐在肩后。

### 步骤 3 — 只跟随

关掉弹簧输入，在空摄像机上启用 `CameraFollow3D`——落后于移动的立方体。

### 步骤 4 — 关掉 lookAtTarget

摄像机跟着位置走，但旋转固定——观察差别。

### 步骤 5 — 调平滑速率

`followSmoothRate` 2 对 20——电影感对灵敏。

## 5. 与引擎其余部分的衔接

第 **7** 章的 `CharacterCameraRig` 是弹簧臂 + 跟随 ECS 栈的独立替代。第 **8** 章解析被跟随物体上的 `CameraComponent`。第 **10** 章读取得到的世界矩阵来做 `viewProj`。

每种游戏模式选 **一套跟随栈**——不要在所有权不清楚时把环绕辅助函数叠在 ECS 手臂上。

## 6. 陷阱与调试

- **环绕距离漂移** — 忘了钳 `orbitDistance`，或滚轮更新没接上。
- **摄像机进了脑袋** — `socketOffset` 或 `length` 太小。
- **移动目标上抖动** — 跟随节拍在目标物理之前——修更新顺序。
- **LookAt 翻转** — 目标太近；最短弧不稳定。
- **二维边界钳制和跟随打架** — `Camera2DRig` 里边界太紧。

## 7. 练习

1. 用滚轮实现环绕距离缩放。
2. 沿手臂向后的向量加碰撞球投射。
3. 画出不同速率下指数平滑的跟随误差对时间。
4. 何时用环绕辅助函数，何时用弹簧臂？各写一段。
5. 把 `CameraFollow3D` 接到移动的物理刚体——用米测量滞后。

## 小结

Spark 用三种方式跟随目标：`FlyCamera` 上的编辑器环绕、给第三人称偏移和感知地面长度的 ECS `SpringArm3DComponent`，以及带可选朝向的平滑位置 `CameraFollow3DComponent`。每种模式都在 `CameraComponent` 建立视图矩阵之前更新位置（和旋转）。按你的控制方案和实体层级选择模式。

---

下一章：[角色摄像机装置](07-character-camera-chi.md)。
