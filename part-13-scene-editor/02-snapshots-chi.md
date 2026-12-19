# 组件快照

> **跟着做的里程碑：** Transform 和 MeshComponent 经注册表往返，数据不丢。

**你会学到：**

- 为每种组件注册一对 Capture/Restore 处理器。
- 在三遍 Apply 里序列化稳定实体 ID 和父子链接。
- 让 Transform 和 MeshComponent 经注册表往返。
- 用 SceneCaptureContext 做编辑器专用的资源路径映射。

## 1. 要解决的问题

场景文件是一列实体，每条带 **带类型的组件块**。没有注册表的话，每加一种组件，加载器里的巨型 switch 就再胀一截，到第十四篇就没法维护。Afire 的 `ComponentSnapshotRegistry` 是扩展点：处理器拥有载荷格式；核心代码拥有实体图和行 IO。

你会把 `TransformSnapshotHandler` 当成最小模板追一遍，再跟上编辑器保存钩子。那些钩子提供捕获网格和材质时需要的资源路径上下文。

里程碑：一个带 Transform + MeshComponent 的实体，经 Capture → Apply 往返，不调用 WriteToFile；平移在 1e-4 误差内对得上。

## 1b. 概念深挖 — Afire 里的注册表处理器

### 每种组件一对处理器

`ComponentSnapshotRegistry` 在启动时持有已注册的 `IComponentSnapshotHandler`。核心序列化代码不会对每种组件 switch，捕获时按种类问注册表，恢复时按标签问：

```cpp
class TransformSnapshotHandler final : public IComponentSnapshotHandler {
public:
    [[nodiscard]] ComponentKind GetKind() const noexcept override { return ComponentKind::Transform; }
    [[nodiscard]] const char* GetKindTag() const noexcept override { return "transform"; }

    [[nodiscard]] bool TryCapture(
            const GameObject& owner,
            const SceneCaptureContext& /*ctx*/,
            ComponentRecord& out) const override {
        const TransformComponent* tr = owner.GetComponent<TransformComponent>();
        // ... snprintf scale + translation + rotation into out.payload ...
        out.kind = Utf8String(GetKindTag());
        return true;
    }

    [[nodiscard]] bool TryRestore(
            GameObject& owner,
            const ComponentRecord& record,
            GameWorld& /*world*/,
            const SceneApplyContext& /*ctx*/) const override {
        // ... sscanf payload → TransformComponent::SetLocalTransform ...
    }
};
```

变换处理器是 **最小模板**：固定类型标签、空格分隔的数字载荷、没有资源 IO。

### 编辑器路径映射用的 SceneCaptureContext

编辑器保存钩子提供 `SceneCaptureContext`，让网格处理器写出 **相对工程** 的路径（`models/chair.glb`），而不是拖拽导入时的绝对临时路径。恢复时经 `SceneApplyContext::assetsRoot` 加 `assetLoader` 用同一套上下文。

### 扩展时不用改核心 IO

给 `SoundCueComponent` 做持久化，就是一个新处理器类再加一次 `RegisterHandler`，不用改行解析循环。渲染处理器在 `ComponentSnapshotHandlersRendering.cpp`；玩法处理器在 `ComponentSnapshotHandlersGameplay.cpp`。

## 2. 核心概念

### 为了可扩展的注册表

每种组件注册一个 `IComponentSnapshotHandler`，带 `{TryCapture, TryRestore}` 和一个稳定的 **类型标签** 字符串。`ComponentSnapshotRegistry::Default()` 在启动时拥有全部处理器。核心序列化代码不会对每种组件 switch：捕获时按 `ComponentKind` 问注册表，恢复时按标签问。

加上 `TerrainComponent` 或 `PostProcessVolumeComponent`，就是一个新处理器类再加 `RegisterHandler<>`，不用去改一个 200 个分支的中央 switch。

### 快照与活组件

**快照** 是纯数据：空格分隔的浮点、带引号的路径、枚举整数，凡是塞得进 `ComponentRecord::payload` 的都行。**活组件** 是 `GameObject` 上的 C++ 对象，带指针、缓存的 GPU 索引和运行时标志。

