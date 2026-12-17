# 声音引擎

> **跟着做的里程碑：** 预先载入的脚步 WAV 在按键时播放，不卡帧；背景音乐在音效下面循环。

**本节你会学到：**

- 把 Spark 的 SoundEngine 和 VulkanRenderer 分开初始化。
- 在关卡加载时载入 SoundClip，播放一次性音效时不挡住 PresentFrame。
- 在 Engine.cpp 里跟上 Startup → PumpFrame → Shutdown。

## 1. 我们要解决的问题

第一到第十四部分搭好了 Vulkan 渲染器和模拟栈，但没有声音的游戏会显得坏掉。**音频**走的是操作系统驱动和 PCM 缓冲，不是命令缓冲。Spark 用 **SoundEngine** 把解码、混音和输出包起来，它是和 `IFramePresenter` 平行的门面。

你会接上主循环里已经熟悉的生命周期：挂上之后初始化，更新之后泵一帧，退出之前关闭。音频**不是**渲染遍。它既不读也不写 `SceneRenderParams`。

里程碑：关卡加载时预载脚步 WAV；按键播放一次性音效，背景音乐在下面循环，帧不卡。

## 1b. 概念深挖 — SoundEngine 的生命周期

### 和 IFramePresenter 平行的门面

音频是子系统门面。游戏跟 `SoundEngine` 说话，不直接碰平台驱动：

```cpp
// include/spark/audio/SoundEngine.hpp
class SoundEngine {
    [[nodiscard]] bool Startup();
    void Shutdown() noexcept;
    void PumpFrame(float deltaTimeSeconds) noexcept;
    [[nodiscard]] SoundMixer& GetMixer() noexcept;
    void SetBackgroundMusic(const SharedPtr<SoundClip>& clip, float volume = 0.32F, bool loop = true);
};
```

解码、声部池和 48 kHz 立体声混音都在内部完成。引擎每拍在模拟之后，`PumpFrame` 把排队的一次性音效排空。

### Engine.cpp 的调用顺序和渲染器对称

```text
OnAttach  → SoundEngine::Startup()
OnUpdate  → gameplay + physics (no audio yet)
          → ProcessSoundCues(world, context)  // flush SoundCueComponent queues
OnRender  → Vulkan submit
End frame → SoundEngine::PumpFrame(deltaTime)
OnDetach  → SoundEngine::Shutdown()
```

音频既不读也不写 `SceneRenderParams`。它跑在 PCM 缓冲上，不跑在命令缓冲上。

### 关卡加载时预载，播放时不卡

在 `Load()` 里把 WAV/OGG 载入 `SharedPtr<SoundClip>`，磁盘 IO 离开热路径。按键通过 `SoundCueComponent` 排一个一次性音效；背景音乐用 `SetBackgroundMusic` 在音效下面循环，不挡住 `PresentFrame`。

## 2. 核心概念

### SoundEngine 作为子系统门面

| 职责 | 所有者 | 碰 Vulkan 吗？ |
|----------------|-------|---------|
| 把 WAV/OGG/MP3 解码成 PCM | `TryLoadSoundClipFromFile` | 否 |
| 声部混音 | `SoundMixer` | 否 |
| 设备输出 | `ISoundOutput`（Win32 / Apple / Null） | 否 |
| 每帧泵送 | `SoundEngine::PumpFrame` | 否 |

引擎循环在 `OnAttach` 之后调用 `audio.Startup()`，在 `OnUpdate` 之后调用 `audio.PumpFrame(deltaTime)`，在 `OnDetach` 之后调用 `audio.Shutdown()`。这和 `IFramePresenter` 包住 GPU 工作、又不把句柄暴露给玩法是同一思路。

### 资源和声部

**SoundClip** 是不可变的已解码 PCM：按标记采样率交错存放的立体声 `float` 采样。加载贵，播放便宜。

**声部**是混音池里短暂的状态：读取光标、音量、可选的世界位置、循环标志。

```text
TryLoadSoundClipFromBundledAsset("assets/sfx/footstep.wav")
        → SharedPtr<SoundClip>  (asset, shared)
PlayOneShot(clip, 0.8f)       → borrows Voice slot until clip ends
```

Spark 在启动时预先留出 **48 个声部**。池满时，`PlayOneShot` 抢走最老的活动声部。丢掉一步脚步声，也好过永远没声音。

### PumpFrame 的时间模型

```text
OnUpdate(gameplay) → PumpFrame(dt) → OnRender → PresentFrame
```

`PumpFrame` 把帧间隔换成采样帧数（48 kHz 下钳在 1 到 4096），把暂存缓冲填零，调用 `mixer.MixAdd`，再 `output->SubmitInterleavedFloat`。不要在 Vulkan 录制或呈现里面调用 `PumpFrame`。

### 平台输出抽象

`CreatePlatformSoundOutput()` 返回 Win32、CoreAudio，或者一个桩。工厂返回空，或者 `Start(48000, 2)` 失败时，Spark 退回到 **NullSoundOutput**。无头 CI 和坏掉的驱动都能继续跑，演示里不必到处写 `#ifdef`。

