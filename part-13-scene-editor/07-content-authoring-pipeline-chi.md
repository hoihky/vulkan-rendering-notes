# 内容制作管线

> **跟着做的里程碑：** 在编辑器里导入一个 `.glb`，存成 `.afirescene` 预制体，再在关卡场景里实例化，材质和变换都正确。

**Afire API 说明：** 摆放的道具要等 **`world.Rendering().SubmitLit`** 从 ECS 重建 `SceneRenderParams` 之后才绘制。管线图里可能标着 **`FillStandardLitSceneFromWorld`**。那个旧步骤就是 `WorldRendering` 里面的 **`LitSceneSubmitter`**。

**你会学到：**

- 追完整制作循环：DCC 导出 → 资源库 → 预制体 → 关卡场景 → 运行时展开。
- 用 `GltfPrefabImporter` 把 glTF 文件转成可复用的 `.afirescene` 预制体。
- 理解 `gltf_scene` 组件如何把重的导入推迟到场景 Apply。
- 把编辑器目录、摆放和序列化接到第六到第七篇的 glTF → 网格 → 提交 → GPU 路径上。

## 1. 要解决的问题

游戏内容不是在 C++ 里做的。美术从 Blender、Maya 或 Substance 导出，设计师再把道具摆进关卡。引擎需要一条 **内容制作管线**：

1. 把交换文件（glTF）收进稳定的资源库布局。
2. 产出设计师能拖进场景的可复用预制体。
3. 只序列化 ECS 数据和相对路径，GPU 句柄不进文件。
4. 加载时经运行时生成所用的同一条导入路径，重建网格和材质。

Afire 的场景编辑器用 `GltfPrefabImporter`、`SceneEditorAssetCatalog` 和 `gltf_scene` 快照处理器实现这条管线。本章把第十三篇的序列化接到第六到第七篇的 glTF 和材质管线上。

### 真实工作室管线里谁做什么

| 角色 | 工具 | 产出 | Afire 里的对应 |
|------|------|--------|------------------|
| 美术 | Blender / Maya | `.glb` 模型 | `assets/models/chair.glb` |
| 技术美术 | 引擎导入 | 预制体 / 材质库 | `GltfPrefabImporter` → `prefabs/chair.afirescene` |
| 关卡设计师 | 引擎内编辑器 | 关卡场景文件 | `scenes/level01.afirescene` |
| 程序员 | 引擎运行时 | GPU 帧 | `SceneManager` + `VulkanRenderer` |

学 Vulkan 的程序员做的是 **最后一行**。上面几行产出的文件格式一致，你的代码才工作得了。本章说明 Afire 如何把美术导出接到 GPU 绘制上，同时编辑器没有单独的渲染路径。

### 铁律：GPU 数据不进存档

初学时容易想“把渲染出来的网格存下来”，或序列化 `VkBuffer` 句柄。那行不通：

- GPU 内存地址每次运行都变。
- 不同 GPU 的内存布局不同。
- 存下来的缓冲不含材质或变换状态。

Afire 保存的是 **引用**：

```text
C gltf_scene "models/chair.glb"     ← path to source asset
C transform 1 1 1 0 0 0 ...       ← where to place it
C multi_material ...                ← material library keys (not pixels)
```

加载时，引擎经你第一次把资源拖进编辑器时的同一条代码路径 **重新导入** glTF。导入坏了，编辑器和运行时会以同样的方式坏。这对调试是好事。

### 第一天的工作流：导入你的第一个道具

学 Afire 编辑器时，按这些步骤原样做：

1. 从 Blender 导出一个立方体或椅子，格式 `.glb`（Y 轴向上，应用变换）。
2. 把文件拷到 Afire 工程的 `assets/models/chair.glb`。
3. 跑编辑器导入（或 `GltfPrefabImporter::ImportFromGltf`）。
4. 确认 `prefabs/chair.afirescene` 存在，并且有 `gltf_scene` 行。
5. 打开测试场景，摆上预制体，保存 `scenes/test.afirescene`。
6. 重新加载场景，椅子应带着材质再出现。
7. 抓 RenderDoc，核对 `vkCmdDrawIndexed` 调用和纹理层。

第 7 步失败时往回走：提交 → 组件 → 导入 → 磁盘上的文件。网格根本没提交时，不要去调色调映射。

