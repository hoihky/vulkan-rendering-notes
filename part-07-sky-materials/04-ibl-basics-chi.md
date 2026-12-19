# IBL 基础

> **跟着做的里程碑：** 金属球反射 HDR 天空；关掉 iblParams.w 之后环境高光消失。

**本章你会学会：**

- 说明 Afire 的 ibl.glsl 里漫反射和镜面 IBL 两项。
- 把天空提交得到的 iblEnvironmentLayer 接到场景 UBO 的 iblParams。
- 开关 IBL，观察金属和电介质的不同反应。

## 1. 我们要解决的问题

平坦的环境项会让金属看起来像塑料。**IBL** 从环境提供随方向变化的间接光，理想情况下就是你看见的那张天空等距柱状图，这样镜面反射才和背景对得上。

跟着做：把等距柱状图赋给天空的 MaterialComponent，让提交解析 `iblEnvironmentLayer`，再在一个金属测试球上打开 `ubo.iblParams.w`。

## 1b. 概念深挖 — Afire 里的分裂求和 IBL

### IBL 在近似什么

**基于图像的光照** 用环境贴图采样到的辐射取代平坦环境光。Afire 实现的是 **分裂求和近似**：

```text
Specular IBL ≈ prefiltered_env(N, R, roughness) × (F0 × brdf_lut.x + brdf_lut.y)
Diffuse IBL  ≈ irradiance(N) × baseColor × (1 - metallic)
```

漫反射沿 **表面法线** 采样环境；镜面沿 **反射向量** `R = reflect(-V, N)` 采样，模糊程度跟粗糙度有关。

### ibl.glsl 的入口

```glsl
// shaders/ibl.glsl (concept)
vec3 afireEvalSpecularIbl(sampler2DArray ldrTex, sampler2DArray hdrTex,
        vec3 n, vec3 v, vec3 baseColor, float metallic, float roughness, float occlusion) {
    if (ubo.iblParams.w < 0.5) return vec3(0.0);  // IBL disabled
    int layer = int(round(ubo.iblParams.x));
    // importance-sample GGX hemisphere, accumulate prefiltered radiance
    // sample BRDF LUT at (NdotV, roughness)
    return prefiltered * (f0 * brdf.x + brdf.y) * intensity * occlusion;
}

vec3 afireEvalDiffuseIbl(...) {
    vec3 irradiance = afireSampleEnvironment(ldrTex, hdrTex, n, layer, ...);
    return irradiance * baseColor * (1.0 - metallic) * intensity * occlusion;
}
```

### 从天空绘制自动解析环境

```cpp
// src/afire/scene/submit/SceneSubmitMaterial.cpp (lines 126–147)
void ResolveIblEnvironmentLayer(SceneRenderParams& params) noexcept {
    if (params.iblEnvironmentLayer >= 0) return;  // explicit override
    for (each draw d in params.draws) {
        if (d.skyMode != SceneSkyMode::None && d.textureLayer >= 0) {
            params.iblEnvironmentLayer = d.textureLayer;
            params.iblEnvironmentIsHdr = d.textureIsHdrLinear;
            params.iblEnvironmentUvScale = d.textureUvScale;
            return;
        }
    }
    params.iblEnvironmentLayer = -1;  // procedural env in shader
}
```

等距柱状图在天空的 `MaterialComponent` 上指定一次，道具上的金属就会自动反射同一张 HDR，不必再复制一层设置。

### 每帧打包 UBO

```cpp
// src/afire/render/scene/VulkanSceneUniformWriter.cpp (concept)
u.iblParams[0] = (float)scene.iblEnvironmentLayer;
u.iblParams[1] = scene.iblIntensity * (scene.iblEnvironmentIsHdr ? 0.4f : 1.0f);
u.iblParams[2] = scene.iblEnvironmentIsHdr ? 1.0f : 0.0f;
u.iblParams[3] = scene.iblEnabled ? 1.0f : 0.0f;
```

### 离线 BRDF LUT（绑定 12）

`VulkanIblBrdfLut` 在初始化时烘焙一张 512×512 的 Hammersley + GGX 积分纹理。片元着色器采样它，得到 `F0 × A + B` 的分裂求和项，不必每个像素在运行时做蒙特卡洛。

## 2. 核心概念

### 分裂求和 IBL 预览

