# 场景文件格式

> **跟着做的里程碑：** 存三个实体的文件，魔数、id、父子链接和组件行都正确。

**你会学到：**

- 设计带版本的场景格式，把玩法数据和 GPU 资源分开。
- 用 SceneDocument 做磁盘和 GameWorld 之间的交换。
- 用面向行的 v4 文本说明 Capture/Write 和 Read/Apply 的对称。
- 格式版本递增时规划迁移。

## 1. 要解决的问题

到第十二篇为止，你做世界的办法是重编译 C++，或在演示的 `Load()` 里生成实体。正式管线把 **ECS 描述** 落到磁盘，加载时再重建 GPU 状态。Spark 的 `SceneSerializer` 把 `GameWorld` 捕获进 `SceneDocument`，写成 `spark_scene_v4` 文本。你会把这套约定从头走到尾。

核心规则：GPU 对象无法跨进程携带。保存稳定 id、组件字段和相对工程的资源路径。让 `GameWorldAssetLoader` 和 `SceneSubmit` 按运行时生成的同一条路重建画面。把 `SceneRenderParams` 当成每帧派生出来的东西，不要当成存档目标。

里程碑：在编辑器里做 Ground + Sun + 一个立方体，保存，核对 `scene.txt` 里有三行 `E`，以及变换和网格/光源的 `C` 行。

## 1b. 概念深挖 — SceneDocument 与 GPU 状态

### 带版本的交换格式，不是 GPU 转储

`SceneDocument` 是磁盘和 `GameWorld` 之间的内存约定。魔数字符串和实体记录 **只** 带玩法数据：

```cpp
// include/spark/scene/serialization/SceneDocument.hpp
struct SceneDocument {
    static constexpr const char* kMagic = "spark_scene_v4";
    SceneDocumentHeader header;
    Array<EntityRecord> entities;
};

struct EntityRecord {
    std::uint64_t id = 0;
    Utf8String name;
    std::int64_t parentId = -1;
    Array<ComponentRecord> components;  // kind tag + opaque payload
};
```

每条 `ComponentRecord` 在磁盘上是一行 `C`：`transform`、`mesh`、`gltf_scene` 等。没有 `VkBuffer`，没有描述符集句柄，也没有每帧渲染参数。

### 经 SceneSerializer 的 Capture/Apply 对称

`SceneSerializer::Capture` 遍历活实体，向注册表要载荷；`SceneDeserializer::Apply` 创建 `GameObject`，恢复组件，再在第三遍接上父节点：

```cpp
// include/spark/scene/serialization/SceneSerializer.hpp
class SceneSerializer {
    [[nodiscard]] SceneDocument Capture(
            const GameWorld& world,
            const SceneCaptureContext& ctx,
            const std::function<bool(const GameObject*)>& includeEntity) const;
    [[nodiscard]] bool WriteToFile(const SceneDocument& document, const char* path) const;
};

class SceneDeserializer {
    [[nodiscard]] bool Apply(
            const SceneDocument& document,
            GameWorld& world,
            const SceneApplyContext& ctx,
            HashMap<std::uint64_t, GameObject*>* outIdToObject = nullptr) const;
};
```

**为什么 Apply 要三遍？** 父子链接需要稳定的实体 id。第一遍创建对象；第二遍恢复组件（有的需要资源加载器）；第三遍按 `parentId` 接上 `SetParent`。

### assetsRoot 把相对路径绑到运行时根

文件头存一个相对工程的资源根。加载时，`SceneApplyContext::assetsRoot` 用编辑器保存时的同一目录解析 `"models/chair.glb"`。这样无论可执行文件从哪启动，捕获和应用共用一套路径词汇。

## 2. 核心概念

### 序列化什么

场景持久化保存的是 **玩法状态**：实体层级、变换、网格资源路径、光源参数、碰撞体尺寸。它不保存 **GPU 资源**：`VkBuffer`、管线句柄、描述符集，或每帧的 `SceneRenderParams`。

| 要保存 | 不要保存 |
|------|-------------|
| 实体 id、名字、父 id | VkImage、VkPipeline |
| 组件字段（POD 加路径） | GPU 缓冲偏移 |
| 相对资源路径 | 帧索引、相机 viewProj |

场景加载时，`MeshComponent` 的路径触发 `GameWorldAssetLoader`；渲染器经和运行时生成相同的自定义网格路径、静态槽路径上传几何。

### 版本头和魔数行

Spark 场景文件以 **魔数字符串** 开头，标明格式代际。当前写入端发出 `spark_scene_v4`；读取端也接受 `spark_scene_v3`，以便向后兼容。

