# 二维物理

> **跟着做的里程碑：** 横版角色下落、落在瓦片地面上，同一帧里精灵变换和物理刚体重合。

**本节你会学到：**

- 在构建渲染快照之前先做完二维刚体模拟。
- 按阶段跟上 Spark 的 PhysicsWorld2D::Simulate。
- 经 TransformComponent 把物理变换写进精灵绘制项。
- 从游戏 Update 里接上 PhysicsSubsystem::Simulate2D。

## 1. 我们要解决的问题

第十一部分已经有二维精灵和瓦片地图，变换由玩法代码直接改。**碰撞和响应**需要单独的物理步，并且必须在 `SceneSubmit` 收集精灵矩阵之前改完位置。否则角色会穿地、停在看不见的偏移上，或者画面比输入晚一帧。

Spark 的 `PhysicsWorld2D::Simulate` 故意做成**与渲染器无关**：没有 Vulkan 类型，也不改 `SceneRenderParams`。它每帧从组件重建碰撞几何，积分刚体，解接触，再解关节。面向渲染的输出只有更新后的 `TransformComponent`，以及着地之类的玩法信号。

里程碑：跑 Platformer2DDemo。角色下落、落在瓦片上，同一帧里精灵的 Y 和物理刚体一致。

### 物理和渲染（入门）

**物理**回答：在力和碰撞之下，物体下一帧该在哪。  
**渲染**回答：给定这些位置，画面该画成什么样。

两者必须按顺序跑：

```text
OnUpdate:
  1. Read input
  2. Apply gameplay logic
  3. PhysicsWorld2D::Simulate(dt)   ← moves TransformComponents
  4. (other systems)

OnRender:
  5. SceneSubmit reads transforms   ← builds draw list from NEW positions
  6. PresentFrame                   ← GPU draws
```

物理若排在提交**之后**，精灵会比碰撞晚一帧画出来。即便求解是对的，手感也会像“穿进地板”。

Spark 让物理**不碰 Vulkan**。`PhysicsWorld2D` 从不读写 `SceneRenderParams`，只更新 `TransformComponent` 和碰撞状态。渲染不需要知道求解迭代次数，也不需要接触流形。

### 二维物理在模拟什么

| 概念 | 横版例子 |
|---------|-------------------|
| 刚体 | 带速度的角色胶囊 |
| 碰撞体 | 对齐精灵脚底的盒子 |
| 静态几何 | 瓦片地图里的实心格 |
| 重力 | 每步沿负 Y 的加速度 |
| 接触求解 | 脚碰到地面就停止下落 |

第十四部分的同步章节会把三维物理接到网格上；本章先把二维地基打好。

## 1b. 概念深挖 — PhysicsWorld2D 的模拟阶段

### 五段流水线，零个 Vulkan 类型

`PhysicsWorld2D::Simulate` 每帧按固定顺序走：重建碰撞体、积分、解接触、解关节。

```cpp
// src/spark/physics/PhysicsWorld2D.cpp
void PhysicsWorld2D::Simulate(GameWorld& world, const FrameTiming& timing) {
    const float dt = std::min(timing.deltaTimeSeconds, kMaxPhysicsStepSeconds2D);

    Array<Collider2D> colliders;
    SpatialHashGrid2D broadPhase;
    ColliderBakePipeline2D::GetDefault().Rebuild(world, broadPhaseCellSize, colliders, broadPhase);

    RigidbodyIntegrator2D::Integrate(world, dt, settings);
    ContactResolver2D::ResolveAllDynamicsAgainstStatics(world, colliders, broadPhase);
    ContactResolver2D::ResolveDynamicDynamicPairs(dynamics, settings, ...);
    JointSolver2D::Solve(world, settings);
}
```

没有 `SceneRenderParams`，也没有命令缓冲，只有对 ECS 的改写。渲染稍后在同一帧读取已经更新的 `TransformComponent`。

### Platformer2DDemo 的顺序：输入 → 物理 → 战斗

Spark 先由玩法写入速度，再模拟，然后用模拟之后的位置生成子弹和动画：

```cpp
// src/spark/demo/Platformer2DDemo.cpp
playerRb->SetVelocity(v);          // gameplay sets intent
physics.Simulate2D(world, timing); // physics writes Transform
playerCombat.TryFireOnAttackPressed(..., playerTr->GetLocalTransform().translation, ...);
```

