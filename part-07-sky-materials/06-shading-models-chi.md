# 着色模型

> **跟着做的里程碑：** 同一盏太阳和点光源下，PBR 球和卡通球并排。

**本章你会学会：**

- 在 `SceneShadingModel::LitPbr` 和 `ToonCel` 上分支片元着色。
- 从 `MaterialComponent` 配置卡通色带、边缘光和包裹漫反射。
- 说明每条路径用哪些光照特性（IBL、点光源、天空补光）。

## 1. 我们要解决的问题

写实 PBR 和风格化赛璐珞共享同一份网格、纹理取样和阴影可见性。它们只在 **N·L** 和镜面怎么积分上分道。按美术风格复制渲染通道或管线，既难维护，也会打碎合批。

引擎应该 **按材质** 选择着色模型，在 `scene.frag` 里用一个推送常量分支。跟着做：放两个相同的球，一个设 `LitPbr`，一个设 `ToonCel`，调色带，直到同一盏太阳和点光源下赛璐珞读起来干净利落。

## 1b. 概念深挖 — scene.frag 里的 Cook-Torrance PBR

### evalBRDF — LitPbr 的核心

Afire 的 PBR 路径用 GGX 法线分布、Smith 几何项和 Schlick 菲涅尔：

```glsl
// shaders/scene.frag (lines 203–237)
vec3 evalBRDF(vec3 N, vec3 V, vec3 L, vec3 baseColor, float metallic, float roughness,
        vec3 radiance, float wrapNL) {
    float rawNL = dot(N, L);
    float NdotL = (wrapNL > 1e-5) ? max((rawNL + wrapNL) / (1.0 + wrapNL), 0.0) : max(rawNL, 0.0);
    if (NdotL <= 0.0) return vec3(0.0);

    vec3 H = normalize(V + L);
    float rough = clamp(roughness, 0.04, 1.0);
    vec3 F0 = mix(vec3(0.04), baseColor, metallic);
    vec3 F = F_Schlick(max(dot(V, H), 0.0), F0);

    float D = D_GGX(max(dot(N, H), 0.0), rough);
    float G = G_Smith(max(dot(N, V), 0.001), max(rawNL, 0.0), rough);
    vec3 specular = (D * G * F) / max(4.0 * NdotV * max(rawNL, 1e-4), 1e-6);

    vec3 kD = (1.0 - F) * (1.0 - metallic);
    vec3 diffuse = kD * baseColor / PI;
    return (diffuse * NdotL + specular * max(rawNL, 0.0)) * radiance;
}
```

**能量守恒：** `kD = (1-F) × (1-metallic)`。金属没有漫反射项；电介质的 F0 大约是 0.04。

### LitPbr 的输出组装

```glsl
// shaders/scene.frag (concept — after toon early-out)
vec3 sunBrdf = evalBRDF(N, V, Ld, base, met, rough, sunRad, sunDiffuseWrap);
Lo += sunBrdf * sunShadow;
accumulatePunctualPbr(N, V, base, met, rough, Lo);  // clustered point/spot lights
vec3 iblSpecular = afireEvalSpecularIbl(...);
vec3 iblDiffuse = afireEvalDiffuseIbl(...);
vec3 color = ambient + Lo + iblSpecular + emissive;
afireApplyTransmission(...);  // KHR_materials_transmission
outColor = vec4(color, alpha);
```

### 卡通路径 — 量化 N·L 之后返回

```glsl
// shaders/scene.frag (lines 504–527)
if (push.shadingModel == 1) {
    float b = clamp(float(push.toonDiffuseBands), 2.0, 8.0);
    float steppedNL = floor(ndl * b + 1e-4) / max(b - 1.0, 1.0);
    vec3 sunDiffuse = base * (1.0 - met * 0.92) * steppedNL * sunRad * sunShadow;
    // hard spec band + view rim ...
    Lo = sunDiffuse + specCol + rimCol;
    accumulatePunctualToon(...);
    outColor = vec4(ambient + Lo + emissive, alpha);
    return;  // skip IBL specular entirely
}
```

### CPU 接到推送常量

```cpp
// VulkanSceneOpaquePass.cpp (concept)
push.shadingModel = static_cast<std::int32_t>(d.shadingModel);
push.toonDiffuseBands = std::clamp(d.toonDiffuseBands, 2, 8);
push.toonRimIntensity = d.toonRimIntensity;
push.toonRimPower = d.toonRimPower;
```

## 2. 核心概念

### 一条管线，着色器里分支

Afire 保持 **一条** 受光图形管线（`pipelineLit`），在 `scene.frag` 里用 `push.shadingModel` 切换着色。PBR 用 Cook-Torrance 的 `evalBRDF`；卡通用分带的包裹漫反射、阶梯镜面和视线边缘光。

