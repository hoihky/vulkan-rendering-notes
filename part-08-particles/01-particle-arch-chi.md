# 粒子架构

> **跟着做的里程碑：** 架构图：发射器 → CollectInstances → `particles[]` → `VulkanParticlePass`。

**你将学到：**

- 把 CPU 上的粒子模拟和 GPU 上的公告板绘制分开。
- 说明 `SceneParticleInstance` 的字段，以及速度为什么不进快照。
- 把 `VulkanParticlePass` 放在 HDR 子通道里、受光场景通道之后。

## 1. 我们要解决的问题

火、火花、雪和命中效果需要成百上千个**短命四边形**，并且面向摄像机。把每一个都当成带材质推送常量的完整网格绘制，会浪费 CPU、让排序变复杂，还会把 `SceneDrawItem` 数组撑大。

专用的**粒子管线**在 CPU 上模拟，压成紧凑的实例数组，再在一次通道里用加法混合画出来。跟着做：顺着 Spark 的路径，从 `ParticleEmitterComponent` 经 `SceneRenderParams::particles` 到 `VulkanParticlePass::Record`。

### 什么是粒子？（入门）

**粒子**是由许多小**公告板**（始终面向摄像机的四边形）组成的廉价视觉效果：

- 火焰火花、烟团、雨、雪、魔法拖尾、血溅。

每个粒子通常有：

- 三维空间里的位置
- 颜色（常带 alpha 淡出）
- 尺寸
- 寿命（生成 → 变老 → 死亡）

你**不会**为每一颗火花导入一个 glTF 模型。在 CPU 上模拟几百个轻量结构体，再在**一次** GPU 通道里把它们画成带纹理的四边形。

```text
Analogy: particles = confetti pieces
         mesh drawing = cardboard cutout shapes
```

### 为什么要单独的粒子通道

把 500 个粒子画成 500 个 `SceneDrawItem` 网格绘制会：

- 撑大提交和排序
- 不必要地重绑管线状态
- 浪费推送常量带宽

Spark 改为：

1. `ParticleEmitterComponent::OnUpdate`——在 CPU 上生成、移动、杀死粒子。
2. 提交把活着的粒子复制进 `SceneRenderParams::particles[]`。
3. `VulkanParticlePass::Record`——每个粒子展开成 6 个顶点（两个三角形），一次 `vkCmdDraw`。
4. 加法混合进 **HDR 缓冲**（亮火花会累加）。

粒子在 HDR 通道里跑在不透明场景几何**之后**，所以它们对世界做深度测试，但辉光叠在上面。

## 1b. 概念深挖——Spark 粒子管线从头到尾

### 正式代码里的三层分离

Spark 把模拟、快照和 GPU 绘制放在三种不同的类型里：

```cpp
// include/spark/ecs/components/rendering/ParticleEmitterComponent.hpp
class ParticleEmitterComponent final : public GameComponent {
    void OnUpdate(...) override;  // CPU sim: spawn, integrate, kill
    void CollectInstances(Array<SceneParticleInstance>& out) const;
private:
    struct SimParticle { bool alive; Vector3 position; Vector3 velocity; /* ... */ };
    Array<SimParticle> slots{};
};
```

```cpp
// include/spark/engine/SceneRenderParams.hpp (lines 89–94, 456–461)
struct SceneParticleInstance {
    Vector3 position{};
    float size = 0.1F;
    Vector4 color{1.0F, 1.0F, 1.0F, 1.0F};
};
Array<SceneParticleInstance> particles;
Vector3 particleCameraRight{1.0F, 0.0F, 0.0F};
Vector3 particleCameraUp{0.0F, 1.0F, 0.0F};
```

```cpp
// include/spark/render/sprites2d/VulkanParticlePass.hpp
void Record(VkCommandBuffer, std::uint32_t frameIndex, VkExtent2D extent,
            const SceneRenderParams& scene, bool sceneParamsValid) const;
```

模拟从不碰 Vulkan。提交每帧复制一次扁平数组。Record 展开四边形，加法画进 HDR 子通道。

### 速度为什么留在快照外面

