# 材质展示示例

> **跟着做的里程碑：** 第七部分完成。展示球在固定灯光下验证贴图、标量、提交和着色。

**Spark API 说明：** MaterialShowcase 和其他光照示例经 **`world.Rendering().SubmitLit`** 提交。下面的设计决策仍写着 **`FillStandardLitSceneFromWorld`**，因为那个旧入口转到的就是你在展示里走的同一条 **`LitSceneSubmitter`** 路径。

**本章你会学会：**

- 运行 MaterialShowcase3DDemo，用键盘开关贴图和标量。
- 改完 scene.frag 或提交之后，用这个示例做回归。
- 说明程序纹理怎样让示例自包含。

## 1. 我们要解决的问题

着色器 bug 藏在完整关卡里很难找。**材质展示** 把一个受光球放在固定灯光下，对第七部分引入的每张贴图做实时开关。合并 BRDF 改动之前，这是最快的反馈回路。

做完第七部分：跑 MaterialShowcase3DDemo，并把你的基线截图集记下来。

## 1b. 概念深挖 — 把 MaterialShowcase3DDemo 当回归夹具

### 示例要干什么

```cpp
// include/spark/demo/MaterialShowcase3DDemo.hpp
/**
 * Single LitPbr sphere whose material is edited at runtime (texture toggles, metallic/roughness,
 * emissive presets). Directional + point + spot lights. F1 fly, ESC menu.
 */
```

展示几何用 `Mesh::CreateSkySphere`（分段很多）。光滑的镜面适合验证法线贴图。

### ApplyMaterialState — 运行时开关

```cpp
// src/spark/demo/MaterialShowcase3DDemo.cpp (lines 169–187)
void MaterialShowcase3DDemo::ApplyMaterialState() {
    showcaseMaterial->SetShadingModel(SceneShadingModel::LitPbr);
    showcaseMaterial->SetBaseColorTexture(useBaseMap ? baseColorTex : SharedPtr<Texture2D>{});
    showcaseMaterial->SetNormalTexture(useNormalMap ? normalTex : SharedPtr<Texture2D>{});
    showcaseMaterial->SetMetallicRoughnessTexture(useOrmMap ? ormTex : SharedPtr<Texture2D>{});
    showcaseMaterial->SetMetallic(metallic);
    showcaseMaterial->SetRoughness(roughness);
    showcaseMaterial->SetTint(TintForPreset(tintPreset));
    ApplyEmissiveToMaterial(*showcaseMaterial, emissivePreset, useEmissiveMap, emissiveIntensity, emissiveTex);
}
```

每次开关都走 setter → `MeshDirty` → 下一帧提交重新登记纹理层。

### 用来验证的按键

| 键 | 效果 | 验证的章节 |
|-----|--------|-------------------|
| **1** | 开关基础色贴图 | 第四部分纹理绑定 |
| **2** | 开关法线贴图 | 第 07 章法线贴图 |
| **3** | 开关 ORM 贴图 | 第 08 章 ORM |
| **Q/E** | 金属度加减 | PBR 标量 |
| **R/F** | 粗糙度加减 | PBR 加 IBL 镜面模糊 |
| **自发光预设** | HDR 余量 | 第十部分色调映射 |

### 基线截图要抓什么

1. LitPbr 球，只有基础色贴图，一盏方向光。
2. 打开法线贴图，高光波纹可见。
3. 打开 ORM，B/G 通道分出镀铬区和哑光区。
4. 自发光强度大于 1，色调映射之前能看到 HDR 泛光余量。
5. 和 `ToonShadingDemo` 并排，比较着色模型。

## 2. 核心概念

### 交互式材质沙盒

`MaterialShowcase3DDemo` 生成一个 PBR 球加地面，带点光源和聚光灯。键盘实时开关基础色、法线、自发光贴图，并调节金属度、粗糙度和自发光标量。

### 程序回退纹理

砖块资源缺失时用棋盘格基础色；法线和自发光贴图在 CPU 上生成（BuildTangentNormalRipples、BuildEmissiveLayerMap）。示例不靠外部文件也能跑。

### 固定灯光布置

方向光补光来自提交默认值，再加上手写的点光源和聚光灯。改着色器时，变化隔离在材质上，太阳不会自己动。

### 回归夹具

每次改完 `scene.frag`，跑一遍展示，核对：镜面脚印、法线波纹、自发光 HDR、ORM 反应。这比完整关卡快。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Spark 落在哪里。

### 一个 MaterialComponent 目标

**概念：** 单个展示球

**决策：** 一个 MaterialComponent 目标

**原因：** ApplyMaterialState 把所有开关集中起来。1–5 和 Q/E/R/F/Z/X 映射到参数。

**在 Spark 中：** `MaterialShowcase3DDemo::ApplyMaterialState`

### 高分段球体

