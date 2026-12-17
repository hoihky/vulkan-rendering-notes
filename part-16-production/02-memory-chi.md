# GPU 显存策略

> **跟着做的里程碑：** 长时间游玩并缩放之后干净退出，校验器报告的显存泄漏为零。

**本节你会学到：**

- 用 `FindMemoryType` 为设备本地和暂存选择内存类型。
- 在帧图之前，把上传放进 `DeferredUploadBatch`。
- 定在途帧环形缓冲的尺寸，并为阴影和 HDR 做显存预算。

## 1. 我们要解决的问题

Vulkan 把内存变得**看得见**。标志错了，就会走慢的 UMA 路径，或者在加载时分配失败。**正式策略**把缓冲和图像的创建集中起来，每帧只批量上传一次，为在途帧准备环形资源，并为第九到第十部分搭好的阴影、HDR、后期栈做显存预算。

你会跟上 Spark 的辅助函数，先不引入专有分配器，并为目标硬件写出一份数字预算。

里程碑：ThreeDDemo 玩 60 秒，中间缩放两次，打开校验对象跟踪后退出。泄漏的 `VkDeviceMemory` 为零。

## 1b. 概念深挖 — FindMemoryType 怎么选

### 每次分配都显式选择堆和类型

每个缓冲或图像的需求背后，Vulkan 暴露多种内存类型。Spark 把选择集中起来：

```cpp
// src/spark/render/gpu/VulkanGpuBufferImage.cpp
std::uint32_t VulkanGpuBufferImage::FindMemoryType(
        VkPhysicalDevice physicalDevice,
        const std::uint32_t typeFilter,
        const VkMemoryPropertyFlags properties) {
    vkGetPhysicalDeviceMemoryProperties(physicalDevice, &memProperties);
    for (std::uint32_t i = 0; i < memProperties.memoryTypeCount; ++i) {
        if ((typeFilter & (1U << i)) != 0U &&
            (memProperties.memoryTypes[i].propertyFlags & properties) == properties) {
            return i;
        }
    }
    throw std::runtime_error("FindMemoryType failed");
}
```

只给 GPU 用的顶点 / 索引缓冲走设备本地；暂存上传走主机可见加一致。

### CreateBuffer 把用法标志和属性标志配成对

```cpp
allocInfo.memoryTypeIndex =
        FindMemoryType(physicalDevice, memRequirements.memoryTypeBits, properties);
vkAllocateMemory(vkDevice, &allocInfo, nullptr, &bufferMemory);
vkBindBufferMemory(vkDevice, buffer, bufferMemory, 0);
```

集成 GPU（Apple Silicon、Intel UMA）上标志错了往往还能跑，但可能走慢路径。始终沿用 Spark 从第二部分上传开始的模式：暂存 → 拷贝 → 设备本地。

### DeferredUploadBatch 把每帧的 GPU 写入收成一批

`VulkanDeferredUploadBatch::Prepare` 在命令录制之前收集纹理和网格上传。每个在途索引一份暂存环，而不是每次绘制都分配再释放。阴影加 HDR 目标按 `在途帧数 × 范围 × 格式字节` 做预算。缩放触发的是重建（第 1 章），不是泄漏。

## 2. 核心概念

### 显式的内存类型

Vulkan 通过 `vkGetPhysicalDeviceMemoryProperties` 暴露内存**堆**和**类型**。你按需要的**属性标志**选类型：

| 需求 | 常见标志 | 例子 |
|------|---------------|---------|
| 只给 GPU 的顶点 / 索引 | `DEVICE_LOCAL` | 网格顶点缓冲 |
| CPU 每帧写入 | `HOST_VISIBLE`，常常还有 `HOST_COHERENT` | 统一变量环 |
| 暂存上传 | `HOST_VISIBLE` → 拷贝 → `DEVICE_LOCAL` | 纹理上传 |

不要假设类型索引 0 能用。始终像 Spark 的 `VulkanGpuBufferImage` 那样调用 `FindMemoryType(typeFilter, properties)`。

### 暂存上传模式

静态几何和纹理走：

```text
Create HOST_VISIBLE staging buffer → memcpy → cmdCopyBuffer/Image → DEVICE_LOCAL resource
```

Spark 在场景命令缓冲录制的**开头**，用 **DeferredUploadBatch** 把每帧的纹理和界面上传收成一批，赶在阴影遍消费已更新的描述符之前。

一次性的网格上传用 `VulkanRendererGpu.hpp` 里的 `RunOneTimeCommands`：提交、等待空闲、释放临时命令缓冲。

### 在途帧环形缓冲

`kMaxFramesInFlight = 2` 时，CPU 的第 *N* 帧可能在写统一变量切片，GPU 还在读第 *N-1* 片。Spark 会复制：

- 按帧索引的场景统一变量缓冲
- 按帧索引的蒙皮 SSBO
- 精灵实例 SSBO
- HDR 深度 / 颜色的在途目标

**绝不要**映射并覆盖 GPU 正在读的那份统一变量缓冲。`frameSync.WaitForCurrentFrameFence` 挡住 CPU 写入。