### 背景音乐和一次性音效

| API | 声部 | 会被 PlayOneShot 挤掉吗？ |
|-----|-------|-------------------------|
| `SetBackgroundMusic(clip, vol, loop)` | 专用的 `music` 声部 | 否 |
| `PlayOneShot` / 空间变体 | 池里的声部 | 会（抢走最老的） |

Platformer2DDemo 载入循环的背景音乐，枪声用一次性音效。`ClearBackgroundMusic` 停掉铺底音乐，不动音效声部。

### 加载路径和打包资源

`TryLoadSoundClipFromBundledAsset` 先相对 `SPARK_ASSETS_DIR` 解析 `assets/...`，再试 `SPARK_BUILD_ASSETS_DIR`，和第十三部分的纹理、场景路径规则一致。在**关卡切换**时加载，不要等第一次按键。主线程上同步解码会让 `PresentFrame` 卡一下。

文件缺失时，优先用 `SoundClip::CreateToneBlip` 做界面反馈，不要直接崩溃。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 落在哪里。

### 引擎拥有 SoundEngine

**概念：** SoundEngine 作为子系统门面

**决策：** 引擎拥有 SoundEngine；玩法通过 IEngineContext::TryGetSoundEngine 使用

**原因：** 音频集中在 `Engine::Impl` 里，启动顺序才有保证：窗口已在，游戏已挂上，然后 `audio.Startup()`。

**在 Spark 中：** `src/Engine.cpp` 里的 `SoundEngine audio{}` 成员。

### CreatePlatformSoundOutput 加 NullSoundOutput 回退

**概念：** 平台输出抽象

**决策：** CreatePlatformSoundOutput 加 NullSoundOutput 回退

**原因：** 硬件初始化失败不能把引擎掐掉。学生会在各种环境里跑 Spark。

**在 Spark 中：** `src/spark/audio/SoundEngine.cpp` 第 43–52 行。

### SharedPtr<SoundClip> 加固定声部池

**概念：** 资源和声部

**决策：** SharedPtr<SoundClip> 加固定声部池

**原因：** 共享所有权让背景音乐和音效能引用同一次解码。池的上限把每次 PumpFrame 最坏的混音 CPU 框住。

**在 Spark 中：** `include/spark/audio/SoundMixer.hpp`。

### 跟引擎 deltaTime 绑定的拉取模型

**概念：** PumpFrame 的时间模型

**决策：** 跟引擎 deltaTime 绑定的拉取模型

**原因：** 音频和模拟锁在同一相位，又不必为 ECS 再开一条带互斥锁的线程。

**在 Spark 中：** SoundEngine.cpp 里的 `SoundEngine::PumpFrame`。

### TryLoadSoundClipFromBundledAsset

**概念：** 加载路径和打包资源

**决策：** TryLoadSoundClipFromBundledAsset

**原因：** 和 `assets/textures/...` 是同一套心智模型。相对路径在打包之后仍然成立。

**在 Spark 中：** `src/spark/audio/SoundFileLoader.cpp`。

### 专用音乐声部，不进抢占池

**概念：** 背景音乐和一次性音效

**决策：** 专用音乐声部放在抢占池外面

**原因：** 音效池满时，背景音乐不能被挤掉。

**在 Spark 中：** SoundEngine.cpp 里的 `SoundEngine::SetBackgroundMusic`。

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Spark 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `src/spark/audio/SoundEngine.cpp`
- `include/spark/audio/SoundEngine.hpp`
- `src/spark/audio/SoundFileLoader.cpp`
- `src/Engine.cpp`

### 第 1 步 — 读 SoundEngine::Startup 和回退

注意有**两层**回退：工厂返回空，然后是 `Start` 失败。

*启动：平台输出、空回退、配置混音器*

```cpp
// src/spark/audio/SoundEngine.cpp (lines 39–58)
bool SoundEngine::Startup() {
    if (running) {
        return true;
    }
    output = CreatePlatformSoundOutput();
    if (!output) {
        output.Reset(MakeUnique<NullSoundOutput>().Release());
    }
    if (!output->Start(kSampleRate, kChannels)) {
        output.Reset();
        output.Reset(MakeUnique<NullSoundOutput>().Release());
        if (!output->Start(kSampleRate, kChannels)) {
            return false;
        }
    }
    mixer.Configure(kSampleRate, 48);
    scratch.Clear();
    scratch.Reserve(8192);
    running = true;
    return true;
}
```

### 第 2 步 — 跟上引擎循环的接入

音频在 `OnUpdate` **之后**泵，玩法才能先把提示音排进队列。

*OnUpdate 之后 PumpFrame；OnDetach 之后 Shutdown*

```cpp
// src/Engine.cpp (lines 188–205)
            game->OnUpdate(timing, *engineContext);
            audio.PumpFrame(timing.deltaTimeSeconds);
            game->OnRender(renderFrame, *engineContext);
            renderer->PresentFrame();
        }
        game->OnDetach();
        audio.Shutdown();
```

