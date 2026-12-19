# 瓦片地图

> **跟着做的里程碑：** 64×64 瓦片地图的绘制调用数随可见层变化，而不是随瓦片总数变化。

**本章你要学会：**

- 把瓦片层解析成可见瓦片实例，并按块做视锥剔除。
- 提交 SceneTilemapDraw 头，引用共享的 tilemapTiles 池。
- 支持多层，带排序，以及自动瓦片和动画组件。

## 1. 要解决的问题

大的二维世界存成 **瓦片 ID 网格**，不是一张巨大的预制网格。每帧把每个格子都画一遍，CPU 预算会垮。正式引擎把 **可见瓦片批进实例池**，剔除屏幕外的块，再用很少几次实例化调用画出来。

Afire 的 `SceneTilemapSubmitter` 和 `VulkanTilemapPass` 在 HDR 合成路径里、和精灵一起实现了这一点。里程碑：在 `TilemapShowcase2DDemo` 里渲染多层地图并做块剔除。镜头平移离开时，可见瓦片数下降，绘制调用不会爆。

## 1b. 概念深挖 — CPU 上的网格逻辑，GPU 上的实例化四边形

### 逻辑网格与可见实例池

瓦片地图按层存二维瓦片 ID，不是预先建好的网格。提交把 **可见** 格子转成 `SceneTilemapTileInstance` 记录，批在 `SceneTilemapDraw` 头下面，用 `[tileBegin, tileBegin + tileCount)` 指向共享池：

```cpp
// src/afire/scene/submit/SceneSpriteTileCull.cpp (lines 10–14)
SceneSpriteTileCull::SceneSpriteTileCull(const Matrix4& viewProjection) noexcept
    : frustum(Frustum::FromColumnMajorViewProjection(viewProjection)) {}

bool SceneSpriteTileCull::IsAxisAlignedBoxVisible(const Vector3& boxMin, const Vector3& boxMax) const noexcept {
    return frustum.IntersectsAxisAlignedBox(boxMin, boxMax);
}
```

`CollectVisibleTiles` 遍历 16×16 的块，用块的轴对齐盒测视锥，再只发出块内非空格子。CPU 代价随可见区域缩放，不随地图尺寸缩放。

### 和精灵同一张单位四边形

`VulkanTilemapPass` 把每个瓦片实例展开到共享的精灵四边形索引范围（`spriteQuadFirstIndex`）。一层 200 个可见格子是一次实例化绘制，不是 200 次管线绑定。瓦片 ID 到图集 UV 的解析，在提交时按瓦片集的边距和间距完成。

### HDR 合成通道的顺序

瓦片地图在 HDR 子通道里、不透明三维几何之后的 `composite2DPass` 中录制。它们对地形做深度测试，并像世界精灵一样写入线性 HDR 颜色。把 TilemapShowcase2DDemo 平移出屏幕，记下可见瓦片数下降，绘制调用数保持平坦。

## 2. 核心概念

### 瓦片网格与绘制实例

**瓦片地图** 按层存一张二维 **瓦片 ID** 网格，资源文件里不是预先建好的网格。提交时，Afire 把可见格子转成 `SceneTilemapTileInstance` 记录 `{gridX, gridY, tileId, transformFlags, tint}`，批在 `SceneTilemapDraw` 头下面。每次绘制引用共享 `params.tilemapTiles` 池里的一段连续范围 `[tileBegin, tileBegin + tileCount)`。

每帧每个瓦片画一个四边形，会有成千上万次绘制调用。Afire 改为把 **可见瓦片收集进池**，按层和 Y 顺序排序，再让 `VulkanTilemapPass` 把每个实例展开到共享单位四边形（索引和精灵相同）。一层 200 个可见格子是一次实例化绘制，不是 200 次管线绑定。

SceneTilemapDraw 的 tileBegin 和 tileCount 指向共享池。begin 下标坏了，整层 UV 会乱。MaxTilemapTiles 的 stderr 警告意味着静默丢弃。池的预算要按关卡尺寸留。

