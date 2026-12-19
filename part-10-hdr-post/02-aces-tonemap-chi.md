# ACES 色调映射

> **跟着做的里程碑：** 很亮的太阳和自发光表面经过色调映射之后，在交换链上仍能看出层次。

**本章你要学会：**

- 做一次从 HDR 纹理到交换链的全屏色调映射。
- 用带曝光乘数的 ACES 胶片近似曲线。
- 为正确的显示输出做 gamma 编码。
- 把色调映射放在 SSAO 之后、屏幕 UI 之前。

## 1. 要解决的问题

HDR 场景颜色远高于 1.0。物理上说得通的太阳项，在线性空间里可以到 5–20。显示器要的是 **显示参考** 的 0–1 信号。没有色调映射，要么高光截成白，要么整幅画面发暗。

**色调映射**压缩动态范围，同时尽量保住色相。**ACES** 是业界起点，美术之后还可以叠 LUT 或在合成里调色。Afire 的 `tonemap.frag` 是一份短而可读的参考：先乘曝光，再套拟合过的 ACES，最后做 gamma 编码。

你要顺着帧图里的 `RecordTonemap` 走一遍，并在自己的引擎里重做这条全屏通道。

### 色调映射在整条渲染管线里的位置

色调映射是 **场景参考 HDR** 和 **显示参考交换链** 之间的桥。在 Afire 的帧图里，它排在全部世界内容以及可选 SSAO 之后：

```text
阴影通道
  → HDR 渲染通道（不透明 + 实例化 + 可选的不透明快照）
  → 水面通道
  → 半透明（`pipelineLitTransparent`，已排序的 `transparentDraws`）
  → 二维合成 + 粒子（仍在 HDR 渲染通道内）
  → 结束 HDR
  → [可选] Scene2D 合成抓取 + VulkanCompositeTonemapBlit 进 UI 图集
  → TransitionColorToShaderRead
  → [可选] SSAO 通道（读 HDR + 深度）
  → RecordTonemap（HDR → 交换链，呈现渲染通道）
  → 屏幕 UI + ImGui（显示空间，不被曝光缩放）
```

**合成 HUD 路径：** 当 `Scene2DCompositeView` 把正交世界画进一张 HDR `RenderTexture` 时，`VulkanScreenUiPass::RecordCompositeRenderTextureBlits` 可以通过 `VulkanCompositeTonemapBlit` 色调映射进 UI 精灵图集——同一套 ACES 着色器，渲染通道目标不同（第十一部分）。

第七部分里做的自发光材质，在色调映射 **之前** 就可以在 HDR 缓冲里超过 1.0。金属上的 PBR 高光同样在线性空间累加。如果跳过 HDR 离屏目标（第十部分第 1 章）、直接画交换链，色调映射就没有真正可压缩的东西，高光会在 1.0 处被截断。

`VulkanHdrTonemapPass::RecordTonemap` 把 HDR 颜色图绑成组合图像采样器，乘上 `resolvedLighting.exposure`，在 `tonemap.frag` 里跑 ACES，再写入 UNORM 交换链颜色。UI 画在后面，控件才不会被曝光缩放。

## 1b. 概念深挖 — 一次绘制，从场景参考到显示参考

### 色调映射是带推送常量的全屏通道，不是 UBO

Afire 的色调映射着色器采样线性 HDR，按曝光缩放，套上 Stephen Hill 拟合的 ACES 曲线，再为 UNORM 交换链做 gamma 编码。没有顶点缓冲：三个角点用裁剪空间位置生成 UV。

```glsl
// shaders/tonemap.frag (lines 16–29)
vec3 acesTonemap(vec3 x) {
    const float a = 2.51;
    const float b = 0.03;
    const float c = 2.43;
    const float d = 0.59;
    const float e = 0.14;
    return clamp((x * (a * x + b)) / (x * (c * x + d) + e), 0.0, 1.0);
}

void main() {
    vec3 hdr = texture(hdrColor, vUv).rgb * max(push.exposure, 1e-4);
    vec3 ldr = acesTonemap(hdr);
    ldr = pow(ldr, vec3(max(push.invGamma, 1e-3)));
    outColor = vec4(ldr, 1.0);
}
```

曝光和 `invGamma` 走推送常量，在 ImGui 里改，不必搅动描述符。

### SSAO 可以喂给色调映射

