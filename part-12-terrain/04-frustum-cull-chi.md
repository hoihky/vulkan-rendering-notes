# 视锥剔除

> **跟着做的里程碑：** TerrainDemo 里相机背对地形时，可见绘制数会下降。

**你会学到：**

- 用相机的视图-投影矩阵建出视锥。
- 在 SceneSubmit 里、GPU 录制之前，剔除可绘制物体的 AABB。
- 同一套视锥剔除也用在精灵和瓦片地图分块上。

## 1. 要解决的问题

户外地形和道具很多时，如果每张网格都送到 GPU，绘制数会爆。**视锥剔除** 在 **SceneSubmit** 期间用轴对齐包围盒对相机视锥做测试，让 GPU 工作量和可见内容成正比，而不是和摆放总数成正比。

Spark 用渲染时同一份列主序视图-投影矩阵建一次视锥，再在填 `SceneRenderParams` 之前测试每个可绘制 AABB。精灵和瓦片地图经 `SceneSpriteTileCull` 复用这个视锥，这样网格和 2D 在屏幕边缘的可见性保持一致。

里程碑：在 TerrainDemo 上打可见绘制数。相机朝天、背对地形时数量下降；把地图平移出屏幕时，瓦片地图的可见瓦片数也下降。

## 1b. 概念深挖 — 剔除发生在提交时，不在 GPU 上

### 一份视锥，和渲染用的是同一个 viewProj

Spark 每个提交周期调用一次 `Frustum::FromColumnMajorViewProjection(viewProjection)`，然后在填 `SceneRenderParams` 之前测试轴对齐包围盒。屏幕外的网格到不了 `vkCmdDraw`：

```cpp
// src/spark/scene/submit/SceneSpatialCull.cpp (concept)
const Frustum fr = Frustum::FromColumnMajorViewProjection(viewProjection);
if (frustum.IntersectsAxisAlignedBox(r.aabbMin, r.aabbMax)) {
    sink.OnDrawable(r.object, *r.mesh, r.material, r.world);
}
```

暴力 O(n) 循环是教学基线。物体变多时，`SceneSpatialPolicyComponent` 里的 BVH / 网格加速是可选项。

### 3D 网格和 2D 瓦片块共用一个视锥

`SceneSpriteTileCull` 用同一份视锥测精灵包围盒和 16×16 的瓦片地图块。网格剔除和 2D 可见性在屏幕边缘一致：把瓦片地图平移出屏幕，可见瓦片数会下降，不需要另开剔除通道。

### 地形 AABB 偏保守

地形绘制记录带的世界 AABB 盖住整张高度场。看天空时，这块保守盒子若落在视锥外，整片都可以剔掉，省下不透明通道的工作。只要任一角和视锥平面相交，部分可见的山丘仍会提交。

## 2. 核心概念

### 由视图-投影得到视锥

**视锥剔除** 在快照填充之前丢掉包围盒落在相机视野外的绘制项。Spark 每个提交周期建一次 `Frustum::FromColumnMajorViewProjection(viewProjection)`，再用六个裁剪平面测试轴对齐盒子。

CPU 开销按物体封顶（一次 AABB 测试），不用为屏幕外网格付 GPU 顶点变换。高细分地形在看天空时把整张地形 AABB 剔掉，能省不透明通道的工作。包围盒偏保守时，部分可见的大山仍可能留在里面。

近平面和远平面丢掉相机背后和远裁剪之外的物体。正交 2D 相机同样有近远平面，相机背后的瓦片地图不该提交。

### 可绘制记录与汇

`DispatchDrawableFrustumCull` 收集 **DrawableRecord**，字段是 `{object, mesh, material, world, aabbMin, aabbMax}`，再按策略分发剔除。可见记录流入 **RigidDrawableSubmitSink**，由它建 **SceneDrawItem**，打包方式和未剔除路径相同。

