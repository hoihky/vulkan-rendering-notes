# 网格数据结构

> **跟着做的里程碑：** 彩色立方体和地面通过 MeshComponent 画出来，并且落到正确的 SceneMeshSlot。

**本章你会学会：**

- 定义 Spark 的 `Mesh::Vertex` 布局，以及索引三角形列表。
- 在 `SceneMeshSlot::UnitCube` 和 `Custom` 之间选择：程序生成几何走内置槽，导入几何走自定义槽。
- 计算轴对齐包围盒，用来缩放模型、给相机取景。

## 1. 我们要解决的问题

第五部分已经有了变换和绘制收集，但每个道具仍然默认是内置的立方体和平面。真正的内容需要一种 **CPU 网格类型**：顶点、索引、可选的包围盒。它能在多个实体之间共享，而且不依赖 Vulkan。

跟着做的目标：用 `Mesh` 加上 `MeshComponent` 表示一个彩色立方体和一块地面，并弄清哪些槽走静态 GPU 包、哪些走动态自定义路径。

### 什么是网格？（给完全的初学者）

游戏里的 **三维模型** 由 **三角形** 组成。GPU 只光栅化三角形（特殊模式下才画线和点）。**网格** 是引擎在 CPU 上装这些数据的容器：

- **顶点** — 三角形的角点，每个角点带位置、法线、UV 等属性
- **索引** — 哪三个顶点组成一个三角形

举例：一个四边形有四个角，画成 **两个** 三角形，所以有六个索引。你仍然可以只存四个不重复的顶点，用索引复用角点。

```text
Vertices:  A B C D  (positions in 3D space)
Indices:   0,1,2  and  0,2,3  → two triangles ABC and ACD
```

`vkCmdDrawIndexed` 的意思是：每个三角形先查三个索引，再取出三个顶点，然后跑着色器。

### 为什么网格要和 GameObject 分开

**GameObject** 是世界里的一个实体（一棵树、玩家、一颗子弹）。**Mesh** 是可共享的几何——同一棵橡树网格可以摆出 500 棵树，每棵树变换不同。Spark 的拆法是：

```text
SharedPtr<Mesh>  ← loaded once, read-only geometry
MeshComponent    ← per-entity: which mesh + which render slot + fallback color
TransformComponent ← per-entity: position, rotation, scale
```

没有这层拆分，复制一片森林就会把顶点数据复制成兆字节级别。

### 静态槽和自定义上传（两条 GPU 路径）

Spark 把最常见的两种情况分开优化：

| `SceneMeshSlot` | 几何 | GPU 路径 | 何时使用 |
|-----------------|----------|----------|------|
| `UnitCube` | 引擎内置立方体 | 预先上传的静态 `VkBuffer` | 调试、占位 |
| `GroundPlane` | 引擎内置平面 | 预先上传的静态 `VkBuffer` | 示例里的地面 |
| `Custom` | 任意 `SharedPtr<Mesh>` | `VulkanCustomMeshPool` 每帧上传或按缓存复用 | glTF 导入、程序生成 |

**初学者规则：** 文件是从磁盘加载的，几乎总是用 `SceneMeshSlot::Custom`。内置槽是为了让第二部分在导入器出现之前就能画立方体。

### 走一遍：一个顶点怎么到屏幕上

1. **制作** — Blender 导出位置 `(0.5, 1.0, 0.2)`、法线 `(0,1,0)`、UV `(0.3, 0.7)`。
2. **导入** — glTF 加载器把 `Mesh::Vertex` 写进 `Array<Vertex>`。
3. **玩法** — `MeshComponent` 引用这份网格；`TransformComponent` 把物体放在 `(10, 0, 5)`。
4. **提交** — `SceneDrawItem` 拿到世界矩阵、网格槽和材质层。
5. **上传** — 自定义池把顶点数组拷进 GPU 缓冲（或复用已缓存的上传）。
6. **录制** — `vkCmdBindVertexBuffers`、`vkCmdBindIndexBuffer`、`vkCmdDrawIndexed`。
7. **顶点着色器** — 用 `model * viewProj` 变换位置。
8. **片元着色器** — 按插值后的 UV 采样贴图，再算光照。
9. **HDR 帧缓冲** — 存线性颜色（第十部分）。
10. **色调映射** — 压到显示器范围，然后呈现。

