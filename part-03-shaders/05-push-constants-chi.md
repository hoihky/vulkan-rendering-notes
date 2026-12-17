# 推送常量

> **跟着做的里程碑：** 每个 `SceneDrawItem` 以 192 字节推送常量到达 GPU——C++、`scene.vert` 和 `scene.frag` 布局相同。

**你将学会：**

- 推送常量何时胜过 UBO 和动态偏移。
- 用大小和偏移证明，让 `ModelPushConstants` 在 C++ 和 GLSL 之间镜像。
- 在绘制循环里录制 `vkCmdPushConstants`，不触发校验错误。

## 1. 要解决的问题

场景里有几百个网格，每个有自己的变换和材质，你需要**每次绘制**的 GPU 数据。选项：

| 做法 | 优点 | 缺点 |
|----------|------|------|
| 每个物体一个 UBO | 心智模型简单 | 描述符爆炸，更新昂贵 |
| 动态 UBO 偏移 | 一块缓冲 | 对齐填充，绑定仍然大 |
| **推送常量** | 不占描述符槽，小数据很快 | 大小有上限（常见约 128–256 B） |
| SSBO 下标 | 非常灵活 | 对模型矩阵 + 材质来说过重 |

Spark 每次绘制推送 **192 字节**：模型矩阵、反照率色调、纹理层、PBR 因子、着色标志、阴影标志。这舒适地落在 Vulkan 最小推送常量范围之内（保证至少 128 字节，Spark 目标是 256）。

本章讲的是**契约**：C++ 和两个着色器阶段的结构布局相同，管线布局声明区间，命令缓冲更新。

### 给初学者的推送常量

**推送常量**是一小块数据（大约最多 128–256 字节），你在**每次绘制之前立刻**上传，不必绑定单独的缓冲：

```cpp
vkCmdPushConstants(cmd, layout, stages, offset, size, &push);
vkCmdDrawIndexed(cmd, ...);
```

Spark 的 `ModelPushConstants` 装着每次绘制都会变的每个物体数据：

| 字段组 | 例子 |
|-------------|----------|
| 变换 | `model` mat4 |
| 材质 | `albedo`、`metallic`、`roughness`、`textureLayer` |
| 贴图 | `normalMapLayer`、`metallicRoughnessMapLayer` |
| 标志 | `shadingModel`、`shadowFlags`、glTF 扩展 |

**为什么不把模型矩阵放进 UBO？** 你要么需要成千上万个 UBO，要么需要带严格对齐的动态偏移。推送常量就是为“小、频繁、每次绘制”的更新设计的。

### CPU 结构必须与 GLSL 精确一致

C++（`VulkanSceneOpaquePass.hpp`）：

```cpp
struct ModelPushConstants {
    float model[16];
    float albedo[4];
    int textureLayer;
    // ...
};
```

GLSL（`scene.vert` / `scene.frag`）：

```glsl
layout(push_constant) uniform Push {
    mat4 model;
    vec4 albedo;
    int textureLayer;
    // ...
} push;
```

顺序相同、大小相同、填充规则相同。Spark 对 sizeof 做 `static_assert`。只在一边加字段，颜色和变换会静默搅乱。

## 1b. 概念深入——scene_push.glsl 与 ModelPushConstants

### 两个着色器阶段共享的推送块

`scene_push.glsl` 定义两个阶段都包含的每次绘制 uniform：

```glsl
// shaders/scene_push.glsl
layout(push_constant) uniform Push {
    mat4 model;
    vec4 albedoTint;
    int textureLayer;
    int skyMode;
    float metallic;
    float roughness;
    vec4 emissive;
    int useSkinning;
    int jointCount;
    int shadingModel;
    int toonDiffuseBands;
    float toonRimIntensity;
    float toonRimPower;
    int normalMapLayer;
    int metallicRoughnessMapLayer;
    int emissiveMapLayer;
    // glTF map UV transforms, clearcoat, transmission, iridescence ...
} push;
```