逻辑地图是 **二维瓦片 ID 数组**；GPU 看到的是每帧重建的可见瓦片实例扁平池。编辑器构建里改一个格子，只把一块标脏，不是整张世界顶点缓冲。每个可见瓦片成为一个实例：模型矩阵平移到世界格子中心，UV 矩形来自瓦片集，再加上层排序键。空格子（Tiled 约定里 ID 为零）从不进池。导入时要把“空”和“瓦片集里下标为零的瓦片”区分开。这层间接让设计师可以画 4096×4096 的地图，绘制调用仍与可见区域成比例，而不是与总格子数成比例。

编辑器构建可以维护 **脏块位掩码**，单格涂改之后只对碰到的 16×16 区域重新收集。运行时玩法很少改瓦片；静态地图把导入代价摊在加载时。流式加载大世界时，每个块文件灌进逻辑网格的一个子集。绘制池仍然只看到可见实例，不是整张世界数组。对比内存：逻辑网格是紧凑的 uint16 ID；实例池是肥的变换和 UV。


### 瓦片 ID 到图集 UV

瓦片 ID 索引进定义图集格子的 **瓦片集**。Afire 在瓦片地图着色器里，按图集网格尺寸、边距和间距像素解析 UV（提交里的 `FillAtlasFields`）。TMX 的 **gid** 可能把翻转标志嵌在高位，导入 Tiled 地图时查找前用 `0x1FFFFFFF` 掩掉。

自动瓦片组件（`TilemapAutotileComponent`）在收集之前，于运行时改写依赖邻居的 ID：草地边缘和内部格子不同。动画瓦片用 `TilemapTileAnimatorComponent` 提供 `tileAnimationTimeSeconds`，传进 `CollectVisibleTiles` 做选帧。

Autotile 的 RebuildIfNeeded 在提交遍历里跑。改了瓦片却不重建，错误的自动瓦片变体会多留一帧。gid 里的 TMX 翻转位必须在瓦片集查找前掩掉。

瓦片集元数据把 **局部瓦片下标** 映射到图集 UV 范围，并计入 TMX 的边距和间距。Tiled 全局 ID 的翻转标志占高位。查找前剥掉，否则 UV 会不可预期地镜像。Afire 演示里的自动瓦片规则在地图加载时于 CPU 上算邻居掩码，不是每帧算。一层挂了多个瓦片集时，提交器按经 `findOrAddTexture` 登记的瓦片集句柄，为每个格子解析纹理层。瓦片集 PNG 和精灵图集走同一套 sRGB 流程，解码之后的 HDR 响应才一致。

导入 Tiled JSON 时保留每个瓦片集的 **firstgid**，局部下标才能对上。gid 差一，表现是贴错格子，不是绘制缺失。`FillAtlasFields` 里的间距和边距必须和美术导出的 PNG 网格一致。美术留了 2 像素边距、代码里边距是 0，每个 UV 都会偏一截，线性过滤时渗色。导入器改完之后，留一张带编号格子的参考瓦片集做视觉回归。


### 块剔除与可见性

`SceneSpriteTileCull::CollectVisibleTiles` 遍历 **16×16 瓦片块**（默认 `kDefaultTilemapChunkSize`）。对每一块建世界轴对齐盒，对视锥测试，再只发出块内非空格子。屏幕外的块从不追加进瓦片池。CPU 代价随 **可见** 瓦片缩放，不随地图面积缩放。

同一个剔除辅助也服务精灵可见性（`IsSpriteVisible`），用变换后的单位四边形包围盒。第十二章的视锥剔除把同一个 `Frustum` 类扩展到三维网格绘制。二维瓦片剔除是 Afire 演示里块包围盒第一次明显划算的地方。

默认块大小 16。块更小，剔除更细，循环开销更大。整张地图在屏幕外时，提早返回 appended 为 0，不必扫格子。

`SceneSpriteTileCull` 从 `viewProjection` 建一次视锥平面，在枚举格子之前先测 **16×16 瓦片块**。块的世界轴对齐盒由瓦片尺寸常量和块网格坐标推出。瓦片世界缩放对不齐时，剔除包围盒会坏，瓦片在屏幕边缘突然出现。精灵用同一个剔除辅助，包围盒来自精灵模型，正交摄像机平移时才一致。平移 TilemapShowcase2DDemo 时记下可见数和总数。总数应平滑下降；只有块边界和摄像机运动对齐时才会台阶式变化。块剔除和渲染层排序一起用：被剔除的瓦片到不了排序，稳定排序的代价也省了。

