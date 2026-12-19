# 阴影深度着色器

> **跟着做的里程碑：** 一个立方体在方向光阴影通道里投下看得见的深度剪影。

**你将学到：**

- 写一个仅深度的顶点着色器，输出光空间裁剪位置。
- 让顶点输入布局和受光通道一致，以便共用网格缓冲。
- 配置管线状态：写深度，没有颜色附件。

## 1. 我们要解决的问题

阴影通道不需要反照率、法线或光照，只要从光源视角来的**正确裁剪空间深度**。大多数 bug 是管线不匹配（颜色写入还开着），或矩阵不匹配（光投影和采样着色器期望的不一样）。

Afire 的 `shadow_depth.vert` 是你要在自己引擎里镜像的参考实现。

### 给初学者的仅深度通道

阴影通道比主受光通道简单：

```text
Main pass shader:     position + normals + UVs → color + depth
Shadow pass shader:   position only           → depth ONLY (no color buffer)
```

**没有片元着色器**（或是空的）。GPU 从顶点着色器的 `gl_Position.z` 自动写深度。

管线差别：

| 设置 | 受光管线 | 阴影管线 |
|---------|--------------|-----------------|
| 颜色附件 | RGBA16F HDR | **无** |
| 深度附件 | D32 | D32 阴影贴图 |
| 深度写入 | 开 | 开 |
| 颜色写入 | 开 | **关** |

顶点着色器用**光的视图投影**变换位置，而不是摄像机的 `viewProj`：

```glsl
// shadow_depth.vert (concept)
gl_Position = ubo.worldToShadowClip[cascade] * push.model * vec4(position, 1.0);
```

`push.model` 和顶点缓冲与主通道相同，变的只有矩阵。所以绕序和网格布局必须一致。

## 1b. 概念深挖——shadow_depth.vert 的契约

### 与受光通道共用顶点输入

```glsl
// shaders/shadow_depth.vert (lines 3–8)
layout(location = 0) in vec3 inPosition;
layout(location = 1) in vec3 inNormal;
layout(location = 2) in vec2 inTexCoord;
layout(location = 3) in vec4 inTangent;
layout(location = 4) in vec4 inJointsPacked;
layout(location = 5) in vec4 inWeights;
```

location 和 `scene.vert` 相同。一块交错顶点缓冲服务两条管线。阴影通道不用法线和 UV，但为了属性布局兼容，它们必须在。

### 推送常量：只有 model 和 lightViewProj

```glsl
// shadow_depth.vert (lines 14–21, 52)
layout(push_constant) uniform ShadowPush {
    mat4 model;
    mat4 lightViewProj;
    int useSkinning;
    int jointCount;
} sp;
// ...
gl_Position = sp.lightViewProj * vec4(worldPos, 1.0);
```

没有材质，没有摄像机 `viewProj`。`RecordShadowCastMeshes` 每次绘制 memcpy `d.model` 和该级联专用的光矩阵。

### RecordShadowCastMeshes：来自场景快照的索引绘制

```cpp
// src/afire/render/shadow/VulkanShadowCastDraw.cpp (lines 43–98)
for (std::size_t di = 0; di < ctx.scene->draws.GetSize(); ++di) {
    const SceneDrawItem& d = ctx.scene->draws[di];
    if (d.skyMode != SceneSkyMode::None) continue;
    if ((d.shadowFlags & kSceneShadowCast) == 0) continue;
    // bind static or custom VB/IB, push constants, vkCmdDrawIndexed
}
```

天空绘制被跳过。只有投射体进入深度通道。静态场景网格（立方体、平面）和自定义动态网格共用同一着色器。几何来源变了就切换绑定。

## 2. 核心概念

### 顶点着色器契约

阴影通道只需要光源视角的裁剪空间深度：

```glsl
gl_Position = lightViewProj * model * skinnedOrRigidPosition;
```

深度来自光栅化、片元阶段为空或极简时，不需要 varying。

### 推送常量布局

阴影绘制在推送常量里带 `model`、`lightViewProj`，以及可选的蒙皮标志。数据小、逐绘制，放得进默认 128 字节上限，矩阵不必再占描述符绑定。

### 共用顶点布局

阴影通道和受光通道必须在顶点属性 location 上一致：位置、关节、权重。这样同一块交错顶点缓冲能进两条管线。

