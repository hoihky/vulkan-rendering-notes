# 雾体积

> **跟着做的里程碑：** TerrainDemo 里远处地形淡进与天空一致的地平线颜色。

**本章你要学会：**

- 在线性 HDR 空间里做基于高度的雾。
- 用 ECS 雾体积和全局设置驱动雾。
- 在后处理采样之前，于前向场景着色器里合成雾。
- 让雾色贴合天空地平线，远处裁剪才看不出缝。

## 1. 要解决的问题

开放世界会露出 **绘制距离**、远处网格的 z-fighting，以及几何突然冒出来。**距离雾** 把像素混向地平线颜色，让远裁剪面在美术上消失。**高度雾** 加上贴地的雾气；**雾体积** 让设计师在沼泽、洞穴或毒区里覆盖密度和颜色。

Afire 用 `FogVolumeComponent` 和 `SceneRenderParams` 在 CPU 上解析雾参数。跟着做的一步，是在色调映射消费 HDR 颜色之前，把指数衰减接进 `scene.frag`。

## 1b. 概念深挖 — 线性 HDR 空间里的前向雾

### 区域雾和后处理体积一起在 CPU 上解析

`ApplyRegionalRenderVolumes` 在后处理循环之前先跑雾循环：同一套点在体积内的测试，优先级计数分开。摄像机进入 `FogVolumeComponent` 范围时，参数覆盖全局雾字段：

```cpp
// src/afire/scene/volume/RenderVolumes.cpp (lines 64–85)
        if (!fogFound || fog->GetPriority() > fogPriority) {
            fogFound = true;
            fogPriority = fog->GetPriority();
            params.fogEnabled = true;
            params.fogColor = fog->GetFogColor();
            params.fogDensity = fog->GetFogDensity();
            params.fogStart = fog->GetFogStart();
            params.fogEnd = fog->GetFogEnd();
        }
```

GPU 接到 `scene.frag` 是跟着做的一步：在 HDR 存储和色调映射之前，用视距把受光后的线性颜色混向 `fogColor`。

### 前向雾与基于深度的后处理雾

Afire 选择在场景着色器里 **前向应用**，这样自发光粒子和玻璃可以用材质标志跳过雾。基于深度的后处理雾会对自发光和透明排序一视同仁，更简单，但发光特效穿过雾时是错的。

```glsl
// build-along target in scene.frag (concept)
float dist = length(vWorldPos - ubo.cameraPos.xyz);
float fogAmt = 1.0 - exp(-fogParams.x * max(dist - fogParams.y, 0.0));
color = mix(color, fogColor, fogAmt);  // stay linear; skip sky branch
```

### 地平线颜色必须和天空一致

TimeOfDayDemo 把雾的色调配到天空参数上。日落时太阳变暖，雾色也应一起变暖，否则地形剪影会在橙色天空上露出一块蓝灰切口。雾在直接光照和阴影可见性之后；多雾的室外镜头里，SSAO 的接触变暗要单独调。

## 2. 核心概念

### 指数距离雾

**雾** 用离摄像机的距离，把着色颜色混向 **雾色**，从而藏起绘制距离，并定下气氛：

```glsl
fogAmount = 1.0 - exp(-density * max(distance - fogStart, 0))
color = mix(litColor, fogColor, fogAmount)
```

| 参数 | 效果 |
|-----------|--------|
| fogDensity | 越大，淡出越快 |
| fogStart / fogEnd | 给美术用的线性衰减替代方案 |
| fogColor | 应贴合天空地平线（第七部分） |

在 `scene.frag` 末尾、**线性 HDR** 里应用，要在 HDR 缓冲被 SSAO 和色调映射采样之前。


### 基于高度的衰减

贴地雾气用 **世界 Y** 把雾集中在地面附近：

```glsl
heightFactor = exp(-max(worldY - groundLevel, 0) * heightFalloff)
fogAmount *= heightFactor;
```

再和距离项合在一起，适合山谷和岸线。地形演示（第十二部分）收益很大：远处山丘溶进地平线颜色。


### 雾体积

`FogVolumeComponent` 和后处理体积是同一套机器：

```text
摄像机在雾体积内 → 覆盖 fogEnabled、fogColor、fogDensity、fogStart、fogEnd
优先级最高者获胜（与后处理体积相同）
```

