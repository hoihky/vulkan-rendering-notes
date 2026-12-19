# 图形管线基础

> **跟着做的里程碑：** 你能列出 `VkGraphicsPipelineCreateInfo` 里的固定功能和可编程阶段，并找到 Afire 创建场景管线的位置。

**你将学会：**

- 把着色器阶段、顶点输入、光栅化和混合状态组装成一个管线对象。
- 解释 Vulkan 里管线为什么在创建时就烘焙好。
- 让顶点属性与网格布局以及 GLSL 的 `location` 限定符对齐。

## 1. 要解决的问题

在 OpenGL 里，你用零散的调用在两次绘制之间改着色器和状态。在 Vulkan 里，大部分**图形状态在 `VkPipeline` 对象里是不可变的**，对象事先创建好。一次绘制是：

```text
bind pipeline → bind descriptors → bind vertex buffers → vkCmdDraw*
```

本章走一遍 Afire 塞进 `VulkanScenePipeline::CreateGraphicsPipeline` 的内容——第 7 章最小三角形管线会用同一套结构。

### 什么是图形管线？（完全入门）

用日常的话说，**图形管线**是 GPU 对每次绘制调用遵循的一份**配方**。配方包括：

- **跑哪些程序**（顶点着色器、片元着色器）
- **怎么读顶点数据**（步长、属性 location）
- **三角形怎么装配**（三角形列表、条带等）
- **是否剔除背面**
- **是否开启深度测试**
- **颜色是否与帧缓冲里已有的内容混合**
- **输出必须匹配哪种渲染通道格式**

在 OpenGL（更老的 API）里，你用成百上千次零散函数调用改这份配方。在 **Vulkan** 里，几乎整份配方冻进一个对象：`VkPipeline`。想要不同的混合模式，就创建**第二条管线**——没有全局的“打开混合”开关可拨。

```text
Analogy: OpenGL = cooking with adjustable knobs on the stove
         Vulkan   = pre-printed recipe cards; swap the whole card to change the dish
```

Afire 为同一对着色器做了三张配方卡：

| 管线 | 何时使用 | 关键差别 |
|----------|-----------|----------------|
| `pipelineLit` | 不透明网格 | 深度写入开，混合关 |
| `pipelineSky` | 天空穹顶 | 深度写入关，不剔除 |
| `pipelineLitTransparent` | 玻璃、植被 | 深度写入关，alpha 混合开 |

### GPU 管线阶段（简化）

本书你只写**顶点**和**片元**着色器。硬件仍会在它们之间跑固定阶段：

```text
[Vertex shader]     ← you write this (move vertices, pass UVs)
       ↓
[Clip / perspective] ← fixed function (hardware)
       ↓
[Rasterization]      ← fixed function (triangle → pixels)
       ↓
[Fragment shader]   ← you write this (color, lighting, textures)
       ↓
[Depth test / blend] ← configured in VkPipeline, not in GLSL
       ↓
[Framebuffer color attachment]
```

**顶点着色器**每个顶点跑一次。**片元着色器**每个像素大约跑一次（GPU 会优化）。在 Afire 的前向渲染器里，光照和贴图发生在片元着色器。

### 为什么管线在渲染通道之后创建

编译管线时，Vulkan 需要知道**颜色附件的格式**（例如 HDR 的 `R16G16B16A16_SFLOAT`，交换链的 `B8G8R8A8_UNORM`）。这个格式来自**渲染通道**定义。

Afire 的受光网格画进**屏幕外的 HDR 缓冲**，不直接画进窗口。因此：

```text
Create HDR render pass  →  Create scene pipelines compatible with HDR pass
Create present pass     →  Create tonemap/UI pipelines compatible with swapchain
```

如果管线对着错误的渲染通道创建，`vkCreateGraphicsPipelines` 可能成功，但第一次绘制时校验层会叫。

## 1b. 概念深入——VulkanScenePipeline 内部

### 一对 SPIR-V，三个管线对象

Afire 不为每种材质建一条管线。同一对 `scene.vert.spv` / `scene.frag.spv` 模块喂给三个 `VkPipeline` 句柄，差别只在光栅化、深度和混合状态：

