# 在 CPU 上加载纹理

> **跟着做的里程碑：** `Texture2D` 在 CPU 上保存解码后的 RGBA8 像素；`SceneRenderParams::sceneTextures` 收集共享层，准备交给 GPU 上传。

**本章你会学会：**

- 用与渲染后端无关的 CPU 类型保存纹素。
- 用 stb_image 把 PNG 和 JPEG 解成 RGBA8。
- 把纹理去重进场景纹理数组，层索引保持稳定。
- 为磁盘文件和内嵌图像数据分别选定垂直翻转约定。

## 1. 要解决的问题

玩法、编辑器和资源加载器都不该直接调用 `vkCreateImage`。美术资源以磁盘文件、程序化生成器，或 glTF 里的内嵌字节到来——在渲染帧提交快照之前，它们全都停在 **CPU 侧**。

Spark 用 `Texture2D` 隔开资源与 Vulkan：

```text
Disk / glTF bytes  →  Texture2D (RGBA8)  →  SceneRenderParams::sceneTextures  →  GPU uploader
```

这条边界一旦松了——格式混杂、没有去重、翻转约定乱——后面每一章（上传、采样、光照）都会不可靠。本章把 CPU 契约写死：**永远是 RGBA8**、带名字的层、用指纹做变更检测、每帧最多 16 项。

### GPU 之前的纹理（入门）

磁盘上的 **纹理文件**（PNG、JPEG）是压缩图像。GPU 不能直接采样 PNG——必须先 **解码** 成原始像素：

```text
brick.png on disk
  → stb_image / glTF decoder
  → Texture2D: width, height, RGBA8 bytes[row-major]
  → (later) vkCmdCopyBufferToImage → GPU sampler2DArray layer
```

Spark 里的 `Texture2D` **只存在于 CPU**。它没有 `VkImage`。这样分开意味着：

- 玩法代码加载纹理时不必包含 Vulkan 头文件。
- 同一张纹理可以在任何 GPU 上传之前被许多材质引用。
- 单元测试可以不依赖 GPU 就检查像素。

### RGBA8 约定

Spark 统一成 **每像素 4 字节：R、G、B、A**，顺序固定，每通道 0–255：

| 通道 | 含义 |
|---------|---------|
| R、G、B | 颜色（文件里的反照率按 sRGB 编码） |
| A | 不透明度（0 = 透明，255 = 不透明） |

灰度 PNG 会展开成三个相等的 RGB 通道。缺 alpha 时默认 255。

**垂直翻转：** 图像文件往往把第 0 行放在顶部；Vulkan 上传有时期望底行在前。Spark 在加载时写明翻转——这里不一致，纹理就会倒过来（在导入时修一次，不要在每个着色器里修）。

## 1b. 概念深入 — Texture2D API 与场景层分配

### CPU 容器：不带 Vulkan 头文件

`Texture2D` 完全住在 `spark/scene/`——玩法和导入器依赖它，而不是 `vulkan.h`：

```cpp
// include/spark/scene/texture/Texture2D.hpp (selected API)
class Texture2D {
public:
    [[nodiscard]] std::uint32_t GetWidth() const noexcept;
    [[nodiscard]] const Array<std::uint8_t>& GetRgba() const noexcept;
    void SetPixels(std::uint32_t w, std::uint32_t h, Array<std::uint8_t> bytes);
    [[nodiscard]] static bool TryLoadFromFile(const char* path, Texture2D& out, bool flipVerticalOnLoad = true);
    [[nodiscard]] std::uint64_t GetContentFingerprint() const noexcept;
    [[nodiscard]] std::int32_t GetGpuSceneLayer() const noexcept;
    void EnsureGpuSceneLayer(std::int32_t& nextFreeLayer) noexcept;
};
```

HDR 资源走 `SetFloatPixels` / `IsHdrFloatPixels()`，进入 `SceneRenderParams::sceneHdrTextures`，而不是 LDR 数组——去重规则相同，单独再设 16 层上限。

### 指纹驱动脏上传（第 2 章）

