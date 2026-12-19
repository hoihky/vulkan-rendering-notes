# 绑定纹理

> **跟着做的里程碑：** 场景描述符集的绑定点 1 指向上传器的 `sampler2DArray`；`scene.frag` 用 `texture(sceneTextures, vec3(uv, layer))` 采样。

**本章你会学会：**

- 在 GLSL 里声明与 `VkDescriptorSetLayout` 对齐的组合图像采样器。
- 为场景渲染分配描述符池和每帧一套描述符集。
- 每帧把图像和采样器信息写入绑定点 1。
- 把推送常量 `textureLayer` 接到数组层选择上。

## 1. 要解决的问题

GPU 上的 `VkImage` 在绑定之前对着色器是不可见的。你需要：

1. **VkImageView** — 带类型的视图（二维数组的层范围）
2. **VkSampler** — 过滤、寻址、LOD 钳制
3. **VkDescriptorSet** — 把（图像、采样器、布局）绑到绑定索引
4. **vkCmdBindDescriptorSets** — 绘制时把描述符集挂到管线布局上

Afire 的场景通道用 **set 0**，十个绑定点——绑定点 1 是材质纹理数组。本章聚焦这个绑定点，以及它如何嵌进第三部分着色器已经声明的更大布局。

### 什么是纹理？（入门）

**纹理** 是存在 GPU 上的一张二维图像。你不必在代码里手绘砖墙的每个像素，而是：

1. 把砖的照片载入内存（Afire 里是 CPU 上的 `Texture2D`）。
2. 给每个网格顶点指定 **UV 坐标**（第四部分第 4 章）。
3. 在片元着色器里，用插值后的 UV 去查这张照片：`texture(sampler, uv)`。

GPU 的纹理单元就是为这种查找优化的——每帧数百万像素采样纹理，并做过滤（混合相邻纹素，让缩小更平滑）。

### 为什么 Vulkan 需要描述符

片元着色器声明：

```glsl
layout(set = 0, binding = 1) uniform sampler2DArray sceneTextures;
```

这只是一份 **声明**。运行时你必须告诉 Vulkan：

- **哪张 VkImage** 装着纹素
- **哪个 VkImageView** 把内存解释成二维数组
- **哪个 VkSampler** 规定过滤（线性或最近邻）和包裹（重复或钳制）

**描述符集** 把这些句柄打包。`vkCmdBindDescriptorSets` 在绘制前把这个包挂到管线上。

**入门类比：** 着色器是函数签名。描述符集是调用函数时传入的实参。

### 为什么 Afire 用纹理 *数组*，而不是每种材质一张纹理

朴素做法：每次绘制前绑一张不同的纹理。问题在于：

- 每帧做几千次描述符绑定很贵。
- Vulkan 对每帧描述符更新次数有限制。

Afire 的做法：

1. 把场景里 **全部** 纹理上传到一张 `sampler2DArray` 的各层（最多 `MaxSceneTextures` 层）。
2. 每帧 **只绑一次** 这个数组（描述符集 0，绑定点 1）。
3. 每次绘制在推送常量里传一个 **层索引**（`textureLayer`、`normalMapLayer` 等）。

```text
Draw chair seat:  push.textureLayer = 2, push.metallicRoughnessMapLayer = 5
Draw chair legs:  push.textureLayer = 3, push.metallicRoughnessMapLayer = 6
Same bound descriptor set for both draws — only push constants change.
```

这就是 Afire **材质管线** 的核心：CPU 在提交时分配层；GPU 在着色时按索引采样。

## 1b. 概念深入 — 描述符绑定与层索引

### 一张数组，许多材质

场景描述符集 0 的绑定点 1 是组合的 `sampler2DArray`。上传器交出句柄，写入端每帧绑一次：

```text
VulkanSceneTextureUploader::ArrayView()  →  VkDescriptorImageInfo.imageView
VulkanSceneTextureUploader::Sampler()    →  VkDescriptorImageInfo.sampler
layout = SHADER_READ_ONLY_OPTIMAL
```

每次不透明绘制共享这个绑定；逐绘制的差异来自推送常量，而不是重新绑定纹理。

### 层索引从 MaterialComponent 流出

`SceneSubmitMaterial.cpp` 经 `FindOrAddSceneTexture` 解析每张贴图：

