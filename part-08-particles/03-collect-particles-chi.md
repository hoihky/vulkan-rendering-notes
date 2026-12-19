# 收集粒子

> **跟着做的里程碑：** 提交之后 `params.particles` 已填好，数量正确，摄像机 right / up 也正确。

**Afire API 说明：** 在 **`LitSceneSubmitOptions`** 里打开粒子后，粒子数组由 **`LitSceneSubmitter`** 在你调用 **`world.Rendering().SubmitLit`** 时填入。**`FillStandardLitSceneFromWorld`** 是旧入口，跑的就是下面同一段收集循环。

**你将学到：**

- 实现 CollectInstances，导出活着的粒子，尺寸和颜色已插值。
- 把粒子收集接进受光提交（`LitSceneSubmitOptions` / 旧的 `FillStandardLitSceneFromWorld`），带上 enableParticles 和摄像机基向量。
- 合并多个发射器时尊重 MaxParticles 上限。

## 1. 我们要解决的问题

OnUpdate 已经更新了发射器，但 GPU 读的是 **SceneRenderParams**，也就是每帧拍一次的快照。你需要一个**收集步骤**，把所有启用的发射器压进 `particles[]`，并带上一套共用的摄像机基向量做公告板。

跟着做：UpdateGameObjects 之后，从每个活动的 ParticleEmitterComponent 填 `params.particles`。

## 1b. 概念深挖——CollectInstances 与场景提交接线

### 导出循环：CPU 上按年龄插值

```cpp
// src/afire/ecs/components/rendering/ParticleEmitterComponent.cpp (lines 130–149)
void ParticleEmitterComponent::CollectInstances(Array<SceneParticleInstance>& out) const {
    for (std::uint32_t i = 0; i < n; ++i) {
        const SimParticle& p = slots[i];
        if (!p.alive) continue;
        const float t = p.maxAge > 1.0e-6F ? (p.age / p.maxAge) : 1.0F;
        const float u = std::clamp(t, 0.0F, 1.0F);
        const float sz = p.size0 + (p.size1 - p.size0) * u;
        const Vector4 c = p.color0 + (p.color1 - p.color0) * u;
        SceneParticleInstance inst{};
        inst.position = p.position;
        inst.size = sz;
        inst.color = c;
        out.PushBack(inst);
    }
}
```

离开发射器的不是 ECS 指针，只有适合放进 `SceneRenderParams` 的普通结构体。

### FillStandardLitSceneFromWorld：全局上限与摄像机基向量

```cpp
// src/afire/scene/submit/SceneSubmit.cpp (lines 524–547)
params.particles.Clear();
if (enableParticles) {
    params.particleCameraRight = particleCameraRight.Normalized();
    params.particleCameraUp = particleCameraUp.Normalized();
    world.ForEachActiveGameObject([&params](GameObject* o) {
        if (params.particles.GetSize() >= SceneRenderParams::MaxParticles) return;
        const ParticleEmitterComponent* pe = o->GetComponent<ParticleEmitterComponent>();
        if (pe == nullptr || !pe->IsEmitterEnabled()) return;
        Array<SceneParticleInstance> chunk;
        pe->CollectInstances(chunk);
        for (std::size_t ci = 0; ci < chunk.GetSize(); ++ci) {
            if (params.particles.GetSize() >= SceneRenderParams::MaxParticles) return;
            params.particles.PushBack(chunk[ci]);
        }
    });
}
```

`MaxParticles` 全局是 8192。上限打满后，后面的发射器会被静默截断。摄像机 right / up 来自主摄像机视图矩阵（不是粒子专用的），所以一帧里所有公告板共用一套朝向基向量。

## 2. 核心概念

### CollectInstances 导出

`CollectInstances` 走活着的槽，压入 SceneParticleInstance 记录。输出里没有 ECS 或 GameObject 数据。

### 提交集成

`FillStandardLitSceneFromWorld` 清空 `params.particles`，可选地设置摄像机基向量，然后遍历带 ParticleEmitterComponent 的活动对象。

