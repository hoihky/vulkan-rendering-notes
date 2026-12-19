# 方向光 CSM

> **跟着做的里程碑：** 级联伪彩色调试里，下标 0 在摄像机近处，更大的下标在远处。

**你将学到：**

- 用稳定的正交光投影把视锥切成级联。
- 把各级联的深度视图打进一张图集。
- 把每级联的矩阵和图集 UV 矩形上传到场景 UBO。

## 1. 我们要解决的问题

一张正交阴影贴图盖住整个开放关卡，远处阴影会糊，近处分辨率又被浪费。**级联阴影贴图**渲染多张光空间深度图，各自对准视锥切片，再打进一张图集。

跟着 Afire 的 CPU 级联数学走，然后确认 GPU 每一帧收到对得上的 `worldToShadowClip` 和 `cascadeAtlas` 数组。

### 为什么一张阴影贴图不够（入门）

想象一张太阳阴影贴图用 2048×2048 纹素盖住整个开放世界。角色脚下每个纹素可能盖住**50 厘米**地面，阴影像粗块。几公里外的山用同一份纹素预算，分辨率浪费了。

**级联阴影贴图（CSM）**把摄像机视野切成**近、中、远**几片。每一片有自己的阴影贴图（或图集里的一块区域），正交光投影紧紧套住那一片：

```text
Camera frustum side view:

  near slice  ──► high-res shadow map (crisp character shadow)
  mid slice   ──► medium-res map
  far slice   ──► low-res map (distant hills)
```

片元着色器按像素离摄像机多远，选择采样哪一级联。

### Afire 里级联的逐步流程

1. **CPU：** 算摄像机视锥角的距离 → 用 λ 混合近/远，得到分割距离。
2. **CPU：** 对每一级联，建一个包住该视锥切片的正交光矩阵。
3. **CPU：** 把投影吸附到纹素网格（摄像机移动时减少阴影边缘闪烁）。
4. **GPU：** 每一级联做一次仅深度通道，画进图集区域。
5. **CPU：** 把 `worldToShadowClip[cascade]` 和图集 UV 矩形上传到场景 UBO。
6. **GPU：** 主通道片元着色器选择级联、采样深度、做 PCF。

初学者在调偏移之前，应先看级联**伪彩色调试**（Afire 演示 / RenderDoc），确认下标 0 在摄像机近处。

## 1b. 概念深挖——VulkanDirectionalShadowCascadeMath

### λ 混合的分割距离

```cpp
// src/afire/render/shadow/VulkanDirectionalShadowCascadeMath.cpp (lines 31–41)
float ComputeSplitDistance(float nearDist, float farDist, int splitIndex,
                           int splitCount, float lambda) {
    const float p = static_cast<float>(splitIndex) / static_cast<float>(splitCount);
    const float logSplit = nearDist * std::pow(farDist / std::max(nearDist, 1e-3F), p);
    const float uniSplit = nearDist + (farDist - nearDist) * p;
    return lambda * logSplit + (1.0F - lambda) * uniSplit;
}
```

λ = 0.5 把对数分割（近处分辨率更多）和均匀分割混在一起。Afire 用四级联。分割距离既喂给阴影通道的视口裁剪，也喂给 `ubo.cascadeSplits`，供片元着色器选择。

### 带纹素吸附的正交光拟合

```cpp
// ComputeWorldToShadowClip — frustum slice → light-space AABB (concept)
const Matrix4 lightView = Matrix4::LookAt(lightPos, center, up);
// accumulate frustum corners + ground grid in light view
// pad X/Y/Z, then snap minX/minY to texel grid:
minX = std::floor((minX - cx) / texelX) * texelX + cx;
```

把正交投影吸附到阴影贴图纹素边界，摄像机平移时能减少**阴影边缘闪烁**。地面角点取在 ±`kSceneGroundHalfExtent`，这样玩家附近的地形留在近级联里面。

### 对齐 Vulkan 深度约定的 Z 翻转矩阵

```cpp
// ShadowClipLinearZFlip() — maps OpenGL-style [0,1] depth to Vulkan [0,1] with reversed Z
static const Matrix4 k = [] {
    Matrix4 r = Matrix4::IdentityMatrix();
    r.m[10] = -1.0F;
    r.m[14] = 1.0F;
    return r;
}();
// worldToShadowClip = ZFlip * lightProj * lightView
```

同一矩阵既上传到场景 UBO，也经 `ShadowPushConstants.lightViewProj` 推给 `shadow_depth.vert`。两遍之间矩阵不一致是常见 bug 来源。

## 2. 核心概念

