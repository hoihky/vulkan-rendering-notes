# AI 转向

> **跟着做的里程碑：** 敌人用 Arrive 减速追向玩家，二维或三维转向演示里都能停住。

**本节你会学到：**

- 用 SteeringComposer 组合 Seek / Arrive / Flee。
- 为二维和三维代理配置 AiSteeringPlane。
- 每次 Update 把玩家变换写进黑板目标。

## 1. 我们要解决的问题

滑过去的敌人看起来像机器。**转向行为**用简单规则算出方向：寻向玩家、受威胁时逃离、抵达时不要冲过头，再把它们加成加速度。

Afire 把行为放在 `ISteeringBehavior` 后面，共用挂在 `AiAgentComponent` 上的 `AiBlackboard`。你会在 SceneSubmit **之前**，用合成出的加速度去驱动 Transform 或刚体速度，并可以按需把速度接到第十一部分的精灵状态机上。

里程碑：SteeringShowcase3DDemo 里的敌人用 Arrive 减速追向玩家，在 0.5 米内停住，不再来回振荡。

## 1b. 概念深挖 — SteeringComposer 的权重

### 行为返回的是加速度，不是速度

每个 `ISteeringBehavior` 把代理状态加上黑板目标，映射成期望的**加速度**。`SteeringComposer` 把加权输出加起来：

```cpp
// include/afire/ai/steering/SteeringBehaviors.hpp
class SteeringComposer final {
    void AddBehavior(const ISteeringBehavior& behavior, const float weight);
    [[nodiscard]] Vector2 Compose(
            const Vector2& positionXZ,
            const Vector2& velocityXZ,
            AiBlackboard& board) const;
};
```

Seek 拉向目标；Arrive 在减速半径内把力缩小；Flee 往外推。权重决定谁说了算。`(Seek, 1.0) + (Avoid, 2.0)` 让靠近墙时躲避压过单纯追击。

### AiAgentComponent 上的 AiBlackboard

每个代理共用的存储里放着目标实体 id、减速半径、最大速度。行为通过黑板读写，彼此不必绑死。Update 在合成**之前**把玩家变换写进黑板，再把得到的加速度加到速度或 `TransformComponent` 上。

### SteeringShowcase3DDemo 里的三维变体

`SteeringComposer3D` 用完整的 Vector3 位置，镜像二维 API。演示给地面敌人合成 Seek 加 Arrive。Arrive 的减速半径避免绕着玩家来回冲。

转向要在 SceneSubmit 之前跑，提交出去的变换才会在同一帧反映最新的 AI 运动。

## 2. 核心概念

### 转向是加速度的合成

**转向行为**把代理状态和世界目标映射成期望的**加速度**（不直接给速度）。

| 行为 | 什么时候输出 |
|----------|----------------|
| Seek | 朝目标加速 |
| Flee | 远离威胁加速 |
| Arrive | 在减速半径内按比例缩放速度的 Seek |
| Wander | 扰动朝向，做出闲逛 |

Afire 的二维行为实现 `ISteeringBehavior::ComputeAcceleration(positionXZ, velocityXZ, board)`。**SteeringComposer** 把加权输出加起来。加新行为时不必改 Seek 的代码。

### AiBlackboard 的槽位约定

行为从 **AiBlackboard** 的浮点和整数槽读目标：

```text
Seek/Arrive: float(0)=targetX, float(1)=targetZ
Arrive:      float(2)=slowingRadius
Wander:      int(0)=RNG seed scratch
```

玩法或状态机每帧写槽；转向去读。槽位没声明就复用，会出现“敌人跑向原点”这种 bug。

### AiSteeringPlane

`AiAgentComponent` 决定转向的 `Vector2` 怎么映射成运动：

| 平面 | 映射到 |
|-------|---------|
| `XzWorld` | 世界 X 和 Z（地面上的三维角色） |
| `XyRigidbody2D` | `Rigidbody2DComponent` 的速度 X/Y |

平面要和第十四部分的物理匹配。横版代理用 `XyRigidbody2D`；Maze3D 的敌人用 `XzWorld`。

### Arrive 和 Seek 的稳定性

裸的 Seek 会冲过正在晃的目标。**Arrive** 在半径内把期望速度按 `dist / slowRadius` 缩放：