蒙皮网格走并行的 `DispatchSkinnedDrawableFrustumCull`，记录流分开（第六篇）。策略组件 **SceneSpatialPolicyComponent** 为每个场景选划分种类：暴力，或 BVH / 网格加速。

每条记录的世界 AABB 在提交时由网格包围盒乘实体矩阵得到。地形 AABB 盖住整张高度场，除非相机完全看向别处，否则很少被剔掉。

### 暴力基线

**BruteForceCull** 遍历全部记录，测试 `frustum.IntersectsAxisAlignedBox`，O(n)，简单且正确：

```cpp
if (frustum.IntersectsAxisAlignedBox(r.aabbMin, r.aabbMax)) {
    sink.OnDrawable(r.object, *r.mesh, r.material, r.world);
}
```

先搞懂暴力，再开 BVH。物体不到几百个时，加速结构的构建成本可能划不来。道具不多的 TerrainDemo 常常留在暴力路径上。实现 BVH 时用暴力结果当金标准：可见集必须相同，或者是超集，不能漏掉可见物体。

### 空间加速选项

**SceneSpatialCull**（`src/spark/scene/submit/SceneSpatialCull.cpp`）实现多种 **`ScenePartitionKind`**，由 **`SceneSpatialPolicyComponent`** 选择：

| `ScenePartitionKind` | 结构 | 说明 |
|------------------------|-----------|--------|
| `None` | 不剔除 | 教学 / 调试 |
| `BruteForce` | 线性 AABB 测试 | 基线，O(n) |
| `BoundingVolumeHierarchy` | 缓存的 `BvhTree` | 多数 3D Demo 的默认 |
| `AxisAlignedBinarySpacePartition` | 重建的 `BvhTree` | `CyclicByDepth` 分割 |
| `Octree` | `OctTree` | 三维格子 |
| `QuadTree` | XZ 上的 `QuadTree` | 户外道具；Y 方向是一层厚板 |

可复用的树类型在 `include/spark/scene/spatial/{BvhTree,OctTree,QuadTree}.hpp`。**`DispatchDrawableFrustumCull`** 保持统一 API，收集方不用知道树的种类。

**蒙皮网格：** 刚体策略用 BVH 时，受光提交仍可能对蒙皮走 **`BruteForce`** 剔除。调英雄人群和静态道具时，看 `LitSceneSubmitter::CollectMeshDraws`。

假阴性（物体还露着一角就突然消失）说明 **AABB 太紧**。扩大包围盒，或暂时关掉激进剔除。蒙皮网格需要 **保守** 包围盒，盖住姿态极值，不能只用静止姿势。

### 精灵和瓦片地图复用剔除

**SceneSpriteTileCull** 和网格剔除共用视锥数学。精灵测试变换后的单位四边形 AABB；瓦片地图按 **16×16 块** 迭代（第十一篇）。提交用传给网格分发的同一个 `viewProjection` 构造剔除辅助对象。矩阵不一致，屏幕边缘会弹出。

平移 TilemapShowcase2DDemo 时，打印可见瓦片实例和总数。屏幕外的块追加的瓦片数为零。

### 剔除发生在提交的哪一刻

视锥剔除在 **SceneSubmit 期间**、数组拷进渲染器之前运行。不在 GPU 录制时，也不在 `SetSceneRenderParams` 之后。晚一帧剔除，GPU 仍会画上一帧的屏幕外物体。

在动画更新之后剔除，包围盒才反映当前姿势；在排序之前剔除，可以省掉不可见精灵的排序成本。阴影通道可能需要来自光源视角的另一份剔除视锥。除非故意对齐，不要拿相机视锥去剔阴影投射体。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 里的落点。

### Frustum::FromColumnMajorViewProjection

**概念：** 由视图-投影得到视锥

**决策：** Frustum::FromColumnMajorViewProjection

**原因：** 网格、精灵和瓦片剔除共用一个矩阵来源，弹出行为一致。

