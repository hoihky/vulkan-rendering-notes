# SceneRenderParams 字段参考

> **同步动手里程碑：** 任意一个快照字段，用不到五次搜索就能从 ECS 追到 GPU 消费者。

**你将学会：**

- 从一个头文件看清 CPU→GPU 的帧契约。
- 知道每个主要字段组被哪条渲染通道消费。
- 按提交 → GPU 管线的顺序扩展这个结构体。

## 1. 我们要解决的问题

从第 II 部分起，`SceneRenderParams` 是模拟和 GPU 之间的**通用语言**。查 bug 时你需要一张地图：哪个数组喂给哪条通道，哪个组件填哪个字段——不必把前面每一部分重读一遍。

Spark 的头文件是事实来源；你的引擎可以改类型名，但应当保留这里记录的**角色**。

附录第 2 章是给正在做的开发用的——给它加书签。卡在第 XV–XVI 部分某一章中间时，先在附录里搜，再回去重读前面整部分。在 Spark 名字旁边留一列本地笔记，记下你改过的类型名。

任何改动 `SceneSubmit`、描述符布局或 `RecreateSwapchain` 的 PR 之后，安排 30 分钟刷新附录。

调试缺绘制时，把 `SceneRenderParams.hpp` 和这份附录并排打开——字段对照表把头文件名字映射到收集函数，不必把整个 SceneSubmit.cpp 再搜一遍。

## 2. 核心概念

### CPU→GPU 帧契约

`SceneRenderParams` 是每一帧、对那个飞行槽**不可变**的快照：

```text
ECS + simulation  →  SceneSubmit Fill*  →  SceneRenderParams  →  VulkanRenderer
```

玩法从不碰描述符。渲染器读数组，并写 UBO / SSBO / 描述符更新。第 II 部分引入这个结构体；第 IV–XII 部分扩展了字段——这份附录把结果画出来。

### 相机与太阳块

顶层字段驱动场景 UBO 和光照：

| 字段 | GPU 消费者 |
|-------|----------------|
| `viewProjection`、`cameraPositionWorld` | SceneUBO 绑定 0 |
| `lightDirectionWorld`、`lightColor`、`lightIntensity` | scene.frag 里的太阳项 |
| `ambientColor`、`lightingProfile`、`timeOfDay` | 半球 / 一天中的时刻 |
| `directionalShadowsEnabled`、阴影偏移字段 | CSM 路径 |

由 `TryFillSceneCameraFromWorld` 和提交开头的光照解析辅助函数填入。

### 绘制列表数组

| 数组 | 通道 |
|-------|------|
| `draws` / `transparentDraws` | 前向场景不透明 / 透明（`SceneDrawListSorter` 把透明分出去） |
| `meshInstancedBatches` / `meshInstances` | 刚体实例化路径（`scene_instanced.vert`，SSBO 绑定 16） |
| `sprites` | HDR 精灵通道 |
| `tilemapTiles` + 瓦片地图绘制 | 瓦片地图通道 |
| `particles` | 粒子通道 |
| `pointLights` / `spotLights` | 分簇 SSBO 上传 |
| `screenUi` | 色调映射之后的 UI |

排序策略（`SceneSpriteSortMode`、`SceneTransparentSortMode`、每条绘制的 `drawableSort` / `SceneRenderQueue`）活在参数上——提交在录制之前排序。

### 受光提交 API（Spark 主分支）

| 调用 | 何时 |
|------|------|
| `world.Rendering().SubmitLit` | 默认三维示例渲染——填充并 `SetSceneRenderParams` |
| `world.Rendering().SubmitLitWithCamera` | ECS 主相机解析 |
| `world.Rendering().FillLit` | 编辑器：收集之后再补 `SceneRenderParams` |
| `FillStandardLitSceneFromWorld` | 遗留；内部与 `FillLit` 相同 |

见第 II 部分第 11 章，以及 Spark 的 `docs/LIT_RENDER_API.md`。