```cpp
item.textureLayer = FindOrAddSceneTexture(params, mat->GetBaseColorTexture(), ...);
item.normalMapLayer = FindOrAddSceneTexture(params, mat->GetNormalTexture(), ...);
item.metallicRoughnessMapLayer = FindOrAddSceneTexture(params, mat->GetMetallicRoughnessTexture(), ...);
```

`-1` 表示“没有纹理”——着色器分支到纯色染色或默认 ORM 值。HDR 自发光层索引 `sceneHdrTextures`，用单独的推送字段（绘制项上的 `textureIsHdrLinear`）。

### GLSL 采样契约

```glsl
layout(set = 0, binding = 1) uniform sampler2DArray sceneTextures;
// push.textureLayer selects the array slice:
vec4 albedo = texture(sceneTextures, vec3(afireMapUv(0), float(push.textureLayer)));
```

`afireMapUv` 应用绘制项上的图集 UV 缩放与偏移——提交时存了逐绘制的 UV 变换，同一层索引就能服务平铺方式不同的材质。

### 为什么用推送常量，而不是逐材质描述符

Vulkan 限制每帧的描述符更新。Afire 只绑一次 set 0，然后在绘制之间只改推送常量（`textureLayer`、`normalMapLayer`、`metallicRoughnessMapLayer`……）——几千个网格，一次纹理数组绑定。

## 2. 核心概念

### 组合图像采样器

Vulkan 把图像和采样器合成一种描述符类型：

```glsl
layout(set = 0, binding = 1) uniform sampler2DArray sceneTextures;
```

```cpp
bindings[1].binding = 1;
bindings[1].descriptorType = VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER;
bindings[1].descriptorCount = 1;
bindings[1].stageFlags = VK_SHADER_STAGE_FRAGMENT_BIT;
```

片元着色器调用 GLSL 的 `texture(sampler, vec3(u, v, layer))`——第三分量选择数组层。

### 场景描述符集布局（set 0 概览）

| 绑定点 | 类型 | 阶段 | 资源 |
|---------|------|--------|----------|
| 0 | 统一缓冲 | VS + FS | 场景 UBO |
| **1** | **组合图像采样器** | **FS** | **二维纹理数组** |
| 2 | 存储缓冲 | VS | 蒙皮调色板 |
| 3 | 组合图像采样器 | FS | 方向光阴影图集 |
| 4 | 存储缓冲 | FS | 簇光源列表 |
| 5 | 存储缓冲 | FS | 簇网格索引 |
| 6 | 存储缓冲 | FS | 局部光源阴影元数据 |
| 7 | 组合图像采样器 | FS | 聚光阴影贴图 |
| 8 | 组合图像采样器 | FS | 点光阴影贴图 |
| 9 | 存储缓冲 | VS + FS | 精灵实例 |

绑定点 1 是来自 `VulkanSceneTextureUploader` 的 **材质图集**。阴影和 IBL 纹理用别的绑定点——写描述符时不要把它们混在一起。

### 描述符池容量

池按类型预分配描述符数量，再乘以在途帧数：

```text
COMBINED_IMAGE_SAMPLER count ≥ framesInFlight × (bindings 1,3,7,8)
UNIFORM_BUFFER count ≥ framesInFlight × 1
STORAGE_BUFFER count ≥ framesInFlight × (skin + cluster + shadow SSBOs)
```

池太小会在初始化时让 `vkAllocateDescriptorSets` 失败——而不是在绘制时。

### 写入绑定点 1

上传之后，图像布局必须是 `VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL`：

```cpp
VkDescriptorImageInfo imageInfo{};
imageInfo.imageLayout = VK_IMAGE_LAYOUT_SHADER_READ_ONLY_OPTIMAL;
imageInfo.imageView = sources.sceneTextureUploader.ArrayView();
imageInfo.sampler = sources.sceneTextureUploader.Sampler();

VkWriteDescriptorSet texWrite{};
texWrite.dstSet = descriptorSets[frameIndex];
texWrite.dstBinding = 1;
texWrite.descriptorType = VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER;
texWrite.descriptorCount = 1;
texWrite.pImageInfo = &imageInfo;
vkUpdateDescriptorSets(device, 1, &texWrite, 0, nullptr);
```

图像视图和采样器句柄跨帧 **稳定**——变的只是经上传更新的像素内容。如果视图从不重建，描述符写入可以在初始化时做一次；Afire 为了和其他绑定点一致，每帧或在调整大小时刷新。

### 采样器状态

`CreateTextureSampler` 通常这样设：

