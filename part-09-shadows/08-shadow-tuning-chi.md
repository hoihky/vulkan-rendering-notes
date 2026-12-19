# 偏移与瑕疵

> **跟着做的里程碑：** 默认摄像机角度下，平地没有痤疮，角色的脚没有彼得潘（阴影脱离接触）。

**你将学到：**

- 诊断阴影痤疮、彼得潘和级联接缝。
- 调节常数、斜率缩放，以及逐级联的偏移参数。
- 数学到了限度时，用内容侧的实用修法。

## 1. 我们要解决的问题

阴影贴图把连续几何离散成纹素。**痤疮**和**彼得潘**来自深度精度和纹素量化。分割或偏移不一致时，级联边界上出现**接缝**。

调节一半是数学，一半是美术。你需要一套系统的调试流程：ImGui 滑条和伪彩色模式。

## 1b. 概念深挖——scene.frag 里 shadowParams 的偏移

### 比较之前的斜率缩放深度偏移

```glsl
// shaders/scene.frag — sampleSunShadowAtCascade (lines 160–163)
float g = sunGracing;  // grazing angle factor from N·L
float depthBias = max(ubo.shadowParams.x, 1e-5) * (1.0 + 6.25 * g);
depthBias += ubo.shadowParams.y * 0.22 * g;
float refZ = clamp(proj.z - depthBias, 0.0, 1.0);
```

| UBO 字段 | 作用 |
|-----------|------|
| `shadowParams.x` | 常数偏移——修平地上的痤疮 |
| `shadowParams.y` | 斜率缩放偏移——随掠射角放大 |
| `shadowParams.z` | 纹素尺寸（1/分辨率）——PCF 核步长 |
| `shadowParams.w` | 总开关（>0.5 = 阴影开） |

比较之前从接收体深度减去偏移，把测试点略微推向光源。自阴影痤疮消失，阴影贴图本身不动。

### 掠射太阳角时半影变宽

```glsl
float penumbraScale = clamp(1.0 + 2.75 * g, 1.0, 2.85);
float sh = sampleSunShadowPcf(shadowMap, uv, refZ, texel, penumbraScale, rot01);
return pow(clamp(sh, 0.0, 1.0), 1.08);
```

太阳高度低（`g` 大）时 PCF 核变大。黎明 / 黄昏的终结线更软。最后的 `pow(..., 1.08)` 略微压暗半影，增加视觉对比。

### 彼得潘与痤疮的取舍

加大 `shadowParams.x/y` 能减少痤疮，但会把阴影从接触点抬起来（彼得潘）。Afire 把级联投影吸附到纹素网格（`ComputeWorldToShadowClip`），减少另一处闪烁来源。先在 RenderDoc 里确认级联包围稳定，**然后再**调偏移。

### 远裁剪处的距离淡出

```glsl
// scene.frag (lines 521–524)
float fadeStart = shadowFadeEnd * clamp(ubo.timeGlobal.y, 0.5, 0.98);
float fade = smoothstep(fadeStart, shadowFadeEnd, distCam);
```

阴影在远平面附近淡出，那里级联分辨率最低。块状的远处阴影被藏起来，不必再加级联。

## 2. 核心概念

### 阴影痤疮

表面点采样的纹素，因表面倾斜，存下的深度略近一点，于是错误地自阴影。比较之前用**接收偏移**来修。

### 彼得潘

偏移太大，比较总是通过，阴影从接触处**脱离**。减小偏移，或用法线偏移。

### 级联接缝

相邻级联用不同的纹素网格，分割处强度跳变。让分割略微重叠，或混合级联（进阶）。

### 管线偏移与着色器偏移

Vulkan 管线深度偏移（`depthBiasConstantFactor`、`depthBiasSlopeFactor`）补充着色器侧偏移。两边都猛加，不要。

### 跟着做的核对清单

每个里程碑之后、加功能之前，核对四项契约：