### 纹理数组打包

`sceneTextures` —— 最多 16 个 `SharedPtr<Texture2D>`。每条绘制项带一个 `textureLayer` 索引，指向数组。`FindOrAddSceneTexture` 在提交期间去重——同一个纹理指针 → 同一层。

法线 / ORM / 自发光层对每个 `SceneDrawItem` 可选——来自第 IV / VII 部分的 glTF PBR 路径。

### 后处理与屏幕空间字段

`ssaoEnabled`、半径、偏移、强度——第 X 部分的屏幕空间通道从参数或派生的 uniform 包读取。`exposure` 和色调映射相关的覆盖接到 `HdrTonemapPass`。

后处理**体积**（第 X 部分）可能在提交返回之前解析进参数标志——并不总是和组件绘制项一一对应。

### 扩展策略

要加玩法看得见的渲染数据：

```text
1. Add field to SceneRenderParams
2. Fill in SceneSubmit from component(s)
3. Extend VulkanSceneUniformWriter or pass record
4. Update GLSL UBO/SSBO if needed
```

绝不要把 Vulkan 类型加进参数。绝不要跳过第 1 步、从玩法直接写 GPU——测试和脚本边界会破。

### 透明绘制排序

`transparentDraws` 在录制之前按深度或材质策略排序——排序错了，透视物体的顺序就不对。不透明的 `draws` 从前到后，便于早期 Z；透明通常从后到前。

加叶片卡片时，确认它们追加到哪个数组——放错桶会打破深度写入的假设。

### 一天中的时刻与光照配置

`useTimeOfDay` 和 `lightingProfile` 会互相影响——室外预设启用太阳弧；过场仍然可以显式覆盖 `lightDirectionWorld`。两者都设置时，在 `ResolveSceneLightingFromParams` 里写清哪个字段赢。

### 雾与后处理开关

`fogEnabled` 的数据路径可能在 GPU 实现完整雾之前就存在——参数字段先留着；在示例里打开之前，确认着色器真的消费它。曝光覆盖和预设也一样。

调试黑屏时，打出 `draws.size()` 和 `sceneTextures.size()`——相机有效但绘制为空，问题在提交，不在参数结构体的大小。

### 拷贝与引用语义

`SetSceneRenderParams` 拷贝整个结构体——大的 vector 每次 Present 都会复制一份。学习规模（少于 500 条绘制）可以接受；生产环境可以用双缓冲的 shared_ptr 指向不可变快照，以便多线程提交。

### SceneRenderParams 字段对照表

| 字段组 | 关键字段 | 谁填 | 谁消费 |
|-------------|------------|-----------|-------------|
| 相机 | viewProjection、cameraPositionWorld、viewportSize | TryFillSceneCameraFromWorld | SceneUBO、所有通道 |
| 太阳 | lightDirectionWorld、lightColor、lightIntensity | ResolveSceneLighting | scene.frag |
| 环境 | ambientColor、lightingProfile、timeOfDay | 光照解析 + 一天中的时刻 | scene.frag、精灵 |
| 阴影 | directionalShadowsEnabled、shadowBias、cascadeBlend | 提交 + 阴影通道 | scene.frag 绑定 3 |
| 不透明绘制 | draws[] SceneDrawItem | 网格收集 | RecordSceneOpaque |
| 透明 | transparentDraws[] | 网格收集 + 排序 | RecordSceneTransparent |
| 精灵 | sprites[]、spriteSortMode | 精灵收集 + 排序 | 精灵通道 |
| 瓦片地图 | tilemapTiles[]、tilemapDraws[] | 瓦片地图提交器 | 瓦片地图通道 |
| 粒子 | particles[] | 粒子收集 | 粒子通道 |
| 光源 | pointLights[]、spotLights[] | 光源组件 | 分簇 SSBO |
| 纹理 | sceneTextures[16] | FindOrAddSceneTexture | 绑定 1 数组 |
| 后处理 | ssaoEnabled、exposure、ssaoRadius | 后处理体积 + 相机 | SSAO、色调映射 |
| 屏幕 UI | screenUi[] | ScreenUi 收集 | ScreenUi 通道 |

