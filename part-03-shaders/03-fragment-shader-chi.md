# 片元着色器基础

> **跟着做的里程碑：** 你能在 `scene.frag` 里追踪一个着色像素：从插值变量，经纹理取样，到 HDR 的 `outColor`。

**你将学会：**

- 光栅化如何交付片元，插值保证什么。
- 用每次绘制选择的层，从 `sampler2DArray` 采样。
- 组织一个前向 PBR 光照函数，包含方向光、点光源和 IBL 项。
- 把天空渲染当成特殊着色路径处理。

## 1. 要解决的问题

**片元着色器**对光栅化三角形生成的每个片元（覆盖样本）跑一次。它收到顶点着色器的**插值**值——位置、法线、UV——并必须产出写进颜色附件的颜色（可选地还有深度）。

Spark 的 `scene.frag` 不是教程里的 `gl_FragColor = vec4(1,0,0,1)`——它实现了：

- 天空模式（程序化渐变、等距柱状纹理、地面）
- 带 GGX 高光的金属-粗糙度 PBR
- 卡通和无光照着色模型
- 带级联的方向光阴影
- 分簇的点光和聚光
- 基于图像的光照（IBL）

你不会一次坐下来实现全部。本章教**结构**：输入、纹理绑定、着色分发和 HDR 输出——这样第 4 到第 7 部分的每个功能都有你已经理解的位置可放。

### 片元着色器做什么（入门）

顶点着色器把三角形角点放到屏幕上之后，**光栅器**用**片元**（潜在像素）填满三角形。片元着色器对每个片元运行，回答：

> “这个像素应该是什么颜色？”

对 Spark 里的受光网格，这包括：

1. **采样纹理**——在插值 UV 上取反照率、法线贴图、ORM。
2. **建立表面坐标系**——法线、切线、副切线，用来定光照方向。
3. **加上光**——太阳、点光、聚光（来自 UBO + SSBO）。
4. **应用阴影**——把深度和阴影贴图比较（第 9 部分）。
5. **加上环境**——IBL 反射（第 7 部分）。
6. **输出线性 HDR 颜色**——色调映射之前可以超过 1.0。

```text
One pixel's journey in scene.frag:
  vTexCoord → sample brick albedo
  vNormal + normal map → perturbed N
  N · L → diffuse term
  specular GGX → highlight
  shadow map → darken if occluded
  outColor = linear RGB (HDR)
```

### 为什么片元工作很贵

1000 个顶点的网格靠近相机、在 1080p 时，可能生成 **10 万以上片元**。所以：

- 纹理数组 + 推送常量层，胜过每次绘制重新绑定描述符。
- 分簇灯光（第 4 部分）限制每个像素考虑多少盏灯。
- 早期深度通道 / 剔除（第 12 部分）整段跳过看不见的像素。

作为初学者，先做**无光照贴图**输出（`outColor = texture(albedo)`），再打开完整 PBR。

## 1b. 概念深入——scene.frag 的材质解析与着色分发

### 阶段输入与 scene.vert 精确镜像

片元着色器用匹配的 location 和 `flat` 限定重新声明每一路插值变量：

```glsl
// shaders/scene.frag (lines 4–14)
layout(location = 0) in vec3 vWorldPos;
layout(location = 1) in vec3 vNormal;
layout(location = 2) in vec3 vAlbedo;
layout(location = 3) in vec2 vTexCoord0;
layout(location = 4) flat in int vTextureLayer;
// ... vMetallic, vRoughness, vEmissive, vTangent, vTexCoord1, vVertexColor
```

SPIR-V 链接会在创建管线时抓住类型或 location 不匹配——但只有你改了一个阶段之后两个都重编才会抓住。

### 受光路径用到的描述符绑定

```glsl
// shaders/scene.frag (lines 16–17, 19–21)
layout(set = 0, binding = 1) uniform sampler2DArray sceneTextures;
layout(set = 0, binding = 11) uniform sampler2DArray sceneHdrTextures;
#include "scene_ubo.glsl"
#include "scene_push.glsl"
```

绑定 0（`SceneUBO`）提供相机、太阳、阴影和簇元数据。绑定 1 是 LDR 纹理数组图集；绑定 11 存放自发光或天空内容的 HDR 环境层。推送常量选择数组层、贴图下标和着色模型，不必每次绘制重新绑定描述符。

