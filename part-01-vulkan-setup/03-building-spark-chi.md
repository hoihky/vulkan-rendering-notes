# 编译参考工程

> **同步动手里程碑：** SparkDemo 能在你的机器上编译并跑起来；你知道着色器、资源和引擎可执行文件各在哪里。

**你将学会：**

- 在 macOS、Linux 或 Windows 上装好 Spark 的工具链依赖。
- 配置 CMake 预设，并看懂输出路径。
- 找到引擎期望的 SPIR-V 着色器和运行时资源目录。

## 1. 我们要解决的问题

参考工程编不过，你就没法跟着书做。在碰 Vulkan 理论之前，你需要一份**可复现的 Spark 构建**：编译器、Vulkan SDK、CMake，以及第一次拉取依赖时的网络。

这一章很实际。在你自己的机器上把每一步走完。当 SparkDemo 弹出窗口（哪怕是空白或只是清屏颜色），第 I 部分后面的 Vulkan 章节就有一个正在跑的目标可以对照。

## 1b. 概念深挖 —— Spark 从构建到运行的管线

### 为什么着色器在构建时编译，而不是在发布时

Spark 把 SPIR-V 当成**构建产物**，而不是源码树里的常量。GLSL 放在 `shaders/` 下；CMake 的自定义目标 `SparkShaders` 对每个 `.vert` 和 `.frag` 调用 `glslangValidator`，把 `.spv` 写进构建树。引擎目标依赖 `SparkShaders`，所以改了着色器会在链接之前重新编译——你不会在不知情的情况下拿着过期字节码去跑。

运行时路径作为编译定义烤进去：`SPARK_SHADER_SPV_DIR` 指向生成的 SPIR-V 目录；`SPARK_BUILD_ASSETS_DIR` 指向拷过去的字体、纹理和截图输出。因此 `./cmake-build-debug/SparkDemo` 相对可执行文件就能找到一切，不必设环境变量——CI 和同事拿到的布局是一样的。第 II 部分里，`VulkanSpvShaderLoader` 在创建 `VkShaderModule` 时把 `SPARK_SHADER_SPV_DIR` 和文件名拼在一起。

资源走同一条路：CMake 的 `file(COPY ...)` 把运行时文件放进构建目录下的 `spark_runtime_assets/`。第一次配置可能会用 FetchContent 拉取 GLFW，并下载字体——第一次跑需要网络，这是预期行为。

### 从构建预设到运行时布局

| CMake 预设 | 二进制目录 | 关键宏 |
|--------------|------------|------------|
| `debug` | `cmake-build-debug/` | `SPARK_BUILD_ASSETS_DIR`、`SPARK_SHADER_SPV_DIR` |
| `editor-debug` | `cmake-build-editor/` | 同一模式；目标集更瘦 |

```text
cmake --preset debug
cmake --build cmake-build-debug
        │
        ├─► SparkShaders  →  cmake-build-debug/.../shaders/*.spv
        ├─► file(COPY)    →  cmake-build-debug/spark_runtime_assets/
        └─► SparkDemo     →  links engine + depends on SparkShaders
```

### SPIR-V 生成规则（一个着色器文件 → 一个 `.spv`）

```cmake
# CMakeLists.txt (lines 432–443)
    add_custom_command(
            OUTPUT ${SPV}
            COMMAND ${CMAKE_COMMAND} -E make_directory ${SPV_DIR}
            COMMAND ${GLSLANG_VALIDATOR} -V --target-env vulkan1.0 -I${SHADER_DIR} ${SHADER} -o ${SPV}
            DEPENDS ${SHADER} ${SHADER_DIR}/clustered_lights.glsl ...
            COMMENT "SPIR-V: ${NAME_WE}.${EXT_NO_DOT}"
            VERBATIM
    )
    list(APPEND SPV_FILES ${SPV})
endforeach ()

add_custom_target(SparkShaders DEPENDS ${SPV_FILES})
```

共享的 `.glsl` 包含文件列在 `DEPENDS` 里，所以改了 `scene_ubo.glsl`，每个 `#include` 它的着色器都会重编。

### 运行时加载器从构建树读取

```cpp
// src/spark/render/gpu/VulkanSpvShaderLoader.cpp (lines 12–18)
Array<char> VulkanSpvShaderLoader::ReadSpvFile(const char* filename) const {
    Utf8String pathUtf(SPARK_SHADER_SPV_DIR);
    pathUtf.AppendUtf8("/");
    pathUtf.AppendUtf8(filename);
    FILE* file = std::fopen(pathUtf.CStr(), "rb");
    if (file == nullptr) {
        throw std::runtime_error(std::string("failed to open shader: ") + pathUtf.CStr());
    }
```

