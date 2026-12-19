# 网格 LOD 与 GPU 实例化

> **跟着做的里程碑：** 一个道具用 `MeshLodComponent` 按距离切换网格；另一个实体用 `RigidMeshInstancedBatchComponent`，在一次 `vkCmdDrawIndexed` 里用实例数量画出很多变换。

**本章你会学会：**

- 在提交时用滞回解析 LOD 档（`MeshLodComponent`）。
- 把刚性网格实例收集进 `meshInstancedBatches` / `meshInstances`。
- 追 GPU 路径：`scene_instanced.vert`、SSBO 绑定 16、`RecordRigidInstancedBatches`。
- 知道 LOD 和实例化的限制（批次拥有者被剔除、GPU 上还没有逐实例 LOD）。

## 1. 我们要解决的问题

森林里每棵树都复制一个 `MeshComponent`，会浪费 CPU 提交和 GPU 绘制调用。**实例化** 共享一份网格 / 材质模板，再配很多逐实例变换。

主角道具需要 **距离 LOD**：相机近处用高模，远处用低模或直接剔除，而且不必为每一档单独生成实体。Afire 在 **光照提交期间** 应用 LOD，不是 GPU 变形通道。

跟着做：看 `FoliageWindDemo` 里 `MeshLodComponent` 和植被实例化的写法；看 `MeshInstancedSubmitTest` 里刚性批次怎么收集。

## 1b. 概念深挖 — 提交时的 LOD

### MeshLodComponent

```cpp
// include/afire/ecs/components/rendering/MeshLodComponent.hpp (concept)
// levels[]: MeshLodLevel { minDistance, meshSlot, rigidMesh, skinnedMesh, culled, paletteUpdateStride }
```

`MeshLodSelector::SelectIndex` 用 **滞回**（默认大约 2 米）选当前档，这样 LOD 不会在分界上来回跳。可选的 **仅水平** 距离（XZ）会忽略飞行相机的垂直偏移。

### 收集时解析

```cpp
// src/afire/scene/submit/SceneMeshSubmitCollectors.cpp (concept)
MeshLodResolvedDraw resolved = MeshLodResolveRigidDraw(mesh, lod, camera, objectWorld);
if (resolved.culled) return;  // skip draw
baseItem.mesh = resolved.slot;
baseItem.customMesh = resolved.rigidMesh;
```

蒙皮路径：`MeshLodResolveSkinnedDraw` 可以覆盖 `SkinnedMesh` 和 `paletteUpdateStride`。

**这不是 GPU LOD。** 切换的是哪一份 CPU 网格 / 槽进入 `SceneDrawItem`；网格集合变了，池会重新打包。

### 网格 LOD 的限制

- 档位应按 `minDistance` 升序排列；第 0 档距离为 0。
- `RigidMeshInstancedBatchComponent`：批次 **拥有者** 上的 LOD 会剔除或保留 **整个批次**。还没有逐实例的 GPU LOD 桶（见 Afire 的 `docs/FOLIAGE_ROADMAP.md`）。

## 1c. 概念深挖 — 刚性网格实例化

### ECS 组件

`RigidMeshInstancedBatchComponent` 是实例变换的网格，和 `MeshComponent` 以及可选的 `MaterialComponent` 配对。

### 快照数组

```cpp
// include/afire/engine/SceneRenderParams.hpp (excerpt)
Array<SceneMeshInstancedBatch> meshInstancedBatches;
Array<MeshInstanceRecord> meshInstances;  // each: Matrix4 transform
static constexpr std::uint32_t MaxRigidMeshInstances = 4096;
```

`SceneMeshInstancedBatch` 存一份 **模板** `SceneDrawItem`，再加上指向 `meshInstances` 的 `[instanceBegin, instanceCount)`。

### 收集器

`MeshInstancedSceneCollector::CollectInto` 在 `LitSceneSubmitter::FinalizeScene` 里、不透明列表建完之后运行。它展开批次，不必在 `draws` 里复制 N 条绘制项。

