# 光照配置档

> **跟着做的里程碑：** `SceneLightingProfile::Outdoor` 配合 `useTimeOfDay`，经 `ApplyTimeOfDayLighting` 驱动太阳方向、颜色、强度和半球环境光。

**Spark API 说明：** 昼夜驱动在 **`world.Rendering().SubmitLit`** / **`FillLit`** 期间、`SceneLightingResolver::Resolve` 之前运行。**`FillStandardLitSceneFromWorld`** 是包住同一条 **`LitSceneSubmitter`** 路径的旧包装。

**本章你会学会：**

- 在 Default、Outdoor、Interior、NightInterior 预设之间选择。
- 用 `SceneLightingResolver` 把配置档和逐场景覆盖解析到一起。
- 把归一化的一天中的时刻从午夜动画到正午再到日落。
- 把环境光半球和曝光打包进场景 UBO。

## 1. 要解决的问题

写死一个太阳方向和灰色环境光，对单个演示够用。游戏需要 **语境**：

- 户外远景，阴影淡出很长，天空补光偏冷
- 室内战斗空间，级联更紧，探针补光更亮
- 夜间地牢，太阳很暗，环境光探针很强
- **一天中的时刻** — 日出橙、正午白、日落红、夜间蓝

Spark 把这些编成 **`SceneLightingProfile` 预设**，再加上可选的 **`useTimeOfDay`** 动画。`SceneLightingResolver` 把预设、`SceneRenderParams` 上的覆盖，以及解析的太阳 / 环境光曲线，合并进 `ResolvedSceneLighting`，并改写快照上的太阳字段。

本章收束第四部分——你现在可以给网格贴图，并用感知配置档的前向着色给它们打光。

### 用白话讲一天中的时刻（入门）

游戏常常伪造 24 小时循环，而不去模拟天文学。**一天中的时刻** 通常是：

1. 一个 **归一化时钟** `t ∈ [0,1]`（0 = 午夜，0.25 = 日出，0.5 = 正午）。
2. 一个把 `t` 映射到 **太阳方向**、**太阳颜色**、**环境光颜色**、**雾密度** 的函数。

```text
t = 0.35 (morning)
  → sunDir = lerp(eastHorizon, zenith, curve)
  → sunColor = warm orange
  → ambient = cool blue-gray (fill from sky)
  → ApplyTimeOfDayLighting writes SceneRenderParams sun fields
```

**不需要新着色器**——同一个方向光 UBO，每帧换不同的值。

**光照配置档** 把默认值捆在一起：

| 配置档 | 典型用途 |
|---------|-------------|
| `Outdoor` | 太阳 + 昼夜，阴影淡出很宽 |
| `Interior` | 太阳偏暗，补光环境光更强 |
| `NightInterior` | 带月色的环境光，曝光低 |

`SceneLightingResolver` 合并预设和逐场景覆盖，于是一个户外关卡和一个地牢关卡共享同一个 `scene.frag`，但每帧解析出的太阳 / 环境光不同。

**阴影跟着太阳走：** `lightDir` 旋转时，阴影贴图的正交视锥必须更新（第九部分）——否则黄昏时阴影会滑错位置。

## 1b. 概念深入 — SceneLightingProfile 与 ApplyTimeOfDayLighting

### 预设枚举驱动默认值

```cpp
// include/spark/render/lighting/SceneLightingProfile.hpp
enum class SceneLightingProfile : std::uint8_t {
    Default = 0,
    Outdoor = 1,        // sun arc, long shadow fade, cool sky fill
    Interior = 2,       // tighter cascades, brighter probe
    NightInterior = 3,  // dim moon sun, strong ambient probe
};
```

`LightingProfileSettingsFor(profile)` 返回曝光、级联近 / 远、环境光半球颜色，以及该预设行是否启用一天中的时刻。

### 由归一化时钟得出的解析太阳

`ApplyTimeOfDayLighting` 把 `normalizedTime ∈ [0,1]` 映射到太阳方向、颜色和强度：

```cpp
// src/spark/render/lighting/SceneLightingProfile.cpp (concept)
void ApplyTimeOfDayLighting(
        const float normalizedTime,
        const SceneLightingProfile profile,
        ResolvedSceneLighting& out,
        Vector3* outSunDirectionWorld,
        Vector3* outSunColor,
        float* outSunIntensity) noexcept;
```

户外配置档让方位角随 `t` 旋转；高度用 `SunElevation01(t)`——暖色黄昏在夜间蓝和正午白之间混合。夜间室内把太阳强度压在大约 0.08–0.4，同时抬高探针环境光。

### SceneSubmit 接入时间驱动

在 `FillStandardLitSceneFromWorld` 内部，`ProcessTimeOfDayDrivers(world, dt)` 在 `SceneLightingResolver::Resolve` 之前推进 `SceneTimeOfDayComponent` 的时钟。`TimeOfDayDemo` 设置 `params.lightingProfile = SceneLightingProfile::Outdoor`，不改着色器就能看到太阳颜色变化。

### 解析后的光照改写快照

