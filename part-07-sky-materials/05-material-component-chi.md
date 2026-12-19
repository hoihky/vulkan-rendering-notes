# MaterialComponent

> **跟着做的里程碑：** 立方体画出基础色、法线和 ORM 贴图；不透明度把绘制送进透明通道。

**本章你会学会：**

- 在网格实体上挂带 PBR 纹理和标量的 MaterialComponent。
- 在 LitPbr 和 ToonCel 之间选择，并配置卡通的边缘光和色带。
- 说明材质参数变化时 MeshDirty 信号怎么发。

## 1. 我们要解决的问题

每个示例里写死反照率，规模一大就撑不住。**MaterialComponent** 把场景着色器要的每个参数集中起来。纹理留在 CPU 上，直到提交把它们登记成 `SceneRenderParams` 里的层。

跟着做：在立方体的 MeshComponent 旁边加上 MaterialComponent，绑上砖块、法线和 ORM，确认提交把字段拷进 SceneDrawItem。

### 什么是材质？（初学者）

**网格** 回答：*它是什么形状？*（三角形、顶点）
**材质** 回答：*它是什么做的？*（木头、金属、玻璃、发光屏幕）

在游戏引擎里，材质是着色器给像素上色时读的 **一包参数**：

| 参数 | 例子 | 视觉效果 |
|-----------|---------|---------------|
| 基础色 / 反照率 | 砖块贴图加白色调 | 表面的颜色图案 |
| 金属度 | 0.0（木头）或 1.0（钢） | 金属给高光染色 |
| 粗糙度 | 0.1（镜子）或 0.9（粉笔） | 反射锐利或模糊 |
| 法线贴图 | 凹凸表面纹理 | 不加几何也能假装细节 |
| 自发光 | 发光面板贴图 | 给 HDR / 灯光用的亮区 |
| 不透明度 | 1.0 不透明，0.5 玻璃 | 路由到透明通道 |

Afire 把这些存在 CPU 的 `MaterialComponent` 上。GPU 从不直接看见 `MaterialComponent`。提交把它摊成 `SceneDrawItem`、纹理数组层和推送常量。

### 网格加材质：两个组件，一个实体

```text
GameObject "BrickCube"
  ├── TransformComponent     (where in the world)
  ├── MeshComponent          (which geometry — SharedPtr<Mesh>)
  └── MaterialComponent      (how it looks — textures + PBR scalars)
```

最少要有 **Transform + Mesh** 才能画出东西。没有 `MaterialComponent` 时，Afire 用 `MeshComponent` 上平坦的 **反照率颜色**，再加上默认金属度和粗糙度。调试用的灰立方体够了，生产资源不够。

### 用大白话说 PBR

**PBR**（基于物理的渲染）意思是着色器近似真实表面对光的反应：

- **漫反射** — 光被均匀散射（哑光漆）。
- **镜面** — 发亮的高光（塑料、抛光木头）。
- **金属工作流** — 金属没有漫反射；颜色来自染色的反射。

Afire 的 `scene.frag` 实现 **GGX** 镜面加 Lambert 漫反射，并做金属的能量守恒。玩法代码不写这套数学。你在 `MaterialComponent` 上设 `metallic`、`roughness` 和纹理；提交再把它们拷到 GPU。

### 调用 SetBaseColorTexture 时发生了什么

```text
1. You: mat->SetBaseColorTexture(brickTex);
2. MaterialComponent stores SharedPtr<Texture2D> on CPU
3. NotifyMaterialChanged() → MeshDirty signal (editor may refresh)
4. Next frame: SceneSubmit calls FindOrAddSceneTexture(brickTex)
5. Returns layer index 3 (example) — stored in SceneDrawItem.textureLayer
6. VulkanSceneTextureUploader copies RGBA pixels to array layer 3
7. Draw: push.textureLayer = 3
8. Fragment shader: texture(sceneTextures, vec3(uv, 3.0))
```

调用 setter 的那一刻 **不会** 上传纹理。上传发生在命令缓冲录制期间，和这一帧的其他纹理一起批处理。这种延迟避免每次在检查器里拧一下就堵住 GPU。

## 1b. 概念深挖 — MaterialComponent 字段参考

### 完整的私有字段布局

