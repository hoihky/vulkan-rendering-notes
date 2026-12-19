# 收集光源

> **跟着做的里程碑：** 每一帧，`SceneSubmit` 在 GPU 上传之前把太阳、局部光源和解析后的配置档写进 `SceneRenderParams`。

**Afire API 说明：** 受光场景用 **`world.Rendering().SubmitLit`** 和 **`LitSceneSubmitOptions`** 提交（第二部分第 11 章）。本章走的是 **`LitSceneSubmitter`** 内部的收集光源步骤；**`FillStandardLitSceneFromWorld`** 是同一套填充的旧名字。

**本章你会学会：**

- 把 ECS 组件追到 `SceneRenderParams` 的光照字段。
- 用 `SceneLightingResolver` 合并配置档和覆盖项。
- 经 `VulkanSceneUniformWriter` 把解析后的光照打包进场景 UBO。
- 排好提交顺序，让纹理和光源在同一个帧槽里就绪。

## 1. 要解决的问题

光源来自玩法——太阳实体、火把、手电筒。GPU 读的是 UBO/SSBO 里的 **扁平结构体**，不是 ECS 查询。**收集** 是这样一趟 CPU 过程：

1. 每帧遍历世界
2. 写入 `SceneRenderParams`
3. 解析光照配置档和一天中的时刻
4. 交给 Vulkan 写入器

收集若跑在 GPU 录制之后，或在帧中途清空数组，光源就会弹出，或滞后一帧。Afire 把这件事集中在 **场景提交**——同一条管线也构建绘制列表和纹理数组。

### “收集光源”是什么意思（入门）

GPU 不知道你的 ECS `PointLightComponent` 对象。**收集** = 把游戏对象翻译成着色器能循环的扁平数组：

```text
Frame start:
  SceneSubmit::GatherLights(world, params)
    for each entity with PointLightComponent:
      if enabled and in range:
        params.pointLights[count++] = { position, color, radius, ... }
    same for SpotLightComponent
    copy DirectionalLightComponent → params.sun
```

**为什么在 CPU 上收集？**

- 着色器无法遍历你的 C++ 实体图。
- 在 CPU 上剔除禁用的灯，省下 GPU 循环次数。
- 每帧一次上传（`VulkanSceneUniformWriter`），而不是按实体更新描述符。

**Afire 里顺序很重要：**

```text
OnUpdate (gameplay)
  → Animator updates joint palettes
SceneSubmit::Gather
  → lights, draw items, camera UBO fields
VulkanRenderer::Record
  → upload SSBO, draw indexed
```

光源闪烁或晚一帧，就查收集是否跑在变换更新 **之后**、命令缓冲录制 **之前**。

**调试提示：** 每帧打印 `params.pointLightCount`——灯还在却是零，说明组件被禁用、实体不活动，或收集过滤器把它排除了。

## 1b. 概念深入 — SceneSubmit 的光源收集循环

### FillStandardLitSceneFromWorld 清空并重建

每次提交都从干净的快照开始——光源不会跨帧累积：

```cpp
// src/afire/scene/submit/SceneSubmit.cpp (excerpt)
params.pointLights.Clear();
params.spotLights.Clear();
const ResolvedSceneLighting resolvedLighting = SceneLightingResolver::Resolve(params);
SceneSubmitDetail::ApplyEcsDirectionalLight(world, params);

world.ForEachActiveGameObject([&params](GameObject* o) {
    const PointLightComponent* pl = o->GetComponent<PointLightComponent>();
    if (pl == nullptr || !pl->IsEnabled()) return;
    ScenePointLight gpu{};
    gpu.positionWorld = o->GetWorldMatrix().TranslationVector();
    gpu.range = pl->GetRange();
    gpu.color = pl->GetColor();
    gpu.intensity = pl->GetIntensity();
    params.pointLights.PushBack(gpu);
});
```

世界矩阵的平移会带上被动画带动的灯的父节点——收集跑在同一帧的变换更新 **之后**。

### ECS 遍历之前先做光照解析

`SceneLightingResolver::Resolve(params)` 把 `lightingProfile`、逐场景覆盖和一天中的时刻合并成 `ResolvedSceneLighting`（曝光、阴影淡出、环境光半球）。然后，活动实体上若有 `DirectionalLightComponent`，ECS 方向光会覆盖太阳字段。

### UBO 写入发生在 VulkanRenderer 里

收集只填 `SceneRenderParams`。`VulkanSceneUniformWriter::Write` 把太阳、环境光、摄像机和簇元数据打包进 `SceneUniformGpu`；单独的 SSBO 写入器拷贝 `pointLights` 和 `spotLights` 数组。光源看起来晚一帧，bug 通常在录制顺序——不在收集循环本身。

### 生产入口