后面每一章都会把其中一步换成生产级细节。第六部分盯住第 1–3 步；第二部分盯第 5–6 步；第四部分盯第 8 步；第十部分盯第 9–10 步。

## 1b. 概念深挖 — 完整顶点布局与 MeshComponent

### 生产用的 Vertex 记录（超出位置 / 法线 / UV）

Spark 的刚性 `Mesh::Vertex` 带有 glTF 导入器会填的字段：

```cpp
// include/spark/scene/mesh/Mesh.hpp (lines 25–33)
struct Vertex {
    Vector3 position{Vector3::Zero};
    Vector3 normal{Vector3::UnitZ};
    Vector2 texCoord{Vector2::Zero};
    Vector2 texCoord1{Vector2::Zero};   // second UV set (lightmaps, etc.)
    Vector4 color{1, 1, 1, 1};          // vertex color multiplier
    Vector4 tangent{};                  // xyz = tangent, w = bitangent handedness
};
```

`MeshComponent` 把 `SharedPtr<Mesh>` 和渲染槽、缺省色调配在一起：

```cpp
// include/spark/ecs/components/rendering/MeshComponent.hpp (concept)
class MeshComponent {
    SharedPtr<Mesh> mesh;
    SceneMeshSlot slot = SceneMeshSlot::UnitCube;
    Vector3 albedo{1, 1, 1};  // used when no MaterialComponent
};
```

### 交错的 GPU 步长要和 VulkanSceneVertexLayout 对齐

`VulkanCustomMeshPool` 打包刚性网格时，`VulkanGpuMeshInterleaved::AppendRigidVertexToInterleaved` 按着色器 location 的顺序写 float。`scene.vert` 里位置 0–2 和这份打包对齐。蒙皮网格会在颜色后面再追加关节索引（按位转成 float）和权重。

### TryComputeAxisAlignedBounds — 到处都用

```cpp
// Demos scale imported glTF to target height:
Vector3 bmin, bmax;
if (mesh->TryComputeAxisAlignedBounds(bmin, bmax)) {
    const float h = bmax.y - bmin.y;
    const float scale = targetHeight / h;
    transform->SetScale({scale, scale, scale});
}
```

CharacterCameraDemo 和 ThreeDDemo 用包围盒给相机取景、给树缩放。加载之后做一遍 O(n) 扫描就够了，很便宜。

## 2. 核心概念

### CPU 网格是共享资源

**网格** 是 CPU 上的几何：顶点数组（位置、法线、UV）加上描述三角形角点的索引缓冲。Spark 让网格 **与渲染器无关**——`Mesh` 里面没有 `VkBuffer`。多个 `MeshComponent` 可以共享同一个 `SharedPtr<Mesh>`，变换则按实体分开。

### 索引三角形

每个三角形是 `vertices[]` 里的三个索引。`vkCmdDrawIndexed` 通过索引缓冲取出角点属性，共享的角点可以复用数据。Spark 到处使用 **`uint32_t` 索引**，大的 glTF 资源不会撞上 16 位上限。

### 内置槽与自定义几何

`SceneMeshSlot::UnitCube` 和 `GroundPlane` 对应渲染器初始化时创建一次的静态 GPU 包。`SceneMeshSlot::Custom` 的意思是“这一帧把这份 CPU 网格上传进动态池”——导入的 glTF 树和道具走这条路。

### 程序生成的约定

Spark 的程序生成辅助函数（`CreateUnitCube`、`CreateGroundPlane` 等）会在面角上复制顶点，因为同一角点的 UV 往往不同。立方体是 **24 个顶点 / 36 个索引**，不是 8/36。绕序和法线按 Vulkan 背面剔除、配合 Spark 的透视相机来选。

