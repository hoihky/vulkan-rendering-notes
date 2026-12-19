# 加载 glTF

> **跟着做的里程碑：** 带贴图的刚性 glTF 道具以正确的绕序和缩放画在地面上。

**Afire API 说明：** 导入之后，网格经 **`world.Rendering().SubmitLit`** 到达 GPU，它通过 **`LitSceneSubmitter`** 遍历 ECS。**`FillStandardLitSceneFromWorld`** 是同一次每帧收集的旧名字。

**本章你会学会：**

- 顺着刚性 glTF 的路径走：cgltf 解析 → AppendPrimitive → Mesh。
- 说明导入时的绕序翻转，以及烘焙进顶点的节点变换。
- 从 GameWorldAssetCache 加载带网格和 baseColorTexture 的 GltfAsset。

## 1. 我们要解决的问题

glTF 是 PBR 道具和环境的交换格式。引擎必须把访问器解成程序几何已经在用的同一种 `Mesh`，否则你会永远维护两套渲染路径。

跟着做：导入一个刚性 `.glb`，用 `MeshComponent` 加 `MaterialComponent` 生成它，再按包围盒缩放。

### 什么是 glTF？（刚接触三维资源可以从这里开始）

**glTF**（GL Transmission Format）是三维模型的文件格式，可以把它想成“几何的 PNG”。美术从 Blender、Maya 或 Substance Painter 导出成 `.gltf`（JSON 加旁路文件）或 `.glb`（单个二进制包）。

一份 glTF 通常包含：

| 部分 | 存什么 | 引擎为什么关心 |
|-------|----------------|----------------------|
| **网格** | 顶点位置、法线、UV、索引 | 变成你的 `Mesh` 类型 |
| **材质** | 基础色、金属度、粗糙度、法线贴图 | 变成 `MaterialComponent` |
| **纹理** | 内嵌或引用的 PNG/JPEG | 变成 CPU 上的 `Texture2D` |
| **节点** | 变换层级（父子） | 变成 `GameObject` 树 |
| **场景** | 哪些节点是根 | 加载的入口 |

你几乎不会手写 glTF。你是 **导入** 它。Afire 的工作是把 glTF 字节变成渲染器已经懂的引擎结构。

### Afire 里的两条导入路径（该用哪条）

**路径 A — 快速道具（`Mesh::TryLoadFromGltf`）：**

- 把整个场景合并成 **一个** `Mesh`。
- 把节点变换烘焙进顶点位置。
- 抓到第一张基础色贴图就用。
- 适合：树、石头、示例里的简单道具。

**路径 B — 完整场景（`GltfSceneLoader`）：**

- 把 **节点层级** 保留成各自的物体。
- 保持 **一个网格、多个子网格**（每个 glTF 图元 / 材质一条）。
- 把 **全部材质** 载入一张表。
- 适合：角色、木头加金属的家具、整关。

如果资源是 **一个网格上多种材质**（椅子：布座加金属腿），你 **必须** 走路径 B。路径 A 会合并几何，但丢掉按图元分配的材质。

### 逐步：加载一个 .glb 时发生了什么

跟着一个字节从磁盘走到像素：

**步骤 1 — 解析文件（CPU，还没有 GPU）**

```cpp
cgltf_parse_file(&options, path, &data);   // read JSON/binary structure
cgltf_load_buffers(&options, data, path);  // load .bin + images into memory
```

cgltf 建出内存里的树：网格、材质、指向原始字节缓冲的访问器。

**步骤 2 — 对每个三角形图元读取属性**

**访问器** 是 glTF 的说法：“从字节偏移 X、步长 Y 起，有 N 个 vec3 位置。” Afire 对每个顶点调用 `cgltf_accessor_read_float`：

```text
For vertex i:
  read POSITION  → Vector3 position (object space)
  read NORMAL    → Vector3 normal (optional but needed for lighting)
  read TEXCOORD_0 → Vector2 uv (needed for textures)
```

**步骤 3 — 用节点层级变换位置**

