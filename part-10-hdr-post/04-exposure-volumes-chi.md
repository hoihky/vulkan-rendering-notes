# 曝光体积

> **跟着做的里程碑：** 走过体积边界时亮度平滑变化，而且不用重建 GPU 资源。

**本章你要学会：**

- 定义按摄像机位置覆盖后处理设置的体积。
- 每帧在 CPU 上把曝光解析成色调映射参数。
- 多个后处理体积重叠时按优先级取舍。
- 把曝光调色和直接光强度分开。

## 1. 要解决的问题

全局曝光适合均匀的室外。**室内、洞穴、电影节拍** 需要局部亮度。不停重平衡每一盏灯很脆。美术要的是 **看不见的区域**：摄像机走进去，就把曝光推向目标值。

**后处理体积** 在 CPU 上解决这件事：用摄像机位置测试作者摆好的包围范围，选出获胜体积，写入 `SceneRenderParams.exposure`，再把解析值传进 `RecordTonemap`。Spark 用 `PostProcessVolumeComponent` 和 `ApplyRegionalRenderVolumes`，不需要额外的渲染通道。

## 1b. 概念深挖 — CPU 解析体积，GPU 在色调映射里相乘

### 体积改的是 SceneRenderParams，不是 Vulkan 对象

玩法从不因为调曝光去调 Vulkan。每帧 `ApplyRegionalRenderVolumes` 走一遍 ECS，用摄像机位置测试有向盒或球的范围，在上传 uniform 之前把覆盖写进渲染快照：

```cpp
// src/spark/scene/volume/RenderVolumes.cpp (lines 88–114)
    world.ForEachActiveGameObject([&](GameObject* o) {
        const PostProcessVolumeComponent* post = o->GetComponent<PostProcessVolumeComponent>();
        if (post == nullptr || !post->IsEnabled()) return;
        if (!PointInsideVolume(cameraPositionWorld, *o, post->GetShape(), post->GetHalfExtents())) return;
        if (!postFound || post->GetPriority() > postPriority) {
            postFound = true;
            postPriority = post->GetPriority();
            if (post->HasExposureOverride()) {
                params.exposure = post->GetExposure();
            }
            if (post->HasSsaoOverride()) {
                params.ssaoEnabled = post->GetSsaoEnabled();
            }
        }
    });
```

这是严格的 **优先级胜者**：重叠时数字更大的赢，不是按距离加权混合。

### 曝光缩放色调映射输入，不缩放太阳强度

`PostProcessVolumeComponent` 也可以覆盖 `ambientScale`，那会影响场景 UBO 里的环境项。单靠曝光，是在 `tonemap.frag` 里用传给 `RecordTonemap` 的 `resolvedLighting.exposure` 去乘 HDR 辐射亮度。美术可以把洞穴的 **显示** 压暗，而不必重平衡每一盏方向光。

### 和雾共用体积数学

`VolumeRegions.cpp` 里的 `PointInsideVolume` 同时服务后处理和雾体积组件：同一套变换到局部空间的测试，每种体积有自己的优先级计数。解析跑起来时，摄像机位置必须已经是这一帧的最终值（物理之后、提交之前）。

## 2. 核心概念

### 后处理体积的数据

**后处理体积** 是看不见的区域。摄像机走进去，就覆盖与色调映射相关的设置：

```cpp
// Conceptual — see PostProcessVolumeComponent
VolumeShape shape;          // Box or sphere
Vector3 halfExtents;      // From transform scale
float exposure;             // Override multiplier
bool ssaoEnabled;           // Optional SSAO toggle
int priority;               // Winner on overlap
```

美术在编辑器里摆体积（第十三部分）：暗洞穴把曝光拉低，明亮室外恢复默认。基本曝光不需要额外渲染通道；CPU 每帧把当前生效值写出去。


### 每帧在 CPU 上解析

```text
对每个启用的 PostProcessVolumeComponent：
  若摄像机在范围内：
    记下优先级最高的体积
把覆盖写进 SceneRenderParams.exposure / ssaoEnabled
解析光照 → resolvedLighting.exposure
RecordTonemap(..., exposure)
```

