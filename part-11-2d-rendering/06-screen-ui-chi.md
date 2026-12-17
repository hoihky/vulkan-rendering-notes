# 屏幕 UI

> **跟着做的里程碑：** 窗口缩放之后，HUD 血条仍锚在角落；RenderDoc 里 UI 通道出现在色调映射之后。

**本章你要学会：**

- 在色调映射之后、于呈现通道里画屏幕空间矩形和文字。
- 用帧缓冲像素坐标和 paintOrder 做叠放。
- 通过 VulkanScreenUiClip 用剪裁矩形裁滚动区域。

## 1. 要解决的问题

HUD 和菜单 **不是** 世界几何。摄像机移动时它们必须钉在屏幕上，使用色调映射之后的 **显示参考** 颜色，并且要能高效成批。Spark 的 `VulkanScreenUiPass` 把正交四边形和文字录进交换链渲染通道，和 HDR 世界精灵分开。

里程碑：色调映射之后一块 50% alpha 的全屏变暗叠层，加上锚在角落的血条。Retina 显示器上窗口缩放之后，血条仍然在角落。

## 1b. 概念深挖 — 色调映射之后的显示参考 UI

### 屏幕空间用帧缓冲像素，不用 viewProj

HUD 矩形住在 `SceneRenderParams` 上的 `ScreenRectDraw` 和 `ScreenTextDraw` 里，由玩法准备阶段发出，绝不来自 Vulkan 代码。`VulkanScreenUiPass` 用交换链像素宽高建正交投影；Y 向下增大：

```text
世界精灵：model × viewProj → HDR 通道（摄像机动 → 精灵动）
屏幕 UI：像素矩形 → 正交 NDC → 交换链呈现通道（摄像机动 → HUD 不动）
```

把屏幕像素坐标塞进世界 `model` 矩阵，三维混合场景里摄像机一拉近就会坏。

### 录制顺序：先色调映射，再 screenUi，再 ImGui

UI 颜色按显示器的 0–1 来做，不是线性 HDR 辐射亮度。画在色调映射之前，控件会跟着曝光滑条走。发行用的 HUD 不该这样：

```text
HDR 场景 → SSAO（可选）→ RecordTonemap → screenUi.Record → RecordImGuiDrawData
```

Spark 把两条 UI 路径都录在对准交换链 UNORM 的 **呈现渲染通道** 里，不是 `hdrRenderPass`。

### 用 paintOrder 和剪裁做叠放

多个矩形在录制前按 `paintOrder` 排序。`VulkanScreenUiClip` 给滚动面板加剪裁区域，和矩形、文字在同一条命令缓冲里，不必每个控件一条渲染通道。角落锚点在 Retina 上用 `GetFramebufferSize`，不要用窗口客户区尺寸。

## 2. 核心概念

### 屏幕空间与世界空间

**屏幕 UI**（HUD、菜单、血条、对话）住在 **帧缓冲像素坐标** 里，Y 向下增大，与世界摄像机视场或正交世界缩放无关。Spark 把绘制存在 `SceneRenderParams` 上的 `ScreenRectDraw`、`ScreenSpriteDraw` 和 `ScreenTextDraw` 里，都在玩法或渲染准备阶段发出，绝不来自 Vulkan 代码。

世界精灵（第 1 章）乘 `viewProj`，并尊重场景深度。屏幕矩形乘 `VulkanScreenUiPass::Record` 内部用交换链像素宽高建的 **正交 UI 投影**。把两种空间混在一个着色器里，是常见的入门错误：画在 HDR 通道里的 HUD 四边形会在摄像机缩放时跟着变大。

ScreenRectDraw 用左上原点、Y 向下，和有些 UI 框架相反。移植 Dear ImGui 布局数学时要转换。世界精灵用 viewProj。不要把屏幕像素坐标赋给模型矩阵。

