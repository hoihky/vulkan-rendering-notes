# 渲染数据契约

> **跟着做的里程碑：** 你能说清 `SceneRenderParams` 与 `SceneDrawItem` 的字段，并解释游戏代码为什么从不传递 `VkBuffer` 句柄。

**你将学会：**

- 定义不含 Vulkan 类型、只描述一帧内容的 CPU 侧结构。
- 说明 GPU 读取期间快照必须保持不变的原因。
- 把绘制命令从游戏代码接到 `VulkanRenderer::pendingScene`。

## 1. 要解决的问题

第 1 部分给你一个能清屏、同步也跑通的窗口。第 2 部分要回答：**GPU 到底画什么？**

玩法层知道实体、网格和灯光。Vulkan 知道缓冲、管线和描述符集。你需要一份**契约**——普通的 C++ 结构体——游戏填进去，渲染器读出来。Spark 把这份契约叫做 `SceneRenderParams`。

没有这条边界，每个新功能都会把 `VkBuffer` 漏进演示程序的头文件。有了它，你可以单测快照的构建、更换渲染后端，并把一帧数据看成交给 GPU 的一份文档。

阅读时请打开 `include/spark/engine/SceneRenderParams.hpp`。

## 1b. 概念深入——SceneRenderParams 契约

### 三层，每帧一次交接

Spark 把模拟、快照和 GPU 后端严格分开。游戏代码看不到 `VkBuffer`；渲染器也不会直接读 `TransformComponent`：

```text
Simulation (mutable ECS)     Snapshot (immutable copy)      GPU backend
────────────────────────     ─────────────────────────      ───────────
TransformComponent           SceneDrawItem.model            VkBuffer + pipeline
MeshComponent                SceneMeshSlot / customMesh     vkCmdDrawIndexed
Camera                       viewProjection                 SceneUBO write
                             lightDirectionWorld            descriptor set 0
```

快照是一份**值文档**：`SetSceneRenderParams` 把它拷进 `VulkanRenderer::pendingScene`，这样 GPU 还可以读上一帧，游戏同时在组装下一帧。

### SceneDrawItem——扁平结构，没有 Vulkan 句柄

每一次网格绘制都是 `draws` 或 `transparentDraws` 里的一行。Spark 保存指向**资源**的指针（`SharedPtr<Mesh>`），从不保存指向 GPU 对象的指针：

```cpp
// include/spark/engine/SceneRenderParams.hpp (lines 174–180)
struct SceneDrawItem {
    SceneMeshSlot mesh = SceneMeshSlot::UnitCube;
    SceneSkyMode skyMode = SceneSkyMode::None;
    Matrix4 model = Matrix4::Identity;
    Vector3 albedo{1.0F, 1.0F, 1.0F};
    /** Index into SceneRenderParams::sceneTextures or sceneHdrTextures; -1 = no texture (albedo only). */
    std::int32_t textureLayer = -1;
```

| 字段类别 | 例子 | 为什么不是 Vulkan？ |
|----------------|----------|-----------------|
| 变换 | `model` | 录制时用推送常量 |
| 几何标识 | `mesh`、`customMesh` | 渲染器解析成缓冲区间 |
| 材质 | `albedo`、`textureLayer`、`metallic` | UBO + 推送常量 + 纹理数组 |
| 路由 | `opacity`、`skyMode`、`renderQueue`、`drawableSort` | 不透明、透明或天空；层排序（第 11 部分） |

### SetSceneRenderParams——拷贝、合并纹理、解析光照

渲染器不只是盲赋值：它会合并纹理数组（让快照里的指针保持稳定），在没有自定义绘制时清空自定义网格池，并预先解析光照以便写入统一缓冲：

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 579–591)
void VulkanRenderer::SetSceneRenderParams(const SceneRenderParams& params) {
    if (!SceneHasCustomMeshDraws(params)) {
        customMeshPool.ClearKnownMeshes();
    }
    mergedSceneTextures = params.sceneTextures;
    mergedSceneHdrTextures = params.sceneHdrTextures;
    pendingScene = params;
    pendingScene.sceneTextures = mergedSceneTextures;
    pendingScene.sceneHdrTextures = mergedSceneHdrTextures;
    SceneSubmitDetail::ResolveIblEnvironmentLayer(pendingScene);
    sceneParamsValid = true;
    resolvedLighting = SceneLightingResolver::Resolve(pendingScene);
}
```

`sceneParamsValid` 是所有网格通道的闸门——空快照或尚未设置的快照会安全跳过绘制，而不是去读过期的 GPU 状态。

### 游戏代码从不包含 VulkanRenderer.hpp

演示程序通过 `IEngineContext::SetSceneRenderParams` 调用，再转发到 `IFramePresenter`。这层外观让第 2 部分的演示不必链接每一个 Vulkan 对象也能编译：

```text
Demo OnRender → EngineContext::SetSceneRenderParams → VulkanRenderer::SetSceneRenderParams
                                                      → pendingScene (copy)
DrawFrame       → WriteUniformBuffer(pendingScene)
               → sceneOpaquePass.Record(pendingScene.draws)
