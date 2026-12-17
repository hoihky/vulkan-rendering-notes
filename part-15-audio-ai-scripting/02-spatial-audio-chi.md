# 空间音频

> **跟着做的里程碑：** 循环的世界提示音随距离明显变弱；拾取的一次性音效从正中播放。

**本节你会学到：**

- 用 AudioListenerComponent 或相机回退解析听者姿态。
- 通过 SoundCueComponent 的刷新排队空间提示和单声道提示。
- 用 spatialBlend 调节距离衰减和立体声声像。

## 1. 我们要解决的问题

敌人在地图另一头，脚步声却还是满音量，沉浸感就破了。**空间音频**把声源放在世界空间里，按听者朝向做立体声声像，再按距离衰减。

Spark 让 Vulkan 完全不进音频。你会在 `SoundCueComponent::FlushTo` 之前接上 `ProcessAudioListeners`，把听者挂到相机上，再把循环提示放在世界实体上。

里程碑：走开时火把循环声随距离变弱；拾取提示从正中播放（单声道）。

## 1b. 概念深挖 — 听者解析

### FlushTo 之前先 ProcessAudioListeners

空间声像和衰减需要这一帧的听者姿态。Spark 在刷新提示之前，每拍解析一次：

```cpp
// src/spark/audio/SoundSubsystem.cpp
void ProcessSoundCues(GameWorld& world, IEngineContext& context) {
    ProcessAudioListeners(world);
    ProcessAmbientZones(world);
    SoundEngine* audio = context.TryGetSoundEngine();
    world.ForEachActiveGameObject([audio](GameObject* o) {
        SoundCueComponent* sc = o->GetComponent<SoundCueComponent>();
        if (sc != nullptr) {
            sc->FlushTo(audio);  // spatialBlend + distance → pan/volume
        }
    });
}
```

**顺序有影响：** 任何提示计算相对方向之前，听者姿态必须已经是当前帧的。

### 按优先级选 AudioListenerComponent

```cpp
// src/spark/audio/AudioSpatial.cpp
void ProcessAudioListeners(const GameWorld& world) noexcept {
    world.ForEachActiveGameObject([&](GameObject* o) {
        const AudioListenerComponent* listener = o->GetComponent<AudioListenerComponent>();
        if (listener == nullptr || !listener->IsEnabled()) return;
        if (!found || listener->GetPriority() > bestPriority) {
            gFrameListener.position = {worldM.m[12], worldM.m[13], worldM.m[14]};
            gFrameListener.right/up/forward from world matrix columns;
        }
    });
    // Fallback: main 3D camera pose when no explicit listener
}
```

把听者挂到飞行相机上。分屏可以在当前玩家相机上再挂一个优先级更高的听者。

### spatialBlend 混合二维和三维

`spatialBlend = 0` 是居中的单声道（界面拾取提示音）。`spatialBlend = 1` 是完整的世界衰减和立体声声像（火把循环）。这条路径里完全没有 Vulkan。

## 2. 核心概念

### 听者姿态的解析

空间音频需要一个**听者**：位置，以及一组正交基（右、上、前）。Spark **不**暴露 `SoundEngine::SetListener`。它的做法是：

1. `ProcessAudioListeners(world)` 扫描 `AudioListenerComponent`，优先级最高且已启用的听者胜出。
2. 把 `AudioListenerPose` 写进这一帧的存储。
3. 如果没有听者组件，就经 `TryResolveMainCamera` 退回到**主三维相机**的姿态。

这一步在 `ProcessSoundCues` **内部**、提示刷新**之前**运行。空间一次性音效看到的始终是当前听者。

### 距离衰减和立体声声像

`spatialBlend > 0` 时，`SoundMixer::AccumulateVoiceForFrame` 施加空间增益：

```text
falloff = 1 - clamp((dist - minDist) / (maxDist - minDist), 0, 1)
pan     = dot(delta, listener.right) / dist
spatialGain = falloff * spatialBlend + (1 - spatialBlend)
```

| spatialBlend | 表现 |
|--------------|----------|
| 0 | 居中单声道（界面提示音） |
| 1 | 完整声像加距离衰减 |
| 0.5 | 混合，常见于“大体还是二维”的游戏 |

### SoundCueComponent 的队列模式

组件**排队**请求；子系统每帧**刷新**一次：

```text
Gameplay: cue->Queue(clip, vol)  or  QueueAtWorld(...)
     ↓ (same frame, later in Update)
ProcessSoundCues → FlushTo(SoundEngine)
     ↓
SoundMixer::PlayOneShotSpatial
```

排队把“我想要一个声音”和“混音器已经就绪”拆开。一个实体上的多条提示追加进 `pending` 数组；播放之后刷新会清空它。

### ProcessSoundCues 的顺序