`ApplyRegionalRenderVolumes` 的雾循环跑在后处理循环之前，优先级计数彼此独立。区域雾让本来晴朗的关卡里出现一块沼泽。


### 前向雾与后处理雾

| 做法 | 好处 | 代价 |
|----------|------|------|
| 前向（scene.frag） | 可以按材质跳过；用的是受光颜色 | 每个不透明像素都要算 |
| 后处理（只用深度） | 一次全屏通道 | 对自发光和玻璃一视同仁 |

Afire 把雾参数放在 `SceneRenderParams` 上，并期望场景着色器里做 **前向应用**。无光照或自发光材质在接上标志之后可以跳过雾。GPU 路径的注释也写了：数据可以先存在，着色器稍后才消费。


### 和天空颜色对齐

雾色不等于天空地平线时会出现接缝。**TimeOfDayDemo** 把雾的色调绑到时间天空参数上：太阳落下，雾和天空渐变一起变暖。

```text
fogColor ≈ lerp(groundAmbient, skyAmbient, horizonBlend)
```

雾色应从同一时间设置下的天空截图来，不要随便取一块灰。


### 雾、阴影与 SSAO

雾乘在直接光照和阴影可见性 **之后**。薄雾里阴影仍看得见；浓雾会把对比盖住。前向路径里，SSAO 在雾 **之前** 压暗环境光。室外要一起调，否则雾里的地面接触会过黑。


### 线性工作流核对

从反照率文件追一个纹素到显示器：

```text
sRGB PNG → afireSrgbToLinear → BRDF → RGBA16F → × 曝光 → ACES → gamma → UNORM 交换链
```

多做一次 `pow(..., 2.2)`，或者漏掉解码，对比都会发灰。HDR 余量只有在色调映射之前、浮点缓冲里的太阳值 **超过 1.0** 时才有用。用 RenderDoc 的纹理检视确认。


### 后处理通道彼此隔离

色调映射和 SSAO 都画 **全屏三角形**，但渲染通道和输入视图不同。分成两个类，场景代码就不会在画世界时误绑交换链。每个后处理通道自己带推送常量（曝光，或 `ssaoRadius`），不必每帧重新分配 UBO。


### 实操深度与演示验证

### 实操深度

Afire 的参考演示（**ThreeDDemo**、**TerrainDemo**、**TimeOfDayDemo**）用来在你合并子系统之前，单独验证每一条渲染约定。每做完一步就跑与本章对应的演示。Afire 看起来对、你的移植不对时，几乎总是结构体布局、通道顺序或矩阵约定出了问题，而不是缺了某个 Vulkan 特性。

**描述符集 0** 装着场景 UBO、纹理数组、阴影贴图和点光源阴影 SSBO。绑定出错时，用 RenderDoc 的管线状态，按同一个绘制序号对照 Afire 绑了什么。加阴影或 HDR 时常见的回归是：重建了描述符集布局，交换链重建之后却忘了重新绑定阴影贴图视图。

**在飞帧索引**必须前后一致：CPU 写 UBO 槽 *i* 时，GPU 可能还在读上一帧提交留下的槽 *i*。`WriteUniformBuffer(frameIndex)` 上传的阴影矩阵，必须和传给 `RecordShadowMapPass`、以及场景通道描述符绑定的 `frameIndex` 是同一个。索引混用会让阴影晚一帧，看起来像时间滤波的 bug。

扩展 Afire 时，优先把 **纯 CPU 模块**（级联数学、渲染体积解析）写成不依赖 Vulkan 实例就能单测的代码。GPU 录制函数只消费预先算好的数组，不要在紧的绘制循环里再算视锥角点。


### 雾参数的含义

`fogStart` / `fogEnd` 是给美术的线性斜坡端点；`fogDensity` 驱动指数项。摄像机在区域内时，`FogVolumeComponent` 覆盖全部字段，优先级最高者获胜，和后处理体积一样。

Afire 把参数放在 CPU 上。**接到 scene.frag 的 GPU 接线** 是跟着做的一步：在写入 HDR 之前，用视距把受光后的线性颜色混向 `fogColor`。


### 贴合地平线