`ssaoActive` 为真时，渲染器把色调映射的描述符改去采样 SSAO 暂存的 RGBA16F，而不是原始场景 HDR。为假时，色调映射直接绑 HDR 颜色视图。UI 和 ImGui 记在色调映射 **之后**，HUD 颜色留在显示参考空间，不受曝光体积影响。

```text
HDR 场景结束 → [可选] SSAO 合成 → RecordTonemap(曝光) → screenUi → ImGui
```

### 为什么 ACES 比朴素 Reinhard 好

Reinhard 的 `x/(1+x)` 会把很亮的黄和蓝以不同方式洗掉饱和度，天空发粉。ACES 在肩部保住色相：朝向太阳的漫反射（线性大约 5–20）仍能在显示器上看出层次。在 RenderDoc 里核对：色调映射通道对每张交换链图像应当正好是 **一次绘制**。

## 2. 核心概念

### 色调映射管线的形状

色调映射是 **没有深度附件的全屏通道**：

```text
输入：  sampler2D hdrColor   （来自场景或 SSAO 暂存的线性 RGB16F）
输出：  交换链图像            （UNORM，显示参考）
常量：  exposure、invGamma   （推送常量）
```

```text
HDR 纹理
    │
    ▼
色调映射全屏着色器
  · 乘以曝光
  · ACES 曲线
  · gamma 幂
    │
    ▼
交换链
```

Afire 用 `tonemap.vert` 画一条 **两三角形的条带**：三个顶点，UV 来自位置。通道盖满帧缓冲时，交换链的加载操作可以是 `DONT_CARE`。


### 曝光乘数

色调映射之前，先缩放 HDR 线性颜色：

```text
hdrScaled = hdrLinear * exposure
```

曝光是 **线性乘数**，不是 EV。曝光翻倍，辐射亮度翻倍。Afire 传入 CPU 解析得到的 `resolvedLighting.exposure`（全局值加上第 4 章的后处理体积）。室外常见大约 0.4–1.5，取决于太阳强度和画面意图。

曝光在色调映射通道里 **对所有像素一视同仁**，它不代替每盏灯的强度。用它把画面放进胶片曲线好用的那一段，而不必重做灯光能量。


### ACES 拟合曲线

朴素 Reinhard `x / (x + 1)` 会洗掉高光饱和度。**ACES**（学院色彩编码系统）的胶片近似更能保住色相：

```glsl
// Stephen Hill's fit — tonemap.frag
(x * (a*x + b)) / (x * (c*x + d) + e)
// a=2.51, b=0.03, c=2.43, d=0.59, e=0.14
```

```text
输入线性 HDR  ──► ACES ──► 每通道 LDR [0,1]
        10.0              约 0.95
         1.0              约 0.78
         0.1              约 0.12
```

曲线有 **趾部**（暗部细节）、**接近线性的中段** 和 **肩部**（高光滚降）。在朝向太阳的墙上并排对比 Reinhard，能看出色相保留的差别。


### Gamma 编码

色调映射之后做 **显示 gamma**：

```glsl
ldr = pow(ldr, vec3(1.0 / gamma));   // gamma ≈ 2.2
```

交换链格式是 **不带 sRGB 标志的 UNORM** 时，GPU 不会套传输函数，着色器必须自己编码。若交换链是 **`VK_FORMAT_B8G8R8A8_SRGB`**，有的引擎会跳过着色器 gamma。Afire 仍用推送常量 `invGamma`，方便美术调节。

**重复编码**（sRGB 反照率解码 + 色调映射 gamma + sRGB 交换链）会让画面发闷。反照率只在输入时解码 **一次**；显示输出只编码 **一次**。


### 场景之后的顺序

```text
HDR 场景通道
  → TransitionColorToShaderRead
  → （可选）SSAO 合成 → 暂存 RGBA16F
  → RecordTonemap → 交换链
  → 屏幕 UI（色调映射之后）
  → ImGui
```

SSAO 开启时，色调映射采样的是 **已经合成过 SSAO 的** 暂存图，而不是原始场景 HDR。UI 画在色调映射 **之后**，控件留在显示空间，不受曝光体积影响（第 4 章）。


### 全屏通道怎么画

色调映射用顶点索引生成裁剪空间位置，避免顶点缓冲：

```glsl
// tonemap.vert — UV from [-1,1] quad positions
vUv = inPos * 0.5 + 0.5;
gl_Position = vec4(inPos, 0.0, 1.0);
```

