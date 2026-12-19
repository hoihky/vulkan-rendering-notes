# 屏幕空间环境光遮蔽

> **跟着做的里程碑：** 打开 SSAO 后室内墙角变暗；关掉开关效果消失，而且不用重建管线。

**本章你要学会：**

- 用深度做一条屏幕空间环境光遮蔽通道。
- 在色调映射之前把遮蔽合成进 HDR 场景颜色。
- 用 SceneRenderParams.ssaoEnabled 开关整条通道。
- 用推送常量调半径、偏移和强度。

## 1. 要解决的问题

直接光照和阴影贴图解决的是 **太阳是否照到**。间接环境光仍会均匀填满缝隙，室内墙角看起来像露天停车场。**SSAO** 在视空间里对每个像素周围采样深度，近似短距离的环境阴影。

它物理上并不精确，但便宜，调好了很有说服力。Afire 在 `VulkanScreenSpaceEffectsPass` 里实现 SSAO，夹在 HDR 场景通道和色调映射之间。你要顺着深度拷贝、合成，以及渲染器选择 SSAO 输出作为色调映射输入的那条分支走一遍。

## 1b. 概念深挖 — 色调映射之前的屏幕空间环境光遮蔽

### 场景深度只当附件；SSAO 拷到一张可采样图

HDR 通道期间，主场景深度绑成 `DEPTH_STENCIL_ATTACHMENT_OPTIMAL`，并不是所有驱动都能安全地对它做随机核采样。`RecordDepthCopy` 把场景深度转到传输源，拷进每个在飞帧的 `depthSampleImage`，再恢复布局：

```cpp
// src/afire/render/post/VulkanScreenSpaceEffectsPass.cpp (lines 525–536)
    barriers[0].oldLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL;
    barriers[0].newLayout = VK_IMAGE_LAYOUT_TRANSFER_SRC_OPTIMAL;
    barriers[0].image = sceneDepth.image;
    // ...
    barriers[1].image = flight.depthSampleImage;
    barriers[1].newLayout = VK_IMAGE_LAYOUT_TRANSFER_DST_OPTIMAL;
```

SSAO 在色调映射之前的 **线性 HDR** 里跑。显示编码之后再乘遮蔽，对比会错。

### 暂存 RGBA16F，避免对场景 HDR 做读改写

`VulkanScreenSpaceEffectsPass` 另写一张暂存颜色图：`scratchColor = hdrSceneColor * lerp(1.0, occlusion, strength)`。`pendingScene.ssaoEnabled` 为真时，色调映射描述符切到暂存视图；否则仍用原始 HDR。

推送常量带着调节参数，不必重建管线：

```cpp
// include/afire/render/post/VulkanScreenSpaceEffectsPass.hpp — PostPushConstants
float ssaoRadius = 0.35F;
float ssaoBias = 0.02F;
float ssaoStrength = 0.65F;
```

### SSAO 调制的是环境光，不是太阳直射阴影

第九部分的 CSM 负责太阳可见性。SSAO 根据 **屏幕空间里的深度邻居** 把缝隙压暗。屏幕外的遮挡体和细几何它会失败，但能便宜地卖出地形接触和室内墙角的接触阴影。剖析时把 `ssaoEnabled` 关掉；零开销路径会整段跳过 `Record`。

## 2. 核心概念

### SSAO 做什么

直接光照不管 **被挡住的环境光**，褶皱、墙角、接触处看起来是平的。**屏幕空间环境光遮蔽（SSAO）** 把那些深度邻居一致更近的像素压暗，给环境项一个短距离阴影的近似。

```text
对每个像素 P：
  用深度重建视空间位置
  在 P 周围采样 N 个半球偏移
  统计深度比预期表面更近的样本
  occlusion = f(命中样本) → 调制环境光
```

SSAO **不是** 物理正确的全局光照，它是便宜的知觉提示。它调制的是 **环境光 / 天光**，不是太阳直射阴影（第九部分）。


### 需要哪些输入

| 输入 | 来源 | 说明 |
|-------|--------|-------|
| HDR 颜色 | 场景 RGBA16F | 乘上 AO 之后的合成输出 |
| 深度 | 场景 D32 | 拷到可采样图像 |
| 法线 | 由深度重建，或来自场景 UBO | 决定采样核朝向 |
| 场景 UBO | 集合 0 绑定 0 | 逆投影辅助 |