### 光照之前先解析材质

`main()` 先处理天空（`push.skyMode != 0`），用 `gl_FragCoord` 和 `ubo.invViewProj` 为每个像素重建视线——不是用插值的 `vWorldPos`。对网格，基础颜色和 alpha 来自插值变量、推送色调，以及可选的纹理取样：

```glsl
// shaders/scene.frag (lines 435–454)
vec3 base = vAlbedo * vVertexColor.rgb;
float alpha = push.albedoTint.a * vVertexColor.a;
if (vTextureLayer >= 0) {
    vec4 tex = texture(sceneTextures, vec3(sparkMapUv(0), float(layer)));
    base *= sparkSrgbToLinear(tex.rgb);
    alpha *= tex.a;
}
if (push.alphaCutoff > 0.0 && alpha < push.alphaCutoff) {
    discard;
}
```

ORM 和法线贴图层使用单独的 `push.*MapLayer` 字段，以及 `gltf_map_uv.glsl` 里的 `sparkMapUv()` 辅助函数。

### 着色模型分发与 HDR 输出

三个运行时分支共用一个 SPIR-V 模块：

| `push.shadingModel` | `main()` 里的路径 |
|---------------------|------------------|
| 2 | 无光照——基础色 + 自发光，提前返回 |
| 1 | 卡通——分带漫反射、边缘光、点光源卡通循环 |
| 0 | PBR——`evalBRDF`、CSM 阴影、分簇灯光、IBL |

默认 PBR 路径累加太阳 BRDF、经 `accumulatePunctualPbr` 的点光源、环境光和 IBL 高光/漫反射，然后写出线性 HDR，不钳制：

```glsl
// shaders/scene.frag (lines 612–614)
vec3 color = ambient + Lo + iblSpecular + emissive;
outColor = vec4(color, alpha);
```

色调映射稍后在 `tonemap.frag`（第 10 部分）里做——除非在调试，否则不要在这里钳到 `[0,1]`。

## 2. 核心概念

### 片元与顶点

```text
Triangle (3 vertices)
    → rasterizer (fixed function)
        → N fragments (many per triangle)
            → fragment shader (programmable)
                → blend / depth test → framebuffer
```

| 属性 | 顶点着色器 | 片元着色器 |
|----------|---------------|-----------------|
| 调用次数 | 每个顶点一次 | 每个被覆盖样本一次 |
| 输入 | 顶点属性 | 插值变量 + `gl_FragCoord` |
| 输出 | `gl_Position`、插值变量 | `outColor`（Spark 默认不写 `gl_FragDepth`） |
| 导数 | 不适用 | 有 `dFdx`、`dFdy`，供选 mip |

透视校正插值在光栅化时把插值变量除以 `w`，再乘回来——投影正确时，`vWorldPos` 在三角形上保持世界空间线性。

### 让顶点输出与片元输入匹配

`scene.frag` 镜像 `scene.vert` 的 location：

```glsl
layout(location = 0) in vec3 vWorldPos;
layout(location = 1) in vec3 vNormal;
layout(location = 4) flat in int vTextureLayer;
```

类型、location 和 `flat` 限定在阶段之间必须完全一致。SPIR-V 链接在创建管线时抓住不匹配。

### 片元阶段的描述符绑定

```glsl
layout(set = 0, binding = 1) uniform sampler2DArray sceneTextures;
#include "scene_ubo.glsl"   // set 0, binding 0
```

| 绑定 | 类型 | 阶段用途 |
|---------|------|-------------|
| 0 | `SceneUBO`（std140） | 相机、灯光、阴影、簇 |
| 1 | `sampler2DArray` | 反照率、法线、MR、自发光层 |
| 2 | 蒙皮骨骼 SSBO | Spark 里仅顶点阶段 |
| 3+ | 灯光 SSBO | 片元分簇查找 |

片元着色器做重的纹理和光照工作——顶点着色器保持精简。

### 纹理数组层选择

Spark 把许多材质纹理打进一张 `2DArray` 图像，减少描述符折腾：

```glsl
int layer = clamp(vTextureLayer, 0, 15);
vec4 albedoTex = texture(sceneTextures, vec3(vTexCoord, float(layer)));
```

`vTextureLayer` 是 `flat`——一次绘制里所有片元用同一层。每次绘制的 `push.textureLayer` 从 C++ 设置这一层。

