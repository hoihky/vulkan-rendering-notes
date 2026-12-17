# 场景编辑器 Demo

> **跟着做的里程碑：** SceneEditor3DDemo 存读之后，五个改过的实体恢复出来，视口外观一致。

**Spark API 说明：** SceneEditor3DDemo 的视口渲染和其他受光演示一样，走 **`world.Rendering().SubmitLit`**。下文提到 **`FillStandardLitSceneFromWorld`** 时，指的是同一个 **`LitSceneSubmitter`** 收集。

**你会学到：**

- 把 SceneEditor3DDemo 当成完整编辑器的垂直切片来跑。
- 经编辑器菜单用 v4 格式保存和加载场景。
- 用异步资源验证 创建 → 编辑 → 持久化 → 重新加载 这条循环。
- 序列化器改动之后，用这个演示当回归目标。

## 1. 要解决的问题

第十三篇第 1–5 章分别做了序列化、异步加载、编辑器外壳和面板。**SceneEditor3DDemo** 证明它们能一起工作：视口、摆放工具、层级/检视器、`SceneSerializer` 的 v4 输出、`SceneManager` 的异步收尾，以及同一个可执行文件里的 **`world.Rendering().SubmitLit`** HDR 渲染。

这个演示编码了 **编辑器专用策略**：哪些实体要保存（摆放的道具和用户光源），相对工程的路径如何经捕获回调解析，以及加载如何在异步 Apply 之前清掉过期的摆放数组。把五条回归矩阵当成合并门禁。序列化器的静默回归会丢掉美术的工作，编译却不会报错。

里程碑：摆五个道具，保存，异步重新加载，变换和网格路径在浮点容差内对得上。

## 1b. 概念深挖 — SceneEditor3DDemo 的保存策略

### ContentModel 过滤捕获内容

不是每个引导实体都属于关卡文件。`SceneEditorContentModel` 提供捕获谓词和路径上下文：

```cpp
// src/spark/demo/SceneEditor3DDemo.cpp
void SceneEditor3DDemo::SaveSceneToFile(Spark::GameWorld& w) {
    SceneCaptureContext ctx = contentModel.BuildCaptureContext();
    const auto includeEntity = [this](const GameObject* go) -> bool {
        return contentModel.ShouldCapture(go);
    };

    SceneSerializer serializer;
    SceneDocument document = serializer.Capture(w, ctx, includeEntity);
    document.header.assetsRoot = Utf8String(ScenePathResolver::AssetsRoot());
    serializer.WriteToFile(document, path.CStr());
}
```

摆放的道具和用户光源会保存；编辑器 Gizmo 壳和引导脚手架不会。策略集中在一处，不散落在序列化器的 `if` 里。

### 异步加载经 SceneManager 接入

加载先清掉过期的摆放数组，开始异步 Apply，资源登记完成后再收尾：

```cpp
void SceneEditor3DDemo::FinalizeAsyncSceneLoad(Spark::GameWorld& w) {
    contentModel.IntegrateLoadedInstance(w, loadedSceneId, pendingLoadDocument, hooks);
    instanceTracker.Register(loadedSceneId);
    selectedObject = nullptr;  // rebind selection after graph swap
}
```

每个 Simulate tick 都跑 `Pump()`。状态行显示 “Loading scene (async assets)…”，直到 `IsSceneReady` 返回 true。

### 五条回归矩阵当合并门禁

这个演示编码了编辑器专用的不变量：创建 → 改变换 → 保存 v4 → 异步重新加载 → 视口一致。序列化器的静默回归会丢掉美术工作，编译却不报错。把这个演示当成 ParticleDemo 那样的集成夹具。

## 2. 核心概念

### 垂直切片集成

`SceneEditor3DDemo` 是第十三篇的 **回归夹具**：编辑器视口、摆放工具、层级/检视器、存读、异步 SceneManager，以及标准 HDR 受光渲染，都在一个可执行文件里。角色和第八篇的 ParticleDemo、第十一篇的 Platformer2DDemo 相同。

```text
Ch1–2 SceneSerializer v4     → SaveSceneToFile / ReadFromFile
Ch3   SceneManager async     → BeginLoadSceneAsync + Pump + Finalize
Ch4   EditorApplication      → shared submit + bootstrap
Ch5   Panels                 → hierarchy selection + inspector readout
Ch6   This demo              → placed[] tracking + menu dispatch + checklist
```

### 菜单动作分发

ImGui 或 UI 菜单栏把文件 → 保存/加载路由到 `SceneEditorMenuAction` 枚举。集中分发让 UI 代码好读。保存调用 `SaveSceneToFile`；加载调用 `LoadSceneFromFile`，走 v4 异步路径，并对更老的课堂文件保留 v1/v2 回退。

