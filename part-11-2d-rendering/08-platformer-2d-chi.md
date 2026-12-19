# 二维游戏管线

> **跟着做的里程碑：** TilemapShowcase2DDemo 或 Platformer2DDemo 能端到端跑起来，带 HUD、动画，通道顺序正确。

**Afire API 说明：** 二维集成演示调用 **`world.Rendering().SubmitLitWithCamera`**，或带精灵排序选项的 **`SubmitLit`**，选项在 **`LitSceneSubmitOptions`** 里。自由函数 **`SubmitStandardLitSceneFromWorld`** 和 **`FillStandardLitSceneFromWorld`** 转发到同一个 **`LitSceneSubmitter`** 填充。

**本章你要学会：**

- 在一个演示循环里组装瓦片地图、精灵、动画、层、粒子和屏幕 UI。
- 经 `world.Rendering().SubmitLitWithCamera` 提交一份完整的二维快照，玩法里没有 Vulkan。
- 用 Afire 的展示演示和平台跳跃演示当集成回归目标。

## 1. 要解决的问题

第十一部分的各项功能单独都能工作，直到你把它们 **集成**：一套更新顺序、一个提交函数、一条从 HDR 到色调映射再到 UI 的呈现链。本章是 **集成里程碑**。没有新的 GPU 代码，而是 Afire 二维演示里那种能发行的循环形状。

跟着做：跑 `TilemapShowcase2DDemo`，追它 `Render` 里的提交调用，再在你的引擎里用自己的地图和玩家实体复制这个循环。

## 1b. 概念深挖 — 一份快照，完整的 HDR 帧图

### world.Rendering().SubmitLit 是集成枢纽

二维游戏管线不是另一套渲染器。它把前面各章装进一次 `SceneRenderParams` 填充，以及已有的 HDR 帧图。Afire 演示调用 **`WorldRendering`** 提交，收集摄像机、灯光、网格、剔除后的精灵、瓦片地图、粒子和屏幕 UI：

```cpp
// src/afire/demo/TilemapShowcase2DDemo.cpp (concept)
LitSceneSubmitOptions opts{};
opts.WithDirectionalLight(lightDir, lightColor, lightIntensity)
    .WithSpriteSortMode(SceneSpriteSortMode::SortOrderThenWorldY)
    .WithParticlesEnabled(true, camRight, camUp);
world.Rendering().SubmitLitWithCamera(context, opts);
// Legacy: SubmitStandardLitSceneFromWorld(world, params, ...) — same LitSceneSubmitter
```

玩法的 **Update** 跑物理、动画器和状态机；**Render/Submit** 只读组件。Vulkan 只出现在 `PresentFrame` 里面。

### 参考演示当回归目标

| 演示 | 集成要点 |
|------|------------------------|
| `TilemapShowcase2DDemo` | 层、自动瓦片、块剔除、Y 排序提交 |
| `Platformer2DDemo` | 战斗、Kenney 图集、血量 HUD、动画状态机 |
| `RenderLayers2DDemo` | 光照模式加层重叠 |

展示演示在引擎改动之后坏了，先二分提交（数组是空的？）和渲染器录制（通道顺序？），再怪 GPU 驱动。

### 二维加三维混合的帧图不变式

```text
阴影通道 → HDR 场景（地形 + 精灵 + 瓦片地图 + 粒子）
  → SSAO？ → 色调映射 → screenUi → ImGui → 呈现
```

UI 画在色调映射之前，HUD 会被曝光缩放。HDR 通道里的精灵对第十二部分的地形做深度测试。集成 bug 常常表现为 z-fighting 或绘制缺失，而不是着色器编译失败。

## 2. 核心概念

### 集成快照模型

**二维游戏管线** 不是新渲染器。它是把前面各章有纪律地装进一次 `SceneRenderParams` 填充，以及已有的 HDR 帧图。一次提交收集：

```text
viewProj + 摄像机 → 视锥剔除网格（可选）
精灵（已剔除、已排序）
瓦片地图（已剔除、按层排序）
粒子（可选）
屏幕 UI 矩形和文字
```

