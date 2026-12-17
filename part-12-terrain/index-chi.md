# 第十二篇：地形与户外场景

在 CPU 上生成高度场网格，接进 ECS 和受光场景通道，剔除大块户外绘制，并为开放世界规划流式加载。

| # | 章节 |
|---|---------|
| 1 | [高度场生成](01-heightfield-chi.md) |
| 2 | [TerrainComponent](02-terrain-component-chi.md) |
| 3 | [场景通道里的地形](03-terrain-lighting-chi.md) |
| 4 | [视锥剔除](04-frustum-cull-chi.md) |
| 5 | [流式加载路线图](05-open-world-chi.md) |

**脉络：** `TerrainMeshGenerator` 的 fBM → `TerrainComponent` 笔刷与重建 → 不透明受光通道加上材质和阴影 → `DispatchDrawableFrustumCull` → 开放世界分块与 LOD 路线图。

继续阅读 [第十三篇 — 场景与编辑器](../part-13-scene-editor/index-chi.md)。
