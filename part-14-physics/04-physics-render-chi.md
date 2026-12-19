# 同步变换

> **跟着做的里程碑：** 同一帧里角色精灵和调试碰撞体对齐，看不出物理滞后。

**Afire API 说明：** 场景收集必须在物理 **`Simulate`** **之后**。正式代码在 **`OnRender`** 里调用 **`world.Rendering().SubmitLit`**。**`FillStandardLitSceneFromWorld`** 是同一次 **`LitSceneSubmitter`** 步骤的旧名字。

**本节你会学到：**

- 在引擎节拍里强制“先物理、后提交”。
- 区分运动学制作和动力学模拟。
- 诊断并修掉物理和渲染之间落后一帧的变换。
- 在编辑器和游玩模式里适当地开关模拟。

## 1. 我们要解决的问题

物理和渲染共用 **TransformComponent** 这座桥。Simulate 若跑在快照构建之后，玩家会看到落后一帧。玩法和物理若没有规则地一起写变换，实体就会抖。Afire 在 Simulate 的积分器里写变换。你要负责的是 **Update 顺序**，以及二维、三维和编辑器模式下的运动学 / 动力学策略。

里程碑：Simulate2D 刚结束时和进入 SceneSubmit 时各记一次变换 Y。同一帧里这两个值必须相同。

## 1b. 概念深挖 — 变换就是那座桥

### 同步藏在 Simulate 里面

Afire 不单独暴露 SyncToPhysics / SyncFromPhysics。积分器更新刚体状态之后，直接写 `TransformComponent`：

```text
RigidbodyIntegrator2D::Integrate
  → read Rigidbody2DComponent velocity
  → integrate position
  → TransformComponent::SetTranslation(newPos)

ContactResolver2D::Resolve
  → adjust position on penetration
  → TransformComponent updated in-place
```

Simulate 返回之后，渲染再读 Transform。前提是 Update 顺序把 Simulate 排在 SceneSubmit 前面。

### 标准的一帧节拍

```text
Input → Gameplay pre-physics → Physics Simulate → Gameplay post-physics → Animation → SceneSubmit → Present
```

Platformer2DDemo 根据输入设速度，调用 `physics.Simulate2D`，然后战斗代码读取 `playerTr->GetLocalTransform().translation`。编辑器的编辑模式完全跳过 Simulate。在进入游玩、物理开始跑之前，设计师改的变换说了算。

### 诊断落后一帧

在**同一帧**里，`Simulate2D` 刚结束时和进入 SceneSubmit 时各记一次变换 Y。两个值不一样，说明 Simulate 太晚，或者玩法在物理之后又写了一次变换。把 Simulate 在 Update 里提前；除非你接了自带刚体存储的外部物理引擎，否则不要再加第二趟同步。

## 2. 核心概念

### 标准的 Update 顺序

物理驱动的游戏，正式帧节拍是：

```text
Input → Gameplay pre-physics → Physics Simulate → Gameplay post-physics → Animation → SceneSubmit → Present
```

Platformer2DDemo：读输入 → 设角色速度 → `Simulate2D` → 战斗和子弹读物理之后的位置 → 稍后渲染收集从 Transform 填精灵。

PhysicsBallThrow3DDemo：相机输入 → 投掷速度 → `Simulate3D` → 用速度变化做弹跳音效检测 → 渲染使用更新后的球变换。

| 阶段 | 横版二维 | 三维投球 | 编辑器编辑 |
|-------|--------------|-------------|-------------|
| 输入 | 速度 | 投掷 | 界面加相机 |
| 物理 | Simulate2D | Simulate3D | 跳过 |
| 提交 | 精灵收集 | FillStandardLit | FillStandardLit |

### Afire 的隐式同步

有的引擎单独暴露 SyncToPhysics / SyncFromPhysics。Afire 把同步做在 Simulate **内部**：积分器和求解器更新刚体状态之后，直接写 `TransformComponent`。只要 Update 顺序对，就不需要单独的同步遍。Simulate 返回之后，这一帧的渲染以 Transform 为准。

Rigidbody2DComponent 保存速度和着地状态；TransformComponent 保存给渲染用的姿态。玩法从刚体读速度做动画；渲染从 Transform 读矩阵。

### 运动学刚体和动力学刚体

