# 移动状态机

> **跟着做的里程碑：** 第六部分完成。WASD 在蒙皮的 Khronos 角色上驱动待机 / 走 / 跑的交叉淡化。

**本章你会学会：**

- 用水平速度和冲刺输入驱动 Animator 的片段选择。
- 用骨骼名字的启发式规则解析待机 / 走 / 跑片段。
- 在同一实体上让 Character3DAnimFsm 排在 AnimatorComponent 前面。

## 1. 我们要解决的问题

没有 **移动逻辑** 的原始动画播放会显得机械：站着不动也在走，一点点抖动就触发跑。有限状态机把玩法测量映射成离散片段，并做交叉淡化。

做完第六部分：把 Character3DAnimFsm 接到你的蒙皮主角上，让 WASD 选择待机、走和跑。

### 给初学者的移动状态机

**Animator** 播放片段。**FSM** 根据玩法决定 **播哪一段**：

```text
Measure horizontal speed from velocity
  speed < 0.1  → Idle clip
  speed < 4.0  → Walk clip
  speed >= 4.0 → Run clip (if sprint held)
```

**有限状态机** = 离散状态，加上切换规则：

```text
        ┌──────┐  speed up   ┌──────┐  sprint   ┌─────┐
        │ Idle │ ──────────► │ Walk │ ────────► │ Run │
        └──────┘ ◄────────── └──────┘ ◄──────── └─────┘
              speed down         speed down
```

**切换时交叉淡化：** FSM 调用 `SetClipIndexWithCrossfade`。Animator 大约用 0.15 秒混合姿势，脚不会突然跳一下。

**片段名启发式：** Spark 在骨骼上搜索 `"Walk"`、`"Run"`、`"Idle"` 这类名字。Khronos 示例通常对得上；自定义绑定可能要显式给下标。

**组件顺序：** 同一实体上 `Character3DAnimFsmComponent` 在 `AnimatorComponent` **之前** 更新。FSM 设定想要的片段，Animator 再推进时间。

第六部分到这里闭环：网格 → glTF → 骨骼 → 动画器 → GPU 蒙皮 → 移动状态机。

## 1b. 概念深挖 — Spark 里的 FSM 逻辑

### LocomotionClipSet — 从骨骼片段名解析出来

```cpp
// include/spark/animation/LocomotionClipSet.hpp
constexpr std::uint32_t kInvalidAnimClipIndex = 0xFFFFFFFFu;

struct LocomotionClipSet {
    std::uint32_t idle = 0;
    std::uint32_t walk = 0;
    std::uint32_t run = kInvalidAnimClipIndex;   // disabled when invalid
    std::uint32_t attack = kInvalidAnimClipIndex;
};
```

`ResolveLocomotionClipsFromSkeleton` 不区分大小写地搜索片段名里的 `"idle"`、`"walk"`、`"run"`、`"attack"` 子串。Khronos 示例资源通常开箱就能对上。

### 完整的 OnUpdate 决策树

```cpp
// src/spark/ecs/components/animation/Character3DAnimFsmComponent.cpp (lines 123–179)
    const bool holdingAttack = attackOk && cur == attackClip && !anim->IsClipFinished();
    if (holdingAttack) {
        want = attackClip;
        wantLoop = AnimLoopMode::Once;
    } else if (pendingAttack && attackOk) {
        want = attackClip;
        wantLoop = AnimLoopMode::Once;
    } else if (manualClipActive && ClipValid_(*anim, manualClip)) {
        want = manualClip;
        wantLoop = manualLoop;
    } else if (!locomotionDrivingEnabled) {
        return;
    } else {
        const float speed = MeasureLocomotionSpeed_(owner, timing);  // XZ velocity or transform delta
        const bool moving = speed >= walkThresh;
        const bool wantSprint = runOk && speed >= runThresh;
        if (!moving)       want = idleClip;
        else if (wantSprint) want = runClip;
        else if (walkOk)   want = walkClip;
    }
    ApplyClip_(*anim, want, wantLoop);  // crossfade when clip changes
```

**速度来源：** `Rigidbody3DComponent::GetVelocity()` 的 XZ 长度，或者没有物理体时用世界位置差。`SetLocomotionInput(moving, sprint)` 可以覆盖，给网络预测用。

### 默认阈值（可按角色调）

```cpp
// Character3DAnimFsmComponent.hpp
float walkThresh = 0.35F;      // m/s — below = idle
float runThresh = 2.2F;        // m/s — above = run (if run clip valid)
float crossfadeDuration = 0.18F;
```

### 从导入资源配置

