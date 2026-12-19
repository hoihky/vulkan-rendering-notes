# 动画片段

> **跟着做的里程碑：** 蒙皮角色循环播放走路动画，手动切换时交叉淡化平滑。

**Afire API 说明：** 关节调色板必须在 **`OnUpdate` 里定稿**，并且发生在 **`OnRender` 中的 `world.Rendering().SubmitLit` 之前**。旧文档说“在 `FillStandardLitSceneFromWorld` 之前”，那个名字转到的是同一个 **`LitSceneSubmitter`** 收集。

**本章你会学会：**

- 用 AnimatorComponent 上的循环模式推进片段时间。
- 通过 SetClipIndexWithCrossfade 在片段之间交叉淡化。
- 在提交时用 ComputeJointPalette 产出关节调色板。

## 1. 我们要解决的问题

骨骼 **动画片段** 是关节上随时间变化的 TRS 关键帧。玩法需要一个组件来推进时间、采样关键帧、混合状态，再喂给骨骼，而且不把 glTF 细节塞进渲染器。

跟着做：给你的蒙皮角色加上 AnimatorComponent，循环播放走路片段。

### 给初学者的动画片段

**动画片段** 是随时间的关键帧运动：“0.0 秒膝盖弯 10°，0.5 秒膝盖弯 40°”。

**播放循环：**

```text
Each frame:
  timeSeconds += dt
  if loop: wrap time to [0, clipDuration)
  sample TRS keys at time → local joint transforms
  multiply up hierarchy → world joint matrices
  world × inverseBind → jointPalette[i]
```

**交叉淡化：** 从走到跑，用 0.2 秒混合两段姿势，而不是突然跳变：

```text
pose = lerp(poseWalk, poseRun, blendFactor)
```

**AnimatorComponent** 拥有时间和片段下标；它 **不** 解析 glTF，它读的是 `SkinnedGltfAsset::clips`。

**更新顺序：** `AnimatorPlayback` 在渲染收集之前跑，这样 `SceneSubmit` 建绘制项时 `jointPalette` 已经就绪。

**循环模式：** `Loop`（走路循环）、`Once`（攻击）、`Hold`（停在最后一帧）。

## 1b. 概念深挖 — 片段播放与交叉淡化

### 更新优先级：FSM 在 Animator 之前

```cpp
// include/afire/ecs/GameComponent.hpp (concept)
ComponentUpdatePriority::AnimationDriver = 100;   // Character3DAnimFsm
ComponentUpdatePriority::AnimatorPlayback = 200;    // AnimatorComponent
```

第 N 帧由 FSM 选择片段下标；Animator 在 FSM 之后推进时间并采样关键帧。同一实体，按优先级排序。

### ComputeJointPalette — 交叉淡化混合两份姿势

```cpp
// src/afire/ecs/components/animation/AnimatorComponent.cpp (lines 120–146)
void AnimatorComponent::ComputeJointPalette(Matrix4* outPalette, std::uint32_t paletteMax) const {
    if (crossfade.active && crossfade.duration > 1.0e-4F) {
        const float blend = crossfade.elapsed / crossfade.duration;
        skeleton->ComputeBlendedPalette(
                crossfade.fromClip, fromSampleT, currentClip, sampleT, blend,
                outPalette, paletteMax);
        return;
    }
    Array<Transform> pose;
    skeleton->SampleClipPose(currentClip, sampleT, pose);
    skeleton->BuildPaletteFromPose(pose, outPalette, paletteMax);
}
```

`SetClipIndexWithCrossfade` 设置 `crossfade.fromClip`、`crossfade.elapsed` 和 `crossfade.duration`。移动状态机从待机切到走路时调用它，脚不会突然跳一下。

### 提交时的 SkinnedMeshPalette — 动画器或绑定姿势

