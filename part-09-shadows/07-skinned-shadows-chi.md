# 蒙皮网格阴影

> **跟着做的里程碑：** RenderDoc 里，动画角色的阴影剪影跟着肢体运动。

**你将学到：**

- 在阴影顶点着色器里复用骨骼调色板 SSBO。
- 让受光绘制和阴影绘制的关节数与蒙皮路径保持一致。
- 在深度图里核对蒙皮投射体和受光通道剪影是否一致。

## 1. 我们要解决的问题

动画角色在受光通道和阴影通道之间共用**蒙皮顶点**。如果阴影顶点着色器把它们当成刚体，你会得到**不跟着肢体走的漂浮阴影**。

修法是**同一套蒙皮数学**：同一个 SSBO，同一套关节下标 / 权重，放在 `shadow_depth.vert` 里。

## 1b. 概念深挖——阴影通道里的蒙皮

### 与 scene.vert 相同的蒙皮分支

```glsl
// shaders/shadow_depth.vert (lines 31–50)
if (sp.useSkinning != 0) {
    vec4 spv = vec4(0.0);
    for (int k = 0; k < 4; k++) {
        float w = inWeights[k];
        if (w <= 0.0) continue;
        uint ji = inJoints[k];
        if (int(ji) >= sp.jointCount) continue;
        mat4 BM = skin.bones[ji];
        spv += w * BM * vec4(inPosition, 1.0);
    }
    vec4 wp = sp.model * vec4(spv.xyz, 1.0);
    worldPos = wp.xyz;
}
```

同样的四权重上限，同样从 `inJointsPacked` 解包关节下标。输出不同：是 `lightViewProj * worldPos`，不是摄像机的 `viewProj`。

### RecordShadowCastMeshes 里逐绘制上传 SSBO

```cpp
// VulkanShadowCastDraw.cpp (lines 77–87)
if (!d.jointPalette.IsEmpty() && d.skinnedMesh && ctx.skinSsboMapped != nullptr) {
    sh.useSkinning = 1;
    sh.jointCount = static_cast<std::int32_t>(jc);
    std::memcpy((*ctx.skinSsboMapped)[frameIndex], d.jointPalette.GetData(),
                jc * sizeof(Matrix4));
}
```

`set=0, binding=2` 的蒙皮 SSBO 按每次蒙皮绘制覆盖。模式和 `VulkanSceneOpaquePass` 一样。关节调色板必须和受光通道逐帧一致，否则阴影剪影会从可见网格上漂开。

### 推送常量对齐

受光通道和阴影通道都从同一份 `SceneDrawItem` 字段设置 `useSkinning` 和 `jointCount`。如果阴影是 T 姿势而受光在动，检查阴影投射体在提交时是否填了 `skinnedMesh` 和 `jointPalette`。

## 2. 核心概念

### 蒙皮回顾

对每个顶点，按关节下标和权重混合骨骼矩阵，再乘物体的 `model` 矩阵：

```glsl
skinMat = Σ weight[k] * bones[joint[k]]
worldPos = model * skinMat * vec4(position, 1)
gl_Position = lightViewProj * worldPos
```

### SSBO 绑定对齐

每次蒙皮绘制，受光通道和阴影通道必须在**同一个**描述符绑定上绑定**同一块**骨骼调色板 SSBO。

### 推送常量里的蒙皮标志

推送常量里的 `useSkinning` 和 `jointCount` 选择蒙皮路径，不必为每个蒙皮网格单独一条管线。

### 每次绘制上传一次

骨骼数据每帧每次蒙皮绘制上传一次。受光通道和阴影通道读的是该帧槽上同一块 GPU 内存。

### 跟着做的核对清单

每个里程碑之后、加功能之前，核对四项契约：

| 检查 | 工具 | 通过标准 |
|-------|------|---------------|
| 数据布局 | RenderDoc | 推送常量 / UBO 字节对齐着色器结构 |
| 通道顺序 | RenderDoc 事件列表 | 依赖在消费者之前 |
| 格式 | 纹理查看器 | 文档所说的 D32 / RGBA16F |
| 画面 | 跑演示 | 没有游动、痤疮，或全黑通道 |

