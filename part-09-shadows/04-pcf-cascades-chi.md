# PCF 与级联

> **跟着做的里程碑：** 打开 5×5 PCF 后，方向光太阳项在阴影边界上明显变软。

**你将学到：**

- 在场景片元着色器里用加权核实现百分比邻近过滤。
- 采样之前按**摄像机距离**选对级联。
- 在前向着色里把 PCF 权重和方向光衰减合在一起。

## 1. 我们要解决的问题

硬阴影比较会得到**阶梯状**边缘。有了 CSM，PCF 必须在**正确的图集子矩形**里采样，并用适合该级联的偏移，否则分割边界上会出现接缝和痤疮。

你将在受光片元着色器里实现 PCF，深度约定和阴影通道相同。

## 1b. 概念深挖——scene.frag 里的 PCF 与级联选择

### 按摄像机空间深度挑选级联

```glsl
// shaders/scene.frag (lines 88–108, concept)
float shadowCascadeViewDepth(vec3 worldPos) { /* view-space Z */ }
int selectShadowCascade(float viewDepth) {
    if (viewDepth <= ubo.cascadeSplits.x) return 0;
    if (viewDepth <= ubo.cascadeSplits.y) return 1;
    if (viewDepth <= ubo.cascadeSplits.z) return 2;
    return 3;
}
```

分割来自打进场景 UBO 的同一组 `ComputeSplitDistance` 值。图集 UV 重映射（`cascadeAtlasUv`）把归一化 UV 映射到合成阴影图集里正确的瓦片。

### 5×5 旋转 PCF 核

```glsl
// sampleSunShadowAtCascade (lines 147–168)
float depthBias = max(ubo.shadowParams.x, 1e-5) * (1.0 + 6.25 * g);
depthBias += ubo.shadowParams.y * 0.22 * g;
float refZ = clamp(proj.z - depthBias, 0.0, 1.0);
float rot01 = shadowPcfRotation01(gl_FragCoord.xy);
float sh = sampleSunShadowPcf(shadowMap, uv, refZ, texel, penumbraScale, rot01);
```

`g` 是掠射因子（N·L 低 → 核更宽）。逐像素旋转打散阴影贴图网格带来的轴对齐块状感。Spark 用 `sampler2D` 手工比较（不是 `sampler2DShadow`），以兼容 MoltenVK。

### 分割边界上的级联混合

```glsl
// blendSunShadowCascades (lines 172–197)
float wPrev = 1.0 - smoothstep(splitLow - blendLen, splitLow, viewDepth);
sh = mix(sh, shPrev, wPrev);
```

相邻级联在分割距离附近混合，藏住分辨率跳变。`ubo.timeGlobal.w` 的 `blendFrac` 控制混合宽度，可由阴影调节 UI 调。

## 2. 核心概念

### 硬比较与 PCF

单次深度测试得到阶梯状阴影边缘。**百分比邻近过滤（PCF）**用偏移 UV 做多次深度测试再平均，便宜地近似软半影。

### 3×3 PCF 核

```glsl
for (y = -1..1)
  for (x = -1..1)
    sum += (refDepth - bias <= sampleDepth) ? 1 : 0
return sum / 9
```

采样子矩形时，按级联图集缩放来缩放纹素尺寸。

### 级联选择

Spark 用摄像机到 `vWorldPos` 的**世界空间距离**，对照 `ubo.cascadeSplits`，不用视空间 Z。摄像机倾斜但不向前走时，距离阈值仍然直观。

```glsl
int selectShadowCascade(float distFromCamera) {
    if (distFromCamera <= ubo.cascadeSplits.x) return 0;
    if (distFromCamera <= ubo.cascadeSplits.y) return 1;
    if (distFromCamera <= ubo.cascadeSplits.z) return 2;
    return 3;
}
```

### 接收偏移

把常数偏移和与表面相对光的倾斜成比例的斜率项加在一起：

```glsl
bias = constant + slopeScale * (1.0 - dot(N, L))
```

偏移太大造成彼得潘（阴影脱离表面）；太小造成痤疮。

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

### 方向光 5×5 PCF 核

