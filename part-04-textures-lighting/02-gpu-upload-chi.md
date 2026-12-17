# GPU 纹理上传

> **跟着做的里程碑：** `VulkanSceneTextureUploader` 拥有一张 16×512² 的 `R8G8B8A8_UNORM` 数组图像；每帧把脏的 CPU 层经暂存缓冲拷过去。

**本章你会学会：**

- 创建带传输与采样用途的 `VkImage` 二维数组。
- 把 CPU 像素经主机可见缓冲暂存，再写入设备本地内存。
- 用管线屏障切换图像布局。
- 用内容指纹让上传失效，未改动的层不再重传。

## 1. 要解决的问题

第 1 章把像素留在 CPU 上。GPU 不能直接采样主机内存——你需要：

1. 一张 **设备本地** 的 `VkImage`（纹理单元随机访问快）
2. 一块 **暂存缓冲**（主机可见，供 `vkCmdCopyBufferToImage`）
3. **布局转换**（UNDEFINED → TRANSFER_DST → SHADER_READ_ONLY）
4. 供着色器绑定的 **采样器** 和 **图像视图**

Spark 用 `VulkanSceneTextureUploader` 包住这些：一张二维数组图集，16 层，每层 512×512 纹素，单级 mip。本章走创建、每帧脏标记，以及命令缓冲录制。

### 把像素送上 GPU（入门）

CPU 的 `Texture2D` 字节在内存里。GPU 纹理单元读的是显卡上的 **显存**。不能直接 `memcpy`——Vulkan 要求显式上传路径：

```text
1. Create VkImage (GPU memory, device-local)
2. Create staging VkBuffer (CPU-visible)
3. memcpy CPU pixels → staging buffer
4. vkCmdCopyBufferToImage (recorded in command buffer)
5. Image layout barrier: TRANSFER_DST → SHADER_READ_ONLY
6. Create VkImageView + VkSampler
7. vkUpdateDescriptorSets (binding 1)
```

**图像布局** 容易把初学者绕晕——它是 Vulkan 在说“这块内存接下来怎么被访问”。

| 布局 | 含义 |
|--------|---------|
| `UNDEFINED` | 不在乎旧内容（第一次上传） |
| `TRANSFER_DST_OPTIMAL` | 拷贝目的地 |
| `SHADER_READ_ONLY_OPTIMAL` | 片元着色器采样 |

**屏障**（`vkCmdPipelineBarrier`）告诉驱动：拷贝完成之后着色器才能采样——跳过它会触发校验错误，或采到垃圾纹素。

Spark 在每帧场景绘制 **之前**，于 `deferredUploadBatch.Record` 里批量上传——只有 **脏** 层（内容指纹变了）才会再拷一次。

## 1b. 概念深入 — VulkanSceneTextureUploader 的生命周期

### 固定的图集尺寸

Spark 把全部场景材质打进一张设备本地的二维数组：

```cpp
// include/spark/render/scene/VulkanSceneTextureUploader.hpp
class VulkanSceneTextureUploader {
public:
    static constexpr std::uint32_t kLayerSize = 1024;
    static constexpr std::uint32_t kLayerCount = SceneRenderParams::MaxSceneTextures;
    void PrepareUploads(const SceneRenderParams& scene, bool sceneParamsValid);
    void RecordUploads(VkCommandBuffer commandBuffer);
    [[nodiscard]] VkImageView ArrayView() const noexcept;
    [[nodiscard]] VkSampler Sampler() const noexcept;
};
```

每一层在 `PrepareUploads` 里于 CPU 上重采样到 `kLayerSize`，再在 `RecordUploads` 里经映射好的暂存缓冲拷贝。布局转换（UNDEFINED → TRANSFER_DST → SHADER_READ_ONLY）发生在录好的命令缓冲内部。

### 两阶段上传避免 GPU 停顿

| 阶段 | 时机 | 工作 |
|-------|------|------|
| `PrepareUploads` | 命令缓冲录制之前 | CPU 重采样、比较指纹、暂存 `memcpy` |
| `RecordUploads` | 命令缓冲内部 | `vkCmdCopyBufferToImage`、mip blit、屏障 |

每一层指纹都和缓存吻合时，`NeedsUpload` 返回 false——渲染器这一帧两个阶段都跳过。

### 按层的脏缓存

私有数组记录上次上传了什么：

```cpp
const Texture2D* lastUploadedTextures[kLayerCount]{};
std::uint64_t lastFingerprints[kLayerCount]{};
bool pendingLayerDirty[kLayerCount]{};
```

`Texture2D*` 指针变了，**或者** `GetContentFingerprint()` 不同，该层就重新上传。最近邻过滤的像素风设 `SetSceneUploadNearest(true)`——上传器为该层跳过 mip 生成。

### 两套采样器

`Sampler()` 是给 PBR 材质的三线性；`SpriteSampler()` 是给清晰 2D/UI 层的最近邻，它们绑的是同一张数组视图。描述符绑定点 1 用 PBR 采样器；精灵通道可以按绘制覆盖。

