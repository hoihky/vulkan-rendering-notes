# 着色器构建管线

> **跟着做的里程碑：** 你能从 `shaders/scene.vert` 的一次 GLSL 修改，追到 CMake `AfireShaders`，再到运行时的 `vkCreateShaderModule`。

**你将学会：**

- 解释 Vulkan 为什么用离线 SPIR-V，而不是运行时编译 GLSL。
- 配置 CMake，让着色器修改自动重编。
- 诊断缺失的 `.spv` 文件和过期的包含依赖。

## 1. 要解决的问题

第 2 部分加载了 SPIR-V 字节并创建了管线。第 3 部分是你**编写**这些程序的地方。编译循环如果很痛苦——路径不对、忘了重编、头文件悄悄过期——你就会回避着色器工作，渲染器在画面上停住。

Afire 的工作流是业界标准模式：

```text
Edit GLSL → glslangValidator (-V) → .spv in build tree → VkShaderModule → VkPipeline
```

本章把每一步写清楚。把 `CMakeLists.txt` 第 294 行附近和 `shaders/scene.vert` 并排打开。目标是可靠的**编辑—编译—运行**循环，用秒计，不用分钟计。

### 什么是着色器？（完全入门）

**着色器**是跑在 **GPU** 上、不在 CPU 上的小程序。Afire 为三维网格用两种：

| 着色器 | 跑多少次 | 工作 |
|--------|---------------------|-----|
| **顶点** | 每个顶点一次 | 把角点移到屏幕上；把 UV/法线传给下一阶段 |
| **片元** | 每个像素大约一次 | 选出最终颜色；光照、纹理、阴影 |

你用 **GLSL**（OpenGL 着色语言）写着色器，并遵守 Vulkan 的规则。CPU 从不直接执行这段代码——它被编译成 **SPIR-V** 字节码，装进 `VkShaderModule`，再绑到 `VkPipeline` 上。

```text
You edit scene.frag (GLSL text)
  → CMake runs glslangValidator
  → scene.frag.spv (binary SPIR-V)
  → vkCreateShaderModule at startup / pipeline create
  → GPU executes during vkCmdDrawIndexed
```

### 为什么不在运行时编译 GLSL？

OpenGL 在你调用 `glCompileShader` 时编译着色器。Vulkan **要求**离线 SPIR-V，因为：

1. **启动更快**——热路径上没有驱动编译器。
2. **错误确定**——编译在构建时失败，而不是玩家启动时。
3. **跨厂商一致**——SPIR-V 是契约；驱动从那里开始优化。

如果缺少 `scene.vert.spv`，Afire 会在创建管线时抛出——检查 CMake 构建是否跑过 `AfireShaders` 目标。

### 你的第一次着色器修改工作流

1. 打开 `shaders/triangle.frag`（或 `scene.frag`）。
2. 把 `outColor = vec4(1, 0, 0, 1)` 改成绿色。
3. 重编工程（`cmake --build`——会触发 SPIR-V 重新生成）。
4. 跑 AfireDemo——确认颜色变了。
5. 没变的话，你是从错误的构建目录加载了过期的 `.spv`。

## 1b. 概念深入——AfireShaders 的 CMake 图与入口

### 正式构建里的编译循环

Afire 根目录的 `CMakeLists.txt` 定位 `glslangValidator`，把 `.spv` 写到 `${CMAKE_BINARY_DIR}/shaders/`，并接上汇总目标 `AfireShaders`，让 `AfireEngine` 总是先构建着色器：

```cmake
# CMakeLists.txt (lines 404–443)
set(SHADER_DIR ${CMAKE_CURRENT_SOURCE_DIR}/shaders)
set(SPV_DIR ${CMAKE_CURRENT_BINARY_DIR}/shaders)

set(SHADER_SOURCES
        ${SHADER_DIR}/scene.vert
        ${SHADER_DIR}/scene.frag
        ${SHADER_DIR}/shadow_depth.vert
        ${SHADER_DIR}/particle.vert
        ${SHADER_DIR}/particle.frag
        # sprite, text, UI, tonemap, post_process ...
)
foreach (SHADER ${SHADER_SOURCES})
    add_custom_command(
            OUTPUT ${SPV}
            COMMAND ${GLSLANG_VALIDATOR} -V --target-env vulkan1.0 -I${SHADER_DIR} ${SHADER} -o ${SPV}
            DEPENDS ${SHADER} ${SHADER_DIR}/scene_ubo.glsl ${SHADER_DIR}/scene_push.glsl ...
    )
endforeach ()
add_custom_target(AfireShaders DEPENDS ${SPV_FILES})
```

