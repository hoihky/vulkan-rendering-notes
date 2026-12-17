# SparkDemo 模式目录

> **同步动手里程碑：** 每个已完成的部分都跑对应的示例，并留下干净的验证捕获。

**你将学会：**

- 为书中每一部分的里程碑挑对示例来验证。
- 知道每个示例压的是哪些子系统。
- 在重构渲染器之前，用示例做冒烟测试。

## 1. 我们要解决的问题

Spark 在一个可执行文件里带了**二十种示例模式**——你做自己的引擎时，它们是视觉上的地面真相。没有目录的话，你每一章都去启动 Basic 3D，然后在那个模式根本没开阴影时得出“阴影坏了”的结论。

这份附录把**示例 → 书的部分 → 子系统**对上，这样每章之后你跑的是正确的冒烟测试。

附录第 4 章是给正在做的开发用的——给它加书签。卡在第 XV–XVI 部分某一章中间时，先在附录里搜，再回去重读前面整部分。在 Spark 名字旁边留一列本地笔记，记下你改过的类型名。

任何改动 `SceneSubmit`、描述符布局或 `RecreateSwapchain` 的 PR 之后，安排 30 分钟刷新附录。

读压力矩阵之前先跑一次示例 17——亲眼看过一天中的时刻，目录里声称在锻炼的那些子系统才有锚点。单靠示例 1 永远看不到 SSAO 或 CSM。

## 2. 核心概念

### 示例是里程碑测试

书的每一部分都对应 SparkDemo 模式——练习做完之后，用验证干净地跑对应示例。示例是**集成测试**，不是要发行的产品（第 XVI 部分的模板不一样）。

失败模式：第 IX 部分阴影做完了，却去测 Basic 3D——那个功能在那里还没启用。

### 启动器目录

外壳菜单列出 20 个带标签的模式——启动时用数字选择：

*示例启动器的菜单字符串*

```cpp
// src/spark/demo/SparkShellDemo.cpp (lines 38–59)
static constexpr const char* kLauncherDemoLabels[] = {
        "1  - Basic 3D scene",
        "2  - Sky: box, dome, plane",
        "3  - Particles",
        "4  - Terrain",
        "5  - Character (1st / 3rd person)",
        "6  - 2D platformer",
        "7  - 2D Maze",
        "8  - 3D maze",
        "9  - 3D physics",
        "10 - 3D scene editor",
        "11 - Tetris",
        "12 - Match-3",
        "13 - Space Invaders",
        "14 - 3D steering",
        "15 - Toon/cel shading",
        "16 - Material ball",
        "17 - Time of day",
        "18 - Farming RPG render layers",
        "19 - Tilemap layers, animation & pathfinding",
        "20 - Dear ImGui tools (docking)",
};
```

### 部分 → 示例映射

| 部分重点 | 建议的示例 |
|------------|----------------|
| I–II 启动、网格 | 1 Basic 3D |
| IV 材质 | 16 材质球 |
| VIII 粒子 | 3 粒子 |
| IX–X 光照 / 后处理 | 17 一天中的时刻 |
| XI 二维 | 6 平台跳跃、19 瓦片地图 |
| XII 地形 / 剔除 | 4 地形 |
| XIII 编辑器 | 10 场景编辑器 |
| XIV 物理 | 9 三维物理 |
| XV AI | 14 三维转向 |
| XVI 加固 | 任意一个 + 改大小压力 |

把这张表留在仓库 README 里——入职的捷径。

### SPIR-V 重建纪律

改了 GLSL 之后：

```bash
cmake --build build --target SparkShaders -j
```

过期的 SPIR-V 会造成“着色器看起来没变”的困惑——怪 C++ 之前，先重建着色器目标。

在 IDE 预设之外跑二进制时，设置 `SPARK_SHADER_SPV_DIR`。

### RenderDoc 回归捕获

每个部分的里程碑存一份捕获，打上 `part09_time_of_day.rdc` 这样的标签。重构色调映射时，人眼对通道顺序做 diff，比像素测试更快抓结构回归。

