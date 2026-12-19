# TerrainComponent

> **跟着做的里程碑：** 运行时笔刷能改高度，TerrainDemo 里受光地形网格跟着更新。

**你会学到：**

- 挂上带生成器设置的 TerrainComponent，并配一个 MaterialComponent。
- 用高度笔刷改采样，再经 RegenerateMesh 重建网格。
- 对地形做射线检测，给编辑器和运行时雕刻用。

## 1. 要解决的问题

第 1 章生成的是一张静态高度场网格。游戏需要 **运行时所有权**：一块可以雕刻的高度缓冲、改完之后的重建触发，以及给光标落点用的射线拾取。**TerrainComponent** 包住 `TerrainMeshGenerator`，持有高度采样，把结果推进 Custom 网格槽，并露出 TerrainDemo 用的笔刷和射线 API。

里程碑：在 TerrainDemo 里用世界空间笔刷堆起一座山，新坡面上的光照立刻更新。

## 1b. 概念深挖 — 运行时持有高度并重建

### TerrainComponent 持有采样；MaterialComponent 管着色

这个组件包三件事：生成器设置（细分、范围、噪声）、可变的 `heightSamples[]`，以及兜底反照率染色。着色贴图放在同级的 `MaterialComponent` 上，和静态网格同一套分法：

```cpp
// src/afire/ecs/components/rendering/TerrainComponent.cpp (lines 37–48)
void TerrainComponent::RegenerateMesh(GameObject& owner) {
    EnsureHeightBuffer(owner);
    SharedPtr<Mesh> mesh = MakeShared<Mesh>(Utf8String("ProceduralTerrain"));
    TerrainMeshGenerator::BuildIntoFromHeights(*mesh, settings, heightSamples);

    MeshComponent* mc = owner.GetComponent<MeshComponent>();
    if (mc == nullptr) {
        owner.AddComponent<MeshComponent>(mesh, SceneMeshSlot::Custom, meshAlbedo);
    } else {
        mc->SetMesh(mesh);
    }
}
```

序列化的是 **高度加设置**，不是生成出来的网格。重新加载时在启动阶段再生成拓扑。

### 笔刷 API 改高度，然后调用 RegenerateMesh

`ApplyHeightBrushWorld` 用物体缩放把笔刷中心和半径从世界空间变过来，套上 smoothstep 衰减，再调用 `RegenerateMesh`。TerrainDemo 每一笔都这么做，学习阶段够用；要做开放世界，就按块重建（第 5 章）。

### 给编辑器拾取用的射线

`TryRaycastWorld` 用 Möller–Trumbore 相交遍历地形三角形。光标落点和雕刻工具打的是重建后的网格，不是解析高度函数。笔刷和射线读的是生成器同一块高度缓冲。

## 2. 核心概念

### 组件所有权

**TerrainComponent** 拥有三样东西：

```text
TerrainGeneratorSettings  — subdiv, extents, noise params
Array<float> heightSamples — one scalar per grid vertex
Vector3 meshAlbedo         — fallback tint when no MaterialComponent
```

几何和高度数据在这个组件上；着色参数在同级的 **MaterialComponent** 上（第七篇的模式）。美术用 `MaterialComponent` 挂草地、岩石的 ORM 贴图；笔刷 API 只改高度。这和静态网格一样：同一个 GameObject 上是 `MeshComponent` + `MaterialComponent`。

序列化应保存 **高度加生成器设置**，不保存生成后的网格。重新加载时在启动阶段再生成拓扑。可以有多个地形实体，各自带独立的高度缓冲和绘制项。

### RegenerateMesh 流水线

任何高度变化之后，只有一个重建入口：

```text
EnsureHeightBuffer → BuildIntoFromHeights → MeshComponent SetMesh(Custom)
```

`EnsureHeightBuffer` 只在采样数和设置里的细分对不上时，才重新填程序化 fBM。演示分辨率下，每一笔都调用 `RegenerateMesh`，学习阶段可以接受；开放世界按块重建（第 5 章）。