### 管线深度状态

```text
depthTestEnable  = true
depthWriteEnable = true
depthCompareOp   = LESS
color attachments = none
cullMode         = back (or front for Peter-panning mitigation)
```

### 跟着做的核对清单

每个里程碑之后、加功能之前，核对四项契约：

| 检查 | 工具 | 通过标准 |
|-------|------|---------------|
| 数据布局 | RenderDoc | 推送常量 / UBO 字节对齐着色器结构 |
| 通道顺序 | RenderDoc 事件列表 | 依赖在消费者之前 |
| 格式 | 纹理查看器 | 文档所说的 D32 / RGBA16F |
| 画面 | 跑演示 | 没有游动、痤疮，或全黑通道 |

输出和 Afire 不一致时，对 **数据路径**（结构字段、矩阵乘法顺序、绑定下标），不要只对 Vulkan 对象名。校验层的 VUID 字符串指向规范里被违反的那条契约。

### 矩阵与空间约定

Afire 的 GLSL `mat4` 是**列主序**，对齐 C++ 的 `Matrix4` 存储。世界到阴影的变换这样用：

```text
clip = worldToShadowClip * vec4(P_world, 1)
```

偏移用的法线是世界空间的 **N** 和光方向 **L** 点积，不是切线空间。Afire 的级联选择用 `length(vWorldPos - cameraPos)` 的**摄像机距离**，不用裁剪空间 Z。摄像机倾斜时，分割阈值仍然直观。

移植级联数学时，把你引擎的手性（Y 朝上、Z 朝前）写在 Afire 旁边。转置乘法会表现为阴影朝摄像机运动的反方向滑。

### 推送常量字节预算

Vulkan 保证每条管线布局至少 **128 字节**推送常量空间。Afire 的 `ShadowPush` 带两个 `mat4`（128 字节）再加蒙皮整数，已经顶到上限。如果要加材质下标，用 SSBO 或动态 UBO 偏移，不要再撑推送常量。

用下面核对：

```text
sizeof(VulkanShadowPushConstants) == GLSL ShadowPush size
```

不匹配会造成**偏移的阴影**：模型矩阵是错的，但着色器能编译。

### 管线兼容规则

阴影管线必须声明和受光管线**相同的顶点输入绑定和属性 location**。步长、格式或 location 不同会造成静默误读：位置塌掉，或蒙皮权重读到错误内存。

对着**阴影渲染通道**句柄创建阴影管线，不是 HDR。管线上的深度偏移是可选的。它补充着色器侧的接收偏移（第 8 章），两边不要都拉到最大。

### 空阴影贴图的诊断

如果 RenderDoc 显示深度已清除但没有绘制：(1) 没有带 `kSceneShadowCast` 的投射体，(2) 光视锥排除了几何，(3) 绕序的剔除模式错了，(4) 描述符不匹配之后才绑管线。重写投影数学之前，先临时关掉剔除来测绕序。

### RenderDoc 阴影调试流程

用打开阴影的 **ThreeDDemo** 抓一帧。在事件浏览器里展开方向光阴影通道，确认投射体的索引绘制。选一次阴影绘制，核对 `lightViewProj` 的推送常量字节是否和同一级联下标上传到 UBO 的矩阵一致。

切到 HDR 场景通道，选一次不透明绘制。片元着色器输入应显示 UBO 里的 `worldToShadowClip` 数组。绑定 3 的纹理查看器应显示深度图集格子，不是清除后的白。

常见误导：投射体根本没画（阴影通道是空的）却去调 PCF；投影反了（整张阴影贴图在滑）却去调偏移。先确认**通道顺序**和**阴影通道非空**，再看着色器数学。

### 内存与带宽预算

2048² D32 的方向光 CSM 图集，每个飞行目标大约 16 MB。四块 512² 的聚光瓦片再加上两张点光立方体面，点状光内存叠在上面。预算：

```text
bytes ≈ width * height * 4 (D32) * cascades_or_faces * framesInFlight
```

PCF 采样开销随场景分辨率 × 核抽头 × 级联混合带增长。Afire 的 5×5 方向光 PCF 加级联混合，最坏情况每个像素大约多 25–50 次深度取样。上移动端之前先剖析。