比较事件树：阴影 → HDR → SSAO → 色调映射 → 呈现。

### DemoMode 枚举

`include/spark/demo/DemoMode.hpp` 列出程序化 id——外壳把数字映射到工厂函数。加示例 21 时去搜——标签数组和枚举一起更新。

### 示例 17 一天中的时刻的范围

示例 17 集成了方向阴影、HDR、色调映射、SSAO、一天中时刻的太阳——第 IX 和第 X 部分完成之后跑。在这里捕获 RenderDoc，能在第 XVI 部分加固之前验证完整帧图。

示例 1 Basic 3D 没有点状阴影和后处理——不要用它做 SSAO 回归。

### 着色器重建的 CI 挂钩

跑无头示例冒烟之前，加一步 CI：`cmake --build build --target SparkShaders`——过期 SPIR-V 会造成看起来像 C++ 回归的假失败。

### 无头 / CI 示例运行

有些示例需要 GPU 窗口——CI 可以走 NullSoundOutput 路径配 SwiftShader，或在 macOS 代理上跳过 GPU 测试。写明哪些示例只能手工跑（场景编辑器）。

自动化：构建 SparkShaders，如果分叉加了冒烟用的标志，就用 `--exit-after 300` 启动示例 N。

### 性能基线示例

示例 4 地形压剔除和大量绘制；示例 17 压后处理栈——重构渲染器内部时，挑和改动区域匹配的基线。

### 完整示例名册（子系统重点）

| # | 模式 | 压力 |
|---|------|--------|
| 1 | Basic 3D | 网格 + 相机 + 前向通道 |
| 2 | 天空盒 / 穹顶 / 平面 | 天空绘制模式 |
| 3 | 粒子 | 粒子通道、混合 |
| 4 | 地形 | TerrainComponent、剔除 |
| 5 | 角色相机 | 第三人称装置 |
| 6 | 平台跳跃 | 二维物理、精灵、音频 |
| 7 | 二维迷宫 | 俯视二维 |
| 8 | 三维迷宫 | 三维导航 |
| 9 | 三维物理 | Rigidbody3D |
| 10 | 场景编辑器 | 序列化、视口 |
| 11 | 俄罗斯方块 | 二维街机 + UI |
| 12 | 三消 | 网格玩法 |
| 13 | 太空侵略者 | 射击循环 |
| 14 | 三维转向 | AI 代理 |
| 15 | 卡通 | 卡通着色模型 |
| 16 | 材质球 | PBR + IBL |
| 17 | 一天中的时刻 | 阴影 + HDR + SSAO |
| 18 | 农耕 RPG 层 | 排序组 |
| 19 | 高级瓦片地图 | 动画 + 寻路 |
| 20 | ImGui 停靠 | 调试 UI |

队友问“哪个示例能看到 X”时用这张表——从压力列回答，不要猜。

### 带压力矩阵的完整示例目录