| 管线 | 深度写入 | 剔除 | 混合 | 用途 |
|----------|-------------|------|-------|----------|
| `pipelineLit` | 开 | BACK | 关 | 不透明网格 |
| `pipelineSky` | 关 | NONE | 关 | 无限远天空壳 |
| `pipelineLitTransparent` | 关 | BACK | alpha | 玻璃、淡出 |

```cpp
// src/afire/render/scene/VulkanScenePipeline.cpp (lines 228–247)
    if (vkCreateGraphicsPipelines(device, VK_NULL_HANDLE, 1, &pipelineCreateInfo, nullptr, &pipelineLit) !=
            VK_SUCCESS) {
        throw std::runtime_error("VulkanScenePipeline: vkCreateGraphicsPipelines failed");
    }

    pipelineCreateInfo.pDepthStencilState = &depthStencilSky;
    pipelineCreateInfo.pRasterizationState = &rasterizerSky;
    if (vkCreateGraphicsPipelines(device, VK_NULL_HANDLE, 1, &pipelineCreateInfo, nullptr, &pipelineSky) !=
            VK_SUCCESS) {
        throw std::runtime_error("VulkanScenePipeline: vkCreateGraphicsPipelines (sky) failed");
    }

    pipelineCreateInfo.pDepthStencilState = &depthStencilTransparent;
    pipelineCreateInfo.pColorBlendState = &transparentColorBlending;
    if (vkCreateGraphicsPipelines(
                device, VK_NULL_HANDLE, 1, &pipelineCreateInfo, nullptr, &pipelineLitTransparent) !=
            VK_SUCCESS) {
        throw std::runtime_error("VulkanScenePipeline: vkCreateGraphicsPipelines (transparent) failed");
    }
```

每次绘制的变化（模型矩阵、反照率、纹理层）来自**推送常量**，不是重新绑定管线。

### 顶点输入——八个属性，一个绑定

管线描述 GPU 如何读取每个交错顶点。每个 `location` 必须与 `scene.vert` 里的 `layout(location = N)` 一致：

```cpp
// src/afire/render/scene/VulkanScenePipeline.cpp (lines 71–86)
    using VL = VulkanSceneVertexLayout;
    VkVertexInputBindingDescription binding{};
    binding.binding = 0;
    binding.stride = VL::kStrideBytes;
    binding.inputRate = VK_VERTEX_INPUT_RATE_VERTEX;

    VkVertexInputAttributeDescription attrs[8]{};
    attrs[0].binding = 0;
    attrs[0].location = 0;
    attrs[0].format = VK_FORMAT_R32G32B32_SFLOAT;
    attrs[0].offset = sizeof(float) * VL::kOffPosition;
    attrs[1].binding = 0;
    attrs[1].location = 1;
    attrs[1].format = VK_FORMAT_R32G32B32_SFLOAT;
    attrs[1].offset = sizeof(float) * VL::kOffNormal;
```

第 2 部分的演示用位置、法线和 UV；刚体网格的关节/权重槽保持为零。

### 管线布局——描述符集 0 + ModelPushConstants

在 `vkCreateGraphicsPipelines` 之前，Afire 创建一个布局，引用场景描述符集布局，以及大小为 `ModelPushConstants` 的推送常量区间：

```cpp
// src/afire/render/scene/VulkanScenePipeline.cpp (lines 197–225)
    VkPushConstantRange pushConstantRange{};
    pushConstantRange.stageFlags = VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT;
    pushConstantRange.offset = 0;
    pushConstantRange.size = sizeof(VulkanSceneOpaquePass::ModelPushConstants);

    VkPipelineLayoutCreateInfo pipelineLayoutCreateInfo{};
    pipelineLayoutCreateInfo.setLayoutCount = 1;
    pipelineLayoutCreateInfo.pSetLayouts = &sceneDescriptorSetLayout;
    pipelineLayoutCreateInfo.pushConstantRangeCount = 1;
    pipelineLayoutCreateInfo.pPushConstantRanges = &pushConstantRange;
    // ...
    pipelineCreateInfo.layout = pipelineLayout;
    pipelineCreateInfo.renderPass = hdrRenderPass;
    pipelineCreateInfo.subpass = 0;
```

