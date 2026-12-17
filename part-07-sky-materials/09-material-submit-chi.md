# 材质提交

> **跟着做的里程碑：** 示例走标准提交；绘制数量和纹理层数量在帧与帧之间稳定。

**Spark API 说明：** 生产示例调用 **`world.Rendering().SubmitLit`**，并带上 **`LitSceneSubmitOptions`**（第二部分第 11 章）。旧的自由函数 **`FillStandardLitSceneFromWorld`** 仍然存在，并转到同一个 **`LitSceneSubmitter`** 收集。下面追内部步骤时，片段仍用那个旧名字。

**本章你会学会：**

- 调用光照场景提交，把 ECS 网格和材质摊平（示例里是 `world.Rendering().SubmitLit`）。
- 说明 FindOrAddSceneTexture 的去重和层下标分配。
- 在 RigidDrawableSubmitSink 里追天空路径和标准材质路径。

## 1. 我们要解决的问题

组件住在 `GameWorld` 里；Vulkan 从 **SceneRenderParams** 录制。提交是每帧一次的桥：遍历活动实体，应用材质，登记纹理，排序绘制，解析 IBL 层。GPU 工作开始之前，这份快照不再改。

跟着做：把一个示例从手工拼 drawList 改成 `world.Rendering().SubmitLit`，核对数量一致。

### 什么是“提交”？（每个初学者都要懂的桥）

游戏把物体存在 **实体组件系统** 里（`GameWorld`、`GameObject`、组件）。Vulkan 从没听说过 `GameObject`。Vulkan 只懂：

- 带 `vkCmdDrawIndexed` 的命令缓冲
- 绑定的管线、描述符集、顶点缓冲
- 带矩阵和材质下标的推送常量

**提交** 就是翻译层。每帧一次，Spark 遍历 ECS，建出一个平坦、对 GPU 友好的结构：`SceneRenderParams`。

```text
GameWorld (ECS)  ──submit──►  SceneRenderParams  ──record──►  Vulkan commands
   OOP, components              plain structs, arrays           vkCmd*
```

每台引擎都该遵守的规则：

1. **提交在 CPU 上、GPU 录制之前跑** — 不要在 `OnUpdate` 里调用 `vkCmd*`。
2. **SceneRenderParams 是快照** — 每帧复制或重新构建；GPU 还在读上一帧数据时不要改它。
3. **SceneRenderParams 里没有 Vulkan 类型** — 只有 `SceneDrawItem`、纹理层整数和矩阵。

填完相机之后，示例调用的主入口是 `world.Rendering().SubmitLit`（旧的 `FillStandardLitSceneFromWorld` 转到同一段代码）：

```cpp
// Typical demo OnRender pattern (concept)
LitSceneSubmitOptions opts{};
opts.WithDirectionalLight(sunDir, sunColor, sunIntensity).WithAmbient(ambientColor);
world.Rendering().SubmitLit(context, viewProjection, cameraPositionWorld, opts);
// SubmitLit calls SetSceneRenderParams internally — no manual params publish needed
```

这次调用之后，`params.draws` 里是每条不透明网格，`params.transparentDraws` 里是排好序的透明网格，`params.sceneTextures` 列出带层号的不重复纹理。

### FillStandardLitSceneFromWorld 内部（概念步骤）

1. **清空** 上一帧的绘制数组和纹理登记表。
2. **解析光照** — 从组件和体积取出太阳方向、环境光、曝光。
3. **视锥剔除**（可选）— 跳过屏幕外的物体。
4. **对每个可见的 `MeshComponent`：**
   - 读变换 → 世界矩阵。
   - 读 `MaterialComponent` 或 `MultiMaterialComponent`。
   - 调用 `PushRigidMeshDraws`（一条或多条 `SceneDrawItem`）。
   - 经 `FindOrAddSceneTexture` 登记纹理。
5. **对蒙皮网格、天空、精灵等重复**。
6. **排序** 绘制（先天空，不透明按材质，透明从后往前）。
7. **分区** 不透明数组和透明数组。

玩法代码不必手工调用这些步骤。一个函数完成遍历。你要加新的可绘制类型时，扩展处理它的 sink，不要绕过提交。

## 1b. 概念深挖 — FindOrAddSceneTexture 与天空提交

### 按指针身份去重纹理