```text
spark_scene_v4
3
H name "Level01"
E 42 -1 "Ground"
C transform 1 1 1 0 0 0 0 0 0 1
```

不认识的魔数立刻拒绝。认识的旧魔数按 v3 规则解析，或跑迁移变换。不要静默地重新解释字节。世界坏掉比一次清楚的加载错误更糟。

### SceneDocument 作为交换层

`SceneDocument` 是磁盘字节和活 `GameWorld` 之间的内存信封。它持有 `SceneDocumentHeader` 元数据，外加一个 `Array<EntityRecord>`。每条实体记录存稳定的 `uint64_t id`、带引号的名字、`parentId`（根为 -1），以及一组 `ComponentRecord` 行。

Capture 走 ECS，建成文档。Apply 走文档，生成 ECS。WriteToFile 和 ReadFromFile 在文档和文本之间翻译。有了这层对称，序列化可以不碰磁盘做单元测试，异步加载器也可以在工作线程上解析，同时把 Apply 留在主线程。

### 面向行的实体格式

Spark 选了 **人能读的行协议**，而不是 JSON 或二进制块，方便课堂上调试。

```text
E <id> <parentId> "<name>"
C <kind_tag> <space-separated payload>
```

载荷对核心加载器是不透明的，只有匹配的 `IComponentSnapshotHandler` 会解析它们。带引号的名字转义反斜杠和双引号。组件类型标签是稳定的 snake_case 字符串（`transform`、`mesh`、`point_light`），和 `ComponentKind` 枚举一起注册。

### 确定性的捕获顺序

`SceneSerializer::Capture` 对每个实体按固定的 `kCaptureOrder[]` 数组遍历 `ComponentKind`。Apply 添加相互依赖的组件时，顺序有意义：Transform 在 Mesh 之前，Mesh 在 Material 之前。

**包含谓词** 过滤哪些实体进入文档。编辑器只保存摆放的道具和用户光源，不保存 `EditorGui` 这类内部引导实体。运行时游戏可以换谓词，保存整个世界，或保存一个流式块。

### ECS 是权威，渲染快照是派生的

`SceneRenderParams` 每帧从组件重建，不保存。权威链是：

```text
edit ECS → Capture → disk → Apply → ECS → SceneSubmit → GPU
```

这和生产引擎一样（Unity 用 YAML 存组件，不存绘制调用）。想“给渲染器做快照”是架构上的味道不对。

### 捕获载荷的体量估算

编辑器存档交给美术之前，先估算场景文件会涨多大：

| 组件种类 | 每个实体大约字节 | 说明 |
|----------------|-------------------------|-------|
| transform | ~90 | 十个浮点，六位小数 |
| mesh | ~40–120 | 槽位标签加带引号的路径 |
| point_light | ~60 | 位置加颜色加强度 |
| box_collider_3d | ~50 | 半长加偏移 |

N 个实体、平均 K 个组件，大约是 `N × (80 + K×70)` 字节再加文件头。地形高度数组（第十二篇）占大头，应放进分块的旁路文件，不要内联进 `C` 行。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 里的落点。

### SceneSerializer 与 SceneDeserializer 成对

**概念：** 序列化什么

**决策：** SceneSerializer 与 SceneDeserializer 成对

**原因：** 对称的 Capture/Apply API 让读写路径对齐；GPU 经现有导入器重建。

**在 Spark 里：** `include/spark/scene/serialization/SceneSerializer.hpp`

### SceneDocument 结构体

**概念：** SceneDocument 作为交换层

**决策：** SceneDocument 结构体（header + EntityRecord + ComponentRecord）

**原因：** 纯数据层把解析、迁移和异步暂存从 GameObject 变更里拆开。

**在 Spark 里：** `include/spark/scene/serialization/SceneDocument.hpp`

### kMagic / kMagicV3 常量

**概念：** 版本头和魔数行

**决策：** SceneDocument 上的 kMagic / kMagicV3 常量

**原因：** ReadFromString 在解析正文之前按魔数分支；写入端始终发出 v4。

**在 Spark 里：** SceneDocument.hpp 里的 `SceneDocument::kMagic`

### 带 sscanf 解析的 E/C 行前缀

**概念：** 面向行的实体格式

**决策：** E/C 行前缀，用 sscanf 解析

**原因：** 文本文件方便 diff；学生看存档不用十六进制转储。

**在 Spark 里：** SceneSerializer.cpp 里的 `ParseEntityHeader` / `ParseComponentLine`

### SceneSerializer.cpp 里的 kCaptureOrder[]

**概念：** 确定性的捕获顺序

**决策：** SceneSerializer.cpp 里的 kCaptureOrder[]