`SimParticle` 带着 `velocity` 做积分，但 `SceneParticleInstance` 只导出 `{ position, size, color }`。尺寸和颜色在 `CollectInstances` 里已经按年龄插值过。GPU 公告板通道用不到速度；快照小一点，上传字节更少，粒子着色器也不需要推送常量。

## 2. 核心概念

### 模拟与渲染分开

Spark 在 `ParticleEmitterComponent::OnUpdate` 里于 CPU 上模拟粒子。渲染从不读活的 ECS 状态。提交每帧把扁平的 `Array<SceneParticleInstance>` 复制进 `SceneRenderParams`，对 GPU 槽位来说是不可变的。

```text
┌─────────────────────┐     OnUpdate      ┌──────────────────┐
│ ParticleEmitter     │ ────────────────► │ SimParticle[]    │
│ + Transform         │                   │ (velocity, age)  │
└─────────────────────┘                   └────────┬─────────┘
                                                   │ CollectInstances
                                                   ▼
┌─────────────────────┐   particles[]     ┌──────────────────┐
│ SceneRenderParams   │ ◄──────────────── │ Submit / Demo    │
└─────────┬───────────┘                   └──────────────────┘
          │ Record
          ▼
┌─────────────────────┐
│ VulkanParticlePass  │  → HDR color + depth read
└─────────────────────┘
```

### SceneParticleInstance 记录

每个活着的粒子变成 `{ position, size, color }`：没有速度，没有网格槽，没有纹理层。尺寸和颜色在 CPU 上**已经按年龄插值**；GPU 只做公告板，并套上径向 alpha。

| 字段 | CPU 来源 | GPU 用途 |
|-------|------------|-----------|
| `position` | 积分后的世界位置 | 公告板中心 |
| `size` | 在 `size0` 与 `size1` 之间插值 | 四边形半边长 |
| `color` | 在 `color0` 与 `color1` 之间插值 | 顶点色 × 圆盘 alpha |

### 面向摄像机的公告板

四边形角点在顶点着色器里用场景参数的 `particleCameraRight` 和 `particleCameraUp` 重建。CPU 只存世界中心。一帧一套摄像机基向量，所有粒子共用。

### 加法 HDR 通道

粒子画进和受光场景通道相同的 HDR 颜色附件，位于不透明网格和精灵之后，用 `SRC_ALPHA` / `ONE` 加法混合做火和辉光。色调映射（第 10 部分）稍后压缩累加的能量。

### 为什么不用 scene.frag？

粒子完全跳过受光网格管线：没有 BRDF，没有纹理，没有蒙皮，也不会把推送常量撑大。单独的 `particle.vert` / `particle.frag` 让 `scene.frag` 还能维护。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 在哪里用它。

### ParticleEmitterComponent 拥有模拟

**概念：** 模拟与渲染分开

**决定：** `GameObject` 上的 `ComponentKind::ParticleEmitter`

**原因：** 玩法把发射器挂到实体上；渲染器保持无关。模式和 `MeshComponent` → 提交一样。

**Spark 中：** `include/spark/ecs/components/rendering/ParticleEmitterComponent.hpp`

### 最小快照结构

**概念：** `SceneParticleInstance` 记录

**决定：** 快照上只有三个字段

**原因：** 在 `CollectInstances` 期间于 CPU 上插值尺寸和颜色；GPU 只做公告板和柔边圆盘 alpha。

**Spark 中：** `SceneRenderParams.hpp` 里的 `SceneParticleInstance`

### 基向量放在 SceneRenderParams

**概念：** 面向摄像机的公告板

**决定：** 每帧的 `particleCameraRight`、`particleCameraUp`

**原因：** 一套归一化基向量给所有粒子共用，不必每个实例存旋转。

**Spark 中：** 在提交或演示里从活动摄像机填入

### 专用的 VulkanParticlePass

**概念：** 加法 HDR 通道

**决定：** 单独的管线、混合和顶点布局

**原因：** `scene.frag` 和不透明通道的录制循环里不必写特例。

**Spark 中：** `include/spark/render/sprites2d/VulkanParticlePass.hpp`