## 2. 核心概念

### 为什么用二维纹理数组

Spark 不建 16 张独立 `VkImage`、也不做 16 个描述符绑定，而是把材质打进 **一张数组图像**：

```text
sceneTextures CPU[0..15]  →  GPU array layers 0..15
                              same width, height, format
```

好处：

- 片元着色器里一个组合图像采样器（`sampler2DArray`）
- 每帧一次描述符写入
- 每次绘制用 `textureLayer` 推送常量选层

代价：所有层共享 512² 分辨率（CPU 最近邻重采样）。

### 图像创建参数

```cpp
constexpr VkFormat kTexFormat = VK_FORMAT_R8G8B8A8_UNORM;
CreateImage2DArray(
    physicalDevice, device,
    kLayerSize, kLayerSize,  // 512 x 512
    kLayerCount,             // 16 layers
    kTexFormat,
    VK_IMAGE_TILING_OPTIMAL,
    VK_IMAGE_USAGE_TRANSFER_DST_BIT | VK_IMAGE_USAGE_SAMPLED_BIT,
    VK_MEMORY_PROPERTY_DEVICE_LOCAL_BIT,
    arrayImage, arrayMemory);
```

| 参数 | 取值 | 原因 |
|-----------|-------|-----|
| 格式 | `R8G8B8A8_UNORM` | 与 CPU RGBA8 对齐 |
| 平铺 | OPTIMAL | GPU 纹理缓存 |
| 用途 | TRANSFER_DST + SAMPLED | 先上传，再给着色器读 |
| 内存 | DEVICE_LOCAL | CPU 不能映射 |
| Mip 级数 | **1** | 没有 GPU mip 链（见下） |

### 暂存缓冲布局

一块暂存缓冲 **连续放下全部 16 层**：

```text
layerPitch = 512 * 512 * 4 = 1,048,576 bytes
stagingSize = layerPitch * 16 = 16 MB
```

`PrepareUploads` 把每个重采样后的层 `memcpy` 到 `stagingMapped + i * layerPitch`。`RecordUploads` 为每层发一条 `VkBufferImageCopy`，`bufferOffset` 与之对应。

### 布局转换（屏障）

Vulkan 图像有一台 **布局** 状态机。采样要求 `SHADER_READ_ONLY_OPTIMAL`；拷贝要求 `TRANSFER_DST_OPTIMAL`。

Spark 用 `VulkanRendererGpu::SceneTexBarrier`——一个辅助函数，为全部数组层发出带正确 `VkImageMemoryBarrier` 的 `vkCmdPipelineBarrier`：

```text
Initial create:  UNDEFINED → TRANSFER_DST  (first white fill)
Per-frame upload: SHADER_READ_ONLY → TRANSFER_DST → SHADER_READ_ONLY
```

布局错了 → 校验错误，或采样损坏。

### 没有 GPU mipmap

Spark **不** 调用 `vkCmdBlitImage`，也不生成 mip。采样器使用 `minLod = maxLod = 0`。远处闪烁靠这些缓解：

- 512² 图集分辨率（中距离道具够用）
- 单级 mip 上的线性过滤
- 以后：CPU mip 链或各向异性过滤（生产话题）

这里写明白，读者就不必去找一份并不存在的 mip 代码。

### 基于指纹的脏跟踪

```cpp
bool NeedsUpload(const SceneRenderParams& scene, bool sceneParamsValid) {
    if (lastUploadedCount != currentCount) return true;
    for each layer i:
        if (scene.sceneTextures[i]->GetContentFingerprint() != lastFingerprints[i])
            return true;
    return false;
}
```

任一图层脏了，`PrepareUploads` 就重采样 **全部 16 层**（简单，不是最优——16×512² 可以接受）。`uploadPending` 时 `RecordUploads` 拷贝全部层。

以后的优化路径：按层脏标记，以及部分 `vkCmdCopyBufferToImage`。

### 与帧的衔接

```text
CPU (before record):
  NeedsUpload? → PrepareUploads (resample + staging memcpy)

GPU (command buffer):
  RecordUploads (barriers + copies)  // before scene draws

Draw:
  Fragment shader samples SHADER_READ_ONLY layout image
```

`VulkanDeferredUploadBatch` 提早调用 `PrepareUploads`，再在该帧命令缓冲里、渲染通道之前调用 `RecordUploads`。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 落在哪里。

### 固定 512² 的图集层

**概念：** 二维纹理数组

**决策：** `kLayerSize = 512`，`kLayerCount = 16`

**原因：** 显存可预期（16 MB 颜色加上开销）；着色器里 `clamp(layer, 0, 15)` 简单；符合移动端预算的教学设定。

**Spark 中：** `VulkanSceneTextureUploader.hpp` 里的常量。

### 用 UNORM 而不是 SRGB 格式

**概念：** 图像创建参数

**决策：** 存储用 `VK_FORMAT_R8G8B8A8_UNORM`；sRGB 在着色器里解码

