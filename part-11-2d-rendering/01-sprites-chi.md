# 世界精灵

> **跟着做的里程碑：** RenderDoc 里能看到一次画在 HDR 子通道中的精灵绘制，并且被更近的网格正确挡住。

**本章你要学会：**

- 在 SceneRenderParams 里提交世界空间的带纹理四边形精灵绘制。
- 说明实例 SSBO 如何用一张共享四边形批下很多精灵。
- 把 VulkanSpritePass 放进 HDR 场景子通道，深度和混合状态要对。

## 1. 要解决的问题

混合类型的游戏在同一个摄像机里既画 **三维网格**，也画 **二维广告牌**。世界精灵是在世界空间里变换过的带纹理四边形，不是屏幕空间的 HUD。它必须尊重 HDR 光照余量（第十部分），对地形和道具做深度遮挡，并使用和 PBR 材质相同的纹理数组（第四部分）。

Spark 把世界精灵做成烘焙单位四边形上的 **实例化绘制**，每个精灵的数据放在映射的 SSBO 里，由 HDR 子通道中的 `VulkanSpritePass` 录制。跟着做的里程碑：提交一个带纹理的精灵，在 RenderDoc 里抓一帧，确认它画进 float16 场景目标，并且对遮挡网格做了深度测试。

### 三维世界里的二维精灵（入门）

这里的 **精灵** 是贴了图的扁矩形，像一块草丛纸板，或 2.5D 游戏里的角色。它放在 **三维世界坐标** 上，但通常画成 **始终面向摄像机** 的四边形。

```text
三维网格的树 = 带深度和光照的完整模型
世界精灵     = 一张四边形加纹理，通常更便宜，始终面向摄像机
屏幕 UI      = 色调映射之后在二维屏幕空间里画（第十一部分后面的章节）
```

世界精灵和网格共用 **HDR 场景通道**，因此它们：

- 能被墙正确挡住（深度测试）。
- 走受光精灵路径时，能带上场景光照的色调。
- 为发光效果累加 HDR 亮度。

### 实例化：一张四边形，很多精灵

不必为 100 丛草发 100 次绘制。Spark 把每个精灵的数据（位置、UV 矩形、颜色）放进 **存储缓冲**，把共享的单位四边形画 **100 个实例**，一次或很少几次绘制就够。顶点着色器用实例 ID 取出对应的变换和 UV 偏移。

## 1b. 概念深挖 — HDR 子通道里的实例化四边形

### SceneSpriteDraw 是扁平快照，不是活的 ECS

提交遍历 `SpriteComponent` 实体，把普通结构体追加到 `SceneRenderParams::sprites`。玩法从不碰 Vulkan。渲染器每个帧槽读一次 `pendingScene`：

```cpp
// src/spark/render/sprites2d/VulkanSpritePass.cpp (lines 18–39)
void FillSpriteInstanceGpu(const SceneSpriteDraw& sprite, VulkanSpriteInstanceGpu& out) noexcept {
    std::memcpy(out.model, sprite.model.m, sizeof(out.model));
    out.uvRect[0] = sprite.uvRect.x;
    out.uvRect[1] = sprite.uvRect.y;
    out.uvRect[2] = sprite.uvRect.z;
    out.uvRect[3] = sprite.uvRect.w;
    out.textureLayer = sprite.textureLayer;
    out.lightingMode = static_cast<std::int32_t>(sprite.lightingMode);
    // ... lightingParam0/1 → lightingA/B ...
}
```

一次索引绘制用 `gl_InstanceIndex` 展开成 N 个精灵。CPU 代价是一轮 memcpy，不是 N 次管线绑定。

### 共享单位四边形，每个实例有自己的变换

Spark 把单位四边形的四个角烘焙进场景顶点缓冲（`spriteQuadFirstIndex`，六个索引）。每个实例的 `model` 矩阵把这块模板缩放、旋转、平移到世界空间。瓦片绘制共用同一段索引。四边形上传坏了，两个系统一起坏。

### 对准 HDR 通道并做深度测试，不是交换链

