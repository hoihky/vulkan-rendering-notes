# 二维光照

> **跟着做的里程碑：** 在 RenderLayers2DDemo 里旋转方向光时，受光精灵随之变亮变暗。

**本章你要学会：**

- 通过 SpriteLighting2DComponent 给精灵套上简化光照模式。
- 在 sprite.frag 里复用场景 UBO 的方向光和聚类点光源。
- 判断何时该用边缘光或脉冲这类 HDR 模式，何时保持完全无光照。

## 1. 要解决的问题

横版和 ARPG 风格里，纯贴图看起来是平的。**二维光照** 用和三维场景相同的方向太阳、以及可选的点光源去调制精灵反照率，又不必为每块广告牌付完整 BRDF、法线贴图或阴影贴图比较的代价。

Spark 在 `sprite.frag` 里做了五种模式，数据来自提交时从 `SpriteLighting2DComponent` 收集的逐实例字段。里程碑：跑 `RenderLayers2DDemo`，给角色图集打开受光模式，旋转太阳，直到精灵明暗符合预期。

## 1b. 概念深挖 — 五种光照模式，一条实例化管线

### 模式整数在 sprite.frag 里分支，不拆管线

Spark 把每个精灵的着色编成实例记录上的 `lightingMode`。片元着色器对无光照（0）提早返回，再对受光、边缘光、脉冲和聚类点光源逐步加重计算，全在一条管线里：

```glsl
// shaders/sprite.frag (lines 41–54)
    if (vLightingMode == 0) {
        outColor = base;
        return;
    }
    if (vLightingMode == 1) {
        vec2 l2 = normalize(ubo.lightDir.xy + vec2(1e-5));
        vec2 n2 = normalize(vLocalXY + vec2(1e-5));
        float ndl = max(0.0, dot(n2, l2));
        float amb = clamp(vLightingA.x, 0.0, 1.0);
        float dif = max(vLightingA.y, 0.0);
        vec3 lit = base.rgb * (amb + dif * ndl);
        outColor = vec4(lit, base.a);
        return;
    }
```

模式 4 复用和 `scene.frag` 相同的聚类灯光 SSBO，点光源只有一条上传路径。

### 二维受光数学有意比 PBR 便宜

受光模式用单位四边形角点的 `vLocalXY`，把太阳方向投到广告牌平面上。基线路径没有法线贴图，也不比较阴影贴图。边缘光（2）和脉冲（3）可以把 HDR 推过 1.0；第十部分的色调映射会正确显示它们。

### 提交把 SpriteLighting2DComponent 拷进实例参数

美术在 `SpriteComponent` 旁边挂 `SpriteLighting2DComponent`。提交把模式和两块 `Vector4` 参数拷进 `SceneSpriteDraw::lightingParam0/1`，再由 `FillSpriteInstanceGpu` 打包给 GPU。要加模式 6，必须在同一次提交里更新 C++ 枚举、实例结构体和 GLSL 分支。

## 2. 核心概念

### SpriteLighting2DMode 的分类

Spark 把每个精灵的着色编在 `SpriteLighting2DMode` 里，存在 `SceneSpriteDraw::lightingMode` 上，再作为扁平 `int` varying 传给 GPU。`sprite.frag` 里的模式：

| 模式 | 名称 | 片元行为 |
|------|------|-------------------|
| 0 | None / 无光照 | `tex × tint`，不算光照 |
| 1 | 受光 | 二维平面上的环境光加方向点积 |
| 2 | 边缘光 | 由局部 XY 径向距离得到的边缘发光 |
| 3 | 脉冲 | 用 `ubo.timeGlobal` 随时间变化的自发光 |
| 4 | 聚类 | 从聚类 SSBO 加上点光源 |

模式 2 和 3 可以把 HDR 推过 1.0，色调映射（第十部分）会正确显示。模式 4 复用和 `scene.frag` 相同的聚类灯光缓冲，点光源只有一条上传路径。美术在 `SpriteComponent` 旁边挂 `SpriteLighting2DComponent`；提交把模式和两块 `Vector4` 参数拷进实例记录。