屏幕 UI 用 **像素坐标**，锚在帧缓冲角落，不是世界变换。血条在 (16, 16) 时，混合演示里摄像机绕地形转，它仍然不动。世界精灵随 viewProj 移动；屏幕矩形在屏幕 UI 顶点着色器里乘帧缓冲尺寸的倒数，放到 NDC。把 HUD 实体挂到玩家变换上，两种空间就混了，三维场景里会坏。HUD 应接到屏幕空间提交。Retina 上的 DPI 缩放，布局要用 `GetFramebufferSize`，不能只用窗口客户区尺寸。

手机刘海的安全区，在把锚点矩形换算时作为 **内边距偏移**。Spark 的桌面演示跳过了这一点，你的移植应扩展布局辅助。屏幕空间 Y 向下、世界空间 Y 向上，从 UI 设计工具抄矩形时经常把朝向搞反。导入到引擎约定时翻转一次 Y。开发期给 HUD 矩形画一像素边框，早点抓住 Retina 缩放差一像素的错误。


### 色调映射之后的呈现通道

显示参考 UI 画在色调映射 **之后**，进入交换链渲染通道：

```text
HDR 场景 → SSAO 或泛光（可选）→ 色调映射 → screenUi → ImGui
```

UI 颜色按给显示器看的 0–1、接近 sRGB 的值来做，不是线性 HDR 辐射亮度。色调映射之后一块白色 HUD 矩形 `{1,1,1}` 看起来是对的；同样的值放进 HDR 场景通道，曝光一变就几乎保不住。Spark 在呈现目标上、`vkCmdEndRenderPass` 之前，先录 `screenUi.Record`，再录 `RecordImGuiDrawData`（`VulkanRenderer.cpp` 第 355–371 行）。

色调映射写入交换链图像，screenUi 把同一张图像当渲染目标。UI 颜色按 0–1 的显示参考来做，不是 HDR 线性。曝光滑条不影响色调映射之后画的 UI。

显示参考 UI 画在色调映射 **之后**，这样 `#FFFFFF` 的文字在屏幕上就是白的，与 HDR 曝光无关。色调映射之前画 UI，控件会跟着曝光滑条走。调试叠层有时想要这个，发行 HUD 不要。`VulkanScreenUiPass` 直接对准交换链格式，若配置了，混合会考虑 sRGB。Alpha 预乘策略必须和精灵管线一致，否则视频抓取里边缘会发暗。录制顺序是色调映射、screenUi、ImGui，调试面板才画在 HUD 上面。

交换链色彩空间可能是非线性 sRGB。在 Photoshop 里按 sRGB 做的 UI 色调，不必在着色器里再手动做 gamma 幂，看起来就是对的。UI 在色调映射之后时，HDR 场景曝光变化不影响 HUD 对比。亮泛光时刻血条仍然可读，这是有意的。抓交换链图像的视频 API 会自动带上 UI。营销用的关卡镜头，用第十部分的抓取标志把 UI 去掉。


### 绘制类型与绘制顺序

三条 UI 绘制流分开成批，但共用 **paintOrder** 来交错：

| 类型 | 结构体 | 典型用途 |
|------|--------|-------------|
| 纯色或渐变矩形 | `ScreenRectDraw` | 面板、变暗叠层、血条填充 |
| 带纹理四边形 | `ScreenSpriteDraw` | 图标、九宫格边框 |
| 文字 | `ScreenTextDraw` | 帧率计数、对话 |

UI 元素发出时 `paintOrder` 单调增加，矩形和文字并成正确的叠放。存在多个桶（`screenRects`、`screenOverlayRects`、`screenLateRects`），玩法 HUD、暂停叠层和提示可以各自清空，不必每帧重建整棵树。

screenLateRects 画在普通矩形之后。提示和光标用这个晚桶。paintOrder 把矩形和文字在每个桶里并成一条排好的序列。

`ScreenRectDraw`、文字绘制和九宫格面板共用一个 **paintOrder** 整数，像精灵一样稳定排序。较小的 paintOrder 先画；在 UI 通道内，较大的画在上面。混合模式为菜单上的发光效果选择 alpha 或加法。剪裁矩形实现滚动视图，录制时按绘制批次设置剪裁。把共享纹理和混合的连续矩形成批，减少管线绑定。文字通常按同一通道对象里的字体图集纹理成批。