```text
ProcessAudioListeners(world)
ProcessAmbientZones(world)
ForEach SoundCueComponent → FlushTo(audio)
```

游戏通过 `IEngineContext` 在 `OnUpdate` 里调用。**不要**在 `OnRender` 里刷新。渲染不该带上音频副作用。

### 环境区域和听者优先级

`AmbientZoneComponent` 按听者离体积的远近缩放混音。听者优先级用来解决分屏的歧义：玩家 1 的相机挂 `AudioListenerComponent`，优先级 10；观察相机优先级 0。

单人的 ThreeDDemo 里，相机上的显式听者是可选的。没有组件时，相机回退会填上姿态。

### 二维和三维的空间制作

横版常常在 **XY** 玩法里用 `spatialBlend < 1`。三维演示用完整的 `QueueAtWorld`，世界位置来自 `TransformComponent`。声音引擎**不关心维度**，它只看见 `Vector3` 位置。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 落在哪里。

### AudioListenerComponent 加 ProcessAudioListeners

**概念：** 听者姿态的解析

**决策：** AudioListenerComponent 加 ProcessAudioListeners

**原因：** 编辑器和分屏原型里会有多台相机。用优先级，比把听者写死在主相机上更合适。

**在 Spark 中：** `src/spark/audio/AudioSpatial.cpp`。

### 组件上排队，子系统里 FlushTo

**概念：** SoundCueComponent 的队列模式

**决策：** 组件上排队，子系统里 FlushTo

**原因：** 玩法系统不该到处找 SoundEngine。它们改组件；只有一个子系统知道刷新顺序。

**在 Spark 中：** `include/spark/ecs/components/audio/SoundCueComponent.hpp`。

### SoundPlayRequest 上按请求设置的最小 / 最大距离

**概念：** 距离衰减和立体声声像

**决策：** SoundPlayRequest 上按请求设置的最小 / 最大距离

**原因：** 设计师可以调曲线，不必重编混音器。

**在 Spark 中：** `SoundCueComponent::QueueAtWorld` 的参数；混音器第 113–133 行。

### 先听者，后提示

**概念：** ProcessSoundCues 的顺序

**决策：** 先听者，后提示

**原因：** 空间计算需要当前姿态。顺序错了，听起来就像听者比相机晚一帧。

**在 Spark 中：** `src/spark/audio/SoundSubsystem.cpp`。

### SoundPlayRequest 上的 spatialBlend 字段

**概念：** 二维和三维的空间制作

**决策：** SoundPlayRequest 上的 spatialBlend 字段

**原因：** 一条代码路径同时服务横版界面提示和三维火把循环。

**在 Spark 中：** `SoundCueComponent.cpp` 里 FlushTo 按 spatialBlend 分支。

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Spark 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `src/spark/audio/AudioSpatial.cpp`
- `include/spark/ecs/components/audio/SoundCueComponent.hpp`
- `src/spark/audio/SoundSubsystem.cpp`
- `src/spark/audio/SoundMixer.cpp`

### 第 1 步 — 读听者解析

跟上组件优先级扫描和相机回退。

*ProcessAudioListeners：组件优先级加相机回退*

```cpp
// src/spark/audio/AudioSpatial.cpp (lines 37–79)
void ProcessAudioListeners(const GameWorld& world) noexcept {
    gFrameListener.valid = false;
    bool found = false;
    std::int32_t bestPriority = 0;
    world.ForEachActiveGameObject([&](GameObject* o) {
        const AudioListenerComponent* listener = o->GetComponent<AudioListenerComponent>();
        if (listener == nullptr || !listener->IsEnabled()) {
            return;
        }
        if (!found || listener->GetPriority() > bestPriority) {
            found = true;
            bestPriority = listener->GetPriority();
            const Matrix4& worldM = o->GetWorldMatrix();
            gFrameListener.position = {worldM.m[12], worldM.m[13], worldM.m[14]};
            gFrameListener.right = NormalizeOr({worldM.m[0], worldM.m[1], worldM.m[2]}, Vector3::UnitX);
            gFrameListener.up = NormalizeOr({worldM.m[4], worldM.m[5], worldM.m[6]}, Vector3::UnitY);
            gFrameListener.forward = NormalizeOr(
                    {-worldM.m[8], -worldM.m[9], -worldM.m[10]},
                    Vector3{0.0F, 0.0F, -1.0F});
            gFrameListener.valid = true;
        }
    });
    // Fallback: main 3D camera pose when no explicit listener is present.
}
```

### 第 2 步 — 挂上 AudioListenerComponent

```cpp
cameraGo->AddComponent<AudioListenerComponent>()->SetPriority(10);
```

### 第 3 步 — 看 SoundCueComponent 的刷新

*FlushTo：空间路径和单声道路径*