模式整数必须在 C++ 的 SpriteLighting2DMode 枚举和 GLSL 分支之间保持同步。加模式 5 时要复查着色器和 FillSpriteInstanceGpu 的补齐。RenderLayers2DDemo 会循环预设；抄一种外观时，对比 param0 和 param1。

以后加第六种光照模式时，把它当成 **着色器契约的变更**：同一次提交里更新 C++ 枚举、`FillSpriteInstanceGpu`、GLSL 分支，以及 ImGui 预设表。Spark 把模式做成连续整数，而不是位域，片元着色器可以提早返回，不必查表。在 `RenderLayers2DDemo` 里，每一排精灵用不同模式、共享图集 UV。在 RenderDoc 里对比实例缓冲，会看到只有 `lightingMode` 和参数向量变了，绘制签名不变。这就是风格化二维的模式：一条实例化管线，靠实例数据换很多外观。


### 二维方向光的数学

受光模式（1）用单位四边形角点的 `vLocalXY` 和场景 UBO 的 `ubo.lightDir.xy`，把光照投到精灵的 **广告牌平面**：

```glsl
vec2 l2 = normalize(ubo.lightDir.xy);
vec2 n2 = normalize(vLocalXY);
float ndl = max(0.0, dot(n2, l2));
vec3 lit = base.rgb * (amb + dif * ndl);
```

这有意比完整 PBR 便宜：没有法线贴图，基线路径也不比较阴影贴图。`lightingParam0.x/y` 带着美术调过的环境和漫反射缩放（`SpriteLighting2DComponent::param0`）。横版把四边形法线当成朝向 +Z；旋转实体，受光渐变跟着转。俯视游戏要考虑第 3 章的 `HorizontalAbsVelX` 状态机是否和你选的光方向对齐。

受光模式只用 lightDir.xy。太阳在地平线附近时，三维仰角仍会影响 XY 投影。lightDir.xy 长度为零时，着色器里的 normalize 会用一个很小的量垫一下。在演示里旋转太阳，核对直立角色精灵上的渐变方向。

在 ThreeDDemo 里，用同一次太阳旋转对比 **受光精灵** 和 **受光网格**。网格用切线空间法线和阴影贴图；精灵用四边形角点位置伪造的二维法线。广告牌转得很厉害、又从上方看时，这个近似会坏。横版可以接受，等距游戏若不在关卡里调整光方向就值得怀疑。`lightingParam0.x` 和 `.y` 是美术旋钮：夜戏可以抬高环境光而不改全局 UBO，也可以加大漫反射做出高对比的漫画明暗。按角色原型记下默认参数预设，玩法代码运行时只换模式整数。


### 边缘光与脉冲这类风格化模式

**边缘光模式（2）** 在局部空间里量到四边形中心的距离：`length(vLocalXY) * 2.0`，再把 `(1 - r)` 按 `lightingParam0.w` 做幂。结果加上一圈有颜色的边：火把、魔法光晕、选中轮廓。**脉冲模式（3）** 调用 `pulse01(hz)`，用 `sin(ubo.timeGlobal.x * hz * 2π)`，并把 `lightingParam0.rgb` 的自发光混进去，还可以用 `lightingParam1.y` 让底色变暗。

两种模式都在色调映射之前输出线性 HDR 辐射亮度。它们适合玩法反馈（受击闪、收集物闪光），不必另做动画帧。演示跑着的时候，在 ImGui（第 7 章）里调 `param0.w`（边缘光幂）和 `param1.x`（强度）。

脉冲频率来自 param0.w，单位是赫兹。接近零时着色器仍会钳到 0.01。边缘光幂 param0.w 低于 0.05 时同样会钳。没有色调映射时，HDR 脉冲可以超出显示范围。始终在最终交换链图像上评估。