| # | 标签 | 书的部分 | 主要压力 | 次要 | 验证重点 |
|---|-------|-----------|----------------|-----------|------------------|
| 1 | Basic 3D | I–III | 交换链、网格绘制 | uniform 环 | 帧同步 |
| 2 | 带纹理网格 | IV | 纹理上传 | 描述符数组 | 布局转换 |
| 3 | PBR 材质 | VII | 多贴图 PBR | 法线贴图 | sRGB |
| 4 | ThreeDDemo | V–VIII | 完整前向场景 | 粒子 | 绘制合批 |
| 5 | 阴影展示 | IX | CSM + 点状 | PCF | 阴影通道顺序 |
| 6 | 二维平台跳跃 | XI | 精灵 + 合成 | 音频 BGM | 排序键 |
| 7 | 二维渲染层 | XI | 光照模式 | 实例化 | SSBO |
| 8 | 精灵动画 | XI | 翻页 UV | 状态机 | 图集内缩 |
| 9 | 瓦片地图 | XI | 块剔除 | 多层 | 可见瓦片数 |
| 10 | 场景编辑器 | XIII | 保存 / 加载 | 视口改大小 | 异步 Pump |
| 11 | 俄罗斯方块 | XIV | UI + 二维物理 | 屏幕 UI | 色调映射之后的 UI |
| 12 | 三消 | XIV | 网格逻辑 | 输入 | — |
| 13 | 太空侵略者 | XIV | 街机循环 | 碰撞 | — |
| 14 | 三维转向 | XV | AI 代理 | 黑板 | 仅 CPU |
| 15 | 卡通 | VII | 卡通着色 | 材质模式 | 着色器分支 |
| 16 | 材质球 | VII | IBL | 环境 | 立方体贴图 |
| 17 | 一天中的时刻 | X | HDR + SSAO + 一天中的时刻 | 阴影 | 完整栈 |
| 18 | 农耕 RPG | XI | 排序组 | 层策略 | 稳定排序 |
| 19 | 高级瓦片地图 | XI | 动画瓦片 | 寻路 | 块剔除 |
| 20 | ImGui 停靠 | XIII | 编辑器 UI | 多视口 | 输入路由 |

**单人开发的每周冒烟日程：** 周一示例 1，周三示例 6 或 9，周五示例 17。合进主渲染器分支之前跑完整矩阵。

### 示例依赖图

示例共享引擎代码，但压的是不同的 **SceneSubmit 填充路径**：

```text
SparkShellDemo (menu)
  ├─ Basic3DDemo ──────────── minimal draws, no shadows
  ├─ ThreeDDemo ───────────── full forward + particles
  ├─ Platformer2DDemo ─────── sprites + audio + 2D physics
  ├─ TerrainDemo ──────────── terrain + frustum cull
  ├─ SceneEditor3DDemo ────── async scene + viewport resize
  └─ TimeOfDayDemo ────────── shadows + HDR + SSAO + TOD
```

重构 `VulkanRenderer` 时，跑依赖图里**最低**和**最高**的示例——Basic3D 里的回归常常会弄坏所有示例；只在 TimeOfDay 里的回归，就把问题隔离到后处理栈。

**共享代码路径的搜索目标：**

```bash
rg 'RecordSceneCommandBuffer' src/spark/demo/
rg 'FillSceneFromWorld' src/spark/demo/
```

示例专有的代码应当留在 `OnUpdate` / 生成里——不要去分叉渲染器的录制路径。

为了发行而分叉：复制一个示例的 `Game` 类，去掉外壳菜单，把 SparkDemo 留在 CI 里做回归。

### SPIR-V 重建与过期着色器 bug

症状：“我改了 scene.frag，输出却没变”——构建树里的 SPIR-V 过期了。

**纪律：**

```bash
cmake --build build --target SparkShaders
# or full rebuild if CMake dep chain broken
```

引擎链接 `SparkShaders` 自定义目标——手工拷贝 `.spv` 的学生分叉会忘掉这条依赖边。加到 CI：

```bash
ninja SparkShaders && git diff --exit-code build/shaders/
```

改了着色器却不重建 SPIR-V，表现是**旧行为**，而且没有编译错误——对 uniform 布局的修改尤其阴险（在验证抓住不匹配之前都是垃圾）。

在附录的示例目录里写明：第 III 部分的着色器练习之后，启动该部分里程碑的示例之前，始终重建着色器。

### 键盘启动器速查

SparkShellDemo 把数字键映射到示例——附录目录的数字列和启动器一致：

```text
Keys 1–9, 0, then letters per shell implementation
Menu displays kLauncherDemoLabels[i] for human name
```

**快速验证会话（15 分钟）：**

```text
1 → bootstrap OK
6 → 2D composite + audio
9 → tilemap cull
10 → editor save/load (if Part XIII done)
17 → full stack
exit → zero validation leaks
```

把示例索引和验证结果记进 `docs/demo-smoke-log.md`——每次会话一行。只有示例 17 失败，说明是后处理栈回归；示例 1 失败，说明核心渲染器坏了。