SSAO 期间，主场景深度仍 **只当附件**。Afire 在 `RecordDepthCopy` 里把深度拷到一张 `SAMPLED` 图像，避免活深度缓冲上的布局风险。

SSAO 在色调映射之前的 **线性 HDR** 里跑。显示编码之后再做 AO，对比会错。


### 采样核与半径

SSAO 质量取决于 **世界或视空间单位下的采样半径**：

```text
occlusion ≈ Σ weight(i) * [样本 i 的深度比表面更近？]
```

半径太小，只剩亚像素噪声。半径太大，薄前景后面的背景会被误遮蔽。Afire 用推送常量暴露 `ssaoRadius`、`ssaoBias`、`ssaoStrength`（默认值在 `PostPushConstants`）。

**偏移** 把样本推离表面，减轻平地上的自遮蔽条纹。**强度** 决定环境光被拿掉多少，常见 0.5–0.8。


### 半分辨率是可选项

1080p 全分辨率 SSAO 每帧大约要做 200 万次核求值。常见优化：

| 手法 | 取舍 |
|-----------|----------|
| 半分辨率 SSAO | 采样次数约减到四分之一；需要双边上采样 |
| 旋转采样核 | 减轻条带；Afire 按像素旋转偏移 |
| 时间累积 | 更稳；需要运动矢量（Afire 是单帧） |

Afire 的合成跑在 **全分辨率**，但半径可调，演示场景在集成显卡上仍能接受。


### 合成模型

`VulkanScreenSpaceEffectsPass` 写入一张 **暂存 RGBA16F**：

```text
scratchColor = hdrSceneColor * lerp(1.0, occlusion, strength)
```

SSAO 开启时色调映射读暂存图，否则读原始 HDR。这是一条专用渲染通道加全屏三角形，机械形状和第 2 章的色调映射一样。


### 开关

`SceneRenderParams` 上的 `ssaoEnabled` 闸住整条通道，剖析和低端目标都需要它。后处理体积（第 4 章）可以通过 `PostProcessVolumeComponent` 按区域覆盖 SSAO。

```text
ssaoActive = sceneParamsValid && pendingScene.ssaoEnabled
```

为假时，渲染器跳过 `screenSpaceEffectsPass.Record`，色调映射绑定原始 HDR 颜色视图。


### 线性工作流核对

从反照率文件追一个纹素到显示器：

```text
sRGB PNG → afireSrgbToLinear → BRDF → RGBA16F → × 曝光 → ACES → gamma → UNORM 交换链
```

多做一次 `pow(..., 2.2)`，或者漏掉解码，对比都会发灰。HDR 余量只有在色调映射之前、浮点缓冲里的太阳值 **超过 1.0** 时才有用。用 RenderDoc 的纹理检视确认。


### 后处理通道彼此隔离

色调映射和 SSAO 都画 **全屏三角形**，但渲染通道和输入视图不同。分成两个类，场景代码就不会在画世界时误绑交换链。每个后处理通道自己带推送常量（曝光，或 `ssaoRadius`），不必每帧重新分配 UBO。


### 实操深度与演示验证

### 实操深度

Afire 的参考演示（**ThreeDDemo**、**TerrainDemo**、**TimeOfDayDemo**）用来在你合并子系统之前，单独验证每一条渲染约定。每做完一步就跑与本章对应的演示。Afire 看起来对、你的移植不对时，几乎总是结构体布局、通道顺序或矩阵约定出了问题，而不是缺了某个 Vulkan 特性。

**描述符集 0** 装着场景 UBO、纹理数组、阴影贴图和点光源阴影 SSBO。绑定出错时，用 RenderDoc 的管线状态，按同一个绘制序号对照 Afire 绑了什么。加阴影或 HDR 时常见的回归是：重建了描述符集布局，交换链重建之后却忘了重新绑定阴影贴图视图。

**在飞帧索引**必须前后一致：CPU 写 UBO 槽 *i* 时，GPU 可能还在读上一帧提交留下的槽 *i*。`WriteUniformBuffer(frameIndex)` 上传的阴影矩阵，必须和传给 `RecordShadowMapPass`、以及场景通道描述符绑定的 `frameIndex` 是同一个。索引混用会让阴影晚一帧，看起来像时间滤波的 bug。

