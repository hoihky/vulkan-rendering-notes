# HDR 渲染目标

> **跟着做的里程碑：** RenderDoc 里场景绘制的目标是 RGBA16F，而不是交换链图像。

**本章你要学会：**

- 为场景主通道分配浮点颜色附件和深度附件。
- 把场景、精灵、粒子三条记录接进同一个 HDR 子通道。
- 顺着 Afire 里由 VulkanHdrTonemapPass 持有的 HDR 渲染通道走一遍。
- 交换链尺寸变化时重建 HDR 目标。

## 1. 要解决的问题

场景通道如果直接写 **UNORM8** 交换链颜色，光照在曝光和美术调色之前就会顶在 1.0。太阳圆盘、自发光面板、高光，都需要线性空间里 **高于 1.0 的余量**，后处理才能把动态范围压下来，而不是先裁成一片白。

正式引擎的做法是：先画到 **带深度的浮点离屏颜色**，在 **线性空间** 里累加光照，再 **色调映射** 到面向显示器的交换链。第十部分就是在第四到第九部分之上搭这条管线。

Afire 已经让世界绘制走 `VulkanHdrTonemapPass` 的 HDR 目标。你要顺着渲染通道的创建、场景录进 HDR 帧缓冲的路径走一遍，并在 RenderDoc 里核对迁移清单，再把同一套做法搬到自己的引擎。

### 显示器画不出“真实”亮度（入门）

显示器每个通道大致只显示 **0（黑）到 1（白）**。真实光照没有这条上限：

- 阴天天空在显示意义上大约是 1.0。
- 同一画面里的太阳圆盘，物理亮度可能是天空的 **50 到 100 倍**。
- 车灯或自发光面板可以更亮。

直接画进 8 位交换链，再把太阳、天空、车灯加在一起，结果会 **全部截成白色**，亮部细节没了（高光溢出）。

**HDR 渲染**分两步解决：

1. **先把场景画进能存大于 1.0 的浮点缓冲**（Afire 用 `R16G16B16A16_SFLOAT`）。
2. **再色调映射**到 0–1 给显示器（第十部分第 2 章）。

```text
类比：HDR 缓冲 = 摄影师的 RAW（动态范围很宽）
      色调映射   = 导出成 JPEG 再分享（范围被压过）
```

色调映射跑起来之前，你处在 **场景参考的线性空间**——光照计算可以按物理来理解。映射之后进入 **显示参考空间**——也就是人眼在屏幕上看到的结果。

### 引擎加上 HDR 之后，路径怎么变

加上 HDR 之前（教程路径）：

```text
场景通道 → 交换链图像（UNORM8）→ 显示器
```

加上 HDR 之后（Afire 路径）：

```text
场景通道 → HDR 离屏（RGBA16F）→ 色调映射通道 → 交换链 → 显示器
```

原先画到交换链的每一条通道，现在都要改画 **HDR 帧缓冲**，包括：

- 不透明网格
- 天空
- 半透明物体
- 精灵和粒子（Afire 里也是）

阴影贴图 **不是** HDR 颜色。它们是独立的深度通道，在 HDR 场景通道 **之前** 跑完。

## 1b. 概念深挖 — 后处理模块拥有场景目标

### RGBA16F 是所有世界通道必须对准的格式

Afire 把 HDR 格式收成一个常量：半精度浮点颜色，尾数够在色调映射之前保住太阳和自发光：

```cpp
// include/afire/render/post/VulkanHdrTonemapPass.hpp (lines 14–17)
/** HDR offscreen targets (R16G16B16A16) and swapchain tonemap pass. */
class VulkanHdrTonemapPass {
public:
    static constexpr VkFormat kColorFormat = VK_FORMAT_R16G16B16A16_SFLOAT;
```

交换链图像一直不动，直到 `RecordTonemap`。场景、天空、半透明续画、瓦片、精灵、粒子管线都声明与 `hdrRenderPass` 兼容，而不是第一部分里的呈现通道。

### 一次渲染通道、共享深度、多个录制模块

