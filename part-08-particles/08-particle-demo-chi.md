# 粒子演示

> **跟着做的里程碑：** ParticleDemo 跑起来，四种不同效果，滑条可以现场调节。

**Spark API 说明：** 正式的受光演示通过 **`world.Rendering().SubmitLit`** 合并粒子；ParticleDemo 为了教学可能手工建 `params`。**`FillStandardLitSceneFromWorld`** 指的是 **`LitSceneSubmitter`** 内部同一套合并逻辑。

**你将学到：**

- 跑 Spark 的 ParticleDemo，看四种预设发射器原型。
- 用手工粒子收集和网格绘制构建 SceneRenderParams。
- 通过演示 UI 现场调节发射器参数。

## 1. 我们要解决的问题

前面各章分别讲了发射器、提交、通道和着色器。你需要一条**纵向切片演示**，在把特效接进关卡之前，用一个场景证明第八部分的整条管线。

跟着做：跑 ParticleDemo，看 Load / OnRender，按清单核对四个预设。

## 1b. 概念深挖——ParticleDemo 纵向切片

### ApplyParticlePreset 里的四种原型

```cpp
// include/spark/demo/ParticleDemoDetail.hpp
inline void ApplyParticlePreset(const int presetIndex, ParticleEmitterComponent& pe) {
    switch (presetIndex) {
    case 0: // Fire — rate 110, upward cone, warm→red fade, low gravity
        pe.SetMaxParticles(800);
        pe.SetEmissionRate(110.0F);
        pe.SetStartEndColor({1, 0.55, 0.12, 1}, {0.85, 0.05, 0, 0});
        break;
    case 1: // Snow — rate 240, downward drift, white fade
        pe.SetMaxParticles(1400);
        break;
    case 2: // Smoke — slow rise, gray expand (sizeEnd > sizeStart)
        pe.SetMaxParticles(500);
        break;
    default: // Magic — purple spark trail
        pe.SetMaxParticles(900);
        break;
    }
}
```

每个预设独立调节速率、寿命、尺寸曲线、颜色淡出、重力、散布和速度。游戏代码用的就是同一个 `ParticleEmitterComponent` API。

### 手工建 params，镜像 SceneSubmit

```cpp
// src/spark/demo/ParticleDemo.cpp (OnRender, concept)
params.particles.Clear();
for (each emitter entity) {
    pe.CollectInstances(chunk);
    // merge with MaxParticles cap — same loop as SceneSubmit.cpp
}
```

粒子部分跳过 `FillStandardLitSceneFromWorld`，改为手工收集，这样演示可以在完整提交接好之前就跑。地面和参考立方体提供深度遮挡，用来验证混合和深度。

### 现场 UI 调节

ImGui 滑条通过 `MakeFloatBinding` 直接绑到 `ParticleEmitterComponent` 字段。`OnResetPresetClicked` 调用 `ApplyParticlePreset`，手工改完之后恢复原型默认值。

## 2. 核心概念

### 四个预设发射器

ParticleDemo 在固定世界位置生成火、雪、烟和魔法发射器，由 ApplyParticlePreset 分别调风格。

### 手工构建 params

演示直接构造 SceneRenderParams。网格绘制填 `params.draws` 之前，用 ForEachParticleEmitter 收集粒子。

### 保留式 UI 调节

滑条绑到选中发射器的字段；Reset Preset 按效果下标重新套用 ApplyParticlePreset。

### 参考场景道具

地面和单位立方体提供深度遮挡和光照上下文，用来判断粒子混合。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 在哪里用它。

### ApplyParticlePreset 表

**概念：** 四个预设发射器

**决定：** ApplyParticlePreset 表

**原因：** 一个场景里对照教学：速率、重力、散布按效果原型不同。

**Spark 中：** `ParticleDemoDetail.hpp` 的 switch 分支

### 粒子段落不用 SubmitStandardLitScene

**概念：** 手工构建 params

**决定：** 粒子段落不用 SubmitStandardLitScene

**原因：** 显式收集把提交内部讲清楚；绘制仍由 ForEachDrawable 填入。

**Spark 中：** `ParticleDemo.cpp` 里 OnRender 的 params 块

### 绑在发射器字段上的 ImGui 风格滑条

**概念：** 保留式 UI 调节

**决定：** 绑在发射器字段上的 ImGui 风格滑条

**原因：** 现场微调可以验证参数那一章，不用重编译。

