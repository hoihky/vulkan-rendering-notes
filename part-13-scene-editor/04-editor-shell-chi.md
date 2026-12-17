# 编辑器应用

> **跟着做的里程碑：** 编辑器视口能画出引导场景，飞行相机和面板外壳都能用。

**Spark API 说明：** 编辑器视口渲染和运行时演示一样，走 **`world.Rendering().SubmitLit`** / **`FillLit`**。对照旧片段时，本章仍会提到 **`FillStandardLitSceneFromWorld`**。那个名字委托给 **`LitSceneSubmitter`**。

**你会学到：**

- 围绕现有引擎的 Update/Render 循环搭编辑器外壳。
- 引导一个默认场景，让视口立刻有反馈。
- 面板之间共享 EditorContext，不用全局状态。
- 和运行时演示用同一条 `world.Rendering().SubmitLit` 提交路径。
- 用停靠视口的裁剪矩形，让 3D 场景只画在中央面板区域。

## 1. 要解决的问题

设计师需要 **视口 + 层级 + 检视器**，同时不必维护第二套技术栈。Spark 的 `EditorApplication` 引导一个默认受光场景，跑正常渲染路径，并用和第十一篇叠加层相同的 UI 画布系统托管停靠面板。

你会跟踪引导过程，确认提交和 ThreeDDemo 一致，并接上 EditorContext，让第 5 章的面板能实时列出和编辑实体。

里程碑：启动编辑器。在接保存菜单之前，HDR 受光视口里有地面、太阳、示例立方体，以及能用的 WASD + 右键飞行相机。

## 1b. 概念深挖 — EditorApplication 的更新循环

### 同一条引擎循环，多几块 UI 画布

`EditorApplication` 不另开渲染器。它实现和 ThreeDDemo 相同的 `OnUpdate` / `OnRender` 钩子，再在上面叠停靠面板和选择：

```cpp
// src/spark/editor/EditorApplication.cpp
void EditorApplication::OnUpdate(const FrameTiming& timing, Scene& scene, IEngineContext& engineContext) {
    context.world = &scene.GetWorld();
    context.selection = &selection;
    context.viewport = &viewport;
    // ... wire EditorContext for panels ...

    ProcessUiCanvasesInput(scene, engineContext.GetInput(), fbW, fbH, ...);
    PumpSceneLoads(scene.GetWorld());

    const bool editingEnabled = !playSession.IsActive();
    if (editingEnabled) {
        HandleEditModeInput(engineContext, scene.GetWorld());
    }

    viewport.Simulate(timing, scene, engineContext, selection, worldViewport, ...);
    TickPanels(timing, scene, engineContext);
}
```

**关键顺序：** 先处理 UI 输入（面板抢走指针），再做异步场景 pump，然后是视口相机，最后是面板 tick。

### EditorContext 代替全局变量

面板每帧收到一份共享的 `EditorContext`：世界指针、选择、命令栈、视口、内容模型。没有持有过期实体副本的静态单例；检视器通过这个上下文读活的 `TransformComponent`。

### 提交路径和运行时演示一致

`OnRender` 经和 ThreeDDemo 相同的 `world.Rendering().SubmitLit` 路径建 `SceneRenderParams`（旧名 `FillStandardLitSceneFromWorld`）。停靠视口提供裁剪矩形，3D 只画在中央面板区域。HDR、阴影和色调映射与第十篇相同。

## 2. 核心概念

### 编辑器循环与运行时游戏循环

编辑器跑的是和 ThreeDDemo **同一条** 引擎 Update/Render 管线，不是另开的 WPF 或 Electron 外壳。`EditorApplication` 实现场景生命周期钩子：`OnAttach` 引导内容，`OnUpdate` 驱动相机和面板，`OnRender` 构建 `SceneRenderParams` 并提交。没有第二个 Vulkan 设备，也没有重复的渲染器，只是在上面多了 UI 画布和选择逻辑。

### 引导默认场景

设计师期望视口立刻有反馈。`BootstrapDefaultScene` 创建 Ground（已注册网格 + 地面平面槽的 MeshComponent）、Sun（抬高变换的点光源）和 SampleCube（材质调节目标）。这和运行时演示的约定一致，用户加载存档之前，光照和阴影看起来就熟悉。