```cpp
// src/spark/scene/submit/SceneSubmitMaterial.cpp (lines 68–124)
std::int32_t FindOrAddSceneTexture(SceneRenderParams& params, const SharedPtr<Texture2D>& tex, ...) {
    if (!tex) return -1;
    SharedPtr<Texture2D> resolved = tex->ResolveAtlasUv(uvScale, uvOffset);

    const bool isHdr = resolved->IsHdrFloatPixels();
    Array<SharedPtr<Texture2D>>& targetArray =
            isHdr ? params.sceneHdrTextures : params.sceneTextures;
    const uint32_t maxLayers = isHdr ? MaxSceneHdrTextures : MaxSceneTextures;  // 8 / 64

    for (size_t i = 0; i < targetArray.GetSize(); ++i) {
        if (targetArray[i].Get() == resolved.Get())
            return static_cast<std::int32_t>(i);  // dedupe hit
    }
    if (targetArray.GetSize() >= maxLayers) {
        std::fprintf(stderr, "Spark: scene texture limit reached\n");
        return -1;
    }
    const std::int32_t layer = static_cast<std::int32_t>(targetArray.GetSize());
    targetArray.PushBack(resolved);
    return layer;
}
```

同一 `SharedPtr` 地址 → 这一帧所有绘制用同一个层下标。HDR 浮点像素走 `sceneHdrTextures`（绑定 11）；LDR sRGB 走 `sceneTextures`（绑定 1）。

### PopulateSkyDrawItem — 和标准材质路径分开

```cpp
// src/spark/scene/submit/SceneSubmitMaterial.cpp (concept)
void PopulateSkyDrawItem(SceneDrawItem& item, const SkyComponent& sky,
        const MaterialComponent* mat, const Matrix4& world, SceneRenderParams& params) {
    item.skyMode = sky.GetSkyMode();
    item.albedo = sky.GetTint();
    item.model = world;
    item.mesh = SceneMeshSlot::Custom;
    if (mat && mat->GetBaseColorTexture()) {
        item.textureLayer = FindOrAddSceneTexture(params, mat->GetBaseColorTexture(), ...);
        item.textureIsHdrLinear = isHdr;
    }
}
```

天空色调在片元着色器里乘等距柱状采样；天空绘制没有金属度和粗糙度。

### FillStandardLitSceneFromWorld 的编排

```cpp
// src/spark/scene/submit/SceneSubmit.cpp (concept)
sceneForCulling->ForEachSky([&](..., const SkyComponent& sk, ...) {
    SceneDrawItem item{};
    PopulateSkyDrawItem(item, sk, mc, mat, world, params);
    drawList.PushBack(item);
});
// ... rigid meshes, skinned meshes ...
ResolveIblEnvironmentLayer(params);  // after all draws collected
```

### 推送常量把层映射到着色器

```glsl
// shaders/scene_push.glsl (concept)
layout(push_constant) uniform Push {
    int textureLayer;              // base color / sky equirect
    int normalMapLayer;
    int metallicRoughnessMapLayer;
    int emissiveMapLayer;
    int albedoHdrLinear;           // route sample to sceneHdrTextures
    // ...
} push;
```

## 2. 核心概念

### 快照边界

`FillStandardLitSceneFromWorld` 清掉上一帧数据，把 ECS 可绘制物收进 `SceneDrawItem` 数组，登记纹理，排序，再把不透明和透明分开。这些都发生在 **命令录制之前**。

### ApplyMaterialComponentToSceneDrawItem

拷贝标量（金属度、粗糙度、自发光、着色、卡通、不透明度），并把法线 / ORM / 自发光层经 FindOrAddSceneTexture 解析进 `params.sceneTextures`。

### 提交 sink 里的天空特例

有 `SkyComponent` 时，提交在阴影标志上绕过标准材质应用，用天空色调乘材质色调来驱动等距柱状图，但仍然登记基础色纹理层。

### 收集之后的 ResolveIblEnvironmentLayer

绘制收齐之后，提交扫描第一张带纹理的天空绘制，设置 IBL 环境下标。

### 多材质提交：一个实体，多条绘制

`PushRigidMeshDraws` 把 `MultiMaterialComponent` 加 `MeshSubmesh` 接到平坦的 `SceneDrawItem` 数组：

