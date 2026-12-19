# 高度场生成

> **跟着做的里程碑：** TerrainDemo 里能看到受光的程序化山丘，着色法线方向正确。

**你会学到：**

- 用 TerrainMeshGenerator，从二维高度采样生成规则网格。
- 用相邻高度差算出每个顶点的法线。
- 地形几何走 `SceneMeshSlot::Custom` 和自定义网格池。

## 1. 要解决的问题

户外场景需要大片地面。**高度场**用高度采样把 XZ 网格拔起来：演示用程序化 fBM（分形布朗运动），以后可以换成笔刷或导入的高度图。Afire 把生成放在 **`TerrainMeshGenerator`** 里，纯 CPU；GPU 只看到结果网格，和普通道具一样。

里程碑：跑起 `TerrainDemo`，确认山丘受光、法线正确，开着背面剔除时朝向也对、看得见。

### 地形就是一张高度场（入门）

**地形**是铺向远处的地面。引擎往往不用给每座山单独做网格文件，而是用一张 **高度场**：

- 二维格子上的高度 `height[x][z]`（也可以是噪声函数）。
- 每个格点变成一个顶点，每个格子拆成两个三角形。

```text
Top view (XZ grid):          Side view (heights):

  ●───●───●                  ●
  │ \ │ / │                 / \
  ●───●───●                ●───●───●  hills
  │ / │ \ │
  ●───●───●
```

Afire 的 `TerrainMeshGenerator` 在 **CPU** 上跑，加载时或笔刷改高度时都会跑。之后仍走和 glTF 道具相同的 `Mesh` + `Custom` 槽位。片元着色器不管“这是不是地形”，它只看到法线和反照率，和任何网格一样。

**由高度推法线：** 每个顶点采样邻居高度来估计坡度。坡越陡，法线越倾斜，方向光下山坡上的草地就越暗。

## 1b. 概念深挖 — 从 CPU 高度场到自定义网格槽

### fBM 填高度；BuildIntoFromHeights 吐出拓扑

Afire 的户外地面是规则 XZ 网格。`FillProceduralHeights` 叠加多层平滑噪声；`BuildIntoFromHeights` 摆顶点、写三角形索引，再根据邻居高度差推导法线：

```cpp
// src/afire/scene/mesh/TerrainMeshGenerator.cpp (lines 86–89, 137–156)
            const float h = (Fbm(nxw, nzw, settings) * 2.0F - 1.0F) * settings.heightScale;
            outHeights.PushBack(h);
// ...
            Vector3 t{R.x - L.x, R.y - L.y, R.z - L.z};
            Vector3 b{U.x - D.x, U.y - D.y, U.z - D.z};
            Vector3 n = Vector3::Cross(b, t);
            verts[i].normal = n.Normalized();
```

GPU 片元着色器同样只看到位置、法线和 UV，和任何受光网格一样。

### 自定义网格槽，和不透明通道里的 glTF 道具同一条路

生成的几何走 `SceneMeshSlot::Custom` 和 `VulkanCustomMeshPool`，提交和录制路径与导入的道具相同。平面 UV 按世界 XZ 缩放，`worldUnitsPerTextureRepeat` 控制草地、泥土材质的平铺（第七篇）。

### 绕序跟引擎约定一致

`BuildIntoFromHeights` 里的三角形绕序与单位立方体、Vulkan 背面剔除一致，TerrainDemo 的山丘在默认剔除模式下应保持可见。绕序反了，地形会消失，只在阴影通道里留下深度剪影。

## 2. 核心概念

### 高度场网格拓扑

户外地面通常是一张 **高度场**：规则 XZ 网格，每个顶点高度来自一个标量采样。Afire 用 `TerrainGeneratorSettings` 推出这些数量：

```text
vertexCountX = max(2, subdivX) + 1
vertexCountZ = max(2, subdivZ) + 1
heightSamples = vertexCountX × vertexCountZ
world step X  = 2 × halfExtentX / (vertexCountX - 1)
```

每个四边形由四个相邻高度采样拆成两个三角形。细分越高，轮廓越贴，GPU 开销大致线性增长。细分要和相机附近阴影级联的纹素密度相称（第 5 章会流式加载很多小块，而不是一张巨型网格）。