HDR 渲染通道句柄是必需的——Vulkan 在创建管线时校验附件格式是否兼容。

### VulkanRenderer 里的引导顺序

描述符、渲染通道和着色器模块就绪之前，管线不能存在：

```text
CreatePersistentSceneResources()
  → sceneDescriptors.CreateSetLayout + uniform buffers
  → CreateSceneGeometry()           (static VB/IB)
RecreateSwapchain()
  → hdrTonemapPass.CreateHdrRenderPass()
  → scenePipeline.CreateGraphicsPipeline(device, hdrRenderPass, layout, shaders)
```

缩放只触发 `RecreateSwapchain`——格式不变时，持久资源（布局、静态几何）保留下来。

## 2. 核心概念

### 可编程阶段

| 阶段 | 着色器 | Afire 文件 |
|-------|--------|------------|
| 顶点 | `VK_SHADER_STAGE_VERTEX_BIT` | `scene.vert.spv` |
| 片元 | `VK_SHADER_STAGE_FRAGMENT_BIT` | `scene.frag.spv` |

可选阶段（几何、细分、网格）在 Afire 的前向路径里不用。每个阶段是一个 `VkShaderModule` 加上入口点名（`"main"`）。

### 顶点输入状态

`VkPipelineVertexInputStateCreateInfo` 描述：

- **绑定**——步长，以及按顶点还是按实例推进
- **属性**——`location`、`format`、在每个顶点里的偏移

Afire 的受光网格布局用**一个绑定**，步长来自 `VulkanSceneVertexLayout::kStrideBytes`，六个属性（位置、法线、UV、切线、关节索引、权重）。

C++ 交错数据和着色器 `layout(location = N)` 对不上，会得到校验错误或垃圾顶点。

### 顶点布局：C++ 内存如何变成着色器输入

Afire 里每个网格顶点在内存里是一段连续的浮点。GPU 不懂 C++ 结构体——你必须用 `VkVertexInputBindingDescription` 和 `VkVertexInputAttributeDescription` 描述布局。

Afire 的场景网格用**一个绑定**（绑定下标 0），步长为 `VulkanSceneVertexLayout::kStrideBytes`：

```cpp
// src/afire/render/scene/VulkanScenePipeline.cpp (lines 71–110)
    using VL = VulkanSceneVertexLayout;
    VkVertexInputBindingDescription binding{};
    binding.binding = 0;
    binding.stride = VL::kStrideBytes;           // bytes between consecutive vertices
    binding.inputRate = VK_VERTEX_INPUT_RATE_VERTEX;  // advance per vertex, not per instance

    VkVertexInputAttributeDescription attrs[8]{};
    attrs[0].location = 0;  // matches layout(location = 0) in scene.vert
    attrs[0].format = VK_FORMAT_R32G32B32_SFLOAT;
    attrs[0].offset = sizeof(float) * VL::kOffPosition;
    attrs[2].location = 2;  // UV
    attrs[2].format = VK_FORMAT_R32G32_SFLOAT;
    attrs[2].offset = sizeof(float) * VL::kOffTexCoord0;
    // ... normal, tangent, joints, weights, texCoord1, color
```

**调试时怎么读这张表：**

| 字段 | 含义 |
|-------|---------|
| `location` | 必须匹配 GLSL 的 `layout(location = N)` |
| `format` | 读多少个浮点/整数（`R32G32B32_SFLOAT` = 3 个浮点） |
| `offset` | 从顶点结构起点算起的字节偏移 |
| `binding` | 哪条顶点缓冲流（Afire 只用 0） |

绘制时你绑定一个 `VkBuffer`，并告诉 Vulkan“绑定 0 从偏移 0 开始”。管线的顶点输入状态告诉 GPU 如何把每 80 字节（或任何步长）的一块解释成位置、法线、UV 等。

**常见入门错误：** C++ 的 `sizeof(Vertex)` 因为填充和对不上 `stride`。Afire 把偏移集中在 `VulkanSceneVertexLayout`，让管线创建、网格上传和 glTF 导入达成一致。

### 逐步：在 Afire 里创建 pipelineLit