| 检查 | 工具 | 通过标准 |
|-------|------|---------------|
| 数据布局 | RenderDoc | 推送常量 / UBO 字节对齐着色器结构 |
| 通道顺序 | RenderDoc 事件列表 | 依赖在消费者之前 |
| 格式 | 纹理查看器 | 文档所说的 D32 / RGBA16F |
| 画面 | 跑演示 | 没有游动、痤疮，或全黑通道 |

输出和 Afire 不一致时，对 **数据路径**（结构字段、矩阵乘法顺序、绑定下标），不要只对 Vulkan 对象名。校验层的 VUID 字符串指向规范里被违反的那条契约。

### 矩阵与空间约定

Afire 的 GLSL `mat4` 是**列主序**，对齐 C++ 的 `Matrix4` 存储。世界到阴影的变换这样用：

```text
clip = worldToShadowClip * vec4(P_world, 1)
```

偏移用的法线是世界空间的 **N** 和光方向 **L** 点积，不是切线空间。Afire 的级联选择用 `length(vWorldPos - cameraPos)` 的**摄像机距离**，不用裁剪空间 Z。摄像机倾斜时，分割阈值仍然直观。

移植级联数学时，把你引擎的手性（Y 朝上、Z 朝前）写在 Afire 旁边。转置乘法会表现为阴影朝摄像机运动的反方向滑。

### 痤疮与彼得潘的取舍

**痤疮**：接收体的 `refZ` 比贴图纹素上的真实表面深度略大，出现假阴影。修法：加大偏移。**彼得潘**：偏移大到比较总是通过，阴影脱离接触。在平地（痤疮）和角色的脚（彼得潘）上同时调。

Afire 的方向光偏移：

```glsl
depthBias = max(shadowParams.x, 1e-5) * (1.0 + 6.25 * gracing)
depthBias += shadowParams.y * 0.22 * gracing
```

其中 `gracing = 1 - dot(N, L)`。

### 管线偏移与着色器偏移

阴影**通道**管线上的 Vulkan `depthBiasConstantFactor` / `depthBiasSlopeFactor` 在光栅化时挪动投射体深度。场景着色器里的接收偏移挪动比较参考。**两边都用大值**会把阴影分得过开。每个项目选一个主旋钮，并写下来。

### 级联接缝调节

相邻级联用不同纹素网格，分割处强度跳变。缓解：分割重叠、`blendSunShadowCascades`、逐级联偏移缩放，或在把偏移拉到极端之前先提高近级联分辨率。TerrainDemo 很快露出接缝。在室外调，不要只在测试立方体上调。

### RenderDoc 阴影调试流程

用打开阴影的 **ThreeDDemo** 抓一帧。在事件浏览器里展开方向光阴影通道，确认投射体的索引绘制。选一次阴影绘制，核对 `lightViewProj` 的推送常量字节是否和同一级联下标上传到 UBO 的矩阵一致。

切到 HDR 场景通道，选一次不透明绘制。片元着色器输入应显示 UBO 里的 `worldToShadowClip` 数组。绑定 3 的纹理查看器应显示深度图集格子，不是清除后的白。

常见误导：投射体根本没画（阴影通道是空的）却去调 PCF；投影反了（整张阴影贴图在滑）却去调偏移。先确认**通道顺序**和**阴影通道非空**，再看着色器数学。

### 内存与带宽预算

2048² D32 的方向光 CSM 图集，每个飞行目标大约 16 MB。四块 512² 的聚光瓦片再加上两张点光立方体面，点状光内存叠在上面。预算：

```text
bytes ≈ width * height * 4 (D32) * cascades_or_faces * framesInFlight
```

PCF 采样开销随场景分辨率 × 核抽头 × 级联混合带增长。Afire 的 5×5 方向光 PCF 加级联混合，最坏情况每个像素大约多 25–50 次深度取样。上移动端之前先剖析。

降成本：只降低远级联的图集分辨率（需要拆开图集尺寸）、减少点状光阴影槽，或在远处 LOD 材质上用更小的 PCF 核。

