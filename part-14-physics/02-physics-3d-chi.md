# 三维物理

> **跟着做的里程碑：** 动态球体撞到地面，同一帧按物理更新后的位置画出来。

**Spark API 说明：** **`Simulate3D`** 之后，带光照的场景通过 **`world.Rendering().SubmitLit`** 抓取变换。**`FillStandardLitSceneFromWorld`** 是 **`LitSceneSubmitter`** 内部同一次收集步骤的名字。

**本节你会学到：**

- 经 PhysicsSubsystem 接入 PhysicsWorld3D，并配置子步。
- 用 PhysicsBallThrow3DDemo 作为三维物理基线。
- 把角色控制器和触发器模拟排在基础三维步之后。
- 让物理改写留在渲染和 Vulkan 代码路径之外。

## 1. 我们要解决的问题

三维游戏需要刚体、可控制的角色，以及触发体积。Spark 把它们拆成几个模拟器，由 **PhysicsSubsystem** 串起来。你在 Update 里调用 `Simulate3D` 或 `SimulateAll3D`，再用更新后的变换提交场景。子步用 CPU 换堆叠和高速抛射物的接触稳定性。

除了玩法系统，渲染不引入物理头文件。桥始终是 `TransformComponent`。

里程碑：在 PhysicsBallThrow3DDemo 里扔球。球在地面上弹起，同一帧网格位置和物理刚体一致。

## 1b. 概念深挖 — 分子步的三维模拟

### 用子步稳住接触

三维模拟把帧时间拆成 `settings.substeps` 次积分。高速抛射物和堆起来的箱子才稳得住：

```cpp
// src/spark/physics/PhysicsWorld3D.cpp
void PhysicsWorld3D::Simulate(GameWorld& world, const FrameTiming& timing) {
    const int substeps = std::max(1, settings.substeps);
    const float h = dt / static_cast<float>(substeps);

    ColliderBakePipeline3D::GetDefault().Rebuild(world, broadPhaseCellSize, colliders, broadPhase);
    CollectDynamicBodies3D(world, bodies);

    for (int s = 0; s < substeps; ++s) {
        RigidbodyIntegrator3D::IntegrateSubstep(bodies, h, settings, colliders, broadPhase, ...);
        ContactResolver3D::ApplyStaticNormalImpulses(...);
        ContactResolver3D::ResolvePenetrations(...);
        ContactResolver3D::ResolveDynamicPairVelocities(...);
        JointSolver3D::SolveSubstep(world, h, settings);
    }
}
```

每个子步都是一次完整的积分 → 冲量 → 穿透 → 关节循环，用的是同一份已烘焙的碰撞体。

### PhysicsSubsystem 按职责拆模拟器

基础刚体、角色控制器和触发体积分成独立的遍：

```cpp
// src/spark/physics/PhysicsSubsystem.cpp
void PhysicsSubsystem::SimulateAll3D(GameWorld& world, const FrameTiming& timing) {
    world3D.Simulate(world, timing);
    characterController3D.Simulate(world, timing);
    triggerVolumes3D.Simulate(world, timing);
}
```

控制器会覆盖玩家胶囊的原始积分；触发器发出重叠事件，但不挡住运动。渲染仍然只读 `TransformComponent`。

### PhysicsBallThrow3DDemo 作为三维基线

演示给球和地面材质配置恢复系数，在 Update 里调用 `Simulate3D`，然后提交。顺序正确时，同一帧网格位置和物理刚体一致。

## 2. 核心概念

### PhysicsWorld3D 的范围

三维模拟处理刚体（动态、静态、运动学）、盒子 / 球体 / 胶囊碰撞体，以及关节。Spark 把**角色控制器**和**触发体积**拆成单独的模拟器，放在基础刚体步之后调用。控制器覆盖玩家胶囊的原始积分；触发器发出重叠事件，但不挡住运动。

积分路径上的扫描 CCD 能减少高速物体隧穿。当速度 × dt 超过碰撞体厚度时就该打开。

### 分子步的三维积分

二维是一次把整帧 dt 走完。`PhysicsWorld3D::Simulate` 则把帧 dt 除以 `settings.substeps`，每个子步都做：积分 → 静态冲量 → 穿透求解 → 动态对速度 → 关节。碰撞体重建在子步循环**之前**，每帧只做一次。

子步越多，堆叠越稳，隧穿越少，CPU 也越贵。`resolveIterations` 和 `jointIterations` 是子步次数之外的内层求解质量。PhysicsBallThrow3DDemo 把这三项都暴露出来，另外还有 `baumgarteContactBias`（干净弹跳的球常常设成 0）。

### SimulateAll3D 的顺序

`PhysicsSubsystem::SimulateAll3D` 按顺序调用三次：

```text
world3D.Simulate → characterController3D → triggerVolumes3D
```

基础动力学移动道具和散落的球；控制器在冲量之后再调整玩家变换；触发器检测重叠，给玩法回调用，不和渲染耦合。

### 三维里的变换与碰撞体同步

