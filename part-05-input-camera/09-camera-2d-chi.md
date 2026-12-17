# 二维摄像机

> **跟着做的里程碑：** `Camera2D::ViewProjection` 用 `OrthographicVulkan` 把世界 XY 映射到裁剪空间；`Platformer2DDemo` 用 `Camera2DRigComponent` 做带边界的跟随。

**本章你会学会：**

- 为侧视和俯视二维建立正交视图和投影。
- 让二维摄像机绕 Z 旋转，做轻微的世界倾斜。
- 把 ECS 的 `Camera2DComponent` 和带关卡边界的跟随装置接上。
- 理解帧缓冲 Y 约定与世界 +Y 向上的关系。

## 1. 要解决的问题

二维游戏仍然需要 **摄像机**——位置、可选旋转、缩放（`halfExtentY`）和跟随行为。Spark 不用单独的渲染器；同一条 Vulkan 路径用 `Camera2D` 或 `Camera2DComponent` 的正交 `viewProj` 绘制精灵。

本章覆盖独立的 `Camera2D` 数学、ECS 包装，以及 `Camera2DRigComponent` 的模式——三维第 5–8 章在二维上的平行篇。

### 用白话讲二维摄像机（入门）

二维游戏画在 **XY 平面**（横版卷轴）或 **XZ**（俯视）上。摄像机仍然需要：

- **位置** — 世界的哪一部分居中在屏幕上
- **缩放** — `halfExtentY` 控制垂直方向能放下多少世界单位（越大越拉远）
- **旋转** — 通常为 0；轻微的 Z 旋转做等距倾斜

**正交投影** 意味着平行线保持平行——没有透视缩短。场景后方的硬币和前方的一样大（对马里奥风格的平台跳跃是对的）。

```text
World units: player at (100, 50)
Camera at (100, 50) → player centered
Camera at (90, 50)  → player appears right of center (camera lag behind)
```

**带边界的跟随装置：** `Camera2DRigComponent` 钳住摄像机，让你永远看不到关卡外的虚空——`minX/maxX` 把视图留在设计好的瓦片地图边缘内。

**Y 翻转说明：** Vulkan 裁剪空间的 Y 可能向下；Spark 的 `OrthographicVulkan` 对齐精灵合批——如果精灵上下颠倒，核对投影符号与纹理 V 坐标（第十一部分）。

## 1b. 概念深入 — Camera2D 的正交路径

### 给二维数学用的独立结构体

```cpp
// include/spark/scene/camera/Camera2D.hpp
struct Camera2D {
    Vector3 position{};
    float rotationRad = 0.0F;
    float halfExtentY = 5.0F;
    float clipNearZ = -500.0F;
    float clipFarZ = 500.0F;
    [[nodiscard]] Matrix4 ViewProjection(float fbW, float fbH) const noexcept;
};
```

`halfExtentY` 是可见世界高度的一半——减半就是拉近。宽度跟着宽高比：`halfExtentX = halfExtentY * (fbW / fbH)`。

### ViewProjection 的组合

`ViewMatrix()` 应用平移的逆加上 Z 旋转；`ViewProjection` 做 `OrthographicVulkan(halfExtentY, aspect, clipNear, clipFar) * view`。结果直接进 `SceneRenderParams::viewProjection`——和三维摄像机用的是同一个字段。

### ECS 的 Camera2DComponent + 装置

`Camera2DComponent` 在 `GameObject` 上镜像投影字段。`Camera2DRigComponent` 加上跟随模式和关卡边界——`Platformer2DDemo` 钳住摄像机的 X/Y，让视图永远不露出瓦片地图外的虚空。装置在 ECS 更新里节拍；提交读取解析后的组件矩阵。

### 与精灵排序的互动

俯视二维场景在提交时设置 `SceneSpriteSortMode::SortOrderThenWorldY`，于是排序值相同的角色按世界 Y（+Y 向上）遮挡。正交摄像机的 `position` 和 `halfExtentY` 定义这次遮挡测试里世界 Y 的哪一段可见。

## 2. 核心概念

### Camera2D 状态