世界精灵在 HDR 子通道里对准 RGBA16F，对地形和道具做深度读写测试。它们 **不是** 屏幕空间 HUD（第 6 章）。在 RenderDoc 里看：精灵绘制出现在 float16 颜色附件上，并被更近的不透明网格挡住。

## 2. 核心概念

### SceneSpriteDraw 快照记录

每一帧，`SceneSubmit` 遍历带 `SpriteComponent` 的活动实体，把 **普通结构体** 追加到 `SceneRenderParams::sprites`。一份 `SceneSpriteDraw` 带着 GPU 需要的全部数据，不必再碰 ECS：

| 字段 | 绘制时的角色 |
|-------|-------------------|
| `model` | 单位四边形的世界变换 |
| `tint` | RGBA 乘数（`textureLayer < 0` 时也用它） |
| `uvRect` | 图集子矩形 `(minU, minV, maxU, maxV)` |
| `textureLayer` | `sceneTextures` 数组下标（-1 表示不采样） |
| `lightingMode` | `sprite.frag` 里的分支选择（第 2 章） |
| `blendMode` | 选择预乘或加法管线变体 |

玩法从不调用 Vulkan。演示挂上 `SpriteComponent`，设好 UV 矩形和纹理，让提交把世界摊平。渲染器每个帧槽拷贝一次 `pendingScene`，不可变约定和第七部分的网格绘制项相同。

精灵失踪时，提交之后把每次绘制的 `textureLayer` 和 `uvRect` 打出来。层为 −1 且色调 alpha 为零时，`sprite.frag` 会提早丢弃。对照 Spark 的 `Platformer2DDemo` 金币实体，那是一份最小可用配置。

### 实例 SSBO 的打包

`VulkanSpritePass` 拥有 **每个在飞帧映射的 SSBO**（`instanceMapped[frameIndex]`）。录制时，`FillSpriteInstanceGpu` 把每个 `SceneSpriteDraw` 转成布局与 `sprite_instance.glsl` 一致的 `VulkanSpriteInstanceGpu`。顶点着色器读取：

```glsl
SpriteInstanceGpu inst = instances[spriteBatch.instanceBase + uint(gl_InstanceIndex)];
```

**实例化** 的意思是：一次索引绘制展开成 N 个精灵。拓扑共享（六个索引），模型矩阵、色调、UV 范围、层和光照参数按实例各不相同。CPU 代价随精灵数量按 memcpy 循环增长，而不是创建 N 条管线。Spark 在每个帧槽开始时重置 `instanceWriteCursor`，旧实例不会漏到别的在飞帧。

把 `sprite_instance.glsl` 和 `VulkanSpriteInstanceGpu` 并排看。字段顺序和 std430 补齐必须一致。

### 共享的单位四边形拓扑

精灵不为每个实体上传独立顶点缓冲。在 `VulkanRenderer::CreateSceneGeometry` 里，Spark 把 XY 平面、Z=0 的 **单位四边形** 四个角，追加到和单位立方体、地面同一张交错顶点缓冲：

```text
局部角点：(-0.5,-0.5,0) … (0.5,0.5,0)
UV：(0,0) … (1,1)
```

`spriteQuadFirstIndex` 和 `spriteQuadIndexCount`（六个索引、两个三角形）告诉 `VulkanSpritePass::Record` 绑哪一段索引。实例 `model` 矩阵把这块模板缩放、旋转、平移到世界空间。一棵树的广告牌可以缩放到 `(2, 4, 1)`，再用变换面向摄像机。这和粒子（第八部分）一样是“一张网格、多次绘制”，但精灵保留完整的 4×4 变换，而不是只沿摄像机轴的广告牌。

瓦片绘制共用这段索引。索引缓冲上传坏了，两个系统同时坏。

### 放在 HDR 场景子通道里

世界精灵对准第十部分的 **RGBA16F HDR 颜色附件**，不是交换链。在 `RecordSceneCommandBuffer` 里，HDR 子通道内部的顺序是：

```text
不透明网格 → 半透明网格 → composite2D（瓦片 + 精灵） → 粒子
```