| 阶段 | 两边共享 | 仅 PBR | 仅卡通 |
|-------|----------------|----------|-----------|
| 反照率采样 | ✓ | | |
| ORM 解包 | ✓ | | |
| 法线贴图 TBN | ✓ | | |
| CSM 太阳阴影 | ✓ | | |
| 太阳的 `evalBRDF` | | ✓ | |
| 阶梯 N·L 色带 | | | ✓ |
| `accumulatePunctualPbr` | | ✓ | |
| `accumulatePunctualToon` | | | ✓ |
| 半球环境光 | ✓（混合方式不同） | | |
| `afireEvalSpecularIbl` | | ✓ | |
| 天空光半影补光 | | ✓ | |

### 共享的取样阶段

两条路径在分支之前用同样的方式采样反照率、ORM、法线贴图，并建立世界空间的 **N**。只有光照积分不同。阴影在两种模型里都乘太阳项；点光源调用各自的累加辅助函数。

### 来自材质的卡通参数

| 字段 | 作用 |
|-------|------|
| `toonDiffuseBands` | 量化包裹漫反射（推送里夹到 2–8） |
| `toonRimPower` | 视线边缘光的衰减指数 |
| `toonRimIntensity` | 边缘光亮度缩放 |

PBR 忽略这些字段；卡通完全忽略 IBL 镜面。

### IBL 只给 PBR

卡通路径用半球环境补光，在 `afireEvalSpecularIbl` 之前就退出。风格化角色保持干净，没有油亮的环境反射。这是设计，不是疏忽。

### 提前返回的结构

```text
scene.frag main():
  sky early-out (push.skyMode != 0)
  fetch albedo, ORM, build N
  if (push.shadingModel == ToonCel) { … punctual toon … return; }
  // PBR continues: evalBRDF, skylight fill, punctual PBR, IBL
```

把卡通放在提前返回的块里，PBR 路径就不必嵌套一长串 `else`。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Afire 落在哪里。

### 绘制项上的 uint8 → 推送常量

**概念：** `SceneShadingModel` 枚举

**决策：** 每条绘制一个紧凑的 `uint8`，再拷进推送块

**原因：** 还没有 SPIR-V 特化常量；按绘制切换很便宜。

**在 Afire 中：** `SceneShadingModel.hpp`、`VulkanSceneOpaquePass.cpp`

### `if (shadingModel == 1) { … return; }`

**概念：** 片元主函数里卡通在 PBR 之前

**决策：** 共享取样之后提前返回

**原因：** PBR 路径保持线性；卡通自己管环境混合。

**在 Afire 中：** `scene.frag` 大约第 504–549 行

### N·L 上的 `sunDiffuseWrap`

**概念：** 卡通的包裹漫反射

**决策：** 量化色带之前先软化明暗交界

**原因：** 避免曲面上出现单级硬切的赛璐珞。

**在 Afire 中：** `scene.frag` 卡通太阳块

### 两条路径都乘 `sunShadow`

**概念：** 共享的阴影相乘

**决策：** 赛璐珞角色仍然接收 CSM

**原因：** 风格化作用在受光项上，不作用在可见性上。

**在 Afire 中：** `scene.frag` 的 `sunShadow` 计算

## 4. 实现走读

### 本章会碰到的 Afire 文件

- `shaders/scene.frag`
- `include/afire/render/scene/SceneShadingModel.hpp`
- `src/afire/render/scene/VulkanSceneOpaquePass.cpp`
- `src/afire/demo/ToonShadingDemo.cpp`（可选对照）

### 步骤 1 — 找到着色分支

*卡通路径：分带漫反射、镜面边缘、边缘高光。*

```glsl
// shaders/scene.frag (lines 504–527)
    /** Toon/cel: banded wrap diffuse, hard spec band, view rim (push.toon*). */
    if (push.shadingModel == 1) {
        float b = clamp(float(push.toonDiffuseBands), 2.0, 8.0);
        float denom = max(b - 1.0, 1.0);
        float rawNL = dot(N, Ld);
        float ndl = max((rawNL + sunDiffuseWrap) / (1.0 + sunDiffuseWrap), 0.0);
        float steppedNL = floor(ndl * b + 1e-4) / denom;

        vec3 sunDiffuse = base * (1.0 - met * 0.92) * steppedNL * sunRad * sunShadow;

        vec3 Hs = normalize(V + Ld);
        float nh = max(dot(N, Hs), 0.0);
        float gloss = mix(120.0, 14.0, rough);
        float specTerm = pow(nh, gloss);
        float specEdge = smoothstep(0.22, 0.30, specTerm);
        vec3 specTint = mix(vec3(0.06), vec3(1.0), met);
        vec3 specCol = specTint * specEdge * max(rawNL, 0.0) * sunRad * sunShadow * 0.7;

        float nv = clamp(dot(N, V), 0.0, 1.0);
        float rimAmt = pow(1.0 - nv, max(push.toonRimPower, 0.35));
        vec3 rimCol =
                rimAmt * clamp(push.toonRimIntensity, 0.0, 4.0) * mix(vec3(0.32, 0.48, 1.0), sunRad, 0.45) * steppedNL;

        Lo = sunDiffuse + specCol + rimCol;
```