### GPU 录制

```text
UploadRigidInstances → SSBO binding 16 (VulkanSceneDescriptors)
scene_instanced.vert + scene.frag (same material path)
vkCmdDrawIndexed(..., instanceCount, ..., firstInstance)
push.instanceBase offsets into SSBO
```

**只做不透明。** 透明或透射材质在 `RecordRigidInstancedBatches` 里会跳过实例化批次录制。

### 植被实例化（另一条路径）

`FoliageInstancedMeshComponent` 加 `VulkanFoliageInstancedPass` 用描述符 **绑定 15**。着色器和通道都和刚性人群不同；不要在脑子里把它和 `meshInstancedBatches` 混成一条。

## 2. 核心概念

### 什么时候用哪种模式

| 需求 | 模式 |
|------|---------|
| 10 块相同的石头，变换不同 | 共享 `Mesh` 加 10 个 `MeshComponent`，或一个实例化批次 |
| 10 000 片草叶 | `RigidMeshInstancedBatchComponent` 或植被通道 |
| 近处主角网格，远处用替身 | `MeshLodComponent`，每档可以 `culled`，或换一份 `SharedPtr<Mesh>` |
| 蒙皮人群 | 仍然是逐实体的蒙皮绘制；实例化目前以刚性为主 |

### 和自定义网格池的关系

实例化模板如果引用 `SceneMeshSlot::Custom`，仍然经 `VulkanCustomMeshPool` 打包。实例变换不会复制顶点缓冲。

## 3. 设计决策

**LOD 在提交时的 CPU 上做** — 保持一条着色器路径；用资源分档换掉流式和变形的复杂度。

**模板加 SSBO 实例** — 不必为 N 块石头更新 N 次推送常量；一次材质推送，很多矩阵放在 SSBO 里。

**单独的植被通道** — 风动画和 alpha 镂空可能需要和不透明实例化道具不同的管线状态。

## 4. 实现走读

### Afire 文件

- `include/afire/scene/lod/MeshLodLevel.hpp`、`MeshLodSubmit.hpp`
- `include/afire/ecs/components/rendering/MeshLodComponent.hpp`
- `include/afire/ecs/components/rendering/RigidMeshInstancedBatchComponent.hpp`
- `src/afire/scene/submit/MeshInstancedSceneCollector.cpp`
- `shaders/scene_instanced.vert`
- `src/afire/render/scene/VulkanSceneOpaquePass.cpp` — `RecordRigidInstancedBatches`
- `tests/scene/MeshInstancedSubmitTest.cpp`、`MeshLodSubmitTest.cpp`

### 里程碑检查

RenderDoc：一次实例化绘制的 `Instance Count > 1`，顶点 / 索引缓冲和非实例化道具相同。把相机移过 LOD 距离，在提交日志里看 `customMesh` 指针或槽变化（仅开发），不是绘制中途在 GPU 上交换。

## 5. 它和引擎其余部分怎么接

第二部分第 11 章的提交会调用收集器。第七部分的材质从模板 `SceneDrawItem` 流过去。第十二部分的距离和 LOD 的 `minDistance` 对得上。第九部分的阴影可以用同一套网格变换投射实例化批次（按你的内容核对阴影通道是否支持）。

## 6. 坑与调试

- **指望蒙皮主角也能实例化** — 走蒙皮绘制路径；实例化是刚性的。
- **透明的实例化批次** — 会被静默跳过；拆开材质，或改用非实例化绘制。
- **LOD 没有滞回** — 在分界上每帧都跳；设置 `SetHysteresisMeters`。

## 小结

**MeshLodComponent** 在提交时选择网格 / 槽 / 剔除；**RigidMeshInstancedBatchComponent** 填 `meshInstancedBatches`，再走 SSBO 实例化绘制路径。

---

上一章：[移动状态机](10-locomotion-fsm-chi.md)。下一章：[第 7 部分 — 天空与材质](../part-07-sky-materials/index-chi.md)。
