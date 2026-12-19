# 渲染层

> **跟着做的里程碑：** 两个重叠的半透明精灵每帧都按层稳定排序，不闪烁。

**本章你要学会：**

- 用 RenderLayerComponent 和登记表分配整数渲染层。
- 用 DrawableSortResolver 解析排序键，包括排序组。
- 在 GPU 录制之前，对精灵和瓦片绘制数组做稳定排序。

## 1. 要解决的问题

半透明的二维绘制需要 **可预期的顺序**。单靠深度缓冲，共面四边形和透明重叠都会失败。**渲染层** 是提交时算出的整数优先级，可选地用世界 Y 打破平局，再在 `VulkanSpritePass` 录制实例之前用稳定排序应用。

Afire 把解析收在 `DrawableSortResolver` 里。里程碑：不同层上两个重叠精灵始终以同一种方式合成，帧与帧之间不闪。

## 1b. 概念深挖 — 半透明重叠靠排序键，不靠深度

### 对半透明来说，Vulkan 的提交顺序就是合成顺序

单靠深度缓冲，共面四边形和透明重叠都会失败。Afire 在提交时给每个二维可绘制物一个解析后的排序键：层顺序、层内顺序、可选的世界 Y 平局打破，然后在 GPU 录制之前做稳定排序：

```cpp
// src/afire/scene/submit/DrawableSortResolver.cpp (lines 81–94)
ResolvedDrawableSort DrawableSortResolver::Resolve(const GameObject& drawable, const std::int32_t nativeOrder) noexcept {
    const SortingGroupComponent* sortingGroup = FindNearestSortingGroup(drawable);
    resolved.key.sortingLayerOrder = ResolveLayerSortingOrder(drawable, sortingGroup);
    const std::int32_t localOrder = ResolveLocalOrderInLayer(drawable, nativeOrder);
    if (sortingGroup != nullptr) {
        const std::int64_t combined =
                static_cast<std::int64_t>(sortingGroup->GetSortingOrder()) + static_cast<std::int64_t>(localOrder);
        resolved.key.sortingOrder = SaturateSortingOrder(combined);
    } else {
        resolved.key.sortingOrder = localOrder;
    }
    resolved.worldYAnchor = ResolveWorldYAnchor(drawable, sortingGroup);
    return resolved;
}
```

### SortingGroupComponent 把角色部件打成一批

沿父链走到最近的启用排序组。平台跳跃角色的帽子、身体和武器对瓦片地图作为一个整体排序，同时保住内部顺序。`RenderLayerRegistry` 在启动时把命名层 ID 映射成全局整数。

### 稳定排序防止帧与帧之间闪烁

键相等时保留上一次排序的提交顺序。两个精灵共享层和 sortOrder 时，重叠要可复现，这一点很关键。`SceneSpriteSortMode::SortOrderThenWorldY` 加上世界 Y 锚点，给单靠层不够的俯视游戏用。

## 2. 核心概念

### 为什么要有排序键

没有明确的 **绘制顺序**，半透明精灵和瓦片层会不可预期地交错：前景道具闪到玩家后面，重叠角度一变贴花就消失。通道内的 Vulkan 绘制顺序就是 **提交顺序**，除非你按深度排。单靠深度对半透明不够。

Afire 在提交时给每个二维可绘制物一个 **排序键**：`sortingLayerOrder`（来自登记表的全局层）、`sortOrder`（层内顺序），以及可选的 `sortWorldY`，给横版做伪深度。键对每个实体解析一次，稳定排序，然后录制。玩法不在 GPU 工作期间排序。

顺序未定义时，XY 共面的半透明精灵会 Z 冲突。用 sortOrder 或很小的 Z 偏移分开。三维不透明网格现在也在 **`SceneDrawItem::drawableSort`** 上带排序键，并经 **`SceneRenderQueue`** 用和二维可绘制物相同的 **`DrawableSortResolver`** 规则排序。通道顺序仍然把网格绘制和精灵通道分开。

透明绘制没有一个从所有角度看都正确的单一深度顺序。**排序键** 编码的是美术意图：背景山丘在层 0，角色在 10，前景藤蔓在 20。没有键时，插入顺序一变，半透明重叠就会帧与帧闪烁。排序键是提交时算的整数，不是实体创建时算的。玩法可以在收集的那一帧，把拾取物精灵抬到层 99。深度缓冲仍然让精灵相对不透明地形做解析；排序键只在共面或深度相近的精灵之间排序。把层的范围做成一张表，美术和工程共用。