Spark 的太阳阴影用**高斯加权的 5×5 PCF**，并逐像素旋转，不是朴素的 3×3 轴对齐网格：

```glsl
float kShadowPcfW5[5] = float[](0.0625, 0.25, 0.375, 0.25, 0.0625);
```

`N·L` 低（掠射表面）时，`penumbraScale` 加宽核，终结线更软。`shadowPcfRotation01` 对片元坐标做哈希，旋转偏移向量，减轻阴影贴图光栅网格带来的方形条带。

### 为可移植性做手工比较

`layout(set=0, binding=3) uniform sampler2D shadowMap`，**不是** `sampler2DShadow`。Spark 手工比较深度（`refZ <= mapZ`），以兼容 MoltenVK 和 `VK_KHR_portability_subset`。硬件比较采样器在驱动之间行为不同；手工比较在 Spark 的目标上一致。

### 知道图集的 UV 映射

NDC 映射到 UV 之后，`cascadeAtlasUv` 套上 `ubo.cascadeAtlas[cascade]` 的缩放 / 偏移。PCF 边距夹紧用 `ubo.shadowParams.z` 的纹素尺寸。级联瓦片分辨率不同时要按比例缩放。PCF 核跨过图集沟槽时会采到相邻级联的纹素。加填充或夹紧边距（第 8 章）。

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

### main() 里的太阳阴影接入

`blendSunShadowCascades` 返回可见性 ∈ [0,1] 之后，方向光阴影乘到太阳 BRDF 项上。点状光在聚类循环里调用 `sampleSpotShadowAtSlot` / 点光变体，图集和偏移路径是分开的。`ubo.shadowParams.w` 总开关方向光阴影；推送的 `shadowFlags` 第 2 位按绘制开关接收。

### selectShadowCascade 的距离度量

Spark 按摄像机到 `vWorldPos` 的**欧氏距离**对照 `ubo.cascadeSplits` 选择级联，不用视空间 Z。向前走过分割时，距离阈值和美术直觉一致；视空间 Z 分割会在抬头 / 低头、人却没向前走时漂移。

伪彩色调试：在场景通道里临时把 `float(selectShadowCascade(dist)) / 3.0` 输出成 RGB。核对下标是否在 CPU 记下的分割距离处增加。

### 点状光 PCF 与方向光 PCF

方向光太阳在 `scene.frag` 里用 5×5 高斯加权核；点状光在 `punctual_shadows.glsl` 里用 3×3 旋转核。偏移公式不同：掠射乘数，聚光是 4.0，方向光是 6.25。不要把方向光偏移常数原样抄到点状光路径上，要在手电筒测试场景里重调。

### blendSunShadowCascades 细节

靠近分割边界时，Spark 用 `smoothstep`，在与分割距离 × `blendFrac` 成比例的带里，在级联 *i* 和 *i±1* 的阴影结果之间插值。最小混合长度 `kMinBlendM = 0.35` 米，分割很近时避免零宽度混合。代价：混合区每个像素最多三次完整 PCF。4K 加 5×5 核时注意 GPU 开销。

调试原始级联接缝时先临时关掉混合。分割和偏移稳定后再打开。

### shadowFadeEnd 距离淡出

`ubo.viewportSize.z` 存阴影淡出结束距离。超过之后，太阳阴影可见性插值到 1.0（完全受光），藏住远处山丘上低分辨率远级联的瑕疵。和 `timeGlobal.y` 的淡出起点比例配对。室外配置可以调地平线阴影的柔软程度，而不必整个关掉 CSM。

### 核旋转哈希

`shadowPcfRotation01` 对 `gl_FragCoord.xy` 做 sin / dot 的小数哈希。每像素每帧稳定，旋转 PCF 偏移核，打散和阴影贴图网格的轴对齐。没有旋转时，低太阳角度下平面上的 5×5 网格会露出方形图案。

点状光 PCF（`punctual_shadows.glsl`）用同一个哈希，各类光的瑕疵减轻方式一致。

### 硬比较基线

打开 PCF 之前，先做单次比较。阶梯状阴影边缘说明 UV 和深度约定是对的。再打开 5×5 核，变软，但阴影位置不动。如果硬比较的位置就是错的，PCF 只是把错误结果糊开。在已知光角度的篱笆网格或台阶几何上，永远先验证硬比较。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 在哪里用它。