```text
if dist < slowRadius: speed = dist / slowRadius
desired = normalize(offset) * speed
accel = (desired - velocity) * weight
```

`slowRadius` 要相对代理最大速度来调。Afire 在 `SteeringArrive` 里用 `br > 0.05` 做保护。

### AiAgentComponent 是 AI 的枢纽

转向之外，`AiAgentComponent` 还可以挂状态机、GOAP 库、模糊模块、路径折线，各自有启用标志。本章只看：

```text
blackboard + steeringComposer + maxSpeed + steeringPlane
```

`GameAiSubsystem::SimulateGameAi` 每帧推进每个已启用的代理。

### 把运动接到动画上

第十一部分的精灵状态机按**速度**和黑板里的战斗整数选片段：

```text
steering → velocity magnitude → FSM "run" vs "idle"
blackboard combat int → hurt/attack overlay clip
```

AI 子系统写速度；动画读状态。不要用动画计时器去驱动转向。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### ISteeringBehavior 加 SteeringComposer

**概念：** 转向是加速度的合成

**决策：** ISteeringBehavior 加 SteeringComposer

**原因：** 加权求和可以扩展。加 Flee 时不必改 Seek 的源码。

**在 Afire 中：** `include/afire/ai/steering/SteeringBehaviors.hpp`。

### 浮点槽 0–2 给二维 Seek / Arrive

**概念：** AiBlackboard 的槽位约定

**决策：** 浮点槽 0–2 给二维 Seek / Arrive

**原因：** 行为实现保持无状态，各个演示都能复用。

**在 Afire 中：** `src/afire/ai/steering/SteeringBehaviors.cpp`。

### AiAgentComponent 上的枚举

**概念：** AiSteeringPlane

**决策：** AiAgentComponent 上的枚举

**原因：** 一条代理代码路径同时服务二维物理和三维 XZ 行走。

**在 Afire 中：** `include/afire/ecs/components/ai/AiAgentComponent.hpp`。

### SteeringArrive 使用减速半径槽

**概念：** Arrive 和 Seek 的稳定性

**决策：** SteeringArrive 使用减速半径槽

**原因：** 教的是稳定追击，玩法里不必手调速度钳制。

**在 Afire 中：** SteeringBehaviors.cpp 第 34–51 行。

### kAiBlackboardIntSprite2DCombatCommand

**概念：** 把运动接到动画上

**决策：** kAiBlackboardIntSprite2DCombatCommand

**原因：** 给状态机写明跨系统槽位，AI 和动画模块之间不必硬包含。

**在 Afire 中：** `include/afire/ai/AiBlackboardSprite2DAnim.hpp`。

### GameAiSubsystem::SimulateGameAi

**概念：** AiAgentComponent 是 AI 的枢纽

**决策：** GameAiSubsystem::SimulateGameAi

**原因：** 导航、感知和代理子系统的集中节拍，C++ 和互操作共用这个入口。

**在 Afire 中：** `src/afire/ai/GameAiSubsystem.cpp`。

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Afire 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/ai/steering/SteeringBehaviors.cpp`
- `include/afire/ai/steering/SteeringBehaviors.hpp`
- `include/afire/ecs/components/ai/AiAgentComponent.hpp`
- `src/afire/ai/GameAiSubsystem.cpp`

### 第 1 步 — 浏览转向头文件

*Seek、Arrive、SteeringComposer*

```cpp
// include/afire/ai/steering/SteeringBehaviors.hpp (lines 8–80)
class SteeringSeek final : public ISteeringBehavior {
public:
    Vector2 ComputeAcceleration(
            const Vector2& positionXZ, const Vector2& velocityXZ, AiBlackboard& board) const override;
};

class SteeringArrive final : public ISteeringBehavior {
public:
    Vector2 ComputeAcceleration(
            const Vector2& positionXZ, const Vector2& velocityXZ, AiBlackboard& board) const override;
};

class SteeringComposer final {
public:
    void AddBehavior(const ISteeringBehavior& behavior, const float weight);
    [[nodiscard]] Vector2 Compose(
            const Vector2& positionXZ, const Vector2& velocityXZ, AiBlackboard& board) const;
};
```

### 第 2 步 — 读 Seek 和 Arrive 的实现

*Seek 和 Arrive 的加速度*

```cpp
// src/afire/ai/steering/SteeringBehaviors.cpp (lines 9–51)
Vector2 SteeringSeek::ComputeAcceleration(
        const Vector2& positionXZ, const Vector2& /*velocityXZ*/, AiBlackboard& board) const {
    const Vector2 target{board.GetFloat(0), board.GetFloat(1)};
    Vector2 desired = target - positionXZ;
    if (desired.LengthSquared() < 1.0e-8F) {
        return Vector2::Zero;
    }
    return desired.Normalized() * weight;
}

