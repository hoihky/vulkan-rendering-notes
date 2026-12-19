# 天空管线分支

> **跟着做的里程碑：** 天空在不透明通道里最先录制；地面立方体正确地挡住背景。

**本章你会学会：**

- 说明 pipelineSky 和 pipelineLit 在深度与光栅上的差别。
- 说明为什么天空绘制排在不透明网格前面。
- 在 `VulkanSceneOpaquePass::Record` 里追管线绑定的切换。

## 1. 我们要解决的问题

用受光网格的管线画天空，会出现深度打架和错误剔除，因为相机坐在外壳 **里面**。你需要一个 **管线变体**（或动态状态）：深度测试和写入都关，剔除也关，并且在世界几何 **之前** 录制。

跟着做：对比 `pipelineSky` 和 `pipelineLit` 的创建信息，确认排序把天空绘制放在最前。

## 1b. 概念深挖 — 两条管线，一份 SPIR-V

### 同一套着色器，不同的固定功能状态

Afire 把 `scene.vert` / `scene.frag` 编译一次，但创建 **两个** `VkPipeline`，差别只在光栅化和深度模板：

```cpp
// src/afire/render/scene/VulkanScenePipeline.cpp (lines 128–160)
VkPipelineRasterizationStateCreateInfo rasterizer{};
rasterizer.cullMode = VK_CULL_MODE_BACK_BIT;           // lit meshes

VkPipelineRasterizationStateCreateInfo rasterizerSky{};
rasterizerSky.cullMode = VK_CULL_MODE_NONE;            // sky — see inside of sphere

VkPipelineDepthStencilStateCreateInfo depthStencil{};
depthStencil.depthTestEnable = VK_TRUE;
depthStencil.depthWriteEnable = VK_TRUE;               // lit writes depth

VkPipelineDepthStencilStateCreateInfo depthStencilSky{};
depthStencilSky.depthTestEnable = VK_FALSE;            // sky never occludes
depthStencilSky.depthWriteEnable = VK_FALSE;
```

**天空为什么不做深度？** 天空应该画在一切后面，又不必在远平面上和深度精度打架。受光几何写深度；天空填剩下的像素。

### 不透明通道里按绘制绑定管线

```cpp
// src/afire/render/scene/VulkanSceneOpaquePass.cpp (lines 109–126)
for (each SceneDrawItem d) {
    const bool isSky = (d.skyMode != SceneSkyMode::None);
    if (isSky) {
        if (!skyPipelineBound) {
            vkCmdBindPipeline(cmd, VK_PIPELINE_BIND_POINT_GRAPHICS, ctx.pipelineSky);
            skyPipelineBound = true;
        }
    } else {
        if (skyPipelineBound) {
            vkCmdBindPipeline(cmd, VK_PIPELINE_BIND_POINT_GRAPHICS, ctx.pipelineLit);
            skyPipelineBound = false;
        }
    }
    // ... bind descriptors, push constants, draw ...
}
```

提交把天空绘制排在绘制列表 **最前面**，先铺背景色，再让不透明道具盖住前景像素（顶点着色器的技巧仍然把天空放在远深度）。

### 推送常量把 skyMode 带到两个阶段

每条绘制的 `push.skyMode` 来自 `SceneDrawItem.skyMode`。顶点着色器用它做远平面投影；片元着色器用它提前返回辐射路径。推送块布局和受光绘制相同；用不到的 PBR 字段被忽略。

## 2. 核心概念

### 共享着色器，管线不同

Afire 的受光网格和天空用 **同一套** `scene.vert` / `scene.frag` 模块，但 `pipelineSky` 的深度和光栅状态不同。录制循环在 `d.skyMode != None` 时绑定天空管线。

### 天空关掉深度测试

`depthStencilSky` 同时关掉深度测试 **和** 写入。再加上顶点着色器把 `z = w * (1 - ε)` 推远，天空先填颜色缓冲；后面的不透明网格总能在深度上赢。

### 绘制排序键 −100

`DrawSortKey` 对天空项返回 −100，这样 `StableSortDrawItems` 把它们放在地面和道具 **前面**，即使都在同一次不透明通道里。

### 动态剔除覆盖

`VulkanSceneApplyRasterState` 对天空设置 `VK_CULL_MODE_NONE`。从球内部向外看，不能做背面剔除。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Afire 落在哪里。

### 用 depthStencilSky 复制一份创建信息

**概念：** pipelineSky 是兄弟管线

**决策：** 用 depthStencilSky 复制一份创建信息

**原因：** 着色器几乎不重复；和 pipelineLit 的差别主要是深度和剔除默认值。

