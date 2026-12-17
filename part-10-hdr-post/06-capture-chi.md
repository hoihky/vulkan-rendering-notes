# 抓帧工具

> **跟着做的里程碑：** 按 F12 把当前帧存成 PNG，且没有校验错误。

**本章你要学会：**

- 从指定渲染阶段保存 HDR 和 LDR 截图。
- 用正确的布局转换和栅栏把图像读回。
- 接上开发热键，又不必每帧都停下来等。
- 把抓帧服务从交换链扩展到 HDR 诊断。

## 1. 要解决的问题

调试 HDR、阴影和 SSAO，需要 **看见中间缓冲**，不能只看最终色调映射后的图。**抓帧工具** 在安全的布局转换、栅栏等待和正确的行间距对齐之后，把 GPU 图像拷到 CPU 文件。

Spark 在渲染器上带了 `VulkanFrameCapture`，已有交换链 PNG 和视频路径。你要顺着录制挂钩走一遍，再用同一套暂存模式扩展到 HDR 附件，做线性诊断。

## 1b. 概念深挖 — GPU 回读，又不必每帧停住

### 请求标志把拷贝推迟到命令缓冲录制

抓帧由开发触发，不是每帧都做。`RequestScreenshotSave` 设下待写路径；下一次 `RecordSceneCommandBuffer` 在色调映射、屏幕 UI 和 ImGui 之后插入拷贝，这样需要时截图里会带上叠层：

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 409–412)
    frameCapture.RecordCopyFromSwapchain(
            commandBuffer,
            presentSwapchain().images[imageIndex],
            presentSwapchain().extent,
            frameIndex);
```

文件 IO 在栅栏等待之后的 `OnFlightFenceSignaled` 里跑，不在玩法线程的提交里面。

### 暂存路径：转换布局 → 拷贝 → 恢复呈现布局

交换链图像必须从 `PRESENT_SRC_KHR` 转到 `TRANSFER_SRC_OPTIMAL`，拷进 HOST_VISIBLE 暂存，再在 WSI 继续之前恢复。行间距必须尊重 `bufferImageGranularity`。间距错了，PNG 会斜着歪。

```text
DEVICE_LOCAL 交换链
  → TRANSFER_SRC 布局
  → vkCmdCopyImageToBuffer → 暂存缓冲
  → 等栅栏 → mmap → stb 编码 PNG
  → 恢复 PRESENT_SRC_KHR
```

### 扩展到 HDR float16 抓取

交换链 PNG 是显示参考的 UNORM8。HDR 阶段抓取对 `R16G16B16A16_SFLOAT` 复用同一模式，行间距不同。写 8 位预览时在 CPU 上做曝光加 ACES，或者导出 `.exr` 以保住大于 1.0 的值。交换链 `OUT_OF_DATE` 缩放期间要挡住，避免抓到坏图。

## 2. 核心概念

### 回读管线

把 GPU 图像拷成 CPU 文件，需要一条 **暂存路径**：

```text
DEVICE_LOCAL 颜色图像
  → 布局 TRANSFER_SRC
  → vkCmdCopyImageToBuffer
  → HOST_VISIBLE 暂存缓冲
  → 等栅栏
  → mmap → 编码 PNG / EXR
  → 恢复图像布局以便呈现
```

每次转换都要尊重队列族，以及行间距上的 `bufferImageGranularity` 对齐。


### 抓取阶段

| 阶段 | 格式 | 用途 |
|-------|--------|----------|
| 交换链（色调映射输出） | UNORM8 | 分享截图、视频 |
| HDR 场景颜色 | RGBA16F | 线性诊断、曝光调试 |
| 阴影深度 | D32 | 查阴影痤疮 |
| SSAO 暂存 | RGBA16F | 调 AO |

用 **阶段枚举** 参数化抓取：一个服务，多种附件来源。


### 只在开发时触发

在 **按键** 时抓，不要每帧抓。回读会把管线停住。交换链 `OUT_OF_DATE` 缩放期间要挡住，避免拷到无效图像。

```cpp
if (input.IsKeyPressed(Key::F12))
    frameCapture.RequestScreenshotSave(path);