Capture 读活对象，写出快照。Restore 读快照，构造或更新活对象。处理器不能序列化裸指针或 `SharedPtr` 地址。网格捕获存的是 `"path/to/model.gltf"` 加槽位标签；恢复时调用 `world.RegisterMesh`，或经 `SceneApplyContext` 排队异步加载。

### 把变换处理器当模板

`TransformSnapshotHandler` 是最简单的参考：载荷里十个浮点（缩放 xyz、平移 xyz、旋转四元数 xyzw），类型标签 `transform`。捕获用 `snprintf`；恢复用 `sscanf`，再 `SetLocalTransform`。没有资源依赖，Apply 是同步的。

其他处理器都抄这个形状：校验类型标签，解析载荷，缺了就加组件，再设字段。

### 稳定实体 id 与父子链接

文件里的实体 id 是保存时的 `GameObject::GetId()`。Apply 先创建对象（第一遍），再恢复组件（第二遍），最后按 id 接父节点（第三遍）。父 id 指向文件里的 id，不是活指针。

Apply 期间建的 `HashMap<uint64_t, GameObject*>` 让编辑器能恢复选择，也支持外部引用。父 id 无效时 Apply 返回 false。

### SceneCaptureContext 与 SceneApplyContext

捕获收到 `SceneCaptureContext`，可选回调有：`resolveMeshAssetPath`、`resolveTexturePath`，以及给编辑器专用路径映射用的 userData。应用收到 `SceneApplyContext`，带 `assetsRoot`、`sceneInstanceId`、`assetLoader` 和延迟恢复钩子。

SceneEditor3DDemo 经捕获回调把摆放的实体映射成相对工程的路径。没有这些回调，网格处理器会给内置槽写出空路径。

### 恢复失败时的策略

`TryRestore` 返回 false 时，严格组件会中止 Apply。Afire 对 `skinned_mesh` 做了特例：骨架资源缺失时推迟到 `SceneManager::RetryPendingComponents`，而不是立刻失败。写清楚哪些组件是硬失败、哪些是延迟，玩法程序员才知道加载时的体验。

部分成功会把已创建的实体留在世界里。重试之前，调用方必须 UnloadScene 或先清空。

### 三遍 Apply 的不变量

全部实体存在之前，Apply 不能 SetParent：

```text
Pass 1: CreateGameObject → idToObject[id]
Pass 2: For each C line → FindByTag → TryRestore
Pass 3: SetParent(child, parent[id])
```

第二遍失败时，把实体名和类型标签打出来。第三遍失败意味着 parentId 写错，或 `SetParent` 拒绝了循环层级。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 里的落点。

### ComponentSnapshotRegistry::Default()

**概念：** 为了可扩展的注册表

**决策：** ComponentSnapshotRegistry::Default()

**原因：** 内置处理器在 RegisterBuiltInHandlers 里注册；扩展模块再加更多。

**在 Afire 里：** `include/afire/scene/serialization/ComponentSnapshotRegistry.hpp`

### 十浮点载荷的 TransformSnapshotHandler

**概念：** 把变换处理器当模板

**决策：** TransformSnapshotHandler 使用十浮点载荷

**原因：** 最简单的处理器演示了不带资源 IO 的 Capture/Restore。

**在 Afire 里：** `ComponentSnapshotRegistry.cpp` 第 82–148 行

### ComponentRecord 的 kind 加 payload 字符串

**概念：** 快照与活组件

**决策：** ComponentRecord 用 kind 加 payload 字符串

**原因：** 行格式归处理器所有；核心解析器保持通用。

**在 Afire 里：** SceneSerializer.cpp 里的 `ParseComponentLine`

### SceneDeserializer 里的三遍 Apply

**概念：** 稳定实体 id 与父子链接

**决策：** SceneDeserializer 里的三遍 Apply

**原因：** 先创建全部实体再接父节点，避免悬空的父指针。

**在 Afire 里：** `SceneDeserializer::Apply` 第 436–494 行

### 每个处理器都收到上下文结构体

**概念：** SceneCaptureContext 与 SceneApplyContext

**决策：** 每个处理器都收到上下文结构体

**原因：** 编辑器路径解析和异步资源加载器不靠全局状态。

**在 Afire 里：** `SceneCaptureContext` / `SceneApplyContext` 头文件

### 第一次硬失败就返回 false

**概念：** 恢复失败时的策略

**决策：** 第一次硬失败就返回 false

