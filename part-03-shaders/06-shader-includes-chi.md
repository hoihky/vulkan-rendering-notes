# 着色器包含与共享代码

> **跟着做的里程碑：** 你能画出 `scene.frag` 的包含图，并解释为什么改 `clustered_lights.glsl` 会触发每个依赖它的 SPIR-V 重编。

**你将学会：**

- 在 Vulkan GLSL 里用 `GL_GOOGLE_include_directive` 做 `#include`。
- 把共享的 UBO、光照和色彩空间代码组织到各个通道。
- 接上 CMake `DEPENDS`，让头文件修改使正确的 `.spv` 失效。

## 1. 要解决的问题

真实着色器很快就会超出单个文件。阴影通道需要和场景通道相同的 UBO 布局。片元光照和后处理的颜色变换共享 BRDF 辅助函数。把 `struct Light` 复制粘贴进五个文件，一周之内就会漂移。

Afire 用**GLSL 包含**，目录是扁平的 `shaders/`，并用 CMake 跟踪依赖。本章讲包含机制、Afire 各文件的角色，以及构建卫生——让多通道渲染器还能维护的胶水。

### 为什么把着色器拆成多个文件？（入门）

想象 `scene.frag` 长到 5000 行——光照、阴影、天空、glTF 扩展、雾，全在一个文件里。改太阳颜色就要翻过粒子数学。**包含**让你像 C++ 头文件那样组织：

```text
scene.frag
  #include "scene_ubo.glsl"      ← camera + lights layout (must match C++)
  #include "ibl.glsl"            ← environment reflections
  #include "clustered_lights.glsl" ← punctual light loops
  #include "gltf_pbr_extensions.glsl"
```

每个 `.glsl` 文件仍然**一起**编译进一个 SPIR-V 模块——`#include` 是编译时的文本粘贴，不是运行时链接。

**给初学者的规则：**

1. **共享布局住在包含文件里**——`scene_ubo.glsl` 必须与 `SceneUniformGpu` 逐字节一致。
2. **改包含 → 重编依赖它的文件**——CMake 跟踪 `DEPENDS`，所以 `clustered_lights.glsl` 变了，`scene.frag.spv` 会重编。
3. **不要循环包含**——保持有向无环：ubo → 光照 → 主着色器。

glslang 报告“未定义标识符 `ubo`”时，是缺了包含，或顺序不对。

## 1b. 概念深入——场景通道的包含图与 CMake DEPENDS

### scene.vert——最小包含树

顶点阶段只需要帧布局和每次绘制的布局——不需要光照头：

```text
scene.vert
  ├── scene_ubo.glsl      → layout(set=0,binding=0) SceneUBO ubo
  └── scene_push.glsl     → layout(push_constant) Push push
```

两个文件都用包含守卫（`AFIRE_SCENE_UBO_GLSL`、`AFIRE_SCENE_PUSH_GLSL`），嵌套头重复包含时不会重新定义绑定。

### scene.frag——分层的包含栈

片元阶段先拉共享布局，再拉功能模块：

```glsl
// shaders/scene.frag (lines 19–29)
#include "scene_ubo.glsl"
#include "scene_push.glsl"
#include "clustered_lights.glsl"
#include "color_space.glsl"
#include "ibl.glsl"
#include "gltf_map_uv.glsl"
```

嵌套包含还会继续展开——`clustered_lights.glsl` 期望 UBO 头里的 `ubo.clusterGrid`；`ibl.glsl` 读 `ubo.iblParams` 和主文件里声明的采样器。顺序重要：任何引用 `ubo` 或 `push` 的文件之前，必须先有 UBO 和推送。

### CMake DEPENDS 镜像传递图

Afire 在每条自定义命令上列出共享头，这样任何修改都会使依赖的 SPIR-V 失效：

```cmake
# CMakeLists.txt (line 436)
DEPENDS ${SHADER}
        ${SHADER_DIR}/clustered_lights.glsl
        ${SHADER_DIR}/equirect.glsl
        ${SHADER_DIR}/ibl.glsl
        ${SHADER_DIR}/punctual_shadows.glsl
        ${SHADER_DIR}/scene_push.glsl
        ${SHADER_DIR}/scene_ubo.glsl
        ${SHADER_DIR}/post_common.glsl
```

注意 `scene.frag` 是传递包含 `punctual_shadows.glsl` 的，CMake 仍显式列出它——Ninja 不能从 GLSL 文本推断 `#include` 边。新增共享文件（例如 `gltf_pbr_extensions.glsl`）时，把它加进**每一个**包含它的 `add_custom_command` 的 DEPENDS，否则会发出过期的 `.spv`。

### 编译时粘贴，不是运行时链接