像素一变，`RefreshContentFingerprint()` 就重算。`VulkanSceneTextureUploader` 拿 `GetContentFingerprint()` 和 `lastFingerprints[layer]` 比较——没变的层这一帧跳过暂存 `memcpy`。所以改像素必须走 setter，不能伸手进私有的 `rgba` 数组。

### 场景层适配与图集绑定

GPU 拷贝之前，提交会调用 `PrepareSceneLayerUpload(layerSize, outRgba)`——按统一比例适配进正方形层，并更新 `sceneLayerUvScale`。精灵图集用 `SetAtlasBinding(atlas, uvRect)`，于是 `ResolveAtlasUv` 把采样重定向到父纹理的一块子矩形，不必复制像素。

### 提交时去重

`SceneSubmitDetail::FindOrAddSceneTexture` 在 `params.sceneTextures` 里按指针相等扫描——两份材质共享同一个 `SharedPtr<Texture2D>`，就得到同一个层索引。这个稳定索引变成 `SceneDrawItem::textureLayer`，也是片元着色器读到的推送常量。

## 2. 核心概念

### Texture2D：CPU 像素容器

`Texture2D` 位于 `spark/scene/`，**不包含任何 Vulkan 头文件**：

```cpp
class Texture2D {
    std::uint32_t width, height;
    Array<std::uint8_t> rgba;           // w * h * 4 bytes
    std::uint64_t contentFingerprint; // FNV-1a hash
};
```

| 字段 | 用途 |
|-------|---------|
| `width`、`height` | 像素尺寸（任意正数） |
| `rgba` | 交错 RGBA8，行优先；解码后顶行在前 |
| `contentFingerprint` | 像素变化时让 GPU 上传失效 |
| `name` | 调试标签（`Utf8String`） |

GPU 上传可能会把每层 **重采样** 到 512×512——CPU 尺寸不必等于图集瓦片大小。美术分辨率因此和 GPU 内存布局脱钩。

### RGBA8 作为统一内部格式

Spark 把所有解码路径都归一成 **四个 8 位通道**：

| 来源 | 解码器 | 输出 |
|--------|---------|--------|
| 磁盘上的 PNG/JPEG | `stbi_load(..., 4)` | RGBA8 |
| glTF 内嵌缓冲 | `stbi_load_from_memory(..., 4)` | RGBA8 |
| 程序化（`CreateCheckerboard`） | CPU 填充 | RGBA8 |

场景路径里没有 BC7、没有 HDR `.exr`、也没有单通道 R8——这本教程用简单换格式广度。第十六部分再谈生产环境如何扩展格式。

### 接入 stb_image

实现放在一个翻译单元里，避免符号重复：

```cpp
// src/spark/scene/stb_image_impl.cpp
#define STB_IMAGE_IMPLEMENTATION
#include "stb_image.h"
```

`TryLoadFromFile` 解码后把所有权交给 `Texture2D`：

```cpp
bool Texture2D::TryLoadFromFile(const char* path, Texture2D& out, bool flipVerticalOnLoad) {
    stbi_set_flip_vertically_on_load(flipVerticalOnLoad ? 1 : 0);
    unsigned char* data = stbi_load(path, &w, &h, nullptr, 4);
    if (!data) return false;
    // copy into Array<uint8_t>, stbi_image_free(data)
    out.SetPixels(w, h, MoveTemp(bytes));
    return true;
}
```

**文件加载默认 `flipVerticalOnLoad = true`**，照顾旧资源。**内存 / glTF 路径用 `flip = 0`**，因为第 0 行必须是纹理顶部，Vulkan 上传才不必在着色器 UV 里再翻一次。

### 内容指纹

`SetPixels` 对宽度、高度和原始字节重算 FNV-1a：

```cpp
void Texture2D::RefreshContentFingerprint() noexcept {
    std::uint64_t h = Fnv64Begin();
    Fnv64Mix(h, width);
    Fnv64Mix(h, height);
    h = Fnv64HashBytes(h, rgba.GetData(), rgba.GetSize());
    contentFingerprint = h;
}
```

