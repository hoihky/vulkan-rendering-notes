# 加载 OBJ

> **跟着做的里程碑：** 一个 OBJ 道具经 LoadMesh 和 SceneMeshSlot::Custom 画在地面上。

**本章你会学会：**

- 把 OBJ 的 v / vn / vt / f 行解析成 Mesh 的顶点和索引。
- 说明 Spark 按角点展开、而不做焊接的策略。
- 通过 `GameWorldAssetCache::LoadMesh` 加载 OBJ。

## 1. 我们要解决的问题

ASCII OBJ 仍然适合快速道具和调试导入器。在 glTF 之前，你需要一个加载器，把 `f` 的角点变成 Spark 交错的 `Mesh::Vertex` 流，好让索引绘制和自定义网格池都能用。

跟着做：经缓存加载一个 `.obj`，指定 `SceneMeshSlot::Custom`，让它出现在地面上。

### 给初学者的 OBJ 格式

**OBJ** 是美术从 Blender / Maya 导出的文本文件。关键行：

| 行 | 含义 |
|------|---------|
| `v x y z` | 顶点位置 |
| `vn x y z` | 顶点法线（可选） |
| `vt u v` | 纹理坐标（可选） |
| `f i j k` | 三角形角点索引（从 1 开始！） |

示例面：`f 1/1/1 2/2/2 3/3/3` 表示三个角，每个角分别引用位置、纹理坐标、法线的索引。

**为什么要展开：** 同一个 OBJ 位置可以出现在多个面上，而且 **UV 不同**。Spark 把每个唯一的 `(v, vt, vn)` 三元组展开成一个 GPU 顶点（很多引擎也这么做）。

```text
OBJ file (indexed pools)     Spark Mesh (interleaved)
  v[0], v[1], v[2]      →    Vertex { pos, normal, uv }
  vt[0], vt[1]               one row per corner
  f 1/1 2/2 3/1
```

**工作流：** 把 `rock.obj` 放进资源目录 → `GameWorld::LoadMesh("rock.obj")` → 缓存返回共享的 `Mesh*` → 赋给 `MeshRendererComponent`，槽位用 `SceneMeshSlot::Custom`。

OBJ 没有材质和 PBR，适合灰盒道具。生产资源用 glTF（第 3 章）。

## 1b. 概念深挖 — Spark 怎样解析 OBJ

### 三份独立池，一份交错输出

Wavefront OBJ 是给导出器设计的，不是给 GPU 设计的。立方体一个面上的一个角可能引用 `position 5`、`texcoord 12`、`normal 3`——三个不同数组里的三个不同索引。Spark 的加载器分别读这三份池，再把每个面角 **展开** 成一个 `Mesh::Vertex`：

```text
File pools (1-based indices):          Spark output (interleaved):
  positions[1..N]                        vertices[0] = { pos[5], normal[3], uv[12] }
  texCoords[1..M]                        vertices[1] = { pos[6], normal[3], uv[13] }
  normals[1..K]                          indices = [0, 1, 2, 0, 2, 3, ...]
```

所以带逐面 UV 的立方体有 24 个顶点，不是 8 个。位置重复时，面角仍然各自唯一。

### ParseFaceCorner 处理所有斜杠格式

Spark 的辅助函数能解析 `1`、`1/2`、`1//3`、`1/2/3` 这些角，也包括 **负索引**（相对池尾部；Blender 有时会导出这种）：

```cpp
// src/spark/scene/mesh/Mesh.cpp — ParseFaceCorner (concept)
// "12/5/8"  → vi=12, ti=5, ni=8
// "12//8"   → vi=12, ti=0 (no UV), ni=8
// "-1"      → last position in pool
```

### 多边形的扇形三角化

四边形和 n 边形不是 GPU 的原生图元。Spark 从角点 0 做扇形：

```cpp
// src/spark/scene/mesh/Mesh.cpp (lines 477–523)
        } else if (tag == "f") {
            // ... collect faceV, faceT, faceN per corner ...
            const std::size_t n = faceV.GetSize();
            if (n < 3) {
                continue;
            }
            for (std::size_t k = 2; k < n; ++k) {
                outMesh.indices.PushBack(cornerIndices[0]);
                outMesh.indices.PushBack(cornerIndices[k - 1]);
                outMesh.indices.PushBack(cornerIndices[k]);
            }
        }
```

一个四边形 `f 1 2 3 4` 变成三角形 `(1,2,3)` 和 `(1,3,4)`。绕序跟随文件顺序，背面剔除会受它影响。

### 和缓存接上 — 加载一次，实例很多

解析之后，`GameWorldAssetCache::LoadMesh` 按路径键存结果：