## 1b. 概念深挖 — GltfPrefabImporter 管线

### glTF 变成可携带的预制体，不含 GPU 句柄

`GltfPrefabImporter::ImportFromGltf` 校验源文件，为统一缩放计算包围盒，再写出带 `gltf_scene` 组件的 `.afirescene` 预制体，不写网格顶点：

```cpp
// include/afire/scene/prefab/GltfPrefabImporter.hpp
class GltfPrefabImporter final {
    [[nodiscard]] GltfPrefabImportResult ImportFromGltf(
            GameWorld& world,
            const char* gltfPath,
            const GltfPrefabImportOptions& options = {}) const;
};
```

默认 `targetMaxExtent = 2.2F` 把过大的 DCC 导出缩到一致的世界单位；`groundYOffset` 把根抬起来，让脚落在 Y=0。

### BuildPrefabDocument 发出延迟导入

导入器只写 ECS 行：

```cpp
// src/afire/scene/prefab/GltfPrefabImporter.cpp
const SceneDocument document = BuildPrefabDocument(
        baseName, options.assetsRoot, result.gltfAssetRel.CStr(),
        uniformScale, groundYOffset);
SceneSerializer serializer{};
serializer.WriteToFile(document, buildPrefabPath.CStr());
```

关卡加载时，`gltf_scene` 快照处理器经 `GameWorldAssetLoader` 请求 glTF，和运行时 `LoadGltf` 同一条路。编辑器和游戏共享第六到第七篇的一套导入栈。

### SceneEditorAssetCatalog 扫描预制体和场景

`SceneEditorAssetCatalog::Refresh` 在构建资源根下走 `prefabs/` 和 `scenes/`。工程面板列出条目；摆放工具经 `PrefabInstantiator` 把预制体实例化进活世界，Apply 时把 `gltf_scene` 展开成网格和材质组件。

## 2. 核心概念

### 制作循环总览

```text
┌─────────────┐    ┌──────────────────┐    ┌─────────────────┐
│ DCC export  │───►│ assets/models/   │───►│ GltfPrefabImporter │
│ (.glb)      │    │   chair.glb      │    │ → prefabs/chair.afirescene
└─────────────┘    └──────────────────┘    └────────┬────────┘
                                                    │
┌─────────────┐    ┌──────────────────┐             ▼
│ Level design│◄───│ scenes/level01   │◄─── ScenePlacementActions
│ in editor   │    │   .afirescene    │     (instantiate prefab)
└─────────────┘    └────────┬─────────┘
                            │ Apply at runtime
                            ▼
                   GltfSceneSourceComponent expands
                   → GltfAssetBinder → Mesh + MultiMaterial
                   → SceneSubmit → GPU draw
```

关键规则：**预制体存的是引用，不是烘焙好的几何**。`gltf_scene` 组件持有相对路径；场景加载时 `GltfAssetBinder::BindFromPathAsChild` 做完整导入。

### 从 glTF 到预制体文档

`GltfPrefabImporter::ImportFromGltf` 把 glTF 放进资源库，可选地加载包围盒来算缩放和地面偏移，再写一份最小的 `SceneDocument`，两个组件：`transform` 和 `gltf_scene`。

```cpp
// src/afire/scene/prefab/GltfPrefabImporter.cpp (lines 102–145)
SceneDocument BuildPrefabDocument(
        const Utf8String& displayName,
        const char* assetsRoot,
        const char* gltfAssetRel,
        const float uniformScale,
        const float groundYOffset) noexcept {
    SceneDocument document{};
    // ...
    ComponentRecord gltfScene{};
    gltfScene.kind = Utf8String("gltf_scene");
    char gltfPayload[512]{};
    std::snprintf(gltfPayload, sizeof(gltfPayload), "\"%s\"", gltfAssetRel);
    gltfScene.payload = Utf8String(gltfPayload);
    entity.components.PushBack(MoveTemp(transform));
    entity.components.PushBack(MoveTemp(gltfScene));
    document.entities.PushBack(MoveTemp(entity));
    return document;
}
```

磁盘上的预制体文件看起来是这样：

```text
afire_scene_v4
1
H name "Chair"
E 1 -1 "Chair"
C transform 1.0 1.0 1.0 0.0 0.0 0.0 0.0 0.0 0.0 1.0
C gltf_scene "models/chair.glb"
```