### 轴对齐包围盒

`TryComputeAxisAlignedBounds` 扫描位置求最小最大。示例用它把树缩到目标高度，也用来给调试相机取景。包围盒留在 CPU 上，后面的剔除章节再消费。

### MeshSubmesh：一份缓冲，多种材质

glTF 经常是 **一个网格里多个图元**，每个图元引用不同材质。Spark 不把它们拆成多个 `Mesh`。一份 `Mesh` 持有共享的顶点/索引缓冲，再用 `MeshSubmesh` 数组切出片段：

```cpp
// include/spark/scene/mesh/MeshSubmesh.hpp (lines 15–31)
/** Index range + glTF material index for one primitive within a shared vertex buffer. */
struct MeshSubmesh {
    std::uint32_t indexOffset = 0;
    std::uint32_t indexCount = 0;
    std::uint32_t materialIndex = 0;
    Array<MeshSubmeshVariantMapping> variantMappings;

    [[nodiscard]] std::uint32_t ResolveMaterialIndex(const std::uint32_t activeVariant) const noexcept {
        for (std::size_t i = 0; i < variantMappings.GetSize(); ++i) {
            if (variantMappings[i].variantIndex == activeVariant) {
                return variantMappings[i].materialIndex;
            }
        }
        return materialIndex;
    }
};
```

每个 glTF **图元** 先追加顶点和索引，再记一条子网格：`indexOffset`、`indexCount`、`materialIndex`。

```cpp
// src/spark/scene/assets/gltf/GltfMeshBuilder.cpp (lines 127–137)
    MeshSubmesh submesh{};
    submesh.indexOffset = indexOffset;
    submesh.indexCount = indexCount;
    submesh.materialIndex = MaterialIndex(data, prim->material);
    for (cgltf_size mi = 0; mi < prim->mappings_count; ++mi) {
        MeshSubmeshVariantMapping mapping{};
        mapping.variantIndex = static_cast<std::uint32_t>(prim->mappings[mi].variant);
        mapping.materialIndex = MaterialIndex(data, prim->mappings[mi].material);
        submesh.variantMappings.PushBack(mapping);
    }
    outMesh.GetSubmeshes().PushBack(submesh);
```

提交时，每个子网格变成一条独立的 `SceneDrawItem`，`submeshIndex = si`。GPU 对每个子网格发一次 `vkCmdDrawIndexed`，用打包后的自定义网格池里的 `firstIndex` 和 `indexCount` 切共享索引缓冲。一把导入的 `.glb` 椅子，木头、金属、布料三种材质，顶点数据不用复制。

**设计规则：** 若 `GetSubmeshes().GetSize() > 1`，网格要配 `MultiMaterialComponent`（第六部分第 3 章，第七部分第 5 章）。单独一个 `MaterialComponent` 只影响第一个子网格；没有子网格表时才作用在整份缓冲上。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Spark 落在哪里。

### 带 Vertex 和索引的 Mesh 类

**概念：** CPU 网格是共享资源

**决策：** 带 Vertex 和索引的 Mesh 类

**原因：** 一种类型同时喂程序图元、OBJ 和烘焙过的 glTF。GPU 上传留在 VulkanCustomMeshPool。

**在 Spark 中：** `include/spark/scene/mesh/Mesh.hpp`

### uint32_t 索引数组

**概念：** 索引三角形

**决策：** uint32_t 索引数组

**原因：** 和提升后的 glTF UNSIGNED_INT / SHORT 访问器对齐，主角资源不会被静默截断。

**在 Spark 中：** `Mesh::GetIndices()` — `Array<std::uint32_t>`

### 绘制项上的 SceneMeshSlot 枚举

**概念：** 内置槽与自定义几何

**决策：** 绘制项上的 SceneMeshSlot 枚举

**原因：** 渲染器按槽下标绑定静态几何；自定义路径每帧打包任意 `SharedPtr<Mesh>`。