解析器的输出调整 `SceneRenderParams` 上的 `params.lightDirectionWorld`、`lightColor`、`lightIntensity` 和环境光半球字段——和手动设置太阳走同一条 UBO 路径。阴影级联的远 / 近和距离淡出来自 `ResolvedSceneLighting`，进入 `VulkanSceneUniformWriter` 和方向光阴影通道。

## 2. 核心概念

### 配置档枚举

```cpp
enum class SceneLightingProfile : uint8_t {
    Default = 0,
    Outdoor = 1,
    Interior = 2,
    NightInterior = 3,
};
```

设在快照上：

```cpp
params.lightingProfile = SceneLightingProfile::Outdoor;
params.useTimeOfDay = true;
params.timeOfDay = 0.42f;  // normalized phase
```

### 预设对照表

| 配置档 | 级联远平面 | 阴影淡出 | 环境光性格 | 昼夜默认 |
|---------|-------------|-------------|-------------------|-------------|
| **Default** | 400 m | 关 | 中等的地面 / 天空 | 关 |
| **Outdoor** | 400 m | 150 m 处结束 | 冷天空、暖地面 | **开**（0.42） |
| **Interior** | 75 m | 45 m 处结束 | 更亮的探针补光 | 关 |
| **NightInterior** | 60 m | 38 m 处结束 | 偏暗 + 强探针 | **开**（0.04 夜间） |

`LightingProfileSettingsFor(profile)` 返回完整的 `SceneLightingProfileSettings` 行——曝光、`shadowCascadeNear/Far`、`ambientScale`、阴影标志、`SceneTimeOfDaySettings`。

### SceneLightingProfileSettings 结构

```cpp
struct SceneLightingProfileSettings {
    float exposure;
    float shadowCascadeNear;
    float shadowCascadeFar;
    float ambientScale;
    SceneShadowSettings shadow;
    SceneAmbientSettings ambient;
    SceneTimeOfDaySettings timeOfDay;
};
```

阴影设置包括方向光 / 局部光源开关、距离淡出终点、级联混合比例，以及绘制上默认的投射 / 接收。

### 环境光半球模型

```cpp
struct SceneAmbientSettings {
    Vector3 groundColor;
    Vector3 skyColor;
    Vector3 probeColor;
    float probeWeight;
};
```

着色器按表面法线的向上分量混合：

```glsl
float hemi = clamp(N.y * 0.5 + 0.5, 0.0, 1.0);
vec3 ambTint = mix(ambGround, ambSkyBase, hemi);
```

探针给室内加均匀补光（UBO 里的 `ambientProbe`）。

### 归一化的一天中的时刻

```cpp
struct SceneTimeOfDaySettings {
    bool enabled;
    float normalizedTime;  // 0=midnight, 0.25=sunrise, 0.5=noon, 0.75=sunset
};
```

`SunElevation01(t) = saturate(sin((t - 0.25) * 2π))`——午夜为零，正午为峰。

### ApplyTimeOfDayLighting

解析曲线（不需要天空纹理）：

```cpp
void ApplyTimeOfDayLighting(float normalizedTime, SceneLightingProfile profile,
    ResolvedSceneLighting& resolved,
    Vector3* outSunDir, Vector3* outSunColor, float* outSunIntensity) {
    const float elev = SunElevation01(t);
  // azimuth rotates with t for Outdoor
    Vector3 sunDir{ sinAz * cosEl, sinEl, cosAz * cosEl };
    Vector3 sunColor = Lerp3(nightColor, noonColor, elev);
    // twilight warm band near horizon
    float sunIntensity = base + elev * scale;
    // update hemisphere ambient colors and exposure in resolved
    if (outSunDir) *outSunDir = sunDir;
    // ...
}
```

当 `useTimeOfDay` 为真时，它改写 **resolved** 里的环境光，并可选地改写 **params** 的太阳方向 / 颜色 / 强度。

### 解析器的合并顺序

```text
1. Load preset from params.lightingProfile
2. Apply numeric overrides on params (exposure, cascade far, fade distance, ...)
3. If useTimeOfDay or preset.timeOfDay.enabled → ApplyTimeOfDayLighting
4. If params.ambientColor manually set → override ground ambient
5. Return ResolvedSceneLighting to renderer
```

配置档启用昼夜时，ECS 方向光太阳可能被昼夜太阳 **替换**——要清楚自己的场景是怎么搭的。

### TimeOfDayDriverComponent

玩法可以推进时钟：

```cpp
// ProcessTimeOfDayDrivers in submit
timeDriver->Advance(deltaSeconds);
params.timeOfDay = timeDriver->GetNormalizedTime();
```

`TimeOfDayDemo` 设置 Outdoor 配置档加上动画驱动——跟着做时的参考。

### 曝光与色调映射

`resolved.exposure` 流向 HDR 色调映射通道（第八部分），不直接进入 `scene.frag` 的太阳数学。配置档调参把 **场景线性辐射亮度** 和 **显示映射** 分开。

### 阴影距离淡出

户外 `distanceFadeEnd = 150` 米——着色器把 `ubo.viewportSize.z` 读成淡出终点：

```glsl
float fade = smoothstep(fadeStart, shadowFadeEnd, distCam);
sunShadow = mix(sunShadow, 1.0, fade);
```

