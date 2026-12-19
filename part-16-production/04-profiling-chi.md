# 性能分析

> **跟着做的里程碑：** ImGui 叠层显示帧率和各段耗时；RenderDoc 按调试标签把遍分组。

**Afire API 说明：** 给场景收集计时时，包住 **`world.Rendering().SubmitLit`** 或 **`FillLit`**。不要只包旧符号 **`FillStandardLitSceneFromWorld`**，它反正会转到 **`LitSceneSubmitter`**。

**本节你会学到：**

- 用带范围的计时器给提交和录制周围的 CPU 子系统打点。
- 用调试工具标签把 GPU 遍分组，方便 RenderDoc 查看。
- 做 ImGui 叠层，并保存回归用的 JSON 基线。

## 1. 我们要解决的问题

不测量就优化，只是口口相传。**性能分析**把 CPU 时间（物理、SceneSubmit、命令录制）和 GPU 时间（阴影、场景、SSAO、色调映射）拆开，你才修得到真正的瓶颈。

Afire 把 `FrameTiming` 传到各处，并在演示里接了 ImGui 叠层。你会按第九到第十部分的帧图加上标签和计时器，然后在改渲染器之前把基线存下来。

里程碑：F3 叠层显示帧率；一次 RenderDoc 抓帧的遍标签和第十部分的帧图对得上。

## 1b. 概念深挖 — FrameTiming 打点

### FrameTiming 跟着每一次子系统节拍走

```cpp
// include/afire/engine/FrameTiming.hpp
struct FrameTiming {
    float deltaTimeSeconds = 0.0F;
    float totalTimeSeconds = 0.0F;
    std::uint64_t frameIndex = 0;
};
```

引擎每帧只算一次计时。`OnUpdate`、物理、编辑器面板和演示拿到的是同一份结构。带范围的计时器和帧率叠层才有一致的分母。

### DemoFoundation 的帧率叠层模式

Afire 演示用 F3 切换 ImGui 帧率叠层（`ToggleDemoFpsOverlayVisible`）。用带范围的计时器包住贵的段落，再记到叠层上：

```text
Frame N:
  physics.Simulate2D     0.4 ms
  FillSceneFromWorld     1.2 ms
  VulkanRenderer::DrawFrame  8.1 ms
```

改渲染器之前先存 JSON 基线。第九部分改完之后，比的是阴影遍的毫秒数，不是手感。

### RenderDoc 的遍分组

命令缓冲区域的名字要和第十部分的帧图一致：阴影 → 不透明 → 粒子 → SSAO → 色调映射 → 界面。没有标签时，GPU 抓帧只是一堆匿名的 `vkCmdDrawIndexed`；有了标签，管线一改你就能看出哪一遍退步了。

CPU 计时告诉你**去哪看**；GPU 抓帧告诉你渲染器**里面改什么**。

## 2. 核心概念

### 先测量，再优化

猜瓶颈会浪费几周。把一帧的成本拆开：

```text
T_frame ≈ T_physics + T_submit + T_record + T_gpu + T_present
```

先优化**最大**的那一项。CPU 提交占主导时关掉 SSAO；GPU 场景遍占主导时降低阴影分辨率。Afire 把物理（第十四部分）、`FillSceneFromWorld`、`RecordSceneCommandBuffer` 和 GPU 遍分开。

### FrameTiming 是共用的时钟

```cpp
struct FrameTiming {
    float deltaTimeSeconds = 0.0F;
    float totalTimeSeconds = 0.0F;
    std::uint64_t frameIndex = 0;
};
```

`Engine.cpp` 每一拍构造 `FrameTiming`，传给 `OnUpdate`、音频 `PumpFrame` 和界面。模拟和打点共用一个时钟源。

### CPU 范围计时器

用带范围的计时器包住子系统，写入一帧的统计结构：

```cpp
struct FrameStats {
    float simulate2DMs, submitMs, recordMs;
};
```

每 60 帧记一次滚动平均，减少刷屏。范围的名字要和收集函数名一致，火焰图才能对上代码。

### GPU 时间戳查询

在命令缓冲的遍边界插入 `VkQueryPool` 的 `VK_QUERY_TYPE_TIMESTAMP`。用 `vkGetPhysicalDeviceProperties` 的时间戳周期把刻度差换成毫秒。

