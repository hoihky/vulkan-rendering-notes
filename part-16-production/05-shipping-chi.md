# 游戏模板

> **跟着做的里程碑：** 发行配置构建出的分支游戏能启动，没有 ImGui，也没有校验层。

**本节你会学到：**

- 把一个 Afire 演示分叉成单入口的发行游戏模板。
- 运行时套用画质预设，不必重编。
- 为发行构建剥掉校验、ImGui 和脚本。

## 1. 我们要解决的问题

这本书搭的是一套**能力栈**。上线需要的是**发行形态**的工程：一个游戏入口、画质预设、开发工具可选，并且对缩放、加载和关闭做过冒烟测试。

Afire 的演示外壳证明子系统能工作。本章把它压成 **MyGame.exe**：同一套渲染器，菜单更少，资源已打包，CMake 标志按发行来。

里程碑：构建 `MyGame` 目标，从安装目录启动（不是源码树），校验关掉，玩 60 秒。

## 1b. 概念深挖 — 演示外壳和 MyGame

### AfireDemo 外壳和单入口发行

这本书用 **20 个演示模式**把能力做出来，每个模式验证一个部分。发行把这些压成一个 `IGame` 入口：

```text
AfireDemo shell:
  menu → ThreeDDemo | Platformer2DDemo | SceneEditor3DDemo | ...

MyGame (shipping):
  main() → MyGameApp → fixed default scene → no mode selector
```

同一套渲染器，同一个资源加载器。菜单更少，打包后的资源在安装目录下，不在源码树里。

### CMake 标志为发行剥掉开发工具

| 开发构建 | 发行构建 |
|-----------|--------------|
| 校验层打开 | 校验关闭 |
| ImGui 叠层加 F3 帧率 | 可选，或直接剥掉 |
| 20 个模式的演示外壳 | 单个游戏目标 |
| 相对源码的资源 | `AFIRE_BUILD_ASSETS_DIR` 的安装拷贝 |
| 脚本宿主启用 | 可选的 `afire_script_host_run` |

从**安装目录**启动，才能核对相对资源路径和玩家拿到的一致。从构建树里跑会把路径 bug 藏起来。

### 发行前的冒烟测试

校验关掉，玩 60 秒：窗口缩放两次，异步加载一个场景，干净退出。开发构建里打开对象跟踪，泄漏的 `VkDeviceMemory` 为零，才能证明关闭顺序是对的，然后再为发行剥掉校验。

## 2. 核心概念

### 演示形态和发行形态

AfireDemo 外壳启动 **20 个模式**，每个验证书里的一个部分。发行游戏用**一个** `IGame` 入口换掉选择器，默认场景固定，资源已打包。

```text
AfireShellDemo  →  menu picks BroadPhase2DDemo, ThreeDDemo, ...
MyGame.exe      →  MyGame : IGame only
```

分叉离你的类型最近的那个演示。这比一份漏了 Init 顺序的空 `main.cpp` 更快。

### 画质预设

把可调项暴露出来，不必重编：

```cpp
struct QualityPreset {
    uint32_t shadowMapSize;
    bool ssao;
    uint32_t maxParticles;
    float shadowDistanceMax;
};
```

启动时从 JSON 或命令行参数加载，映射到 `SceneRenderParams` 和渲染器初始化标志。低预设省下的显存，就是第 2 章预算算术里的那一部分。

| 设置 | 仅初始化 | 运行时切换 |
|---------|-----------|----------------|
| CSM 分辨率 | 是，要重建阴影贴图 | 需要销毁阴影遍 |
| 启用 SSAO | 是，会创建 SSAO 图像 | 重建后期栈 |
| 曝光 / 色调映射 | 否 | 写统一变量 |

关卡中途改阴影分辨率，代价和交换链量级的重建相当。安排到下一次关卡加载，或者显示一条加载条。

### 剥掉开发工具

发行构建关掉：

- 校验层（`VulkanGpuInstance::kEnableValidationLayers`）
- ImGui 调试面板和 F3 叠层
- F9 录像 / F12 截图热键（可选）
- 脚本宿主（第十五部分）