**在 Spark 里：** SceneSpriteTileCull 和 SceneSpatialCull 都用它。

### 提交打包用汇模式

**概念：** 可绘制记录与汇

**决策：** 提交打包用汇模式

**原因：** 剔除路径和未剔除路径共用 SceneDrawItem 构建器，提交逻辑不写两份。

**在 Spark 里：** `SceneSubmit.cpp` 第 245–260 行，rigidSink 加 DispatchDrawableFrustumCull。

### SceneSpatialCull.cpp 里的 BruteForceCull

**概念：** 暴力基线

**决策：** BruteForceCull 放在 SceneSpatialCull.cpp

**原因：** 给校验和小场景当参考实现。

**在 Spark 里：** `SceneSpatialCull.cpp` 第 125–132 行。

### 按 ScenePartitionKind 分发

**概念：** 空间加速选项

**决策：** 按 ScenePartitionKind 分发

**原因：** 场景通过策略组件选用 BVH，提交调用点不用改。

**在 Spark 里：** `src/spark/scene/SceneSpatialCull.cpp`。

### SceneSpriteTileCull 共享辅助对象

**概念：** 精灵和瓦片地图复用剔除

**决策：** SceneSpriteTileCull 共享辅助对象

**原因：** 每次提交一份视锥管全部 2D 可见性，和第十一篇的分块配对。

**在 Spark 里：** `src/spark/scene/SceneSpriteTileCull.cpp`。

### 在参数交给渲染器之前

**概念：** 剔除发生在提交的哪一刻

**决策：** 在参数交给渲染器之前

**原因：** GPU 看不到被剔除的项，录制成本和可见数量成正比。

**在 Spark 里：** SceneSubmit 第 247 行对 `DispatchDrawableFrustumCull` 的调用。

## 4. 实现走读

按顺序做。整本书都在扩展同一套小引擎；Spark 是可以编译、运行、对照 diff 的参考实现。

### 本章涉及的 Spark 文件

- `src/spark/scene/SceneSubmit.cpp`
- `src/spark/scene/SceneSpatialCull.cpp`
- `src/spark/scene/SceneSpriteTileCull.cpp`

### 步骤 1 — 找到 DispatchDrawableFrustumCull 的调用

提交里的视锥剔除：看刚体绘制在打成 `SceneDrawItem` 之前从哪里进入剔除分发。注意 `sceneForCulling` 守卫：场景为空时跳过剔除，遍历全部可绘制物，方便调试对照。

*DispatchDrawableFrustumCull*

```cpp
// src/spark/scene/SceneSubmit.cpp (lines 245–260)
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

### 步骤 2 — 看 BruteForceCull

AABB 对视锥的循环，这是教学基线。

*BruteForceCull*

```cpp
// src/spark/scene/SceneSpatialCull.cpp (lines 125–132)
void BruteForceCull(const Array<DrawableRecord>& records, const Frustum& frustum, DrawableFrustumSink& sink) {
    for (std::size_t i = 0; i < records.GetSize(); ++i) {
        const DrawableRecord& r = records[i];
        if (frustum.IntersectsAxisAlignedBox(r.aabbMin, r.aabbMax)) {
            sink.OnDrawable(r.object, *r.mesh, r.material, r.world);
        }
    }
}
```

### 步骤 3 — 读精灵视锥辅助对象

SceneSpriteTileCull 的构造函数，viewProj 和网格剔除相同。

*SceneSpriteTileCull*

```cpp
// src/spark/scene/SceneSpriteTileCull.cpp (lines 10–28)
SceneSpriteTileCull::SceneSpriteTileCull(const Matrix4& viewProjection) noexcept
    : frustum(Frustum::FromColumnMajorViewProjection(viewProjection)) {}

bool SceneSpriteTileCull::IsAxisAlignedBoxVisible(const Vector3& boxMin, const Vector3& boxMax) const noexcept {
    return frustum.IntersectsAxisAlignedBox(boxMin, boxMax);
}

