# 天空几何

> **跟着做的里程碑：** 天空球跟着相机走，看不出视差；各种宽高比下都能铺满屏幕。

**本章你会学会：**

- 用 `Mesh::CreateSkySphere` / `CreateSkyBillboardPlane` 生成天空球和广告牌平面。
- 每帧把天空变换居中并缩放到相机上。
- 让天空几何走 `SceneMeshSlot::Custom` 和自定义网格池。

## 1. 我们要解决的问题

片元着色器需要像素才能着色，所以“无限”天空仍然需要 **网格外壳** 或全屏覆盖。技巧在于选对拓扑和变换规则：覆盖要完整，视差却几乎感觉不到。

跟着做：创建 `CreateSkySphere`，挂到天空实体下面，像 `SkyDemo::UpdateSkyTransform` 那样跟着相机走。

## 1b. 概念深挖 — Spark 里的天空网格几何

### CreateSkySphere — UV 球细分

Spark 生成一个经纬球，法线朝外，UV 适合等距柱状图：

```cpp
// src/spark/scene/mesh/Mesh.cpp (lines 329–371, concept)
Mesh Mesh::CreateSkySphere(float radius, int latitudeSegments, int longitudeSegments) {
    Mesh m(Utf8String("SkySphere"));
    for (int iy = 0; iy <= latitudeSegments; ++iy) {
        const float theta = (float)iy / latitudeSegments * Pi;
        for (int ix = 0; ix <= longitudeSegments; ++ix) {
            const float phi = (float)ix / longitudeSegments * TwoPi;
            Vector3 pos{ sin(theta)*cos(phi), cos(theta), sin(theta)*sin(phi) };
            pos *= radius;
            Vector3 n = pos.Normalized();
            Vector2 uv{ (float)ix / longitudeSegments, 1.0f - (float)iy / latitudeSegments };
            m.vertices.PushBack({pos, n, uv});
        }
    }
    // index pairs into quads → two triangles each
    return m;
}
```

**为什么用球不用盒子？** 立方体天空盒在采样等距柱状 HDR 时，面会露出接缝。细分球给逐像素射线重建提供更平滑的光栅覆盖。

### CreateSkyBillboardPlane — 程序 Plane 模式

```cpp
// src/spark/scene/mesh/Mesh.cpp (lines 374–387)
Mesh Mesh::CreateSkyBillboardPlane(float halfWidth, float halfHeight) {
    Mesh m(Utf8String("SkyPlane"));
    m.vertices.PushBack({ {-hw, -hh, 0}, {0,0,1}, {0,0} });
    m.vertices.PushBack({ { hw, -hh, 0}, {0,0,1}, {1,0} });
    m.vertices.PushBack({ { hw,  hh, 0}, {0,0,1}, {1,1} });
    m.vertices.PushBack({ {-hw,  hh, 0}, {0,0,1}, {0,1} });
    // CCW indices from +Z
    return m;
}
```

Plane 模式在没有等距柱状贴图时，用 **网格 UV**（`vTexCoord0.y`）做垂直渐变。程序 Plane 的回退路径不会重建视线。

### 天空跟着相机 — 无限距离的错觉

```cpp
// SkyDemo::UpdateSkyTransform (concept)
skyTransform->SetTranslation(cameraPosition);  // no rotation — shader handles direction
skyTransform->SetScale({500.0f, 500.0f, 500.0f});  // large enough to fill frustum
```

顶点着色器把天空推到 **远平面** 深度，让它画在所有几何后面：

```glsl
// shaders/scene.vert (lines 105–111)
if (push.skyMode != 0) {
    float zw = max(clip.w, 1e-5);
    gl_Position = vec4(clip.x, clip.y, zw * (1.0 - 1e-4), zw);
}
```

## 2. 核心概念

### 光栅化仍然需要几何

即使片元着色器重建视线，GPU 仍然必须 **光栅化三角形**。Spark 用低模 **天空球**（`Mesh::CreateSkySphere`），经 **自定义网格池** 上传；程序 Plane 模式则用 **广告牌平面**。

### 以相机为中心的变换

无限天空每帧跟着相机平移：`skyTransform->SetTranslation(camera.position)`，再加很大的统一缩放（大约 92–98）。网格外壳留在裁剪空间里，相对远山没有视差。

### 自定义网格槽

天空几何用 `SceneMeshSlot::Custom`，绘制项上挂 `SharedPtr<Mesh>`。Vulkan 自定义池每帧上传 CPU 顶点，或按网格身份缓存。

### 球和平面的取舍

带贴图的 HDR 三种模式都用 **完整球体**（Dome 的数学是逐像素的，不是网格 UV）。程序 Plane 模式可以用广告牌四边形，靠 `vTexCoord` 做垂直渐变。四边形太小会留出缺口。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Spark 落在哪里。

### 经纬 UV 球生成器

**概念：** 程序生成的 CreateSkySphere

**决策：** 经纬 UV 球生成器

**原因：** 一个函数产出天空环境网格；示例共享拓扑，不必带资源文件。

