# 色彩空间

> **跟着做的里程碑：** 反照率采样在进入 BRDF 之前经过 `sparkSrgbToLinear`；法线和 ORM 贴图保持线性。

**本章你会学会：**

- 区分 sRGB 编码的反照率与线性数据纹理。
- 解释 Spark 为何用 `R8G8B8A8_UNORM` 存储，并在着色器侧做伽马解码。
- 对太阳、天空和材质颜色一致地使用 `sparkSrgbToLinear`。
- 在 HDR 前向渲染里避免双重伽马校正。

## 1. 要解决的问题

人眼对亮度的感知是 **非线性** 的——像素值加倍，看起来并不是两倍亮。显示器和 PNG 文件把反照率编成 **sRGB**，好让 8 位用得更有效。基于物理的光照却必须在 **线性** 空间里加减和相乘辐射亮度。

两者混在一起就会出现：

- 又暗又浑的阴影（光照在伽马空间里被做了两次）
- 金属高光爆掉
- 混合光源时色调不对

Spark 把纹理存成 **UNORM**（线性的 0–1 字节），但把反照率美术当成 sRGB 编码，在片元着色器里经 `color_space.glsl` 解码。本章说明这份契约，以及它用在哪里。

### 给初学者的 sRGB 与线性

你的眼睛 **不是线性光度计**。屏幕上 0.5 的灰看起来像“中灰”，所含的物理光子却不到白的一半。显示器和 PNG 用 **sRGB 编码**，把感知亮度有效地塞进 8 位。

**光照数学必须在线性空间里算**——两盏灯相加应当让辐射亮度加倍，而不是错误地让感知亮度加倍。

```text
Wrong pipeline (common beginner bug):
  sample albedo (sRGB bytes treated as linear)
  × light intensity
  → muddy shadows, wrong highlights

Correct pipeline (Spark):
  sample albedo
  → sparkSrgbToLinear(albedo)   // decode to linear
  × BRDF lighting in linear
  → HDR outColor
  → tonemap → gamma encode for monitor
```

| 纹理类型 | 编码 | 着色器里解码？ |
|--------------|----------|-------------------|
| 反照率 / 基础色 | sRGB 文件 | **是** — `sparkSrgbToLinear` |
| 法线贴图 | 线性 | 否 |
| 金属度-粗糙度（ORM） | 线性 | 否 |
| HDR 自发光（RGBA32F） | 线性 HDR | 不做 sRGB 解码 |

**双重伽马 bug：** 已经解码过 sRGB 之后再做 `pow(color, 2.2)`，对比度会被洗掉。反照率采样时 **只解码一次**。

## 1b. 概念深入 — sparkSrgbToLinear 契约

### 存储与解释

GPU 图像用 `VK_FORMAT_R8G8B8A8_UNORM`——字节在采样器里线性映射到 0–1。美术文件却是 **sRGB 编码**。Spark 不为场景数组单独创建 `SRGB` 的 VkFormat；解码发生在 GLSL 里：

```glsl
// shaders/color_space.glsl
vec3 sparkSrgbToLinear(vec3 srgb) {
    vec3 lo = srgb / 12.92;
    vec3 hi = pow((srgb + vec3(0.055)) / vec3(1.055), vec3(2.4));
    return mix(lo, hi, step(vec3(0.04045), srgb));
}
```

这是精确的分段 sRGB 传递函数——不是单一的 `pow(x, 2.2)` 近似。

### scene.frag 里哪里要解码

| 采样 | 解码？ |
|--------|---------|
| 基础色 / 反照率层 | **是** — `sparkSrgbToLinear(texture(...).rgb)` |
| 法线贴图 | 否 — 存的是线性 |
| 金属度-粗糙度（ORM） | 否 |
| HDR 浮点自发光（`sceneHdrTextures`） | 否 |
| UBO 里的太阳 / 天空染色 | CPU 上已经写成线性 |

`gltf_pbr_extensions.glsl` 和 `ibl.glsl` 包含同一个辅助函数——一处定义，凡是采样反照率美术的地方解码都一致。

### CPU 侧的太阳和环境光保持线性

`ApplyTimeOfDayLighting` 或手动演示填入时，`SceneRenderParams::lightColor` 和 `ambientColor` 已经是线性 RGB。**不要** 对 UBO 颜色跑 `sparkSrgbToLinear`——只对源自 PNG/JPEG 美术的纹理采样做。