积分器通过 `ApplyTranslationDeltaToBody`，把平移增量同时加到 `TransformComponent` 和内部的 `DynamicBody3D` 碰撞体上。旋转则把四元数积分到变换上，滚动的球靠这个。渲染提交用的变换矩阵和二维是同一套。

### PhysicsBallThrow3DDemo 的纵向切片

演示生成带盒子碰撞体和物理材质的静态地面、带球体网格和碰撞体的动态球，以及恢复系数各不相同的可选方块障碍。点击施加投掷速度冲量；R 重置姿态。它用来验证三维烘焙管线、弹跳时的接触音效，以及求解器参数的界面调节。

### 不和渲染耦合

三维物理头文件不进 VulkanRenderer。玩法系统调用 Simulate；`world.Rendering().SubmitLit`（旧名 `FillStandardLitSceneFromWorld`）照旧读变换。Update 顺序正确时（第 4 章），第九部分的阴影投射体会自动用到物理之后的变换。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 落在哪里。

### 带独立模拟器的 PhysicsSubsystem 门面

**概念：** PhysicsWorld3D 的范围

**决策：** PhysicsSubsystem 门面，模拟器彼此分开

**原因：** Simulate3D、SimulateCharacterControllers3D、SimulateTriggerVolumes3D 可以单独调用。

**在 Spark 中：** `include/spark/physics/PhysicsSubsystem.hpp`

### PhysicsWorld3DSettings.substeps

**概念：** 分子步的三维积分

**决策：** PhysicsWorld3DSettings.substeps

**原因：** 质量和性能可配；演示把滑条放进界面。

**在 Spark 中：** `PhysicsWorld3D::Simulate` 的子步循环

### 控制器排在刚体基础步之后

**概念：** SimulateAll3D 的顺序

**决策：** 控制器在刚体基础步之后

**原因：** 同一帧里，玩家移动覆盖原始刚体结果。

**在 Spark 中：** `PhysicsSubsystem::SimulateAll3D`

### ApplyTranslationDeltaToBody 辅助函数

**概念：** 三维里的变换与碰撞体同步

**决策：** ApplyTranslationDeltaToBody 辅助函数

**原因：** 窄相几何和被绘制网格的原点保持对齐。

**在 Spark 中：** `RigidbodyIntegrator3D.cpp`

### 投掷冲量加材质调节

**概念：** PhysicsBallThrow3DDemo 的纵向切片

**决策：** 投掷冲量加材质调节

**原因：** 和 ThreeDDemo 并排的最小三维物理回归场景。

**在 Spark 中：** `src/spark/demo/PhysicsBallThrow3DDemo.cpp`

### 和 ThreeDDemo 用同一次 SceneSubmit

**概念：** 不和渲染耦合

**决策：** 和 ThreeDDemo 用同一次 SceneSubmit

**原因：** 物理只改 ECS 变换和刚体状态。

**在 Spark 中：** 模拟之后的标准光照收集

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Spark 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `src/spark/physics/PhysicsSubsystem.cpp`
- `src/spark/physics/PhysicsWorld3D.cpp`
- `include/spark/demo/PhysicsBallThrow3DDemo.hpp`
- `src/spark/demo/PhysicsBallThrow3DDemo.cpp`

### 第 1 步 — 读 SimulateAll3D 的顺序

三次模拟调用。先分清什么时候用整包，什么时候只跑单独的遍。

*SimulateAll3D 的顺序*

```cpp
// src/spark/physics/PhysicsSubsystem.cpp (lines 12–33)
void PhysicsSubsystem::Simulate2D(GameWorld& world, const FrameTiming& timing) {
    queries2D.SetCellWorldSize(world2D.GetBroadPhaseCellSize());
    world2D.Simulate(world, timing);
}

void PhysicsSubsystem::Simulate3D(GameWorld& world, const FrameTiming& timing) {
    world3D.Simulate(world, timing);
}

void PhysicsSubsystem::SimulateAll3D(GameWorld& world, const FrameTiming& timing) {
    world3D.Simulate(world, timing);
    characterController3D.Simulate(world, timing);
    triggerVolumes3D.Simulate(world, timing);
}
```

### 第 2 步 — 看三维子步循环

碰撞体每帧重建一次；积分和求解在每个子步里重复。

*PhysicsWorld3D::Simulate*

```cpp
// src/spark/physics/PhysicsWorld3D.cpp (lines 17–41)
void PhysicsWorld3D::Simulate(GameWorld& world, const FrameTiming& timing) {
    const float dt = timing.deltaTimeSeconds;
    if (dt <= 0.0F) {
        return;
    }

    const int substeps = std::max(1, settings.substeps);
    const float h = dt / static_cast<float>(substeps);

    Array<Collider3D> colliders;
    SpatialHashGrid3D broadPhase;
    ColliderBakePipeline3D::GetDefault().Rebuild(world, broadPhaseCellSize, colliders, broadPhase);

    Array<std::uint32_t> queryScratch;
    Array<DynamicBody3D> bodies;
    CollectDynamicBodies3D(world, bodies);

    for (int s = 0; s < substeps; ++s) {
        RigidbodyIntegrator3D::IntegrateSubstep(bodies, h, settings, colliders, broadPhase, queryScratch);
        ContactResolver3D::ApplyStaticNormalImpulses(bodies, colliders, broadPhase, queryScratch, h, settings);
        ContactResolver3D::ResolvePenetrations(bodies, colliders, broadPhase, queryScratch, settings);
        ContactResolver3D::ResolveDynamicPairVelocities(bodies, h, settings);
        JointSolver3D::SolveSubstep(world, h, settings);
    }
}
```