### 步骤 2 — 对照 PBR 路径的延续

*PBR 的 `evalBRDF`、点光源累加、IBL 混合。*

```glsl
// shaders/scene.frag (lines 552–574)
    vec3 sunBrdf = evalBRDF(N, V, Ld, base, met, rough, sunRad, sunDiffuseWrap);
    Lo += sunBrdf * sunShadow;
    float skyFill = (1.0 - sunShadow) * (0.11 + 0.14 * sunGracing);
    vec3 skyHue = mix(ambGround, ambSkyBase, 0.72);
    float ndUp = max(dot(N, vec3(0.0, 1.0, 0.0)), 0.0);
    Lo += base * (1.0 - met) * (1.0 / PI) * ndUp * skyHue * skyFill * max(length(sunRad), 1e-4);

    accumulatePunctualPbr(N, V, base, met, rough, Lo);

    float hemi = clamp(N.y * 0.5 + 0.5, 0.0, 1.0);
    vec3 ambTint = mix(ambGround, ambSkyBase, hemi);
    vec3 ambient = ambTint * base * mix(1.0, 0.35, met);
    ambient += ubo.ambientProbe.rgb * ubo.ambientProbe.w * base * mix(0.35, 0.12, met);
    float aoAmb = mix(0.74, 1.0, pow(clamp(dot(N, V), 0.0, 1.0), 0.58));
    ambient *= aoAmb * occlusion;

    vec3 iblSpecular = afireEvalSpecularIbl(sceneTextures, N, V, base, met, rough, occlusion);
    vec3 iblDiffuse = afireEvalDiffuseIbl(sceneTextures, N, base, met, aoAmb * occlusion);
    if (ubo.iblParams.w > 0.5) {
        ambient = mix(ambient, iblDiffuse, mix(0.55, 0.92, met));
        ambient *= mix(1.0, 0.12, met);
    }
```

### 步骤 3 — 在两个立方体上设置模型

```cpp
left->GetComponent<MaterialComponent>()->SetShadingModel(SceneShadingModel::LitPbr);
right->GetComponent<MaterialComponent>()->SetShadingModel(SceneShadingModel::ToonCel);
```

反照率纹理和灯光布置相同，只有着色不同。

### 步骤 4 — 实时调卡通色带

```cpp
mat->SetToonDiffuseBands(3); // sharper cel
mat->SetToonRimIntensity(0.6f);
mat->SetToonRimPower(3.0f);
```

### 步骤 5 — 核对推送常量接线

```cpp
// src/afire/render/scene/VulkanSceneOpaquePass.cpp
        push.shadingModel = static_cast<std::int32_t>(d.shadingModel);
        push.toonDiffuseBands = std::clamp(d.toonDiffuseBands, 2, 8);
        push.toonRimIntensity = d.toonRimIntensity;
        push.toonRimPower = d.toonRimPower;
```

在同一通道里抓两次绘制的 RenderDoc。`shadingModel` 应该不同，管线句柄相同。

### 步骤 6 — 里程碑：并排的球

两个球，同一套贴图：PBR 显示平滑的镜面衰减；卡通显示 3–4 条离散色带，加上偏蓝的边缘光。旋转点光源，两边都会响应，但卡通的高光始终是一条硬带。

## 5. 它和引擎其余部分怎么接

**MaterialComponent** 拥有 `shadingModel` 和卡通字段。**法线贴图** 在两条分支之前扰动 **N**。**IBL 基础** 只喂给 PBR。**材质展示示例** 交互地切换模型，用来做回归。**第十部分** 的色调映射处理两条路径的 HDR。

## 6. 坑与调试

- **卡通没有阴影** — 角色会飘起来；赛璐珞路径上保留 `sunShadow` 相乘。
- **色带太多** — 看起来接近 PBR；赛璐珞最好读的是 2–4 带。
- **卡通上的 HDR 自发光** — 色调映射之前可能裁切；风格化预设要封顶 `emissiveIntensity`。
- **指望卡通也有 IBL 镜面** — Afire 按设计跳过它。
- **推送字段不对** — `toonDiffuseBands` 在 CPU 上被夹紧；小于 2 的值在着色器里仍然变成 2。

## 7. 练习

1. 在纸上画出 3 带阶梯 N·L 和平滑 Lambert 的对比。
2. 运行时动画 `toonDiffuseBands`，注意镜面边缘不变。
3. 在同一通道里抓 PBR 和卡通绘制的 RenderDoc 推送常量。
4. 跑 `ToonShadingDemo`，列出哪些键改色带、哪些键改边缘光。
5. 临时在 C++ 里对一个金属球强制 `push.shadingModel = 1`，描述画面。

## 小结

`LitPbr` 和 `ToonCel` 共享纹理取样和阴影；`scene.frag` 按 `shadingModel` 分支，一边是 BRDF，一边是分带赛璐珞积分。卡通在 IBL 之前退出；PBR 继续走分裂求和的环境光照。

---

下一章：[法线贴图](07-normal-mapping-chi.md)。
