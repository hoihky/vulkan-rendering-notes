# 流式加载路线图

> **跟着做的里程碑：** 设计笔记里写好分块 / LOD 方案，并记下 TerrainDemo 的基线性能数字。

**你会学到：**

- 勾勒大地形的 clipmap 或分块流式架构。
- 找出 LOD 缝合、异步加载和物理对齐的接入点。
- 把 TerrainDemo 留成不流式的教学和回归基线。

## 1. 要解决的问题

单块 **TerrainMeshGenerator** 做演示够用；要发布的开放世界需要 **流式** 高度瓦片、LOD 环带和异步 IO。这一章画出正式扩展路径，学习引擎里不必做完整实现。

里程碑：写好分块 / LOD 方案，并从 TerrainDemo 记下基线顶点数和 RegenerateMesh 耗时。

## 1b. 概念深挖 — 从单块到流式设计

### TerrainDemo 是不流式的回归基线

Afire 只带一块 `TerrainMeshGenerator`，够第九到第十二篇做集成。内存和顶点成本随细分的平方增长；一张 2048² 的网格是一次绘制里的数百万三角形。开放世界把 XZ 划成 **固定大小的块**，每块有自己的高度数组和绘制项：

```text
Per chunk (production extension):
  heightSamples[] for cell resolution
  MeshHandle / Custom slot registration
  disk path (optional compressed R16)
  lastUsed frame for LRU eviction
```

先在 TerrainDemo 里把单块的笔刷、重建和剔除做熟，再做 clipmap。流式加载会把调试面积翻倍。

### LOD 环带需要裙边几何

离散分块 LOD（近处 128²，远处 32² 顶点）和 GPU clipmap 环带都需要 **裙边索引**，或在边顶点数量对不上的地方加竖直条带。没有裙边，T 型接缝会在环带边界漏阳光。加载半径和卸载半径之间留滞回，避免在格子边界上来回抖动。

### 异步 IO 离开玩法线程

工作线程解码高度瓦片 → 主线程把网格登记进 Custom 池 → 下一帧 GPU 看到新的绘制项。物理碰撞体必须和流进来的高度对齐。相机离出生点很远时重定世界原点，避免大坐标下的浮点抖动。

## 2. 核心概念

### 单块与开放世界

Afire 的 **TerrainDemo** 是一块 **TerrainMeshGenerator**，够用来学第九到第十二篇的集成。要发布的开放世界没法把整片大陆的全分辨率高度场都放在内存里。**流式加载** 在内存预算内加载玩家附近的高度 **瓦片**，卸掉远处的。

单块的内存和顶点成本随细分的平方增长。一张 2048² 网格是一次绘制里的数百万三角形。开放世界把 XZ 划成 **固定大小的块**，每块有独立的高度数组和绘制项。第 1 章的生成器代码按块跑，设置共享，世界原点偏移不同。

这一章是 **路线图**：先在纸上设计，并用 TerrainDemo 量出基线性能，再实现 clipmap 或分块 IO。先掌握单块的笔刷、重建和剔除；流式加载会把调试面积翻倍。

### 分块网格的世界划分

把世界 XZ 切成固定大小的格子（例如 **256 m × 256 m**）。每个格子拥有：

```text
heightSamples[] for cell resolution
MeshHandle or Custom mesh slot registration
disk file path (optional compressed R16)
lastUsed frame for LRU eviction
```

每帧更新相机所在格子；在 **加载半径** 内补上缺失的邻居；超出 **卸载半径** 的格子卸掉（用滞回：卸载半径大于加载半径，避免抖动）。

世界坐标用 XZ 上的向下取整映射到 **块索引**。加载半径为 2 时，5×5 环里最多 25 块活跃补丁。相邻块共享裙边几何或缝合边索引，用来藏住 T 型接缝裂缝。块原点放在角上还是中心，会影响浮点精度。相机离出生点很远时重定世界原点，是开放世界的常规做法。

### LOD 环带与 clipmap

**几何 clipmap**（GPU Gems 地形一章）把同心网格中心放在相机 XZ 上，**近处细分高，远处细分低**。另一种做法是按格子距离做离散分块 LOD：近处 128²，中间 64²，远处 32² 顶点。

**LOD 缝合** 需要 **裙边几何**，或在边顶点数量对不上的地方加竖直条带。没有裙边，**T 型接缝裂缝** 会在环带边界漏阳光。相邻格子 LOD 不同时，在网格构建器里给裙边索引留预算。

