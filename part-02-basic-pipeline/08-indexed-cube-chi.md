# 索引绘制——立方体与地面

> **跟着做的里程碑：** 你能提交一个 `UnitCube` 的 `SceneDrawItem` 和一个 `GroundPlane` 的，并在 AfireDemo 里同时看到它们。

**你将学会：**

- 把 `SceneMeshSlot` 映射到静态缓冲里的索引区间。
- 用推送常量传递每次绘制的 `model` 矩阵。
- 把视图-投影 UBO 和每个物体的变换合在一起。

## 1. 要解决的问题

一个三角形证明管线能工作。真实场景需要**很多物体**共用 GPU 内存。Afire 的静态缓冲里放着**单位立方体**和**地面**，索引区间分开。每个 `SceneDrawItem` 选一个槽位；不透明通道用正确的 `firstIndex` 和 `indexCount` 发出 `vkCmdDrawIndexed`。

这一章是 `SceneRenderParams` 第一次变成**看得见的几何**——第 1 到第 6 章的回报。

## 1b. 概念深入——从 SceneMeshSlot 到 vkCmdDrawIndexed

### ResolveSceneMeshDrawRange——槽位枚举到索引区间

不透明通道不在循环里按网格类型分支。`ResolveSceneMeshDrawRange` 把 `SceneDrawItem::mesh` 映射成 `firstIndex`、`indexCount` 和缓冲绑定：

```cpp
// src/afire/render/scene/VulkanSceneMeshDraw.cpp (lines 5–29)
SceneMeshDrawRange ResolveSceneMeshDrawRange(
        const SceneDrawItem& draw,
        const std::size_t drawIndex,
        const SceneMeshDrawBindings& bindings) noexcept {
    if (draw.mesh == SceneMeshSlot::UnitCube || draw.mesh == SceneMeshSlot::GroundPlane) {
        out.binding = SceneMeshGeometryBinding::StaticScene;
        switch (draw.mesh) {
        case SceneMeshSlot::UnitCube:
            out.indexCount = bindings.cubeIndexCount;
            out.firstIndex = 0;
            out.vertexOffset = bindings.cubeVertexOffset;
            break;
        case SceneMeshSlot::GroundPlane:
            out.indexCount = bindings.planeIndexCount;
            out.firstIndex = bindings.planeFirstIndex;
            out.vertexOffset = bindings.planeVertexOffset;
            break;
        // ...
        }
        out.drawable = out.indexCount > 0 && bindings.staticVertexBuffer != VK_NULL_HANDLE;
        return out;
    }
```

`Custom` 网格走 `customDrawPacked` 的另一条路——第 6 部分扩展它，不改变不透明通道的循环结构。

### 用推送常量传递每次绘制的模型矩阵

每次绘制前，把 `SceneDrawItem::model` 拷进 `ModelPushConstants`。描述符整段通道保持绑定——每次网格只改推送常量：

```cpp
// src/afire/render/scene/VulkanSceneOpaquePass.cpp (lines 149–206)
        std::memcpy(push.model, d.model.m, sizeof(push.model));
        push.albedo[0] = d.albedo.x;
        push.albedo[1] = d.albedo.y;
        push.albedo[2] = d.albedo.z;
        // ... texture layers, PBR scalars ...
        vkCmdPushConstants(
                commandBuffer,
                ctx.pipelineLayout,
                VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT,
                0,
                sizeof(ModelPushConstants),
                &push);
        vkCmdDrawIndexed(commandBuffer, range.indexCount, 1, range.firstIndex, range.vertexOffset, 0);
```

顶点着色器计算 `gl_Position = viewProj * model * localPos`；没有绑纹理时，片元着色器从推送常量读反照率。

### 网格绑定从 CreateSceneGeometry 流到录制上下文

`RecordSceneCommandBuffer` 把静态缓冲句柄和子区间计数放进不透明通道上下文——初始化时填一次：

```cpp
// src/afire/render/core/VulkanRenderer.cpp (lines 304–316)
                .meshBindings =
                        {
                                .staticVertexBuffer = vertexBuffer,
                                .staticIndexBuffer = indexBuffer,
                                .cubeIndexCount = cubeIndexCount,
                                .planeIndexCount = planeIndexCount,
                                .planeFirstIndex = planeFirstIndex,
                                .cubeVertexOffset = cubeVertexOffset,
                                .planeVertexOffset = planeVertexOffset,
                                .customDrawPacked = &customDrawPacked,
                        },
```