`VulkanRenderer::RecordSceneCommandBuffer` 只绑定一次 HDR 帧缓冲，然后在同一个子通道里串起不透明场景、二维合成和粒子。地形和道具写下的深度，就是粒子做深度测试时用的那张缓冲。把精灵拆到另一个通道，就得做深度解析或重新加载。

```text
vkCmdBeginRenderPass（HDR RGBA16F + D32）
  → sceneOpaquePass（天空、不透明、半透明）
  → composite2DPass（瓦片 + 精灵）
  → particlePass（加法广告牌）
vkCmdEndRenderPass
  → TransitionColorToShaderRead  // SSAO 与色调映射采样这张图
```

### 玻璃与透射用的 HDR 续画通道

半透明 PBR 不一定能和不透明几何共用最初那次 CLEAR。Afire 在不透明加天空之后结束 HDR 通道，把颜色拷到 `sceneOpaqueColor`，再以颜色和深度都 LOAD 的方式开始 `hdrResumeRenderPass`，让透射着色器采样玻璃后面的不透明世界（`gltf_pbr_extensions.glsl` 的绑定 13）。

### 交换链尺寸变化时的重建挂钩

HDR 尺寸必须每帧都和交换链一致。`RecreateSwapchain` 在依赖渲染通道兼容性的管线重建之前调用 `RecreateHdrFlightTargets()`。漏掉这一步会得到 `VK_ERROR_INCOMPATIBLE_RENDER_PASS`，或者后处理被拉变形。

## 2. 核心概念

### 线性颜色与显示参考颜色

实时渲染把 **场景参考** 信号和 **显示参考** 信号分开：

| 空间 | 在哪里算 | 典型范围 | 例子 |
|-------|----------------|---------------|---------|
| 线性 HDR | 场景通道附件 | 0 … 无上限 | 朝向太阳的漫反射大约 3–8 |
| 显示 LDR | 色调映射之后的交换链 | 每通道 0 … 1 | 显示器输出 |

**反照率** 贴图存的是 sRGB 编码，进 BRDF 之前要解成线性（`afireSrgbToLinear`）。**光照** 在线性空间累加，自发光和高光可以超过 1.0。**色调映射**（第 2 章）压缩动态范围；**gamma 编码** 把 UNORM 交换链图像准备成符合人眼的输出。

```text
sRGB 反照率 → 线性 BRDF → HDR 缓冲（RGBA16F）→ 色调映射 → gamma → 交换链
```

在 `scene.frag` 里提前钳制，会毁掉曝光体积和类泛光效果需要的余量。Afire 输出未钳制的线性辐射亮度，把范围压缩留给后处理。


### HDR 附件怎么配对

世界主通道对准一张 **离屏帧缓冲**：浮点颜色加深度。

```text
HDR 帧缓冲（每个在飞帧一份）：
  color0: R16G16B16A16_SFLOAT   COLOR_ATTACHMENT | SAMPLED
  depth:  D32_SFLOAT             DEPTH_STENCIL_ATTACHMENT
```

| 选择 | 理由 |
|--------|-----------|
| RGBA16F | 尾数够太阳和自发光用；带宽大约是 RGBA32F 的一半 |
| 共享深度 | 不透明、精灵、粒子的遮挡一致 |
| 颜色 finalLayout = SHADER_READ | 色调映射和 SSAO 采样时不必再拷一次 |

**交换链图像保持不动**，直到色调映射通道。场景、天空、半透明、瓦片、精灵、粒子的管线都必须声明与 `hdrRenderPass` 兼容，而不是第一部分的呈现通道句柄。


### 共享的 HDR 子通道

Afire 用 **一次** `vkCmdBeginRenderPass` 录下整段世界绘制：

```text
vkCmdBeginRenderPass（HDR）
  → sceneOpaquePass（天空、不透明、半透明）
  → composite2DPass（瓦片 + 精灵）
  → particlePass（加法广告牌）
vkCmdEndRenderPass
```

深度必须留在这张缓冲里：第八部分的粒子要测试同一子通道里更早画下的不透明几何。把精灵拆成另一次渲染通道，就得解析或重载深度，既贵又容易出错。

### 半透明材质的 HDR 续画通道

