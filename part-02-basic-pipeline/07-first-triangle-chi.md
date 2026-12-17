# 画出第一个三角形

> **跟着做的里程碑：** 你能解释用 `triangle.vert` / `triangle.frag` 做的一次最小 Vulkan 绘制——或者在 Spark 完整场景路径里认出同样的步骤。

**你将学会：**

- 当位置在顶点着色器里生成时，用零个顶点缓冲录制 `vkCmdDraw`。
- 用 `gl_VertexIndex` 画一个三点的三角形列表。
- 验证整条链：渲染通道 → 管线 → 绘制 → 提交 → 呈现。

## 1. 要解决的问题

### 如果你还没渲染过一帧三维画面

**游戏画面**不是每帧用手画出来的。计算机重复一个循环：

```text
while the game is running:
    1. Read input (keyboard, mouse)
    2. Update game state (move player, animate enemies)
    3. Build a list of "things to draw" (meshes, lights, camera)
    4. Tell the GPU to draw those things into an image
    5. Show that image on the monitor
```

第 4 步就是**渲染**。GPU 是专用处理器，靠在每个像素（以及每个顶点）上跑叫作**着色器**的小程序，每秒给成百万像素上色。

**Vulkan** 是你在 Windows、Linux 和 Android 上跟 GPU 说话的 API（应用程序编程接口）。它很显式：你创建对象、录制命令、再提交。不调用 `vkQueueSubmit`，什么都不会发生。

画角色、树或受光的 PBR 场景之前，先画**一个三角形**。三角形失败时，问题总在基础设施（设备、交换链、渲染通道、管线、同步）——不在网格加载器或材质系统。所以才有这一章。

### Vulkan 里“绘制”是什么意思

一次**绘制调用**是录进**命令缓冲**的一条指令：

```cpp
vkCmdDraw(commandBuffer, 3, 1, 0, 0);
```

这告诉 GPU：“用当前绑定的图形管线，在 **3 个顶点**上跑出图元的 **1 个实例**。”三角形列表拓扑下，3 个顶点 = 1 个三角形。

然后 GPU：

1. 每个顶点跑一次**顶点着色器**（位置 → 裁剪空间）。
2. **光栅化**这个三角形（算出哪些像素在里面）。
3. 每个被覆盖的像素跑一次**片元着色器**（输出颜色）。

你自己不调用这些着色器——绑定管线就把 SPIR-V 字节码接到硬件上。

第 2 部分的一切都汇到一次 API 调用：

```cpp
vkCmdDraw(commandBuffer, vertexCount, instanceCount, firstVertex, firstInstance);
```

在立方体、纹理和 ECS 之前，你需要**一次成功的绘制**——证明着色器、渲染通道、管线，以及第 1 部分的同步能一起工作。Spark 的 `triangle.vert` / `triangle.frag` 是能在屏幕上产出有色片元的最小程序。

你在 Spark 里也许不会单独跑一个三角形二进制——引擎很快就跳到场景着色器——但**步骤相同**，只是绑定更少。屏幕一直黑的时候，本章就是你对照调试的清单。

## 1b. 概念深入——最小绘制与 Spark 场景路径

### vkCmdDraw(3) 与 vkCmdDrawIndexed——同一套 GPU 阶段

教程三角形用 `vkCmdDraw`，位置通过 `gl_VertexIndex` 写死在顶点着色器里。Spark 的正式路径绑定真实几何，再调用 `vkCmdDrawIndexed`：

```text
Triangle bootstrap                    Spark scene path
──────────────────                    ────────────────
triangle.vert (gl_VertexIndex)        scene.vert (vertex attributes)
empty vertex input state              8-attribute interleaved layout
vkCmdDraw(3, 1, 0, 0)                 vkCmdDrawIndexed(count, 1, firstIndex, vertexOffset, 0)
empty pipeline layout                 layout + set 0 + push constants
present render pass                   HDR render pass → tonemap → present
```

两条路径都需要：处于活动状态的渲染通道、已绑定的管线、正确的同步信号量，以及一份已提交的命令缓冲。

### DrawFrame——绘制真正执行的地方

三角形只有在 `DrawFrame` 走完第 1 部分的整套外壳之后才会出现——等栅栏、获取图像、写 UBO、录制、提交、呈现：

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 488–508)
    frameSync.ResetCurrentFrameFence(device());

    WriteUniformBuffer(currentFrame);

    if (vkResetCommandBuffer(commandBuffers[imageIndex], 0) != VK_SUCCESS) {
        throw std::runtime_error("vkResetCommandBuffer failed");
    }
    RecordSceneCommandBuffer(commandBuffers[imageIndex], imageIndex, currentFrame);

    frameSync.SubmitFrame(graphicsQueue(), commandBuffers[imageIndex], imageIndex);

    const VkResult presentResult =
            frameSync.PresentFrame(presentQueue(), presentSwapchain().khr, imageIndex);
    frameSync.AdvanceFrame();