文本文件里没有网格顶点，只有路径。

### 运行时展开：gltf_scene 变成活层级

`SceneDeserializer::Apply` 恢复 `gltf_scene` 组件时，快照处理器调用 `GltfAssetBinder::BindFromPathAsChild`，它会：

1. 相对 `assetsRoot` 解析路径。
2. 从缓存加载 `GltfSceneDocument`（`GameWorldAssetCache::TryLoadGltfScene`）。
3. 遍历 glTF 节点树，生成带变换的子 `GameObject`。
4. 按节点挂上 `MeshComponent` / `SkinnedMeshComponent`。
5. 经 `GltfAssetBindings` 绑定 `MaterialComponent` 或 `MultiMaterialComponent`。

`GetSubmeshes().GetSize() > 1` 时，多材质椅子会自动得到 `MultiMaterialComponent`（第六篇第 3 章）。

### 编辑器资源目录

`SceneEditorAssetCatalog` 在编辑器启动时扫描工程文件夹：

```cpp
// src/afire/scene/editor/SceneEditorAssetCatalog.cpp (concept)
ScanDirectory(..., "prefabs", SceneEditorAssetKind::Prefab);
ScanDirectory(..., "scenes", SceneEditorAssetKind::Scene);
```

资源浏览器列出 `.afirescene` 文件。`GltfImportService` 包住 `GltfPrefabImporter`，给“导入 glTF”菜单动作用。美术把 `.glb` 丢进库，就能得到预制体，不用手写序列化代码。

### 制作过程中的材质库键

导入的 glTF 材质在 `GameWorldAssetCache` 里按这样的键注册：

```text
models/chair.glb#material/0
models/chair.glb#material/1
```

`multi_material` 快照处理器序列化这些键，存读往返时槽位指派还在。在检视器里改材质会更新槽位；Capture 把库键写回磁盘。

## 3. 设计决策

### 预制体存 gltf_scene 引用，不存网格字节

**概念：** ECS 是权威，GPU 状态是派生的

**决策：** `gltf_scene` 组件，载荷是相对路径

**原因：** 重新导入更新过的 `.glb` 后，下次加载会自动拿到新几何，不用把每个关卡都重存一遍。

**在 Afire 里：** `GltfPrefabImporter::BuildPrefabDocument`，`ComponentSnapshotHandlersRendering.cpp`

### GltfAssetPathResolver 规范化库路径

**概念：** 可携带的资源路径

**决策：** 把 glTF 和附属文件拷进 `assets/`，只存相对路径

**原因：** 绝对路径换机器就断；相对路径能活过版本控制和 CI。

**在 Afire 里：** `GltfAssetPathResolver::EnsureInAssetLibrary`

### SceneManager 异步实例化

**概念：** 不堵住的关卡加载

**决策：** `InstantiatePrefab` 把异步解析排队；`Pump` 在主线程上应用

**原因：** 大 glTF 场景在工作线程上解析；ECS 变更只留在主线程。

**在 Afire 里：** `SceneManager::InstantiatePrefab`，第 3 章异步加载

### 检视器改组件，不改 SceneRenderParams

**概念：** 编辑器改的是 ECS

**决策：** `MaterialInspectorWidget` 调用 `MaterialComponent` 的 setter → `MeshDirty` 信号

**原因：** 提交下一帧重建绘制列表，没有单独的“编辑器渲染路径”。

**在 Afire 里：** `src/afire/editor/inspector/widgets/MaterialInspectorWidget.cpp`

## 4. 实现走读

### 本章涉及的 Afire 文件

- `src/afire/scene/prefab/GltfPrefabImporter.cpp`
- `src/afire/scene/editor/GltfImportService.cpp`
- `src/afire/scene/editor/SceneEditorAssetCatalog.cpp`
- `src/afire/scene/editor/ScenePlacementActions.cpp`
- `src/afire/scene/serialization/ComponentSnapshotHandlersRendering.cpp`
- `src/afire/scene/assets/gltf/GltfAssetBindings.cpp`

### 步骤 1 — 把 glTF 导入成预制体

跑编辑器导入（或调用 `GltfPrefabImporter::ImportFromGltf`）。核对：