### 级联分割

一整张正交阴影贴图盖开放关卡，会浪费摄像机附近的纹素。**级联阴影贴图（CSM）**渲染多个光空间视锥，对准摄像机视锥的切片。

常见分割方案混合对数距离和均匀距离：

```text
λ = 0.5
split[i] = λ * (n * (f/n)^(i/C)) + (1-λ) * (n + (f-n)*i/C)
```

近级联纹素密度高；远级联盖到地平线。

### 正交光拟合

对每一片级联，把视锥角变到光空间，取轴对齐包围盒，并可选择**吸附纹素网格**，减少摄像机移动时的阴影闪烁。

```text
texelSize = (maxX - minX) / shadowMapRes
minX = floor(minX / texelSize) * texelSize
```

### 图集打包

多级联可以共用一张深度图像，用子矩形视口：

```text
┌─────────┬─────────┐
│ C0      │ C1      │
├─────────┼─────────┤
│ C2      │ C3      │
└─────────┴─────────┘
```

片元着色器用场景 UBO 里每级联的缩放 / 偏移，把光 UV 映射到图集坐标。

### Z 翻转约定

Vulkan 深度范围和引擎的投影约定，在阴影通道输出和场景比较之间必须一致。Afire 构建 `worldToShadowClip` 时乘一个线性 Z 翻转矩阵。CPU 和 GPU 保持同一约定。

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

### 实用的分割调节

室外场景通常在对数和均匀分割之间用 **λ = 0.5**。对数分配把级联集中在视差最大的摄像机附近；均匀分割避免最远级联用太少纹素盖住巨大的深度范围。

```text
i = cascade index (0 = nearest)
C = cascade count (Afire: 4)
n, f = practical near/far for split math (not always clip planes)
split[i] = λ * n * (f/n)^(i/C) + (1-λ) * (n + (f-n)*i/C)
```

编辑器里摄像机**远平面**变了，重新记下分割距离。美术最先在平地上的分割边界看到接缝。先用**两级联**调，再打开四级。伪彩色调试（第 4 章）按级联下标着色。

### 纹素吸附的稳定性

摄像机一动，光空间正交盒每帧都在平移。没有**纹素吸附**，量化后的深度图相对世界几何滑动，阴影边缘会闪：

```text
texelSize = (lightSpaceMax.x - lightSpaceMin.x) / atlasTileResolution
minX = floor(minX / texelSize) * texelSize
maxX = minX + texelSize * atlasTileResolution
```

在拟合视锥切片 AABB **之后**、在**光空间**里吸附。稳定的纹素网格用级联边界上轻微的阴影边缘抖动，换静态网格上大幅减少的游动。

### scene.frag 里的级联混合

Afire 在分割距离附近用摄像机距离上的 `smoothstep`，把相邻级联柔和混在一起。见 `scene.frag` 的 `blendSunShadowCascades`。UBO 字段 `timeGlobal.w` 存混合比例；光照配置上的 `cascadeBlendFraction` 是美术控制的重叠。

没有混合时，分割处的纹素分辨率跳变在地形上看起来像一条**尖锐的质量线**。混合对两次 PCF 结果加权，额外纹理抽头只发生在每条分割周围的窄带里。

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

### ComputeWorldToShadowClip 走读

Afire 用**逆视图投影**把 NDC 视锥角反投影，插值近/远切片边界，把世界点变到光空间，累积轴对齐的最小/最大，做纹素吸附，建正交投影，再乘 `ShadowClipLinearZFlip()` 和光视图矩阵。输出的 `worldToShadowClip` 是阴影通道推送常量和场景 UBO **两边**对级联下标 *i* 都必须共用的那份。

地面范围挂钩可以选择用场景地面 AABB 扩大包围。地形场景里，视锥边缘附近的阴影投射体就不会被正交盒裁掉。调试缺失的地形阴影时，看你这一关的地面范围扩展是否开着。

### 图集视口录制循环

每一级联用原点偏移进图集图像的 `vkCmdSetViewport`。瓦片大小通常是 2048 图集里的 1024。按实现，可以每级联子矩形清一次深度，也可以整张图集清一次。Afire 在每级联渲染通道开始时清除。裁剪必须和视口一致，避免绘制渗进相邻瓦片。

在 RenderDoc 里，四级联打开时，确认四个视口区域填满深度纹理的四个不同象限。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 在哪里用它。

### CPU 级联数学模块

**概念：** 级联分割

**决定：** CPU 级联数学模块

**原因：** 分割、光视图、正交投影和图集矩形都是纯函数，不靠 Vulkan 就能单测。