```cpp
// src/spark/scene/submit/SceneSubmit.cpp (lines 77–115)
void PushRigidMeshDraws(
        Array<SceneDrawItem>& drawList,
        SceneDrawItem baseItem,
        const Mesh& mesh,
        const MaterialComponent* mat,
        const MultiMaterialComponent* multiMat,
        SceneRenderParams& params,
        const std::function<std::int32_t(...)>& findOrAddTexture) {
    const Array<MeshSubmesh>& submeshes = mesh.GetSubmeshes();
    if (submeshes.IsEmpty() || multiMat == nullptr) {
        // single draw — full index buffer or MaterialComponent only
        // ...
        return;
    }

    for (std::size_t si = 0; si < submeshes.GetSize(); ++si) {
        SceneDrawItem item = baseItem;
        item.submeshIndex = static_cast<std::uint32_t>(si);
        const MeshSubmesh& sm = submeshes[si];
        const std::uint32_t materialIndex = sm.ResolveMaterialIndex(multiMat->GetActiveVariantIndex());
        if (materialIndex < multiMat->GetSlotCount()) {
            const MultiMaterialComponent::Slot& slot = multiMat->GetSlot(materialIndex);
            ApplyMultiMaterialSlotToSceneDrawItem(item, slot, &params);
            ApplyAlbedoTexture(item, slot.baseColor, slot.tint, findOrAddTexture);
        }
        drawList.PushBack(item);
    }
}
```

`ApplyMultiMaterialSlotToSceneDrawItem` 拷贝金属度、粗糙度、自发光、着色模型、glTF 扩展因子，并经 `FindOrAddSceneTexture` 把法线 / ORM / 自发光图登记进 `params.sceneTextures`。每个不重复的 `SharedPtr<Texture2D>` 在绘制前上传的 `sampler2DArray` 里得到稳定的 **层下标**。

### GPU 录制：推送常量携带材质状态

Vulkan 通道不会按材质重新绑定描述符。`VulkanSceneOpaquePass::Record` 为每次绘制写一个 `ModelPushConstants`：

```cpp
// src/spark/render/scene/VulkanSceneOpaquePass.cpp (lines 149–183)
        push.textureLayer = d.textureLayer;
        push.metallic = d.metallic;
        push.roughness = d.roughness;
        push.normalMapLayer = d.normalMapLayer;
        push.metallicRoughnessMapLayer = d.metallicRoughnessMapLayer;
        push.emissiveMapLayer = d.emissiveMapLayer;
        FillMaterialExtensionPush(push, d.gltfExtensions);
        // ...
        vkCmdPushConstants(commandBuffer, layout, VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT,
                           0, sizeof(push), &push);
        vkCmdDrawIndexed(commandBuffer, indexCount, 1, firstIndex, vertexOffset, 0);
```

`firstIndex` 和 `indexCount` 来自 `VulkanCustomMeshPool::ResolveRigidDrawSlice`。它用 `item.submeshIndex` 在打包后的自定义索引缓冲里选出 `MeshSubmesh` 范围。

**材质管线小结：**

```text
ECS MaterialComponent / MultiMaterialComponent (CPU textures)
  → SceneSubmit (layer indices + PBR scalars in SceneDrawItem)
  → VulkanSceneTextureUploader (RGBA8 / RGBA32F → GPU array layers)
  → VulkanSceneDescriptors binding 1 + 11
  → Push constants per draw
  → scene.frag GGX + ORM + normal mapping
  → HDR RGBA16F attachment (Part X)
```

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Spark 落在哪里。

### 单一收集入口

**概念：** FillStandardLitSceneFromWorld

**决策：** 单一收集入口

**原因：** 示例在填完相机之后调用一个函数，避免把 ECS 遍历复制多份。

**在 Spark 中：** `src/spark/scene/SceneSubmit.cpp`

### SharedPtr 上的指针相等

**概念：** FindOrAddSceneTexture 去重

**决策：** SharedPtr 上的指针相等

**原因：** 同一纹理用在很多绘制上时层下标稳定；同时遵守 MaxSceneTextures 上限。

**在 Spark 中：** `SceneSubmitMaterial.cpp`

### 先天空，再拆透明

**概念：** StableSortDrawItems 然后分区

**决策：** 先天空，再拆透明

**原因：** 不透明通道拿到排好序的绘制；透明拷进单独数组并按深度排序。

**在 Spark 中：** `SceneSubmitDrawPartition.cpp`

### 每个可见网格一个回调

**概念：** RigidDrawableSubmitSink

**决策：** 每个可见网格一个回调

**原因：** 视锥剔除复用同一套 sink 接口，被剔除路径上的材质应用也一样。