降成本：只降低远级联的图集分辨率（需要拆开图集尺寸）、减少点状光阴影槽，或在远处 LOD 材质上用更小的 PCF 核。

### VulkanShadowCastDraw 的流程

`RecordShadowCastMeshes` 遍历 `SceneRenderParams::draws`，跳过天空和非投射体，解析网格绑定（静态还是自定义），绑定变化时才绑一次顶点 / 索引缓冲，用 `lightViewProj` 设置 `ShadowPush`，可选地绑定蒙皮 SSBO 偏移，推送常量，索引绘制。集中在这里，方向光和点状光的录制器就不用各写一份投射逻辑。

### 阴影管线的创建参数

创建阴影管线时，除非美术需要双面树叶阴影，否则 `VkPipelineRasterizationStateCreateInfo` 的剔除模式设为背面。管线级的深度偏移在光栅化时加上常数 / 斜率因子，要和着色器接收偏移（第 8 章）协调。

`VkPipelineVertexInputStateCreateInfo` 必须引用 `VulkanSceneVertexLayout`：刚体加蒙皮路径六个属性。深度只由光栅器写入时，片元着色器阶段可以整个省掉（没有片元模块）。Afire 按通道设置用极简片元或空片元。在 RenderDoc 里确认片元阶段是否真的在跑。

### 逐绘制的推送更新节奏

每个投射绘制都用 `model` 和该级联的 `lightViewProj` 更新推送常量。共用同一网格绑定、但模型矩阵不同的绘制要批在一起，每次绘制前各自推一次。蒙皮绘制还要为骨骼调色板切片绑定 SSBO 偏移。

剖析 CPU 开销：大场景里阴影录制常常受绘制调用限制。实例化或 GPU 驱动绘制是以后的优化。正确性先靠 Afire 的显式循环。

### GLSL 的 ShadowPush 布局

```glsl
layout(push_constant) uniform ShadowPush {
    mat4 model;           // 64 bytes
    mat4 lightViewProj;   // 64 bytes
    int useSkinning;      // 4 bytes
    int jointCount;
    int _sp0;
    int _sp1;
} sp;
```

合计 136 字节。填充不同时，会超过某些移动部件上 128 字节的最低保证。Afire 依赖桌面级上限。在最低规格目标上核对 `VkPhysicalDeviceLimits::maxPushConstantsSize`。C++ 的 `VulkanShadowPushConstants` 必须和 GLSL 布局完全一致。对 sizeof 做 static_assert。

### 仅深度渲染通道的坑

没有颜色附件时，`VkRenderPassBeginInfo::clearValueCount` 只包含深度清除值。有些校验层在指定了颜色清除时会警告。阴影通道用深度清除 1.0（远）。通道之后，深度图像布局必须是 `DEPTH_STENCIL_READ_ONLY_OPTIMAL`，场景着色器才能采样。不匹配会产生 `-13` 风格的比较失败，或校验同步错误。

### 参考 shadow_depth.vert 走读

第 23–52 行实现完整变换：解包关节，带权重 / 关节守卫的蒙皮循环，乘 `model`，再乘 `lightViewProj`。不导出 varying。深度完全来自光栅器对裁剪空间 Z 的插值。这种极简让阴影顶点着色器快，也容易对照受光路径的蒙皮来验证。

和 `scene.vert` 做差异时，忽略法线 / 切线输出。阴影路径故意省掉它们，以降低寄存器压力和布局耦合。

### 单立方体阴影里程碑

放一个 `castsShadow` 的立方体和一盏方向光。抓 RenderDoc：阴影通道应正好一次索引绘制；深度纹理上是方形剪影。然后才打开 CSM、蒙皮和 PCF。这样把管线 / 布局 bug 和级联数学 bug 隔开。否则多个子系统同时改，调试时间会叠在一起。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 在哪里用它。

### 专用的 shadow_depth.vert

**概念：** 顶点着色器契约

**决定：** 专用的 shadow_depth.vert

**原因：** 不要为仅深度绘制去分支受光顶点着色器。瘦着色器让管线创建快，校验也清楚。

**Afire 中：** `shaders/shadow_depth.vert`，编译进方向光和点状光阴影管线。

### 每级联带 lightViewProj 的 ShadowPush

**概念：** 推送常量布局

