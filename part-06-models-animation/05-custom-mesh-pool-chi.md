# 自定义网格池

> **跟着做的里程碑：** 两个 glTF 道具从同一份池化的顶点 / 索引缓冲绘制，子范围正确。

**本章你会学会：**

- 说明 VulkanCustomMeshPool 的指纹，以及打包 / 上传流程。
- 把 SceneDrawItem.customMesh 接到 GPU 切片偏移。
- 用 Prepare / Record 拆分，不必为每个网格创建 VkBuffer。

## 1. 我们要解决的问题

导入的 glTF 道具如果各自永久占一块设备缓冲，编辑时场景一变动就会很糟。Afire 把每个 `SceneMeshSlot::Custom` 网格打进 **共享的动态缓冲**，只在不重复网格的集合变化时才上传。

跟着做：在 Custom 槽上生成两棵 glTF 树，在 RenderDoc 里确认顶点 / 索引缓冲只有一份池。

### 给初学者的网格池

每次创建 `VkBuffer` 都要花驱动时间。如果每个导入道具都有自己的顶点缓冲，加载一座城市会分配成千上万块缓冲。

**池 = 一块大缓冲，很多子范围：**

```text
VulkanCustomMeshPool
  vertexBuffer: [ meshA verts | meshB verts | meshC verts ... ]
  indexBuffer:  [ meshA idx  | meshB idx  | meshC idx  ... ]

Draw mesh B:
  vkCmdBindVertexBuffers(pool.vertexBuffer)
  vkCmdDrawIndexed(indexCount, ..., firstIndex = B.offset, ...)
```

**指纹：** 场景里自定义网格的集合变了（加 / 删道具），池就 **重新打包** 并重新上传。场景没变就跳过上传。

**SceneMeshSlot::Custom** 告诉提交“顶点住在池切片 X 里”，不是内置的立方体 / 球体图元。

**RenderDoc 检查：** 两个不同道具应该显示 **同一个** `VkBuffer` 句柄，`firstIndex` 和顶点偏移不同。

## 1b. 概念深挖 — 交错打包与切片表

### CustomMeshGpuSlice — 绘制时查找

```cpp
// include/afire/render/scene/VulkanCustomMeshPool.hpp (concept)
struct CustomMeshGpuSlice {
    std::uint32_t firstIndex = 0;
    std::uint32_t indexCount = 0;
    std::uint32_t vertexOffset = 0;
};
HashMap<const Mesh*, CustomMeshGpuSlice> rigidSlices;
HashMap<const SkinnedMesh*, CustomMeshGpuSlice> skinnedSlices;
```

录制时，`VulkanSceneOpaquePass` 用 `d.customMesh.Get()` 找到切片，再 `vkCmdDrawIndexed(indexCount, 1, firstIndex, vertexOffset, 0)`。

### 蒙皮交错 — 关节按 float 的位模式存放

```cpp
// src/afire/render/gpu/VulkanGpuMeshInterleaved.cpp (lines 42–70)
void AppendSkinnedVertexToInterleaved(const SkinnedMesh::Vertex& v, Array<float>& out) {
    // position, normal, texCoord0/1, tangent, color ...
    out.PushBack(std::bit_cast<float>(v.joints[0]));
    out.PushBack(std::bit_cast<float>(v.joints[1]));
    out.PushBack(std::bit_cast<float>(v.joints[2]));
    out.PushBack(std::bit_cast<float>(v.joints[3]));
    out.PushBack(v.weights[0]);
    out.PushBack(v.weights[1]);
    out.PushBack(v.weights[2]);
    out.PushBack(v.weights[3]);
}
```

刚性网格把关节索引写成 0，骨骼 0 的权重写成 1.0。顶点步长相同，`push.useSkinning = 0` 时跳过 SSBO 读取。

### 示例拆掉时调用 ClearKnownMeshes

离开场景时调用 `customMeshPool.ClearKnownMeshes()`，这样已经销毁的 CPU `Mesh*` 指针不会被哈希进下一场的指纹，避免切片表里的释放后使用。

### 帧时间线

```text
UpdateFromScene(scene)     → fingerprint changed? pack + memcpy staging
RecordUploads(cmd)         → vkCmdCopyBuffer + barriers
OpaquePass draw loop       → bind pool VB/IB, draw per slice
ReleaseRetiredBuffers()    → after fence wait, free old device buffers
```

## 2. 核心概念

### 为什么要有池