```cpp
// src/afire/scene/submit/detail/SkinnedMeshPalette.cpp
bool SkinnedMeshPalette::TryFill(..., const AnimatorComponent* animator, ...) {
    if (animator != nullptr && animator->GetSkeleton()) {
        animator->ComputeJointPalette(outPalette, paletteMax);
        return true;
    }
    if (const SharedPtr<Skeleton>& skeleton = mesh.GetSkeleton()) {
        skeleton->BuildBindPosePalette(outPalette, paletteMax);
        return skeleton->GetJointCount() > 0;
    }
    return false;
}
```

有蒙皮网格但没有动画的静态道具仍然能以绑定姿势正确绘制。编辑器在指定片段之前摆放物体时，这很有用。

### AnimLoopMode 控制片段结束时的时间

```cpp
// include/afire/animation/AnimLoopMode.hpp
enum class AnimLoopMode : std::uint8_t {
    Loop = 0,   // wrap time with fmod
    Once = 1,   // clamp at duration, IsClipFinished() returns true
    Hold = 2,   // freeze on last frame
};
```

攻击动画用 `Once`；待机 / 走路用 `Loop`。FSM 在离开攻击状态之前检查 `IsClipFinished()`。

## 2. 核心概念

### OnUpdate 上的片段播放

`AnimatorComponent` 每帧按 `AnimLoopMode`（Loop、Once、Hold）推进 `timeSeconds`。更新优先级 `AnimatorPlayback` 在渲染收集之前运行，调色板是新的。

### 片段之间的交叉淡化

`SetClipIndexWithCrossfade` 把先前的片段和时间留在 `CrossfadeState` 里，再通过 `Skeleton::ComputeBlendedPalette` 混合调色板。移动过渡平滑，不会突然跳变。

### ComputeJointPalette 管线

求采样时间 → 可选的交叉淡化混合 → `SampleClipPose` → `BuildPaletteFromPose`。提交调用它；组件内部不存调色板。

### RetargetSkeleton

换角色模型时替换 `SharedPtr<Skeleton>` 并重置播放。CharacterCameraDemo 在 Fox 和 CesiumMan 之间切换时用它。

### 按名字查找片段

Skeleton 提供精确查找和不区分大小写的查找。片段表因资源而异时，FSM 和工具可以按名字解析待机 / 走 / 跑，不必写死下标。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Afire 落在哪里。

### 带速度和循环模式的 AnimatorComponent

**概念：** OnUpdate 上的片段播放

**决策：** 带速度和循环模式的 AnimatorComponent

**原因：** 把 **时间推进** 和 **片段选择** 分开（选择是 FSM 的事）。

**在 Afire 中：** `include/afire/ecs/components/animation/AnimatorComponent.hpp`

### SetClipIndexWithCrossfade

**概念：** 片段之间的交叉淡化

**决策：** SetClipIndexWithCrossfade

**原因：** 默认混合 0.2 秒；FSM 按角色体量设置交叉淡化时长。

**在 Afire 中：** `AnimatorComponent.cpp` — CrossfadeState 加上 ComputeBlendedPalette

### 给提交用的公开调色板 API

**概念：** ComputeJointPalette 管线

**决策：** 给提交用的公开调色板 API

**原因：** 场景代码保持薄：一次调用填满 SceneDrawItem.jointPalette 数组。

**在 Afire 中：** `AnimatorComponent::ComputeJointPalette`

### 换模型而不重新生成实体

**概念：** RetargetSkeleton

**决策：** 换模型而不重新生成实体

**原因：** 保留 GameObject 层级；更新骨骼指针和片段下标。

**在 Afire 中：** `CharacterCameraDemo::ApplyAvatarModel` — 调用 RetargetSkeleton

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Afire 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/ecs/components/animation/AnimatorComponent.hpp`
- `src/afire/ecs/components/animation/AnimatorComponent.cpp`
- `include/afire/animation/Skeleton.hpp`

### 步骤 1 — 读 AnimatorComponent API

*OnUpdate、交叉淡化、ComputeJointPalette、片段查询。*

```cpp
// include/afire/ecs/components/animation/AnimatorComponent.hpp (lines 18–55)
class AnimatorComponent final : public GameComponent {
public:
    static constexpr ComponentKind TypeKind = ComponentKind::Animator;

    [[nodiscard]] ComponentKind Kind() const noexcept override { return TypeKind; }