多人回放和视频抓取需要 **确定的重叠**。稳定排序加上明确的层整数，同一场景在不同机器上可复现。两个美术把无关物体放在同一层时，建立第二级 `sortOrder` 平局打破，不要在里程碑中途重编号全局层。写下层预算：背景 0–9，玩法 10–29，特效 30–49，前景 50 以上，作为横版的起点约定。


### DrawableSortResolver 的层次

`DrawableSortResolver::Resolve` 把 ECS 组件合成 `ResolvedDrawableSort`：

| 输入 | 效果 |
|-------|--------|
| `RenderLayerComponent` | 命名层经登记表变成 `sortingLayerOrder` |
| 祖先上的 `SortingGroupComponent` | 把子节点按组顺序成批（Unity 风格） |
| 原生顺序（`SpriteComponent::sortOrder`） | 没有显式层内顺序覆盖时使用 |
| 世界 Y 锚点 | `SceneSpriteSortMode::SortOrderThenWorldY` 的平局打破 |

沿父链走时，最近的启用排序组获胜。这样“角色”组可以把帽子、身体和武器放在一起，同时仍相对瓦片地图排序。

RenderLayerRegistry 单例在启动时加载命名层。层 id 打错字会退回默认顺序。父节点上的 SortingGroupComponent 把子节点批到组顺序加上局部顺序。

`DrawableSortResolver::Resolve` 把父级 **SortingGroupComponent** 覆盖、每个组件的 `sortOrder` 和登记表默认值，合并成 `ResolvedDrawableSort` 键。排序组让你把角色的身体、武器和帽子成批，不必手工微调顺序。除非显式覆盖，子节点继承组的层。世界 Y 锚点为单靠层不够的俯视游戏打破平局。解析器在提交期间对每个实体跑，不在渲染期间跑。录制路径只读扁平数组。加一种新的可绘制类型时，调用同一个解析器，精灵、瓦片和粒子的策略才一致。

配置了的话，父级 **SortingGroupComponent** 会覆盖子节点的 sortOrder。除非组策略另有说法，子节点仍贡献世界 Y 锚点做平局打破。在单测里写下优先级：组层为 5 的子节点 sortOrder 为 100，解析结果是组层，不是 100。解析器对每种可绘制类型用同一套 API。若扩展引擎、把粒子纳入自定义排序策略，就用粒子组件适配器调用 Resolve。


### 稳定排序的语义

Afire 对精灵和瓦片数组用 **稳定插入排序**。键相等时，保留世界遍历的插入顺序。不稳定排序会让共享同一层和同一排序的两个精灵 **帧与帧闪 alpha**。

```cpp
SceneSubmitDetail::StableSortSprites(params.sprites, params.spriteSortMode);
StableSortTilemapDraws(params.tilemaps);
```

`SceneSpriteSortMode` 决定世界 Y 是否在排序之后打破平局。`TilemapShowcase2DDemo` 在提交时传入 `SortOrderThenWorldY`。把项目的模式写在提交调用里。混合三维和二维的游戏，对 UI 世界精灵常常只用排序顺序。

没有稳定性的 std::sort 会闪。Afire 有意用插入排序辅助。演示的 Render 把 SceneSpriteSortMode 枚举传给 StableSortSprites。

`StableSortSprites` 在键相等时保留 **相对顺序**。两滴雨共享层和 Y、却按画家顺序生成时，这一点很关键。不稳定排序会在帧之间交换相等元素，重叠的半透明上就会闪。Afire 在全部实例收集完之后，对精灵数组用稳定排序。`SceneRenderParams` 上的排序模式枚举，为不同游戏类型选择 Y 平局打破是升序还是降序。不要在 GPU 上传之后再排。调试 RenderDoc 实例检视里的过度绘制时，SSBO 顺序必须和排好的 CPU 数组一致。

稳定排序是 O(n log n)，常数比不稳定排序高。几千个精灵可以接受；没有基数排序替代时，不适合上百万粒子。场景参数上的 `spriteSortMode` 为俯视或平台跳跃选择 Y 升序或降序。每个演示设一次，不要按实体设。调试排序时，只对重叠的那一对记下键 `(sortingLayerOrder, sortOrder, sortWorldY, stableIndex)`，减少日志刷屏。


