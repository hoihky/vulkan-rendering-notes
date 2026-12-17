# 投射与接收标志

> **跟着做的里程碑：** 一个网格能在地板上投下阴影，自身却不接收阴影。

**Spark API 说明：** 阴影标志在 **`LitSceneSubmitter`** 收集网格时盖上。正式演示经 **`world.Rendering().SubmitLit`** 走到这条路径。**`FillStandardLitSceneFromWorld`** 是同一步提交的旧名字。

**你将学到：**

- 在渲染快照上为每次绘制加上投射和接收阴影标志。
- 把阴影通道的绘制列表滤成只有投射体。
- 在着色器里对非接收体跳过阴影相乘。

## 1. 我们要解决的问题

不是每个网格都该**投射**阴影（粒子、不可见代理）。不是每个表面都该**接收**它们（天空、自发光公告板）。没有显式标志，阴影通道的填充率会被浪费，发光表面也会被错误地压暗。

Spark 把这些标志存在场景绘制项上，在提交和录制时过滤。

## 1b. 概念深挖——kSceneShadowCast 与 kSceneShadowReceive

### SceneDrawItem 上的位标志

```cpp
// include/spark/render/lighting/SceneLightingProfile.hpp (lines 9–12)
inline constexpr std::int32_t kSceneShadowCast = 1;
inline constexpr std::int32_t kSceneShadowReceive = 2;
inline constexpr std::int32_t kSceneShadowCastAndReceive = kSceneShadowCast | kSceneShadowReceive;
```

```cpp
// include/spark/engine/SceneRenderParams.hpp (line 213)
std::int32_t shadowFlags = kSceneShadowCastAndReceive;
```

默认既投射又接收。每次绘制可通过提交或材质路径覆盖。

### 阴影通道只过滤投射体

```cpp
// src/spark/render/shadow/VulkanShadowCastDraw.cpp (line 48)
if ((d.shadowFlags & kSceneShadowCast) == 0) continue;
```

非投射体整个跳过深度通道。粒子、天空和不可见碰撞代理省下填充率。

### 场景通道在着色器里检查接收标志

```glsl
// shaders/scene.frag (lines 271, 517)
const bool receiveShadow = (push.shadowFlags & 2) != 0;
if (ubo.shadowParams.w > 0.5 && (push.shadowFlags & 2) != 0) {
    // sample directional shadow, multiply sun term
}
```

只投射的网格（例如小道具）仍出现在阴影贴图里，但自身表面不做阴影相乘。薄的树叶卡片应当投射、却不该把自己压暗，这很有用。

### 光照配置给出的默认标志

```cpp
// src/spark/render/lighting/SceneLightingProfile.cpp (lines 114–122)
std::int32_t DefaultShadowFlagsFor(const ResolvedSceneLighting& resolved) {
    std::int32_t flags = 0;
    if (resolved.defaultShadowCast)   flags |= kSceneShadowCast;
    if (resolved.defaultShadowReceive) flags |= kSceneShadowReceive;
    return flags;
}
```

室外场景默认两者都开。室内 / 夜晚配置可以全局关掉接收，个别绘制再选择加入。

## 2. 核心概念

### 投射与接收

两个独立布尔控制互补行为：

| 标志 | 阴影通道 | 场景通道 |
|------|-------------|------------|
| `castsShadow` | 纳入深度绘制 | — |
| `receivesShadow` | — | 用可见性乘太阳项 |

### CPU 过滤

做快照时跳过非投射体，建成 `shadowDraws[]`。大场景里这比 GPU discard 便宜。

### 按绘制类型的默认值

不透明世界几何：两者都真。粒子和屏幕 UI：都不是。天空：从不投射也不接收。

### 序列化

投射 / 接收标志应留在场景文件的预制体上（第十三部分），这样创作的内容能经编辑器往返。

### 跟着做的核对清单

每个里程碑之后、加功能之前，核对四项契约：

