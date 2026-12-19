# 蒙皮 glTF

> **跟着做的里程碑：** Khronos 蒙皮角色以 SkinnedMeshComponent 生成，并按绑定姿势绘制。

**本章你会学会：**

- 导入带网格、骨骼、片段和绑定对齐的 SkinnedGltfAsset。
- 在同一个 GameObject 上接上 SkinnedMeshComponent 和 AnimatorComponent。
- 说明 SceneSubmit 收集蒙皮时怎样填 jointPalette。

## 1. 我们要解决的问题

只导入蒙皮 glTF 还不够。ECS 必须把网格、骨骼和动画器连起来，提交才能做出渲染器认得的 **蒙皮** 绘制项，而不是刚性绘制。

跟着做：加载一个 Khronos 示例角色，生成那三个组件，在 Custom 槽上确认绑定姿势能画出来。

### 给初学者的蒙皮 glTF 管线

导入一个角色是三块连在一起的数据：

```text
SkinnedGltfAsset (shared data)
  ├─ Mesh with joint indices/weights per vertex
  ├─ Skeleton (joint hierarchy + inverse binds)
  └─ Animation clips (walk, idle, ...)

Per-entity components:
  SkinnedMeshComponent  → which asset, which mesh slot
  AnimatorComponent     → which clip, current time
  TransformComponent    → where in the world
```

**绑定姿势：** 没有动画的第一帧，关节在静止位置，网格看起来像 Blender 导出的样子。如果 T 姿势炸开，权重或逆绑定是错的。

**提交路径：**

```text
SceneSubmit sees SkinnedMeshComponent
  → SceneDrawItem with useSkinning = true
  → jointPalette from AnimatorComponent
  → opaque pass uploads Skin SSBO + draws
```

**和刚性 glTF 不是一回事：** 刚性用的是四个权重为 0；蒙皮需要 `scene.vert` 的蒙皮分支（`push.useSkinning`）。

## 1b. 概念深挖 — 蒙皮导入与 ECS 接线

### SkinnedMesh::Vertex — 刚性布局再加关节

```cpp
// include/afire/scene/mesh/SkinnedMesh.hpp
struct Vertex {
    Vector3 position;
    Vector3 normal;
    Vector2 texCoord;
    Vector2 texCoord1;
    Vector4 color;
    Vector4 tangent;
    std::uint32_t joints[4]{0, 0, 0, 0};
    float weights[4]{1.0F, 0.0F, 0.0F, 0.0F};
};
```

glTF 数据权重和不为 1.0 时，导入器会归一化。关节索引按 glTF 蒙皮的 `Skeleton` 关节数组顺序引用。

### TryLoadSkinnedCharacterFromGltf — 找到蒙皮节点，建网格和骨骼

```cpp
// src/afire/scene/mesh/skinned_mesh_gltf.cpp (concept)
// 1. cgltf_parse file
// 2. Scan scene for first node with mesh + skin
// 3. GltfSkinNodeLoader::TryBuildSkinNode → SkinnedMesh + Skeleton
// 4. Load materials via GltfMaterialLoader
// 5. Auto-detect walkClipIndex from clip name containing "walk"
```

### 生成时的 ECS 三件套

```cpp
// Typical character spawn (ThreeDDemo / CharacterCameraDemo pattern)
auto asset = world.GetAssetCache().LoadSkinnedGltf("characters/hero.glb");
auto* go = world.CreateGameObject();
go->AddComponent<TransformComponent>()->SetTranslation(spawnPos);
go->AddComponent<SkinnedMeshComponent>(asset.mesh, asset.skeleton);
go->AddComponent<Character3DAnimFsmComponent>()->ConfigureLocomotionFromSkeleton(
        *asset.skeleton, asset.walkClipIndex);
go->AddComponent<AnimatorComponent>(asset.skeleton, asset.walkClipIndex);
```

`SkinnedMeshComponent` 持有 `SharedPtr<SkinnedMesh>`，以及可选的 `SharedPtr<Skeleton>`。没有动画器时用它画绑定姿势。

### SceneSubmit 的蒙皮收集

```cpp
// src/afire/scene/submit/SceneSubmit.cpp (concept)
baseItem.mesh = SceneMeshSlot::Custom;
baseItem.skinnedMesh = smc.GetMesh();
baseItem.jointPalette.Resize(jointCount);
SkinnedMeshPalette::TryFill(smc, anim, baseItem.jointPalette.GetData(), Skeleton::MaxJoints);
```

