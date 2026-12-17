# 第 7 部分：天空与材质

这一部分画出无限远的 HDR 天空、基于图像的间接光照，以及每个实体自己的 PBR 或卡通材质。路径从 `SkyComponent` 和等距柱状采样开始，经过 `MaterialComponent` 的纹理层，接到标准光照提交。

| # | 章节 |
|---|---------|
| 1 | [天空渲染模式](01-sky-modes-chi.md) |
| 2 | [天空几何](02-sky-meshes-chi.md) |
| 3 | [天空管线分支](03-sky-pipeline-chi.md) |
| 4 | [IBL 基础](04-ibl-basics-chi.md) |
| 5 | [MaterialComponent](05-material-component-chi.md) |
| 6 | [着色模型](06-shading-models-chi.md) |
| 7 | [法线贴图](07-normal-mapping-chi.md) |
| 8 | [ORM 贴图](08-orm-textures-chi.md) |
| 9 | [材质提交](09-material-submit-chi.md) |
| 10 | [材质展示示例](10-material-showcase-chi.md) |

**主线：** `SceneSkyMode` 加上视线重建的等距柱状采样 → `pipelineSky` 的排序与绑定 → 天空提供 `iblEnvironmentLayer` → `MaterialComponent` 的贴图 → `scene.frag` 在 PBR 与卡通之间分支 → `world.Rendering().SubmitLit`（由 `LitSceneSubmitter` 收集；旧名 `FillStandardLitSceneFromWorld`）→ MaterialShowcase 回归。

继续阅读 [第 8 部分 — 粒子](../part-08-particles/index-chi.md)。