边缘光把四边形当成局部空间里的 **径向遮罩**，不是物理光照响应。策略游戏的选中环和动作游戏的受击闪，都能干净地映射到模式 2 和 3，不必新纹理。若必须在受光之上再叠边缘光，Spark 选择单独的模式，而不是组合标志。需要边缘光加受光同时存在时，加一条专用模式分支，不要临时嵌套条件。按无障碍的光敏安全指南去看脉冲频率；大面积全屏精灵上 `param0.w` 超过 8 Hz 会分散注意力。若打开了很猛的泛光，在色调映射之前抓 HDR 值，确认脉冲峰值还在萤火虫钳制阈值之下。


### 精灵上的聚类点光源

模式 4 在 `ubo.clusterDepth.w >= 0.5` 时循环聚类点光源，门槛和 `scene.frag` 的点光源 PBR 相同。每个精灵累加：

```glsl
acc += base.rgb * lc * intens * sparkPointAttenuation(d, range) * difs;
```

精灵用 **世界位置**（`vWorldPos`）算距离，不用二维平面近似。角色附近的点光源因此能和邻近网格一致地影响多个精灵。模式 4 的代价是 O(灯光数 × 精灵数）。把整层瓦片都标成聚类受光之前先剖析。`RenderLayers2DDemo` 把多种预设并排摆出来。

聚类模式尊重 clusterDepth.w 门槛。UBO 里关掉聚类后，模式 4 会表现得像只用 param0.x 的环境光。点光源数量用 min() 封顶循环，超出的灯会被静默截掉。

模式 4 是精灵路径里 **贵的那条**：每个实例都要循环，上限是 `kMaxClusteredPointLights`。留给主角、Boss 光晕、以及靠近动态灯的互动道具，不要给改成精灵的背景树叶。门槛 `ubo.clusterDepth.w >= 0.5` 和 `scene.frag` 一致，所以在场景 UBO 里关掉聚类灯，精灵会自动退化成只有环境光，不必另做一个开关。距离用顶点着色器的 `vWorldPos`，包含实体的完整三维变换。站在平台上、抬高了的精灵，收到的点光源和地面 Y 上的不同。灯光数量突然升高时，核对聚类上传路径对网格和精灵的去重是否一致。


### 复用场景 UBO 和头文件

`sprite.frag` 包含和三维路径相同的头：

```glsl
#include "scene_ubo.glsl"
#include "clustered_lights.glsl"
#include "color_space.glsl"
```

方向 `lightDir`、`lightColor`、与曝光相关的字段，以及聚类元数据，都从 **集合 0 绑定 0** 来，不必为二维再做一份 uniform 缓冲。在 ThreeDDemo 里旋转太阳时，受光精灵和网格响应同一个向量。sRGB 解码之后，光照数学保持在 **线性空间**；中间相乘不要套 gamma。显示编码归色调映射通道。

精灵通道和场景用同一个 DescriptorSet。改 `scene_ubo.glsl` 的 UBO 布局时，精灵管线和场景管线要一起重建。timeGlobal.x 驱动脉冲，确认 WriteUniformBuffer 每帧都更新。

再做一份二维 UBO 会把上传带宽翻倍，而且设计师在 ThreeDDemo 里调光时，太阳方向会对不齐。Spark 让 `sprite.frag` 的包含图有意镜像 `scene.frag` 的头文件，结构体布局一变，两个模块会一起在编译期失败。给 `scene_ubo.glsl` 加新字段时（风向、时间渐变），精灵着色器即使今天不用，也会免费继承。UBO 里的曝光和雾只通过色调映射和后处理间接影响精灵；基线片元路径不对精灵做雾。室外场景把地形雾（第十二部分）和前景精灵角色放在一起时，记住这层分离。


### 提交时的 ECS 接线

`SpriteLighting2DComponent` 是可选的。`SceneSubmit` 期间如果存在，提交会拷贝：

```cpp
sd.lightingMode = lit->GetMode();
sd.lightingParam0 = lit->GetParam0();
sd.lightingParam1 = lit->GetParam1();
```

没有的话，模式保持 `None`（无光照）。玩法可以在运行时改参数，例如无敌时加大脉冲强度。不要在 `sprite.frag` 里按玩法标志分支；可调量走参数向量，一个 SPIR-V 模块服务所有模式。只有剖析证明分支代价占主导之后，才按模式拆管线。

没有 SpriteLighting2DComponent 的精灵默认是模式 None，GPU 上是零代价的提早返回。玩法中途加上组件不必重建管线，只改实例字段。

提交时拷贝，让 **玩法保持可变**，而 GPU 快照在这一帧内不可变。无敌强化可以在 `OnUpdate` 里对 `lightingParam1.x` 的脉冲强度做 lerp；提交在 `PresentFrame` 之前把最终值写一次。不要把 `SpriteLighting2DComponent` 指针缓存在 `SceneRenderParams` 里。以后若多线程，实体可能在提交和录制之间消失。可选组件意味着无光照道具除了默认的模式零之外，不多付 SSBO 字节。为排序给精灵分批时，光照模式不影响排序键，除非你显式加材质桶。Spark 先按层、层内顺序和 Y 锚点排。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 落在哪里。

### 实例 SSBO 里的整数模式

**概念：** SpriteLighting2DMode 的分类

**决策：** 实例 SSBO 里的整数模式

**为什么：** 一条绘制路径同时服务无光照的 HUD 式精灵和风格化受光角色，不必另做渲染器对象。

**在 Spark 里：** `shaders/sprite.frag`，模式分支第 41–93 行。

### SpriteLighting2DComponent 的 param0 环境与漫反射

**概念：** 二维方向光的数学

**决策：** SpriteLighting2DComponent 的 param0 环境与漫反射

**为什么：** 美术调对比不必重编译着色器；提交原样转发参数。

**在 Spark 里：** `include/spark/ecs/components/rendering/SpriteLighting2DComponent.hpp`。

### 时间来自场景 UBO 的 timeGlobal

**概念：** 边缘光与脉冲

**决策：** 时间来自场景 UBO 的 timeGlobal

**为什么：** 脉冲和读同一时钟的玩法系统保持同步，不必再做一套计时器。

**在 Spark 里：** `sprite.frag` 的 `pulse01()` 第 30–33 行。

### 共享的聚类 SSBO 绑定

**概念：** 精灵上的聚类点光源

**决策：** 共享的聚类 SSBO 绑定

**为什么：** 一次灯光上传同时喂给网格和精灵；用 UBO 门槛关掉聚类，代价立刻归零。

**在 Spark 里：** sprite.frag 里的 `#include "clustered_lights.glsl"`。

### 和场景通道同一个描述符集

**概念：** 复用场景 UBO 和头文件

**决策：** 和场景通道同一个描述符集

**为什么：** 精灵通道绑定 `sceneDescriptors.DescriptorSet(frameIndex)`，不必再分配一份 UBO。

**在 Spark 里：** `VulkanRenderer.cpp` 第 315–325 行的 `VulkanSpriteRecordContext`。

### 精灵实体上的可选组件

**概念：** 提交时的 ECS 接线

**决策：** 精灵实体上的可选组件

**为什么：** 无光照精灵不多付组件内存；受光精灵显式加入。

**在 Spark 里：** `SceneSubmit.cpp` 精灵循环第 360–364 行。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `shaders/sprite.frag`
- `include/spark/ecs/components/rendering/SpriteLighting2DComponent.hpp`
- `src/spark/scene/SceneSubmit.cpp`
- `include/spark/demo/RenderLayers2DDemo.hpp`

### 步骤 1 — 读 SpriteLighting2DComponent

精灵实体上的可选受光模式。

*SpriteLighting2DComponent*

```cpp
// include/spark/ecs/components/rendering/SpriteLighting2DComponent.hpp (lines 13–37)
class SpriteLighting2DComponent final : public GameComponent {
public:
    static constexpr ComponentKind TypeKind = ComponentKind::SpriteLighting2D;

    [[nodiscard]] ComponentKind Kind() const noexcept override { return TypeKind; }

    explicit SpriteLighting2DComponent(
            SpriteLighting2DMode modeIn = SpriteLighting2DMode::None,
            Vector4 param0In = {1.0F, 1.0F, 1.0F, 1.0F},
            Vector4 param1In = {1.0F, 0.0F, 0.0F, 0.0F}) noexcept
            : mode(modeIn), param0(param0In), param1(param1In) {}

    [[nodiscard]] SpriteLighting2DMode GetMode() const noexcept { return mode; }
    [[nodiscard]] const Vector4& GetParam0() const noexcept { return param0; }
    [[nodiscard]] const Vector4& GetParam1() const noexcept { return param1; }

    void SetMode(SpriteLighting2DMode m) noexcept { mode = m; }
    void SetParam0(const Vector4& v) noexcept { param0 = v; }
    void SetParam1(const Vector4& v) noexcept { param1 = v; }

private:
    SpriteLighting2DMode mode = SpriteLighting2DMode::None;
    Vector4 param0{1.0F, 1.0F, 1.0F, 1.0F};
    Vector4 param1{1.0F, 0.0F, 0.0F, 0.0F};
};
```

### 步骤 2 — 看受光和边缘光分支

sprite.frag 里的模式 1 到 3。

*受光、边缘光、脉冲*

```glsl
// shaders/sprite.frag (lines 41–74)
    if (vLightingMode == 0) {
        outColor = base;
        return;
    }

    if (vLightingMode == 1) {
        vec2 l2 = normalize(ubo.lightDir.xy + vec2(1e-5));
        vec2 n2 = normalize(vLocalXY + vec2(1e-5));
        float ndl = max(0.0, dot(n2, l2));
        float amb = clamp(vLightingA.x, 0.0, 1.0);
        float dif = max(vLightingA.y, 0.0);
        vec3 lit = base.rgb * (amb + dif * ndl);
        outColor = vec4(lit, base.a);
        return;
    }

    if (vLightingMode == 2) {
        float r = length(vLocalXY) * 2.0;
        float rim = pow(max(0.0, 1.0 - r), max(0.05, vLightingA.a));
        vec3 rimc = vLightingA.rgb * rim * max(0.0, vLightingB.x);
        outColor = vec4(base.rgb + rimc, base.a);
        return;
    }

    if (vLightingMode == 3) {
        float hz = max(0.01, vLightingA.w);
        float pulse = pulse01(hz);
        float str = max(0.0, vLightingB.x);
        float mixb = clamp(vLightingB.y, 0.0, 1.0);
        vec3 emit = vLightingA.rgb * pulse * str;
        vec3 col = base.rgb * mix(1.0, 0.55 + 0.45 * pulse, mixb) + emit;
        outColor = vec4(col, base.a);
        return;
    }
```

### 步骤 3 — 读聚类精灵循环

模式 4 的点光源。

*聚类精灵*

```glsl
// shaders/sprite.frag (lines 76–93)
    if (vLightingMode == 4) {
        vec3 acc = base.rgb * clamp(vLightingA.x, 0.0, 1.0);
        float difs = max(0.0, vLightingA.y);
        if (ubo.clusterDepth.w >= 0.5) {
            uint numPt = min(clusterLights.numPointLights, kMaxClusteredPointLights);
            for (uint i = 0u; i < numPt; ++i) {
                vec3 p = clusterLights.pointPositionRange[i].xyz;
                float range = max(clusterLights.pointPositionRange[i].w, 1e-3);
                vec3 lc = clusterLights.pointColorIntensity[i].xyz;
                float intens = clusterLights.pointColorIntensity[i].w;
                float d = distance(vWorldPos, p);
                float att = sparkPointAttenuation(d, range);
                acc += base.rgb * lc * intens * att * difs;
            }
        }
        outColor = vec4(acc, base.a);
        return;
    }
```

### 步骤 4 — 顺着提交接线走

提交时拷贝光照字段。

*SpriteLighting2D 的提交*

```cpp
// src/spark/scene/SceneSubmit.cpp (lines 360–366)
        if (const SpriteLighting2DComponent* lit = o->GetComponent<SpriteLighting2DComponent>()) {
            sd.lightingMode = lit->GetMode();
            sd.lightingParam0 = lit->GetParam0();
            sd.lightingParam1 = lit->GetParam1();
        }
        sd.blendMode = SceneSubmitDetail::ResolveSpriteBlendMode(*o);
        params.sprites.PushBack(sd);
```

### 步骤 5 — 跑 RenderLayers2DDemo

对比无光照、受光、边缘光、脉冲预设。

### 步骤 6 — 在无光照和受光之间切换

同一图集帧，旋转太阳。

### 步骤 7 — 剖析分支代价

全屏无光照，对比全屏聚类受光。

### 步骤 8 — 里程碑：太阳方向影响受光精灵

受光精灵响应方向光。

## 5. 和引擎其余部分怎么接

二维光照读取第四部分的 **场景 UBO** 和 **聚类 SSBO**。**HDR 色调映射**（第十部分）显示超过 1.0 的自发光脉冲和边缘光。**精灵动画**（第 3 章）更新 UV 矩形，与光照模式无关。**平台跳跃管线**（第 8 章）把受光的玩家精灵和无光照 UI 放在一起。

**帧图提醒：** 模拟和组件更新发生在 `OnUpdate`；快照填充在 `OnRender` 或专门的提交里；GPU 工作在 `PresentFrame`。第十一部分和第十二部分没有任何一章从玩法里引入新的 Vulkan 调用，只是快照上的新数组，以及 `VulkanRenderer` 里的录制槽。每加一种绘制，都对照第十部分的 HDR 顺序：世界内容属于 HDR 子通道；显示 UI 属于色调映射之后。

受光精灵的帧图提醒：基线 Spark 里阴影贴图（第九部分）可以排除精灵绘制，但场景 UBO 里的方向光向量仍驱动模式 1。色调映射（第十部分）是评估边缘光和脉冲 HDR 峰值的必看表面。若在分支里加带法线贴图的二维，做成新的光照模式，不要把模式 1 的平面点积撑变形，教学路径才能保持稳定。

## 6. 陷阱与调试

- **把精灵当成三维网格** — 基线 sprite.frag 没有切线空间法线贴图；用模式 1 的平面点积。
- **在 gamma 空间里做光照** — 始终先用 `sparkSrgbToLinear` 解码 sRGB 反照率。
- **每个背景瓦片都开模式 4** — 每个精灵的聚类循环很贵；留给主角。
- **忘了 param0 的环境和漫反射默认值** — 环境为零时，受光模式的背面会黑得很狠。
- **旋转了 lightDir 却没更新 UBO** — 精灵和网格会对不上；WriteUniformBuffer 每帧上传一次。

**调试流程：** 画面不对时，抓 RenderDoc 并列出 (1) 通道名，(2) 附件格式，(3) 绑定的管线，(4) 一次失败绘制的推送常量或 SSBO 字节。和同一演示上的 Spark 抓帧对照。校验错误带 VUID，去查 Khronos 规范。在 CPU 侧记下快照数组大小（`sprites`、`tilemaps`、`draws`），常常能在进 GPU 调试之前发现提交是空的。

调试清单：(1) 确认实例 SSBO 里的 `lightingMode`，(2) 确认光照相乘之前做了 sRGB 解码，(3) 把 `ubo.lightDir.xy` 和网格着色对照，(4) 模式 4 只在主角精灵上剖析。校验很少抓住错误的模式整数。和 RenderLayers2DDemo 那一排做视觉对比更快。

## 7. 练习

1. 把每个 `SpriteLighting2DMode` 枚举值对到 `sprite.frag` 里的 `if (vLightingMode == N)` 分支。
2. 在火把精灵上调边缘光幂（`param0.w`），直到游戏分辨率下边缘读得出来。
3. 用 UBO 门槛关掉聚类灯，确认模式 4 在视觉上和模式 0 一致。
4. 在 RenderDoc 里对比着色器调用：全屏无光照，以及全屏聚类受光。
5. 列出每种模式读 `lightingParam0` 的哪些字段。

## 小结

二维光照在 sprite.frag 里用逐实例模式调制精灵反照率，并复用场景 UBO 和聚类灯。SpriteLighting2DComponent 在提交时提供模式和参数向量。

---

下一章：[精灵动画](03-sprite-anim-chi.md)。