**动力学**刚体：物理驱动变换（重力、接触）。**运动学**刚体：玩法每帧设置变换；物理让碰撞体跟着刚体走以便交互，但不积分速度。横版里的移动平台常常是运动学的：脚本规定路径，角色由接触求解器带着走。

在 `Rigidbody2DComponent` / `Rigidbody3DComponent` 上把刚体类型标对。标错的话，平台会掉下去，或者角色无视平台的运动。

### 诊断落后一帧

画面若正好比物理晚一帧，就查调用顺序：Simulate 多半跑在 FillSceneFromWorld / SetSceneRenderParams **之后**。把 Simulate 在 Update 里提前，或者去掉别处重复的变换写入。

同一帧里，Simulate 刚结束时和提交开始时各记一次变换 Y。两个值必须相同。

### 渲染插值（进阶）

固定物理步长配可变渲染帧率时，如果没有**插值**，画面会顿。做法是保存上一份和当前的物理变换，按渲染 alpha 在两步之间混合。Afire 的基线直接用最新变换。60 帧、可变 dt 时这样够用；如果你采用很激进的固定子步，再加插值。

### 编辑器和暂停的模拟

第十三部分的编辑器在制作时可以跳过 Simulate。检查器直接改 Transform，提交立刻显示修改。不要在同一帧、同一个动力学实体上既跑 Simulate 又让检查器直接写变换，位置会抢。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### 引擎节拍拥有顺序约定

**概念：** 标准的 Update 顺序

**决策：** 引擎节拍拥有顺序约定

**原因：** 演示在 OnUpdate 里写明顺序；自研游戏照抄 Platformer2DDemo 的模式。

**在 Afire 中：** `Platformer2DDemo` 在提交之前的 Update

### 变换写在积分器 / 求解器内部

**概念：** Afire 的隐式同步

**决策：** 变换写在积分器 / 求解器内部

**原因：** 没有单独的同步 API，重复状态的 bug 更少。

**在 Afire 中：** `RigidbodyIntegrator2D` 的 SetTranslation

### 组件上的 RigidbodyBodyType 枚举

**概念：** 运动学刚体和动力学刚体

**决策：** 组件上的 RigidbodyBodyType 枚举

**原因：** 移动平台用运动学；角色用动力学。

**在 Afire 中：** `Rigidbody2DComponent` 的刚体类型

### Simulate 排在 world.Rendering().SubmitLit 之前

**概念：** 诊断落后一帧

**决策：** Simulate 排在 `world.Rendering().SubmitLit` 之前（旧名 `FillStandardLitSceneFromWorld`）

**原因：** 开启模拟时，EditorApplication 和各个演示都在物理之后收集场景。

**在 Afire 中：** 对比 Platformer2DDemo 和顺序写反的桩代码

### 可选的上一份 / 当前变换缓冲

**概念：** 渲染插值（进阶）

**决策：** 可选的上一份 / 当前变换缓冲

**原因：** Afire 基线只用最新变换；这里标出扩展点。

**在 Afire 中：** 将来的 PhysicsInterpolationComponent 模式

### 在 !editorSimulate 时关掉 Simulate

**概念：** 编辑器和暂停的模拟

**决策：** 在 !editorSimulate 时关掉 Simulate

**原因：** 制作变换时，物理不要和检查器打架。

**在 Afire 中：** SceneEditor3DDemo 的模拟开关

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Afire 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/physics/PhysicsSubsystem.cpp`
- `src/afire/demo/Platformer2DDemo.cpp`
- `src/afire/demo/PhysicsBallThrow3DDemo.cpp`
- `src/afire/scene/SceneSubmit.cpp`

### 第 1 步 — 审计 Platformer2DDemo 的 Update 顺序

先处理输入和速度，再 Simulate2D，然后才是玩法和战斗。物理在渲染收集之前。

*输入速度之后再 Simulate2D*

```cpp
// src/afire/demo/Platformer2DDemo.cpp (lines 372–383)
        Afire::Vector2 v = playerRb->GetVelocity();
        v.x = run * 10.0F;
        const bool jumpPressed = playerRb->IsGrounded() && in.IsKeyPressedThisFrame(GLFW_KEY_SPACE);
        if (jumpPressed) {
            v.y = 12.8F;
        }
        playerRb->SetVelocity(v);

        physics.Simulate2D(world, timing);