### ImGui 调节流程

开发期间把 `shadowParams.x`（常数）、`.y`（斜率）、`.z`（纹素尺寸）、`.w`（开关）露给 ImGui。在 **TerrainDemo** 平地和 **ThreeDDemo** 角色的脚上同时调。按配置（室外 / 室内）把值存进配置 JSON，QA 才能复现。

### 16 位与 32 位阴影深度

D16_UNORM 阴影贴图的深度台阶会成带。调偏移时平地上出现阶梯。Afire 的方向光和点状光用 D32。移植到内存紧张的目标时，预期偏移调节会更久，PCF 噪声更多。

在同一地板法线上比较 D16 和 D32 抓帧。为你的平台矩阵记下质量取舍。

### 内容侧修法

数学到了限度：把接触几何抬高 1–2 毫米，提高近级联分辨率，用混合比例加一点分割重叠，只在主角资源上用接触硬阴影。偏移单独修不了远级联上 0.5 米的纹素脚印。必须改分辨率或级联数量。

### 方向光与点状光的偏移表

分开维护调好的常数：

| 路径 | 掠射乘数 | 说明 |
|------|-------------------|-------|
| 方向光 5×5 | 6.25 × 加 0.22 斜率 | scene.frag |
| 聚光 3×3 | 4.0 × 加 0.18 斜率 | punctual_shadows.glsl |
| 点光 3×3 | 3.5 × 加 0.15 斜率 | 立方体面透视 |

把方向光的值抄到聚光上，手电筒锥上会出现彼得潘。每条路径在代表性几何上单独调。

### 逐级联的偏移缩放

选定级联下标之后可以乘一个可选乘数。远级联每个纹素盖更多世界单位。级联 2–3 略微加大偏移，压住远处地形的痤疮，又不让接触细节重要的近级联偏移过大。近级联验证通过之后，再从 `bias *= 1.0 + 0.15 * float(cascade)` 开始实现。

### 色调映射之前在 HDR 里调节

在第 10 部分色调映射之前，在 **HDR 线性地板**上验证偏移。低对比色调映射会藏住痤疮，曝光一变又回来。在平地上抓 RenderDoc 的 HDR 缓冲：ACES 压动态范围之前，太阳阴影终结线应是平滑渐变，没有斑点噪声。

把最终的 `shadowParams` 写进引擎配置，按光照配置 JSON，和曝光默认值放在一起。

### 截图文档包

出货三张标好的截图和最终偏移：(1) 零偏移时地板上的痤疮，(2) 调好的中性结果，(3) 偏移过大时脚上的彼得潘。附上 `shadowParams` 的 vec4 值。以后美术在新地形上报告回归，工程师回退坏调节会比从头再推快。

### 法线偏移的替代

有些引擎在光空间里沿**表面法线**偏移，而不是深度斜率：`posOffset = N * normalOffsetScale`。Afire 在比较里用深度偏移（`refZ - depthBias`），掠射来自 `N·L`。如果斜率偏移很高时平地上彼得潘仍在，试着减小斜率项，并在光变换之前于世界空间加一点法线偏移。若采用混合做法，写下来。

### CSM 分割重叠调节

把偏移拉满之前，先在光照配置里加大 `cascadeBlendFraction`。重叠藏住分辨率不连续，这是偏移单独修不了的。在 TerrainDemo 上向前走时，用米记下分割距离和混合宽度。按场景尺度，目标大约 0.5–2 米的混合带。

### 校验层同步

激进的偏移实验之后，看校验有没有深度比较超出范围。refZ 夹到 [0,1] 会把 bug 藏到边界像素闪烁才暴露。在场景调试模式里临时把 refZ 和 mapZ 的差可视化成热图。

### 演算例子

### 系统的偏移调节时段（30 分钟）