| 检查 | 工具 | 通过标准 |
|-------|------|---------------|
| 数据布局 | RenderDoc | 推送常量 / UBO 字节对齐着色器结构 |
| 通道顺序 | RenderDoc 事件列表 | 依赖在消费者之前 |
| 格式 | 纹理查看器 | 文档所说的 D32 / RGBA16F |
| 画面 | 跑演示 | 没有游动、痤疮，或全黑通道 |

输出和 Spark 不一致时，对 **数据路径**（结构字段、矩阵乘法顺序、绑定下标），不要只对 Vulkan 对象名。校验层的 VUID 字符串指向规范里被违反的那条契约。

### 矩阵与空间约定

Spark 的 GLSL `mat4` 是**列主序**，对齐 C++ 的 `Matrix4` 存储。世界到阴影的变换这样用：

```text
clip = worldToShadowClip * vec4(P_world, 1)
```

偏移用的法线是世界空间的 **N** 和光方向 **L** 点积，不是切线空间。Spark 的级联选择用 `length(vWorldPos - cameraPos)` 的**摄像机距离**，不用裁剪空间 Z。摄像机倾斜时，分割阈值仍然直观。

移植级联数学时，把你引擎的手性（Y 朝上、Z 朝前）写在 Spark 旁边。转置乘法会表现为阴影朝摄像机运动的反方向滑。

### 阴影标志位域

```cpp
kSceneShadowCast    = 1
kSceneShadowReceive = 2
kSceneShadowCastAndReceive = 3
```

`SceneDrawItem::shadowFlags` 的默认来自 `DefaultShadowFlagsFor(resolvedLighting)`，用配置的 `defaultCast` / `defaultReceive`。逐绘制覆盖在提交时来自网格 / 材质创作。

### CPU 过滤与 GPU 分支

阴影通道：发出绘制调用**之前**跳过没有投射位的绘制，省顶点处理。场景通道：接收位清除时，在 PCF 纹理取样**之前**分支，给仍不该变暗的自发光 / UI 代理几何省带宽。

天空用 `SceneSkyMode`，在 `RecordShadowCastMeshes` 里整个跳过阴影通道。

### 光这一级的 castsShadow

点光 / 聚光在 GPU 结构（`ScenePointLight`、`SceneSpotLight`）上另带 `castsShadow`。点状光阴影通道在分配图集瓦片之前过滤光。这和网格投射标志是独立的。

### RenderDoc 阴影调试流程

用打开阴影的 **ThreeDDemo** 抓一帧。在事件浏览器里展开方向光阴影通道，确认投射体的索引绘制。选一次阴影绘制，核对 `lightViewProj` 的推送常量字节是否和同一级联下标上传到 UBO 的矩阵一致。

切到 HDR 场景通道，选一次不透明绘制。片元着色器输入应显示 UBO 里的 `worldToShadowClip` 数组。绑定 3 的纹理查看器应显示深度图集格子，不是清除后的白。

常见误导：投射体根本没画（阴影通道是空的）却去调 PCF；投影反了（整张阴影贴图在滑）却去调偏移。先确认**通道顺序**和**阴影通道非空**，再看着色器数学。

### 内存与带宽预算

2048² D32 的方向光 CSM 图集，每个飞行目标大约 16 MB。四块 512² 的聚光瓦片再加上两张点光立方体面，点状光内存叠在上面。预算：

```text
bytes ≈ width * height * 4 (D32) * cascades_or_faces * framesInFlight
```

PCF 采样开销随场景分辨率 × 核抽头 × 级联混合带增长。Spark 的 5×5 方向光 PCF 加级联混合，最坏情况每个像素大约多 25–50 次深度取样。上移动端之前先剖析。

降成本：只降低远级联的图集分辨率（需要拆开图集尺寸）、减少点状光阴影槽，或在远处 LOD 材质上用更小的 PCF 核。

### SceneLightingProfile 的默认值

`DefaultShadowFlagsFor` 从室外 / 夜晚 / 室内配置读 `resolved.defaultShadowCast` 和 `defaultReceive`。室外预设两者都开。粒子和 UI 代理应在提交时覆盖。在游戏的网格导入管线里写下默认值，这样 glTF 资源不会让不可见碰撞壳意外投射。