```cpp
struct Camera2D {
    Vector3 position;      // XY gameplay, Z often 0
    float rotationRad;     // rotation around Z
    float halfExtentY;     // half-height of ortho frustum in world units
    float clipNearZ, clipFarZ;
};
```

**halfExtentY** 是主要的缩放控制——更小 = 拉得更近（垂直方向可见的世界单位更少）。

### 视图矩阵（二维）

```cpp
Matrix4 Camera2D::ViewMatrix() const {
    Quaternion q = Quaternion::FromAxisAngle(UnitZ, -rotationRad);
    Matrix4 rot = Matrix4::Rotation(q);
    Matrix4 trans = Matrix4::Translation({-position.x, -position.y, -position.z});
    return rot * trans;
}
```

旋转和平移都取负——摄像机变换的标准逆。玩法移动 `position`；视图朝相反方向移动。

### 正交投影

```cpp
Matrix4 Camera2D::ViewProjection(float fbW, float fbH) const {
    const float aspect = fbW / fbH;
    const float halfW = halfExtentY * aspect;
    const float halfH = halfExtentY;
    Matrix4 proj = Matrix4::OrthographicVulkan(-halfW, halfW, -halfH, halfH, clipNearZ, clipFarZ);
    return proj * ViewMatrix();
}
```

对称视锥，在视图变换之后以摄像机位置为中心。

### 世界 +Y 向上，帧缓冲 Y 向下

Spark 写明：世界 **+Y 向上**，帧缓冲 **Y 向下增长**。`OrthographicVulkan` 把世界 +Y 映射到递增的帧缓冲 Y——拾取和 `gl_FragCoord` 对齐，二维精灵着色器不必额外翻转 NDC。

从 Y 相反的工具移植美术时，在导入处修——不要临时把投影取负。

### Camera2DComponent（ECS）

把参数包在 `GameObject` 变换上：

```cpp
Camera2D Camera2DComponent::BuildCamera2D(const GameObject& owner) const {
    Camera2D cam;
    cam.position = owner.GetWorldMatrix().TranslationVector();
    cam.rotationRad = owner.GetEulerZ();  // simplified — see implementation
    cam.halfExtentY = halfExtentY;
    return cam;
}
```

`ViewProjection(owner, fbW, fbH)` 从组件 + 变换建立矩阵。

### Camera2DRigComponent 的模式

| 模式 | 行为 |
|------|----------|
| **Manual** | 只有设计者设置变换 |
| **FollowTarget** | 带偏移地平滑跟随玩家 |
| **BoundedFollow** | 跟随 + 钳到轴对齐边界 |

```cpp
// Platformer2DDemo setup
cameraRig->SetMode(Camera2DRigMode::BoundedFollow);
cameraRig->SetTarget(playerObject);
cameraRig->SetTargetOffset({0, 1.48f, 0});
cameraRig->SetUseBounds(true);
cameraRig->SetBoundsMin({...});
cameraRig->SetBoundsMax({...});
```

边界防止露出瓦片地图外的虚空——平台跳跃里很常见。

### 速度前瞻（可选）

装置可以用 `Rigidbody2DComponent` 的速度，让摄像机在移动方向上略微偏移——跑步时减少“前缘”空白。按手感和晕动症调强度。

### 二维主摄像机解析

`TryResolveMainCamera2D`——与三维相同的优先级扫描（第 8 章）。`TryBuildSceneCamera2DMatrices` 用正交 `viewProj` 和给精灵朝向用的广告牌基填入 `SceneCameraMatrices`。

### 精灵与 viewProj

二维精灵通道用同一个 `SceneRenderParams::viewProjection`——顶点着色器把四边形角变到裁剪空间。UI 可以用另一套正交（第十一部分）——没有清晰的通道拆分时，不要把 UI 摄像机和世界摄像机混在一起。

### 缩放动态

随时间改变 `halfExtentY` 做缩放冲击——在装置节拍或脚本里 lerp。宽高比来自帧缓冲，调整大小时圆仍是圆。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 落在哪里。

### halfExtentY 作为缩放隐喻

