# 顶点缓冲与索引缓冲

> **跟着做的里程碑：** 你理解暂存到设备的上传、交错顶点布局，以及用 `vkCmdBindVertexBuffers` / `vkCmdBindIndexBuffer` 做索引绘制。

**你将学会：**

- 把顶点属性按正确的步长和用途标志装进 GPU 缓冲。
- 经暂存缓冲上传 CPU 上的网格数据。
- 用索引偏移让多个网格共用一块顶点缓冲。

## 1. 要解决的问题

着色器期望 `location` 0..N 上有顶点属性。Vulkan 从绑成顶点缓冲的**设备本地内存**把它们送进来。CPU 侧 `Mesh` 的顶点必须：

1. 转成管线期望的**交错布局**
2. 以 `TRANSFER_DST` 用途拷到 GPU 内存
3. 绘制时用正确的**索引区间**引用

Afire 在 `CreateSceneGeometry` 里把立方体、地面和精灵四边形打进**一对**静态 VB/IB——小块内置几何这样很省，第 6 部分导入网格时也会复用这个模式。

## 1b. 概念深入——CreateSceneGeometry 的打包缓冲

### 一块 VB/IB，三个子网格——按子区间绘制

Afire 把立方体、地面和精灵四边形上传到**同一块**设备本地顶点缓冲和索引缓冲。绘制项用索引区间选几何，而不是重新绑定缓冲：

```text
Interleaved vertex buffer (device-local):
  [cube verts 0..7][plane verts 8..11][sprite verts 12..15]

Index buffer:
  [cube indices 0..35][plane indices 36..41][sprite indices 42..47]
   ↑ firstIndex=0      ↑ planeFirstIndex=36   ↑ spriteQuadFirstIndex=42
```

| 子网格 | `firstIndex` | `indexCount` | `vertexOffset` |
|---------|--------------|--------------|----------------|
| 单位立方体 | 0 | `cubeIndexCount` | 0 |
| 地面 | `planeFirstIndex` | 6 | 0（绝对索引） |
| 精灵四边形 | `spriteQuadFirstIndex` | 6 | 0 |

### 从 Mesh::Vertex 组装交错的 CPU 数据

`CreateSceneGeometry` 把好用的 CPU 顶点转成 `VulkanSceneVertexLayout` 期望的浮点布局，再追加平面和精灵的角点：

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 742–762)
void VulkanRenderer::CreateSceneGeometry() {
    Mesh cubeMesh = Mesh::CreateUnitCube();
    Array<float> interleaved;
    interleaved.Reserve((cubeMesh.GetVertices().GetSize() + 8) * VulkanSceneVertexLayout::kFloatsPerVertex);
    for (std::size_t i = 0; i < cubeMesh.GetVertices().GetSize(); ++i) {
        VulkanRendererGpu::AppendRigidMeshVertexToInterleaved(cubeMesh.GetVertices()[i], interleaved);
    }

    const std::uint32_t planeVertexBase = static_cast<std::uint32_t>(cubeMesh.GetVertices().GetSize());
    const float groundExtent = kSceneGroundHalfExtent;
    // Four XZ corners at y=0 with +Y normals and tiled UVs (see full source)
    const Mesh::Vertex planeVerts[4] = { /* -groundExtent corners */ };
```

第 6 部分上传 glTF 网格时复用同一条辅助路径——到处都是同一种交错格式。

### 索引打包——+Y 地面法线用逆时针绕序

平面三角形使用**绝对**顶点索引（`planeVertexBase + corner`）。Afire 明确把 `planeVertexOffset = 0`，因为再加一次基址会双重偏移，读到缓冲外面：

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 780–802)
    planeFirstIndex = static_cast<std::uint32_t>(indices.GetSize());
    planeIndexCount = 6;
    indices.PushBack(planeVertexBase);
    indices.PushBack(planeVertexBase + 1);
    indices.PushBack(planeVertexBase + 2);
    indices.PushBack(planeVertexBase);
    indices.PushBack(planeVertexBase + 3);
    indices.PushBack(planeVertexBase + 2);

    cubeVertexOffset = 0;
    // Indices already store absolute vertex indices (planeVertexBase..); vertexOffset must be 0.
    planeVertexOffset = 0;
```

这里绕序错了，背面剔除会把整块地面藏起来。

### 暂存上传——主机可见 → 设备本地

最终缓冲使用 `TRANSFER_DST | VERTEX_BUFFER_BIT`（或 `INDEX_BUFFER_BIT`）和 `DEVICE_LOCAL` 内存。Afire 映射暂存缓冲、memcpy、录一条拷贝命令，然后销毁暂存缓冲：

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 807–848)
    VulkanRendererGpu::CreateBuffer(
            physicalDevice(), device(), vbSize,
            VK_BUFFER_USAGE_TRANSFER_SRC_BIT,
            VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT | VK_MEMORY_PROPERTY_HOST_COHERENT_BIT,
            stagingVertex, stagingVertexMemory);
    std::memcpy(vtxData, interleaved.GetData(), static_cast<std::size_t>(vbSize));

    VulkanRendererGpu::CreateBuffer(
            physicalDevice(), device(), vbSize,
            VK_BUFFER_USAGE_TRANSFER_DST_BIT | VK_BUFFER_USAGE_VERTEX_BUFFER_BIT,
            VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT,
            vertexBuffer, vertexBufferMemory);