`-I${SHADER_DIR}` 让 `#include "scene_ubo.glsl"` 能解析——没有它，即使 `scene.vert` 本身合法，离线编译也会失败。

### scene.vert 与 scene.frag——主 SPIR-V 对

两个入口着色器都启用 Google 包含扩展，并在阶段专用代码之前拉入共享布局：

```glsl
#version 450
#extension GL_GOOGLE_include_directive : require

#include "scene_ubo.glsl"
#include "scene_push.glsl"
```

`scene.vert` 声明八个顶点 location（从位置到顶点颜色）、绑定 2 上的蒙皮 SSBO，以及十一路插值输出。`scene.frag` 镜像这些输入，在绑定 1 加上 `sampler2DArray`，并包含光照头文件（`clustered_lights.glsl`、`ibl.glsl` 等）。`VulkanScenePipeline` 在运行时加载得到的 `scene.vert.spv` 和 `scene.frag.spv`——`SHADER_SOURCES` 里的其他文件都为自己的通道走同一条离线编译路径。

### 共享头必须出现在 DEPENDS 里

改了 `scene_ubo.glsl` 或 `scene_push.glsl`，却没把它们列进自定义命令的 `DEPENDS`，磁盘上就会留下过期的 SPIR-V。Ninja 只重编列出的依赖变了的输出。GLSL 改了画面却没变时，先查被改的文件是否在 DEPENDS 列表里，再怀疑运行时逻辑。

## 2. 核心概念

### GLSL 450 与 Vulkan 语义

Afire 着色器以这些开头：

```glsl
#version 450
#extension GL_GOOGLE_include_directive : require
```

Vulkan GLSL 和 OpenGL GLSL 不同：

| OpenGL 习惯 | Vulkan 替换 |
|--------------|-------------------|
| `gl_FragColor` | `layout(location = 0) out vec4 outColor` |
| 隐式 uniform | `layout(set = N, binding = M)` |
| 旧的 `texture2D()` | `sampler2DArray` + 显式集合 |
| 运行时编译 | 只有离线 SPIR-V |

`GL_GOOGLE_include_directive` 启用 `#include "scene_ubo.glsl"`——共享 UBO 声明，不必复制粘贴。

### SPIR-V 作为 GPU ISA 的前端

SPIR-V 是**二进制中间表示**——不是机器码，也不是给人编辑的。驱动把 SPIR-V JIT 成 GPU 指令。好处：

- **启动快**——启动时没有驱动着色器编译器
- **CI 确定**——编译失败发生在构建时
- **跨厂商**——同一份 SPIR-V 二进制跑在 NVIDIA、AMD、Apple（经 MoltenVK）上

代价：每次改 GLSL 都要重跑 `glslangValidator`。

### Afire 使用的 glslangValidator 标志

```bash
glslangValidator -V --target-env vulkan1.0 -Ishaders scene.vert -o scene.vert.spv
```

| 标志 | 含义 |
|------|---------|
| `-V` | 输出 SPIR-V（不是 SPIR-V 汇编文本） |
| `--target-env vulkan1.0` | Vulkan 内存模型和内建变量 |
| `-Ishaders` | `#include` 的搜索路径 |
| `-o` | 输出 `.spv` 路径 |

`--target-env` 错了，可能改变 `gl_Position` 约定或关掉扩展。

### CMake 自定义命令与 AfireShaders 目标

每个着色器源有一条 `add_custom_command`，在 `${CMAKE_BINARY_DIR}/shaders/` 里产出一个 `.spv`。汇总目标 `AfireShaders` 依赖全部输出。`AfireEngine` 依赖 `AfireShaders`——链接引擎会**强迫**着色器先构建。

关键：`DEPENDS` 必须列出**被包含的** `.glsl` 文件。改了 `scene_ubo.glsl` 却没把它列进 DEPENDS，Ninja 不会重编 `scene.vert.spv`——这是最烦人的过期构建 bug 之一。

### 运行时路径 AFIRE_SHADER_SPV_DIR