九宫格面板把一个逻辑矩形展开成九个四边形，共享纹理。在 CPU 上展开成多条带子 UV 的 ScreenRectDraw。文字和矩形交错在一个按 paintOrder 排好的下标数组里。连续条目共享字体图集时，稳定排序保住成批机会。菜单上的加法 UI 发光用和精灵一样的单独混合管线槽。不要把 alpha 混合管线复用给加法 HUD 效果。


### 剪裁

滚动列表和嵌套面板在 `ScreenRectDraw` 上设置 `clipEnabled` 和像素矩形。`VulkanScreenUiClip` 把剪裁矩形和帧缓冲范围求交，再对受影响的绘制批次发出 `vkCmdSetScissor`。连续绘制共享同一剪裁区域时成批，减少剪裁状态切换。

UI 的深度测试是 **关的**。Z 顺序完全靠绘制顺序和桶的先后。忘了关深度，HUD 三角形会对着被清除的深度缓冲失败，或者错误地共享附件时对上残留的场景深度。

clipEnabled 把剪裁矩形和帧缓冲求交。面积为零的剪裁跳过绘制。剪裁矩形不变时，连续绘制共享剪裁状态。这是 RecordSolidRects 里的成批优化。

剪裁矩形在帧缓冲空间裁 **片元输出**，不是在 NDC。用当前视口尺寸把布局矩形换算过去。嵌套剪裁求交；Spark 在立即模式 UI 辅助的子布局期间应用内层剪裁。滚动列表若用保留的矩形池，每帧更新剪裁偏移，不必重建顶点数据。剪裁超出帧缓冲时校验层会警告。窗口缩放事件上要钳制。分辨率变化后 HUD 元素看起来被截断时，抓帧工具应记下剪裁状态。

滚动视图每帧按布局更新剪裁。动态缩放之后剪裁是旧的，会把整块面板裁掉。嵌套菜单把父剪裁和子剪裁求交。交集为空时应整段跳过绘制，而不是设置无效剪裁。Vulkan 剪裁的 Y 原点在帧缓冲坐标的左上，和 Spark 屏幕 UI 的约定一致。从 D3D 移植时，对照你的窗口库文档核对。


### 字体图集与文字成批

文字绘制引用 `SceneRenderParams::uiFont`，一张烘焙好的字形图集，上传一次（或字体变化时再传）。`VulkanScreenUiPass` 在图集脏时录下字体上传命令，再把字形四边形批成实例化绘制，和世界精灵类似，但是像素空间。

平台跳跃演示通过 `Platformer2D::HealthHud` 把血量 HUD 推进快照数组里的矩形和文字。Retina 显示器要用 `GetFramebufferSize` 的 **帧缓冲尺寸**，不是窗口逻辑像素。对不上时，点击目标和角落锚点都会偏。

uiFont 为空时会静默跳过文字绘制。像 TilemapShowcase 的 TextOverlayComponent 那样，在演示 Load 里挂上字体。字形四边形在像素正交里批成实例化绘制。

文字渲染上传一次 **字形图集**，再在提交期间按每次字符串运行实例化四边形。字距表在 CPU 上；GPU 看到的是最终摆好的矩形。动态字符串（分数计数）每帧重建矩形数组。静态标签把宽度缓存起来。字体 SDF 扩展不在 Spark 基线里，但会复用同一套屏幕 UI 通道挂钩。图集采样用 alpha 通道当字形覆盖；单色字体的 RGB 可以是纯白，再用绘制上的色调乘数。

每帧变化的动态分数文字会重建字形四边形。关卡标题这类静态标签把字符串宽度缓存起来。DPI 变化时重建字体图集，必须同时让 GPU 纹理和 CPU 字形度量失效。挂上窗口系统的帧缓冲缩放回调。缺字形时退成豆腐方块，表示码点不在图集范围内。在工具管线的图集构建步骤里扩展。