正交摄像机产生的 **轴对齐视锥测试** 和方形瓦片块很合。透视摄像机可能纳入角上的块：轴对齐盒和视锥相交，但大多数格子其实在屏幕外。这是可以接受的保守偏差。剔除用的精灵轴对齐盒应包含变换上的非均匀缩放。压扁的金币精灵仍需要紧的包围盒。把未通过可见性的块坐标打出来，可以诊断地图离世界原点很远、瓦片尺寸常量又错了的情况。


### 多层与排序模式

`TilemapComponent` 持有多个命名层（地面、装饰、头顶）。每个可见层产生一次 `SceneTilemapDraw`，排序键来自 `DrawableSortResolver`，以及每层的 `TilemapLayerSortMode`（按网格 Y 排，做出伪 3/4 透视）。`StableSortTilemapDraws` 用插入排序，让更低的 `sortingLayerOrder` 先画。

地面层通常在瓦片定义上带 `TileCollisionShape` 做碰撞；装饰层可以是不碰撞的叠层。**玩法网格**（`TilemapGameplayGrid`）和渲染网格相关，但不是同一份。改碰撞不应要求重建 GPU 缓冲，除非瓦片 ID 变了。

StableSortTilemapDraws 和精灵一样用插入排序，键相等时稳定。sortWorldYAnchor 为伪 3/4 的 Y 排序模式打破平局。

TMX 层映射成 `SceneTilemapSubmitter` 里的 **多次独立提交**，每次有自己的排序模式和层顺序。背景视差层的 `sortingLayerOrder` 可以低于前景碰撞装饰。Afire 支持层内按世界 Y 排序，给俯视地图做伪深度。玩法里关掉层可见性时，应整层跳过提交，不要用 alpha 为零的瓦片代替。两层共用一个瓦片集时，纹理层下标仍通过第四部分的共享场景纹理数组去重。

视差滚动常常是 **每层不同的滚动系数**，由玩法对每个瓦片地图实体偏移摄像机提交矩阵实现，不是靠着色器魔法。碰撞层在 TMX 里应用不同的层名，排序优先级低于视觉层，这样调试绘制可以藏起玩法层。一层用自动瓦片、另一层用手摆瓦片时，导入顺序重要。自动瓦片读邻居时，需要底层地形层的 ID 已经定稿。


### SceneTilemapSubmit 管线

`SceneTilemapSubmitter::Submit` 遍历活动的 `TilemapComponent` 实体：

```text
对每一层：
  剔除。
  CollectVisibleTiles → 追加到 tilemapTiles 池
  StableSortTilemapTileInstances（层内按 Y）
  推入 SceneTilemapDraw 头
StableSortTilemapDraws（按层顺序）
```

`VulkanTilemapPass` 在 `composite2DPass` 里录制，通常在精灵 **之前**，角色广告牌才画在地面上面。策略随游戏而变，把顺序写进帧图。瓦片和精灵通道共享第 1 章的 HDR 深度测试。

TilemapTileAnimatorComponent 给动画水面瓦片提供全局时间。玩法暂停时把动画器时间冻住，才能同步。不可见层在收集之前跳过。

提交器遍历活动的 `TilemapComponent` 实体，按层收集可见瓦片，用图集尺寸填 `SceneTilemapDraw` 头，并把实例数组推到 `SceneRenderParams` 上。它和精灵共享 **composite2DPass** 的录制。瓦片先画还是交错，取决于每个瓦片实例解析出的排序键。`FillAtlasFields` 拷贝边距、间距和瓦片像素尺寸，顶点着色器把瓦片下标换成 UV 的方式和离线工具一致。最大瓦片数用 `MaxTiles` 守住，超出就静默丢瓦片。大地图流式测试接近上限时，在调试构建里打日志。

提交器每一帧无状态。CPU 上除了组件存储，没有保留的 GPU 瓦片缓存。热点是块迭代，以及往实例数组里 push_back。在微优化 UV 数学之前先剖析。瓦片绘制头带着图集像素尺寸，顶点着色器把瓦片下标换成 UV 时，不必在 SPIR-V 里写死图集大小。不同实体上的多个瓦片地图组件并进一个池，再按层键全局排序。


### 上限与预算