**SceneDrawItem 关键字段：** modelMatrix、meshId、materialLayer、textureLayer、skinPaletteOffset、flags（投射 / 接收阴影）。

在头文件里搜 `struct SceneRenderParams`——你加了字段却没在同一个 PR 里更新这张表，附录就会落后。

### SceneDrawItem 字段参考

`params.draws[]` 里的每个 `SceneDrawItem` 携带 GPU 录制的输入：

| 字段 | 类型角色 | 收集时设置 | 录制时读取 |
|-------|-----------|---------------|----------------|
| modelMatrix | float4x4 | TransformComponent | push constant |
| meshId | uint | MeshComponent 注册表 | 绑定顶点 / 索引缓冲 |
| materialLayer | uint | MaterialComponent | push / UBO |
| textureLayer | int | FindOrAddSceneTexture | push，绑定 1 的索引 |
| normalLayer | int | 材质法线贴图 | push |
| ormLayer | int | 材质 ORM | push |
| emissiveLayer | int | 材质自发光 | push |
| skinPaletteOffset | int | SkinnedMesh + Animator | SSBO 偏移 |
| flags | uint 位掩码 | 网格 + 投射阴影 | 剔除 + 阴影通道 |

**标志位掩码（典型）：**

```text
kSceneShadowCast   = 1 << 0
kSceneShadowReceive = 1 << 1
kSceneTransparent  = 1 << 2
```

放错桶（`draws` 对 `transparentDraws`）会打破排序——透明物体进了不透明数组，如果材质是不透明的，仍然会写深度。

调试缺绘制：记下收集跳过的原因——空网格、组件被禁用、视锥剔除失败（第 XII 部分）、缩放为零的变换。

### 光照解析优先级表

多个来源同时设置太阳 / 天空时，`ResolveSceneLightingFromParams` 按优先级应用：

| 优先级 | 来源 | 设置的字段 |
|----------|--------|------------|
| 1 | 显式方向光组件 | lightDirectionWorld、lightColor |
| 2 | 一天中的时刻系统 | 太阳弧、环境渐变 |
| 3 | lightingProfile 预设 | 室外 / 室内默认值 |
| 4 | 硬编码回退 | ThreeDDemo 的默认太阳 |

过场在持续期间写方向光组件来覆盖一天中的时刻——在场景脚本里写明这次覆盖。忘了清掉覆盖，夜景会卡在正午的太阳上。

参数上的 `useTimeOfDay` 标志启用太阳弧——关掉它并不会把太阳清零；显式方向仍然生效。光照“无视”编辑器里的一天中时刻滑条时，去搜解析函数——常常是相机装置实体上有显式方向光。

环境光和太阳分开缩放——室内配置降低 ambientColor，而不改变阴影方向。SSAO 强度和环境光互相影响——环境很暗再加很强的 SSAO 会把中间调压死；在示例 17 里一起调。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 在哪里落实。

### SceneRenderParams.hpp 单头文件

**对应概念：** CPU→GPU 帧契约

**决策：** SceneRenderParams.hpp 单头文件

**原因：** 所有快照类型一个搜索目标——SceneDrawItem、SceneSpriteDraw、光源。

**在 Spark 里：** `include/spark/engine/SceneRenderParams.hpp`。

### SceneSubmit 的 Fill* 模块

**对应概念：** 绘制列表数组

**决策：** SceneSubmit 的 Fill* 模块

**原因：** 每个子系统收集进参数——渲染器保持 O(绘制数)，而不是 O(实体数)。

**在 Spark 里：** `src/spark/scene/SceneSubmit.cpp`。

### TryFillSceneCameraFromWorld

**对应概念：** 相机与太阳块

**决策：** TryFillSceneCameraFromWorld

