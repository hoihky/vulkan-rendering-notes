# 天空渲染模式

> **跟着做的里程碑：** SkyDemo 循环三种模式；相机旋转时 HDR 背景保持稳定。

**本章你会学会：**

- 对比 Afire 里的 Box、Dome、Plane 和 None 天空模式。
- 说明为什么 HDR 天空用视线重建，而不是插值后的网格位置。
- 在天空实体上接上 SkyComponent、MeshComponent，以及可选的 MaterialComponent。

## 1. 我们要解决的问题

室外场景需要一块实际上无限远的背景。平涂的清屏色会破坏沉浸感；把天空当成受太阳 **N·L** 照射的网格也是错的。天空的辐射是 **发射** 出去的，不是反射回来的。

跟着做的目标：生成一个带 `SkyComponent` 的实体，在 `SkyDemo` 里循环 Box / Dome / Plane，并确认你绕着相机转时 HDR 背景钉在原地。

## 1b. 概念深挖 — 天空是自发光背景，不是受光几何

### 天空不是普通的网格绘制

受光网格用 `N·L` 去乘反照率。天空朝向相机的表面法线没有意义。Afire 把天空当成 **发射辐射**：片元着色器在 BRDF 之前提前返回，直接按视线方向或等距柱状采样输出颜色。

```glsl
// shaders/scene.frag (lines 389–431) — sky branch entry
void main() {
    if (push.skyMode != 0) {
        vec3 cam = ubo.cameraPos.xyz;
        vec2 vp = max(ubo.viewportSize.xy, vec2(1.0));
        float sx = (gl_FragCoord.x + 0.5) / vp.x;
        float sy = (gl_FragCoord.y + 0.5) / vp.y;
        vec2 ndc = vec2(sx * 2.0 - 1.0, sy * 2.0 - 1.0);
        vec4 farH = ubo.invViewProj * vec4(ndc, 1.0, 1.0);
        vec3 dir = normalize(farH.xyz / max(farH.w, 1e-5) - cam);
        // ... sample equirect or procedural gradient ...
        outColor = vec4(skyCol, 1.0);
        return;  // skip all PBR lighting below
    }
```

### 为什么用逐像素视线（而不是插值后的网格 UV）

如果在一个大天空球上把世界位置从顶点着色器传下去，**插值** 后的位置落在网格体积 *内部*。`normalize(interpPos - cam)` 会随相机旋转漂移，HDR 等距柱状图会 **游动**。用 `invViewProj × NDC` 重建方向，每个像素一条射线，和网格细分无关。

### SkyDemo 切换模式

```cpp
// src/afire/demo/SkyDemo.cpp (concept)
void SkyDemo::ApplySkyModeVisuals() {
    if (skyModeIndex == 0) {
        sky->SetSkyMode(SceneSkyMode::Box);    // closed env, gradient or equirect
    } else if (skyModeIndex == 1) {
        sky->SetSkyMode(SceneSkyMode::Dome);   // hemisphere math in shader
    } else {
        sky->SetSkyMode(SceneSkyMode::Plane);  // billboard quad UV gradient
        skyMesh->SetMesh(skyHasEquirect ? skyBoxMesh : skyPlaneMesh);
    }
}
```

在 SkyDemo 里按 **M** 循环模式。Box 和 Dome 用 `Mesh::CreateSkySphere`；没有等距柱状图时，Plane 用 `CreateSkyBillboardPlane`。

### ECS 天空实体的样子

```text
GameObject "Sky"
  ├── SkyComponent(mode=Box, tint, optional skyTexture)
  ├── MeshComponent(CreateSkySphere, SceneMeshSlot::Custom)
  ├── MaterialComponent(equirect HDR texture)  // optional
  └── TransformComponent(follows camera position, large scale)
```

提交把 `SceneDrawItem.skyMode != None` 标上之后，不透明通道绑定 `pipelineSky`（不写深度）。

## 2. 核心概念

### SceneSkyMode 的分类

