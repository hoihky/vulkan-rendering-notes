# C# 脚本

> **跟着做的里程碑：** 你能写明安全的互操作调用顺序，并在 AfireInteropComponents.cpp 里找到组件胶水。

**本节你会学到：**

- 说明 AfireInterop 的 C ABI 和不透明句柄纪律。
- 把托管端 OnUpdate 映射到原生子系统的调用顺序。
- 分清安全的门面和禁止暴露的 Vulkan。

## 1. 我们要解决的问题

每改一点玩法就重编 C++，迭代会变慢。**脚本**把托管代码放在 Afire 的 **C 互操作**后面。用的是原生演示已经在用的同一批门面（`ProcessSoundCues`、物理模拟、组件改写），不导出 ECS 内存布局，也不导出 GPU 句柄。

你的分支现在也许还不出 C#。先把边界搞清楚，才能避免玩法里不小心出现 `vk*` 调用，也方便以后准备好时打开 `afire_script_host_run`。

里程碑：写一份和原生演示一致的 OnUpdate 调用顺序，并列出十条允许的互操作 API 和十条禁止的。

## 1b. 概念深挖 — AfireInterop 的 C ABI

### 稳定的 C 头文件，不透明句柄

托管玩法不能包含每次提交都可能改布局的 C++ ECS 头文件。Afire 在 `AfireInterop.h` 里暴露一套 **C API**，方便 P/Invoke，也方便 ClangSharp 解析后生成绑定：

```cpp
// include/afire/scripting/AfireInterop.h
typedef struct EngineContext EngineContext;
typedef struct GameWorld GameWorld;
typedef struct GameObject GameObject;

typedef struct FrameTiming {
    float deltaTimeSeconds;
    // ...
} FrameTiming;
```

句柄是不透明指针。脚本看不到 `GameObject` 的内存布局，也看不到虚表。

### 允许的：原生演示在用的子系统门面

```text
afire_world_create_game_object
afire_transform_set_translation
afire_physics_simulate_2d
afire_process_sound_cues
afire_game_get_world
```

它们走的代码路径和 `Platformer2DDemo` 相同：物理、音频、组件改写，不暴露 GPU。

### 禁止的：任何碰到 Vulkan 或 ECS 内部的东西

```text
vkCreateBuffer          — never exported
GameComponent* raw      — layout unstable
SceneRenderParams*      — per-frame renderer state
DescriptorSet handles   — GPU resource lifetime
Mesh vertex buffer ptr  — bypasses asset cache
```

`AfireInteropComponents.cpp` 实现安全的改写包装；`AfireInteropScene.cpp` 负责生成和销毁。头文件改过之后重新生成 C# 绑定：`tools/generate-csharp-bindings.sh`。

## 2. 核心概念

### 为什么要一道 C ABI 边界

托管玩法（经 CoreCLR 的 C#）不能安全地包含每次提交都可能改布局的 C++ ECS 头文件。Afire 在 `AfireInterop.h` 里暴露一套**稳定的 C API**，方便 P/Invoke，并由 ClangSharp 解析来生成代码。

```text
C# game assembly  →  P/Invoke  →  AfireInterop (C)
                                      ↓
                                 C++ EngineContext, GameWorld, SoundEngine
```

要版本化的是**互操作表面**，不是内部 `GameObject` 的内存布局。`AfireInterop.h` 一变就重新生成绑定（`tools/generate-csharp-bindings.sh`）。

### 不透明句柄和 FrameTiming

互操作导出的是不透明指针：

```cpp
typedef struct EngineContext EngineContext;
typedef struct GameObject GameObject;
```

托管代码从不解引用它们，只把它们传回导出函数。`FrameTiming` 镜像原生 `FrameTiming`（delta、累计时间、frameIndex），让 `OnUpdate` 可确定。

### 托管游戏回调

`AfireManagedGameCallbacks` 注册脚本生命周期：

```cpp
typedef void (*AfireGameOnUpdateFn)(void* userData, const FrameTiming* timing, EngineContext* context);
```

接上 `AfireHostApi::registerManagedGame` 之后，宿主调用的就是原生 `OnUpdate` 的对应物。入口 `afire_script_host_run(argc, argv)` 启动 CLR 并加载游戏 DLL。

### 经互操作对齐子系统

互操作把原生子系统的顺序重新导出成函数：

| 原生 | 互操作 |
|--------|---------|
| `ProcessSoundCues` | `afire_world_process_sound_cues` |
| `Simulate2D` | `afire_world_physics_simulate_2d` |
| AI 模拟 | `afire_world_simulate_game_ai` |

