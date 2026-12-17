# 深度测试与面剔除

> **跟着做的里程碑：** 你能解释 Spark 为什么用三条场景管线（受光、天空、透明），以及每条的深度/剔除状态有何不同。

**你将学会：**

- 在图形管线里配置深度测试、深度写入和比较操作。
- 按资源的绕序约定选择正面和剔除模式。
- 绘制项需要按物体覆盖剔除时，使用动态光栅状态。

## 1. 要解决的问题

顶点着色器写出 `gl_Position` 之后，GPU 光栅化三角形并跑片元着色器。然后**固定功能**阶段决定每个片元是否更新颜色和深度附件：

- **深度测试**——这个片元比已存储的深度更近吗？
- **深度写入**——要不要存下新的深度值？
- **面剔除**——把背向（或正向）的三角形整块丢掉。

设置错了就是经典 bug：一切看不见（剔除的绕序不对）、z-fighting（深度精度）、天空挡住几何（天空开了深度测试）、透明物体互相挡住（玻璃写了深度）。

Spark 把大部分深度/剔除策略编码在 `VulkanScenePipeline.cpp` 里：三个管线变体，再加上按绘制覆盖的**动态**剔除模式。着色器只通过 `gl_Position` 影响深度（`scene.vert` 里的天空 Z 推动）。

### 给初学者的深度缓冲

**深度缓冲**（Z 缓冲）记录每个像素离相机有多远。两个三角形盖住同一像素时，GPU 留下**更近**的那个：

```text
Pixel (100, 200):
  Triangle A depth = 0.45  ← wins, drawn
  Triangle B depth = 0.72  ← behind A, discarded
```

`VkPipelineDepthStencilStateCreateInfo` 里的设置：

| 标志 | 含义 |
|------|---------|
| `depthTestEnable` | 把新片元深度和已存储的比较 |
| `depthWriteEnable` | 片元通过测试时更新已存储深度 |
| `depthCompareOp` | 通常是 `VK_COMPARE_OP_LESS`（Vulkan 里更近 = 更小的深度） |

**不透明网格：** 测试开、写入开——建立正确遮挡。
**透明玻璃：** 测试开、写入关——能看见后面的物体，但不会挡住它们。
**天空：** 测试关，或特殊的 Z 技巧——无限远的壳。

### 给初学者的面剔除

三角形有两面。**背面剔除**跳过背对相机的三角形——闭合网格大约省一半片元工作。

```text
Camera sees front face (CCW winding in Spark) → draw
Camera sees back face → cull (skip entirely)
```

导入的模型绕序相反时，网格看起来**内外颠倒**或**完全看不见**——在导入时修绕序（第 6 部分），或临时翻转 `frontFace` / `cullMode` 来确认诊断。

## 1b. 概念深入——gl_Position、天空深度与管线变体

### scene.vert 如何写出与深度相关的裁剪坐标

普通网格的裁剪输出是标准透视变换：

```glsl
// shaders/scene.vert (lines 105–111)
vec4 clip = ubo.viewProj * vec4(worldPos, 1.0);
if (push.skyMode != 0) {
    float zw = max(clip.w, 1e-5);
    gl_Position = vec4(clip.x, clip.y, zw * (1.0 - 1e-4), zw);
} else {
    gl_Position = clip;
}
```

GPU 透视除法之后，片元深度来自 `gl_Position.z / gl_Position.w`。Spark 在 `scene.frag` 里**不**写 `gl_FragDepth`——深度策略完全是固定功能管线状态，加上顶点侧的这次天空推动。

### 为什么天空需要裁剪空间技巧

天空绘制使用 `push.skyMode != 0`，以及一条关掉深度测试的专用管线。Z 推动把 NDC 深度推向 **1.0**（Vulkan 远平面），这样如果混合通道意外打开了深度测试，天空像素仍会输给前景几何。再加上 `pipelineSky`（`depthTestEnable = FALSE`），穹顶就渲染成无限远的背景。

不透明和透明管线用 `VK_COMPARE_OP_LESS` 重新打开深度测试，差别只在 `depthWriteEnable`——透明保持测试开、写入关，这样玻璃不会挡住后面的绘制。

### 推送常量在录制时选择管线分支

`VulkanSceneOpaquePass` 在绑定之前按绘制项标志切换管线：

| 绘制种类 | 管线 | 深度测试 | 深度写入 | 说明 |
|-----------|----------|------------|-------------|-------|
| 不透明网格 | `pipelineLit` | 开 | 开 | 默认前向路径 |
| 天空 | `pipelineSky` | 关 | 关 | 顶点 Z 技巧活动 |
| 透明 | `pipelineLitTransparent` | 开 | 关 | 从远到近排序 |

`push.skyMode` 必须和绑定的管线一致——绑着受光管线却 `skyMode != 0`，天空片元仍会提前退出，但深度状态是错的。

### 剔除与着色器绕序