### 法线贴图与 TBN

`push.normalMapLayer >= 0` 时，片元着色器用 `vTangent`、`vNormal` 和切线手性（`vTangent.w`）建切线-副切线-法线矩阵。它采样法线贴图，变到世界空间，再重新归一化。这就是顶点着色器同时传递法线和切线的原因。

### PBR 微表面模型（概览）

Spark 的受光路径用带 GGX 法线分布的 Cook-Torrance 高光：

```glsl
float D_GGX(float NdotH, float roughness) { /* ... */ }
float G_Smith(float NdotV, float NdotL, float roughness) { /* ... */ }
vec3 F_Schlick(float cosTheta, vec3 F0) { /* ... */ }
```

| 符号 | 含义 |
|--------|---------|
| `N` | 着色法线（世界） |
| `V` | 朝向相机的视线 |
| `L` | 光线方向 |
| `H` | V 与 L 之间的半程向量 |
| `F0` | 法线入射处的菲涅尔（电介质 0.04，金属 = 反照率） |

漫反射用被 `(1 - metallic)` 调制的 Lambert 项；高光用 `F * D * G / (4 * NdotV * NdotL)`。

完整推导在第 4 部分；这里的课是**组合**：辅助函数在文件作用域，`main()` 编排材质解析 → 光照 → 准备好做色调映射的 HDR 输出。

### 着色模型分发

`push.shadingModel` 选择 BRDF 路径：

| 值 | 行为 |
|-------|----------|
| 0 | 金属-粗糙度 PBR |
| 1 | 卡通（分带漫反射 + 边缘光） |
| 2 | 无光照（只有反照率自发光） |

分发让许多材质类型共用一个着色器模块和一条管线——另一种做法是着色器变体（第 10 章）。

### 天空是片元的特例

`push.skyMode != 0` 时，`main()` 提前进入天空着色：

```glsl
vec2 ndc = vec2(sx * 2.0 - 1.0, sy * 2.0 - 1.0);
vec4 farH = ubo.invViewProj * vec4(ndc, 1.0, 1.0);
vec3 dir = normalize(farW - cam);
```

用 `gl_FragCoord` 和 `invViewProj` 重建**每个像素的视线**。大天空穹顶上插值的 `vWorldPos` 在相机旋转时会弯得不对——着色器里的注释明确写了这类 bug。

### HDR 输出

场景通道渲染到**浮点**颜色附件。`outColor` 可以超过 1.0——太阳盘、亮的自发光。色调映射在后面的通道（`tonemap.frag`，第 8 部分）。除非调试，否则不要在 `scene.frag` 里钳到 `[0,1]`。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 用在哪里。

### sampler2DArray 图集

**概念：** 纹理数组层选择

**决策：** 所有材质纹理一个绑定，每次绘制一层

**原因：** 描述符更新更少；纹理数组在 Vulkan 1.0 硬件上支持广泛。

**在 Spark 中：** `scene.frag` 绑定 1；CPU 为每个 `SceneDrawItem` 赋 `textureLayer`。

### 灯光和 IBL 用包含文件

**概念：** PBR 组合

**决策：** `#include "clustered_lights.glsl"`、`ibl.glsl`、`punctual_shadows.glsl`

**原因：** 让 `main()` 可读；与阴影通道共享代码；灯光结构布局只有一处来源。

**在 Spark 中：** 第 6 章讲包含图；CMake DEPENDS 列出全部头文件。

### 着色模型用整数，不用超级着色器的 `#ifdef`

**概念：** 着色模型分发

**决策：** 对 `push.shadingModel` 做运行时分支

**原因：** 一个 SPIR-V 模块，三条管线（不透明、透明、天空）——避免构建时的组合爆炸。

**在 Spark 中：** `SceneShadingModel.hpp` 记录枚举值。

### 天空射线来自 invViewProj

**概念：** 天空特例

**决策：** 每个片元重建方向，不从插值变量来

**原因：** 相机旋转时等距柱状保持稳定；用 `vWorldPos` 是已记录的真实 bug。

**在 Spark 中：** `scene.frag` 第 383–423 行。

### 不手工输出深度

**概念：** 片元与顶点

**决策：** 深度只来自光栅器（`gl_FragCoord.z`）；天空管线关掉深度测试