每个导入道具每帧创建 / 销毁 `VkBuffer` 会造成分配抖动。`VulkanCustomMeshPool` 把 **所有 Custom 槽网格** 打进共享的顶点 / 索引缓冲，只在场景指纹变化时上传。

### 由指纹驱动的重建

`ComputeFingerprint` 对每条 Custom 绘制（刚性和蒙皮）哈希指针以及顶点 / 索引数量。场景构成相同就跳过上传；出现新的网格指针就重新打包并做暂存拷贝。

### Prepare 与 record 拆开

`UpdateFromScene` 把交错数据 memcpy 进主机映射的暂存区。`RecordUploads` 在命令缓冲上录制 `vkCmdCopyBuffer` 和屏障，和第四部分纹理上传的纪律一样。

### 延迟退役缓冲

容量增长时，旧的设备缓冲进入 **退役队列**，在飞行中的 N 帧之后释放，重建时不必 `vkDeviceWaitIdle`。

### CustomMeshGpuSlice 表

每个不重复的 `Mesh*` 或 `SkinnedMesh*` 映射到大缓冲里的顶点 / 索引子范围。绘制录制用切片，不用每个网格自己的 VkBuffer 句柄。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Afire 落在哪里。

### VulkanCustomMeshPool 类

**概念：** 为什么要有池

**决策：** VulkanCustomMeshPool 类

**原因：** 一对动态缓冲服务任意导入内容；内置几何完全绕过池。

**在 Afire 中：** `include/afire/render/scene/VulkanCustomMeshPool.hpp`

### 对 Custom 绘制网格做 Fnv64

**概念：** 由指纹驱动的重建

**决策：** 对 Custom 绘制网格做 Fnv64

**原因：** 静态场景可以便宜地提前退出；生成 / 销毁改变不重复网格集合时再重新打包。

**在 Afire 中：** `ComputeFingerprint` — VulkanCustomMeshPool.cpp

### UpdateFromScene + RecordUploads

**概念：** Prepare 与 record 拆开

**决策：** UpdateFromScene + RecordUploads

**原因：** CPU 打包可以在命令缓冲之前做；GPU 拷贝发生在渲染通道准备里。

**在 Afire 中：** `VulkanCustomMeshPool` 的公开方法

### rigidSlices / skinnedSlices 哈希表

**概念：** CustomMeshGpuSlice 表

**决策：** rigidSlices / skinnedSlices 哈希表

**原因：** 提交设置 customMesh 或 skinnedMesh 指针；池在打包时解析字节偏移。

**在 Afire 中：** `PackSceneGeometry` — 收集不重复的 Mesh* 和 SkinnedMesh*

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Afire 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/render/scene/VulkanCustomMeshPool.hpp`
- `src/afire/render/scene/VulkanCustomMeshPool.cpp`
- `src/afire/scene/SceneSubmit.cpp`

### 步骤 1 — 读池的职责

*动态刚性 / 蒙皮几何：CPU 打包，经命令缓冲异步上传到 GPU。*

```cpp
// include/afire/render/scene/VulkanCustomMeshPool.hpp (lines 17–50)
/**
 * Dynamic custom rigid/skinned mesh geometry: CPU pack, async GPU upload via command buffer copies,
 * deferred buffer retirement (no vkDeviceWaitIdle on rebuild).
 */
class VulkanCustomMeshPool {
public:
    struct Bindings {
        VkBuffer vertexBuffer = VK_NULL_HANDLE;
        VkBuffer indexBuffer = VK_NULL_HANDLE;
    };

    void CreateResources(VkPhysicalDevice physicalDevice, VkDevice device);
    void DestroyResources(VkDevice device);

    /** Call after the in-flight fence for the current frame slot has been waited on. */
    void ReleaseRetiredBuffers(std::uint64_t frameCounter);

    /**
     * Rebuild CPU geometry when the scene fingerprint changes; memcpy into host staging.
     * Device buffer (re)allocation retires the previous set without blocking the GPU.
     */
    void UpdateFromScene(
            const SceneRenderParams& scene,
            std::uint64_t frameCounter,
            std::uint32_t maxFramesInFlight);

    /** Records staging→device copies + vertex/index barriers before custom mesh draws. */
    void RecordUploads(VkCommandBuffer commandBuffer);