输出和 Spark 不一致时，对 **数据路径**（结构字段、矩阵乘法顺序、绑定下标），不要只对 Vulkan 对象名。校验层的 VUID 字符串指向规范里被违反的那条契约。

### 矩阵与空间约定

Spark 的 GLSL `mat4` 是**列主序**，对齐 C++ 的 `Matrix4` 存储。世界到阴影的变换这样用：

```text
clip = worldToShadowClip * vec4(P_world, 1)
```

偏移用的法线是世界空间的 **N** 和光方向 **L** 点积，不是切线空间。Spark 的级联选择用 `length(vWorldPos - cameraPos)` 的**摄像机距离**，不用裁剪空间 Z。摄像机倾斜时，分割阈值仍然直观。

移植级联数学时，把你引擎的手性（Y 朝上、Z 朝前）写在 Spark 旁边。转置乘法会表现为阴影朝摄像机运动的反方向滑。

### 蒙皮对齐清单

| 资源 | 受光通道 | 阴影通道 |
|----------|----------|-------------|
| 骨骼 SSBO 绑定 | set 0 binding 2 | set 0 binding 2 |
| 关节 / 权重 location | 4、5 | 4、5 |
| useSkinning 推送字段 | 有 | 有 |
| jointCount 夹取 | kMaxSkinJoints | 相同 |

任何一行断了，动画网格的阴影剪影就会漂或塌。

### 单次骨骼上传

骨骼调色板每帧每次蒙皮绘制上传一次。阴影通道和受光通道读该帧槽上**相同**的 GPU 内存。除非故意在调试，否则不要按通道上传不同的调色板。

### 不需要法线

蒙皮之后，阴影顶点着色器只需要**位置**。阴影管线布局不要要求切线 / 法线属性。顶点着色器保持最小，也避免阴影布局和受光不同时链接失败。

### RenderDoc 阴影调试流程

用打开阴影的 **ThreeDDemo** 抓一帧。在事件浏览器里展开方向光阴影通道，确认投射体的索引绘制。选一次阴影绘制，核对 `lightViewProj` 的推送常量字节是否和同一级联下标上传到 UBO 的矩阵一致。

切到 HDR 场景通道，选一次不透明绘制。片元着色器输入应显示 UBO 里的 `worldToShadowClip` 数组。绑定 3 的纹理查看器应显示深度图集格子，不是清除后的白。

常见误导：投射体根本没画（阴影通道是空的）却去调 PCF；投影反了（整张阴影贴图在滑）却去调偏移。先确认**通道顺序**和**阴影通道非空**，再看着色器数学。

### 内存与带宽预算

2048² D32 的方向光 CSM 图集，每个飞行目标大约 16 MB。四块 512² 的聚光瓦片再加上两张点光立方体面，点状光内存叠在上面。预算：

```text
bytes ≈ width * height * 4 (D32) * cascades_or_faces * framesInFlight
```

PCF 采样开销随场景分辨率 × 核抽头 × 级联混合带增长。Spark 的 5×5 方向光 PCF 加级联混合，最坏情况每个像素大约多 25–50 次深度取样。上移动端之前先剖析。

降成本：只降低远级联的图集分辨率（需要拆开图集尺寸）、减少点状光阴影槽，或在远处 LOD 材质上用更小的 PCF 核。

### 关节下标打包

Spark 为兼容 MoltenVK，把关节下标打进 `vec4` 浮点。阴影和受光着色器用 `floatBitsToUint` 解包。阴影路径必须用**相同**的解包逻辑。只把刚体阴影着色器抄到蒙皮网格上，肢体都会塌到原点。

### 动画时间和阴影录制

骨骼矩阵必须在 `OnUpdate` / 动画求解里定稿，**早于**提交构建关节调色板。阴影通道和受光通道读同一帧下标的同一份调色板。如果录制中途动画还在更新，受光和阴影可能有一帧不一致，剪影会闪。

验证：暂停游戏逻辑，单步一帧，在 RenderDoc 纹理叠加工具里把阴影深度剪影和受光通道线框比一比。

### 强制最大关节数