### RenderLayerRegistry 的策略

命名层（`"Background"`、`"Entities"`、`"Foreground"`）在加载时映射成整数 `sortingLayerOrder`。留下 **空隙**（0、100、200），设计师插入类别时不必重编号所有东西。组件存层 id，以及可选的显式层内顺序。

`RenderLayers2DDemo` 写下了混合场景的默认策略：地面瓦片低，实体居中，特效高。第八部分的粒子常常在 HDR 通道里排在精灵之后，有效层最高。加法闪光不应被偶然的排序键挡住。

sortingLayerOrder 是 int16。解析器里的饱和算术，防止组合组和局部顺序时溢出。

中央登记表把 **命名层** 分配成整数优先级：“Background”、“Default”、“Foreground”、“UIWorld”。登记表避免美术在五十个预制体里手打魔数。若扩展导入，TMX 自定义属性可以引用登记表名字。Afire 演示直接用组件字段。层不跨渲染通道：层 100 的精灵仍画在 HDR 合成里，不会画到不透明网格上面，除非你同时改通道顺序。登记表文档应列出哪些层接收第 2 章的光照模式，哪些为了性能保持无光照。

名字到整数的映射应当 **由数据驱动**，来自构建时生成的 JSON 或头文件表，设计师加层就不必重编译 C++。组件挂上时层名无效，开发期应大声失败。静默退回默认层，会把预制体配错藏到几周后半透明重叠看起来不对。


### 通道顺序和层键是两回事

渲染层控制的是二维合成通道 **内部** 的顺序。**帧图** 仍然排列通道类型：

```text
不透明三维 → 半透明三维 → 瓦片 → 精灵 → 粒子 → 色调映射 → 屏幕 UI
```

排序层为 999 的网格仍在不透明通道里、任何精灵之前画。层不能把绘制搬过通道边界。把三维地形（第十二部分）和二维叠层混在一起时，地形是不透明网格；精灵只在彼此之间排序。只有深度和提交顺序与你的 2.5D 摄像机对齐，它们才会出现在地形之上或之下。

粒子在 composite2D 之后。除非插入自定义通道，特效总在精灵上面。半透明网格在二维合成之前。玻璃通过深度挡住精灵。

通道顺序比层键 **更粗**：阴影 → 不透明 → 半透明网格 → 二维合成 → 粒子 → 后处理。层键只在二维合成桶内排序。指望精灵层和不透明网格绘制交错，需要网格透明或改网格渲染队列，单靠精灵层不够。配置之后，瓦片层和精灵层共享排序键命名空间。平台跳跃场景里，把 TMX 层顺序和精灵登记表优先级对齐。帧图应同时画出通道边界和层范围，方便新的渲染工程师上手。

第八部分的粒子常常在 composite2D 之后渲染。它们的排序键在粒子通道语境里，不在精灵层命名空间里，除非你有意统一策略。不透明地形和精灵之间的半透明 **网格** 需要网格渲染队列或单独子通道。精灵层 999 不能画在两次网格通道之间。帧图文档应把通道边界当作第一级，把层表当作通道内的第二级排序。


### TMX 自定义属性

Tiled 层属性可以编码 `renderLayer` 字符串，导入时解析进 `TilemapLayer` 的排序字段。自动瓦片和动画组件不改排序键。改排序键的只有层元数据和 `DrawableSortResolver` 的输出。编辑器管线（第十三部分）应暴露与 `RenderLayerRegistry` 条目匹配的层名，避免静默默认把装饰倒进层 0。

导入管线把 TMX 层属性映射到排序字段。在模板说明里给关卡设计师写下属性名。

Tiled 自定义属性以字符串形式导出在对象和瓦片上。Afire 导入器可以在加载时把 `sortingLayer` 属性映射到组件字段。在地图模板文件里写下必需的属性名。自动瓦片层和碰撞层常常住在不可见层上，排序优先级不同。在 Tiled 里把层可见性关掉，但保留碰撞导出。gid 里的翻转和旋转位影响邻居自动瓦片掩码。在导入时、自动瓦片求值之前应用变换，不要留到渲染。TMX 文件用对 git 友好的换行做版本管理。大地图 diff 很差。正式项目可以考虑按块拆地图文件。