**决定：** 每级联带 lightViewProj 的 ShadowPush

**原因：** 逐绘制的 `model` 加上逐级联的 `lightViewProj` 放在推送常量里，紧的投射循环里就不用动态 UBO 偏移。

**Afire 中：** GLSL 块 `ShadowPush` 对齐 C++ 的 `ShadowPushConstants`。

### 与场景通道相同的输入

**概念：** 共用顶点布局

**决定：** 与场景通道相同的输入

**原因：** 刚体网格共用布局；蒙皮路径的关节 / 权重属性 location 和 `scene.vert` 相同。

**Afire 中：** 创建阴影管线时引用 `VulkanSceneVertexLayout`。

### 可选的管线深度偏移

**概念：** 管线深度状态

**决定：** 可选的管线深度偏移

**原因：** 阴影通道管线上的斜率和常数深度偏移，补充接收侧的着色器偏移（第 8 章）。

**Afire 中：** 配置打开时，`VulkanDirectionalShadowPass` 创建管线会启用深度偏移。

### 调试先上 RenderDoc

**概念：** 跟着做的核对清单

**决定：** 调试先上 RenderDoc

**原因：** 改分割、偏移或 HDR 顺序之前，先从 ThreeDDemo 抓一帧已知良好的画面。每个里程碑对照通道列表和绑定的描述符做回归。

**Afire 中：** 演示 README 的抓帧说明；对照 Afire 的参考抓帧。

### 级联数学里的跟踪注释

**概念：** 矩阵与空间约定

**决定：** 级联数学里的跟踪注释

**原因：** Afire 在源码注释里记录 CPU→GPU 的阴影路径。约定变了，移植里对应的注释也要更新。

**Afire 中：** `VulkanDirectionalShadowCascadeMath.cpp` 第 13–20 行的管线跟踪。

## 4. 实现走读

按顺序做这些步骤。全书都在扩展同一套小引擎；Afire 是你可以构建、运行、对照差异的参考实现。

### 本章涉及的 Afire 文件

- `shaders/shadow_depth.vert`
- `src/afire/render/shadow/VulkanShadowCastDraw.cpp`
- `src/afire/render/shadow/VulkanDirectionalShadowPass.cpp`

### 步骤 1——读 shadow_depth.vert

顶点着色器用和受光通道相同的骨骼 SSBO 绑定，处理刚体和蒙皮两条路径。

*阴影推送常量和蒙皮*

```glsl
// shaders/shadow_depth.vert (lines 14–53)
layout(push_constant) uniform ShadowPush {
    mat4 model;
    mat4 lightViewProj;
    int useSkinning;
    int jointCount;
    int _sp0;
    int _sp1;
} sp;

void main() {
    vec3 worldPos;
    uvec4 inJoints = uvec4(
            floatBitsToUint(inJointsPacked.x),
            floatBitsToUint(inJointsPacked.y),
            floatBitsToUint(inJointsPacked.z),
            floatBitsToUint(inJointsPacked.w));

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
}
```

### 步骤 2——比较关节 SSBO 绑定

绑定 2 是蒙皮调色板。阴影通道和场景通道必须用同一个下标，否则蒙皮投射体的剪影会脱开。

*蒙皮 SSBO 绑定*

```glsl
// shaders/shadow_depth.vert (lines 10–12)
layout(std430, set = 0, binding = 2) readonly buffer SkinSSBO {
    mat4 bones[];
} skin;
```

### 步骤 3——顺着投射绘制辅助函数

Afire 把阴影绘制录制集中在 `VulkanShadowCastDraw`：过滤投射体，绑管线，推送常量，索引绘制。

*阴影投射绘制模块（打开文件，跟着 Record 调用）*