glTF 节点有平移、旋转、缩放。Afire 用累积的 **世界矩阵** 去乘顶点。路径 A 可以把刚性导入折成一个网格；路径 B 则保留每个节点自己的变换。

**步骤 4 — 建索引缓冲**

三角形是三个顶点索引。Afire 存 `uint32_t` 索引给 `vkCmdDrawIndexed`。如果 glTF 绕序和 Vulkan 剔除模式不一致，Afire 会交换每个三角形的两个索引（`ShouldFlipGltfTriangleWinding`）。

**步骤 5 — 记录子网格切片（仅路径 B）**

每个图元追加一条 `MeshSubmesh`，带 `indexOffset`、`indexCount`、`materialIndex`。渲染器因此知道“索引 0–599 用材质 0，索引 600–1200 用材质 1”，不必复制顶点。

**步骤 6 — 解码材质（仍然在 CPU）**

`GltfMaterialLoader` 读金属度 / 粗糙度因子，把 PNG 载入 `Texture2D`，需要时把遮蔽合并进 ORM。**这时还没有 VkImage。**

**步骤 7 — 挂到 ECS**

`MeshComponent` 持有 `SharedPtr<Mesh>`。`MaterialComponent` 或 `MultiMaterialComponent` 持有纹理指针和标量 PBR 值。

**步骤 8 — 场景提交（每帧）**

`world.Rendering().SubmitLit`（旧名 `FillStandardLitSceneFromWorld`）遍历实体，建立 `SceneDrawItem` 列表，分配纹理 **数组层下标**。

**步骤 9 — GPU 上传**

`VulkanCustomMeshPool` 把顶点 / 索引拷到 `VkBuffer`。`VulkanSceneTextureUploader` 把纹素拷进 `sampler2DArray`。

**步骤 10 — 绘制**

`VulkanSceneOpaquePass::Record` 绑定管线、描述符、缓冲、推送常量，再 `vkCmdDrawIndexed`。

你不会在一天里实现全部十步。第六到第七部分把它们拆进各章；这份清单是地图。

## 1b. 概念深挖 — Afire 的刚性 glTF 管线

### 内容分类：刚性与蒙皮分流

Afire 在选择加载器之前先探测每条 glTF 路径。蒙皮文件 **不能** 走 `GltfRigidLoader`，它们需要 `LoadSkinnedGltf`：

```cpp
// src/afire/scene/assets/GameWorldAssetCache.cpp (concept)
const GltfContentClassifier::ProbeResult probe = GltfContentClassifier::ProbeFile(path);
if (probe.parseOk && probe.kind == GltfContentKind::Skinned) {
    outcome.errorMessage = "glTF contains skinned mesh; use LoadSkinnedGltf";
    return outcome;
}
```

### 场景图遍历会烘焙变换，并跳过蒙皮节点

`GltfRigidLoader` 递归走节点树。每个节点的局部 TRS 乘进一张 **世界矩阵**，导入时烘焙进顶点位置。`skin != nullptr` 的节点被跳过，那些属于蒙皮路径：

```cpp
// src/afire/scene/assets/gltf/GltfRigidLoader.cpp (lines 14–37)
bool VisitNode(cgltf_data* data, cgltf_node* node, const Matrix4& parentWorld, Mesh& outMesh, ...) {
    const Matrix4 local = GltfNodeTransforms::LocalTransform(node).ToMatrix4();
    const Matrix4 world = parentWorld * local;

    if (node->mesh != nullptr && node->skin == nullptr) {
        const cgltf_mesh* mesh = node->mesh;
        for (cgltf_size pi = 0; pi < mesh->primitives_count; ++pi) {
            GltfMeshBuilder::AppendPrimitive(data, &mesh->primitives[pi], world, outMesh);
        }
    }
    for (cgltf_size ci = 0; ci < node->children_count; ++ci) {
        VisitNode(data, node->children[ci], world, outMesh, ...);
    }
    return true;
}
```

