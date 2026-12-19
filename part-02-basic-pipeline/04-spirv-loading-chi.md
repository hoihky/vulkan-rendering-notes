# SPIR-V 着色器加载

> **跟着做的里程碑：** 你能顺着 GLSL 源码 → CMake `AfireShaders` → `VulkanSpvShaderLoader` → `VkShaderModule` 走通。

**你将学会：**

- 解释 Vulkan 为什么用离线 SPIR-V，而不是运行时编译 GLSL。
- 在运行时从构建目录加载 `.spv` 字节。
- 创建并销毁与管线寿命绑定的 `VkShaderModule`。

## 1. 要解决的问题

第 2 部分需要 GPU 程序。Vulkan 消费的是 **SPIR-V**——一种二进制中间表示——而不是运行时的 GLSL 源字符串。工作流是：

```text
Author GLSL → compile offline (glslangValidator) → load bytes → vkCreateShaderModule
```

这条管线如果又慢又手工，你就会回避改着色器。Afire 用 CMake 自动编译，并从 `AFIRE_SHADER_SPV_DIR` 加载。本章把这条路径写清楚，让着色器修改能可靠地出现在 AfireDemo 里。

## 1b. 概念深入——从 GLSL 到 VkShaderModule

### 离线编译、运行时加载——为什么 Afire 随构建产出 .spv

Vulkan 驱动消费 SPIR-V，不消费 GLSL 源码。Afire 的 CMake 目标 `AfireShaders` 在构建时对每个着色器跑 `glslangValidator -V`；引擎在启动时读二进制字节。这样运行时很快，CI 也能在任何绘制之前因语法错误失败：

```text
shaders/scene.vert  ──glslangValidator──►  cmake-build/shaders/scene.vert.spv
shaders/scene.frag ──glslangValidator──►  cmake-build/shaders/scene.frag.spv
                                              │
                                              ▼
                              VulkanSpvShaderLoader::ReadSpvFile
                                              │
                                              ▼
                                    vkCreateShaderModule
                                              │
                                              ▼
                              VkPipelineShaderStageCreateInfo (stage + "main")
```

`AfireEngine` 目标依赖 `AfireShaders`——一次干净构建总会在链接之前产出新的 SPIR-V。

### ReadSpvFile——由编译期定义拼出的绝对路径

`AFIRE_SHADER_SPV_DIR` 在编译时写死，加载器找 `.spv` 时不依赖工作目录：

```cpp
// src/afire/render/gpu/VulkanSpvShaderLoader.cpp (lines 12–41)
Array<char> VulkanSpvShaderLoader::ReadSpvFile(const char* filename) const {
    Utf8String pathUtf(AFIRE_SHADER_SPV_DIR);
    pathUtf.AppendUtf8("/");
    pathUtf.AppendUtf8(filename);
    FILE* file = std::fopen(pathUtf.CStr(), "rb");
    if (file == nullptr) {
        throw std::runtime_error(std::string("failed to open shader: ") + pathUtf.CStr());
    }
    // seek, read full file into Array<char>, fclose
    return buffer;
}
```

抛出 `failed to open shader` 几乎总是因为改了 GLSL 之后没有跑 `cmake --build`。

### CreateShaderModule——把 SPIR-V 当作 uint32 字流

Vulkan 要求 `codeSize` 能被 4 整除，`pCode` 指向 SPIR-V 魔数头（`0x07230203`）：

```cpp
// src/afire/render/gpu/VulkanSpvShaderLoader.cpp (lines 44–53)
VkShaderModule VulkanSpvShaderLoader::CreateShaderModule(const Array<char>& code) const {
    VkShaderModuleCreateInfo shaderModuleCreateInfo{};
    shaderModuleCreateInfo.sType = VK_STRUCTURE_TYPE_SHADER_MODULE_CREATE_INFO;
    shaderModuleCreateInfo.codeSize = code.GetSize();
    shaderModuleCreateInfo.pCode = reinterpret_cast<const std::uint32_t*>(code.GetData());
    VkShaderModule shaderModule = VK_NULL_HANDLE;
    if (vkCreateShaderModule(device, &shaderModuleCreateInfo, nullptr, &shaderModule) != VK_SUCCESS) {
        throw std::runtime_error("vkCreateShaderModule failed");
    }
    return shaderModule;
}
```

文件损坏导致的非法 SPIR-V 会在这里失败；glslang 没通过的 GLSL 根本到不了运行时。

### 模块接到管线创建上

`VulkanScenePipeline::CreateGraphicsPipeline` 加载两个阶段、创建模块，再交给 `vkCreateGraphicsPipelines`。销毁顺序是先管线、后模块——写在 `DestroyGraphicsPipeline` 里：

