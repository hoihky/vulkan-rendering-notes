# 法线贴图

> **跟着做的里程碑：** 实时开关法线贴图；高光细节跟着波纹走，不必细分网格。

**本章你会学会：**

- 构建 TBN，用切线空间法线贴图扰动世界法线。
- 提交时从 `MaterialComponent` 登记 `normalMapLayer`。
- 切线缺失或退化时使用导数回退。

## 1. 我们要解决的问题

平坦网格需要 **表面细节**，又不想加几何。法线贴图像素级地扰动着色法线。TBN 错了、sRGB 解码错了，或绿通道约定错了，光照会在 UV 接缝上滑动，或者糊成一片。

跟着做：在 `MaterialComponent` 上指定法线纹理，在 `MaterialShowcase3DDemo` 里用 **2** 键开关，比较高分段球上的高光脚印。

## 1b. 概念深挖 — scene.frag 里的 TBN 构建

### 提交登记法线贴图层

```cpp
// src/afire/scene/submit/SceneSubmitMaterial.cpp (concept)
if (mat->GetNormalTexture()) {
    item.normalMapLayer = FindOrAddSceneTexture(params, mat->GetNormalTexture(), ...);
    item.normalScale = mat->GetNormalScale();
    item.normalUv = mat->GetNormalUvMap();
}
```

没有贴图时 `push.normalMapLayer = -1`，着色器只用插值后的顶点法线。

### 片元着色器扰动法线

```glsl
// shaders/scene.frag (concept — normal map block)
if (push.normalMapLayer >= 0) {
    vec3 tN = texture(sceneTextures, vec3(afireMapUv(1), float(push.normalMapLayer))).xyz;
    tN = tN * 2.0 - 1.0;
    tN.y = -tN.y;  // OpenGL-style green channel convention
    tN.xy *= max(push.normalScale, 0.0);

    vec3 T, B, Ngeom = normalize(vNormal);
    if (dot(vTangent.xyz, vTangent.xyz) > 1e-8) {
        T = normalize(vTangent.xyz);
        B = normalize(cross(Ngeom, T) * vTangent.w);  // handedness from tangent.w
    } else {
        // derivative fallback when glTF tangents missing
        vec3 dpdx = dFdx(vWorldPos), dpdy = dFdy(vWorldPos);
        vec2 duvdx = dFdx(vTexCoord0), duvdy = dFdy(vTexCoord0);
        T = normalize(dpdx * duvdy.y - dpdy * duvdx.y);
        B = normalize(-dpdx * duvdy.x + dpdy * duvdx.x);
    }
    mat3 TBN = mat3(T, B, Ngeom);
    N = normalize(TBN * tN);
}
```

来自 glTF 的 **MikkTSpace 切线** 落在 `vTangent`（location 3），`w` 是副切线符号。导数回退多花一点 ALU，但能救下坏掉的导入。

### MaterialShowcase3DDemo 里的程序法线

```cpp
// src/afire/demo/MaterialShowcase3DDemo.cpp (concept)
Texture2D BuildTangentNormalRipples(uint32_t size, Utf8String name) {
    // encode unit normals to RGB: (n * 0.5 + 0.5)
    // ripple pattern in XY, Z always positive (pointing out)
    tex.SetPixels(size, size, rgba);
    return tex;
}
```

按 **2** 开关。高光跟着波纹凸起走，不必增加几何细分。

### 法线影响所有着色分支

扰动后的 `N` 喂给 `evalBRDF`、卡通的阶梯 N·L、IBL 的 `afireEvalSpecularIbl`，以及阴影偏移计算。TBN 块在着色模型分支之前只做一次。

## 2. 核心概念

### 切线空间扰动

法线贴图把表面细节存成切线空间里的 RGB 偏移（贴图空间里通常 Z 朝上）。着色器建一张 **TBN** 矩阵，在任何光照点积之前，把采样到的扰动变到世界空间的 **N**。

```text
N_world = normalize(TBN * (sample * 2 - 1))
```

| TBN 列 | 来源 |
|------------|--------|
| T | 顶点切线（归一化） |
| B | `cross(N, T) * tangent.w`（手性） |
| N | 插值后的几何法线 |

### normalMapLayer 下标

`push.normalMapLayer >= 0` 时，片元着色器采样 `sceneTextures` 数组的那一层。`−1` 跳过贴图，只用插值后的顶点法线。

### 手性修正

Afire 在 `* 2 - 1` 解码之后做 `tN.y = -tN.y`。这是 OpenGL 和 DirectX 法线贴图绿通道约定常见的不一致。从 Substance 导入后光照反了，先拨这一行。

### 导数 TBN 回退

顶点切线退化（`dot(vTangent, vTangent) < ε`）时，用世界位置和 UV 的 `dFdx` / `dFdy` 重建 **T** 和 **B**。片元带宽更贵，但能救下缺切线的坏 glTF。

### MikkTSpace 和 glTF

用 MikkTSpace 烘焙的 glTF 资源，切线和标准法线贴图对得上。Afire 的 glTF 加载器（第六部分）在顶点上保留 tangent vec4。`CreateSkySphere` 这类程序网格可能靠导数回退。

### 数据纹理和颜色纹理

法线贴图是 **线性数据**，采样时不做 `afireSrgbToLinear`。按 `VK_FORMAT_R8G8B8A8_UNORM`（或类似格式）上传，不要用 sRGB。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Afire 落在哪里。

### 法线贴图走 FindOrAddSceneTexture

**概念：** 提交时登记层

**决策：** 按 `SharedPtr` 身份去重

**原因：** 规则和反照率一样，绘制之间层下标稳定。

**在 Afire 中：** `SceneSubmitMaterial.cpp` 的 `ApplyMaterialComponentToSceneDrawItem`

