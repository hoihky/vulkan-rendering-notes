# ORM 贴图

> **跟着做的里程碑：** 一张 ORM 贴图在同一网格上画出可见的镀铬区和哑光区。

**本章你会学会：**

- 从打包的 ORM 贴图解出遮蔽、粗糙度和金属度。
- 采样之后再乘 `metallicFactor` 和 `roughnessFactor`。
- 提交时登记 `metallicRoughnessMapLayer`，并把它喂给 IBL 镜面的粗糙度。

## 1. 我们要解决的问题

分开的灰度纹理既浪费数组槽，也和 glTF 的交付方式不合。**ORM 打包** 把三个材质标量放进一张图。着色器必须解通道、乘材质因子，再把逐像素粗糙度喂给 PBR 和 IBL。

跟着做：在 `MaterialComponent` 上绑一张 ORM 图，在 `MaterialShowcase3DDemo` 里用 **Q/E/R/F** 键调节，看金属度和粗糙度独立于反照率变化。

## 1b. 概念深挖 — ORM 合并与着色器解码

### glTF 经常把遮蔽单独发出

UV 布局一致时，Afire 在导入时把遮蔽合并进金属-粗糙度：

```cpp
// src/afire/scene/material/GltfMaterial.cpp — CreateMergedOrmTexture (concept)
SharedPtr<Texture2D> CreateMergedOrmTexture(
        const SharedPtr<Texture2D>& metallicRoughness,
        const SharedPtr<Texture2D>& occlusion, ...) {
    // Start from MR texture or fill G/B from scalar factors
    for (each pixel i) {
        pixels[i].r = occlusionPixel[i];   // R = ambient occlusion
        // pixels[i].g = roughness (already from MR)
        // pixels[i].b = metallic (already from MR)
    }
    tex->SetPixels(w, h, pixels);
    return tex;
}
```

`GetOrCreateMergedOrmTexture` 按源图像指针缓存。共享的 glTF 图像会去重。

### 绑了贴图时 MaterialComponent 的哨兵值

```cpp
// GltfMaterial::ApplyTo
material.SetMetallicRoughnessTexture(mergedOrm);
material.SetMetallic(1.0F);    // sentinel ≥ 0.999 → shader reads map
material.SetRoughness(1.0F);
material.SetMetallicFactor(metallicFactor);   // multiplies B channel
material.SetRoughnessFactor(roughnessFactor); // multiplies G channel
```

### 着色器里的 ORM 解码

```glsl
// shaders/scene.frag (lines 459–469, concept)
if (push.metallicRoughnessMapLayer >= 0) {
    vec3 orm = texture(sceneTextures, vec3(afireMapUv(2), float(mrl))).rgb;
    if (push.metallic >= 0.999 && push.roughness >= 0.999) {
        rough = clamp(orm.g * push.roughnessFactor, 0.04, 1.0);
        met   = clamp(orm.b * push.metallicFactor, 0.0, 1.0);
    }
    if (push.occlusionStrength > 0.0) {
        occlusion = clamp(mix(1.0, orm.r, push.occlusionStrength), 0.08, 1.0);
    }
}
```

**AO 的范围：** 遮蔽乘环境光、半球补光和 IBL，**不** 乘 Afire 里的直射太阳项。洞穴在直射阳光下仍然亮，在间接补光里变暗。

### SceneDrawItem 的层字段

```cpp
// include/afire/engine/SceneRenderParams.hpp
std::int32_t metallicRoughnessMapLayer = -1;  // -1 = scalars only
```

## 2. 核心概念

### glTF 的 ORM 打包

一张纹理存 **O**cclusion（R）、**R**oughness（G）、**M**etallic（B），这是 glTF 金属-粗糙度工作流。Afire 在 `SceneDrawItem` 上把这一层叫 `metallicRoughnessMapLayer`。

| 通道 | glTF 角色 | Afire 用法 |
|---------|-----------|-------------|
| R | 环境遮蔽 | `occlusionStrength > 0` 时乘间接光 / IBL |
| G | 粗糙度 | 逐像素粗糙度 × `roughnessFactor` |
| B | 金属度 | 逐像素金属度 × `metallicFactor` |

### 因子相乘的顺序

```text
met  = clamp(orm.b * metallicFactor, 0, 1)   // when map bound
rough = clamp(orm.g * roughnessFactor, 0.04, 1)
```

