# 摄像机数学

> **跟着做的里程碑：** 你能做出 `viewProj = PerspectiveVulkan(aspect) * LookAt(eye, eye+f, up)`，并核对列主序布局与 GLSL `mat4` 一致。

**本章你会学会：**

- 使用与 GLSL 对齐的列主序 `Matrix4`。
- 为 Vulkan 深度 [0,1] 建立透视和正交投影。
- 用 `LookAt` 构造视图矩阵。
- 组合视图和投影，不因转置出错。

## 1. 要解决的问题

摄像机是两张矩阵：

- **视图** — 世界空间 → 摄像机空间（摄像机世界变换的逆）
- **投影** — 摄像机空间 → 裁剪空间（透视或正交）

着色器做 `viewProj * vec4(worldPos, 1)`。一次转置的乘法会把场景转起来。裁剪空间 Y 翻转错一次，图像会上下颠倒。用了 OpenGL 风格的深度范围，深度测试就会坏。

Spark 把数学集中在 `Matrix4`，并提供 **针对 Vulkan** 的 `*Vulkan` 辅助函数。本章是第五部分每个摄像机装置的数值基础。

### 三维图形里的摄像机是什么？

**摄像机** 不是 GPU 上的特殊引擎对象。它是两张矩阵，把三维世界点变成二维屏幕位置：

```text
world position  →  [VIEW]  →  camera-relative  →  [PROJECTION]  →  clip space
```

- **视图矩阵** — 移动世界，让摄像机坐在原点、沿 -Z 看（Vulkan 约定）。
- **投影矩阵** — 透视（三维游戏）或正交（二维 UI、阴影贴图）——映射到裁剪立方体。

每个顶点着色器都做：

```glsl
gl_Position = viewProj * model * vec4(localPosition, 1.0);
```

`viewProj` 错了，整个世界都渲染不对——不只是一个网格。

### 透视与正交（各自何时用）

| 投影 | 平行线 | 典型用途 |
|------------|----------------|-------------|
| 透视 | 汇聚到地平线 | 三维玩法摄像机 |
| 正交 | 保持平行 | 二维游戏、阴影贴图、编辑器顶视图 |

Spark 的 `Matrix4::PerspectiveVulkan(fovY, aspect, near, far)` 用 **Vulkan 深度范围 [0, 1]**——不是 OpenGL 的 [-1, 1]。用错辅助函数会把深度反过来或裁掉。

### LookAt 的直觉

`Matrix4::LookAt(eye, target, up)` 建立视图矩阵：

- **eye** — 摄像机世界位置（来自 `TransformComponent` 或飞行摄像机）。
- **target** — 摄像机看向的点（`eye + forward`）。
- **up** — 通常是世界 +Y；避免 up 与视线方向平行（万向节奇点）。

```text
Fly camera:  eye moves with WASD, target = eye + forward vector from yaw/pitch
Orbit cam:   eye circles target at fixed radius
Follow cam:  eye behind player offset, target = player position
```

第五部分的每种模式都建在同一份上传到场景 UBO 的 `viewProj` 之上。

## 1b. 概念深入 — Matrix4 的 Vulkan 辅助函数

### 列主序存储对齐 GLSL

Spark 按 **列主序** 存 `Matrix4::m[16]`——与 GLSL `mat4` 期望的布局相同。顶点着色器做：

```glsl
gl_Position = ubo.viewProj * push.model * vec4(inPosition, 1.0);
```

在 CPU 上转置（从带行主序习惯的 GLM 导入时很常见）会让场景旋转或镜像。

### 针对 Vulkan 的投影辅助函数

```cpp
// Typical 3D demo composition:
const float aspect = static_cast<float>(fbW) / static_cast<float>(fbH);
const Matrix4 proj = Matrix4::PerspectiveVulkan(
        DegreesToRadians(60.0F), aspect, 0.12F, 400.0F);
const Matrix4 view = flyCamera.ViewMatrix();
const Matrix4 viewProj = proj * view;
```

`PerspectiveVulkan` 和 `OrthographicVulkan` 用深度范围 **[0, 1]**——OpenGL 风格的 `Perspective` 辅助函数存在，但不得混进 Vulkan 渲染通道。

### LookAt 由眼睛和前方建立视图

`Matrix4::LookAt(eye, target, up)` 求摄像机世界变换的逆。当前方与 ±Y 对齐时，`FlyCamera::ViewMatrix` 改用另一条 up 向量（看地面时避免万向节）：

```cpp
if (std::fabs(Vector3::Dot(f, Vector3::UnitY)) > 0.92F) {
    worldUp = Vector3::UnitZ;
}
return Matrix4::LookAt(position, position + f, worldUp);
```

### 用 invViewProj 做重建