```cpp
fsm->ConfigureLocomotionFromSkeleton(*asset.skeleton, asset.walkClipIndex);
```

名字启发式失败时，用 `SkinnedGltfAsset` 的 `walkClipIndex` 做后备。

## 2. 核心概念

### FSM 和 Animator 各管什么

`Character3DAnimFsmComponent` 决定 **哪一段片段**（待机 / 走 / 跑 / 攻击）。`AnimatorComponent` 决定 **时间怎么推进** 以及交叉淡化。选择逻辑不要放进渲染代码。

### XZ 平面上的速度阈值

移动测量来自刚体速度或世界位置的有限差分，取的是水平速度。默认走路阈值 0.35 米/秒，跑步 2.2 米/秒，可按角色尺度调整。

### ResolveLocomotionClipsFromSkeleton

不区分大小写地匹配片段名：idle / survey / rest、walk、run / jog / sprint、attack / punch。没有走路名字时，回退到 glTF 加载器给出的走路下标。

### 更新优先级顺序

FSM 用 `ComponentUpdatePriority::AnimationDriver`；Animator 用 `AnimatorPlayback`。同一 GameObject 上 FSM 必须 **先** 跑，才能在时间推进之前设好片段。

### 输入覆盖路径

`SetLocomotionInput(moving, sprint)` 让玩法直接驱动步态（WASD 示例），而不是从变换差推断速度。物理移动根节点时，这样能减轻脚滑。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Spark 落在哪里。

### Character3DAnimFsmComponent

**概念：** FSM 和 Animator 各管什么

**决策：** Character3DAnimFsmComponent

**原因：** ApplyClip_ 对兄弟 Animator 调用 SetClipIndexWithCrossfade，不另存一份播放状态。

**在 Spark 中：** `include/spark/ecs/components/animation/Character3DAnimFsmComponent.hpp`

### MeasureLocomotionSpeed_

**概念：** XZ 平面上的速度阈值

**决策：** MeasureLocomotionSpeed_

**原因：** 有刚体时用 Rigidbody3D 速度；否则对变换平移做差分。

**在 Spark 中：** `Character3DAnimFsmComponent.cpp` — MeasureLocomotionSpeed_

### LocomotionClipSet 辅助

**概念：** ResolveLocomotionClipsFromSkeleton

**决策：** LocomotionClipSet 辅助

**原因：** 把名字启发式集中起来，示例和游戏共用同一套片段解析规则。

**在 Spark 中：** `src/spark/animation/LocomotionClipSet.cpp`

### AnimationDriver 在 AnimatorPlayback 之前

**概念：** 更新优先级顺序

**决策：** AnimationDriver 在 AnimatorPlayback 之前

**原因：** 组件头文件里写明了：在 GameObject 上先加 FSM，再加 Animator。

**在 Spark 中：** `Character3DAnimFsmComponent.hpp` 注释第 20–21 行

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Spark 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/ecs/components/animation/Character3DAnimFsmComponent.hpp`
- `src/spark/ecs/components/animation/Character3DAnimFsmComponent.cpp`
- `src/spark/animation/LocomotionClipSet.cpp`
- `src/spark/demo/CharacterCameraDemo.cpp`

### 步骤 1 — 读 FSM 的公开 API

*ConfigureLocomotionFromSkeleton、阈值、SetLocomotionInput。*

```cpp
// include/spark/ecs/components/animation/Character3DAnimFsmComponent.hpp (lines 16–48)
/**
 * Selects <c>AnimatorComponent</c> locomotion clips from horizontal speed (XZ plane).
 * Optional one-shot attack clip uses <c>AnimLoopMode::Once</c>. Locomotion changes crossfade.
 *
 * Add **before** <c>AnimatorComponent</c> on the same <c>GameObject</c> so <c>OnUpdate</c> runs first.
 */
class Character3DAnimFsmComponent final : public GameComponent {
public:
    static constexpr ComponentKind TypeKind = ComponentKind::Character3DAnimFsm;

    [[nodiscard]] ComponentKind Kind() const noexcept override { return TypeKind; }

    [[nodiscard]] int UpdatePriority() const noexcept override {
        return ComponentUpdatePriority::AnimationDriver;
    }

    Character3DAnimFsmComponent() noexcept = default;

    void OnUpdate(const FrameTiming& timing, GameObject& owner, IEngineContext& context) override;

