# 异步加载

> **跟着做的里程碑：** 大场景加载时主线程不会连续多帧卡住；资源在随后几帧里出现。

**你会学到：**

- 把场景文件解析成 SceneDocument，同时不堵住 PresentFrame。
- 经 SceneManager 在主线程上应用 SceneDocument。
- 用 SceneInstanceId 跟踪在途加载，Pump 直到就绪。
- 处理异步资源的延迟组件恢复。

## 1. 要解决的问题

第 1–2 章同步保存和加载场景。十个实体没问题，正式关卡有几百个网格、蒙皮角色和纹理数组时就不可接受。一次 `LoadSceneFromFile` 一直堵到每个 `TryRestore` 都成功，会卡住同一条线程：输入、物理（第十四篇）、UI 面板 tick，以及 `PresentFrame`。

Afire 的 **异步加载** 把三件事拆开：(1) 把字节解析成 `SceneDocument`，(2) 在主线程上应用实体图和同步组件，(3) 等 `GameWorldAssetLoader` 的 IO 完成后再做延迟恢复。`SceneManager` 拥有这个生命周期。你拿一个 `SceneInstanceId`，每个引擎 tick 调用 `Pump()`，在重新绑定编辑器选择之前轮询 `IsSceneReady`。

里程碑：异步加载一个带 glTF 引用的场景；状态行先显示 “Loading scene (async assets)…”，再变成 “Loaded N entities”，主线程不会连续多帧卡住。

## 1b. 概念深挖 — SceneManager 的 Pump 生命周期

### 三阶段加载：解析、应用、收尾

大场景把工作拆开，让 `PresentFrame` 不被磁盘堵住：

```text
BeginLoadScene(path)
  → parse file into SceneDocument (can be async)
  → ApplyDocumentInstance on main thread (entities + sync components)
  → defer mesh/gltf_scene restores until assets ready

Each frame: SceneManager::Pump()
  → GameWorldAssetLoader::Pump (worker → main register)
  → RetryPendingComponents for each in-flight instance
  → IsSceneReady(id) when pending queue empty
```

### 延迟恢复回调

`TryRestore` 需要的 glTF 还没进缓存时，处理器返回 false，记录进入 `pendingComponents`：

```cpp
// src/afire/scene/core/SceneManager.cpp
void SceneManager::RetryPendingComponents(LoadedSceneInstance& instance) {
    for (each pending record) {
        const IComponentSnapshotHandler* handler =
                ComponentSnapshotRegistry::Default().FindByTag(pending.record.kind.CStr());
        if (handler->TryRestore(*pending.object, pending.record, world, ctx)) {
            continue;  // succeeded — drop from queue
        }
        stillPending.PushBack(pending);  // retry next Pump
    }
}
```

`Apply` 注册 `onDeferredComponent`，让异步处理器把工作排队，而不是堵住。

### Pump 把资源加载器和场景就绪绑在一起

```cpp
void SceneManager::Pump() {
    world.GetAssetLoader().Pump(world);
    for (each LoadedSceneInstance not ready) {
        RetryPendingComponents(instance);
        FinalizeInstanceReadyState(instance);
    }
}

bool SceneManager::IsSceneReady(const SceneInstanceId id) const noexcept {
    return instance->ready && !instance->failed;
}
```

编辑器和演示每个 Update tick 都调用 `Pump()`。第十六篇的异步资源一章用同一个钩子扩展进度 UI。

## 2. 核心概念

### 为什么异步加载重要

大场景要解析几千行，并触发网格和纹理 IO。把这些同步放进 `LoadSceneFromFile`，会卡住同样调用 `PresentFrame` 的线程：能看见的卡顿、输入延迟，以及 macOS MoltenVK 上的交换链超时。

**异步加载** 把文档解析和资源请求移出关键路径，同时把 ECS 变更和 GPU 资源创建留在主线程。Afire 的规则要求它们在主线程。用户会立刻看到带变换的实体；纹理和蒙皮网格在随后几帧里补齐。