面剔除**不是**在 GLSL 里决定的。Spark 默认 `VK_CULL_MODE_BACK_BIT` 配 `VK_FRONT_FACE_CLOCKWISE`，以匹配索引重排之后的 glTF 导入。剔除把网格藏起来时，先在 RenderDoc 里核对绕序（三角形顺序），再去改 `scene.vert`——着色器修不了反了的索引缓冲。

## 2. 核心概念

### 深度缓冲回顾

HDR 场景通道挂一张**深度图像**，清除成 `1.0`（Vulkan 里的远平面）。每个片元在透视除法之后算出 `[0, 1]` 里的深度值（除非改了深度范围）。

```text
Fragment depth  vs  Depth buffer at (x,y)
        │
        ▼
   Compare op (LESS, LEQUAL, ...)
        │
   pass → optional depth write → color blend
   fail → discard fragment
```

Spark 对不透明网格的默认值：

| 字段 | 值 | 含义 |
|-------|-------|---------|
| `depthTestEnable` | `TRUE` | 与缓冲比较 |
| `depthWriteEnable` | `TRUE` | 通过时更新缓冲 |
| `depthCompareOp` | `LESS` | 更近者赢（更小的 Z） |

### Spark 的三条场景管线

| 管线 | 深度测试 | 深度写入 | 剔除 | 混合 |
|----------|------------|-------------|------|-------|
| `pipelineLit` | 开 | 开 | BACK | 关 |
| `pipelineSky` | 关 | 关 | NONE | 关 |
| `pipelineLitTransparent` | 开 | 关 | BACK | 开（alpha） |

```cpp
// Opaque
depthStencil.depthTestEnable = VK_TRUE;
depthStencil.depthWriteEnable = VK_TRUE;
depthStencil.depthCompareOp = VK_COMPARE_OP_LESS;

// Sky
depthStencilSky.depthTestEnable = VK_FALSE;
depthStencilSky.depthWriteEnable = VK_FALSE;

// Transparent
depthStencilTransparent = depthStencil;
depthStencilTransparent.depthWriteEnable = VK_FALSE;
```

透明绘制读深度（被不透明遮挡），但不写——后面的透明像素仍可以盖在前面的上面着色（排序限制仍在；真正的顺序无关透明是进阶话题）。

### 面剔除与绕序

```cpp
rasterizer.cullMode = VK_CULL_MODE_BACK_BIT;
rasterizer.frontFace = VK_FRONT_FACE_CLOCKWISE;
```

`frontFace = CLOCKWISE` 时，Vulkan 剔除在屏幕空间里顶点呈**顺时针**的三角形。glTF 资源常常以逆时针导出，配 `frontFace = COUNTER_CLOCKWISE`。

| 症状 | 可能的修法 |
|---------|------------|
| 空心网格（能看见内部） | 剔除太狠 |
| 网格看不见 | 剔的是正面而不是背面，或绕序不对 |
| 只有法线反了 | 修绕序，不是剔除 |

天空用 `CULL_MODE_NONE`——你在穹顶里面；从内部看两面都可能可见。

### 动态剔除与正面

Spark 启用动态状态：

```cpp
dynamicStatesList.PushBack(VK_DYNAMIC_STATE_CULL_MODE);
dynamicStatesList.PushBack(VK_DYNAMIC_STATE_FRONT_FACE);
```

`VulkanSceneApplyRasterState` 按 `SceneDrawItem` 标志，每次绘制调用 `vkCmdSetCullMode` / `vkCmdSetFrontFace`——双面材质不必另建管线就能跳过背面剔除。

### 着色器侧的深度：天空裁剪 Z

即使天空管线关掉了深度测试，顶点着色器仍设置：

```glsl
gl_Position = vec4(clip.x, clip.y, zw * (1.0 - 1e-4), zw);
```

如果天空将来和开着深度的管线共用，这会把天空留在远平面。片元着色器不写 `gl_FragDepth`。

### 深度格式与精度

深度附件格式（通常是 `D32_SFLOAT` 或 `D24_UNORM_S8_UINT`）影响大户外场景的 z-fighting。Spark 的阴影和场景通道在创建渲染通道时选择格式（第 2 部分）。**对数深度**和**反向 Z** 是全引擎的策略决定——Spark 基线用经典的 LESS，远平面清除成 1.0。

### 模板（Spark 默认关）

三条管线都是 `stencilTestEnable = VK_FALSE`。模板遮罩出现在以后的 UI 或特效里——不在场景不透明通道。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 用在哪里。

### 管线变体，不是着色器变体

**概念：** Spark 的三条场景管线

**决策：** 不透明、天空、透明各一条 `VkPipeline`——同一对 SPIR-V 模块

**原因：** 深度/混合/光栅固定状态对每条管线不可变；比动态开关深度更便宜（深度开关并不是到处都能动态）。