`RegenerateMesh` 新建一份 `Mesh`，调用 `TerrainMeshGenerator::BuildIntoFromHeights`，然后要么加上带 `SceneMeshSlot::Custom` 的 `MeshComponent`，要么更新已有的那个。`OnAttach` 触发第一次构建，实体进入世界的那一帧就能画。

### 高度笔刷 API

**`ApplyHeightBrushLocal`** 在物体 XZ 平面上改高度，半径用局部单位。**`ApplyHeightBrushWorld`** 用物体水平缩放把中心和半径从世界空间变过来，相机射线拾取时用这个。

衰减按到笔刷中心的距离做 smoothstep：

```cpp
const float t = 1.0F - dist / radiusXZ;
const float w = t * t * (3.0F - 2.0F * t);  // smoothstep
heightSamples[idx] += deltaY * w;
```

`deltaY` 为正是堆山，为负是挖谷。多笔会累加。世界笔刷用物体变换列上的 `max(sx, sz)` 缩放半径，这样 10 米的世界半径在缩放过的地形上仍然是圆的。

### 给工具用的射线

**`TryRaycastWorld`** 用当前高度采样和物体变换，把世界射线交到高度场三角形上。射线先变到局部空间；每个四边形拆成两个三角形，用 Möller–Trumbore 求交。返回 `maxDistance` 内最近的命中。

没有射线时，笔刷中心会漂在错误的 XZ 上，坡面上能看到圆形编辑相对光标偏了一截。TerrainDemo 在光标被捕获时用相机前向，光标自由时用屏幕到世界的射线。

### 重置与程序化回退

**`ResetHeightsToProcedural`** 清掉采样并重新跑 `FillProceduralHeights`，演示里用来撤销试验雕刻（TerrainDemo 绑在 **R** 上）。**`GetHeightSamples`** 露出只读缓冲，供序列化使用（第十三篇的场景格式可以为每个地形实体存一块二进制高度）。

大数组不要天真地塞进 JSON。正式地图应规划压缩二进制或外部 `.r16` 瓦片文件。

### 实体上配对材质

TerrainDemo 生成的实体同时有 **TerrainComponent** 和 **MaterialComponent**：

```cpp
terrainObject->AddComponent<TerrainComponent>(ts);
MaterialComponent* m = terrainObject->AddComponent<MaterialComponent>(...);
```

生成器提供位置、法线和平面 UV；材质提供纹理层、金属度/粗糙度和法线强度。阴影投射/接收来自绘制项默认值，打开接收后道具才能把影子投到地上（第 3 章）。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 里的落点。

### TerrainComponent 在 OnAttach 时重建

**概念：** 组件所有权

**决策：** TerrainComponent 在 OnAttach 时重建

**原因：** 实体激活的第一帧就有合法网格，演示里不会踩到惰性初始化的坑。

**在 Afire 里：** `TerrainComponent.cpp` 第 20–22 行。

### 单一重建函数

**概念：** RegenerateMesh 流水线

**决策：** 只用一个重建函数

**原因：** 笔刷、重置和挂载共用上传路径，自定义池行为一致。

**在 Afire 里：** `TerrainComponent::RegenerateMesh` 第 37–49 行。

### 局部与世界两套变体

**概念：** 高度笔刷 API

**决策：** 局部与世界两套变体

**原因：** 世界 API 对得上编辑器相机拾取；局部 API 对得上物体空间里的程序化工具。

**在 Afire 里：** `TerrainComponent.hpp` 第 47–51 行。

### 在高度网格上走三角形

**概念：** 给工具用的射线

**决策：** 在高度网格上走三角形

**原因：** 坡面上准确，不必用解析高度场的射线步进近似。

**在 Afire 里：** cpp 中的 `TerrainComponent::TryRaycastWorld`。

### ResetHeightsToProcedural

**概念：** 重置与程序化回退

**决策：** ResetHeightsToProcedural

**原因：** 一次调用就能从雕刻试验回到演示基线。

**在 Afire 里：** `TerrainComponent.hpp` 第 31 行。

### 材质单独用 MaterialComponent

**概念：** 实体上配对材质

**决策：** 材质单独用 MaterialComponent

**原因：** 和所有网格同一套拆分，地形不是特殊着色情况。