Afire 把天空的 **几何 + 着色路径** 编进 `SceneSkyMode`：`None`（普通受光网格）、`Box`（封闭的环境球 / 盒）、`Dome`（半球风格的渐变数学）、`Plane`（广告牌四边形的 UV 渐变）。模式挂在每条 `SceneDrawItem::skyMode` 上，在 `scene.frag` 里提前返回，不是全局渲染开关。

### 逐像素视线与网格 UV

HDR 天空在相机旋转时必须钉住。Afire 在片元着色器里用 `invViewProj` 和像素 NDC 重建 **世界视线方向**，而不是插值网格位置。大球上插值出来的 `vWorldPos` 一旋转就会 **游动**。

### 程序渐变与贴图回退

`textureLayer >= 0` 时，Box / Dome / Plane 用球面坐标 `(phi, mu)` 采样 **等距柱状** 图。没有贴图时，每种模式用 `push.albedoTint` 驱动各自的程序渐变。

### ECS 天空实体模式

天空就是普通 `GameObject`，带 `SkyComponent`、`MeshComponent`，以及可选的 `MaterialComponent`（等距柱状纹理）。提交把绘制项标成 `skyMode != None`；GPU 完全跳过 BRDF。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Afire 落在哪里。

### 推送常量里的逐绘制天空标志

**概念：** 绘制项上的 SceneSkyMode

**决策：** 推送常量里的逐绘制天空标志

**原因：** 同一条管线和同一套描述符同时服务受光网格和天空，片元着色器按 `push.skyMode` 分支。

**在 Afire 中：** `include/afire/engine/SceneRenderParams.hpp` 的 SceneSkyMode

### GameObject 上的 ComponentKind::Sky

**概念：** SkyComponent 表达意图

**决策：** GameObject 上的 ComponentKind::Sky

**原因：** 美术可以开关天空、调色调、换模式、挂可选纹理，不必写示例专用代码。

**在 Afire 中：** `include/afire/ecs/components/rendering/SkyComponent.hpp`

### invViewProj × NDC → 远处的世界点

**概念：** 视线重建

**决策：** invViewProj × NDC → 远处的世界点

**原因：** 偏航和俯仰时等距柱状图不再游动；网格只负责光栅覆盖。

**在 Afire 中：** `shaders/scene.frag` 天空分支（第 384–424 行）

### 在 BRDF 之前提前返回

**概念：** 天空片元不算光照

**决策：** 在 BRDF 之前提前返回

**原因：** 天空直接输出辐射。太阳圆盘和 IBL 来自环境贴图或渐变，不是 N·L。

**在 Afire 中：** `scene.frag` 的 `if (push.skyMode != 0) { … return; }`

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Afire 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/ecs/components/rendering/SkyComponent.hpp`
- `include/afire/engine/SceneRenderParams.hpp`
- `shaders/scene.frag`
- `src/afire/demo/SkyDemo.cpp`

### 步骤 1 — 读 SceneSkyMode 和 SkyComponent

*SceneSkyMode：None、Box、Dome、Plane。*

```cpp
// include/afire/engine/SceneRenderParams.hpp (lines 50–56)
/** When set on a draw item, fragment/vertex use infinite-sky path (see scene.vert / scene.frag). */
enum class SceneSkyMode : std::uint8_t {
    None = 0,
    Box = 1,
    Dome = 2,
    Plane = 3,
};
```

*SkyComponent：模式、是否启用、色调、可选的 skyTexture。*

```cpp
// include/afire/ecs/components/rendering/SkyComponent.hpp (lines 12–42)
/**
 * Marks a GameObject as an environment sky (use with MeshComponent + TransformComponent).
 * SceneSkyMode must match the mesh/shader path: Box = closed env (cube or sphere), Dome = hemisphere,
 * Plane = billboard quad (camera-facing in demos).
 */
class SkyComponent final : public GameComponent {
public:
    static constexpr ComponentKind TypeKind = ComponentKind::Sky;

    [[nodiscard]] ComponentKind Kind() const noexcept override { return TypeKind; }