**原因：** 集中解析相机——避免每个示例重复视图 / 投影数学。

**在 Spark 里：** 在标准受光填充的开头调用。

### FindOrAddSceneTexture

**对应概念：** 纹理数组打包

**决策：** FindOrAddSceneTexture

**原因：** 一帧内各次绘制的层索引稳定——无绑定风格的数组需要这个。

**在 Spark 里：** SceneSubmit.cpp 里的 lambda `findOrAddTexture`。

### 快照里没有 GPU 句柄

**对应概念：** 扩展策略

**决策：** 快照里没有 GPU 句柄

**原因：** 参数可以序列化，便于回放调试，以及以后的网络快照实验。

**在 Spark 里：** 第 XIII 部分序列化的是组件，不是参数。

### PR 规则：加参数字段时更新表

**对应概念：** SceneRenderParams 字段对照表

**决策：** PR 规则：加参数字段时更新表

**原因：** 过期的附录比没有附录更糟——字段表和 SceneSubmit 放在同一个 PR。

**在 Spark 里：** include/spark/scene/SceneRenderParams.hpp。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Spark 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/engine/SceneRenderParams.hpp`
- `src/spark/scene/SceneSubmit.cpp`
- `src/spark/render/scene/VulkanSceneUniformWriter.cpp`

### 第 1 步 —— 扫一眼 SceneRenderParams 顶层结构体

从 viewProjection 读到雾——注意默认值。

*SceneRenderParams 的核心字段，以及阴影 / SSAO 开关*

```cpp
// include/spark/engine/SceneRenderParams.hpp (lines 299–340)
struct SceneRenderParams {
    static constexpr std::uint32_t MaxSceneTextures = 16;
    /** Must match GPU clustered lights SSBO capacity. */
    static constexpr std::uint32_t MaxPointLights = 256;

    Matrix4 viewProjection{};
    Array<SceneDrawItem> draws;
    /** Alpha-blended lit meshes (after opaque <c>draws</c>, before sprites). */
    Array<SceneDrawItem> transparentDraws;
    /** Textures packed into a GPU 2D array (same order as textureLayer indices in draws). Max 16. */
    Array<SharedPtr<Texture2D>> sceneTextures;
    /** Normalized; direction from a surface point toward the light (N·L). */
    Vector3 lightDirectionWorld{0.35F, 0.92F, 0.18F};
    Vector3 cameraPositionWorld{};
    Vector3 lightColor{1.0F, 0.97F, 0.9F};
    float lightIntensity = 0.92F;
    Vector3 ambientColor{0.05F, 0.055F, 0.07F};
    /**
     * When true, the renderer builds a directional shadow map from lightDirectionWorld and modulates sun BRDF.
     * When false, sun lighting is unshadowed (cheaper; useful for 2D-style ortho scenes).
     */
    bool directionalShadowsEnabled = true;
    /** When true, point/spot lights with <c>castsShadow</c> render shadow maps (capped per frame). */
    bool punctualShadowsEnabled = true;