`VulkanSceneUniformWriter` 每帧在 CPU 上把 `viewProj` 求逆，写入 `SceneUniformGpu::invViewProj`——天空射线和调试可视化用同一套矩阵，从深度重建世界位置，与顶点路径一致。

## 2. 核心概念

### 列主序存储

```cpp
struct Matrix4 {
    float m[16];  // column c, row r → m[c * 4 + r]
};
```

对齐 GLSL `mat4` 的内存布局——`memcpy` 到 UBO 是安全的。**不是** 行主序的 DirectX 数学库布局，除非转置。

```text
| m[0]  m[4]  m[8]  m[12] |
| m[1]  m[5]  m[9]  m[13] |
| m[2]  m[6]  m[10] m[14] |
| m[3]  m[7]  m[11] m[15] |
```

### 右手坐标系

Spark 用 **Y 向上、右手** 的世界：

- 摄像机的 **前方**：通常是 **−Z**（OpenGL/Vulkan 约定）
- **右**：+X
- **上**：+Y

`LookAt(eye, target, up)` 建立摄像机基：右 `s`、上 `u`、前 `f = normalize(target - eye)`，然后视图行与基做点积并平移。

### LookAt 视图矩阵

```cpp
static Matrix4 LookAt(const Vector3& eye, const Vector3& target, const Vector3& up) {
    const Vector3 f = (target - eye).Normalized();
    Vector3 s = Cross(f, up).Normalized();  // right
    Vector3 u = Cross(s, f);               // true up
    // columns: s, u, -f, translation
    r.m[12] = -Dot(s, eye);
    r.m[13] = -Dot(u, eye);
    r.m[14] = Dot(f, eye);
    return r;
}
```

退化情形：`f` 与 `up` 平行——Spark 在 `FlyCamera::ViewMatrix` 里回退到另一条 up 向量。

### 透视投影（Vulkan 的 Z）

```cpp
static Matrix4 Perspective(float fovYRad, float aspect, float nearZ, float farZ) {
    const float tanHalf = tan(fovYRad * 0.5f);
    const float f = 1.0f / tanHalf;
    r.m[0] = f / aspect;
    r.m[5] = f;
    r.m[10] = farZ / (nearZ - farZ);
    r.m[11] = -1.0f;   // w = -z for perspective divide
    r.m[14] = (nearZ * farZ) / (nearZ - farZ);
    return r;
}
```

深度映射到裁剪空间的 **[0, 1]**（Vulkan/D3D），不是 OpenGL 的 [−1, 1]。

### PerspectiveVulkan — 翻转裁剪空间 Y

```cpp
static Matrix4 PerspectiveVulkan(float fovYRad, float aspect, float nearZ, float farZ) {
    Matrix4 r = Perspective(fovYRad, aspect, nearZ, farZ);
    r.m[5] *= -1.0f;  // negate Y scale
    return r;
}
```

Vulkan 帧缓冲的 Y **向下** 增长；不把 Y 缩放取负，视口高度为正时世界 +Y 会看起来反了。配合 Spark 的渲染器 **始终** 用 `PerspectiveVulkan` / `OrthographicVulkan`——除非你清楚整条管线，否则不要改成把视口高度取负。

### 正交投影

```cpp
static Matrix4 OrthographicVulkan(float left, float right, float bottom, float top,
                                  float nearZ, float farZ);
```

把 `[left,right] × [bottom,top]` 映射到裁剪空间。`Camera2D` 用 `halfExtentY` 和宽高比得到对称的 ±halfW、±halfH。

### 组合 viewProj

```cpp
const float aspect = static_cast<float>(fbW) / static_cast<float>(fbH);
const Matrix4 proj = Matrix4::PerspectiveVulkan(DegreesToRadians(60.f), aspect, 0.12f, 400.f);
const Matrix4 view = camera.ViewMatrix();
const Matrix4 viewProj = proj * view;  // projection * view
```

顺序：**投影在左**，视图在右——对列向量先应用视图。

ECS 的 `CameraComponent::ViewProjection` 用同样的乘法。

### 逆视图投影

```cpp
Matrix4 invVp;
if (viewProj.TryInvert(invVp)) { /* sky ray reconstruction */ }
```

在 UBO 上传时计算（第 10 章），不存在每个摄像机结构体里。

### 变换辅助函数

| 函数 | 用途 |
|----------|-----|
| `Translation` | 摄像机世界位置（物体变换） |
| `Rotation(Quaternion)` | ECS 摄像机朝向 |
| `TransformPoint` | 世界点穿过矩阵 |
| `TransformVector` | 方向，不含平移 |
| `TranslationVector` | 从世界矩阵抽出位置 |

### 宽高比

始终从 **帧缓冲** 宽高得出，HiDPI 上不要用窗口尺寸：

```cpp
context.GetFramebufferSize(fbW, fbH);
const float aspect = static_cast<float>(fbW) / std::max(fbH, 1);
```