### 默认 3×3 网格 PCF

**概念：** 硬比较与 PCF

**决定：** 默认 3×3 网格 PCF

**原因：** 先用规则核，结果可预测；点状光以后再升级到旋转泊松。

**Spark 中：** 场景片元里的方向光 PCF；点状光在 `punctual_shadows.glsl` 里用 `samplePunctualShadowPcf3`。

### 视空间深度阈值

**概念：** 级联选择

**决定：** 视空间深度阈值

**原因：** 用视空间 Z 的绝对值对照 UBO 分割距离。分割存在视空间时，摄像机朝向变化仍稳定。

**Spark 中：** `scene.frag` 根据 UBO 分割选择 `worldToShadowClip[cascade]`。

### UBO 的 shadowParams

**概念：** 接收偏移

**决定：** UBO 的 shadowParams

**原因：** 把常数项和斜率项放进场景 UBO，ImGui 滑条不用重编译就能调。

**Spark 中：** 方向光和点状光辅助函数都用 `ubo.shadowParams`。

### 共用的 GLSL include

**概念：** 3×3 PCF 核

**决定：** 共用的 GLSL include

**原因：** PCF 辅助函数放在 `scene.frag` 消费的 include 里，避免重复偏移数学。

**Spark 中：** 聚光 / 点光用 `shaders/punctual_shadows.glsl`；方向光辅助函数在场景着色 include 里。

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

- `shaders/punctual_shadows.glsl`
- `shaders/scene.frag`
- `src/spark/render/shadow/VulkanDirectionalShadowCascadeMath.cpp`

### 步骤 1——读点状光 PCF 辅助函数

Spark 逐像素旋转 PCF 核以减轻条带。研究防止图集边缘渗色的边距夹紧。

*旋转的 3×3 PCF*

```glsl
// shaders/punctual_shadows.glsl (lines 30–49)
float samplePunctualShadowPcf3(sampler2D map, vec2 uvCenter, float refZ, vec2 texel, float rot01) {
    float c = cos(rot01 * 6.28318530718);
    float s = sin(rot01 * 6.28318530718);
    mat2 rot = mat2(c, -s, s, c);
    float acc = 0.0;
    float wsum = 0.0;
    vec2 margin = texel * 2.0;
    vec2 uvC = clamp(uvCenter, margin, vec2(1.0) - margin);
    for (int j = -1; j <= 1; ++j) {
        for (int i = -1; i <= 1; ++i) {
            float w = 1.0;
            vec2 off = rot * (vec2(float(i), float(j)) * texel);
            vec2 suv = clamp(uvC + off, vec2(0.0), vec2(1.0));
            float mapZ = textureLod(map, suv, 0.0).r;
            acc += w * (refZ <= mapZ ? 1.0 : 0.0);
            wsum += w;
        }
    }
    return acc / max(wsum, 1e-5);
}
```

### 步骤 2——跟着聚光阴影 UV 的构建

透视除法、图集缩放 / 偏移、视口 Y 翻转，以及斜率缩放偏移，都发生在 PCF 循环之前。

*聚光阴影采样*

```glsl
// shaders/punctual_shadows.glsl (lines 51–73)
float sampleSpotShadowAtSlot(int slot, vec3 worldPos, vec3 N, vec3 L) {
    vec4 ls = punctualShadow.spotWorldToClip[slot] * vec4(worldPos, 1.0);
    if (ls.w <= 1e-5) {
        return 1.0;
    }
    vec3 proj = ls.xyz / ls.w;
    if (abs(proj.x) > 1.0 || abs(proj.y) > 1.0 || proj.z < 0.0 || proj.z > 1.0) {
        return 1.0;
    }
    vec2 uv = vec2(proj.x * 0.5 + 0.5, proj.y * 0.5 + 0.5);
    vec4 atlas = punctualShadow.spotAtlas[slot];
    uv = uv * atlas.zw + atlas.xy;
    if (ubo.viewportSize.w > 0.5) {
        uv.y = 1.0 - uv.y;
    }
    float gracing = 1.0 - clamp(dot(N, L), 0.0, 1.0);
    float depthBias = max(ubo.shadowParams.x, 1e-5) * (1.0 + 4.0 * gracing);
    depthBias += ubo.shadowParams.y * 0.18 * gracing;
    float refZ = clamp(proj.z - depthBias, 0.0, 1.0);
    vec2 texel = vec2(1.0 / 512.0);
    float rot01 = shadowPcfRotation01(gl_FragCoord.xy);
    return samplePunctualShadowPcf3(spotShadowMap, uv, refZ, texel, rot01);
}
```

