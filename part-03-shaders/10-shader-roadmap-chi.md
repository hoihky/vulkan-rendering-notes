# 着色器路线图与后续步骤

> **跟着做的里程碑：** 你能盘点 Afire 的着色器通道和绑定，并规划下一批功能（纹理、阴影、后处理），而不欠下着色器架构的债。

**你将学会：**

- 把 Afire 着色器文件映射到渲染通道和描述符绑定。
- 在着色器变体、动态分支和分开的管线之间做选择。
- 规划从第 3 部分前向着色走向后面各部分进阶主题的路径。

## 1. 要解决的问题

第 3 部分讲了工具链、顶点/片元阶段、UBO、推送常量、包含、深度、混合和调试。你的引擎现在能画带透明和天空的受光网格——但 Afire 还有**更多通道**：阴影、粒子、精灵、UI、色调映射、后处理。

在进入第 4 部分（纹理和光照的深度）之前，你需要一张**路线图**：已经有什么、绑在哪里、怎样扩展又不组合爆炸。本章是收束的清单和前进计划。

### 第 3 部分如何嵌进更大的图景（入门）

第 3 部分教你**编写并接上着色器**。你现在理解：

- 顶点着色器 → 裁剪位置 + 插值变量
- 片元着色器 → 颜色输出
- UBO（每帧）与推送常量（每次绘制）
- 深度、剔除、混合的管线变体

**书里接下来是什么：**

| 部分 | 新增的着色器主题 |
|------|-------------------|
| IV | 纹理采样、`scene.frag` 里的灯光 |
| VII | PBR 贴图、法线贴图、IBL 包含 |
| IX | `scene.frag` 里的阴影采样、`shadow_depth.vert` |
| X | `tonemap.frag`——单独通道，HDR → 交换链 |
| XI | `sprite.vert/frag`、UI 着色器——同一个 HDR 通道 |

**一对着色器（`scene.vert` / `scene.frag`）画出大部分三维内容。** 其他 `.spv` 文件用于专门通道（阴影深度、粒子、后处理）。不要为每种材质新建片元着色器——用推送常量的 `textureLayer` 和 PBR 标量。

**扩展规则：** 在分叉整个着色器文件之前，先用包含 + UBO 字段 + 推送字段加功能。Afire 的 `gltf_pbr_extensions.glsl` 模式能扩展 KHR 材质特性，而不必复制 `scene.frag`。

## 1b. 概念深入——场景着色器架构与扩展点

### scene.vert / scene.frag 锚定三维前向通道

大部分可见几何流经一对 SPIR-V，由这些编译而来：

```text
scene.vert  +  scene_ubo.glsl  +  scene_push.glsl  +  SkinSSBO (binding 2)
scene.frag  +  above includes    +  clustered_lights / ibl / punctual_shadows / glTF extensions
```

CMake 把两者都列在 `SHADER_SOURCES` 里，并经 `VulkanSpvShaderLoader::ReadSpvFile("scene.vert.spv")` 加载。其他通道（阴影深度、粒子、精灵、色调映射）是各自带 `VkPipelineLayout` 的 `.spv` 文件——**集合 0 绑定 1 在通道之间不能互换**。

### 描述符绑定图（场景集合 0）

| 绑定 | GLSL 声明 | 阶段 | 更新频率 |
|---------|------------------|--------|-------------|
| 0 | `SceneUBO ubo`（656 B std140） | VS、FS | 每帧 |
| 1 | `sampler2DArray sceneTextures` | FS | 静态图集 |
| 2 | `SkinSSBO bones[]`（std430） | VS | 每次蒙皮绘制 |
| 3+ | 簇 / 阴影 SSBO | FS | 每帧 |
| 11 | `sampler2DArray sceneHdrTextures` | FS | HDR 环境层 |

每次绘制的材质选择用推送常量（`textureLayer`、贴图层、`shadingModel`）——不是额外的描述符槽。所以 Afire 能扩到几百次绘制，而不需要几百个描述符集。

### 一个通道里的三种特化策略

| 技术 | Afire 例子 | 何时选择 |
|-----------|---------------|----------------|
| 分开的管线 | 受光 / 天空 / 透明 | 固定功能状态不同（深度、混合） |
| 运行时分支 | `push.shadingModel`、`push.skyMode` | 模式少，同一份 SPIR-V |
| 包含模块 | `gltf_pbr_extensions.glsl` | 功能变大，但 `main()` 仍可读 |

在性能分析证明某个分支很热之前，避免编译期 `#define` 排列——Afire 正式的 `scene.frag` 很大，但每个阶段仍维持一个模块。

### 新功能的前进路径

从后面的部分加能力（阴影、IBL、新的 glTF 扩展）时：