### 第 3 步 — 看 PumpFrame 如何生成采样

dt → 帧数 → 暂存缓冲 → MixAdd → Submit。

*PumpFrame：dt 换成采样、混音、输出*

```cpp
// src/spark/audio/SoundEngine.cpp (lines 74–96)
void SoundEngine::PumpFrame(const float deltaTimeSeconds) noexcept {
    if (!running || !output) {
        return;
    }
    const float dt = deltaTimeSeconds > 0.0F ? deltaTimeSeconds : (1.0F / 60.0F);
    std::size_t frames = static_cast<std::size_t>(static_cast<double>(kSampleRate) * static_cast<double>(dt) + 0.5);
    if (frames < 1U) { frames = 1U; }
    if (frames > 4096U) { frames = 4096U; }
    scratch.Clear();
    for (std::size_t i = 0; i < frames * 2U; ++i) {
        scratch.PushBack(0.0F);
    }
    mixer.MixAdd(scratch.GetData(), frames);
    output->SubmitInterleavedFloat(scratch.GetData(), frames);
}
```

### 第 4 步 — 在关卡加载时载入 WAV

```cpp
SharedPtr<SoundClip> footstep = TryLoadSoundClipFromBundledAsset("assets/sfx/footstep.wav");
if (footstep && SoundEngine* audio = context.TryGetSoundEngine()) {
    audio->GetMixer().PlayOneShot(footstep, 0.85f);
}
```

`PlayOneShot` 要挂在按键边沿上，不要每帧都调。

### 第 5 步 — 接上循环的背景音乐

```cpp
if (SharedPtr<SoundClip> bgm = LoadPlatformerBgm()) {
    audio.SetBackgroundMusic(bgm, 0.32f, true);
}
```

### 第 6 步 — 看 SoundFileLoader 的分发

*按扩展名分发：wav、ogg、mp3*

```cpp
// src/spark/audio/SoundFileLoader.cpp (lines 105–123)
SharedPtr<SoundClip> TryLoadSoundClipFromFile(const char* utf8Path) {
    const char* ext = FileExtensionDot(utf8Path);
    if (ExtEqualsIgnoreCase(ext, ".wav") || ExtEqualsIgnoreCase(ext, ".wave")) {
        return TryLoadSoundClipFromWavFile(utf8Path);
    }
    if (ExtEqualsIgnoreCase(ext, ".ogg")) {
        return TryLoadSoundClipFromOggFile(utf8Path);
    }
    if (ExtEqualsIgnoreCase(ext, ".mp3")) {
        return TryLoadSoundClipFromMp3File(utf8Path);
    }
    return SharedPtr<SoundClip>();
}
```

### 第 7 步 — 加上调试用的主音量

在 `PlayOneShot` 的音量上放一个 ImGui 滑条，确认你打到的是 `GetMixer()`，不是 Vulkan。

### 第 8 步 — 里程碑：脚步声加背景音乐

按键播放预载的脚步声；连续 10 次一次性音效之下，背景音乐仍然循环，不被挤掉。

## 5. 和引擎其余部分的关系

第 2 章通过 `AudioListenerComponent` 和 `SoundCueComponent` 加上**空间声像**。**第十三部分**的编辑器可以把提示音挂到实体上。**第十四部分**的物理跑在音频提示刷新之前。脚步声在落地事件上触发，而且是模拟之后，不要写进碰撞求解器内部。

**第十六部分**的异步加载可以在工作线程上解码音效，主线程同时上传 GPU 资源。这和“解码离开热路径”是同一种直觉。

## 6. 易错点与调试

- **第一次 Play 才解码** — 会卡几毫秒；在 `Load()` 里预载，或者丢给异步工作线程。
- **每帧都 PlayOneShot** — 声部池会被抽干；要挂在输入边沿上。
- **把音频失败当成崩溃** — 先看 `IsRunning()`；NullSoundOutput 是合法状态。
- **OnUpdate 之前就 PumpFrame** — 这一帧排进队列的提示音会晚一帧才响。
- **片段采样率不对** — 加载时重采样，或者接受音高变化；混音器假定输出是 48 kHz。

## 7. 练习

1. 记录声部池占用：连续 10 次一次性音效之后，数活动声部。
2. 用 `SoundClip::CreateToneBlip(880, 0.08, 0.5)` 替换缺失的脚步 WAV。
3. 比较背景音乐开和关时的 PumpFrame 毫秒数，确认混音开销随活动声部增长。
4. 跟上 `Engine.cpp` 的关闭顺序，写明 `audio.Shutdown` 相对窗口销毁发生在什么时候。
5. 列出三条理由：音频启动失败时，NullSoundOutput 比中止引擎启动更合适。

## 小结

SoundEngine 拥有混音器和平台输出，经 SoundFileLoader 解码片段，并在 Update 之后每帧泵出交错立体声。硬件初始化失败时，Spark 退回到 NullSoundOutput。

---

下一章：[空间音频](02-spatial-audio-chi.md)。
