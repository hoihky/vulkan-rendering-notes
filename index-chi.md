# 用 Vulkan 搭建实时渲染器

本书教你**如何设计并实现**一套基于 Vulkan 的实时渲染引擎，并与参考引擎 **Afire**（C++23）同步动手。每一章都往同一套迷你引擎里加一个子系统：先读理论，再看 Afire 的代码，然后在你自己的项目里照着这个结构做一遍。

## 怎么读这本书

1. **打开 Afire** —— 克隆仓库，用 CMake 编出来，阅读时把书中点名的文件摊在旁边。
2. **把概念吃透** —— 每章都会讲清背后的理论（数学、GPU 行为、引擎架构）。
3. **跟上设计取舍** —— 每个选择都回到某个概念，并说明 Afire *为什么* 要这样拆。
4. **边读边做** —— 实现导读会引用真实的 Afire 源码并标出行号；把自己的代码和它对一遍。
5. **做练习** —— 用你自己的引擎，或在 Afire 的分支上做每章末尾的小任务，把内容巩固住。

**中文站点：** 与英文站点分开，由 `./build-site.sh` 生成到 `site-zh/`。

HTML 站点的阅读体验最好：导航、搜索、语法高亮，以及章与章之间的跳转都已经做好。本仓库里的 Markdown 是源稿；建议跟着站点来读。

## 预备知识

- C++17 或更新版本，能熟练使用指针和 RAII
- 线性代数（向量、矩阵、点积与叉积）
- CMake 基础，以及 [Vulkan SDK](https://vulkan.lunarg.com/)
- 可选：克隆 Afire，边读边跑示例

## 各部分

| 部分 | 你将做出 / 理解的内容 |
|------|-----------------------------|
| [I](part-01-vulkan-setup/index-chi.md) | 窗口、实例、设备、交换链、帧循环 |
| [II](part-02-basic-pipeline/index-chi.md) | 渲染通道、缓冲、管线、第一次绘制 |
| [III](part-03-shaders/index-chi.md) | 着色器工具链、UBO、push constant |
| [IV](part-04-textures-lighting/index-chi.md) | 纹理、采样器、光源、着色 |
| [V](part-05-input-camera/index-chi.md) | 输入与相机矩阵 |
| [VI](part-06-models-animation/index-chi.md) | 网格加载与蒙皮 |
| [VII](part-07-sky-materials/index-chi.md) | 天空、材质、PBR |
| [VIII](part-08-particles/index-chi.md) | 粒子系统 |
| [IX](part-09-shadows/index-chi.md) | 阴影贴图 |
| [X](part-10-hdr-post/index-chi.md) | HDR 与后处理 |
| [XI](part-11-2d-rendering/index-chi.md) | 二维精灵、瓦片地图、UI |
| [XII](part-12-terrain/index-chi.md) | 地形与剔除 |
| [XIII](part-13-scene-editor/index-chi.md) | 场景序列化与工具 |
| [XIV](part-14-physics/index-chi.md) | 物理与渲染同步 |
| [XV](part-15-audio-ai-scripting/index-chi.md) | 相邻的引擎系统 |
| [XVI](part-16-production/index-chi.md) | 发布与加固 |
| [附录](appendix/index-chi.md) | 速查 |

从 [第 1 章 —— 什么是实时渲染引擎？](part-01-vulkan-setup/01-what-is-a-renderer-chi.md) 开始。