**Afire 中：** `src/afire/render/shadow/VulkanDirectionalShadowCascadeMath.cpp` 里的 `VulkanDirectionalShadowCascadeMath`。

### 视锥角反投影

**概念：** 正交光拟合

**决定：** 视锥角反投影

**原因：** 求逆摄像机视图投影，反投影 NDC 视锥角，变到光空间，再绕切片拟合正交盒。

**Afire 中：** `ComputeWorldToShadowClip` 从八个 NDC 角累积光空间包围。

### 一张深度图像，多个视口

**概念：** 图集打包

**决定：** 一张深度图像，多个视口

**原因：** 在很多驱动上比分开的图像更便宜。每级联用 `vkCmdSetViewport` 画进子矩形。

**Afire 中：** `VulkanDirectionalShadowPass::Record` 按图集视口偏移循环级联。

### 共用的 Z 翻转矩阵

**概念：** Z 翻转约定

**决定：** 共用的 Z 翻转矩阵

**原因：** 写阴影通道矩阵和把 `worldToShadowClip` 上传到场景 UBO 时，用同一次翻转。

**Afire 中：** `ShadowClipLinearZFlip()` 返回级联数学里用的静态矩阵。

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

- `src/afire/render/shadow/VulkanDirectionalShadowCascadeMath.cpp`
- `src/afire/render/shadow/VulkanDirectionalShadowPass.cpp`
- `src/afire/render/scene/VulkanSceneUniformWriter.cpp`

### 步骤 1——读级联数学的跟踪注释

Afire 记录了从光方向 → CPU 矩阵 → 阴影推送常量 → 场景片元比较的整条管线。改分割之前先读这条注释。

*阴影管线跟踪和 Z 翻转*

```cpp
// src/afire/render/shadow/VulkanDirectionalShadowCascadeMath.cpp (lines 13–29)
/*
 * Shadow pipeline trace (single directional cascade):
 * 1) VulkanSceneUniformWriter: lightDir = normalize(scene.lightDirectionWorld) — toward sun.
 * 2) ComputeWorldToShadowClip(...) per cascade → worldToShadowClip[i] = ZFlip * lightProj * lightView.
 * 3) VulkanDirectionalShadowPass::Record: same matrix in ShadowPushConstants.lightViewProj.
 * 4) scene.frag: light clip from vWorldPos; depth compare uses slope-scaled bias.
 * 5) scene.vert: transpose(inverse(mat3(model))) * n for non-uniform scale.
 */
const Matrix4& VulkanDirectionalShadowCascadeMath::ShadowClipLinearZFlip() noexcept {
    static const Matrix4 k = [] {
        Matrix4 r = Matrix4::IdentityMatrix();
        r.m[10] = -1.0F;
        r.m[14] = 1.0F;
        return r;
    }();
    return k;
}
```

### 步骤 2——研究分割距离公式

对数和均匀分割之间的 lambda 混合，是室外场景的默认起点。

*ComputeSplitDistance*

```cpp
// src/afire/render/shadow/VulkanDirectionalShadowCascadeMath.cpp (lines 31–41)
float VulkanDirectionalShadowCascadeMath::ComputeSplitDistance(
        const float nearDist,
        const float farDist,
        const int splitIndex,
        const int splitCount,
        const float lambda) noexcept {
    const float p = static_cast<float>(splitIndex) / static_cast<float>(splitCount);
    const float logSplit = nearDist * std::pow(farDist / std::max(nearDist, 1e-3F), p);
    const float uniSplit = nearDist + (farDist - nearDist) * p;
    return lambda * logSplit + (1.0F - lambda) * uniSplit;
}
```

### 步骤 3——跟着正交盒拟合

`ComputeWorldToShadowClip` 反投影视锥角，建光视图矩阵，在正交投影之前于光空间累积最小/最大。

*从视锥中心得到的光视图*