玩法 **Update** 跑物理、`SpriteAnimatorComponent`、状态机、AI；**Render/Submit** 只读组件。Vulkan 只出现在 `PresentFrame` 里面。违反这条边界（在 `OnUpdate` 里调用 `vkCmdDraw`），会把第一部分去掉的耦合带回来。

SubmitStandardLitSceneFromWorld 的签名带着 viewProj、光、雾、粒子基、精灵排序模式。二维演示从摄像机辅助传入正交矩阵。

平台跳跃循环每帧填 **一份 SceneRenderParams 快照**：摄像机、灯光、网格、精灵、瓦片地图、粒子、屏幕 UI。玩法写组件；提交摊平；渲染器消费。没有子系统直接调用 `vkCmdDraw`。集成 bug 表现为空数组。在怪 GPU 通道之前，先在提交边界记下大小。TilemapShowcase2DDemo 和 Platformer2DDemo 是你的集成分叉时用来对照的参考循环。把快照不可变当成契约：录制读的是帧开始时拷贝的 `pendingScene`，不是活的 ECS。

加字段时给快照结构体布局做版本。模块化引擎里，玩法和渲染器 DLL 边界上的尺寸对不上，会造成隐蔽的损坏。一个 `SubmitScene(GameWorld&, SceneRenderParams&)` 函数签名，让所有摊平逻辑在代码审阅时找得到。集成测试可以在脚本生成之后断言快照计数：N 个金币、M 个瓦片、一个带预期层的玩家精灵。


### 演示参考循环

Afire 带了纵向切片：

| 演示 | 要点 |
|------|------------|
| `TilemapShowcase2DDemo` | 层、自动瓦片、寻路 HUD、Y 排序提交 |
| `Platformer2DDemo` | 战斗、子弹、血量 HUD、Kenney 图集 |
| `RenderLayers2DDemo` | 光照模式加层重叠 |

两者都用二维正交 `viewProj`、粒子基向量和 `SceneSpriteSortMode` 调用 `SubmitStandardLitSceneFromWorld`（或 WithCamera 变体）。引擎改动之后把它们当 **回归目标**。展示演示坏了，就二分提交和渲染器 Record。

壳演示的 EnterTilemapShowcase2DDemo 先加载实体，再把 Simulate 和 Render 拆开。在你的游戏类里走同一套生命周期。

`TilemapShowcase2DDemo` 压的是 **瓦片层、寻路和正交摄像机**，没有物理复杂度。`Platformer2DDemo` 加上 **二维物理、角色状态机、金币、HUD 和粒子**。把两个 `Render` 方法并排读：展示用手动摄像机平移；平台跳跃用跟随摄像机和血量 HUD 提交。先抄更瘦的循环，再加由物理驱动的精灵动画。演示打开功能标志（`enableParticles`、阴影开关），说明如何在弱 GPU 上体面降级。

把 Platformer2DDemo 和 TilemapShowcase2DDemo 的 `Render` 函数逐行对比。读完两边之后，抽出共享提交辅助，就是你的引擎重构目标。演示参数里的功能标志展示最小集成和完整集成。从最小开始，再逐步打开粒子、阴影和 ImGui。你的分支声称第十一部分对齐时，把两个演示都录成黄金参考。


### 摄像机与坐标约定

横版用帧缓冲宽高比和每像素世界单位建正交投影。`TilemapShowcase2DDemo::Render` 计算 `camera.ViewProjection(fbW, fbH)`，以及粒子用的广告牌基。玩家跟随在每次 Update 读 `TransformComponent`（摄像机实体或脚本偏移），然后提交用同一份 viewProj 做精灵剔除和瓦片块可见性。

把 **物理**（第十四部分）和 **渲染** 的瓦片尺寸常量对齐。展示里的 `kTileWorld` 必须和 `TilemapComponent::GetTileWorldSize()` 一致，否则碰撞和绘制会差出亚像素缝。

TilemapShowcase 传入 SortOrderThenWorldY。平台跳跃在角色和地面的 Y 重叠上可以用同一模式。瓦片世界尺寸和物理网格对不上，会出现悬浮。