LOD 切换时如果不做几何变形，会出现跳变。更进一步的实现会随时间混合高度。Clipmap 的环形缓冲每帧平移，对飞行模拟很强；分块 LOD 环对 RPG 尺度的世界更简单。

### 异步 IO 与主线程

在 **工作线程** 上解码高度瓦片（第十六篇的异步模式）；网格就绪后由主线程登记，**`PresentFrame` 里不卡**。`SceneManager::BeginLoadSceneAsync` 演示了异步场景加载，Afire 可以按这个模式扩展到地形瓦片。

工作线程返回字节缓冲；主线程解析并调用 `RegenerateMesh`，这样 Vulkan 提交保持线程安全。在途加载限制在队列深度 2–3，避免相机传送时内存尖峰。加载失败应留下挡住路的碰撞，或一块平坦的占位块。没有玩法处理时，不能出现能走过去的洞。

主线程不能读写到一半的高度缓冲。解码完成后用就绪标志，或做一次不可变交换。

### 物理对齐

**碰撞高度场** 必须和玩家 **附近** 的视觉 LOD 一致。玩法允许的话，远处碰撞可以简化。第十四篇的 3D 物理高度场形状，应采样角色脚下已加载的最高分辨率格子。

玩家从尚未加载的块里掉下去，是经典的流式 bug。碰撞体要比视觉卸载半径 **多留一格**，或者在流边界挡住移动。碰撞高度场若和渲染用同一份高度数组，并在格点之间做双线性采样，脚底滑动就来自两边不一致。

大世界坐标会丢掉浮点精度。周期性移动原点时，物理根和渲染根必须一起动。

### 来自 TerrainDemo 的基线性能

设计流式加载之前，先从当前生成器记下：

```text
vertexCount = GridVertexCountX × GridVertexCountZ
triangleCount ≈ 2 × (subdivX × subdivZ)
RegenerateMesh ms per brush stroke
Opaque draw GPU ms with SSAO/shadows
```

用 **TerrainMeshGenerator::HeightSampleCount** 和网格辅助函数做预算。单块已经超帧预算时，流式 LOD 是必须的。设计评审之前记下基线：不透明通道毫秒、阴影通道毫秒、可见可绘制比例。数字能把范围讨论锚住。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 里的落点。

### 把 TerrainDemo 留成教学基线

**概念：** 单块与开放世界

**决策：** 把 TerrainDemo 留成教学基线

**原因：** 流式加载在开关后面开发时，不流式路径仍是回归目标。

**在 Afire 里：** `include/afire/demo/TerrainDemo.hpp`。

### 固定的世界格子尺寸

**概念：** 分块网格的世界划分

**决策：** 固定的世界格子尺寸

**原因：** 内存可预期：峰值加载量 = (2×loadRadius+1)² 个格子 × 每个高度的字节数。

**在 Afire 里：** 路线图扩展，基线 Afire 不要求实现。

### 业界 clipmap 参考

**概念：** LOD 环带与 clipmap

**决策：** 以业界 clipmap 为参考

**原因：** 同心网格以相机 XZ 为中心，是成熟的户外引擎模式。

**在 Afire 里：** GPU Gems 地形 clipmap 一章（参考阅读）。

### 第十六篇的工作线程解码

**概念：** 异步 IO 与主线程

**决策：** 用第十六篇的工作线程解码

**原因：** 地形瓦片加载配对现有的异步资源基础设施。

**在 Afire 里：** `SceneManager` 的异步加载模式。

### 近场全分辨率碰撞体

**概念：** 物理对齐

**决策：** 近场用全分辨率碰撞体

**原因：** 玩法真相只和最高 LOD 环对齐，远处简化可以接受。

**在 Afire 里：** 第十四篇加上 PhysicsWorld3D 高度场时。

### 用 GridVertexCount 辅助函数做预算

**概念：** 来自 TerrainDemo 的基线性能

**决策：** 用 GridVertexCount 辅助函数做预算

**原因：** 设计块尺寸之前，先量化顶点数和三角形数。

**在 Afire 里：** `TerrainMeshGenerator.cpp` 第 58–70 行。

## 4. 实现走读

按顺序做。整本书都在扩展同一套小引擎；Afire 是可以编译、运行、对照 diff 的参考实现。

### 本章涉及的 Afire 文件

- `include/afire/demo/TerrainDemo.hpp`
- `src/afire/scene/TerrainMeshGenerator.cpp`
- `include/afire/scene/TerrainGeneratorSettings.hpp`