**在 Afire 里：** TerrainDemo 的实体搭建。

## 4. 实现走读

按顺序做。整本书都在扩展同一套小引擎；Afire 是可以编译、运行、对照 diff 的参考实现。

### 本章涉及的 Afire 文件

- `include/afire/ecs/components/rendering/TerrainComponent.hpp`
- `src/afire/ecs/components/rendering/TerrainComponent.cpp`
- `include/afire/demo/TerrainDemo.hpp`

### 步骤 1 — 读 TerrainComponent 的公开 API

笔刷、射线、重置。

*TerrainComponent API*

```cpp
// include/afire/ecs/components/rendering/TerrainComponent.hpp (lines 17–51)
class TerrainComponent final : public GameComponent {
public:
    static constexpr ComponentKind TypeKind = ComponentKind::Terrain;

    [[nodiscard]] ComponentKind Kind() const noexcept override { return TypeKind; }

    explicit TerrainComponent(TerrainGeneratorSettings settings, Vector3 meshAlbedo = Vector3{0.42F, 0.55F, 0.36F});

    void OnAttach(GameObject& owner) override;

    [[nodiscard]] const TerrainGeneratorSettings& GetSettings() const noexcept { return settings; }
    [[nodiscard]] const Array<float>& GetHeightSamples() const noexcept { return heightSamples; }

    /** Re-samples fBM into the height buffer and rebuilds the mesh. */
    void ResetHeightsToProcedural(GameObject& owner);

    /** Rebuilds mesh from the current height buffer (call after brush edits). */
    void RegenerateMesh(GameObject& owner);

    /**
     * Ray vs heightfield triangles in object-local space (terrain lies in XZ; Y is up).
     * @param rayDirWorld should be a direction (any non-zero length; it is normalized).
     */
    [[nodiscard]] bool TryRaycastWorld(
            const GameObject& owner,
            Vector3 rayOriginWorld,
            Vector3 rayDirWorld,
            float maxDistance,
            Vector3& outHitWorld) const;

    /** Smooth additive brush on the height grid (local XZ plane; radius in local units). */
    void ApplyHeightBrushLocal(GameObject& owner, Vector2 centerXZ, float radiusXZ, float deltaY);

    /** Transforms @p centerWorld to local XZ; scales radius from world using max horizontal scale of the object. */
    void ApplyHeightBrushWorld(GameObject& owner, Vector3 centerWorld, float radiusWorld, float deltaY);
```

### 步骤 2 — 看 OnAttach 和 RegenerateMesh

保证高度缓冲，再重建网格。

*RegenerateMesh*

```cpp
// src/afire/ecs/components/rendering/TerrainComponent.cpp (lines 20–49)
void TerrainComponent::OnAttach(GameObject& owner) {
    RegenerateMesh(owner);
}

void TerrainComponent::EnsureHeightBuffer(GameObject& /*owner*/) {
    const std::size_t need = TerrainMeshGenerator::HeightSampleCount(settings);
    if (heightSamples.GetSize() != need) {
        TerrainMeshGenerator::FillProceduralHeights(settings, heightSamples);
    }
}

void TerrainComponent::ResetHeightsToProcedural(GameObject& owner) {
    heightSamples.Clear();
    TerrainMeshGenerator::FillProceduralHeights(settings, heightSamples);
    RegenerateMesh(owner);
}

void TerrainComponent::RegenerateMesh(GameObject& owner) {
    EnsureHeightBuffer(owner);
    SharedPtr<Mesh> mesh = MakeShared<Mesh>(Utf8String("ProceduralTerrain"));
    TerrainMeshGenerator::BuildIntoFromHeights(*mesh, settings, heightSamples);

    MeshComponent* mc = owner.GetComponent<MeshComponent>();
    if (mc == nullptr) {
        owner.AddComponent<MeshComponent>(mesh, SceneMeshSlot::Custom, meshAlbedo);
    } else {
        mc->SetMesh(mesh);
        mc->SetAlbedo(meshAlbedo);
    }
}
```

### 步骤 3 — 看笔刷衰减

局部笔刷里的 smoothstep 核。

*ApplyHeightBrushLocal*