二维游戏用 **正交 viewProj**，世界空间 Y 向上，和物理网格一致。Z 对精灵之间的深度、以及可选的三维背景网格仍然有意义。近远平面必须包住所有精灵 Z 偏移，混合场景还要包住背景地形。摄像机跟随在玩法里对位置做 lerp；提交从 `CameraComponent` 读最终摄像机矩阵。剔除视锥和提交矩阵对不上，瓦片会在屏幕边缘突然出现。`SceneSpriteTileCull` 和绘制提交用同一份 viewProj。

正交尺寸用世界单位定义半高。把它和瓦片尺寸绑在一起，目标分辨率下整数瓦片边界才能和像素完美的美术对齐。同一层上共面精灵的 z-fighting，需要一点 Z 偏移或排序键。单靠深度对半透明叠层不够。混合三维地形加二维精灵可以用两台摄像机。写下哪一份 viewProj 喂给提交，避免用错矩阵做剔除。


### 跨部分的功能标志

提交接受开关：`enableParticles`、阴影标志、混合场景里三维背景上的 SSAO。精灵和瓦片数组为空时，合成通道跳过录制工作。计数为零就提早退出。平台跳跃打开爆炸（粒子），并关掉很重的三维网格列表；展示在水面层打开瓦片动画时间。

剖析时，可以独立关掉粒子或瓦片层，不必重编译：在演示模式里守卫提交遍历，或清空组件列表。

enableParticles 为假时跳过发射器收集。Platformer2D 为爆炸打开它。精灵数组为空仍然是合法提交，composite2D 可以提早退出。

第十一部分集成更早部分的标志：**HDR**（第十部分）、**纹理**（第四部分）、**粒子**（第八部分）、**三维上的阴影**（第九部分）、**视锥剔除**（第十二部分第 4 章）。把开关集中在演示参数或 ImGui 里，不要在提交代码里散落 `#ifdef`。关掉粒子应同时跳过提交收集和录制，不是只在 GPU 上跳过。为“只有二维”和“带地形的 2.5D”测试场景写下默认标志组合，QA 才能复现美术配置。

集中的 `DemoParams` 或 `EngineToggles` 结构体，避免五十个布尔散在全局里。照 Afire 演示头文件的模式做。关掉 HDR、却留着精灵 sRGB 解码，仍然能工作，但会改变美术调节的基线。给 QA 测试矩阵写下标志组合。关掉视锥剔除的标志，有助于在集成分诊时把突然出现的 bug 和排序 bug 分开。


### 碰撞与渲染分离

瓦片 **渲染** 来自可见瓦片实例；**碰撞** 来自 `TilemapGameplayGrid`，或由瓦片碰撞标志推出的物理形状（`TileCollisionShape::FullCell`）。玩家位置来自 `TransformComponent` 加 `Rigidbody2DComponent`，玩家实体上只有一个来源。拾取金币隐藏 `SpriteComponent` 或禁用对象，不删除瓦片层。

格子编辑之后、该帧提交之前，经 `TilemapAutotileComponent::RebuildIfNeeded` 重新生成自动瓦片邻居，可破坏地形（以后的玩法）的视觉才能和网格状态一致。

拾取金币禁用实体或 SpriteComponent，不删除瓦片层。可破坏地形编辑之后、提交之前重建自动瓦片。

物理网格和渲染瓦片地图 **共享地图数据**，但不共享运行时池。碰撞在固定时间步上更新；渲染在渲染时间步上收集可见瓦片。改了碰撞却不同步，脚会在看不见的坑上滑动。Platformer2DDemo 把 `TilemapGameplayGrid` 和视觉瓦片层分开。照这个拆分做。精灵命中盒常常用变换缩放得到的轴对齐盒，不是 alpha 剪影。给设计师写明白。渲染排序层不影响物理层。