**在 Spark 中：** `VulkanScenePipeline::CreateGraphicsPipeline` 三次 `vkCreateGraphicsPipelines` 调用。

### LESS 比较，清除成 1.0

**概念：** 深度缓冲回顾

**决策：** 标准前向深度；Spark 基线没有反向 Z

**原因：** 对读者心智模型更简单；配合默认投影矩阵就能工作。

**在 Spark 中：** 渲染通道把深度清成 `1.0f`；`VK_COMPARE_OP_LESS`。

### 透明：测试开，写入关

**概念：** 透明管线

**决策：** 读深度做遮挡，从不写入

**原因：** 标准 alpha 混合通道；避免在重叠玻璃上把深度打出洞。

**在 Spark 中：** `depthStencilTransparent`。

### 每次绘制的动态剔除

**概念：** 动态剔除与正面

**决策：** 管线默认背面剔除；双面时用命令关掉

**原因：** 避免每个材质标志都把管线数量翻倍。

**在 Spark 中：** 不透明通道录制里的 `VulkanSceneApplyRasterState`。

### 天空：无深度，无剔除

**概念：** 天空管线

**决策：** `SceneDrawItem::skyMode != None` 时绑定专用管线

**原因：** 内部天空穹顶；深度测试会和无穷远处的场景几何打架。

**在 Spark 中：** `VulkanSceneOpaquePass` 大约第 62–72 行的管线切换。

## 4. 实现走读

### 本章涉及的 Spark 文件

- `src/spark/render/scene/VulkanScenePipeline.cpp`（深度、光栅、混合）
- `src/spark/render/scene/VulkanSceneOpaquePass.cpp`（管线绑定顺序）
- `src/spark/render/scene/VulkanSceneRaster.cpp`（动态剔除）
- `shaders/scene.vert`（天空 `gl_Position` 技巧）

### 步骤 1——确认深度清除

渲染通道开始时把深度清成 `1.0`。RenderDoc → 纹理查看器 → 清除之后的深度附件应该是白的（远）。

### 步骤 2——只有不透明

绑定 `pipelineLit`。画立方体。旋转——背面被剔除，正面可见。临时把 `cullMode = NONE`——能看见背面。

### 步骤 3——翻转 frontFace

在 `CLOCKWISE` 和 `COUNTER_CLOCKWISE` 之间切换。某一种设置会让网格消失——你找到了资源的绕序。

### 步骤 4——透明通道

在不透明物体上画半透明四边形。深度写入开（错的）时，第二层透明会失败。修法：`pipelineLitTransparent`。

### 步骤 5——天空通道

用 `pipelineSky` 绑定天空网格。在 RenderDoc 管线状态里确认深度测试关闭。旋转相机——更近的几何应盖住天空。

### 步骤 6——Z-fighting 实验

放两个共面四边形。观察闪烁。缓解：轻微偏移、不同材质，或多边形偏移（`VkPipelineRasterizationStateCreateInfo::depthBias*`——Spark 在阴影通道里有选择地使用）。

## 5. 与引擎其余部分的关系

**第 8** 章讲 `pipelineLitTransparent` 上的 alpha 混合。**第 5 部分**的阴影通道用只写深度的渲染，比较操作不同，用来做偏移。**第 2 部分**定义了拥有深度图像的渲染通道附件。

深度和剔除是**管线状态**——改它们需要新的 `VkPipeline` 或动态命令，不必重编着色器（`gl_Position` 除外）。

## 6. 陷阱与调试

- **一切看不见**——九成是绕序/剔除；重写着色器之前先修 `frontFace`。
- **天空盖住世界**——天空管线仍在写深度，或画在不透明之后却没关掉深度测试。
- **透明排序不对**——关掉深度写入有帮助，但不会给片元排序；大约按从远到近排绘制。
- **UI 和场景深度打架**——UI 通道通常关掉深度，或用单独通道保证画在最上面。
- **动态状态没写进管线创建**——没有 `VK_DYNAMIC_STATE_CULL_MODE` 就 `vkCmdSetCullMode` → 校验错误。

## 7. 练习

1. 用 `CULL_MODE_FRONT` 画同一个网格——拍下内外颠倒的结果。
2. 在透明管线上打开深度写入——描述重叠四边形上的伪影。
3. 记录一帧里每次绘制绑定的是哪条管线（受光/天空/透明）。
4. 画出透视矩阵下 NDC Z 对眼空间 Z——为什么精度堆在远平面附近。
5. 为阴影通道预览加上 `VK_DYNAMIC_STATE_DEPTH_BIAS`（第 5 部分预告）。

## 小结

Spark 的不透明网格使用 LESS 深度测试，读也写，背面剔除，正面为顺时针。天空关掉深度和剔除；透明保留深度测试但关掉深度写入，并打开 alpha 混合。每次绘制的剔除覆盖用动态状态。管线设置要和资源绕序、渲染通道清除值协调。

---

下一章：[混合与透明](08-blending-chi.md)。
