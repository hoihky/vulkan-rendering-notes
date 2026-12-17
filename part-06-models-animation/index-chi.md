# 第 6 部分：模型与动画

这一部分把磁盘上的静态网格和蒙皮 glTF 接到屏幕上：先在 CPU 侧缓存资源，再每帧上传动态几何，采样骨骼动画，最后用有限状态机驱动角色移动。整条内容管线从文件一直走到会变形的网格。

| # | 章节 |
|---|---------|
| 1 | [网格数据结构](01-mesh-data-chi.md) |
| 2 | [加载 OBJ](02-load-obj-chi.md) |
| 3 | [加载 glTF](03-load-gltf-chi.md) |
| 4 | [资源缓存](04-asset-cache-chi.md) |
| 5 | [自定义网格池](05-custom-mesh-pool-chi.md) |
| 6 | [骨骼与关节](06-skeleton-chi.md) |
| 7 | [蒙皮 glTF](07-skinned-gltf-chi.md) |
| 8 | [动画片段](08-animator-chi.md) |
| 9 | [GPU 蒙皮](09-gpu-skinning-chi.md) |
| 10 | [移动状态机](10-locomotion-fsm-chi.md) |
| 11 | [网格 LOD 与 GPU 实例化](11-mesh-lod-and-instancing-chi.md) |

**主线：** CPU 上的 `Mesh` / `SkinnedMesh` → 以路径为键的 `GameWorldAssetCache` → 每帧由 `VulkanCustomMeshPool` 打包 → `AnimatorComponent` 写出关节调色板 → `scene.vert` 里的 `SkinSSBO` → `Character3DAnimFsm` 选择走/跑片段 → 提交时可选 `MeshLodComponent` / `RigidMeshInstancedBatchComponent`。

继续阅读 [第 7 部分 — 天空与材质](../part-07-sky-materials/index-chi.md)。