不透明度小于 1、alpha 混合、或 glTF 透射的半透明 PBR，不一定能和不透明几何共用同一次渲染通道开始。Afire 在不透明加天空之后 **结束** HDR 通道，把不透明颜色拷到 `sceneOpaqueColor`，再开始一次颜色和深度都 `LOAD` 的 **续画** 通道：

```text
hdrRenderPass         — CLEAR 颜色 + 深度（不透明 + 天空）
  → [结束通道]
  → RecordCopyFromHdrColor → opaqueBackground 纹理
hdrResumeRenderPass   — LOAD 颜色 + 深度（半透明 + 二维 + 粒子）
```

`VulkanHdrTonemapPass` 用同一套附件描述创建两个渲染通道对象，差别只在 `loadOp`：

| 通道 | 颜色 loadOp | 深度 loadOp | 用途 |
|------|--------------|--------------|---------|
| `hdrRenderPass` | CLEAR | CLEAR | 新的一帧 |
| `hdrResumeRenderPass` | LOAD | LOAD | 给透射保留不透明深度和颜色 |

`shaders/gltf_pbr_extensions.glsl` 里的透射采样绑定 13（`sceneOpaqueColor`），用来透过玻璃看后面的世界。没有这次拷贝，着色器就看不到透明网格背后的不透明场景。

所以 HDR 不是“清一次就结束”。后处理模块同时拥有两种通道变体，并在 `transparentDraws` 非空时提供 `BeginHdrResumeRenderPass`。

加载操作：通道开始时颜色和深度都 **清除**。存储操作：颜色 **存储**（色调映射要读）；深度 **存储**（第 3 章的 SSAO 可能要拷它）。


### 渲染通道归谁管

把 HDR 渲染通道的创建收进 `VulkanHdrTonemapPass`，附件格式、子通道数量、最终布局才能对所有画世界的管线保持一致。场景模块在创建管线时拿到 `VkRenderPass` 句柄。句柄一变（交换链重建），**所有**依赖管线都要重建。

```text
VulkanHdrTonemapPass
  ├── CreateRenderPass()      → hdrRenderPass 句柄
  ├── RecreateFlightTargets() → 每个在飞帧的帧缓冲 + RGBA16F 图像
  └── RecordTonemap()         → 采样 HDR，写入交换链
```

这种倒置——后处理模块拥有场景目标——和正式引擎一样：由 **显示管线** 规定光照组必须对准的 HDR 格式。


### 缩放时重建

交换链尺寸决定 HDR 图像尺寸。`RecreateSwapchain` 触发时：

```text
RecreateSwapchain()
  → RecreateHdrFlightTargets()   // RGBA16F + 帧缓冲
  → 场景管线重建                 // 渲染通道兼容性
  → SSAO / 色调映射管线
```

HDR 尺寸和 `vkCmdSetViewport` 的尺寸对不上，会出现校验错误，或者后处理被拉伸。Afire 在渲染器的交换链路径（第 119 行）挂上 `RecreateHdrFlightTargets`，让 HDR 图像在依赖它们的管线之前重建。

在飞帧：每个 flight 索引有自己的 HDR 颜色图。CPU 写 UBO 时，GPU 可能还在读上一帧的 HDR 做后处理。


### HDR 迁移清单

从“直接画交换链”迁走时，每一条画过世界的通道都要改：

| 子系统 | 必须改什么 |
|-----------|-------------|
| 场景不透明 / 天空 / 半透明 | `renderPass` 句柄、帧缓冲绑定 |
| 瓦片 / 精灵合成 | 同一条 HDR 通道 + 深度 |
| 粒子通道 | 以加法混合画进 RGBA16F |
| 阴影通道 | **不用改** — 仍在 HDR 之前 |
| 色调映射 | 新增一条画到交换链的全屏通道 |

在 RenderDoc 里核对：场景绘制的颜色附件是 **RGBA16F**，不是 `B8G8R8A8_UNORM`。朝向太阳的像素在色调映射把它们压下去之前，HDR 里应当超过 1.0。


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


### RGBA16F 的精度

半精度浮点的 **尾数是 10 位**，色调映射之前的场景辐射亮度够用。大约 10–20 的太阳值仍能区分；经过 ACES 之后会落到显示范围。只有科学级 HDR，或特别贪的 GPU 泛光余量，才需要 RGBA32F——带宽会翻倍。