编译时 Afire 把 `AFIRE_SHADER_SPV_DIR` 定义成构建输出的着色器目录。`VulkanSpvShaderLoader::ReadSpvFile("scene.vert.spv")` 打开：

```text
<build-dir>/shaders/scene.vert.spv
```

从错误的工作目录运行可执行文件没关系——路径在 CMake 配置时（针对你用的预设）就写死了。

### 模块寿命与管线寿命

`vkCreateGraphicsPipelines` 之后可以销毁 `VkShaderModule`，**只要**你保住管线——驱动已经拷走相关部分。Afire 把模块留到 `DestroyGraphicsPipeline`，方便重载调试。两种模式都合法；知道你的引擎用哪一种。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 用在哪里。

### 在 CMake 里离线编译，运行时从不编译

**概念：** SPIR-V 作为 ISA 前端

**决策：** 发布版和开发版都没有运行时 GLSL 编译器

**原因：** 错误可预期，CMake 正确之后迭代更快，可执行文件更小。

**在 Afire 中：** 根目录 `CMakeLists.txt`——缺少时 `find_program(GLSLANG_VALIDATOR)` 让配置失败。

### 共享头上显式的包含 DEPENDS

**概念：** CMake 自定义命令

**决策：** `DEPENDS` 列出 `scene_ubo.glsl`、`clustered_lights.glsl`、`ibl.glsl` 等

**原因：** 只改头文件也必须让所有包含它的阶段失效。

**在 Afire 中：** `foreach (SHADER ...)` 自定义命令的 DEPENDS，第 334 行。

### VulkanSpvShaderLoader 抽象

**概念：** 运行时的 AFIRE_SHADER_SPV_DIR

**决策：** 一个类为所有通道读字节并创建模块

**原因：** 路径逻辑和错误信息只住一处；场景、精灵和 UI 通道共用它。

**在 Afire 中：** `src/afire/render/gpu/VulkanSpvShaderLoader.cpp`。

### .vert 和 .frag 分成两个 SPIR-V 文件

**概念：** 模块与管线

**决策：** 每条图形管线两个模块，不是一个合并的二进制块

**原因：** Vulkan 创建管线时期望按阶段给模块；跨片元变体复用顶点的情况很少。

**在 Afire 中：** `VulkanScenePipeline` 加载 `scene.vert.spv` 和 `scene.frag.spv`。

### 钉死 target-env vulkan1.0

**概念：** glslangValidator 标志

**决策：** 与 `VkApplicationInfo::apiVersion` 策略对齐（Afire 实例目标是 1.3，着色器用 vulkan1.0 环境）

**原因：** glslang 特性集保持保守；避免在较老的校验上出意外。

**在 Afire 中：** CMake 的 `-V --target-env vulkan1.0`。

## 4. 实现走读

按顺序做。全书都在扩展同一套迷你引擎；Afire 是你可以编译、运行、对照差异的参考实现。

### 本章涉及的 Afire 文件

- `CMakeLists.txt`（第 294–341 行）
- `src/afire/render/gpu/VulkanSpvShaderLoader.cpp`
- `shaders/scene.vert`、`shaders/scene.frag`
- `shaders/scene_ubo.glsl`
- `src/afire/render/scene/VulkanScenePipeline.cpp`

### 步骤 1——核对工具链

```bash
which glslangValidator
glslangValidator --version
```