**Spark 中：** `ParticleDemo::BuildRetainedUi`

### GroundPlane + UnitCube 网格

**概念：** 参考场景道具

**决定：** GroundPlane + UnitCube 网格

**原因：** 遮挡和尺度参考。粒子通道对立方体做深度测试。

**Spark 中：** `ParticleDemo::Load`

## 4. 实现走读

按顺序做这些步骤。全书都在扩展同一套小引擎；Spark 是你可以构建、运行、对照差异的参考实现。

### 本章涉及的 Spark 文件

- `src/spark/demo/ParticleDemo.cpp`
- `include/spark/demo/ParticleDemoDetail.hpp`
- `include/spark/demo/ParticleDemo.hpp`

### 步骤 1——加载演示场景

*地面、参考立方体、四个带预设和变换的发射器。*

```cpp
// src/spark/demo/ParticleDemo.cpp (lines 96–146)
void ParticleDemo::Load(Spark::GameWorld& w, Spark::IEngineContext& context)
{
        roots.Clear();
        groundAsset = Spark::MakeShared<Spark::Mesh>(Spark::Utf8String("ParticleDemoGround"));
        *groundAsset = Spark::Mesh::CreateGroundPlane(Spark::kSceneGroundHalfExtent);
        groundObject = w.CreateGameObject();
        groundObject->GetName() = Spark::Utf8String("Ground");
        groundObject->AddComponent<Spark::TransformComponent>();
        groundObject->AddComponent<Spark::MeshComponent>(
                groundAsset, Spark::SceneMeshSlot::GroundPlane, Spark::Vector3{0.35F, 0.4F, 0.36F});
        roots.PushBack(groundObject);

        unitCubeAsset = Spark::MakeShared<Spark::Mesh>(Spark::Utf8String("ParticleDemoCube"));
        *unitCubeAsset = Spark::Mesh::CreateUnitCube();
        cubeObject = w.CreateGameObject();
        cubeObject->GetName() = Spark::Utf8String("RefCube");
        {
            Spark::TransformComponent* tr = cubeObject->AddComponent<Spark::TransformComponent>();
            tr->SetTranslation({1.8F, 0.85F, -1.2F});
            tr->SetUniformScale(0.9F);
        }
        cubeObject->AddComponent<Spark::MeshComponent>(
                unitCubeAsset, Spark::SceneMeshSlot::UnitCube, Spark::Vector3{0.75F, 0.5F, 0.22F});
        roots.PushBack(cubeObject);

        static constexpr float kFxPos[Detail::kParticleDemoEffectCount][3] = {
                {0.0F, 0.16F, 0.0F},
                {0.0F, 5.6F, 0.0F},
                {-2.35F, 0.22F, 0.95F},
                {2.45F, 0.28F, -1.25F},
        };
        static constexpr const char* kFxNames[Detail::kParticleDemoEffectCount] = {
                "FireEmitter",
                "SnowEmitter",
                "SmokeEmitter",
                "MagicEmitter",
        };
        for (int i = 0; i < Detail::kParticleDemoEffectCount; ++i) {
            Spark::GameObject* go = w.CreateGameObject();
            go->GetName() = Spark::Utf8String(kFxNames[static_cast<std::size_t>(i)]);
            Spark::TransformComponent* tr = go->AddComponent<Spark::TransformComponent>();
            tr->SetTranslation(
                    {kFxPos[static_cast<std::size_t>(i)][0],
                     kFxPos[static_cast<std::size_t>(i)][1],
                     kFxPos[static_cast<std::size_t>(i)][2]});
            Spark::ParticleEmitterComponent* pe = go->AddComponent<Spark::ParticleEmitterComponent>();
            Detail::ApplyParticlePreset(i, *pe);
            effectObjects[static_cast<std::size_t>(i)] = go;
            effectEmitters[static_cast<std::size_t>(i)] = pe;
            roots.PushBack(go);
        }
```

### 步骤 2——每帧构建 params

*viewProj、光照、摄像机基向量、粒子收集。*

