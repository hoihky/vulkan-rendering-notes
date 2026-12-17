# 第十六部分：上线加固

把交换链重建、GPU 显存、异步资源加载、性能分析和发行模板加固好，渲染器才能在真实玩家和真实硬件上活下来。

| # | 章节 |
|---|---------|
| 1 | [重建交换链](01-swapchain-recreate-chi.md) |
| 2 | [GPU 显存策略](02-memory-chi.md) |
| 3 | [异步资源](03-async-assets-chi.md) |
| 4 | [性能分析](04-profiling-chi.md) |
| 5 | [游戏模板](05-shipping-chi.md) |

**脉络：** `RecreateSwapchain` 的防抖加上 OUT_OF_DATE 处理 → `VulkanGpuBufferImage` 环形缓冲和 `DeferredUploadBatch` → `GameWorldAssetLoader` 工作线程加 `SceneManager::Pump` → `FrameTiming` 计时范围和 RenderDoc 标签 → 带画质预设的发行版 `MyGame` 目标。

下一篇：[附录](../appendix/index-chi.md)。