| 分钟 | 动作 |
|--------|--------|
| 0–5 | 零偏移截图，标出痤疮区域 |
| 5–15 | 加大常数偏移，直到地板干净 |
| 15–22 | 加斜率项；修掠射台阶边缘 |
| 22–27 | 走过 TerrainDemo 的分割，记下接缝像素 |
| 27–30 | 把最终 vec4 记进 engine.ini |

手电筒聚光单独再做一遍。不要复用方向光的数字。记下环境：室内还是室外配置名。

### 按配置区分的 shadowParams

室外、室内和电影配置存在 JSON 里。从 SceneLightingProfile 加载光照配置时在运行时切换。TerrainDemo 和 ThreeDDemo 可以用不同默认值。没有目视核对，不要在演示之间复制偏移 vec4。

### 小结检查点

里程碑：默认 ThreeDDemo 摄像机下，平地没有痤疮，角色的脚没有彼得潘。把最终 shadowParams vec4 写进引擎配置。

### 引擎移植说明

开发期间把 ImGui 滑条接到 ubo.shadowParams，然后把调好的值烘焙进光照配置预设，给出货版本用。出货时不要依赖调试 UI，同时把美术调过的常数留在数据文件里。

### 收尾说明

关掉阴影调节工单时，往引擎 wiki 加一对前后截图。以后的回归对照已知良好的画面。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 在哪里用它。

### 斜率缩放的着色器偏移

**概念：** 阴影痤疮

**决定：** 斜率缩放的着色器偏移

**原因：** 按 `1 - dot(N,L)` 缩放偏移，掠射表面偏移更多，平地又不会过度。

**Afire 中：** `sampleSpotShadowAtSlot` 和方向光辅助函数里的 `gracing` 项。

### 可用 ImGui 调节的 shadowParams

**概念：** 彼得潘

**决定：** 可用 ImGui 调节的 shadowParams

**原因：** 把常数和斜率放进 UBO，开发期间现场调节。

**Afire 中：** 场景和点状光 include 里的 `ubo.shadowParams`。

### 逐级联偏移缩放

**概念：** 级联接缝

**决定：** 逐级联偏移缩放

**原因：** 远级联每个纹素盖更多世界空间。按级联下标混合去乘偏移。

**Afire 中：** 选定级联之后，scene.frag 里的可选乘数。

### 选一个主旋钮

**概念：** 管线偏移与着色器偏移

**决定：** 选一个主旋钮

**原因：** Afire 倾向对接收体用着色器偏移；阴影通道管线偏移对投射体是可选的。

**Afire 中：** 写下你的引擎用哪条路径，并坚持。

### 调试先上 RenderDoc

**概念：** 跟着做的核对清单

**决定：** 调试先上 RenderDoc

**原因：** 改分割、偏移或 HDR 顺序之前，先从 ThreeDDemo 抓一帧已知良好的画面。每个里程碑对照通道列表和绑定的描述符做回归。

**Afire 中：** 演示 README 的抓帧说明；对照 Afire 的参考抓帧。

### 级联数学里的跟踪注释

**概念：** 矩阵与空间约定

**决定：** 级联数学里的跟踪注释

**原因：** Afire 在源码注释里记录 CPU→GPU 的阴影路径。约定变了，移植里对应的注释也要更新。

**Afire 中：** `VulkanDirectionalShadowCascadeMath.cpp` 第 13–20 行的管线跟踪。

## 4. 实现走读

按顺序做这些步骤。全书都在扩展同一套小引擎；Afire 是你可以构建、运行、对照差异的参考实现。

### 本章涉及的 Afire 文件

- `shaders/punctual_shadows.glsl`
- `shaders/scene.frag`
- `include/afire/engine/SceneRenderParams.hpp`

### 步骤 1——零偏移基线

把偏移设为 0。观察掠射太阳下地板上的痤疮。截图做前后对比。

### 步骤 2——读 Afire 的聚光偏移公式

注意常数下限、掠射乘数，以及第二项斜率。

*斜率缩放的点状光偏移*