### 保留布局与立即模式

Spark 用 **保留的** 屏幕绘制，每帧由 `TextOverlayComponent` 和演示 HUD 辅助这类组件重建，不是 Dear ImGui（第 7 章）。游戏 UI 活到发行构建；ImGui 是开发者叠层。你的引擎以后可以加 `UiCanvas` 树。Spark 的扁平数组证明了渲染器边界：玩法推结构体，通道排序并录制。

HealthHud 每帧镜像 HealthComponent。表现和模拟分开。游戏发行用 screenUi；ImGui 用宏剥掉。

Spark 的玩法演示每帧用简单布局函数推 **ScreenRectDraw** 数组。保留的控件树是可选的糖。立即布局在提交时按锚点枚举（左上、右下）算位置。复杂菜单适合保留模式；调试叠层适合立即模式。每个项目层选一种风格，避免双重布局的 bug。Platformer2DHealthHud 演示了不用 Dear ImGui 的最小立即锚点。工具 UI 和第 7 章对照。

Platformer2DHealthHud 每次提交按帧缓冲尺寸重算锚点矩形。简单 HUD 不必保留控件树节点，这个模式就够。复杂的 RPG 背包可能值得带脏标志的保留布局。Spark 的教学路径保持立即模式，便于看清。若调试面板要盖住一切，同一通道里把 ImGui 调试面板和屏幕 UI HUD 混在一起时，paintOrder 要高于玩法 HUD。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 落在哪里。

### 单独的 Screen*Draw 结构体

**概念：** 屏幕空间与世界空间

**决策：** 单独的 Screen*Draw 结构体

**为什么：** 类型系统防止把像素坐标误赋给世界精灵的模型矩阵。

**在 Spark 里：** `SceneRenderParams.hpp` 第 230–275 行。

### 色调映射之后的 VulkanScreenUiPass

**概念：** 色调映射之后的呈现通道

**决策：** 色调映射之后的 VulkanScreenUiPass

**为什么：** 显示色彩空间正确，也避免 HDR 曝光把 HUD 的 alpha 吹掉。

**在 Spark 里：** `VulkanRenderer.cpp` 第 355–368 行。

### paintOrder 合并键

**概念：** 绘制类型与绘制顺序

**决策：** paintOrder 合并键

**为什么：** 矩形和文字可以交错，不必做成一种巨大的顶点缓冲布局。

**在 Spark 里：** `VulkanScreenUiPass.cpp` 第 19–49 行的 `StableSortRectDrawIndices`。

### VulkanScreenUiClip 辅助

**概念：** 剪裁

**决策：** VulkanScreenUiClip 辅助

**为什么：** 纯色、精灵和文字的录制路径共用，剪裁策略只有一套。

**在 Spark 里：** `include/spark/render/ui/VulkanScreenUiClip.hpp`。

### 在 Record 里推迟字体上传

**概念：** 字体图集与文字成批

**决策：** 在 Record 里推迟字体上传

**为什么：** 图集重建和绘制在同一条命令缓冲上，字体变化时不会在帧中途丢设备。

**在 Spark 里：** `VulkanScreenUiPass::RecordFontUpload`。

### 快照上的扁平数组

**概念：** 保留布局与立即模式

**决策：** 快照上的扁平数组

**为什么：** 第十一部分最简单的契约；ImGui 为调试单独叠一层。

**在 Spark 里：** `Platformer2D::HealthHud` 演示参考。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `src/spark/render/ui/VulkanScreenUiPass.cpp`
- `include/spark/render/ui/VulkanScreenUiClip.hpp`
- `src/spark/render/core/VulkanRenderer.cpp`
- `src/spark/demo/platformer2d/Platformer2DHealthHud.cpp`

### 步骤 1 — 读 ScreenRectDraw 布局

像素矩形、剪裁、paintOrder。

*ScreenRectDraw*