### 步骤 3——在 scene.frag 里实现方向光 PCF

选定级联下标 `c` 之后：

1. 用 `worldToShadowClip[c]` 变换世界位置。
2. 在光视锥外面则提前返回。
3. 用 `cascadeAtlas[c]` 把 NDC 的 XY 映射到图集 UV。
4. 跑 PCF，并乘到太阳漫反射项上。

### 步骤 4——绑定阴影采样器

方向光阴影贴图绑在固定的描述符槽。在 RenderDoc 的管线视图里核对布局是否符合 `scene.frag` 的期望。

### 步骤 5——比较 1 次采样和 9 次采样

对篱笆网格或台阶边缘，先截硬比较，再打开 PCF。变软应看得见，太阳强度不变。

### 步骤 6——用 ImGui 调偏移

把 `shadowParams` 接到滑条上。找到能去掉平地痤疮、又不让阴影离开角色脚的值（第 8 章）。

### 步骤 9——研究 blendSunShadowCascades

级联混合降低接缝可见度。为了调试而关掉之前，先把整个函数读完。

*级联阴影混合的开头*

```glsl
// shaders/scene.frag (lines 167–179)
/** Soft blend between adjacent CSM cascades near split distances (hides resolution pops). */
float blendSunShadowCascades(float distCam, vec3 worldPos, vec3 N, vec3 Ld, float sunGracing) {
    int cascade = selectShadowCascade(distCam);
    float sh = sampleSunShadowAtCascade(cascade, worldPos, N, Ld, sunGracing);

    float blendFrac = clamp(ubo.timeGlobal.w, 0.001, 0.35);
    const float kMinBlendM = 0.35;

    if (cascade > 0) {
        float splitLow = ubo.cascadeSplits[cascade - 1];
        float blendLen = max(splitLow * blendFrac, kMinBlendM);
        float wPrev = 1.0 - smoothstep(splitLow - blendLen, splitLow, distCam);
        if (wPrev > 1e-4) {
```

## 5. 与引擎其余部分如何衔接

PCF 在 **HDR 场景通道**里、第 **10** 部分色调映射之前运行。**第八部分**的粒子通常不接收阴影。**第十一部分**的精灵可能用简化的接收，或根本不接收。路径分开。

**第三部分**的 std140 UBO 规则管着级联数组。**第八部分**的粒子通常不接收阴影。阴影和 HDR 通道稳定之前，校验层应保持打开。

## 6. 陷阱与调试

- **PCF 跨过图集沟槽**——从相邻级联渗色；在图集里加填充。
- **忘了接收偏移**——朝向光的平面上出现痤疮。
- **低分辨率贴图上核太大**——摩尔纹；把核和级联分辨率绑在一起。
- **跳过 RenderDoc 的通道顺序检查**——真正的问题是通道顺序，却在矩阵 bug 上耗掉几小时。
- **级联矩阵上传被转置**——摄像机侧移时阴影水平滑动。

## 7. 练习

1. 在篱笆网格上比较 1 次采样和 5×5 PCF 的截图。
2. 记下摄像机位置和 100 米外的级联下标。
3. 加斜率偏移滑条，为你的测试场景记下最终值。
4. 关掉级联混合，在 TerrainDemo 里找接缝。
5. 在平地上把 `shadowPcfRotation01` 可视化成伪彩色。

## 小结

PCF 通过平均深度比较来软化阴影边缘；CSM 加上级联选择和知道图集的 UV。Spark 把方向光和点状光的 PCF 辅助函数分开放在 GLSL include 里。

---

下一章：[点状光阴影](05-punctual-shadows-chi.md)。
