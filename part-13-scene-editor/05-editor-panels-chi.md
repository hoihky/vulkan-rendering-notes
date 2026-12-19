# 编辑器面板

> **跟着做的里程碑：** 检视器里改 Transform，实体在视口里立刻移动；层级选择保持同步。

**你会学到：**

- 做层级、检视器和工程浏览器面板，实现 IEditorPanel。
- 通过直接改活的 ECS 来编辑 Transform 和组件字段。
- 用场景修订哈希高效重建层级树。
- 路由输入，让 UI 在视口相机之前吃掉指针。

## 1. 要解决的问题

没有面板的编辑器外壳只是一个 3D 视口。**层级** 用来浏览实体的父子关系；**检视器** 把选中对象的组件数据摊开；**工程** 浏览磁盘上的资源。Afire 把它们做成 `IEditorPanel` 插件，由 `EditorDockShell` 排列。面板内容用的是第十一篇那套保留模式 UI，不是另开一套 Dear ImGui 即时模式。

架构上的检验：在检视器里改 Transform，保存场景（第 1–2 章），重新加载（第 3 章），确认值能往返。如果检视器拿的是 **副本**，保存会写下过期数据，视口却显示副本的值。这是典型的学生 bug。Afire 的 InspectorPanel 读活组件；可编辑控件必须对真正的 `TransformComponent` 调用 `SetTranslation`。

里程碑：在层级里选中实体；检视器显示名字和位置；再加上可编辑的 FloatField，确认视口同一帧就移动。

## 1b. 概念深挖 — 直接编辑活的 ECS

### IEditorPanel 插件约定

每个停靠区域是一个 `IEditorPanel`。层级、检视器、工程浏览器共用一个接口：

```cpp
// include/afire/editor/IEditorPanel.hpp
class IEditorPanel {
    [[nodiscard]] virtual Utf8String GetPanelId() const = 0;
    [[nodiscard]] virtual Utf8String GetDisplayName() const = 0;
    [[nodiscard]] virtual Ui::IUiElement* GetRootElement() noexcept = 0;
    virtual void OnAttach(EditorContext& ctx) {}
    virtual void OnTick(const FrameTiming& timing, EditorContext& ctx) {}
};
```

`EditorApplication` 在 `EditorDockShell` 里排列面板根。加一个分析器面板就是一个新类，不用改层级内部。

### 检视器改的是活组件

`InspectorPanel::OnTick` 每帧从 `EditorContext` 重建控件上下文。它读的是 **选中实体上真正的组件**，不是缓存副本：

```cpp
void InspectorPanel::OnTick(const FrameTiming& /*timing*/, EditorContext& ctx) {
    const InspectorWidgetContext widgetCtx = BuildWidgetContext(ctx);
    // FloatField commits call TransformComponent::SetTranslation on the live object
}
```

检视器若拿着副本，保存会写下过期数据，视口却显示编辑后的值。这套架构挡的就是那个典型学生 bug。

### 层级按场景修订哈希重建

`HierarchyPanel::ComputeSceneRevision` 把实体指针、父链接和名字做异或。修订变了才重建树，不用每帧轮询每个节点：

```cpp
std::uint32_t HierarchyPanel::ComputeSceneRevision() const noexcept {
    world->ForEachGameObject([&](GameObject* obj) {
        rev ^= static_cast<std::uint32_t>(reinterpret_cast<std::uintptr_t>(obj) >> 4U);
        rev = rev * 16777619U + ... parent + name chars ...
    });
    return rev;
}
```

图稳定时，选择同步保持 O(1)。结构性编辑（改父节点、重命名、生成）只失效一次。

## 2. 核心概念

### IEditorPanel 插件约定

每个停靠区域实现 `IEditorPanel`：`GetPanelId`、`GetDisplayName`、`GetRootElement`，以及生命周期 `OnAttach` / `OnDetach` / `OnTick`。面板拥有自己的 UI 子树；`EditorApplication` 在 `EditorDockShell` 里排列根。加控制台或分析器面板就是一个新类，不用改层级内部。

`ReleaseRootElement` 在 BuildEditorUi 期间把所有权交给停靠布局。工厂模式和第十一篇的 UI 控件创建一致。

### 层级面板的树重建

`HierarchyPanel` 在修订变化时每个 tick 遍历 `GameWorld`，跳过内部对象 `EditorGui` 和 `EditorStatusHud`。TreeView 节点 id 映射到 GameObject 指针；选择回调更新 `EditorSelection`。父子结构镜像 ECS 层级，不是扁平列表。

`ComputeSceneRevision` 把对象地址、父指针和名字字符异或混成 32 位修订。修订和缓存值相同且 `needsTreeRebuild` 为 false 时，OnTick 提前返回。异步加载收尾之后把 `needsTreeRebuild = true`，新实体不用重启就会出现。