1. 在 **两边** 的 C++ 结构和 `scene_ubo.glsl` / `scene_push.glsl` 里加 UBO 或推送字段
2. 把逻辑写进新的 `.glsl` 包含，不要在 `scene.frag` 里复制
3. 把包含加进所有消费它的着色器的 CMake DEPENDS
4. 用 `static_assert` 证明扩展 `ModelPushConstants` 或 `SceneUniformGpu`
5. 只有渲染通道目标或描述符集布局根本不同时，才分叉新的 `.frag` 文件（例如写到交换链的 `tonemap.frag`）

第 3 部分的基础设施——CMake `AfireShaders`、共享包含、UBO/推送契约——是后面每一部分扩展的地基，不必从头重写场景通道。

## 2. 核心概念

### Afire 着色器通道清单

| 通道 / 阶段文件 | 用途 | 关键绑定 |
|--------------------|---------|--------------|
| `scene.vert` / `scene.frag` | 前向 HDR PBR 场景 | UBO 0、纹理数组 1、蒙皮 SSBO 2、灯光 SSBO 3+ |
| `shadow_depth.vert` / `.frag` | 方向光/点光源深度 | UBO 0 |
| `particles.vert` / `.frag` | GPU 粒子 | 通道专用集合 |
| `sprite.vert` / `.frag` + `sprite_instance.glsl` | 二维精灵 | 实例推送、图集 |
| `text.vert` / `.frag` | SDF 文字 | 字体图集 |
| `ui.vert` / `.frag` | 屏幕 UI 四边形 | UI 图集 |
| `tonemap.frag` | HDR → 显示 | HDR 纹理、曝光 UBO |
| `post_process.frag` | 泛光、调色 | 乒乓 HDR |

每个通道拥有自己的 `VkPipelineLayout`——**不要假设**集合 0 在各通道含义相同。场景集合 0 绑定 1 是 `sceneTextures`；UI 集合 0 可能是完全不同的布局。

### 描述符绑定表（场景集合 0）

在引擎维基里维护这样一张表：

| 绑定 | 类型 | 阶段 | 内容 |
|---------|------|--------|---------|
| 0 | 统一缓冲 | VS、FS | `SceneUBO`（656 B） |
| 1 | 组合图像采样器 | FS | `sampler2DArray sceneTextures` |
| 2 | 存储缓冲 | VS | 蒙皮骨骼调色板 |
| 3+ | 存储缓冲 | FS | 簇灯光、阴影图集数据 |

Afire 在描述符设置代码里集中创建场景布局（见 Afire 仓库的 `VulkanSceneDescriptors`）。加绑定 4 时，更新**布局、池、写入和所有着色器**——校验能抓住遗漏，但要到第一次绘制。

### 特化着色器的三种方式

| 技术 | 何时用 | Afire 例子 |
|-----------|-------------|---------------|
| **分开的管线** | 固定状态不同（混合、深度） | 受光 / 天空 / 透明 |
| **运行时分支** | 模式少，同一条管线 | `shadingModel`、`skyMode` |
| **编译期变体** | 排列很多、热路径 | 未来可选的“仅法线贴图”排列 |

避免 `#define` 爆炸：

```text
10 optional features → 2^10 = 1024 variants if combined blindly
```

Afire 对卡通/PBR/无光照（3 种模式）用运行时分支，对混合/深度用分开的管线——务实的中间地带。

### 着色器变体构建系统（未来）

如果要加编译期变体：

```cmake
# Conceptual — not in Afire baseline
foreach (DEF NORMAL_MAP ON OFF)
  glslang -DUSE_NORMAL_MAP=${DEF} ...
endforeach()
```

精选**排列**——只发布你测过的组合。在构建目录里用带哈希的名字缓存 `.spv`（`scene.frag.spv`、`scene_nm.frag.spv`）。

### 计算着色器入口（后面的部分）

Vulkan 计算可以做：

- 视锥/簇灯光剔除
- SSAO、模糊通道
- 纹理 mip 生成

计算与图形**共享描述符集**，但 `VkPipelineLayout` 使用 `VK_SHADER_STAGE_COMPUTE_BIT`。Afire 的分簇光照今天可能在 CPU 上构建；把簇分配挪到计算上，是第 9 部分以后自然的优化。

### 无绑定与描述符索引（进阶）

绘制次数到几千、推送的 `textureLayer` 不够用时：

- `GL_EXT_descriptor_indexing`——非均匀的 `sampler2D` 数组下标
- 无绑定纹理堆——单个大描述符数组

Afire 为了可移植性停留在 **texture2DArray + 层下标**。记下项目何时超出它：通常是开放世界，一帧里有几百种独特材质。

### 前向与延迟的决策点

第 1 部分预告过前向与延迟。第 3 部分之后你已经有能工作的前向 PBR。在这些情况下再考虑延迟：

- 动态灯光数量超出分簇前向的预算
- 材质与灯光数量解耦，值得付出 G 缓冲的复杂度