所有 `#include` 指令在 `glslangValidator` 发出 SPIR-V 之前展开成一个翻译单元。`.glsl` 文件没有单独的链接步骤——包含里的一个笔误会弄坏每一个拉它的着色器。手工编译有助于隔离哪个文件失败：

```bash
glslangValidator -V --target-env vulkan1.0 -Ishaders shaders/scene.frag -o /tmp/scene.frag.spv
```

## 2. 核心概念

### 在 Vulkan GLSL 里启用包含

```glsl
#version 450
#extension GL_GOOGLE_include_directive : require

#include "scene_ubo.glsl"
```

`glslangValidator` 相对 `-I` 目录解析路径。Afire 在 CMake 里传 `-Ishaders`：

```cmake
${GLSLANG_VALIDATOR} -V --target-env vulkan1.0 -I${SHADER_DIR} ${SHADER} -o ${SPV}
```

没有扩展和 `-I`，`#include` 会在编译时以“打不开包含文件”失败。

### 包含守卫

共享头使用 ifndef 守卫：

```glsl
#ifndef AFIRE_SCENE_UBO_GLSL
#define AFIRE_SCENE_UBO_GLSL
layout(std140, set = 0, binding = 0) uniform SceneUBO { ... } ubo;
#endif
```

在一个翻译单元里把同一个 UBO 包含两次会是重定义错误。守卫让包含顺序更宽容。

### Afire 的包含图（场景通道）

```text
scene.vert
  └── scene_ubo.glsl

scene.frag
  ├── scene_ubo.glsl
  ├── clustered_lights.glsl
  ├── color_space.glsl
  ├── ibl.glsl
  └── (punctual_shadows via clustered or frag — see repo)

shadow_depth.vert / .frag
  └── scene_ubo.glsl (viewProj, shadow matrices)

tonemap.frag
  └── post_common.glsl
```

| 文件 | 职责 |
|------|----------------|
| `scene_ubo.glsl` | 绑定 0 的帧 UBO |
| `clustered_lights.glsl` | SSBO 布局、簇迭代、衰减 |
| `color_space.glsl` | sRGB ↔ 线性、色调映射辅助 |
| `ibl.glsl` | 高光/漫反射环境采样 |
| `punctual_shadows.glsl` | 点光/聚光阴影图集采样 |
| `post_common.glsl` | 共享的后处理 uniform 和推送 |
| `sprite_instance.glsl` | 每个精灵的实例数据布局 |

### 跨通道共享绑定

`shadow_depth.vert` 包含 `scene_ubo.glsl` 时，描述符集 0 的 `set` 和 `binding` 编号**必须**与 `scene.vert` 相同。阴影通道的描述符布局只需要绑定 0（UBO），不需要绑定 1（纹理）——但 UBO 块定义必须逐字节一致。

不匹配的症状：阴影贴图深度错了，颜色通道看起来却正常——只有阴影着色器用了另一份头拷贝时，`viewProj` 或 `worldToShadowClip` 才会在错误偏移上被读取。

### 包含文件里的函数与内联代码

Afire 把**可复用函数**放进包含：

```glsl
// color_space.glsl (conceptual)
vec3 afireSrgbToLinear(vec3 c) { ... }
```

主着色器文件保留**编排**——`main()` 调用 `evaluateClusteredLights()`、`sampleIbl()` 等。经验法则：两个 `.frag` 文件都需要它，就挪到 `.glsl` 包含里。

### CMake DEPENDS 与过期的 SPIR-V

`add_custom_command` 必须列出每一个被包含的文件：

```cmake
DEPENDS ${SHADER} ${SHADER_DIR}/scene_ubo.glsl ${SHADER_DIR}/clustered_lights.glsl ...
```

Ninja 用 DEPENDS 做增量构建。漏掉 `ibl.glsl` → 改了 IBL → `scene.frag.spv` 的时间戳比头更旧 → 运行时加载过期 SPIR-V → 花几个小时调试“IBL 改了却什么都没发生”。

### 包含深度与循环依赖

GLSL 没有标准的 `#pragma once`——用守卫。避免：

```text
a.glsl includes b.glsl
b.glsl includes a.glsl  // error
```

Afire 保持 **DAG**：叶子头（`scene_ubo.glsl`）没有包含；中层（`clustered_lights.glsl`）可以包含 UBO；顶层 `.frag` 包含中层。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 用在哪里。

### 扁平的 shaders/ 目录

**概念：** `-Ishaders` 解析

**决策：** 所有包含和阶段文件放在一起，没有嵌套的 `shaders/common/`

**原因：** CMake DEPENDS 的通配简单；包含路径短，写成 `"scene_ubo.glsl"`。

**在 Afire 中：** 仓库的 `shaders/` 根。

### scene_ubo.glsl 作为唯一的 UBO 来源

**概念：** 跨通道共享绑定