**概念：** 用 CreateSkySphere 做预览网格

**决策：** 高分段球体

**原因：** 曲面上能看出法线和镜面的变化，调试 BRDF 比立方体好。

**在 Spark 中：** `MaterialShowcase3DDemo::Load` 的 sphereMesh

### 屏幕上的按键图例

**概念：** TextOverlay 帮助 HUD

**决策：** 屏幕上的按键图例

**原因：** 不靠外部文档也能说明开关。其他 Spark 外壳示例也是这个模式。

**在 Spark 中：** helpText 的 TextOverlayComponent

### world.Rendering().SubmitLit

**概念：** Render() 里的标准提交

**决策：** `world.Rendering().SubmitLit`（旧的 `FillStandardLitSceneFromWorld` 转到同一收集）

**原因：** 和生产场景同一条路径。展示验证的是真收集，不是分叉。

**在 Spark 中：** `MaterialShowcase3DDemo` 的 Render 路径

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Spark 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `src/spark/demo/MaterialShowcase3DDemo.cpp`
- `include/spark/demo/MaterialShowcase3DDemo.hpp`
- `src/spark/scene/SceneSubmit.cpp`

### 步骤 1 — 看 Load() 怎样生成

*地面、展示球、程序纹理、MaterialComponent。*

```cpp
// src/spark/demo/MaterialShowcase3DDemo.cpp (lines 268–312)
void MaterialShowcase3DDemo::Load(GameWorld& w, IEngineContext& /*context*/) {
    roots.Clear();
    roots.Reserve(8);

    sphereMesh = MakeShared<Mesh>(Utf8String("MatShowSphere"));
    *sphereMesh = Mesh::CreateSkySphere(0.72F, 18, 32);
    w.RegisterMesh(sphereMesh, "spark/demo/matshow_sphere");

    groundMesh = MakeShared<Mesh>(Utf8String("MatShowGround"));
    *groundMesh = Mesh::CreateGroundPlane(kSceneGroundHalfExtent);
    w.RegisterMesh(groundMesh, "spark/demo/matshow_ground");

    baseColorTex = MakeShared<Texture2D>(Utf8String("MatShowBase"));
    if (!DemoAssets::TryLoadBrickTexture(*baseColorTex)) {
        *baseColorTex = Texture2D::CreateCheckerboard(128, 16, Vector3{0.92F, 0.35F, 0.28F}, Vector3{0.18F, 0.22F, 0.55F});
    }
    w.RegisterTexture(baseColorTex, "spark/demo/matshow_base");
    normalTex = MakeShared<Texture2D>(Utf8String("MatShowNormal"));
    *normalTex = BuildTangentNormalRipples(128, Utf8String("MatShowNormalData"));
    w.RegisterTexture(normalTex, "spark/demo/matshow_normal");
    emissiveTex = MakeShared<Texture2D>(Utf8String("MatShowEmissive"));
    *emissiveTex = BuildEmissiveLayerMap(128, Utf8String("MatShowEmissiveData"));
    w.RegisterTexture(emissiveTex, "spark/demo/matshow_emissive");

    GameObject* ground = w.CreateGameObject();
    ground->GetName() = Utf8String("Ground");
    ground->AddComponent<TransformComponent>();
    ground->AddComponent<MeshComponent>(groundMesh, SceneMeshSlot::GroundPlane, Vector3{0.38F, 0.4F, 0.42F});
    if (MaterialComponent* m = ground->AddComponent<MaterialComponent>()) {
        m->SetShadingModel(SceneShadingModel::LitPbr);
        m->SetMetallic(0.05F);
        m->SetRoughness(0.88F);
    }
    roots.PushBack(ground);

    showcaseSphere = w.CreateGameObject();
    showcaseSphere->GetName() = Utf8String("MatShowcaseSphere");
    showcaseTransform = showcaseSphere->AddComponent<TransformComponent>();
    if (showcaseTransform != nullptr) {
        showcaseTransform->SetTranslation({0.0F, 0.72F, 0.0F});
    }
    showcaseMesh = showcaseSphere->AddComponent<MeshComponent>(sphereMesh, TintForPreset(tintPreset));
    showcaseMaterial = showcaseSphere->AddComponent<MaterialComponent>();
    ApplyMaterialState();
    roots.PushBack(showcaseSphere);
```

### 步骤 2 — 读输入到材质的映射

*ApplyMaterialState：开关贴图、色调、金属度、粗糙度、自发光。*

