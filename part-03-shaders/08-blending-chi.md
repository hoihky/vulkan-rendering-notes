# 混合与透明

> **跟着做的里程碑：** 你理解 `pipelineLitTransparent` 的混合因子，以及 Spark 为什么把透明绘制和不透明分开排序。

**你将学会：**

- 为标准 alpha 混合配置 `VkPipelineColorBlendAttachmentState`。
- 把混合状态和深度测试/写入策略合在一起做透明。
- 在单独的通道切片里录制透明绘制，并绑定正确的管线。

## 1. 要解决的问题

不透明渲染很直接：写颜色和深度，最近的片元赢。**透明**要求把新片元颜色和帧缓冲里已有的内容合在一起——通常是 **alpha 合成**：

```text
C_out = C_src * α + C_dst * (1 - α)
```

### 给初学者的透明

**不透明**物体挡住后面的东西——深度缓冲记住最近的表面。**透明**物体（玻璃、植被卡片、淡出效果）让你部分看穿：

```text
α = 1.0  → fully opaque (brick wall)
α = 0.5  → half see-through (dirty glass)
α = 0.0  → invisible (skip draw)
```

GPU 把新片元颜色和帧缓冲里已有的颜色**混合**：

```text
finalColor = sourceColor × α + destinationColor × (1 − α)
```

**为什么透明比不透明难：**

1. **顺序有意义**——先画远的玻璃再画近的墙，混合到的背景是错的。
2. **深度写入**——透明像素如果写深度，会错误地挡住后面的物体。
3. **单独的管线**——Spark 用 `pipelineLitTransparent`，混合开、深度写入关。

当 `SceneRenderParams::transparentSortMode` 为 `BackToFrontByDepth`（默认）时，Spark 在录制前把 `transparentDraws` **从远到近**排序。**`SceneDrawListSorter`** 用透明度、`alphaBlend` 和 glTF 透射，从合并后的刚体+蒙皮列表划分绘制——不只是 `opacity < 1`。不透明绘制用另一套稳定排序，包括 `renderQueue` 和 `drawableSort`（第 2 部分第 11 章 / 第 11 部分）。

**HDR 恢复通道（第 10 部分）：** 只要存在任何透明网格，Spark 就先拷贝不透明 HDR 颜色，让透射着色器能折射——这是进阶情况，但上面的混合规则仍然适用。

## 1b. 概念深入——scene.frag 里的 Alpha 与透明管线对

### 片元 alpha 来自推送色调、顶点颜色和纹理

透明混合使用 `scene.frag` 在光照之前算出的 alpha 通道：

```glsl
// shaders/scene.frag (lines 435–454)
vec3 base = vAlbedo * vVertexColor.rgb;
float alpha = push.albedoTint.a * vVertexColor.a;
if (vTextureLayer >= 0) {
    vec4 tex = texture(sceneTextures, vec3(sparkMapUv(0), float(layer)));
    base *= sparkSrgbToLinear(tex.rgb);
    alpha *= tex.a;
}
if (push.alphaCutoff > 0.0) {
    if (alpha < push.alphaCutoff) {
        discard;
    }
}
```

`push.albedoTint` 由 C++ 按每次绘制设置（`ModelPushConstants::albedo[3]`）。镂空植被用 `alphaCutoff > 0` 配**不透明**管线（discard，不是混合）；真正的透明用 `alphaCutoff == 0`，并路由到 `pipelineLitTransparent`。

### HDR 输出为合成保留 alpha

最终写入把 alpha 带到 HDR 目标：

```glsl
// shaders/scene.frag (lines 612–614)
vec3 color = ambient + Lo + iblSpecular + emissive;
outColor = vec4(color, alpha);
```

透明管线启用标准的直通 alpha 混合：

```text
RGB_out = src.rgb × src.a + dst.rgb × (1 − src.a)
```

因为光照在写入之前跑，半透明玻璃能得到正确的高光——预乘路径则要在着色之后再除以 alpha。

### 同一对 SPIR-V，不同的固定功能状态

`pipelineLitTransparent` 与不透明管线共享 `scene.vert.spv` 和 `scene.frag.spv`。差别只在 `VkPipelineColorBlendAttachmentState` 和 `depthWriteEnable`。推送常量和描述符相同——透明绘制单独收集，从相机从远到近排序，并在不透明工作完成后于 `RecordTransparent` 里录制。

### 透射与进阶 alpha（预告）

`main()` 末尾的 `sparkApplyTransmission` 可以为 glTF 透射扩展同时修改 `color` 和 `alpha`。那条路径期望不透明几何已经在 HDR 缓冲里（第 10 部分恢复通道）。上面的混合规则仍然适用——透射是同一份 alpha 契约的扩展，不是单独的着色器模块。