顶点代码读 `push.model`、`push.useSkinning`、`push.jointCount` 和材质插值。片元代码读贴图层、`push.shadingModel`、`push.shadowFlags` 和 `push.alphaCutoff`。两个阶段布局必须相同——Vulkan 按管线链接推送区间，不是按阶段。

### 带偏移证明的 C++ 结构

```cpp
// include/spark/render/scene/VulkanSceneOpaquePass.hpp (excerpt)
struct ModelPushConstants {
    float model[16]{};
    float albedo[4]{1, 1, 1, 1};
    std::int32_t textureLayer = -1;
    std::int32_t skyMode = 0;
    float metallic = 0.0F;
    float roughness = 0.45F;
    float emissive[4]{};
    std::int32_t useSkinning = 0;
    std::int32_t jointCount = 0;
    std::int32_t shadingModel = 0;
    // normalMapLayer, mapUvScale[5], clearcoat, transmission ...
};
```

Spark 在 `VulkanSceneOpaquePass.cpp` 里证明布局：

```cpp
static_assert(sizeof(ModelPushConstants) == 348);
static_assert(offsetof(ModelPushConstants, mapUvScale) == 176);
static_assert(offsetof(ModelPushConstants, clearcoatFactor) == 296);
```

`mapUvScale` 前面 4 字节的 `padMapUvAlign` 镜像 GLSL `vec2[]` 的 8 字节对齐——在 UV 数组前面加 `int` 字段时，这是常见的推送常量暗坑。

### scene.vert / scene.frag 里典型的每次绘制用法

| 推送字段 | C++ 从哪设置 | 着色器用途 |
|------------|--------------|------------|
| `model` | 实体世界矩阵 | 顶点变换；法线传递 |
| `textureLayer` | 材质图集槽 | `flat vTextureLayer` → `texture()` 的层 |
| `skyMode` | 天空绘制标志 | 顶点裁剪 Z 技巧；片元提前退出 |
| `shadingModel` | 材质枚举 | PBR / 卡通 / 无光照分发 |
| `shadowFlags` | 材质标志 | `(push.shadowFlags & 2)` 接收阴影 |
| `mapUvScale`、`mapTexCoordSet` | glTF 扩展 | 片元里的 `sparkMapUv()` |

不透明通道的录制顺序：需要时 memcpy 蒙皮 SSBO → 用完整 348 字节 `vkCmdPushConstants` → `vkCmdDrawIndexed`。加字段之后，RenderDoc 的推送常量查看器是核对 C++ 和 GLSL 是否一致的最快办法。

## 2. 核心概念

### 推送常量的内存模型

推送常量是一小块、**作用域在命令缓冲**的内存窗口。驱动把你的 `vkCmdPushConstants` 载荷拷进 GPU 可访问的存储，对你在 `VkPushConstantRange` 里指定的着色器阶段可见。

```text
vkCmdPushConstants(cmd, layout, stages, offset, size, pData)
    → visible in shader as layout(push_constant) uniform Push { ... }
```

和描述符集不同，推送常量不需要绑定调用——每次推送都会覆盖。`vkCmdDraw` 之前的最后一次推送生效。

### Spark 的 ModelPushConstants 布局（C++）

```cpp
struct ModelPushConstants {
    float model[16]{};              // 0, 64 bytes
    float albedo[4]{1,1,1,1};       // 64
    std::int32_t textureLayer = -1; // 80
    std::int32_t skyMode = 0;
    float metallic = 0.0F;
    float roughness = 0.45F;
    float emissive[4]{};              // 96
    std::int32_t useSkinning = 0;     // 112
    std::int32_t jointCount = 0;
    std::int32_t shadingModel = 0;
    std::int32_t toonDiffuseBands = 3;
    float toonRimIntensity = 0.35F;
    float toonRimPower = 4.0F;
    std::int32_t normalMapLayer = -1;
    std::int32_t metallicRoughnessMapLayer = -1;
    std::int32_t emissiveMapLayer = -1;
    float metallicFactor = 1.0F;
    float roughnessFactor = 1.0F;
    float occlusionStrength = 1.0F;
    std::int32_t shadowFlags = 0;
    std::int32_t pbrPad0 = 0;
    float std430PadEmissive[2]{};
    float emissiveFactor[4]{1,1,1,0};
};
static_assert(sizeof(ModelPushConstants) == 192);
static_assert(offsetof(ModelPushConstants, emissiveFactor) == 176);
```