```cpp
// src/spark/demo/MaterialShowcase3DDemo.cpp (lines 168–186)
void MaterialShowcase3DDemo::ApplyMaterialState() {
    if (showcaseMaterial == nullptr) {
        return;
    }

    showcaseMaterial->SetShadingModel(SceneShadingModel::LitPbr);
    showcaseMaterial->SetBaseColorTexture(useBaseMap ? baseColorTex : SharedPtr<Texture2D>{});
    showcaseMaterial->SetNormalTexture(useNormalMap ? normalTex : SharedPtr<Texture2D>{});
    showcaseMaterial->SetMetallic(metallic);
    showcaseMaterial->SetRoughness(roughness);

    const Vector3 tint = TintForPreset(tintPreset);
    showcaseMaterial->SetTint(tint);
    if (showcaseMesh != nullptr) {
        showcaseMesh->SetAlbedo(tint);
    }

    ApplyEmissiveToMaterial(*showcaseMaterial, emissivePreset, useEmissiveMap, emissiveIntensity, emissiveTex);
}
```

*HandleMaterialInput：1–5、Q/E、R/F、Z/X 自发光。*

```cpp
// src/spark/demo/MaterialShowcase3DDemo.cpp (lines 226–265)
    if (in.IsKeyPressedThisFrame(GLFW_KEY_1)) {
        useBaseMap = !useBaseMap;
    }
    if (in.IsKeyPressedThisFrame(GLFW_KEY_2)) {
        useNormalMap = !useNormalMap;
    }
    if (in.IsKeyPressedThisFrame(GLFW_KEY_3)) {
        useEmissiveMap = !useEmissiveMap;
    }
    if (in.IsKeyPressedThisFrame(GLFW_KEY_4)) {
        emissivePreset = (emissivePreset + 1) % 4;
        if (emissivePreset == 1) {
            emissiveIntensity = 4.5F;
        } else if (emissivePreset == 2) {
            emissiveIntensity = 4.0F;
        } else if (emissivePreset == 3) {
            emissiveIntensity = 3.2F;
        } else {
            emissiveIntensity = 0.0F;
        }
    }
    if (in.IsKeyPressedThisFrame(GLFW_KEY_5)) {
        tintPreset = (tintPreset + 1) % 4;
    }
    if (in.IsKeyPressedThisFrame(GLFW_KEY_0)) {
        useBaseMap = true;
        useNormalMap = false;
        useEmissiveMap = false;
        emissivePreset = 0;
        tintPreset = 0;
        metallic = 0.22F;
        roughness = 0.48F;
        emissiveIntensity = 0.0F;
    }

    adjustScalar(metallic, GLFW_KEY_Q, GLFW_KEY_E);
    adjustScalar(roughness, GLFW_KEY_R, GLFW_KEY_F);
    adjustEmissive();

    ApplyMaterialState();
```

### 步骤 3 — 启动示例

用 Spark 外壳跑 MaterialShowcase3DDemo。**1/2/3** 开关基础色 / 法线 / 自发光贴图，**Q/E** 调金属度，**R/F** 调粗糙度，**Z/X** 调自发光强度。

### 步骤 4 — 破坏测试法线贴图

临时在着色器里强制 `normalMapLayer = -1`，再跑示例。波纹高光应该消失，这就是回归信号。

### 步骤 5 — 抓 HDR 自发光一排

预设 **4** 带自发光贴图。色调映射之前线性值大于 1，说明自发光路径没有在着色器里过早夹紧。

### 步骤 6 — 里程碑：第七部分收束

前面章节的天空可以当可选背景。展示球把 PBR 贴图、开关和提交路径从头到尾演示一遍。截一套基线，给以后的着色器差异用。

## 5. 它和引擎其余部分怎么接

这一章收束 **材质提交**、**法线贴图**、**ORM 贴图** 和 **着色模型**。**第十部分** 的色调映射处理这个示例的自发光 HDR。**第九部分** 以后可以在同一布局上加投射阴影的柱子。

## 6. 坑与调试

- **对比时移动相机或灯光** — A/B 截图就失效了；用固定的相机快照。
- **缺色调映射** — 自发光会裁成白色；要和着色器 bug 分开看。
- **改了 ApplyMaterialState 却没改 HUD** — 按键没有说明；帮助文字要同步。
- **在示例里分叉一套自定义提交** — 回归价值就没了；始终用 `world.Rendering().SubmitLit`，不要另写一遍收集循环。

## 7. 练习

1. 在引擎笔记里记下按键表（1–5、Q/E、R/F、Z/X）。
2. 在展示旁边再放一个 `ToonCel` 球，同一套灯光下比较。
3. 对镀铬预设抓 RenderDoc，检查绑定的 ORM 和法线层。
4. 破坏 `FindOrAddSceneTexture` 的去重，预测层数会爆掉。
5. 截基线：只有基础色、加上法线、加上自发光 HDR、镀铬 ORM。

## 小结

`MaterialShowcase3DDemo` 是一个带程序纹理回退的交互式 PBR 沙盒。第七部分里每次改材质或着色器之后都跑一遍。

---

继续阅读 [第 8 部分 — 粒子](../part-08-particles/index-chi.md)。