`kMaxSkinJoints` 在 CPU 上传和着色器 `jointCount` 推送字段上封顶调色板大小。引用超过上限的关节的顶点在蒙皮循环里被跳过。阴影和受光必须共用同一个上限和跳过逻辑，否则肢体分叉。

### scene.vert 与 shadow_depth.vert 对齐

把蒙皮循环并排做差异：关节解包、权重跳过、`jointCount` 夹取、矩阵乘法顺序，逻辑必须逐字节一致。任何 `continue` 条件不同都会改肢体位置。如果循环目前是复制的，长期修法是共用 include（`skinning.glsl`）。

动画状态机切换之后，核对阴影是否跟上。调色板过期一帧，会在快速切换时表现为阴影滞后于姿势。

### 蒙皮阴影绘制的描述符绑定顺序

典型顺序：绑管线 → 绑描述符集（场景）→ 若使用则绑蒙皮 SSBO 动态偏移 → 推送常量且 useSkinning=1 → 索引绘制。受光通道必须用相同顺序。重排只在蒙皮绘制上造成少见的 bug。

RenderDoc 管线状态：确认蒙皮角色的阴影绘制调用上，SSBO 绑定 2 已填。

### 蒙皮阴影的回归测试

自动化测试：生成蒙皮角色，推进动画 30 帧，抓阴影深度哈希或黄金图比较。对照光视角下受光通道的深度。哈希应在容差内一致。手动破坏测试：在阴影推送里强制 `useSkinning=0`，脚会脱开。再打开，确认修好。

写进 QA：任何蒙皮着色器改动都要复查阴影顶点着色器是否对齐。

### 骨骼网格 QA 过一遍

动画 QA：原地走、跳、原地转身，同时看阴影脚的接触。走路时阴影脚趾不该在地上滑。滑动说明两遍之间骨骼矩阵时间或根运动不匹配，不是偏移问题。进入偏移调节（第 8 章）之前，先修好蒙皮对齐。

### 自定义网格池的蒙皮

Spark 的自定义动态网格通过和受光通道相同的 `VulkanShadowRecordContext` 自定义顶点缓冲绑定，参加阴影通道。蒙皮的自定义绘制必须上传骨骼 SSBO 切片，并设置 `useSkinning` 推送。程序化动画网格和 glTF 蒙皮角色遵守同一套规则。

### 实例化的将来说明

Spark 当前路径是每个蒙皮网格一次绘制，用推送常量。实例化蒙皮需要每个实例的骨骼调色板 SSBO，或纹理骨骼查找。阴影通道必须对齐受光通道采用的任何实例化方案。分叉会让实例 1..N 静默失去对齐。

### 阴影通道的网格 LOD

如果受光通道用 LOD，阴影通道却总画 LOD0，远处阴影剪影可能比受光网格更宽。在替身切换时少见但看得见。在阴影录制里对齐 LOD 选择，或对远处投射体强制阴影专用的 LOD 偏移。

### 演算例子

### 共用蒙皮 SSBO 的上传时机

`WriteUniformBuffer` 和每次绘制的蒙皮调色板上传发生在场景录制准备期间。阴影通道读同一块 GPU 缓冲，不再上传骨骼。如果你的引擎只在受光录制里上传骨骼，阴影通道看到的是过期的绑定姿势。在**两个**录制函数之前写骨骼 SSBO，或共用一个每帧调用一次的 `PrepareSkinnedDraws(frameIndex)` 挂钩。

帧下标环：帧 *i* 的骨骼 SSBO 切片必须和同一 *i* 的阴影录制期间的描述符绑定一致。规则和第六部分动画章相同。

### MoltenVK 蒙皮说明

关节下标为兼容 MoltenVK 打成 vec4 浮点。阴影和受光着色器必须用相同的 floatBitsToUint 解包。Apple Silicon 校验对 SSBO 动态偏移对齐很严。用动态偏移时，核对蒙皮 SSBO 偏移是 256 的倍数。

### 小结检查点

里程碑：RenderDoc 深度视图里，动画角色的阴影剪影逐帧跟着肢体。和受光通道网格位置做叠加比较，应对齐到亚像素。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 在哪里用它。