`composite2DPass.Record` 同时收到 `VulkanTilemapPass` 和 `VulkanSpritePass` 的上下文，共用同一张静态顶点缓冲、索引缓冲和场景描述符集。因此精灵和更早在这个子通道里写下的三维几何 **共享深度**。精灵在网格后面时深度测试失败，被挡住。2.5D 游戏里道具和广告牌交错，这一点必不可少。色调映射之后再画精灵，那张深度缓冲就完全用不上。

瓦片数组和精灵数组都空时，composite2DPass 可以跳过录制。测试时要保证演示里至少有一次二维绘制。HDR 深度清除值必须和不透明通道的预期一致。精灵的深度测试比较的是同一子通道里更早写下的地形。

二维嵌在三维里的端到端帧图：阴影贴图 → 开始 HDR → 不透明场景（地形、道具） → 半透明网格 → composite2D 瓦片加精灵 → 粒子 → 结束 HDR → 可选 SSAO 或泛光 → 色调映射 → screenUi → ImGui。精灵不会以 UI 四边形的身份出现在色调映射输入里，生命周期不同。精灵看起来太暗时，确认它们在 HDR 通道里，和网格用同一份曝光 UBO，而不是走显示参考的 UI 路径。


### Alpha 混合与深度策略

`VulkanSpritePass::CreateGraphicsPipeline` 里的精灵管线状态：

| 状态 | 值 | 为什么 |
|-------|-------|-----|
| 深度测试 | 开 | 被世界几何挡住 |
| 深度写入 | 关 | 透明四边形不能挡住后面的精灵 |
| 剔除 | 无 | 四边形可以任意旋转 |
| 混合 | 按 `SceneBlendMode` | Alpha 与加法变体 |

默认 alpha 用 `SRC_ALPHA` / `ONE_MINUS_SRC_ALPHA`。加法精灵（枪口焰）从同一个通道对象里选另一条管线槽。**不要** 复用不透明网格管线：它没有实例 SSBO 绑定，而且深度写入是开的，精灵批次内部的透明排序会坏。

SceneBlendMode 在 CreateGraphicsPipeline 的循环里选出对应管线，默认或加法。录制路径应按混合模式和纹理把连续精灵分成批，减少管线绑定。预乘 alpha 的资源必须配上对应的混合函数，否则边缘会发暗。

在 RenderDoc 的管线状态面板里，对比场景受光管线和精灵管线的 VkPipelineDepthStencilStateCreateInfo，`depthWriteEnable` 不同。和地形共面的地面贴花，美术用渲染层，并在模型矩阵里加一点多边形偏移；深度测试仍然防止画到山后面。枪口焰一类的加法精灵，可以在对应 SceneBlendMode 的混合管线变体里关掉深度测试。到 VulkanSpritePass 的 CreateGraphicsPipeline 循环里确认。


### 纹理数组与 sRGB 解码

精灵采样的 `sampler2DArray sceneTextures` 和 PBR 网格相同（集合 0，绑定 1）。提交把图集 PNG 登记进 `SceneRenderParams::sceneTextures`，并把层下标存在每次绘制上。`sprite.frag` 的 `sampleBase()` 调用 `texture(sceneTextures, vec3(vTex, float(vLayer)))`，再在乘色调之前做 **`sparkSrgbToLinear`**，颜色流程和第四部分的反照率采样一样。

顶点着色器用半纹素内缩，把单位四边形 UV 重映射到图集空间（`sprite.vert` 第 25–29 行），减轻相邻图集格子颜色不同时的渗色。`textureLayer < 0` 时，片元着色器跳过采样，只输出 `vTint`。调试叠层和纯色占位、还在迭代变换和排序时，这很有用。

提交里的 findOrAddTexture 按 SharedPtr&lt;Texture2D&gt; 的指针相等去重。同一路径加载两次、指针不同，就会变成两层。像 Platformer2DDemo 那样把纹理缓存在 GameWorld 登记表里。上传时生成 mip，能减轻 2.5D 场景里远处缩小精灵的闪烁。