描述符集把 `hdrColor` 绑在集合 0、绑定 0。推送常量带曝光和 invGamma，不必每帧搅动 UBO。RenderDoc 里，给定一张交换链图像，色调映射通道应当正好是 **一次绘制**。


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


### ACES 与 Reinhard 的色相

Reinhard 的 `x/(1+x)` 会把很亮的黄和蓝以不同方式去饱和，天空发粉。ACES 拟合曲线（Hill / Naughty Dog）在肩部保住色相，室外 PBR 在 LUT 调色落地之前，这是更好的默认。

在表格里把两条曲线对 R=G=B、输入 0–16 画出来，曝光滑条该扫多宽就有感觉了。


### 曝光与物理灯光

曝光缩放的是 **色调映射的输入**，不是场景通道里太阳的 `lightColor`。美术可以在暗室内把曝光拧高，而不必重平衡方向光强度。光照创作和显示调色因此分开。后处理体积（第 4 章）写入这里消费的 `params.exposure`。


### Gamma 与交换链格式

交换链若是 **sRGB 格式**，有的引擎会跳过着色器 gamma。Afire 仍为 UNORM 目标和美术调节保留 `invGamma` 推送常量。把你的引擎走哪条路写下来。重复 gamma 是 HDR 迁移里很常见的 bug。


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

### 单独的色调映射渲染通道

**概念：** 色调映射管线的形状

**决策：** 单独的色调映射渲染通道

**为什么：** 单独一条对准交换链的通道：关深度测试、关混合、全屏三角形。显示编码和场景光照代码分开。

**在 Afire 里：** `hdrTonemapPass.RecordTonemap` 写入呈现帧缓冲。

### 曝光来自 CPU 的 resolvedLighting.exposure

**概念：** 曝光乘数

**决策：** 曝光来自 CPU 的 resolvedLighting.exposure

**为什么：** 全局光照解析和后处理体积每帧汇成一个浮点数。玩法代码不用碰 Vulkan 就能改曝光。

**在 Afire 里：** 第 362 行的 `RecordTonemap(..., resolvedLighting.exposure)`。

### tonemap.frag 里的 acesTonemap

**概念：** ACES 拟合曲线

**决策：** tonemap.frag 里的 acesTonemap

**为什么：** 曝光相乘之后，对 RGB 每个通道套同一个函数。自定义 LUT 之前，这是业界起点。

**在 Afire 里：** `shaders/tonemap.frag` 第 16–23 行。

### SSAO 可以成为色调映射的输入

**概念：** 场景之后的顺序

**决策：** SSAO 可以成为色调映射的输入

**为什么：** SSAO 开启时，`UpdateTonemapDescriptor` 指向 SSAO 输出视图；否则指向原始 HDR 颜色视图。

**在 Afire 里：** `VulkanRenderer.cpp` 第 334–353 行的 SSAO 分支。

### invGamma 推送常量

**概念：** Gamma 编码

**决策：** invGamma 推送常量

**为什么：** 美术可以调 gamma，不必重编译。UNORM 交换链的典型默认接近 2.2。

**在 Afire 里：** `tonemap.frag` 第 7–12 行的 `TonemapPush` 块。

### 程序化的 tonemap.vert

**概念：** 全屏通道怎么画

**决策：** 程序化的 tonemap.vert

**为什么：** 不必分配顶点缓冲。三个顶点，用显式缓冲配合 `gl_VertexIndex` 式的索引。

**在 Afire 里：** `shaders/tonemap.vert`，UV 来自位置。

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

- `shaders/tonemap.frag`
- `shaders/tonemap.vert`
- `src/afire/render/post/VulkanHdrTonemapPass.cpp`
- `src/afire/render/core/VulkanRenderer.cpp`
- `src/afire/render/lighting/SceneLightingProfile.cpp`

### 步骤 1 — 读 tonemap.frag

顺着这条链：采样 HDR → 乘曝光 → ACES → gamma 幂 → 写入交换链。

*ACES 色调映射与 gamma 编码*

```glsl
// shaders/tonemap.frag (lines 16–30)
vec3 acesTonemap(vec3 x) {
    const float a = 2.51;
    const float b = 0.03;
    const float c = 2.43;
    const float d = 0.59;
    const float e = 0.14;
    return clamp((x * (a * x + b)) / (x * (c * x + d) + e), 0.0, 1.0);
}

void main() {
    vec3 hdr = texture(hdrColor, vUv).rgb * max(push.exposure, 1e-4);
    vec3 ldr = acesTonemap(hdr);
    ldr = pow(ldr, vec3(max(push.invGamma, 1e-3)));
    outColor = vec4(ldr, 1.0);
}
```