`SceneRenderParams` 封顶 `MaxTilemapDraws` 和 `MaxTilemapTiles`。超出就写 stderr 并停止提交。大的开放地图需要块流式（第十二部分路线图）或更狠的剔除，而不是无界地加大静态池。打开寻路叠层剖析 `TilemapShowcase2DDemo`，看典型可见瓦片数相对池上限是多少。

Reserve 能减少重新分配。大地图应在演示 Load() 里预先 reserve 瓦片池。撞上 MaxTilemapDraws 会在提交中途中止层遍历。

**CPU 瓦片收集** 的预算要和 GPU 实例上传分开。256×256 的可见区域、一格一个实例，就是 6.5 万个实例。只要在 SSBO 容量内仍是一次绘制，但 memcpy 会痛。块剔除的目的，是把可见实例压到几千这个量级，让笔记本集成显卡也能 60 帧。`TilemapTileAnimatorComponent` 的瓦片动画按计时器更新格子 ID，只有脏块重新收集。碰撞网格（`TilemapGameplayGrid`）的内存把逻辑地图数据为物理复制一份。渲染池重建不得每帧重新分配玩法存储。

`MaxTiles` 和 `MaxSprites` 上限保护移动 GPU。桌面开发构建可以提高上限，发行值仍应保守。实例 SSBO 的字节数等于数量乘结构体步长。对照目标硬件上的 `minStorageBufferOffsetAlignment` 和最大 SSBO 范围留余量。每帧更新很多格子的瓦片动画，会把代价从 GPU 挪到 CPU 收集。把动画水面区域预算成小叠层，不要整片海洋层都动画。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### 共享的 tilemapTiles 池

**概念：** 瓦片网格与绘制实例

**决策：** 共享的 tilemapTiles 池

**为什么：** 很多层追加进一个 GPU 实例缓冲，比每层在 GPU 上各做一个向量分配更少。

**在 Afire 里：** `include/afire/engine/SceneRenderParams.hpp` 的 `SceneTilemapTileInstance`。

### 提交时 FillAtlasFields

**概念：** 瓦片 ID 到图集 UV

**决策：** 提交时 FillAtlasFields

**为什么：** 瓦片集的边距和间距在每个绘制头上处理一次，着色器保持通用。

**在 Afire 里：** `SceneTilemapSubmit.cpp` 第 18–36 行。

### SceneSpriteTileCull 的块循环

**概念：** 块剔除与可见性

**决策：** SceneSpriteTileCull 的块循环

**为什么：** 扫格子之前先用视锥拒绝整块 16×16。复杂度随块数，不随地图。

**在 Afire 里：** `SceneSpriteTileCull.cpp` 第 75–80 行。

### 每层一个 TilemapLayerSort

**概念：** 多层与排序模式

**决策：** 每层一个 TilemapLayerSort

**为什么：** 层内按 Y 排瓦片以处理重叠；绘制按登记表层顺序排。

**在 Afire 里：** `src/afire/scene/tilemap/TilemapLayerSort.cpp`。

### 提交器类加 VulkanTilemapPass

**概念：** SceneTilemapSubmit 管线

**决策：** 提交器类加 VulkanTilemapPass

**为什么：** 提交保持纯 CPU；通道只录制实例化四边形。

**在 Afire 里：** `src/afire/scene/SceneTilemapSubmit.cpp`，`Submit` 从第 64 行起。

### 固定的 MaxTilemapTiles 上限

**概念：** 上限与预算

**决策：** 固定的 MaxTilemapTiles 上限

**为什么：** 防止畸形地图把内存跑飞；逼你早点做剔除和流式设计。