**决策：** 从不在阶段文件里内联重新声明 `SceneUBO`

**原因：** 更新 656 字节布局只有一处；所有通道保持对齐。

**在 Afire 中：** 被场景、阴影及相关阶段包含。

### 把光照拆成簇 + ibl + 阴影

**概念：** 函数与内联

**决策：** 按功能域拆文件，不按着色器阶段拆

**原因：** 改 IBL 不必编辑簇迭代；审阅者更快找到代码。

**在 Afire 中：** `clustered_lights.glsl`、`ibl.glsl`、`punctual_shadows.glsl`。

### 显式 DEPENDS 列表，不用通配

**概念：** CMake DEPENDS

**决策：** 在 CMake 的 foreach 循环里手写包含列表

**原因：** `file(GLOB)` 在重新配置之前会漏掉新文件；显式列表在加包含时会让审阅失败，从而被发现。

**在 Afire 中：** `CMakeLists.txt` 的着色器自定义命令块。

### 二维通道用 sprite_instance.glsl

**概念：** 包含图

**决策：** 二维精灵着色器包含与场景 UBO 分开的实例布局头

**原因：** 管线布局不同——把多种布局混进一个巨型头会造成绑定混乱。

**在 Afire 中：** `sprite_instance.glsl` 只被精灵的 vert/frag 使用。

## 4. 实现走读

### 本章涉及的 Afire 文件

- `shaders/*.glsl`（全部包含头）
- `shaders/scene.frag`（包含链的顶端）
- `CMakeLists.txt`（`SHADER_SOURCES`、DEPENDS）
- `shaders/shadow_depth.vert`（最小包含例子）

### 步骤 1——抽出一个辅助函数

把 `scene.frag` 里的一个函数挪到新的 `my_debug.glsl`：

```glsl
#ifndef AFIRE_MY_DEBUG_GLSL
#define AFIRE_MY_DEBUG_GLSL
vec3 heatmap(float t) { return vec3(t, 1.0 - t, 0.0); }
#endif
```

在 `scene.frag` 里 `#include "my_debug.glsl"`。把文件加进 CMake DEPENDS。

### 步骤 2——验证重编

只碰 `my_debug.glsl`。跑 `ninja scene.frag.spv`——必须重编。碰无关文件——必须不重编。

### 步骤 3——阴影通道对齐

打开 `shadow_depth.vert`。确认它包含 `scene_ubo.glsl` 并使用 `ubo.viewProj`——和场景通道同一个符号。

### 步骤 4——故意失败

去掉 `scene_ubo.glsl` 的包含守卫，在一个文件里包含两次——读 glslang 的重定义错误，再把守卫加回去。

### 步骤 5——画出图

在纸上画你引擎的包含 DAG。标出每个头假定哪些描述符（set/binding）。

## 5. 与引擎其余部分的关系

**第 4** 章定义了 `scene_ubo.glsl` 的内容。**第 5 部分**扩展 `punctual_shadows.glsl`。**第 8 部分**使用 `post_common.glsl`。每个新通道都应当**包含，而不是复制**共享布局。

好的包含让 500 行的 `scene.frag` 仍然可读，又不必在十个通道里重复 500 行。

## 6. 陷阱与调试

- **找不到包含**——`-I` 路径不对；用 `-Ishaders` 手工跑 glslang。
- **SPIR-V 过期**——缺 CMake DEPENDS；`touch scene.frag` 是强制重编的权宜之计。
- **两个头里的 UBO 不同**——永远不要分叉 `scene_ubo.glsl`；扩展原件。
- **宏泄漏**——在包含里 `#define` 却没有守卫命名空间；优先用带前缀的名字 `AFIRE_*`。
- **MoltenVK 包含路径**——路径里的空格会弄坏某些工具链；着色器目录保持简单。

## 7. 练习

1. 列出所有包含 `scene_ubo.glsl` 的文件（在 Afire 仓库里 grep）。
2. 加一个共享的 `constants.glsl`，里面放 `const float PI`——从 `scene.frag` 去掉重复。
3. 去掉一条 DEPENDS，改头文件，确认过期行为，再修好。
4. 做最小的 `debug_flat.frag`，只包含 `color_space.glsl`，输出线性灰。
5. 比较编译时间：单体 `scene.frag` 与当前包含结构（预期相近；包含只在编译时发生）。

## 小结

Afire 通过带守卫的 `.glsl` 头，从阶段文件包含，共享 UBO 布局、光照、色彩空间和 IBL。启用 `GL_GOOGLE_include_directive`，给 glslang 传 `-Ishaders`，并在 CMake DEPENDS 里列出每个头。把包含图当成 API 契约的一部分——纪律和 C++ 头文件一样。

---

下一章：[深度测试与面剔除](07-depth-culling-chi.md)。