`fogColor` 取当前时刻的天空地平线颜色，不要取中性灰。TimeOfDayDemo 把雾的色调和天空参数配在一起。对不上时，地形和天空穹顶相接处会有明显的 **色缝**。


### 前向雾的顺序

雾加在直接光照和阴影可见性 **之后**，加在 SSAO 和色调映射消费 HDR 缓冲 **之前**。只含自发光的材质可能需要跳过标志。浓雾如果把自发光和漫反射乘得一样重，发光粒子会看起来不对。


### 在 RenderDoc 里查 HDR

抓下 **ThreeDDemo** 之后，在色调映射之前选中 HDR 颜色附件。检视朝向太阳的像素：线性浮点应当超过 1.0。如果全部小于等于 1.0，要么曝光太低，要么场景着色器把太阳强度钳住了，要么你看错了附件（看的是交换链，不是 RGBA16F）。

同一像素在色调映射之后应当落在 0–1，并且不要三个通道都正好卡在 1.0，除非你有意让它溢出。

SSAO 暂存图（开启时）应当是被调制过的 HDR，强度为零时才会和原始场景一模一样。


### 后处理栈的顺序不变式

每一帧都必须成立：

```text
1. 阴影通道在 HDR 场景开始之前完成
2. HDR 场景结束 → 颜色处于 SHADER_READ 布局
3. SSAO（若开启）读取 HDR + 拷贝后的深度 → 暂存 RGBA16F
4. 色调映射读取暂存图或原始 HDR → 交换链
5. 屏幕 UI 与 ImGui 在色调映射之后（显示空间）
```

把第 4 条弄反、让 UI 画在色调映射之前，控件会被曝光缩放。违反第 2 条，SSAO 或色调映射去采样 HDR 时会触发校验错误。


### TimeOfDayDemo 里怎么摆雾

TimeOfDayDemo 把全局雾参数和天空颜色放在一起，可当作贴合地平线的雾色参考。日落时太阳变暖，雾色也应一起变暖，否则地形剪影会在橙色天空上露出蓝灰切口。


### 跟着做：把雾接进 scene_ubo

给 `scene_ubo.glsl` 加上 `vec4 fogParams`（密度、起点、终点、是否启用）和按 std140 补齐的 `vec3 fogColor`。`ApplyRegionalRenderVolumes` 解析完雾体积之后，`VulkanSceneUniformWriter` 从 `SceneRenderParams` 拷过去。在 `scene.frag` 的 main() 里、HDR 输出之前：

```glsl
if (fogParams.w > 0.5) {
    float dist = length(vWorldPos - ubo.cameraPos.xyz);
    float fogAmt = clamp((dist - fogParams.y) / max(fogParams.z - fogParams.y, 1e-3), 0.0, 1.0);
    fogAmt = 1.0 - exp(-fogParams.x * dist);
    color = mix(color, fogColor, fogAmt);
}
```

保持线性。雾色应贴合第七部分的天空地平线。


### FogVolumeComponent 的字段

`FogVolumeComponent` 的形状 API 和后处理体积一样：盒或球、halfExtents、优先级、fogColor、密度、起点、终点。启用标志让设计师可以关掉而不删组件。解析写入 `SceneRenderParams` 的方式和全局雾字段相同。参数一旦上传，着色器分不出区域雾和全局雾。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### SceneRenderParams 上的雾字段

**概念：** 指数距离雾

**决策：** SceneRenderParams 上的雾字段

**为什么：** 提交时收集全局雾参数，密度、颜色、起止点可以交给场景 UBO 写入器。

**在 Afire 里：** `SceneRenderParams` 第 377–382 行的雾字段。

### 着色器一侧的高度项

**概念：** 基于高度的衰减

**决策：** 着色器一侧的高度项

**为什么：** 接到 scene.frag 之后，用 varying 里的世界 Y，不必额外纹理。

**在 Afire 里：** 场景着色末尾的前向雾块（和 Afire 参数一起实现）。

### FogVolumeComponent 加 RenderVolumes

**概念：** 雾体积

**决策：** FogVolumeComponent 加 RenderVolumes

**为什么：** 区域覆盖和后处理体积共用点在体积内的测试。

**在 Afire 里：** `RenderVolumes.cpp` 雾循环第 64–86 行。