    [[nodiscard]] int UpdatePriority() const noexcept override {
        return ComponentUpdatePriority::AnimatorPlayback;
    }

    AnimatorComponent(SharedPtr<Skeleton> inSkeleton, std::uint32_t clipIndex, float speed = 1.0F);

    void OnUpdate(const FrameTiming& timing, GameObject& owner, IEngineContext& context) override;

    [[nodiscard]] const SharedPtr<Skeleton>& GetSkeleton() const noexcept { return skeleton; }
    [[nodiscard]] std::uint32_t GetClipIndex() const noexcept { return clipIndex; }
    [[nodiscard]] float GetTimeSeconds() const noexcept { return timeSeconds; }
    [[nodiscard]] float GetSpeed() const noexcept { return speed; }
    [[nodiscard]] AnimLoopMode GetLoopMode() const noexcept { return loopMode; }
    [[nodiscard]] bool IsClipFinished() const noexcept { return clipFinished; }
    [[nodiscard]] bool IsCrossfading() const noexcept { return crossfade.active; }

    [[nodiscard]] std::uint32_t GetClipCount() const noexcept;
    [[nodiscard]] const Utf8String& GetClipName(std::uint32_t clipIndex) const;
    [[nodiscard]] std::int32_t FindClipIndexByName(const char* name) const;

    void SetClipIndex(std::uint32_t c);
    void SetClipIndexWithCrossfade(std::uint32_t c, float crossfadeDurationSec);
    void SetSpeed(float s);
    void SetTimeSeconds(float t);
    void SetLoopMode(AnimLoopMode mode) noexcept;
    /** Resets playback to t=0 on the current clip (clears crossfade). */
    void RestartCurrentClip() noexcept;
    /** Swaps skeleton/clip (e.g. character model switch); resets playback state. */
    void RetargetSkeleton(SharedPtr<Skeleton> newSkeleton, std::uint32_t clipIndex, float newSpeed = 1.0F);