`VulkanSceneTextureUploader::NeedsUpload` 按层比较指纹——原地改 `rgba` 却不经过 `SetPixels`，**不会**触发重新上传。始终走 `SetPixels` 或重新加载。

### SceneRenderParams 里的场景纹理数组

```cpp
// SceneRenderParams.hpp
static constexpr std::size_t MaxSceneTextures = 16;
Array<SharedPtr<Texture2D>> sceneTextures;
```

每个 `SceneDrawItem` 存 `textureLayer`——这个数组的下标（`-1` 表示不采样纹理，只用染色）。同一数组里可以放反照率、法线、金属度-粗糙度、自发光和天空等距柱状层——不同绘制索引不同槽位。

场景提交时的登记：

```cpp
// SceneSubmitMaterial.cpp — FindOrAddSceneTexture
for (std::size_t i = 0; i < params.sceneTextures.GetSize(); ++i) {
    if (params.sceneTextures[i].Get() == tex.Get()) return static_cast<std::int32_t>(i);
}
params.sceneTextures.PushBack(tex);
return static_cast<std::int32_t>(params.sceneTextures.GetSize() - 1);
```

按指针相等去重——两次绘制共享同一个 `SharedPtr<Texture2D>`，就得到同一个层索引。

### 程序化兜底

资源缺失时，演示仍能跑起来：

| 辅助函数 | 用途 |
|--------|-----|
| `CreateCheckerboard` | 调试 UV 可视化 |
| `CreateSolid` | 纯色材质 |
| `CreateBrickPattern` | 墙面兜底 |
| `CreateSoilPattern` / `CreateVariedSoilGroundPattern` | 地形反照率 |

程序化纹理是一等的 `Texture2D`——上传路径和文件加载相同。

### GPU 之前的 CPU 重采样

`ResampleNearest` 和 `ResampleBilinear` 在 CPU 上改尺寸。上传器对 512² 用 **最近邻**——快，远处道具可以接受；画质要紧时，上传前可以改用双线性。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 落在哪里。

### Texture2D 放在 scene/，不放 render/

**概念：** 与 Vulkan 分离

**决策：** 纹理类型里零个 `vulkan.h`

**原因：** 玩法和 ECS 可以加载美术资源而不链接 GPU 代码；快照保持与平台无关。

**Spark 中：** `include/spark/scene/Texture2D.hpp`。

### 内部格式永远是 RGBA8

**概念：** RGBA8 统一格式

**决策：** 每次 `stbi_load` 都强制 4 通道

**原因：** 一种上传格式（`R8G8B8A8_UNORM`）、一条着色器采样路径、内存大小可预测。

**Spark 中：** `Texture2D.cpp` 的全部解码路径。

### 用指纹让 GPU 缓存失效

**概念：** 内容指纹

**决策：** 哈希像素，而不是文件路径的 mtime

**原因：** 程序化编辑、运行时绘制、glTF 内存加载都没有文件时间戳。

**Spark 中：** `VulkanSceneTextureUploader::NeedsUpload`。

### 按指针去重的 sceneTextures 数组

**概念：** 场景纹理数组

**决策：** `FindOrAddSceneTexture` 按 `SharedPtr` 地址查找

**原因：** 同一张图用在 50 次绘制上 → 一个 GPU 层、一个索引。

**Spark 中：** `SceneSubmitMaterial.cpp`。

### 不同加载路径用不同的翻转默认值

**概念：** stb_image 垂直翻转

**决策：** 文件加载开翻转；内存加载关翻转

**原因：** glTF 和 Vulkan 都约定第 0 行 = 顶部；旧的文件美术可能期望 stb 的默认行为。按路径写文档，不要猜。

**Spark 中：** `Texture2D.cpp` 里 `TryLoadFromFile` 与 `TryLoadFromMemory` 的注释。

## 4. 实现走读

按顺序做。你在搭纹理管线的资源侧；GPU 上传是第 2 章。

### 本章会碰到的 Spark 文件