```cpp
#ifndef NDEBUG
    static constexpr bool kEnableValidationLayers = true;
#else
    static constexpr bool kEnableValidationLayers = false;
#endif
```

用 CMake 编译定义。`#ifdef AFIRE_DEVELOPER_TOOLS` 包住叠层和啰嗦的日志。链接期去掉比运行时 `if` 更有利于攻击面和二进制体积。

### 资源打包

把 `assets/` 放在可执行文件旁边，或者嵌进包。场景文件用第十三部分的路径（`assets/scenes/...`）。网格路径缺失时，开发树里能跑，用户机器上会失败。要从**安装目录**测，不能只从源码目录测。

```cmake
add_custom_command(TARGET MyGame POST_BUILD
  COMMAND ${CMAKE_COMMAND} -E copy_directory
    "${AFIRE_ASSETS_DIR}/assets" "$<TARGET_FILE_DIR:MyGame>/assets")
```

### 冒烟测试清单

打里程碑标签之前：

```text
Boot cold → play 60 s → resize window → load save/scene → toggle quality → shutdown
```

开发构建关闭时，校验**必须**干净，这是显存那一章的泄漏审计。发行构建要在没装 Vulkan SDK 的干净虚拟机上跑。

```cpp
if (HasArg("--smoke-test")) {
    game.LoadDefaultLevel();
    for (int i = 0; i < 120; ++i) engine.Tick(1.f/60.f);
    return 0;
}
```

### 发行和开发的 CMake 差异

| 项目 | 开发（AfireDemo） | 发行（MyGame） |
|------|-----------------|-----------------|
| 校验层 | 开（`!NDEBUG`） | 关 |
| ImGui | 链接进去 | 剥掉 |
| 演示选择器 | 20 个模式 | 一个游戏模式 |
| 资源路径 | 源码树 | POST_BUILD 拷贝 |
| GPU 时间戳 | 开 | 关 |

对发行二进制跑 `nm` 或 `dumpbin`。`ImGui::` 符号应该不在。文件体积通常下降 20% 到 40%。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### 从横版或 ThreeDDemo 分叉

**概念：** 演示形态和发行形态

**决策：** 复制最接近的类型演示，从 CMake 里删掉用不到的模式。

**原因：** Init 顺序和子系统清单已经验证过，比从零写 `main` 快。

**在 Afire 中：** 附录里的演示目录。

### 运行时结构在渲染器初始化时套用

**概念：** 画质预设

**决策：** 创建阴影资源之前调用 `ApplyQualityPreset`。

**原因：** 美术可以改阴影尺寸，不必等程序员重编。预设驱动 `CreateImage` 的尺寸。

**在 Afire 中：** 渲染器初始化，或单独的预设函数。

### NDEBUG 控制校验层

**概念：** 剥掉开发工具

**决策：** 发布构建里 `kEnableValidationLayers` 为假。

**原因：** 校验让 CPU 成本翻倍，还会把驱动特有的错误亮给玩家。

**在 Afire 中：** `VulkanGpuInstance.hpp` 第 19–23 行。

### 单独的 MyGame CMake 目标

**概念：** 发行和开发的 CMake 差异

**决策：** 第二个可执行文件，而不是在二十个演示文件里写 `#ifdef`。

**原因：** 一个目标塞进所有演示，会把发行二进制和链接时间都胀大。

**在 Afire 中：** `CMakeLists.txt` 里游戏目标的模式。

### POST_BUILD 拷贝资源

**概念：** 资源打包

**决策：** 构建时把 `assets/` 拷到可执行文件旁边。

**原因：** 和运行时 `SoundFileLoader`、场景路径解析一致。

**在 Afire 中：** 游戏目标上的 CMake POST_BUILD。

### 冒烟测试的命令行标志

**概念：** 冒烟测试清单

**决策：** `--smoke-test` 跑 120 帧，方便无头。

**原因：** 没有完整 GPU CI 机群时，也能自动做最低限度的回归。