窗口缩放后 `RecreateSwapchain` 运行时，Afire 调用 `VulkanScenePipeline::CreateGraphicsPipeline`。函数按这个顺序做：

1. **从磁盘加载 SPIR-V**（`scene.vert.spv`、`scene.frag.spv`）。
2. **创建着色器模块**（`vkCreateShaderModule`）。
3. **描述顶点输入**（8 个属性，一个绑定）。
4. **把输入装配设为** `TRIANGLE_LIST`。
5. **启用动态视口/剪裁**（录制时再设实际视口）。
6. **配置光栅化**——填充模式、背面剔除、逆时针正面。
7. **配置深度**——不透明：测试开、写入开。
8. **配置混合**——不透明（`pipelineLit`）为关。
9. **创建管线布局**——描述符集 0 + `ModelPushConstants` 的推送常量区间。
10. **带着 `hdrRenderPass` 句柄调用 `vkCreateGraphicsPipelines`**。
11. **用不同的深度/混合重复步骤 7–8**，得到天空和透明管线。

步骤 9–10 解释了为什么即使着色器编译成功，描述符还没存在（第 2 部分第 6 章）也不能绘制。

### 从零搭建 Vulkan 渲染器管线

Afire 不会在启动时创建一个“巨型管线”。`VulkanRenderer` 构造函数里的**引导序列**展示了每个引擎都必须遵守的依赖顺序：

```text
VulkanDeviceContext (instance → surface → device → queues)
  → CreateCommandPool
  → CreatePersistentSceneResources (descriptors, static meshes, shadow resources)
  → RecreateSwapchain (swapchain images, HDR render pass, ALL graphics pipelines)
  → frameSync.Create (fences + semaphores)
```