```cpp
// include/spark/engine/SceneRenderParams.hpp (lines 229–252)
/** Filled axis-aligned rectangle in framebuffer pixels (Y downward). */
struct ScreenRectDraw {
    float x = 0.0F;
    float y = 0.0F;
    float width = 0.0F;
    float height = 0.0F;
    Vector3 color{1.0F, 1.0F, 1.0F};
    float alpha = 1.0F;
    /** Second stop when gradient != None; ignored for solid fills. */
    Vector3 colorB{1.0F, 1.0F, 1.0F};
    ScreenRectGradient gradient = ScreenRectGradient::None;
    /**
     * When true, Vulkan scissor is set to the clip rect (intersected with the framebuffer) for this draw
     * and any consecutive draws sharing the same clip in a batch.
     */
    bool clipEnabled = false;
    float clipX = 0.0F;
    float clipY = 0.0F;
    float clipW = 0.0F;
    float clipH = 0.0F;
    /** Monotonic key so rects and texts can be merged for draw order (see VulkanRenderer UI pass). */
    std::uint32_t paintOrder = 0;
    SceneBlendMode blendMode = kSceneBlendModeDefault;
};
```

### 步骤 2 — 顺着色调映射到屏幕 UI 的顺序走

色调映射之后的呈现通道。

*screenUi 与 ImGui*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 355–371)
    hdrTonemapPass.RecordTonemap(
            commandBuffer,
            imageIndex,
            frameIndex,
            presentRenderPass.vkPass,
            presentSwapchain().extent,
            presentationFramebuffers,
            resolvedLighting.exposure);
    screenUi.Record(
            commandBuffer,
            frameIndex,
            presentSwapchain().extent,
            pendingScene,
            sceneParamsValid);
    RecordImGuiDrawData(commandBuffer);

    vkCmdEndRenderPass(commandBuffer);
