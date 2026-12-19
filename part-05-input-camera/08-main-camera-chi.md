# 主摄像机解析

> **跟着做的里程碑：** `TryBuildSceneCameraMatrices` 选出优先级最高且已启用的 `CameraComponent` 或 `Camera2DComponent`，并为场景提交建立 `viewProj`。

**Afire API 说明：** ECS 摄像机解析与 **`world.Rendering().SubmitLitWithCamera`** 或手动建好矩阵之后的 **`SubmitLit`** 成对使用。旧辅助函数如 **`SubmitStandardLitSceneFromWorldWithCamera`** 和 **`FillStandardLitSceneFromWorld`** 委托给同一条 **`LitSceneSubmitter`** 管线。

**本章你会学会：**

- 把透视摄像机挂到 ECS `GameObject` 变换上。
- 存在多台摄像机时按优先级解析主摄像机。
- 在混合场景里仲裁二维和三维摄像机。
- 使用从世界填入 `SceneRenderParams` 的自动提交辅助函数。

## 1. 要解决的问题

演示可以手动从 `FlyCamera` 或 `CharacterCameraRig` 赋值 `params.viewProjection`。生产场景把摄像机放在带变换、FOV、裁剪平面和 **优先级** 的实体上。提交时 Afire 必须回答：**这一帧哪台摄像机在渲染？**

`TryResolveMainCamera`、`TryResolveMainCamera2D` 和 `TryBuildSceneCameraMatrices` 实现这套策略。`SubmitStandardLitSceneFromWorldWithCamera` 把解析和网格 / 光源收集合在一起——`Platformer2DDemo` 和 ECS 三维场景走的就是这条路径。

### 哪台摄像机在渲染？（入门）

场景可以有 **很多** 摄像机——小地图摄像机、过场摄像机、玩家摄像机。每一帧只有 **一台** 提供 `viewProj`。

```text
Entity "PlayerCamera"  → CameraComponent, priority = 10
Entity "CutsceneCam"   → CameraComponent, priority = 100  ← wins when enabled
```

**解析规则（简化）：**

1. 收集所有已启用的 `CameraComponent` / `Camera2DComponent`。
2. 取 **优先级数字最高** 的。
3. 用该实体的变换 + FOV / 正交设置建立 `viewProj`。

**混合二维 / 三维：** 两者都存在时，Afire 的解析器按场景模式选择——平台跳跃用 `Camera2DComponent`；三维世界用 `CameraComponent`。

**手动路径（早期演示）：** `FlyCamera` 直接填 `params.viewProjection`——没有 ECS。生产路径：把摄像机挂到 `GameObject` 上，让 `TryBuildSceneCameraMatrices` 在提交时找到它。

**调试：** 打印解析到的摄像机实体名——赢的摄像机不对，就查 `priority` 和 `enabled` 标志。

## 1b. 概念深入 — TryBuildSceneCameraMatrices 的解析

### ECS CameraComponent 字段

```cpp
// include/afire/ecs/components/camera/CameraComponent.hpp
class CameraComponent final : public GameComponent {
    CameraProjectionMode projectionMode = CameraProjectionMode::Perspective;
    float fovYDegrees = 60.0F;
    float nearPlane = 0.12F;
    float farPlane = 400.0F;
    std::int32_t priority = 0;
    bool enabled = true;
    [[nodiscard]] Matrix4 ViewMatrix(const GameObject& owner) const noexcept;
};
```

多台已启用摄像机存在时，更高的 `priority` 胜出。世界姿态来自所属物体的 `TransformComponent`——组件只存投影参数。

### TryBuildSceneCameraMatrices

```cpp
// src/afire/scene/submit/SceneSubmit.cpp
bool TryFillSceneCameraFromWorld(
        const GameWorld& world, float fbW, float fbH, SceneRenderParams& outParams) {
    SceneCameraMatrices cam{};
    if (!TryBuildSceneCameraMatrices(world, fbW, fbH, cam)) return false;
    outParams.viewProjection = cam.viewProjection;
    outParams.cameraPositionWorld = cam.positionWorld;
    outParams.particleCameraRight = cam.rightWorld;
    outParams.particleCameraUp = cam.upWorld;
    return true;
}
```

失败返回 false——调用方必须回退到手动矩阵，或跳过提交。粒子广告牌用解析时抽出的 `rightWorld` / `upWorld`。

### 混合二维与三维的仲裁

