# 混合与深度状态

> **跟着做的里程碑：** 粒子以加法发光，尊重深度遮挡，并且不写入深度。

**你将学到：**

- 在 Vulkan 里为粒子辉光配置加法混合。
- 说明透明公告板为什么开深度测试、关深度写入。
- 对照粒子管线状态和不透明场景光照管线。

## 1. 我们要解决的问题

混合模式错了，火看起来像脏兮兮的 alpha 裁切卡片。深度设置错了，粒子会穿墙，或者挡住世界。粒子特效需要 **加法 HDR 混合**，并且 **测深度、不写深度**。

跟着做：读 `VulkanParticlePass.cpp` 里 `CreateGraphicsPipeline` 的混合与深度结构，在有遮挡物的场景里验证（ParticleDemo 的参考立方体）。

## 1b. 概念深挖——CreateGraphicsPipeline 里的管线状态

### 加法颜色混合（Afire 的精确取值）

```cpp
// src/afire/render/sprites2d/VulkanParticlePass.cpp (lines 271–279)
blendAtt.colorWriteMask = VK_COLOR_COMPONENT_R_BIT | VK_COLOR_COMPONENT_G_BIT | VK_COLOR_COMPONENT_B_BIT;
blendAtt.blendEnable = VK_TRUE;
blendAtt.srcColorBlendFactor = VK_BLEND_FACTOR_SRC_ALPHA;
blendAtt.dstColorBlendFactor = VK_BLEND_FACTOR_ONE;
blendAtt.colorBlendOp = VK_BLEND_OP_ADD;
blendAtt.srcAlphaBlendFactor = VK_BLEND_FACTOR_ONE;
blendAtt.dstAlphaBlendFactor = VK_BLEND_FACTOR_ZERO;
```

公式：`out.rgb = src.rgb * src.a + dst.rgb`。亮粒子在 HDR 缓冲里累加——火花重叠处更亮。不写 alpha 通道（`colorWriteMask` 里没有 `A` 位）。

### 开深度测试，关深度写入

```cpp
// lines 265–269
ds.depthTestEnable = VK_TRUE;
ds.depthWriteEnable = VK_FALSE;
ds.depthCompareOp = VK_COMPARE_OP_LESS;
```

粒子尊重场景深度缓冲（被墙和 ParticleDemo 参考立方体挡住），但自己不改深度。后面的透明绘制和精灵不受影响；粒子按绘制顺序隐式排序（一批画完，不做逐粒子排序）。

### 与不透明场景光照管线对照

| 状态 | 不透明光照 | 粒子通道 |
|-------|------------|---------------|
| 混合 | 关 | 加法（srcAlpha, ONE） |
| 深度写入 | 开 | 关 |
| 剔除模式 | 背面 | NONE（公告板没有一致的朝向） |
| 推送常量 | 模型、材质、蒙皮 | 无 |

## 2. 核心概念

### 加法颜色混合

| 因子 | 取值 | 效果 |
|--------|-------|--------|
| `srcColorBlendFactor` | `VK_BLEND_FACTOR_SRC_ALPHA` | 用片元 alpha 缩放粒子颜色 |
| `dstColorBlendFactor` | `VK_BLEND_FACTOR_ONE` | 加进已有的 HDR 缓冲 |
| `colorBlendOp` | `VK_BLEND_OP_ADD` | 累加辉光 |

结果：`out = src.rgb * src.a + dst.rgb`。重叠处变亮、不会把背景压暗，适合预乘友好的辉光。

### 测深度，不写深度

| 设置 | 粒子通道 | 不透明光照通道 |
|---------|---------------|-----------------|
| `depthTestEnable` | TRUE | TRUE |
| `depthWriteEnable` | **FALSE** | TRUE |
| `depthCompareOp` | LESS | LESS |

粒子尊重场景深度（藏在墙后），但不踩掉后面通道要用的深度。透明和加法效果的常规做法。

### 不剔除面

`VK_CULL_MODE_NONE`：摄像机进入四边形所在平面时，公告板两面都可见。公告板随视角变化；按顺时针或逆时针剔除，穿过平面时会突然消失一半。

### HDR 附件

管线瞄准和场景光照绘制同一条 HDR 渲染通道。加法能量在线性空间累加，之后色调映射再压缩高光。

### Alpha 通道写掩码

Afire 只写 RGB（`colorWriteMask` 不含 alpha 位）。离屏 HDR 目标不关心交换链 alpha。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 在哪里用它。

### SRC_ALPHA、ONE

**概念：** 加法颜色混合

**决定：** 不用标准的盖在上面（`SRC_ALPHA`，`ONE_MINUS_SRC_ALPHA`）

**原因：** 火和魔法读起来应是自发光；盖在上面会变暗，看起来像烟雾卡片。

**Afire 中：** `CreateGraphicsPipeline` 的 `blendAtt`

### LESS 比较，depthWriteEnable 为 FALSE

**概念：** 测深度，不写深度