```cpp
// include/afire/ecs/components/rendering/MaterialComponent.hpp (private section)
    SharedPtr<Texture2D> baseColor, normalMap, metallicRoughness, emissiveMap, iridescenceThicknessMap;
    Vector3 tint{Vector3::One};
    float metallic = 0.0F, roughness = 0.45F;
    float metallicFactor = 1.0F, roughnessFactor = 1.0F, occlusionStrength = 1.0F;
    Vector3 emissiveColor{};
    float emissiveIntensity = 0.0F;
    Vector3 emissiveFactor{Vector3::One};
    SceneShadingModel shadingModel = SceneShadingModel::LitPbr;
    std::int32_t toonDiffuseBands = 3;
    float toonRimIntensity = 0.35F, toonRimPower = 4.0F;
    bool doubleSided = false;
    float opacity = 1.0F;
    float alphaCutoff = 0.5F;
    bool alphaBlend = false;
    MaterialUvMap baseColorUv, normalUv, metallicRoughnessUv, emissiveUv, iridescenceThicknessUv;
    float normalScale = 1.0F;
    GltfMaterialExtensions gltfExtensions;
    MaterialLibraryBinding libraryBinding;
```

每个 setter 都调用 `NotifyMaterialChanged()` → `EmitSignal(SignalId::MeshDirty)`，给编辑器刷新用。

### glTF 导入 → MaterialComponent

```cpp
// src/afire/scene/material/GltfMaterial.cpp — ApplyTo (concept)
void GltfMaterial::ApplyTo(MaterialComponent& material) const {
    material.SetBaseColorTexture(baseColor);
    material.SetTint(baseColorFactor);
    material.SetNormalTexture(normalMap);
    material.SetNormalScale(normalScale);
    if (metallicRoughness) {
        material.SetMetallicRoughnessTexture(metallicRoughness);
        material.SetMetallic(1.0F);   // sentinel: use map channels
        material.SetRoughness(1.0F);
        material.SetMetallicFactor(metallicFactor);
        material.SetRoughnessFactor(roughnessFactor);
    }
    material.SetEmissive(emissiveColor, emissiveIntensity);
    material.SetOpacity(alphaMode == Mask ? 1.0f : baseColorFactor.w);
    material.SetGltfExtensions(extensions);
}
```

绑了 ORM 贴图时，`metallic=1.0` 和 `roughness=1.0` 是 **哨兵**。它们告诉 `scene.frag` 去读纹理的 G/B 通道，而不是推送常量里的标量。

### 提交摊平 — ApplyMaterialComponentToSceneDrawItemImpl

```cpp
// src/afire/scene/submit/SceneSubmitMaterial.cpp (lines 18–45)
void ApplyMaterialComponentToSceneDrawItemImpl(SceneDrawItem& item, const MaterialComponent* mat) {
    item.metallic = mat->GetMetallic();
    item.roughness = mat->GetRoughness();
    item.shadingModel = mat->GetShadingModel();
    item.toonDiffuseBands = mat->GetToonDiffuseBands();
    item.opacity = mat->GetOpacity();
    item.baseColorUv = mat->GetBaseColorUvMap();
    item.normalUv = mat->GetNormalUvMap();
    item.metallicRoughnessUv = mat->GetMetallicRoughnessUvMap();
    item.gltfExtensions = mat->GetGltfExtensions();
    // texture layers assigned separately via FindOrAddSceneTexture
}
```

## 2. 核心概念

### PBR 参数包

`MaterialComponent` 存和 glTF 对齐的字段：基础色纹理加色调、法线、金属-粗糙度、自发光贴图、标量金属度 / 粗糙度 / 因子、遮蔽强度、不透明度，以及着色模型。

### 选择着色模型

每个实体可以是 `SceneShadingModel::LitPbr` 或 `ToonCel`。管线相同，片元分支不同。卡通字段（`toonDiffuseBands`、边缘光强度 / 幂）住在同一个组件上。

### MeshDirty 通知

每个 setter 调用 `NotifyMaterialChanged` → `EmitSignal(MeshDirty)`。运行时纹理或标量变了，以后的缓存和编辑器可以刷新。

### 提交时和 MeshComponent 配对

收集网格可绘制物时，提交读取可选的 `MaterialComponent`。没有材质时，只用网格反照率，加上默认金属度和粗糙度。