### 全局 MaxParticles 上限

`SceneRenderParams::MaxParticles`（8192）限制所有发射器加起来的实例总数。满了就停止压入。

### enableParticles 开关

2D 演示传 `enableParticles = false`，跳过收集开销；3D 粒子演示传 true，并用活动摄像机的 right / up。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 在哪里用它。

### const 方法，追加到调用方数组

**概念：** CollectInstances 导出

**决定：** const 方法，追加到调用方数组

**原因：** 全局数组归提交所有；发射器只导出自己那一块，单独测试容易。

**Afire 中：** `ParticleEmitterComponent::CollectInstances`

### ForEachActiveGameObject 遍历

**概念：** 提交集成

**决定：** ForEachActiveGameObject 遍历

**原因：** 和网格提交同一套活动层级规则：禁用的父对象会藏起子发射器。

**Afire 中：** `SceneSubmit.cpp` 的粒子块

### 提交和 Record 两处硬上限

**概念：** 全局 MaxParticles 上限

**决定：** 提交和 Record 两处硬上限

**原因：** 防止 GPU 顶点缓冲溢出和帧时间失控；靠前的发射器可能丢掉尾部粒子。

**Afire 中：** `SceneRenderParams::MaxParticles`

### FillStandardLitSceneFromWorld 上的布尔参数

**概念：** enableParticles 开关

**决定：** FillStandardLitSceneFromWorld 上的布尔参数

**原因：** Platformer2D 跳过粒子；ParticleDemo 和 Maze3D 显式打开。

**Afire 中：** `SceneSubmit.hpp` 的 enableParticles 参数

## 4. 实现走读

按顺序做这些步骤。全书都在扩展同一套小引擎；Afire 是你可以构建、运行、对照差异的参考实现。

### 本章涉及的 Afire 文件

- `src/afire/ecs/components/rendering/ParticleEmitterComponent.cpp`
- `src/afire/scene/SceneSubmit.cpp`
- `src/afire/demo/ParticleDemo.cpp`

### 步骤 1——读 CollectInstances

*按归一化年龄插值尺寸 / 颜色；压入 SceneParticleInstance。*

```cpp
// src/afire/ecs/components/rendering/ParticleEmitterComponent.cpp (lines 130–149)
void ParticleEmitterComponent::CollectInstances(Array<SceneParticleInstance>& out) const {
    if (slots.IsEmpty()) {
        return;
    }
    const std::uint32_t n = static_cast<std::uint32_t>(slots.GetSize());
    for (std::uint32_t i = 0; i < n; ++i) {
        const SimParticle& p = slots[i];
        if (!p.alive) {
            continue;
        }
        const float t = p.maxAge > 1.0e-6F ? (p.age / p.maxAge) : 1.0F;
        const float u = std::clamp(t, 0.0F, 1.0F);
        const float sz = p.size0 + (p.size1 - p.size0) * u;
        const Vector4 c = p.color0 + (p.color1 - p.color0) * u;
        SceneParticleInstance inst{};
        inst.position = p.position;
        inst.size = sz;
        inst.color = c;
        out.PushBack(inst);
    }
```

### 步骤 2——顺着提交收集循环

*清空粒子，设置摄像机基向量，遍历发射器，在 MaxParticles 处封顶。*

```cpp
// src/afire/scene/SceneSubmit.cpp (lines 373–396)
    params.particles.Clear();
    if (enableParticles) {
        params.particleCameraRight = particleCameraRight.Normalized();
        params.particleCameraUp = particleCameraUp.Normalized();
        world.ForEachActiveGameObject([&params](GameObject* o) {
            if (o == nullptr) {
                return;
            }
            if (params.particles.GetSize() >= SceneRenderParams::MaxParticles) {
                return;
            }
            const ParticleEmitterComponent* pe = o->GetComponent<ParticleEmitterComponent>();
            if (pe == nullptr || !pe->IsEmitterEnabled()) {
                return;
            }
            Array<SceneParticleInstance> chunk;
            pe->CollectInstances(chunk);
            for (std::size_t ci = 0; ci < chunk.GetSize(); ++ci) {
                if (params.particles.GetSize() >= SceneRenderParams::MaxParticles) {
                    return;
                }
                params.particles.PushBack(chunk[ci]);
            }
        });
```