**原因：** 蒙皮网格可以推迟；多数组件尽快失败，错误信息才清楚。

**在 Afire 里：** Apply 循环里对 skinned_mesh 的例外

## 4. 实现走读

按顺序做。整本书都在扩展同一套小引擎；Afire 是可以编译、运行、对照 diff 的参考实现。

### 本章涉及的 Afire 文件

- `include/afire/scene/serialization/ComponentSnapshotRegistry.hpp`
- `src/afire/scene/serialization/ComponentSnapshotRegistry.cpp`
- `src/afire/scene/serialization/SceneSerializer.cpp`
- `src/afire/demo/SceneEditor3DDemo.cpp`

### 步骤 1 — 读 IComponentSnapshotHandler 接口

注意 GetKind、GetKindTag、TryCapture、TryRestore 的签名。

*处理器接口约定*

```cpp
// include/afire/scene/serialization/IComponentSnapshotHandler.hpp (lines 1–35)
struct SceneCaptureContext {
    Utf8String (*resolveMeshAssetPath)(const GameObject& owner, void* userData) = nullptr;
    void* meshAssetUserData = nullptr;
    Utf8String (*resolveSkinnedAssetPath)(const GameObject& owner, void* userData) = nullptr;
    void* skinnedAssetUserData = nullptr;
    Utf8String (*resolveTexturePath)(const GameObject& owner, void* userData) = nullptr;
    void* textureUserData = nullptr;
};

struct SceneApplyContext {
    const char* assetsRoot = nullptr;
    SceneInstanceId sceneInstanceId = kInvalidSceneInstanceId;
    GameWorldAssetLoader* assetLoader = nullptr;
    void (*onEntityCreated)(GameObject* object, void* userData) = nullptr;
    void* entityUserData = nullptr;
};
```

### 步骤 2 — 看 Transform 的 Capture/Restore

跟踪浮点格式化和 sscanf 恢复。这是你自己组件的模板。

*完整的 TransformSnapshotHandler*

```cpp
// src/afire/scene/serialization/ComponentSnapshotRegistry.cpp (lines 82–148)
class TransformSnapshotHandler final : public IComponentSnapshotHandler {
public:
    [[nodiscard]] const char* GetKindTag() const noexcept override { return "transform"; }

    [[nodiscard]] bool TryCapture(
            const GameObject& owner, const SceneCaptureContext& /*ctx*/, ComponentRecord& out) const override {
        const TransformComponent* tr = owner.GetComponent<TransformComponent>();
        if (tr == nullptr) {
            return false;
        }
        const Transform& L = tr->GetLocalTransform();
        char buf[256]{};
        std::snprintf(buf, sizeof(buf),
                "%.6f %.6f %.6f %.6f %.6f %.6f %.6f %.6f %.6f %.6f",
                L.scale.x, L.scale.y, L.scale.z,
                L.translation.x, L.translation.y, L.translation.z,
                L.rotation.x, L.rotation.y, L.rotation.z, L.rotation.w);
        out.kind = Utf8String(GetKindTag());
        out.payload = Utf8String(buf);
        return true;
    }

    [[nodiscard]] bool TryRestore(
            GameObject& owner, const ComponentRecord& record,
            GameWorld& /*world*/, const SceneApplyContext& /*ctx*/) const override {
        Transform L{};
        if (std::sscanf(record.payload.CStr(), "%f %f %f %f %f %f %f %f %f %f",
                &L.scale.x, &L.scale.y, &L.scale.z,
                &L.translation.x, &L.translation.y, &L.translation.z,
                &L.rotation.x, &L.rotation.y, &L.rotation.z, &L.rotation.w) != 10) {
            return false;
        }
        TransformComponent* tr = owner.GetComponent<TransformComponent>();
        if (tr == nullptr) {
            tr = owner.AddComponent<TransformComponent>();
        }
        tr->SetLocalTransform(L);
        return true;
    }
};
```

### 步骤 3 — 找到注册位置

看 RegisterBuiltInHandlers 的顺序。Transform 和 Mesh 在光源和物理种类之前注册。

*RegisterBuiltInHandlers*