第四部分的纹理上传选择 sRGB 或 UNORM。sprite.frag 在色调和光照之前，总是用 sparkSrgbToLinear 解码反照率。精灵发灰时：确认 PNG 按 sRGB 制作，解码只做一次，HDR 曝光没有加两次。片元着色器里对数组层做钳制，防止纹理已注销、绘制却还残留一帧时越界。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 落在哪里。

### SceneRenderParams 上的扁平数组

**概念：** SceneSpriteDraw 快照记录

**决策：** SceneRenderParams 上的扁平数组

**为什么：** 渲染器每帧读一份连续列表；录制命令时没有虚调用，也不查组件。

**在 Spark 里：** `include/spark/engine/SceneRenderParams.hpp`，第 108–128 行的 `SceneSpriteDraw`。

### FillSpriteInstanceGpu 加每个在飞帧的映射缓冲

**概念：** 实例 SSBO 的打包

**决策：** FillSpriteInstanceGpu 加每个在飞帧的映射缓冲

**为什么：** 主机可见、一致的内存，动态精灵数量不必再走暂存；游标重置防止跨帧垃圾。

**在 Spark 里：** `src/spark/render/sprites2d/VulkanSpritePass.cpp`，`FillSpriteInstanceGpu` 第 18–40 行。

### 把四边形嵌进 CreateSceneGeometry

**概念：** 共享的单位四边形拓扑

**决策：** 把四边形嵌进 CreateSceneGeometry

**为什么：** 运行时不必额外绑定缓冲；瓦片通道复用同一段四边形索引。

**在 Spark 里：** `src/spark/render/core/VulkanRenderer.cpp`，精灵顶点第 692–725 行。

### composite2DPass 排在不透明场景之后

**概念：** 放在 HDR 场景子通道里

**决策：** composite2DPass 排在不透明场景之后

**为什么：** 单个 HDR 子通道让深度附件在粒子之前对二维和三维合成仍然有效。

**在 Spark 里：** `VulkanRenderer.cpp` 第 303–327 行，tilemapCtx 加 spriteCtx。

### 每种混合模式一条专用精灵管线

**概念：** Alpha 混合与深度策略

**决策：** 每种混合模式一条专用精灵管线

**为什么：** 深度写入策略和混合附件与网格管线分开，又不必复制着色器。

**在 Spark 里：** `VulkanSpritePass::CreateGraphicsPipeline`，深度第 226–232 行。

### 复用场景描述符集布局

**概念：** 纹理数组与 sRGB 解码

**决策：** 复用场景描述符集布局

**为什么：** 网格、精灵、瓦片共用一个纹理数组，提交一致地分配层。