### 步骤 3——读 Scene 辅助函数

*ForEachParticleEmitter：在 FillStandardLitScene 之外手工建 params 时用。*

```cpp
// include/afire/scene/Scene.hpp (lines 254–269)
    /**
     * ParticleEmitterComponent on enabled objects. Use when building SceneRenderParams::particles
     * (after GameWorld::UpdateGameObjects so simulation is current).
     */
    template<typename Fn>
    void ForEachParticleEmitter(Fn&& fn) const {
        world.ForEachActiveGameObject([&fn](GameObject* o) {
            if (o == nullptr) {
                return;
            }
            const ParticleEmitterComponent* pe = o->GetComponent<ParticleEmitterComponent>();
            if (pe == nullptr || !pe->IsEmitterEnabled()) {
                return;
            }
            fn(*pe, o->GetWorldMatrix());
        });
```

### 步骤 4——手工收集（ParticleDemo 的模式）

*算摄像机 right / up，清空粒子，ForEachParticleEmitter + CollectInstances。*

```cpp
// src/afire/demo/ParticleDemo.cpp (lines 247–261)
        const Afire::Vector3 u = Afire::Vector3::Cross(f, r).Normalized();
        params.particleCameraRight = r;
        params.particleCameraUp = u;

        params.particles.Clear();
        scene.ForEachParticleEmitter([&params](const Afire::ParticleEmitterComponent& pe,
                                                    const Afire::Matrix4& /*world*/) {
            Afire::Array<Afire::SceneParticleInstance> chunk;
            pe.CollectInstances(chunk);
            for (std::size_t ci = 0; ci < chunk.GetSize(); ++ci) {
                if (params.particles.GetSize() >= Afire::SceneRenderParams::MaxParticles) {
                    return;
                }
                params.particles.PushBack(chunk[ci]);
            }
```

### 步骤 5——通过标准提交打开

```cpp
Afire::SubmitStandardLitSceneFromWorld(
    world, context, viewProj, camPos,
    lightDir, lightColor, lightIntensity, ambient,
    /*enableParticles=*/ true,
    camRight, camUp, sceneTime);
```

### 步骤 6——记下粒子数量

提交之后记录 `params.particles.GetSize()`。它应随发射速率上升，并在 MaxParticles 处封顶。

## 5. 与引擎其余部分如何衔接

**ECS 概览**：先更新再提交。**Vulkan 粒子通道**消费 `params.particles`。**帧图**：params 必须在 RecordSceneCommandBuffer 之前设好。**粒子演示**为了讲清楚，手工建 params。

## 6. 陷阱与调试

- **OnUpdate 之前收集**——滞后一帧；永远先更新发射器。
- **忘了摄像机基向量**——FillStandardLitScene 不传 right / up 时，公告板对不齐。
- **未活动的发射器仍在收集**——检查 IsEmitterEnabled 和活动层级。
- **静默超出上限**——遍历顺序里靠后的发射器丢粒子；顺序重要时写下来。

## 7. 练习

1. 生成三个发射器，验证总数尊重 `MaxParticles`。
2. 禁用父 `GameObject`，确认它的发射器不再贡献。
3. 比较 `enableParticles` 为 true 和 false 时的粒子数。
4. 在 `OnUpdate` 之前调用 `CollectInstances`，观察一帧滞后。
5. 记录 `particleCameraRight` 的长度。提交归一化之后应约为 1.0。

## 小结

提交通过每个发射器的 CollectInstances 清空并填入 particles[]，设置公告板摄像机轴，并在 GPU 录制之前强制 MaxParticles。

---

下一章：[Vulkan 粒子通道](04-particle-pass-chi.md)。
