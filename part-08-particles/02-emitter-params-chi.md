# 发射器参数

> **跟着做的里程碑：** 火焰发射器实体生成粒子，能看见颜色淡出和向上的锥。

**你将学到：**

- 在 ParticleEmitterComponent 上配置发射速率、寿命、尺寸、颜色、重力、方向和散布。
- 说明可变帧率下 spawnDebt 的分数发射。
- 描述槽位池的生成与死亡，且不堆分配。

## 1. 我们要解决的问题

发射器没有可调参数时，永远吐出一模一样的点。美术需要**速率、寿命、颜色淡出、尺寸收缩、重力和锥形散布**，而且不用重编译着色器就能调。

跟着做：生成一个火焰风格的发射器，方向向上，起始色暖，结束色透明。

## 1b. 概念深挖——SimParticle 字段与 spawnDebt

### 槽位状态与导出的实例

每个活着的槽位存着渲染器永远看不到的、只用于模拟的字段：

```cpp
// include/afire/ecs/components/rendering/ParticleEmitterComponent.hpp (lines 60–70)
struct SimParticle {
    bool alive = false;
    Vector3 position{};
    Vector3 velocity{};
    float age = 0.0F;
    float maxAge = 1.0F;
    float size0 = 0.1F;
    float size1 = 0.05F;
    Vector4 color0{1, 1, 1, 1};
    Vector4 color1{1, 1, 1, 0};
};
```

生成时，`size0` / `size1` 和 `color0` / `color1` 从发射器参数复制（`sizeStart`、`colorStart` 等）。`CollectInstances` 按 `age / maxAge` 插值后再导出。GPU 收到的是最终尺寸和颜色，不是两端点。

### spawnDebt：任意帧率下的分数发射

```cpp
// src/afire/ecs/components/rendering/ParticleEmitterComponent.cpp (lines 108–112)
spawnDebt += emissionRate * dt;
while (spawnDebt >= 1.0F) {
    spawnDebt -= 1.0F;
    SpawnOne(origin);
}
```

30 FPS、`emissionRate = 48` 时，每帧大约积 1.6 的欠账：多数帧生成一个，每三帧生成两个。144 FPS 时每帧大约积 0.33，仍然大约每秒 48 个，没有浮点漂移。`SpawnOne` 在槽位池里找第一个死亡下标，不堆分配。

### 用 RandomUnitSphere 抖动做锥形散布

```cpp
// SpawnOne (lines 80–89)
const Vector3 basis = emissionDir;
const Vector3 jitter = RandomUnitSphere() * spreadRadians;
Vector3 dir = basis + jitter;
// ... normalize, then velocity = dir * (speedMin + Random01() * (speedMax - speedMin))
```

`spreadRadians` 缩放一个随机单位球偏移，加到发射方向上。火焰预设用 `0.55F`（大约 31° 半角）；雪用 `1.25F`，漂移更宽。

## 2. 核心概念

### 槽位池模拟

每个发射器拥有一块固定的 `Array<SimParticle>`，大小为 `maxParticles`。生成时找第一个死亡槽；每帧不堆分配。

### 发射速率欠账

`spawnDebt += emissionRate * dt` 累积分数次生成。欠账 ≥ 1 时生成一个粒子并减 1。任意帧时间下速率都平滑。

### 锥形发射

`emissionDir` 是锥轴；`spreadRadians` 缩放加到轴上的随机单位球抖动，然后归一化并赋速度。

### 寿命插值

每个 SimParticle 存起始和结束的尺寸与颜色。构建 SceneParticleInstance 时，CollectInstances 按 `age / maxAge` 插值。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 在哪里用它。

### 固定的 SimParticle 槽位

**概念：** 槽位池模拟

**决定：** 固定的 SimParticle 槽位

**原因：** 更新是 O(maxParticles)，与存活数无关；移动端和编辑器调节时内存可预测。

**Afire 中：** `ParticleEmitterComponent::slots` 私有数组

### 分数生成累加器

**概念：** 发射速率欠账

**决定：** 分数生成累加器

**原因：** 144 Hz 下每秒 48 个粒子会均匀生成，不会在帧边界上成团爆出。

