# 帧图顺序

> **跟着做的里程碑：** 帧图上正确标出粒子槽位。

**你将学到：**

- 把 `VulkanParticlePass::Record` 放在 HDR 子通道内部、精灵之后。
- 说明粒子为什么共用场景深度缓冲。
- 顺着 HDR 之后的色调映射，看它和粒子贡献的相对关系。

## 1. 我们要解决的问题

通道顺序不是装饰。粒子画在不透明网格**之前**，深度就被忽略；画在色调映射**之后**，HDR 辉光就丢了。必须把 `particlePass.Record` 插进帧图的正确位置。

跟着做：读 `RecordSceneCommandBuffer`，在你的引擎图上标出通道顺序。

## 1b. 概念深挖——RecordSceneCommandBuffer 的顺序

### 粒子是 HDR 子通道里的最后一项

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 320–365, simplified)
sceneOpaquePass.Record(commandBuffer, opaqueCtx);       // sky + opaque meshes
// optional transparent resume pass
composite2DPass.Record(... tilemapPass, spritePass ...); // 2D layers
particlePass.Record(commandBuffer, frameIndex, extent, pendingScene, sceneParamsValid);
vkCmdEndRenderPass(commandBuffer);
hdrTonemapPass.TransitionColorToShaderRead(...);         // tonemap AFTER particles
```

粒子在渲染通道结束**之前**贡献到 HDR。色调映射、SSAO 和呈现用的是已经包含加法辉光的合成 HDR 颜色。

### 与不透明通道共用深度

HDR 子通道绑定的是为场景不透明绘制创建的同一块深度附件。粒子 `depthTestEnable = true`、`depthWriteEnable = false`，所以它们读网格写入的深度，但留给后面子通道内容的缓冲不变。

### 阴影通道和粒子无关

```cpp
// RecordSceneCommandBuffer (line 229) — runs BEFORE HDR begins
RecordShadowMapPass(commandBuffer, frameIndex);
```

粒子不投射也不接收阴影（`SceneDrawItem::shadowFlags` 从不作用到粒子通道）。特效辉光纯粹是自发光 / 加法。火和魔法效果故意这么做。

## 2. 核心概念

### HDR 子通道顺序

在同一条 HDR 渲染通道里：天空 → 不透明网格 → 透明网格 → 瓦片图 / 精灵 → **粒子** → 结束。

### 共用深度缓冲

粒子读的是不透明场景绘制写入的同一块深度附件，没有单独的粒子深度目标。

### 子通道之后的色调映射

`vkCmdEndRenderPass` 之后，HDR 颜色转到着色器可读，供 SSAO / 色调映射使用。粒子已经贡献进 HDR 颜色。

### 渲染器所有权

`VulkanRenderer` 拥有 `particlePass`，和 `sceneOpaquePass`、`spritePass`、`hdrTonemapPass` 并列。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 在哪里用它。

### 粒子在精灵之后

**概念：** HDR 子通道顺序

**决定：** 粒子在精灵之后

**原因：** 加法辉光应叠在 alpha 混合的精灵上面；不透明世界已经写好深度。

**Afire 中：** `VulkanRenderer.cpp` 的 Record 顺序

### 与场景通道同一帧缓冲

**概念：** 共用深度缓冲

**决定：** 与场景通道同一帧缓冲

**原因：** 不必再搭一条渲染通道；粒子搭 HDR 帧缓冲的深度附件。

**Afire 中：** `hdrTonemapPass.Flight(frameIndex).framebuffer`

### 先 EndRenderPass 再色调映射

**概念：** 子通道之后的色调映射

**决定：** 先 EndRenderPass 再色调映射

**原因：** 粒子和场景光照一起留在线性 HDR 空间，曝光之前。

**Afire 中：** `EndRenderPass` 之后的 `hdrTonemapPass.RecordTonemap`

### particlePass 成员

**概念：** 渲染器所有权

**决定：** particlePass 成员

**原因：** 初始化时 `CreateGpuResources`；HDR 渲染通道已知后再 `CreateGraphicsPipeline`；拆卸时销毁。

**Afire 中：** `VulkanRenderer.hpp` 的 `particlePass` 字段

## 4. 实现走读

按顺序做这些步骤。全书都在扩展同一套小引擎；Afire 是你可以构建、运行、对照差异的参考实现。

### 本章涉及的 Afire 文件

- `include/afire/render/core/VulkanRenderer.hpp`
- `src/afire/render/core/VulkanRenderer.cpp`

### 步骤 1——在渲染器里找到 particlePass

*注释里把 particlePass 列在帧通道之中。*

```cpp
// include/afire/render/core/VulkanRenderer.hpp (lines 62–62)
 * `VulkanHdrTonemapPass`, `VulkanScreenSpaceEffectsPass` (SSAO), `VulkanParticlePass`,
```

*particlePass 成员。*

```cpp
// include/afire/render/core/VulkanRenderer.hpp (lines 135–135)
    VulkanParticlePass particlePass;
```

### 步骤 2——初始化并创建管线

*渲染器初始化时 CreateGpuResources。*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 621–621)
    particlePass.CreateGpuResources(physicalDevice(), device(), VulkanFrameSync::kMaxFramesInFlight, shaderLoader);
```