```

如果屏幕一直是交换链的清除色，问题出在 `vkCmdDraw*` **之前**——同步、渲染通道或管线绑定。

### 渲染通道内部——绑定、可选绑定、绘制

Spark 的不透明通道遵循标准顺序。第 2 部分用内置网格时，链条是：管线 → 描述符 → 顶点/索引缓冲 → 推送常量 → 索引绘制：

```cpp
// src/spark/render/scene/VulkanSceneOpaquePass.cpp (lines 90–98, 206)
    vkCmdBindPipeline(commandBuffer, VK_PIPELINE_BIND_POINT_GRAPHICS, ctx.pipelineLit);
    vkCmdBindVertexBuffers(commandBuffer, 0, 1, &ctx.meshBindings.staticVertexBuffer, &vbOffset);
    vkCmdBindIndexBuffer(commandBuffer, ctx.meshBindings.staticIndexBuffer, 0, VK_INDEX_TYPE_UINT32);
    vkCmdBindDescriptorSets(commandBuffer, VK_PIPELINE_BIND_POINT_GRAPHICS, ctx.pipelineLayout, 0, 1, &ctx.descriptorSet, 0, nullptr);
    // ... per draw: vkCmdPushConstants, then:
    vkCmdDrawIndexed(commandBuffer, range.indexCount, 1, range.firstIndex, range.vertexOffset, 0);
```

在脑子里把复杂度降到三角形：场景绘制失败时，暂时拿掉描述符和自定义网格，把基础设施隔离出来。

### 对照 Spark 文件的调试清单

| 症状 | 在 Spark 里查 |
|---------|----------------|
| 黑屏，没有校验错误 | `sceneParamsValid`、空的 `pendingScene.draws` |
| 绘制时校验报错 | 渲染通道是否活动？管线是否兼容？ |
| 颜色不对 | SPIR-V 过期——重编 `SparkShaders` |
| 闪烁 | 每飞帧 UBO 下标和栅栏等待对不上 |
| 屏幕上什么都没有，但也没报错 | 色调映射通道——场景可能画到了屏幕外的 HDR |

## 2. 核心概念

### 顶点写死在顶点着色器里

```glsl
vec2 positions[3] = vec2[]( ... );
void main() {
    gl_Position = vec4(positions[gl_VertexIndex], 0.0, 1.0);
}
```

对 `vkCmdDraw(3, ...)` 的三个顶点，`gl_VertexIndex` 是 0、1、2。不必绑定顶点缓冲——`VkPipelineVertexInputStateCreateInfo` 的绑定数量为零。

### 三角形列表拓扑

`vkCmdDraw(3, 1, 0, 0)` 用三个顶点画一个图元。输入装配必须是 `VK_PRIMITIVE_TOPOLOGY_TRIANGLE_LIST`。

### 最小管线布局

第一份引导管线：

- 没有描述符集（空的 `VkPipelineLayoutCreateInfo`）
- 没有推送常量
- 片元着色器向 `location = 0` 输出纯色

等你需要相机矩阵时再加 UBO——在看到**任何**颜色之前不要加。

### 绘制在命令缓冲里的位置

活动渲染通道内部的顺序：

```text
vkCmdBeginRenderPass
  vkCmdBindPipeline
  // optional: vkCmdBindDescriptorSets, vkCmdBindVertexBuffers
  vkCmdDraw