```

如果抓帧会明显增加帧时间，用 `DEVELOPER_TOOLS` 条件编译从发行构建里拿掉。


### 交换链抓取挂钩

请求了截图或视频时，Spark 在场景命令缓冲末尾录下交换链拷贝：

```text
RecordSceneCommandBuffer
  → ... 色调映射、UI、ImGui ...
  → frameCapture.RecordCopyFromSwapchain(swapchainImage, ...)
```

提交之后的工作（`OnFlightFenceSignaled`）映射暂存并用 stb 写 PNG，让命令缓冲录制和文件 IO 分开。


### HDR 到 8 位预览

把 HDR 存成 PNG，必须在 **CPU 上做色调映射**，或写明预览曝光。否则 float16 在 8 位编码器里会截成白。

```text
pngRgb = TonemapCpu(hdrRgb * previewExposure)
```

可选的 `.exr` 导出保留真正的 HDR，供技术审看。预览曝光对齐游戏内色调映射，截图才是所见即所得。


### 视频录制

`VulkanFrameCapture` 用共享的暂存设置，把截图和 **视频** 抓取复用在一起。视频在栅栏等待之后编码连续的交换链帧。磁盘带宽要和单张 PNG 的开销分开剖析。


### 线性工作流核对

从反照率文件追一个纹素到显示器：

```text
sRGB PNG → sparkSrgbToLinear → BRDF → RGBA16F → × 曝光 → ACES → gamma → UNORM 交换链
```

多做一次 `pow(..., 2.2)`，或者漏掉解码，对比都会发灰。HDR 余量只有在色调映射之前、浮点缓冲里的太阳值 **超过 1.0** 时才有用。用 RenderDoc 的纹理检视确认。


### 后处理通道彼此隔离

色调映射和 SSAO 都画 **全屏三角形**，但渲染通道和输入视图不同。分成两个类，场景代码就不会在画世界时误绑交换链。每个后处理通道自己带推送常量（曝光，或 `ssaoRadius`），不必每帧重新分配 UBO。


### 实操深度与演示验证

### 实操深度

Spark 的参考演示（**ThreeDDemo**、**TerrainDemo**、**TimeOfDayDemo**）用来在你合并子系统之前，单独验证每一条渲染约定。每做完一步就跑与本章对应的演示。Spark 看起来对、你的移植不对时，几乎总是结构体布局、通道顺序或矩阵约定出了问题，而不是缺了某个 Vulkan 特性。

**描述符集 0** 装着场景 UBO、纹理数组、阴影贴图和点光源阴影 SSBO。绑定出错时，用 RenderDoc 的管线状态，按同一个绘制序号对照 Spark 绑了什么。加阴影或 HDR 时常见的回归是：重建了描述符集布局，交换链重建之后却忘了重新绑定阴影贴图视图。

**在飞帧索引**必须前后一致：CPU 写 UBO 槽 *i* 时，GPU 可能还在读上一帧提交留下的槽 *i*。`WriteUniformBuffer(frameIndex)` 上传的阴影矩阵，必须和传给 `RecordShadowMapPass`、以及场景通道描述符绑定的 `frameIndex` 是同一个。索引混用会让阴影晚一帧，看起来像时间滤波的 bug。

扩展 Spark 时，优先把 **纯 CPU 模块**（级联数学、渲染体积解析）写成不依赖 Vulkan 实例就能单测的代码。GPU 录制函数只消费预先算好的数组，不要在紧的绘制循环里再算视锥角点。


### 暂存缓冲对齐

`vkCmdCopyImageToBuffer` 的行间距必须尊重 `bufferImageGranularity`。PNG 编码器需要补齐后的行。stb_image_write 用的是宽度乘分量，不一定是 `rowPitch`。间距错了，抓到的图会斜着歪。


### 交换链布局链

抓取路径：`PRESENT_SRC_KHR` → `TRANSFER_SRC_OPTIMAL` → 拷贝 → 在 WSI 继续之前恢复呈现布局。忘了恢复，后续帧会坏，或呈现链上出现校验错误。


### HDR 抓取怎么编码

RGBA16F 到 PNG 需要 CPU 色调映射预览。若要为技术审看保留线性辐射亮度，把原始半精度拷进 `.exr`。预览曝光对齐游戏内的 `resolvedLighting.exposure`，截图才是所见即所得。


### 在 RenderDoc 里查 HDR

抓下 **ThreeDDemo** 之后，在色调映射之前选中 HDR 颜色附件。检视朝向太阳的像素：线性浮点应当超过 1.0。如果全部小于等于 1.0，要么曝光太低，要么场景着色器把太阳强度钳住了，要么你看错了附件（看的是交换链，不是 RGBA16F）。

同一像素在色调映射之后应当落在 0–1，并且不要三个通道都正好卡在 1.0，除非你有意让它溢出。

SSAO 暂存图（开启时）应当是被调制过的 HDR，强度为零时才会和原始场景一模一样。


### 后处理栈的顺序不变式

每一帧都必须成立：

```text
1. 阴影通道在 HDR 场景开始之前完成
2. HDR 场景结束 → 颜色处于 SHADER_READ 布局
3. SSAO（若开启）读取 HDR + 拷贝后的深度 → 暂存 RGBA16F
4. 色调映射读取暂存图或原始 HDR → 交换链
5. 屏幕 UI 与 ImGui 在色调映射之后（显示空间）
```

把第 4 条弄反、让 UI 画在色调映射之前，控件会被曝光缩放。违反第 2 条，SSAO 或色调映射去采样 HDR 时会触发校验错误。


### 视频抓取路径

`VulkanFrameCapture` 用共享暂存把 PNG 和 MP4 复用在一起。视频在栅栏等待之后录连续帧。磁盘 IO 要和 PNG 分开剖析。若在玩法线程上同步编码，编码可能占掉帧时间；收尾留在 `OnFlightFenceSignaled` 路径上，避开关键的用户输入。


### ScreenshotCapture 的实现笔记

`VulkanScreenshotCapture` 按交换链尺寸乘以 RGBA 的 4 字节分配暂存缓冲。`RecordCopyFromSwapchain` 插入屏障、拷贝、录制。写文件推迟到栅栏等待之后的 `OnFlightFenceSignaled`，玩法线程不会堵在 `vkQueueSubmit` 里面。

HDR 阶段抓取把同一模式复制一份，格式改成 `R16G16B16A16_SFLOAT`。行间距可能和交换链 RGBA8 不同；写 PNG 时核对映射指针的步长。


### 开发工具守卫

发行构建用 `#ifdef DEVELOPER_TOOLS` 包住抓取请求 API。回读停顿和暂存显存不属于发布版。热键登记在演示层，不在核心渲染器。正式二进制保持精简，演示仍保留 F12 截图流程。