**在 Afire 中：** 做在你分叉出来的游戏入口里。

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Afire 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/demo/AfireShellDemo.cpp`
- `CMakeLists.txt`
- `include/afire/render/gpu/VulkanGpuInstance.hpp`

### 第 1 步 — 选定模板演示

三维动作用 ThreeDDemo，二维用 Platformer2DDemo。把 Game 子类文件拷到 `games/MyGame/`。

### 第 2 步 — 看你不会发行的外壳选择器

发行版的 `main` 直接构造 `Engine(MakeUnique<MyGame>())`：

*启动菜单，只作为发行分叉的参照*

```cpp
// src/afire/demo/AfireShellDemo.cpp (lines 38–59)
static constexpr const char* kLauncherDemoLabels[] = {
        "1  - Basic 3D scene",
        "2  - Sky: box, dome, plane",
        // ... 20 demo entries ...
        "20 - Dear ImGui tools (docking)",
};
```

### 第 3 步 — 定义 QualityPreset 的 JSON

```json
{"shadowMapSize":2048,"ssao":true,"maxParticles":8192}
```

在 `OnAttach` 里解析，在创建阴影资源之前传给渲染器门面的设置函数。

### 第 4 步 — 在 CMake 里剥掉开发工具

```cmake
add_executable(MyGame src/MyGame.cpp ...)
target_link_libraries(MyGame PRIVATE afire_engine ...)
target_compile_definitions(MyGame PRIVATE AFIRE_DEVELOPER_TOOLS=0 NDEBUG)
```

确认 ImGui 和校验被编译掉。二进制体积应有看得见的下降。

### 第 5 步 — 确认校验层的门控

*发布构建关掉校验*

```cpp
// include/afire/render/gpu/VulkanGpuInstance.hpp (lines 19–23)
#ifndef NDEBUG
    static constexpr bool kEnableValidationLayers = true;
#else
    static constexpr bool kEnableValidationLayers = false;
#endif
```

### 第 6 步 — 用 POST_BUILD 打包资源

把 `assets/` 树拷到 `$<TARGET_FILE_DIR:MyGame>/assets`。从安装目录运行游戏，加载场景和脚步 WAV。

### 第 7 步 — 跑冒烟清单

玩 60 秒，拖动缩放，如果启用了异步场景加载就加载一次，然后退出。开发构建上校验保持安静。

### 第 8 步 — 给里程碑打发布标签

用 git 标签 `v0.1-shipping-template`，并附上性能分析那一章里已知良好的基线 JSON。以后改渲染器就拿它来比。

## 5. 和引擎其余部分的关系

**第一到第十五部分**都喂进这个模板。附录**演示目录**用来选分叉来源。附录**生命周期**把干净关闭放进冒烟测试。性能分析基线挂在里程碑标签上。

**第十六部分**第 1 到第 4 章的加固（缩放、显存、异步、性能分析）是一份可信的发行里程碑门槛的前提。

## 6. 易错点与调试

- **带着校验层发行** — CPU 成本翻倍，驱动更新时玩家能看见错误。
- **把场景路径写死在渲染器里** — 场景路径留在游戏层的 JSON 里。
- **只有开发机上的资源路径** — 在干净机器上测已安装的构建。
- **还链着另外 19 个演示** — 二进制胀大，入口符号也容易混淆。
- **没有低画质预设** — 最低配置笔记本会在默认阴影尺寸上内存不足。
- **资源只在源码树里** — 已安装构建上缺了 POST_BUILD 拷贝。

## 7. 练习

1. 对比开发和发行的编译定义，列出被剥掉的子系统。
2. 实现 `--smoke-test` 的 120 帧，接到 CI 或本地的 `smoke.sh`。
3. 在没装 SDK 的干净虚拟机上跑发行二进制。
4. 写明哪些画质设置要重启，哪些可以立刻生效。
5. 把 ThreeDDemo 分叉成 `MyGame`，去掉外壳菜单前后各量一次二进制体积。

## 小结

游戏模板从一个 Afire 演示分叉而来，带上画质预设、打包资源和被剥掉的开发工具。CMake 标志控制校验、ImGui、截取热键和可选脚本。发行需要 POST_BUILD 的资源打包和冒烟自动化。开发用的 AfireDemo 仍然是 CI 回归套件。

---

下一篇：[附录](../appendix/index-chi.md)。
