# 场景通道里的地形

> **跟着做的里程碑：** TerrainDemo 的户外镜头里能看到阴影、地平线雾，以及色调映射后的 HDR 太阳。

**你会学到：**

- 地形走标准受光不透明管线，使用 Custom 网格槽。
- 给高度场套平铺 UV 和 MaterialComponent 的 PBR 贴图。
- 把地形接进 CSM 阴影、雾、SSAO 和 HDR 色调映射。

## 1. 要解决的问题

地形不是另一套渲染子系统。它是 **大块不透明几何**，和任何带材质、带阴影标志的网格一样提交。户外演示把地形和第九篇的 CSM、第十篇的雾 / SSAO / 色调映射，以及第七篇的材质放在一起。

里程碑：TerrainDemo 截图里，山丘上有阴影，地平线有雾，坡面上是色调映射后的 HDR 太阳。

## 1b. 概念深挖 — 大块不透明网格，整条后处理栈

### 没有 TerrainRenderer，走标准受光不透明路径

地形不是单独的渲染子系统。提交时把它打成 `SceneDrawItem`：`mesh = Custom`，带材质 push 常量，阴影标志打开。之后和 glTF 道具一样进 `VulkanSceneOpaquePass` 和受光管线：

```text
shadow passes (CSM) → HDR begin → opaque lit draws (terrain here)
  → transparent → 2D composite → particles → HDR end
  → SSAO? → tonemap → screenUi
```

用 RenderDoc 抓 TerrainDemo：地形绘制的目标是 RGBA16F，深度写入打开。户外观感要等整条后处理链跑完再判断，不要单看原始 HDR。

### CSM、雾、SSAO 和色调映射都不需要地形变体

第九篇的级联阴影调制坡面上的太阳。第十篇的雾（在 `scene.frag` 里前向计算）把远处山丘溶进地平线颜色，和第七篇的天空对齐。SSAO 压暗接地处。朝阳坡面的线性值会超过 1.0，色调映射再压回显示范围。

### 高度场 UV 上的平铺 MaterialComponent

生成器设置 `v.texCoord = { x / uvRepeat, z / uvRepeat }`。通过 `MaterialComponent` 指定草地 ORM，法线贴图会在山坡上露出切线细节。陡崖可能把 UV 拉变形；三平面映射是 Spark 基线之外的正式扩展。

## 2. 核心概念

### 没有专门的地形渲染器

地形是一块 **很大的自定义不透明网格**。它使用 `VulkanSceneOpaquePass`、受光管线、场景 UBO、材质 push 常量和纹理数组，和任何 `MeshComponent` 绘制一样。没有 `TerrainRenderer` 单例。提交把地形打进 `SceneDrawItem`，`mesh = Custom`，阴影标志打开。

这样户外场景留在第五到第九篇你已经调通过的 **同一条代码路径** 上。基线草地会收到 CSM 阴影、簇光源（若打开）、雾，以及第十篇后处理链里的 SSAO，不需要地形专用着色器变体。

### 接入 HDR 场景通道

`RecordSceneCommandBuffer` 里的录制顺序：

```text
shadow passes → HDR begin → opaque (terrain here) → transparent → 2D composite → particles → HDR end
```

地形和其他不透明网格一样写入 **线性 HDR 辐射亮度** 和 **深度**。用 RenderDoc 抓 TerrainDemo，地形绘制出现在 RGBA16F 目标上的不透明受光通道里，深度写入打开。色调映射在后面；户外观感要等整条后处理链跑完再判断。

朝阳坡面的线性值会超过 1.0，色调映射再压给显示。这里写下的地形深度，是 SSAO 接触和混合场景里精灵深度测试的权威来源。

### 坡面上的平铺材质

生成器的平面 UV 随世界 XZ 缩放：

```cpp
v.texCoord = { x / uvRepeat, z / uvRepeat };
```

**MaterialComponent** 打开法线贴图后，坡面会显示第七篇 ORM 流程里的切线空间细节。陡崖可能沿世界竖直轴把 UV 拉长；正式项目的悬崖可以考虑悬崖混合材质或三平面扩展（Spark 基线之外）。

TerrainDemo 加载一张泥土纹理，经 `MaterialComponent` 赋上去。生成器本身不设金属度或粗糙度。

### 和 CSM 阴影的关系

大户外世界需要调好 **级联分割**（第九篇）：近级联覆盖相机脚下的地面细节，远级联覆盖地平线。地形默认绘制标志既 **投射** 也 **接收** 阴影。地上的道具有接触阴影，山丘会把影子投进山谷。