```cpp
// src/spark/demo/ParticleDemo.cpp (lines 232–262)
        Spark::SceneRenderParams params{};
        params.viewProjection = viewProj;
        params.cameraPositionWorld = camera.position;
        params.lightDirectionWorld = Spark::Vector3{0.4F, 0.85F, 0.2F}.Normalized();
        params.lightColor = {1.0F, 0.98F, 0.92F};
        params.lightIntensity = 0.92F;
        params.ambientColor = {0.10F, 0.11F, 0.14F};

        const Spark::Vector3 f = camera.Forward();
        Spark::Vector3 r = Spark::Vector3::Cross(Spark::Vector3::UnitY, f);
        if (r.LengthSquared() < 1.0e-10F) {
            r = Spark::Vector3::UnitX;
        } else {
            r = r.Normalized();
        }
        const Spark::Vector3 u = Spark::Vector3::Cross(f, r).Normalized();
        params.particleCameraRight = r;
        params.particleCameraUp = u;

        params.particles.Clear();
        scene.ForEachParticleEmitter([&params](const Spark::ParticleEmitterComponent& pe,
                                                    const Spark::Matrix4& /*world*/) {
            Spark::Array<Spark::SceneParticleInstance> chunk;
            pe.CollectInstances(chunk);
            for (std::size_t ci = 0; ci < chunk.GetSize(); ++ci) {
                if (params.particles.GetSize() >= Spark::SceneRenderParams::MaxParticles) {
                    return;
                }
                params.particles.PushBack(chunk[ci]);
            }
        });
```

### 步骤 3——填入网格绘制

*ForEachDrawable → 地面和立方体的 SceneDrawItem。*

```cpp
// src/spark/demo/ParticleDemo.cpp (lines 278–296)
        scene.ForEachDrawable([&](Spark::GameObject* obj, const Spark::MeshComponent& mc,
                                     const Spark::MaterialComponent* mat, const Spark::Matrix4& world) {
            if (obj != nullptr && obj->GetComponent<Spark::SkyComponent>() != nullptr) {
                return;
            }
            Spark::SceneDrawItem item{};
            item.model = world;
            item.mesh = mc.GetSlot();
            if (mc.GetSlot() == Spark::SceneMeshSlot::Custom) {
                item.customMesh = mc.GetMesh();
            }
            Spark::Vector3 alb = mc.GetAlbedo();
            item.textureLayer = -1;
            if (mat != nullptr) {
                ApplyMaterialComponentToSceneDrawItem(item, mat, &params);
            }
            item.albedo = alb;
            params.draws.PushBack(item);
        });
```

### 步骤 4——运行 Spark ParticleDemo

```bash
# From Spark build directory
./spark_particle_demo   # or launch ParticleDemo from engine menu
```

飞行摄像机，把四种效果并排比较。

### 步骤 5——在 UI 面板里选发射器

改发射速率滑条，确认粒子密度当场变化。

### 步骤 6——清单

(1) 火上升，(2) 雪下落，(3) 烟膨胀，(4) 魔法爆发，(5) 粒子被立方体遮挡，(6) 四个都开着时帧率稳定。

## 5. 与引擎其余部分如何衔接

**发射器参数**的预设对应 ApplyParticlePreset 的分支。**收集粒子**镜像 ForEachParticleEmitter 那段。**帧图**顺序在粒子辉光叠到地面上时看得见。**Maze3DDemo** 复用同一套收集做宝石闪光。

## 6. 陷阱与调试

- **在 OnRender 里 Load**——每帧重建发射器；在 OnAttach / Load 里加载一次。
- **缺少摄像机基向量**——接你自己的摄像机时，把演示里 right / up 的算法抄过去。
- **忘了 SetSceneRenderParams**——GPU 读到过期的空粒子。
- **所有发射器都在原点**——预设叠在一起；用演示里 kFxPos 那样的间隔变换。

## 7. 练习

1. 在新变换上复制魔法预设，得到两个独立发射器。
2. 用 `SetEmitterEnabled(false)` 关掉雪，日志里的计数应下降。
3. 改着色器之后截一张黄金帧做回归。
4. 把按键 1–4 映射到预设名和主要调节差别。
5. 改用 `SubmitStandardLitSceneFromWorld` 且 `enableParticles=true`，比较粒子数量。

## 小结

`ParticleDemo` 是第八部分的收束：四个预设、手工收集、网格上下文，以及整条 CPU 粒子管线上的现场 UI 调节。

---

继续阅读 [第 9 部分——阴影](../part-09-shadows/index-chi.md)。

ParticleDemo 加载四个预设发射器，用显式粒子收集构建 params，并提供 UI 调节。它是第八部分的回归夹具。

---

下一章：[性能与池化](09-perf-pooling-chi.md)。