脚本必须按和 C++ 演示相同的顺序调用：物理在渲染快照之前，声音提示在听者更新之后。

### AfireInteropComponents 胶水

`AfireInteropComponents.cpp` 为几十种 `AfireComponentKind` 实现组件的挂载、读取和设置。每个函数先校验句柄，再在内部转型，然后改写 C++ 组件。

给新组件加互操作意味着：在 `AfireInterop.h` 里加枚举值、写 C API 函数、在 components cpp 里注册、重新生成 C# 桩。**不是**把 C++ 类直接暴露出去。

### 安全边界

**允许：** 设置变换、排队声音提示、场景加载钩子、输入查询，以及经批准包装的物理。

**禁止：** `VkDevice`、`VkCommandBuffer`、指向 GPU 映射内存的裸指针，以及从脚本线程调用 `PresentFrame`。

禁止清单写在 `docs/CSHARP_SCRIPTING.md`。这和第一部分是同一条分界：玩法层永远不包含 `vulkan.h`。

### 托管 Update 对齐表

| 顺序 | 原生（C++ 演示） | 互操作导出 |
|-------|-------------------|--------------|
| 1 | 轮询输入 | afire_input_* |
| 2 | Physics Simulate2D | afire_world_physics_simulate_2d |
| 3 | AI SimulateGameAi | afire_world_simulate_game_ai |
| 4 | ProcessSoundCues | afire_world_process_sound_cues |
| 5 | 玩法逻辑 | 托管 OnUpdate 函数体 |
| 6 | SceneSubmit 快照 | PresentFrame 之前自动完成 |

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### AfireInterop.h 作为唯一契约

**概念：** 为什么要一道 C ABI 边界

**决策：** AfireInterop.h 作为唯一契约

**原因：** C 链接名在不同编译器之间稳定；ClangSharp 可以一一生成。

**在 Afire 中：** `include/afire/scripting/AfireInterop.h`。

### 前向声明的结构体

**概念：** 不透明句柄和 FrameTiming

**决策：** 前向声明的结构体

**原因：** 阻止托管端按 C++ 布局再实现一遍；计时结构体可以按位封送。

**在 Afire 中：** AfireInterop.h 第 27–40 行。

### AfireManagedGameCallbacks 加 AfireHostApi

**概念：** 托管游戏回调

**决策：** AfireManagedGameCallbacks 加 AfireHostApi

**原因：** 镜像 IGame 的虚函数，又不把 C++ 虚表导出给 CLR。

**在 Afire 中：** AfireInterop.h 第 83–99 行。

### 显式的 afire_world_* 模拟函数

**概念：** 经互操作对齐子系统

**决策：** 显式的 afire_world_* 模拟函数

**原因：** 逼脚本作者遵守原生顺序，而不是靠隐式魔法。

**在 Afire 中：** AfireInterop.h 里的物理和声音导出。

### AfireInteropComponents.cpp 里按组件划分的 C API

**概念：** AfireInteropComponents 胶水

**决策：** AfireInteropComponents.cpp 里按组件划分的 C API

**原因：** 校验集中在一处；销毁时审计指针寿命也只有一个地方。

**在 Afire 中：** `src/afire/scripting/AfireInteropComponents.cpp`。

### AfireInterop.h 里没有 GPU 句柄

**概念：** 安全边界

**决策：** AfireInterop.h 里没有 GPU 句柄

**原因：** 安全和稳定。脚本不能提交任意命令缓冲。

**在 Afire 中：** `docs/CSHARP_SCRIPTING.md`。

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Afire 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/scripting/AfireInterop.h`
- `src/afire/scripting/AfireInteropComponents.cpp`
- `docs/CSHARP_SCRIPTING.md`

### 第 1 步 — 读互操作头文件的表面

*句柄、计时、托管游戏回调*

```cpp
// include/afire/scripting/AfireInterop.h (lines 27–99)
typedef struct EngineContext EngineContext;
typedef struct GameWorld GameWorld;
typedef struct GameObject GameObject;

typedef struct FrameTiming {
    float deltaTimeSeconds;
    float totalTimeSeconds;
    uint64_t frameIndex;
} FrameTiming;

typedef void (*AfireGameOnUpdateFn)(void* userData, const FrameTiming* timing, EngineContext* context);