```cpp
// src/spark/scene/assets/GameWorldAssetCache.cpp (lines 154–171)
SharedPtr<Mesh> GameWorldAssetCache::LoadMesh(const char* path) {
    if (IsGltfPath(path)) {
        return LoadGltf(path).mesh;  // .gltf/.glb routes to glTF loader
    }
    const Utf8String key(path);
    if (const SharedPtr<Mesh>* cached = meshCache.Find(key)) {
        return *cached;  // cache hit — no disk I/O
    }
    auto mesh = MakeShared<Mesh>(Utf8String(path));
    if (!Mesh::TryLoadFromObj(path, *mesh)) {
        return SharedPtr<Mesh>();
    }
    meshCache.Add(key, mesh);
    return mesh;
}
```

用同一条路径生成十块石头 → 十个 `MeshComponent`，一个 `SharedPtr<Mesh>`，上传时池里只有一片。

## 2. 核心概念

### OBJ 是几份分开的索引池

Wavefront OBJ 把 **位置**、**法线**、**UV** 存在各自的数组里。面行引用三元组 `v/vt/vn`（文件里从 1 开始）。加载器必须把每个唯一的角点组合展开成一个交错的 GPU 顶点。

### 面格式与三角化

Spark 的 `TryLoadFromObj` 接受 `v`、`v/vt`、`v//vn`、`v/vt/vn` 这几种角。n 边形从角点 0 做扇形三角化：三角形 `(0,1,2)`、`(0,2,3)`……绕序保持面环的方向。

### Spark 的 OBJ 路径不做焊接

和教科书里的焊接器不同，Spark 在解析 OBJ 时 **每个面角追加一个顶点**。代码更简单，顶点更多；法线按角不同时，硬边是对的。课堂道具可以接受。

### 缺省属性

缺法线时默认 `UnitZ`；缺 UV 时保持零。畸形的面角会被跳过，而不是让整个文件失败。示例工具里，残缺网格比直接崩溃更好。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Spark 落在哪里。

### Mesh 上的静态方法 TryLoadFromObj

**概念：** OBJ 是几份分开的索引池

**决策：** Mesh 上的静态方法 TryLoadFromObj

**原因：** 纯函数：路径 → Mesh。不碰 ECS，也不碰 Vulkan。`.obj` 路径由 GameWorldAssetCache 调用它。

**在 Spark 中：** `Mesh::TryLoadFromObj` — Mesh.hpp 第 68–72 行

### ParseFaceCorner 辅助函数

**概念：** 面格式与三角化

**决策：** ParseFaceCorner 辅助函数

**原因：** 处理斜杠分隔的索引，以及相对池尾的负索引。

**在 Spark 中：** `src/spark/scene/mesh/Mesh.cpp` — TryLoadFromObj 里的面循环

### 每个角 PushBack，不用哈希表

**概念：** Spark 的 OBJ 路径不做焊接

**决策：** 每个角 PushBack，不用哈希表

**原因：** 用内存换实现清晰度；生产资源的出货路径是 glTF。

**在 Spark 中：** `TryLoadFromObj` — 每个面角 `cornerIndices.PushBack`

### 没有 vn 时用法线 UnitZ

**概念：** 缺省属性

**决策：** 没有 vn 时用法线 UnitZ

**原因：** 只有位置的 OBJ 也能加载成功；美术可以在 DCC 里补法线，或以后再重算。

**在 Spark 中：** `TryLoadFromObj` — `vert.normal = Vector3::UnitZ` 分支

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Spark 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/scene/mesh/Mesh.hpp`
- `src/spark/scene/mesh/Mesh.cpp`
- `src/spark/scene/GameWorldAssetCache.cpp`

### 步骤 1 — 读公开的 OBJ API

*最小 OBJ 子集：v、vn、vt、f。*

```cpp
// include/spark/scene/mesh/Mesh.hpp (lines 68–72)
    /**
     * Loads positions, normals, UVs and triangulated faces from a minimal OBJ subset.
     * Supports `v`, `vn`, `vt`, `f` (v, v/vt, v//vn, v/vt/vn). Returns false on I/O or parse failure.
     */
    [[nodiscard]] static bool TryLoadFromObj(const char* path, Mesh& outMesh);