### RecordCopyFromSwapchain 的顺序

Spark 在 `RecordCopyFromSwapchain` 里先录视频拷贝，再录截图拷贝。录像时又按下截图热键，两者可能在同一帧请求同一张交换链图像。暂存缓冲要按最大尺寸准备，并且每帧对每张目标图像只做一次布局转换，避免多余屏障。


### 回归 PNG 流程

把抓取自动化：无头或脚本摄像机姿态启动演示，请求截图，在 CI 里和黄金 PNG 比 SHA256。太阳角度和曝光固定时，Spark 的抓取路径足够确定。测试不稳，通常是漏了栅栏等待，或缩放期间碰上 `OUT_OF_DATE`。等交换链稳定后再重试抓取。


### 关于导出 EXR

要归档 HDR，把半精度 RGBA 写成 OpenEXR，而不是 8 位 PNG。大于 1.0 的值能留给 Nuke 或 Resolve 做技术审看，不必猜预览曝光。


### 抓取清单

合并 HDR 工作之前：(1) F12 能存 PNG，(2) 抓取那一帧没有校验错误，(3) 行间距等于宽度乘 4，(4) 布局恢复成 PRESENT_SRC，(5) 抓取期间缩放能体面处理。


### 交换链格式与抓取

来自交换链的 PNG 假定是 B8G8R8A8 或类似的 8 位 RGBA 布局。导入图像工具时核对分量交换。色调映射若把 alpha 写成 1，截图的 alpha 可能始终是不透明的 1.0。


### 小结检查点

里程碑：色调映射和 UI 绘制完成之后，F12 存下 PNG，且没有校验错误。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 落在哪里。

### 集中的 VulkanFrameCapture

**概念：** 回读管线

**决策：** 集中的 VulkanFrameCapture

**为什么：** 一个类拥有暂存缓冲、布局转换和栅栏同步。演示通过渲染器 API 请求抓取。

**在 Spark 里：** `include/spark/render/core/VulkanFrameCapture.hpp`。