`SkinnedMeshPalette::TryFill` 优先用 `AnimatorComponent::ComputeJointPalette`；没有动画器时回退到 `skeleton->BuildBindPosePalette`。

## 2. 核心概念

### SkinnedMesh 顶点布局

在刚性属性上加上 **四个关节索引和权重**，法线贴图还可以带切线。权重应当和为 1；glTF 数据漂了的时候导入器会归一化。

### TryLoadSkinnedCharacterFromGltf

扫描场景里第一个蒙皮节点，加载 JOINTS_0 / WEIGHTS_0 访问器，从 glTF 动画建 Skeleton 片段，并返回走路片段的启发式结果，以及给玩法朝向用的绑定对齐四元数。

### ECS 三件套

`SkinnedMeshComponent` 持有几何；`AnimatorComponent` 持有 `SharedPtr<Skeleton>` 和播放状态；`MaterialComponent` 提供 PBR 纹理，和刚性道具一样。

### 提交蒙皮绘制项

`SkinnedSubmitSink` 填 `SceneDrawItem.skinnedMesh`，调整 `jointPalette` 大小，并在 **收集期间** 调用 `anim->ComputeJointPalette`，这样 GPU 看到的是当前帧的矩阵。

### 绑定对齐偏移

SkinnedGltfAsset 带着 `bindUpAlignment` 和 `bindFacingYawOffset`。CharacterCameraDemo 旋转视觉根，让各种 glTF 绑定姿势都能在地面上站直。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Afire 落在哪里。

### 带 joints[4] 和 weights[4] 的 SkinnedMesh::Vertex

**概念：** SkinnedMesh 顶点布局

**决策：** 带 joints[4] 和 weights[4] 的 SkinnedMesh::Vertex

**原因：** 和 scene.vert 的打包关节读取对齐；AppendRigidMeshAsSkinned 可以把刚性网格升级成蒙皮做测试。

**在 Afire 中：** `include/afire/scene/SkinnedMesh.hpp`

### 和刚性 TryLoadFromGltf 分开

**概念：** TryLoadSkinnedCharacterFromGltf

**决策：** 和刚性 TryLoadFromGltf 分开

**原因：** 蒙皮权重不进刚性 Mesh 路径；一个函数同时返回网格、骨骼和片段。

**在 Afire 中：** `src/afire/scene/skinned_mesh_gltf.cpp`

### SkinnedMeshComponent + AnimatorComponent

**概念：** ECS 三件套

**决策：** SkinnedMeshComponent + AnimatorComponent

**原因：** 场景提交同时需要网格和动画器；缺任何一个就跳过蒙皮绘制。

**在 Afire 中：** `SkinnedSubmitSink::OnSkinnedDrawable` — SceneSubmit.cpp

### SceneDrawItem 上的 jointPalette

**概念：** 提交蒙皮绘制项

**决策：** SceneDrawItem 上的 jointPalette

**原因：** 调色板在提交时计算，不存在组件上。tick 顺序错了也不会把过期数据送到 GPU。

**在 Afire 中：** `item.jointPalette.Resize(jc)` 加上 ComputeJointPalette

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Afire 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/scene/SkinnedMesh.hpp`
- `src/afire/scene/skinned_mesh_gltf.cpp`
- `src/afire/scene/SceneSubmit.cpp`
- `src/afire/demo/CharacterCameraDemo.cpp`

### 步骤 1 — 读 SkinnedMesh 顶点

*位置、法线、UV、切线，以及最多四根骨骼的影响。*

```cpp
// include/afire/scene/SkinnedMesh.hpp (lines 17–31)
/**
 * Mesh with up to 4 bone influences per vertex (glTF JOINTS_0 / WEIGHTS_0).
 * Vertices are stored in bind pose; GPU applies joint palette * inverse bind.
 */