两个绘制项分别用 `UnitCube` 和 `GroundPlane` 槽位，共用一次 VB/IB 绑定——不同的只有推送常量和索引区间。

### 地板上一个立方体的端到端数据路径

```text
SceneDrawItem { mesh=UnitCube, model=Translation(0,0.5,0), albedo=red }
SceneDrawItem { mesh=GroundPlane, model=Identity, albedo=gray }
        │
        ▼ SetSceneRenderParams
pendingScene.draws[0..1]
        │
        ▼ RecordSceneCommandBuffer → sceneOpaquePass.Record
  bind pipelineLit, descriptors, static VB/IB
  draw[0]: push model, vkCmdDrawIndexed(cubeIndexCount, firstIndex=0)
  draw[1]: push model, vkCmdDrawIndexed(6, firstIndex=planeFirstIndex)
        │
        ▼ tonemap → present
Monitor shows red cube on gray ground
```

## 2. 核心概念

### SceneMeshSlot 路由

| 槽位 | 几何 | 常见用途 |
|------|----------|-------------|
| `UnitCube` | 原点处 1×1×1 立方体 | 道具、调试方块 |
| `GroundPlane` | y=0 的大 XZ 四边形 | 地面参照 |
| `Custom` | 来自 `Mesh` 资源的动态顶点缓冲 | 导入的模型（第 6 部分） |

渲染器保存 `CreateSceneGeometry` 算出的计数：

```cpp
std::uint32_t cubeIndexCount;
std::uint32_t planeIndexCount;
std::uint32_t planeFirstIndex;
std::uint32_t cubeVertexOffset;
std::uint32_t planeVertexOffset;
```

### 每次绘制的模型矩阵

每个绘制项带一个 `Matrix4 model`。顶点着色器计算：

```text
worldPos = model * localPos
clipPos  = viewProj * worldPos
```

Afire 用**推送常量**传递 `model`，避免每个网格都重新绑定描述符。

### 地面的缩放

平面顶点在 X 和 Z 上跨 `±groundExtent`，法线为 +Y。绘制项通常把地面的 `model` 留成单位矩阵，让地板在 y=0；关卡布局时再平移或缩放。

### 反照率与光照

第 2 部分用 `SceneRenderParams` 里的简单方向光。片元着色器把反照率乘以 Lambert 项 `max(N·L, 0)`。还不必有纹理——设 `textureLayer = -1`。

### 每帧多次绘制

```cpp
params.draws.PushBack(floorItem);
params.draws.PushBack(cubeItem);
```

不透明通道遍历 `pendingScene.draws` 里的全部项——重叠时顺序会影响不透明深度（地板和它上方的立方体通常没这个问题）。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 用在哪里。

### 内置几何在渲染器初始化时准备

**概念：** SceneMeshSlot 路由

**决策：** `CreateSceneGeometry` 在 `VulkanRenderer` 搭建时做，不在每个演示里做

**原因：** 演示只填 `SceneDrawItem`；它们自己从不上传立方体顶点缓冲。

**在 Afire 中：** `VulkanRenderer::CreateSceneGeometry`。

### 模型矩阵用推送常量

**概念：** 每次绘制的模型矩阵

**决策：** `scene.vert` 的 push_constant 块里用 `ModelPushConstants` 结构

**原因：** 每次绘制更新，不必更新描述符集——物体多时 CPU 开销更低。

**在 Afire 中：** `VulkanSceneOpaquePass`——每次 `vkCmdDrawIndexed` 之前 `vkCmdPushConstants`。

### 地面索引用逆时针

**概念：** 地面缩放

**决策：** 索引顺序选成在背面剔除开启时法线指向 +Y

**原因：** 绕序错了会把整块平面剔掉——Afire 在 `CreateSceneGeometry` 的注释里写了修正。

**在 Afire 中：** `VulkanRenderer.cpp` 里平面的索引三元组。

### SceneDrawItem 默认 UnitCube

**概念：** 多次绘制

**决策：** `SceneDrawItem::mesh` 默认为 `UnitCube`

**原因：** 调试绘制不必把每个字段都设一遍。

**在 Afire 中：** `SceneRenderParams.hpp`。

## 4. 实现走读

按顺序做。全书都在扩展同一套迷你引擎；Afire 是你可以编译、运行、对照差异的参考实现。

### 本章涉及的 Afire 文件

- `src/afire/render/core/VulkanRenderer.cpp` — `CreateSceneGeometry`
- `src/afire/render/scene/VulkanSceneOpaquePass.cpp`
- `shaders/scene.vert` — 推送常量 + `ubo.viewProj`
- 任何填写 `SceneRenderParams` 的演示（例如 `ThreeDDemo`）