    void SetLocomotionClips(std::uint32_t idleClipIndex, std::uint32_t walkClipIndex, std::uint32_t runClipIndex) noexcept;
    /**
     * Resolves idle/walk/run/attack clips from <c>skeleton</c> clip names and applies them on this FSM.
     * <c>walkClipFallback</c> is used when no walk-named clip exists.
     */
    void ConfigureLocomotionFromSkeleton(const Skeleton& skeleton, std::uint32_t walkClipFallback = 0) noexcept;
    /** Pass index >= clip count to disable attack overlay. */
    void SetAttackClip(std::uint32_t attackClipIndex) noexcept;

    void SetWalkSpeedThreshold(float metersPerSecond) noexcept;
    void SetRunSpeedThreshold(float metersPerSecond) noexcept;
    void SetCrossfadeDuration(float seconds) noexcept;

```

### 步骤 2 — 按名字解析片段

*idle / walk / run / attack 的名字启发式。*

```cpp
// src/spark/animation/LocomotionClipSet.cpp (lines 25–51)
LocomotionClipSet ResolveLocomotionClipsFromSkeleton(
        const Skeleton& skeleton,
        const std::uint32_t walkFallback) noexcept {
    LocomotionClipSet out{};
    out.walk = walkFallback;

    static constexpr const char* kIdleNames[] = {"idle", "survey", "rest", "stand"};
    if (const std::int32_t idleIdx = FindFirstLocomotionClip(skeleton, kIdleNames, 4); idleIdx >= 0) {
        out.idle = static_cast<std::uint32_t>(idleIdx);
    }

    static constexpr const char* kWalkNames[] = {"walk"};
    if (const std::int32_t walkIdx = FindFirstLocomotionClip(skeleton, kWalkNames, 1); walkIdx >= 0) {
        out.walk = static_cast<std::uint32_t>(walkIdx);
    }

    static constexpr const char* kRunNames[] = {"run", "jog", "sprint"};
    if (const std::int32_t runIdx = FindFirstLocomotionClip(skeleton, kRunNames, 3); runIdx >= 0) {
        out.run = static_cast<std::uint32_t>(runIdx);
    }

    static constexpr const char* kAttackNames[] = {"attack", "punch", "kick", "shoot"};
    if (const std::int32_t attackIdx = FindFirstLocomotionClip(skeleton, kAttackNames, 4); attackIdx >= 0) {
        out.attack = static_cast<std::uint32_t>(attackIdx);
    }

    return out;
```

### 步骤 3 — 生成时配置

*ConfigureLocomotionFromSkeleton，再加上走 / 跑阈值。*

```cpp
// src/spark/demo/CharacterCameraDemo.cpp (lines 976–981)
    if (charAnimFsm != nullptr) {
        charAnimFsm->ClearManualClip();
        charAnimFsm->ConfigureLocomotionFromSkeleton(*asset.skeleton, asset.walkClipIndex);
        charAnimFsm->SetWalkSpeedThreshold(0.35F);
        charAnimFsm->SetRunSpeedThreshold(2.5F);
    }
```

### 步骤 4 — 顺着 OnUpdate 的片段选择走

*攻击覆盖、手动片段、速度 / 输入 → 想要的片段 → ApplyClip_。*

```cpp
// src/spark/ecs/components/animation/Character3DAnimFsmComponent.cpp (lines 114–179)
void Character3DAnimFsmComponent::OnUpdate(
        const FrameTiming& timing,
        GameObject& owner,
        IEngineContext& /*context*/) {
    AnimatorComponent* anim = owner.GetComponent<AnimatorComponent>();
    if (anim == nullptr || !anim->GetSkeleton()) {
        return;
    }

    const bool attackOk = ClipValid_(*anim, attackClip);
    const std::uint32_t cur = anim->GetClipIndex();
    const bool holdingAttack = attackOk && cur == attackClip && !anim->IsClipFinished();

    std::uint32_t want = idleClip;
    AnimLoopMode wantLoop = AnimLoopMode::Loop;

    if (holdingAttack) {
        want = attackClip;
        wantLoop = AnimLoopMode::Once;
    } else if (pendingAttack && attackOk) {
        want = attackClip;
        wantLoop = AnimLoopMode::Once;
    } else if (manualClipActive && ClipValid_(*anim, manualClip)) {
        want = manualClip;
        wantLoop = manualLoop;
    } else if (!locomotionDrivingEnabled) {
        pendingAttack = false;
        return;
    } else {
        const bool runOk = ClipValid_(*anim, runClip);
        const bool walkOk = ClipValid_(*anim, walkClip);

        bool moving = false;
        bool wantSprint = false;
        if (hasLocomotionInput) {
            moving = inputMoving;
            wantSprint = inputSprint;
        } else {
            const float speed = MeasureLocomotionSpeed_(owner, timing);
            moving = speed >= walkThresh;
            wantSprint = runOk && speed >= runThresh;
        }
        hasLocomotionInput = false;

        if (!moving) {
            if (ClipValid_(*anim, idleClip)) {
                want = idleClip;
            } else if (walkOk) {
                want = walkClip;
            }
        } else if (wantSprint && runOk) {
            want = runClip;
        } else if (walkOk) {
            want = walkClip;
        } else if (ClipValid_(*anim, idleClip)) {
            want = idleClip;
        }
    }
    pendingAttack = false;

    if (!ClipValid_(*anim, want) && ClipValid_(*anim, idleClip)) {
        want = idleClip;
        wantLoop = AnimLoopMode::Loop;
    }

    ApplyClip_(*anim, want, wantLoop);
```

### 步骤 5 — 从物理或变换测量速度

*Rigidbody3D 速度的 XZ 长度，或位置差。*

```cpp
// src/spark/ecs/components/animation/Character3DAnimFsmComponent.cpp (lines 93–111)
float Character3DAnimFsmComponent::MeasureLocomotionSpeed_(
        const GameObject& owner,
        const FrameTiming& timing) noexcept {
    if (const Rigidbody3DComponent* rb = owner.GetComponent<Rigidbody3DComponent>()) {
        const Vector3 v = rb->GetVelocity();
        return std::sqrt(v.x * v.x + v.z * v.z);
    }
    const Matrix4 world = owner.GetWorldMatrix();
    const Vector3 pos{world.m[12], world.m[13], world.m[14]};
    if (!hasLastWorldPos || timing.deltaTimeSeconds <= 1.0e-6F) {
        lastWorldPos = pos;
        hasLastWorldPos = true;
        return 0.0F;
    }
    const float invDt = 1.0F / timing.deltaTimeSeconds;
    const float dx = pos.x - lastWorldPos.x;
    const float dz = pos.z - lastWorldPos.z;
    lastWorldPos = pos;
    return std::sqrt(dx * dx + dz * dz) * invDt;
```

### 步骤 6 — 每帧接上 WASD 输入

```cpp
const bool moving = input.IsKeyDown(KEY_W) || input.IsKeyDown(KEY_S) || ...;
const bool sprint = input.IsKeyDown(KEY_SHIFT);
fsm->SetLocomotionInput(moving, sprint);
```

在角色控制器里、FSM 的 OnUpdate 之前调用。

### 步骤 7 — 对照片段根运动调阈值

调整 SetWalkSpeedThreshold / SetRunSpeedThreshold，点一下移动键时走路不要闪。

### 步骤 8 — 里程碑检查：待机 → 走 → 跑

CharacterCameraDemo 外壳：站着不动（待机），按住 W（走），按住 Shift+W（跑），带交叉淡化。在你的分支里给状态切换打日志。

## 5. 它和引擎其余部分怎么接

第五部分的 **角色相机** 读的是同一实体的变换。第十四部分的物理可以把 Rigidbody3D 速度喂进 MeasureLocomotionSpeed_。**Animator** 和 **GPU 蒙皮** 在下游消费 FSM 请求的片段。

## 6. 坑与调试

- **组件列表里 FSM 排在 Animator 后面** — 会错一帧片段；遵守更新优先级和添加顺序。
- **没有滞回** — 临界速度会在走和跑之间闪；把阈值拉开，或走输入路径。
- **把移动逻辑放进渲染代码** — 片段变化会滞后；只放在 OnUpdate 里。
- **没有跑步片段** — runOk 为假就回退到走；核对 ResolveLocomotionClipsFromSkeleton 的结果。

## 7. 练习

1. 从待机加速到走再加速到跑，记录片段下标的切换。
2. 调走路阈值，让点一下 W 不触发走，只有持续移动才触发。
3. 跑步时调用 `RequestAttack()`，观察 `AnimLoopMode::Once` 的覆盖，然后回到移动。
4. 关掉 `SetLocomotionInput`，只靠速度推断，在物理驱动的胶囊上比较脚滑。
5. 列出 Fox 和 CesiumMan 资源经 `ResolveLocomotionClipsFromSkeleton` 解析出的片段下标。

## 小结

`Character3DAnimFsmComponent` 按速度阈值或显式移动输入选择待机、走、跑和攻击片段，再通过 `AnimatorComponent` 做交叉淡化。在同一个 `GameObject` 上把 FSM 加在动画器 **之前**，更新优先级才会先选择、再推进时间。第六部分到这里，角色已经蒙皮、会动、会走路。继续到第七部分看天空和进阶材质。

---

继续阅读 [第 7 部分 — 天空与材质](../part-07-sky-materials/index-chi.md)。