`world.Rendering().SubmitLitWithCamera` 解析主摄像机，然后跑 **`LitSceneSubmitter::Fill`**——`Platformer2DDemo` 和 ECS 三维场景共享这条路径。旧的 `SubmitStandardLitSceneFromWorldWithCamera` / `FillStandardLitSceneFromWorld` 包的是同一套收集。手动演示（`ThreeDDemo`）直接填 `params`，但用同样的光源结构体。

## 2. 核心概念

### SceneRenderParams 作为光照快照

绘制之外的关键字段：

```cpp
Vector3 lightDirectionWorld;
Vector3 lightColor;
float lightIntensity;
bool directionalShadowsEnabled;

Array<ScenePointLight> pointLights;
Array<SceneSpotLight> spotLights;

SceneLightingProfile lightingProfile;
bool useTimeOfDay;
float timeOfDay;
float exposure;
// shadow cascade overrides, ambient overrides...
```

提交完成后，对 GPU 帧槽来说它是不可变的——和网格绘制同一份契约。

### 提交管线顺序（简化）

```text
FillStandardLitSceneFromWorld:
  1. Clear sceneTextures, pointLights, spotLights
  2. ApplyEcsDirectionalLight(world, params)
  3. ProcessTimeOfDayDrivers (if animating clock)
  4. SceneLightingResolver::Resolve(params) → ResolvedSceneLighting
  5. ForEachActiveGameObject → point lights, spot lights, meshes, materials
  6. FindOrAddSceneTexture per material
```

顺序重要：先方向光，然后解析器可能按一天中的时刻 **覆盖太阳**，然后再收集局部光源。

### ApplyEcsDirectionalLight

```cpp
world.ForEachActiveGameObject([&](GameObject* object) {
    const DirectionalLightComponent* directional = ...;
    if (!directional || !directional->IsEnabled()) return;
    params.lightDirectionWorld = worldMatrix.TransformVector({0,0,1}).Normalized();
    params.lightColor = directional->GetColor();
    params.lightIntensity = directional->GetIntensity();
    applied = true;  // first only
});
```

玩法放一个旋转过的空实体——+Z 指向太阳。

### SceneSubmit 里的局部光源收集

对每个带 `PointLightComponent` 的活动物体：

```cpp
ScenePointLight gpu{};
gpu.positionWorld = worldMat.TranslationVector();
gpu.range = pl->GetRange();
gpu.color = pl->GetColor();
gpu.intensity = pl->GetIntensity();
gpu.castsShadow = pl->CastsShadow();
params.pointLights.PushBack(gpu);
```

聚光同样读取 `SpotLightComponent`——方向来自变换在世界空间的 **-Z**，锥角来自组件。

### SceneLightingResolver

```cpp
ResolvedSceneLighting SceneLightingResolver::Resolve(SceneRenderParams& params) {
    ResolvedSceneLighting resolved = ResolveSceneLightingFromParams(
        params.lightingProfile, params.exposure, ...);

    if (resolved.timeOfDayApplied || params.useTimeOfDay) {
        ApplyTimeOfDayLighting(tod, profile, resolved,
            &params.lightDirectionWorld, &params.lightColor, &params.lightIntensity);
    }
  return resolved;
}
```

合并：

- **配置档预设**（Outdoor、Interior……）
- **逐场景覆盖**（曝光、级联远平面、淡出距离）
- **一天中的时刻** 的解析太阳 / 环境光（第 10 章）

返回给渲染器的 `ResolvedSceneLighting`——曝光、阴影标志、环境光颜色，以及昼夜是否跑过。

### ResolvedSceneLighting 的内容

| 字段 | 用途 |
|-------|----------|
| `exposure` | 色调映射（第八部分） |
| `shadowCascadeNear/Far` | CSM + 簇深度范围 |
| `shadowDistanceFadeEnd` | 着色器里的太阳阴影淡出 |
| `directionalShadowsEnabled` | 跳过阴影通道 |
| `ambient` | UBO 的 `ambientColor/Sky/Probe` |
| `ambientScale` | 半球上的乘数 |
| `timeOfDayApplied` | 调试 / UI |

### VulkanSceneUniformWriter

解析之后，GPU 帧写入 UBO：

```cpp
void VulkanSceneUniformWriter::Write(mappedUbo, scene, lighting, extent, shadowPass, frameIndex, ...) {
    memcpy(u.viewProj, scene.viewProjection.m, ...);
    u.lightDir[0..2] = normalized scene.lightDirectionWorld;
    u.lightColor[0..2] = scene.lightColor;
    u.lightColor[3] = scene.lightIntensity;
    u.ambientColor = lighting.ambient.groundColor * lighting.ambientScale;
    // shadow matrices, cluster grid metadata...
    memcpy(mappedUbo, &u, sizeof(u));
}
```

`static_assert` 偏移——第三部分第 4 章。光照收集必须在这次写入 **之前** 完成。

### VulkanClusteredForwardLights::BuildAndUpload

SSBO 绑定点 4–5 的并行路径：

- 把 `pointLights` / `spotLights` 数组拷进 `ClusterLightsGpu`
- 建立簇网格（第 9 章）
- 映射 SSBO，memcpy，准备好描述符绑定