### 先做交换链，再用枚举扩展

**概念：** 抓取阶段

**决策：** 先做交换链，再用枚举扩展

**为什么：** 交换链抓取先验证呈现路径；HDR 和阴影阶段复用同一套暂存模式，只换源图像。

**在 Spark 里：** 在 Spark 里扩展 `VulkanScreenshotCapture` 的模式。

### 请求标志，下一帧再录

**概念：** 只在开发时触发

**决策：** 请求标志，下一帧再录

**为什么：** 把拷贝推迟到用户输入之后的命令缓冲录制，避免玩法线程在帧中途同步。

**在 Spark 里：** `RequestScreenshotSave` 为下一帧设下待写路径。

### 在命令缓冲末尾 RecordCopyFromSwapchain

**概念：** 交换链抓取挂钩

**决策：** 在命令缓冲末尾 RecordCopyFromSwapchain

**为什么：** 排在 UI 和 ImGui 之后，需要时截图里会带上叠层。

**在 Spark 里：** `VulkanRenderer.cpp` 第 373–378 行。

### 编码时在 CPU 上应用曝光

**概念：** HDR 到 8 位预览

**决策：** 编码时在 CPU 上应用曝光

**为什么：** 加上 HDR 阶段抓取时，在 CPU 上做 ACES 和 gamma 之前，先乘 `resolvedLighting.exposure`。

**在 Spark 里：** 在抓取说明里写下预览曝光。

### 和截图共享暂存

**概念：** 视频录制

**决策：** 和截图共享暂存

**为什么：** `VulkanVideoCapture` 是 `VulkanFrameCapture` 下的子对象，随交换链路径一起重建。

**在 Spark 里：** 渲染器上的 `frameCapture.BeginVideoRecording` API。

### 包含 color_space.glsl

**概念：** 线性工作流核对

**决策：** 包含 color_space.glsl

**为什么：** 场景和 UI 里采样反照率的路径共用一个 sRGB 解码函数。

**在 Spark 里：** `shaders/color_space.glsl` 的 sparkSrgbToLinear。

### VulkanHdrTonemapPass 与 VulkanScreenSpaceEffectsPass 分开

**概念：** 后处理通道彼此隔离

**决策：** VulkanHdrTonemapPass 与 VulkanScreenSpaceEffectsPass 分开

**为什么：** 场景模块从不引入交换链呈现通道，只拿 HDR 句柄。

**在 Spark 里：** `include/spark/render/post/` 的模块拆分。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/render/core/VulkanFrameCapture.hpp`
- `src/spark/render/core/VulkanFrameCapture.cpp`
- `src/spark/render/core/VulkanRenderer.cpp`
- `src/spark/render/capture/VulkanScreenshotCapture.cpp`
- `src/spark/render/capture/VulkanVideoCapture.cpp`

### 步骤 1 — 读 VulkanFrameCapture 头文件

看清公开 API：随交换链重建、请求截图、录制拷贝、提交之后收尾。

*帧抓取 API 表面*

```cpp
// include/spark/render/core/VulkanFrameCapture.hpp (lines 14–44)
/** Swapchain-tied PNG screenshot and MP4 video readback (shared staging setup). */
class VulkanFrameCapture {
public:
    void RecreateSwapchainResources(
            VkPhysicalDevice physicalDevice,
            VkDevice device,
            VkFormat swapchainFormat,
            VkExtent2D extent);
    void Destroy(VkDevice device) noexcept;

    void RequestScreenshotSave(const char* pathUtf8);
    [[nodiscard]] bool BeginVideoRecording(
            UniquePtr<VideoRecorder> recorder,
            const VideoRecordingSettings& settings,
            VkExtent2D extent);
    void EndVideoRecording() noexcept;
    [[nodiscard]] bool IsVideoRecording() const noexcept;
    [[nodiscard]] VideoRecorder* GetRecorder() noexcept;

    [[nodiscard]] bool NeedsPostSubmitWork() const noexcept;

    void RecordCopyFromSwapchain(
            VkCommandBuffer commandBuffer,
            VkImage swapchainImage,
            VkExtent2D extent,
            std::uint32_t flightIndex);

    /** After the per-flight fence has been waited on at frame start. */
    void OnFlightFenceSignaled(std::uint32_t waitedFlightIndex) noexcept;

