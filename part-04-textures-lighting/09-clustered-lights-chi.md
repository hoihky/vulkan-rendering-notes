# 分簇前向

> **跟着做的里程碑：** CPU 建立 16×16×16 的簇网格并上传光源 SSBO；当 `ubo.clusterDepth.w` 开启时，`scene.frag` 评估全部局部光源。

**本章你会学会：**

- 说明分簇前向着色相对暴力循环和延迟渲染的差别。
- 在 CPU 上建立 Afire 的屏幕-深度三维簇网格。
- 把 `ClusterLightsGpu` 和 `ClusterGridGpu` 上传到 SSBO 绑定点 4 和 5。
- 跟踪 `accumulatePunctualPbr` 里的局部光源循环。

## 1. 要解决的问题

前向渲染若对 **N 盏灯 × M 个像素** 做朴素计算，代价是 O(光源 × 片元)。256 盏点光、一百万个片元，就会疼。**分簇前向**（也叫 forward+）把光源分配到屏幕空间的 **三维簇**（XY 瓦片 × 深度切片），于是每个片元只考虑与它所在簇重叠的光源。

Afire 实现了 **完整的 CPU 簇构建器** 和 SSBO 基础设施——网格元数据在 UBO，光源在 SSBO 绑定点 4，索引在绑定点 5。当前 `scene.frag` 路径对每个片元 **遍历全部局部光源**（在 256+128 的上限下可以接受），并注明簇查找留给将来的分块路径。本章教的是 Afire 已有的架构，以及它今天实际跑的着色器循环。

### 为什么不在每个像素上循环全部 256 盏灯？（入门）

朴素前向着色：

```glsl
for (int i = 0; i < pointLightCount; ++i)
  color += shadePoint(params.pointLights[i]);
```

200 盏灯、200 万像素，就是每帧 4 亿次光照评估——移动 GPU 上太慢。

**分簇光照** 把视空间分成网格（例如 16×16×16 个单元）。每个单元存一份 **短列表**，是与该体积重叠的光源索引。每个像素只循环自己单元里的灯：

```text
View frustum divided into clusters (like 3D buckets)
  Cluster (5,3,12) → lights [2, 7, 41]
  Pixel in that cluster → loop 3 lights, not 256
```

**Afire 今天：** CPU 建立簇网格并上传 SSBO；在分块查找开启之前，`scene.frag` 仍可能循环全部局部光源——数据结构已经就绪。

**入门心智模型：**

| 做法 | 代价 |
|----------|------|
| 每像素全部光源 | O(像素 × 全部光源) |
| 分簇 | O(像素 × 单元内光源) |

没有灯的单元很便宜。密集的城市夜景每个单元里灯更多，但仍有上界。

## 1b. 概念深入 — 簇网格与 SSBO 布局

### CPU 上的 16×16×16 网格

`VulkanClusteredForwardLights.cpp` 把每盏点光 / 聚光分到屏幕-深度簇：

```cpp
// Cluster index: ix + iy * kClusterGridX + iz * (kClusterGridX * kClusterGridY)
std::uint32_t ClusterIndex(const int ix, const int iy, const int iz);

int FindDepthSlice(const float dist, const float nearPlane, const float farPlane, const int gridZ);
// logarithmic depth slicing between near and far clip planes
```

光源投影到 NDC，按屏幕半径扩张，并标记每一个重叠的瓦片——保守的光晕防止边界像素漏掉影响者。

### UBO 元数据 + SSBO 载荷

```cpp
// SceneUniformGpu cluster fields (written by VulkanSceneUniformWriter)
float clusterGrid[4]{};   // xyz = grid dims; w = point light count
float clusterDepth[4]{};  // z = spot count; w = clustered enabled flag
```

SSBO 绑定点 4 装着打包的 `ClusterLightsGpu` 记录；绑定点 5 装着逐簇索引列表（`ClusterGridGpu`）。着色器用 UBO 里的计数，从索引范围解码光源类型。

### 当前着色器路径与基础设施

Afire **每帧都构建并上传** 完整的簇网格。在分块查找开启之前，`scene.frag` 仍可能在 `accumulatePunctualPbr` 里遍历全部局部光源——SSBO 数据已经达到生产可用；内层循环是逐步优化。在 256+128 盏灯上做剖析时，簇查找才开始划算。

### 透视 Y 翻转对齐

`NdcToScreenTile` 翻转裁剪空间的 Y，以对齐 `gl_FragCoord` 和 GLSL 里的 `afireClusterIndex`——Y 约定对不上，光源会被分到错误的水平瓦片（症状：灯只出现在半边屏幕上）。

## 2. 核心概念

### 簇网格尺寸