确认极端自发光不会变成 Inf 或 NaN。加法叠在一起的火焰粒子，如果存储前不加以节制，可能溢出（Afire 的粒子用了压过的自发光系数）。


### 多条通道共享深度

瓦片、精灵、粒子读的是不透明场景几何写下的同一张深度。HDR 通道开始时的 **LoadOp CLEAR** 会重置深度；不透明物体先画，建立起遮挡。加法混合的粒子仍然对不透明深度做测试——第八部分依赖这个顺序。


### 重建依赖图

```text
交换链重建
  → HDR 在飞帧目标（尺寸）
  → 场景管线（renderPass 兼容性）
  → 粒子 / 瓦片管线
  → SSAO / 色调映射（输入视图）
```

漏一步就会 `VK_ERROR_INCOMPATIBLE_RENDER_PASS`，或帧缓冲尺寸不匹配的校验信息。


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

### scene.frag 里不钳制

**概念：** 线性颜色与显示参考颜色

**决策：** scene.frag 里不钳制

**为什么：** 场景着色器输出未钳制的线性辐射亮度，显示压缩交给色调映射。提前钳制之后，曝光调节和自发光高光都做不成。

**在 Afire 里：** `scene.frag` 主函数末尾附近的 HDR 输出，数值可以超过 1.0。

### VulkanHdrTonemapPass 拥有 HDR 渲染通道

**概念：** HDR 附件配对

**决策：** VulkanHdrTonemapPass 拥有 HDR 渲染通道

**为什么：** 一个模块定义 RGBA16F + D32 的附件描述、子通道依赖和每个在飞帧的帧缓冲。场景代码只消费句柄，不复制附件规格。

**在 Afire 里：** `VulkanHdrTonemapPass::CreateRenderPass` 第 10–68 行。

### 世界绘制共用一次渲染通道

**概念：** 共享的 HDR 子通道

**决策：** 世界绘制共用一次渲染通道

**为什么：** 不透明网格、二维合成和粒子共享深度来做遮挡。一次开始、一次结束，布局转换更少，也符合前向渲染器的合成方式。

**在 Afire 里：** `RecordSceneCommandBuffer` 第 269–330 行，一个 HDR 子通道。

### 后处理模块创建，场景模块消费

**概念：** 渲染通道归属

**决策：** 后处理模块创建，场景模块消费

**为什么：** 显示格式或 HDR 精度一变，只改一处就能传开。场景管线创建时收到 `hdrTonemapPass.HdrRenderPass()`。

**在 Afire 里：** `include/afire/render/post/VulkanHdrTonemapPass.hpp`。

### RecreateHdrFlightTargets 挂钩

**概念：** 缩放时重建

**决策：** RecreateHdrFlightTargets 挂钩

**为什么：** 每次缩放之后，HDR 图像都跟上交换链尺寸。从 `RecreateSwapchain` 调用，时机在依赖管线重建之前。

**在 Afire 里：** `VulkanRenderer::RecreateSwapchain` 在第 119 行调用 `RecreateHdrFlightTargets()`。

### 场景通道之后 TransitionColorToShaderRead

**概念：** HDR 迁移清单

**决策：** 场景通道之后 TransitionColorToShaderRead

**为什么：** `vkCmdEndRenderPass` 之后的显式屏障把 HDR 颜色放到 `SHADER_READ_ONLY_OPTIMAL`，SSAO 和色调映射采样时不会碰到校验风险。