## 4. 实现走读

### 本章涉及的 Spark 文件

- `include/spark/ecs/components/rendering/ParticleEmitterComponent.hpp`
- `include/spark/engine/SceneRenderParams.hpp`
- `include/spark/render/sprites2d/VulkanParticlePass.hpp`

### 步骤 1——读数据流图

```text
GameObject + TransformComponent + ParticleEmitterComponent
  → OnUpdate (spawn, integrate, kill)
  → CollectInstances → SceneRenderParams.particles[]
  → VulkanParticlePass::Record → HDR framebuffer
```

### 步骤 2——查看 SceneParticleInstance

```cpp
// include/spark/engine/SceneRenderParams.hpp
/** One billboard particle instance (CPU sim → Vulkan particle pass). */
struct SceneParticleInstance {
    Vector3 position{};
    float size = 0.1F;
    Vector4 color{1.0F, 1.0F, 1.0F, 1.0F};
};
```

### 步骤 3——读发射器组件头文件

```cpp
// include/spark/ecs/components/rendering/ParticleEmitterComponent.hpp
/**
 * CPU particle emitter: spawns, simulates, and exposes instances for SceneRenderParams::particles.
 * Expects a TransformComponent on the same GameObject (emission origin = world translation).
 */
class ParticleEmitterComponent final : public GameComponent {
public:
    static constexpr ComponentKind TypeKind = ComponentKind::ParticleEmitter;
    void OnUpdate(const FrameTiming& timing, GameObject& owner, IEngineContext& context) override;
    void CollectInstances(Array<SceneParticleInstance>& out) const;
```

### 步骤 4——在场景参数里找到粒子数组

```cpp
// include/spark/engine/SceneRenderParams.hpp
    /** Billboard particles (additive pass). Filled from ParticleEmitterComponent. */
    static constexpr std::uint32_t MaxParticles = 8192;
    Array<SceneParticleInstance> particles;
    /** Camera-facing billboard axes in world space (normalized). */
    Vector3 particleCameraRight{1.0F, 0.0F, 0.0F};
    Vector3 particleCameraUp{0.0F, 1.0F, 0.0F};
```

### 步骤 5——草拟你的引擎边界

确认玩法 `.cpp` 不包含 `<vulkan/vulkan.h>`。粒子走和第七部分网格绘制一样的路径：ECS → 快照 → GPU。

### 步骤 6——里程碑：纸上的架构

画三个盒子：发射器（CPU 模拟）、提交（压平）、粒子通道（GPU 公告板）。标出穿过每道边界的结构体。

## 5. 与引擎其余部分如何衔接

**第五部分**的摄像机提供公告板的 right / up。**第七部分**的场景不透明通道写入粒子要读的深度。**ECS**（第六部分）把发射器组合到 `GameObject` 上。**帧图**（第 7 章）把这个通道排在精灵之后。**粒子演示**把四个预设发射器从头接到尾。

## 6. 陷阱与调试

- **在 Record 里做模拟**——把 GPU 线程绑到玩法上；永远在提交之前的 `OnUpdate` 里更新。
- **每个粒子存一个网格**——绘制项会有几千个；改用实例化公告板。
- **跳过摄像机基向量**——right / up 为零或过期时，公告板会塌成线。
- **把粒子和网格提交混在一起**——粒子不是 `SceneDrawItem`；不要推进 `draws[]`。

## 7. 练习

1. 列出 `SceneParticleInstance` 的三个字段，以及绘制时各自的含义。
2. 对照粒子数据流和 `MeshComponent` → `SceneDrawItem` 的数据流。
3. 草图标出 `MaxParticles` 上限在提交和 Record 里分别在哪里强制。
4. 数一数有粒子和没有粒子的一帧各涉及几条 Vulkan 管线。
5. 解释速度为什么不在快照结构里。

## 小结

粒子在 `ParticleEmitterComponent` 里模拟，提交时压成 `SceneParticleInstance` 数组，再由 `VulkanParticlePass` 在 HDR 子通道里画成面向摄像机的加法公告板。

---

下一章：[发射器参数](02-emitter-params-chi.md)。
