# 什么是实时渲染引擎？

> **同步动手里程碑：** 你能讲清 Spark 的三层数据流，并找到主循环、呈现器接口和快照拷贝——这是第 I 部分每一步动手实现时用的心智地图。

**你将学会：**

- 在脑子里把模拟、场景描述和 GPU 呈现分开。
- 说明为什么 Vulkan 这类现代 API 要把资源生命周期摊开来。
- 顺着 Spark 的每帧路径，从 `OnUpdate` 追到 `PresentFrame`。

## 1. 我们要解决的问题

这一章先在 **Spark** 里定位自己。它是全书对照着做、对着 diff 的参考迷你引擎。打开 Spark 仓库，跑 `./cmake-build-debug/SparkDemo`，阅读时把 `src/Engine.cpp` 放在眼前。

你要的是每秒 60 帧以上的屏幕像素。一套**实时渲染引擎**反复做三件事：

1. **模拟**世界——移动、动画、玩法规则。
2. **描述**下一张画面里该出现什么——网格、光源、相机。
3. **执行** GPU 工作，把这份描述变成像素并呈现出来。

如果把 (2) 和 (3) 揉在一起——比如在玩法代码里直接调 `vkCmdDraw`——你会被平台细节淹没。Spark 在中间插入一份**渲染快照**（`SceneRenderParams`），`VulkanRenderer` 消费它时不必知道游戏规则。第 I 部分搭的是第 (3) 步的基础设施；第 II 部分再把快照接到绘制调用上。

### 用一句话概括渲染循环

每个实时游戏都在无限重复：

```text
simulate world → describe what to draw → GPU draws it → show on screen → repeat
```

如果图形编程对你完全是新的，先记住这四个动词。这本书后面的内容，都是在展开其中某一个：

| 动词 | 本书中的部分 | Spark 里的例子 |
|------|-------------------|---------------|
| 模拟 | V、XIV、XV | `OnUpdate`、物理、输入 |
| 描述 | VI–VII、XIII | `SceneSubmit`、组件 |
| 绘制 | I–III、IV、IX–XI | `VulkanRenderer`、着色器 |
| 显示 | I、X | 交换链、色调映射、呈现 |

Vulkan 完全活在**绘制**里。C++ 玩法活在**模拟**和**描述**里。把它们分开，是你要做的最重要的架构决定。

## 1b. 概念深挖 —— 游戏与 GPU 之间的快照契约

### 为什么普通结构体胜过指向活场景的指针

第 1 章的四个动词，在 Spark 里收成三层代码：玩法改 ECS 状态，`SceneSubmit` 把状态压平进 `SceneRenderParams`，`VulkanRenderer` 在录制命令时消费这份快照。渲染器不会去遍历 `GameObject` 列表，因为 GPU 时间线比 CPU 滞后一帧或更多——如果后端握着指向游戏拥有的 vector 的指针，在 `vkQueueSubmit` 期间发生扩容，就是一次释放后使用。

所以 Spark 每帧把参数**拷贝**一份进 `pendingScene`。GPU 还在执行第 *N* 帧时，CPU 可能已经在另一个逻辑槽里写第 *N+1* 帧（第 10 章会加上按飞行帧分槽的缓冲）。快照是即将录制的那次提交的**不可变契约**：绘制项、光源、清屏颜色和纹理层索引，都在 `SetSceneRenderParams` 那一刻冻住。

呈现器接口让游戏头文件里不出现 Vulkan 类型。`IEngineContext::SetSceneRenderParams` 转给 `IFramePresenter::SetSceneRenderParams`；示例在 `OnRender` 里调这个门面，从不在 `OnUpdate` 里调。这个顺序保证：描述步骤开始之前，模拟已经结束。

### 数据在 Spark 里怎样流过一帧

```text
OnUpdate (ECS)          OnRender / SceneSubmit           DrawFrame (Vulkan)
     │                         │                                │
     │  mutate transforms      │  FillStandardLitSceneFromWorld │
     │  run physics            │  → SceneRenderParams           │
     │                         │  → SetSceneRenderParams        │
     │                         │         │                      │
     │                         │         ▼                      │
     │                         │    pendingScene (copy) ───────►│ RecordSceneCommandBuffer
     │                         │                                │ vkQueueSubmit → Present
```

| 阶段 | Spark 中的主人 | 含 Vulkan 头文件？ |
|-------|-------------|-----------------|
| 模拟 | `IGame::OnUpdate`、ECS | 否 |
| 描述 | `SceneSubmit`、`OnRender` | 否 |
| 执行 | `VulkanRenderer::DrawFrame` | 是 |