**在 Spark 中：** `src/spark/scene/Mesh.cpp` 的 CreateSkySphere

### XY 平面、z=0 的单位四边形

**概念：** CreateSkyBillboardPlane

**决策：** XY 平面、z=0 的单位四边形

**原因：** 从 +Z 看是逆时针绕序，程序 Plane 回退时广告牌朝向相机。

**在 Spark 中：** `Mesh.cpp` 的 CreateSkyBillboardPlane

### 重新放置并缩放天空外壳

**概念：** 每帧 UpdateSkyTransform

**决策：** 重新放置并缩放天空外壳

**原因：** Box / Dome / HDR Plane 跟着相机；程序 Plane 的广告牌要超出视锥切片。

**在 Spark 中：** `SkyDemo::UpdateSkyTransform`

### 导入网格和球体网格隐式使用 Custom 槽

**概念：** MeshComponent 的 Custom 构造

**决策：** 导入网格和球体网格隐式使用 Custom 槽

**原因：** 天空实体始终走动态 GPU 缓冲。

**在 Spark 中：** `MeshComponent.hpp` 的构造函数

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Spark 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/scene/mesh/Mesh.hpp`
- `src/spark/scene/Mesh.cpp`
- `src/spark/demo/SkyDemo.cpp`

### 步骤 1 — 读网格生成器

*CreateSkySphere 的经纬索引；CreateSkyBillboardPlane 的四边形绕序。*

```cpp
// src/spark/scene/Mesh.cpp (lines 250–307)
Mesh Mesh::CreateSkySphere(float radius, int latitudeSegments, int longitudeSegments) {
    Mesh m(Utf8String("SkySphere"));
    if (latitudeSegments < 2) {
        latitudeSegments = 2;
    }
    if (longitudeSegments < 3) {
        longitudeSegments = 3;
    }
    const int latCount = latitudeSegments + 1;
    const int lonCount = longitudeSegments + 1;
    for (int iy = 0; iy < latCount; ++iy) {
        const float t = static_cast<float>(iy) / static_cast<float>(latitudeSegments);
        const float theta = t * Pi;
        const float sinT = std::sin(theta);
        const float cosT = std::cos(theta);
        const float y = radius * cosT;
        const float ringR = radius * sinT;
        for (int ix = 0; ix < lonCount; ++ix) {
            const float p = static_cast<float>(ix) / static_cast<float>(longitudeSegments);
            const float phi = p * TwoPi;
            const float x = ringR * std::cos(phi);
            const float z = ringR * std::sin(phi);
            const Vector3 pos{x, y, z};
            const Vector3 n = pos.Normalized();
            const Vector2 uv{p, 1.0F - t};
            m.vertices.PushBack({pos, n, uv});
        }
    }
    for (int iy = 0; iy < latitudeSegments; ++iy) {
        for (int ix = 0; ix < longitudeSegments; ++ix) {
            const std::uint32_t a = static_cast<std::uint32_t>(iy * lonCount + ix);
            const std::uint32_t b = a + 1U;
            const std::uint32_t c = a + static_cast<std::uint32_t>(lonCount);
            const std::uint32_t d = c + 1U;
            m.indices.PushBack(a);
            m.indices.PushBack(c);
            m.indices.PushBack(b);
            m.indices.PushBack(b);
            m.indices.PushBack(c);
            m.indices.PushBack(d);
        }
    }
    return m;
}