如果第 II 部分抛出 “failed to open shader”，把这条路径和 `find cmake-build-debug -name '*.spv'` 对一下。

### 预设把调试工作流钉死

```json
// CMakePresets.json (lines 8–18)
  "configurePresets": [
    {
      "name": "debug",
      "displayName": "Debug (SparkDemo)",
      "description": "Default CLion profile: SparkDemo",
      "binaryDir": "${sourceDir}/cmake-build-debug",
      "cacheVariables": {
        "CMAKE_BUILD_TYPE": "Debug",
        "SPARK_BUILD_DEMO": "ON",
        "SPARK_BUILD_INTEROP": "ON"
      }
    }
```

能编过，才是后面每一个 Vulkan 里程碑的地基——如果这里配置失败，先修工具链，再去读实例创建。

## 2. 核心概念

### 工具链要求

| 工具 | 最低要求 | 用途 |
|------|---------|----------|
| CMake | 3.28 | 预设、着色器自定义目标 |
| C++ 编译器 | C++23 | Spark 引擎代码 |
| Vulkan SDK | 最新稳定版 | 加载器、验证层、`glslangValidator` |
| Git + 网络 | — | 第一次配置时的 GLFW FetchContent、字体、示例资源 |

配置之前先核对：

```bash
cmake --version
glslangValidator --version
vulkaninfo --summary   # or vkvia on some systems
```