    [[nodiscard]] Bindings GetBindings() const noexcept;
    void FillCustomDrawPacked(
            const SceneRenderParams& scene,
            Array<CustomMeshGpuSlice>& outOpaquePacked,
            Array<CustomMeshGpuSlice>& outTransparentPacked) const;
```

### 步骤 2 — 从提交追到 customMesh 指针

*MeshComponent 的 Custom 槽把 SharedPtr 拷进 SceneDrawItem。*

```cpp
// src/afire/scene/SceneSubmit.cpp (lines 92–97)
        SceneDrawItem item{};
        item.model = worldM;
        item.mesh = mc.GetSlot();
        if (mc.GetSlot() == SceneMeshSlot::Custom) {
            item.customMesh = mc.GetMesh();
        }
```

### 步骤 3 — 看指纹哈希

*把所有 Custom 绘制的网格指针和顶点 / 索引数量混进去。*

```cpp
// src/afire/render/scene/VulkanCustomMeshPool.cpp (lines 193–224)
std::uint64_t VulkanCustomMeshPool::ComputeFingerprint(const SceneRenderParams& scene) const {
    std::uint64_t h = Fnv64Begin();
    auto mixDraw = [&](const SceneDrawItem& d) {
        if (d.mesh != SceneMeshSlot::Custom) {
            return;
        }
        if (d.skinnedMesh) {
            const SkinnedMesh* p = d.skinnedMesh.Get();
            Fnv64Mix(h, reinterpret_cast<std::uintptr_t>(p));
            if (p != nullptr) {
                Fnv64Mix(h, static_cast<std::uint64_t>(p->GetVertices().GetSize()));
                Fnv64Mix(h, static_cast<std::uint64_t>(p->GetIndices().GetSize()));
            }
            return;
        }
        if (!d.customMesh) {
            return;
        }
        const Mesh* p = d.customMesh.Get();
        Fnv64Mix(h, reinterpret_cast<std::uintptr_t>(p));
        if (p != nullptr) {
            Fnv64Mix(h, static_cast<std::uint64_t>(p->GetVertices().GetSize()));
            Fnv64Mix(h, static_cast<std::uint64_t>(p->GetIndices().GetSize()));
        }
    };
    for (std::size_t i = 0; i < scene.draws.GetSize(); ++i) {
        mixDraw(scene.draws[i]);
    }
    for (std::size_t i = 0; i < scene.transparentDraws.GetSize(); ++i) {
        mixDraw(scene.transparentDraws[i]);
    }
    return h;
```

### 步骤 4 — 跟着 UpdateFromScene 的打包和暂存

*PackSceneGeometry → memcpy 到暂存 → EnsureDeviceCapacity。*

```cpp
// src/afire/render/scene/VulkanCustomMeshPool.cpp (lines 368–400)
    const std::uint64_t fp = ComputeFingerprint(scene);
    if (fp == lastFingerprint && active.vertexBuffer != VK_NULL_HANDLE && !uploadPending) {
        return;
    }
    lastFingerprint = fp;

    Array<float> interleaved;
    Array<std::uint32_t> meshIndices;
    PackSceneGeometry(scene, interleaved, meshIndices);

    const VkDeviceSize vbSize = sizeof(float) * static_cast<std::size_t>(interleaved.GetSize());
    const VkDeviceSize ibSize = sizeof(std::uint32_t) * static_cast<std::size_t>(meshIndices.GetSize());
    if (vbSize == 0 || ibSize == 0) {
        if (active.vertexBuffer != VK_NULL_HANDLE || active.indexBuffer != VK_NULL_HANDLE) {
            QueueRetire(MoveTemp(active), frameCounter + static_cast<std::uint64_t>(maxFramesInFlight));
        }
        rigidSlices.Clear();
        skinnedSlices.Clear();
        lastFingerprint = 0;
        uploadPending = false;
        pendingVertexBytes = 0;
        pendingIndexBytes = 0;
        return;
    }

    EnsureStagingCapacity(vbSize, ibSize);
    std::memcpy(stagingVertexMapped, interleaved.GetData(), static_cast<std::size_t>(vbSize));
    std::memcpy(stagingIndexMapped, meshIndices.GetData(), static_cast<std::size_t>(ibSize));
    pendingVertexBytes = vbSize;
    pendingIndexBytes = ibSize;

    EnsureDeviceCapacity(vbSize, ibSize, frameCounter, maxFramesInFlight);
    uploadPending = true;
```

### 步骤 5 — 录制 GPU 拷贝

*vkCmdCopyBuffer，再加上顶点 / 索引输入屏障。*

```cpp
// src/afire/render/scene/VulkanCustomMeshPool.cpp (lines 403–450)
void VulkanCustomMeshPool::RecordUploads(const VkCommandBuffer commandBuffer) {
    if (!uploadPending || device == VK_NULL_HANDLE || commandBuffer == VK_NULL_HANDLE) {
        return;
    }
    if (active.vertexBuffer == VK_NULL_HANDLE || active.indexBuffer == VK_NULL_HANDLE ||
        stagingVertex == VK_NULL_HANDLE || stagingIndex == VK_NULL_HANDLE) {
        uploadPending = false;
        return;
    }

    VkBufferCopy vtxCopy{};
    vtxCopy.size = pendingVertexBytes;
    vkCmdCopyBuffer(commandBuffer, stagingVertex, active.vertexBuffer, 1, &vtxCopy);

    VkBufferCopy idxCopy{};
    idxCopy.size = pendingIndexBytes;
    vkCmdCopyBuffer(commandBuffer, stagingIndex, active.indexBuffer, 1, &idxCopy);

    VkBufferMemoryBarrier barriers[2]{};
    barriers[0].sType = VK_STRUCTURE_TYPE_BUFFER_MEMORY_BARRIER;
    barriers[0].srcAccessMask = VK_ACCESS_TRANSFER_WRITE_BIT;
    barriers[0].dstAccessMask = VK_ACCESS_VERTEX_ATTRIBUTE_READ_BIT;
    barriers[0].srcQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED;
    barriers[0].dstQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED;
    barriers[0].buffer = active.vertexBuffer;
    barriers[0].offset = 0;
    barriers[0].size = pendingVertexBytes;

    barriers[1].sType = VK_STRUCTURE_TYPE_BUFFER_MEMORY_BARRIER;
    barriers[1].srcAccessMask = VK_ACCESS_TRANSFER_WRITE_BIT;
    barriers[1].dstAccessMask = VK_ACCESS_INDEX_READ_BIT;
    barriers[1].srcQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED;
    barriers[1].dstQueueFamilyIndex = VK_QUEUE_FAMILY_IGNORED;
    barriers[1].buffer = active.indexBuffer;
    barriers[1].offset = 0;
    barriers[1].size = pendingIndexBytes;

    vkCmdPipelineBarrier(
            commandBuffer,
            VK_PIPELINE_STAGE_TRANSFER_BIT,
            VK_PIPELINE_STAGE_VERTEX_INPUT_BIT,
            0,
            0,
            nullptr,
            2,
            barriers,
            0,
            nullptr);
```

### 步骤 6 — 生成两个不同的 glTF 道具

放上 Afire 资源里的 Tree_1 和 Tree_3。RenderDoc 应该显示一块顶点缓冲，通过 CustomMeshGpuSlice 偏移分成两段索引范围。

### 步骤 7 — 销毁并核对退役路径

去掉一个道具；指纹变化，池重新打包，不堵住 GPU。看退役缓冲队列在 maxFramesInFlight 之后释放。

### 步骤 8 — 里程碑检查：两个 glTF 网格，一对上传

两个不同的 Custom 网格正确绘制；切换可见性时，不重复集合每变一次最多重建一次。

## 5. 它和引擎其余部分怎么接

**加载 glTF** 产出绘制项引用的 CPU 网格。**GPU 蒙皮** 用同一份池，加上蒙皮交错布局和关节属性。内置的 UnitCube / GroundPlane 完全跳过池。

## 6. 坑与调试

- **槽复用却没上传** — 过期指纹会跳过拷贝；绘制项的网格指针更新必须让哈希失效。
- **索引数量对不上** — 切片越过缓冲末尾会触发校验错误；核对 PackSceneGeometry 的计数。
- **每个道具创建一个 VkBuffer** — 池就白做了；Afire 的路径里 Custom 一律走池。
- **忘记屏障** — 绘制之前需要从 TRANSFER_DST 转到 VERTEX_INPUT。

## 7. 练习

1. 在生成第二个 Custom 网格前后打印指纹。
2. 抓一帧 RenderDoc，记下两次 glTF 绘制绑定的是同一块 VkBuffer。
3. 去掉所有 Custom 绘制，确认池清掉活动缓冲。

## 小结

VulkanCustomMeshPool 按场景指纹，把 Custom 槽的 CPU 网格打进共享 GPU 缓冲。

---

下一章：[骨骼与关节](06-skeleton-chi.md)。