```cpp
// src/afire/render/shadow/VulkanDirectionalShadowCascadeMath.cpp (lines 43–86)
bool VulkanDirectionalShadowCascadeMath::ComputeWorldToShadowClip(
        const Matrix4& viewProj,
        const Vector3& lightDirectionWorldTowardLight,
        const float distNear,
        const float distFar,
        const std::uint32_t cascadeTileSize,
        Matrix4& outWorldToShadowClip) {
    Matrix4 invVp{};
    if (!viewProj.TryInvert(invVp)) {
        return false;
    }
    const Vector4 ndcCorners[8] = {
            {-1.0F, -1.0F, 0.0F, 1.0F},
            {1.0F, -1.0F, 0.0F, 1.0F},
            {1.0F, 1.0F, 0.0F, 1.0F},
            {-1.0F, 1.0F, 0.0F, 1.0F},
            {-1.0F, -1.0F, 1.0F, 1.0F},
            {1.0F, -1.0F, 1.0F, 1.0F},
            {1.0F, 1.0F, 1.0F, 1.0F},
            {-1.0F, 1.0F, 1.0F, 1.0F},
    };
    Vector3 center{};
    for (const Vector4& c : ndcCorners) {
        const Vector4 w = invVp * c;
        const float iw = (w.w != 0.0F) ? (1.0F / w.w) : 1.0F;
        center.x += w.x * iw;
        center.y += w.y * iw;
        center.z += w.z * iw;
    }
    constexpr float inv8 = 1.0F / 8.0F;
    center.x *= inv8;
    center.y *= inv8;
    center.z *= inv8;

    const Vector3 L = lightDirectionWorldTowardLight.Normalized();
    constexpr float kPullDist = 260.0F;
    const Vector3 lightPos = center + L * kPullDist;

    Vector3 up = Vector3::UnitY;
    if (std::fabs(Vector3::Dot(L, up)) > 0.95F) {
        up = Vector3::UnitX;
    }
    const Matrix4 lightView = Matrix4::LookAt(lightPos, center, up);

```

### 步骤 4——确认 UBO 上传路径

`directionalShadow` 准备好每帧状态之后，级联矩阵经 `sceneUniformWriter.Write` 流过去。调分割时在这里下断点，不要在片元着色器里下。

*统一缓冲写入包含阴影状态*

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 649–668)
void VulkanRenderer::WriteUniformBuffer(std::uint32_t frameIndex) {
    void* const uniformMapped = sceneDescriptors.UniformMapped(frameIndex);
    if (!sceneParamsValid || uniformMapped == nullptr) {
        return;
    }
    punctualShadow.PrepareAndUpload(frameIndex, pendingScene, resolvedLighting, punctualShadowFrameState);
    clusteredForwardLights.BuildAndUpload(
            frameIndex,
            pendingScene,
            resolvedLighting,
            presentSwapchain().extent);
    sceneUniformWriter.Write(
            uniformMapped,
            pendingScene,
            resolvedLighting,
            presentSwapchain().extent,
            directionalShadow,
            frameIndex,
            shadowFrameState);
}
```

### 步骤 5——用级联伪彩色调试

在场景片元着色器里临时加一种按级联下标着色的调试模式。摄像机向前走，视空间深度跨过分割阈值时下标应增大。

先在 1024² 图集里用**两级联**，再打开四级。

### 步骤 6——在 TerrainDemo 上验证

室外地形很快就会露出级联接缝和纹素密度问题。跑 Afire 的 **TerrainDemo**，抓 RenderDoc，量离摄像机 10 米和 200 米处的世界空间纹素尺寸。

## 5. 与引擎其余部分如何衔接

CSM 矩阵住在第三部分的帧 UBO 里。**第十二部分**的地形特别受益于玩家脚下近级联的细节。**第十部分**的 HDR 色调映射不改变级联选择。阴影在色调映射之前调制辐射亮度。

**第三部分**的 std140 UBO 规则管着级联数组。**第八部分**的粒子通常不接收阴影。阴影和 HDR 通道稳定之前，校验层应保持打开。

## 6. 陷阱与调试

- **级联之间的接缝**——各级联偏移不同；分割处略微重叠有帮助。
- **图集渗色**——PCF 核跨过边界时，加沟槽纹素或夹紧 UV。
- **每帧都移动太阳**——时间上不稳定；室外把光方向吸附或慢更新。
- **跳过 RenderDoc 的通道顺序检查**——真正的问题是通道顺序，却在矩阵 bug 上耗掉几小时。
- **级联矩阵上传被转置**——摄像机侧移时阴影水平滑动。

## 7. 练习

1. 只实现 2 级联，用伪彩色显示级联下标。
2. 摄像机远平面变化时记下分割距离。
3. 在 TerrainDemo 上量 10 米和 200 米处的纹素世界尺寸（米）。
4. 摄像机移动后，记下每个级联的 `cascadeAtlas[i]` 缩放 / 偏移。
5. 关掉纹素吸附，观察地面上的阴影游动。

## 小结

CSM 为视锥切片渲染多张光空间深度图，打进一张图集。Afire 在 CPU 的 `VulkanDirectionalShadowCascadeMath` 里计算分割和正交盒，并在场景通道之前上传矩阵。

---

下一章：[阴影深度着色器](03-shadow-depth-shader-chi.md)。