```cpp
constexpr uint32_t kClusterGridX = 16;
constexpr uint32_t kClusterGridY = 16;
constexpr uint32_t kClusterGridZ = 16;
constexpr uint32_t kClusterCount = 4096;  // 16³
```

每个簇是视锥的一片：

- **X/Y** — 屏幕分成 16×16 瓦片（NDC → 屏幕 → 瓦片索引）
- **Z** — 近远平面之间的对数深度切片

```text
Screen space (16×16 tiles) × depth (16 slices) = 4096 clusters
```

### 对数深度切片

```cpp
int FindDepthSlice(float dist, float nearPlane, float farPlane, int gridZ) {
    float t = log(dist / nearPlane) / log(farPlane / nearPlane);
    return floor(t * gridZ);
}
```

靠近摄像机的切片更多，远处更少——符合透视深度分布。

### 逐光源的簇分配（CPU）

对每盏点光 / 聚光，`VulkanClusteredForwardLights`：

1. 把光源位置投影到 NDC
2. 由范围估计屏幕半径
3. 计算瓦片 AABB（`NdcToScreenTile`）
4. 由光源位置 ± 范围计算深度切片范围
5. 把光源索引插入每一个重叠簇的列表

保守光晕把瓦片边界扩一个像素——减少边界漏检。

### SSBO 布局

**绑定点 4 — 光源列表：**

```glsl
layout(std430, set = 0, binding = 4) readonly buffer ClusterLightsSSBO {
    uint numPointLights;
    uint numSpotLights;
    vec4 pointPositionRange[256];
    vec4 pointColorIntensity[256];
    vec4 spotPositionRange[128];
    vec4 spotDirectionCosOuter[128];
    vec4 spotColorIntensity[128];
    vec4 spotCosInner[128];
} clusterLights;
```

**绑定点 5 — 簇索引：**

```glsl
layout(std430, set = 0, binding = 5) readonly buffer ClusterGridSSBO {
    uint clusterOffsets[4096];
    uint clusterCounts[4096];
    uint clusterIndices[16384];
} clusterGrid;
```

C++ 镜像：`ClusterLightsGpu`、`ClusterGridGpu`，带 `static_assert` 尺寸。

### UBO 簇元数据

```glsl
vec4 clusterGrid;  // xyz = grid dims, w = num point lights (decode aid)
vec4 clusterDepth; // xy = near/far, z = num spots, w = enabled flag
```

`VulkanSceneUniformWriter` 里的 CPU 写入：

```cpp
u.clusterGrid[0..2] = 16, 16, 16;
u.clusterGrid[3] = static_cast<float>(numPointLights);
u.clusterDepth[0] = clusterNear;
u.clusterDepth[1] = clusterFar;
u.clusterDepth[2] = static_cast<float>(numSpotLights);
u.clusterDepth[3] = (npl > 0 || nsl > 0) ? 1.0f : 0.0f;
```

`ubo.clusterDepth.w < 0.5` 时片元提前返回——不做局部光源工作。

### 当前着色器评估路径

```glsl
void accumulatePunctualPbr(...) {
    if (ubo.clusterDepth.w < 0.5) return;
    for (uint i = 0u; i < numPt; ++i) {
        // point: atten + evalBRDF + optional shadow
    }
    for (uint si = 0u; si < numSp; ++si) {
        // spot: evalSpotBrdfFromData + shadow
    }
}
```

**还没有** 按片元簇 ID 去索引 `clusterGrid`——`clustered_lights.glsl` 里的注释写着：*"Cluster grid kept for future tiled path."* CPU 仍然建立网格，好让工具和将来的优化就绪。

### 为什么反正要建网格？

- 在着色器变复杂之前先验证光源分配逻辑
- 为将来的 `clusterIndex = f(gl_FragCoord, depth)` 查找做准备
- 调试：按瓦片可视化簇计数
- 精灵通道可以共享这套基础设施

### 今天的性能特征

| 光源 | 每片元代价 |
|--------|-------------------|
| 0 | 提前返回，便宜 |
| 32 | 32 × evalBRDF |
| 256 点光 + 128 聚光 | 最多 384 次 BRDF |

桌面教学演示够用；4K 下几百盏以上的灯需要簇查找。

### BuildAndUpload 的帧挂钩

```cpp
VulkanClusteredForwardLights::BuildAndUpload(
    scene, resolvedLighting, viewProj, cameraPos, frameIndex);
```

- 从 `SceneRenderParams` 打包光源数组
- 填簇网格列表
- Memcpy 到该帧槽的映射 SSBO

描述符绑定点 4–5 每帧更新，或按在途帧使用持久映射缓冲。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 落在哪里。

### 16³ 网格分辨率

**概念：** 簇尺寸

**决策：** 4096 个簇，每簇最多 128 盏灯

**原因：** 在 CPU 构建代价和粒度之间取平衡；符合常见的 forward+ 文献。