**决定：** 读深度，永不写

**原因：** 粒子藏在几何体后面，但彼此的深度顺序并不完美。加法特效可以接受。

**Afire 中：** `VkPipelineDepthStencilStateCreateInfo` 的 `ds`

### CULL_MODE_NONE

**概念：** 不剔除面

**决定：** 只在粒子管线上关闭剔除

**原因：** 公告板四边形对齐摄像机；剔除模式错了，一半粒子会消失。

**Afire 中：** `CreateGraphicsPipeline` 里的 `rast.cullMode`

### 创建管线时绑定 hdrRenderPass

**概念：** HDR 附件

**决定：** `particlePass.CreateGraphicsPipeline(device, hdrTonemapPass.HdrRenderPass())`

**原因：** 色调映射通道稍后压缩累加的辉光；粒子必须写入线性 HDR 颜色。

**Afire 中：** `VulkanRenderer.cpp` 初始化

## 4. 实现走读

### 本章涉及的 Afire 文件

- `src/afire/render/sprites2d/VulkanParticlePass.cpp`

### 步骤 1——读深度模板状态

```cpp
// src/afire/render/sprites2d/VulkanParticlePass.cpp
    VkPipelineDepthStencilStateCreateInfo ds{};
    ds.sType = VK_STRUCTURE_TYPE_PIPELINE_DEPTH_STENCIL_STATE_CREATE_INFO;
    ds.depthTestEnable = VK_TRUE;
    ds.depthWriteEnable = VK_FALSE;
    ds.depthCompareOp = VK_COMPARE_OP_LESS;
```

### 步骤 2——读混合附件状态

```cpp
    VkPipelineColorBlendAttachmentState blendAtt{};
    blendAtt.colorWriteMask = VK_COLOR_COMPONENT_R_BIT | VK_COLOR_COMPONENT_G_BIT | VK_COLOR_COMPONENT_B_BIT;
    blendAtt.blendEnable = VK_TRUE;
    blendAtt.srcColorBlendFactor = VK_BLEND_FACTOR_SRC_ALPHA;
    blendAtt.dstColorBlendFactor = VK_BLEND_FACTOR_ONE;
    blendAtt.colorBlendOp = VK_BLEND_OP_ADD;
    blendAtt.srcAlphaBlendFactor = VK_BLEND_FACTOR_ONE;
    blendAtt.dstAlphaBlendFactor = VK_BLEND_FACTOR_ZERO;
    blendAtt.alphaBlendOp = VK_BLEND_OP_ADD;
```

### 步骤 3——读光栅化剔除模式

```cpp
    VkPipelineRasterizationStateCreateInfo rast{};
    rast.polygonMode = VK_POLYGON_MODE_FILL;
    rast.cullMode = VK_CULL_MODE_NONE;
    rast.frontFace = VK_FRONT_FACE_COUNTER_CLOCKWISE;
```

### 步骤 4——对照场景不透明管线

| 状态 | `pipelineLit` | `pipeline`（粒子） |
|-------|---------------|-------------------------|
| 深度写入 | 开 | 关 |
| 混合 | 关（不透明） | 加法 |
| 剔除 | 背面 | 无 |

### 步骤 5——目视测试：遮挡

把发射器放在 ParticleDemo 的 `UnitCube` 后面。立方体挡住视线时，粒子应被挡住。

### 步骤 6——目视测试：重叠辉光

两个发射器叠在同一位置。色调映射裁切之前，重叠处的 HDR 值会加得更亮。

## 5. 与引擎其余部分如何衔接

**粒子着色器**输出适合混合的、带 alpha 的 RGB。**帧图**在不透明网格之后画粒子，深度缓冲才反映世界。**HDR 色调映射**（第 10 部分）压缩累加的粒子能量。**第七部分**的不透明通道写入粒子要测试的深度。

## 6. 陷阱与调试

- **深度写入打开**——粒子污染深度；后面的透明网格排序出错。
- **ONE、ONE 混合**——到处过曝加倍；`SRC_ALPHA` 会按粒子 alpha 缩放。
- **没有深度测试**——火穿墙。
- **先色调映射再画粒子**——最终图像里没有辉光；粒子必须在 HDR 子通道里、色调映射之前。

## 7. 练习

1. 关掉 `depthTestEnable`，截一张粒子穿地板的图。
2. 改成标准 alpha 混合（`SRC_ALPHA`，`ONE_MINUS_SRC_ALPHA`），对比火的外观和加法。
3. 在 RenderDoc 里检查粒子管线的颜色混合附件状态。
4. 打开粒子管线的深度写入，描述地平面上的排序瑕疵。
5. 列出 Afire 里粒子和精灵混合状态的三处差别。

## 小结

粒子管线用加法 `SRC_ALPHA` / `ONE` 混合，深度比较为 `LESS` 且不写深度，也不剔除。这是为被场景几何遮挡的 HDR 辉光调的。

---

下一章：[帧图顺序](07-frame-graph-chi.md)。
