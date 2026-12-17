# 点状光阴影

> **跟着做的里程碑：** RenderDoc 里一盏聚光在地面上投下看得见的阴影。

**你将学到：**

- 用透视投影渲染聚光阴影贴图。
- 勾出点光的立方体阴影贴图。
- 把点状光阴影贴图和方向光 CSM 图集分开绑定。

## 1. 我们要解决的问题

方向光 CSM 盖住太阳；**聚光**和**点光**需要从光源原点出发的**透视**深度图。前向渲染器已经为着色循环点状光（第四部分）；第九部分加上可选的带阴影变体，由光的标志和阴影贴图槽开关。

Spark 把点状光阴影做成单独的通道对象，有自己的 SSBO 和采样器绑定。

## 1b. 概念深挖——VulkanPunctualShadowPass

### 聚光阴影：透视视锥对齐光锥

```cpp
// src/spark/render/shadow/VulkanPunctualShadowPass.cpp (lines 33–43)
Matrix4 BuildSpotShadowMatrix(const SceneSpotLight& spot) {
    const Vector3 target = spot.positionWorld + spot.directionWorld;
    const Matrix4 view = Matrix4::LookAt(spot.positionWorld, target, up);
    const float fovY = std::max(spot.outerConeRadians * 1.12F, 0.35F);
    const Matrix4 proj = Matrix4::PerspectiveVulkan(fovY, 1.0F, 0.08F, spot.range);
    return proj * view;
}
```

视场略宽于外锥（×1.12），阴影贴图边缘才不会裁掉有效光体积。聚光贴图打进 2×2 图集（`FillSpotAtlasUv`）。

### 点光：六个面的立方体贴图渲染

```cpp
// BuildPointFaceMatrices (lines 45–73)
static const Vector3 kFaceDirs[6] = { {1,0,0}, {-1,0,0}, {0,1,0}, {0,-1,0}, {0,0,1}, {0,0,-1} };
const Matrix4 proj = Matrix4::PerspectiveVulkan(HalfPi, 1.0F, nearZ, farZ);
// per face: view = LookAt(lightPos, lightPos + faceDir, faceUp)
```

每盏点光把六个 90° 透视面渲染进 `sampler2DArray`。光照评分（`LightScore`）挑出摄像机附近最亮的前 N 盏点状光，用掉阴影预算。

### PunctualShadowSSBO：和方向光图集分开

```glsl
// shaders/punctual_shadows.glsl (lines 9–28)
layout(std430, set = 0, binding = 6) readonly buffer PunctualShadowSSBO {
    uint numSpotShadows;
    mat4 spotWorldToClip[kMaxSpotShadowMaps];
    vec4 spotAtlas[kMaxSpotShadowMaps];
    mat4 pointFaceWorldToClip[kMaxPointShadowMaps][6];
    // ...
} punctualShadow;
layout(set = 0, binding = 7) uniform sampler2D spotShadowMap;
layout(set = 0, binding = 8) uniform sampler2DArray pointShadowMap;
```

方向光 CSM 用绑定 3；点状光阴影用绑定 6–8。`PrepareAndUpload` 在写场景 UBO 之前，每帧填这块 SSBO。

## 2. 核心概念

### 聚光阴影

聚光用一张**透视**深度图。形状和摄像机视锥一样，对齐聚光方向和外锥角。

### 点光阴影

点光传统上渲染**六个立方体面**（或用双抛物面近似、面数更少）。每个面从光源原点做 90° 透视投影。

### 阴影槽预算

每盏投射阴影的点状光都要一次通道加上内存。每帧封顶活动的带阴影光，按距离 / 优先级分配。Spark 在 GLSL 里用固定的聚光和点光槽上限。

### 与方向光图集分开

方向光 CSM 和点状光贴图的投影、偏移、图集布局都不同。绑在不同的描述符绑定上，不要硬塞进同一种图集方案。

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

### 聚光透视视锥

聚光用对齐世界空间局部 **−Z** 轴的**透视**投影。外锥角在着色衰减和阴影投影之间必须一致。不一致时，光会从锥边缘漏到阴影视锥外面。

每个聚光阴影槽在 `PunctualShadowSSBO` 里存 `spotWorldToClip` 和 `spotAtlas` 矩形。场景着色器经 `spotShadowSlotByLight[]` 把光下标映射到槽。

### 点光立方体面选择