在提交快照冻结之后，由渲染器的绘制帧调用。

### 演示与 ECS

有些演示不经过 ECS，手动把灯推进 `params.pointLights`——同样的结构体，同样的 GPU 路径。生产用 ECS；演示教的是快照契约。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 落在哪里。

### 每次提交清空光源

**概念：** 提交顺序

**决策：** 帧开始时 `pointLights.Clear()`

**原因：** 否则已销毁实体的过期灯会留下来。

**Afire 中：** `SceneSubmit.cpp` 开头。

### 解析器在 ECS 方向光之后

**概念：** SceneLightingResolver

**决策：** 先 ECS 太阳，昼夜可以替换方向 / 颜色

**原因：** 玩法可以放置太阳实体；配置档在它之上做昼夜动画。

**Afire 中：** 提交里解析器的调用顺序。

### 解析结果走旁路结构体

**概念：** ResolvedSceneLighting

**决策：** 返回解析值，与改写 params 分开

**原因：** 渲染器需要阴影调参，不必重新解析配置档枚举。

**Afire 中：** `SceneLightingResolver.hpp`。

### UBO 光照字段只有一个写入者

**概念：** VulkanSceneUniformWriter

**决策：** 全部 `lightDir` / 环境光打包放在一个类里

**原因：** 避免阴影通道和场景通道重复写 UBO。

**Afire 中：** `VulkanSceneUniformWriter.cpp`。

### 纹理和光源共享快照

**概念：** SceneRenderParams

**决策：** 整个场景通道每帧一个结构体

**原因：** 纹理上传和光源 SSBO 读同一个帧索引。

**Afire 中：** `VulkanDeferredUploadBatch` + 分簇光源。

## 4. 实现走读

### 本章会碰到的 Afire 文件

- `src/afire/scene/SceneSubmit.cpp`
- `src/afire/scene/SceneSubmitLighting.cpp`
- `include/afire/render/lighting/SceneLightingResolver.hpp`
- `src/afire/render/lighting/SceneLightingResolver.cpp`
- `src/afire/render/scene/VulkanSceneUniformWriter.cpp`
- `src/afire/render/scene/VulkanClusteredForwardLights.cpp`

### 步骤 1 — 打印提交计数

每帧打印 `pointLights.GetSize()`、`lightIntensity`、配置档枚举。

### 步骤 2 — 禁用 ECS 太阳

去掉方向光组件——默认值或昼夜仍可能经配置档设置太阳。

### 步骤 3 — 覆盖曝光

在快照上设 `params.exposure`——确认色调映射变化（第八部分），同时 UBO 写入器收到解析后的值。

### 步骤 4 — 打乱顺序的实验

在 ECS 方向光之前调用解析器（错误顺序）——观察双太阳或错误的昼夜基底。

### 步骤 5 — 帧延迟测试

在提交之后、GPU 完成之前改光源位置——不应影响当前帧（证明快照隔离）。

### 步骤 6 — RenderDoc 里的 UBO

比较提交后 `lightDir` 的字节与 CPU 的 `lightDirectionWorld`。

## 5. 与引擎其余部分的衔接

第 **7** 章定义了光源结构体。第 **9** 章消费收集到的数组来填 SSBO。第 **10** 章在解析器里驱动配置档和昼夜。第 **一至二** 部分的帧同步保证提交在命令缓冲录制之前完成。

收集是全部光照数据的 **CPU 前门**。

## 6. 陷阱与调试

- **光源晚一帧** — 快照拷贝之后才写 params。
- **光源重复** — 局部光源数组忘了 `Clear()`。
- **昼夜忽略 ECS 太阳** — 解析器覆盖了；对 Outdoor 配置档这是有意的。
- **环境光覆盖** — `params.ambientColor` 非零会替换配置档的地面色。
- **sceneParamsValid 无效** — GPU 跳过 UBO 写入和上传。

## 7. 练习

1. 把一盏点光从 `PointLightComponent` 追到 SSBO 字节偏移。
2. 列出 `ResolveSceneLightingFromParams` 从 `SceneRenderParams` 读取的全部字段。
3. 当 `pointLights.size() > 64` 时加调试打印——性能何时下降？
4. 比较 `TimeOfDayDemo` 和手动太阳实体——谁赢？
5. 在带栅栏的时间线上画出提交 → 上传 → 绘制。

## 小结

Afire 每帧在场景提交里收集光照：ECS 方向光和局部光源组件填入 `SceneRenderParams`，`SceneLightingResolver` 把配置档和一天中的时刻合并成 `ResolvedSceneLighting`，再由 `VulkanSceneUniformWriter` 和 `VulkanClusteredForwardLights` 打包 GPU 资源。每帧清空局部光源数组，在 ECS 太阳之后解析，并把快照当作在途 GPU 槽上的不可变数据。

---

下一章：[分簇前向](09-clustered-lights-chi.md)。