构造函数把这写得很明确：

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 43–54)
VulkanRenderer::VulkanRenderer(Window& inAppWindow) : deviceContext(inAppWindow), boundWindow(&inAppWindow) {
    shaderLoader.SetDevice(device());

    CreateCommandPool();
    CreatePersistentSceneResources();
    RecreateSwapchain();
    frameSync.Create(device());
    // ...
}
```

**为什么这个顺序重要：**

| 步骤 | 依赖 | 创建什么 |
|------|------------|---------|
| `VulkanDeviceContext` | GLFW 窗口 | `VkInstance`、`VkDevice`、队列 |
| `CreatePersistentSceneResources` | 逻辑设备 | 描述符布局、统一缓冲、静态立方体/平面几何 |
| `RecreateSwapchain` | 表面 + 设备 | 交换链、**HDR 渲染通道**、场景/精灵/粒子管线 |
| `frameSync` | 设备 | 每飞帧栅栏、获取/呈现信号量 |

在知道**渲染通道句柄**和**附件格式**之前，不能创建图形管线。Afire 的场景管线对准 `hdrTonemapPass.HdrRenderPass()`——不是交换链呈现通道。所以管线创建住在 `RecreateSwapchain` 里，不在构造函数的第一行。

在 `RecreateSwapchain` 内部，Afire 从一对着色器（`scene.vert` / `scene.frag`）创建**三条**场景管线：

```text
pipelineLit           — depth write ON,  blend OFF  (opaque meshes)
pipelineSky           — depth write OFF, cull NONE   (infinite sky shell)
pipelineLitTransparent — depth write OFF, alpha blend ON (glass, fade)
```

三条共用一个 `VkPipelineLayout`（描述符集 0 + `ModelPushConstants` 推送区间）。每次绘制的变化来自推送常量——金属度、纹理层、着色模型——除非这次绘制是天空或透明，否则不必重新绑定管线。

从零做自己的引擎时，复制这层划分：

1. **设备引导**——隔离在 `DeviceContext` 类里（Afire：`VulkanDeviceContext`）。
2. **依赖交换链的资源**——隔离在 `RecreateSwapchain`，缩放时只重建必须变的部分。
3. **管线三件套**——一对 SPIR-V 做出不透明 / 天空 / 透明；避免每种材质 N 条管线。
4. **录制通道**——网格绘制委托给 `VulkanSceneOpaquePass::Record`，让 `VulkanRenderer` 保持编排者角色。

### 输入装配

`topology`——网格用 `VK_PRIMITIVE_TOPOLOGY_TRIANGLE_LIST`。`primitiveRestartEnable`——标准索引三角形为 false。

### 视口与剪裁

Vulkan 允许动态视口/剪裁（Afire 在 `VulkanSceneOpaquePass::Record` 里设置）。启用动态状态时，创建管线时的固定视口是可选的。

### 光栅化

| 字段 | Afire 的典型值 | 效果 |
|-------|---------------------|--------|
| `polygonMode` | `FILL` | 实心三角形 |
| `cullMode` | `BACK` | 剔除背面 |
| `frontFace` | `COUNTER_CLOCKWISE` | 绕序 |

双面材质在单独的管线变体里关掉剔除（`pipelineLit` 与双面绘制）。

### 深度与混合

- 不透明通道：**深度测试** `LESS`，深度写入开
- 不透明**混合**关；单独的 `pipelineLitTransparent` 打开 alpha 混合

### 管线布局

`VkPipelineLayout` 列出描述符集布局和推送常量区间。场景绘制用**集合 0**（UBO、纹理、灯光）和**推送常量**传递每次绘制的 `model` 矩阵——图形管线引用布局句柄，所以布局要先创建。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 用在哪里。

### VulkanScenePipeline 拥有模块和管线

**概念：** 不可变的管线状态

**决策：** 一个类加载 SPIR-V、创建模块、构建受光/天空/透明管线

**原因：** 销毁顺序是模块 → 管线 → 布局。创建放在一起，重载着色器时不会漏掉 `VkShaderModule`。

**在 Afire 中：** `VulkanScenePipeline::CreateGraphicsPipeline` / `DestroyGraphicsPipeline`。

### 多条管线，一个布局

**概念：** 深度与混合

**决策：** `pipelineLit`、`pipelineLitTransparent`、`pipelineSky` 共用 `pipelineLayout`

**原因：** 描述符绑定相同；差别只是混合和深度写入。布局对象更少，要调试的描述符集兼容规则也更少。

**在 Afire 中：** `VulkanScenePipeline.cpp`——三次 `vkCreateGraphicsPipelines` 调用。

### 顶点布局放在专门的头文件

**概念：** 顶点输入状态

**决策：** `VulkanSceneVertexLayout` 集中步长和属性偏移

**原因：** `CreateSceneGeometry`、自定义网格上传和管线创建都读同一组常量——单一事实来源。

**在 Afire 中：** `include/afire/render/scene/VulkanSceneVertexLayout.hpp`。

### 管线绑在 HDR 渲染通道上

**概念：** 管线兼容性

**决策：** 把 `hdrRenderPass` 句柄传给 `vkCreateGraphicsPipelines`

**原因：** Vulkan 在创建管线时校验附件格式和采样数。

**在 Afire 中：** `VulkanScenePipeline::CreateGraphicsPipeline(device, hdrRenderPass, ...)`。

## 4. 实现走读

按顺序做。全书都在扩展同一套迷你引擎；Afire 是你可以编译、运行、对照差异的参考实现。

### 本章涉及的 Afire 文件

- `include/afire/render/scene/VulkanScenePipeline.hpp`
- `src/afire/render/scene/VulkanScenePipeline.cpp`
- `include/afire/render/scene/VulkanSceneVertexLayout.hpp`

### 步骤 1——加载着色器模块

```cpp
// src/afire/render/scene/VulkanScenePipeline.cpp (lines 52–67)
    const Array<char> vertCode = shaders.ReadSpvFile("scene.vert.spv");
    const Array<char> fragCode = shaders.ReadSpvFile("scene.frag.spv");
    vertModule = shaders.CreateShaderModule(vertCode);
    fragModule = shaders.CreateShaderModule(fragCode);

    VkPipelineShaderStageCreateInfo vertShaderStage{};
    vertShaderStage.sType = VK_STRUCTURE_TYPE_PIPELINE_SHADER_STAGE_CREATE_INFO;
    vertShaderStage.stage = VK_SHADER_STAGE_VERTEX_BIT;
    vertShaderStage.module = vertModule;
    vertShaderStage.pName = "main";

    VkPipelineShaderStageCreateInfo fragShaderStage{};
    fragShaderStage.stage = VK_SHADER_STAGE_FRAGMENT_BIT;
    fragShaderStage.module = fragModule;
    fragShaderStage.pName = "main";