为冒烟自动按键是可选的——如果你在分叉里加上，`--demo 17 --duration 30` 这种命令行标志比脚本按键更干净。

### 各示例已知的验证怪癖

把每个示例已知的良性验证消息写下来，避免虚惊：

| 示例 | 怪癖 | 处理 |
|------|-------|--------|
| ImGui 停靠 20 | 很多小的动态顶点缓冲 | 缓冲数量高是预期的 |
| 场景编辑器 10 | 编辑时视口改大小 | 重建必须保持干净 |
| 重粒子 4 | 大 SSBO | 核对一次池大小 |
| 一天中的时刻 17 | 通道很多 | RenderDoc 捕获会很长 |

如果验证错误出现在示例 17 而不在示例 1，用这份附录的示例依赖图对半切是哪条通道引入的——阴影、SSAO 还是色调映射。

在 `docs/demo-validation-notes.md` 里记下 VUID、示例号、状态（已修 / 不修）和 Spark 提交哈希——附录是活文档。

### 为 MyGame 模板分叉示例

第 XVI 部分的游戏模板通常分叉 **ThreeDDemo** 或 **Platformer2DDemo**：

```text
Copy Demo class → MyGame.cpp
Remove DemoMode enum switch case bloat
Keep single OnAttach scene setup
Wire quality preset JSON load in OnAttach
Replace shell menu entry with direct MyGame launch target
```

把原来的示例源码留在仓库里给 CI——MyGame 和 ThreeDDemo 共享 `VulkanRenderer` 静态库；diff 应当只在玩法层。

目录里“主要压力”那一列告诉你分叉哪个示例——要做三维 RPG 就不要分叉俄罗斯方块（回归用的提交填充路径是错的）。

### 部分到示例的里程碑日程

每读完书的一部分，在开始下一部分之前，按这份**阅读顺序冒烟日程**跑列出的示例：

| 完成的部分 | 示例号 | 名称 | 确认什么 |
|------------|--------|------|----------|
| I–III | 1 | Basic 3D | 交换链、网格、着色器 |
| IV | 2 | 带纹理网格 | 上传、描述符 |
| V | 4 | ThreeDDemo | 相机、前向场景 |
| VII | 16 | 材质球 | PBR 贴图 |
| IX | 5 | 阴影展示 | CSM + 点状 |
| X | 17 | 一天中的时刻 | HDR、SSAO、色调映射 |
| XI | 6、9 | 平台跳跃、瓦片地图 | 二维合成、剔除 |
| XII | 地形 | TerrainDemo | 高度场、视锥剔除 |
| XIII | 10 | 场景编辑器 | 保存 / 加载、异步 |
| XIV | 11–13 | 街机示例 | 二维物理 |
| XV | 6、14 | 平台跳跃、转向 | 音频、AI |
| XVI | 17 + MyGame | 完整栈 + 零售 | 加固 |

跳过一行往前冲，会产生假的“书坏了”报告——目录是这门课的验收测试，不是可选阅读。每次运行都记进回归笔记本，带上日期和 git SHA。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 在哪里落实。

### 部分 → 示例映射表

**对应概念：** 示例是里程碑测试

**决策：** 部分 → 示例映射表

**原因：** 防止测错子系统——教学团队在代码评审里用同一张表。

**在 Spark 里：** 附录 + 课程 README。

### SparkShellDemo 的 kLauncherDemoLabels

**对应概念：** 启动器目录

**决策：** SparkShellDemo 的 kLauncherDemoLabels

**原因：** 一个数组记下给人看的名字——写书的人好搜。

**在 Spark 里：** `SparkShellDemo.cpp` 第 38–59 行。

### SparkShaders CMake 目标

**对应概念：** SPIR-V 重建纪律

**决策：** SparkShaders CMake 目标

**原因：** 引擎依赖着色器——减少学生构建里过期的 SPIR-V。

**在 Spark 里：** 第 III 部分的 CMake 章。

### 按部分编号打标签

**对应概念：** RenderDoc 回归捕获