```cpp
// src/afire/ecs/components/rendering/TerrainComponent.cpp (lines 149–179)
void TerrainComponent::ApplyHeightBrushLocal(GameObject& owner, Vector2 centerXZ, float radiusXZ, float deltaY) {
  // ...
            const float t = 1.0F - dist / radiusXZ;
            const float w = t * t * (3.0F - 2.0F * t);
            const std::size_t idx = static_cast<std::size_t>(iz * nx + ix);
            heightSamples[idx] += deltaY * w;
  // ...
    if (changed) {
        RegenerateMesh(owner);
    }
}
```

### 步骤 4 — 生成地形实体

在 TerrainDemo 的 `Load` 里同时挂 TerrainComponent 和 MaterialComponent。

### 步骤 5 — 试笔刷编辑

在射线命中处调用 `ApplyHeightBrushWorld`。TerrainDemo 的 `Simulate` 里，左键堆高，右键挖低。

### 步骤 6 — 从相机打射线

`TryRaycastWorld` 决定编辑光标位置和笔刷中心。

### 步骤 7 — ResetHeightsToProcedural

按 **R** 回到 fBM 基线。

### 步骤 8 — 里程碑：运行时雕刻

笔刷实时更新受光网格。

## 5. 和引擎其余部分怎么接上

第七篇的材质用在地形绘制上。第十三篇的编辑器可以从视口调用笔刷和射线。第九篇的阴影要求地形实体带投射/接收。第 3 章把地形接进标准受光不透明通道。

**帧图提醒：** 模拟和组件更新发生在 `OnUpdate`；快照填充发生在 `OnRender` 或专门的提交阶段；GPU 工作在 `PresentFrame`。第十一篇和第十二篇都不会从玩法代码里新增 Vulkan 调用，只是往快照上加数组，并在 `VulkanRenderer` 里增加录制槽。每增加一种绘制，都对照第十篇的 HDR 顺序：世界内容进 HDR 子通道，屏幕 UI 放在色调映射之后。

`RegenerateMesh` 走的上传路径和第 1 章初次构建相同，都是 Custom 槽。最终样子由第七篇的材质决定，光有几何时场景通道里是灰的。Afire 基线里笔刷雕刻是同步的。规划编辑器功能时，把 `RegenerateMesh` 的毫秒数当成硬性体验预算。

## 6. 坑与调试

- **重建了却没更新 MeshComponent** — CPU 网格会一直是旧的，直到 RegenerateMesh 做完。
- **笔刷半径用错空间** — 世界和局部对不上，编辑圆盘会偏。
- **缺了 MaterialComponent** — 只有组件默认色的平涂反照率。
- **高细分下每一笔都整网重建** — 会卡帧；正式项目要规划分块。
- **射线 maxDistance 太短** — 掠射角下会打不中远处地形。

**调试流程：** 画面不对时，用 RenderDoc 抓一帧，列出 (1) 通道名、(2) 附件格式、(3) 绑定的管线、(4) 一次失败绘制的 push / SSBO 字节。拿同一份 Demo 的 Afire 抓帧对照。校验错误带 VUID，去 Khronos 规范里搜。CPU 侧先打快照数组长度（`sprites`、`tilemaps`、`draws`），经常能在进 GPU 调试之前发现提交是空的。

开发时每次松开笔刷都对比 `heightSamples.GetSize()` 和 `HeightSampleCount(settings)`。数量分叉时，尺寸不匹配的提前返回看起来像笔刷坏了，代码其实是对的。

## 7. 练习

1. 用笔刷堆一座山，确认坡面上光照会更新。
2. 编辑之后调用 `ResetHeightsToProcedural`。
3. 从相机点击打射线，打印命中的世界坐标。
4. 给 256×256 细分计一次 `RegenerateMesh` 的时间，记下毫秒，留给第 5 章做预算。
5. 列出第一次生成时 `OnAttach` 会触发什么。

## 小结

TerrainComponent 持有高度采样和网格重建，提供局部/世界笔刷、射线和重置，并与 MaterialComponent 配对来着色。

---

下一章：[场景通道里的地形](03-terrain-lighting-chi.md)。