```

## 2. 核心概念

### 快照与模拟状态

| 层 | 拥有什么 | 例子 |
|-------|------|---------|
| 模拟 | 可变的 ECS / 游戏对象 | `TransformComponent`、速度 |
| 快照 | 每帧不可变拷贝 | `SceneRenderParams` |
| GPU 后端 | Vulkan 资源 | `VkBuffer`、管线 |

游戏在 `OnRender` 里**每帧写一次**快照。渲染器在 `DrawFrame` 期间**读取**它。模拟不得改动 GPU 仍在消费的上一帧数组。

### SceneDrawItem——一次绘制所需的数据

每一次不透明或透明网格绘制都是一个 `SceneDrawItem`：

| 字段 | 作用 |
|-------|------|
| `mesh` | 内置槽位（`UnitCube`、`GroundPlane`）或 `Custom` |
| `model` | 世界变换矩阵 |
| `albedo` | 贴纹理之前的颜色乘数 |
| `textureLayer` | `sceneTextures` 中的下标（-1 表示没有） |
| `opacity` | 1 为不透明；小于 1 则进入 `transparentDraws` |

后面的部分会加上 PBR 通道、蒙皮和阴影标志——模式不变：**扁平结构，没有指向 Vulkan 的指针**。

### SceneRenderParams——整帧描述

第 2 部分会用到的核心三维字段：

```cpp
struct SceneRenderParams {
    Matrix4 viewProjection{};
    Array<SceneDrawItem> draws;
    Array<SceneDrawItem> transparentDraws;
    Array<SharedPtr<Texture2D>> sceneTextures;
    Vector3 lightDirectionWorld;
    Vector3 cameraPositionWorld;
    Vector3 lightColor;
    float lightIntensity;
    Vector3 ambientColor;
    // ... lighting, sprites, UI — added in later parts
};
```

`viewProjection` 每帧由相机写一次。`draws` 在场景构建期间只追加。渲染器拷贝整个结构：

```cpp
void VulkanRenderer::SetSceneRenderParams(const SceneRenderParams& params) {
    pendingScene = params;
    sceneParamsValid = true;
}
```

### 内置网格槽位

Spark 在启动时把单位立方体和地面放进同一份共享顶点/索引缓冲（`CreateSceneGeometry`）。绘制项用槽位引用它们：

```cpp
enum class SceneMeshSlot : std::uint8_t {
    UnitCube = 0,
    GroundPlane = 1,
    Custom = 2,
};
```

第 2 部分第 8 章不加载外部文件就能画出立方体和平面。

### 纹理数组下标

`sceneTextures` 是 CPU 上的 `Texture2D` 资源数组。每次绘制保存的是**下标**（`textureLayer`），不是 `VkImageView`。渲染器上传纹理，并在描述符集里把它们绑成二维数组（第 4 部分）。快照里只留下标，就把资源解析和绘制录制拆开了。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 用在哪里。

### 引擎头文件里用普通结构体

**概念：** 快照与模拟

**决策：** `SceneRenderParams` 放在 `include/spark/engine/`，不包含 Vulkan 头文件

**原因：** 游戏代码和测试不必链接 Vulkan 加载器就能编译。这个结构本身就是一帧的可序列化说明。

**在 Spark 中：** `SceneRenderParams.hpp`——只有数学、数组和场景资源类型。

### 拷进 pendingScene，不持有指针

**概念：** GPU 工作期间的不可变性

**决策：** `SetSceneRenderParams` 按值赋给 `VulkanRenderer::pendingScene`

**原因：** 如果渲染器拿着游戏拥有的内存指针，GPU 执行期间一次 `draws.Clear()` 就会变成释放后使用。拷贝用内存换安全——一帧几百次绘制可以接受。

**在 Spark 中：** `VulkanRenderer.cpp` 里的 `SetSceneRenderParams`。

### 不透明与透明分成两个数组

**概念：** SceneDrawItem 路由

**决策：** `draws` 放不透明；需要时把 `transparentDraws` 从远到近排序

**原因：** 不透明通道写深度；透明通道改混合状态和排序。拆开数组让第 2 部分的不透明循环保持简单。

**在 Spark 中：** `SceneSubmit.hpp` 里的 `PartitionSortedDrawItemsIntoSceneParams`。

### 用网格槽位枚举，不用原始缓冲句柄

**概念：** 内置网格槽位

**决策：** `SceneMeshSlot` 索引渲染器拥有的静态几何

**原因：** 演示画立方体时不必知道顶点缓冲偏移。只有 `mesh == Custom` 时，绘制项才带 `SharedPtr<Mesh>`。

**在 Spark 中：** `VulkanSceneOpaquePass`——`cubeIndexCount`、`planeFirstIndex` 绑定。

## 4. 实现走读

按顺序做。全书都在扩展同一套迷你引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章涉及的 Spark 文件

- `include/spark/engine/SceneRenderParams.hpp`
- `include/spark/engine/IEngineContext.hpp`
- `src/spark/render/core/VulkanRenderer.cpp`
- `include/spark/render/core/VulkanRenderer.hpp`

### 步骤 1——阅读 SceneDrawItem

```cpp
// include/spark/engine/SceneRenderParams.hpp (lines 170–218, abbreviated)
struct SceneDrawItem {
    SceneMeshSlot mesh = SceneMeshSlot::UnitCube;
    SceneSkyMode skyMode = SceneSkyMode::None;
    Matrix4 model = Matrix4::Identity;
    Vector3 albedo{1.0F, 1.0F, 1.0F};
    std::int32_t textureLayer = -1;
    // ... PBR, skinning, shadows — used in later parts
    float opacity = 1.0F;
};
```

**跟着做：** 在你的引擎里加一段注释，列出第 2 部分至少需要的字段：网格标识、模型矩阵、颜色。

### 步骤 2——阅读 SceneRenderParams 核心字段

```cpp
// include/spark/engine/SceneRenderParams.hpp (lines 299–315)
struct SceneRenderParams {
    static constexpr std::uint32_t MaxSceneTextures = 16;