    /** Screen-space ambient occlusion applied before tonemap (requires retained scene depth). */
    bool ssaoEnabled = true;
    float ssaoRadius = 0.35F;
    float ssaoBias = 0.02F;
    float ssaoStrength = 0.65F;
    /** Depth bias for shadow map compare (tune if you see acne). */
    float shadowBias = 0.0026F;
    /**
     * Extra shadow compare bias on grazing angles (meters-scale coefficient in scene.frag): adds
     * `shadowNormalBias * 0.22 * (1 - N·L)` to the depth bias. Does **not** move the world position before
     * `worldToShadowClip` (that broke UV vs depth consistency). Tune with `shadowBias` for acne vs Peter-panning.
     */
    float shadowNormalBias = 0.048F;
    /**
     * When true, scene.frag flips shadow-map V when sampling (`uv.y = 1 - uv.y`). Packed into GPU `viewportSize.w`
     * (xy remain framebuffer size). Enable on stacks where depth-compare sampling row order does not match NDC→UV
     * (often MoltenVK / Metal); if shadows look vertically mirrored or missing on the ground, toggle this.
```

### 第 2 步 —— 读嵌套的绘制类型

弄清 SceneDrawItem 的 PBR 字段，以及 SceneSpriteDraw 的排序键。

*光源、粒子、精灵绘制结构体*

```cpp
// include/spark/engine/SceneRenderParams.hpp (lines 62–128)
struct ScenePointLight {
    Vector3 positionWorld{};
    float range = 8.0F;
    Vector3 color{1.0F, 1.0F, 1.0F};
    float intensity = 1.0F;
    bool castsShadow = false;
};

/**
 * Forward-rendered spotlight: position + range, axis direction (world, normalized toward lit cone center),
 * inner/outer cone as **full** cone angles in radians (outer >= inner; half-space used on GPU via cos(half)).
 */
struct SceneSpotLight {
    Vector3 positionWorld{};
    float range = 12.0F;
    Vector3 directionWorld{0.0F, 0.0F, -1.0F};
    /** Full cone opening angle in radians (smaller = tighter hotspot). */
    float innerConeRadians = 0.55F;
    /** Full cone opening angle in radians (must be >= inner). */
    float outerConeRadians = 0.85F;
    Vector3 color{1.0F, 1.0F, 1.0F};
    float intensity = 3.0F;
    bool castsShadow = false;
};

/** One billboard particle instance (CPU sim → Vulkan particle pass). */
struct SceneParticleInstance {
    Vector3 position{};
    float size = 0.1F;
    Vector4 color{1.0F, 1.0F, 1.0F, 1.0F};
};

/** One oriented decal projector instance (world pose + half-extents). */
struct SceneDecalDraw {
    Matrix4 projectorWorld = Matrix4::Identity;
    Vector3 halfExtents{0.5F, 0.5F, 0.25F};
    std::int32_t textureLayer = -1;
    float opacity = 1.0F;
};

/**
 * One alpha-blended textured quad in world space (unlit). Sorted before draw (see <c>SceneSpriteSortMode</c> on
 * <c>SceneRenderParams</c>).
 * Unit quad is XY [-0.5,0.5]² at z=0 in model space; transform scales/orients it.
 * textureLayer indexes SceneRenderParams::sceneTextures (-1 = tint-only, no texture sample).
 */
struct SceneSpriteDraw {
    Matrix4 model = Matrix4::Identity;
    Vector4 tint{1.0F, 1.0F, 1.0F, 1.0F};
    /** Atlas UV bounds (minU, minV, maxU, maxV) in normalized 0–1 space. */
    Vector4 uvRect{0.0F, 0.0F, 1.0F, 1.0F};
    std::int32_t textureLayer = -1;
    /** Matches sprite push constant layout (SpriteLighting2DMode). */
    SpriteLighting2DMode lightingMode = SpriteLighting2DMode::None;
    float lightingPad0 = 0.0F;
    float lightingPad1 = 0.0F;
    /** Shader-specific (see SpriteLighting2DMode). */
    Vector4 lightingParam0{1.0F, 1.0F, 1.0F, 1.0F};
    Vector4 lightingParam1{1.0F, 0.0F, 0.0F, 0.0F};
    /** Lower values draw first (behind); higher values draw on top within the sorting layer. */
    std::int32_t sortOrder = 0;
    /** Global sorting layer order from <c>RenderLayerRegistry</c> (lower draws behind). */
    std::int16_t sortingLayerOrder = 0;
    /** World Y anchor for <c>SceneSpriteSortMode::SortOrderThenWorldY</c> (sorting-group aware). */
    float sortWorldY = 0.0F;
    SceneBlendMode blendMode = kSceneBlendModeDefault;
};
```

### 第 3 步 —— 追踪刚体网格收集

顺着视锥剔除路径，看它怎样推进 drawList。

*网格收集与视锥剔除区域*

```cpp
// src/spark/scene/SceneSubmit.cpp (lines 242–260)
    Array<SceneDrawItem> drawList;
    drawList.Reserve(48);