```cpp
// src/afire/render/shadow/VulkanShadowCastDraw.cpp (lines 1–40)
#include "afire/render/shadow/VulkanShadowCastDraw.hpp"

#include "afire/math/Matrix4.hpp"
#include "afire/render/lighting/SceneLightingProfile.hpp"
#include "afire/render/scene/VulkanSceneMeshDraw.hpp"

#include <cstring>

namespace Afire {

void RecordShadowCastMeshes(
        const VkCommandBuffer commandBuffer,
        const VkPipeline pipeline,
        const VkPipelineLayout pipelineLayout,
        const VulkanShadowRecordContext& ctx,
        const float lightViewProj[16],
        const std::uint32_t frameIndex) {
    if (!ctx.sceneParamsValid || ctx.scene == nullptr || ctx.vertexBuffer == VK_NULL_HANDLE ||
        ctx.indexBuffer == VK_NULL_HANDLE || pipeline == VK_NULL_HANDLE || pipelineLayout == VK_NULL_HANDLE) {
        return;
    }

    enum class ShadowGeom : std::uint8_t { None, StaticScene, CustomDynamic };

    const SceneMeshDrawBindings meshBindings{
            .staticVertexBuffer = ctx.vertexBuffer,
            .staticIndexBuffer = ctx.indexBuffer,
            .customVertexBuffer = ctx.customVertexBuffer,
            .customIndexBuffer = ctx.customIndexBuffer,
            .cubeIndexCount = ctx.cubeIndexCount,
            .planeIndexCount = ctx.planeIndexCount,
            .planeFirstIndex = ctx.planeFirstIndex,
            .cubeVertexOffset = ctx.cubeVertexOffset,
            .planeVertexOffset = ctx.planeVertexOffset,
            .customDrawPacked = ctx.customDrawPacked,
    };

    VulkanShadowPushConstants sh{};
    std::memcpy(sh.lightViewProj, lightViewProj, sizeof(sh.lightViewProj));

```

### 步骤 4——创建你的仅深度管线

移植时，对着**阴影渲染通道**句柄创建管线，不是 HDR 通道。顶点输入状态必须和场景网格布局完全一致。

用第三部分已有的 glslang 规则编译。

### 步骤 5——调试空阴影贴图

如果 RenderDoc 显示深度目标已清除但是空的：

1. 确认投射体 `castsShadow == true`。
2. 确认光视锥包住场景范围。
3. 临时关掉剔除模式，抓住反了的绕序。

### 步骤 6——单立方体证明

放一个立方体投射体、一盏方向光，抓阴影深度。打开 CSM 或 PCF 之前，应先看见剪影。

### 步骤 9——交叉核对 ShadowPush 的 sizeof

用 static_assert，以及有条件时用 SPIR-V 反射，核对 C++ 推送结构大小和 GLSL。136 字节的布局在移动端推送常量上限上很紧。

*ShadowPush 常量块*

```glsl
// shaders/shadow_depth.vert (lines 14–21)
layout(push_constant) uniform ShadowPush {
    mat4 model;
    mat4 lightViewProj;
    int useSkinning;
    int jointCount;
    int _sp0;
    int _sp1;
} sp;
```

## 5. 与引擎其余部分如何衔接

这个着色器和 `scene.frag` 里的 **PCF 采样**配对（第 4 章）。采样用的同一个 `worldToShadowClip` 必须对上这里的 `lightViewProj * model`，UV 还要加上级联图集变换。

**第三部分**的 std140 UBO 规则管着级联数组。**第八部分**的粒子通常不接收阴影。阴影和 HDR 通道稳定之前，校验层应保持打开。

## 6. 陷阱与调试

- **阴影通道里的 Z 冲突**——打开管线深度偏移，或调节近/远平面。
- **双面树叶**——可能只在阴影通道需要 `CULL_NONE`。
- **蒙皮网格配刚体阴影着色器**——网格塌掉；接上蒙皮（第 7 章）。
- **跳过 RenderDoc 的通道顺序检查**——真正的问题是通道顺序，却在矩阵 bug 上耗掉几小时。
- **级联矩阵上传被转置**——摄像机侧移时阴影水平滑动。

## 7. 练习

1. 为一个立方体渲染阴影通道；它移动时确认深度图像更新。
2. 比较推送常量范围的 `sizeof` 和 GLSL 的 `ShadowPush` 块。
3. 临时翻转剔除模式，观察绕序反了时丢失的投射体。
4. 抓一次绘制，确认没有绑定颜色附件。
5. 列出 `shadow_depth.vert` 和 `scene.vert` 的推送常量字段。

## 小结

阴影深度渲染是光视角的顶点变换，深度写入打开，没有颜色输出。Afire 和受光通道共用网格布局和蒙皮 SSBO 绑定。

---

下一章：[PCF 与级联](04-pcf-cascades-chi.md)。