扩展 Afire 时，优先把 **纯 CPU 模块**（级联数学、渲染体积解析）写成不依赖 Vulkan 实例就能单测的代码。GPU 录制函数只消费预先算好的数组，不要在紧的绘制循环里再算视锥角点。


### 为什么要拷深度

HDR 通道期间，场景深度图像的布局是 **DEPTH_STENCIL_ATTACHMENT_OPTIMAL**。附件仍在使用时，并不是所有驱动都能采样它。SSAO 在核循环之前，于 `RecordDepthCopy` 里把深度拷到带 `SAMPLED` 用途的 `depthSampleImage`，避开布局风险和校验错误。


### SSAO 的局限

SSAO 根据 **屏幕空间** 深度邻居变暗。屏幕外遮挡体、细几何、以及没有时间重投影的运动物体，它都会失败。它调制环境光，不代替太阳直射阴影（第九部分）。把它当成接触感的装饰，而不是物理 AO。


### 色调映射输入的切换

`ssaoActive` 时，`UpdateTonemapDescriptor` 绑定 SSAO 暂存视图，否则绑定 HDR 颜色视图。开关之后忘了更新描述符，画面会没有 AO，或者色调映射输入是黑的。`ssaoEnabled` 变化后，在 RenderDoc 里核对绑定。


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

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### VulkanScreenSpaceEffectsPass

**概念：** SSAO 做什么

**决策：** VulkanScreenSpaceEffectsPass

**为什么：** 专用类拥有深度拷贝、合成渲染通道、管线和暂存目标，`scene.frag` 不必塞进多通道 AO 逻辑。

**在 Afire 里：** 头文件注释：'SSAO composite pass (HDR → scratch, before tonemap)'。

### 深度拷到采样图

**概念：** 需要哪些输入

**决策：** 深度拷到采样图

**为什么：** 场景深度缓冲继续按附件布局绑定；SSAO 拷到 `depthSampleImage`，随机核读取才安全。

**在 Afire 里：** `VulkanScreenSpaceEffectsPass.cpp` 里的 `RecordDepthCopy`。

### 用推送常量调节

**概念：** 采样核与半径

**决策：** 用推送常量调节

**为什么：** `PostPushConstants` 带开关、半径、偏移、强度、depthFlipV。在 ImGui 里改，不必重建管线。

**在 Afire 里：** `VulkanScreenSpaceEffectsPass.hpp` 第 76–85 行。

### 每个在飞帧一张 HDR 暂存目标

**概念：** 合成模型

**决策：** 每个在飞帧一张 HDR 暂存目标

**为什么：** 单独的 RGBA16F 避免合成时对场景 HDR 做读改写；色调映射描述符切换输入视图。

**在 Afire 里：** `UpdateTonemapDescriptor(device, frameIndex, ssaoOutputView)`。

### pendingScene.ssaoEnabled

**概念：** 开关

**决策：** pendingScene.ssaoEnabled

**为什么：** 渲染器在第 334 行分支。关闭时零开销：不 `Record`，色调映射直接用原始 HDR。

**在 Afire 里：** `const bool ssaoActive = sceneParamsValid && pendingScene.ssaoEnabled;`

### 默认全分辨率，半径可调

**概念：** 半分辨率是可选项

**决策：** 默认全分辨率，半径可调

**为什么：** Afire 在演示里优先清晰，不引入半分辨率上采样的复杂度。半径默认 0.35 世界单位。

**在 Afire 里：** `PostPushConstants::ssaoRadius = 0.35F`。

### 包含 color_space.glsl

**概念：** 线性工作流核对

**决策：** 包含 color_space.glsl

**为什么：** 场景和 UI 里采样反照率的路径共用一个 sRGB 解码函数。

**在 Afire 里：** `shaders/color_space.glsl` 的 afireSrgbToLinear。

### VulkanHdrTonemapPass 与 VulkanScreenSpaceEffectsPass 分开

**概念：** 后处理通道彼此隔离

**决策：** VulkanHdrTonemapPass 与 VulkanScreenSpaceEffectsPass 分开

**为什么：** 场景模块从不引入交换链呈现通道，只拿 HDR 句柄。