### SceneManager 的职责

`SceneManager` 拥有已加载场景的 **实例**，每个用 `SceneInstanceId` 标记。它包住 `SceneDeserializer::Apply`，跟踪每个实例的根对象，并协调 `GameWorldAssetLoader` 做挂起组件的恢复。`Pump()` 推进资源加载，并重试延迟处理器。

游戏调用 `BeginLoadSceneAsync`，再轮询 `IsSceneReady`，玩法继续。编辑器显示状态 “Loading scene (async assets)…”，直到 `FinalizeInstanceReadyState` 标成就绪。

### 解析与 Apply 的线程

Afire 的异步入口在调用线程（常常是主线程）把文件读进 `SceneDocument`，然后 `BeginLoadSceneInternal` 立刻跑 Apply，但组件会挂起，直到资源到达。重的文件 IO 在你的引擎里可以挪到工作线程；**Apply 和 GameObject 创建留在主线程**。

不要从工作线程调用 `world.CreateGameObject`。那会和 Update、物理、渲染快照抢。

### 延迟的组件恢复

Apply 第一次跑时，蒙皮网格和大资源可能还不在内存里。处理器把 `PendingComponentRestore` 记录排队；`RetryPendingComponents` 每次 Pump 都尝试恢复，直到成功或硬失败。

这个模式可以推广到第 **十六** 篇的流式加载：实体先带着变换出现，glTF 解码完成时网格再弹进来。`skinned_mesh` 的软失败让单个英雄资源缺失时，整个关卡不会一起失败。

### SceneInstanceId 与卸载

每次加载分配一个唯一实例 id；实体用 `SetSceneInstanceId` 打标，方便整批卸载。`UnloadScene(id)` 销毁根子树，不动其他实例。用 `additive = false` 打开新文件时，会先调用 `UnloadAllScenes`。

用户在 A 还挂着时打开文件 B，应丢掉过期实例或取消资源请求，避免太阳和地面实体重复。

### 进度与 Pump 的接入

引擎中央 tick 应在资源加载器 pump 旁边调用 `sceneManager.Pump()`。没有 Pump，挂起组件永远不会解开，`IsSceneReady` 会一直是 false。

```text
BeginLoad → ApplyDocumentInstance → Pump loops → IsSceneReady
```

| 状态 | pendingComponents | 用户看到的 |
|-------|-------------------|--------------|
| 加载中 | >0 | 状态行显示挂起数量 |
| 就绪 | 0 | 收尾编辑器数组 |
| 失败 | 任意 | 错误，并 UnloadScene |

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 里的落点。

### BeginLoadSceneAsync 加 IsSceneReady 轮询

**概念：** 为什么异步加载重要

**决策：** BeginLoadSceneAsync 加 IsSceneReady 轮询

**原因：** 主线程保持响应；资源经现有加载器流进来。

**在 Afire 里：** `src/afire/scene/SceneManager.cpp`

### 带 pendingComponents 的 LoadedSceneInstance 表

**概念：** SceneManager 的职责

**决策：** 带 pendingComponents 的 LoadedSceneInstance 表

**原因：** 把每个文件的加载状态封起来；演示持有 SceneInstanceId 句柄。

**在 Afire 里：** `include/afire/scene/SceneManager.hpp`

### ApplyDocumentInstance 只在主线程

**概念：** 解析与 Apply 的线程

**决策：** ApplyDocumentInstance 只在主线程

**原因：** 和同步加载同一条 Apply 路径，差别只在调度。

**在 Afire 里：** `SceneManager::ApplyDocumentInstance`

### 每次 Pump 都 RetryPendingComponents

**概念：** 延迟的组件恢复

**决策：** 每次 Pump 都 RetryPendingComponents

**原因：** Skinned_mesh 和异步资源在不堵住第一帧的情况下解开。