### 步骤 1 — 量当前地形成本

网格顶点计数辅助函数。

*预算辅助函数*

```cpp
// src/afire/scene/TerrainMeshGenerator.cpp (lines 58–70)
std::int32_t TerrainMeshGenerator::GridVertexCountX(const TerrainGeneratorSettings& settings) noexcept {
    return (std::max)(std::int32_t{2}, settings.subdivX) + 1;
}

std::int32_t TerrainMeshGenerator::GridVertexCountZ(const TerrainGeneratorSettings& settings) noexcept {
    return (std::max)(std::int32_t{2}, settings.subdivZ) + 1;
}

std::size_t TerrainMeshGenerator::HeightSampleCount(const TerrainGeneratorSettings& settings) noexcept {
    const std::int32_t nx = GridVertexCountX(settings);
    const std::int32_t nz = GridVertexCountZ(settings);
    return static_cast<std::size_t>(nx) * static_cast<std::size_t>(nz);
}
```

### 步骤 2 — 给 RegenerateMesh 计时

在演示细分下分析笔刷重建的毫秒数。

### 步骤 3 — 在纸上设计分块网格

为一个 4×4 公里的世界定格子尺寸和加载半径。

### 步骤 4 — 相机格子跟踪规格

带滞回间隔的加载/卸载伪代码。

### 步骤 5 — 裙边索引方案

在环带边界防止 LOD 裂缝。

### 步骤 6 — 异步 IO 接入点

工作线程解码，主线程上传网格。

### 步骤 7 — 演示路径保持简单

单块 TerrainDemo 基线放在 `enableTerrainStreaming` 开关后面。

### 步骤 8 — 里程碑：写好的流式方案

分块 LOD 方案写进文档，并附上性能数字。

## 5. 和引擎其余部分怎么接上

第十六篇的异步资源提供工作线程解码。第十三篇的场景格式可以引用地形瓦片文件路径。第九篇的 CSM 按可见块应用。第 4 章的 **视锥剔除** 减少每个已加载块的工作。

**帧图提醒：** 模拟和组件更新发生在 `OnUpdate`；快照填充发生在 `OnRender` 或专门的提交阶段；GPU 工作在 `PresentFrame`。第十一篇和第十二篇都不会从玩法代码里新增 Vulkan 调用，只是往快照上加数组，并在 `VulkanRenderer` 里增加录制槽。每增加一种绘制，都对照第十篇的 HDR 顺序：世界内容进 HDR 子通道，屏幕 UI 放在色调映射之后。

流式加载扩展的是 TerrainComponent 的 `RegenerateMesh` 和视锥剔除，不是换一套渲染器。第十一篇的瓦片地图已经分块，地形分块可以借那套心智模型。

## 6. 坑与调试

- **单块还没通就做流式** — 同时调试两套系统。
- **LOD 没有裙边就出现裂缝** — 户外阳光下环带边界有可见接缝。
- **物理和渲染对不上** — 玩家从尚未加载的块碰撞体里掉下去。
- **在主线程上加载** — `PresentFrame` 卡顿；解码放到线程外。
- **卸载半径等于加载半径** — 边界抖动；必须留滞回间隔。

**调试流程：** 画面不对时，用 RenderDoc 抓一帧，列出 (1) 通道名、(2) 附件格式、(3) 绑定的管线、(4) 一次失败绘制的 push / SSBO 字节。拿同一份 Demo 的 Afire 抓帧对照。校验错误带 VUID，去 Khronos 规范里搜。CPU 侧先打快照数组长度（`sprites`、`tilemaps`、`draws`），经常能在进 GPU 调试之前发现提交是空的。

## 7. 练习

1. 为一个 4×4 公里、格子 256 米的世界草绘分块网格。
2. 列出每块在磁盘上和 GPU 内存里各需要什么数据。
3. 估算 3×3 已加载格子、两级 LOD 时的峰值内存。
4. 对比细分 64 和 256 时 `RegenerateMesh` 的毫秒数，外推是否需要流式。
5. 写下裙边几何在 LOD 边界上的用途。

## 小结

Afire 的单块 TerrainDemo 是教学基线。正式开放世界再加上分块流式、LOD 环、异步 IO 和物理对齐。先在纸上规划，再动手实现。

---

继续阅读 [第十三篇 — 场景与编辑器](../part-13-scene-editor/index-chi.md)。