地面看起来漂着，就查地形绘制项上的 **接收阴影** 标志，并确认方向光阴影通道录在 HDR 不透明之前。程序化山丘上的自阴影痤疮，应调方向光的法线偏移，而不是改地形代码。

### 雾与 SSAO 接触

第十篇的 **雾** 把远处地形淡向地平线颜色，雾色和天空对齐，户外镜头才接得上。**SSAO** 压暗贴在地形上的物体根部缝隙。在 TerrainDemo 参数里切换 `ssaoEnabled`，对比道具接地处。

SSAO 从 HDR 飞行中采样场景深度。接触变暗要出现，不透明通道里的地形深度必须写对。材质看起来不对时，先关掉雾和 SSAO，单独调反照率。

### 和第十一篇的 2.5D 混合

精灵和瓦片地图（第十一篇）以更高的渲染层装饰户外场景。绘制顺序是通道级的（HDR 2D 在不透明地形之后），再加上精灵排序键。透视地形上叠正交 2D，需要故意定好深度和排序策略。

`composite2D` 里的精灵画在不透明地形 **之后**，并做深度测试。精灵锚点 Y 和从高度场采样的物理地面高度一致时，角色视觉上就能顺着山坡走。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 里的落点。

### SceneMeshSlot::Custom 的不透明绘制

**概念：** 没有专门的地形渲染器

**决策：** 用 SceneMeshSlot::Custom 做不透明绘制

**原因：** 只维护一条受光管线，网格上的改进会自动惠及地形。

**在 Spark 里：** SceneSubmit 里带 Custom 槽的刚体网格路径。

### sceneOpaquePass.Record

**概念：** 接入 HDR 场景通道

**决策：** sceneOpaquePass.Record

**原因：** 地形和道具排在同一次不透明排序里，深度遮挡正确。

**在 Spark 里：** `VulkanRenderer.cpp` 第 269–300 行。

### 地形实体上的 MaterialComponent

**概念：** 坡面上的平铺材质

**决策：** 地形实体上挂 MaterialComponent

**原因：** 着色和高度生成拆开，换生物群落不用重建拓扑。

**在 Spark 里：** TerrainDemo 的材质设置。

### 默认投射/接收阴影标志

**概念：** 和 CSM 阴影的关系

**决策：** 默认打开投射/接收阴影标志

**原因：** 户外接地需要地形接收阴影，标志由提交写到 SceneDrawItem 上。

**在 Spark 里：** SceneSubmitDetail 里第九篇的阴影标志。

### SceneRenderParams 的后处理开关

**概念：** 雾与 SSAO 接触

**决策：** 用 SceneRenderParams 的后处理开关

**原因：** 和 ThreeDDemo 同一条 SSAO/雾路径，户外接入由参数驱动。

**在 Spark 里：** TerrainDemo 和其他户外演示一样打开 SSAO 和雾。

### 不透明之后单独的 composite2D

**概念：** 和第十一篇的 2.5D 混合

**决策：** 不透明之后单独做 composite2D

**原因：** 通道边界清楚，地形不会混进精灵实例化路径。

**在 Spark 里：** `VulkanRenderer.cpp` 第 303–327 行。

## 4. 实现走读

按顺序做。整本书都在扩展同一套小引擎；Spark 是可以编译、运行、对照 diff 的参考实现。

### 本章涉及的 Spark 文件

- `include/spark/demo/TerrainDemo.hpp`
- `src/spark/scene/SceneSubmit.cpp`
- `src/spark/render/core/VulkanRenderer.cpp`

### 步骤 1 — 抓 TerrainDemo 的不透明通道

地形在 HDR 不透明通道里。