### 程序化 fBM 填高度

`FillProceduralHeights` 按八度、持续度、空隙度和种子评估多层平滑噪声：

```text
h = (Fbm(nx, nz, settings) * 2 - 1) * heightScale
```

导入的高度图可以先填进同一块 `Array<float>`，再交给 `BuildIntoFromHeights`，从而换掉 fBM。

### 三角形绕序与索引

```cpp
mesh.AddTriangle(i0, i1, i2);
mesh.AddTriangle(i1, i3, i2);
```

绕序反了，开着背面剔除时整片地形会 **看不见**。

### 平面 UV 平铺

```cpp
v.texCoord = { x / uvRepeat, z / uvRepeat };
```

`MaterialComponent` 在这组平面 UV 上提供反照率、法线和 ORM（第七篇）。

### 法线重建遍

```text
n = normalize(cross(upNeighbor - downNeighbor, rightNeighbor - leftNeighbor))
```

笔刷改完高度后必须重算法线（第 2 章），否则坡面着色会错。

### 自定义网格槽的上传路径

`TerrainComponent::RegenerateMesh` 指定 **`SceneMeshSlot::Custom`**，和 glTF 道具共用动态池（第六篇）。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 里的落点。

### TerrainMeshGenerator 的静态 API

**概念：** 高度场网格拓扑

**决策：** TerrainMeshGenerator 使用静态 API

**原因：** 纯 CPU 函数，不碰 Vulkan，高度到网格的转换可以单独测。

**在 Afire 里：** `include/afire/scene/TerrainMeshGenerator.hpp`。

### TerrainGeneratorSettings 可调参数

**概念：** 程序化 fBM 填高度

**决策：** 可调项放在 TerrainGeneratorSettings

**原因：** 八度、持续度、种子挂在组件上，演示里改参数不用改代码。

**在 Afire 里：** `include/afire/scene/TerrainGeneratorSettings.hpp`。

### 在生成器注释里写明绕序

**概念：** 三角形绕序与索引

**决策：** 在生成器注释里写明绕序

**原因：** 以后的导入器照同一顺序抄，程序化网格和手工网格共用一套约定。

**在 Afire 里：** `TerrainMeshGenerator.cpp` 第 130–132 行。

### 设置里的 worldUnitsPerTextureRepeat

**概念：** 平面 UV 平铺

**决策：** worldUnitsPerTextureRepeat 放在设置里

**原因：** UV 缩放是制作参数，不是写死在着色器里的魔数。

**在 Afire 里：** `TerrainMeshGenerator.cpp` 第 116–117 行。

### 顶点网格上的第二遍

**概念：** 法线重建遍

**决策：** 在顶点网格上再走一遍

**原因：** `BuildIntoFromHeights` 对导入高度和程序化填充都能用。

**在 Afire 里：** `TerrainMeshGenerator.cpp` 第 136–158 行。

### MeshComponent 的 Custom 槽

**概念：** 自定义网格槽的上传路径

**决策：** 使用 MeshComponent 的 Custom 槽

**原因：** 地形走标准不透明场景通道，不需要单独的地形渲染器。

**在 Afire 里：** 组件 cpp 中的 `TerrainComponent::RegenerateMesh`。

## 4. 实现走读

按顺序做。整本书都在扩展同一套小引擎；Afire 是可以编译、运行、对照 diff 的参考实现。

### 本章涉及的 Afire 文件

- `src/afire/scene/TerrainMeshGenerator.cpp`
- `include/afire/scene/TerrainMeshGenerator.hpp`
- `include/afire/demo/TerrainDemo.hpp`

### 步骤 1 — 读网格计数辅助函数

顶点数和高度采样数。

*网格计数*

```cpp
// src/afire/scene/TerrainMeshGenerator.cpp (lines 58–70)
std::int32_t TerrainMeshGenerator::GridVertexCountX(const TerrainGeneratorSettings& settings) noexcept {
    return (std::max)(std::int32_t{2}, settings.subdivX) + 1;
}

std::int32_t TerrainMeshGenerator::GridVertexCountZ(const TerrainGeneratorSettings& settings) noexcept {
    return (std::max)(std::int32_t{2}, settings.subdivZ) + 1;
}

std::size_t TerrainMeshGenerator::HeightSampleCount(const TerrainGeneratorSettings& settings) noexcept {
    const std::int32_t nx = GridVertexCountX(settings);
    const std::int32_t nz = GridVertexCountZ(settings);
    return static_cast<std::size_t>(nx) * static_cast<std::size_t>(nz);
}
```