### 法线采样不做 sRGB 解码

**概念：** 线性法线数据

**决策：** 直接取纹理的 `.xyz`

**原因：** 只有反照率用 `afireSrgbToLinear`。

**在 Afire 中：** `scene.frag` 法线贴图块

### 带 w 手性的 vTangent vec4

**概念：** 顶点携带切线

**决策：** 顶点布局的 location 3

**原因：** 标准 MikkTSpace 的 **w** 符号，给副切线叉积用。

**在 Afire 中：** `scene.vert` 的切线输出

### CPU 纹理 BuildTangentNormalRipples

**概念：** 展示里的程序法线

**决策：** 没有资源文件时，示例自己生成波纹

**原因：** 不靠外部 glTF 也能验证映射。

**在 Afire 中：** `MaterialShowcase3DDemo.cpp` 的 `BuildTangentNormalRipples`

## 4. 实现走读

### 本章会碰到的 Afire 文件

- `shaders/scene.frag`
- `shaders/scene.vert`
- `src/afire/scene/SceneSubmitMaterial.cpp`
- `src/afire/demo/MaterialShowcase3DDemo.cpp`

### 步骤 1 — 读法线贴图块

*先取 ORM，再构建 TBN 并扰动法线。*

```glsl
// shaders/scene.frag (lines 449–479)
    vec3 nGeom = normalize(vNormal);
    vec3 N = nGeom;
    if (push.normalMapLayer >= 0) {
        int nl = clamp(push.normalMapLayer, 0, 15);
        vec3 tN = texture(sceneTextures, vec3(vTexCoord, float(nl))).xyz * 2.0 - 1.0;
        tN.y = -tN.y;
        mat3 TBN;
        if (dot(vTangent.xyz, vTangent.xyz) > 1e-8) {
            vec3 T = normalize(vTangent.xyz);
            vec3 B = normalize(cross(nGeom, T) * vTangent.w);
            TBN = mat3(T, B, nGeom);
        } else {
            vec3 dp1 = dFdx(vWorldPos);
            vec3 dp2 = dFdy(vWorldPos);
            vec2 duv1 = dFdx(vTexCoord);
            vec2 duv2 = dFdy(vTexCoord);
            float det = duv1.x * duv2.y - duv1.y * duv2.x;
            if (abs(det) > 1e-8) {
                float invDet = 1.0 / det;
                vec3 Tu = (dp1 * duv2.y - dp2 * duv1.y) * invDet;
                vec3 Tv = (dp2 * duv1.x - dp1 * duv2.x) * invDet;
                vec3 T = normalize(Tu - nGeom * dot(nGeom, Tu));
                float handedness = (det < 0.0) ? -1.0 : 1.0;
                vec3 B = normalize(cross(nGeom, T) * handedness);
                TBN = mat3(T, B, nGeom);
            } else {
                TBN = mat3(vec3(1.0, 0.0, 0.0), vec3(0.0, 1.0, 0.0), nGeom);
            }
        }
        N = normalize(TBN * tN);
    }
```

### 步骤 2 — 在材质上接法线纹理

```cpp
mat->SetNormalTexture(normalTex);
```

提交通过带 `&params` 的 `ApplyMaterialComponentToSceneDrawItem` 重载设置 `item.normalMapLayer`。

### 步骤 3 — 追提交登记

```cpp
// src/afire/scene/SceneSubmitMaterial.cpp
    if (mat->GetNormalTexture()) {
        item.normalMapLayer = SceneSubmitDetail::FindOrAddSceneTexture(*resolveTextures, mat->GetNormalTexture());
    }
```

基础色层在可绘制物 sink 里单独解析。法线不和反照率共用层下标。

### 步骤 4 — 在展示里开关法线贴图

跑 `MaterialShowcase3DDemo`，按 **2** 开关法线贴图。打开时，高光应该缩进波纹的谷里。

### 步骤 5 — 调试视图（临时改着色器）

```glsl
// outColor = vec4(N * 0.5 + 0.5, 1.0); return;
```

在球上确认 UV 接缝连续。接缝闪一下，说明导入的切线是坏的。

### 步骤 6 — 里程碑：高光里能看见波纹

带法线贴图的球，高光会相对平坦法线移动。旋转点光源，确认细节在着色里，不在几何里。

## 5. 它和引擎其余部分怎么接

**ORM 贴图** 在同一段取样前言里采样更多层。**着色模型** 的 PBR 和卡通都用扰动后的 **N**。**第六部分** 的 glTF 导入必须保住切线，质量才最好。**第四部分** 的太阳和点光源都和同一个 **N** 做点积。

## 6. 坑与调试

- **法线纹理用了 sRGB** — 光照发软、不对；按线性 UNORM 上传。
- **绿通道翻了** — 光照反转；拨 `tN.y` 翻转去对齐制作工具。
- **插值之后 TBN 不正交** — 按片元重建，或做 Gram-Schmidt。
- **normalMapLayer 过期** — 去重失败时纹理数组顺序会变；用 `SharedPtr` 身份。
- **平坦法线贴图 (128,128,255)** — 看不出变化；确认纹理不是空的。

## 7. 练习

1. 把法线贴图层设成 `−1`，在砖块球上截开关前后的图。
2. 翻转纹理的 G 通道，观察光照反转。
3. 在立方体一个面上把 T、B、N 可视化成 RGB。
4. 把 glTF 网格的顶点切线清零，确认导数回退仍然能显示细节。
5. 法线、ORM、反照率都绑上时，数每个片元多出来的纹理采样。

## 小结

法线贴图通过 `normalMapLayer` 的 TBN 扰动 **N**。Afire 把切线数据按线性解码，做 Y 翻转；切线缺失时用导数回退。

---

下一章：[ORM 贴图](08-orm-textures-chi.md)。