```

第 4 章讲 SPIR-V 加载的细节；这里关注模块如何插进管线。

### 步骤 2——顶点输入描述

```cpp
// VulkanScenePipeline.cpp (lines 71–76, abbreviated)
    using VL = VulkanSceneVertexLayout;
    VkVertexInputBindingDescription binding{};
    binding.binding = 0;
    binding.stride = VL::kStrideBytes;
    binding.inputRate = VK_VERTEX_INPUT_RATE_VERTEX;

    VkVertexInputAttributeDescription attrs[6]{};
    attrs[0].location = 0;  // position
    attrs[0].format = VK_FORMAT_R32G32B32_SFLOAT;
    // ... normal, UV, tangent, joints, weights
```

属性对不上时，对照 `scene.vert` 的输入 location。

### 步骤 3——固定功能状态块

创建调用串起来的是：

```text
VkGraphicsPipelineCreateInfo
  ├── stages[2]
  ├── pVertexInputState
  ├── pInputAssemblyState
  ├── pViewportState (or dynamic)
  ├── pRasterizationState
  ├── pMultisampleState
  ├── pDepthStencilState
  ├── pColorBlendState
  ├── layout (pipelineLayout)
  └── renderPass (hdrRenderPass)
```

精确的 `VkPipelineDepthStencilStateCreateInfo` 读 Afire 的文件——不透明：深度测试开、写入开。

### 步骤 4——绘制前绑定管线

```cpp
// VulkanSceneOpaquePass.cpp
    vkCmdBindPipeline(commandBuffer, VK_PIPELINE_BIND_POINT_GRAPHICS, ctx.pipelineLit);
```

通道中途改着色器或混合状态，要绑定**另一个管线对象**，不是一个松散的 uniform。

### 步骤 5——做一份最小管线清单

给你的三角形（第 7 章）：

1. 来自 `triangle.vert.spv` / `triangle.frag.spv` 的着色器模块
2. 空的顶点输入（位置用 `gl_VertexIndex` 写在着色器里）
3. 三角形列表拓扑
4. 单个颜色附件格式与渲染通道匹配
5. 管线布局一开始**没有**描述符

## 5. 与引擎其余部分的关系

**第 4** 章把着色器字节送进模块创建。**第 5** 章提供与顶点输入状态匹配的顶点缓冲。**第 6** 章把描述符集布局加进 `pipelineLayout`。

**第 3 部分**编辑 `scene.vert` / `scene.frag`——每次改动都要重编 SPIR-V，并重建引用这些模块的管线。

## 6. 陷阱与调试

- **管线的渲染通道不匹配**——创建失败，或绘制时校验报错；通道变了就要重建管线。
- **正面绕序错了**——网格看起来内外颠倒；翻转剔除模式或索引顺序。
- **顶点步长错了**——几何“炸开”；把 `kStrideBytes` 和交错顶点的 sizeof 比一比。
- **忘了管线布局的推送常量区间**——`vkCmdPushConstants` 校验错误。

## 7. 练习

1. 列出 `VkGraphicsPipelineCreateInfo` 的五个字段，以及每个填错会坏什么。
2. `VulkanScenePipeline` 为不透明、透明和天空创建多少个 `VkPipeline` 对象？
3. 为什么 `pipelineLayout` 必须比 `VkPipeline` 活得更久？
4. 比较 `triangle.vert`（没有顶点输入）和 `scene.vert`（六个属性）。

## 小结

一条 Vulkan 图形管线把着色器阶段和固定功能状态捆在一起，对准某个渲染通道。Afire 的场景管线加载 `scene.vert` / `scene.frag`，描述交错顶点布局，并为不透明和透明混合创建分开的管线。先绑管线，再绑描述符，再绑缓冲，然后绘制。

---

下一章：[SPIR-V 着色器加载](04-spirv-loading-chi.md)。