### 目标：场景着色器里的前向雾

**概念：** 前向雾与后处理雾

**决策：** 目标：场景着色器里的前向雾

**为什么：** 可以按材质控制。无光照路径标了标志时，自发光粒子可以跳过雾。

**在 Afire 里：** 参数今天在 CPU 上；GPU 接线是跟着做的练习。

### 接入 TimeOfDayDemo

**概念：** 和天空颜色对齐

**决策：** 接入 TimeOfDayDemo

**为什么：** 室外演示里，雾色由天空和环境设置驱动。

**在 Afire 里：** `src/afire/demo/TimeOfDayDemo.cpp` 里随时间变化的雾参数。

### scene.frag 里雾在光照之后

**概念：** 雾、阴影与 SSAO

**决策：** scene.frag 里雾在光照之后

**为什么：** 薄雾里仍能保住阴影剪影；SSAO 单独调。

**在 Afire 里：** 顺序写成：BRDF → 阴影 → 雾 → HDR 输出。

### 包含 color_space.glsl

**概念：** 线性工作流核对

**决策：** 包含 color_space.glsl

**为什么：** 场景和 UI 里采样反照率的路径共用一个 sRGB 解码函数。

**在 Afire 里：** `shaders/color_space.glsl` 的 afireSrgbToLinear。

### VulkanHdrTonemapPass 与 VulkanScreenSpaceEffectsPass 分开

**概念：** 后处理通道彼此隔离

**决策：** VulkanHdrTonemapPass 与 VulkanScreenSpaceEffectsPass 分开

**为什么：** 场景模块从不引入交换链呈现通道，只拿 HDR 句柄。

**在 Afire 里：** `include/afire/render/post/` 的模块拆分。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Afire 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/scene/RenderVolumes.cpp`
- `include/afire/ecs/components/rendering/FogVolumeComponent.hpp`
- `include/afire/engine/SceneRenderParams.hpp`
- `src/afire/demo/TimeOfDayDemo.cpp`
- `shaders/scene.frag`

### 步骤 1 — 在 SceneRenderParams 里找到雾字段

Afire 把雾写成区域数据路径：GPU 还没消费之前，渲染快照上这些字段就已经在。

*雾的开关、颜色、密度、起止*

```cpp
// include/afire/engine/SceneRenderParams.hpp (lines 377–382)
    /** Regional fog from <c>FogVolumeComponent</c> (data path; GPU may ignore until wired). */
    bool fogEnabled = false;
    Vector3 fogColor{0.72F, 0.78F, 0.86F};
    float fogDensity = 0.0F;
    float fogStart = 8.0F;
    float fogEnd = 96.0F;
```

### 步骤 2 — 顺着雾体积解析走

摄像机进入 `FogVolumeComponent` 范围时，参数覆盖全局雾。优先级模式和后处理体积一样。

*雾体积的优先级解析*

```cpp
// src/afire/scene/RenderVolumes.cpp (lines 64–86)
    bool fogFound = false;
    std::int32_t fogPriority = 0;
    world.ForEachActiveGameObject([&](GameObject* o) {
        if (o == nullptr) {
            return;
        }
        const FogVolumeComponent* fog = o->GetComponent<FogVolumeComponent>();
        if (fog == nullptr || !fog->IsEnabled()) {
            return;
        }
        if (!PointInsideVolume(cameraPositionWorld, *o, fog->GetShape(), fog->GetHalfExtents())) {
            return;
        }
        if (!fogFound || fog->GetPriority() > fogPriority) {
            fogFound = true;
            fogPriority = fog->GetPriority();
            params.fogEnabled = true;
            params.fogColor = fog->GetFogColor();
            params.fogDensity = fog->GetFogDensity();
            params.fogStart = fog->GetFogStart();
            params.fogEnd = fog->GetFogEnd();
        }
    });