- `.glb` 拷到了 `assets/models/` 下。
- 创建了 `prefabs/<name>.afirescene`，里面有 `gltf_scene` 行。
- 基于包围盒的统一缩放和地面 Y 偏移写进了变换载荷。

### 步骤 2 — 把预制体摆进关卡场景

用 `ScenePlacementActions`，或从资源浏览器拖进来。编辑器调用 `SceneManager::InstantiatePrefab`，异步加载预制体文档并 Apply 生成实体。

### 步骤 3 — 核对运行时展开

Pump 完成后看层级：

- 子对象和 glTF 节点名一致。
- 网格使用 `SceneMeshSlot::Custom`。
- 多材质资源有 `MultiMaterialComponent`，每个 glTF 材质一个槽。

### 步骤 4 — 保存关卡并往返

保存 `scenes/level01.afirescene`。重新加载后，预制体实例应恢复变换和 `gltf_scene` 路径。GPU 网格经和第一次摆放相同的导入路径重建。

### 步骤 5 — 追一次绘制到 GPU

选一个摆放的道具。按第六篇第 3 章的管线往下走：

```text
gltf_scene Apply → GltfAssetBinder → MultiMaterialComponent
  → world.Rendering().SubmitLit (LitSceneSubmitter / legacy FillStandardLitSceneFromWorld) → PushRigidMeshDraws
  → VulkanCustomMeshPool → VulkanSceneOpaquePass → HDR → tonemap
```

在 RenderDoc 里确认：N 个子网格有 N 次绘制，每次的 `textureLayer` push 值不同。

### 步骤 6 — 在检视器里改材质

改槽位 1 的粗糙度。`MeshDirty` 触发。下一帧提交更新 `SceneDrawItem`，不用重新导入 glTF。

### 步骤 7 — 从 DCC 重新导出 glTF

用更新后的导出替换 `assets/models/chair.glb`。重新加载关卡，几何和材质会因磁盘缓存失效而刷新。

## 5. 和引擎其余部分怎么接上

| 篇 | 在制作里的角色 |
|------|-------------------|
| 第六篇 | glTF → Mesh + MultiMaterial |
| 第七篇 | 材质提交 + PBR push 常量 |
| 第四篇 | 纹理数组上传（绑定 1） |
| 第十篇 | HDR 场景通道接收制作内容 |
| 第十三篇第 1–3 章 | 场景格式、快照、异步加载 |
| 第十三篇第 4–6 章 | 编辑器外壳和面板 |

美术在检视器里能改的 **每项视觉属性**，都能经 Capture → 磁盘 → Apply → 提交 → GPU 往返，而且没有单独的“编辑器渲染器”。到这一步，制作管线才算完整。

## 6. 坑与调试

- **预制体里的 glTF 用了绝对路径** — 换机器就断；始终走 `GltfAssetPathResolver`。
- **把网格烘焙进场景文件** — 存档膨胀，几何过期；用 `gltf_scene` 引用。
- **缺了 multi_material 处理器** — 多子网格道具加载后，1 号及以后的槽是默认灰材质。
- **在渲染线程上导入** — 会卡；用第 3 章的异步 `TryLoadGltfScene` + Pump。
- **资源缓存过期** — 更新后的 `.glb` 要等缓存键失效或进程重启才看得见。

## 7. 练习

1. 导入一个多材质 `.glb`；确认预制体只有 `gltf_scene`，没有网格 `C` 行。
2. 在不同变换上摆三个实例；确认它们共享一份缓存的 `GltfSceneDocument`。
3. 在检视器里改槽位 0 的粗糙度；在 RenderDoc 里抓改前改后的 push 常量。
4. 列出导入 `tree.glb` 时碰到的文件（模型、预制体、缓存项）。
5. 写下你们团队的文件夹约定：`assets/`、`prefabs/`、`scenes/`。

## 小结

Afire 的内容制作管线把 glTF 导入资源库，写出带 `gltf_scene` 引用的轻量 `.afirescene` 预制体，再在运行时经和其他地方相同的 glTF → ECS → 提交 → GPU 路径展开。编辑器给预制体和场景编目、摆放实例、序列化组件状态，GPU 资源不进文件。

---

下一章：[第十四篇 — 物理](../part-14-physics/index-chi.md)。
