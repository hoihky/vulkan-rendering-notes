# 第十部分：HDR 与后处理

场景先画进浮点 HDR 目标，再用 ACES 压到显示器能接受的范围；加上屏幕空间环境光遮蔽，以及由美术摆放的曝光与雾体积，并用抓帧工具把中间缓冲存下来核对。

| # | 章节 |
|---|---------|
| 1 | [HDR 渲染目标](01-hdr-targets-chi.md) |
| 2 | [ACES 色调映射](02-aces-tonemap-chi.md) |
| 3 | [屏幕空间环境光遮蔽](03-ssao-chi.md) |
| 4 | [曝光体积](04-exposure-volumes-chi.md) |
| 5 | [雾体积](05-fog-chi.md) |
| 6 | [抓帧工具](06-capture-chi.md) |

**主线：** `RGBA16F` 加 D32 的 HDR 子通道（场景、精灵、粒子）→ 可选的 SSAO 合成 → `RecordTonemap`（ACES 与曝光）→ 交换链上的屏幕 UI → `VulkanFrameCapture` 回读。

继续阅读 [第十一部分 — 二维渲染](../part-11-2d-rendering/index-chi.md)。