**在 Afire 中：** `src/afire/render/scene/VulkanScenePipeline.cpp`

### skyMode != 0 时 gl_Position.z = w * (1 - 1e-4)

**概念：** 顶点着色器里的裁剪空间 z 偏移

**决策：** skyMode != 0 时 gl_Position.z = w * (1 - 1e-4)

**原因：** 其他引擎开着深度测试时，能把天空留在远平面；Afire 则把测试整个关掉。

**在 Afire 中：** `shaders/scene.vert` 第 124–128 行

### 在绘制循环里切换 pipelineSky / pipelineLit

**概念：** 运行时切换管线绑定

**决策：** 在绘制循环里切换 pipelineSky / pipelineLit

**原因：** 不必单独开渲染通道；天空和不透明共享 HDR 目标和描述符集。

**在 Afire 中：** `VulkanSceneOpaquePass::Record`

### 先天空，再按网格槽分层

**概念：** 按排序键做稳定插入排序

**决策：** 先天空，再按网格槽分层

**原因：** 各平台顺序确定；透明通道排除天空项。

**在 Afire 中：** `SceneSubmitDrawPartition.cpp` 的 DrawSortKey

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Afire 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/render/scene/VulkanScenePipeline.cpp`
- `src/afire/render/scene/VulkanSceneOpaquePass.cpp`
- `include/afire/render/scene/VulkanSceneRaster.hpp`
- `shaders/scene.vert`

### 步骤 1 — 看天空管线的创建信息

*rasterizerSky 不剔除；depthStencilSky 测试和写入都关。*

```cpp
// src/afire/render/scene/VulkanScenePipeline.cpp (lines 127–152)
    VkPipelineRasterizationStateCreateInfo rasterizerSky{};
    rasterizerSky.sType = VK_STRUCTURE_TYPE_PIPELINE_RASTERIZATION_STATE_CREATE_INFO;
    rasterizerSky.polygonMode = VK_POLYGON_MODE_FILL;
    rasterizerSky.lineWidth = 1.0F;
    rasterizerSky.cullMode = VK_CULL_MODE_NONE;
    rasterizerSky.frontFace = VK_FRONT_FACE_CLOCKWISE;

    VkPipelineMultisampleStateCreateInfo multisampling{};
    multisampling.sType = VK_STRUCTURE_TYPE_PIPELINE_MULTISAMPLE_STATE_CREATE_INFO;
    multisampling.rasterizationSamples = VK_SAMPLE_COUNT_1_BIT;

    VkPipelineDepthStencilStateCreateInfo depthStencil{};
    depthStencil.sType = VK_STRUCTURE_TYPE_PIPELINE_DEPTH_STENCIL_STATE_CREATE_INFO;
    depthStencil.depthTestEnable = VK_TRUE;
    depthStencil.depthWriteEnable = VK_TRUE;
    depthStencil.depthCompareOp = VK_COMPARE_OP_LESS;
    depthStencil.depthBoundsTestEnable = VK_FALSE;
    depthStencil.stencilTestEnable = VK_FALSE;

    VkPipelineDepthStencilStateCreateInfo depthStencilSky{};
    depthStencilSky.sType = VK_STRUCTURE_TYPE_PIPELINE_DEPTH_STENCIL_STATE_CREATE_INFO;
    depthStencilSky.depthTestEnable = VK_FALSE;
    depthStencilSky.depthWriteEnable = VK_FALSE;
    depthStencilSky.depthCompareOp = VK_COMPARE_OP_LESS;
    depthStencilSky.depthBoundsTestEnable = VK_FALSE;
    depthStencilSky.stencilTestEnable = VK_FALSE;
```

### 步骤 2 — 读顶点着色器的天空裁剪调整

*天空分支把裁剪 z 推向 w，得到远平面深度。*

```glsl
// shaders/scene.vert (lines 123–130)
    vec4 clip = ubo.viewProj * vec4(worldPos, 1.0);
    if (push.skyMode != 0) {
        // Push clip z slightly below w so NDC depth < 1 (depth buffer clears to 1; pipeline skips depth test).
        float zw = max(clip.w, 1e-5);
        gl_Position = vec4(clip.x, clip.y, zw * (1.0 - 1e-4), zw);
    } else {
        gl_Position = clip;
    }