如果 `Simulate2D` 排在 `SceneSubmit` 后面，精灵就会比碰撞晚一帧。

### PhysicsSubsystem 是玩法入口

演示程序持有一个 `PhysicsSubsystem`，在 Update 里调用 `Simulate2D`。第十四部分三维章节用同一套门面，对应 `Simulate3D` / `SimulateAll3D`。

## 2. 核心概念

### PhysicsWorld2D 在引擎里的角色

二维物理负责积分速度、解碰撞、解关节。它**不会**绑纹理、录 Vulkan 命令，也不会直接写 `SceneRenderParams`。Spark 的 `PhysicsWorld2D::Simulate` 是一次纯粹的 ECS 改写：读碰撞体和刚体组件，更新内部碰撞数组，再把结果写回 `TransformComponent` 和 `Rigidbody2DComponent` 的速度字段。

`Physics2DTriggerOverlap` 这类信号在模拟步里发出。玩法通过 `SignalId` 订阅，不走渲染回调。

### 模拟流水线的阶段

每帧 `Simulate` 走固定管线：

```text
Rebuild colliders → Integrate dynamics → Static contacts → Dynamic pairs → Joints
```

`ColliderBakePipeline2D::Rebuild` 遍历 ECS，填出 `Array<Collider2D>` 和 `SpatialHashGrid2D` 宽相。`RigidbodyIntegrator2D::Integrate` 按 `GetGravityScale()` 施加重力，钳制下落速度，再把速度积分进 `TransformComponent` 的平移。`ContactResolver2D` 处理静态和动态接触。`JointSolver2D` 放在最后，约束才能看到接触之后的速度。

漏掉任何一段都会出看得见的错：只积分不解接触，就会穿地；只求解不重建，检查器改了碰撞体尺寸之后包围盒还是旧的。

### 固定时间步与可变的渲染 dt

Spark 把 `FrameTiming::deltaTimeSeconds` 直接交给 Simulate，也就是每帧可变的 dt。要让堆叠稳定、跳跃高度一致，正式项目通常会**累积** dt，再按固定的 `1/60` 秒步进，并加上限（最多 4 个子步），避免卡顿之后掉进死亡螺旋。

Platformer2DDemo 在 Simulate 之前设置角色速度；积分器在 Simulate 内部再加重力。

### 变换回写

积分和接触求解之后，动态刚体的位置落在 `TransformComponent` 里。渲染提交必须在 Update 中的 Simulate **之后**读变换。顺序反了就会落后一帧。

着地状态（`Rigidbody2DComponent::IsGrounded`）在接触求解时更新。跳跃状态机在给向上速度之前查询它，Platformer2DDemo 就是这样做的。

### PhysicsSubsystem 门面

游戏不要直接构造 `PhysicsWorld2D`，而是调用 `PhysicsSubsystem::Simulate2D(world, timing)`。子系统持有 world2D 的设置和宽相格子尺寸，并和 `PhysicsQueryWorld2D` 共用格子大小，查询网格才能和模拟一致。

不要在 `OnRender` 里调用 Simulate。模拟属于 Update，而且要排在场景快照构建之前。

### 二维和三维分开

同一个 Transform 不要同时被 `PhysicsWorld2D` 和 `PhysicsWorld3D` 驱动。积分两次会抖。给玩法实体打标签：横版角色用 Rigidbody2D 加盒子碰撞体；ThreeDDemo 的道具用三维刚体，或者保持静态。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 落在哪里。

### PhysicsSubsystem::Simulate2D

**概念：** PhysicsWorld2D 在引擎里的角色

**决策：** PhysicsSubsystem::Simulate2D

**原因：** 子系统归引擎所有；游戏只从 Update 调用。

**在 Spark 中：** `src/spark/physics/PhysicsSubsystem.cpp`

### PhysicsWorld2D::Simulate 的有序调用

**概念：** 模拟流水线的阶段

**决策：** PhysicsWorld2D::Simulate 按固定顺序调用

**原因：** 重建 → 积分 → 求解 → 关节，阶段清楚，方便做性能分析。

**在 Spark 中：** `src/spark/physics/PhysicsWorld2D.cpp`

### 以 FrameTiming.deltaTimeSeconds 为输入

**概念：** 固定时间步与可变的渲染 dt