### 前端提交 —— 先组参数，再往前送

示例在 CPU 侧组好快照，再经引擎门面推进去；它们从不直接碰 `VulkanRenderer`：

```cpp
// src/spark/scene/submit/SceneSubmit.cpp (lines 617–632)
    SceneRenderParams params{};
    FillStandardLitSceneFromWorld(world,
            context,
            viewProjection,
            cameraPositionWorld,
            lightDirectionWorld,
            lightColor,
            lightIntensity,
            ambientColor,
            enableParticles,
            particleCameraRight,
            particleCameraUp,
            sceneTimeSeconds,
            params,
            spriteSortMode);
    context.SetSceneRenderParams(params);
```

### 门面转发，不暴露后端

```cpp
// src/spark/engine/EngineContext.cpp (lines 41–43)
void EngineContext::SetSceneRenderParams(const SceneRenderParams& params) {
    presenter.SetSceneRenderParams(params);
}
```

### 后端拷贝，并解析光照

渲染器保存自己的一份拷贝，合并纹理层，并预先解析光照，这样录制通道读到的是稳定数据：

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 579–590)
void VulkanRenderer::SetSceneRenderParams(const SceneRenderParams& params) {
    if (!SceneHasCustomMeshDraws(params)) {
        customMeshPool.ClearKnownMeshes();
    }
    mergedSceneTextures = params.sceneTextures;
    mergedSceneHdrTextures = params.sceneHdrTextures;
    pendingScene = params;
    pendingScene.sceneTextures = mergedSceneTextures;
    pendingScene.sceneHdrTextures = mergedSceneHdrTextures;
    SceneSubmitDetail::ResolveIblEnvironmentLayer(pendingScene);
    sceneParamsValid = true;
    resolvedLighting = SceneLightingResolver::Resolve(pendingScene);
}
```

第 I 部分的每一章，都是在为这张图的右侧搭基础设施；第 II 部分再把真正的绘制调用接到 `pendingScene` 上。

## 2. 核心概念

### 帧预算和 16 毫秒这堵墙

60 FPS 时，每一帧的墙钟时间只有 **16.7 ms**。CPU 和 GPU 都在抢这份预算：

| 阶段 | 典型的 CPU/GPU 占比 | Spark 里的触点 |
|-------|----------------------|------------------|
| 输入 + 玩法 | CPU 的 25–40% | `Engine::Run` → `game->OnUpdate` |
| 场景构建 | CPU 的 5–15% | `SceneSubmit` → `SceneRenderParams` |
| GPU 渲染 | GPU 的 45–60% | `VulkanRenderer::DrawFrame` |
| 呈现 / 合成器 | < 5% | `vkQueuePresentKHR` |

能持续稳住的帧率，公式是：

```text
T_frame = T_sim + T_snapshot + T_record + T_gpu + T_present ≤ 16.7 ms
```

如果 `T_sim + T_snapshot` 变大，要么降画质，要么错过垂直同步。从第一天就两边一起分析——一个号称 GPU 受限的游戏，仍然可能因为 CPU 没能及时提交工作而掉帧。

### 三层架构

专业引擎把职责拆成三层，数据**只朝一个方向流**：

```text
┌─────────────┐    SceneRenderParams     ┌──────────────────┐
│  Game / ECS │ ───────────────────────► │  VulkanRenderer  │
│  (simulate) │   plain C++ structs only │  (record + GPU)  │
└─────────────┘                          └──────────────────┘
       ▲                                           │
       │ input                                     ▼
  GlfwInput                                  swapchain pixels
