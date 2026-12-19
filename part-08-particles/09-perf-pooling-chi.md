# 性能与池化

> **跟着做的里程碑：** 写下一份粒子预算：最大存活数、每帧字节，以及加压设置下的帧率。

**你将学到：**

- 说明 `SimParticle` 槽位池如何复用生成，而不再分配内存。
- 按粒子数量估算每帧上传的顶点字节。
- 调节 `maxParticles` 和发射速率，让 CPU 与 GPU 都留在预算内。

## 1. 我们要解决的问题

粒子数量没有上限时，帧时间会崩掉：成千上万次生成会堆分配，`memcpy` 膨胀，加法叠画把填充率打满。带大量特效的场景出货之前，需要**池化、上限，以及剖析纪律**。

跟着做：把 `ParticleDemo` 开到最高设置做剖析，对照 `MaxParticles` 和顶点缓冲大小记下余量。

## 1b. 概念深挖——预算常数与池机制

### Afire 里的硬上限

```cpp
// include/afire/engine/SceneRenderParams.hpp
static constexpr std::uint32_t MaxParticles = 8192;

// VulkanParticlePass.cpp
constexpr VkDeviceSize kParticleVertexBytes = 10 * 1024 * 1024;
constexpr std::uint32_t kParticleFloatsPerVertex = 10;
```

提交在 8192 处停止收集。`Record` 还会再夹到 `vertexCapacityBytes / (40 * 4)`，大约 65536 个顶点 / 6 ≈ 10922 个粒子。实践里取两者中更小的那个，也就是 8192。

### 每帧上传开销估算

```text
bytes/frame = particleCount × 6 verts × 10 floats × 4 bytes
8192 particles → 8192 × 240 = ~1.97 MB memcpy per frame
```

CPU 开销随存活数线性增长：`OnUpdate` 对每个发射器以 O(maxParticles) 走完全部槽位，`CollectInstances` 走存活槽，`Record` 展开并 `memcpy`。四个发射器都开到最高再出货大量特效场景之前，先做剖析。

### SetMaxParticles 会清空池

```cpp
// ParticleEmitterComponent.cpp (lines 16–19)
void ParticleEmitterComponent::SetMaxParticles(std::uint32_t n) noexcept {
    maxParticles = std::max(1u, n);
    slots.Clear();  // all particles die on resize — no stale alive flags
}
```

调整大小按设计就是破坏性的。玩法代码应在加载时设一次 `maxParticles`，不要每帧改。

## 2. 核心概念

### 槽位池与分配

`SimParticle` 槽位按每个发射器的 `maxParticles` 预分配。`SpawnOne` 找第一个死亡下标，不用 `new` / `delete`。`SetMaxParticles` 清空并重设池大小。

```text
SpawnOne: for i in 0..cap: if !slots[i].alive → reuse
OnUpdate: integrate all alive slots O(cap) per emitter
```

### 全局上限的账

| 限制 | 数值 | 在哪里强制 |
|-------|-------|----------------|
| `SceneRenderParams::MaxParticles` | 8192 | 提交收集循环 |
| 顶点缓冲容量 | 约 10 MB，主机可见 | `VulkanParticlePass::Record` 夹取 |
| 每个发射器的 `maxParticles` | 美术调节 | `SpawnOne` 不能超出池 |

`memcpy` 上界：`8192 × 6 verts × 10 floats × 4 bytes ≈ 1.9 MB` 每帧。发射器数量要按这笔预算来配。

### 主机可见的取舍

Afire 映射一块主机一致的顶点缓冲，每帧把展开后的四边形 `memcpy` 进去。教学上简单，但展开绑在录制线程上。正式产品可以改成 `DEVICE_LOCAL` 加暂存环形缓冲。

### 叠画与填充率

加法叠在一起的四边形会烧填充率。密集效果可以降低 `maxParticles`、缩短寿命，或减小 `sizeEnd`。ParticleDemo 里四个发射器满速跑时，剖析 GPU 时间。

### 提交遍历顺序

全局上限打满后，`ForEachActiveGameObject` 里靠后的发射器会丢掉尾部粒子。多个高数量发射器抢额度时，把顺序写清楚。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 在哪里用它。

### 固定的 `Array<SimParticle>`

**概念：** 槽位池与分配

**决定：** 每个发射器一块预分配数组

**原因：** 最坏情况的 CPU 和内存可预测；死亡槽位是 O(1) 复用。