### 步骤 1——在演示里填写场景参数

```cpp
void MyDemo::OnRender(IRenderFrame&, IEngineContext& context) {
    SceneRenderParams params{};

    int w = 0, h = 0;
    context.GetFramebufferSize(w, h);
    const float aspect = w > 0 && h > 0 ? static_cast<float>(w) / static_cast<float>(h) : 16.0f / 9.0f;

    const Vector3 eye{4.0F, 3.0F, 6.0F};
    const Vector3 target{0.0F, 0.5F, 0.0F};
    params.viewProjection = Matrix4::PerspectiveVulkan(60.0F, aspect, 0.1F, 200.0F)
                          * Matrix4::LookAt(eye, target, Vector3::UnitY);
    params.cameraPositionWorld = eye;
    params.lightDirectionWorld = Vector3{0.35F, 0.92F, 0.18F}.Normalized();

    SceneDrawItem floor{};
    floor.mesh = SceneMeshSlot::GroundPlane;
    floor.albedo = Vector3{0.25F, 0.28F, 0.32F};
  params.draws.PushBack(floor);

    SceneDrawItem cube{};
    cube.mesh = SceneMeshSlot::UnitCube;
    cube.model = Matrix4::Translation(0.0F, 0.5F, 0.0F);
    cube.albedo = Vector3{0.9F, 0.3F, 0.2F};
    params.draws.PushBack(cube);

    context.SetSceneRenderParams(params);
}
```

用类似逻辑跑 AfireDemo 的三维模式——你应该看到地板和立方体。

### 步骤 2——不透明通道的绘制循环

```cpp
// VulkanSceneOpaquePass.cpp (conceptual)
    for (const SceneDrawItem& item : ctx.scene->draws) {
        MeshDrawRange range = ResolveBuiltinRange(item.mesh, ctx.meshBindings);
        PushModelConstants(commandBuffer, ctx.pipelineLayout, item);
        vkCmdDrawIndexed(commandBuffer, range.indexCount, 1, range.firstIndex, range.vertexOffset, 0);
    }
```

到 Afire 源码里读真正的 `ResolveBuiltinRange` 或等价函数，核对确切字段名。

### 步骤 3——核对索引区间

来自 `CreateSceneGeometry`：

- 立方体：`firstIndex = 0`，`indexCount = cubeIndexCount`
- 平面：`firstIndex = planeFirstIndex`，`indexCount = planeIndexCount`

启动时把这些打一次日志，确认上传成功。

### 步骤 4——RenderDoc 抓帧

抓一帧。你应该看到两次索引绘制，顶点/索引缓冲相同，推送常量数据不同。

### 步骤 5——移动立方体

在 `OnUpdate` 里用 `Matrix4::RotationY(totalTime)` 动画 `cube.model`——变换在 CPU 侧更新；GPU 每帧读到新的推送常量。

## 5. 与引擎其余部分的关系

**第 10** 章用 ECS 的 `SceneSubmit` 取代手工填写的参数。**第 4 部分**通过 `textureLayer` 加纹理。**第 6 部分**用 `SceneMeshSlot::Custom` 画 glTF 资源。

立方体 + 地面证明了**索引绘制 + UBO + 推送常量**——前向网格路径的核心。

## 6. 陷阱与调试

- **立方体陷进平面**——单位立方体要坐在地板上，y 平移至少 0.5。
- **绘制有效但屏幕是黑的**——`viewProjection` 错了；相机在几何内部。
- **缺少 sceneParamsValid**——忘了 `SetSceneRenderParams`。
- **平面看不见**——绕序导致被剔除；检查 `CreateSceneGeometry` 里的索引。

## 7. 练习

1. 用不同的 `model` 平移叠三个立方体——有多少次绘制调用？
2. 用非均匀的 `model` 矩阵缩放地板——光照看起来还对吗？
3. 在本地构建里关掉深度测试——立方体和平面相交时会怎样？
4. 找出哪个 AfireDemo 模式最适合测立方体 + 地面。

## 小结

索引绘制用 `SceneMeshSlot` 选择共享顶点/索引缓冲的子区间。每次绘制的 `model` 矩阵走推送常量；每帧的 `viewProjection` 住在 `SceneUBO` 里。用地板和立方体填 `SceneRenderParams`——这是第 2 部分的视觉里程碑。

---

下一章：[VulkanRenderer 帧图](09-vulkan-renderer-graph-chi.md)。