GLSL 在 `scene.vert` 和 `scene.frag` 里重复同一块——SPIR-V 链接不交叉检查 C++，所以 C++ 侧的 `static_assert` 是必需的。

### GLSL 推送块

```glsl
layout(push_constant) uniform Push {
    mat4 model;
    vec4 albedoTint;
    int textureLayer;
    int skyMode;
    float metallic;
    float roughness;
    vec4 emissive;
    int useSkinning;
    int jointCount;
    int shadingModel;
    // ... maps, factors, shadowFlags, emissiveFactor ...
} push;
```

访问：两个阶段都用 `push.model`、`push.textureLayer`、`push.skyMode`。

### 管线布局的推送区间

```cpp
VkPushConstantRange pushConstantRange{};
pushConstantRange.stageFlags = VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT;
pushConstantRange.offset = 0;
pushConstantRange.size = sizeof(VulkanSceneOpaquePass::ModelPushConstants);
```

两个阶段读同一块——顶点用 `model` 和蒙皮标志；片元用材质和 `shadingModel`。另一种做法：超出限制时用不同偏移拆成多个区间（Spark 不需要）。

### 在绘制循环里录制

```cpp
std::memcpy(push.model, d.model.m, sizeof(push.model));
push.textureLayer = d.textureLayer;
push.metallic = d.metallic;
// ... fill from SceneDrawItem ...

vkCmdPushConstants(
    commandBuffer,
    ctx.pipelineLayout,
    VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT,
    0,
    sizeof(ModelPushConstants),
    &push);
vkCmdDrawIndexed(commandBuffer, indexCount, 1, firstIndex, vertexOffset, 0);
```

顺序重要：在绑定管线/布局**之后**、绘制**之前**推送。不重新绑定就改推送是可以的。

### 推送常量与特化常量

| 特性 | 推送常量 | 特化常量 |
|---------|----------------|--------------------------|
| 何时变 | 每次绘制 | 创建管线时（稀疏） |
| 大小 | 小 | 32 位整数，数量有限 |
| 用途 | 模型、材质 | 工作组大小、静态标志 |

Spark 用推送传递每次绘制的材质；管线变体（不透明/透明/天空）处理混合和深度——不用特化。

### 设备限制

查询：

```cpp
props.limits.maxPushConstantsSize  // often 128 or 256
```

192 字节的块要求 ≥ 192。主流桌面 GPU 都满足。移动端：尽早验证。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 用在哪里。

### 192 字节的统一推送块

**概念：** Spark 的 ModelPushConstants 布局

**决策：** 顶点和片元的材质/变换数据用一个结构

**原因：** 每次绘制一次 `vkCmdPushConstants`；RenderDoc 显示一整块；避免跨区间做偏移算术。

**在 Spark 中：** `VulkanSceneOpaquePass.hpp`，GLSL 里重复的 `Push` 块。

### 顶点与片元里重复 GLSL

**概念：** GLSL 推送块

**决策：** 把 `layout(push_constant)` 复制粘贴进两个着色器文件

**原因：** glslang 分开编译各阶段；推送块用包含文件也可以，但 Spark 内联在使用处旁边，更清楚。

**在 Spark 中：** `scene.vert` 和 `scene.frag` 里相同的 `Push` 声明——必须手工保持同步。

### 区间上两个阶段标志都开

**概念：** 管线布局推送区间

**决策：** 一个区间上 `VERTEX_BIT | FRAGMENT_BIT`

**原因：** 片元需要 `shadingModel`、`textureLayer`；顶点需要 `model`、`useSkinning`。

**在 Spark 中：** `VulkanScenePipeline.cpp` 第 189–192 行。

### skyMode 在推送里，不在 UBO 里

**概念：** 在绘制循环里录制

**决策：** 每次绘制的 `skyMode` 选择管线分支和着色器路径