**没有** 贴图时，用绘制项上的标量 `metallic` / `roughness`。有贴图时，因子仍然缩放采样到的通道。

### 遮蔽作用在环境光上

采样到的 R 调制 `occlusion`。`occlusionStrength > 0` 时，它乘间接 / 环境项和 IBL。强度设成 `0` 就跳过 AO 读取（走返回 `0.0` 遮蔽乘数的路径）。Afire 里直射太阳 **不** 乘 AO。洞穴在直射光下可能看起来很亮；AO 主要压暗补光。

### 线性数据

ORM 通道是线性的，和法线贴图一样不做 sRGB 解码。制作和导出用线性 PNG 或 EXR。

### 和 IBL 粗糙度耦合

`ibl.glsl` 里的 `afirePrefilterEnvironment` 用 ORM 的逐像素 `rough`。G 低的镀铬得到锐利反射；G 高的橡胶把金属上的环境镜面模糊掉。

### 导入 glTF 时合并 ORM

glTF 经常把遮蔽和金属-粗糙度分成 **两张** 纹理。Afire 在 `GltfMaterialLoader::TryLoadTexturesFromMaterial` 期间把它们合并成一张 CPU `Texture2D`，这样 GPU 仍然只用一个 `metallicRoughnessMapLayer`：

```cpp
// src/afire/scene/material/GltfMaterial.cpp (lines 387–407)
    if (mat.occlusion_texture.texture != nullptr && out.occlusionStrength > 1.0e-6F) {
        // decode occlusion into `occlusion` Texture2D ...
        if (hasMetallicRoughnessTexture) {
            if (UvMapsMatch(occlusionUv, out.metallicRoughnessUv)) {
                out.metallicRoughness = GetOrCreateMergedOrmTexture(
                        caches,
                        out.metallicRoughness,
                        occlusion,
                        mrImage,
                        occImage,
                        out.roughnessFactor,
                        out.metallicFactor,
                        name);
            }
        }
    }
```

`GetOrCreateMergedOrmTexture` 把遮蔽写进新 RGBA8 图像的 **R**，粗糙度写进 **G**，金属度写进 **B**。合并纹理按图像指针身份缓存，多个材质共享同一批 glTF 图像时不会复制像素。

提交时，`ApplyMaterialComponentToSceneDrawItem` 经 `FindOrAddSceneTexture` 登记合并后的图，得到 `metallicRoughnessMapLayer`。片元着色器只采样一次：

```glsl
// shaders/scene.frag (concept)
vec3 orm = texture(sceneTextures, vec3(uv, float(push.metallicRoughnessMapLayer))).rgb;
float ao = orm.r;
float rough = clamp(orm.g * push.roughnessFactor, 0.04, 1.0);
float met = clamp(orm.b * push.metallicFactor, 0.0, 1.0);
```

**制作提示：** 从 Blender 导出时可以打开 “Pack Occlusion into ORM”，也可以让 Afire 在导入时合并。两条路最后都是每种材质一个数组层。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Afire 落在哪里。

### 一次 texture() 调用取出三个标量

**概念：** 单次 ORM 采样

**决策：** 每个片元读一次 `vec3 orm`

**原因：** 比三张灰度纹理省采样器槽，也和 glTF 交付一致。

**在 Afire 中：** `scene.frag` 的 `metallicRoughnessMapLayer` 块

### MaterialComponent 上一个 SharedPtr

**概念：** `GetMetallicRoughnessTexture`

**决策：** `SetMetallicRoughnessTexture` 加上 `MeshDirty`

**原因：** 运行时可以换 ORM 图集，不必换网格。

**在 Afire 中：** `MaterialComponent.hpp`

### 粗糙度下限夹到 0.04

**概念：** GGX 奇点守卫

**决策：** 采样后 `clamp(..., 0.04, 1.0)`

**原因：** 防止完全光滑的像素出现镜面萤火虫。

**在 Afire 中：** `scene.frag` 的粗糙度夹紧

### MaxSceneTextures 把 ORM 算进去

**概念：** 共享的 16 层预算

**决策：** 按指针身份去重

**原因：** 很多道具共享一张 ORM 图集时，必须映射到同一个层下标。

**在 Afire 中：** `SceneSubmitMaterial.cpp` 的 `FindOrAddSceneTexture`

## 4. 实现走读

### 本章会碰到的 Afire 文件

