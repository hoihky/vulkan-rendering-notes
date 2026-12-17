# 第 9 部分：阴影贴图

做方向光级联阴影贴图和点状光阴影：仅深度通道、图集布局、光照通道里的 PCF 采样、逐绘制的投射/接收标志，以及偏移调节。

| # | 章节 |
|---|---------|
| 1 | [阴影贴图原理](01-shadow-theory-chi.md) |
| 2 | [方向光 CSM](02-directional-csm-chi.md) |
| 3 | [阴影深度着色器](03-shadow-depth-shader-chi.md) |
| 4 | [PCF 与级联](04-pcf-cascades-chi.md) |
| 5 | [点状光阴影](05-punctual-shadows-chi.md) |
| 6 | [投射与接收标志](06-shadow-flags-chi.md) |
| 7 | [蒙皮网格阴影](07-skinned-shadows-chi.md) |
| 8 | [偏移与瑕疵](08-shadow-tuning-chi.md) |

**主线：** 光空间深度预通道 → 四格 CSM 图集（`VulkanDirectionalShadowPass`）→ `shadow_depth.vert` → `scene.frag` 里 5×5 旋转 PCF 加级联混合 → 点光源/聚光灯图集 → `shadowFlags` 投射/接收 → 蒙皮 SSBO 对齐 → 偏移与接缝调节。

继续阅读 [第 10 部分——HDR 与后处理](../part-10-hdr-post/index-chi.md)。