### 给 glTF 多图元网格用的 MultiMaterialComponent

`Mesh` 有多条 `MeshSubmesh`（第六部分）时，单个 `MaterialComponent` 不够。每个子网格可能引用不同的 glTF 材质下标。`MultiMaterialComponent` 按材质下标存一个 **槽**：

```cpp
// include/afire/ecs/components/rendering/MultiMaterialComponent.hpp (concept)
// Indexed by glTF material index (MeshSubmesh::materialIndex).
// Each slot: baseColor, normal, ORM, emissive textures + PBR scalars.
```

`BindFromGltfAsset` 按导入的材质表调整槽数，并登记库键：

```text
slot[i].materialAssetKey = "models/chair.glb#material/i"
```

提交时，`PushRigidMeshDraws` 为 **每个子网格发一条绘制项**，用 `multiMat->GetSlot(materialIndex)` 取该图元的 PBR 参数。变体材质（`KHR_materials_variants`）在查槽之前，先经 `MeshSubmesh::ResolveMaterialIndex(activeVariant)` 解析。

**该用哪个组件：**

| 网格子网格数量 | 组件 | 每个实体的绘制项 |
|--------------------|-----------|----------------------|
| 0 或 1（整块网格） | `MaterialComponent` | 1 |
| 2 个及以上 | `MultiMaterialComponent` | 每个子网格 1 条 |

两个组件存的都是 **CPU** 上的 `SharedPtr<Texture2D>`。GPU 层下标在提交时分配，不是导入时分配。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Afire 落在哪里。

### 材质是自己的 ComponentKind

**概念：** 和 MeshComponent 分开

**决策：** 材质是自己的 ComponentKind

**原因：** 以后可以在多个网格之间复用一份材质定义（第十三部分序列化）；换材质不必换几何。

**在 Afire 中：** `include/afire/ecs/components/rendering/MaterialComponent.hpp`

### 组件上的 CPU 侧纹理引用

**概念：** SharedPtr<Texture2D> 句柄

**决策：** 组件上的 CPU 侧纹理引用

**原因：** GPU 层下标以后在提交时由 FindOrAddSceneTexture 解析。ECS 里没有 VkImage。

**在 Afire 中：** MaterialComponent 的纹理 getter

### opacity < 1 → 分到 transparentDraws

**概念：** 不透明度路由透明通道

**决策：** opacity < 1 → 分到 transparentDraws

**原因：** 一个组件同时驱动镂空和淡出，不必另加标志。

**在 Afire 中：** `SceneSubmitDrawPartition` 的 IsTransparentSceneDraw

### MaterialComponent(tex, tint) 便利构造

**概念：** 带基础纹理的构造函数

**决策：** MaterialComponent(tex, tint) 便利构造

**原因：** 带贴图的道具可以快速生成，不必连着调五个 setter。

**在 Afire 中：** `MaterialComponent.cpp` 的构造函数

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Afire 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/ecs/components/rendering/MaterialComponent.hpp`
- `src/afire/ecs/components/rendering/MaterialComponent.cpp`
- `include/afire/render/scene/SceneShadingModel.hpp`

### 步骤 1 — 读 MaterialComponent API

*PBR 字段、卡通参数、不透明度、纹理访问器。*

```cpp
// include/afire/ecs/components/rendering/MaterialComponent.hpp (lines 14–97)
/**
 * Physically inspired material: optional base-color texture, tint, metallic/roughness, optional emissive texture,
 * and HDR emissive (color × intensity × emissive map RGB when a map is set).
 * Values map to the scene shader (GGX specular + Lambert diffuse with metallic energy split).
 */
class MaterialComponent final : public GameComponent {
public:
    static constexpr ComponentKind TypeKind = ComponentKind::Material;

    [[nodiscard]] ComponentKind Kind() const noexcept override { return TypeKind; }

    MaterialComponent() = default;
    MaterialComponent(SharedPtr<Texture2D> baseColor, Vector3 inTint = Vector3::One);

    void OnSignal(GameObject& owner, SignalId id, const SignalPayload& payload) override;