**在 Afire 里：** 第 332 行的 `hdrTonemapPass.TransitionColorToShaderRead`。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Afire 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/render/post/VulkanHdrTonemapPass.cpp`
- `src/afire/render/core/VulkanRenderer.cpp`
- `include/afire/render/post/VulkanHdrTonemapPass.hpp`
- `src/afire/render/scene/VulkanSceneOpaquePass.cpp`
- `src/afire/render/sprites2d/VulkanParticlePass.cpp`

### 步骤 1 — 读 HDR 渲染通道的创建

`CreateRenderPass` 把 float16 颜色和 D32 深度配在一起。注意颜色的 `finalLayout = SHADER_READ_ONLY_OPTIMAL`：后处理采样这张附件时不必再拷一次。

*带颜色和深度附件的 HDR 渲染通道*

```cpp
// src/afire/render/post/VulkanHdrTonemapPass.cpp (lines 10–68)
void VulkanHdrTonemapPass::CreateRenderPass(VkDevice device, VkFormat depthFormat) {
    DestroyRenderPass(device);

    VkAttachmentDescription colorAttachment{};
    colorAttachment.format = kColorFormat;
    colorAttachment.samples = VK_SAMPLE_COUNT_1_BIT;
    colorAttachment.loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR;
    colorAttachment.storeOp = VK_ATTACHMENT_STORE_OP_STORE;
    colorAttachment.stencilLoadOp = VK_ATTACHMENT_LOAD_OP_DONT_CARE;
    colorAttachment.stencilStoreOp = VK_ATTACHMENT_STORE_OP_DONT_CARE;
    colorAttachment.initialLayout = VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL;
    colorAttachment.finalLayout = VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL;

    VkAttachmentDescription depthAttachment{};
    depthAttachment.format = depthFormat;
    depthAttachment.samples = VK_SAMPLE_COUNT_1_BIT;
    depthAttachment.loadOp = VK_ATTACHMENT_LOAD_OP_CLEAR;
    depthAttachment.storeOp = VK_ATTACHMENT_STORE_OP_STORE;
    depthAttachment.stencilLoadOp = VK_ATTACHMENT_LOAD_OP_DONT_CARE;
    depthAttachment.stencilStoreOp = VK_ATTACHMENT_STORE_OP_DONT_CARE;
    depthAttachment.initialLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL;
    depthAttachment.finalLayout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL;

    VkAttachmentReference colorRef{};
    colorRef.attachment = 0;
    colorRef.layout = VK_IMAGE_LAYOUT_COLOR_ATTACHMENT_OPTIMAL;

    VkAttachmentReference depthRef{};
    depthRef.attachment = 1;
    depthRef.layout = VK_IMAGE_LAYOUT_DEPTH_STENCIL_ATTACHMENT_OPTIMAL;

    VkSubpassDescription subpass{};
    subpass.pipelineBindPoint = VK_PIPELINE_BIND_POINT_GRAPHICS;
    subpass.colorAttachmentCount = 1;
    subpass.pColorAttachments = &colorRef;
    subpass.pDepthStencilAttachment = &depthRef;

    VkSubpassDependency dep{};
    dep.srcSubpass = VK_SUBPASS_EXTERNAL;
    dep.dstSubpass = 0;
    dep.srcStageMask =
            VK_PIPELINE_STAGE_COLOR_ATTACHMENT_OUTPUT_BIT | VK_PIPELINE_STAGE_EARLY_FRAGMENT_TESTS_BIT;
    dep.srcAccessMask = 0;
    dep.dstStageMask =
            VK_PIPELINE_STAGE_COLOR_ATTACHMENT_OUTPUT_BIT | VK_PIPELINE_STAGE_EARLY_FRAGMENT_TESTS_BIT;
    dep.dstAccessMask = VK_ACCESS_COLOR_ATTACHMENT_WRITE_BIT | VK_ACCESS_DEPTH_STENCIL_ATTACHMENT_WRITE_BIT;

    const VkAttachmentDescription attachments[] = {colorAttachment, depthAttachment};
    VkRenderPassCreateInfo rpInfo{};
    rpInfo.sType = VK_STRUCTURE_TYPE_RENDER_PASS_CREATE_INFO;
    rpInfo.attachmentCount = 2;
    rpInfo.pAttachments = attachments;
    rpInfo.subpassCount = 1;
    rpInfo.pSubpasses = &subpass;
    rpInfo.dependencyCount = 1;
    rpInfo.pDependencies = &dep;
    if (vkCreateRenderPass(device, &rpInfo, nullptr, &hdrRenderPass) != VK_SUCCESS) {
        throw std::runtime_error("vkCreateRenderPass (HDR) failed");
    }
```

### 步骤 2 — 跟着场景录制进入 HDR

阴影通道之后，渲染器清除 HDR 颜色和深度，在 **同一个** 子通道里录下不透明场景、二维合成和粒子，然后结束通道。

*HDR 子通道：场景、二维合成、粒子*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 255–330)
    VkRenderPassBeginInfo renderPassBeginInfo{};
    renderPassBeginInfo.sType = VK_STRUCTURE_TYPE_RENDER_PASS_BEGIN_INFO;
    if (!hdrTonemapPass.HasFlight(frameIndex) ||
        hdrTonemapPass.Flight(frameIndex).framebuffer == VK_NULL_HANDLE) {
        throw std::runtime_error("RecordSceneCommandBuffer: HDR framebuffer missing");
    }

    renderPassBeginInfo.renderPass = hdrTonemapPass.HdrRenderPass();
    renderPassBeginInfo.framebuffer = hdrTonemapPass.Flight(frameIndex).framebuffer;
    renderPassBeginInfo.renderArea.offset = {0, 0};
    renderPassBeginInfo.renderArea.extent = presentSwapchain().extent;
    renderPassBeginInfo.clearValueCount = 2;
    renderPassBeginInfo.pClearValues = clearColors;

    vkCmdBeginRenderPass(commandBuffer, &renderPassBeginInfo, VK_SUBPASS_CONTENTS_INLINE);

    if (frameIndex < sceneDescriptors.DescriptorSetCount()) {
        const VulkanCustomMeshPool::Bindings customMesh = customMeshPool.GetBindings();
        const VulkanSceneOpaqueRecordContext opaqueCtx{
                .scene = &pendingScene,
                .sceneParamsValid = sceneParamsValid,
                .frameIndex = frameIndex,
                .extent = presentSwapchain().extent,
                .pipelineLit = scenePipeline.PipelineLit(),
                .pipelineSky = scenePipeline.PipelineSky(),
                .pipelineLitTransparent = scenePipeline.PipelineLitTransparent(),
                .pipelineLayout = scenePipeline.PipelineLayout(),
                .descriptorSet = sceneDescriptors.DescriptorSet(frameIndex),
                .meshBindings =
                        {
                                .staticVertexBuffer = vertexBuffer,
                                .staticIndexBuffer = indexBuffer,
                                .customVertexBuffer = customMesh.vertexBuffer,
                                .customIndexBuffer = customMesh.indexBuffer,
                                .cubeIndexCount = cubeIndexCount,
                                .planeIndexCount = planeIndexCount,
                                .planeFirstIndex = planeFirstIndex,
                                .cubeVertexOffset = cubeVertexOffset,
                                .planeVertexOffset = planeVertexOffset,
                                .customDrawPacked = &customDrawPacked,
                        },
                .skinSsboMapped = &sceneDescriptors.SkinSsboMapped(),
                .maxSkinJoints = VulkanSceneDescriptors::kMaxSkinJoints,
        };
        sceneOpaquePass.Record(commandBuffer, opaqueCtx);
        sceneOpaquePass.RecordTransparent(commandBuffer, opaqueCtx, customDrawPackedTransparent);
    }

    if (sceneParamsValid && frameIndex < sceneDescriptors.DescriptorSetCount()) {
        const VulkanTilemapRecordContext tilemapCtx{
                .scene = &pendingScene,
                .sceneParamsValid = sceneParamsValid,
                .frameIndex = frameIndex,
                .extent = presentSwapchain().extent,
                .vertexBuffer = vertexBuffer,
                .indexBuffer = indexBuffer,
                .quadFirstIndex = spriteQuadFirstIndex,
                .quadIndexCount = spriteQuadIndexCount,
                .descriptorSet = sceneDescriptors.DescriptorSet(frameIndex),
        };
        const VulkanSpriteRecordContext spriteCtx{
                .scene = &pendingScene,
                .sceneParamsValid = sceneParamsValid,
                .frameIndex = frameIndex,
                .extent = presentSwapchain().extent,
                .vertexBuffer = vertexBuffer,
                .indexBuffer = indexBuffer,
                .quadFirstIndex = spriteQuadFirstIndex,
                .quadIndexCount = spriteQuadIndexCount,
                .descriptorSet = sceneDescriptors.DescriptorSet(frameIndex),
        };
        composite2DPass.Record(commandBuffer, tilemapPass, spritePass, tilemapCtx, spriteCtx);
    }
    particlePass.Record(commandBuffer, frameIndex, presentSwapchain().extent, pendingScene, sceneParamsValid);

    vkCmdEndRenderPass(commandBuffer);
```

### 步骤 3 — 把 HDR 转到着色器可读

`vkCmdEndRenderPass` 一结束，Afire 就转换 HDR 颜色图像，供后处理采样。SSAO 和色调映射都依赖这个布局。

*场景之后的 HDR 布局转换*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 330–333)
    vkCmdEndRenderPass(commandBuffer);

    hdrTonemapPass.TransitionColorToShaderRead(commandBuffer, frameIndex);