### 检视器绑定活的 ECS

检视器读选中实体上的 **活** 组件，不读副本。变换位置显示来自 `GetLocalTransform().translation`；可编辑控件直接写 `TransformComponent`。同一帧的提交会立刻把检视器编辑显示在视口里。

选择为空时，显示淡色占位文字。删除之后的过期选择必须清掉 `EditorSelection`，避免读悬空指针。

### 工程浏览器的根

`ProjectBrowserPanel` 列出编辑器工程路径下的文件系统：网格、纹理、场景。挂载时经 `project.OpenExisting` 打开默认的 `AFIRE_BUILD_ASSETS_DIR`。快照里存的相对路径，加载时必须能对着文档的 `assets_root` 解析。

SceneEditor3DDemo 接了双击摆放：选文件 → 对地面射线检测 → 带 MeshComponent 创建 GameObject → 追加进 `placed[]` 和 `placedRel[]`。

### UI 和视口之间的输入捕获

`ProcessUiCanvasesInput` 在相机移动之前运行。`UiConsumesGamePointer` 和 `UiScrollWheelConsumed` 在鼠标位于面板上时挡住视口导航。没有这一层，右键观察会和树视图滚动打架，这是经典的编辑器体验 bug。

面板的 `OnTick` 不应调用 Simulate 或 Submit。呈现留在 EditorApplication::OnRender。

### 停靠壳与布局存储

`EditorDockShell` 把层级放左边、检视器放右边、工程放底部。宽度来自 `SceneEditorLayoutSettings`，可以配置。`TryLoadSceneEditorLayout` 以及退出时保存，让排列持久化。停靠给出的世界视口矩形驱动 OnRender 里的裁剪（第 4 章）。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 里的落点。

### IEditorPanel 接口

**概念：** IEditorPanel 插件约定

**决策：** IEditorPanel 接口

**原因：** 生命周期统一；EditorApplication 注册三个内置面板。

**在 Afire 里：** `include/afire/editor/IEditorPanel.hpp`

### HierarchyPanel 加 TreeView

**概念：** 层级面板的树重建

**决策：** HierarchyPanel 加 TreeView

**原因：** 按修订重建；滤掉编辑器内部的 GameObject。

**在 Afire 里：** `src/afire/editor/panels/HierarchyPanel.cpp`

### InspectorPanel 读 GetPrimary 选择

**概念：** 检视器绑定活的 ECS

**决策：** InspectorPanel 读 GetPrimary 选择

**原因：** 显示 Transform 和组件列表；再扩展成可编辑字段。

**在 Afire 里：** `src/afire/editor/panels/InspectorPanel.cpp`

### ProjectBrowserPanel 加 EditorProject

**概念：** 工程浏览器的根

**决策：** ProjectBrowserPanel 加 EditorProject

**原因：** 文件系统列表，给资源指派流程用。

**在 Afire 里：** `include/afire/editor/panels/ProjectBrowserPanel.hpp`

### OnUpdate 里先 ProcessUiCanvasesInput

**概念：** UI 和视口之间的输入捕获

**决策：** OnUpdate 里先 ProcessUiCanvasesInput

**原因：** 标准保留模式 UI 先做命中测试，再给飞行相机。

**在 Afire 里：** `EditorApplication::OnUpdate`

### EditorDockShell 加 EditorLayoutStore

**概念：** 停靠壳与布局存储

**决策：** EditorDockShell 加 EditorLayoutStore

**原因：** 跨会话保存面板几何。

**在 Afire 里：** `src/afire/ui/runtime/EditorLayoutStore.hpp`

## 4. 实现走读

按顺序做。整本书都在扩展同一套小引擎；Afire 是可以编译、运行、对照 diff 的参考实现。

### 本章涉及的 Afire 文件

- `include/afire/editor/IEditorPanel.hpp`
- `src/afire/editor/panels/HierarchyPanel.cpp`
- `src/afire/editor/panels/InspectorPanel.cpp`
- `src/afire/editor/panels/EditorDockShell.cpp`

### 步骤 1 — 读 IEditorPanel 接口

面板约定。自定义工具（分析器、控制台）按这个实现。

*IEditorPanel 虚 API*

```cpp
// include/afire/editor/IEditorPanel.hpp (lines 10–29)
class IEditorPanel {
public:
    virtual ~IEditorPanel() = default;

    [[nodiscard]] virtual Utf8String GetPanelId() const = 0;
    [[nodiscard]] virtual Utf8String GetDisplayName() const = 0;
    [[nodiscard]] virtual Ui::IUiElement* GetRootElement() noexcept = 0;

    virtual void OnAttach(EditorContext& /*ctx*/) {}
    virtual void OnDetach() {}
    virtual void OnTick(const FrameTiming& /*timing*/, EditorContext& /*ctx*/) {}

    [[nodiscard]] virtual UniquePtr<Ui::IUiElement> ReleaseRootElement() {
        return UniquePtr<Ui::IUiElement>{};
    }
};
```