```

第 1 层从不包含 `<vulkan/vulkan.h>`。第 3 层从不查询实体组件。快照就是**契约**——对 GPU 正在读的那个帧槽来说，它是不可变的。

### 前向渲染预览

本书做的是**前向**渲染器：每次绘制都在片元着色器里当场算光照。**延迟**渲染器先把材质属性写进 G-buffer 纹理，再在第二趟里打光——动态光源上百时更合适，但起步更难。

| 做法 | 绘制代价 | 光照代价 | 起步难度 |
|----------|-----------|------------|---------------------|
| 前向（Spark 默认） | 有分簇时为 O(物体 × 光源) | 同一趟里按片元计算 | 低 |
| 延迟 | 写 G-buffer 为 O(物体) | O(光源 × 像素) | 高 |

Spark 用**分簇前向**（第 IV 部分）来扩展点光源和聚光灯，而不做完整的 G-buffer。在后面部分谈到开放世界规模之前，你还不需要延迟渲染。

### 显式 API，驱动不再替你猜

Vulkan 把一台**状态机**摊开来，由你显式驱动：

| 对象 | 你来创建 | 驱动做的事 |
|--------|-----------|-------------|
| `VkInstance` | 应用元数据 + 扩展 | 层分发 |
| `VkDevice` | 队列 + 特性 | 调度 |
| `VkSwapchainKHR` | 给显示器的图像环 | 交给合成器 |
| 命令缓冲 | 录好的绘制命令 | 在 GPU 上执行 |

OpenGL 把同步藏起来；Vulkan 把它摆到明面上。好处是：性能可预期、命令可以多线程录制，以及验证层能在开发期抓住生命周期错误。

### 第 I 部分路线图

第 I 部分结束于**帧同步**——你能在每一帧用正确的栅栏和信号量清屏交换链。第 II 部分把 `SceneRenderParams` 接到 `vkCmdDrawIndexed`。对照这张表：

| 第 I 部分章节 | Spark 里程碑 |
|----------------|-----------------|
| 5 窗口 | GLFW surface 就绪 |
| 6 实例 | 验证已开启 |
| 7 设备 | 队列 + 交换链扩展 |
| 8 交换链 | 图像视图已创建 |
| 9 DeviceContext | 集中掌管 GPU |
| 10 帧同步 | 获取 / 提交 / 呈现 |

**同步动手：** 每章之后都跑一次 SparkDemo，确认上一个里程碑仍然正常，再加入下一个 Vulkan 对象。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 在哪里落实。

### 游戏代码从不包含 Vulkan 头文件

**对应概念：** 三层架构

**决策：** 游戏代码从不包含 Vulkan 头文件

**原因：** 玩法头文件必须能在没有 GPU、只做模拟单元测试的团队里编译。游戏代码里出现 Vulkan 类型，会在链接期绑死；资源一旦需要渲染常量，还会引出循环依赖。

**在 Spark 里：** `include/spark/engine/IEngineContext.hpp` —— `SetSceneRenderParams` 转给 `IFramePresenter`，门面里没有任何 Vulkan 类型。

### 快照每帧拷贝一次，而不是持有引用

**对应概念：** 单向数据流

**决策：** 快照每帧拷贝一次，而不是持有引用

**原因：** 如果渲染器握着指向游戏拥有的 vector 的指针，GPU 执行期间发生扩容就会释放后使用。把 `SceneRenderParams` 拷进 `VulkanRenderer::pendingScene`，两边的生命周期就隔开了。

**在 Spark 里：** `src/spark/render/core/VulkanRenderer.cpp` —— `SetSceneRenderParams` 执行 `pendingScene = params`。

### 引擎负责构造渲染器，游戏负责模拟

**对应概念：** 显式 API

**决策：** 引擎负责构造渲染器，游戏负责模拟

**原因：** 构造顺序有讲究：窗口先于 surface，设备先于交换链。把 `VulkanRenderer` 的构造集中在 `Engine::Impl` 里，才能保证初始化顺序合法。

**在 Spark 里：** `src/Engine.cpp` —— `Impl` 先构造 `Window`，再构造 `VulkanRenderer(window)`，然后是 `EngineContext`。

### 更新和渲染是两次分开的虚函数调用

**对应概念：** 帧预算

**决策：** 更新和渲染是两次分开的虚函数调用

**原因：** 把 `OnUpdate`（模拟）和 `OnRender`（构建快照）分开，才能各自计量，也保证采样输入发生在模拟之前。

**在 Spark 里：** `src/Engine.cpp` —— 循环里依次调用 `OnUpdate`、`OnRender`、`PresentFrame`。

### 呈现是循环里唯一的 GPU 入口

**对应概念：** IFramePresenter 抽象

**决策：** 呈现是循环里唯一的 GPU 入口

**原因：** 游戏不该直接调 `DrawFrame`。`PresentFrame()` 才是稳定契约；获取、提交、呈现的内部细节留在 `VulkanRenderer` 里。

**在 Spark 里：** `include/spark/engine/IFramePresenter.hpp` —— `PresentFrame()` 是虚函数；`src/spark/render/core/VulkanRenderer.cpp` 通过 `DrawFrame()` 实现它。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Spark 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `src/Engine.cpp`
- `include/spark/engine/IEngineContext.hpp`
- `include/spark/engine/IFramePresenter.hpp`
- `include/spark/engine/SceneRenderParams.hpp`
- `include/spark/render/core/VulkanRenderer.hpp`
- `src/spark/render/core/VulkanRenderer.cpp`

### 第 1 步 —— 找到 Spark 的主循环

每套引擎的骨架都一样。在 Spark 里，`Engine::Run` 拥有这个 while 循环。跟着看：打开 `src/Engine.cpp`，找到 poll → update → render → present 这一串。
*Spark 的每帧循环——你的迷你引擎会照这个形状来。*

```cpp
// src/Engine.cpp (lines 132–200)
        while (!window.ShouldClose()) {
            window.PollEvents();
            input->BeginFrame();

            if (input->IsKeyPressedThisFrame(GLFW_KEY_F12)) {
                char shotPath[512]{};
                const auto now = std::chrono::system_clock::now();
                const std::time_t nowSec = std::chrono::system_clock::to_time_t(now);
                std::tm localTm{};
#if defined(_WIN32)
                localtime_s(&localTm, &nowSec);
#else
                localtime_r(&nowSec, &localTm);
#endif
                std::snprintf(
                        shotPath,
                        sizeof(shotPath),
                        "%s/screenshots/spark_%04d%02d%02d_%02d%02d%02d.png",
                        SPARK_BUILD_ASSETS_DIR,
                        localTm.tm_year + 1900,
                        localTm.tm_mon + 1,
                        localTm.tm_mday,
                        localTm.tm_hour,
                        localTm.tm_min,
                        localTm.tm_sec);
                engineContext->GetFramePresenter().RequestScreenshotSave(shotPath);
            }

            if (input->IsKeyPressedThisFrame(GLFW_KEY_F3) || input->IsKeyPressedThisFrame(GLFW_KEY_F4)) {
                ToggleDemoFpsOverlayVisible();
            }

            if (input->IsKeyPressedThisFrame(GLFW_KEY_F9)) {
                IFramePresenter& presenter = engineContext->GetFramePresenter();
                if (presenter.IsVideoRecording()) {
                    StopVideoRecording(presenter, audio);
                } else {
                    const VideoRecordingSettings settings =
                            RecordingSettingsFromRunOptions(runOptions, BuildTimestampedRecordingPath());
                    (void)StartVideoRecording(presenter, audio, settings);
                }
            }

            if (autoRecordPending) {
                const VideoRecordingSettings settings =
                        RecordingSettingsFromRunOptions(runOptions, runOptions.autoRecordPath);
                if (StartVideoRecording(engineContext->GetFramePresenter(), audio, settings)) {
                    autoRecordPending = false;
                }
            }

            const auto now = Clock::now();
            const float deltaSeconds = std::chrono::duration<float>(now - previous).count();
            previous = now;
            totalSeconds += deltaSeconds;

            const FrameTiming timing{deltaSeconds, totalSeconds, frameIndex};

            game->OnUpdate(timing, *engineContext);
            audio.PumpFrame(timing.deltaTimeSeconds);

            Ui::UiSystem::Get().OnEnginePreRender(window, *input, timing.deltaTimeSeconds);

            game->OnRender(renderFrame, *engineContext);

            Ui::UiSystem::Get().OnEnginePostRender();

            renderer->PresentFrame();
            ++frameIndex;
```

### 第 2 步 —— 认出帧呈现器接口

读 Vulkan 细节之前，先弄清循环对 GPU 后端期望什么。`IFramePresenter` 故意做得很小——呈现、尺寸变化通知、可选的场景参数。
*你的渲染器要实现的呈现器契约。*

```cpp
// include/spark/engine/IFramePresenter.hpp (lines 13–36)
class IFramePresenter {
public:
    virtual ~IFramePresenter() = default;

    /** Submits the current frame to the display (e.g. Vulkan present). */
    virtual void PresentFrame() = 0;

    /** Called when the window framebuffer size changes. */
    virtual void NotifySwapchainResize() = 0;

    /**
     * Pixel size of the drawable actually rendered (e.g. swapchain). When true, matches UI projection / hit tests.
     * Default: unknown — use Window / GLFW framebuffer size instead.
     */
    [[nodiscard]] virtual bool TryGetDrawableSize(int& outWidth, int& outHeight) const {
        (void)outWidth;
        (void)outHeight;
        return false;
    }

    /** Optional: Vulkan backend uses this for lit meshes; default is no-op. */
    virtual void SetSceneRenderParams(const SceneRenderParams& params) {
        (void)params;
    }
```

### 第 3 步 —— 追踪场景参数如何进入渲染器

游戏从不直接调 Vulkan。它们填好 `SceneRenderParams`，经 `IEngineContext` 传进去。这就是你一直到第 VIII 部分都会扩展的快照模式。
*引擎门面——注意这里一个 Vulkan 头文件都没有。*

```cpp
// include/spark/engine/IEngineContext.hpp (lines 17–35)
class IEngineContext {
public:
    virtual ~IEngineContext() = default;

    [[nodiscard]] virtual Window& GetWindow() = 0;
    [[nodiscard]] virtual IFramePresenter& GetFramePresenter() = 0;
    [[nodiscard]] virtual IInput& GetInput() = 0;

    /** Drawable pixel size for rendering and UI (swapchain when available, else window framebuffer). */
    virtual void GetFramebufferSize(int& outWidth, int& outHeight) const = 0;

    /** Forwards to the frame presenter (Vulkan, etc.); no need to include IFramePresenter. */
    virtual void SetSceneRenderParams(const SceneRenderParams& params) = 0;

    /** Read-modify-write last scene params (Vulkan presenter). */
    [[nodiscard]] virtual bool TryGetMutableSceneRenderParams(SceneRenderParams*& outParams) noexcept {
        (void)outParams;
        return false;
    }
```

### 第 4 步 —— 看渲染器怎样保存快照

`VulkanRenderer::SetSceneRenderParams` 把参数拷进 `pendingScene`。GPU 还在读第 *N* 帧时，CPU 可以往另一个槽写第 *N+1* 帧——但不能改那份仍在飞行中的拷贝。
*快照拷贝——每个帧槽的不可变性从这里开始。*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 521–525)
void VulkanRenderer::SetSceneRenderParams(const SceneRenderParams& params) {
    pendingScene = params;
    sceneParamsValid = true;
    resolvedLighting = SceneLightingResolver::Resolve(pendingScene);
}
```

### 第 5 步 —— 把所有权映射到 Spark 的类

画出这张表，并为每一行标上 Spark 里的主人：

| 对象 | Spark 中的主人 | 生命周期 |
|--------|---------------|----------|
| 窗口 / surface | `Window` + `VulkanDeviceContext` | 整个应用 |
| `VkDevice` | `VulkanDeviceContext` | 整个应用 |
| 交换链图像 | `VulkanPresentationSwapchain` | 直到尺寸变化 |
| 命令缓冲 | `VulkanRenderer::commandBuffers` | 每张交换链图像一份 |
| 每帧同步 | `VulkanFrameSync` | 2 帧的环 |

第 I 部分里你创建的每一个 Vulkan 对象，都必须能放进其中一行。

### 第 6 步 —— 规划你在第 I 部分的里程碑

**你在这一部分的里程碑：** 用能工作的同步，每一帧清屏交换链。

**第 II 部分的里程碑：** 经渲染通道和管线画出一个彩色三角形。

现在就跑 SparkDemo——哪怕你还没看懂每一行，你也有了一个目标终态。一章一章把自己的工作和 Spark 对一遍。

## 5. 它和引擎其余部分如何衔接

第 **II** 部分会在渲染通道里实现真正的 `vkCmdDrawIndexed`。第 **III** 部分编写载入 `VulkanScenePipeline` 的着色器。第 **IV** 部分给 `SceneDrawItem` 加上纹理层和光源。第 **V** 部分用相机组件填 `viewProjection`。

记住这支箭头：

```text
[OnUpdate] → [OnRender / SceneSubmit] → SceneRenderParams → [DrawFrame] → [Present]
```

第 I 部分搭建的是参数箭头右侧的一切；第 II 部分把左侧接上。

## 6. 易错点与调试

- **在 `OnUpdate()` 里调 Vulkan** —— 把模拟绑到 GPU 时间线上；验证错误会变成玩法 bug。
- **不设栅栏就复用同一块 uniform 缓冲** —— 变换会闪或撕裂；Spark 在 `VulkanSceneDescriptors` 里按飞行帧分缓冲。
- **把 16 ms 当成只有 GPU 的预算** —— 500 个实体的 `SceneSubmit` 可以在 GPU 开工之前就把预算吃光。
- **跳过快照结构体** —— 把 `Scene*` 传给渲染器，一周之内就会出现循环包含。
- **逐文件照抄 Spark** —— 学的是*模式*；你的引擎可以按不同方式拆类。

## 7. 练习

1. 跑 SparkDemo 并按 F3 —— 找到 FPS 叠加层写进 `SceneRenderParams` 的位置。
2. 为 SparkDemo 的 ThreeDDemo 模式画三层图。标出 ECS、提交和 Vulkan。
3. 60 FPS、200 条 `SceneDrawItem` 时，每秒要录多少次绘制？

## 小结

渲染引擎做模拟、做描述、在 GPU 上执行，然后呈现。Spark 的 `SceneRenderParams` 加上 `IFramePresenter`，让这份描述保持干净，Vulkan 则留在呈现器接口后面。

---

下一章：[引擎架构一览](02-engine-architecture-chi.md)。