`TryResolveMainCamera2D` 与 `TryResolveMainCamera` 竞争——带 `Camera2DComponent` 的平台跳跃场景用正交 `ViewProjection(fbW, fbH)`；纯三维场景用 `CameraComponent` 的透视 FOV。`SceneRenderParams` 上的输出字段相同。

### 一次调用的生产提交

`SubmitStandardLitSceneFromWorldWithCamera` 把摄像机解析、网格收集、光源收集和纹理去重合在一起——一旦你超出演示代码里手动赋值 `FlyCamera` 的阶段，这就是标准路径。

## 2. 核心概念

### CameraComponent（三维 ECS）

```cpp
class CameraComponent {
    CameraProjectionMode projectionMode;  // Perspective | Orthographic
    float verticalFovDegrees;
    float nearClip, farClip;
    float orthographicHalfExtentY;
    std::int32_t priority;
    bool enabled;
};
```

视图来自所属物体的世界矩阵：

```cpp
Matrix4 CameraComponent::ViewMatrix(const GameObject& owner) const {
    Matrix4 world = owner.GetWorldMatrix();
    Matrix4 view;
    world.TryInvert(view);
    return view;
}
```

投影来自宽高比：

```cpp
Matrix4 CameraComponent::ProjectionMatrix(float aspect) const {
    if (projectionMode == Perspective)
        return Matrix4::PerspectiveVulkan(DegreesToRadians(verticalFovDegrees), aspect, nearClip, farClip);
    return Matrix4::OrthographicVulkan(...);
}

Matrix4 ViewProjection(const GameObject& owner, float aspect) const {
    return ProjectionMatrix(aspect) * ViewMatrix(owner);
}
```

摄像机 **位置** 是变换的平移；**朝向** 是变换的旋转——装置（第 6 章）在解析之前更新变换。

### 优先级解析（三维）

```cpp
bool TryResolveMainCamera(const GameWorld& world, ResolvedCamera& out) {
    world.ForEachActiveGameObject([&](GameObject* o) {
        const CameraComponent* cam = o->GetComponent<CameraComponent>();
        if (!cam || !cam->IsEnabled()) return;
        if (!found || cam->GetPriority() > bestPriority) {
            best = o; bestCam = cam; bestPriority = cam->GetPriority();
        }
    });
    return found;
}
```

更高的 `priority` 胜出。平局：迭代中先遇到的——内容里设成互不相同的优先级。

### Camera2DComponent（二维 ECS）

平行的解析器，给带 `halfExtentY`、优先级、启用标志的正交 XY 摄像机。`ViewProjection(owner, fbW, fbH)` 委托给 `Camera2D` 数学（第 9 章）。

### 二维与三维的仲裁

场景里 **两者都有** 时：

```cpp
if (has2d && has3d) {
    if (cam2d.priority >= cam3d.priority)
        use 2D matrices;
    else
        use 3D matrices;
}
```

每帧只有一条路径活动——混合游戏用分开的场景，或禁用没用的摄像机。

### SceneCameraMatrices 输出

```cpp
struct SceneCameraMatrices {
    Matrix4 viewProjection;
    Vector3 positionWorld;
    Vector3 rightWorld;  // billboard basis
    Vector3 upWorld;
};
```

来自摄像机的广告牌基，给三维里面向摄像机的粒子 / 精灵用。

### TryFillSceneCameraFromWorld

```cpp
bool TryFillSceneCameraFromWorld(const GameWorld& world, int fbW, int fbH, SceneRenderParams& params) {
    SceneCameraMatrices mats;
    if (!TryBuildSceneCameraMatrices(world, fbW, fbH, mats)) return false;
    params.viewProjection = mats.viewProjection;
    params.cameraPositionWorld = mats.positionWorld;
  // particle basis fields...
    return true;
}
```

在绘制收集之前调用——摄像机必须存在，否则提交中止。

### SubmitStandardLitSceneFromWorldWithCamera

```cpp
// Preferred: camera entity + options bundle
LitSceneSubmitOptions opts{};
opts.WithDirectionalLight(sunDir, sunColor, sunIntensity).WithAmbient(ambientColor);
if (!world.Rendering().SubmitLitWithCamera(context, opts)) return false;

// Legacy one-shot (still LitSceneSubmitter inside):
// SubmitStandardLitSceneFromWorldWithCamera(world, context, ...);
```

解析摄像机 → 建立绘制 → 发布快照。当前 Afire 里 `Platformer2DDemo::OnRender` 走 `WorldRendering` 路径。

### 手动路径与自动路径