Tiled 的导出脚本可以在对象上嵌入 **afire:sortingLayer** 字符串。地图导入器把它们读进 `SpriteComponent` 或瓦片对象生成器。加自定义属性时，在仓库文档里给 TMX 模式做版本，关卡设计师才能同步工具模板。翻转位置位、高于 0x80000000 的全局瓦片 ID，属性查找前要掩掉。放在一个共享的 ImportTiledGid 辅助里处理。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### 在提交时解析，不在录制时解析

**概念：** 为什么要有排序键

**决策：** 在提交时解析，不在录制时解析

**为什么：** CPU 每帧对普通数组排一次。GPU 看到的是确定顺序。

**在 Afire 里：** `SceneSubmit.cpp` 精灵循环第 351–371 行。

### 集中的静态解析器

**概念：** DrawableSortResolver 的层次

**决策：** 集中的静态解析器

**为什么：** 精灵和瓦片共用一份实现，排序逻辑不复制。

**在 Afire 里：** `src/afire/scene/DrawableSortResolver.cpp` 第 81–95 行。

### 插入排序辅助

**概念：** 稳定排序的语义

**决策：** 插入排序辅助

**为什么：** 键相等时的确定顺序，防止叠在一起的精灵闪 alpha。

**在 Afire 里：** `SceneSubmitDetail::StableSortSprites`。

### 带空隙的命名层

**概念：** RenderLayerRegistry 的策略

**决策：** 带空隙的命名层

**为什么：** 设计师可以在 250 加 ForegroundVFX，而不必挪动 100 上的 Entities。

**在 Afire 里：** `include/afire/scene/RenderLayerRegistry.hpp`。

### 帧图单独成文

**概念：** 通道顺序和层键是两回事

**决策：** 帧图单独成文

**为什么：** 层不能越过通道边界。避免误以为层 999 能盖过不透明地形。

**在 Afire 里：** `VulkanRenderer.cpp` HDR 录制顺序第 299–328 行。

### 导入时映射层

**概念：** TMX 自定义属性

**决策：** 导入时映射层

**为什么：** 排序策略写在 Tiled 里，随地图文件走。代码默认只是后备。

**在 Afire 里：** `TilemapLayerSort.cpp` 的排序模式枚举。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Afire 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/scene/DrawableSortResolver.hpp`
- `src/afire/scene/DrawableSortResolver.cpp`
- `src/afire/scene/tilemap/TilemapLayerSort.cpp`
- `include/afire/demo/RenderLayers2DDemo.hpp`

### 步骤 1 — 读 DrawableSortResolver API

层和排序组的规则。

*DrawableSortResolver*

```cpp
// include/afire/scene/DrawableSortResolver.hpp (lines 11–35)
/**
 * Resolves effective 2D draw order for sprites and tilemaps from the ECS hierarchy.
 *
 * - <c>RenderLayerComponent</c> selects a named layer and optional order-in-layer.
 * - <c>SortingGroupComponent</c> on an ancestor batches descendants at the group's order
 *   (Unity Sorting Group semantics: nearest enabled group wins).
 * - Drawable-native order (<c>SpriteComponent::sortOrder</c>, <c>TilemapComponent::sortOrderBase</c>)
 *   is used when no <c>RenderLayerComponent</c> overrides order-in-layer.
 */
class DrawableSortResolver {
public:
    [[nodiscard]] static ResolvedDrawableSort Resolve(const GameObject& drawable, std::int32_t nativeOrder) noexcept;

private:
    [[nodiscard]] static const SortingGroupComponent* FindNearestSortingGroup(const GameObject& drawable) noexcept;
    [[nodiscard]] static std::int16_t ResolveLayerSortingOrder(
            const GameObject& drawable,
            const SortingGroupComponent* sortingGroup) noexcept;
    [[nodiscard]] static std::int32_t ResolveLocalOrderInLayer(
            const GameObject& drawable,
            std::int32_t nativeOrder) noexcept;
    [[nodiscard]] static float ResolveWorldYAnchor(
            const GameObject& drawable,
            const SortingGroupComponent* sortingGroup) noexcept;
};
```

### 步骤 2 — 看 Resolve 的实现

sortingLayerOrder 和 sortOrder。

*Resolve*

```cpp
// src/afire/scene/DrawableSortResolver.cpp (lines 81–95)
ResolvedDrawableSort DrawableSortResolver::Resolve(const GameObject& drawable, const std::int32_t nativeOrder) noexcept {
    ResolvedDrawableSort resolved{};
    const SortingGroupComponent* sortingGroup = FindNearestSortingGroup(drawable);
    resolved.key.sortingLayerOrder = ResolveLayerSortingOrder(drawable, sortingGroup);
    const std::int32_t localOrder = ResolveLocalOrderInLayer(drawable, nativeOrder);
    if (sortingGroup != nullptr) {
        const std::int64_t combined =
                static_cast<std::int64_t>(sortingGroup->GetSortingOrder()) + static_cast<std::int64_t>(localOrder);
        resolved.key.sortingOrder = SaturateSortingOrder(combined);
    } else {
        resolved.key.sortingOrder = localOrder;
    }
    resolved.worldYAnchor = ResolveWorldYAnchor(drawable, sortingGroup);
    return resolved;
}
```

### 步骤 3 — 跟着精灵提交的排序字段走

解析之后 StableSortSprites。

*精灵排序*

```cpp
// src/afire/scene/SceneSubmit.cpp (lines 351–371)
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