    /** Fills skin joint palette using loop mode, optional crossfade, and evaluated sample times. */
    void ComputeJointPalette(Matrix4* outPalette, std::uint32_t paletteMax) const;
```

### 步骤 2 — 顺着时间推进走

*OnUpdate：AdvanceCrossfade 加上 AdvancePrimaryTime。*

```cpp
// src/afire/ecs/components/animation/AnimatorComponent.cpp (lines 13–35)
void AnimatorComponent::OnUpdate(const FrameTiming& timing, GameObject& /*owner*/, IEngineContext& /*context*/) {
    if (!skeleton || skeleton->GetClipCount() == 0) {
        return;
    }
    AdvanceCrossfade_(timing.deltaTimeSeconds);
    AdvancePrimaryTime_(timing.deltaTimeSeconds);
}

void AnimatorComponent::AdvancePrimaryTime_(const float deltaSeconds) {
    const std::uint32_t c = clipIndex < skeleton->GetClipCount() ? clipIndex : 0;
    const float dur = skeleton->GetClipDuration(c);
    AdvanceAnimClipTime(deltaSeconds, speed, dur, loopMode, timeSeconds, clipFinished);
}

void AnimatorComponent::AdvanceCrossfade_(const float deltaSeconds) {
    if (!crossfade.active) {
        return;
    }
    crossfade.elapsed += deltaSeconds;
    if (crossfade.duration <= 1.0e-4F || crossfade.elapsed >= crossfade.duration) {
        crossfade.active = false;
    }
}
```

### 步骤 3 — 看交叉淡化请求

*SetClipIndexWithCrossfade：记下 fromClip / fromTime。*

```cpp
// src/afire/ecs/components/animation/AnimatorComponent.cpp (lines 66–81)
void AnimatorComponent::SetClipIndexWithCrossfade(const std::uint32_t c, const float crossfadeDurationSec) {
    if (!skeleton || c >= skeleton->GetClipCount()) {
        SetClipIndex(c);
        return;
    }
    if (c == clipIndex && !crossfade.active) {
        return;
    }
    crossfade.active = true;
    crossfade.fromClip = clipIndex < skeleton->GetClipCount() ? clipIndex : 0;
    crossfade.fromTime = timeSeconds;
    crossfade.duration = (crossfadeDurationSec > 1.0e-4F) ? crossfadeDurationSec : 0.2F;
    crossfade.elapsed = 0.0F;
    clipIndex = c;
    timeSeconds = 0.0F;
    clipFinished = false;
```

### 步骤 4 — 跟着 ComputeJointPalette

*交叉淡化分支，对比 SampleClipPose 加 BuildPaletteFromPose。*

```cpp
// src/afire/ecs/components/animation/AnimatorComponent.cpp (lines 120–146)
void AnimatorComponent::ComputeJointPalette(Matrix4* outPalette, const std::uint32_t paletteMax) const {
    if (outPalette == nullptr || !skeleton || skeleton->GetJointCount() == 0) {
        return;
    }
    const std::uint32_t c = clipIndex < skeleton->GetClipCount() ? clipIndex : 0;
    const float dur = skeleton->GetClipDuration(c);
    const float sampleT = EvaluateAnimSampleTime(timeSeconds, dur, loopMode);

    if (crossfade.active && crossfade.duration > 1.0e-4F) {
        const float blend = crossfade.elapsed / crossfade.duration;
        const float fromDur = skeleton->GetClipDuration(crossfade.fromClip);
        const float fromSampleT = EvaluateAnimSampleTime(crossfade.fromTime, fromDur, AnimLoopMode::Hold);
        skeleton->ComputeBlendedPalette(
                crossfade.fromClip,
                fromSampleT,
                c,
                sampleT,
                blend,
                outPalette,
                paletteMax);
        return;
    }

    Array<Transform> pose;
    skeleton->SampleClipPose(c, sampleT, pose);
    skeleton->BuildPaletteFromPose(pose, outPalette, paletteMax);
}
```

### 步骤 5 — 给你的角色加上 Animator

```cpp
auto& anim = *go->AddComponent<AnimatorComponent>(asset.skeleton, asset.walkClipIndex, 1.f);
anim.SetLoopMode(AnimLoopMode::Loop);
```

确认 OnUpdate 在 `world.Rendering().SubmitLit`（或旧的 `FillStandardLitSceneFromWorld`）之前运行。

### 步骤 6 — 在调试 UI 里拖时间

暂停时调用 `SetTimeSeconds`。提交运行时，网格应该停在迈步中途的姿势。

### 步骤 7 — 手动把走路交叉淡化到跑步

```cpp
anim.SetClipIndexWithCrossfade(runClipIndex, 0.25f);
```

观察 0.25 秒的混合，而不是四肢突然跳变。

### 步骤 8 — 里程碑检查：循环的走路周期

角色持续播放走路片段；根和四肢都在变形；生成之后没有 T 姿势闪一下。

## 5. 它和引擎其余部分怎么接

**移动状态机** 选择片段下标；Animator 执行播放。**GPU 蒙皮** 读取每次绘制从 jointPalette 上传的调色板。**Skeleton** 拥有从 glTF 导入的片段数据。

## 6. 坑与调试

- **欧拉插值** — Afire 在旋转通道上对四元数做球面插值；不要手工线性插值欧拉关键帧。
- **瞬间切换片段** — 移动变化要用交叉淡化。
- **片段还没指定就采样** — 无效的片段下标会闪出绑定姿势；生成时校验片段数量。
- **在提交之后才 tick** — 调色板滞后一帧；遵守 UpdatePriority 的顺序。

## 7. 练习

1. 走路循环时每帧打印 timeSeconds，确认在时长处回绕。
2. 以 50% 交叉淡化混合两段片段，截一张混合中途的姿势。
3. 调用 RetargetSkeleton，在不删除 GameObject 的情况下交换 Fox / CesiumMan。

## 小结

AnimatorComponent 每帧在提交之前推进片段时间、做交叉淡化，并通过 Skeleton 构建关节调色板。

---

下一章：[GPU 蒙皮](09-gpu-skinning-chi.md)。