**在 Spark 中：** `SceneSubmit.cpp` 的 RigidDrawableSubmitSink

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Spark 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `src/spark/scene/SceneSubmit.cpp`
- `src/spark/scene/SceneSubmitMaterial.cpp`
- `include/spark/scene/SceneSubmit.hpp`

### 步骤 1 — 打开 ApplyMaterialComponentToSceneDrawItem

*拷贝标量，并为法线 / ORM / 自发光登记纹理层。*

```cpp
// src/spark/scene/SceneSubmitMaterial.cpp (lines 14–95)
void ApplyMaterialComponentToSceneDrawItemImpl(SceneDrawItem& item, const MaterialComponent* mat) noexcept {
    if (mat == nullptr) {
        return;
    }
    item.metallic = mat->GetMetallic();
    item.roughness = mat->GetRoughness();
    item.metallicFactor = mat->GetMetallicFactor();
    item.roughnessFactor = mat->GetRoughnessFactor();
    item.occlusionStrength = mat->GetOcclusionStrength();
    item.emissiveColor = mat->GetEmissiveColor();
    item.emissiveIntensity = mat->GetEmissiveIntensity();
    item.emissiveFactor = mat->GetEmissiveFactor();
    item.shadingModel = mat->GetShadingModel();
    item.toonDiffuseBands = mat->GetToonDiffuseBands();
    item.toonRimIntensity = mat->GetToonRimIntensity();
    item.toonRimPower = mat->GetToonRimPower();
    item.doubleSided = mat->IsDoubleSided();
    item.opacity = mat->GetOpacity();
}

}  // namespace

namespace SceneSubmitDetail {

std::int32_t FindOrAddSceneTexture(SceneRenderParams& params, const SharedPtr<Texture2D>& tex) {
    if (!tex) {
        return -1;
    }
    for (std::size_t i = 0; i < params.sceneTextures.GetSize(); ++i) {
        if (params.sceneTextures[i].Get() == tex.Get()) {
            return static_cast<std::int32_t>(i);
        }
    }
    if (params.sceneTextures.GetSize() >= SceneRenderParams::MaxSceneTextures) {
        std::fprintf(
                stderr,
                "Spark: scene texture limit (%u) reached; dropping \"%s\"\n",
                SceneRenderParams::MaxSceneTextures,
                tex->GetName().CStr());
        return -1;
    }
    params.sceneTextures.PushBack(tex);
    return static_cast<std::int32_t>(params.sceneTextures.GetSize() - 1U);
}

void ResolveIblEnvironmentLayer(SceneRenderParams& params) noexcept {
    if (params.iblEnvironmentLayer >= 0) {
        return;
    }
    for (std::size_t i = 0; i < params.draws.GetSize(); ++i) {
        const SceneDrawItem& d = params.draws[i];
        if (d.skyMode != SceneSkyMode::None && d.textureLayer >= 0) {
            params.iblEnvironmentLayer = d.textureLayer;
            return;
        }
    }
}

}  // namespace SceneSubmitDetail

void ApplyMaterialComponentToSceneDrawItem(
        SceneDrawItem& item,
        const MaterialComponent* mat,
        SceneRenderParams* resolveTextures) noexcept {
    ApplyMaterialComponentToSceneDrawItemImpl(item, mat);
    if (mat == nullptr || resolveTextures == nullptr) {
        return;
    }
    item.normalMapLayer = -1;
    item.metallicRoughnessMapLayer = -1;
    item.emissiveMapLayer = -1;
    if (mat->GetNormalTexture()) {
        item.normalMapLayer = SceneSubmitDetail::FindOrAddSceneTexture(*resolveTextures, mat->GetNormalTexture());
    }
    if (mat->GetMetallicRoughnessTexture()) {
        item.metallicRoughnessMapLayer =
                SceneSubmitDetail::FindOrAddSceneTexture(*resolveTextures, mat->GetMetallicRoughnessTexture());
    }
    if (mat->GetEmissiveTexture()) {
        item.emissiveMapLayer = SceneSubmitDetail::FindOrAddSceneTexture(*resolveTextures, mat->GetEmissiveTexture());
    }
}
```

### 步骤 2 — 追网格加材质的收集

*RigidDrawableSubmitSink：天空分支对比标准材质配对。*

