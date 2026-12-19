# 第 4 部分：纹理与光照

在 CPU 上把纹理解码成 RGBA，再送进 Vulkan 的 `sampler2DArray`；片元着色器按层采样材质，并用方向光（太阳）加上分簇的点光、聚光给网格着色。这是 Afire 在阴影和 IBL 于第五部分加深之前所走的完整前向光照路径。

| # | 章节 |
|---|---------|
| 1 | [在 CPU 上加载纹理](01-cpu-textures-chi.md) |
| 2 | [GPU 纹理上传](02-gpu-upload-chi.md) |
| 3 | [绑定纹理](03-binding-textures-chi.md) |
| 4 | [UV 映射](04-uv-mapping-chi.md) |
| 5 | [色彩空间](05-color-space-chi.md) |
| 6 | [漫反射光照](06-diffuse-lighting-chi.md) |
| 7 | [光源类型](07-light-types-chi.md) |
| 8 | [收集光源](08-gather-lights-chi.md) |
| 9 | [分簇前向](09-clustered-lights-chi.md) |
| 10 | [光照配置档](10-time-of-day-chi.md) |

继续阅读 [第五部分 — 输入与摄像机](../part-05-input-camera/index-chi.md)。