```glsl
// shaders/punctual_shadows.glsl (lines 66–72)
    float gracing = 1.0 - clamp(dot(N, L), 0.0, 1.0);
    float depthBias = max(ubo.shadowParams.x, 1e-5) * (1.0 + 4.0 * gracing);
    depthBias += ubo.shadowParams.y * 0.18 * gracing;
    float refZ = clamp(proj.z - depthBias, 0.0, 1.0);
    vec2 texel = vec2(1.0 / 512.0);
    float rot01 = shadowPcfRotation01(gl_FragCoord.xy);
    return samplePunctualShadowPcf3(spotShadowMap, uv, refZ, texel, rot01);
```

### 步骤 3——逐步加常数偏移

小步加大，直到测试地板上的痤疮消失。同时看角色脚上的彼得潘。

### 步骤 4——给方向光加斜率项

把同一套掠射概念用到 `scene.frag` 的方向光 PCF。

### 步骤 5——逐级联调节

远级联可能需要更大的偏移。选定级联下标之后再缩放。

### 步骤 6——内容修法

追逐极端偏移之前，先提高近级联分辨率。边缘情况在创作时把地板网格抬高 1–2 毫米。在色调映射藏住对比问题之前，于 **HDR 线性空间**里调。

### 步骤 7——记下最终值

按项目记录方向光、聚光和点光路径的 `shadowParams`。透视缩短让它们不同。

### 步骤 9——读 scene.frag 里的方向光偏移

5×5 PCF 之前的斜率缩放偏移，是方向光的主调节旋钮。

*方向光深度偏移和 PCF 调用*

```glsl
// shaders/scene.frag (lines 156–164)
    float g = sunGracing;
    float depthBias = max(ubo.shadowParams.x, 1e-5) * (1.0 + 6.25 * g);
    depthBias += ubo.shadowParams.y * 0.22 * g;
    float refZ = clamp(proj.z - depthBias, 0.0, 1.0);
    vec2 texel = vec2(ubo.shadowParams.z);
    float penumbraScale = clamp(1.0 + 2.75 * g, 1.0, 2.85);
    float rot01 = shadowPcfRotation01(gl_FragCoord.xy);
    float sh = sampleSunShadowPcf(shadowMap, uv, refZ, texel, penumbraScale, rot01);
    return pow(clamp(sh, 0.0, 1.0), 1.08);
```

## 5. 与引擎其余部分如何衔接

偏移和 **PCF 核大小**（第 4 章）以及 **CSM 分割**（第 2 章）互相影响。**第十部分**色调映射会藏住对比问题。先在 HDR 线性空间里调阴影。

**第三部分**的 std140 UBO 规则管着级联数组。**第八部分**的粒子通常不接收阴影。阴影和 HDR 通道稳定之前，校验层应保持打开。

## 6. 陷阱与调试

- **CSM 和聚光用不同偏移**——按光的类型分开参数。
- **绕序加偏移**——把偏移拉满之前先修剔除。
- **16 位阴影格式**——会成带；调节时优先 D32。
- **跳过 RenderDoc 的通道顺序检查**——真正的问题是通道顺序，却在矩阵 bug 上耗掉几小时。
- **级联矩阵上传被转置**——摄像机侧移时阴影水平滑动。

## 7. 练习

1. 并排截痤疮、调好、以及偏移过大（彼得潘）三张图。
2. 在 TerrainDemo 里找级联接缝；试 5% 的分割重叠。
3. 在表格里画出你的斜率公式：偏移相对 dot(N,L)。
4. 若有 TimeOfDayDemo，现场调 `shadowParams.x` / `.y`。
5. 写下管线深度偏移和着色器偏移。Afire 的方向光用哪一种。

## 小结

阴影瑕疵来自深度精度和级联离散。把常数偏移和斜率偏移、可选的管线深度偏移，以及逐级联调节合在一起。色调映射之前在 HDR 里验证。

---

继续阅读 [第 10 部分——HDR 与后处理](../part-10-hdr-post/index-chi.md)。