```

### 步骤 3 — 追录制时的管线绑定

*绘制是天空时绑定 pipelineSky，并应用光栅覆盖。*

```cpp
// src/afire/render/scene/VulkanSceneOpaquePass.cpp (lines 56–80)
    bool skyPipelineBound = false;
    ModelPushConstants push{};
    SceneMeshGeometryBinding bound = SceneMeshGeometryBinding::None;

    for (std::size_t di = 0; di < ctx.scene->draws.GetSize(); ++di) {
        const SceneDrawItem& d = ctx.scene->draws[di];
        const bool isSky = (d.skyMode != SceneSkyMode::None);
        if (isSky) {
            if (!skyPipelineBound && ctx.pipelineSky != VK_NULL_HANDLE) {
                vkCmdBindPipeline(commandBuffer, VK_PIPELINE_BIND_POINT_GRAPHICS, ctx.pipelineSky);
                skyPipelineBound = true;
            }
        } else {
            if (skyPipelineBound) {
                vkCmdBindPipeline(commandBuffer, VK_PIPELINE_BIND_POINT_GRAPHICS, ctx.pipelineLit);
                skyPipelineBound = false;
            }
        }

        const SceneMeshDrawRange range = ResolveSceneMeshDrawRange(d, di, ctx.meshBindings);
        if (!range.drawable) {
            continue;
        }

        VulkanSceneApplyRasterState(commandBuffer, d, d.skyMode);
```

### 步骤 4 — 确认提交时的排序

*DrawSortKey：天空项排在网格层之前。*

```cpp
// src/afire/scene/SceneSubmitDrawPartition.cpp (lines 29–34)
int DrawSortKey(const SceneDrawItem& it) {
    if (it.skyMode != SceneSkyMode::None) {
        return -100;
    }
    return DrawSortLayer(it.mesh);
}
```

示例在推进 `params.draws` 之前调用 `StableSortDrawItems(drawList)`。

### 步骤 5 — 内部视角的动态剔除

*VulkanSceneApplyRasterState：天空用 CULL_MODE_NONE。*

```cpp
// include/afire/render/scene/VulkanSceneRaster.hpp (lines 17–33)
/** Sets dynamic cull/front-face state required by <c>VulkanScenePipeline</c> before each indexed draw. */
inline void VulkanSceneApplyRasterState(
        VkCommandBuffer commandBuffer,
        const SceneDrawItem& item,
        SceneSkyMode skyMode) noexcept {
    if (skyMode != SceneSkyMode::None) {
        vkCmdSetCullMode(commandBuffer, VK_CULL_MODE_NONE);
        vkCmdSetFrontFace(commandBuffer, VK_FRONT_FACE_CLOCKWISE);
        return;
    }
    if (item.doubleSided || item.mesh == SceneMeshSlot::GroundPlane) {
        vkCmdSetCullMode(commandBuffer, VK_CULL_MODE_NONE);
    } else {
        vkCmdSetCullMode(commandBuffer, VK_CULL_MODE_BACK_BIT);
    }
    vkCmdSetFrontFace(commandBuffer, VulkanSceneFrontFaceForModel(item.model));
}
```

### 步骤 6 — 里程碑：地面挡住天空

抓 RenderDoc：天空绘制出现在不透明通道 **最前面**，深度测试关闭；有几何的地方，地面像素通过深度测试并盖住天空。

## 5. 它和引擎其余部分怎么接

**天空渲染模式** 设置同一套着色器消费的 `push.skyMode`。**材质提交** 把 ECS 摊平进 `params.draws` 时必须保住排序。**第十部分** 的色调映射在这次 HDR 通道之后照常运行。

## 6. 坑与调试

- **天空画在不透明之后** — 整屏先被涂错颜色，填充率白费；排序键必须最低。
- **天空写深度** — 和远处地形 z-fighting；depthStencilSky 的写入保持关闭。
- **球体做背面剔除** — 从内部看是看不见的；强制 CULL_MODE_NONE。
- **给天空单独开渲染通道** — 也可以，但 Afire 避免多一次通道；除非性能分析要求拆开，否则保持单通道模式。

## 7. 练习

1. 故意把天空画在最后，在 RenderDoc 里量过度绘制，或抓错误的层叠。
2. 把 Lit 和 Sky 的管线创建信息字段并排比较。
3. 在 `StableSortDrawItems` 的输出里记录天空和地面的绘制顺序下标。
4. 重新打开 `pipelineSky` 的深度测试，描述相机在球内部时的伪影。
5. 在提交代码里找到天空项的 `DrawSortKey` 返回值。

## 小结

pipelineSky 关掉深度测试、深度写入和剔除；天空绘制排在最前，和场景着色器共享，并在天空分支里提前返回。

---

下一章：[IBL 基础](04-ibl-basics-chi.md)。