**为什么要烘焙变换？** 刚性道具以模型空间的一个 `Mesh` 导入，实体的 `TransformComponent` 再把它放进世界。蒙皮角色把顶点留在绑定姿势，改的是关节。

### GltfAsset — 一份缓存项里装网格、材质和变体

```cpp
// include/afire/scene/assets/GameWorldAssetCache.hpp
struct GltfAsset {
    SharedPtr<Mesh> mesh;
    Array<GltfMaterialDesc> materials;       // indexed by primitive material index
    Array<Utf8String> materialVariantNames; // KHR_materials_variants
};
```

`Mesh::TryLoadFromGltf` 是 `GltfRigidLoader` 上的薄包装，把网格和主材质拷进调用方的输出参数。示例更常直接用 `GameWorld::LoadGltf` 拿完整的 `GltfAsset`。

### 薄包装入口

```cpp
// src/afire/scene/mesh/mesh_gltf.cpp
bool Mesh::TryLoadFromGltf(const char* path, Mesh& outMesh, ...) {
    GltfRigidLoadResult result{};
    if (!GltfRigidLoader{}.LoadFromFile(path, result) || !result.mesh) {
        return false;
    }
    outMesh = *result.mesh;
    // copy materials to outMaterials if requested
    return true;
}
```

## 2. 核心概念

### cgltf 解析管线

Afire 用 **cgltf** 解析 `.gltf` / `.glb`，加载外部缓冲，再走场景节点。`TryLoadFromGltf` 把节点变换烘焙进顶点——输出是一份适合刚性 `MeshComponent` 绘制的世界空间网格。

### 访问器 → 顶点属性

每个图元通过 `cgltf_accessor_read_float` 读取 POSITION（必需）、NORMAL、TEXCOORD_0。索引来自图元的索引访问器；没有索引时就生成连续的三元组。

### 绕序校正

glTF 正面是逆时针；Afire 内置几何为了 Vulkan 剔除用相反绕序。当烘焙矩阵行列式非负时，`ShouldFlipGltfTriangleWinding` 会镜像三角形的索引顺序。

### 提取基础色贴图

第一张可用的 PBR `baseColorTexture`（缓冲或 URI 里的 PNG/JPEG）解码成 `SharedPtr<Texture2D>`。材质以后才变成 ECS 的 `MaterialComponent` 数据，加载器里没有 GPU 对象。

### Y 轴向上、米制、烘焙变换

glTF 是 Y 轴向上。Afire 为刚性导入把节点层级烘焙进顶点。玩法里如果再加根旋转，要记下来，这样动画和静态道具才对齐。

### 完整场景导入与单网格烘焙

Afire 暴露 **两个** glTF 入口：

| 路径 | 用途 | 输出 |
|------|----------|--------|
| `Mesh::TryLoadFromGltf` | 简单道具（合并成一个网格） | 单个 `Mesh`，外加可选的基础色贴图 |
| `GltfSceneLoader::TryLoadFromFile` | 带层级的完整场景 | `GltfSceneDocument`：网格、材质、节点、蒙皮 |

生产资源如果 **一个网格多种材质**，优先用场景加载器。`GltfMeshBuilder::BuildFromCgltfMesh` 走每个图元，追加几何，并按图元记录 `MeshSubmesh` 及其 glTF `materialIndex`。材质由 `GltfMaterialLoader::LoadAll` 单独解码成 `GltfMaterialDesc`（基础色、法线、ORM 合并、自发光、KHR 扩展）。

### 多材质的 ECS 绑定

网格子网格多于一个时，`GltfAssetBinder` 挂的是 `MultiMaterialComponent`，不是单个 `MaterialComponent`：