没有的话，安装 [Vulkan SDK](https://vulkan.lunarg.com/)，并确保 `VULKAN_SDK/bin` 在 `PATH` 上。

### 步骤 2——阅读 CMake 着色器循环

```cmake
# CMakeLists.txt (lines 306–339, structure)
set(SHADER_SOURCES
        ${SHADER_DIR}/scene.vert
        ${SHADER_DIR}/scene.frag
        # shadow, particle, sprite, UI, tonemap ...
)
foreach (SHADER ${SHADER_SOURCES})
    # scene.vert → shaders/scene.vert.spv
    add_custom_command(
            OUTPUT ${SPV}
            COMMAND ${GLSLANG_VALIDATOR} -V --target-env vulkan1.0 -I${SHADER_DIR} ${SHADER} -o ${SPV}
            DEPENDS ${SHADER} ${SHADER_DIR}/scene_ubo.glsl ...
    )
endforeach ()
add_custom_target(AfireShaders DEPENDS ${SPV_FILES})
add_dependencies(AfireEngine AfireShaders)
```

**跟着做：** 在 `scene.frag` 里加一行注释，运行 `cmake --build cmake-build-debug --target AfireShaders`。确认只有受影响的 `.spv` 重编。

### 步骤 3——手工编译（调试用）

CMake 路径把你搞糊涂时，手工编一个文件：

```bash
cd /path/to/afire
glslangValidator -V --target-env vulkan1.0 -Ishaders shaders/scene.vert -o /tmp/scene.vert.spv
```

语法错误会打出行号——比跑整个引擎更快。

### 步骤 4——运行时加载

```cpp
// VulkanSpvShaderLoader.cpp (lines 12–53)
Array<char> VulkanSpvShaderLoader::ReadSpvFile(const char* filename) const {
    Utf8String pathUtf(AFIRE_SHADER_SPV_DIR);
    pathUtf.AppendUtf8("/");
    pathUtf.AppendUtf8(filename);
    // fopen, fread entire file ...
}

VkShaderModule VulkanSpvShaderLoader::CreateShaderModule(const Array<char>& code) const {
    VkShaderModuleCreateInfo info{};
    info.codeSize = code.GetSize();
    info.pCode = reinterpret_cast<const uint32_t*>(code.GetData());
    vkCreateShaderModule(device, &info, nullptr, &shaderModule);
}
```

SPIR-V 魔数的第一个字：`0x07230203`——十六进制转储时的有用健全性检查。

### 步骤 5——挂到管线上

```cpp
// VulkanScenePipeline.cpp (lines 52–67)
const Array<char> vertCode = shaders.ReadSpvFile("scene.vert.spv");
const Array<char> fragCode = shaders.ReadSpvFile("scene.frag.spv");
vertModule = shaders.CreateShaderModule(vertCode);
fragModule = shaders.CreateShaderModule(fragCode);
// VkPipelineShaderStageCreateInfo for VERTEX and FRAGMENT stages ...
```

改 GLSL 需要：重编 SPIR-V → 重建**管线**（重载后模块可以是新句柄，也可以是同一句柄）。

### 步骤 6——迭代清单

1. 编辑 `shaders/scene.frag`
2. `cmake --build cmake-build-debug -j`
3. 跑 AfireDemo（除非往 `SHADER_SOURCES` 加了新着色器文件，否则不必重新配置）
4. 改动看不见时用 RenderDoc 抓帧——核对管线时间戳

## 5. 与引擎其余部分的关系

**第 2** 章拆开 `scene.vert` 的顶点处理。**第 4** 章把 CPU 的 `SceneUniformGpu` 和 `scene_ubo.glsl` 对齐。**第 4 部分**在 `scene.frag` 绑定 1 上加纹理采样。

构建管线是基础设施——投一次，每个通道都用（阴影、粒子、UI、色调映射）。

## 6. 陷阱与调试

- **`failed to open shader`**——SPIR-V 从没构建，或 `AFIRE_SHADER_SPV_DIR` 不对；重编 `AfireShaders`。
- **改了 .glsl，画面没变**——缺 DEPENDS；碰一下 `.vert` 或做干净构建。
- **`vkCreateShaderModule` 失败**——文件损坏；重编；检查 git 有没有提交坏掉的 SPIR-V。
- **新的着色器没进 SHADER_SOURCES**——CMake 永远不会编译它。
- **包含路径不对**——`#include "scene_ubo.glsl"` 需要 `-Ishaders`。

## 7. 练习

1. 把 `shaders/debug_magenta.frag` 加进 `SHADER_SOURCES`，编译，在测试架里加载。
2. 故意弄坏 `scene.vert` 语法——抓住 glslang 的错误输出。
3. 把 `scene.vert.spv` 前 16 字节用十六进制打出来——找到魔数和版本字。
4. 列出 DEPENDS 里全部 `.glsl` 文件——你在包含里用到、却漏掉的有哪些？
5. 量墙钟时间：Ninja 下全量重编对比单个着色器重编。

## 小结

Afire 编写 GLSL 450，经 CMake `AfireShaders` 编译成 SPIR-V，用 `VulkanSpvShaderLoader` 加载字节，创建图形管线时挂上模块。掌握包含文件的 DEPENDS 和 `AFIRE_SHADER_SPV_DIR`——第 3 部分其余内容都假定这条循环可靠工作。

---

下一章：[顶点着色器基础](02-vertex-shader-chi.md)。