引导实体通常被 **排除** 在保存谓词之外，只有用户摆放的道具会持久化。

### EditorContext 共享状态

面板和工具通过 `EditorContext` 读写：指向 `GameWorld` 的指针、`EditorSelection`、工程路径、工作区模式、状态行缓冲。避免全局变量。多种编辑器模式换上下文字段，面板不用重编译。

选择驱动检视器和高亮通道；工程根驱动资源浏览器，列出 `SPARK_BUILD_ASSETS_DIR` 或用户打开的文件夹。

### 视口相机与创作相机

编辑器飞行相机（`UpdateViewportCamera`）独立于序列化的 `CameraComponent` 实体。WASD + 右键观察用来导航 **视图**；场景里的游戏相机只在播放模式跑完整游戏逻辑时才渲染。编辑器相机在 `OnRender` 里填 viewProj，不写进场景文件。

F1 切换光标捕获；滚轮缩放尊重 `UiConsumesGamePointer`，面板先吃掉滚轮事件。

### 提交路径不变

`OnRender` 调用 `world.Rendering().SubmitLit`（或旧的 `FillStandardLitSceneFromWorld`）→ 填 `SceneRenderParams` → 引擎呈现。函数族和 ThreeDDemo、SceneEditor3DDemo 的运行时视口相同。停靠布局给出的世界视口裁剪矩形，把 3D 渲染夹在中央面板区域。UI 之后经 `PaintUiCanvases` 绘制。

这验证了架构：编辑器是场景提交的 **客户**，不是 VulkanRenderer 的分叉。

### 选择高亮反馈

`HighlightSelection` 临时抬高选中实体 `MaterialComponent` 的自发光，用可见的边光，不用单独的描边通道。选择变化时清掉上一次的高亮。在检视器里改变换会改 ECS；下一次 OnRender 提交同一帧就能看到移动。

### 编辑器 tick 与游戏 tick

```text
OnUpdate: UI input → TickPanels → fly camera
OnRender: world.Rendering().SubmitLit → scissor → PaintUiCanvases
```

| 模式 | Simulate | 变换权威 |
|------|----------|---------------------|
| 编辑 | 关 | 检视器 |
| 播放 | 开 | 物理积分器 |

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 里的落点。

### EditorApplication 的场景钩子

**概念：** 编辑器循环与运行时游戏循环

**决策：** EditorApplication 的场景钩子

**原因：** 复用演示里的 ISceneApplication 模式，一个引擎二进制承载编辑器模式。

**在 Spark 里：** `include/spark/editor/EditorApplication.hpp`

### OnAttach 时 BootstrapDefaultScene

**概念：** 引导默认场景

**决策：** OnAttach 时 BootstrapDefaultScene

**原因：** 立刻有受光视口；地面范围与 kSceneGroundHalfExtent 一致。

**在 Spark 里：** `EditorApplication::BootstrapDefaultScene`

### 传给面板的 EditorContext 结构体

**概念：** EditorContext 共享状态

**决策：** 把 EditorContext 结构体传给面板

**原因：** 世界、选择、工程、statusLine，面板不通过单例访问 GameWorld。

**在 Spark 里：** `include/spark/editor/EditorContext.hpp`

### 编辑器自有的 ViewportCamera

**概念：** 视口相机与创作相机

**决策：** 编辑器自有的 ViewportCamera

**原因：** 导航独立于保存下来的 CameraComponent，DCC 风格编辑器都这么预期。

**在 Spark 里：** EditorApplication.cpp 里的 `UpdateViewportCamera`

### OnRender 里的 world.Rendering().SubmitLit

**概念：** 提交路径不变

**决策：** OnRender 里的 `world.Rendering().SubmitLit`（旧名 `FillStandardLitSceneFromWorld`）

**原因：** 和运行时相同的受光收集；停靠裁剪只为面板布局服务。

**在 Spark 里：** `EditorApplication::OnRender`

### MaterialComponent 上的自发光抬升

**概念：** 选择高亮反馈

**决策：** MaterialComponent 上的自发光抬升

**原因：** 便宜的视觉反馈，不用额外渲染通道。

**在 Spark 里：** `HighlightSelection`

## 4. 实现走读