**Afire 中：** OnUpdate 里的 `spawnDebt`

### 方向加散布角

**概念：** 锥形发射

**决定：** 方向加散布角

**原因：** 火向上（+Y），雪向下（-Y），魔法向四周爆开。一套 API 覆盖全部预设。

**Afire 中：** `SetEmissionDirection`、`SetSpreadAngleRadians`

### CPU 侧的颜色 / 尺寸插值

**概念：** 寿命插值

**决定：** CPU 侧的颜色 / 尺寸插值

**原因：** GPU 收到的是这一帧的最终值；着色器保持简单的圆盘加 alpha。

**Afire 中：** `CollectInstances` 里 t = age / maxAge

## 4. 实现走读

按顺序做这些步骤。全书都在扩展同一套小引擎；Afire 是你可以构建、运行、对照差异的参考实现。

### 本章涉及的 Afire 文件

- `include/afire/ecs/components/rendering/ParticleEmitterComponent.hpp`
- `src/afire/ecs/components/rendering/ParticleEmitterComponent.cpp`
- `include/afire/demo/ParticleDemoDetail.hpp`

### 步骤 1——读公开调节 API

*速率、寿命、尺寸、颜色、重力、方向、散布、速度的 setter。*

```cpp
// include/afire/ecs/components/rendering/ParticleEmitterComponent.hpp (lines 24–43)
    [[nodiscard]] bool IsEmitterEnabled() const noexcept { return enabled; }
    void SetEmitterEnabled(bool e) noexcept { enabled = e; }

    void SetMaxParticles(std::uint32_t n) noexcept;
    [[nodiscard]] std::uint32_t GetMaxParticles() const noexcept { return maxParticles; }

    /** Particles spawned per second (fractional accumulation). */
    void SetEmissionRate(float rate) noexcept { emissionRate = rate; }
    [[nodiscard]] float GetEmissionRate() const noexcept { return emissionRate; }

    void SetLifetime(float minSec, float maxSec) noexcept;
    void SetStartEndSize(float start, float end) noexcept;
    void SetStartEndColor(const Vector4& start, const Vector4& end) noexcept;
    void SetGravity(const Vector3& g) noexcept { gravity = g; }
    /** Average emission direction in world space (normalized internally). */
    void SetEmissionDirection(const Vector3& dir) noexcept;
    [[nodiscard]] const Vector3& GetEmissionDirection() const noexcept { return emissionDir; }
    /** Half-angle cone around emission direction (radians). */
    void SetSpreadAngleRadians(float rad) noexcept { spreadRadians = rad; }
    void SetSpeedRange(float minS, float maxS) noexcept;
```

### 步骤 2——研究 SpawnOne

*找死亡槽，随机寿命，锥方向，赋速度。*

```cpp
// src/afire/ecs/components/rendering/ParticleEmitterComponent.cpp (lines 66–92)
void ParticleEmitterComponent::SpawnOne(const Vector3& origin) {
    EnsureSlotCapacity();
    const std::uint32_t cap = static_cast<std::uint32_t>(slots.GetSize());
    for (std::uint32_t i = 0; i < cap; ++i) {
        if (!slots[i].alive) {
            SimParticle& p = slots[i];
            p.alive = true;
            p.position = origin;
            p.age = 0.0F;
            p.maxAge = lifeMin + Random01() * (lifeMax - lifeMin);
            p.size0 = sizeStart;
            p.size1 = sizeEnd;
            p.color0 = colorStart;
            p.color1 = colorEnd;
            const Vector3 basis = emissionDir;
            const Vector3 jitter = RandomUnitSphere() * spreadRadians;
            Vector3 dir = basis + jitter;
            if (dir.LengthSquared() < 1.0e-8F) {
                dir = basis;
            } else {
                dir = dir.Normalized();
            }
            const float sp = speedMin + Random01() * (speedMax - speedMin);
            p.velocity = dir * sp;
            break;
        }
    }
```

### 步骤 3——顺着 OnUpdate 积分

*发射欠账循环，重力积分，按年龄杀死。*