    explicit SkyComponent(SceneSkyMode mode) noexcept : skyMode(mode) {}

    [[nodiscard]] SceneSkyMode GetSkyMode() const noexcept { return skyMode; }
    void SetSkyMode(SceneSkyMode m) noexcept { skyMode = m; }

    [[nodiscard]] bool IsSkyEnabled() const noexcept { return enabled; }
    void SetSkyEnabled(bool e) noexcept { enabled = e; }

    void SetTint(const Vector3& c) noexcept { tint = c; }
    [[nodiscard]] const Vector3& GetTint() const noexcept { return tint; }

    void SetSkyTexture(SharedPtr<Texture2D> t) { skyTexture = MoveTemp(t); }
    [[nodiscard]] const SharedPtr<Texture2D>& GetSkyTexture() const noexcept { return skyTexture; }

private:
    SceneSkyMode skyMode = SceneSkyMode::Box;
    bool enabled = true;
    Vector3 tint{0.25F, 0.35F, 0.55F};
    SharedPtr<Texture2D> skyTexture{};
};
```

### 步骤 2 — 像 SkyDemo 那样生成天空实体

```cpp
GameObject* skyObj = world.CreateGameObject();
skyObj->AddComponent<TransformComponent>();
skyObj->AddComponent<MeshComponent>(skySphereMesh, Vector3::One);
skyObj->AddComponent<SkyComponent>(SceneSkyMode::Box);
skyObj->AddComponent<MaterialComponent>()->SetBaseColorTexture(equirectTex);
```

跑 Afire 的 `SkyDemo`，按 **TAB** 在 Box → Dome → Plane 之间循环。

### 步骤 3 — 从提交追到绘制项的 skyMode

*RigidDrawableSubmitSink：天空分支设置 skyMode、色调和纹理层。*

```cpp
// src/afire/scene/SceneSubmit.cpp (lines 72–90)
        const SkyComponent* sky = o->GetComponent<SkyComponent>();
        if (sky != nullptr && sky->IsSkyEnabled()) {
            SceneDrawItem item{};
            item.mesh = SceneMeshSlot::Custom;
            item.skyMode = sky->GetSkyMode();
            item.model = worldM;
            item.customMesh = mc.GetMesh();
            item.albedo = sky->GetTint();
            item.textureLayer = -1;
            item.metallic = 0.0F;
            item.roughness = 1.0F;
            if (mat != nullptr && mat->GetBaseColorTexture()) {
                const Vector3& t = mat->GetTint();
                item.albedo = {item.albedo.x * t.x, item.albedo.y * t.y, item.albedo.z * t.z};
                item.textureLayer = findOrAddTexture(mat->GetBaseColorTexture());
            }
            item.shadowFlags = 0;
            drawList.PushBack(item);
            return;
```

### 步骤 4 — 看片元里的天空模式

*天空路径：视线、等距柱状采样、Box / Dome / Plane 的程序渐变。*

```glsl
// shaders/scene.frag (lines 384–424)
    if (push.skyMode != 0) {
        vec3 cam = ubo.cameraPos.xyz;
        // Per-pixel world view ray — linear interpolation of vWorldPos is inside the sky mesh, not on the
        // sphere/plane, so normalize(interp - cam) warps when the camera rotates (HDR equirect swims).
        vec2 vp = max(ubo.viewportSize.xy, vec2(1.0));
        float sx = (gl_FragCoord.x + 0.5) / vp.x;
        float sy = (gl_FragCoord.y + 0.5) / vp.y;
        // Y: no extra sign flip — negating made equirect appear vertically inverted vs PerspectiveVulkan.
        vec2 ndc = vec2(sx * 2.0 - 1.0, sy * 2.0 - 1.0);
        vec4 farH = ubo.invViewProj * vec4(ndc, 1.0, 1.0);
        vec3 farW = farH.xyz / max(farH.w, 1e-5);
        vec3 dir = normalize(farW - cam);
        vec3 skyCol;
        // Textured sky (box / dome / plane): equirect from view ray. TryLoadFromFile uses
        // stbi_set_flip_vertically_on_load(1), so GPU v=0 is the image file bottom; equirect zenith is
        // usually at the file top → map zenith (mu=0) to v=1 via vEq = 1 - mu.
        if (vTextureLayer >= 0) {
            int layer = clamp(vTextureLayer, 0, 15);
            float phi = atan(dir.z, dir.x) / (2.0 * PI) + 0.5;
            phi = fract(phi);
            float mu = acos(clamp(dir.y, -1.0, 1.0)) / PI;
            float vEq = 1.0 - mu;
            vec4 tex = textureLod(sceneTextures, vec3(phi, vEq, float(layer)), 0.0);
            skyCol = afireSrgbToLinear(tex.rgb) * push.albedoTint.rgb;
        } else if (push.skyMode == 1) {
            vec3 horizon = push.albedoTint.rgb;
            vec3 zenith = mix(horizon, vec3(0.45, 0.62, 0.95), 0.65);
            skyCol = mix(horizon, zenith, clamp(dir.y * 0.5 + 0.5, 0.0, 1.0));
        } else if (push.skyMode == 2) {
            float mu = acos(clamp(dir.y, -1.0, 1.0)) / PI;
            vec3 low = push.albedoTint.rgb;
            vec3 high = vec3(0.55, 0.78, 1.0);
            skyCol = mix(low, high, clamp(1.0 - mu, 0.0, 1.0));
        } else {
            float h = clamp(vTexCoord.y, 0.0, 1.0);
            vec3 bottom = push.albedoTint.rgb;
            vec3 top = vec3(0.75, 0.88, 1.0);
            skyCol = mix(bottom, top, h);
        }
        outColor = vec4(skyCol, 1.0);
        return;
```

### 步骤 5 — 对比贴图和程序渐变

在 `SkyDemo::ApplySkyModeVisuals` 里注意：HDR 路径把等距柱状图绑在 `MaterialComponent` 上；文件缺失时回退到只有色调的程序渐变。临时改一下资源路径就能切换。

### 步骤 6 — 里程碑：飞行相机下的三种模式

你应该看到：旋转相机时地平线 **稳定**（不游动），TAB 切换模式，参考立方体仍然由标准 BRDF 照亮。每种模式抓一帧记在笔记里。

## 5. 它和引擎其余部分怎么接

**天空几何** 构建本章引用的球和平面网格。**天空管线分支** 绑定 `pipelineSky` 和排序，让不透明道具画在背景之上。**IBL 基础** 可以复用天空绘制项上登记的同一等距柱状层。

## 6. 坑与调试

- **用插值的 vWorldPos 当方向** — 相机一转等距柱状图就游动；像 Afire 一样用逐像素射线。
- **天空仍然走 BRDF** — 背景会发暗或着色不对；`skyMode != 0` 时提前返回。
- **等距柱状图的 V 翻转错了** — 天顶跑到底部；Afire 用 `vEq = 1.0 - mu` 对齐 stbi 的垂直翻转。
- **多个天空同时启用** — 每个都会提交一条绘制；除非有意分层，否则一个场景只留一个活动天空。

## 7. 练习

1. 打印一帧里每条绘制的 `item.skyMode`，应该恰好有一条不是 None。
2. 在带 HDR 贴图的 Box 模式上把相机转 360°，确认地平线保持水平。
3. 把每个 `SceneSkyMode` 值对到 `scene.frag` 里的程序渐变分支。
4. 关掉 `SkyComponent`，确认受光网格仍然能画，只是清屏色露出缺口。
5. 对比贴图版的 Box 和 Dome：等距柱状数学相同，程序回退不同。

## 小结

SceneSkyMode 为每条绘制项选择天空着色路径；SkyComponent、网格和可选纹理驱动 Box / Dome / Plane，并用视线做等距柱状采样。

---

下一章：[天空几何](02-sky-meshes-chi.md)。