| 参数 | Afire 常见取值 | 效果 |
|-----------|---------------------|--------|
| `magFilter` | LINEAR | 放大平滑 |
| `minFilter` | LINEAR | 缩小平滑（单级 mip） |
| `mipmapMode` | NEAREST | 没有 mip 链 |
| `addressModeU/V` | REPEAT | 平铺纹理 |
| `maxLod` | 0 | 只钳在 mip 0 |

各向异性过滤（`maxAnisotropy > 1`）在设备特性开启时，是桌面端一行代码的画质收益。

### 逐绘制的层选择

描述符绑的是 **整张数组**。逐绘制的材质选择 **不是** 改描述符——而是推送常量：

```glsl
// Vertex: pass layer as flat int
vTextureLayer = push.textureLayer;

// Fragment:
if (vTextureLayer >= 0) {
    int layer = clamp(vTextureLayer, 0, 15);
    vec4 tex = texture(sceneTextures, vec3(vTexCoord, float(layer)));
}
```

更多贴图类型用各自的推送字段：

| 推送字段 | 贴图类型 |
|------------|----------|
| `textureLayer` | 反照率 / 基础色 |
| `normalMapLayer` | 切线空间法线 |
| `metallicRoughnessMapLayer` | 打包的 ORM |
| `emissiveMapLayer` | 自发光 |

它们都索引 **同一张** `sceneTextures` 数组——不同的 CPU 纹理经 `FindOrAddSceneTexture` 占不同的层。

### 绘制时绑定

```cpp
vkCmdBindDescriptorSets(
    commandBuffer,
    VK_PIPELINE_BIND_POINT_GRAPHICS,
    pipelineLayout,
    0,              // firstSet
    1,
    &descriptorSet, // set 0
    0, nullptr);    // dynamic offsets
```

必须在绑定管线之后、使用 `scene.frag` 的绘制之前。绑错集 → 校验错误，或采到错误纹理。

### 绑定点 1 如何接上材质管线

纹理绑定不是孤立的 Vulkan 练习——它是 Afire 材质管线的 **GPU 侧**。CPU 路径是这样的：

```text
MaterialComponent / MultiMaterialComponent
  → SceneSubmit::FindOrAddSceneTexture(SharedPtr<Texture2D>)
       returns layer index (0 … MaxSceneTextures-1)
  → SceneDrawItem.textureLayer / normalMapLayer / metallicRoughnessMapLayer
  → VulkanSceneTextureUploader::PrepareUploads (staging → GPU array layer)
  → VulkanSceneDescriptors writes binding 1 (LDR) and binding 11 (HDR float)
  → VulkanSceneOpaquePass push constants → scene.frag samples by layer
```

`FindOrAddSceneTexture` 按 `SharedPtr` 身份去重——十次绘制共享一张砖反照率，就复用同一个层索引。不同贴图（反照率、法线、ORM）占据 **同一数组里的不同层**，由各自的推送常量字段选出。

glTF 导入在 `GltfMaterialLoader::TryLoadTexturesFromMaterial` 里把 PNG/JPEG 解成 CPU 上的 `Texture2D` 像素。GPU 上传发生在更晚的帧录制，经 `deferredUploadBatch.Record`——ECS 从不持有 `VkImage` 句柄。

对 HDR 自发光贴图（`RGBA32F`），`ApplyAlbedoTexture` 设置 `item.textureIsHdrLinear`，上传器把像素路由到 `sceneHdrTextures`（绑定点 11）。片元着色器分支：LDR 反照率对 `sceneTextures` 做 `afireSrgbToLinear`；HDR 层跳过 sRGB 解码。

搭建自己的引擎时，在场景收集阶段于 **CPU 上分配层**，不要每次绘制重新绑定描述符。Vulkan 奖励“一张数组 + 推送常量层”，而不是几百套描述符集。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 落在哪里。

### 一张数组，许多材质贴图

**概念：** 组合图像采样器

**决策：** 绑定点 1 一张 `sampler2DArray` 放下全部 PBR 贴图

**原因：** 尽量少更新描述符；推送常量里的层索引能扩到几百次绘制。

**Afire 中：** `scene.frag` 绑定点 1；多个推送层字段。

### 层放在推送常量里，不用动态描述符

**概念：** 逐绘制的层选择

**决策：** `textureLayer` 放在 192 字节的推送块里

**原因：** 推送常量比按材质 `vkUpdateDescriptorSets` 便宜。

**Afire 中：** `ModelPushConstants::textureLayer`。