### 共用的 skinning.glsl include

**概念：** 蒙皮回顾

**决定：** 共用的 skinning.glsl include

**原因：** 把 `Skin()` 抽到 include，`scene.vert` 和 `shadow_depth.vert` 都消费。一份实现，两条管线。

**Spark 中：** `shadow_depth.vert` 第 31–46 行镜像场景蒙皮循环。

### 绑定 2 的骨骼 SSBO

**概念：** SSBO 绑定对齐

**决定：** 绑定 2 的骨骼 SSBO

**原因：** 如果不是只用推送常量做蒙皮，阴影通道的描述符集布局要包含蒙皮缓冲。

**Spark 中：** `shadow_depth.vert` 里的 `layout(set=0, binding=2)`。

### ShadowPush 的 useSkinning

**概念：** 推送常量里的蒙皮标志

**决定：** ShadowPush 的 useSkinning

**原因：** 推送布局和受光通道的 `ModelPushConstants` 相同。核对 C++ 和 GLSL 的 sizeof 一致。

**Spark 中：** `shadow_depth.vert` 里的 `ShadowPush` 块。

### 共用的 skinSsboMapped 指针

**概念：** 每次绘制上传一次

**决定：** 共用的 skinSsboMapped 指针

**原因：** 阴影录制上下文收到和不透明场景录制相同的已映射 SSBO 指针。

**Spark 中：** `RecordShadowMapPass` 里的 `ctx.skinSsboMapped`。

### 调试先上 RenderDoc

**概念：** 跟着做的核对清单

**决定：** 调试先上 RenderDoc

**原因：** 改分割、偏移或 HDR 顺序之前，先从 ThreeDDemo 抓一帧已知良好的画面。每个里程碑对照通道列表和绑定的描述符做回归。

**Spark 中：** 演示 README 的抓帧说明；对照 Spark 的参考抓帧。

### 级联数学里的跟踪注释

**概念：** 矩阵与空间约定

**决定：** 级联数学里的跟踪注释

**原因：** Spark 在源码注释里记录 CPU→GPU 的阴影路径。约定变了，移植里对应的注释也要更新。

**Spark 中：** `VulkanDirectionalShadowCascadeMath.cpp` 第 13–20 行的管线跟踪。

## 4. 实现走读

按顺序做这些步骤。全书都在扩展同一套小引擎；Spark 是你可以构建、运行、对照差异的参考实现。

### 本章涉及的 Spark 文件

- `shaders/shadow_depth.vert`
- `shaders/scene.vert`
- `src/spark/render/core/VulkanRenderer.cpp`

### 步骤 1——比较蒙皮分支

把 shadow_depth.vert 里的刚体路径和蒙皮路径，与 scene.vert 并排读。

*蒙皮路径和刚体路径*

```glsl
// shaders/shadow_depth.vert (lines 31–52)
    if (sp.useSkinning != 0) {
        vec4 spv = vec4(0.0);
        for (int k = 0; k < 4; k++) {
            float w = inWeights[k];
            if (w <= 0.0) {
                continue;
            }
            uint ji = inJoints[k];
            if (int(ji) >= sp.jointCount) {
                continue;
            }
            mat4 BM = skin.bones[ji];
            spv += w * BM * vec4(inPosition, 1.0);
        }
        vec4 wp = sp.model * vec4(spv.xyz, 1.0);
        worldPos = wp.xyz;
    } else {
        vec4 wp = sp.model * vec4(inPosition, 1.0);
        worldPos = wp.xyz;
    }

    gl_Position = sp.lightViewProj * vec4(worldPos, 1.0);
```

### 步骤 2——核对阴影上下文绑定

阴影录制传入已映射的蒙皮 SSBO 内存和最大关节数，和不透明通道相同。