### 提交时的标志赋值

`SceneSubmit` 从网格组件构建 `SceneDrawItem` 时设置绘制标志，不是在 Vulkan 录制期间。渲染器每帧读不可变快照。运行时改投射 / 接收要走组件 API，下一次提交覆盖标志。

对点状光，`PointLightComponent` / `SpotLightComponent` 上的 `castsShadow` 和网格标志是分开的。只有光的标志和视锥里的网格投射体都在，光才投射阴影。

### 性能含义

关掉接收的绘制如果仍跑 PCF，会浪费纹理带宽。在第一次阴影贴图采样之前分支。CPU 上跳过关掉投射的绘制，省掉阴影通道里整次顶点变换加光栅化。树叶很重、美术关掉草卡片投射的场景里，这笔很显著。

### RecordShadowCastMeshes 的过滤逻辑

```cpp
if ((d.shadowFlags & kSceneShadowCast) == 0) continue;
if (d.skyMode != SceneSkyMode::None) continue;
```

天空绘制从不投射。太阳圆盘不该遮住世界。打开投射的透明绘制仍会光栅进阴影贴图。核对 alpha 裁切网格投下的是正确剪影，不是整块四边形的包围。

自定义动态网格走自定义顶点 / 索引绑定，标志检查相同。程序化几何必须像静态网格一样在提交时设标志。

### scene.frag 的接收门

```glsl
const bool receiveShadow = (push.shadowFlags & 2) != 0;
if (... && receiveShadow) {
    sunShadow = blendSunShadowCascades(...);
}
```

推送常量在材质字段旁边携带逐绘制阴影标志。推送块的 sizeof 必须容得下 int shadowFlags，且不挪动材质偏移。RenderDoc：在编辑器里开关接收时，核对绘制处的推送字节是否等于期望的标志值。

### 创作流程

MeshRenderer 或等价物露出投射 / 接收开关 → 序列化在预制体上 → 提交写入标志 → GPU 消费。QA 清单：碰撞代理关投射，主角网格开投射，地板开接收，自发光公告板关接收，粒子系统两者都关，除非是风格化的地面污渍效果。

### 工具里的标志位掩码

在编辑器里把阴影标志做成复选框：投射、接收。在预制体上存成位掩码，对齐 `kSceneShadowCast | kSceneShadowReceive`。glTF 导入管线若有扩展就映射；静态几何默认两者都真，粒子两者都假，天空都不是。

运行时开关 API：改组件 → 把场景标脏 → 下一次提交更新 GPU 路径，不用重建管线。

### 默认标志矩阵

| 绘制类型 | 投射 | 接收 |
|-----------|------|---------|
| 不透明世界网格 | 是 | 是 |
| 蒙皮角色 | 是 | 是 |
| 粒子 | 否 | 否 |
| 天空 | 否 | 否 |
| 自发光公告板 | 可选 | 否 |
| 碰撞代理 | 否 | 否 |

把这张表放进引擎文档。避免美术给不可见物理外壳打开投射，把整片区域错误地压暗。

### kSceneShadow 常数

```cpp
// SceneLightingProfile.hpp
inline constexpr std::int32_t kSceneShadowCast = 1;
inline constexpr std::int32_t kSceneShadowReceive = 2;
inline constexpr std::int32_t kSceneShadowCastAndReceive = 3;
```

用位掩码测试：`(flags & kSceneShadowCast) != 0`。除非你保证以后不会有新位，否则不要对整字做相等比较。为引擎扩展记下保留位（例如第一人称武器只投射）。

### 关卡设计场景

**浮空平台**要在地上投下阴影，但自己不该变暗：开投射，关接收。地板上的**光柱贴花**：开接收，关投射。**玻璃墙**：透明通道跳过阴影相乘时关接收；如果仍想要不透明阴影投射体，可以继续投射。每个场景都在 RenderDoc 里试玩，并用 ImGui 叠加把标志标出来。

### 点状光的 castsShadow