```cpp
// src/afire/ecs/components/rendering/ParticleEmitterComponent.cpp (lines 95–127)
void ParticleEmitterComponent::OnUpdate(const FrameTiming& timing, GameObject& owner, IEngineContext&) {
    if (!enabled) {
        return;
    }
    const float dt = timing.deltaTimeSeconds;
    if (dt <= 0.0F) {
        return;
    }

    EnsureSlotCapacity();
    const Matrix4 wm = owner.GetWorldMatrix();
    const Vector3 origin{wm.m[12], wm.m[13], wm.m[14]};

    spawnDebt += emissionRate * dt;
    while (spawnDebt >= 1.0F) {
        spawnDebt -= 1.0F;
        SpawnOne(origin);
    }

    const std::uint32_t cap = static_cast<std::uint32_t>(slots.GetSize());
    for (std::uint32_t i = 0; i < cap; ++i) {
        SimParticle& p = slots[i];
        if (!p.alive) {
            continue;
        }
        p.age += dt;
        if (p.age >= p.maxAge) {
            p.alive = false;
            continue;
        }
        p.velocity += gravity * dt;
        p.position += p.velocity * dt;
    }
```

### 步骤 4——把发射器挂到实体上

```cpp
GameObject* fx = world.CreateGameObject();
fx->AddComponent<TransformComponent>()->SetTranslation({0, 0.2F, 0});
ParticleEmitterComponent* pe = fx->AddComponent<ParticleEmitterComponent>();
pe->SetEmissionRate(80.0F);
pe->SetLifetime(0.4F, 1.2F);
pe->SetStartEndColor({1, 0.6F, 0.1F, 1}, {0.8F, 0.05F, 0, 0});
```

### 步骤 5——套用演示预设

*火焰预设：速率、重力、散布调成向上爆发。*

```cpp
// include/afire/demo/ParticleDemoDetail.hpp (lines 12–25)
inline void ApplyParticlePreset(const int presetIndex, ParticleEmitterComponent& pe) {
    pe.SetEmitterEnabled(true);
    switch (presetIndex) {
    case 0:
        pe.SetMaxParticles(800);
        pe.SetEmissionRate(110.0F);
        pe.SetLifetime(0.22F, 0.55F);
        pe.SetStartEndSize(0.24F, 0.03F);
        pe.SetStartEndColor(Vector4{1.0F, 0.55F, 0.12F, 1.0F}, Vector4{0.85F, 0.05F, 0.0F, 0.0F});
        pe.SetGravity({0.0F, 0.35F, 0.0F});
        pe.SetEmissionDirection({0.0F, 1.0F, 0.0F});
        pe.SetSpreadAngleRadians(0.55F);
        pe.SetSpeedRange(1.6F, 4.2F);
        break;
```

### 步骤 6——验证原点跟着变换走

在编辑器里移动实体。发射原点必须跟踪 `owner.GetWorldMatrix()` 的世界平移。

## 5. 与引擎其余部分如何衔接

**TransformComponent** 提供生成用的世界原点。**收集粒子**在 OnUpdate 之后读取活着的槽位。**粒子演示**把滑条绑到同一组 setter。**性能与池化**回头看槽位数和速率。

## 6. 陷阱与调试

- **SetMaxParticles 会清空槽位**——调整池大小会立刻杀死所有活粒子。
- **spreadRadians 太大**——方向抖动压过轴；发射变成一个球。
- **lifeMax < lifeMin**——SetLifetime 会把 max 夹到 min；两个参数都要核对。
- **缺少 TransformComponent**——原点仍会读矩阵平移，但实体可能不在你以为的位置。

## 7. 练习

1. 调雪：负重力、宽散布、慢速度，和火焰预设对比。
2. 每帧数活着的槽，记下存活粒子数。
3. 把 `emissionRate` 设为 0，确认池只靠寿命排空。
4. 设 `lifeMin == lifeMax`，验证每个粒子寿命一致。
5. 在 144 Hz 和 30 Hz 下各走三帧，跟踪 `spawnDebt`。

## 小结

ParticleEmitterComponent 用固定槽位模拟，带分数生成欠账、锥形速度、重力积分，以及寿命上的 CPU 侧尺寸 / 颜色插值。

---

下一章：[收集粒子](03-collect-particles-chi.md)。