**基于图像的光照** 用一张纹理近似无限远的环境辐射。Afire 的 `ibl.glsl` 沿 **N** 查环境得到漫反射辐照度；镜面则用重要性采样预滤波，再加上解析的 BRDF 近似（分裂求和）。

### 纹理数组里的等距柱状图

环境贴图和反照率住在同一个 `sceneTextures` 数组里。`afireSampleEquirect` 把方向映射到 `(phi, vEq)`，数学和 `scene.frag` 里天空等距柱状分支相同。

### 程序回退

`layer < 0` 时，`afireSampleProceduralEnv` 按方向的 Y 混合 `ubo.ambientColor` 和 `ubo.ambientSky`。没有 HDR 文件的场景仍然能得到随方向变化的间接光。

### iblParams UBO 闸门

`ubo.iblParams.w` 打开 IBL；`.x` 是环境层下标，`.y` 是强度。提交用第一张绑了纹理的天空绘制设置 `iblEnvironmentLayer`（`ResolveIblEnvironmentLayer`）。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Afire 落在哪里。

### scene.frag 里的共享函数

**概念：** 包含 ibl.glsl

**决策：** scene.frag 里的共享函数

**原因：** 天空采样和材质 IBL 用同一份实现，可见天空和光照不容易漂开。

**在 Afire 中：** `shaders/ibl.glsl`

### 自动把天空等距柱状图绑给 IBL

**概念：** ResolveIblEnvironmentLayer

**决策：** 自动把天空等距柱状图绑给 IBL

**原因：** 美术在天空 MaterialComponent 上指定一次纹理，金属就能拿到匹配的反射。

**在 Afire 中：** `src/afire/scene/SceneSubmitMaterial.cpp`

### IBL 打开时 mix(ambient, iblDiffuse, met)

**概念：** 替换一部分半球环境光

**决策：** IBL 打开时 mix(ambient, iblDiffuse, met)

**原因：** 避免平坦环境光和环境贴图算两次。金属表面更依赖 IBL。

**在 Afire 中：** `scene.frag` 的 IBL 集成（大约第 569–574 行）

### kIblSampleCount 的重要性 GGX 循环

**概念：** 16 次采样的预滤波

**决策：** kIblSampleCount 的重要性 GGX 循环

**原因：** 运行时预滤波，不必离线 mip 链。早期用 GPU 换更简单的资源管线。

**在 Afire 中：** `ibl.glsl` 的 afirePrefilterEnvironment

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Afire 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `shaders/ibl.glsl`
- `shaders/scene.frag`
- `src/afire/scene/SceneSubmitMaterial.cpp`

### 步骤 1 — 读 ibl.glsl 的入口

*等距柱状采样，以及程序环境回退。*

```glsl
// shaders/ibl.glsl (lines 10–30)
vec3 afireSampleEquirect(sampler2DArray tex, vec3 dir, int layer) {
    float phi = atan(dir.z, dir.x) / (2.0 * AFIRE_PI) + 0.5;
    phi = fract(phi);
    float mu = acos(clamp(dir.y, -1.0, 1.0)) / AFIRE_PI;
    float vEq = 1.0 - mu;
    return afireSrgbToLinear(textureLod(tex, vec3(phi, vEq, float(layer)), 0.0).rgb);
}

vec3 afireSampleProceduralEnv(vec3 dir) {
    vec3 horizon = ubo.ambientColor.rgb;
    vec3 zenith = ubo.ambientSky.rgb;
    float t = clamp(dir.y * 0.5 + 0.5, 0.0, 1.0);
    return mix(horizon, zenith, pow(t, 0.65));
}

vec3 afireSampleEnvironment(sampler2DArray tex, vec3 dir, int layer) {
    if (layer >= 0) {
        return afireSampleEquirect(tex, dir, layer);
    }
    return afireSampleProceduralEnv(dir);
}
```

*afireEvalSpecularIbl 和 afireEvalDiffuseIbl 由 ubo.iblParams.w 把关。*