玩法代码从不调用 Vulkan。体积改的是 **参数**，不是 GPU 对象。摄像机位置已知之后，`RenderVolumes.cpp` 里的 `ApplyRegionalRenderVolumes` 走一遍 ECS 组件。


### 点是否在体积内

Spark 支持随 GameObject 变换定向的 **盒** 和 **球**：

```text
盒：  每个轴 |localCam| <= halfExtents（在体积空间里）
球：  |localCam| <= 半径
```

`PointInsideVolume` 用逆变换把摄像机的世界位置变到体积局部空间。有向盒可以做出走廊形区域，不必用网格碰撞体。


### 重叠时的优先级

多个体积同时包住摄像机时，**优先级最高的赢**。Spark 的区域解析默认不做混合：

| 体积 A | 体积 B | 结果 |
|----------|----------|--------|
| 优先级 0，曝光 0.5 | 优先级 10，曝光 1.2 | 曝光 = 1.2 |

边界要平滑的话，可以按到体积表面的距离做 **边缘淡出**（以后再加），或者让作者摆的体积不重叠，过渡用手调。


### 曝光与灯光强度

曝光缩放的是 **色调映射输入**。除非你另外接上环境缩放覆盖，它不会去乘场景通道里太阳的 `lightColor`。美术因此可以把 **显示** 压暗，而不必重平衡每一盏灯。

`PostProcessVolumeComponent` 还暴露 `ambientScale` 覆盖。解析之后它影响场景 UBO 的环境项，不只是色调映射。


### 序列化与创作

体积范围来自 **TransformComponent** 的缩放乘以 halfExtents。存场景（第十三部分）必须留下：

- 启用标志、形状、halfExtents、优先级
- 哪些覆盖是开着的（`hasExposure`、`hasSsao`）
- 覆盖值本身

重新加载关卡之后，曝光行为应当复现，不必再手工摆一遍体积。


### 线性工作流核对

从反照率文件追一个纹素到显示器：

```text
sRGB PNG → sparkSrgbToLinear → BRDF → RGBA16F → × 曝光 → ACES → gamma → UNORM 交换链
```

多做一次 `pow(..., 2.2)`，或者漏掉解码，对比都会发灰。HDR 余量只有在色调映射之前、浮点缓冲里的太阳值 **超过 1.0** 时才有用。用 RenderDoc 的纹理检视确认。


### 后处理通道彼此隔离

色调映射和 SSAO 都画 **全屏三角形**，但渲染通道和输入视图不同。分成两个类，场景代码就不会在画世界时误绑交换链。每个后处理通道自己带推送常量（曝光，或 `ssaoRadius`），不必每帧重新分配 UBO。


### 实操深度与演示验证

### 实操深度

Spark 的参考演示（**ThreeDDemo**、**TerrainDemo**、**TimeOfDayDemo**）用来在你合并子系统之前，单独验证每一条渲染约定。每做完一步就跑与本章对应的演示。Spark 看起来对、你的移植不对时，几乎总是结构体布局、通道顺序或矩阵约定出了问题，而不是缺了某个 Vulkan 特性。

**描述符集 0** 装着场景 UBO、纹理数组、阴影贴图和点光源阴影 SSBO。绑定出错时，用 RenderDoc 的管线状态，按同一个绘制序号对照 Spark 绑了什么。加阴影或 HDR 时常见的回归是：重建了描述符集布局，交换链重建之后却忘了重新绑定阴影贴图视图。

**在飞帧索引**必须前后一致：CPU 写 UBO 槽 *i* 时，GPU 可能还在读上一帧提交留下的槽 *i*。`WriteUniformBuffer(frameIndex)` 上传的阴影矩阵，必须和传给 `RecordShadowMapPass`、以及场景通道描述符绑定的 `frameIndex` 是同一个。索引混用会让阴影晚一帧，看起来像时间滤波的 bug。