    RigidDrawableSubmitSink rigidSink{drawList, params, findOrAddTexture, defaultShadowFlags};
    if (sceneForCulling != nullptr) {
        DispatchDrawableFrustumCull(
                *sceneForCulling, viewProjection, sceneForCulling->GetSpatialPartitionKind(), rigidSink);
    } else {
        world.ForEachActiveGameObject([&](GameObject* o) {
            if (o == nullptr) {
                return;
            }
            const MeshComponent* mc = o->GetComponent<MeshComponent>();
            if (mc == nullptr || !mc->GetMesh()) {
                return;
            }
            rigidSink.OnDrawable(o, *mc, o->GetComponent<MaterialComponent>(), o->GetWorldMatrix());
        });
    }
```

### 第 4 步 —— 追踪 SceneSpriteDraw

搜 `SpriteComponent` → 推进 params.sprites → VulkanSpritePass 的实例 SSBO——在你的 wiki 里记下文件和行号。

### 第 5 步 —— 字段到通道的表

抄进笔记：

| 参数字段 | 录制函数 |
|--------------|-----------------|
| draws | RecordScenePass |
| sprites | HDR 里的精灵通道 |
| particles | RecordParticlePass |
| screenUi | 色调映射之后的屏幕 UI |

### 第 6 步 —— 每秒记录一次快照

```cpp
LOG("draws=%zu sprites=%zu lights=%zu",
    p.draws.size(), p.sprites.size(), p.pointLights.size());
```

意外双重提交时，用尖峰来发现。

### 第 7 步 —— 不可变纪律

`SetSceneRenderParams` 之后，在帧栅栏完成之前不要改这些 vector——如果游戏很早就要改，就给参数做双缓冲。

### 第 8 步 —— 设计风场练习

加一个 `Vector3 windDirection`——在扩展 UBO 和 push constant 之间选；如果走 UBO，写明 std140 填充。

## 5. 它和引擎其余部分如何衔接

第 **IV–XII** 部分逐步扩展了字段。**描述符对照**把 UBO 字段绑上。**组件参考**列出 ECS 来源。第 **XIII** 部分序列化那些每一帧重新生成这个结构体的组件。

附录**描述符对照**的绑定 0 SceneUBO 字段，和这里的相机 / 太阳块互为镜像——UBO 布局变化时交叉对照。第 **XI** 部分的精灵排序模式，和网格绘制活在同一个参数结构体上。

## 6. 易错点与调试

- **绕过快照** —— 玩法为了一次“很快”的绘制去调 Vulkan，层就破了。
- **参数里放指针** —— 用索引，CPU 资源只用 SharedPtr，绝不要放 VkImageView。
- **std140 不匹配** —— 扩展 UBO 镜像时的填充（第 III 部分）。
- **录制中途改参数** —— 和正在读上一帧槽的 GPU 发生数据竞争。
- **透明绘制没排序** —— 提交跳过排序，混合顺序就错。

- **加了参数字段却没有收集** —— 组件在，绘制却永远不出现。
- **透明排序放错桶** —— 叶片进了不透明数组，深度写入就破了。

## 7. 练习

1. 抄下 SceneRenderParams 字段表；端到端加一个自定义字段。
2. 对一份 glTF 资源，追透明桶和不透明桶。
3. timeOfDay 和手工太阳同时设置时，搜 ResolveSceneLighting。

## 小结

SceneRenderParams 每一帧装着相机、绘制、光源、粒子、二维、UI 和后处理开关。先在这里扩展，再 SceneSubmit，再 GPU——用 Spark 头文件作参照。SceneDrawItem 和光照优先级表，和绘制数组、纹理打包规则一起，把参数参考补全。

---

下一章：[描述符绑定对照](03-descriptor-map-chi.md)。