```

### 步骤 2 — 顺着解析循环走

*逐行读取，填位置 / 法线 / UV 池，开始展开面。*

```cpp
// src/spark/scene/mesh/Mesh.cpp (lines 359–413)
bool Mesh::TryLoadFromObj(const char* path, Mesh& outMesh) {
    if (path == nullptr) {
        return false;
    }
    std::ifstream file(path);
    if (!file) {
        return false;
    }

    Array<Vector3> positions;
    Array<Vector3> normals;
    Array<Vector2> texCoords;
    outMesh.Clear();

    std::string line;
    while (std::getline(file, line)) {
        if (line.empty()) {
            continue;
        }
        std::istringstream iss(line);
        std::string tag;
        iss >> tag;
        if (tag == "v") {
            float x = 0.0F;
            float y = 0.0F;
            float z = 0.0F;
            iss >> x >> y >> z;
            positions.PushBack({x, y, z});
        } else if (tag == "vn") {
            float x = 0.0F;
            float y = 0.0F;
            float z = 0.0F;
            iss >> x >> y >> z;
            normals.PushBack({x, y, z});
        } else if (tag == "vt") {
            float u = 0.0F;
            float v = 0.0F;
            iss >> u >> v;
            texCoords.PushBack({u, v});
        } else if (tag == "f") {
            Array<int> faceV;
            Array<int> faceT;
            Array<int> faceN;
            std::string corner;
            while (iss >> corner) {
                int vi = 0;
                int ti = 0;
                int ni = 0;
                if (!ParseFaceCorner(corner.c_str(), vi, ti, ni)) {
                    continue;
                }
                faceV.PushBack(vi);
                faceT.PushBack(ti);
                faceN.PushBack(ni);
            }
```

### 步骤 3 — 跟着角点展开成顶点

*每个面角变成一个 Mesh::Vertex，再加一个索引。*

```cpp
// src/spark/scene/mesh/Mesh.cpp (lines 420–438)
            for (std::size_t idx = 0; idx < n; ++idx) {
                const int pi = faceV[idx] - 1;
                const int ti = faceT[idx] - 1;
                const int ni = faceN[idx] - 1;
                Vertex vert{};
                if (pi >= 0 && static_cast<std::size_t>(pi) < positions.GetSize()) {
                    vert.position = positions[static_cast<std::size_t>(pi)];
                }
                if (ni >= 0 && static_cast<std::size_t>(ni) < normals.GetSize()) {
                    vert.normal = normals[static_cast<std::size_t>(ni)];
                } else {
                    vert.normal = Vector3::UnitZ;
                }
                if (ti >= 0 && static_cast<std::size_t>(ti) < texCoords.GetSize()) {
                    vert.texCoord = texCoords[static_cast<std::size_t>(ti)];
                }
                const std::uint32_t vIndex = static_cast<std::uint32_t>(outMesh.vertices.GetSize());
                outMesh.vertices.PushBack(vert);
                cornerIndices.PushBack(vIndex);
```

### 步骤 4 — 经 GameWorldAssetCache 加载

*LoadMesh：缓存未命中时，非 glTF 路径调用 TryLoadFromObj。*

```cpp
// src/spark/scene/GameWorldAssetCache.cpp (lines 47–63)
SharedPtr<Mesh> GameWorldAssetCache::LoadMesh(const char* path) {
    if (path == nullptr || path[0] == '\0') {
        return SharedPtr<Mesh>();
    }
    if (IsGltfPath(path)) {
        return LoadGltf(path).mesh;
    }
    const Utf8String key(path);
    if (const SharedPtr<Mesh>* cached = meshCache.Find(key)) {
        return *cached;
    }
    auto mesh = MakeShared<Mesh>(Utf8String(path));
    if (!Mesh::TryLoadFromObj(path, *mesh)) {
        return SharedPtr<Mesh>();
    }
    meshCache.Add(key, mesh);
    return mesh;
```

### 步骤 5 — 在你的引擎里生成一个 OBJ 道具

```cpp
SharedPtr<Mesh> rock = cache.LoadMesh("assets/props/rock.obj");
if (rock) {
    auto* o = world.CreateGameObject();
    o->AddComponent<MeshComponent>(rock, SceneMeshSlot::Custom, Vector3::One);
}
```

Custom 槽会在提交时触发 VulkanCustomMeshPool 打包。

### 步骤 6 — 检查绕序和剔除

如果网格看起来内外翻了，把三角形顺序和 Spark 的 glTF 绕序翻转逻辑比一比。Blender 出来的 OBJ 可能需要在迷你引擎里检查反向 Z 或剔除模式。

### 步骤 7 — 里程碑检查：带贴图的 OBJ 落在地面上

一个 OBJ 道具放在 `SceneMeshSlot::Custom`，带反照率色调或 baseColor 贴图。包围盒应该能框住物体，不必靠手猜缩放。

## 5. 它和引擎其余部分怎么接

**加载 glTF** 会在 PBR 和蒙皮角色上取代 OBJ。**资源缓存** 按路径去重已经加载的 Mesh。提交给绘制项标上 `customMesh` 之后，**自定义网格池** 负责上传。

## 6. 坑与调试

- **忘记 OBJ 索引从 1 开始** — 差一就会把几何弄乱；Spark 在索引池时减 1。
- **以为会焊接** — 顶点数可能多于不重复的位置；硬边法线需要分开的角点。
- **巨大的 ASCII 文件** — 生产请用 glTF；OBJ 是教学台阶。
- **文件缺失** — TryLoadFromObj 返回 false；生成之前先检查 LoadMesh 是否给出空的 SharedPtr。

## 7. 练习

1. 加载一个立方体 OBJ，把顶点数和 CreateUnitCube 比较。
2. 弄坏一行面数据，确认加载器跳过坏角点，进程不崩溃。
3. 经缓存把同一路径加载两次，断言 SharedPtr 地址相等。

## 小结

OBJ 加载把面角展开成 Mesh 顶点并做三角化；缓存和 Custom 槽再把它接进渲染器的池。

---

下一章：[加载 glTF](03-load-gltf-chi.md)。