**决策：** 按部分编号打标签

**原因：** 对单人开发者来说，是轻量的视觉 CI 替代。

**在 Spark 里：** 第 XVI 部分的分析文化。

### 在第 XVI 部分分叉一个示例

**对应概念：** 示例与发行

**决策：** 在第 XVI 部分分叉一个示例

**原因：** 目录仍然是参照；发行时去掉选择器。

**在 Spark 里：** 游戏模板章。

### 单人开发的每周冒烟日程

**对应概念：** 带压力矩阵的完整示例目录

**决策：** 单人开发的每周冒烟日程

**原因：** 用示例 1 测阴影会得到假阴性——矩阵把部分映射到示例。

**在 Spark 里：** SparkShellDemo.cpp 的 kLauncherDemoLabels。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Spark 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `src/spark/demo/SparkShellDemo.cpp`
- `include/spark/demo/DemoMode.hpp`

### 第 1 步 —— 构建并启动外壳

```bash
cmake --build build -j
./build/SparkDemo
```

打印菜单——把标签和你已完成的部分号对上。

### 第 2 步 —— 为最近完成的部分跑对应示例

如果做完了第 X 部分，启动 **17 - Time of day** —— 确认阴影、HDR、色调映射和 SSAO 都看得见。

### 第 3 步 —— 验证干净地跑一遍

打开层，示例跑 60 秒，退出——零错误。继续读书之前，把任何 VUID 记到问题跟踪器。

### 第 4 步 —— 捕获 RenderDoc 基线

存一份带部分标签的 `.rdc`——从叠加层记下通道数和平均 GPU 时间。

### 第 5 步 —— 第 XI 部分二维里程碑

启动 **6 Platformer** 或 **19 Tilemap** —— HDR 合成里有精灵和瓦片地图。

### 第 6 步 —— 第 XIII 部分编辑器里程碑

启动 **10 Scene editor** —— 对第 1 章练习里的场景文件做保存 / 加载往返。

### 第 7 步 —— 比较两个示例的共享代码

挑示例 1 和 17——找出共享的 `VulkanRenderer` 路径，和示例专有的 SceneSubmit 填充。

### 第 8 步 —— 维护回归笔记本

Markdown 表：部分、示例号、捕获路径、日期、笔记——每次渲染器重构之后更新。

## 5. 它和引擎其余部分如何衔接

**组件参考**列出示例生成的 ECS 类型。**分析**用这些工作负载做基线。**游戏模板**分叉源示例——目录留下来做回归。

第 **XVI** 部分的分析器基线引用这份目录里的示例索引——JSON 字段 `demoIndex` 必须和表的 # 列一致。第 **XVI** 部分第 5 章的零售构建，即使只发行 MyGame，CI 里仍然跑 SparkDemo。

## 6. 易错点与调试

- **第 IX 部分之前在示例 1 里测阴影** —— 假阴性。
- **SPIR-V 过期** —— 改了着色器之后重建 SparkShaders。
- **子系统用错了示例** —— 用映射表。
- **跑示例时跳过验证** —— 示例能早点抓住生命周期 bug。
- **把外壳和发行搞混** —— 菜单只是测试骨架。

- **用示例 1 当第 X 部分的里程碑** —— SSAO / HDR 上是假阴性；用示例 17。
- **跳过每周冒烟日程** —— 回归会堆到示例 17 失败才暴露。

## 7. 练习

1. 为最近完成的部分跑压力矩阵那一行；记下验证状态。
2. 给回归笔记本加一行：部分、示例号、捕获路径、日期。
3. 用搜索比较示例 4 和 17 之间共享的 VulkanRenderer 路径。

## 小结

SparkDemo 的模式从 Basic 3D 一直验证到编辑器和物理。把启动器目录、着色器重建和 RenderDoc 捕获当作回归骨架。示例压力矩阵、依赖图、SPIR-V 纪律和 15 分钟冒烟会话，支撑每天的渲染器开发。

---

下一章：[组件速查](05-component-ref-chi.md)。