`SceneSubmit` 把 `PointLightComponent::CastsShadow()` 复制进 GPU 的 `ScenePointLight.castsShadow`。这和网格标志独立。场景可以有会投射阴影的聚光但没有网格投射体（空通道），也可以有投射体但光不投射阴影（没有点状光深度通道）。要看见点状光阴影，两项检查都必须通过。

### ImGui 阴影标志叠加

开发期间，在选中实体上方画 ImGui 文字，显示从活的 SceneDrawItem 快照拉出的投射 / 接收位。美术报告阴影不对时，把叠加和 RenderDoc 绘制的推送常量比一比。五分钟内能分清是提交 bug 还是 GPU bug。

### 演算例子

### 投射 / 接收演算例子

用 RenderDoc 走一遍 Spark 的 **ThreeDDemo**：

1. 选地面绘制。推送常量显示 `shadowFlags = 3`（投射+接收）。
2. 选角色。除非被覆盖，否则是同一默认值。
3. 临时在组件里关掉地面接收，重新启动。太阳项在地板像素上忽略 PCF（在纹理检查里验证：沿太阳方向亮度均匀）。
4. 加一个开了投射的不可见代理。阴影通道绘制数增加；场景出现黑团。关掉代理的投射。

这四步循环是标志接线的标准 QA 脚本：ECS → 提交 → 推送 → 着色器分支。

### 序列化里的阴影标志

第十三部分的场景文件应把网格组件上的投射 / 接收持久化。重载关卡不能悄悄把标志重置成引擎默认。加往返测试：保存一个道具上关掉接收的场景，重新加载，确认 RenderDoc 推送常量里该位仍是清除的。

### 小结检查点

本章里程碑：一个网格在地板上投下阴影，自身不接收。在 RenderDoc 里确认阴影通道包含投射绘制，场景通道在投射体像素上跳过 PCF 相乘，而地面仍然变暗。

### 引擎移植说明

从 Unity / Unreal 术语移植时：Cast Shadows 对应 kSceneShadowCast；Receive Shadows 对应 kSceneShadowReceive。Spark 没有 Unity 的 Light layers。用光的 castsShadow 加上网格标志一起达到等价控制。

### 收尾说明

扩展练习：在设计文档里写下三种游戏专用绘制类型，以及它们打算用的投射 / 接收默认值。

### 速查

投射位 → 阴影通道绘制列表。接收位 → scene.frag 的 PCF 相乘。两者独立，四种组合都可能。世界几何通常只有投射+接收。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 在哪里用它。

### SceneDrawItem 上的字段

**概念：** 投射与接收

**决定：** SceneDrawItem 上的字段

**原因：** Spark 把阴影标志存在提交时收集的场景绘制项上，不写死在 Vulkan 录制代码里。

**Spark 中：** `SceneRenderParams` 绘制项包含投射 / 接收布尔。

### 在阴影投射循环里过滤

**概念：** CPU 过滤

**决定：** 在阴影投射循环里过滤

**原因：** `VulkanShadowCastDraw` 在发出索引绘制之前跳过关掉投射的绘制。

**Spark 中：** 阴影录制上下文遍历打包的绘制列表并检查标志。

### 组件级创作

**概念：** 按绘制类型的默认值

**决定：** 组件级创作

**原因：** `MeshRenderer` 或材质组件露出开关，提交时映射成绘制标志。

**Spark 中：** ECS 组件 → `SceneSubmit` → 绘制项标志。

### 阴影采样之前分支

**概念：** CPU 过滤

**决定：** 阴影采样之前分支

**原因：** 接收为假时，在片元着色器里跳过 PCF 纹理取样。自发光和调试几何省带宽。

**Spark 中：** `scene.frag` 里用推送常量或逐绘制标志做门。

### 调试先上 RenderDoc

**概念：** 跟着做的核对清单

**决定：** 调试先上 RenderDoc

**原因：** 改分割、偏移或 HDR 顺序之前，先从 ThreeDDemo 抓一帧已知良好的画面。每个里程碑对照通道列表和绑定的描述符做回归。