扩展 Spark 时，优先把 **纯 CPU 模块**（级联数学、渲染体积解析）写成不依赖 Vulkan 实例就能单测的代码。GPU 录制函数只消费预先算好的数组，不要在紧的绘制循环里再算视锥角点。


### 体积形状与变换

盒体积用组件半长乘以 GameObject 变换缩放，得到有向半长。球体积用最大缩放分量当半径。`PointInsideVolume` 把摄像机变到局部空间，雾（第 5 章）用同一个辅助函数。

优先级是 **严格的更大者获胜**，不是按距离加权。关卡里特殊体积的优先级数字要高于全局默认。


### 环境缩放覆盖

后处理体积除了曝光，还可以覆盖 `ambientScale`。它影响场景 UBO 的环境项，不只是色调映射。暗洞穴可以同时压低显示曝光 **和** 环境填充来定气氛，而不必挪太阳实体。


### 解析时机

`ApplyRegionalRenderVolumes` 在提交期间、GPU uniform 写入之前跑。玩法从不碰 Vulkan。解析执行时，摄像机位置必须已经是这一帧的最终值（物理之后、渲染之前）。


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


### 给玩法做曝光动画

闪光弹或走出洞穴，可以在 CPU 上随时间改 `PostProcessVolumeComponent` 的曝光，不必重编译着色器。在解析时插值曝光，或在 `ApplyRegionalRenderVolumes` 之前对组件字段做 lerp。UI 留在色调映射之后，亮度猛变时 HUD 仍然可读。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 落在哪里。

### PostProcessVolumeComponent

**概念：** 后处理体积的数据

**决策：** PostProcessVolumeComponent

**为什么：** 挂在空 GameObject 上的 ECS 组件；变换缩放定义世界范围。后处理创作和灯光、雾用同一套实体模型。

**在 Spark 里：** `include/spark/ecs/components/rendering/PostProcessVolumeComponent.hpp`。

### RenderVolumes 模块

**概念：** 每帧在 CPU 上解析

**决策：** RenderVolumes 模块

**为什么：** 一个函数 `ApplyRegionalRenderVolumes` 在提交期间改 `SceneRenderParams`，时机在 GPU uniform 写入之前。

**在 Spark 里：** `src/spark/scene/RenderVolumes.cpp` 第 55–115 行。

### 共用的 VolumeRegions 辅助

**概念：** 点是否在体积内

**决策：** 共用的 VolumeRegions 辅助

**为什么：** 同一套点在体积内的数学也服务雾体积（第 5 章）。一份实现，两种组件。

**在 Spark 里：** `src/spark/scene/VolumeRegions.cpp`（由 RenderVolumes 使用）。

### 严格的优先级胜者

**概念：** 重叠时的优先级

**决策：** 严格的优先级胜者

**为什么：** 对设计师可预期：数字更大的打败更小的。写进关卡设计说明；避免巨大的默认体积把特殊体积吞掉。

**在 Spark 里：** `ApplyRegionalRenderVolumes` 后处理循环里的优先级比较。

### 色调映射只读解析后的曝光

**概念：** 曝光与灯光强度

**决策：** 色调映射只读解析后的曝光

**为什么：** 显示调色和物理灯光能量脱钩。`RecordTonemap` 的最后一个参数就是它。

**在 Spark 里：** `VulkanRenderer.cpp` 第 362 行的 `resolvedLighting.exposure`。

### 组件字段写进场景文件

**概念：** 序列化与创作

**决策：** 组件字段写进场景文件

**为什么：** 经编辑器往返之后，洞穴和下城的节拍在加载、保存之后还在。

**在 Spark 里：** 第十三部分里 PostProcessVolumeComponent 的场景序列化挂钩。

### 包含 color_space.glsl

**概念：** 线性工作流核对

**决策：** 包含 color_space.glsl

**为什么：** 场景和 UI 里采样反照率的路径共用一个 sRGB 解码函数。

**在 Spark 里：** `shaders/color_space.glsl` 的 sparkSrgbToLinear。