    [[nodiscard]] const SharedPtr<Texture2D>& GetBaseColorTexture() const noexcept { return baseColor; }
    [[nodiscard]] const SharedPtr<Texture2D>& GetNormalTexture() const noexcept { return normalMap; }
    /** glTF-style packed occlusion (R), roughness (G), metallic (B). */
    [[nodiscard]] const SharedPtr<Texture2D>& GetMetallicRoughnessTexture() const noexcept {
        return metallicRoughness;
    }
    [[nodiscard]] const SharedPtr<Texture2D>& GetEmissiveTexture() const noexcept { return emissiveMap; }
    [[nodiscard]] const Vector3& GetTint() const noexcept { return tint; }
    [[nodiscard]] float GetMetallic() const noexcept { return metallic; }
    [[nodiscard]] float GetRoughness() const noexcept { return roughness; }
    [[nodiscard]] float GetMetallicFactor() const noexcept { return metallicFactor; }
    [[nodiscard]] float GetRoughnessFactor() const noexcept { return roughnessFactor; }
    [[nodiscard]] float GetOcclusionStrength() const noexcept { return occlusionStrength; }
    [[nodiscard]] const Vector3& GetEmissiveColor() const noexcept { return emissiveColor; }
    [[nodiscard]] float GetEmissiveIntensity() const noexcept { return emissiveIntensity; }
    [[nodiscard]] const Vector3& GetEmissiveFactor() const noexcept { return emissiveFactor; }

    void SetBaseColorTexture(SharedPtr<Texture2D> tex);
    void SetNormalTexture(SharedPtr<Texture2D> tex);
    void SetMetallicRoughnessTexture(SharedPtr<Texture2D> tex);
    void SetEmissiveTexture(SharedPtr<Texture2D> tex);
    void SetTint(const Vector3& t);
    void SetMetallic(float m);
    void SetRoughness(float r);
    void SetMetallicFactor(float f);
    void SetRoughnessFactor(float f);
    void SetOcclusionStrength(float s);
    void SetEmissive(const Vector3& rgb, float intensity);
    void SetEmissiveFactor(const Vector3& f);

    [[nodiscard]] SceneShadingModel GetShadingModel() const noexcept { return shadingModel; }
    void SetShadingModel(SceneShadingModel s);
    [[nodiscard]] std::int32_t GetToonDiffuseBands() const noexcept { return toonDiffuseBands; }
    void SetToonDiffuseBands(std::int32_t bands);
    [[nodiscard]] float GetToonRimIntensity() const noexcept { return toonRimIntensity; }
    void SetToonRimIntensity(float v);
    [[nodiscard]] float GetToonRimPower() const noexcept { return toonRimPower; }
    void SetToonRimPower(float v);
    [[nodiscard]] bool IsDoubleSided() const noexcept { return doubleSided; }
    void SetDoubleSided(bool v);

    /** 1 = opaque; values below 1 route the draw to <c>SceneRenderParams::transparentDraws</c>. */
    [[nodiscard]] float GetOpacity() const noexcept { return opacity; }
    void SetOpacity(float a);

private:
    void NotifyMaterialChanged();

    SharedPtr<Texture2D> baseColor;
    SharedPtr<Texture2D> normalMap;
    SharedPtr<Texture2D> metallicRoughness;
    SharedPtr<Texture2D> emissiveMap;
    Vector3 tint{Vector3::One};
    float metallic = 0.0F;
    float roughness = 0.45F;
    float metallicFactor = 1.0F;
    float roughnessFactor = 1.0F;
    float occlusionStrength = 1.0F;
    Vector3 emissiveColor{};
    float emissiveIntensity = 0.0F;
    Vector3 emissiveFactor{Vector3::One};
    SceneShadingModel shadingModel = SceneShadingModel::LitPbr;
    std::int32_t toonDiffuseBands = 3;
    float toonRimIntensity = 0.35F;
    float toonRimPower = 4.0F;
    bool doubleSided = false;
    float opacity = 1.0F;
};
```

### 步骤 2 — 在道具上编写材质

```cpp
auto* mat = go->AddComponent<MaterialComponent>();
mat->SetBaseColorTexture(brickTex);
mat->SetTint({0.9f, 0.9f, 0.9f});
mat->SetMetallic(0.0f);
mat->SetRoughness(0.55f);
mat->SetNormalTexture(normalTex);
mat->SetMetallicRoughnessTexture(ormTex);
```

### 步骤 3 — 追编辑时的 MeshDirty

*纹理 / 标量 setter 之后调用 NotifyMaterialChanged。*

```cpp
// src/afire/ecs/components/rendering/MaterialComponent.cpp (lines 15–55)
void MaterialComponent::NotifyMaterialChanged() {
    GameObject* o = GetOwner();
    if (o != nullptr) {
        o->EmitSignal(SignalId::MeshDirty, SignalPayload{}, this);
    }
}