**延迟：** 结果要等栅栏之后**晚一帧**才能读。叠层上要把这一点标出来。用 cvar `enableGpuTiming` 做门控，发行版的查询开销为零。

### 调试工具标签

`VK_EXT_debug_utils` 的 `vkCmdBeginDebugLabelEXT` 在 RenderDoc 抓帧树里把命令分组。标签名和书里的遍名一致：Shadow、HDR Scene、SSAO、Tonemap、UI。

插在每个 `Record*Pass` 函数的开头。扩展不存在时就是空操作。

### ImGui 统计叠层

`Engine.cpp` 用 F3 / F4 切换演示帧率叠层。再扩上 CPU 分段、绘制数量和粒子总数。开发工具编译掉之后，发行成本为零。

### CPU 受限还是 GPU 受限的决策树

```text
if (submitMs + recordMs > 12 ms && gpuMs < 8 ms) → CPU bound (cull/submit)
else if (gpuSceneMs > 15 ms) → GPU scene (shadows, draws)
else if (gpuPostMs > 5 ms) → post stack
else → present or driver overhead
```

### 回归基线

按每个演示的相机姿态存一份 JSON 快照：

```json
{
  "demo": "TimeOfDay",
  "demoIndex": 17,
  "resolution": "1920x1080",
  "quality": "High",
  "cpu_ms": {"submit": 0.82, "record": 1.14},
  "gpu_ms": {"shadow": 2.1, "scene": 4.8, "post": 1.6, "total": 9.2},
  "counts": {"visibleDraws": 142}
}
```

渲染器重构之后拿来比。功能没变却退步 20%，说明不小心插了同步，或者描述符在抖动。每份基线都要带上 `quality` 和 `resolution`。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### FrameTiming 传给所有子系统

**概念：** 先测量，再优化

**决策：** 引擎循环只出一份计时结构。

**原因：** 模拟、音频和性能分析的 dt 一致，没有第二套时钟。

**在 Afire 中：** `include/afire/engine/FrameTiming.hpp` 和 `Engine.cpp` 第 188 行。

### ScopedTimer 写入统计字段

**概念：** CPU 范围计时器

**决策：** RAII 范围计时器写入 `FrameStats`。

**原因：** 开销低，鼓励大面积打点，又不必堆一堆宏。

**在 Afire 中：** 加到你分支里游戏的 `Update` 和 `VulkanRenderer` 的录制路径上。

### 渲染器可选的查询池

**概念：** GPU 时间戳查询

**决策：** 发行构建里默认关闭。

**原因：** 移动 TBDR 驱动对时间戳的支持不一；发行版的查询成本应为零。

**在 Afire 中：** 把 `Record*Pass` 的时间戳写入挡在开发工具后面。

### 标签等于遍的名字

**概念：** 调试工具标签

**决策：** RenderDoc 树和第九到第十部分的帧图名字一致。

**原因：** 学生调试更快，遍的边界看得见，不用猜。

**在 Afire 中：** 插在 `VulkanRenderer` 的 `Record*` 函数里。

### 每个演示里程碑一份 JSON

**概念：** 回归基线

**决策：** 基线 JSON 标上 git 提交。

**原因：** 可选的 CI 步骤。参考机上 GPU 退步超过 15% 就让构建失败。

**在 Afire 中：** 时间演示的默认相机。

### Engine 里的 F3 叠层开关

**概念：** ImGui 统计叠层

**决策：** 热键切换叠层，不必重编。

**原因：** 演示保持可测量；发行版把这条代码路径整个剥掉。

**在 Afire 中：** `Engine.cpp` 第 160–162 行。

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Afire 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/engine/FrameTiming.hpp`
- `src/Engine.cpp`
- `src/afire/render/core/VulkanRenderer.cpp`

### 第 1 步 — 读 FrameTiming 结构

今天它还很小。在你的分支里用一份统计侧车把它扩出去。

*传给子系统的每帧计时*

```cpp
// include/afire/engine/FrameTiming.hpp (lines 7–11)
struct FrameTiming {
    float deltaTimeSeconds = 0.0F;
    float totalTimeSeconds = 0.0F;
    std::uint64_t frameIndex = 0;
};
```

### 第 2 步 — 跟上引擎循环里计时的构造

*每一拍构造 FrameTiming*

```cpp
// src/Engine.cpp (lines 183–191)
            const auto now = Clock::now();
            const float deltaSeconds = std::chrono::duration<float>(now - previous).count();
            previous = now;
            totalSeconds += deltaSeconds;

            const FrameTiming timing{deltaSeconds, totalSeconds, frameIndex};

            game->OnUpdate(timing, *engineContext);
            audio.PumpFrame(timing.deltaTimeSeconds);