**原因：** 更简单；透明通道设 `depthWriteEnable = false`，而不是在着色器里玩深度技巧。

**在 Spark 中：** `VulkanScenePipeline` 的深度模板变体。

## 4. 实现走读

### 本章涉及的 Spark 文件

- `shaders/scene.frag`
- `shaders/scene.vert`（插值契约）
- `shaders/clustered_lights.glsl`、`ibl.glsl`、`color_space.glsl`
- `src/spark/render/scene/VulkanScenePipeline.cpp`（混合/深度变体）

### 步骤 1——用插值变量输出纯色

临时替换 `main()` 的函数体：

```glsl
outColor = vec4(vNormal * 0.5 + 0.5, 1.0);
```

重编 SPIR-V，跑演示——确认插值和阶段链接。

### 步骤 2——纹理采样

把已知的棋盘格绑到第 0 层。输出：

```glsl
outColor = texture(sceneTextures, vec3(vTexCoord, 0.0));
```

出现条纹就检查 UV 朝向（`stbi` 翻转）和 `VkSampler` 的寻址模式。

### 步骤 3——只有方向光

把分簇和 IBL 包含注释掉。用 `ubo.lightDir` 和 `ubo.lightColor` 实现 `NdotL` 漫反射：

```glsl
vec3 N = normalize(vNormal);
vec3 L = normalize(-ubo.lightDir.xyz);
float diff = max(dot(N, L), 0.0);
vec3 col = diff * ubo.lightColor.rgb * ubo.lightColor.a;
outColor = vec4(col, 1.0);
```

### 步骤 4——加上高光项

从 Spark 的辅助函数引入 `V`、`H` 和 `D_GGX`。在球上比较粗糙度 0.1 和 0.9。

### 步骤 5——逐步恢复包含

先重新启用 `punctual_shadows.glsl`，再 `clustered_lights.glsl`，再 `ibl.glsl`——每次构建一个，验证每一次添加。

### 步骤 6——天空模式测试

用 `skyMode = 1`（程序化）画天空穹顶。旋转相机——渐变应锁在地平线上。换成等距柱状层，确认没有漂动。

## 5. 与引擎其余部分的关系

**第 4** 章把 `SceneUniformGpu` 和这里用到的 `ubo` 字段对齐。**第 7** 章解释让不透明排在透明之前的深度状态。**第 4 部分**深入纹理格式和灯光结构。**第 8 部分**把 HDR 的 `outColor` 做色调映射以便显示。

片元着色器是**观感质量**所在——着色错了，顶点工作是看不见的。

## 6. 陷阱与调试

- **网格是黑的**——绑错了描述符集，或 `textureLayer = -1` 且回退反照率路径坏了。
- **光照呈刻面**——插值之后忘了 `normalize(vNormal)`；或法线贴图 TBN 没有正交化。
- **萤火虫**——高光除法没有 `max(denom, 1e-6)` 保护；Spark 会钳制分母。
- **伽马不对**——反照率纹理是 sRGB；光照之前用 `color_space.glsl` 里的 `sparkSrgbToLinear`。
- **着色器链接错误**——顶点与片元的插值类型不匹配；检查 `vTextureLayer` 上的 `flat`。

## 7. 练习

1. 把 `vRoughness` 可视化成灰度——在低模球上确认逐顶点插值是否平滑。
2. 用纯 Lambert 替换 PBR——量 FPS 差别（通常很小；片元受填充率限制）。
3. 输出 `length(fwidth(vTexCoord))`——看 mip 过滤会在哪里有帮助（第 4 部分）。
4. 在 CPU 上弄坏 `invViewProj`——观察天空射线损坏，而网格光照仍用插值变量。
5. 加一个调试模式：`if (push.shadingModel == 99) outColor = vec4(1,0,1,1);`——确认推送到达片元阶段。

## 小结

`scene.frag` 接收插值后的世界空间材质输入，按层采样 `sceneTextures`，并以前向光照求值，可选阴影、簇和 IBL。天空模式绕过网格光照，用 `invViewProj` 重建视线。输出是线性 HDR 颜色，留给后面的色调映射通道。逐步搭建：法线 → 纹理 → 方向光 → 完整 PBR → 包含文件。

---

下一章：[统一缓冲对象与 std140](04-ubo-std140-chi.md)。