### 描述符里的 SHADER_READ_ONLY 布局

**概念：** 写入绑定点 1

**决策：** `imageLayout` 必须和采样时的实际图像布局一致

**原因：** 绘制时布局若是 TRANSFER_DST，校验会报 VUID。

**Afire 中：** 上传器结束在 `SHADER_READ_ONLY_OPTIMAL`。

### 十个绑定点的统一场景布局

**概念：** 场景描述符集布局

**决策：** 光源、阴影、蒙皮都在同一个 set 0

**原因：** 每批网格通道一次 `vkCmdBindDescriptorSets`；前向渲染器更简单。

**Afire 中：** `VulkanSceneDescriptors::CreateSetLayout`。

### 跨帧稳定的图像视图

**概念：** 采样器状态

**决策：** 只在 `CreateResources` 运行时（初始化 / 调整大小）重建视图

**原因：** 描述符写入引用长寿命句柄；上传就地改图像内存。

**Afire 中：** 上传器上的 `ArrayView()` 访问器。

## 4. 实现走读

### 本章会碰到的 Afire 文件

- `include/afire/render/scene/VulkanSceneDescriptors.hpp`
- `src/afire/render/scene/VulkanSceneDescriptors.cpp`
- `shaders/scene.frag`（绑定点 1）
- `src/afire/render/scene/VulkanSceneOpaquePass.cpp`（绑定 + 推送）

### 步骤 1 — 核对布局创建

从 `CreateSetLayout` 打印全部十个绑定点。确认绑定点 1 是仅片元阶段的 `COMBINED_IMAGE_SAMPLER`。

### 步骤 2 — 分配描述符集

`CreatePoolAndSets(device, framesInFlight, bindingSources)`——交换链每个帧槽一套。

### 步骤 3 — 写入绑定点 1

上传器 `CreateResources` 之后，用 `ArrayView()` 和 `Sampler()` 更新描述符。不要误传交换链图像视图。

### 步骤 4 — 着色器采样测试

在 `scene.frag` 里暂时写成：

```glsl
outColor = texture(sceneTextures, vec3(vTexCoord, 0.0));
```

`textureLayer = 0` 的网格上应出现第 0 层的棋盘格。

### 步骤 5 — 多层测试

登记两张纹理 → 第 0 层和第 1 层。两次绘制用不同的 `textureLayer` 推送值——图案不同，描述符集只有一套。

### 步骤 6 — RenderDoc 核对

Pipeline State → Resource List → `sceneTextures`。确认图像类型是 2D Array，尺寸 512×512×16。

## 5. 与引擎其余部分的衔接

第 **2** 章产出绑定点 1 所需要的图像和布局。第 **4** 章提供 `vec3` UV 参数里的 `vTexCoord`。第 **5** 章把返回的纹素处理成线性。第 **9** 章与光源 SSBO 共享 set 0——绑定号必须保持稳定。

描述符设计是 C++ 与每一个场景阶段着色器之间的 **API 契约**。

## 6. 陷阱与调试

- **Vulkan 品红 / 空** — 描述符没写，或图像视图为空。
- **`VkDescriptorImageInfo` 里布局错了** — 绘制时必须是着色器只读最优。
- **层越界** — 在着色器里钳制；CPU 不得分配 ≥ 16 的层。
- **采样器没创建** — 组合描述符需要有效的 `VkSampler`。
- **set 0 已绑但绑定点 1 过期** — 视图重建后上传了新图像，却没更新描述符。

## 7. 练习

1. 记下一个描述符集全部绑定点所占的字节（不含统一缓冲的内容）。
2. 用 `gl_FragCoord.x` 分屏并排采样第 0 层和第 1 层。
3. 把采样器改成 `NEAREST`——截图看棋盘格的像素锐度。
4. 列出所有引用 `set = 0, binding = 1` 的着色器文件（应当只有场景 / 精灵这一族）。
5. `textureLayer = -1` 会怎样？跟踪 `scene.frag` 的反照率回退路径。

## 小结

场景纹理作为组合的 `sampler2DArray` 图像采样器，绑在描述符集 0 的绑定点 1。上传在 `SHADER_READ_ONLY_OPTIMAL` 布局里完成后，上传器提供稳定的 `VkImageView` 和 `VkSampler`。逐绘制的材质层来自推送常量，而不是逐材质描述符集——对 Afire 的绘制数量，前向渲染这样更划算。

---

下一章：[UV 映射](04-uv-mapping-chi.md)。
