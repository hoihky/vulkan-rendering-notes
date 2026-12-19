# GPU 粒子路线图

> **跟着做的里程碑：** 写下路线图：先做 SSBO 上传里程碑，再做计算模拟加间接绘制。

**你将学到：**

- 对照 Afire 的 CPU 槽位模拟和 GPU 计算模拟架构。
- 说明间接绘制和程序化顶点着色器如何取代 `scratchVertices` 展开。
- 规划从现有 `ParticleEmitterComponent` 逐步迁移，而不弄坏演示。

## 1. 我们要解决的问题

CPU 粒子在中端硬件上、可接受帧时间内，大约只能到几千个。要出货的作品需要 **GPU 模拟、间接绘制，以及纹理翻页**。趁第八部分的 CPU 路径仍是学习基线，现在就把迁移计划写下来。

跟着做：从当前 Afire 代码出发，写一份两段里程碑的路线图，走到 GPU 驱动的粒子。

## 1b. 概念深挖——CPU 路径今天在做什么

### 当前瓶颈：CPU 上展开 scratchVertices

```cpp
// VulkanParticlePass::Record — every frame, every particle, six verts
scratchVertices.Clear();
for (std::size_t pi = 0; pi < nPart; ++pi) {
    for (int t = 0; t < 6; ++t) {
        scratchVertices.PushBack(/* 10 floats per corner */);
    }
}
std::memcpy(vertexMapped, scratchVertices.GetData(), vbBytes);
vkCmdDraw(commandBuffer, vertCount, 1, 0, 0);
```

8192 个粒子大约是 4.9 万个顶点，每帧在 CPU 上重建。GPU 模拟会把 `{pos, vel, age, ...}` 放进 SSBO，让顶点着色器（或一次计算预通道）程序化地发出角点，内层展开循环就消失了。

### 现有代码里的迁移锚点

| 当前挂钩 | GPU 替代 |
|--------------|-----------------|
| `ParticleEmitterComponent::OnUpdate` | 计算分发：积分 SSBO |
| `CollectInstances` | GPU 压实 → 间接绘制计数 |
| `scratchVertices` + `vkCmdDraw` | 带存活数的 `vkCmdDrawIndirect` |
| `ParticleUniformGpu` | 同一块 UBO——摄像机基向量不变 |

过渡期保留 `SceneParticleInstance` 和 `CollectInstances`，CPU 演示继续能跑，GPU 路径用功能开关隔开。

### ParticleEmitterComponent 的 API 保持稳定

演示和脚本调用 `SetEmissionRate`、`SetLifetime` 等。GPU 后端每帧把这些常数读进一小块 UBO / SSBO 头；玩法代码不用改。只有内部 `OnUpdate` 的函数体从槽位循环换成一次分发。

## 2. 核心概念

### GPU 模拟

把积分、生成、死亡挪到写入 SSBO 的计算着色器。CPU 每帧只设一次发射器常数。粒子数可以到 10 万以上，瓶颈从 CPU 槽位循环变成 GPU 上的 ALU。

### 间接绘制

计算阶段把存活数追加进 `VkDrawIndirectCommand` 缓冲。GPU 剔除死亡粒子，CPU 不用再走 `CollectInstances`。每帧也不用为粒子数量做 CPU–GPU 同步。

### 程序化顶点着色器

一次绘制，用 `gl_VertexIndex` 展开四边形，或用 `gl_InstanceIndex` 索引 SSBO。`Record` 里的 `scratchVertices` 循环和主机 `memcpy` 都去掉。第 5 章的公告板数学直接搬进读 SSBO 的顶点着色器。

### 纹理表动画

给 `SceneParticleInstance`（或 GPU 结构）加上 `frameIndex` / `uvOffset`，从 `sceneTextures` 采样翻页图。火花和烟雾复用第七部分的纹理数组。

### 迁移策略

| 里程碑 | CPU | GPU | 风险 |
|-----------|-----|-----|------|
| **0（今天）** | 模拟 + 收集 + 展开 | 绘制公告板 | 基线 |
| **1** | 模拟 + 收集 | SSBO 上传，顶点着色器展开四边形 | 低——去掉 memcpy |
| **2** | 只留发射器常数 | 计算模拟 + 间接绘制 | 中——确定性 |

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 在哪里用它。