Mesh Mesh::CreateSkyBillboardPlane(float halfWidth, float halfHeight) {
    Mesh m(Utf8String("SkyPlane"));
    m.vertices.PushBack({ {-halfWidth, -halfHeight, 0.0F}, {0.0F, 0.0F, 1.0F}, {0.0F, 0.0F}});
    m.vertices.PushBack({ {halfWidth, -halfHeight, 0.0F}, {0.0F, 0.0F, 1.0F}, {1.0F, 0.0F}});
    m.vertices.PushBack({ {halfWidth, halfHeight, 0.0F}, {0.0F, 0.0F, 1.0F}, {1.0F, 1.0F}});
    m.vertices.PushBack({ {-halfWidth, halfHeight, 0.0F}, {0.0F, 0.0F, 1.0F}, {0.0F, 1.0F}});
    // CCW from +Z so front face points toward the camera when billboarding.
    m.indices.PushBack(0);
    m.indices.PushBack(1);
    m.indices.PushBack(2);
    m.indices.PushBack(0);
    m.indices.PushBack(2);
    m.indices.PushBack(3);
```

### 步骤 2 — 在 Load() 里建天空球资源

*SkyDemo 用生成器分配 skyBoxMesh 和 skyPlaneMesh。*

```cpp
// src/spark/demo/SkyDemo.cpp (lines 10–13)
        skyBoxMesh = Spark::MakeShared<Spark::Mesh>(Spark::Utf8String("SkyEnvSphere"));
        *skyBoxMesh = Spark::Mesh::CreateSkySphere(1.0F, 20, 40);
        skyPlaneMesh = Spark::MakeShared<Spark::Mesh>(Spark::Utf8String("SkyPlaneMesh"));
        *skyPlaneMesh = Spark::Mesh::CreateSkyBillboardPlane(1.0F, 1.0F);
```

### 步骤 3 — 在天空实体上挂 MeshComponent

```cpp
skyMesh = skyObject->AddComponent<MeshComponent>(skyBoxMesh, Vector3::One);
```

传入 SharedPtr 网格时，Custom 槽是隐式的。

### 步骤 4 — 把外壳居中到相机

*UpdateSkyTransform：相机位置、大缩放，Plane 还有广告牌数学。*

```cpp
// src/spark/demo/SkyDemo.cpp (lines 315–351)
void SkyDemo::UpdateSkyTransform(int fbW, int fbH)
{
        if (skyTransform == nullptr) {
            return;
        }
        if (skyModeIndex < 2 || (skyModeIndex == 2 && skyHasEquirect)) {
            skyTransform->SetTranslation(camera.position);
            skyTransform->SetRotation(Spark::Quaternion::Identity);
            // Large enough that clip-space z stays inside (0,w) after sky vertex offset; sphere avoids cube seams.
            const float sc = (skyModeIndex == 1) ? 92.0F : 98.0F;
            skyTransform->SetUniformScale(sc);
        } else {
            const float aspect = (fbH > 0) ? static_cast<float>(fbW) / static_cast<float>(fbH) : 1.0F;
            // Billboard must overshoot the frustum slice: a tight quad leaves clear-color gaps / clip holes
            // when yaw/pitch (HDR uses per-pixel rays, but fragments only exist under the mesh).
            constexpr float kBackDist = 40.0F;
            constexpr float kFovMargin = 1.72F;
            const Spark::Vector3 f = camera.Forward().Normalized();
            const Spark::Vector3 center = camera.position - f * kBackDist;
            // Same handedness as FlyCamera / Matrix4::LookAt: right = f × worldUp, up = right × f.
            Spark::Vector3 r = Spark::Vector3::Cross(f, Spark::Vector3::UnitY);
            if (r.LengthSquared() < 1.0e-10F) {
                r = Spark::Vector3::Cross(f, Spark::Vector3::UnitX);
                if (r.LengthSquared() < 1.0e-10F) {
                    r = Spark::Vector3::UnitX;
                }
            }
            r = r.Normalized();
            const Spark::Vector3 u = Spark::Vector3::Cross(r, f).Normalized();
            const Spark::Quaternion q = QuaternionFromRotationColumns(r, u, f).Normalized();
            skyTransform->SetTranslation(center);
            skyTransform->SetRotation(q);
            const float tanHalf = std::tan(Spark::DegreesToRadians(kSkyDemoFovYDeg) * 0.5F);
            const float halfH = tanHalf * kBackDist * kFovMargin;
            const float halfW = halfH * aspect;
            skyTransform->SetScale({halfW, halfH, 1.0F});
        }
```

### 步骤 5 — 核对自定义池绑定

在 RenderDoc 里确认天空绘制绑定的是 **自定义** 顶点 / 索引缓冲，不是 UnitCube 静态槽。绘制项字段：`mesh = Custom`，`customMesh = skyBoxMesh`。

### 步骤 6 — 里程碑：没有视差，也没有裁剪洞

横着走 100 个单位，天空相对远山不应该滑动（球以眼睛为中心）。程序 Plane 上偏航 360°，屏幕角落不应该露出清屏色楔形。

## 5. 它和引擎其余部分怎么接

**天空管线分支** 为这些绘制关掉剔除，并跳过深度测试。**天空渲染模式** 决定片元用等距柱状射线还是 UV 渐变。**第八部分** 的自定义网格池会细讲上传机制。

## 6. 坑与调试

- **球太小** — 相对地形出现视差；缩放到大约 90 以上，或在顶点着色器里把裁剪 z 推远。
- **广告牌四边形太紧** — 旋转时屏幕边缘露出清屏色；超出视锥（见 `kFovMargin`）。
- **Dome 网格做成半球** — 朝天顶会有光栅洞；Spark 的 Dome 模式也用完整球体。
- **忘记更新变换** — 天空比相机滞后一帧；提交之前调用 UpdateSkyTransform。

## 7. 练习

1. 比较顶点数：`CreateSkySphere(1, 20, 40)` 和 `CreateSkyBillboardPlane`。
2. 打印天空世界矩阵的平移，每帧应该和相机位置一致。
3. 关掉 `UpdateSkyTransform`，描述你看到的视差。
4. 把天空缩放到 10，注意屏幕边缘的裁剪洞或游动。
5. 在不透明通道里追天空绘制的 `SceneMeshSlot::Custom` 路径。

## 小结

天空网格用 CreateSkySphere 或广告牌平面提供光栅覆盖；以相机为中心的变换和 Custom 槽把数据送进动态网格池。

---

下一章：[天空管线分支](03-sky-pipeline-chi.md)。