vkCmdEndRenderPass
```

用第 1 部分的信号量提交命令缓冲。呈现。三角形出现。

### Spark 的对应路径

Spark 的正式路径在 `VulkanSceneOpaquePass` 里对场景几何使用 `vkCmdDrawIndexed`。三角形课对应为：

| 三角形教程 | Spark 场景路径 |
|-------------------|------------------|
| `triangle.vert.spv` | `scene.vert.spv` |
| 没有顶点缓冲 | `vertexBuffer` + 索引缓冲 |
| `vkCmdDraw(3,...)` | `vkCmdDrawIndexed(indexCount,...)` |
| 空布局 | `scenePipeline.PipelineLayout()` + 描述符 |

场景绘制失败时，在脑子里降到三角形的复杂度——把管线和数据分开查。

### 入门走读：vkCmdDraw 之前需要的每一个对象

把 Vulkan 对象当成清单。一个有色三角形，按**这个顺序**创建：

| 步骤 | 对象 | 白话 | Spark / 你的引擎 |
|------|--------|---------------|---------------------|
| 1 | `VkInstance` | “你好 Vulkan，我是一个应用” | `VulkanDeviceContext::CreateInstance` |
| 2 | `VkSurfaceKHR` | 连到操作系统窗口 | GLFW 创建表面 |
| 3 | `VkPhysicalDevice` | 选一块 GPU | `SelectPhysicalDevice` |
| 4 | `VkDevice` | 那块 GPU 的逻辑句柄 | `CreateLogicalDevice` |
| 5 | `VkSwapchainKHR` | 显示器要显示的一圈图像 | `CreateSwapchainImages` |
| 6 | `VkRenderPass` | 附件说明（颜色、深度） | `VulkanPresentRenderPass` 或 HDR 通道 |
| 7 | `VkFramebuffer` | 绑到渲染通道上的实际图像 | 每张交换链图像一块 |
| 8 | `VkShaderModule` ×2 | 编译好的顶点 + 片元程序 | `triangle.vert.spv`、`triangle.frag.spv` |
| 9 | `VkPipelineLayout` | 有哪些描述符/推送常量 | 三角形用空的 |
| 10 | `VkPipeline` | 完整图形状态 + 着色器 | `vkCreateGraphicsPipelines` |
| 11 | `VkCommandPool` + 缓冲 | CPU 侧的 GPU 命令列表 | `CreateCommandPool` |
| 12 | 同步（栅栏、信号量） | 等到 GPU 做完 | `VulkanFrameSync` |

**每一帧**的顺序是：

```text
Wait until previous frame finished (fence)
  → Acquire next swapchain image (semaphore)
  → Reset + record command buffer:
        BeginRenderPass
        BindPipeline
        Draw(3 vertices)
        EndRenderPass
  → Submit command buffer to graphics queue (semaphore)
  → Present image to screen
```

第 1 部分做了步骤 1–7 和 12。本章用最小的几何完成步骤 8–11。

### gl_VertexIndex 做什么（逐行）

在 `triangle.vert` 里，Spark（以及 Vulkan 教程）往往一开始就避开顶点缓冲：

```glsl
// shaders/triangle.vert (concept)
void main() {
    vec2 positions[3] = vec2[](
        vec2(-0.5, -0.5),
        vec2( 0.5, -0.5),
        vec2( 0.0,  0.5)
    );
    gl_Position = vec4(positions[gl_VertexIndex], 0.0, 1.0);
}
```

- `vkCmdDraw(..., 3, ...)` 把顶点着色器调用 **3 次**。
- `gl_VertexIndex` 先是 `0`，再是 `1`，再是 `2`——GPU 内建。
- `gl_Position` 是**裁剪空间**里的 `vec4`。`x, y` 在 -1 和 +1 之间且 `w = 1` 时，这个点在屏幕上可见。
- 片元着色器对三角形内部的每个像素运行，并写出 `outColor`。

没有绑定 `VkBuffer`，因为位置**住在着色器里面**。网格有成千上万顶点时，第 8 章再加缓冲。

### 用一段话讲裁剪空间

顶点处理结束时，GPU 的坐标把**可见屏幕**映射到透视除法之前、从 (-1,-1,-1) 到 (+1,+1,+1) 的立方体。你现在不必理解投影矩阵——三角形教程用的位置已经在这个范围内。第 5 部分加上相机后，顶点着色器乘以 `viewProj`，把世界物体移进裁剪空间。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 用在哪里。

### 把三角形着色器留在仓库里

**概念：** 写死的顶点

**决策：** `shaders/triangle.vert` 和 `triangle.frag` 仍在 `SparkShaders` 目标里

**原因：** 移植到新硬件时可以快速回归；也是着色器工具链 bug 的最小复现。

**在 Spark 中：** `shaders/triangle.vert`、`shaders/triangle.frag`。

### 直接用 NDC 坐标

**概念：** 三角形列表拓扑

**决策：** 位置已经在裁剪空间（-1..1），`w = 1`

**原因：** 第一个像素不需要 MVP 矩阵——把 UBO 从关键路径上拿掉。

**在 Spark 中：** 三角形顶点着色器里的位置数组。

### 纯色片元着色器

**概念：** 最小管线布局

**决策：** `outColor = vec4(0.15, 0.55, 0.95, 1.0)`

**原因：** 确认片元阶段在跑；光照 bug 以后再隔离。

**在 Spark 中：** `triangle.frag`。

### 内联的渲染通道内容

**概念：** 命令缓冲顺序

**决策：** `VK_SUBPASS_CONTENTS_INLINE`——所有命令都在主缓冲里

**原因：** Spark 在 `RecordSceneCommandBuffer` 里直接录制绘制；第 2 部分不用次级缓冲。

**在 Spark 中：** `vkCmdBeginRenderPass(..., VK_SUBPASS_CONTENTS_INLINE)`。

## 4. 实现走读

按顺序做。全书都在扩展同一套迷你引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章涉及的 Spark 文件

- `shaders/triangle.vert`
- `shaders/triangle.frag`
- `src/spark/render/core/VulkanRenderer.cpp` — 命令缓冲录制（对照）
- 第 1 部分 — `VulkanFrameSync` 的提交/呈现

### 步骤 1——研读三角形着色器

仓库里已经有（第 4 章）。确认编译产物：

```bash
ls cmake-build-debug/shaders/triangle.*.spv
```

### 步骤 2——创建最小管线（你的引擎或从零开始）

与 Vulkan 教程对应的伪代码：

```cpp
// After Part I device + swapchain + render pass exist:
VkShaderModule vert = LoadSpv("triangle.vert.spv");
VkShaderModule frag = LoadSpv("triangle.frag.spv");