点光渲染**六个 90° 透视面**，存在二维数组纹理里。`selectPointShadowFace` 按从光到片元的向量的主轴选面。这是标准的立方体贴图阴影。

```text
face 0/1: ±X   face 2/3: ±Y   face 4/5: ±Z
layer = pointBaseLayer[slot] + face
```

靠近光源原点时透视缩短会加重痤疮。偏移调节和方向光不同（第 8 章）。

### 阴影槽预算

Spark 每帧最多 **4 盏聚光**和 **2 盏点光**阴影贴图。玩法必须把槽分给最近的 `castsShadow` 光。每盏点状光都画阴影，帧时间会爆。打开整晚场景之前，先剖析只有 CSM，再加 1 盏聚光。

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

### PunctualShadowPass 的录制顺序

在 `RecordShadowMapPass` 里，点状光通道跑在方向光**之前**。聚光 / 点光图集先填好，描述符绑定 6–8 保持专用。`PrepareAndUpload` 填 SSBO 槽表，把聚类光下标映射到阴影槽。着色器在点状光 BRDF 累加时用 `spotShadowSlotByLight` 查找。

### 聚光图集布局

四张聚光阴影打进 1024² 图集，每块 512² 瓦片。`spotAtlas` 的 vec4 按槽存 UV 缩放 / 偏移。场景着色器在 PCF 之前把光裁剪 UV 转成图集 UV。点光阴影用 `sampler2DArray`，每个点光槽六层。`pointBaseLayer` 索引数组基址。

PrepareAndUpload 选出这一帧哪些光拿到槽。请求阴影的光超过 kMaxSpotShadowMaps 时打溢出日志。

### 锥角对齐

聚光着色用 `SceneSpotLight` 的外锥余弦；阴影投影的透视矩阵视场必须用同一个外角。轴对齐：Spark 用物体局部 **−Z** 作为世界空间的聚光方向。组件共用变换时，旋转 GameObject 会同时转着色和阴影视锥。

### VulkanPunctualShadowPass 的结构

点状光通道拥有和方向光 CSM 分开的渲染通道、图集图像和录制函数。`Record` 在 `SceneSpotLight` / `ScenePointLight` 数组里过滤 `castsShadow`，分配槽，用同一套 `shadow_depth.vert` 和 `RecordShadowCastMeshes` 按瓦片 / 面渲染深度。场景集上的描述符绑定 6–8 必须在场景通道录制之前填好。

移植时，先把**一盏聚光阴影**从头做到尾，再做点光立方体贴图。聚光是单个透视矩阵；点光每个槽要六个面矩阵。

### 着色器槽查找表

`spotShadowSlotByLight[kMaxClusteredSpotLights]` 把聚类光下标映射到阴影槽，或 −1。CPU 在 PrepareAndUpload 期间填；着色器在 PCF 之前检查槽，避免采样空的图集瓦片。溢出：第五盏要投射阴影的聚光来抢时，记日志并跳过。玩法应优先离摄像机最近的光。

### 内存脚印估算

四块 512² D32 聚光瓦片大约 4 MB；两张点光立方体 × 6 面 × 512² 大约 12 MB。点状光阴影内存可以和方向光图集相当。只做 2D 的游戏（第十一部分）关掉点状光阴影。只有太阳时 CSM 就够。用时间戳查询剖析：点状光录制增加的绘制调用等于活动阴影光 × 投射体数量。

### 手电筒聚光测试场景

最小的点状光阴影测试：聚光挂在摄像机上，外锥窄，一块地面接收体，一个投射立方体。打开四个聚光槽或点光立方体贴图之前，先确认透视深度通道、SSBO 槽 0 的分配，以及场景着色器的 PCF 分支。在目标 GPU 上量相对只有太阳基线的帧时间差。

### 点光阴影的面矩阵

每个点光阴影槽存六个 `pointFaceWorldToClip[slot][face]` 矩阵。CPU 对每盏点光渲染六遍，或用几何着色器 / 多视图的等价物。GPU 上按 `worldPos - lightPos` 的主轴选面。靠近光时透视走样很严重。提高贴图分辨率之前，先收紧近平面并加大偏移（第 8 章）。

Spark 把面存在二维数组层里。`pointBaseLayer[slot] + face` 索引绑定 8 的 `sampler2DArray pointShadowMap`。

### 与聚类前向的集成