如果找不到 `glslangValidator`，安装 [Vulkan SDK](https://vulkan.lunarg.com/)，并把它的 `bin` 目录加进 `PATH`。

### CMake 预设与构建树

Spark 用 **CMake 预设**，让 IDE 和命令行构建共用同一套标志：

```bash
cmake --preset debug
cmake --build cmake-build-debug -j
./cmake-build-debug/SparkDemo
```

| 预设 | 输出目录 | 主要目标 |
|--------|------------|-------------|
| `debug` | `cmake-build-debug/` | `SparkDemo`、测试 |
| `editor-debug` | `cmake-build-editor/` | 只有 `SparkEditor`（更瘦） |

debug 预设定义了 `SPARK_BUILD_ASSETS_DIR` 和 `SPARK_SHADER_SPV_DIR` 这类宏，它们指向构建树——正在跑的二进制从那里加载着色器和字体，而不是从源码目录。

### 着色器构建管线

Spark 不会在 git 里为每个平台都放好预编译的 SPIR-V。CMake 建一个 `SparkShaders` 目标，对 `shaders/` 下每个 `.vert`、`.frag` 以及被包含的 `.glsl` 运行 `glslangValidator`。引擎可执行文件依赖 `SparkShaders`，所以改了着色器会在链接之前重新编译。

运行时路径是：`SPARK_SHADER_SPV_DIR` → `VulkanSpvShaderLoader` → `VkShaderModule`。如果后面几部分看到黑屏，先检查二进制旁边的着色器输出目录里有没有 `.spv` 文件。

### 资源与截图

运行时资源（字体、模型、纹理）由 CMake 拷进构建目录。截图和录像默认落在 `SPARK_BUILD_ASSETS_DIR` 下：

- `screenshots/` —— SparkDemo 里按 F12
- `recordings/` —— F9 录像

知道这些路径，核对第 I 部分里程碑时才有依据（“呈现到底跑了没有？”）。

### SparkDemo 是启动器

`SparkDemo` 不是单一款游戏——它是许多 `IGame` 示例的**启动器**（三维迷宫、材质展示、二维平台跳跃，等等）。第 I 部分只需要任何一个能打开窗口的模式。后面的部分会按名字点具体示例；现在跑默认的，或从菜单里选 “3D” 模式即可。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 在哪里落实。

### 用 FetchContent 获取 GLFW

**对应概念：** 工具链要求

**决策：** 在配置时下载 GLFW，而不是把子模块放进仓库

**原因：** 仓库更小，并且在各平台上钉住一个已知的 GLFW 版本。第一次跑 `cmake` 需要网络。

**在 Spark 里：** 根目录 `CMakeLists.txt` —— `FetchContent_Declare(glfw ...)`。

### 着色器是一个专门的 CMake 目标

**对应概念：** 着色器构建管线

**决策：** `add_custom_target(SparkShaders)`，并显式列出 `.spv` 输出

**原因：** Ninja / Make 需要具体的输出文件才能做增量。把 `.glsl` 包含文件列为 `DEPENDS`，共享头一变，SPIR-V 就会重编。

**在 Spark 里：** `CMakeLists.txt` —— `SparkShaders` 目标；引擎通过 `add_dependencies` 挂上它。

### 用编译定义给出构建目录里的资源根

**对应概念：** 资源与截图

**决策：** `SPARK_BUILD_ASSETS_DIR` 和 `SPARK_SHADER_SPV_DIR` 是编译期字符串

**原因：** 从构建树运行时不必设环境变量。CI 和同事拿到的路径都相对可执行文件，彼此一致。

**在 Spark 里：** `include/spark/config.hpp`（由 CMake 生成或定义）。

### 单独的编辑器预设

**对应概念：** CMake 预设

**决策：** `editor-debug` 只构建编辑器目标

**原因：** 做工具时不必编译每一个示例和测试，迭代更快。

**在 Spark 里：** `CMakePresets.json` —— `editor-debug` 预设。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Spark 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `CMakeLists.txt`
- `CMakePresets.json`
- `README.md`
- `shaders/`（源文件）
- `cmake-build-debug/SparkDemo`（输出的二进制）

### 第 1 步 —— 克隆并打开仓库

```bash
git clone <your-spark-remote> spark
cd spark
```

如果别处的脚本要用 `SPARK_ROOT`，就设上；对这本书来说，在 `vulkan-notes` 旁边放一个同级目录就够了：

```text
Projects/
  spark/
  vulkan-notes/
```

### 第 2 步 —— 用 debug 预设配置

```bash
cmake --preset debug
```

第一次运行会下载 GLFW，也可能拉取资源。如果配置在验证层上报错，安装 Vulkan SDK——Spark 在 Debug 构建里会打开验证。

### 第 3 步 —— 编译 SparkDemo

```bash
cmake --build cmake-build-debug -j$(nproc 2>/dev/null || sysctl -n hw.ncpu)
```

确认构建过程中 `SparkShaders` 有跑（干净构建时你应当看到 `glslangValidator` 被调用）。

### 第 4 步 —— 运行并确认窗口

```bash
./cmake-build-debug/SparkDemo
```

你应当得到一个 GLFW 窗口，以及示例菜单或场景。如果有的话，按 **F3** 切换 FPS 叠加层——这能确认第 1 章的主循环是活的。

### 第 5 步 —— 找到编译出来的 SPIR-V

```bash
find cmake-build-debug -name 'scene.vert.spv' 2>/dev/null | head -1
```

记下那个目录——`SPARK_SHADER_SPV_DIR` 指的就是那里。第 II 部分加载着色器失败时，把你的路径和这个位置对一下。

### 第 6 步 —— 截一张图

在 SparkDemo 里按 **F12**。到 `cmake-build-debug/.../screenshots/` 下找 PNG（路径用的是 `SPARK_BUILD_ASSETS_DIR`）。能存下一张截图，就证明交换链至少呈现过一帧。

## 5. 它和引擎其余部分如何衔接

后面每一章都假定你改了着色器或 C++ 之后还能重新编译。第 **III** 部分会深入 `SparkShaders` 的 CMake 规则。第 **II** 部分需要一个正在跑的二进制来显示三角形。全书都留一个终端页，随时可以跑 `cmake --build cmake-build-debug -j`。

## 6. 易错点与调试

- **找不到 `glslangValidator`** —— Vulkan SDK 的 `bin` 不在 `PATH` 上；先修好，再去调试 Vulkan 代码。
- **在错误的工作目录里跑 SparkDemo** —— 资源路径相对构建宏；始终从构建输出运行，或使用 `.run/` 里的 IDE 运行配置。
- **SPIR-V 过期** —— 如果着色器输出看起来不对，碰一下 `.frag` 再重建；确认 `SparkShaders` 跑过。
- **Apple Silicon** —— Spark 会设置可移植实例标志；使用 SDK 里的 MoltenVK；设备创建见 `SPARK_PLATFORM_APPLE`（第 7 章）。

## 7. 练习

1. 构建 `editor-debug` 预设，列出它有哪些目标，和完整 debug 相比差哪些。
2. 稍微改一下 `shaders/scene.frag` 的反照率色调，重建并运行——确认能看出变化。
3. 跑 `vulkaninfo`，记下你的 GPU 名字和 API 版本。
4. 读 `docs/ARCHITECTURE_AND_DEVELOPER_GUIDE.md` 的目录——给后面几部分留个书签。

## 小结

能编过的 Spark，是这本书的地基：CMake 预设、`SparkShaders`、构建目录里的资源，以及作为运行目标的 `SparkDemo`。你不是在背每一行 CMake——你是在确认，Vulkan 细节堆上来之前，你的机器已经能编译并运行这套参考引擎。

---

下一章：[引擎主循环](04-engine-loop-chi.md)。