```cpp
// src/afire/scene/assets/gltf/GltfAssetBindings.cpp (lines 52–91)
[[nodiscard]] bool ShouldUseMultiMaterialComponent(const GltfAsset& asset) noexcept {
    return static_cast<bool>(asset.mesh) && asset.mesh->GetSubmeshes().GetSize() > 1U;
}

void BindMaterials(GameObject& owner, const GltfAsset& asset, const char* gltfLibraryKey) {
    // ...
    if (ShouldUseMultiMaterialComponent(asset)) {
        if (MultiMaterialComponent* multi = owner.AddComponent<MultiMaterialComponent>()) {
            multi->BindFromGltfAsset(world, libraryKey.CStr(), asset);
        }
        return;
    }
    // single MaterialComponent path for one-submesh assets ...
}
```

`MultiMaterialComponent` 的每个槽对应一个 glTF 材质下标。库键形如 `path#material/N`，这样 `GameWorldAssetCache` 可以在实例之间共享已解码的纹理。

### 端到端：glTF 文件 → 绘制调用

调试多材质导入时，顺着这条管线查：

```text
.glb file
  → cgltf_parse + cgltf_load_buffers (GltfDataLoader)
  → GltfSceneLoader::TryLoadFromFile
       ├── GltfMeshBuilder per cgltf_mesh → Mesh + MeshSubmesh[]
       └── GltfMaterialLoader → GltfMaterial[] (CPU Texture2D pixels)
  → GltfSceneImporter / GltfAssetBinder
       ├── MeshComponent(Custom, SharedPtr<Mesh>)
       └── MultiMaterialComponent OR MaterialComponent
  → FillStandardLitSceneFromWorld (SceneSubmit)
       └── PushRigidMeshDraws — one SceneDrawItem per submesh
  → VulkanCustomMeshPool::UpdateFromScene — pack VBO/IBO + submesh slices
  → VulkanSceneOpaquePass::Record — push constants + vkCmdDrawIndexed
  → scene.frag — sample sceneTextures[layer], ORM, normal map
```

提交时，`PushRigidMeshDraws` 遍历子网格，用 `sm.ResolveMaterialIndex(activeVariant)` 解析材质槽：

```cpp
// src/afire/scene/submit/SceneSubmit.cpp (lines 101–115)
    for (std::size_t si = 0; si < submeshes.GetSize(); ++si) {
        SceneDrawItem item = baseItem;
        item.submeshIndex = static_cast<std::uint32_t>(si);
        const MeshSubmesh& sm = submeshes[si];
        const std::uint32_t materialIndex = sm.ResolveMaterialIndex(multiMat->GetActiveVariantIndex());
        if (materialIndex < multiMat->GetSlotCount()) {
            const MultiMaterialComponent::Slot& slot = multiMat->GetSlot(materialIndex);
            ApplyMultiMaterialSlotToSceneDrawItem(item, slot, &params);
            ApplyAlbedoTexture(item, slot.baseColor, slot.tint, findOrAddTexture);
        }
        drawList.PushBack(item);
    }
```

GPU 上，`VulkanSceneOpaquePass` 在 `vkCmdDrawIndexed` 之前，把每条绘制的层下标写进推送常量（`textureLayer`、`normalMapLayer`、`metallicRoughnessMapLayer`）。片元着色器按层采样 `sceneTextures` 和 `sceneHdrTextures`，没有按材质单独的描述符集。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Afire 落在哪里。

### 用 cgltf 的 Mesh::TryLoadFromGltf

**概念：** cgltf 解析管线

**决策：** 用 cgltf 的 Mesh::TryLoadFromGltf

**原因：** `.glb` 和 `.gltf` 一个入口；和蒙皮导入器共用缓冲加载路径。

**在 Afire 中：** `src/afire/scene/mesh_gltf.cpp`

### 每个 cgltf_primitive 调用 AppendPrimitive

**概念：** 访问器 → 顶点属性

**决策：** 每个 cgltf_primitive 调用 AppendPrimitive

**原因：** 只收三角形图元；跳过线、点、条带，索引缓冲保持统一。

**在 Afire 中：** `AppendPrimitive` — POSITION / NORMAL / TEXCOORD_0 循环

### 导入时按条件交换索引

**概念：** 绕序校正

**决策：** 导入时按条件交换索引

**原因：** 避免 glTF 道具内外翻，又不必让美术重新导出绕序。