**Afire 中：** `EnsureSlotCapacity` + `SpawnOne`

### 提交与 Record 两处的 MaxParticles

**概念：** 全局上限的账

**决定：** 在两道边界上做硬上限

**原因：** 过载时体面失败：丢掉尾部粒子，而不是校验错误或缓冲越界。

**Afire 中：** `SceneRenderParams::MaxParticles`，`Record` 夹取

### 10 MB 映射顶点缓冲

**概念：** 主机可见的取舍

**决定：** `kParticleVertexBytes` 主机一致分配

**原因：** 教学规模合适；GPU 路线图会迁到 SSBO 加程序化顶点着色器。

**Afire 中：** `VulkanParticlePass::CreateGpuResources`

### 用预设在美术侧设限

**概念：** 叠画与填充率

**决定：** `ApplyParticlePreset` 按效果调节速率和上限

**原因：** 出货版本里，设计在预设表上调，不改 C++。

**Afire 中：** `ParticleDemoDetail.hpp`

## 4. 实现走读

### 本章涉及的 Afire 文件

- `src/afire/ecs/components/rendering/ParticleEmitterComponent.cpp`
- `src/afire/render/sprites2d/VulkanParticlePass.cpp`
- `include/afire/engine/SceneRenderParams.hpp`

### 步骤 1——剖析存活槽占用

```cpp
std::uint32_t live = 0;
for (const auto& s : slots) { if (s.alive) ++live; }
```

把存活数和 `maxParticles` 比一比，给爆发效果留余量。

### 步骤 2——估算每帧顶点字节

```cpp
const std::size_t n = params.particles.GetSize();
const std::size_t bytes = n * 6 * 10 * sizeof(float);
```

在峰值打日志，和 `vertexCapacityBytes` 比较。

### 步骤 3——读 Record 的夹取

```cpp
// src/afire/render/sprites2d/VulkanParticlePass.cpp
    const std::size_t maxByBuffer =
            static_cast<std::size_t>(vertexCapacityBytes / (sizeof(float) * kParticleFloatsPerVertex)) / 4U;
    std::size_t nPart = scene.particles.GetSize();
    if (nPart > static_cast<std::size_t>(SceneRenderParams::MaxParticles)) {
        nPart = static_cast<std::size_t>(SceneRenderParams::MaxParticles);
    }
    if (nPart > maxByBuffer) {
        nPart = maxByBuffer;
    }
```

### 步骤 4——压力测试

把 ParticleDemo 四个预设的发射都开到最大，观察帧率和上限行为。

### 步骤 5——降低开销

把烟雾预设的 `maxParticles` 和 `emissionRate` 减半，量帧时间差。

### 步骤 6——池化清单

(1) 槽位不在堆上，(2) 强制全局上限，(3) 顶点缓冲容量夹取，(4) 禁用时不做模拟，(5) `CollectInstances` 尽早跳过死亡槽。

## 5. 与引擎其余部分如何衔接

**发射器参数**里的 `maxParticles` 决定池大小。**收集粒子**强制全局上限。**Vulkan 粒子通道**按缓冲字节夹取。**GPU 粒子路线图**把模拟和上传的热点挪到 GPU。

## 6. 陷阱与调试

- **maxParticles 远大于实际存活需求**——`OnUpdate` 里空转槽位。
- **许多发射器各自设成 8192**——全局上限按遍历顺序饿死后面的发射器。
- **sizeEnd 过大**——很少的粒子也能铺满屏幕，变成填充受限。
- **对已禁用的发射器调用 CollectInstances**——提交本来就会跳过；检查 `IsEmitterEnabled`。

## 7. 练习

1. 画出帧时间相对 `particles.GetSize()` 的曲线。
2. 从 10 MB 顶点缓冲算出理论上限（每顶点 10 个 float × 每个粒子 6 个顶点）。
3. 列出三个不改代码就能降低叠画的美术旋钮。
4. 全局上限打满时，记下哪个发射器先丢粒子。
5. 在 4000 个粒子时，比较 `OnUpdate` 和 `Record` 里 scratch 展开的 CPU 时间。

## 小结

Afire 池化 `SimParticle` 槽位，在 `MaxParticles` 处封顶，再按顶点缓冲大小夹住 GPU 上传。用发射速率和尺寸控制 CPU `memcpy` 和填充率。

---

下一章：[GPU 粒子路线图](10-gpu-particles-roadmap-chi.md)。