### 色调映射才是编码步骤（第十部分）

前向着色在 `outColor` 里累积线性 HDR。ACES 色调映射加上为交换链做的伽马编码发生在后处理通道——不在材质着色器里。采样时解码、显示时编码，才能避免本章警告的双重伽马发灰。

## 2. 核心概念

### sRGB 与线性（直觉）

| 空间 | 它表示什么 | 它住在哪里 |
|-------|-------------------|----------------|
| sRGB（已编码） | 文件里的感知颜色 | PNG、JPEG、Photoshop 导出 |
| 线性 | 物理辐射亮度 / 反射率 | GPU 光照数学 |

传递函数是分段的：

```text
linear = srgb / 12.92                    if srgb ≤ 0.04045
linear = ((srgb + 0.055) / 1.055)^2.4   otherwise
```

（着色器用归一化的 0–1 通道值，不是 0–255。）

### Spark 的存储决策

```cpp
// GPU image format
VK_FORMAT_R8G8B8A8_UNORM   // NOT SRGB8_ALPHA8
```

| 做法 | 优点 | 缺点 |
|----------|------|------|
| `SRGB8_ALPHA8` 格式 | 采样时硬件解码 | 同一格式用于法线 / ORM 是错的 |
| `UNORM` + 着色器解码 | 一张数组放下所有贴图类型 | 必须记住哪些贴图要解码 |

Spark 选择 **UNORM + 选择性解码**——反照率和天空美术要解码；法线、金属度-粗糙度、自发光数据不要。

### sparkSrgbToLinear 的实现

```glsl
vec3 sparkSrgbToLinear(vec3 srgb) {
    vec3 lo = srgb / 12.92;
    vec3 hi = pow((srgb + vec3(0.055)) / vec3(1.055), vec3(2.4));
    return mix(lo, hi, step(vec3(0.04045), srgb));
}
```

从 `color_space.glsl` 包含进 `scene.frag` 和天空路径。

### scene.frag 里解码发生的位置

**反照率基础色：**

```glsl
vec4 tex = texture(sceneTextures, vec3(vTexCoord, float(layer)));
base *= sparkSrgbToLinear(tex.rgb);
```

**等距柱状天空纹理：**

```glsl
skyCol = sparkSrgbToLinear(tex.rgb) * push.albedoTint.rgb;
```

**不解码：**

- 法线贴图 XYZ（切线空间向量）
- 打包的金属度-粗糙度通道
- 被当作线性 HDR 自发光遮罩的自发光贴图（Spark 在某些路径上对自发光贴图采样不做 sRGB，直接相乘——请核对：自发光贴图用原始 `.rgb` 相乘）

看自发光路径：

```glsl
emissiveT *= texture(sceneTextures, vec3(vTexCoord, float(el))).rgb;
```

自发光贴图通常是 **线性** 的（不是 sRGB）——跳过解码是对的。

### 一帧里的线性工作流

```text
sRGB file → CPU RGBA8 → GPU UNORM sample → sparkSrgbToLinear → BRDF → HDR float out
                                                                              ↓
                                                                    tonemap (Part VIII) → display sRGB
```

光照在着色器中途绝不转回 sRGB。`outColor` 在色调映射通道之前一直是线性 HDR。

### CPU 侧不做伽马校正

`Texture2D` 存的是 stb_image 的原始字节——加载时不做 pow(2.2)。**文件本身已经是 sRGB 编码**；字节表示的是编码值。着色器解码把管线补完。

### 常见的制作错误

| 错误 | 症状 |
|---------|---------|
| 在 Substance 里用线性画反照率 | 经过 `sparkSrgbToLinear` 后发灰——双重解码 |
| 导出器把法线贴图存成 sRGB | 光照不对，偏紫 / 偏绿 |
| ORM 用了 sRGB | 金属度通道被压扁 |
| 反照率跳过解码 | 材质又暗、对比又强 |

反照率按 sRGB 制作（美术工具的默认）。在导出器里把法线 / ORM 标成 **非颜色数据**。

### HDR 太阳和光源

`ubo.lightColor.rgb * ubo.lightColor.w` 是 **线性辐射亮度**——不是 sRGB。强度可以超过 1.0。不要让太阳颜色经过 `sparkSrgbToLinear`，除非你有意在 CPU 上把太阳颜色存成 sRGB 字节（Spark 没有这么做）。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 落在哪里。