状态行消息确认实体数和格式版本，这是用户能看见的“保存成功”证据。

### 已摆放实体的跟踪

演示用平行数组 `placed[]` 和 `placedRel[]`，把 GameObject* 映射到相对工程的资源路径。捕获回调查这些数组来解析网格和纹理路径。包含谓词只保存摆放的道具和 `userLights`，不保存引导用的太阳/地面，除非明确摆进去。

加载前 `ClearPlaced`，避免往非空世界里重新加载时道具重复。`userLights` 数组跟踪设计师生成的点光源，和引导太阳分开。

### 异步加载收尾

加载存下 `pendingLoadDocument`，启动 `BeginLoadSceneAsync`，设置 `sceneLoadInProgress`。Update 轮询 `IsSceneReady`；`FinalizeAsyncSceneLoad` 按 id 排序根，重新填摆放数组，恢复选择提示。状态：“Loaded N entities (SceneManager, async assets ready).”

### 播放模拟与编辑模拟

编辑器 tick 可以用模拟标志挡住 `PhysicsSubsystem::Simulate`。制作时专注变换，球不会掉穿地板。写清楚你们团队关卡设计和物理调节各用哪种模式。

### 端到端回归矩阵

每次序列化器合并之前跑一遍：

| 情形 | 预期 |
|------|----------|
| 没有摆放 | E 行为零或极少 |
| 单位立方体 | transform 加 mesh unit_cube |
| glTF 加光源 | 网格路径加 point_light |
| 加载两次 | 没有重复实体 |
| C 行损坏 | Apply 为 false，状态报错 |

创建 → 在检视器里改变换 → 保存 → 重新加载 → 画面一致，证明序列化、提交和编辑器集成是通的。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 里的落点。

### SceneEditor3DDemo 目标

**概念：** 垂直切片集成

**决策：** SceneEditor3DDemo 目标

**原因：** 一个二进制锻炼整套第十三篇栈；适合做 CI 冒烟测试。

**在 Spark 里：** `include/spark/demo/SceneEditor3DDemo.hpp`

### SceneEditorMenuAction 枚举加处理 lambda

**概念：** 菜单动作分发

**决策：** SceneEditorMenuAction 枚举加处理 lambda

**原因：** 保存场景 / 加载场景菜单项映射到成员函数。

**在 Spark 里：** `SceneEditor3DDemo.cpp` 的菜单 switch

### placed / placedRel 数组加 includeEntity lambda

**概念：** 已摆放实体的跟踪

**决策：** placed / placedRel 数组加 includeEntity lambda

**原因：** 编辑器专用的路径映射，不用改核心序列化器。

**在 Spark 里：** `SaveSceneToFile` 的捕获回调

### IsSceneReady 之后 FinalizeAsyncSceneLoad

**概念：** 异步加载收尾

**决策：** IsSceneReady 之后 FinalizeAsyncSceneLoad

**原因：** 把编辑器跟踪数组重新绑到加载出来的实体上。

**在 Spark 里：** `SceneEditor3DDemo::LoadSceneFromFile`

### Update 里可选的模拟门

**概念：** 播放模拟与编辑模拟

**决策：** Update 里可选的模拟门

**原因：** 制作时跳过物理；做物理摆放测试时再打开。

**在 Spark 里：** 编辑器 Update 的模拟标志

### 和 ThreeDDemo 同一个渲染器

**概念：** 端到端清单

**决策：** 和 ThreeDDemo 同一个渲染器

**原因：** 没有编辑器专用着色器，用来验证架构分离。

**在 Spark 里：** `world.Rendering().SubmitLit`（旧的 `FillStandardLitSceneFromWorld` 委托给同一套收集）

## 4. 实现走读

按顺序做。整本书都在扩展同一套小引擎；Spark 是可以编译、运行、对照 diff 的参考实现。

### 本章涉及的 Spark 文件

- `src/spark/demo/SceneEditor3DDemo.cpp`
- `include/spark/demo/SceneEditor3DDemo.hpp`
- `src/spark/scene/SceneManager.cpp`

### 步骤 1 — 启动 SceneEditor3DDemo

跑 Spark 场景编辑器演示。基线视口带摆放 UI、层级和文件菜单。

### 步骤 2 — 从工程浏览器摆放网格

生成 glTF 或单位立方体道具；用检视器移动；确认视口里有阴影和 HDR。`placedRel` 存相对路径，给 Capture 解析器用。

### 步骤 3 — 存到磁盘

文件 → 保存。检查 `scene_editor/scene.txt` 里有 `spark_scene_v4`、实体数、变换/网格行。

*SaveSceneToFile 的 Capture 加 WriteToFile*