### 步骤 4 — 跑 RenderLayers2DDemo

不同层上的重叠精灵。

### 步骤 5 — 重叠测试

层 10 和层 20 的半透明重叠。

### 步骤 6 — 加上 SortingGroupComponent

把子精灵打成一批。

### 步骤 7 — 写下帧图和层策略

通道顺序，加上层范围表。

### 步骤 8 — 里程碑：确定的半透明重叠

五分钟内不闪。

## 5. 和引擎其余部分怎么接

层把 **精灵**（第 1 章）和 **瓦片地图**（第 4 章）接在一起。**粒子**（第八部分）通常是最高的 HDR 层。**屏幕 UI**（第 6 章）是色调映射之后的单独通道，登记表层用不上。**三维地形**（第十二部分）用不透明通道，不用精灵排序键。

**帧图提醒：** 模拟和组件更新发生在 `OnUpdate`；快照填充在 `OnRender` 或专门的提交里；GPU 工作在 `PresentFrame`。第十一部分和第十二部分没有任何一章从玩法里引入新的 Vulkan 调用，只是快照上的新数组，以及 `VulkanRenderer` 里的录制槽。每加一种绘制，都对照第十部分的 HDR 顺序：世界内容属于 HDR 子通道；显示 UI 属于色调映射之后。

排序键作用在 HDR 二维合成内部，不跨不透明地形（第十二部分）。粒子（第八部分）通常靠层策略排在精灵上面。屏幕 UI（第 6 章）完全忽略精灵层登记表。

## 6. 陷阱与调试

- **透明需要在层内排序** — 同一层、同一顺序，就要靠美术纪律。
- **不稳定排序** — 半透明绘制上不要用没有相等键策略的 `std::sort`。
- **指望层跨过通道** — 单靠层 id，精灵不能排到不透明网格上面。
- **根上忘了 SortingGroup** — 子节点可能在层中途和无关精灵交错。
- **正交俯视却用了世界 Y 模式** — Y 平局打破可能不符合设计意图；明确选择排序模式。

**调试流程：** 画面不对时，抓 RenderDoc 并列出 (1) 通道名，(2) 附件格式，(3) 绑定的管线，(4) 一次失败绘制的推送常量或 SSBO 字节。和同一演示上的 Afire 抓帧对照。校验错误带 VUID，去查 Khronos 规范。在 CPU 侧记下快照数组大小（`sprites`、`tilemaps`、`draws`），常常能在进 GPU 调试之前发现提交是空的。

半透明共面叠层上，稳定排序没有商量余地。若子节点又设了很高的 sortOrder，父级 SortingGroup 的覆盖会让人困惑。在 DrawableSortResolver 的测试里写下优先级。

## 7. 练习

1. 在层 10 和层 20 上画重叠精灵。录像，确认不闪。
2. 给装饰层加 TMX 的 `renderLayer` 属性，确认导入设置了 `sortingLayerOrder`。
3. 列出完整顺序：不透明网格、半透明网格、瓦片、精灵、粒子、UI。
4. 暂时关掉稳定排序，观察闪烁，然后改回来。
5. 对同一层上 `sortOrder` 不同的两个精灵，记下 `DrawableSortKey`。

## 小结

渲染层是提交时由 DrawableSortResolver 解析的整数优先级，在二维通道录制之前用稳定排序应用。帧图里的通道类型顺序仍然独立。

---

下一章：[屏幕 UI](06-screen-ui-chi.md)。