**在 Afire 里：** `include/afire/render/post/` 的模块拆分。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Afire 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/render/post/VulkanScreenSpaceEffectsPass.hpp`
- `src/afire/render/post/VulkanScreenSpaceEffectsPass.cpp`
- `src/afire/render/core/VulkanRenderer.cpp`
- `include/afire/engine/SceneRenderParams.hpp`
- `src/afire/scene/RenderVolumes.cpp`

### 步骤 1 — 读 ScreenSpaceEffectsPass 头文件

打开 `.cpp` 的录制路径之前，先看清在飞帧目标、深度拷贝图像和推送常量字段。

*SSAO 通道结构与 PostPushConstants*

```cpp
// include/afire/render/post/VulkanScreenSpaceEffectsPass.hpp (lines 15–85)
/** SSAO composite pass (HDR → scratch, before tonemap). */
class VulkanScreenSpaceEffectsPass {
public:
    static constexpr VkFormat kColorFormat = VulkanHdrTonemapPass::kColorFormat;

    struct FlightTarget {
        VkImage colorImage = VK_NULL_HANDLE;
        VkDeviceMemory colorMemory = VK_NULL_HANDLE;
        VkImageView colorView = VK_NULL_HANDLE;
        VkFramebuffer framebuffer = VK_NULL_HANDLE;
        VkImageLayout colorLayout = VK_IMAGE_LAYOUT_UNDEFINED;

        /** Depth copied from the scene pass — safe to sample (main depth stays attachment-only). */
        VkImage depthSampleImage = VK_NULL_HANDLE;
        VkDeviceMemory depthSampleMemory = VK_NULL_HANDLE;
        VkImageView depthSampleView = VK_NULL_HANDLE;
        VkImageLayout depthSampleLayout = VK_IMAGE_LAYOUT_UNDEFINED;
    };

    void CreateRenderPass(VkDevice device);
    void DestroyRenderPass(VkDevice device);

    void RecreateFlightTargets(
            VkPhysicalDevice physicalDevice,
            VkDevice device,
            VkExtent2D extent,
            VkFormat depthFormat,
            std::uint32_t framesInFlight);
    void DestroyFlightTargets(VkDevice device);

    void CreatePipeline(
            VkPhysicalDevice physicalDevice,
            VkDevice device,
            std::uint32_t framesInFlight,
            const VulkanSpvShaderLoader& shaders);
    void DestroyPipeline(VkDevice device);
    void UpdateDescriptor(
            VkDevice device,
            std::uint32_t flightIndex,
            VkBuffer sceneUbo,
            const VulkanHdrTonemapPass::FlightTarget& hdrFlight,
            const FlightTarget& effectsFlight);

    void Record(
            VkCommandBuffer commandBuffer,
            std::uint32_t frameIndex,
            VkExtent2D extent,
            const VulkanDepthResources& sceneDepth,
            const SceneRenderParams& scene);