```cpp
// src/afire/render/scene/VulkanScenePipeline.cpp (lines 52–67)
    const Array<char> vertCode = shaders.ReadSpvFile("scene.vert.spv");
    const Array<char> fragCode = shaders.ReadSpvFile("scene.frag.spv");
    vertModule = shaders.CreateShaderModule(vertCode);
    fragModule = shaders.CreateShaderModule(fragCode);

    VkPipelineShaderStageCreateInfo vertShaderStage{};
    vertShaderStage.stage = VK_SHADER_STAGE_VERTEX_BIT;
    vertShaderStage.module = vertModule;
    vertShaderStage.pName = "main";
```

第 7 章的 `triangle.vert.spv` / `triangle.frag.spv` 走同一条加载路径，只是顶点输入状态为空。

## 2. 核心概念

### 为什么用离线 SPIR-V

| 做法 | 优点 | 缺点 |
|----------|------|------|
| 运行时编译 GLSL | 灵活 | 启动慢，依赖庞大的驱动编译器 |
| 离线 SPIR-V | 加载快，CI 可以校验着色器 | 多一步构建 |
| DXIL/Metallib（其他 API） | 平台最优 | 不是 Vulkan 的模型 |

发布 `.spv` 文件（或把字节嵌进程序）是正式 Vulkan 引擎的常规做法。

### glslangValidator 的调用

Afire 的 CMake 大致运行：

```bash
glslangValidator -V shaders/scene.vert -o cmake-build-debug/shaders/scene.vert.spv \
  --target-env vulkan1.0 -Ishaders
```

`-Ishaders` 用来解析 `#include "scene_ubo.glsl"`。自定义目标 `AfireShaders` 列出每一个 `.spv` 输出；引擎目标依赖它。

### VkShaderModuleCreateInfo

SPIR-V 是 `uint32_t` 字流：

```cpp
VkShaderModuleCreateInfo info{};
info.codeSize = bytes.size();
info.pCode = reinterpret_cast<const uint32_t*>(bytes.data());
vkCreateShaderModule(device, &info, nullptr, &module);
```

`codeSize` 必须是 4 的倍数。引用这些模块的管线销毁时（或关机时）再销毁模块。

### 着色器入口点

`VkPipelineShaderStageCreateInfo::pName` 是 GLSL 的 `main`，除非你用了别的 `OpEntryPoint` 名字。Afire 一律使用 `"main"`。

### 包含依赖

改了 `scene_ubo.glsl` 这类共享头时，CMake 必须把它列进 `DEPENDS`，依赖它的 `.vert` / `.frag` 才会重编。漏掉 DEPENDS 会留下过期的 SPIR-V——这是最难察觉的一类 bug，因为往往只有部分 uniform 变了。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 用在哪里。

### 每个设备一个 VulkanSpvShaderLoader

**概念：** VkShaderModule 的生命周期

**决策：** 小类持有 `VkDevice`，方法是 `ReadSpvFile` 和 `CreateShaderModule`

**原因：** 把 `AFIRE_SHADER_SPV_DIR` 的路径拼接和缺文件时的错误信息集中在一处。

**在 Afire 中：** `include/afire/render/gpu/VulkanSpvShaderLoader.hpp`。

### 路径来自编译期定义

**概念：** 离线 SPIR-V

**决策：** 宏 `AFIRE_SHADER_SPV_DIR` 指向构建输出的 `shaders/`

**原因：** 从 IDE 或命令行运行都能找到同一套相对布局，不必手工拷贝 `.spv`。

**在 Afire 中：** `afire/config.hpp` 加上 `VulkanSpvShaderLoader::ReadSpvFile`。

### 模块由管线类拥有

**概念：** 销毁顺序

**决策：** `VulkanScenePipeline` 保存 `vertModule` 和 `fragModule`，在 `DestroyGraphicsPipeline` 里销毁

**原因：** 管线引用模块；先毁管线再毁模块——顺序写在同一条析构路径里。

**在 Afire 中：** `VulkanScenePipeline::DestroyGraphicsPipeline`。

### 引导阶段用单独的三角形着色器

**概念：** 迭代工作流

**决策：** `shaders/` 里放 `triangle.vert` / `triangle.frag`，供最小绘制使用

**原因：** 学习时小着色器编译更快；场景着色器很大，还带包含文件。

**在 Afire 中：** `shaders/triangle.vert`、`shaders/triangle.frag`。

## 4. 实现走读

按顺序做。全书都在扩展同一套迷你引擎；Afire 是你可以编译、运行、对照差异的参考实现。

### 本章涉及的 Afire 文件

- `CMakeLists.txt` — `AfireShaders` 目标
- `src/afire/render/gpu/VulkanSpvShaderLoader.cpp`
- `shaders/triangle.vert`、`shaders/triangle.frag`
- `shaders/scene.vert`、`shaders/scene.frag`