Afire 承诺在第 7 部分之前走**分簇前向**——在性能分析证明之前，你也应该如此。

### 与书的各部分对齐的路线图

| 部分 | 着色器重点 |
|------|----------------|
| IV | 纹理格式、采样器、`scene.frag` 里的材质采样 |
| V | 阴影贴图着色器、`punctual_shadows.glsl` 深度 |
| VI | 蒙皮已在 `scene.vert` 里；动画驱动 SSBO |
| VII | 粒子——加法混合、不同的顶点输入 |
| VIII | 色调映射、曝光、`post_common.glsl` |
| IX–XVI | 专门通道、优化、可选的无绑定 |

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 用在哪里。

### 目前用纹理数组，不用无绑定

**概念：** 无绑定进阶

**决策：** `sampler2DArray` + `textureLayer` 推送

**原因：** Vulkan 1.0 支持面广；对本书范围描述符模型更简单。

**在 Afire 中：** `scene.frag` 绑定 1。

### 包含优于单体文件

**概念：** 通道清单

**决策：** 按领域共享 `.glsl` 头

**原因：** `scene.frag` 超过 500 行之后仍可维护。

**在 Afire 中：** 第 6 章的包含图。

### 运行时 shadingModel 分支

**概念：** 三种特化方式

**决策：** 用整数分支选择 PBR/卡通/无光照

**原因：** 三种模式不值得 3 倍的着色器编译矩阵。

**在 Afire 中：** `scene.frag` 里的 `push.shadingModel`。

### 分开的后处理着色器链

**概念：** 通道清单

**决策：** `tonemap.frag` / `post_process.frag` 离开主场景 SPIR-V

**原因：** 渲染通道附件不同；后处理不会冒场景 UBO 不匹配的风险。

**在 Afire 中：** `src/afire/render/post/` 里的后处理通道。

### CMake 的 AfireShaders 汇总目标

**概念：** 变体构建系统

**决策：** 一个自定义目标构建全部 SPIR-V

**原因：** 引擎链接依赖全部着色器；任何一个编译错误都会让 CI 失败。

**在 Afire 中：** 第 1 章。

## 4. 实现走读

### 步骤 1——做绑定表

从 Afire 源码列出 `shaders/` 里每一个 `layout(set =`。每个通道的每个绑定一行。

### 步骤 2——画通道图

```text
Shadow depth passes → Scene HDR (opaque → transparent) → Tonemap → UI → Present
```

标出每条箭头挂哪些着色器文件。

### 步骤 3——找出你的下一个缺口

如果按书线性往下，第 4 部分是纹理采样的深度——在阴影数学之前，先核对 `sceneTextures` 的描述符写入和 mip 链。

### 步骤 4——变体策略文档

写一页：什么时候加新管线、什么时候加新的 `#ifdef` 变体、什么时候加分支。接下来三个功能都遵守它。

### 步骤 5——技术债审计

列出临时的调试 `outColor` 技巧、重复的 `Push` 块、缺失的 CMake DEPENDS——第 4 部分之前先修。

## 5. 与引擎其余部分的关系

第 3 部分是**着色器地基**。第 4 到第 8 部分在上面加数据和通道，不必重写顶点变换或 UBO 帧契约。第 9 部分以后做优化和特化。

加新通道时回来看本章——写 GLSL 之前先更新清单表。

## 6. 陷阱与调试

- **把场景描述符布局抄到 UI**——绑定号在运行时撞车。
- **变体组合**——团队测不完所有排列；只发布精选集合。
- **过早无绑定**——性能分析证明需要之前，先花几个月在描述符复杂度上。
- **过早延迟**——失去势头；分簇前向能走很远。
- **没有绑定文档**——每个新程序员都要从 RenderDoc 重新推导。

## 7. 练习

1. 从 Afire 头文件完成场景集合 0 的绑定表——用一次 RenderDoc 抓帧核对。
2. 按通道数 GLSL 行数——下一个该拆包含的是哪个通道？
3. 提议 Afire 可能加的一个编译期变体（例如 `NO_IBL`）——有多少种排列？
4. 草拟簇分配的计算通道——输入、输出、与图形的屏障。
5. 为一个假想项目写一段“前向对我们的游戏已经够了”的标准。

## 小结

第 3 部分让你能够编写、编译、绑定并调试 Afire 风格的前向着色器。Afire 的通道清单覆盖场景、阴影、二维、UI 和后处理——各自有管线布局。用包含和精选变体扩展；只有性能分析和范围要求时才加无绑定或延迟。继续阅读 [第 4 部分——纹理与光照](../part-04-textures-lighting/index-chi.md)，深入材质和灯光采样。

---

继续阅读 [第 4 部分——纹理与光照](../part-04-textures-lighting/index-chi.md)。