```cpp
// src/spark/demo/SceneEditor3DDemo.cpp (lines 925–934)
SceneSerializer serializer;
const SceneDocument document = serializer.Capture(w, ctx, includeEntity);
if (!serializer.WriteToFile(document, path)) {
    SetStatusMessage(Spark::Utf8String("Save failed (could not open file)."));
    return;
}
SetStatusMessage(Spark::Utf8String(
        std::format("Saved {} entities (spark_scene_v4) → scene_editor/scene.txt",
                document.entities.GetSize()).c_str()));
```

### 步骤 4 — 异步加载路径

文件 → 加载。跟踪 BeginLoadSceneAsync、sceneLoadInProgress，以及资源 pump 期间的状态消息。

*LoadSceneFromFile 的异步分支*

```cpp
// src/spark/demo/SceneEditor3DDemo.cpp (lines 1064–1084)
ClearPlaced(w);
ClearUserLights(w);
pendingLoadDocument = document;
Spark::SceneLoadOptions options{};
options.assetsRoot = SPARK_ASSETS_DIR;
options.additive = true;
loadedSceneId = sceneManager->BeginLoadSceneAsync(document, path, options);
sceneLoadInProgress = true;
if (sceneManager->IsSceneReady(loadedSceneId)) {
    FinalizeAsyncSceneLoad(w);
    sceneLoadInProgress = false;
} else {
    SetStatusMessage(Spark::Utf8String("Loading scene (async assets)…"));
}
```

### 步骤 5 — 就绪时收尾

在 Update 里轮询 IsSceneReady；FinalizeAsyncSceneLoad 重新填摆放跟踪数组。

*FinalizeAsyncSceneLoad — 扫描实例实体*

```cpp
// src/spark/demo/SceneEditor3DDemo.cpp (lines 956–980)
void SceneEditor3DDemo::FinalizeAsyncSceneLoad(Spark::GameWorld& w) {
    Spark::Array<Spark::GameObject*> instanceObjects;
    w.ForEachGameObject([&](Spark::GameObject* object) {
        if (object != nullptr && object->GetSceneInstanceId() == loadedSceneId) {
            instanceObjects.PushBack(object);
        }
    });
    SortObjectsById(instanceObjects);
    // Rebuild placed[] and userLights from pendingLoadDocument component records
}
```

### 步骤 6 — 视觉 diff 回归

保存前和重新加载后各截一张。对比变换、材质、光源数量。编辑器相机不保存，需要手动对齐。

### 步骤 7 — 破坏 Transform 处理器的测试

故意弄坏 sscanf 格式；验证加载错误处理。提交前先改回来。

### 步骤 8 — 里程碑：五个实体的存读

用 5 个摆放实体完成存读清单，其中有一个点光源和一条 glTF 网格路径。

## 5. 和引擎其余部分怎么接上

视口里碰到第九篇的阴影，可选的检视器扩展里碰到第十篇的后处理体积，模拟标志打开时碰到第十四篇的物理，停靠面板开着时碰到第十六篇的尺寸变化。正式产品发布的编辑器二进制和运行时游戏共享同一套库。

同一文件里的旧 v1/v2 加载器用来教迁移。只读它们来理解历史；新的课程作业只用 v4。

## 6. 坑与调试

- **新组件没有注册表项就保存** — 重新加载时数据静默丢失。
- **往非空世界里加载却没清空** — 太阳和地面重复；先调用 ClearPlaced。
- **编辑器相机被序列化** — 预期是不存；只有创作出来的实体会持久化。
- **忘了 Pump SceneManager** — 加载会永远停在 “async assets”。
- **手动 DestroyGameObject 之后 placed 数组不同步** — 在删除处理里从 placed[] 移除。

**调试流程：** 存读或物理画面对不上时，自上而下查：(1) 在 CPU 上打 ECS 组件字段，(2) 确认更新 tick 顺序，(3) 在失败的处理器上断点，(4) 抓 RenderDoc，把绘制数和预期变换对照。

## 7. 练习

1. 用 5 个摆放实体完成存读清单，其中有一个点光源和一条 glTF 网格路径。
2. 暂时弄坏 Transform 序列化器的 sscanf 格式，确认加载错误状态。
3. 层级和检视器都开着时，分析编辑器 Update 对 OnRender。
4. 在异步资源 pump 期间加载场景；收尾后 placed[] 数量和保存的实体数一致。
5. 跑问题一节里的测试矩阵：空保存、单个立方体、glTF+光源、加载两次、损坏的 C 行。

## 小结

SceneEditor3DDemo 把编辑器外壳、面板、序列化和 SceneManager 异步加载收成一个垂直切片。把它当成第十三篇全部工作的回归目标。新的课程作业应统一用 spark_scene_v4。

---

继续阅读 [第十四篇 — 物理](../part-14-physics/index-chi.md)。