*阴影上下文的蒙皮绑定*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 628–644)
    const VulkanCustomMeshPool::Bindings customMesh = customMeshPool.GetBindings();
    VulkanShadowRecordContext ctx{};
    ctx.scene = &pendingScene;
    ctx.sceneParamsValid = sceneParamsValid;
    ctx.vertexBuffer = vertexBuffer;
    ctx.indexBuffer = indexBuffer;
    ctx.customVertexBuffer = customMesh.vertexBuffer;
    ctx.customIndexBuffer = customMesh.indexBuffer;
    ctx.cubeIndexCount = cubeIndexCount;
    ctx.planeIndexCount = planeIndexCount;
    ctx.planeFirstIndex = planeFirstIndex;
    ctx.cubeVertexOffset = cubeVertexOffset;
    ctx.planeVertexOffset = planeVertexOffset;
    ctx.customDrawPacked = &customDrawPacked;
    ctx.skinSsboMapped = &sceneDescriptors.SkinSsboMapped();
    ctx.descriptorSet = sceneDescriptors.DescriptorSet(frameIndex);
    ctx.maxSkinJoints = VulkanSceneDescriptors::kMaxSkinJoints;
```

### 步骤 3——录制蒙皮阴影绘制

对每次蒙皮绘制：绑定骨骼 SSBO 偏移，设 `useSkinning = 1`，推送常量，索引绘制。镜像受光通道的顺序。

### 步骤 4——验证剪影

让角色原地动画。逐帧比较 RenderDoc 阴影深度剪影和受光通道网格位置。它们必须对齐。

### 步骤 5——破坏测试

只在阴影顶点着色器里关掉蒙皮。观察脱开的阴影脚。再打开，确认修好。

### 步骤 6——接收不变

蒙皮网格通常也接收阴影。第 6 章的标志照旧适用。

### 步骤 9——比较阴影顶点着色器里的蒙皮

蒙皮循环必须和 scene.vert 的关节 / 权重处理一致。

*阴影通道里的蒙皮路径*

```glsl
// shaders/shadow_depth.vert (lines 31–52)
    if (sp.useSkinning != 0) {
        vec4 spv = vec4(0.0);
        for (int k = 0; k < 4; k++) {
            float w = inWeights[k];
            if (w <= 0.0) {
                continue;
            }
            uint ji = inJoints[k];
            if (int(ji) >= sp.jointCount) {
                continue;
            }
            mat4 BM = skin.bones[ji];
            spv += w * BM * vec4(inPosition, 1.0);
        }
        vec4 wp = sp.model * vec4(spv.xyz, 1.0);
        worldPos = wp.xyz;
    } else {
        vec4 wp = sp.model * vec4(inPosition, 1.0);
        worldPos = wp.xyz;
    }

    gl_Position = sp.lightViewProj * vec4(worldPos, 1.0);
```

## 5. 与引擎其余部分如何衔接

建立在第 **六** 部分动画之上。骨骼上传必须在阴影蒙皮之前完成。**CSM** 只按级联改 `lightViewProj`，不改蒙皮。

**第三部分**的 std140 UBO 规则管着级联数组。**第八部分**的粒子通常不接收阴影。阴影和 HDR 通道稳定之前，校验层应保持打开。

## 6. 陷阱与调试

- **关节索引不同**——阴影和受光分叉。
- **阴影着色器里超出最大骨骼数**——夹取或拆网格。
- **阴影顶点着色器不需要法线**——阴影布局不要要求切线。
- **跳过 RenderDoc 的通道顺序检查**——真正的问题是通道顺序，却在矩阵 bug 上耗掉几小时。
- **级联矩阵上传被转置**——摄像机侧移时阴影水平滑动。

## 7. 练习

1. 抓蒙皮角色的阴影通道，叠上受光通道的线框。
2. 只在阴影顶点着色器里关掉蒙皮，观察脱开的脚。
3. 数顶点着色器调用：同一网格的刚体阴影绘制对比蒙皮阴影绘制。
4. 核对 `VulkanShadowRecordContext` 里的 `skinSsboMapped` 指针。
5. 比较关节调色板上传顺序：受光通道对比阴影通道。

## 小结

蒙皮阴影投射体复用受光顶点着色器的骨骼 SSBO 和蒙皮函数。Spark 在 `VulkanShadowRecordContext` 里传入相同的蒙皮绑定。

---

下一章：[偏移与瑕疵](08-shadow-tuning-chi.md)。