### 步骤 2 — 看 FillProceduralHeights

fBM 填高度的循环。

*FillProceduralHeights*

```cpp
// src/afire/scene/TerrainMeshGenerator.cpp (lines 72–92)
void TerrainMeshGenerator::FillProceduralHeights(const TerrainGeneratorSettings& settings, Array<float>& outHeights) {
    const std::int32_t nx = GridVertexCountX(settings);
    const std::int32_t nz = GridVertexCountZ(settings);
    const std::size_t need = static_cast<std::size_t>(nx) * static_cast<std::size_t>(nz);
    outHeights.Clear();
    outHeights.Reserve(need);
    const float hx = settings.halfExtentX;
    const float hz = settings.halfExtentZ;
    for (std::int32_t iz = 0; iz < nz; ++iz) {
        const float tz = static_cast<float>(iz) / static_cast<float>(nz - 1);
        const float z = -hz + tz * (2.0F * hz);
        for (std::int32_t ix = 0; ix < nx; ++ix) {
            const float tx = static_cast<float>(ix) / static_cast<float>(nx - 1);
            const float x = -hx + tx * (2.0F * hx);
            const float nxw = x * settings.noiseScale;
            const float nzw = z * settings.noiseScale;
            const float h = (Fbm(nxw, nzw, settings) * 2.0F - 1.0F) * settings.heightScale;
            outHeights.PushBack(h);
        }
    }
}
```

### 步骤 3 — 走一遍顶点和索引构建

位置、UV、索引。

*网格构建*

```cpp
// src/afire/scene/TerrainMeshGenerator.cpp (lines 106–134)
    mesh.GetVertices().Reserve(need);
    for (std::int32_t iz = 0; iz < nz; ++iz) {
        const float tz = static_cast<float>(iz) / static_cast<float>(nz - 1);
        const float z = -hz + tz * (2.0F * hz);
        for (std::int32_t ix = 0; ix < nx; ++ix) {
            const float tx = static_cast<float>(ix) / static_cast<float>(nx - 1);
            const float x = -hx + tx * (2.0F * hx);
            const std::size_t idx = static_cast<std::size_t>(iz * nx + ix);
            Mesh::Vertex v{};
            v.position = {x, heights[idx], z};
            const float uvRepeat = (std::max)(settings.worldUnitsPerTextureRepeat, 1.0e-3F);
            v.texCoord = {x / uvRepeat, z / uvRepeat};
            mesh.AddVertex(v);
        }
    }

    auto& idxBuf = mesh.GetIndices();
    idxBuf.Reserve(static_cast<std::size_t>(nx - 1) * static_cast<std::size_t>(nz - 1) * 6U);
    for (std::int32_t iz = 0; iz < nz - 1; ++iz) {
        for (std::int32_t ix = 0; ix < nx - 1; ++ix) {
            const std::uint32_t i0 = static_cast<std::uint32_t>(iz * nx + ix);
            const std::uint32_t i1 = i0 + 1U;
            const std::uint32_t i2 = static_cast<std::uint32_t>((iz + 1) * nx + ix);
            const std::uint32_t i3 = i2 + 1U;
            // Winding matches unit cube / Vulkan PerspectiveVulkan back-face culling (not glTF CCW).
            mesh.AddTriangle(i0, i1, i2);
            mesh.AddTriangle(i1, i3, i2);
        }
    }
```

### 步骤 4 — 读法线遍

邻居叉积得到法线。

*法线*