**在 Spark 中：** `include/spark/engine/SceneRenderParams.hpp` — `SceneMeshSlot`

### Mesh 上的静态工厂方法

**概念：** 程序生成的约定

**决策：** Mesh 上的静态工厂方法

**原因：** 示例可以不带资源文件就跑；顶点布局和导入内容相同，着色器路径也是一条。

**在 Spark 中：** `src/spark/scene/mesh/Mesh.cpp` — `CreateUnitCube`、`CreateGroundPlane`

### Mesh 上的 TryComputeAxisAlignedBounds

**概念：** 轴对齐包围盒

**决策：** Mesh 上的 TryComputeAxisAlignedBounds

**原因：** 加载后一次便宜的 O(n) 扫描；CharacterCameraDemo 用包围盒高度缩放 glTF 树。

**在 Spark 中：** Mesh.hpp 里的 `Mesh::TryComputeAxisAlignedBounds`

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Spark 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/scene/mesh/Mesh.hpp`
- `src/spark/scene/mesh/Mesh.cpp`
- `include/spark/engine/SceneRenderParams.hpp`
- `shaders/scene.vert`

### 步骤 1 — 读 Mesh 的顶点记录

*CPU 侧网格，适合 SharedPtr，不含 Vulkan 类型。*

```cpp
// include/spark/scene/mesh/Mesh.hpp (lines 15–44)
/**
 * CPU-side mesh (vertices + indices). Shared across GameObjects / MeshComponents via SharedPtr.
 * GPU upload is renderer-specific and stays outside this type.
 */
class Mesh {
public:
    struct Vertex {
        Vector3 position{Vector3::Zero};
        Vector3 normal{Vector3::UnitZ};
        Vector2 texCoord{Vector2::Zero};
    };

    Mesh() = default;
    explicit Mesh(Utf8String meshName);

    [[nodiscard]] Utf8String& GetName() noexcept { return name; }
    [[nodiscard]] const Utf8String& GetName() const noexcept { return name; }

    [[nodiscard]] Array<Vertex>& GetVertices() noexcept { return vertices; }
    [[nodiscard]] const Array<Vertex>& GetVertices() const noexcept { return vertices; }

    [[nodiscard]] Array<std::uint32_t>& GetIndices() noexcept { return indices; }
    [[nodiscard]] const Array<std::uint32_t>& GetIndices() const noexcept { return indices; }

    void Clear() noexcept;

    void AddVertex(const Vertex& v);
    void AddTriangle(std::uint32_t i0, std::uint32_t i1, std::uint32_t i2);