```text
frameIndex:     [0]     [1]     [0]     [1]
CPU writes:      W       .       W       .
GPU reads:       .       R       .       R
```

每一处按帧的 GPU 写入，都必须用和录制时绑定的描述符集相同的 `frameIndex`。

### 显存预算

正式团队按目标分辨率把主要消费者加总（基线 1080p）：

```text
CSM shadow atlas + punctual shadow maps
RGBA16F HDR color + depth
SSAO scratch + noise
Scene texture array layers (16 max)
Mesh + skinning GPU pools
```

为了教学清楚，Spark 对每个资源显式 `vkAllocateMemory`。发行引擎可以采用 VMA 或分桶分配器，但**预算算术**不变。阴影分辨率和 SSAO 要绑到画质预设上（第 5 章）。

| 资源 | 公式 | 1080p 高（约） |
|----------|---------|----------------------|
| CSM 图集 | 级联 × 宽 × 高 × 4（D32） | 4 × 2048² × 4 ≈ 64 MB |
| HDR 颜色 | 宽 × 高 × 8（RGBA16F） | 约 16 MB |
| HDR 深度 | 宽 × 高 × 4（D32） | 约 8 MB |
| SSAO 缓冲 | 宽 × 高 × 4 | 约 8 MB |

把总和写下来，再和堆大小 × 0.8 的安全余量比较。

### 退役的缓冲池

动态自定义网格和字体图集把销毁推迟到 GPU 用完。DrawFrame 里调用 `customMeshPool.ReleaseRetiredBuffers(submittedFrameCounter)`。模式和第八部分的粒子退役队列相同。

泄漏在退出时由校验对象跟踪暴露出来。`Shutdown` 之后剩余的 `VkDeviceMemory` 应为零。

### DeferredUploadBatch 的屏障顺序

上传批是场景命令缓冲里的**第一段 GPU 工作**，因为阴影遍和场景遍会采样场景纹理数组：

```text
DrawFrame
  Prepare(deferredUploadBatch)     ← CPU fills staging, marks dirty layers
  RecordSceneCommandBuffer
    deferredUploadBatch.Record     ← barriers + copies FIRST
    RecordShadowMapPass            ← may sample updated albedo
    HDR scene pass
```

漏掉最后的布局屏障，就会出现校验 `VUID-*-imageLayout*`，或者反照率花掉，直到下一帧。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 落在哪里。

### VulkanGpuBufferImage 辅助函数

**概念：** 显式的内存类型

**决策：** 把 `CreateBuffer` / `CreateImage` 集中到一个模块。

**原因：** 演示调用包装函数。内存选择的 bug 只在一处修，全引擎生效。

**在 Spark 中：** `VulkanGpuBufferImage.cpp` 和 `VulkanRendererGpu.hpp`。

### 录制开头的 DeferredUploadBatch

**概念：** 暂存上传模式

**决策：** 阴影遍之前执行 `deferredUploadBatch.Record`。

**原因：** 在阴影和场景遍需要新纹理之前，把屏障和拷贝收成一组。

**在 Spark 中：** `VulkanRenderer::RecordSceneCommandBuffer` 第 211 行。

### VulkanFrameSync::kMaxFramesInFlight

**概念：** 在途帧环形缓冲

**决策：** `kMaxFramesInFlight = 2` 驱动统一变量和描述符的索引。

**原因：** 描述符集和统一变量缓冲按 `frameIndex` 索引，和栅栏环对齐。

**在 Spark 中：** `VulkanFrameSync.hpp`。

### customMeshPool 加字体图集退役

**概念：** 退役的缓冲池

**决策：** 每帧获取之前释放已退役的缓冲。

**原因：** 命令缓冲还引用着顶点缓冲就销毁它，会出校验错误或 GPU 故障。

**在 Spark 中：** `VulkanRenderer::DrawFrame` 里的退役调用。

### 每个画质预设一张显存表

**概念：** 显存预算

**决策：** 在 `docs/vram-budget.md` 里写明低 / 中 / 高上限。

**原因：** 数字预算避免最低配置内存不足，并和第 5 章的预设连上。

**在 Spark 中：** 画质预设里的阴影贴图尺寸。

### 统一变量环用 HOST_COHERENT

**概念：** 显式的内存类型

**决策：** 按帧映射的统一变量用 `HOST_VISIBLE | HOST_COHERENT`。

**原因：** 一致堆上不必 `vkFlushMappedMemoryRanges`。移植到非一致的移动堆时要重新审计。

**在 Spark 中：** `VulkanGpuBufferImage` 里的 `FindMemoryType` 调用点。

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Spark 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `src/spark/render/gpu/VulkanGpuBufferImage.cpp`
- `include/spark/render/core/VulkanRendererGpu.hpp`
- `src/spark/render/core/VulkanRenderer.cpp`
- `include/spark/render/core/VulkanFrameSync.hpp`

### 第 1 步 — 读 FindMemoryType 和 CreateBuffer

看懂类型过滤循环。以后加自己的粒子 SSBO 时照着做。

*FindMemoryType 和 CreateBuffer*