**决策：** 输入 FrameTiming.deltaTimeSeconds

**原因：** Spark 的基线用可变 dt；游戏可以再包一层累加器。

**在 Spark 中：** `PhysicsWorld2D::Simulate` 里的 dt 保护

### RigidbodyIntegrator2D 改写 TransformComponent

**概念：** 变换回写

**决策：** RigidbodyIntegrator2D 直接改 TransformComponent

**原因：** 物理之后，渲染矩阵只有这一处来源。

**在 Spark 中：** `src/spark/physics/simulation/RigidbodyIntegrator2D.cpp`

### Simulate2D 同步查询网格的格子尺寸

**概念：** PhysicsSubsystem 门面

**决策：** Simulate2D 同步查询网格的格子尺寸

**原因：** 查询和模拟共用同一套宽相尺度。

**在 Spark 中：** `PhysicsSubsystem::SetBroadPhaseCellSize2D`

### 每个实体只用一套组件

**概念：** 二维和三维分开

**决策：** 每个实体的组件集互斥

**原因：** 没有自动耦合，玩法自己选二维或三维栈。

**在 Spark 中：** Platformer2DDemo 对比 PhysicsBallThrow3DDemo

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Spark 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `src/spark/physics/PhysicsWorld2D.cpp`
- `include/spark/physics/PhysicsWorld2D.hpp`
- `src/spark/physics/PhysicsSubsystem.cpp`
- `src/spark/demo/Platformer2DDemo.cpp`

### 第 1 步 — 读 PhysicsWorld2D::Simulate

从碰撞体重建一直跟到关节求解。注意 `dt <= 0` 会提前返回，暂停菜单靠这个停住模拟。

*二维模拟流水线*

```cpp
// src/spark/physics/PhysicsWorld2D.cpp (lines 15–35)
void PhysicsWorld2D::Simulate(GameWorld& world, const FrameTiming& timing) {
    const float dt = timing.deltaTimeSeconds;
    if (dt <= 0.0F) {
        return;
    }

    Array<Collider2D> colliders;
    SpatialHashGrid2D broadPhase;
    ColliderBakePipeline2D::GetDefault().Rebuild(world, broadPhaseCellSize, colliders, broadPhase);

    RigidbodyIntegrator2D::Integrate(world, dt, settings);
    ContactResolver2D::ResolveAllDynamicsAgainstStatics(world, colliders, broadPhase);

    Array<DynamicBody2D> dynamics;
    SpatialHashGrid2D dynBroad;
    Array<std::uint32_t> dynPairScratch;
    CollectDynamicBodies2D(world, dynamics);
    ContactResolver2D::ResolveDynamicDynamicPairs(dynamics, settings, broadPhaseCellSize, dynBroad, dynPairScratch);

    JointSolver2D::Solve(world, settings);
}
```

### 第 2 步 — 跟上积分器的回写

重力、速度钳制，以及写回 TransformComponent 的平移。

*积分动态刚体*

```cpp
// src/spark/physics/simulation/RigidbodyIntegrator2D.cpp (lines 15–50)
void RigidbodyIntegrator2D::Integrate(
        GameWorld& world, const float deltaTimeSeconds, const PhysicsWorld2DSettings& settings) noexcept {
    world.ForEachActiveGameObject([&](GameObject* o) {
        Rigidbody2DComponent* rb = o->GetComponent<Rigidbody2DComponent>();
        TransformComponent* tr = o->GetComponent<TransformComponent>();
        if (rb == nullptr || tr == nullptr || rb->GetBodyType() != RigidbodyBodyType2D::Dynamic) {
            return;
        }
        // requires box or circle collider
        Vector2 v = rb->GetVelocity();
        v.y += settings.gravityY * rb->GetGravityScale() * deltaTimeSeconds;
        if (v.y < -settings.maxFallSpeed) {
            v.y = -settings.maxFallSpeed;
        }
        rb->SetVelocity(v);

        Vector3 pos = tr->GetLocalTransform().translation;
        pos.x += v.x * deltaTimeSeconds;
        pos.y += v.y * deltaTimeSeconds;
        tr->SetTranslation(pos);
    });
}
```

### 第 3 步 — 在演示里接上 PhysicsSubsystem