### 第 3 步 — 跑 PhysicsBallThrow3DDemo

启动演示：静态地面碰撞体、可投掷的动态球、方块障碍。调子步滑条，看它对球堆的影响。

### 第 4 步 — 跟上投掷和 Simulate 调用

*投掷输入与 Simulate3D*

```cpp
// src/spark/demo/PhysicsBallThrow3DDemo.cpp (lines 198–230)
        if (in.IsMouseButtonPressedThisFrame(0)) {
            const Spark::Vector3 dir = camera.Forward().Normalized();
            ballTr->SetTranslation(camera.position + dir * 0.55F);
            ballRb->SetAngularVelocity(Spark::Vector3::Zero);
            ballRb->SetVelocity(dir * guiThrow + Spark::Vector3::UnitY * upKick);
        }
        if (in.IsKeyPressedThisFrame(GLFW_KEY_R)) {
            ballTr->SetTranslation({0.0F, 1.25F, 2.0F});
            ballRb->SetVelocity(Spark::Vector3::Zero);
            ballRb->SetAngularVelocity(Spark::Vector3::Zero);
        }

        PhysicsWorld3DSettings& phys = physics.GetWorld3D().GetSettings();
        phys.gravityY = guiGravityY;
        phys.substeps = 3;
        phys.resolveIterations = 10;
        phys.baumgarteContactBias = 0.0F;
        physics.Simulate3D(world, timing);
```

### 第 5 步 — 生成地面和静态碰撞体

地面盒子的 `hy` 偏移让碰撞体顶面和视觉上的 y=0 平面对齐。

*带盒子碰撞体和材质的地面实体*

```cpp
// src/spark/demo/PhysicsBallThrow3DDemo.cpp (lines 40–52)
        const float hx = Spark::kSceneGroundHalfExtent;
        const float hy = 0.18F;
        ground->AddComponent<Spark::BoxCollider3DComponent>(Spark::Vector3{hx, hy, hx}, Spark::Vector3{0.0F, hy, 0.0F});
        ground->AddComponent<Spark::Rigidbody3DComponent>(Spark::RigidbodyBodyType3D::Static, 1.0F);
        ground->AddComponent<Spark::PhysicsMaterial3DComponent>(0.62F, 0.48F, 0.58F);
```

### 第 6 步 — 调节 PhysicsMaterial3D

球和地面的恢复系数、摩擦不同。用界面上的恢复系数滑条比较弹起高度。

### 第 7 步 — 角色控制器（可选）

如果用了 `CharacterController3DComponent`，在 `Simulate3D` 之后调用 `SimulateCharacterControllers3D`。

### 第 8 步 — 触发体积重叠

拾取区域用 `SimulateTriggerVolumes3D`。玩法听信号，不听渲染器。

## 5. 和引擎其余部分的关系

**第五部分**的相机跟随对准物理之后的变换。**第九部分**的阴影投射体用同一份变换。**第十三部分**序列化 PhysicsMaterial3D 和碰撞体组件。第 4 章把二维横版和三维投掷演示的 Update 顺序放在一起说明。

角色控制器和触发体积要求 `SimulateAll3D` 的顺序。基础刚体步之前不要调用控制器。

## 6. 易错点与调试

- **渲染快照之后才 Simulate** — 运动中的网格会明显滞后。
- **静态网格标成动态** — 求解器白做功；关卡几何用 Static 刚体类型。
- **单位尺度对不上** — 物理用米、美术用厘米；把世界单位约定写下来。
- **碰撞体比网格小** — 落地时能看见穿插。
- **重置时没清角速度** — 按 R 之后球还会转。

**调试流程：** 每次投掷时，在第一次着地前后记录线速度大小。恢复系数一变，弹起后的速度就该按预期变。

## 7. 练习

1. 子步分别设成 1 和 4，各扔 10 个球；5 秒后截图比较堆叠高度。
2. 在投球演示里，同一帧记录 Simulate3D 毫秒数和场景录制毫秒数。
3. 按 R 重置，确认下一次投掷之前线速度和角速度都是 0。
4. 去掉地面碰撞体，球应穿过网格，求解器不崩溃。
5. 把界面上的 baumgarte 调成非零，对比零值时的干净弹跳和发软的接触。

## 小结

三维物理经 PhysicsSubsystem 运行，积分分子步，控制器和触发器按顺序跟在后面。Spark 用 PhysicsBallThrow3DDemo 展示可调的求解器设置。

---

下一章：[碰撞体](03-colliders-chi.md)。