### 步骤 2 — 层级树构建与选择

EnsureBuilt 创建 TreeView；修订变化时 OnTick 重建。

*OnAttach 和按修订的 OnTick*

```cpp
// src/afire/editor/panels/HierarchyPanel.cpp (lines 42–61)
void HierarchyPanel::OnAttach(EditorContext& ctx) {
    EnsureBuilt();
    world = ctx.world;
    selection = ctx.selection;
    needsTreeRebuild = true;
}

void HierarchyPanel::OnTick(const FrameTiming& /*timing*/, EditorContext& /*ctx*/) {
    const std::uint32_t revision = ComputeSceneRevision();
    if (!needsTreeRebuild && revision == sceneRevision) {
        return;
    }
    RebuildTree();
    needsTreeRebuild = false;
    sceneRevision = revision;
}
```

### 步骤 3 — 检视器的选择显示

跟踪选中对象的名字、位置和组件列表格式。

*InspectorPanel 的 OnTick 主体*

```cpp
// src/afire/editor/panels/InspectorPanel.cpp (lines 54–79)
void InspectorPanel::OnTick(const FrameTiming& /*timing*/, EditorContext& /*ctx*/) {
    GameObject* obj = selection->GetPrimary();
    if (obj == nullptr) {
        body->SetText(Utf8String("Select an entity in the Hierarchy."));
        return;
    }
    char buf[512]{};
    std::snprintf(buf, sizeof(buf), "Name: %s\n", obj->GetName().CStr());
    if (TransformComponent* tr = obj->GetComponent<TransformComponent>()) {
        const Vector3 p = tr->GetLocalTransform().translation;
        std::snprintf(buf + std::strlen(buf), sizeof(buf) - std::strlen(buf),
                "Position: %.2f, %.2f, %.2f\n", p.x, p.y, p.z);
    }
    if (obj->GetComponent<MeshComponent>() != nullptr) {
        std::strncat(buf, "MeshComponent\n", sizeof(buf) - std::strlen(buf) - 1);
    }
    body->SetText(Utf8String(buf));
}
```

### 步骤 4 — 给检视器加上可编辑的 Transform

加一个绑到 SetTranslation 的 FloatField。确认视口同一帧移动。

### 步骤 5 — 添加实体按钮

创建一个带 Transform 的空 GameObject。下一次修订变化时出现在层级树里。

### 步骤 6 — 工程浏览器列表

打开工程文件夹；确认能看到网格和纹理文件；记下路径，给保存时的解析回调用。

### 步骤 7 — 恢复停靠布局

调整侧栏大小；重启编辑器；`TryLoadSceneEditorLayout` 恢复宽度。

### 步骤 8 — 里程碑：检视器与层级同步

选中实体；改变换；视口和层级保持同步。

## 5. 和引擎其余部分怎么接上

第十篇的后处理体积能从检视器字段和 Gizmo 叠加受益。第十二篇的地形笔刷需要在层级里选中地形实体。序列化（第 1–2 章）在保存时把检视器编辑持久化。SceneEditor3DDemo（第 6 章）在这套面板基础上加摆放工具。

把 Label 主体换成 vec3 的 FormLayout FloatField。每次改动调用 TransformComponent 的 setter，并增加场景修订。

## 6. 坑与调试

- **检视器改的是副本，不是活组件** — 把控件绑到真正的 ECS 指针上。
- **删除之后选择过期** — DestroyGameObject 时清掉 EditorSelection。
- **面板在画，输入却没路由** — 相机会和 UI 打架；先 ProcessUiCanvasesInput。
- **每帧都重建树** — 用像 HierarchyPanel 那样的修订哈希。
- **工程浏览器里用绝对路径** — 相对资源根存储，快照才稳。

**调试流程：** 改变换，保存，在 scene.txt 里搜索。必须在浮点格式精度内和检视器一致。

## 7. 练习

1. 经检视器的 Transform 显示移动实体（扩展成可编辑字段）；确认视口同一帧运动。
2. 在代码里给选中实体加 PointLightComponent；检视器列出它。
3. 停靠面板；重启；布局恢复；记下磁盘上的布局文件路径。
4. 从玩法代码删除选中实体；层级清掉选择，不崩溃。
5. 压力测试：生成 200 个实体；修订变化时量层级重建的毫秒数。

## 小结

编辑器面板用 IEditorPanel 实现层级、检视和工程浏览。Afire 直接改活的 ECS，视口反馈靠标准场景提交。层级修订哈希让场景图跨帧静止时不必重建 TreeView。

---

下一章：[场景编辑器 Demo](06-scene-editor-demo-chi.md)。