- `shaders/scene.frag`
- `shaders/ibl.glsl`
- `include/afire/ecs/components/rendering/MaterialComponent.hpp`
- `src/afire/scene/SceneSubmitMaterial.cpp`

### 步骤 1 — 读着色器里的 ORM 解包

```glsl
// shaders/scene.frag (lines 436–447)
    float met = clamp(vMetallic * push.metallicFactor, 0.0, 1.0);
    float rough = clamp(vRoughness * push.roughnessFactor, 0.04, 1.0);
    float occlusion = push.occlusionStrength;
    if (push.metallicRoughnessMapLayer >= 0) {
        int mrl = clamp(push.metallicRoughnessMapLayer, 0, 15);
        vec3 orm = texture(sceneTextures, vec3(vTexCoord, float(mrl))).rgb;
        rough = clamp(orm.g * push.roughnessFactor, 0.04, 1.0);
        met = clamp(orm.b * push.metallicFactor, 0.0, 1.0);
        occlusion = push.occlusionStrength > 0.0
            ? clamp(orm.r * push.occlusionStrength, 0.08, 1.0)
            : 0.0;
    }
```

注意：顶点属性 `vMetallic` / `vRoughness` 携带标量默认值；层绑上之后 ORM 会覆盖它们。

### 步骤 2 — 在材质上指定 ORM

```cpp
mat->SetMetallicRoughnessTexture(ormTex);
mat->SetMetallicFactor(1.0f);
mat->SetRoughnessFactor(1.0f);
mat->SetOcclusionStrength(1.0f);
```

### 步骤 3 — 追层登记

```cpp
// src/afire/scene/SceneSubmitMaterial.cpp
    if (mat->GetMetallicRoughnessTexture()) {
        item.metallicRoughnessMapLayer =
                SceneSubmitDetail::FindOrAddSceneTexture(*resolveTextures, mat->GetMetallicRoughnessTexture());
    }
```

两参数的 `ApplyMaterialComponentToSceneDrawItem` 不带 `&params` 时，所有贴图层都停在 `−1`。

### 步骤 4 — 核对 IBL 上的逐像素粗糙度

绿通道粗糙度高时，金属上的镜面 IBL 应该变糊。ORM 图保持绑定时，在 MaterialShowcase 里旋转粗糙度因子（**R/F** 键）。

### 步骤 5 — 把通道画成调试色

采样 ORM 之后临时把通道输出成颜色：

```glsl
// outColor = vec4(orm, 1.0); return;  // after ORM sample
```

确认：只看环境光时 R 压暗缝隙，G 控制光泽宽度，B 切换金属反应。

### 步骤 6 — 里程碑：ORM 驱动的镀铬和橡胶

一张 ORM 贴图覆盖两块 UV 区域：B≈1、G≈0 读起来是镀铬；B≈0、G≈1 读起来是橡胶。反照率相同，ORM 不同。

## 5. 它和引擎其余部分怎么接

**MaterialComponent** 持有 ORM 的 `SharedPtr`。绑了贴图时，**IBL 基础** 的镜面预滤波用 ORM 的逐像素粗糙度。**法线贴图** 跑在同一段取样前言里。**材质提交** 对每个不重复的纹理指针登记一次层。

## 6. 坑与调试

- **G 和 B 对调** — 电介质看起来像金属；核对 glTF 通道顺序。
- **ORM 按 sRGB 上传** — 粗糙度反应不对；用线性 UNORM。
- **AO 只作用在直射太阳上** — Afire 主要把 AO 用在环境 / IBL 路径。
- **贴图里 B=1，但 metallicFactor 为 0** — 因子是 0 时金属仍然是 0。要理解相乘顺序。
- **指望有贴图，ORM 层却是 −1** — 提交时忘了带 `&params` 的重载。

## 7. 练习

1. 把每个 ORM 通道单独可视化成灰度。
2. G 平坦为 1 时把 `roughnessFactor` 设成 0.5，解释得到的粗糙度为什么是 0.5。
3. 重复道具开和关 ORM 去重时，数 `sceneTextures` 里不重复的层。
4. 只在 G 上画一条渐变，观察球上 IBL 模糊的变化。
5. 把 `occlusionStrength` 设成 0，确认 R 通道被忽略。

## 小结

ORM 把 AO、粗糙度、金属度打包进 RGB。`scene.frag` 采样一次，应用因子，再喂给 PBR 点光源和 IBL 镜面粗糙度。

---

下一章：[材质提交](09-material-submit-chi.md)。