```cpp
// src/afire/scene/TerrainMeshGenerator.cpp (lines 136–158)
    auto& verts = mesh.GetVertices();
    for (std::int32_t iz = 0; iz < nz; ++iz) {
        for (std::int32_t ix = 0; ix < nx; ++ix) {
            const std::size_t i = static_cast<std::size_t>(iz * nx + ix);
            const std::int32_t ixL = (std::max)(ix - 1, 0);
            const std::int32_t ixR = (std::min)(ix + 1, nx - 1);
            const std::int32_t izD = (std::max)(iz - 1, 0);
            const std::int32_t izU = (std::min)(iz + 1, nz - 1);
            const Vector3& L = verts[static_cast<std::size_t>(iz * nx + ixL)].position;
            const Vector3& R = verts[static_cast<std::size_t>(iz * nx + ixR)].position;
            const Vector3& D = verts[static_cast<std::size_t>(izD * nx + ix)].position;
            const Vector3& U = verts[static_cast<std::size_t>(izU * nx + ix)].position;
            Vector3 t{R.x - L.x, R.y - L.y, R.z - L.z};
            Vector3 b{U.x - D.x, U.y - D.y, U.z - D.z};
            Vector3 n = Vector3::Cross(b, t);
            if (n.LengthSquared() > 1.0e-12F) {
                n = n.Normalized();
            } else {
                n = Vector3::UnitY;
            }
            verts[i].normal = n;
        }
    }
```

### 步骤 5 — 跑 TerrainDemo

带 CSM 和雾的户外基线。

### 步骤 6 — 打印网格统计

顶点数和三角形数，用来做预算。

### 步骤 7 — 肉眼核对绕序

地形看不见就先查剔除。

### 步骤 8 — 里程碑：受光的程序化山丘

坡面上的着色法线正确。

## 5. 和引擎其余部分怎么接上

第六篇的自定义网格池负责上传动态几何。第七篇的材质用平面 UV 给地形贴图。第九篇的 CSM 阴影要求地形绘制带投射/接收标志。第 2 章的 **`TerrainComponent`** 掌管重建的生命周期。

**帧图提醒：** 模拟和组件更新发生在 `OnUpdate`；快照填充发生在 `OnRender` 或专门的提交阶段；GPU 工作在 `PresentFrame`。第十一篇和第十二篇都不会从玩法代码里新增 Vulkan 调用，只是往快照上加数组，并在 `VulkanRenderer` 里增加录制槽。每增加一种绘制，都对照第十篇的 HDR 顺序：世界内容进 HDR 子通道，屏幕 UI 放在色调映射之后。

高度场的输出交给 TerrainComponent（第 2 章）和不透明通道（第 3 章）。上传路径与第五篇的静态几何相同。这里的噪声只在 CPU 上算，GPU 地形位移是以后的扩展。

## 6. 坑与调试

- **绕序反了** — 背面剔除打开时整片地形消失。
- **改完高度没有重算法线** — 编辑过的坡面光照看起来是错的。
- **高度缓冲长度对不上** — 数量不对时 `BuildIntoFromHeights` 会提前返回。
- **细分太高，实时整网重建吃不消** — 笔刷路径会重建整张网格；演示里要给细分留预算（第 5 章的流式路线图）。
- **UV 重复距离太小** — 草地被拉得很稀，把 `worldUnitsPerTextureRepeat` 调大。

**调试流程：** 画面不对时，用 RenderDoc 抓一帧，列出 (1) 通道名、(2) 附件格式、(3) 绑定的管线、(4) 一次失败绘制的 push / SSBO 字节。拿同一份 Demo 的 Afire 抓帧对照。校验错误带 VUID，去 Khronos 规范里搜。CPU 侧先打快照数组长度（`sprites`、`tilemaps`、`draws`），经常能在进 GPU 调试之前发现提交是空的。

绕序反了会把整片地形剔掉，用已知光照方向核对。`BuildIntoFromHeights` 在高度数量不匹配时会静默返回，笔刷迭代时在调试构建里断言尺寸。

## 7. 练习

1. 生成 64×64 高度场，打印顶点数和三角形数。
2. 用调试着色器覆盖，把法线画成颜色。
3. 在 TerrainDemo 里并排比较平面和 fBM 地形。
4. 改设置里的种子，确认细分不变时山形会变。
5. 核对三角形数等于 `subdivX * subdivZ * 2`。

## 小结

高度场把规则 XZ 网格按高度采样拔起来，并带上算出的法线和平面 UV。Afire 在 TerrainMeshGenerator 里完成生成，再经 Custom 网格槽上传。

---

下一章：[TerrainComponent](02-terrain-component-chi.md)。