void SceneSpriteTileCull::ComputeSpriteWorldBounds(
        const Matrix4& spriteModel, Vector3& outMin, Vector3& outMax) noexcept {
    static constexpr Vector3 kLocalMin{-0.5F, -0.5F, 0.0F};
    static constexpr Vector3 kLocalMax{0.5F, 0.5F, 0.0F};
    AxisAlignedBox::EncapsulateTransformedLocal(kLocalMin, kLocalMax, spriteModel, outMin, outMax);
}

bool SceneSpriteTileCull::IsSpriteVisible(const Matrix4& spriteModel) const noexcept {
    Vector3 bmin{};
    Vector3 bmax{};
    ComputeSpriteWorldBounds(spriteModel, bmin, bmax);
    return IsAxisAlignedBoxVisible(bmin, bmax);
```

### 步骤 4 — 在 TerrainDemo 上打开剔除日志

可见数对总数。绕着转时打印刚体绘制。多数角度下地形应保持可见；相机背后的道具应立刻从可见集里消失。

### 步骤 5 — 蒙皮剔除路径

蒙皮 AABB 要保守。跑步循环里四肢弹出的话，把包围盒扩到静止姿势之外。

### 步骤 6 — 瓦片地图分块剔除测试

屏幕外的瓦片被跳过。把 TilemapShowcase2DDemo 平移到块离开视野。

### 步骤 7 — 调试假阴性

弹出就扩大 AABB。对可疑道具暂时把包围盒撑大。

### 步骤 8 — 里程碑：可见数下降

TerrainDemo 上剔除生效。朝天和朝山各抓一份可见/总数日志。

## 5. 和引擎其余部分怎么接上

第十一篇的瓦片地图分块经 `SceneSpriteTileCull` 提供天然的剔除包围盒。第十二篇的地形在山丘离开视野时受益于网格级剔除。第十六篇的性能分析对比剔除开关时的 CPU 和 GPU 成本。

网格剔除和精灵/瓦片块剔除互补：所有辅助对象跑之前，每帧发布一份 viewProj。暴力剔除是正确性基准，`SceneSpatialCull` 里的加速划分不能丢掉可见物体。开放世界第 5 章加上分块粒度；在那之前，TerrainDemo 的道具用不大的可绘制数量验证视锥数学。

## 6. 坑与调试

- **蒙皮网格 AABB 太紧** — 躯干还在，四肢被剔掉；用保守包围盒。
- **快照拷贝之后才剔除** — 可见性晚一帧；只在提交期间剔除。
- **剔除和提交的 viewProj 不一致** — 屏幕边缘弹出；每帧只用一个矩阵。
- **忘了正交 2D 视锥的深度** — 深度范围不对时，相机背后的瓦片仍可能提交。
- **发布版里暂时关掉剔除** — GPU 成本会按整个世界的物体数涨。

**调试流程：** 抓 RenderDoc，把可见绘制数和提交日志里的总数对照。蒙皮网格 AABB 太紧会弹出，扩大保守包围盒。用过期的 viewProj 剔除，切镜头时整片地形会一起弹出。

## 7. 练习

1. 在 TerrainDemo 上旋转相机，打印可见/总绘制数。
2. 暂时关掉剔除，在分析器里对比 GPU 帧时间。
3. 把 2D 瓦片地图平移出屏幕，确认瓦片池追加变成零。
4. 在 ImGui 里画视锥平面调试叠加（进阶）。
5. 追 `Frustum::FromColumnMajorViewProjection` 的输入矩阵从哪来。

## 小结

视锥剔除在 SceneSubmit 期间用 Frustum 的 AABB 测试丢掉屏幕外绘制项，既有暴力路径也有加速路径，并共享 2D 分块剔除。

---

下一章：[流式加载路线图](05-open-world-chi.md)。