```cpp
// src/afire/scene/serialization/ComponentSnapshotRegistry.cpp (lines 660–674)
void RegisterBuiltInHandlers(ComponentSnapshotRegistry& registry) {
    RegisterHandler<TransformSnapshotHandler>(registry);
    RegisterHandler<MeshSnapshotHandler>(registry);
    RegisterHandler<MaterialSnapshotHandler>(registry);
    RegisterHandler<PointLightSnapshotHandler>(registry);
    RegisterHandler<CameraSnapshotHandler>(registry);
    RegisterHandler<SkinnedMeshSnapshotHandler>(registry);
    RegisterHandler<AnimatorSnapshotHandler>(registry);
    RegisterExtendedSnapshotHandlers(registry);
    RegisterMoreSnapshotHandlers(registry);
    RegisterRenderingSnapshotHandlers(registry);
}
```

### 步骤 4 — 跟踪 Apply 的三遍链接

创建实体 → 恢复组件 → 按 id 映射 SetParent。

*SceneDeserializer::Apply*

```cpp
// src/afire/scene/serialization/SceneSerializer.cpp (lines 436–437)
    // Pass 1: CreateGameObject for each EntityRecord → idToObject
    // Pass 2: TryRestore each ComponentRecord via FindByTag
    // Pass 3: SetParent(child, parent) using record.parentId
```

### 步骤 5 — 编辑器捕获回调

SceneEditor3DDemo 用 SceneCaptureContext 的 lambda 为摆放的道具解析网格和纹理路径。

*捕获上下文里的路径解析器*

```cpp
// src/afire/demo/SceneEditor3DDemo.cpp (lines 870–906)
ctx.resolveMeshAssetPath = [](const GameObject& owner, void* userData) -> Utf8String {
    SceneEditor3DDemo* self = static_cast<CaptureCtx*>(userData)->self;
    for (std::size_t i = 0; i < self->placed.GetSize(); ++i) {
        if (self->placed[i] == &owner) {
            return self->placedRel[i];
        }
    }
    return Utf8String{};
};
```

### 步骤 6 — Transform 往返单元测试

已知局部变换的实体 → Capture → Apply 进空世界 → 用 1e-4 误差比较矩阵。

### 步骤 7 — 从编辑器菜单保存

文件 → 保存，用 includeEntity 过滤做 Capture，再 WriteToFile。

### 步骤 8 — 里程碑：Transform + Mesh 往返

确认 scene.txt 里有摆放立方体的网格行和变换行，重新加载后视口位置也对。

## 5. 和引擎其余部分怎么接上

第十二篇的地形高度数组可以用自定义快照（载荷很大）。第十一篇的瓦片地图可以引用外部 TMX 路径。第十四篇的盒/球碰撞体处理器出现在扩展注册里。第十六篇的异步资源加载器完成延迟的 skinned_mesh 恢复。

把检视器可编辑字段和处理器载荷对照，设计师改的就是 Capture 写下的那些浮点。格式演进时，优先加新类型标签，不要拆已有载荷。

## 6. 坑与调试

- **序列化指针** — 始终用 id 和资源路径，不用地址。
- **忘了注册新组件** — 保存时静默漏掉；加载后实体少了预期行为。
- **Apply 顺序** — 全部实体存在之后才接父节点。
- **resolveMeshAssetPath 为空** — 内置槽会存成空白路径；恢复时退回槽位标签。
- **处理器标签写错** — `transform` 和 `Transform` 对不上，恢复会静默失败（找不到处理器）。

**调试流程：** 改变换，保存，在 scene.txt 里搜索。必须在浮点格式精度内和检视器一致。晚一帧说明面板 tick 在 OnRender 之后。

## 7. 练习

1. 给 PostProcessVolumeComponent 注册快照处理器。
2. 让带 Transform + MeshComponent 的实体往返，核对染色和槽位。
3. 加载资源路径缺失的场景，观察加载器错误或延迟挂起状态。
4. 捕获深度为 3 的父子链，核对文件里的 parentId 字段。
5. 在代码里构造一条 transform 的 ComponentRecord，TryRestore，不断磁盘 IO 就断言平移。

## 小结

组件快照为每种 ECS 类型准备一对 TryCapture/TryRestore 处理器。Afire 把带类型标签的记录放进 SceneDocument，用稳定实体 id 和三遍父子链接。

---

下一章：[异步加载](03-async-load-chi.md)。