Vector2 SteeringArrive::ComputeAcceleration(
        const Vector2& positionXZ, const Vector2& velocityXZ, AiBlackboard& board) const {
    const Vector2 target{board.GetFloat(0), board.GetFloat(1)};
    const float slowRadius = board.GetFloat(2) > 0.05F ? board.GetFloat(2) : 0.05F;
    Vector2 offset = target - positionXZ;
    const float dist = offset.Length();
    if (dist < 1.0e-5F) {
        return velocityXZ * (-1.0F) * weight;
    }
    float speed = dist < slowRadius ? dist / slowRadius : 1.0F;
    return (offset.Normalized() * speed - velocityXZ) * weight;
}
```

### 第 3 步 — 生成带 AiAgentComponent 的实体

```cpp
AiAgentComponent* agent = enemy->AddComponent<AiAgentComponent>();
agent->SetSteeringPlane(AiSteeringPlane::XzWorld);
agent->SetMaxSpeed(4.5f);
```

每次 Update 把玩家的世界 XZ 写进 `blackboard.SetFloat(0/1, ...)`。

### 第 4 步 — 合成 Seek 行为

```cpp
SteeringComposer composer;
composer.AddBehavior(seek, 1.0f);
Vector2 accel = composer.Compose(posXZ, velXZ, agent->GetBlackboard());
velocity += accel * dt;
```

积分之后把速度钳到 `maxSpeed`。

### 第 5 步 — 靠近玩家时换成 Arrive

把浮点槽 2 设成减速半径（例如 2.0f）。距离小于阈值时，用 Arrive 换掉 Seek。

### 第 6 步 — 跑 SteeringShowcase3DDemo

启动外壳选项 **14 - 3D steering**。观察多个代理，并在演示里搜黑板的写入模式。

### 第 7 步 — 接上精灵状态机的速度

二维敌人：`velocity.Length() > 0.1f` 时状态机走跑，否则待机。

### 第 8 步 — 里程碑：Arrive 不再振荡

敌人在玩家 0.5 米内停住，连续 3 秒不反向。

## 5. 和引擎其余部分的关系

**第十一部分**的精灵状态机读速度和黑板里的战斗整数。**第十四部分**的物理可以把代理速度放在 `Rigidbody2DComponent` 上。第 4 章暴露 `afire_world_simulate_game_ai`，让托管端和原生端对齐。

演示 **14** 验证三维转向。横版敌人可以用更简单的追逐，不必上完整代理栈。复杂度按游戏类型来缩。

## 6. 易错点与调试

- **SceneSubmit 之后才转向** — 画面落后一帧；要在 OnUpdate 里尽早跑。
- **忘了写黑板目标** — 敌人会朝 (0,0) 转。
- **maxSpeed = 0** — 位移是零；积分时要做保护。
- **在 Xy 刚体上用 Xz 转向** — 运动落在错误的平面上；显式设置 AiSteeringPlane。
- **Seek 和 Flee 合成却不设权重** — 平衡点附近会抖；调权重，或者按状态切换行为。

## 7. 练习

1. 给自己的敌人填一张转向调节表，写明 maxSpeed 和 slowingRadius。
2. 跑一份检查清单：只有 Seek（会冲过头）、只有 Arrive（会减速）、目标为零（没有 NaN）。
3. 在 ImGui 或日志里从代理画一条线到黑板目标。
4. 在同一实体上比较 `XzWorld` 和 `XyRigidbody2D`，描述平面搞错时的症状。
5. 玩家移动时每帧记录黑板浮点 0 和 1，确认没有过期值。

## 小结

AI 转向在 AiBlackboard 的数据上合成 ISteeringBehavior 的加速度，再用 AiSteeringPlane 选择二维还是 XZ 世界。Afire 把行为数学、ECS 运动积分和动画状态机拆开。

---

下一章：[C# 脚本](04-scripting-chi.md)。