```cpp
// src/spark/ecs/components/audio/SoundCueComponent.cpp (lines 38–58)
void SoundCueComponent::FlushTo(SoundEngine* engine) noexcept {
    if (engine == nullptr || !engine->IsRunning()) {
        pending.Clear();
        return;
    }
    SoundMixer& mx = engine->GetMixer();
    for (std::size_t i = 0; i < pending.GetSize(); ++i) {
        const SoundPlayRequest& req = pending[i];
        if (req.spatialBlend > 1.0e-4F) {
            mx.PlayOneShotSpatial(req.clip, req.volume, req.worldPosition,
                    req.spatialBlend, req.minDistance, req.maxDistance);
        } else {
            mx.PlayOneShot(req.clip, req.volume);
        }
    }
    pending.Clear();
}
```

### 第 4 步 — 在 OnUpdate 里接上 ProcessSoundCues

*ProcessSoundCues：听者、环境、提示刷新*

```cpp
// src/spark/audio/SoundSubsystem.cpp (lines 13–28)
void ProcessSoundCues(GameWorld& world, IEngineContext& context) {
    ProcessAudioListeners(world);
    ProcessAmbientZones(world);
    SoundEngine* audio = context.TryGetSoundEngine();
    if (audio == nullptr || !audio->IsRunning()) {
        return;
    }
    world.ForEachActiveGameObject([audio](GameObject* o) {
        if (SoundCueComponent* sc = o->GetComponent<SoundCueComponent>()) {
            sc->FlushTo(audio);
        }
    });
}
```

### 第 5 步 — 放一个循环的火把提示

```cpp
cue->QueueAtWorld(torchLoop, 0.6f, transform.GetWorldPosition(), 1.0f, 1.0f, 24.0f);
```

走开之后，音量应在 maxDistance 处接近无声。

### 第 6 步 — 看空间混音的数学

*空间增益：衰减、声像、累加*

```cpp
// src/spark/audio/SoundMixer.cpp (lines 109–136)
    if (v.spatialBlend > 1.0e-4F) {
        const AudioListenerPose& listener = GetFrameAudioListenerPoseConst();
        if (listener.valid) {
            const Vector3 delta = v.worldPosition - listener.position;
            const float dist = std::sqrt(delta.LengthSquared());
            const float falloff = 1.0F - std::clamp(
                    (dist - v.minDistance) / (v.maxDistance - v.minDistance), 0.0F, 1.0F);
            const float pan = std::clamp(
                    Vector3::Dot(delta, listener.right) / std::max(dist, 1.0e-4F), -1.0F, 1.0F);
            // gainL/gainR from pan; multiply by spatialGain
        }
    }
```

### 第 7 步 — 一次性拾取提示

收集金币时（边沿触发）：`cue->Queue(pickupClip, 1.0f);`，spatialBlend 为 0。

### 第 8 步 — 审计头文件边界

```bash
rg 'vulkan.h' include/spark/audio include/spark/ecs/components/audio
```

预期是**零**处命中。

## 5. 和引擎其余部分的关系

没有 `AudioListenerComponent` 时，**第五部分**的相机解析给听者回退供数。**第十三部分**的编辑器可以在检查器里露出提示字段。第 4 章把 `spark_world_process_sound_cues` 暴露给 C#，原生顺序不变。

**第十四部分**的物理事件应在边沿上调用 `Queue`，不要从 `PhysicsWorld2D::Simulate` 内部调用。

## 6. 易错点与调试

- **跳过 ProcessAudioListeners** — 声像用的是过期或无效的姿态，声音会错误地居中。
- **每帧都 QueueAtWorld** — 会反复触发声部抢占；用循环片段，或者较长的一次性音效。
- **自定义相机的前向量是零** — NormalizeOr 回退能避免 NaN；把变换修好。
- **maxDistance 小于等于 minDistance** — 钳制在听感上没有定义；保持 max 大于 min。
- **听者更新之前就刷新提示** — 会比相机晚一帧；按子系统的顺序来。

## 7. 练习

1. 给火把提示做一张衰减表，每 1 米一步，附上 CSV。
2. 绕空间声源走一圈，录 10 秒回归用的 WAV。
3. 写明分屏桩代码里，听者优先级打平时怎么裁决。
4. 在同一实体上比较单声道 `Queue` 和空间 `QueueAtWorld`，描述声像差别。
5. 绕火把转圈时每秒记录一次 `(dist, falloff, pan)`，核对 maxDistance 的调节。

## 小结

空间音频每帧解析 AudioListenerPose，再把 SoundCueComponent 的队列刷新进 SoundMixer 的空间一次性音效。Spark 把听者组件、提示排队和 PCM 混音拆开。

---

下一章：[AI 转向](03-ai-steering-chi.md)。