```

### 步骤 4 — 顺着交换链重建路径走

窗口缩放时，HDR 在飞帧目标和呈现资源一起重建。确认你的引擎在重建场景管线 **之前** 做了等价的一步。

*HDR 目标随交换链一起重建*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 112–119)
    frameCapture.RecreateSwapchainResources(
            physicalDevice(), device(), presentSwapchain().imageFormat, presentSwapchain().extent);

    sceneDepthFormat = VulkanRendererGpu::FindDepthFormat(physicalDevice());
    CreateDepthResources();
    CreateRenderPass();
    screenSpaceEffectsPass.CreateRenderPass(device());
    RecreateHdrFlightTargets();
```

### 步骤 5 — 在 RenderDoc 里核对

抓 **ThreeDDemo**。场景绘制应当对准 **RGBA16F**，交换链图像要到色调映射才被使用。看后处理之前、朝向太阳的像素的 HDR 值，应当超过 1.0。

### 步骤 6 — 让场景管线对准 HDR

`hdrRenderPass` 句柄变化时，重建受光、天空、半透明、瓦片、精灵、粒子管线，流程和第一部分的交换链重建一样。录制时通过 `hdrTonemapPass.Flight(frameIndex).framebuffer` 传入 HDR 帧缓冲句柄。

### 步骤 7 — 测试窗口缩放

