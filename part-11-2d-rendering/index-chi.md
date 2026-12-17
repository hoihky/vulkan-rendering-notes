# 第十一部分：二维渲染

世界精灵和瓦片地图画进 HDR 场景通道，二维内容分层并排序，可选地做二维光照，播放精灵片段动画，色调映射之后再把屏幕 UI 叠上去。

| # | 章节 |
|---|---------|
| 1 | [世界精灵](01-sprites-chi.md) |
| 2 | [二维光照](02-sprite-lighting-chi.md) |
| 3 | [精灵动画](03-sprite-anim-chi.md) |
| 4 | [瓦片地图](04-tilemaps-chi.md) |
| 5 | [渲染层](05-render-layers-chi.md) |
| 6 | [屏幕 UI](06-screen-ui-chi.md) |
| 7 | [Dear ImGui](07-imgui-chi.md) |
| 8 | [二维游戏管线](08-platformer-2d-chi.md) |

**主线：** `SceneSpriteDraw` 加 SSBO 实例化 → HDR 子通道里的 `VulkanSpritePass` → 精灵光照模式 → 片段 UV 动画 → 瓦片剔除与提交 → `RenderLayerRegistry` 排序 → 色调映射之后的 `VulkanScreenUiPass` → ImGui 调试 → `Platformer2DDemo` 集成。

继续阅读 [第十二部分 — 地形](../part-12-terrain/index-chi.md)。