**在 Afire 里：** `SceneManager::RetryPendingComponents`

### 在根上 TagSubtreeSceneInstance

**概念：** SceneInstanceId 与卸载

**决策：** 在根上 TagSubtreeSceneInstance

**原因：** 整批销毁已加载内容；以后支持叠加的多场景。

**在 Afire 里：** `SceneManager::UnloadScene`

### Pump 合并 assetLoader 和实例收尾

**概念：** 进度与 Pump 的接入

**决策：** Pump 合并 assetLoader 和实例收尾

**原因：** 引擎 tick 里所有异步场景工作只有一个调用点。

**在 Afire 里：** `SceneManager::Pump`

## 4. 实现走读

按顺序做。整本书都在扩展同一套小引擎；Afire 是可以编译、运行、对照 diff 的参考实现。

### 本章涉及的 Afire 文件

- `src/afire/scene/SceneManager.cpp`
- `include/afire/scene/SceneManager.hpp`
- `src/afire/demo/SceneEditor3DDemo.cpp`

### 步骤 1 — 读 BeginLoadSceneAsync 入口

文件路径变体先读文档，再委托给文档重载。

*BeginLoadSceneAsync 重载*

```cpp
// src/afire/scene/SceneManager.cpp (lines 133–203)
SceneInstanceId SceneManager::BeginLoadSceneAsync(const char* path, const SceneLoadOptions& options) {
    SceneDocument document;
    SceneDeserializer deserializer;
    if (!deserializer.ReadFromFile(path, document)) {
        return kInvalidSceneInstanceId;
    }
    return BeginLoadSceneAsync(document, path, options);
}

SceneInstanceId SceneManager::BeginLoadSceneAsync(
        const SceneDocument& document, const char* path, const SceneLoadOptions& options) {
    if (!options.additive) {
        UnloadAllScenes();
    }
    return BeginLoadSceneInternal(document, path, options);
}
```

同步的 `LoadSceneFromFile` 会 Pump 到 `kMaxPumpIterations` 直到就绪。把帧卡顿曲线和异步摊开的情况对比。

### 步骤 2 — 跟踪 ApplyDocumentInstance

带延迟钩子的 Apply，收集根，重试挂起项，收尾就绪状态。

*ApplyDocumentInstance 流水线*

```cpp
// src/afire/scene/SceneManager.cpp (lines 57–131)
void SceneManager::ApplyDocumentInstance(
        const SceneDocument& document, LoadedSceneInstance& instance, const SceneLoadOptions& options) {
    SceneApplyContext ctx{};
    ctx.assetsRoot = options.assetsRoot;
    ctx.sceneInstanceId = instance.id;
    ctx.assetLoader = &assetLoader;
    ctx.onDeferredComponent = OnDeferredComponentStatic;
    ctx.deferredUserData = &instance;

    HashMap<std::uint64_t, GameObject*> idMap;
    if (!deserializer.Apply(document, world, ctx, &idMap)) {
        instance.failed = true;
        return;
    }
    // Collect root objects (parentId < 0), TagSubtreeSceneInstance
    RetryPendingComponents(instance);
    FinalizeInstanceReadyState(instance);
}
```

### 步骤 3 — 看 RetryPendingComponents

延迟处理器的重试循环：skinned_mesh 软失败，其他种类硬失败。

*挂起组件重试*

```cpp
// src/afire/scene/SceneManager.cpp (lines 57–87)
void SceneManager::RetryPendingComponents(LoadedSceneInstance& instance) {
    for (std::size_t i = 0; i < instance.pendingComponents.GetSize(); ++i) {
        PendingComponentRestore pending = instance.pendingComponents[i];
        const IComponentSnapshotHandler* handler =
                ComponentSnapshotRegistry::Default().FindByTag(pending.record.kind.CStr());
        if (handler->TryRestore(*pending.object, pending.record, world, ctx)) {
            continue;  // success — drop from pending
        }
        if (std::strcmp(pending.record.kind.CStr(), "skinned_mesh") != 0) {
            instance.failed = true;
        }
        stillPending.PushBack(MoveTemp(pending));
    }
    instance.pendingComponents = MoveTemp(stillPending);
}
```