点状光阴影查找发生在聚类光循环内部。只有分到阴影槽的光才付 PCF 代价。方向光太阳阴影是主太阳 BRDF 块里的另一条代码路径。经 `punctualShadowsEnabled` 全局关掉点状光阴影时，SSBO 仍可能上传。要省填充率，把录制通道整个跳过。

### 聚光阴影的 RenderDoc 验证

在 RenderDoc 里选聚光阴影通道的瓦片。深度应显示被锥视锥裁过的场景。场景通道的聚光 BRDF 绘制应在绑定 7 上、于 SSBO 槽 0 的图集矩形内的 PCF UV 处采样。SSBO 里的图集矩形和聚光阴影录制时用的视口不一致，点状光阴影会错位，这和方向光 CSM 质量无关。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 在哪里用它。

### 专用的点状光阴影通道

**概念：** 聚光阴影

**决定：** 专用的点状光阴影通道

**原因：** `VulkanPunctualShadowPass` 在方向光 CSM 之后录制聚光和点光深度绘制，共用仅深度管线和投射体过滤。

**Spark 中：** `RecordShadowMapPass` 里的 `punctualShadow.Record`。

### 立方体贴图数组层

**概念：** 点光阴影

**决定：** 立方体贴图数组层

**原因：** 六个面的渲染存在二维数组或兼容立方体的图像里；片元着色器按到片元的向量选面。

**Spark 中：** `pointShadowMap` 的 sampler2DArray，以及 `punctual_shadows.glsl` 里的 `selectPointShadowFace`。

### 固定的 SSBO 槽表

**概念：** 阴影槽预算

**决定：** 固定的 SSBO 槽表

**原因：** 上传 `spotLightIndex[]` 和 `pointLightIndex[]`，把聚类光映射到阴影槽。着色器按光下标查槽。

**Spark 中：** `punctual_shadows.glsl` 第 9–25 行的 `PunctualShadowSSBO`。

### 点状光贴图用绑定 7 和 8

**概念：** 与方向光图集分开

**决定：** 点状光贴图用绑定 7 和 8

**原因：** 描述符布局保持显式。场景着色器独立采样方向光贴图和点状光贴图。

**Spark 中：** `spotShadowMap` 绑定 7，`pointShadowMap` 绑定 8。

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

- `src/spark/render/shadow/VulkanPunctualShadowPass.cpp`
- `shaders/punctual_shadows.glsl`
- `src/spark/render/core/VulkanRenderer.cpp`

### 步骤 1——读点状光阴影 SSBO 布局

SSBO 携带槽数量、光下标映射、世界到裁剪矩阵，以及图集矩形。移植点状光阴影时镜像这份布局。

*点状光阴影 SSBO 和采样器*

```glsl
// shaders/punctual_shadows.glsl (lines 9–28)
layout(std430, set = 0, binding = 6) readonly buffer PunctualShadowSSBO {
    uint numSpotShadows;
    uint numPointShadows;
    uint punctualShadowEnabled;
    uint _psPad0;
    int spotLightIndex[kMaxSpotShadowMaps];
    int pointLightIndex[kMaxPointShadowMaps];
    int _psPad1[2];
    mat4 spotWorldToClip[kMaxSpotShadowMaps];
    vec4 spotAtlas[kMaxSpotShadowMaps];
    vec4 pointPosRange[kMaxPointShadowMaps];
    uint pointBaseLayer[kMaxPointShadowMaps];
    uint _psPad2[2];
    mat4 pointFaceWorldToClip[kMaxPointShadowMaps][6];
    int pointShadowSlotByLight[kMaxClusteredPointLights];
    int spotShadowSlotByLight[kMaxClusteredSpotLights];
} punctualShadow;

layout(set = 0, binding = 7) uniform sampler2D spotShadowMap;
layout(set = 0, binding = 8) uniform sampler2DArray pointShadowMap;
```

### 步骤 2——研究点光面选择

着色器按从光到片元的向量的主轴挑选立方体面。

*点光阴影面选择*

```glsl
// shaders/punctual_shadows.glsl (lines 75–90)
int selectPointShadowFace(int slot, vec3 worldPos) {
    vec3 toFrag = worldPos - punctualShadow.pointPosRange[slot].xyz;
    vec3 a = abs(toFrag);
    if (a.x >= a.y && a.x >= a.z) {
        return toFrag.x > 0.0 ? 0 : 1;
    }
    if (a.y >= a.z) {
        return toFrag.y > 0.0 ? 2 : 3;
    }
    return toFrag.z > 0.0 ? 4 : 5;
}

float samplePointShadowAtSlot(int slot, vec3 worldPos, vec3 N, vec3 L) {
    vec3 lightPos = punctualShadow.pointPosRange[slot].xyz;
    float range = max(punctualShadow.pointPosRange[slot].w, 1e-3);
    vec3 toFrag = worldPos - lightPos;
```