```

### 第 3 步 — 给 SceneSubmit 加上 ScopedTimer

```cpp
ScopedTimer t(&frameStats.submitMs);
world.Rendering().SubmitLit(context, viewProj, cameraPos, opts);
// Or wrap LitSceneSubmitter::Fill via legacy FillStandardLitSceneFromWorld(...)
```

TerrainDemo 期间每秒记录耗时最高的 3 段。

### 第 4 步 — 插入调试标签

把阴影和色调映射的录制包起来：

```cpp
VkDebugUtilsLabelEXT label{VK_STRUCTURE_TYPE_DEBUG_UTILS_LABEL_EXT};
label.pLabelName = "HDR Scene";
vkCmdBeginDebugLabelEXT(cmd, &label);
// ... passes ...
vkCmdEndDebugLabelEXT(cmd);
```

### 第 5 步 — 接上 F3 叠层开关

Afire 已经会切换演示帧率叠层：

```cpp
// src/Engine.cpp (lines 160–162)
            if (input->IsKeyPressedThisFrame(GLFW_KEY_F3) || input->IsKeyPressedThisFrame(GLFW_KEY_F4)) {
                ToggleDemoFpsOverlayVisible();
            }
```

再在叠层上加上 `submitMs`、`recordMs` 和可见绘制数量。

### 第 6 步 — 打开时间戳查询（可选）

创建查询池，大小为 `2 * numPasses * framesInFlight`。在遍的开始和结束写入；等栅栏完成后，读**上一**帧的结果。

### 第 7 步 — 在 RenderDoc 里抓一帧带标签的画面

跑时间演示，抓一帧。展开调试标签树，确认遍的顺序和第十部分的图一致。要有代表性的 GPU 计时时，抓帧时把校验关掉。

### 第 8 步 — 保存基线 JSON

在已知良好的提交之后把统计存下来。改 `VulkanRenderer` 录制顺序的 PR 附上它。

## 5. 和引擎其余部分的关系

**第八部分**的粒子性能用的是池化指标。**第十二部分**的剔除会影响叠层里的可见绘制数。**第十四部分**的物理毫秒数单独报告。**第十六部分**第 3 章的异步工作用单帧最大毫秒数来验证。

RenderDoc 抓帧和 F3 叠层合在一起才是完整的故事。叠层指出子系统；抓帧确认绘制数量和遍的边界。

## 6. 易错点与调试

- **GPU 时间戳没有时间戳周期** — 毫秒数是错的；先查设备属性。
- **只在 Debug 构建里分析** — 要有代表性的数字，就在 RelWithDebInfo 里用 cvar 打开。
- **优化冷路径** — 分析 ThreeDDemo 和时间演示，不要分析空场景。
- **计时器递归导致重复计算** — 每一层范围只用一个计时器。
- **同一帧就读时间戳** — GPU 还没结束；要等栅栏。
- **submitMs 占主导时却去优化 gpuPostMs** — 动着色器之前先走决策树。
- **基线抓在错误的相机姿态上** — 比较无效；在笔记里写明 xyz 和偏航。

## 7. 练习

1. 用第 2 节的术语表，给 F3 叠层上你加上的每个字段取名。
2. 给演示 17 存一份基线和分支的 RenderDoc 对照，把差异写进 `notes.md`。
3. 导出分析器 JSON，判断你的分支是 CPU 受限还是 GPU 受限。
4. 在演示 17 里开关 SSAO，测量 `gpuPostMs` 的差值，写进基线 JSON。
5. 给物理模拟加范围计时，和提交毫秒数比较。在你的演示里谁占主导？

## 小结

性能分析把 CPU 范围计时、可选的 GPU 时间戳、调试标签和 ImGui 叠层合在一起。Afire 用 `FrameTiming` 作为模拟和打点的共用时钟。JSON 基线避免你去优化错误的子系统。

---

下一章：[游戏模板](05-shipping-chi.md)。