反复拖窗口边缘。确认 HDR 尺寸跟着更新，帧继续输出且没有校验错误，宽高比仍然正确。抓截图之前，先挡住缩放过程中的 `OUT_OF_DATE`。

### 步骤 8 — 核对通道清单

列出加上 HDR 之后必须更换渲染通道句柄的每一条通道。漏一条会黑屏，或在绑定管线时得到 `VK_ERROR_INCOMPATIBLE_RENDER_PASS`。

## 5. 和引擎其余部分怎么接

第四到第七部分的场景着色器输出 HDR，并且不钳制。第九部分的阴影把光照调制进同一张缓冲。第十一部分的精灵画在这里，而不是画进交换链。第 2 章的色调映射消费这张图。第 3 章的 SSAO 采样 HDR 颜色，以及同一次通道产生的场景深度。

## 6. 陷阱与调试

- **管线仍对准交换链渲染通道** — HDR 迁移之后黑屏，或出现校验错误。
- **HDR 目标用了 sRGB 格式** — 不适合线性光照；用浮点的 UNORM/SFLOAT。
- **缩放时忘了重建** — HDR 尺寸必须每帧都和交换链一致。
- **每种通道各开一个子通道** — 共享深度没了，粒子可能穿墙。

## 7. 练习

1. 抓一帧 RenderDoc：确认场景通道的颜色格式是 RGBA16F。
2. 列出加上 HDR 之后必须更换渲染通道句柄的每一条通道。
3. 在色调映射之前看 HDR 缓冲，朝向太阳的表面应当出现大于 1.0 的值。
4. 估算显存：每个在飞帧目标在 1080p 和 4K 下，RGBA16F + D32 各占多少。
5. 写下 HDR 颜色附件和深度附件的加载、存储操作。

## 小结

HDR 渲染目标是离屏的浮点颜色加深度。Afire 让所有世界绘制走 VulkanHdrTonemapPass 拥有的一个 HDR 子通道，通道结束后把颜色转到着色器可读，再交给 SSAO 和色调映射采样。

---

下一章：[ACES 色调映射](02-aces-tonemap-chi.md)。
