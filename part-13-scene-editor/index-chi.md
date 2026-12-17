# 第十三篇：场景序列化与编辑器

把场景落到磁盘，在后台线程里加载，并在引擎内做一套编辑器：作者改内容时，仍然走你的渲染快照约定。

| # | 章节 |
|---|---------|
| 1 | [场景文件格式](01-scene-format-chi.md) |
| 2 | [组件快照](02-snapshots-chi.md) |
| 3 | [异步加载](03-async-load-chi.md) |
| 4 | [编辑器应用](04-editor-shell-chi.md) |
| 5 | [编辑器面板](05-editor-panels-chi.md) |
| 6 | [场景编辑器 Demo](06-scene-editor-demo-chi.md) |
| 7 | [内容制作管线](07-content-authoring-pipeline-chi.md) |

**脉络：** `spark_scene_v4` 文本格式 → 注册表里的 Capture/Apply 处理器 → `SceneManager` 异步 Pump → `EditorApplication` 外壳加面板 → `SceneEditor3DDemo` 存读回归 → **glTF 导入 → 预制体 → 关卡摆放 → 运行时 GPU 绘制**。

继续阅读 [第十四篇 — 物理](../part-14-physics/index-chi.md)。