- `include/spark/scene/Texture2D.hpp`
- `src/spark/scene/Texture2D.cpp`
- `src/spark/scene/stb_image_impl.cpp`
- `include/spark/engine/SceneRenderParams.hpp`
- `src/spark/scene/SceneSubmitMaterial.cpp`

### 步骤 1 — 加载一张 PNG

```cpp
Texture2D albedo;
if (!Texture2D::TryLoadFromFile("assets/brick.png", albedo)) {
    albedo = Texture2D::CreateBrickPattern(256, 256);
}
```

打印 `GetWidth()`、`GetHeight()`、`GetContentFingerprint()`。再加载同一文件——像素没变的话，指纹应当一致。

### 步骤 2 — 为一帧组装 sceneTextures

```cpp
SceneRenderParams params;
params.sceneTextures.Clear();
SharedPtr<Texture2D> shared = MakeShared<Texture2D>(MoveTemp(albedo));
params.sceneTextures.PushBack(shared);
// drawItem.textureLayer = 0;
```

### 步骤 3 — 测试去重

把同一个 `SharedPtr` 送进 `FindOrAddSceneTexture` 两次——数组长度保持 1，两次都返回索引 0。

### 步骤 4 — 翻转实验

同一张 PNG 分别用 `flipVerticalOnLoad` 为 true 和 false 加载。在 CPU 图像查看器里预览，或等 GPU 上传之后（第 2 章）看——其中一种朝向会和网格 UV 对上。

### 步骤 5 — 程序化兜底路径

暂时删掉 PNG 路径。确认 `CreateBrickPattern` 填进 `sceneTextures[0]`，演示仍能跑。

### 步骤 6 — 指纹变更

用改过的字节调用 `SetPixels`。断言 `GetContentFingerprint()` 变了——下一帧上传器会发现（第 2 章）。

## 5. 与引擎其余部分的衔接

第 **2** 章把 `sceneTextures` 上传到 `VkImage` 二维数组。第 **3** 章把该图像绑到描述符绑定点 1。第 **4** 章把网格 UV 映射到纹素地址。第 **5** 章在采样反照率时解码 sRGB。

在 GPU 拷贝完成之前，CPU 层是像素内容的 **事实来源**。

## 6. 陷阱与调试

- **上传后纹理上下颠倒** — `flipVerticalOnLoad` 和你的 UV 约定不一致；尽量在加载时修，不要在着色器里修。
- **改了像素 GPU 仍是旧的** — 直接改了 `rgba` 却没走 `SetPixels` → 指纹没变。
- **层索引是 -1，着色器却仍在采样** — 在片元着色器里守住 `vTextureLayer >= 0`。
- **超过 16 张纹理** — 超出 `MaxSceneTextures`；合并图集或淘汰层。
- **stb 符号重复的链接错误** — `STB_IMAGE_IMPLEMENTATION` 只能出现在恰好一个 `.cpp` 里。

## 7. 练习

1. 加载同一图像的 JPEG 和 PNG——解码后比较指纹（像素一致则指纹应一致）。
2. 实现 `CreateGradientTexture(width, height, topColor, bottomColor)`。
3. 在一个有 20 次绘制的演示场景里数 `sceneTextures` 的唯一项——去重后有几层？
4. 在 `ResampleNearest` 到 512² 前后打印指纹——重采样该不该进指纹？（Spark 哈希的是重采样前的 CPU 源。）
5. 列一张表：哪些 Spark 演示每帧调用 `sceneTextures.Clear()`，为什么。

## 小结

`Texture2D` 在 CPU 上保存 RGBA8 像素，并用 FNV-1a 指纹做变更检测。stb_image 加载文件和内存缓冲；翻转约定按路径不同。`SceneRenderParams::sceneTextures` 最多持有 16 个去重层，每次绘制用 `textureLayer` 引用它们。纹理类型不要带 Vulkan 类型，渲染快照才能干净地交给 GPU 上传器。

---

下一章：[GPU 纹理上传](02-gpu-upload-chi.md)。