    Matrix4 viewProjection{};
    Array<SceneDrawItem> draws;
    Array<SceneDrawItem> transparentDraws;
    Array<SharedPtr<Texture2D>> sceneTextures;
    Vector3 lightDirectionWorld{0.35F, 0.92F, 0.18F};
    Vector3 cameraPositionWorld{};
    Vector3 lightColor{1.0F, 0.97F, 0.9F};
    float lightIntensity = 0.92F;
    Vector3 ambientColor{0.05F, 0.055F, 0.07F};
    // ...
};
```

### 步骤 3——从游戏代码追踪 SetSceneRenderParams

演示程序走外观层：

```cpp
// Typical demo OnRender pattern
SceneRenderParams params{};
params.viewProjection = ...;
params.draws.PushBack(item);
context.SetSceneRenderParams(params);
```

`IEngineContext::SetSceneRenderParams` 转发到 `IFramePresenter`——游戏从不包含 `VulkanRenderer.hpp`。

### 步骤 4——看渲染器如何存放

```cpp
// src/spark/render/core/VulkanRenderer.cpp
void VulkanRenderer::SetSceneRenderParams(const SceneRenderParams& params) {
    pendingScene = params;
    sceneParamsValid = true;
    resolvedLighting = SceneLightingResolver::Resolve(pendingScene);
}
```

`sceneParamsValid` 控制是否绘制——参数为空或未设置时，网格通道会安全跳过。

### 步骤 5——手工组装一份最小快照

在演示的 `OnRender` 里，先不用 ECS 辅助函数：

```cpp
SceneRenderParams params{};
params.viewProjection = Matrix4::PerspectiveVulkan(60.0f, aspect, 0.1f, 100.0f)
                      * Matrix4::LookAt(eye, target, up);
params.cameraPositionWorld = eye;

SceneDrawItem cube{};
cube.mesh = SceneMeshSlot::UnitCube;
cube.model = Matrix4::Translation(0, 0.5f, 0);
cube.albedo = Vector3{1, 0.2f, 0.2f};
params.draws.PushBack(cube);

context.SetSceneRenderParams(params);
```

管线和缓冲还没完成之前你看不到立方体——但数据路径已经对了。

## 5. 与引擎其余部分的关系

**第 2** 章建立清屏并画进 HDR 目标的渲染通道。**第 5** 章上传槽位引用的网格数据。**第 10** 章用 ECS 的 `SceneSubmit` 取代手工填写的参数。

第 1 部分的箭头现在有了具体类型：

```text
OnRender → SceneRenderParams → SetSceneRenderParams → RecordSceneCommandBuffer
```

## 6. 陷阱与调试

- **把 `VkBuffer` 放进 SceneDrawItem**——破坏分层；改用网格槽位或不透明的资源标识。
- **提交之后还改 `draws`**——和 GPU 竞态；每帧重建参数，或对快照做双缓冲。
- **忘了 `viewProjection`**——几何画出来了，却在裁剪空间之外，屏幕是黑的。
- **`textureLayer` 没有对应的 sceneTextures 项**——第 4 部分会出现校验错误或乱采样。

## 7. 练习

1. 列出 `SceneRenderParams` 里第 2 部分会用到的十个字段，以及可以拖到第 4 部分再看的字段。
2. 画一张图：演示的 `OnRender` → `pendingScene` → 不透明通道循环。
3. 为什么绘制项上可以有 `SharedPtr<Mesh>`，却不能有 `VkBuffer`？
4. 估算拷贝 200 个 `SceneDrawItem` 的 `sizeof` 开销——这份拷贝还合理吗？

## 小结

`SceneRenderParams` 就是渲染快照：视图/投影、绘制列表、灯光和纹理下标，全是普通数据。Spark 每帧把它拷进渲染器，让 Vulkan 留在游戏头文件之外。第 2 部分后面每一章，都是把这份快照变成像素的一步。

---

下一章：[渲染通道与帧缓冲](02-render-passes-chi.md)。