```

### 第 2 步 — 确认 PhysicsSubsystem 入口

Simulate2D 转发给 world2D。调用点必须在你的引擎循环里、场景填充之前。

*Simulate2D 入口*

```cpp
// src/afire/physics/PhysicsSubsystem.cpp (lines 12–15)
void PhysicsSubsystem::Simulate2D(GameWorld& world, const FrameTiming& timing) {
    queries2D.SetCellWorldSize(world2D.GetBroadPhaseCellSize());
    world2D.Simulate(world, timing);
}
```

### 第 3 步 — 做一次落后一帧的实验

故意把 Simulate 挪到提交之后跑一次，截图能看见滞后，然后立刻改回来。

### 第 4 步 — 运动学平台测试

脚本每帧移动平台变换。动力学的角色应该能站在上面，平台自己不掉下去。

### 第 5 步 — 三维投掷演示的顺序

PhysicsBallThrow3DDemo::Simulate 在演示节拍里排在渲染之前，约定和二维相同。

*演示 Simulate 钩子里的 Simulate3D*

```cpp
// src/afire/demo/PhysicsBallThrow3DDemo.cpp (lines 222–230)
        PhysicsWorld3DSettings& phys = physics.GetWorld3D().GetSettings();
        phys.gravityY = guiGravityY;
        phys.substeps = 3;
        phys.resolveIterations = 10;
        phys.baumgarteContactBias = 0.0F;
        physics.Simulate3D(world, timing);
```

### 第 6 步 — 蒙皮网格和物理胶囊

第六部分的动画可能让可视网格相对偏移，而物理胶囊驱动的是实体根。角色要写明这层拆分。

### 第 7 步 — 编辑器暂停物理

编辑器模拟关掉时，跳过 PhysicsSubsystem。检查器对 Transform 的修改直接进入提交。

### 第 8 步 — 把团队约定写下来

在引擎节拍里加一段注释，列出标准顺序：

```text
// Input → Gameplay → physics.Simulate2D/3D → Animation → FillScene → Present
```

## 5. 和引擎其余部分的关系

**第十一部分**的动画状态机在 Simulate 之后读物理速度。**第五部分**的相机跟随对准物理之后的变换。**第十三部分**的编辑器在制作时可以关掉模拟。**第十六部分**的分析器在帧时间叠层里把物理 CPU 和提交 CPU 分开。

如果 SceneSubmit 在帧与帧之间缓存、Simulate 之后又不失效，即使节拍看起来对，滞后也会复现。物理之后一定要重建快照。

## 6. 易错点与调试

- **一帧模拟两次** — Update 和固定节拍都调用的话，重力会变成两倍。
- **模拟过程中改变换** — 会抢写；暂停时改，或者实体是运动学的再改。
- **一个实体同时开了三维和二维** — 变换写入互相冲突。
- **Simulate 排在 `world.Rendering().SubmitLit` 之后** — 学生引擎里最常见的滞后（旧名 `FillStandardLitSceneFromWorld`）。
- **相机跟随在模拟之前** — 相机会单独落后一帧，和精灵滞后是两件事。

**调试流程：** Simulate 之后和 SceneSubmit 处各记一次变换 Y，必须相同。对调用顺序做二分：逐个注释掉子系统，直到滞后消失。

## 7. 练习

1. Simulate2D 刚结束时和进入 SceneSubmit 时各记一次变换 Y，两个值必须相同。
2. 把 Simulate 挪到提交之后一帧，截一张精灵陷进地面网格的图。
3. 画引擎节拍图，比较 Platformer2DDemo 和 PhysicsBallThrow3DDemo 的调用图。
4. 关掉编辑器模拟，在检查器里移动道具，松手后确认物理不会把它弹回去。
5. 在 Simulate 和 Submit 周围加带范围的计时标签，把帧图截进实验笔记。

## 小结

每一帧都必须先跑完物理，再做 SceneSubmit。Afire 在 Simulate 期间更新 TransformComponent。在引擎循环里守住顺序，并分清运动学和动力学各自的职责。

---

下一篇：[第十五部分 — 音频、AI 与脚本](../part-15-audio-ai-scripting/index-chi.md)。