    [[nodiscard]] bool HasFlight(std::uint32_t frameIndex) const noexcept {
        return frameIndex < flights.GetSize();
    }
    [[nodiscard]] VkImageView OutputView(std::uint32_t frameIndex) const noexcept {
        return (frameIndex < flights.GetSize()) ? flights[frameIndex].colorView : VK_NULL_HANDLE;
    }
    [[nodiscard]] const FlightTarget& Flight(std::uint32_t frameIndex) const noexcept {
        return flights[frameIndex];
    }

private:
    struct PostPushConstants {
        float ssaoEnabled = 0.0F;
        float ssaoRadius = 0.35F;
        float ssaoBias = 0.02F;
        float ssaoStrength = 0.65F;
        float depthFlipV = 0.0F;
        float pad0 = 0.0F;
        float pad1 = 0.0F;
        float pad2 = 0.0F;
    };
```

### 步骤 2 — 跟着渲染器里的 SSAO 分支

开启时：用场景 UBO、HDR 在飞帧目标和效果在飞帧目标更新描述符，录下屏幕空间通道，再让色调映射指向 SSAO 输出。

*SSAO 开启路径，以及色调映射描述符更新*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 334–353)
    const bool ssaoActive = sceneParamsValid && pendingScene.ssaoEnabled;
    if (ssaoActive && frameIndex < sceneDescriptors.DescriptorSetCount() && hdrTonemapPass.HasFlight(frameIndex) &&
        screenSpaceEffectsPass.HasFlight(frameIndex)) {
        screenSpaceEffectsPass.UpdateDescriptor(
                device(),
                frameIndex,
                sceneDescriptors.UniformBuffer(frameIndex),
                hdrTonemapPass.Flight(frameIndex),
                screenSpaceEffectsPass.Flight(frameIndex));
        screenSpaceEffectsPass.Record(
                commandBuffer,
                frameIndex,
                presentSwapchain().extent,
                sceneDepthResources[frameIndex],
                pendingScene);
        hdrTonemapPass.UpdateTonemapDescriptor(
                device(), frameIndex, screenSpaceEffectsPass.OutputView(frameIndex));
    } else {
        hdrTonemapPass.UpdateTonemapDescriptor(device(), frameIndex);
    }
```

### 步骤 3 — 在演示里打开 SSAO

用 `ssaoEnabled` 为真跑 **ThreeDDemo** 或 **TimeOfDayDemo**。通过后处理体积或场景参数关掉，对比封闭空间里的墙角明暗。

### 步骤 4 — 调试原始遮蔽

合成相乘之前，暂时把遮蔽因子输出成灰度。褶皱和接触处应当亮出来，而不是整屏。用远平面深度把天空像素遮掉，避免假变暗。

### 步骤 5 — 调半径和偏移

加大半径，直到地面接触看起来可信；平地出现条纹就加偏移。把适合你测试场景尺度（每单位多少米）的推送常量记下来。

### 步骤 6 — 量 GPU 开销

在目标 GPU 上对比只有场景、以及加上 SSAO。在 `screenSpaceEffectsPass.Record` 周围打时间戳查询。1080p 常见预算大约 0.5–2 毫秒。

### 步骤 7 — 确认线性合成

确认调制发生在色调映射 **之前** 的线性 HDR 里，而不是交换链上。在 RenderDoc 里抓 HDR 暂存缓冲，数值应仍是 float16，不是 UNORM8。

### 步骤 8 — 深度拷贝的布局

顺着 `RecordDepthCopy` 的屏障走：场景深度从 `DEPTH_STENCIL_ATTACHMENT_OPTIMAL` 拷到 `depthSampleImage` 的 `SHADER_READ_ONLY_OPTIMAL`。漏掉屏障会校验报错，或深度是旧的。

## 5. 和引擎其余部分怎么接

SSAO 依赖第 1 章的 **HDR 深度**。第十二部分的地形能从地面接触 AO 里受益。第九部分的太阳阴影是独立的，SSAO 不代替它们。以后如果做延迟 G 缓冲，SSAO 的输入会更丰富（显式法线、运动矢量）。


第三部分的 std140 UBO 规则管着级联数组。第八部分的粒子通常不接收阴影。阴影和 HDR 通道稳定之前，校验层应保持打开。

## 6. 陷阱与调试

- **SSAO 作用到天空像素** — 用远平面深度遮掉，或检查重建出的位置是否有效。
- **分辨率对不上** — 半分辨率需要仔细的双边上采样，否则边缘会出光晕。
- **没有累积的时间噪声** — 每帧旋转采样核；静态网格条带会闪。
- **合成发生在色调映射之后** — 空间错了；对比像是烘进去的，曝光也救不回来。

- **跳过 RenderDoc 的通道顺序检查** — 真正的问题是通道先后，却会在矩阵 bug 上耗掉几小时。
- **级联矩阵上传时转置了** — 摄像机横移时阴影会横向滑动。

## 7. 练习

1. 依次看原始 SSAO 因子、模糊之后、以及合成进 HDR 之后。
2. 关掉 SSAO，在 ThreeDDemo 的室内对比墙角明暗。
3. 量 GPU 毫秒：1080p 和 4K 下，只有场景，以及加上 SSAO。
4. 把 ssaoRadius 从 0.1 扫到 1.0，记下瑕疵出现的阈值。
5. 确认 ssaoEnabled 为真时，色调映射读的是 SSAO 暂存视图。

## 小结

SSAO 根据屏幕空间里邻近深度把环境光压暗。Afire 拷贝场景深度供采样，经 VulkanScreenSpaceEffectsPass 合成进 HDR 暂存图，开启时再把暂存图送给色调映射。

---

下一章：[曝光体积](04-exposure-volumes-chi.md)。