    /** Axis-aligned quad in XY at z=0, w x h, two triangles; normals +Z. */
```

注意头注释：GPU 上传是渲染器自己的事，留在 `Mesh` 外面。

### 步骤 2 — 看程序立方体的拓扑

*按面复制顶点：每面 4 个顶点，两个三角形。*

```cpp
// src/spark/scene/mesh/Mesh.cpp (lines 130–147)
    for (int f = 0; f < 6; ++f) {
        const std::uint32_t base = static_cast<std::uint32_t>(m.vertices.GetSize());
        for (int k = 0; k < 4; ++k) {
            Vertex v;
            v.position = p[faces[f][k]];
            v.normal = n[f];
            v.texCoord = faceUv[k];
            m.vertices.PushBack(v);
        }
        m.indices.PushBack(base);
        m.indices.PushBack(base + 1);
        m.indices.PushBack(base + 2);
        m.indices.PushBack(base);
        m.indices.PushBack(base + 2);
        m.indices.PushBack(base + 3);
    }
    return m;
}
```

把索引数（36）和“只有 8 个角”的朴素立方体比一比。UV 接缝要求复制顶点。

### 步骤 3 — 看绘制项上的 SceneMeshSlot

*内置槽：UnitCube、GroundPlane、Custom。*

```cpp
// include/spark/engine/SceneRenderParams.hpp (lines 42–48)
/** Built-in mesh slots matching the Vulkan scene vertex/index pack (see VulkanRenderer::CreateSceneGeometry). */
enum class SceneMeshSlot : std::uint8_t {
    UnitCube = 0,
    GroundPlane = 1,
    /** Arbitrary CPU mesh uploaded each frame into the renderer's dynamic scene buffers (see customMesh). */
    Custom = 2,
};
```

### 步骤 4 — 在你的跟着做工程里接上 MeshComponent

```cpp
auto mesh = MakeShared<Mesh>(Mesh::CreateUnitCube());
auto* prop = world.CreateGameObject();
prop->AddComponent<TransformComponent>()->SetTranslation({2, 0.5f, 0});
prop->AddComponent<MeshComponent>(mesh, SceneMeshSlot::UnitCube, Vector3{0.8f, 0.2f, 0.2f});
```

内置槽的绘制会跳过自定义池。glTF 导入之前，这对早期里程碑很合适。

### 步骤 5 — 几何建完后算包围盒

```cpp
Vector3 bmin, bmax;
if (mesh->TryComputeAxisAlignedBounds(bmin, bmax)) {
    const float height = bmax.y - bmin.y;
    // scale / camera framing
}
```

### 步骤 6 — 让顶点 location 和 scene.vert 对上

*顶点输入：位置、法线、UV、切线；蒙皮路径还有关节和权重。*

```glsl
// shaders/scene.vert (lines 4–10)
layout(location = 0) in vec3 inPosition;
layout(location = 1) in vec3 inNormal;
layout(location = 2) in vec2 inTexCoord;
layout(location = 3) in vec4 inTangent;
// Packed joint indices (bit pattern of uint stored in float) — avoids integer vertex fetch issues on some MVK paths.
layout(location = 4) in vec4 inJointsPacked;
layout(location = 5) in vec4 inWeights;
```

刚性 `Mesh::Vertex` 提供 location 0–2。蒙皮网格以后再加切线和关节流。

### 步骤 7 — 里程碑检查：一个立方体加一块地面

道具用 `SceneMeshSlot::UnitCube`，相机下面用 `GroundPlane`。RenderDoc 里应该看到两份不同的静态顶点缓冲，还没有自定义池上传。

## 5. 它和引擎其余部分怎么接

**加载 OBJ** 和 **加载 glTF** 把文件填进同一个 `Mesh` 结构。**自定义网格池** 每帧上传 `SceneMeshSlot::Custom` 的几何。**蒙皮 glTF** 在顶点布局上加关节和权重，索引缓冲的模式不变。

## 6. 坑与调试

- **立方体角点共用一个 UV** — 贴图会糊开；像 Spark 的 `CreateUnitCube` 那样按面复制顶点。
- **大资源用 16 位索引** — Spark 用 uint32_t；不要把 glTF 索引静默向下转换。
- **把 VkBuffer 放进 Mesh** — 共享和热重载都会坏；GPU 资源留在渲染器里。
- **网格槽选错** — glTF 挂在 UnitCube 槽上会画错静态缓冲；导入内容用 Custom。

## 7. 练习

1. 打印 `CreateUnitCube` 和 `CreateGroundPlane` 的顶点、索引数量。
2. 记下 `Mesh::Vertex` 的字节步长，和刚性绘制的 GLSL location 偏移（location 0–2）对比。
3. 生成两个共享同一个 `SharedPtr<Mesh>` 的 `MeshComponent`；确认 CPU 只有一份拷贝，绘制项有两条。
4. 用 `AddTriangle` 做一座程序金字塔，算包围盒，并把中心移到原点。
5. 传入自定义网格指针，却用错误的 `SceneMeshSlot::UnitCube` 绘制，描述你看到的画面错误。

## 小结

Mesh 是 CPU 顶点加上 uint32 索引，与渲染器无关；SceneMeshSlot 决定走静态上传还是自定义 GPU 上传。

---

下一章：[加载 OBJ](02-load-obj-chi.md)。