按顺序做。整本书都在扩展同一套小引擎；Spark 是可以编译、运行、对照 diff 的参考实现。

### 本章涉及的 Spark 文件

- `src/spark/editor/EditorApplication.cpp`
- `include/spark/editor/EditorApplication.hpp`
- `include/spark/editor/EditorContext.hpp`

### 步骤 1 — 读 BootstrapDefaultScene

地面注册、太阳点光源、带材质的示例立方体。

*BootstrapDefaultScene 创建实体*

```cpp
// src/spark/editor/EditorApplication.cpp (lines 39–70)
void EditorApplication::BootstrapDefaultScene(GameWorld& world) {
    groundMesh = MakeShared<Mesh>(Utf8String("EditorGround"));
    *groundMesh = Mesh::CreateGroundPlane(kSceneGroundHalfExtent);
    world.RegisterMesh(groundMesh, "spark/editor/ground");

    GameObject* ground = world.CreateGameObject();
    ground->GetName() = Utf8String("Ground");
    ground->AddComponent<TransformComponent>();
    ground->AddComponent<MeshComponent>(
            groundMesh, SceneMeshSlot::GroundPlane, Vector3{0.45F, 0.48F, 0.5F});

    GameObject* sun = world.CreateGameObject();
    sun->GetName() = Utf8String("Sun");
    TransformComponent* sunTr = sun->AddComponent<TransformComponent>();
    sunTr->SetTranslation({18.0F, 28.0F, 12.0F});
    sun->AddComponent<PointLightComponent>(Vector3{1.0F, 0.96F, 0.9F}, 2.4F, 120.0F);

    GameObject* sample = world.CreateGameObject();
    sample->GetName() = Utf8String("SampleCube");
    sample->AddComponent<TransformComponent>()->SetTranslation({0.0F, 0.5F, 0.0F});
    sample->AddComponent<MeshComponent>(SharedPtr<Mesh>{}, SceneMeshSlot::UnitCube, Vector3{0.72F, 0.35F, 0.28F});
}
```

### 步骤 2 — 跟踪 OnAttach 顺序

空间划分、字体、引导、BuildEditorUi。第一帧能画出来，顺序很重要。

*OnAttach 钩子*

```cpp
// src/spark/editor/EditorApplication.cpp (lines 191–198)
void EditorApplication::OnAttach(Scene& scene, IEngineContext& /*context*/) {
    scene.SetSpatialPartitionKind(ScenePartitionKind::BoundingVolumeHierarchy);
    MountEditorUiFonts(scene.GetWorld());
    BootstrapDefaultScene(scene.GetWorld());
    BuildEditorUi(scene.GetWorld());
    viewportCamera.position = {8.0F, 6.0F, 14.0F};
    viewportCamera.SnapLookAt({0.0F, 0.0F, 0.0F});
}
```

### 步骤 3 — BuildEditorUi 和面板接线

创建层级、检视器、工程面板；绑定 EditorContext；加载停靠布局。

*BuildEditorUi 的面板设置*

```cpp
// src/spark/editor/EditorApplication.cpp (lines 68–117)
void EditorApplication::BuildEditorUi(GameWorld& world) {
    hierarchyPanel = MakeUnique<HierarchyPanel>();
    inspectorPanel = MakeUnique<InspectorPanel>();
    projectPanel = MakeUnique<ProjectBrowserPanel>();

    context.world = &world;
    context.selection = &selection;
    context.project = &project;
    context.statusLine = statusLine;

    for (IEditorPanel* panel : {hierarchyPanel.Get(), inspectorPanel.Get(), projectPanel.Get()}) {
        panel->OnAttach(context);
    }

    Ui::TryLoadSceneEditorLayout(layout);
    dock.SetPanels(
            hierarchyPanel->ReleaseRootElement(),
            projectPanel->ReleaseRootElement(),
            inspectorPanel->ReleaseRootElement());
    guiCanvas = guiCanvasObject->AddComponent<UiCanvasComponent>();
    guiCanvas->SetTheme(Ui::UiTheme::SceneEditorDark());
    guiCanvas->SetRoot(dock.ReleaseRootElement());
}
```

### 步骤 4 — 启动编辑器目标

编译并运行 Spark 编辑器应用。确认视口里有地面、太阳光照和示例立方体。