**原因：** 跨平台的组件顺序稳定；各处理器保持独立。

**在 Spark 里：** SceneSerializer.cpp 第 18–55 行

### Capture 走 GameWorld，不走 SceneRenderParams

**概念：** ECS 是权威，渲染快照是派生的

**决策：** Capture 走 GameWorld，不走 SceneRenderParams

**原因：** 检视器和玩法始终改组件；提交再派生画面。

**在 Spark 里：** `SceneSerializer::Capture` 的实体遍历

## 4. 实现走读

按顺序做。整本书都在扩展同一套小引擎；Spark 是可以编译、运行、对照 diff 的参考实现。

### 本章涉及的 Spark 文件

- `include/spark/scene/serialization/SceneSerializer.hpp`
- `src/spark/scene/serialization/SceneSerializer.cpp`
- `include/spark/scene/serialization/SceneDocument.hpp`

### 步骤 1 — 读序列化器的公开 API

看两类拆分：`SceneSerializer` 负责 Capture/Write，`SceneDeserializer` 负责 Read/Apply。

*SceneSerializer 与 SceneDeserializer 声明*

```cpp
// include/spark/scene/serialization/SceneSerializer.hpp (lines 14–60)
class SceneSerializer {
public:
    explicit SceneSerializer(const ComponentSnapshotRegistry& registry = ComponentSnapshotRegistry::Default());

    [[nodiscard]] SceneDocument Capture(
            const GameWorld& world,
            const SceneCaptureContext& ctx,
            const std::function<bool(const GameObject*)>& includeEntity) const;

    [[nodiscard]] bool WriteToFile(const SceneDocument& document, const char* path) const;
};

class SceneDeserializer {
public:
    [[nodiscard]] bool ReadFromFile(const char* path, SceneDocument& out) const;
    [[nodiscard]] bool ReadFromString(const char* text, SceneDocument& out) const;

    [[nodiscard]] bool Apply(
            const SceneDocument& document,
            GameWorld& world,
            const SceneApplyContext& ctx,
            HashMap<std::uint64_t, GameObject*>* outIdToObject = nullptr) const;
};
```

### 步骤 2 — 看 SceneDocument 布局

确认魔数常量、头字段，以及实体/组件记录的形状。

*ComponentRecord、EntityRecord、SceneDocument*

```cpp
// include/spark/scene/serialization/SceneDocument.hpp (lines 10–45)
struct ComponentRecord {
    Utf8String kind;
    Utf8String payload;
};

struct EntityRecord {
    std::uint64_t id = 0;
    Utf8String name;
    std::int64_t parentId = -1;
    Array<ComponentRecord> components;
};

struct SceneDocument {
    static constexpr const char* kMagic = "spark_scene_v4";
    static constexpr const char* kMagicV3 = "spark_scene_v3";

    SceneDocumentHeader header;
    Array<EntityRecord> entities;
};
```

### 步骤 3 — 跟踪 Capture 的实体遍历

Capture 跳过零组件的实体。跟着每个对象上 `kCaptureOrder` 的发出顺序。

*对 GameWorld 的 Capture 循环*

```cpp
// src/spark/scene/serialization/SceneSerializer.cpp (lines 356–388)
SceneDocument SceneSerializer::Capture(
        const GameWorld& world,
        const SceneCaptureContext& ctx,
        const std::function<bool(const GameObject*)>& includeEntity) const {
    SceneDocument doc;
    world.ForEachGameObject([&](const GameObject* object) {
        if (object == nullptr || (includeEntity && !includeEntity(object))) {
            return;
        }
        EntityRecord entity;
        entity.id = object->GetId();
        entity.name = object->GetName();
        entity.parentId = object->GetParent() != nullptr
                ? static_cast<std::int64_t>(object->GetParent()->GetId()) : -1;

        for (const ComponentKind kind : kCaptureOrder) {
            const IComponentSnapshotHandler* handler = registry.Find(kind);
            if (handler == nullptr || object->TryGetComponentByKind(kind) == nullptr) {
                continue;
            }
            ComponentRecord record;
            if (handler->TryCapture(*object, ctx, record)) {
                entity.components.PushBack(MoveTemp(record));
            }
        }
        if (!entity.components.IsEmpty()) {
            doc.entities.PushBack(MoveTemp(entity));
        }
    });
    return doc;
}
```

### 步骤 4 — 看 WriteToFile 的发出

魔数行、实体数、可选的 H 头，然后是 E/C 块。

*WriteToFile 的文本发出*

