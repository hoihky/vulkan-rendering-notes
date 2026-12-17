# WorldRendering 与光照场景提交

> **跟着做的里程碑：** 你把手工调用的 `FillStandardLitSceneFromWorld` 换成 `world.Rendering().SubmitLit`，并可用 `LitSceneSubmitOptions` 做可选的视锥剔除。

**你将学会：**

- 把 `GameWorld::Rendering()` 当作正式的光照提交 API。
- 用 `LitSceneSubmitOptions` 打包太阳、环境光、粒子和剔除场景。
- 理解 `LitSceneSubmitter` 如何在内部填 `SceneRenderParams`。
- 知道何时用 `FillLit`、`SubmitLit` 或 `SubmitLitWithCamera`。

## 1. 要解决的问题

第 10 章用 `SceneSubmit.hpp` 里的自由函数讲了 ECS 到 `SceneRenderParams` 的路径。Spark 后来重构了这条路：演示现在调用 **`world.Rendering()`**，这是 `GameWorld` 上的一层薄外观，转发到 `LitScene::Fill` / `LitScene::Submit` 以及内部的 **`LitSceneSubmitter`**。

一长串位置参数（太阳方向、环境光、粒子基向量、精灵排序模式）很容易写错。**`LitSceneSubmitOptions`** 把每帧输入收成一组。视锥剔除通过 `WithSceneForCulling(&scene)` 接入，不必在各个演示里散落临时标志。

跟着做：打开任意当前的三维演示 `OnRender`，顺着 `world.Rendering().SubmitLit` 或 `SubmitLitWithCamera` 走一遍，再对照旧书摘里仍出现的旧辅助函数名。

## 1b. 概念深入——正式 API 与兼容辅助函数

### WorldRendering 外观

```cpp
// include/spark/scene/core/world/WorldRendering.hpp
class WorldRendering final : public WorldView {
public:
    void FillLit(IEngineContext& context, const Matrix4& viewProjection,
            const Vector3& cameraPositionWorld, const LitSceneSubmitOptions& options,
            SceneRenderParams& outParams);

    void SubmitLit(IEngineContext& context, const Matrix4& viewProjection,
            const Vector3& cameraPositionWorld, const LitSceneSubmitOptions& options);

    [[nodiscard]] bool SubmitLitWithCamera(IEngineContext& context, const LitSceneSubmitOptions& options);

    [[nodiscard]] bool ResolveCamera(float fbW, float fbH, SceneRenderParams& outParams) const noexcept;
};
```

调用方式：`gameWorld.Rendering().SubmitLit(...)`。和其他世界外观一样——`GameWorld` 上不额外存状态。

### 典型演示 OnRender（当前 Spark）

```cpp
LitSceneSubmitOptions opts{};
opts.WithDirectionalLight(sunDir, sunColor, sunIntensity)
    .WithAmbient(ambientColor)
    .WithSpriteSortMode(SceneSpriteSortMode::SortOrderThenWorldY);
if (Scene* scene = context.TryGetScene()) {
    opts.WithSceneForCulling(scene);
}
world.Rendering().SubmitLit(context, viewProjection, cameraPositionWorld, opts);
```

`SubmitLit` 会填好 `SceneRenderParams` 并调用 `context.SetSceneRenderParams`——`SubmitLit` 之后通常**不必**再自己调用 `SetSceneRenderParams`。

### FillLit——在交给 GPU 之前修补快照

编辑器工具或自定义通道需要在收集之后、录制之前改 `SceneRenderParams` 时用它：

```cpp
SceneRenderParams params{};
world.Rendering().FillLit(context, viewProjection, cameraPositionWorld, opts, params);
params.iblIntensity = editorOverride;  // custom patch
context.SetSceneRenderParams(params);
```

### LitSceneSubmitter——真正遍历 ECS 的地方

内部编排（你很少直接调用）：

```text
LitSceneSubmitter::Fill
  → ResetSceneParams (clears draws, textures, instancing arrays, …)
  → lighting resolve + camera fields
  → CollectMeshDraws (rigid + skinned collectors, optional frustum cull)
  → CollectWater / sprites / tilemaps / particles / foliage / instancing
  → SceneDrawListSorter (opaque sort + transparent partition)
  → ResolveIblEnvironmentLayer
```

透明绘制的划分已经移到 **`SceneDrawListSorter`**（取代以前独立的划分辅助函数）。

### 遗留兼容（代码仍在树里）