### VulkanHdrTonemapPass 与 VulkanScreenSpaceEffectsPass 分开

**概念：** 后处理通道彼此隔离

**决策：** VulkanHdrTonemapPass 与 VulkanScreenSpaceEffectsPass 分开

**为什么：** 场景模块从不引入交换链呈现通道，只拿 HDR 句柄。

**在 Spark 里：** `include/spark/render/post/` 的模块拆分。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/ecs/components/rendering/PostProcessVolumeComponent.hpp`
- `src/spark/scene/RenderVolumes.cpp`
- `src/spark/render/core/VulkanRenderer.cpp`
- `include/spark/engine/SceneRenderParams.hpp`
- `src/spark/scene/VolumeRegions.cpp`

### 步骤 1 — 读 PostProcessVolumeComponent

注意这些字段：形状、halfExtents、优先级，以及带 `has*` 守卫标志的可选 SSAO 与曝光覆盖。

*后处理体积组件 API*

```cpp
// include/spark/ecs/components/rendering/PostProcessVolumeComponent.hpp (lines 9–60)
/** Regional post-process overrides (SSAO, exposure) blended into <c>SceneRenderParams</c>. */
class PostProcessVolumeComponent final : public GameComponent {
public:
    static constexpr ComponentKind TypeKind = ComponentKind::PostProcessVolume;

    [[nodiscard]] ComponentKind Kind() const noexcept override { return TypeKind; }

    [[nodiscard]] bool IsEnabled() const noexcept { return enabled; }
    void SetEnabled(const bool e) noexcept { enabled = e; }

    [[nodiscard]] VolumeShape GetShape() const noexcept { return shape; }
    void SetShape(const VolumeShape s) noexcept { shape = s; }

    [[nodiscard]] const Vector3& GetHalfExtents() const noexcept { return halfExtents; }
    void SetHalfExtents(const Vector3& e) noexcept { halfExtents = e; }

    [[nodiscard]] std::int32_t GetPriority() const noexcept { return priority; }
    void SetPriority(const std::int32_t p) noexcept { priority = p; }

    [[nodiscard]] bool HasSsaoOverride() const noexcept { return hasSsao; }
    [[nodiscard]] bool GetSsaoEnabled() const noexcept { return ssaoEnabled; }
    void SetSsaoEnabled(const bool e) noexcept {
        hasSsao = true;
        ssaoEnabled = e;
    }

    [[nodiscard]] bool HasExposureOverride() const noexcept { return hasExposure; }
    [[nodiscard]] float GetExposure() const noexcept { return exposure; }
    void SetExposure(const float e) noexcept {
        hasExposure = true;
        exposure = e;
    }

    [[nodiscard]] bool HasAmbientScaleOverride() const noexcept { return hasAmbientScale; }
    [[nodiscard]] float GetAmbientScale() const noexcept { return ambientScale; }
    void SetAmbientScale(const float s) noexcept {
        hasAmbientScale = true;
        ambientScale = s;
    }

private:
    bool enabled = true;
    VolumeShape shape = VolumeShape::Box;
    Vector3 halfExtents{6.0F, 4.0F, 6.0F};
    std::int32_t priority = 0;
    bool hasSsao = false;
    bool ssaoEnabled = true;
    bool hasExposure = false;
    float exposure = 1.0F;
    bool hasAmbientScale = false;
    float ambientScale = 1.0F;
};
```

### 步骤 2 — 顺着 RenderVolumes 的解析走

`ApplyRegionalRenderVolumes` 分别测试摄像机是否在雾体积和后处理体积里。后处理那段在覆盖存在时设置 `params.exposure` 和 `params.ssaoEnabled`。

*后处理体积的优先级解析*

```cpp
// src/spark/scene/RenderVolumes.cpp (lines 88–114)
    bool postFound = false;
    std::int32_t postPriority = 0;
    world.ForEachActiveGameObject([&](GameObject* o) {
        if (o == nullptr) {
            return;
        }
        const PostProcessVolumeComponent* post = o->GetComponent<PostProcessVolumeComponent>();
        if (post == nullptr || !post->IsEnabled()) {
            return;
        }
        if (!PointInsideVolume(cameraPositionWorld, *o, post->GetShape(), post->GetHalfExtents())) {
            return;
        }
        if (!postFound || post->GetPriority() > postPriority) {
            postFound = true;
            postPriority = post->GetPriority();
            if (post->HasSsaoOverride()) {
                params.ssaoEnabled = post->GetSsaoEnabled();
            }
            if (post->HasExposureOverride()) {
                params.exposure = post->GetExposure();
            }
            if (post->HasAmbientScaleOverride()) {
                params.ambientScale = post->GetAmbientScale();
            }
        }
    });
