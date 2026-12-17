# 第十四部分：物理接入

刚体放在 CPU 求解器里推进，碰撞体通过 ECS 组件挂到实体上，物理步跑完后再把变换同步进 SceneRenderParams。

| # | 章节 |
|---|---------|
| 1 | [二维物理](01-physics-2d-chi.md) |
| 2 | [三维物理](02-physics-3d-chi.md) |
| 3 | [碰撞体](03-colliders-chi.md) |
| 4 | [同步变换](04-physics-render-chi.md) |

**脉络：** `PhysicsWorld2D` 横版模拟 → `PhysicsWorld3D` 分子步的刚体 → 碰撞体烘焙与查询 → 提交场景之前先跑完物理。

下一篇：[第十五部分 — 音频、AI 与脚本](../part-15-audio-ai-scripting/index-chi.md)。