```

### 步骤 3 — 把雾接进场景 UBO

扩展 `scene_ubo.glsl` 和 uniform 写入器，带上雾参数。对齐方式按第三部分的 std140。

### 步骤 4 — 在 scene.frag 里做前向雾

在 main() 末尾算视距和雾量，`mix(litRadiance, fogColor, fogAmount)`，保持线性。天空绘制跳过（`push.skyMode`）。

### 步骤 5 — 在 TerrainDemo 上调

加大密度，直到远处山丘淡进地平线。雾色对齐第七部分的天空渐变。

### 步骤 6 — 用高度衰减做贴地雾

加上高度项，让雾集中在地形地面附近。在斜坡和山谷上核对。

### 步骤 7 — 雾和 SSAO 一起看

室外同时打开。雾体积里地面接触看起来发糊时，把 SSAO 强度略降一点。

### 步骤 8 — 区域雾体积测试

在一块区域里放高密度雾盒。走进走出，用 RenderVolumes 的优先级确认覆盖生效。

### 步骤 9 — 读 FogVolumeComponent 头文件

区域雾的创作组件，体积形状和后处理体积相同。

*雾体积组件字段*

```cpp
// include/afire/ecs/components/rendering/FogVolumeComponent.hpp (lines 9–38)
/** Regional fog overrides collected into <c>SceneRenderParams</c> each submit. */
class FogVolumeComponent final : public GameComponent {
public:
    static constexpr ComponentKind TypeKind = ComponentKind::FogVolume;

    [[nodiscard]] ComponentKind Kind() const noexcept override { return TypeKind; }

    [[nodiscard]] bool IsEnabled() const noexcept { return enabled; }
    void SetEnabled(const bool e) noexcept { enabled = e; }

    [[nodiscard]] VolumeShape GetShape() const noexcept { return shape; }
    void SetShape(const VolumeShape s) noexcept { shape = s; }

    [[nodiscard]] const Vector3& GetHalfExtents() const noexcept { return halfExtents; }
    void SetHalfExtents(const Vector3& e) noexcept { halfExtents = e; }

    [[nodiscard]] Vector3 GetFogColor() const noexcept { return fogColor; }
    void SetFogColor(const Vector3& c) noexcept { fogColor = c; }

    [[nodiscard]] float GetFogDensity() const noexcept { return fogDensity; }
    void SetFogDensity(const float d) noexcept { fogDensity = d; }

    [[nodiscard]] float GetFogStart() const noexcept { return fogStart; }
    void SetFogStart(const float s) noexcept { fogStart = s; }

    [[nodiscard]] float GetFogEnd() const noexcept { return fogEnd; }
    void SetFogEnd(const float e) noexcept { fogEnd = e; }

    [[nodiscard]] std::int32_t GetPriority() const noexcept { return priority; }
    void SetPriority(const std::int32_t p) noexcept { priority = p; }
```

## 5. 和引擎其余部分怎么接

雾和第七部分的天空颜色互相影响。第九部分的阴影在前向顺序里排在雾之前。第十二部分的地形距离剔除在视觉上和雾配对。第 4 章的后处理体积共用 `RenderVolumes.cpp` 的解析设施。


第三部分的 std140 UBO 规则管着级联数组。第八部分的粒子通常不接收阴影。阴影和 HDR 通道稳定之前，校验层应保持打开。

## 6. 陷阱与调试

- **雾在色调映射之后** — 空间错了；会出现条带，色温也不对。
- **雾作用到自发光粒子** — 无光照材质可能需要跳过雾。
- **半透明上用基于深度的后处理雾** — 排序会出问题；不透明世界优先用前向雾。
- **雾色和天空无关** — TerrainDemo 的地平线上能看见接缝。

- **跳过 RenderDoc 的通道顺序检查** — 真正的问题是通道先后，却会在矩阵 bug 上耗掉几小时。
- **级联矩阵上传时转置了** — 摄像机横移时阴影会横向滑动。

## 7. 练习

1. 在 TerrainDemo 上做带高度衰减的贴地雾。
2. 在 TimeOfDayDemo 里，用日落时的方向光颜色驱动雾色。
3. 对比前向雾和假想的基于深度的后处理雾，列出取舍。
4. 放一个区域雾体积，确认它的优先级高于全局雾设置。
5. 同一摄像机，雾开和雾关各截一张，看远山还能看见多少。

## 小结

雾在线性 HDR 里用距离和高度，把远处像素混向雾色。Afire 在 RenderVolumes 里于 CPU 上解析体积覆盖；在 scene.frag 里做前向应用，是跟着做的 GPU 一步。

---

下一章：[抓帧工具](06-capture-chi.md)。