### 步骤 5 — 看 OnUpdate 的输入路由

飞行相机之前先 ProcessUiCanvasesInput。右键不能去滚层级。

*OnUpdate 的 tick 顺序*

```cpp
// src/spark/editor/EditorApplication.cpp (lines 227–241)
void EditorApplication::OnUpdate(const FrameTiming& timing, Scene& scene, IEngineContext& context) {
    ProcessUiCanvasesInput(scene, context.GetInput(), fbW, fbH, contentScaleX, contentScaleY);
    UpdateViewportCamera(timing, context);
    TickPanels(timing, scene, context);
    if (fpsText != nullptr) {
        fpsText->SetText(statusLine);
    }
}
```

### 步骤 6 — 确认 OnRender 提交

world.Rendering().SubmitLit，裁剪矩形来自停靠，PaintUiCanvases 画编辑器边框。

*OnRender 的场景提交加 UI 绘制*

```cpp
// src/spark/editor/EditorApplication.cpp (lines 243–290)
void EditorApplication::OnRender(Scene& scene, IEngineContext& context) {
    HighlightSelection(scene);
    LitSceneSubmitOptions opts{}; /* lights, culling, … */
    world.Rendering().SubmitLit(context, viewProj, viewportCamera.position, opts);
    // Legacy excerpt: FillStandardLitSceneFromWorld(scene.GetWorld(), context, viewProj, ...);
    const Ui::Rect worldViewport = dock.GetWorldViewportRect();
    if (worldViewport.width > 1.0F && worldViewport.height > 1.0F) {
        params.worldViewportScissorEnabled = true;
        params.worldViewportScissorX = worldViewport.x;
        // ...
    }
    PaintUiCanvases(scene, params, fbW, fbH);
}
```

### 步骤 7 — 布局持久化

`TryLoadSceneEditorLayout` 恢复停靠宽度。确认面板排列在重启后还在。

### 步骤 8 — 里程碑：受光的引导视口

接保存菜单之前，HDR 受光视口里已经有阴影。

## 5. 和引擎其余部分怎么接上

第 5 章的面板消费 EditorContext。第十一篇的 ImGui/UI 后端和编辑器共享输入路由。第十六篇的交换链重建必须处理停靠视口的尺寸变化。SceneEditor3DDemo（第 6 章）在这个外壳上扩展摆放工具和存读菜单。

字体挂载在 BuildEditorUi 之前。缺字体时面板边框会显示豆腐块。OnDetach 销毁 EditorGui 画布实体并重置面板，热重载时不会出现重复画布。

## 6. 坑与调试

- **给编辑器再开一个 Vulkan 设备** — 和游戏用同一个渲染器实例。
- **直接改 SceneRenderParams** — 改 ECS；提交每帧重建快照。
- **忘了保存布局** — 每次启动面板排列都会重置。
- **相机被误存进去** — 编辑器飞行相机不是玩法状态。
- **UI 没吃掉指针** — 相机会和面板点击打架；先调用 ProcessUiCanvasesInput。

**调试流程：** RenderDoc 里绘制铺满整个帧缓冲、盖在面板下面，说明裁剪没生效；查停靠的 `GetWorldViewportRect`。裁剪尺寸为零时，3D 区域是黑的，UI 仍可见，那是布局加载问题。

## 7. 练习

1. 启动编辑器，确认地面 + 太阳 + 立方体带阴影；抓 RenderDoc，看到 HDR 场景通道的绘制。
2. 切换 F1 光标捕获；焦点在面板里打字时，确认 WASD 不再移动视口。
3. 调整停靠面板大小，重启，确认 EditorLayoutStore 把侧栏宽度恢复到 10 像素以内。
4. 选中 SampleCube，确认自发光高亮。
5. 把 OnRender 和 ThreeDDemo diff，只列出裁剪和 UI 绘制的差别。

## 小结

EditorApplication 用引导场景、EditorContext 和共享的受光提交包住引擎循环。渲染使用 `world.Rendering().SubmitLit`，带停靠视口裁剪，管线和游戏相同（旧的 `FillStandardLitSceneFromWorld` 委托给 `LitSceneSubmitter`）。

---

下一章：[编辑器面板](05-editor-panels-chi.md)。