```cpp
// src/spark/render/gpu/VulkanGpuBufferImage.cpp (lines 9–51)
std::uint32_t VulkanGpuBufferImage::FindMemoryType(
        VkPhysicalDevice physicalDevice,
        const std::uint32_t typeFilter,
        const VkMemoryPropertyFlags properties) {
    VkPhysicalDeviceMemoryProperties memProperties{};
    vkGetPhysicalDeviceMemoryProperties(physicalDevice, &memProperties);
    for (std::uint32_t i = 0; i < memProperties.memoryTypeCount; ++i) {
        if ((typeFilter & (1U << i)) != 0U &&
            (memProperties.memoryTypes[i].propertyFlags & properties) == properties) {
            return i;
        }
    }
    throw std::runtime_error("FindMemoryType failed");
}

void VulkanGpuBufferImage::CreateBuffer(
        VkPhysicalDevice physicalDevice,
        VkDevice vkDevice,
        const VkDeviceSize size,
        const VkBufferUsageFlags usage,
        const VkMemoryPropertyFlags properties,
        VkBuffer& buffer,
        VkDeviceMemory& bufferMemory) {
    // ... vkCreateBuffer, vkAllocateMemory, vkBindBufferMemory
}
```

### 第 2 步 — 跟上 deferredUploadBatch.Record

上传批是场景命令缓冲里的第一段工作。注意它排在阴影遍之前。

*帧图之前的延迟上传批*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 201–213)
void VulkanRenderer::RecordSceneCommandBuffer(
        VkCommandBuffer commandBuffer,
        std::uint32_t imageIndex,
        std::uint32_t frameIndex) {
    // ... vkBeginCommandBuffer ...

    deferredUploadBatch.Record(commandBuffer, device(), sceneTextureUploader, screenUi);
    customMeshPool.RecordUploads(commandBuffer);
    RecordShadowMapPass(commandBuffer, frameIndex);
```

### 第 3 步 — 搜索 kMaxFramesInFlight 的使用处

列出统一变量、蒙皮 SSBO、HDR 在途目标和描述符集索引。给仓库维基画一张环形图。

### 第 4 步 — 给 1080p 的阴影加 HDR 做预算

估算大约多少 MB：

```text
4× CSM 2048² D32 + punctual atlas + RGBA16F color + D32 depth + SSAO
```

比较低预设（1024 的 CSM、没有 SSAO）和高预设，说明默认值为什么这样定。

### 第 5 步 — 核对 Prepare 和 Record 的拆分

读 DrawFrame 里的 `deferredUploadBatch.Prepare`。CPU 侧先把暂存填好，命令缓冲再录制拷贝。异步纹理加载就是把这条边界往外延伸。

### 第 6 步 — 关闭时的泄漏审计

打开校验对象跟踪来跑。玩 60 秒，缩放两次，退出。确认日志里没有泄漏的内存对象。

### 第 7 步 — RunOneTimeCommands 模式

分支里的一次性上传用 `VulkanRendererGpu.hpp` 的辅助函数。不要为暂存拷贝留下永久的命令缓冲。

### 第 8 步 — 把环形缓冲规则写下来

在统一变量写入上方加注释：

```cpp
// Only write uniformBuffersMapped[frameIndex] after WaitForCurrentFrameFence
```

这是所有新的按帧 GPU 写入都要过的代码审查项。

## 5. 和引擎其余部分的关系

**第八部分**的粒子池把退役模式延伸出去。**第九部分**的阴影图集占掉显存的大头。**第十二部分**的地形块增加流式压力。附录**生命周期**列出关闭时内存对象的销毁顺序。

第 1 章的交换链重建会按新范围重建 HDR 在途目标。还是那些内存对象，分配尺寸变了。

## 6. 易错点与调试

- **统一变量缓冲没有环** — 竞争会导致变换闪烁。
- **静态顶点缓冲用 HOST_VISIBLE** — 有些集显上能跑，独显上浪费带宽。
- **忘了图像布局转换** — 拷贝到未定义布局会出校验错误。
- **动态顶点缓冲没有退役队列** — 游玩中重载网格会崩。
- **表格用错了格式大小** — D32 每个纹素 4 字节，RGBA16F 每个像素 8 字节。
- **字体重载时跳过退役队列** — 校验表现和自定义网格池一样。

## 7. 练习

1. 填高预设在 1080p 和 1440p 下的显存表。
2. 给自己的分支画环形缓冲栅栏图，并搜索所有 `frameIndex` 的使用处。
3. 故意跳过一次 `ReleaseRetiredBuffers`，把校验 VUID 存下来。
4. 在开发机和最低配置笔记本上，启动时打印物理设备的内存堆。
5. 在纹理很重的场景加载期间，对比 `deferredUploadBatch.Prepare` 和 `Record` 的耗时。

## 小结

GPU 显存策略使用 `VulkanGpuBufferImage` 辅助函数、`DeferredUploadBatch` 上传，以及在途帧的复制。Spark 在帧安全结束之后退役动态 GPU 缓冲。

---

下一章：[异步资源](03-async-assets-chi.md)。