**在 Spark 里：** `shaders/sprite.frag`，`sampleBase()` 第 21–28 行。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/engine/SceneRenderParams.hpp`
- `src/spark/render/sprites2d/VulkanSpritePass.cpp`
- `shaders/sprite.vert`
- `shaders/sprite.frag`
- `src/spark/render/core/VulkanRenderer.cpp`

### 步骤 1 — 读 SceneSpriteDraw 字段

注意第 5 章稳定排序用到的排序键。

*SceneSpriteDraw*

```cpp
// include/spark/engine/SceneRenderParams.hpp (lines 108–128)
struct SceneSpriteDraw {
    Matrix4 model = Matrix4::Identity;
    Vector4 tint{1.0F, 1.0F, 1.0F, 1.0F};
    /** Atlas UV bounds (minU, minV, maxU, maxV) in normalized 0–1 space. */
    Vector4 uvRect{0.0F, 0.0F, 1.0F, 1.0F};
    std::int32_t textureLayer = -1;
    /** Matches sprite push constant layout (SpriteLighting2DMode). */
    SpriteLighting2DMode lightingMode = SpriteLighting2DMode::None;
    float lightingPad0 = 0.0F;
    float lightingPad1 = 0.0F;
    /** Shader-specific (see SpriteLighting2DMode). */
    Vector4 lightingParam0{1.0F, 1.0F, 1.0F, 1.0F};
    Vector4 lightingParam1{1.0F, 0.0F, 0.0F, 0.0F};
    /** Lower values draw first (behind); higher values draw on top within the sorting layer. */
    std::int32_t sortOrder = 0;
    /** Global sorting layer order from <c>RenderLayerRegistry</c> (lower draws behind). */
    std::int16_t sortingLayerOrder = 0;
    /** World Y anchor for <c>SceneSpriteSortMode::SortOrderThenWorldY</c> (sorting-group aware). */
    float sortWorldY = 0.0F;
    SceneBlendMode blendMode = kSceneBlendModeDefault;
};
```

### 步骤 2 — 顺着实例打包走

看 SceneSpriteDraw 如何进入 SSBO 布局。

*FillSpriteInstanceGpu*

```cpp
// src/spark/render/sprites2d/VulkanSpritePass.cpp (lines 18–40)
void FillSpriteInstanceGpu(const SceneSpriteDraw& sprite, VulkanSpriteInstanceGpu& out) noexcept {
    std::memcpy(out.model, sprite.model.m, sizeof(out.model));
    out.tint[0] = sprite.tint.x;
    out.tint[1] = sprite.tint.y;
    out.tint[2] = sprite.tint.z;
    out.tint[3] = sprite.tint.w;
    out.uvRect[0] = sprite.uvRect.x;
    out.uvRect[1] = sprite.uvRect.y;
    out.uvRect[2] = sprite.uvRect.z;
    out.uvRect[3] = sprite.uvRect.w;
    out.textureLayer = sprite.textureLayer;
    out.lightingMode = static_cast<std::int32_t>(sprite.lightingMode);
    out.lightingPad0 = sprite.lightingPad0;
    out.lightingPad1 = sprite.lightingPad1;
    out.lightingA[0] = sprite.lightingParam0.x;
    out.lightingA[1] = sprite.lightingParam0.y;
    out.lightingA[2] = sprite.lightingParam0.z;
    out.lightingA[3] = sprite.lightingParam0.w;
    out.lightingB[0] = sprite.lightingParam1.x;
    out.lightingB[1] = sprite.lightingParam1.y;
    out.lightingB[2] = sprite.lightingParam1.z;
    out.lightingB[3] = sprite.lightingParam1.w;
}
```

### 步骤 3 — 看顶点着色器的实例化

实例 SSBO 取值，以及 UV 重映射。

*sprite.vert 的 main*

```glsl
// shaders/sprite.vert (lines 20–37)
void main() {
    SpriteInstanceGpu inst = instances[spriteBatch.instanceBase + uint(gl_InstanceIndex)];
    vec4 wp = inst.model * vec4(inPosition, 1.0);
    gl_Position = ubo.viewProj * wp;
    vec2 uv01 = inTexCoord;
    const float kLayerSize = 512.0;
    vec2 halfTexel = vec2(0.5) / vec2(kLayerSize);
    vec2 uvMin = inst.uvRect.xy + halfTexel;
    vec2 uvMax = inst.uvRect.zw - halfTexel;
    vTex = mix(uvMin, uvMax, uv01);
    vLayer = inst.textureLayer;
    vLocalXY = inPosition.xy;
    vWorldPos = wp.xyz;
    vTint = inst.tint;
    vLightingMode = inst.lightingMode;
    vLightingA = inst.lightingA;
    vLightingB = inst.lightingB;
}
```

### 步骤 4 — 找到 HDR 合成的录制槽

不透明场景之后的 composite2DPass。

*composite2DPass*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 303–327)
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
```

### 步骤 5 — 检查管线的深度与混合

深度测试开，深度写入关。

*精灵深度*

```cpp
// src/spark/render/sprites2d/VulkanSpritePass.cpp (lines 226–232)
    VkPipelineDepthStencilStateCreateInfo ds{};
    ds.sType = VK_STRUCTURE_TYPE_PIPELINE_DEPTH_STENCIL_STATE_CREATE_INFO;
    ds.depthTestEnable = VK_TRUE;
    ds.depthWriteEnable = VK_FALSE;
    ds.depthCompareOp = VK_COMPARE_OP_LESS_OR_EQUAL;
    ds.depthBoundsTestEnable = VK_FALSE;
    ds.stencilTestEnable = VK_FALSE;
```