    void FlushPendingCaptures(VkDevice device, const VkFence* inFlightFences) noexcept;
```

### 步骤 2 — 找到交换链拷贝的录制点

该帧索引请求了抓取时，拷贝记在场景命令缓冲末尾。

*交换链抓取录制挂钩*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 373–378)
    if (imageIndex < presentSwapchain().images.GetSize()) {
        frameCapture.RecordCopyFromSwapchain(
                commandBuffer,
                presentSwapchain().images[imageIndex],
                presentSwapchain().extent,
                frameIndex);
```

### 步骤 3 — 实现请求标志

在演示里接热键：`RequestScreenshotSave("capture.png")`。确认一帧之后出现 PNG，且没有校验错误。

### 步骤 4 — 为拷贝做布局转换

交换链图像 `PRESENT_SRC_KHR` → `TRANSFER_SRC_OPTIMAL` → 拷贝 → 在呈现链继续之前恢复。忘了恢复，WSI 会坏。

### 步骤 5 — 栅栏与映射暂存

拷贝随栅栏提交。在 `OnFlightFenceSignaled` 里按 `rowPitch` 映射暂存缓冲，用 stb_image_write 编码。

### 步骤 6 — HDR 抓取变体

加阶段选择器：场景通道之后、色调映射之前拷贝 HDR RGBA16F。写 8 位 PNG 预览时，在 CPU 上做曝光加 ACES。

### 步骤 7 — 和 RenderDoc 对照

一次性调试时，RenderDoc 往往比手工抓帧更合适。自动化 PNG 留给回归测试和美术目录导出。

### 步骤 8 — 挡住缩放

交换链返回 OUT_OF_DATE 时跳过抓取。先排队重建再回读，否则行间距对不上会把 PNG 写坏。

### 步骤 9 — 顺着 OnFlightFenceSignaled 走

提交之后的截图收尾路径，把文件 IO 留在录制线程之外。

*栅栏发出信号之后保存 PNG*

```cpp
// src/spark/render/core/VulkanFrameCapture.cpp (lines 62–67)
void VulkanFrameCapture::OnFlightFenceSignaled(const std::uint32_t waitedFlightIndex) noexcept {
    (void)screenshotCapture.TrySavePendingPngForFlight(waitedFlightIndex);
    if (videoCapture.IsRecording()) {
        videoCapture.TryCommitFlightCapture(waitedFlightIndex);
    }
}
```

## 5. 和引擎其余部分怎么接

抓帧检验第一部分对同步的理解（栅栏、布局）。它和第九、第十部分一起用：阴影深度、HDR、AO、色调映射，用枚举选择源图像。若拷贝记在 ImGui 之后，第十一部分的 UI 也会进图。


第三部分的 std140 UBO 规则管着级联数组。第八部分的粒子通常不接收阴影。阴影和 HDR 通道稳定之前，校验层应保持打开。

## 6. 陷阱与调试

- **不转换布局就读交换链** — 校验错误，或 PNG 损坏。
- **行间距对齐** — 尊重 `bufferImageGranularity`；映射时把行补齐。
- **缩放期间抓取** — 挡住 OUT_OF_DATE；尺寸对不上会把图像写坏。
- **HDR 存成 8 位却没做色调映射** — 像素全白；在 CPU 上应用预览曝光。

- **跳过 RenderDoc 的通道顺序检查** — 真正的问题是通道先后，却会在矩阵 bug 上耗掉几小时。
- **级联矩阵上传时转置了** — 摄像机横移时阴影会横向滑动。

## 7. 练习

1. 用 F12 抓交换链 PNG，确认没有校验错误。
2. 加上 HDR 阶段抓取，对比 CPU 色调映射前后的太阳像素值。
3. 为灰度阴影调试 PNG 写深度线性化。
4. 量同步回读和异步栅栏路径各自停顿多少毫秒。
5. 在演示说明里写下给团队用的抓取热键。

## 小结

抓帧工具在布局转换之后，经暂存缓冲拷贝 GPU 图像。Spark 的 `VulkanFrameCapture` 在命令缓冲末尾录下交换链拷贝；把同一模式扩展到 HDR float16，就能做线性调试。

---

继续阅读 [第十一部分 — 二维渲染](../part-11-2d-rendering/index-chi.md)。