*CreateGraphicsPipeline 绑到 HDR 渲染通道。*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 125–125)
    particlePass.CreateGraphicsPipeline(device(), hdrTonemapPass.HdrRenderPass());
```

### 步骤 3——HDR 子通道内部的录制顺序

*不透明 → 瓦片图 / 精灵合成 → particlePass.Record。*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 299–328)
        sceneOpaquePass.Record(commandBuffer, opaqueCtx);
        sceneOpaquePass.RecordTransparent(commandBuffer, opaqueCtx, customDrawPackedTransparent);
    }

    if (sceneParamsValid && frameIndex < sceneDescriptors.DescriptorSetCount()) {
        const VulkanTilemapRecordContext tilemapCtx{
                .scene = &pendingScene,
                .sceneParamsValid = sceneParamsValid,
                .frameIndex = frameIndex,
                .extent = presentSwapchain().extent,
                .vertexBuffer = vertexBuffer,
                .indexBuffer = indexBuffer,
                .quadFirstIndex = spriteQuadFirstIndex,
                .quadIndexCount = spriteQuadIndexCount,
                .descriptorSet = sceneDescriptors.DescriptorSet(frameIndex),
        };
        const VulkanSpriteRecordContext spriteCtx{
                .scene = &pendingScene,
                .sceneParamsValid = sceneParamsValid,
                .frameIndex = frameIndex,
                .extent = presentSwapchain().extent,
                .vertexBuffer = vertexBuffer,
                .indexBuffer = indexBuffer,
                .quadFirstIndex = spriteQuadFirstIndex,
                .quadIndexCount = spriteQuadIndexCount,
                .descriptorSet = sceneDescriptors.DescriptorSet(frameIndex),
        };
        composite2DPass.Record(commandBuffer, tilemapPass, spritePass, tilemapCtx, spriteCtx);
    }
    particlePass.Record(commandBuffer, frameIndex, presentSwapchain().extent, pendingScene, sceneParamsValid);
```

### 步骤 4——结束渲染通道并做色调映射

*vkCmdEndRenderPass，HDR 转移，色调映射到交换链。*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 330–359)
    vkCmdEndRenderPass(commandBuffer);

    hdrTonemapPass.TransitionColorToShaderRead(commandBuffer, frameIndex);

    const bool ssaoActive = sceneParamsValid && pendingScene.ssaoEnabled;
    if (ssaoActive && frameIndex < sceneDescriptors.DescriptorSetCount() && hdrTonemapPass.HasFlight(frameIndex) &&
        screenSpaceEffectsPass.HasFlight(frameIndex)) {
        screenSpaceEffectsPass.UpdateDescriptor(
                device(),
                frameIndex,
                sceneDescriptors.UniformBuffer(frameIndex),
                hdrTonemapPass.Flight(frameIndex),
                screenSpaceEffectsPass.Flight(frameIndex));
        screenSpaceEffectsPass.Record(
                commandBuffer,
                frameIndex,
                presentSwapchain().extent,
                sceneDepthResources[frameIndex],
                pendingScene);
        hdrTonemapPass.UpdateTonemapDescriptor(
                device(), frameIndex, screenSpaceEffectsPass.OutputView(frameIndex));
    } else {
        hdrTonemapPass.UpdateTonemapDescriptor(device(), frameIndex);
    }

    hdrTonemapPass.RecordTonemap(
            commandBuffer,
            imageIndex,
            frameIndex,
            presentRenderPass.vkPass,
```

### 步骤 5——绘制顺序图

```text
Shadow maps (pre-HDR) → Begin HDR RP
  sky → opaque → transparent → tilemaps → sprites → particles
End HDR RP → SSAO? → tonemap → UI → present
```

### 步骤 6——回归检查

在测试分支里把粒子 Record 挪到不透明之前。观察粒子遮挡错误，然后改回去。

## 5. 与引擎其余部分如何衔接

**第五部分**建立了 HDR 渲染通道和色调映射。**第六部分**的场景不透明 / 透明通道写入深度。**2D 精灵**在加法粒子之前做 alpha 混合。**粒子演示**靠这个顺序让辉光叠在地面上。

## 6. 陷阱与调试

- **粒子在深度预通道之前**——深度缓冲是空的；遮挡错误。
- **粒子单独一条渲染通道**——除非你需要不同分辨率，否则多一笔带宽。
- **缩放后忘了 CreateGraphicsPipeline**——HDR 渲染通道句柄变了；管线过期。
- **同一子通道里 UI 在粒子之前**——少见；Afire 在交换链通道上、色调映射之后画 UI。

## 7. 练习

1. 按 `VulkanRenderer.cpp` 里 HDR 子通道的顺序，列出五次 `Record` 调用。
2. 抓一帧，确认粒子和不透明绘制在同一条渲染通道里（RenderDoc）。
3. 写下你会把阴影贴花插在粒子的哪一侧。
4. 把 `particlePass.Record` 挪到不透明之前，截一张遮挡错误的图。
5. 顺着粒子绘制，标出 `vkCmdEndRenderPass` 相对它何时执行。

## 小结

`VulkanRenderer` 在场景不透明 / 透明和精灵之后、HDR 子通道内部录制 `particlePass`，并共用深度；色调映射在 `EndRenderPass` 之后运行。

---

下一章：[粒子演示](08-particle-demo-chi.md)。