### 步骤 6 — 读片元的基础采样路径

sRGB 解码，以及无光照模式。

*sampleBase*

```glsl
// shaders/sprite.frag (lines 21–44)
vec4 sampleBase() {
    if (vLayer < 0) {
        return vTint;
    }
    vec4 tex = texture(sceneTextures, vec3(vTex, float(vLayer)));
    tex.rgb = sparkSrgbToLinear(tex.rgb);
    return tex * vTint;
}

float pulse01(float hz) {
    float t = ubo.timeGlobal.x * hz * 6.2831853;
    return 0.5 + 0.5 * sin(t);
}

void main() {
    vec4 base = sampleBase();
    if (base.a < 1e-4) {
        discard;
    }

    if (vLightingMode == 0) {
        outColor = base;
        return;
    }
```

### 步骤 7 — 从玩法提交一个测试精灵

加上 SpriteComponent，在 HDR 目标上抓 RenderDoc。

### 步骤 8 — 里程碑：对三维的深度遮挡

在 ThreeDDemo 里，精灵被单位立方体挡住。

## 5. 和引擎其余部分怎么接

精灵消费 **HDR 渲染目标**（第十部分第 1 章）和 **纹理数组**（第四部分）。它们记在不透明场景绘制之后、**粒子**（第八部分）之前。**阴影**（第九部分）通常跳过精灵绘制。受光精灵用第 2 章的简化二维模式，而不是阴影贴图。**屏幕 UI**（第 6 章）在色调映射之后画进完全不同的通道。

**帧图提醒：** 模拟和组件更新发生在 `OnUpdate`；快照填充在 `OnRender` 或专门的提交里；GPU 工作在 `PresentFrame`。第十一部分和第十二部分没有任何一章从玩法里引入新的 Vulkan 调用，只是快照上的新数组，以及 `VulkanRenderer` 里的录制槽。每加一种绘制，都对照第十部分的 HDR 顺序：世界内容属于 HDR 子通道；显示 UI 属于色调映射之后。

## 6. 陷阱与调试

- **把精灵画进呈现通道** — 忽略世界深度，精灵浮在所有东西前面。
- **精灵的深度写入开着** — 后面的透明精灵深度测试失败，消失。
- **忘了 sRGB 解码** — 图集颜色在 HDR 线性空间里发灰。
- **每个精灵一次 VkDraw、不做实例化** — 过了几百个精灵，CPU 录制代价就爆了。
- **UV 矩形朝向错了** — 均匀网格图集在 Spark 里以左下为原点（第 3 章）；Tiled 导出可能要在导入时翻转 Y。

**调试流程：** 画面不对时，抓 RenderDoc 并列出 (1) 通道名，(2) 附件格式，(3) 绑定的管线，(4) 一次失败绘制的推送常量或 SSBO 字节。和同一演示上的 Spark 抓帧对照。校验错误带 VUID，去查 Khronos 规范。在 CPU 侧记下快照数组大小（`sprites`、`tilemaps`、`draws`），常常能在进 GPU 调试之前发现提交是空的。

## 7. 练习

1. 在二维演示里每帧打印 `params.sprites.GetSize()`，和 RenderDoc 的绘制实例数对照。
2. 并排画一个只着色调的精灵（`textureLayer = -1`）和一个带纹理的精灵。
3. 暂时关掉深度测试，截下错误的过度绘制。
4. 列出精灵管线状态和受光网格管线状态的三处差别。
5. 对一份 `SceneSpriteDraw` 追一遍 `FillSpriteInstanceGpu` 的字段映射。

## 小结

世界精灵是经 SceneSpriteDraw 数组提交的实例化带纹理四边形，打包进每个在飞帧的 SSBO，由 HDR 场景子通道里的 VulkanSpritePass 录制。深度测试开，深度写入关。

---

下一章：[二维光照](02-sprite-lighting-chi.md)。