void MaterialComponent::SetBaseColorTexture(SharedPtr<Texture2D> tex) {
    baseColor = MoveTemp(tex);
    NotifyMaterialChanged();
}

void MaterialComponent::SetNormalTexture(SharedPtr<Texture2D> tex) {
    normalMap = MoveTemp(tex);
    NotifyMaterialChanged();
}

void MaterialComponent::SetMetallicRoughnessTexture(SharedPtr<Texture2D> tex) {
    metallicRoughness = MoveTemp(tex);
    NotifyMaterialChanged();
}

void MaterialComponent::SetEmissiveTexture(SharedPtr<Texture2D> tex) {
    emissiveMap = MoveTemp(tex);
    NotifyMaterialChanged();
}

void MaterialComponent::SetTint(const Vector3& t) {
    tint = t;
    NotifyMaterialChanged();
}

void MaterialComponent::SetMetallic(float m) {
    metallic = m;
    NotifyMaterialChanged();
}

void MaterialComponent::SetRoughness(float r) {
    roughness = r;
    NotifyMaterialChanged();
}
```

### 步骤 4 — 看 SceneShadingModel 枚举

*LitPbr = 0，ToonCel = 1。*

```cpp
// include/afire/render/scene/SceneShadingModel.hpp (lines 7–14)
/**
 * Per-draw lit mesh shading path (see <c>shaders/scene.frag</c> + <c>VulkanRenderer::ModelPushConstants</c>).
 * <c>LitPbr</c> is Cook–Torrance; <c>ToonCel</c> uses banded diffuse, stepped specular, and rim from material fields.
 */
enum class SceneShadingModel : std::uint8_t {
    LitPbr = 0,
    ToonCel = 1,
};
```

### 步骤 5 — 运行时切到卡通

```cpp
mat->SetShadingModel(SceneShadingModel::ToonCel);
mat->SetToonDiffuseBands(4);
mat->SetToonRimIntensity(0.45f);
```

同一实体、同一网格，下一次提交只改着色。

### 步骤 6 — 里程碑：带贴图的立方体

单位立方体登记了基础色、法线和 ORM 纹理；把 `SetOpacity(0.5f)` 打开后，绘制会进透明分区。

## 5. 它和引擎其余部分怎么接

**着色模型** 消费 `shadingModel` 推送字段。**法线贴图** 和 **ORM 贴图** 读取这个组件提供的层。**材质提交** 在 ECS 收集期间调用 ApplyMaterialComponentToSceneDrawItem。

## 6. 坑与调试

- **有材质没有 MeshComponent** — 提交会忽略孤儿材质；配在同一个 GameObject 上。
- **纹理 SharedPtr 为空** — 层保持 −1；着色器只用标量。这是合法状态，不是错误。
- **金属度 = 1 且反照率很暗** — 金属用 baseColor 给镜面染色；金和铬要用亮色调。
- **忘记不透明度分区** — 半透明绘制需要在透明通道里从后往前排序。

## 7. 练习

1. 列出 `MaterialComponent` 上的所有纹理槽，以及对应的 `SceneDrawItem` 层字段。
2. 在平面上切换 `doubleSided`，在 `VulkanSceneApplyRasterState` 里确认剔除覆盖。
3. 把自发光强度设成大于 1，在色调映射之前观察 HDR 余量（第十部分）。
4. 调用 `SetOpacity(0.4f)`，追绘制进入 `transparentDraws` 分区。
5. 在同一实体上互换 `LitPbr` 和 `ToonCel`，网格不变。

## 小结

MaterialComponent 拥有 PBR / 卡通参数和纹理引用；提交把它们摊成 SceneDrawItem 的层和推送常量。

---

下一章：[着色模型](06-shading-models-chi.md)。