```

### 步骤 3 — 跟着曝光进到色调映射

解析后的光照把曝光带进 `RecordTonemap`。搜 `resolvedLighting.exposure`，看从参数到推送常量的整条 CPU 链。

*带曝光参数的色调映射录制*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 355–362)
    hdrTonemapPass.RecordTonemap(
            commandBuffer,
            imageIndex,
            frameIndex,
            presentRenderPass.vkPass,
            presentSwapchain().extent,
            presentationFramebuffers,
            resolvedLighting.exposure);
```

### 步骤 4 — 摆测试体积

做一个暗洞穴体积（曝光 0.4）和明亮室外默认（1.0）。让摄像机走过边界，看 HDR 和色调映射输出里亮度怎么变。

### 步骤 5 — 把混合后的曝光打出来

调节时用 ImGui 标签。穿过体积边界时，数值应当平滑变化；只有优先级突然切换时才允许一帧跳变。

### 步骤 6 — 重叠测试

两个重叠体积、优先级不同，确认胜者符合严格优先级。写给关卡设计师。

### 步骤 7 — SSAO 覆盖体积

明亮室外体积里关掉 SSAO，森林里保持打开。走解析里的 `HasSsaoOverride` 路径。

### 步骤 8 — 序列化再加载

把带体积范围的场景存下来再加载，确认曝光覆盖能复现，不必手工重摆（和第十三部分集成）。

## 5. 和引擎其余部分怎么接

体积影响的是 **色调映射和可选 SSAO**，不改变阴影通道顺序。第十二部分从室外进室内，靠的就是这个。第十一部分的屏幕 UI 忽略体积，它在色调映射之后、显示空间里画。第 5 章的雾体积共用同一次 `RenderVolumes` 解析。


第三部分的 std140 UBO 规则管着级联数组。第八部分的粒子通常不接收阴影。阴影和 HDR 通道稳定之前，校验层应保持打开。

## 6. 陷阱与调试

- **边界处突然跳变** — 美术觉得过渡太硬，就加边缘淡出（Spark 用的是严格的内外判断）。
- **巨大的默认体积吞掉特殊体积** — 用优先级，并把室内体积做小。
- **曝光写成 EV 还是线性没说清** — Spark 用线性乘数；给设计师写明白（2 倍大约亮一档）。
- **指望体积把太阳压暗、却没有环境覆盖** — 曝光在色调映射一侧；要压太阳填充，还得覆盖环境缩放。

- **跳过 RenderDoc 的通道顺序检查** — 真正的问题是通道先后，却会在矩阵 bug 上耗掉几小时。
- **级联矩阵上传时转置了** — 摄像机横移时阴影会横向滑动。

## 7. 练习

1. 摆两个重叠体积，核对曝光的优先级胜者。
2. 给闪光弹恢复做曝光关键帧动画。
3. 把体积范围序列化进场景文件再加载，确认覆盖还在。
4. 同一太阳角度，对比体积内外的截图。
5. 写下美术该用的线性曝光滑条范围（0.25–2.0）。

## 小结

曝光体积是每帧在 CPU 上解析的区域，把后处理设置写进 SceneRenderParams。Spark 用 PostProcessVolumeComponent，重叠时严格按优先级，再把解析后的曝光传给 RecordTonemap。

---

下一章：[雾体积](05-fog-chi.md)。