**概念：** Camera2D 状态

**决策：** 垂直半范围，而不是“缩放系数”

**原因：** 直接对应正交的顶 / 底平面；宽度跟着宽高比。

**Spark 中：** `Camera2D.hpp`。

### 只绕 Z 旋转

**概念：** 视图矩阵

**决策：** 二维摄像机绕 Z 轴旋转

**原因：** 横版卷轴很少需要 X/Y 倾斜；数学留在 XY 平面。

**Spark 中：** `ViewMatrix` 的轴角。

### 二维用 OrthographicVulkan

**概念：** 投影

**决策：** 与三维相同的 Vulkan Y 约定

**原因：** 一条视口 / 裁剪管线；精灵尊重翻转。

**Spark 中：** `Camera2D.cpp`。

### 瓦片地图用带边界的跟随

**概念：** Camera2DRig

**决策：** 平滑跟随之后钳住摄像机中心

**原因：** 瓦片地图范围有限；避免黑边。

**Spark 中：** `Platformer2DDemo`。

### 共享 SceneRenderParams 路径

**概念：** 精灵

**决策：** 二维游戏用与三维相同的提交 + UBO

**原因：** 一个渲染器；变的只是矩阵。

**Spark 中：** `SubmitStandardLitSceneFromWorldWithCamera`。

## 4. 实现走读

### 本章会碰到的 Spark 文件

- `include/spark/scene/Camera2D.hpp`
- `src/spark/scene/Camera2D.cpp`
- `include/spark/ecs/components/camera/Camera2DComponent.hpp`
- `include/spark/ecs/components/camera/Camera2DRigComponent.hpp`
- `src/spark/demo/Platformer2DDemo.cpp`

### 步骤 1 — 固定摄像机

位置 (0,0)，halfExtentY 8.5——看关卡取景。

### 步骤 2 — 跟随玩家

启用 FollowTarget——摄像机落后于移动。

### 步骤 3 — 边界

走到关卡边缘——摄像机停下，玩家靠近边界。

### 步骤 4 — 缩放

把 halfExtentY 从 8.5 动画到 4——视野更近。

### 步骤 5 — 轻微旋转

小的 `rotationRad`——视差层可能需要调整（第七部分）。

### 步骤 6 — 解析路径

确认 `OnRender` 用提交辅助函数——矩阵来自 `Camera2DComponent`，不是手写的。

## 5. 与引擎其余部分的衔接

第 **8** 章仲裁二维与三维摄像机。第 **10** 章上传同样的 UBO 字段。第 **七** 部分的精灵 / 粒子用广告牌基。第 **十一** 部分的 UI 是另一套正交栈。

二维摄像机 **数学更简单**，但快照契约与三维相同。

## 6. 陷阱与调试

- **调整大小时被拉长** — 没有每帧从帧缓冲更新宽高比。
- **精灵上下颠倒** — 美术 UV 对世界 Y——修资源，或在精灵着色器里翻转。
- **边界太紧** — 玩家在瓦片边缘之前就撞上隐形墙。
- **Z 冲突** — 分层精灵的近 / 远裁剪太紧。
- **混合场景里摄像机不对** — 三维摄像机优先级更高，抢走了二维关卡。

## 7. 练习

1. 用滚轮改变 `halfExtentY`，实现平滑缩放 lerp。
2. 在世界空间画出 `boundsMin/Max` 的调试矩形。
3. 计算 halfExtentY = 10、宽高比 16:9 时可见的世界单位。
4. 比较二维视图矩阵和沿 −Z 向下看的三维 LookAt——关系是什么？
5. 每帧用噪声偏移位置，加屏幕震动。

## 小结

`Camera2D` 提供带 Z 旋转和 `halfExtentY` 缩放的正交视图-投影。ECS 组件和跟随装置跟踪目标，并可选关卡边界。`OrthographicVulkan` 对齐 Vulkan 和帧缓冲约定。平台跳跃演示经主摄像机解析自动提交——与三维同一条 `SceneRenderParams` 路径。

---

下一章：[摄像机写入 UBO](10-camera-ubo-chi.md)。