*不透明录制*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 269–300)
    vkCmdBeginRenderPass(commandBuffer, &renderPassBeginInfo, VK_SUBPASS_CONTENTS_INLINE);

    if (frameIndex < sceneDescriptors.DescriptorSetCount()) {
        const VulkanCustomMeshPool::Bindings customMesh = customMeshPool.GetBindings();
        const VulkanSceneOpaqueRecordContext opaqueCtx{
                .scene = &pendingScene,
                .sceneParamsValid = sceneParamsValid,
                .frameIndex = frameIndex,
                .extent = presentSwapchain().extent,
                .pipelineLit = scenePipeline.PipelineLit(),
                .pipelineSky = scenePipeline.PipelineSky(),
                .pipelineLitTransparent = scenePipeline.PipelineLitTransparent(),
                .pipelineLayout = scenePipeline.PipelineLayout(),
                .descriptorSet = sceneDescriptors.DescriptorSet(frameIndex),
                .meshBindings =
                        {
                                .staticVertexBuffer = vertexBuffer,
                                .staticIndexBuffer = indexBuffer,
                                .customVertexBuffer = customMesh.vertexBuffer,
                                .customIndexBuffer = customMesh.indexBuffer,
                                .cubeIndexCount = cubeIndexCount,
                                .planeIndexCount = planeIndexCount,
                                .planeFirstIndex = planeFirstIndex,
                                .cubeVertexOffset = cubeVertexOffset,
                                .planeVertexOffset = planeVertexOffset,
                                .customDrawPacked = &customDrawPacked,
                        },
                .skinSsboMapped = &sceneDescriptors.SkinSsboMapped(),
                .maxSkinJoints = VulkanSceneDescriptors::kMaxSkinJoints,
        };
        sceneOpaquePass.Record(commandBuffer, opaqueCtx);
        sceneOpaquePass.RecordTransparent(commandBuffer, opaqueCtx, customDrawPackedTransparent);
```

### 步骤 2 — 核对地面接收阴影

网格阴影落在地形上，道具应投到山丘上。

### 步骤 3 — 调雾和天空地平线

雾色对齐第十篇的天空渐变。

### 步骤 4 — 开关 SSAO

道具根部在地形上的接触变暗。

### 步骤 5 — 套上 ORM 草地材质

经 MaterialComponent 在坡面上用法线贴图。

### 步骤 6 — 检查 HDR 余量

色调映射之前，朝阳坡面的峰值高于 1.0 线性。

### 步骤 7 — 截一张集成镜头

阴影、雾、SSAO、色调映射同时在。

### 步骤 8 — 里程碑：户外 HDR 镜头

完整的户外一帧。

## 5. 和引擎其余部分怎么接上

第九篇的 CSM、第十篇的雾 / SSAO / 色调映射、第七篇的材质，在 TerrainDemo 上汇合。第十一篇的精灵和瓦片地图可以在更高层叠混合场景。第 4 章的 **视锥剔除** 降低大细分下屏幕外地形的绘制开销。

**帧图提醒：** 模拟和组件更新发生在 `OnUpdate`；快照填充发生在 `OnRender` 或专门的提交阶段；GPU 工作在 `PresentFrame`。第十一篇和第十二篇都不会从玩法代码里新增 Vulkan 调用，只是往快照上加数组，并在 `VulkanRenderer` 里增加录制槽。每增加一种绘制，都对照第十篇的 HDR 顺序：世界内容进 HDR 子通道，屏幕 UI 放在色调映射之后。

地形画在不透明 HDR 里，早于第十一篇的 composite2D。户外验收应抓一帧，阴影、雾、SSAO 和色调映射全部打开。单独开关功能，会把地平线和物体根部的接缝藏起来。

## 6. 坑与调试

- **地形不接收阴影** — 道具视觉上会飘着，打开接收标志。
- **大范围上只有一块 UV** — 草地被拉长，调 `worldUnitsPerTextureRepeat`。
- **色调映射之前就评判观感** — 户外曝光活在后处理链里。
- **笔刷之后跳过法线重算** — 坡面着色会错，直到 RegenerateMesh。
- **CSM 分割太粗** — 近处地面阴影发糊，调级联，不要改材质。

**调试流程：** 画面不对时，用 RenderDoc 抓一帧，列出 (1) 通道名、(2) 附件格式、(3) 绑定的管线、(4) 一次失败绘制的 push / SSBO 字节。拿同一份 Demo 的 Spark 抓帧对照。校验错误带 VUID，去 Khronos 规范里搜。CPU 侧先打快照数组长度（`sprites`、`tilemaps`、`draws`），经常能在进 GPU 调试之前发现提交是空的。

## 7. 练习

1. 截 TerrainDemo，对比 SSAO 开和关。
2. 给陡坡套带法线贴图的材质。
3. 量地形上相机处和 200 米外的阴影级联索引。
4. 看 RenderDoc 通道列表，从阴影数到色调映射的事件数。
5. 确认地形用的是 `scene.vert` / `scene.frag`，没有分叉出地形着色器。

## 小结

地形作为自定义不透明网格，走标准光照和后处理。Spark 在 TerrainDemo 上集成户外效果：阴影、雾、SSAO、色调映射，没有单独的地形渲染器。

---

下一章：[视锥剔除](04-frustum-cull-chi.md)。