**Afire 中：** `VulkanClusteredLightGpu.hpp`。

### CPU 构建簇

**概念：** 逐光源分配

**决策：** 每帧在 CPU 上构建，不用计算着色器

**原因：** 起步更简单；光源数量适合 CPU 循环；不必做异步计算同步。

**Afire 中：** `VulkanClusteredForwardLights.cpp`。

### 片元着色器里直接扫描 SSBO

**概念：** 当前评估路径

**决策：** 在簇查找落地之前循环全部光源

**原因：** 在当前上限下光照正确；第四部分可以先出版，不必等分块着色器。

**Afire 中：** `scene.frag` 里的 `accumulatePunctualPbr`。

### clusterDepth.w 作为开关

**概念：** UBO 元数据

**决策：** 一个 float 切换局部光源路径

**原因：** 只有太阳的场景可以完全跳过 384 次迭代的循环。

**Afire 中：** `VulkanSceneUniformWriter` + 着色器守卫。

### 共享的衰减辅助函数

**概念：** SSBO 布局

**决策：** `afirePointAttenuation`、`afireSpotAngularAttenuation` 放在包含文件里

**原因：** 精灵通道和场景通道共享数学。

**Afire 中：** `clustered_lights.glsl`。

## 4. 实现走读

### 本章会碰到的 Afire 文件

- `include/afire/render/scene/VulkanClusteredForwardLights.hpp`
- `src/afire/render/scene/VulkanClusteredForwardLights.cpp`
- `include/afire/render/scene/VulkanClusteredLightGpu.hpp`
- `shaders/clustered_lights.glsl`
- `shaders/scene.frag`（`accumulatePunctualPbr`）

### 步骤 1 — 只有太阳

点光和聚光为零——`clusterDepth.w = 0`，局部光源循环被跳过。剖析器上看不到 SSBO 迭代代价。

### 步骤 2 — 一盏点光

放在中心附近。确认 SSBO 的 `numPointLights = 1`，网格变亮，并随距离衰减。

### 步骤 3 — 多灯压力

64 盏点光——慢也仍然正确；确认着色器路径是 O(光源)。

### 步骤 4 — 检查 CPU 簇网格

打印 `clusterCounts[i]` 的最大值——任何簇都不应超过 128（`kMaxLightsPerCluster`）。

### 步骤 5 — 将来簇查找的草图

分块路径的伪代码：

```glsl
uint clusterIdx = afireClusterIndex(gl_FragCoord, gl_FragCoord.z, ubo);
uint offset = clusterGrid.clusterOffsets[clusterIdx];
uint count = clusterGrid.clusterCounts[clusterIdx];
for (uint j = 0; j < count; ++j) {
    uint lightId = clusterGrid.clusterIndices[offset + j];
    // evaluate lightId
}
```

和当前的全扫描比较。

### 步骤 6 — 卡通局部光源

`accumulatePunctualToon` 用阶梯漫反射镜像 PBR 循环——同一份 SSBO 数据。

## 5. 与引擎其余部分的衔接

第 **7–8** 章填 SSBO 的源数据。第 **6** 章的 `evalBRDF` 评估每一次命中。第 **五** 部分在循环内部加上局部光源阴影采样。第 **九** 部分可能启用真正的簇查找，或把构建移到计算着色器。

分簇前向是 Afire 的 **可扩展性故事**——基础设施现在就有，优化以后再做。

## 6. 陷阱与调试

- **有灯却没有局部光照** — `clusterDepth.w == 0`，或 SSBO 没绑定。
- **SSBO 布局不匹配** — 校验失败，或位置是垃圾。
- **调整大小之后灯错了** — 簇构建用了过期的 viewProj。
- **聚光进了错误的簇** — 锥半径估计太小；光晕能补上。
- **以为簇剔除已经生效** — 全扫描仍在跑；剖析时要心里有数。

## 7. 练习

1. 算出最大灯数下每像素最坏情况的 BRDF 调用次数。
2. 把 `clusterCounts` 可视化成热力图（CPU 回读调试）。
3. 从 `gl_FragCoord` 实现片元 `clusterIndex`，并对中心像素打印它。
4. 200 盏灯时，CPU 簇构建何时超过 1 ms？（测量）
5. 用一段话比较分簇前向和延迟渲染——各有什么取舍。

## 小结

Afire 每帧在 CPU 上建立 16×16×16 的簇网格，把光源数据上传到 SSBO 绑定点 4，把簇索引上传到绑定点 5。UBO 字段 `clusterGrid` 和 `clusterDepth` 描述网格并开启局部光源着色。今天的 `scene.frag` 在开启时遍历全部点光和聚光——在 Afire 的上限下是正确的，簇查找则留给以后优化。

---

下一章：[光照配置档](10-time-of-day-chi.md)。