### 步骤 3——顺着 PrepareAndUpload

点状光阴影矩阵在统一缓冲写入期间上传，早于场景录制。

*场景 UBO 之前的点状光阴影上传*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 649–655)
void VulkanRenderer::WriteUniformBuffer(std::uint32_t frameIndex) {
    void* const uniformMapped = sceneDescriptors.UniformMapped(frameIndex);
    if (!sceneParamsValid || uniformMapped == nullptr) {
        return;
    }
    punctualShadow.PrepareAndUpload(frameIndex, pendingScene, resolvedLighting, punctualShadowFrameState);
    clusteredForwardLights.BuildAndUpload(
```

### 步骤 4——先实现一盏聚光阴影

用手电筒风格的聚光跟着摄像机。加立方体面之前，先确认透视视锥、深度通道和场景着色器分支。

### 步骤 5——封顶带阴影的光

每帧把阴影槽分给最近的、会投射阴影的聚光 / 点光。请求超过 `kMaxSpotShadowMaps` 时记日志。

### 步骤 6——剖析通道开销

量 GPU 时间：只有方向光 CSM，对比再加 1 次聚光阴影通道。内存预算：四张 1024² 聚光贴图的深度大约 16 MB。

### 步骤 9——读点状光阴影 SSBO

槽表和图集矩形上传到绑定 6。移植时镜像布局。

*PunctualShadowSSBO 布局*

```glsl
// shaders/punctual_shadows.glsl (lines 9–25)
layout(std430, set = 0, binding = 6) readonly buffer PunctualShadowSSBO {
    uint numSpotShadows;
    uint numPointShadows;
    uint punctualShadowEnabled;
    uint _psPad0;
    int spotLightIndex[kMaxSpotShadowMaps];
    int pointLightIndex[kMaxPointShadowMaps];
    int _psPad1[2];
    mat4 spotWorldToClip[kMaxSpotShadowMaps];
    vec4 spotAtlas[kMaxSpotShadowMaps];
    vec4 pointPosRange[kMaxPointShadowMaps];
    uint pointBaseLayer[kMaxPointShadowMaps];
    uint _psPad2[2];
    mat4 pointFaceWorldToClip[kMaxPointShadowMaps][6];
    int pointShadowSlotByLight[kMaxClusteredPointLights];
    int spotShadowSlotByLight[kMaxClusteredSpotLights];
} punctualShadow;
```

## 5. 与引擎其余部分如何衔接

点状光阴影和 CSM 共用**投射体列表**和**仅深度管线**（第 3 章）。**第十一部分**的 2D 游戏可以整个关掉点状光阴影。**第十部分**的 HDR 不改变阴影通道顺序。

**第三部分**的 std140 UBO 规则管着级联数组。**第八部分**的粒子通常不接收阴影。阴影和 HDR 通道稳定之前，校验层应保持打开。

## 6. 陷阱与调试

- **聚光角度不匹配**——着色锥和阴影投影不一致，锥边缘漏光。
- **点光痤疮**——透视走样；用更大的偏移，近平面要小心。
- **所有光都画阴影**——帧时间爆炸；优先离摄像机最近的。
- **跳过 RenderDoc 的通道顺序检查**——真正的问题是通道顺序，却在矩阵 bug 上耗掉几小时。
- **级联矩阵上传被转置**——摄像机侧移时阴影水平滑动。

## 7. 练习

1. 为跟着摄像机的手电筒实现一盏聚光阴影。
2. 在调试绘制里把聚光阴影视锥画成线框。
3. 量 GPU 时间：只有 CSM，对比加 1 次聚光阴影通道。
4. 列出 Spark GLSL 里的 `kMaxSpotShadowMaps` 和 `kMaxPointShadowMaps`。
5. 比较点状光 3×3 PCF 的偏移常数和方向光 5×5。

## 小结

聚光用一张透视深度图；点光需要多面立方体渲染。Spark 在 `RecordShadowMapPass` 里调度点状光通道，GLSL 里用固定槽表。

---

下一章：[投射与接收标志](06-shadow-flags-chi.md)。