## 2. 核心概念

Vulkan 不会替你给片元排序。**混合单元**在片元着色器（以及深度测试）之后运行，因子在管线里配置。因子错了会产生暗晕、看不见的玻璃，或预乘 alpha 的 bug。

Spark 用一条专用的**受光透明管线**，和不完全透明共用同一对着色器，但打开混合、关掉深度写入。透明的 `SceneDrawItem` 被收集起来，在不透明工作之后于 `RecordTransparent` 里录制。

## 2. 核心概念

### 固定功能混合方程

对每个颜色附件，Vulkan 应用：

```text
color = (srcColor * srcColorFactor) OP (dstColor * dstColorFactor)
alpha = (srcAlpha * srcAlphaFactor) OP (dstAlpha * dstAlphaFactor)
```

Spark 的透明附件：

```cpp
transparentBlendAttachment.blendEnable = VK_TRUE;
transparentBlendAttachment.srcColorBlendFactor = VK_BLEND_FACTOR_SRC_ALPHA;
transparentBlendAttachment.dstColorBlendFactor = VK_BLEND_FACTOR_ONE_MINUS_SRC_ALPHA;
transparentBlendAttachment.colorBlendOp = VK_BLEND_OP_ADD;
transparentBlendAttachment.srcAlphaBlendFactor = VK_BLEND_FACTOR_ONE;
transparentBlendAttachment.dstAlphaBlendFactor = VK_BLEND_FACTOR_ZERO;
transparentBlendAttachment.alphaBlendOp = VK_BLEND_OP_ADD;
```

| 因子 | 在 RGB 方程里的角色 |
|--------|----------------------|
| `SRC_ALPHA` | 用片元 alpha 乘源颜色 |
| `ONE_MINUS_SRC_ALPHA` | 用 `(1 - α)` 乘目标 |

这是**直通 alpha** 混合——着色器输出里的 albedo.rgb 没有被 α 预乘。

### 颜色写入掩码

```cpp
colorWriteMask = R | G | B | A;
```

混合只影响启用的通道。目标 alpha 不用时，关掉 alpha 写入、只混合 RGB 是合法的（Spark 的 HDR 颜色格式仍可能存 alpha 供合成）。

### 混合状态住在管线里

和某些路径上的动态深度偏移不同，在 Vulkan 1.0 核心里，**混合开关和因子在创建管线时就固定**。Spark 需要 `pipelineLit` 和 `pipelineLitTransparent`——不能用一次动态调用切换 `blendEnable`（Vulkan 1.3+ 有有限扩展；Spark 保持可移植）。

### 与深度的相互作用

Spark 的透明管线：

| 阶段 | 设置 |
|-------|---------|
| 深度测试 | 开——尊重不透明遮挡 |
| 深度写入 | 关——不挡住后面的透明层 |
| 混合 | 开——标准 alpha over |

```text
Opaque pass:     depth write ON,  blend OFF
Transparent pass: depth write OFF, blend ON
```

透明的绘制顺序：**从后到前**在深度写入关闭时近似正确合成。Spark 在 `RecordTransparent` 里打包透明切片并按深度启发式排序——对相交的 alpha 网格不完美，对植被和玻璃板可以接受。

### Spark 里 alpha 的来源

每次绘制的不透明度经推送常量流动：

```cpp
push.albedo[3] = d.opacity > 0.0F ? d.opacity : 1.0F;
```

片元着色器在受光路径里用纹理 alpha × 色调 × `push.albedoTint.a`。`outColor.a` 携带供混合的不透明度。

### 预乘 alpha 与直通 alpha

| 约定 | 着色器输出 | 混合因子 |
|------------|---------------|---------------|
| 直通 | `rgb = albedo`，`a = opacity` | `SRC_ALPHA`、`ONE_MINUS_SRC_ALPHA` |
| 预乘 | `rgb = albedo * opacity`，`a = opacity` | `ONE`、`ONE_MINUS_SRC_ALPHA` |

混用约定会在镂空纹理上产生暗边。Spark 纹理在标准材质路径上是直通 alpha；镂空叶子可以在着色器里用 alpha 测试式的 `discard`（硬边），而不是真透明。

### HDR 与混合

场景通道的目标是**线性 HDR** 浮点缓冲。混合发生在线性空间——对基于物理的透明是对的。色调映射稍后运行；不要在显示伽马空间里混合。

### 不透明用单独的混合附件

不透明管线：

```cpp
colorBlendAttachment.blendEnable = VK_FALSE;
```

片元输出在深度测试通过后完全替换目标颜色。混合关闭时不需要 `ONE, ZERO` 因子。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 用在哪里。

### 第二条管线，同一对着色器

**概念：** 管线里的混合状态