交换链调整大小 → 宽高比变 → 投影必须每帧更新。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 落在哪里。

### 原生列主序

**概念：** 存储布局

**决策：** 头文件里写明 `m[c*4+r]`

**原因：** GPU 上传时零转置；对齐 GLSL 规范。

**Spark 中：** `Matrix4.hpp`。

### Vulkan 的 Z 为 [0,1]

**概念：** 透视投影

**决策：** `m[10]`、`m[14]` 用 Vulkan 深度公式

**原因：** 对齐渲染通道里远平面深度缓冲清除值 1.0。

**Spark 中：** `Perspective` 的注释和实现。

### 在矩阵里做 *Vulkan 的 Y 取负

**概念：** PerspectiveVulkan

**决策：** 翻转 `m[5]`，不翻转视口高度

**原因：** `vkCmdSetViewport` 里视口高度为正；矩阵吸收 NDC 的 Y 约定。

**Spark 中：** 全部三维演示都用 `PerspectiveVulkan`。

### viewProj = proj * view

**概念：** 组合

**决策：** 与 `CameraComponent::ViewProjection` 相同

**原因：** 手动装置和 ECS 一致。

**Spark 中：** `ThreeDDemo`、`CameraComponent.cpp`。

### 单独的 cameraPositionWorld

**概念：** 视图矩阵之外

**决策：** 在 `SceneRenderParams` 里显式存眼睛位置

**原因：** 着色器的镜面、雾、天空需要世界位置——投影相乘之后，从视图矩阵里抽出来并不平凡。

**Spark 中：** 第 10 章。

## 4. 实现走读

### 本章会碰到的 Spark 文件

- `include/spark/math/Matrix4.hpp`
- `include/spark/math/Constants.hpp`（`DegreesToRadians`）
- `include/spark/ecs/components/camera/CameraComponent.cpp`
- `src/spark/scene/Camera2D.cpp`（正交）

### 步骤 1 — 单位链

设 `view = Identity`，`proj = PerspectiveVulkan(60°, 16/9, 0.1, 100)`。位于 (0,0,-5) 的物体应出现在中心。

### 步骤 2 — LookAt 环绕

眼睛固定在 (0, 2, 5)，目标是原点。手动让眼睛绕 Y 转——视图更新，立方体稳定在原点。

### 步骤 3 — 转置实验

把 `viewProj` 转置一次——场景剪切或旋转。再改回来——体会布局纪律。

### 步骤 4 — 用错 Vulkan 辅助函数

用没有 Vulkan Y 翻转的 `Perspective`——场景上下颠倒。换成 `PerspectiveVulkan`。

### 步骤 5 — 近 / 远平面

让摄像机穿过近平面——出现裁剪。近平面加得太大——户外出现 Z 冲突。

### 步骤 6 — 核对着色器乘法

`scene.vert`：`gl_Position = ubo.viewProj * vec4(worldPos, 1.0)`——与 CPU 顺序一致。

## 5. 与引擎其余部分的衔接

第 **5–9** 章产出 `view` 和 `proj`。第 **10** 章上传 `viewProj`。第 **三** 部分的顶点着色器消费 UBO。第 **四** 部分用 `invViewProj` 重建射线。

摄像机数学错误 **非常显眼**——在装置变复杂之前先掌握这一章。

## 6. 陷阱与调试

- **矩阵被转置** — 摄像机不动时物体绕错轴转。
- **宽高比来自窗口而不是帧缓冲** — Retina 上图像被拉长。
- **OpenGL 深度** — 用 [−1,1] 投影配合 Vulkan 深度测试。
- **view * proj 的顺序** — 乘法反过来会把变换链倒过来。
- **欧拉角万向节锁** — ECS 摄像机朝向用四元数；飞行摄像机钳住俯仰。

## 7. 练习

1. 用手算单位立方体一个角穿过你的 `viewProj` 后的裁剪坐标（一个点）。
2. 用已知的平移 × 旋转给 `Matrix4::operator*` 写单元测试。
3. 截图同一场景，画出 FOV 45° 与 90° 的效果。
4. `OrthographicVulkan` 何时病态（near ≈ far）？
5. 从视图矩阵的列抽出摄像机前方——Spark 的 −Z 前方对应哪一列的符号？

## 小结

Spark 摄像机用列主序 `Matrix4`，视图用 `LookAt`，投影用 `PerspectiveVulkan` / `OrthographicVulkan`，以符合 Vulkan 的深度和 Y 约定。用帧缓冲宽高比组合 `viewProj = projection * view`。让这份数学在 C++、UBO 上传和 `scene.vert` 里一致——转置或用错 Vulkan 变体会弄坏整条三维管线。

---

下一章：[飞行摄像机](05-fly-camera-chi.md)。