| 路径 | 何时 |
|------|------|
| 演示里手动 `viewProj` | 学习、`FlyCamera`、`CharacterCameraRig` |
| `TryFillSceneCameraFromWorld` | 带摄像机实体的 ECS 关卡 |
| 完整提交辅助函数 | 二维平台跳跃、标准受光场景 |

两者都落到同样的 `SceneRenderParams` 字段——GPU 路径相同（第 10 章）。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 落在哪里。

### 优先级，而不是标签

**概念：** 三维解析

**决策：** 整数优先级，更高者胜

**原因：** 将来分屏很简单：把玩法摄像机优先级抬到调试摄像机之上。

**Afire 中：** `TryResolveMainCamera`。

### 视图 = 世界矩阵的逆

**概念：** CameraComponent 视图

**决策：** 不另存一份视图

**原因：** 变换是装置和动画的事实来源。

**Afire 中：** `CameraComponent::ViewMatrix`。

### 二维 / 三维显式仲裁

**概念：** 混合场景

**决策：** 跨类型比较优先级

**原因：** 关卡不小心两者都有时，避免未定义行为。

**Afire 中：** `TryBuildSceneCameraMatrices`。

### 每个组件一个启用标志

**概念：** 多台摄像机

**决策：** 扫描时跳过禁用的摄像机

**原因：** 过场摄像机实体可以存在，触发之前保持关闭。

**Afire 中：** `IsEnabled()` 检查。

### 解析时带上广告牌基

**概念：** SceneCameraMatrices

**决策：** 组件上的 `BillboardBasisWorld`

**原因：** 粒子 / 精灵需要摄像机右方 / 上方，不必重算矩阵。

**Afire 中：** `Camera.cpp` 的输出字段。

## 4. 实现走读

### 本章会碰到的 Afire 文件

- `include/afire/ecs/components/camera/CameraComponent.hpp`
- `src/afire/ecs/components/camera/CameraComponent.cpp`
- `include/afire/scene/Camera.hpp`
- `src/afire/scene/Camera.cpp`
- `src/afire/scene/SceneSubmit.cpp`（`SubmitStandardLitSceneFromWorldWithCamera`）

### 步骤 1 — 单个摄像机实体

空场景 + 位于 (0,2,5)、看向原点的摄像机 GO——解析成功。

### 步骤 2 — 优先级对决

两台摄像机，优先级 0 和 10——更高的那台渲染。

### 步骤 3 — 禁用胜者

把高优先级的 enabled 设为 false——较低的接管。

### 步骤 4 — 自动提交

从 `OnRender` 调用提交辅助函数——游戏代码里没有手写矩阵数学。

### 步骤 5 — 缺少摄像机

去掉所有摄像机——`TryFill` 返回 false；优雅处理（跳过绘制，或在开发里断言）。

## 5. 与引擎其余部分的衔接

第 **6** 章的装置在解析之前写摄像机变换。第 **9** 章的二维路径用平行的解析器。第 **10** 章上传解析后的矩阵。第 **六** 部分的动画移动装置所跟随的目标。

主摄像机解析是从 ECS 场景图到渲染快照的 **桥**。

## 6. 陷阱与调试

- **摄像机不对** — 优先级相等；迭代顺序含糊。
- **硬切** — 帧中途启用第二台摄像机，没有混合。
- **宽高比过期** — 解析必须每帧用当前帧缓冲尺寸。
- **视图没更新** — 装置节拍在摄像机解析之后——把解析挪到渲染阶段。
- **二维游戏用了三维摄像机** — 三维优先级不小心更高。

## 7. 练习

1. 加调试叠加层，列出活动摄像机的名字和优先级。
2. 在 1 秒内混合两台摄像机（延伸目标）。
3. 把 `Platformer2DDemo` 的渲染路径追到 `SetSceneRenderParams`。
4. 零台摄像机会怎样？跟踪返回值的处理。
5. 设计优先级方案：玩法 = 100，UI 调试 = 50，过场 = 200。

## 小结

Afire 扫描已启用的 `CameraComponent` 和 `Camera2DComponent` 实体，选优先级最高的作为主摄像机，并显式仲裁二维与三维。`CameraComponent` 从世界矩阵的逆建立视图，从 FOV 或正交设置建立投影。`TryFillSceneCameraFromWorld` 和提交辅助函数为标准渲染路径填入 `SceneRenderParams`。

---

下一章：[二维摄像机](09-camera-2d-chi.md)。