### 步骤 4 — 把 Pump 接进引擎 tick

调用顺序：玩法 Update → `sceneManager.Pump()` → 渲染 OnRender。

### 步骤 5 — 编辑器 LoadSceneFromFile 的异步路径

清掉已摆放实体，存下文档，用 assetsRoot 调用 BeginLoadSceneAsync。

*从编辑器菜单异步加载*

```cpp
// src/afire/demo/SceneEditor3DDemo.cpp (lines 1053–1084)
ClearPlaced(w);
ClearUserLights(w);
pendingLoadDocument = document;
Afire::SceneLoadOptions options{};
options.assetsRoot = AFIRE_ASSETS_DIR;
options.additive = true;
loadedSceneId = sceneManager->BeginLoadSceneAsync(document, path, options);
sceneLoadInProgress = true;
if (sceneManager->IsSceneReady(loadedSceneId)) {
    FinalizeAsyncSceneLoad(w);
    sceneLoadInProgress = false;
} else {
    SetStatusMessage(Afire::Utf8String("Loading scene (async assets)…"));
}
```

### 步骤 6 — 在 Update 里轮询 IsSceneReady

```cpp
if (sceneLoadInProgress && sceneManager->IsSceneReady(loadedSceneId)) {
    FinalizeAsyncSceneLoad(world);
    sceneLoadInProgress = false;
}
```

### 步骤 7 — 取消被取代的加载

用户在加载中途打开第二个文件时，UnloadScene(oldId)。

### 步骤 8 — 里程碑：异步加载不卡顿

对比异步和同步内部 pump 期间的最大帧毫秒。创建实体时没有连续多帧卡顿。

## 5. 和引擎其余部分怎么接上

第十六篇把工作线程池推广到资源解码。第 4–5 章的编辑器在状态行显示加载状态。第六篇的 glTF 导入经同一个资源加载器挂起队列完成。带内部 pump 循环的同步 `LoadSceneFromFile` 仍留给工具脚本。

异步加载完成时，编辑器收尾应设置 `needsTreeRebuild`，这样层级不用重启就能显示新实体。

## 6. 坑与调试

- **从工作线程 Apply** — GameWorld 上会数据竞争；只在主线程。
- **忘了 Pump** — 加载永远完不成；IsSceneReady 一直是 false。
- **同一份文档 Apply 两次** — 实体重复；用加载状态标志挡住。
- **模拟还在跑时加载** — 先暂停物理，或先加载进暂存世界。
- **additive=false 却没清空** — 上一次编辑会话留下孤儿实体。

**调试流程：** 每次 Pump 打印 `pendingComponents.GetSize()`。连续 60 帧以上不变，说明资源路径错了，或漏了 Pump。

## 7. 练习

1. 异步加载 100 个实体的场景，记下前 60 帧的主线程帧毫秒。
2. 第一个文件还没完成就打开第二个，取消在途加载。
3. 延迟 skinned_mesh：网格还挂着时，确认实体已经带着变换存在。
4. 对比同步 LoadSceneFromFile 的内部 pump 和异步摊开：总墙钟时间对单帧最大 dt。
5. 在编辑器状态行实现进度，显示 pendingComponents.GetSize()。

## 小结

异步加载先立刻应用 SceneDocument，再经 Pump 和延迟处理器解开资源。Afire 通过 SceneManager 露出 BeginLoadSceneAsync 和 SceneInstanceId。每帧不 Pump 的话，pendingComponents 永远排不空，IsSceneReady 会一直是 false。

---

下一章：[编辑器应用](04-editor-shell-chi.md)。