```

### 步骤 3 — 看矩形的稳定排序

混合模式和 paintOrder。

*StableSortRectDrawIndices*

```cpp
// src/spark/render/ui/VulkanScreenUiPass.cpp (lines 19–49)
void StableSortRectDrawIndices(const Array<ScreenRectDraw>& rects, Array<std::size_t>& indices) noexcept {
    indices.Clear();
    for (std::size_t i = 0; i < rects.GetSize(); ++i) {
        indices.PushBack(i);
    }
    const std::size_t n = indices.GetSize();
    for (std::size_t i = 1; i < n; ++i) {
        const std::size_t key = indices[i];
        const std::uint8_t keyBlend = GetSceneBlendModePassOrder(rects[key].blendMode);
        const std::uint32_t keyPaint = rects[key].paintOrder;
        std::size_t j = i;
        while (j > 0) {
            const std::size_t prev = indices[j - 1];
            const std::uint8_t prevBlend = GetSceneBlendModePassOrder(rects[prev].blendMode);
            if (prevBlend > keyBlend) {
                indices[j] = prev;
                --j;
                continue;
            }
            if (prevBlend < keyBlend) {
                break;
            }
            if (rects[prev].paintOrder > keyPaint) {
                indices[j] = prev;
                --j;
                continue;
            }
            break;
        }
        indices[j] = key;
    }
```

### 步骤 4 — 推一块变暗的暂停叠层

色调映射之后，全屏 alpha 0.5。

### 步骤 5 — 锚在角落的 HUD 条

Retina 上用 GetFramebufferSize。

### 步骤 6 — 看 Platformer2D 的 HealthHud

演示 HUD，玩法里没有 Vulkan。

*HealthHud*

```cpp
// src/spark/demo/platformer2d/Platformer2DHealthHud.cpp (lines 1–40)
#include "spark/demo/platformer2d/Platformer2DHealthHud.hpp"

#include <algorithm>
#include <cmath>
#include <cstdio>

namespace Spark::Platformer2D {

namespace {

Spark::SharedPtr<Spark::Texture2D> MakeWhitePixelTexture()
{
    Spark::Texture2D tex(Spark::Utf8String("PlatHudWhitePixel"));
    Spark::Array<std::uint8_t> px;
    px.Resize(4U);
    px[0] = 255;
    px[1] = 255;
    px[2] = 255;
    px[3] = 255;
    tex.SetPixels(1U, 1U, Spark::MoveTemp(px));
    return Spark::MakeShared<Spark::Texture2D>(Spark::MoveTemp(tex));
}

}  // namespace

void HealthHud::Initialize(
        Spark::GameWorld& world,
        const Spark::SharedPtr<Spark::Texture2D>& whitePixelTex,
        Spark::DemoRootCollection& roots)
{
    Shutdown(world);
    Spark::SharedPtr<Spark::Texture2D> tex = whitePixelTex;
    if (tex.Get() == nullptr) {
        tex = MakeWhitePixelTexture();
    }

    root = world.CreateGameObject();
    root->GetName() = Spark::Utf8String("PlatHealthHud");
    rootTr = root->AddComponent<Spark::TransformComponent>();
    roots.Track(root);
```

### 步骤 7 — 缩放压力测试

缩放之后 HUD 角落仍然钉住。

### 步骤 8 — 里程碑：HUD 在色调映射之后

RenderDoc：UI 在色调映射通道之后。

## 5. 和引擎其余部分怎么接

屏幕 UI 在帧图 **末尾**，第十部分色调映射之后。**世界精灵**（第 1 章）更早，在 HDR 里。**ImGui**（第 7 章）紧接 `screenUi` 之后录制。**抓帧工具**（第十部分第 6 章）可以用标志把 UI 层排除在关卡截图之外。

**帧图提醒：** 模拟和组件更新发生在 `OnUpdate`；快照填充在 `OnRender` 或专门的提交里；GPU 工作在 `PresentFrame`。第十一部分和第十二部分没有任何一章从玩法里引入新的 Vulkan 调用，只是快照上的新数组，以及 `VulkanRenderer` 里的录制槽。每加一种绘制，都对照第十部分的 HDR 顺序：世界内容属于 HDR 子通道；显示 UI 属于色调映射之后。

屏幕 UI 消费第十部分色调映射之后的交换链。世界精灵从不用 ScreenRectDraw，坐标空间不同。ImGui（第 7 章）在同一条呈现通道里、screenUi 之后绘制。

## 6. 陷阱与调试

- **误把 UI 放进 HDR** — 白字会被曝光吹掉或消失；UI 留在呈现通道。
- **深度测试还开着** — HUD 片元深度失败，消失。
- **逻辑尺寸和帧缓冲尺寸** — Retina 上鼠标和布局对不齐；始终用 `GetFramebufferSize`。
- **忘了 paintOrder** — 文字会错误地画到稍后在另一个桶里画的面板下面。
- **用世界精灵做 HUD** — 会随摄像机缩放；改用 ScreenRectDraw。

**调试流程：** 画面不对时，抓 RenderDoc 并列出 (1) 通道名，(2) 附件格式，(3) 绑定的管线，(4) 一次失败绘制的推送常量或 SSBO 字节。和同一演示上的 Spark 抓帧对照。校验错误带 VUID，去查 Khronos 规范。在 CPU 侧记下快照数组大小（`sprites`、`tilemaps`、`draws`），常常能在进 GPU 调试之前发现提交是空的。

Retina 缩放后不重新布局，HUD 会跑出屏幕。每帧听帧缓冲缩放回调。预乘 alpha 对不上时，录下来的视频导出边缘会发暗。

## 7. 练习

1. 在色调映射之后画一块全屏变暗叠层，alpha 0.5。
2. 用 `uiFont` 字形图集渲染帧率计数。
3. 缩放窗口，确认 HUD 仍在左上角、按像素对齐。
4. 给滚动面板打开剪裁，确认内容在面板边缘被截断。
5. 列出 `screenTexts` 和 `screenOverlayTexts` 在绘制顺序上的三处差别。

## 小结

屏幕 UI 在色调映射之后，经 VulkanScreenUiPass 把正交矩形、图标和文字画进交换链通道，使用像素坐标、paintOrder，以及可选的剪裁。

---

下一章：[Dear ImGui](07-imgui-chi.md)。