### 步骤 2 — 读 tonemap.vert

全屏通道用裁剪空间角点位置生成 UV，不需要网格资源。

*程序化全屏 UV*

```glsl
// shaders/tonemap.vert (lines 1–10)
#version 450

layout(location = 0) in vec2 inPos;

layout(location = 0) out vec2 vUv;

void main() {
    vUv = inPos * 0.5 + 0.5;
    gl_Position = vec4(inPos, 0.0, 1.0);
}
```

### 步骤 3 — 找到 RecordTonemap 的调用点

色调映射记在可选 SSAO 之后、屏幕 UI 和 ImGui 之前。注意呈现渲染通道句柄来自 `presentRenderPass`，不是 HDR。

*SSAO 分支，以及带曝光的色调映射录制*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 334–362)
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

    hdrTonemapPass.RecordTonemap(
            commandBuffer,
            imageIndex,
            frameIndex,
            presentRenderPass.vkPass,
            presentSwapchain().extent,
            presentationFramebuffers,
            resolvedLighting.exposure);
```

### 步骤 4 — 建色调映射管线

管线对着 **呈现渲染通道** 创建，不要深度附件。片元着色器采样 `hdrColor`；推送常量大小按 `TonemapPush`。呈现通道句柄变化时，把重建加进交换链重建路径。

### 步骤 5 — 接上曝光来源

`resolvedLighting.exposure` 传进 `RecordTonemap`，第 4 章再接到后处理体积。摄像机穿过体积边界时把曝光打到日志里。

### 步骤 6 — 调室外场景

在 **ThreeDDemo** 或 **TerrainDemo** 里走一走，把曝光调到天空和地面都有层次、又没有一层灰雾。曝光 0.5 和 1.5 各截一张 ACES 前后的图。

### 步骤 7 — 对比色调映射曲线

在表格里画出 ACES 和 Reinhard `x/(1+x)`，输入取 0–10。RenderDoc：色调映射通道每帧应当正好 **一次绘制调用**。

### 步骤 8 — 核对 UI 顺序

确认屏幕 UI 和 ImGui 记在色调映射 **之后**，UI 颜色不应被曝光缩放。如果 UI 发灰，查它是不是误画进了 HDR 通道。

## 5. 和引擎其余部分怎么接

色调映射排在可选 SSAO（第 3 章）之后。第十一部分的屏幕 UI 画在色调映射 **之后**。第八部分粒子的 HDR 值，到这里才在显示器上看得见。第九部分的阴影对比应在 HDR 里调，**在** 色调映射把痤疮藏起来之前。


第三部分的 std140 UBO 规则管着级联数组。第八部分的粒子通常不接收阴影。阴影和 HDR 通道稳定之前，校验层应保持打开。

## 6. 陷阱与调试

- **双重 sRGB** — 反照率只解码一次，显示只编码一次。
- **对已经是线性的反照率再做色调映射、却没先解码** — 颜色发闷，或对比过强。
- **UV 的 Y 翻转反了** — 色调映射上下颠倒；对齐 Vulkan 视口约定。
- **色调映射排在 SSAO 之前** — 环境变暗发生在错误的空间。

- **跳过 RenderDoc 的通道顺序检查** — 真正的问题是通道先后，却会在矩阵 bug 上耗掉几小时。
- **级联矩阵上传时转置了** — 摄像机横移时阴影会横向滑动。

## 7. 练习

1. 加一个曝光滑条，为室内、室外、日落各找一组数值。
2. 在 RenderDoc 里确认色调映射通道正好一次绘制调用。
3. 在自发光几何上并排截 ACES 和 Reinhard。
4. 画出输入 0–16 的 ACES 输出，标出肩部滚降区间。
5. 确认 UI 画在色调映射之后，并且不被曝光缩放。

## 小结

ACES 色调映射是一条全屏通道：采样 HDR，乘上曝光，套胶片曲线，再编码给显示器。Afire 把它记在 SSAO 之后、UI 之前，每帧传入解析后的光照曝光。

---

下一章：[屏幕空间环境光遮蔽](03-ssao-chi.md)。