typedef struct AfireManagedGameCallbacks {
    void* userData;
    AfireGameOnAttachFn onAttach;
    AfireGameOnDetachFn onDetach;
    AfireGameOnUpdateFn onUpdate;
    AfireGameOnRenderFn onRender;
} AfireManagedGameCallbacks;
```

### 第 2 步 — 找到世界子系统的导出

*场景 / 世界生命周期和子系统模拟导出*

```cpp
// include/afire/scripting/AfireInterop.h (lines 135–150)
AFIRE_SCRIPT_API void afire_world_process_sound_cues(GameWorld* world, EngineContext* context);
AFIRE_SCRIPT_API void afire_world_simulate_game_ai(
        GameWorld* world, const FrameTiming* timing, EngineContext* context);
AFIRE_SCRIPT_API void afire_world_physics_simulate_2d(
        GameWorld* world, const FrameTiming* timing, const AfirePhysicsWorld2DSettings* settings);
AFIRE_SCRIPT_API void afire_world_physics_simulate_3d(GameWorld* world, const FrameTiming* timing);
```

### 第 3 步 — 读 CSHARP_SCRIPTING.md

按 Afire 文档走宿主搭建、程序集加载路径，以及 `AfireScriptEntryInitialize` 约定。

### 第 4 步 — 跟上组件的读取和设置

*互操作示例：以 UTF-8 取对象名*

```cpp
// src/afire/scripting/AfireInteropComponents.cpp (lines 65–78)
int afire_object_get_name(const GameObject* object, char* outUtf8, const std::uint32_t outCapacity) {
    if (object == nullptr || outUtf8 == nullptr || outCapacity == 0) {
        return 0;
    }
    const char* name = ToObject(const_cast<GameObject*>(object))->GetName().CStr();
    const std::size_t len = std::strlen(name);
    const std::size_t copy = (len < outCapacity - 1) ? len : (outCapacity - 1);
    std::memcpy(outUtf8, name, copy);
    outUtf8[copy] = '\0';
    return static_cast<int>(copy);
}
```

### 第 5 步 — 草拟 PlaySound 的互操作路径

托管玩法应先经 `SoundCueComponent` 的互操作排队，再调用 `afire_world_process_sound_cues`。不要走一条绕过空间听者顺序的原始“播放 WAV”。

### 第 6 步 — 写明 OnUpdate 顺序

```text
input → gameplay → physics → AI → sound cues → (native OnRender builds snapshot)
```

托管 `OnUpdate` 跑在宿主钩子里、原生渲染**之前**。这里绝不能调用 Vulkan。

### 第 7 步 — 处理实体销毁

`afire_world_destroy_game_object` 运行时，原生侧必须让托管字典里持有的句柄失效。脚本若缓存了 `GameObject*`，这样才能避免释放后使用。

### 第 8 步 — 里程碑：允许 / 禁止 API 清单

做一张表：十条批准的互操作调用，对比十条禁止项（任何 `vk*`、直接访问描述符、未经代码生成就手动 memcpy SceneRenderParams）。

## 5. 和引擎其余部分的关系

**第十三部分**的场景加载互操作打通设计师管线。**第十四部分**的物理留在原生侧。脚本只能经 `afire_world_physics_simulate_*` 包装施力。**第十六部分**的发行构建可以用 `#ifdef` 把脚本和校验一起裁掉。

第 1 到第 3 章的音频和 AI 子系统都能通过 world / process 函数到达。脚本负责编排，重活由原生代码执行。

## 6. 易错点与调试

- **把 VkDevice 暴露给脚本** — 稳定性和安全都会出大问题。
- **从渲染回调里调用互操作** — 会和 GPU 线程抢；只在 Update 里调。
- **在 C# 里手写 SceneRenderParams 布局** — 结构体对不上会弄坏 GPU；用组件。
- **跳过绑定重新生成** — 改完头文件之后 ABI 会静默漂移。
- **热路径 OnUpdate 里做 GC 分配** — 战斗会顿；把脚本对象放进池。

## 7. 练习

1. 对 AfireInterop.h 做完 ABI 审查清单，标出填充风险。
2. 画脚本宿主的启动顺序，标出原生和托管各自拥有什么。
3. 写一个最小的 P/Invoke 测试，经不透明句柄移动 Transform。
4. 把托管 Update 顺序表和 `Platformer2DDemo::OnUpdate` 逐行对比。
5. 在 `AfireInterop.h` 里搜 `Vk`，确认互操作表面上没有 GPU 符号。

## 小结

C# 脚本使用带不透明句柄的 AfireInterop C API，托管回调镜像 IGame 的生命周期。原生引擎拥有渲染；脚本在 Update 里改写 ECS，并调用子系统导出。

---

下一篇：[第十六部分 — 上线加固](../part-16-production/index-chi.md)。