**原因：** 天空和网格绘制在同一通道里交错；帧 UBO 分不出每个物体。

**在 Spark 中：** `VulkanSceneOpaquePass` 在 `pipelineSky` 和 `pipelineLit` 之间切换。

### 为对齐准备的填充字段

**概念：** C++ static_assert

**决策：** `pbrPad0`、`std430PadEmissive` 把大小垫到稳定的 192 字节

**原因：** 以后加字段不必重排整个着色器布局；混合 int/float 时符合类似 std140 的 GPU 规则。

**在 Spark 中：** `VulkanSceneOpaquePass.cpp` 顶部的 offsetof 断言。

## 4. 实现走读

### 本章涉及的 Spark 文件

- `include/spark/render/scene/VulkanSceneOpaquePass.hpp`
- `src/spark/render/scene/VulkanSceneOpaquePass.cpp`
- `src/spark/render/scene/VulkanScenePipeline.cpp`
- `shaders/scene.vert`、`shaders/scene.frag`（`Push` 块）

### 步骤 1——最小推送：只有模型矩阵

把 GLSL 和 C++ 缩到只有 `mat4 model`（64 字节）。先推单位矩阵，再推平移。确认网格移动。

### 步骤 2——扩展到完整的 192 字节

一组一组把字段加回去（材质、蒙皮、贴图）。每次添加后重跑 `static_assert`。

### 步骤 3——只测片元字段

把一个绘制项的 `push.shadingModel` 设成卡通。其他保持 PBR——证明每次绘制独立于 UBO。

### 步骤 4——校验层检查

大小不对会触发 `VUID-vkCmdPushConstants-size-08878`。阶段标志不对：片元读到未初始化的推送。

### 步骤 5——RenderDoc

选中绘制调用 → 管线状态 → 查看推送常量。把十六进制和那个 `SceneDrawItem` 的 C++ 结构转储比一比。

### 步骤 6——透明通道

`RecordTransparent` 用同一套推送布局和 `pipelineLitTransparent`——差别只是混合状态。确认推送契约与通道无关。

## 5. 与引擎其余部分的关系

**第 2** 章使用 `push.model` 和 `push.useSkinning`。**第 3** 章读材质和 `shadingModel`。**第 4** 章放的是推送故意避开的帧数据。精灵和 UI 通道定义**不同的**推送结构（`SpriteBatch`、文字 PC）——机制相同，每个管线布局的布局不同。

大约 200 字节以下、**绘制频率**的数据，推送常量是合适的工具。

## 6. 陷阱与调试

- **GLSL/C++ 字段顺序漂移**——只在 C++ 加字段：反照率会染到金属度上，而不是颜色。
- **int 与 float 对齐**——`vec4` 之后 int 按 4 字节对齐；在 `int` 前面插 `float` 却不加填充，后面全部移位。
- **没绑布局就推送**——哪份布局收到数据是未定义的。
- **大小 192 但区间是 128**——严格设备上失败；启动时查询限制。
- **实例化路径忘了推送**——所有实例共用上一次绘制留下的推送。

## 7. 练习

1. 在推送块里加 `int debugId`——在片元着色器里按每次绘制输出成色相。
2. 拆成两个推送区间（顶点 64 B，片元 128 B）——什么时候这种复杂度值得？
3. 量 CPU 代价：1000 次绘制用推送对比动态 UBO 偏移（预期推送更便宜）。
4. 用表记录 `ModelPushConstants` 每个字段的字节偏移。
5. 把 `sizeof` 断言弄偏 4 字节——读校验错误并修好填充。

## 小结

Spark 通过顶点和片元着色器共享的 192 字节推送常量块，交付每次绘制的变换和材质数据。为两个阶段声明 `VkPushConstantRange`，从每个 `SceneDrawItem` 填写 `ModelPushConstants`，并在每次绘制之前立刻调用 `vkCmdPushConstants`。用 `static_assert` 让 C++ 和 GLSL 布局保持一致——GPU 不会原谅漂移。

---

下一章：[着色器包含与共享代码](06-shader-includes-chi.md)。