| 旧接口 | 现状 |
|--------|--------|
| `FillStandardLitSceneFromWorld` | 委托给 `LitSceneSubmitter::Fill`——优先用 `FillLit` |
| `SubmitStandardLitSceneFromWorld` | 填充再 `SetSceneRenderParams`——优先用 `SubmitLit` |
| `LitScene::Builder` | 已弃用的链式风格 |

新游戏代码应引用 Spark 里的 **`docs/LIT_RENDER_API.md`**，不要再给 `SceneSubmit::*` 自由函数增加新调用点。

### LitSceneSubmitOptions 字段

```cpp
// include/spark/scene/submit/LitSceneSubmitOptions.hpp (excerpt)
struct LitSceneSubmitOptions {
    Vector3 lightDirectionWorld;
    Vector3 lightColor;
    float lightIntensity;
    Vector3 ambientColor;
    bool enableParticles;
    Vector3 particleCameraRight, particleCameraUp;
    float sceneTimeSeconds;
    SceneSpriteSortMode spriteSortMode;
    const Scene* sceneForCulling;  // null = no mesh frustum cull
};
```

链式的 `With*` 方法返回 `*this`，方便连续调用。

## 2. 核心概念

### SubmitLitWithCamera

主相机放在 ECS 上（`CameraComponent` / `Camera2DComponent`）时，`SubmitLitWithCamera` 先解析视图/投影和相机位置，再提交。见第 5 部分第 8 章；实现是 `LitScene::SubmitWithCamera`。

### sceneForCulling

当前关卡使用 `Scene` 空间策略（BVH、四叉树等）时，传入 `context.TryGetScene()`。不传的话光照提交仍会跑，但可能访问每一个刚体可绘制对象——小场景没问题，开放世界就贵了（第 12 部分）。

### 与手工学习路径的关系

第 10 章手工组装 `SceneDrawItem` 对**理解**快照仍然有效。契约清楚之后，正式演示应收敛到 **`world.Rendering().SubmitLit`**。

## 3. 设计决策

**挂在 GameWorld 上的外观**——渲染入口好找（`world.Rendering()`、`world.LoadMesh()` 等），又不会把 `GameWorld` 的方法数量撑爆。

**选项结构体取代位置参数**——新增一个每帧标志（例如植被风的时间）只扩展一次 `LitSceneSubmitOptions`，不必改坏每个演示的函数签名。

**单一提交器类**——网格实例化、LOD 解析和层排序（第 6 部分和第 11 部分）都加在同一个地方。

## 4. 实现走读

### Spark 文件

- `include/spark/scene/core/world/WorldRendering.hpp`
- `include/spark/scene/submit/LitSceneSubmitter.hpp`
- `src/spark/scene/submit/LitSceneSubmitter.cpp`
- `include/spark/scene/submit/LitSceneSubmitOptions.hpp`
- `docs/LIT_RENDER_API.md`

### 里程碑检查

1. 在某个演示里搜索 `Rendering().SubmitLit`。
2. 在 `LitSceneSubmitter::Fill` 打断点，确认 `params.draws` 的数量与可见实体相符。
3. 开关 `WithSceneForCulling`，在 TerrainDemo 里把相机转到背面时记录绘制数量。

## 5. 与引擎其余部分的关系

第 4 部分的光照配置仍在提交内部合并。第 6 部分的蒙皮绘制使用 `SkinnedDrawableSubmitCollector`。第 7 部分的材质在网格收集器里应用。第 11 部分的精灵排序模式设在 `LitSceneSubmitOptions` 上。第 12 部分的视锥策略需要 `WithSceneForCulling`。第 16 部分做性能分析时应计时 `LitSceneSubmitter::Fill`，而不是各个旧辅助函数。

## 6. 陷阱与调试

- **两次 SetSceneRenderParams**——`SubmitLit` 已经设置过；除非你只用了 `FillLit`，否则不要再调一次。
- **sceneForCulling 为空**——以为走了 BVH 剔除，却从没传入 `Scene*`——绘制数量仍是整场景大小。
- **过时的书摘**——旧章节里的 `FillStandardLitSceneFromWorld` 走的是同一条管线；把代码改成 `world.Rendering()`。

## 小结

优先使用带 **`LitSceneSubmitOptions`** 的 **`world.Rendering().SubmitLit`**；内部的 **`LitSceneSubmitter`** 填写 `SceneRenderParams`；旧的 `SceneSubmit::*` 辅助函数仍是兼容包装。

---

上一章：[从代码提交场景](10-submitting-scene-chi.md)。下一章：[第 3 部分——着色器要点](../part-03-shaders/index-chi.md)。