```

静态几何在初始化时上传一次；动态自定义网格用 `VulkanCustomMeshPool`，每帧走同一套暂存模式。

## 2. 核心概念

### 缓冲用途标志

| 标志 | 用途 |
|------|---------|
| `VK_BUFFER_USAGE_VERTEX_BUFFER_BIT` | 当作顶点缓冲绑定 |
| `VK_BUFFER_USAGE_INDEX_BUFFER_BIT` | 当作索引缓冲绑定 |
| `VK_BUFFER_USAGE_TRANSFER_DST_BIT` | `vkCmdCopyBuffer` 的目的地 |
| `VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT` | GPU 访问快 |

暂存缓冲加上 `HOST_VISIBLE | HOST_COHERENT`，方便 CPU `memcpy`，再拷到设备本地。

### 交错与分开的缓冲

**交错**（Afire 默认）：每个顶点的位置、法线、UV 等放在同一个结构里——一次绑定、一个步长。

```text
[V0: pos|n|uv|...][V1: pos|n|uv|...][V2: ...]
```

分开的缓冲（结构数组）有利于 SIMD 上传，但顶点输入要多个绑定，更麻烦。

### 索引绘制

三角形用索引引用顶点：

```text
indices: [0,1,2, 0,2,3, ...]
vkCmdDrawIndexed(count, instanceCount, firstIndex, vertexOffset, firstInstance)
```

立方体的角可以复用（8 个顶点、36 个索引），不必存 36 份完整顶点。

### 一块缓冲里的子网格区间

Afire 保存：

| 区间 | `firstIndex` | `indexCount` | `vertexOffset` |
|-------|--------------|--------------|----------------|
| 单位立方体 | 0 | `cubeIndexCount` | `cubeVertexOffset` |
| 地面 | `planeFirstIndex` | `planeIndexCount` | `planeVertexOffset` |

`mesh = UnitCube` 的 `SceneDrawItem` 告诉录制器用哪一段——不必每次绘制都新建缓冲。

### 暂存上传模式

```text
1. Create staging buffer (host visible)
2. memcpy vertices/indices
3. Command buffer: vkCmdCopyBuffer staging → device
4. Barrier: transfer write → vertex attribute read
5. Destroy or reuse staging
```

Afire 对静态几何在初始化时做一次；动态网格每帧用 `VulkanCustomMeshPool`（第 6 部分）。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 用在哪里。

### 内置几何共用一对静态 VB/IB

**概念：** 子网格区间

**决策：** `CreateSceneGeometry` 把立方体、平面、精灵四边形追加进共享缓冲

**原因：** 一次通道里所有内置绘制只绑定一次；变的只有推送常量和索引区间。

**在 Afire 中：** `VulkanRenderer::CreateSceneGeometry`。

### AppendRigidMeshVertexToInterleaved 辅助函数

**概念：** 交错布局

**决策：** `VulkanRendererGpu::AppendRigidMeshVertexToInterleaved` 把 `Mesh::Vertex` 转成浮点

**原因：** CPU 上的 `Mesh` 类型保持好用；GPU 布局对管线和导入器保持一致。

**在 Afire 中：** `VulkanGpuMeshInterleaved.hpp` / `.cpp`。

### 顶点/索引缓冲用 DEVICE_LOCAL

**概念：** 暂存上传

**决策：** 暂存拷贝之后，最终缓冲使用设备本地内存

**原因：** 每帧取顶点应该打到显存，而不是主机可见内存。

**在 Afire 中：** `CreateSceneGeometry`——`CreateBuffer` 使用 `DEVICE_LOCAL`。

### 索引类型用 UINT32

**概念：** 索引绘制

**决策：** 场景索引缓冲使用 `VK_INDEX_TYPE_UINT32`

**原因：** glTF 和大网格会超过 6.5 万顶点；类型统一可以避免 ushort 溢出。

**在 Afire 中：** `vkCmdBindIndexBuffer(..., VK_INDEX_TYPE_UINT32)`。

## 4. 实现走读

按顺序做。全书都在扩展同一套迷你引擎；Afire 是你可以编译、运行、对照差异的参考实现。

### 本章涉及的 Afire 文件

- `src/afire/render/core/VulkanRenderer.cpp` — `CreateSceneGeometry`
- `include/afire/render/scene/VulkanSceneVertexLayout.hpp`
- `include/afire/scene/mesh/Mesh.hpp`
- `src/afire/render/gpu/VulkanGpuBufferImage.cpp` — 缓冲创建辅助函数

### 步骤 1——组装交错的 CPU 数组

```cpp
// VulkanRenderer.cpp (lines 670–690, abbreviated)
void VulkanRenderer::CreateSceneGeometry() {
    Mesh cubeMesh = Mesh::CreateUnitCube();
    Array<float> interleaved;
    interleaved.Reserve((cubeMesh.GetVertices().GetSize() + 8) * VulkanSceneVertexLayout::kFloatsPerVertex);
    for (std::size_t i = 0; i < cubeMesh.GetVertices().GetSize(); ++i) {
        VulkanRendererGpu::AppendRigidMeshVertexToInterleaved(cubeMesh.GetVertices()[i], interleaved);
    }

    const std::uint32_t planeVertexBase = static_cast<std::uint32_t>(cubeMesh.GetVertices().GetSize());
    // append 4 plane vertices ...
```

### 步骤 2——为立方体和平面追加索引

```cpp
    cubeIndexCount = static_cast<std::uint32_t>(cubeMesh.GetIndices().GetSize());
    for (std::size_t i = 0; i < cubeMesh.GetIndices().GetSize(); ++i) {
        indices.PushBack(cubeMesh.GetIndices()[i]);
    }
    planeFirstIndex = static_cast<std::uint32_t>(indices.GetSize());
    planeIndexCount = 6;
    indices.PushBack(planeVertexBase);
    indices.PushBack(planeVertexBase + 1);
    // ... two CCW triangles for +Y normal ground plane
```

注意 Afire 里的注释：索引用的是**绝对**顶点索引；采用这套方案时，绘制里的 `vertexOffset` 必须为 0。

### 步骤 3——经暂存拷贝到设备缓冲

```cpp
    const VkDeviceSize vbSize = sizeof(float) * interleaved.GetSize();
    const VkDeviceSize ibSize = sizeof(std::uint32_t) * indices.GetSize();

    // Create staging + device buffers, map staging, memcpy, record copy command, submit once
    VulkanRendererGpu::CreateBuffer(..., VK_BUFFER_USAGE_TRANSFER_DST_BIT | VK_BUFFER_USAGE_VERTEX_BUFFER_BIT,
                                    VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT, vertexBuffer, vertexBufferMemory);
```

具体辅助函数名在 `VulkanGpuBufferImage` 里——你的引擎按同一模式做。

### 步骤 4——绘制时绑定

```cpp
// VulkanSceneOpaquePass.cpp (conceptual)
    vkCmdBindVertexBuffers(commandBuffer, 0, 1, &staticVertexBuffer, &offset);
    vkCmdBindIndexBuffer(commandBuffer, staticIndexBuffer, 0, VK_INDEX_TYPE_UINT32);
    vkCmdDrawIndexed(commandBuffer, range.indexCount, 1, range.firstIndex, range.vertexOffset, 0);
```

### 步骤 5——把网格槽位映射到区间

`SceneDrawItem::mesh == SceneMeshSlot::UnitCube` 时，不透明通道选用 `cubeIndexCount` 和 `cubeVertexOffset`。地面用 `planeFirstIndex` / `planeIndexCount`。

## 5. 与引擎其余部分的关系

**第 8** 章用这些区间画立方体和平面。**第 6 部分**通过 `VulkanCustomMeshPool` 增加 `Custom` 网格，顶点布局相同。**第 3 部分**记录与 `VulkanSceneVertexLayout` 对应的着色器属性 location。

缓冲是 `SceneDrawItem` 和 `vkCmdDrawIndexed` 之间的桥。

## 6. 陷阱与调试

- **步长不对**——顶点看起来乱了；核对 `kStrideBytes`。
- **索引绕序不对**——背面剔除把网格藏起来；翻转三角形顺序或剔除模式。
- **vertexOffset 加了两次**——Afire 的注释警告平面索引已经是绝对的。
- **忘了传输屏障**——GPU 读到暂存里的垃圾；校验有时能抓住布局问题。

## 7. 练习

1. `VulkanSceneVertexLayout` 里每个顶点有多少个浮点？
2. 数立方体的顶点数和索引数——压缩比是多少？
3. 只画地面——`firstIndex` 和 `indexCount` 是什么？
4. 追踪 `Mesh::CreateUnitCube`——法线从哪来？

## 小结

顶点缓冲和索引缓冲把网格几何放在设备本地内存里。Afire 一次上传交错的立方体和平面数据，共用一对 VB/IB，再按 `SceneMeshSlot` 选子区间。暂存拷贝和正确的用途标志，是以后所有网格加载的模式。

---

下一章：[描述符集与统一缓冲](06-descriptors-uniforms-chi.md)。