**原因：** 反照率、法线、ORM 数据纹理用同一格式；只有反照率需要伽马解码（第 5 章）。

**Spark 中：** 上传器头文件里的注释；片元着色器里的 `sparkSrgbToLinear`。

### 单块暂存缓冲放下所有层

**概念：** 暂存缓冲布局

**决策：** 整张图集一块 16 MB 的映射缓冲

**原因：** 一次分配；在一次 `RecordUploads` 里顺序拷贝。

**Spark 中：** `VulkanSceneTextureUploader.cpp` 的 `CreateResources`。

### CPU 最近邻重采样

**概念：** 没有 GPU mipmap

**决策：** 在 `PrepareUploads` 里调用 `Texture2D::ResampleNearest(512, 512)`

**原因：** 快；风格化美术像素锐利；需要时可以换成双线性。

**Spark 中：** `PrepareUploads` 循环。

### 初始填白

**概念：** 布局转换

**决策：** 暂存缓冲 `memset` 成 255，在 `CreateResources` 时上传全部层

**原因：** 未分配的层采到白色（中性相乘），而不是黑色或垃圾。

**Spark 中：** `CreateResources` 里一次性命令缓冲。

## 4. 实现走读

### 本章会碰到的 Spark 文件

- `include/spark/render/scene/VulkanSceneTextureUploader.hpp`
- `src/spark/render/scene/VulkanSceneTextureUploader.cpp`
- `include/spark/render/gpu/VulkanGpuBufferImage.hpp`（辅助函数）
- `src/spark/render/scene/VulkanDeferredUploadBatch.cpp`

### 步骤 1 — 初始化时创建资源

`VkDevice` 就绪之后：

```cpp
sceneTextureUploader.CreateResources(physicalDevice, device, commandPool, graphicsQueue);
```

用 RenderDoc 核对：一张类型为二维数组的 `VkImage`，512×512×16，格式 37（`R8G8B8A8_UNORM`）。

### 步骤 2 — 跟踪 PrepareUploads

在 `NeedsUpload` 返回 true 时下断点。观察：

1. 每张 CPU 纹理重采样到 512²
2. `memcpy` 进 `stagingMapped`
3. `pendingFingerprints` 被缓存

### 步骤 3 — 跟踪 RecordUploads

在一帧捕获里找到夹住 `vkCmdCopyBufferToImage` × 16 的屏障。确认最终布局是 `SHADER_READ_ONLY_OPTIMAL`。

### 步骤 4 — 运行时改纹理

经 `SetPixels` 改像素，跑一帧。指纹变了 → 上传执行。下一帧没改 → `NeedsUpload` 为 false，`RecordUploads` 空操作。

### 步骤 5 — 层数变化

往 `sceneTextures` 再加一张纹理。`lastUploadedCount` 对不上就会强制上传，即使指纹吻合——数组槽位分配变了。

### 步骤 6 — 拆除时销毁

`DestroyResources` 释放图像、视图、采样器、暂存缓冲。顺序：等待空闲 → 销毁视图 → 图像 → 内存。

## 5. 与引擎其余部分的衔接

第 **3** 章把 `ArrayView()` 和 `Sampler()` 暴露给描述符写入。第 **4** 章用 UV 在一层内部寻址纹素。第 **5** 章在 `texture()` 返回 UNORM 值之后做伽马解码。

上传相对 CPU 是 **异步** 的——暂存 `memcpy` 发生在提交之前；GPU 拷贝跑在你录制的队列时间线上。

## 6. 陷阱与调试

- **纹理全黑** — 图像仍是 `UNDEFINED` 布局；缺最后一道到 `SHADER_READ_ONLY` 的屏障。
- **校验：图像布局不匹配** — 在 `RecordUploads` 完成之前就绘制了。
- **颜色错乱** — `VkBufferImageCopy` 的行跨距错了（必须是紧密打包的 RGBA8）。
- **改完没有上传** — 指纹没刷新；或 `sceneParamsValid == false`。
- **每帧 16 MB 暂存** — 任一脏层都会重传全部层；需要时再剖析。

## 7. 练习

1. 算出数组图像的精确显存（512×512×16×4 字节）再加上暂存（主机）。
2. 改一层的像素——确认 16 层都会拷贝（Spark 当前行为）。
3. 在 `NeedsUpload` 里加日志，列出哪一层的指纹变了。
4. 为 `SceneTexBarrier` 草拟屏障的 `srcStageMask` / `dstStageMask`（传输对片元着色器）。
5. 比较画质：高分辨率照片最近邻与双线性重采样到 512²。

## 小结

`VulkanSceneTextureUploader` 创建一张设备本地的 16 层 RGBA8 UNORM 数组，经主机可见暂存缓冲和布局屏障填入，并在 CPU 指纹或层数变化时重新上传。没有 GPU mip 链——每层一个 512² mip。先掌握 `PrepareUploads`（CPU）与 `RecordUploads`（GPU）的拆分，再把纹理绑到描述符。

---

下一章：[绑定纹理](03-binding-textures-chi.md)。