VkPipelineLayoutCreateInfo layoutInfo{}; // zero bindings
vkCreatePipelineLayout(device, &layoutInfo, nullptr, &pipelineLayout);

// Graphics pipeline: no vertex input, triangle list, one color attachment
vkCreateGraphicsPipelines(device, ..., &pipeline);

// Per swapchain image: allocate command buffer
```

颜色附件格式要和渲染通道一致（Spark 用 HDR，最简测试架也可以用交换链）。

### 步骤 3——录制一帧

```cpp
vkBeginCommandBuffer(cmd, &beginInfo);
vkCmdBeginRenderPass(cmd, &renderPassBegin, VK_SUBPASS_CONTENTS_INLINE);
vkCmdBindPipeline(cmd, VK_PIPELINE_BIND_POINT_GRAPHICS, pipeline);
vkCmdDraw(cmd, 3, 1, 0, 0);
vkCmdEndRenderPass(cmd);
vkEndCommandBuffer(cmd);
// Submit + Present (Part I frame sync)
```

### 步骤 4——对照 Spark 的索引绘制

场景参数为空时，不透明通道提前返回。加一个 `mesh` 为 `UnitCube` 的 `SceneDrawItem`（第 8 章）——Spark 使用：

```cpp
vkCmdDrawIndexed(commandBuffer, range.indexCount, 1, range.firstIndex, range.vertexOffset, 0);
```

同样是先绑管线再绘制，只是绘制命令不同。

### 步骤 5——黑屏调试清单

| 检查 | 问题 |
|-------|----------|
| 通道开始了吗？ | `vkCmdDraw` 上的校验 |
| 管线绑定了吗？ | 兼容的渲染通道 |
| 提交发出信号了吗？ | 栅栏完成 |
| 呈现等了 renderFinished 吗？ | 第 1 部分的信号量 |
| 三角形在裁剪体里吗？ | NDC 的 z 在 0..w |

## 5. 与引擎其余部分的关系

**第 8** 章用场景着色器的索引立方体绘制取代 `vkCmdDraw(3)`。**第 3 部分**用 `scene.vert` 取代三角形着色器，加上变换和光照。

三角形是第 1 部分 + 第 2 部分基础设施能工作的**最小证明**。

## 6. 陷阱与调试

- **在渲染通道之外绘制**——校验错误。
- **视口尺寸为零**——最小化之后；等到范围非零。
- **交换链图像用错**——清错了缓冲；核对 `imageIndex`。
- **开了剔除但绕序不对**——三角形被剔掉；调试时先关掉剔除。

## 7. 练习

1. 改 `triangle.frag` 里的三角形颜色——确认构建 + 运行循环。
2. 带偏移画两次——`firstVertex` 和 `gl_VertexIndex` 各做什么？
3. 用 RenderDoc 抓一帧——一个三角形有多少次绘制调用？
4. 列出 `vkCmdDraw` 成功之前必须存在的五个 Vulkan 对象。

## 小结

你的第一次绘制是在已开始的渲染通道里、第 1 部分同步之后，用三角形着色器、没有顶点缓冲的 `vkCmdDraw(3)`。Spark 的正式路径用索引场景绘制，骨架仍是录制—提交—呈现。先用三角形证明骨架，再去调试受光网格。

---

下一章：[索引绘制——立方体与地面](08-indexed-cube-chi.md)。