**Spark 中：** 演示 README 的抓帧说明；对照 Spark 的参考抓帧。

### 级联数学里的跟踪注释

**概念：** 矩阵与空间约定

**决定：** 级联数学里的跟踪注释

**原因：** Spark 在源码注释里记录 CPU→GPU 的阴影路径。约定变了，移植里对应的注释也要更新。

**Spark 中：** `VulkanDirectionalShadowCascadeMath.cpp` 第 13–20 行的管线跟踪。

## 4. 实现走读

按顺序做这些步骤。全书都在扩展同一套小引擎；Spark 是你可以构建、运行、对照差异的参考实现。

### 本章涉及的 Spark 文件

- `include/spark/engine/SceneRenderParams.hpp`
- `src/spark/scene/SceneSubmit.cpp`
- `src/spark/render/shadow/VulkanShadowCastDraw.cpp`

### 步骤 1——在 SceneRenderParams 里找到标志字段

在 Spark 里搜绘制项结构上的 `castsShadow` 和 `receivesShadow`。记下生成演示实体时的默认值。

### 步骤 2——顺着提交路径

标志在 `world.Rendering().SubmitLit` / `FillLit`（旧的 `FillStandardLitSceneFromWorld`）收集网格组件时设置，不在渲染器里。

### 步骤 3——过滤阴影通道绘制

在你的阴影录制循环里：

```cpp
for (const Draw& d : scene.draws) {
    if (!d.castsShadow) continue;
    RecordShadowDraw(d);
}
```

### 步骤 4——给场景着色器做门

经推送常量传入 `receivesShadow`。为假时，在调制太阳项之前把可见性设为 1.0。

### 步骤 5——测试特例

关掉地面的接收：光照均匀。加一个投射但不接收的网格：地板上有阴影，自身不变暗。

### 步骤 6——粒子和精灵

确认第八部分的粒子和第十一部分的精灵默认两个标志都为假，除非显式打开。

### 步骤 9——读 C++ 里的阴影投射过滤

发出绘制之前的 CPU 侧投射过滤，是 Spark 的标准模式。

*投射标志和天空过滤*

```cpp
// src/spark/render/shadow/VulkanShadowCastDraw.cpp (lines 43–50)
    for (std::size_t di = 0; di < ctx.scene->draws.GetSize(); ++di) {
        const SceneDrawItem& d = ctx.scene->draws[di];
        if (d.skyMode != SceneSkyMode::None) {
            continue;
        }
        if ((d.shadowFlags & kSceneShadowCast) == 0) {
            continue;
        }
```

## 5. 与引擎其余部分如何衔接

标志连接**玩法创作**和 **GPU 通道**。**第八部分**粒子：两者都假。**第十二部分**地形：两者都真。**第十三部分**的序列化应把标志留在预制体上。

**第三部分**的 std140 UBO 规则管着级联数组。**第八部分**的粒子通常不接收阴影。阴影和 HDR 通道稳定之前，校验层应保持打开。

## 6. 陷阱与调试

- **忘了过滤蒙皮绘制**——蒙皮条目用同一套标志。
- **接收关了但仍在采样**——纹理取样之前分支。
- **代理投射体**——不可见碰撞网格投下巨大阴影；关掉代理的投射。
- **跳过 RenderDoc 的通道顺序检查**——真正的问题是通道顺序，却在矩阵 bug 上耗掉几小时。
- **级联矩阵上传被转置**——摄像机侧移时阴影水平滑动。

## 7. 练习

1. 关掉地面的接收，确认光照均匀。
2. 加一个投射但不接收的漂浮物。
3. 在你的快照构建器里写下默认标志值。
4. 清掉参考立方体的投射标志，确认它从阴影通道消失。
5. 从 `SceneDrawItem` 把 `shadowFlags` 追到推送常量。

## 小结

投射和接收标志控制阴影通道是否纳入，以及着色器里的可见性。在 CPU 上过滤投射体；在受光着色器里用逐绘制标志给 PCF 做门。

---

下一章：[蒙皮网格阴影](07-skinned-shadows-chi.md)。