阴影在远处消散——在开放世界里藏住级联的极限。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 落在哪里。

### 预设枚举，而不是每个场景一份 JSON

**概念：** 配置档枚举

**决策：** C++ switch 里四行内置数据

**原因：** 快、类型安全，默认值不必加载资源；游戏以后可以用数据包一层。

**Spark 中：** `SceneLightingProfile.cpp` 的 `LightingProfileSettingsFor`。

### 覆盖放在 SceneRenderParams 上

**概念：** 解析器合并

**决策：** 快照上的 `exposure`、`shadowCascadeFar` 等在 > 0 时覆盖预设

**原因：** 逐关卡调参，不必新增枚举值。

**Spark 中：** `ResolveSceneLightingFromParams`。

### 解析昼夜，而不是天空纹理

**概念：** ApplyTimeOfDayLighting

**决策：** 用数学算太阳 + 环境光；可选的等距柱状天空另算

**原因：** 没有美术也能工作；天空网格仍可以使用纹理层。

**Spark 中：** `SceneLightingProfile.cpp`。

### Outdoor 默认开启昼夜

**概念：** 预设表

**决策：** `timeOfDay.enabled = true`，`normalizedTime = 0.42`

**原因：** 开放场景开箱就是偏早晨的光照。

**Spark 中：** `LightingProfileSettingsFor` 里的 Outdoor 分支。

### 室内用环境光探针

**概念：** 半球环境光

**决策：** NightInterior 的 `probeWeight` 高

**原因：** 太阳很暗，封闭空间里仍能看见补光，不必到处假点光。

**Spark 中：** NightInterior 预设行。

## 4. 实现走读

### 本章会碰到的 Spark 文件

- `include/spark/render/lighting/SceneLightingProfile.hpp`
- `src/spark/render/lighting/SceneLightingProfile.cpp`
- `src/spark/render/lighting/SceneLightingResolver.cpp`
- `src/spark/demo/TimeOfDayDemo.cpp`
- `src/spark/render/scene/VulkanSceneUniformWriter.cpp`（环境光打包）

### 步骤 1 — 扫一遍配置档

同一场景分别跑 Default、Outdoor、Interior、NightInterior——截图看阴影距离和环境光。

### 步骤 2 — 动画时间

`useTimeOfDay = true`，把 `timeOfDay` 从 0 扫到 0.5 再扫到 1.0——太阳走弧线，日出 / 日落时颜色变暖。

### 步骤 3 — 在 Outdoor 上关掉昼夜

保留 Outdoor 配置档但 `useTimeOfDay = false`——除非设置了 ECS 方向光，否则预设太阳停在 0.42 相位的静态值。

### 步骤 4 — 手动覆盖环境光

设置 `params.ambientColor`——地面半球会偏移；在着色器调试里核对。

### 步骤 5 — 只改曝光

改 `params.exposure`——色调映射亮度变，太阳向量不一定变。

### 步骤 6 — TimeOfDayDemo 的差异

跑 `TimeOfDayDemo`，每秒打印 `lightDirectionWorld`——旋转是平滑的。

## 5. 与引擎其余部分的衔接

第 **四** 部分到此完成：纹理 + 光照配置档。第 **五** 部分用配置档的级联范围做阴影矩阵。第 **八** 部分用 `resolved.exposure`。第 **十** 部分的玩法可以在关卡加载时设置配置档。

配置档是 **数据驱动的气氛**——同一套着色器，UBO 和阴影通道里的数字不同。

## 6. 陷阱与调试

- **太阳在午夜跳变** — `normalizedTime` 回绕；在解析函数里用 `floor`。
- **昼夜和 ECS 太阳打架** — 关掉其中一个来源；把场景设置写进文档。
- **室内仍有很长的阴影** — 配置档错了，或级联远平面被覆盖。
- **环境光发平** — `ambientScale` 太低，或天空 / 地面颜色太接近。
- **夜晚太亮** — 检查 NightInterior 昼夜曲线里 `sunIntensity` 的下限。

## 7. 练习

1. 画出 `SunElevation01(t)` 在 t ∈ [0,1] 上的曲线。
2. 加第五个配置档 `Dusk`，用自定义颜色——哪些字段会变？
3. 写下 ECS 太阳和昼夜同时启用时的覆盖优先级。
4. 手动调 `timeOfDay`，让太阳角度对齐一张照片。
5. 列出统一缓冲写入器里所有从 `ResolvedSceneLighting` 填入的 UBO 字段。

## 小结

Spark 通过 `SceneLightingProfile` 预设（Default、Outdoor、Interior、NightInterior）给场景打光，由 `SceneLightingResolver` 解析，并可选逐场景覆盖。一天中的时刻用归一化相位上的解析曲线，动画太阳方向、颜色、强度和半球环境光。环境光的地面 / 天空 / 探针以及曝光进入 UBO 和色调映射路径。按关卡选择配置档，动画 `timeOfDay` 做昼夜循环，预设接近但还差一点时再覆盖单个字段。

---

继续阅读 [第五部分 — 输入与摄像机](../part-05-input-camera/index-chi.md)。