**在 Afire 中：** `ShouldFlipGltfTriangleWinding` 加上 AddTriangle 的索引顺序

### TryLoadFirstBaseColorTexture 旁路

**概念：** 提取基础色贴图

**决策：** TryLoadFirstBaseColorTexture 旁路

**原因：** GltfAsset 把网格和纹理打成一份缓存项；CharacterCameraDemo 的树走这条路。

**在 Afire 中：** `GameWorldAssetCache::LoadGltf`

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Afire 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/scene/mesh_gltf.cpp`
- `src/afire/scene/GameWorldAssetCache.cpp`
- `src/afire/demo/CharacterCameraDemo.cpp`

### 步骤 1 — 读 TryLoadFromGltf 入口

*解析文件，访问场景根，累积顶点。*

```cpp
// src/afire/scene/mesh_gltf.cpp (lines 236–265)
bool Mesh::TryLoadFromGltf(const char* path, Mesh& outMesh, SharedPtr<Texture2D>* outBaseColor) {
    if (path == nullptr || path[0] == '\0') {
        return false;
    }
    cgltf_options options{};
    cgltf_data* data = nullptr;
    if (cgltf_parse_file(&options, path, &data) != cgltf_result_success || data == nullptr) {
        return false;
    }
    if (cgltf_load_buffers(&options, data, path) != cgltf_result_success) {
        cgltf_free(data);
        return false;
    }

    outMesh.Clear();
    outMesh.GetName() = Utf8String(path);

    cgltf_scene* primary = data->scene;
    if (primary == nullptr && data->scenes_count > 0) {
        primary = &data->scenes[0];
    }
    auto visitSceneRoots = [&](cgltf_scene* sc) {
        if (sc == nullptr) {
            return;
        }
        for (cgltf_size i = 0; i < sc->nodes_count; ++i) {
            VisitNode(sc->nodes[i], Matrix4::Identity, outMesh);
        }
    };
    visitSceneRoots(primary);
```

### 步骤 2 — 看 AppendPrimitive 怎样读属性

*POSITION / NORMAL / UV 访问器 → 烘焙到世界空间的 Mesh::Vertex。*

**给初学者的逐行说明：**

```cpp
// src/afire/scene/mesh_gltf.cpp — AppendPrimitive (excerpt)
void AppendPrimitive(const cgltf_primitive* prim, const Matrix4& world, Mesh& outMesh) {
```

- `prim` — 一个 glTF 图元（通常是一种材质的三角形）。
- `world` — 从父节点累积来的变换（位置 / 旋转 / 缩放已经烘进这张矩阵）。

```cpp
    if (prim == nullptr || prim->type != cgltf_primitive_type_triangles) {
        return;  // Afire only supports triangles, not lines or points
    }
```

```cpp
    // Find POSITION, NORMAL, TEXCOORD_0 accessors by scanning attributes
    for (cgltf_size ai = 0; ai < prim->attributes_count; ++ai) {
        const cgltf_attribute& a = prim->attributes[ai];
        if (a.type == cgltf_attribute_type_position) { pos = a.data; }
        // ...
    }
```

```cpp
    const std::uint32_t base = static_cast<std::uint32_t>(outMesh.GetVertices().GetSize());
```

`base` 是 **这个图元** 的顶点在共享数组里的起始下标。前面的图元已经追加过顶点；索引会加上 `base` 的偏移。

```cpp
    for (cgltf_size vi = 0; vi < vcount; ++vi) {
        cgltf_accessor_read_float(pos, vi, p, 3);  // read local-space position
        const Vector3 pw = world.TransformPoint({p[0], p[1], p[2]});  // bake transform
```

循环结束时，每个顶点都在 **世界空间**（路径 A），或是已经乘过节点变换的网格空间（路径 B）。

完整参考实现：

```cpp
// src/afire/scene/mesh_gltf.cpp (lines 48–90)
void AppendPrimitive(const cgltf_primitive* prim, const Matrix4& world, Mesh& outMesh) {
    if (prim == nullptr || prim->type != cgltf_primitive_type_triangles) {
        return;
    }
    const cgltf_accessor* pos = nullptr;
    const cgltf_accessor* nrm = nullptr;
    const cgltf_accessor* uv = nullptr;
    for (cgltf_size ai = 0; ai < prim->attributes_count; ++ai) {
        const cgltf_attribute& a = prim->attributes[ai];
        if (a.type == cgltf_attribute_type_position) {
            pos = a.data;
        } else if (a.type == cgltf_attribute_type_normal) {
            nrm = a.data;
        } else if (a.type == cgltf_attribute_type_texcoord && a.index == 0) {
            uv = a.data;
        }
    }
    if (pos == nullptr || pos->type != cgltf_type_vec3) {
        return;
    }

    const cgltf_size vcount = pos->count;
    const std::uint32_t base = static_cast<std::uint32_t>(outMesh.GetVertices().GetSize());
    const bool flipWinding = ShouldFlipGltfTriangleWinding(world);

    for (cgltf_size vi = 0; vi < vcount; ++vi) {
        float p[3]{};
        cgltf_accessor_read_float(pos, vi, p, 3);
        const Vector3 pw = world.TransformPoint({p[0], p[1], p[2]});
        Vector3 nw{0.0F, 1.0F, 0.0F};
        if (nrm != nullptr && nrm->type == cgltf_type_vec3) {
            float n[3]{};
            cgltf_accessor_read_float(nrm, vi, n, 3);
            nw = world.TransformVector({n[0], n[1], n[2]}).Normalized();
        }
        Vector2 tc{0.0F, 0.0F};
        if (uv != nullptr && uv->type == cgltf_type_vec2) {
            float t[2]{};
            cgltf_accessor_read_float(uv, vi, t, 2);
            tc = {t[0], t[1]};
        }
        outMesh.AddVertex({pw, nw, tc});
    }
```

### 步骤 3 — 跟着索引三角化和绕序翻转

*带索引的三角形，可选地镜像绕序。*

```cpp
// src/afire/scene/mesh_gltf.cpp (lines 92–107)
    if (prim->indices != nullptr) {
        const cgltf_accessor* idx = prim->indices;
        const cgltf_size icount = idx->count;
        if (icount % 3 != 0) {
            return;
        }
        for (cgltf_size ti = 0; ti < icount; ti += 3) {
            const std::uint32_t i0 = static_cast<std::uint32_t>(cgltf_accessor_read_index(idx, ti + 0));
            const std::uint32_t i1 = static_cast<std::uint32_t>(cgltf_accessor_read_index(idx, ti + 1));
            const std::uint32_t i2 = static_cast<std::uint32_t>(cgltf_accessor_read_index(idx, ti + 2));
            if (flipWinding) {
                outMesh.AddTriangle(base + i0, base + i2, base + i1);
            } else {
                outMesh.AddTriangle(base + i0, base + i1, base + i2);
            }
        }
```

### 步骤 4 — 经缓存加载成 GltfAsset

*LoadGltf：网格和 baseColorTexture 按路径缓存。*

```cpp
// src/afire/scene/GameWorldAssetCache.cpp (lines 66–84)
GltfAsset GameWorldAssetCache::LoadGltf(const char* path) {
    GltfAsset empty{};
    if (path == nullptr || path[0] == '\0') {
        return empty;
    }
    const Utf8String key(path);
    if (const GltfAsset* cached = gltfCache.Find(key)) {
        return *cached;
    }
    auto mesh = MakeShared<Mesh>(Utf8String(path));
    SharedPtr<Texture2D> tex;
    if (!Mesh::TryLoadFromGltf(path, *mesh, &tex)) {
        return empty;
    }
    GltfAsset asset{};
    asset.mesh = mesh;
    asset.baseColorTexture = tex;
    gltfCache.Add(key, asset);
    return asset;
```

### 步骤 5 — 像 CharacterCameraDemo 那样生成一棵 glTF 树

*Transform、MeshComponent 的 Custom 槽，再加上带 baseColor 的 MaterialComponent。*

```cpp
// src/afire/demo/CharacterCameraDemo.cpp (lines 91–103)
    Afire::GameObject* tree = w.CreateGameObject();
    tree->GetName() = Afire::Utf8String(name);
    Afire::TransformComponent* tr = tree->AddComponent<Afire::TransformComponent>();
    tr->SetUniformScale(uniformScale);
    tr->SetTranslation({
            placement.x,
            kCharGroundPlaneY - kTreeGroundAnchorLocalY * uniformScale,
            placement.z});
    tr->SetRotation(Afire::Quaternion::FromAxisAngle(Afire::Vector3::UnitY, placement.yawRadians));
    const Afire::Vector3 meshAlbedo =
            asset.baseColorTexture ? Afire::Vector3::One : Afire::Vector3{0.42F, 0.68F, 0.34F};
    tree->AddComponent<Afire::MeshComponent>(asset.mesh, Afire::SceneMeshSlot::Custom, meshAlbedo);
    if (asset.baseColorTexture) {
```

### 步骤 6 — 用包围盒缩放

```cpp
Vector3 bmin, bmax;
if (asset.mesh->TryComputeAxisAlignedBounds(bmin, bmax)) {
    const float h = bmax.y - bmin.y;
    tr->SetUniformScale(targetHeight / h);
}
```

### 步骤 7 — 对比 .glb 和 .gltf

把同一份资源用两种容器各加载一次，顶点 / 索引数量应该一致。外部 `.bin` 和图片会锻炼 `cgltf_load_buffers` 的 URI 解析。

### 步骤 8 — 里程碑检查：带贴图的 glTF 道具

一个刚性 glTF（例如树）落在地面上，反照率来自导入的 PBR。提交之后，RenderDoc 里能看到 Custom 槽的上传。

## 5. 它和引擎其余部分怎么接

**资源缓存** 按路径存放 `GltfAsset`。**蒙皮 glTF** 用平行的导入器，读 JOINTS_0 / WEIGHTS_0。第七部分的 **MaterialComponent** 在提交时把 glTF 材质的金属度和粗糙度映射进去。

## 6. 坑与调试

- **忽略访问器的 byteStride** — 交错的 glTF 缓冲会让属性错位；cgltf 的读取会处理步长。
- **轴转换做了两次** — 烘焙再加一层根旋转，动画会偏；在绑定姿势里只量一次。
- **Draco 压缩** — 没有扩展就不支持；用加载器消息优雅失败。
- **材质反照率不对** — 多材质文件要按图元挑选纹理（蒙皮路径会做这件事）。

## 7. 练习

1. 导入一个 glTF 立方体，把包围盒和 CreateUnitCube 比较。
2. 在 RenderDoc 或 cgltf 检查工具里列出一棵树 glTF 图元的访问器类型。
3. 关掉基础色贴图，确认平坦的反照率色调仍然能画出来。
4. **初学者：** 用 [gltf-viewer](https://github.khronos.org/glTF-Sample-Viewer-Release/) 打开一个 `.glb`，数它有多少种材质，预测 Afire 会用 `MaterialComponent` 还是 `MultiMaterialComponent`。
5. **初学者：** 在纸上画出 `assets/models/tree.glb` 到 `SceneDrawItem` 的数据流，第 1 节十步清单里每一步一个框。
6. **中级：** 同一份资源分别走路径 A（`Mesh::TryLoadFromGltf`）和路径 B（`GltfSceneLoader`），比较子网格数量和材质分配。
7. **调试：** 故意翻转绕序（关掉 `ShouldFlipGltfTriangleWinding`），在开启背面剔除时描述你看到的画面。

## 小结

刚性 glTF 导入通过 cgltf 把节点烘焙进 Mesh；GltfAsset 把几何和 baseColor 配成一对，供缓存和生成使用。

---

下一章：[资源缓存](04-asset-cache-chi.md)。