物理时间步可以和渲染速率不同。渲染为平滑运动插值变换，物理网格用固定步。瓦片碰撞导入应验证每一块实心瓦片都映射到玩法网格格子。只用于视觉的瓦片不得挡住移动。拾取金币用和精灵渲染层分开的触发碰撞体。玩法事件不必改渲染排序，除非要在更高层上加收集特效。


### 试玩与剖析清单

宣称第十一部分完成之前，核对：

```text
☐ 移动时有待机、跑、跳动画（第 3 章）
☐ 受光玩家响应太阳（第 2 章）
☐ 瓦片层排在后面或前面（第 5 章）
☐ 缩放之后 HUD 锁住（第 6 章）
☐ ImGui 曝光可选（第 7 章）
☐ RenderDoc 通道顺序：HDR 二维 → 色调映射 → UI
☐ 屏幕外时可见瓦片和精灵数下降（第 4 章 + 第十二部分剔除）
```

平移时记下可见瓦片池大小和精灵数。静态地图的 CPU 提交应保持平坦。

平移时记下 tilemapTiles 的大小，确认剔除。RenderDoc 事件顺序应写明：HDR 二维在色调映射之前，UI 在色调映射之后。

每个构建周剖析 **可见精灵数、可见瓦片数、稳定排序毫秒数、SSBO 上传大小**。瓦片收集突然升高，常常是摄像机重构之后块剔除坏了。十分钟试玩能抓住排序闪烁，以及增量时间尖峰造成的动画卡顿。每个里程碑抓一帧 RenderDoc，核对通道顺序：HDR 合成在色调映射之前，HUD 在之后。清单：生成和死亡没有排序瑕疵，拾取金币时层抬高，暂停叠层的 alpha，ImGui 曝光当场调节。

十分钟浸泡测试能抓住快照数组的内存泄漏：PushBack 却没有 Clear。确认每帧提交开始时 Clear。用 Tracy 或类似标记标出提交子阶段（剔除、排序、瓦片收集），集成合并之后的回归才定位得了。本章里程碑块里印的清单，应在你的引擎分支里逐项勾完，再宣称第十一部分完成。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### 入口是 SubmitStandardLitSceneFromWorld

**概念：** 集成快照模型

**决策：** 入口是 SubmitStandardLitSceneFromWorld

**为什么：** 一个函数签名同时覆盖二维和三维演示，减少重复的提交代码路径。

**在 Afire 里：** `src/afire/scene/SceneSubmit.cpp`，精灵和瓦片块第 329–371 行。

### 壳演示的模式切换

**概念：** 演示参考循环

**决策：** 壳演示的模式切换

**为什么：** 每个演示隔离的 Load、Simulate、Render，回归矩阵干净。

**在 Afire 里：** `AfireShellDemo.cpp` 的 EnterTilemapShowcase2DDemo 和 EnterPlatformer2DDemo。

### 二维摄像机辅助给出的 ViewProjection

**概念：** 摄像机与坐标约定

**决策：** 二维摄像机辅助给出的 ViewProjection

**为什么：** 正交数学集中在一处。提交和剔除共用同一矩阵。

**在 Afire 里：** `TilemapShowcase2DDemo::Render` 第 647–677 行。

### enableParticles 参数

**概念：** 跨部分的功能标志

**决策：** enableParticles 参数

**为什么：** Platformer2D 用粒子；纯瓦片展示跳过收集开销。

**在 Afire 里：** `LitSceneSubmitOptions` 加 `WorldRendering::SubmitLitWithCamera`（粒子标志的旧路径是 `FillStandardLitSceneFromWorld`）。

### 瓦片定义拥有碰撞形状

**概念：** 碰撞与渲染分离

**决策：** 瓦片定义拥有碰撞形状

**为什么：** 美术管线标记墙和装饰。一套瓦片集同时驱动物理和 UV。

**在 Afire 里：** `TilemapShowcase2DDemo` 瓦片集设置第 76–88 行。

### 写下里程碑门

**概念：** 试玩与剖析清单

**决策：** 写下里程碑门

**为什么：** 避免带着坏掉的排序或错误的通道目标，把半成品二维栈发出去。