**在 Afire 里：** 头文件里的 `SceneRenderParams::MaxTilemapTiles`。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Afire 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/scene/SceneTilemapSubmit.cpp`
- `src/afire/scene/SceneSpriteTileCull.cpp`
- `src/afire/render/sprites2d/VulkanTilemapPass.cpp`
- `include/afire/demo/TilemapShowcase2DDemo.hpp`

### 步骤 1 — 跑 TilemapShowcase2DDemo

基线层、自动瓦片、寻路。

### 步骤 2 — 读 FillAtlasFields

绘制头上的图集边距和间距。

*FillAtlasFields*

```cpp
// src/afire/scene/SceneTilemapSubmit.cpp (lines 18–36)
void FillAtlasFields(const TilemapComponent& tilemap, SceneTilemapDraw& draw) noexcept {
    draw.atlasTilesU = tilemap.GetAtlasTilesU();
    draw.atlasTilesV = tilemap.GetAtlasTilesV();
    if (const SharedPtr<Tileset>& tileset = tilemap.GetTileset(); tileset) {
        draw.atlasMarginPixels = tileset->GetMarginPixels();
        draw.atlasSpacingPixels = tileset->GetSpacingPixels();
        draw.atlasTilePixelWidth = tileset->GetTilePixelWidth();
        draw.atlasTilePixelHeight = tileset->GetTilePixelHeight();
        if (const SharedPtr<Texture2D>& atlas = tileset->GetAtlas(); atlas) {
            if (tileset->GetImagePixelWidth() > 0U && tileset->GetImagePixelHeight() > 0U) {
                draw.atlasTextureWidth = tileset->GetImagePixelWidth();
                draw.atlasTextureHeight = tileset->GetImagePixelHeight();
            } else {
                draw.atlasTextureWidth = atlas->GetWidth();
                draw.atlasTextureHeight = atlas->GetHeight();
            }
        }
    }
}
```

### 步骤 3 — 顺着 Submit 循环走

按层收集瓦片。

*SceneTilemapSubmit*

```cpp
// src/afire/scene/SceneTilemapSubmit.cpp (lines 102–150)
        for (std::uint32_t layerIndex = 0; layerIndex < tilemap->GetLayerCount(); ++layerIndex) {
            if (params.tilemaps.GetSize() >= SceneRenderParams::MaxTilemapDraws) {
                std::fprintf(
                        stderr,
                        "Afire: tilemap draw limit (%u) reached\n",
                        SceneRenderParams::MaxTilemapDraws);
                return;
            }

            const TilemapLayer& mapLayer = tilemap->GetLayer(layerIndex);
            if (!mapLayer.visible) {
                continue;
            }

            const std::uint32_t remainingTiles =
                    SceneRenderParams::MaxTilemapTiles -
                    static_cast<std::uint32_t>(params.tilemapTiles.GetSize());
            if (remainingTiles == 0) {
                std::fprintf(
                        stderr,
                        "Afire: tilemap tile pool limit (%u) reached\n",
                        SceneRenderParams::MaxTilemapTiles);
                return;
            }

            const std::uint32_t tileBegin = static_cast<std::uint32_t>(params.tilemapTiles.GetSize());
            const std::uint32_t appended = cull.CollectVisibleTiles(
                    worldMatrix,
                    tileWorldSize,
                    *tilemap,
                    layerIndex,
                    params.tilemapTiles,
                    remainingTiles,
                    tileAnimationTimeSeconds);
            if (appended == 0) {
                continue;
            }

            StableSortTilemapTileInstances(
                    params.tilemapTiles,
                    tileBegin,
                    appended,
                    mapLayer.sortMode,
                    worldMatrix,
                    tileWorldSize);

            SceneTilemapDraw draw{};
            draw.worldTransform = worldMatrix;
            draw.tileWorldSize = tileWorldSize;
```

### 步骤 4 — 看块视锥剔除

16×16 块的可见性。

*CollectVisibleTiles*

```cpp
// src/afire/scene/SceneSpriteTileCull.cpp (lines 46–80)
std::uint32_t SceneSpriteTileCull::CollectVisibleTiles(
        const Matrix4& world,
        const float tileWorldSize,
        const TilemapComponent& tilemap,
        const std::uint32_t layerIndex,
        Array<SceneTilemapTileInstance>& outTiles,
        const std::uint32_t maxTiles,
        const float tileAnimationTimeSeconds) const noexcept {
    if (layerIndex >= tilemap.GetLayerCount()) {
        return 0;
    }
    const TilemapLayer& layer = tilemap.GetLayer(layerIndex);
    if (!layer.visible) {
        return 0;
    }
    const std::uint32_t mw = tilemap.GetMapWidth();
    const std::uint32_t mh = tilemap.GetMapHeight();
    if (mw == 0 || mh == 0 || tileWorldSize <= 0.0F) {
        return 0;
    }

    Vector3 mapMin{};
    Vector3 mapMax{};
    ComputeTilemapWorldBounds(world, tileWorldSize, mw, mh, mapMin, mapMax);
    if (!IsAxisAlignedBoxVisible(mapMin, mapMax)) {
        return 0;
    }

    std::uint32_t appended = 0;
    const std::uint32_t chunkSize = kDefaultTilemapChunkSize;
    const std::uint32_t chunksX = (mw + chunkSize - 1U) / chunkSize;
    const std::uint32_t chunksY = (mh + chunkSize - 1U) / chunkSize;
    static constexpr float kChunkDepthPad = 0.05F;

    for (std::uint32_t cy = 0; cy < chunksY; ++cy) {
```

### 步骤 5 — 做一张程序化的 32×32 地图

平移时记下可见瓦片数。

### 步骤 6 — 加装饰层

第二层用更高的排序。

### 步骤 7 — 碰撞单独接线

TilemapGameplayGrid 与渲染池分开。

### 步骤 8 — 里程碑：随块数而不是随瓦片数

平移时绘制调用保持平坦。

## 5. 和引擎其余部分怎么接

瓦片地图和精灵一样画在 **HDR 场景通道**（第 1 章）。若在瓦片上放受光精灵，**二维光照** 会作用到那些精灵；瓦片本身用瓦片地图着色器。**视锥剔除**（第十二部分第 4 章）和 `SceneSpriteTileCull` 共用 `Frustum` 数学。**平台跳跃管线**（第 8 章）把瓦片地图和精灵一起提交。

**帧图提醒：** 模拟和组件更新发生在 `OnUpdate`；快照填充在 `OnRender` 或专门的提交里；GPU 工作在 `PresentFrame`。第十一部分和第十二部分没有任何一章从玩法里引入新的 Vulkan 调用，只是快照上的新数组，以及 `VulkanRenderer` 里的录制槽。每加一种绘制，都对照第十部分的 HDR 顺序：世界内容属于 HDR 子通道；显示 UI 属于色调映射之后。

瓦片地图和精灵共享 composite2DPass（第 1 章）。本章的视锥块剔除预告第十二部分的网格剔除：同一套视锥数学，粒度不同。碰撞网格喂给第十四部分的平台跳跃移动。导入 TMX 时，碰撞层和视觉层分开。

## 6. 陷阱与调试

- **改一个格子就重建整张地图** — 编辑器构建里只标脏块。
- **瓦片 ID 0 和空格** — Tiled 用 0 表示空；Afire 在收集时跳过零格子。
- **gid 的翻转位** — 瓦片集查找前掩掉翻转标志，否则 UV 镜像是错的。
- **地面和装饰用同一排序层** — 层与层之间会 z-fighting，alpha 也会打架。
- **超过 MaxTilemapTiles** — stderr 警告之后静默截断。池的预算要按关卡尺寸留。

**调试流程：** 画面不对时，抓 RenderDoc 并列出 (1) 通道名，(2) 附件格式，(3) 绑定的管线，(4) 一次失败绘制的推送常量或 SSBO 字节。和同一演示上的 Afire 抓帧对照。校验错误带 VUID，去查 Khronos 规范。在 CPU 侧记下快照数组大小（`sprites`、`tilemaps`、`draws`），常常能在进 GPU 调试之前发现提交是空的。

平移时记下可见瓦片数，是检查块包围盒是否坏掉的最快办法。Tiled 的 gid 翻转位必须在自动瓦片邻居查找之前剥掉。瓦片上限的静默丢弃很隐蔽。调试构建里 `PushBack` 失败时应断言。

## 7. 练习

1. 渲染 32×32 的程序化地图；平移摄像机时记下可见瓦片数。
2. 加第二层装饰；用 RenderDoc 事件顺序核对绘制顺序。
3. 打开草地自动瓦片。改一个墙格，确认邻居变体更新。
4. 对比关掉剔除和打开剔除时的瓦片绘制数（暂时让视锥始终可见）。
5. 对一层追 `SceneTilemapDraw` 的池切片（`tileBegin`、`tileCount`）。

## 小结

瓦片地图把可见瓦片实例收集进共享池，并做块视锥剔除，按层排序决定绘制顺序，再由 HDR 合成子通道里的 VulkanTilemapPass 录制。

---

下一章：[渲染层](05-render-layers-chi.md)。