**决策：** `pipelineLitTransparent` 复制创建信息，换一份混合附件

**原因：** Vulkan 1.0 要求分开的管线；避免维护两份 SPIR-V 模块。

**在 Spark 中：** 天空变体之后的第三次 `vkCreateGraphicsPipelines` 调用。

### SRC_ALPHA 的 over 混合

**概念：** 直通 alpha

**决策：** RGB 用标准 Porter-Duff “over”

**原因：** 匹配以直通 alpha PNG 制作的美术；对美术友好。

**在 Spark 中：** `VulkanScenePipeline.cpp` 里 `transparentBlendAttachment` 的因子。

### RecordTransparent 拆分

**概念：** 绘制顺序

**决策：** 先 `Record` 不透明，再用打包的绘制列表 `RecordTransparent`

**原因：** 保证不透明先填深度缓冲，透明再读它；只对透明子集做排序。

**在 Spark 中：** `VulkanSceneOpaquePass::RecordTransparent`。

### 透明关掉深度写入

**概念：** 与深度的相互作用

**决策：** 保留深度测试，关掉写入

**原因：** 标准前向透明；多层都可以贡献颜色。

**在 Spark 中：** `depthStencilTransparent`。

### Alpha 放在反照率推送 vec4 里

**概念：** Alpha 来源

**决策：** 不透明度存在 `push.albedo[3]` / `albedoTint.a`

**原因：** 复用已经为色调 RGB 推送的 vec4；片元着色器只有一个色调来源。

**在 Spark 中：** `VulkanSceneOpaquePass.cpp` 第 97–100 行。

## 4. 实现走读

### 本章涉及的 Spark 文件

- `src/spark/render/scene/VulkanScenePipeline.cpp`（混合附件）
- `src/spark/render/scene/VulkanSceneOpaquePass.cpp`（`RecordTransparent`）
- `shaders/scene.frag`（`outColor` 里的 alpha）

### 步骤 1——不透明基线

用 `pipelineLit` 画完全不透明的立方体。在 RenderDoc 里确认混合关闭。

### 步骤 2——故意用错管线

用 `pipelineLit` 画半透明材质——物体看起来不透明或是错的。换成 `pipelineLitTransparent`——能看穿。

### 步骤 3——单个透明四边形

把四边形放在相机和立方体之间。Alpha 0.5。确认能透过四边形看见立方体，四边形在立方体后面时能读到立方体的深度。

### 步骤 4——重叠的透明四边形

两个四边形深度相同、颜色不同——顺序有意义。在 `RecordTransparent` 里交换绘制顺序——观察合成变化。

### 步骤 5——预乘实验

临时对预乘的着色器输出把源颜色因子设成 `VK_BLEND_FACTOR_ONE`——和直通路径比纹理边缘的边。

### 步骤 6——HDR 余量

亮的自发光透明（火）——`outColor.rgb` 可以超过 1.0；混合仍是线性的；色调映射稍后为显示做钳制。

## 5. 与引擎其余部分的关系

**第 7** 章的深度策略和本章的混合策略成对。**第 7 部分**的粒子常常用加法混合（`ONE, ONE`）——因子不同，管线机制相同。UI 通道（第 11 部分）用自己的混合表，合成到色调映射后的交换链上。

透明是**依赖顺序**的——引擎架构必须分配排序键，或接受近似。

## 6. 陷阱与调试

- **镂空上的暗晕**——直通 alpha 纹理配了预乘混合因子（或反过来）。
- **透明看不见**——推送或纹理里 alpha 为 0；或错的管线上混合被关掉。
- **透明在自身后面消失**——深度写入仍开着。
- **Z 排序弹出**——相交三角形的排序启发式不对；只能用 OIT 或拆网格来修。
- **不透明通道开了混合**——场景看起来发白；一切都半透明。

## 7. 练习

1. 为粒子预览配置加法混合——`src = ONE`，`dst = ONE`。
2. 在不透明之前画透明——记录失败模式。
3. 在着色器调试模式里把 `outColor.a` 可视化成灰度。
4. 比较线性帧缓冲和 sRGB 帧缓冲里的 alpha 混合（为什么 HDR 浮点重要）。
5. 对 alpha 小于 0.5 的镂空实现 `discard`——它需要透明管线吗？

## 小结

Spark 在 `pipelineLitTransparent` 上用 `SRC_ALPHA` 和 `ONE_MINUS_SRC_ALPHA` 启用标准直通 alpha 混合，不透明几何则关掉混合。透明绘制关掉深度写入但保留深度测试，并在不透明通道之后、按近似的从远到近排序来录制。让美术、着色器输出和混合因子的 alpha 约定一致。

---

下一章：[调试着色器](09-shader-debug-chi.md)。