```cpp
// src/spark/scene/serialization/SceneSerializer.cpp (lines 308–334)
bool SceneSerializer::WriteToFile(const SceneDocument& document, const char* path) const {
    std::FILE* f = std::fopen(path, "w");
    if (f == nullptr) {
        return false;
    }
    std::fprintf(f, "%s\n", SceneDocument::kMagic);
    std::fprintf(f, "%zu\n", document.entities.GetSize());
    WriteHeaderLinesToFile(f, document);
    for (std::size_t ei = 0; ei < document.entities.GetSize(); ++ei) {
        const EntityRecord& e = document.entities[ei];
        std::fprintf(f, "E %llu %lld ", static_cast<unsigned long long>(e.id), e.parentId);
        WriteEscapedName(f, e.name);
        std::fputc('\n', f);
        for (std::size_t ci = 0; ci < e.components.GetSize(); ++ci) {
            std::fprintf(f, "C %s %s\n", e.components[ci].kind.CStr(), e.components[ci].payload.CStr());
        }
    }
    std::fclose(f);
    return true;
}
```

### 步骤 5 — 解析并拒绝坏魔数

ReadFromString 在解析实体之前拒绝不认识的魔数。

*读取时的魔数校验*

```cpp
// src/spark/scene/serialization/SceneSerializer.cpp (lines 336–365)
bool SceneDeserializer::ReadFromString(const char* text, SceneDocument& out) const {
    out.entities.Clear();
    const bool isV4 = std::strcmp(magic, SceneDocument::kMagic) == 0;
    const bool isV3 = std::strcmp(magic, SceneDocument::kMagicV3) == 0;
    if (!isV4 && !isV3) {
        return false;
    }
    // ... entity count and E/C parse ...
}
```

### 步骤 6 — 空引导场景往返

摆道具之前先存一次。`includeEntity` 滤掉引导实体时，实体数应很少。

### 步骤 7 — 审计有没有 GPU 泄漏

在处理器里搜 `Vk` 句柄或指针序列化。GPU 状态不能出现在文本载荷里。

### 步骤 8 — 里程碑：三个实体的存档

做 Ground + Sun + 一个立方体，保存，核对文件里有三行 `E`，`C` 行也正确。

## 5. 和引擎其余部分怎么接上

第 2 章按组件注册快照处理器。第 3 章的异步加载用同一个文档信封。第六篇的网格导入会重新加载 `mesh` 处理器恢复的路径。第九到第十篇的光照和后处理体积通过扩展处理器序列化。第十四篇的物理组件在地形之后出现在 `kCaptureOrder` 里。

**帧图提醒：** 序列化只在 CPU 上，没有 Vulkan 调用。不小心把 GPU 句柄序列化进网格载荷，能编译过，换机器就失败。评审前先在处理器里搜索。

为新组件种类扩展 `kCaptureOrder` 时，把物理和音频条目追加在视觉组件之后，这样 Apply 会先恢复变换和网格，再恢复依赖世界姿势的碰撞体。

## 6. 坑与调试

- **保存 SceneRenderParams** — 派生数据会过期；始终从 ECS Capture。
- **版本不匹配却不声不响** — 加载会坏；检查魔数，尽快失败。
- **绝对资源路径** — 换机器就断；用 assets_root 加相对路径。
- **缺了包含过滤** — 编辑器会把内部 UI 实体存进去；用像 SceneEditor3DDemo 那样的谓词。
- **捕获顺序错了** — Mesh 还不存在时就恢复 Material，Apply 可能失败。

**调试流程：** 往返失败时按这个查：(1) 魔数和实体数与 `E` 行数一致，(2) 父 id 指向已有的 `E` id，(3) 每个 `C` 类型标签都有注册的处理器，(4) Apply 返回 true，(5) Pump 之后 RenderDoc 里的网格绘制数不少于带网格的实体数。

序列化没有 VUID。失败表现为 Apply 返回 false，或处理器静默跳过。`TryRestore` 为 false 时，把类型标签和实体名打出来。

## 7. 练习

1. 保存并加载一个 3 实体的场景，在文件和世界里核对父子层级。
2. 把魔数改成 `spark_scene_v99`，确认 ReadFromFile 返回 false。
3. 从 kCaptureOrder 里列出你的游戏会优先序列化的五种组件。
4. 把 v3 文件和 v4 diff 一下，记下多出来的头行。
5. 用载荷表手算 200 个实体、各 3 个组件时 scene.txt 的大小。

## 小结

场景文件用面向行的 v4 文本保存带版本的 ECS 文档，不保存 GPU 句柄。Spark 用 SceneSerializer 的 Capture/Apply、SceneDocument 和 kCaptureOrder，按确定顺序发出组件。

---

下一章：[组件快照](02-snapshots-chi.md)。