```cpp
// src/spark/scene/SceneSubmit.cpp (lines 64–108)
    void OnDrawable(
            GameObject* o,
            const MeshComponent& mc,
            const MaterialComponent* mat,
            const Matrix4& worldM) override {
        if (o == nullptr || !mc.GetMesh()) {
            return;
        }
        const SkyComponent* sky = o->GetComponent<SkyComponent>();
        if (sky != nullptr && sky->IsSkyEnabled()) {
            SceneDrawItem item{};
            item.mesh = SceneMeshSlot::Custom;
            item.skyMode = sky->GetSkyMode();
            item.model = worldM;
            item.customMesh = mc.GetMesh();
            item.albedo = sky->GetTint();
            item.textureLayer = -1;
            item.metallic = 0.0F;
            item.roughness = 1.0F;
            if (mat != nullptr && mat->GetBaseColorTexture()) {
                const Vector3& t = mat->GetTint();
                item.albedo = {item.albedo.x * t.x, item.albedo.y * t.y, item.albedo.z * t.z};
                item.textureLayer = findOrAddTexture(mat->GetBaseColorTexture());
            }
            item.shadowFlags = 0;
            drawList.PushBack(item);
            return;
        }
        SceneDrawItem item{};
        item.model = worldM;
        item.mesh = mc.GetSlot();
        if (mc.GetSlot() == SceneMeshSlot::Custom) {
            item.customMesh = mc.GetMesh();
        }
        Vector3 alb = mc.GetAlbedo();
        item.textureLayer = -1;
        if (mat != nullptr) {
            ApplyMaterialComponentToSceneDrawItem(item, mat, &params);
            if (mat->GetBaseColorTexture()) {
                const Vector3& t = mat->GetTint();
                alb = {alb.x * t.x, alb.y * t.y, alb.z * t.z};
                item.textureLayer = findOrAddTexture(mat->GetBaseColorTexture());
            }
        }
        item.albedo = alb;
```

### 步骤 3 — 接上示例的 OnRender

```cpp
LitSceneSubmitOptions opts{};
opts.WithDirectionalLight(lightDir, lightColor, lightIntensity).WithAmbient(ambient);
world.Rendering().SubmitLit(context, viewProj, camPos, opts);
// Or world.Rendering().FillLit(...) if you patch SceneRenderParams before record
```

渲染器只读快照。录制期间不访问 GameWorld。

### 步骤 4 — 给纹理去重打日志

```cpp
// After fill: params.sceneTextures.GetSize() vs count of unique SharedPtrs
```

两个立方体共享砖块纹理，应该只产生 **一个** 层下标。

### 步骤 5 — 隐藏实体测试

对带网格的实体 `SetActive(false)`。下一帧绘制数量下降；如果天空仍引用同一图集，纹理数量可能不变。

### 步骤 6 — 里程碑：完整收集，没有示例自己的循环

把示例里手工拼的 drawList 换成 `world.Rendering().SubmitLit`。画面应该和之前一致，包括材质和天空排序。

## 5. 它和引擎其余部分怎么接

**第四部分** 的渲染器消费 `params.draws` 和 `sceneTextures`。**IBL 基础** 在填充结束时用 ResolveIblEnvironmentLayer。**材质展示示例** 是这条收集路径的视觉回归目标。

## 6. 坑与调试

- **忘记对绘制和纹理调用 Clear()** — 每帧几何都会重复。
- **录制开始之后才提交** — 快照会竞态；每帧只在 SetSceneRenderParams 之前收集一次。
- **超过纹理上限** — FindOrAddSceneTexture 返回 −1 并打日志，贴图被静默丢掉。
- **材质在非活动实体上** — ForEachActiveGameObject 会跳过。这是预期行为，不是泄漏。

## 7. 练习

1. 记录 `params.draws` 的大小和 `MeshComponent` 数量，解释缺口（剔除、空网格、天空）。
2. 五个道具共享一张 ORM 纹理，在 RenderDoc 里确认只有一个层下标。
3. 对比 `ApplyMaterialComponentToSceneDrawItem` 前后的 `SceneDrawItem` 字段。
4. 调用两参数版本、不传 `&params`，确认贴图层停在 `−1`。
5. 天空没有绑纹理时，追一遍 `ResolveIblEnvironmentLayer`。

## 小结

`LitSceneSubmitter`（经 `world.Rendering().SubmitLit`，或旧的 `FillStandardLitSceneFromWorld`）和 `ApplyMaterialComponentToSceneDrawItem` 把 ECS 材质摊成排好序的绘制项，以及去重后的纹理层。

---

下一章：[材质展示示例](10-material-showcase-chi.md)。