```cpp
void OnUpdate(FrameTiming t) {
    physics.Simulate2D(world, t);
    // then build scene snapshot
}
```

### 第 4 步 — 跑 Platformer2DDemo

角色胶囊加上瓦片静态碰撞体。确认下落、落地停住，以及跳跃被 IsGrounded 挡住。

*Simulate2D 之前先设速度*

```cpp
// src/spark/demo/Platformer2DDemo.cpp (lines 372–383)
        Spark::Vector2 v = playerRb->GetVelocity();
        v.x = run * 10.0F;
        const bool jumpPressed = playerRb->IsGrounded() && in.IsKeyPressedThisFrame(GLFW_KEY_SPACE);
        if (jumpPressed) {
            v.y = 12.8F;
        }
        playerRb->SetVelocity(v);

        physics.Simulate2D(world, timing);
```

### 第 5 步 — 看碰撞体重建

每次 Simulate 都从 ECS 重新烘焙碰撞体。检查器里改尺寸，下一帧就会生效。

*从仍在活动的 GameObject 重建*

```cpp
// src/spark/physics/colliders/ColliderBakePipeline2D.cpp (lines 21–41)
void ColliderBakePipeline2D::Rebuild(
        GameWorld& world, const float cellWorldSize,
        Array<Collider2D>& outColliders, SpatialHashGrid2D& outGrid) {
    outColliders.Clear();
    outGrid.Clear();
    outGrid.SetCellSize(cellWorldSize);
    ColliderBakeContext2D context{outColliders, outGrid};
    world.ForEachActiveGameObject([&](GameObject* object) {
        for (std::size_t i = 0; i < strategies.GetSize(); ++i) {
            const IColliderBakeStrategy2D& strategy = *strategies[i];
            if (strategy.Contributes(*object)) {
                strategy.Bake(*object, context);
            }
        }
    });
}
```

### 第 6 步 — 调试绘制包围盒（可选）

用线段叠出碰撞体范围，核对它是否对齐精灵脚底。

### 第 7 步 — 卡顿之后限制子步数

如果自己做固定时间步，把累加器的步数钳到 4。断点暂停之后才不会进入死亡螺旋。

### 第 8 步 — 里程碑：角色落在瓦片上

在 Simulate2D 前后记下角色的 Y。提交之后，同一帧里精灵变换和物理刚体一致。

## 5. 和引擎其余部分的关系

**第十一部分**的精灵绘制在模拟之后读 Transform。**第十三部分**会序列化二维碰撞体组件。第 3 章把碰撞体的制作讲深；第 4 章把 Update 顺序和三维放在一起约束。BroadPhase2DDemo 单独调空间哈希，不必带上完整横版玩法。

战斗和子弹必须读物理之后的变换。任何对 Transform 做命中检测的代码，都要在同一次 Update 里、Simulate2D 之后运行。

## 6. 易错点与调试

- **快照之后才推进一步物理** — 精灵会抖，并且落后一帧。
- **只该走三维的实体却开了二维物理** — 两个世界都跑时，变换会被写两次。
- **卡顿之后子步数爆炸** — 固定时间步的包装层要把子步上限设成 4。
- **跳过碰撞体重建** — 编辑器里改了瓦片之后，包围盒还是旧的。
- **在 OnRender 里 Simulate** — 确定性和输入顺序都会乱。

**调试流程：** 关掉 Simulate2D。速度代码还在跑，精灵却悬在空中，就能确认提交读的是 Transform。Rebuild 之后记下碰撞体数量；数量是 0，说明烘焙策略没注册。

## 7. 练习

1. 自由落体时在 Simulate2D 前后记录角色 Y，确认差值在误差内等于 v*dt。
2. 去掉 Simulate2D 调用，确认速度代码仍在跑，精灵却悬空。
3. 对比完整横版瓦片图和空场景上 Simulate2D 的毫秒数。
4. 在检查器里改角色盒子碰撞体尺寸，下一帧落地时接触应已更新。
5. 跑 BroadPhase2DDemo，调格子尺寸，观察配对数量和横版卡脚行为的关系。

## 小结

二维物理在 Update 里由 PhysicsWorld2D 推进，并在 SceneSubmit 之前把变换写回 ECS。Spark 每步都通过 ColliderBakePipeline2D 从组件重建碰撞体。

---

下一章：[三维物理](02-physics-3d-chi.md)。