### 图形之前的计算通道

**概念：** GPU 模拟

**决定：** HDR 子通道之前的 `ParticleComputePass`

**原因：** 粒子数量可以放大；CPU 路径继续当教学基线。

**Afire 中：** 将来加到 `VulkanRenderer`

### vkCmdDrawIndirect

**概念：** 间接绘制

**决定：** 存活数来自 GPU 原子操作

**原因：** 每帧不必把粒子数量读回 CPU。

**Afire 中：** 将来：计算阶段写出的间接缓冲

### SSBO 里的 SceneParticleInstance[]

**概念：** 程序化顶点着色器

**决定：** Record 绑定缓冲一次；顶点着色器按实例读取

**原因：** 丢掉 `scratchVertices` 和主机顶点缓冲 `memcpy`。

**Afire 中：** `VulkanParticlePass::Record` 的演进

### 可选地扩展快照结构

**概念：** 纹理表动画

**决定：** 加字段，但不弄坏 CPU 路径

**原因：** `frameIndex >= 0` 时，片元像精灵一样采样 `sceneTextures`。

**Afire 中：** 扩展 `SceneParticleInstance`

## 4. 实现走读

### 本章涉及的 Afire 文件

- `src/afire/render/sprites2d/VulkanParticlePass.cpp`
- `include/afire/ecs/components/rendering/ParticleEmitterComponent.hpp`
- `include/afire/engine/SceneRenderParams.hpp`

### 步骤 1——盘点当前 CPU 热点

列出来：`OnUpdate` 槽位循环、`CollectInstances` 插值、`Record` 的 `scratchVertices` 展开、顶点缓冲 `memcpy`。

### 步骤 2——草拟 GPU 管线

```text
Emitter constants UBO → Compute (spawn/sim) → Barrier → Graphics (procedural billboard VS)
→ Same additive blend/depth as today
```

### 步骤 3——标出仍留在 CPU 的部分

玩法仍通过 `TransformComponent` 拥有发射器位置；只有模拟挪到 GPU。`enableParticles` 开关和摄像机基向量仍在快照上。

### 步骤 4——对照 Afire 的精灵 SSBO 路径

看 2D 精灵通道如何批绘制。粒子 GPU 路线图可以照搬描述符模式和纹理数组绑定。

### 步骤 5——迁移里程碑 1

把 `CollectInstances` 的数据放进 SSBO，先不做计算。CPU 填 SSBO，顶点着色器用 `gl_InstanceIndex` 展开四边形。对照 ParticleDemo 验证一致。

### 步骤 6——迁移里程碑 2

加上计算生成与死亡。CPU 只设 `emissionRate`；间接绘制计数来自 GPU。相对里程碑 1 做剖析。

## 5. 与引擎其余部分如何衔接

**性能与池化**指出 CPU / `memcpy` 的上限，这是迁到 GPU 的动机。**粒子着色器**的公告板数学搬进程序化顶点着色器。第七部分的**场景纹理数组**让片元能采样翻页图。**帧图**在现有粒子图形录制之前加上计算通道。

## 6. 陷阱与调试

- **一次性大重写**——先出货 SSBO 上传，再上计算。
- **GPU 模拟不确定**——回放和网络同步需要固定种子，或由 CPU 做权威。
- **弄坏 `SceneParticleInstance`**——加可选字段；CPU 路径对齐之前先留着。
- **忽视移动端计算限制**——在目标硬件上测线程组大小和 SSBO 大小。

## 7. 练习

1. 为带 `age` 和 `frameIndex` 的 GPU `SceneParticleInstance` 写出结构布局。
2. 估算带宽：今天的 CPU `memcpy`，对比 5 万粒子的 SSBO 上传。
3. 列出哪些 ParticleDemo 预设最受益于 GPU 模拟（暴风雪对比单次爆发）。
4. 画出插入计算通道后的帧图，标出屏障。
5. 指出里程碑 2 里哪些 `VulkanParticlePass` 资源会作废。

## 小结

GPU 路线图是：计算模拟 + SSBO + 程序化顶点着色器 + 间接绘制。Afire 的 CPU 发射器仍是教学路径。分两个里程碑迁移，不弄坏现有演示。

---

继续阅读 [第 9 部分——阴影](../part-09-shadows/index-chi.md)。