**在 Afire 里：** 第十一部分小结里的里程碑列表。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Afire 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/scene/SceneSubmit.cpp`
- `src/afire/demo/TilemapShowcase2DDemo.cpp`
- `src/afire/demo/Platformer2DDemo.cpp`
- `src/afire/render/core/VulkanRenderer.cpp`

### 步骤 1 — 端到端跑 TilemapShowcase2DDemo

寻路、层、动画水面。

### 步骤 2 — 读展示演示的 Render 提交

正交 viewProj 和排序模式。

*Render 提交*

```cpp
// src/afire/demo/TilemapShowcase2DDemo.cpp (lines 647–677)
void TilemapShowcase2DDemo::Render(
        Afire::Scene& /*scene*/,
        Afire::GameWorld& world,
        Afire::IEngineContext& context) {
    int fbW = 0;
    int fbH = 0;
    context.GetFramebufferSize(fbW, fbH);
    if (fbW <= 0) {
        fbW = 1;
    }
    if (fbH <= 0) {
        fbH = 1;
    }
    const Afire::Matrix4 viewProj = camera.ViewProjection(static_cast<float>(fbW), static_cast<float>(fbH));
    Afire::Vector3 pr{};
    Afire::Vector3 pu{};
    camera.BillboardBasisWorld(pr, pu);
    Afire::SubmitStandardLitSceneFromWorld(
            world,
            context,
            viewProj,
            camera.position,
            Afire::Vector3{0.42F, 0.78F, 0.38F}.Normalized(),
            Afire::Vector3{0.94F, 0.97F, 1.0F},
            0.75F,
            Afire::Vector3{0.06F, 0.09F, 0.12F},
            false,
            pr,
            pu,
            0.0F,
            SceneSpriteSortMode::SortOrderThenWorldY);
```

### 步骤 3 — 对照 Platformer2DDemo 的提交

WithCamera 变体。

*平台跳跃的 Render*

```cpp
// src/afire/demo/Platformer2DDemo.cpp (lines 485–496)
void Platformer2DDemo::Render(Afire::Scene& /*scene*/, Afire::GameWorld& world, Afire::IEngineContext& context)
{
    (void)Afire::SubmitStandardLitSceneFromWorldWithCamera(
            world,
            context,
            Afire::Vector3{0.28F, 0.88F, 0.38F}.Normalized(),
            Afire::Vector3{1.0F, 1.0F, 1.0F},
            0.9F,
            Afire::Vector3{0.18F, 0.20F, 0.26F},
            false,
            sceneTime);
}
```

### 步骤 4 — 追完整提交里的精灵和瓦片路径

剔除、排序、推入二维绘制。

*精灵与瓦片提交*

```cpp
// src/afire/scene/SceneSubmit.cpp (lines 329–371)
    const SceneSpriteTileCull spriteTileCull(viewProjection);
    const SceneTilemapSubmitter tilemapSubmitter{};

    world.ForEachActiveGameObject([&](GameObject* o) {
        if (o == nullptr) {
            return;
        }
        const SpriteComponent* sc = o->GetComponent<SpriteComponent>();
        if (sc == nullptr) {
            return;
        }
        if (params.sprites.GetSize() >= SceneRenderParams::MaxSprites) {
            return;
        }
        const Matrix4 spriteModel = o->GetWorldMatrix();
        if (!spriteTileCull.IsSpriteVisible(spriteModel)) {
            return;
        }
        SceneSpriteDraw sd{};
        sd.model = spriteModel;
        sd.tint = sc->GetTint();
        sd.uvRect = sc->GetUvRect();
        const ResolvedDrawableSort resolved = DrawableSortResolver::Resolve(*o, sc->GetSortOrder());
        sd.sortOrder = resolved.key.sortingOrder;
        sd.sortingLayerOrder = resolved.key.sortingLayerOrder;
        sd.sortWorldY = resolved.worldYAnchor;
        if (sc->GetTexture()) {
            sd.textureLayer = findOrAddTexture(sc->GetTexture());
        } else {
            sd.textureLayer = -1;
        }
        if (const SpriteLighting2DComponent* lit = o->GetComponent<SpriteLighting2DComponent>()) {
            sd.lightingMode = lit->GetMode();
            sd.lightingParam0 = lit->GetParam0();
            sd.lightingParam1 = lit->GetParam1();
        }
        sd.blendMode = SceneSubmitDetail::ResolveSpriteBlendMode(*o);
        params.sprites.PushBack(sd);
    });

    tilemapSubmitter.Submit(world, params, spriteTileCull, findOrAddTexture, SceneSubmitDetail::ResolveSpriteBlendMode);

    SceneSubmitDetail::StableSortSprites(params.sprites, params.spriteSortMode);
```

### 步骤 5 — 在玩家上接摄像机跟随

剔除和提交用同一份 viewProj。

### 步骤 6 — 拾取金币和粒子爆发

第八部分的集成测试。

### 步骤 7 — 剖析可见数量

瓦片池和精灵池的大小。

### 步骤 8 — 里程碑：完整走一遍第十一部分

端到端演示稳定十分钟。

## 5. 和引擎其余部分怎么接

这条管线碰到第四部分（灯光和纹理）、第五部分（摄像机）、第八部分（粒子）、第九部分（三维背景上的阴影）、第十部分（HDR 和色调映射）、第十二部分（视锥剔除）、第十四部分（二维物理）。第十三部分的编辑器会编辑 TMX 和出生点，再序列化进这些演示。

**帧图提醒：** 模拟和组件更新发生在 `OnUpdate`；快照填充在 `OnRender` 或专门的提交里；GPU 工作在 `PresentFrame`。第十一部分和第十二部分没有任何一章从玩法里引入新的 Vulkan 调用，只是快照上的新数组，以及 `VulkanRenderer` 里的录制槽。每加一种绘制，都对照第十部分的 HDR 顺序：世界内容属于 HDR 子通道；显示 UI 属于色调映射之后。

完整集成碰到第四部分（纹理和灯光）、第五部分（摄像机）、第八部分（粒子）、第九部分（三维阴影）、第十部分（HDR）、第十二部分（剔除）、第十四部分（物理）。本章是收口清单。没有新的 GPU 特性，只有编排纪律。

## 6. 陷阱与调试

- **玩法里调用 Vulkan** — 架构会坏；GPU 只留在渲染器里。
- **生成之后忘了稳定排序精灵** — 新实体的 alpha 会闪，直到排过序。
- **瓦片碰撞对不齐** — 核对瓦片世界尺寸和物理网格常量是否一致。
- **提交的 viewProj 不等于剔除矩阵** — 屏幕边缘突然出现，或剔除过度。
- **判断观感时跳过色调映射** — 始终在后处理链之后评估最终交换链。

**调试流程：** 画面不对时，抓 RenderDoc 并列出 (1) 通道名，(2) 附件格式，(3) 绑定的管线，(4) 一次失败绘制的推送常量或 SSBO 字节。和同一演示上的 Afire 抓帧对照。校验错误带 VUID，去查 Khronos 规范。在 CPU 侧记下快照数组大小（`sprites`、`tilemaps`、`draws`），常常能在进 GPU 调试之前发现提交是空的。

大多数集成 bug 是空的快照数组，或生成之后排序是旧的。在提交边界打日志。不要从玩法更新循环调用 Vulkan。

## 7. 练习

1. 做最小平台跳跃：一层瓦片地图、带动画状态机的玩家、地面碰撞。
2. 加上拾取金币：藏起精灵，并放一次粒子爆发。
3. 平移地图时，剖析可见瓦片数、精灵数和 GPU 时间。
4. 在一次 RenderDoc 抓帧里勾完第十一部分的全部里程碑。
5. 端到端追 `Platformer2DDemo::Render` 的提交调用。

## 小结

二维游戏管线把剔除并排序过的瓦片地图和精灵、可选粒子、以及屏幕 UI 填进一份 `SceneRenderParams` 快照，再走标准 HDR 帧图，经过色调映射到达呈现。

---

继续阅读 [第十二部分 — 地形](../part-12-terrain/index-chi.md)。