### UNORM 数组，着色器解码

**概念：** 存储决策

**决策：** 整张场景数组用 `VK_FORMAT_R8G8B8A8_UNORM`

**原因：** 反照率、法线、MR、自发光层用一种格式；只在需要的地方解码。

**Spark 中：** `VulkanSceneTextureUploader`，头文件注释。

### 包含 color_space.glsl

**概念：** sparkSrgbToLinear

**决策：** 共享函数，不在每次采样处内联

**原因：** 一份正确实现；包含守卫防止符号重复。

**Spark 中：** `shaders/color_space.glsl`。

### 只对反照率和天空

**概念：** 解码发生的位置

**决策：** 对基础色和等距柱状天空做 `sparkSrgbToLinear`

**原因：** 美术纹理是 sRGB；数据贴图是线性。

**Spark 中：** `scene.frag` 的反照率和天空分支。

### 线性 HDR 场景输出

**概念：** 线性工作流

**决策：** 渲染通道结束前不做 `pow(color, 1/2.2)`

**原因：** 显示编码归色调映射通道（第八部分）。

**Spark 中：** HDR 颜色附件格式。

### 加载时 CPU 不做伽马

**概念：** CPU 侧

**决策：** stb 字节原样拷贝

**原因：** 字节已经表示文件格式里的 sRGB 编码。

**Spark 中：** `Texture2D::SetPixels`。

## 4. 实现走读

### 本章会碰到的 Spark 文件

- `shaders/color_space.glsl`
- `shaders/scene.frag`（反照率解析块）
- `include/spark/render/scene/VulkanSceneTextureUploader.hpp`（格式注释）

### 步骤 1 — 看出线性与跳过的差别

暂时注释掉反照率上的 `sparkSrgbToLinear`——场景会更暗、更硬。再恢复。

### 步骤 2 — 纯白反照率

`textureLayer = -1`，`albedoTint = (1,1,1)`。光照应当可预期——基础色是线性 1.0。

### 步骤 3 — 比较法线贴图

对法线采样做 sRGB 解码——光照会坏掉。确认法线路径用原始的 `.xyz * 2 - 1`，没有伽马。

### 步骤 4 — 渐变纹理测试

上传一张线性渐变（程序化，不是来自 sRGB 文件）——如果带着解码看起来不对，就把该层按 sRGB 制作，或跳过解码。

### 步骤 5 — 写下每张贴图的策略

给你的引擎做一张表：反照率 sRGB，法线线性，ORM 线性，自发光线性。

## 5. 与引擎其余部分的衔接

第 **6** 章在 `evalBRDF` 里把线性反照率乘上线性辐射亮度。第 **八** 部分把线性 HDR 色调映射到显示。第 **五** 部分的 IBL 在 `ibl.glsl` 里用类似的线性约定采样环境贴图。

色彩空间错误表现为“光照感觉不对”——先修伽马，再调光强。

## 6. 陷阱与调试

- **一切都太暗** — 反照率缺了 sRGB 解码。
- **一切都太亮 / 发灰** — 对线性数据纹理做了解码。
- **工具之间不一致** — Substance 线性导出对 Blender sRGB。
- **Alpha 通道** — sRGB 只解 RGB；直通 alpha 保持线性。
- **整张数组用 SRGB 格式** — 整张数组若是 SRGB，法线贴图会被错误解码。

## 7. 练习

1. 画出 `sparkSrgbToLinear(x)` 在 x ∈ [0,1] 上的曲线——和 `pow(x, 2.2)` 近似比较。
2. 同一张反照率，开解码和关解码各加载一次——截图看阴影终结线的差别。
3. 找出 Spark 着色器里所有 `sparkSrgbToLinear` 调用点（grep）。
4. 用一段话解释为什么太阳的 `lightColor` 跳过解码。
5. 如果只把反照率改成 `SRGB8_ALPHA8`，同一张图像里的法线贴图层会怎样？（不能共享一种数组格式——这强化了 Spark 的设计。）

## 小结

Spark 把场景纹理存成 UNORM，并在着色器里用 `sparkSrgbToLinear` 解码 sRGB 编码的反照率和天空美术。法线、金属度-粗糙度和自发光贴图按线性数据采样。BRDF 累积全部留在线性空间；显示伽马留给色调映射通道。

---

下一章：[漫反射光照](06-diffuse-lighting-chi.md)。