### 步骤 1——最小三角形顶点着色器

Afire 的教程三角形**不需要**顶点缓冲——位置来自 `gl_VertexIndex`：

```glsl
// shaders/triangle.vert
#version 450

vec2 positions[3] = vec2[](
    vec2(0.0, -0.5),
    vec2(0.5, 0.5),
    vec2(-0.5, 0.5)
);

void main() {
    gl_Position = vec4(positions[gl_VertexIndex], 0.0, 1.0);
}
```

```glsl
// shaders/triangle.frag
#version 450
layout(location = 0) out vec4 outColor;
void main() {
    outColor = vec4(0.15, 0.55, 0.95, 1.0);
}
```

### 步骤 2——从磁盘读取 SPIR-V

```cpp
// src/afire/render/gpu/VulkanSpvShaderLoader.cpp (lines 12–41)
Array<char> VulkanSpvShaderLoader::ReadSpvFile(const char* filename) const {
    Utf8String pathUtf(AFIRE_SHADER_SPV_DIR);
    pathUtf.AppendUtf8("/");
    pathUtf.AppendUtf8(filename);
    FILE* file = std::fopen(pathUtf.CStr(), "rb");
    // seek, read full file into Array<char>, fclose
    return buffer;
}
```

如果抛出 `failed to open shader`，先跑 `cmake --build`，确认构建树里有 `.spv`。

### 步骤 3——创建着色器模块

```cpp
// VulkanSpvShaderLoader.cpp (lines 44–53)
VkShaderModule VulkanSpvShaderLoader::CreateShaderModule(const Array<char>& code) const {
    VkShaderModuleCreateInfo shaderModuleCreateInfo{};
    shaderModuleCreateInfo.sType = VK_STRUCTURE_TYPE_SHADER_MODULE_CREATE_INFO;
    shaderModuleCreateInfo.codeSize = code.GetSize();
    shaderModuleCreateInfo.pCode = reinterpret_cast<const std::uint32_t*>(code.GetData());
    VkShaderModule shaderModule = VK_NULL_HANDLE;
    if (vkCreateShaderModule(device, &shaderModuleCreateInfo, nullptr, &shaderModule) != VK_SUCCESS) {
        throw std::runtime_error("vkCreateShaderModule failed");
    }
    return shaderModule;
}
```

### 步骤 4——接到管线创建上

场景管线加载两个阶段：

```cpp
const Array<char> vertCode = shaders.ReadSpvFile("scene.vert.spv");
const Array<char> fragCode = shaders.ReadSpvFile("scene.frag.spv");
vertModule = shaders.CreateShaderModule(vertCode);
fragModule = shaders.CreateShaderModule(fragCode);
```

### 步骤 5——验证迭代循环

1. 改 `triangle.frag` 的颜色
2. `cmake --build cmake-build-debug -j`
3. 运行 AfireDemo
4. 确认颜色变了——没变就说明 `AfireShaders` 没重编；碰一下 CMake 或做一次干净构建。

## 5. 与引擎其余部分的关系

**第 3** 章在 `vkCreateGraphicsPipelines` 里消费这些模块。**第 3 部分**解释 `scene.vert` 和 `scene.frag` 里的 GLSL 细节。**第 7 部分**用 `triangle.*.spv` 做第一次绘制。

加载着色器并不光鲜——但加载坏了，后面每一个视觉里程碑都会卡住。

## 6. 陷阱与调试

- **拉取之后没有 .spv**——跑构建；SPIR-V 常常被 git 忽略。
- **工作目录不对**——`AFIRE_SHADER_SPV_DIR` 在编译时就是绝对路径；从构建输出路径运行。
- **包含文件过期**——把 `.glsl` 加进 CMake DEPENDS。
- **非法 SPIR-V**——glslang 在编译期报错；运行之前先修好。

## 7. 练习

1. 在根目录 `CMakeLists.txt` 里找到 `AfireShaders`——列出了多少个着色器输出？
2. 把 `scene.vert.spv` 的前 16 字节用十六进制打出来——认出 SPIR-V 魔数 `0x07230203`。
3. 故意弄坏 GLSL 语法——确认构建在编译期失败，而不是在 `vkCreateShaderModule` 失败。
4. 给 `triangle.frag` 加一行注释——量一下重编时间，给迭代预算一个数。

## 小结

Vulkan 把 SPIR-V 字节装进 `VkShaderModule`。Afire 用 CMake 离线编译 GLSL，从 `AFIRE_SHADER_SPV_DIR` 读取 `.spv`，再把模块挂到图形管线上。先把编译—运行循环做快，再去画网格。

---

下一章：[顶点缓冲与索引缓冲](05-vertex-index-buffers-chi.md)。
