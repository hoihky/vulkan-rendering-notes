# 第 8 部分：粒子

在 CPU 上从发射器模拟粒子，收集进 `SceneRenderParams`，再在专用 Vulkan 通道里画出面向摄像机的公告板四边形：加法 HDR 混合、深度遮挡，以及正确的帧图顺序。

| # | 章节 |
|---|---------|
| 1 | [粒子架构](01-particle-arch-chi.md) |
| 2 | [发射器参数](02-emitter-params-chi.md) |
| 3 | [收集粒子](03-collect-particles-chi.md) |
| 4 | [Vulkan 粒子通道](04-particle-pass-chi.md) |
| 5 | [粒子着色器](05-particle-shaders-chi.md) |
| 6 | [混合与深度状态](06-blend-depth-chi.md) |
| 7 | [帧图顺序](07-frame-graph-chi.md) |
| 8 | [粒子演示](08-particle-demo-chi.md) |
| 9 | [性能与池化](09-perf-pooling-chi.md) |
| 10 | [GPU 粒子路线图](10-gpu-particles-roadmap-chi.md) |

**主线：** `ParticleEmitterComponent` 槽位模拟 → `CollectInstances` → `particles[]` 加摄像机基向量 → `VulkanParticlePass::Record` 展开四边形 → `particle.vert` / `particle.frag` 柔边圆盘 → 精灵之后的加法 HDR → 色调映射。

继续阅读 [第 9 部分——阴影](../part-09-shadows/index-chi.md)。