```glsl
// shaders/ibl.glsl (lines 78–112)
vec3 afireEvalSpecularIbl(
        sampler2DArray tex,
        vec3 n,
        vec3 v,
        vec3 baseColor,
        float metallic,
        float roughness,
        float occlusion) {
    if (ubo.iblParams.w < 0.5) {
        return vec3(0.0);
    }
    int layer = int(round(ubo.iblParams.x));
    float intensity = ubo.iblParams.y;
    vec3 f0 = mix(vec3(0.04), baseColor, metallic);
    vec3 r = reflect(-v, n);
    float nDotV = max(dot(n, v), 0.001);
    vec3 prefiltered = afirePrefilterEnvironment(tex, r, roughness, layer);
    vec2 brdf = afireEnvBrdfApprox(roughness, nDotV);
    return prefiltered * (f0 * brdf.x + brdf.y) * intensity * occlusion;
}

vec3 afireEvalDiffuseIbl(
        sampler2DArray tex,
        vec3 n,
        vec3 baseColor,
        float metallic,
        float occlusion) {
    if (ubo.iblParams.w < 0.5) {
        return vec3(0.0);
    }
    int layer = int(round(ubo.iblParams.x));
    float intensity = ubo.iblParams.y;
    vec3 irradiance = afireSampleEnvironment(tex, n, layer);
    return irradiance * baseColor * (1.0 - metallic) * intensity * occlusion;
}
```

### 步骤 2 — 追环境层的解析

*ResolveIblEnvironmentLayer：第一张带 textureLayer 的天空绘制胜出。*

```cpp
// src/afire/scene/SceneSubmitMaterial.cpp (lines 59–70)
void ResolveIblEnvironmentLayer(SceneRenderParams& params) noexcept {
    if (params.iblEnvironmentLayer >= 0) {
        return;
    }
    for (std::size_t i = 0; i < params.draws.GetSize(); ++i) {
        const SceneDrawItem& d = params.draws[i];
        if (d.skyMode != SceneSkyMode::None && d.textureLayer >= 0) {
            params.iblEnvironmentLayer = d.textureLayer;
            return;
        }
    }
}
```

### 步骤 3 — 看光照路径里加上的 IBL

*PBR 路径把 iblDiffuse 混进环境光，再加上 iblSpecular。*

```glsl
// shaders/scene.frag (lines 569–574)
    vec3 iblSpecular = afireEvalSpecularIbl(sceneTextures, N, V, base, met, rough, occlusion);
    vec3 iblDiffuse = afireEvalDiffuseIbl(sceneTextures, N, base, met, aoAmb * occlusion);
    if (ubo.iblParams.w > 0.5) {
        ambient = mix(ambient, iblDiffuse, mix(0.55, 0.92, met));
        ambient *= mix(1.0, 0.12, met);
    }
```

### 步骤 4 — 在金属球上打开 IBL

```cpp
params.iblParams = {layerIndex, 1.0f, 0.f, 1.0f}; // w > 0.5 enables
```

在同一张天空等距柱状图下放一个镀铬 `MaterialComponent`（金属度约 1，粗糙度约 0.05）。

### 步骤 5 — 关掉 iblParams.w

对比金属球，它应该只剩半球环境光。先确认闸门有效，再去调强度。

### 步骤 6 — 里程碑：天空和 IBL 一致

有 HDR 天空贴图时，旋转相机应该同时更新可见背景和金属上的镜面高光，两者一致。

## 5. 它和引擎其余部分怎么接

**天空渲染模式** 登记天空 IBL 复用的等距柱状层。**MaterialComponent** 的金属度和粗糙度喂给分裂求和的镜面项。**第六部分** 的环境 UBO 字段在没有贴图时变成程序环境。

## 6. 坑与调试

- **sRGB 环境没有线性化** — 金属发闷；Afire 采样时用 afireSrgbToLinear。
- **IBL 开着，平坦环境光又全加上** — HDR 会爆；IBL 激活时 scene.frag 会把环境光混低。
- **层下标对不上** — iblParams.x 必须和 sceneTextures 下标一致；交给 ResolveIblEnvironmentLayer。
- **没有环境贴图** — 程序环境仍然能工作；核对渐变是否符合天空色调的美术方向。

## 7. 练习

1. 只关掉一条绘制项的 IBL。目前还不支持逐绘制；切换全局 `iblParams.w` 并记下效果。
2. 在球上把反射向量 R 可视化成颜色。
3. 记下 IBL 打开时 `scene.frag` 减弱了哪些环境 UBO 项。
4. 改天空等距柱状图的色调，确认共享同一层时金属和背景一起变。
5. 把 `iblIntensity` 设成 0.5，比较镀铬球上镜面高光的强度。

## 小结

ibl.glsl 提供漫反射和镜面的环境采样；提交从天空纹理解析 iblEnvironmentLayer，金属反射才和背景一致。

---

下一章：[MaterialComponent](05-material-component-chi.md)。