class SkinnedMesh {
public:
    struct Vertex {
        Vector3 position{Vector3::Zero};
        Vector3 normal{Vector3::UnitZ};
        Vector2 texCoord{Vector2::Zero};
        /** xyz = tangent direction, w = bitangent handedness; zero xyz = derivative TBN fallback. */
        Vector4 tangent{};
        std::uint32_t joints[4]{0, 0, 0, 0};
        float weights[4]{1.0F, 0.0F, 0.0F, 0.0F};
    };
```

### 步骤 2 — 打开蒙皮导入入口

*解析 glTF，找到蒙皮节点，校验关节数。*

```cpp
// src/afire/scene/skinned_mesh_gltf.cpp (lines 472–546)
bool TryLoadSkinnedCharacterFromGltf(
        const char* path,
        SkinnedMesh& outMesh,
        Skeleton& outSkeleton,
        SharedPtr<Texture2D>* outBaseColor,
        std::uint32_t* outWalkClipIndex,
        Quaternion* outBindUpAlignment,
        float* outBindFacingYawOffset) {
    if (path == nullptr || path[0] == '\0') {
        return false;
    }
    if (outWalkClipIndex != nullptr) {
        *outWalkClipIndex = 0;
    }
    if (outBindUpAlignment != nullptr) {
        *outBindUpAlignment = Quaternion::Identity;
    }
    if (outBindFacingYawOffset != nullptr) {
        *outBindFacingYawOffset = 0.0F;
    }

    cgltf_options options{};
    cgltf_data* data = nullptr;
    if (cgltf_parse_file(&options, path, &data) != cgltf_result_success || data == nullptr) {
        return false;
    }
    if (cgltf_load_buffers(&options, data, path) != cgltf_result_success) {
        cgltf_free(data);
        return false;
    }

    outMesh.Clear();
    outMesh.GetName() = Utf8String(path);
    outSkeleton.jointCount = 0;
    outSkeleton.jointParents.Clear();
    outSkeleton.inverseBind.Clear();
    outSkeleton.restLocal.Clear();
    outSkeleton.clips.Clear();
    outSkeleton.clipNames.Clear();
    outSkeleton.jointGlobalPrefix.Clear();

    cgltf_scene* primary = data->scene;
    if (primary == nullptr && data->scenes_count > 0) {
        primary = &data->scenes[0];
    }

    cgltf_node* skinNode = nullptr;
    if (primary != nullptr) {
        for (cgltf_size i = 0; i < primary->nodes_count; ++i) {
            ScanForSkinnedMeshNode(primary->nodes[i], &skinNode);
            if (skinNode != nullptr) {
                break;
            }
        }
    }
    if (skinNode == nullptr) {
        for (cgltf_size si = 0; si < data->nodes_count; ++si) {
            ScanForSkinnedMeshNode(&data->nodes[si], &skinNode);
            if (skinNode != nullptr) {
                break;
            }
        }
    }

    if (skinNode == nullptr || skinNode->mesh == nullptr || skinNode->skin == nullptr) {
        cgltf_free(data);
        return false;
    }

    cgltf_skin* skin = skinNode->skin;
    const std::uint32_t jointCount = static_cast<std::uint32_t>(skin->joints_count);
    if (jointCount == 0 || jointCount > Skeleton::MaxJoints) {
        cgltf_free(data);
        return false;
    }
```

### 步骤 3 — 从缓存加载包

*LoadSkinnedGltf → SharedPtr 网格 + 骨骼 + walkClipIndex。*

```cpp
// src/afire/scene/GameWorldAssetCache.cpp (lines 97–123)
SkinnedGltfAsset GameWorldAssetCache::LoadSkinnedGltf(const char* path) {
    SkinnedGltfAsset empty{};
    if (path == nullptr || path[0] == '\0') {
        return empty;
    }
    const Utf8String key(path);
    if (const SkinnedGltfAsset* cached = skinnedGltfCache.Find(key)) {
        return *cached;
    }
    SkinnedMesh mesh;
    Skeleton skeleton;
    SharedPtr<Texture2D> tex;
    std::uint32_t walkClip = 0;
    Quaternion bindUp{};
    float facingYaw = 0.0F;
    if (!TryLoadSkinnedCharacterFromGltf(path, mesh, skeleton, &tex, &walkClip, &bindUp, &facingYaw)) {
        return empty;
    }
    SkinnedGltfAsset asset{};
    asset.mesh = SharedPtr<SkinnedMesh>(new SkinnedMesh(MoveTemp(mesh)));
    asset.skeleton = SharedPtr<Skeleton>(new Skeleton(MoveTemp(skeleton)));
    asset.baseColorTexture = tex;
    asset.walkClipIndex = walkClip;
    asset.bindUpAlignment = bindUp;
    asset.bindFacingYawOffset = facingYaw;
    skinnedGltfCache.Add(key, asset);
    return asset;
```

### 步骤 4 — 生成角色组件

*SkinnedMeshComponent + Character3DAnimFsm + AnimatorComponent + Material。*

```cpp
// src/afire/demo/CharacterCameraDemo.cpp (lines 943–958)
    if (characterVisual == nullptr) {
        characterVisual = characterRoot->GetWorld().CreateGameObject();
        characterVisual->GetName() = Afire::Utf8String("PlayerVisual");
        characterVisual->SetParent(characterRoot);
        characterVisualTr = characterVisual->AddComponent<Afire::TransformComponent>();
        characterSkinnedMesh = characterVisual->AddComponent<Afire::SkinnedMeshComponent>(asset.mesh);
        charAnimFsm = characterVisual->AddComponent<Afire::Character3DAnimFsmComponent>();
        playerAnimator = characterVisual->AddComponent<Afire::AnimatorComponent>(
                asset.skeleton, asset.walkClipIndex, 1.0F);
        if (asset.baseColorTexture) {
            characterMaterial = characterVisual->AddComponent<Afire::MaterialComponent>(
                    asset.baseColorTexture, Afire::Vector3::One);
            characterMaterial->SetMetallic(0.0F);
            characterMaterial->SetRoughness(0.55F);
        } else {
            characterMaterial = characterVisual->AddComponent<Afire::MaterialComponent>();
```

### 步骤 5 — 顺着提交时的调色板填充走

*SkinnedSubmitSink：skinnedMesh、jointPalette、ComputeJointPalette。*

```cpp
// src/afire/scene/SceneSubmit.cpp (lines 288–319)
        void OnSkinnedDrawable(GameObject* /*object*/,
                const SkinnedMeshComponent& smc,
                const MaterialComponent* mat,
                const AnimatorComponent* anim,
                const Matrix4& world) override {
            if (!smc.GetMesh() || anim == nullptr || !anim->GetSkeleton()) {
                return;
            }
            const std::uint32_t jc = anim->GetSkeleton()->GetJointCount();
            if (jc == 0) {
                return;
            }
            SceneDrawItem item{};
            item.model = world;
            item.mesh = SceneMeshSlot::Custom;
            item.skinnedMesh = smc.GetMesh();
            item.albedo = {0.9F, 0.88F, 0.82F};
            item.textureLayer = -1;
            item.metallic = 0.0F;
            item.roughness = 0.5F;
            if (mat != nullptr) {
                ApplyMaterialComponentToSceneDrawItem(item, mat, &params);
                if (mat->GetBaseColorTexture()) {
                    const Vector3& t = mat->GetTint();
                    item.albedo = {item.albedo.x * t.x, item.albedo.y * t.y, item.albedo.z * t.z};
                    item.textureLayer = findTex(mat->GetBaseColorTexture());
                }
            }
            item.jointPalette.Resize(jc);
            anim->ComputeJointPalette(item.jointPalette.GetData(), Skeleton::MaxJoints);
            item.shadowFlags = defaultShadowFlags;
            draws.PushBack(item);
```

### 步骤 6 — 应用绑定对齐

*角色根旋转上的 bindUpAlignment 和偏航偏移。*

```cpp
// src/afire/demo/CharacterCameraDemo.cpp (lines 866–941)
    humanModelBindFix = asset.bindUpAlignment.Normalized();
    humanModelYawOffset = isFox ? -Afire::HalfPi : asset.bindFacingYawOffset;
    rig.characterFacingYawOffset = humanModelYawOffset;
    rig.characterRootBindOrientation = humanModelBindFix;

    Afire::Vector3 alignedMin{};
    Afire::Vector3 alignedMax{};
    bool haveBounds = false;
    float minAlignY = 0.0F;
    {
        const Afire::Array<Afire::SkinnedMesh::Vertex>& sv = asset.mesh->GetVertices();
        if (!sv.IsEmpty()) {
            haveBounds = true;
            bool first = true;
            for (std::size_t vi = 0; vi < sv.GetSize(); ++vi) {
                const Afire::Vector3 p = humanModelBindFix.RotateVector(sv[vi].position);
                if (first) {
                    alignedMin = p;
                    alignedMax = p;
                    minAlignY = p.y;
                    first = false;
                } else {
                    alignedMin.x = std::min(alignedMin.x, p.x);
                    alignedMin.y = std::min(alignedMin.y, p.y);
                    alignedMin.z = std::min(alignedMin.z, p.z);
                    alignedMax.x = std::max(alignedMax.x, p.x);
                    alignedMax.y = std::max(alignedMax.y, p.y);
                    alignedMax.z = std::max(alignedMax.z, p.z);
                    minAlignY = std::min(minAlignY, p.y);
                }
            }
        }
    }

    constexpr float kTargetHeightM = 1.75F;
    float sc = 0.04F;
    if (haveBounds) {
        const float h = std::max(1.0e-4F, alignedMax.y - alignedMin.y);
        sc = kTargetHeightM / h;
    }

    Afire::Vector3 visualLocalOffset{};
    if (haveBounds) {
        characterVisualFootOffsetY = -minAlignY * sc;
        visualLocalOffset = {
                -(alignedMin.x + alignedMax.x) * 0.5F * sc,
                characterVisualFootOffsetY,
                -(alignedMin.z + alignedMax.z) * 0.5F * sc};
    } else {
        characterVisualFootOffsetY = 0.0F;
    }

    if (haveBounds) {
        const float H = (alignedMax.y - alignedMin.y) * sc;
        rig.firstPersonEyeHeight = std::clamp(H * 0.88F, 1.4F, 1.95F);
        rig.firstPersonForwardNudge = std::clamp(H * 0.08F, 0.14F, 0.42F);
        rig.thirdPersonPivotHeight = std::clamp(H * 0.88F, 1.32F, 1.9F);
        rig.thirdPersonFocusAhead = std::clamp(H * 0.05F, 0.12F, 0.38F);
        rig.thirdPersonCameraLift = std::clamp(H * 0.12F, 0.35F, 0.68F);
    } else {
        rig.firstPersonEyeHeight = 1.68F;
        rig.firstPersonForwardNudge = 0.28F;
        rig.thirdPersonPivotHeight = 1.55F;
        rig.thirdPersonFocusAhead = 0.32F;
        rig.thirdPersonCameraLift = 0.5F;
    }

    characterAvatarHudName = isFox ? Afire::Utf8String("Khronos Fox")
                                   : Afire::Utf8String("Khronos CesiumMan robot");

    characterRootTr->SetUniformScale(1.0F);
    characterRootTr->SetRotation(
            (Afire::Quaternion::FromAxisAngle(
                     Afire::Vector3::UnitY, rig.characterVisualYaw + humanModelYawOffset)
             * humanModelBindFix)
                    .Normalized());
```

### 步骤 7 — 从骨骼配置移动片段

*生成之后调用 ConfigureLocomotionFromSkeleton。*

```cpp
// src/afire/demo/CharacterCameraDemo.cpp (lines 976–981)
    if (charAnimFsm != nullptr) {
        charAnimFsm->ClearManualClip();
        charAnimFsm->ConfigureLocomotionFromSkeleton(*asset.skeleton, asset.walkClipIndex);
        charAnimFsm->SetWalkSpeedThreshold(0.35F);
        charAnimFsm->SetRunSpeedThreshold(2.5F);
    }
```

### 步骤 8 — 里程碑检查：绑定姿势下的蒙皮角色

加载 Khronos 的 CesiumMan 或 Fox `.glb`，用三个组件生成，在动画 tick 之前看地面上的绑定姿势网格（片段下标有效，调色板接近单位矩阵）。

## 5. 它和引擎其余部分怎么接

**Animator** 推进片段，这里在提交时消费得到的调色板。**GPU 蒙皮** 在 scene.vert 里变形顶点。**移动状态机** 在同一实体上选择 Animator 播放哪段片段。

## 6. 坑与调试

- **蒙皮网格走了刚性路径** — 关节被忽略，网格停在绑定姿势；绘制项上要有 skinnedMesh。
- **提交时没有 Animator** — SkinnedSubmitSink 提前返回，没有绘制。
- **调色板在提交之后才算** — 会滞后一帧；只在收集期间计算。
- **忽略绑定对齐** — 角色会浮起来或侧躺；用上 SkinnedGltfAsset 的朝向提示。

## 7. 练习

1. 去掉 AnimatorComponent，确认提交跳过，或只剩绑定姿势。
2. 从 LoadSkinnedGltf 打印 walkClipIndex 和片段数量。
3. 在外部查看器里把关节数和 glTF skin.joints 的长度比较。

## 小结

蒙皮 glTF 把网格和骨骼打成一包；ECS 组件加上提交时的 jointPalette，把动画接到 Custom 池的绘制上。

---

下一章：[动画片段](08-animator-chi.md)。
