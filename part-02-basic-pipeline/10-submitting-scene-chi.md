# 从代码提交场景

> **跟着做的里程碑：** 你能手工填写 `SceneRenderParams`，或通过 `world.Rendering().SubmitLit` 填写，并在 Spark 演示里看到受光的三维场景。

**Spark API 说明（主分支）：** 正式演示使用 **`world.Rendering().SubmitLit`** 和 **`LitSceneSubmitOptions`**，而不是更早的自由函数 `FillStandardLitSceneFromWorld`。本章讲快照契约；[第 11 章](11-world-rendering-lit-submit-chi.md) 记录当前推荐的 API。遗留辅助函数仍委托给同一条 `LitSceneSubmitter` 管线。

**你将学会：**

- 不用 ECS，手工用 `SceneRenderParams` 提交绘制。
- 认识遍历 `GameWorld` 的 `SceneSubmit` 辅助函数，那是正式路径。
- 把 `OnRender` 端到端接到第 2 部分的整条管线。

## 1. 要解决的问题

第 8 章手工写了地板和立方体。真实演示有**几十个实体**，带着网格、材质和相机。每个演示复制那套逻辑维护不了。

Spark 把 ECS 到快照的翻译集中在 **`LitSceneSubmitter`**，经 **`world.Rendering().SubmitLit`** / **`FillLit`** 到达（见第 11 章）。旧名字 `FillStandardLitSceneFromWorld` 和 `SceneSubmit::*` 是同一份代码的兼容包装。本章用两条路径收束第 2 部分：

1. **手工**——学会数据契约
2. **提交辅助函数**——Spark 演示如何扩展

无论哪条，最后一行都是在 `PresentFrame` 之前调用 `context.SetSceneRenderParams(params)`。

### 你的第一帧端到端（入门清单）

第 2 部分结束时，CPU 上完整的一帧是这样的：

```text
1. Engine::Run wakes up for frame N
2. game->OnUpdate(dt)           — move the camera, animate objects
3. game->OnRender(frame, ctx):
     a. Build SceneRenderParams params
     b. params.camera = ...      — view + projection matrices
     c. world.Rendering().SubmitLit(ctx, viewProj, cameraPos, opts)
        OR FillLit / legacy FillStandardLitSceneFromWorld
        OR manually push SceneDrawItem entries
     d. ctx.SetSceneRenderParams(params)
4. renderer->PresentFrame()
     a. DrawFrame → RecordSceneCommandBuffer
     b. sceneOpaquePass draws each item in params.draws
     c. tonemap + present
5. Monitor shows frame N
```

屏幕是黑的时候，问**哪一步坏了**：

| 症状 | 可能坏掉的步骤 |
|---------|-------------------|
| 游戏在跑，屏幕是黑的 | 3c 的 `params.draws` 为空，或 4b 的管线/渲染通道 |
| 只有灰色清除色 | 4b 渲染通道清了屏，但没有录制绘制 |
| 几何位置不对 | 3b 相机矩阵 |
| 白色无贴图网格 | 材质/提交层（第 4 / 第 7 部分） |
| 提交时校验错误 | 第 1 部分同步或第 2 部分管线 |

### SceneDrawItem：渲染的最小单位

GPU 画的每一件东西都是一个**绘制项**。最少要带：

| 字段 | 用途 |
|-------|---------|
| `model` | 4×4 世界矩阵（物体 → 世界空间） |
| `mesh` / `customMesh` | 哪份几何（单位立方体槽位或 SharedPtr 网格） |
| `submeshIndex` | 多材质网格用哪段索引 |
| `albedo` | 没有纹理时的备用色调 |
| `textureLayer` | `sceneTextures` 数组下标（-1 表示没有） |
| `metallic`、`roughness` | 给片元着色器的 PBR 标量 |

```cpp
// Building one item by hand (learning exercise)
SceneDrawItem item{};
item.model = transform.ToMatrix4();
item.mesh = SceneMeshSlot::UnitCube;
item.albedo = {0.8f, 0.2f, 0.2f};
item.metallic = 0.0f;
item.roughness = 0.5f;
params.draws.PushBack(item);
```

正式代码不会手工组装几百个——`FillStandardLitSceneFromWorld` 从组件生成。先手工学会契约，再换成辅助函数。

## 1b. 概念深入——SceneSubmit 的 ECS 翻译

### 两条路径，一种结构类型

无论手工填还是经 ECS 辅助函数，Spark 演示都汇到 `SceneRenderParams`。渲染器分不出快照是哪条路径建的：

```text
Manual path:
  OnRender → build SceneDrawItem[] → SetSceneRenderParams

ECS path:
  OnRender → FillStandardLitSceneFromWorld(world, params)
          → SetSceneRenderParams
          (or SubmitStandardLitSceneFromWorld wraps both)
```

两者都以同一份 `VulkanRenderer::pendingScene` 拷贝结束，不透明通道循环也相同。

### SubmitStandardLitSceneFromWorld——先填再提交

这个便利包装分配参数，用相机和光照参数调用填充辅助函数，再转发给引擎上下文：

```cpp
// src/spark/scene/submit/SceneSubmit.cpp (lines 603–633)
void SubmitStandardLitSceneFromWorld(
        GameWorld& world,
        IEngineContext& context,
        const Matrix4& viewProjection,
        const Vector3& cameraPositionWorld,
        /* lighting, particles, time ... */) {
    SceneRenderParams params{};
    FillStandardLitSceneFromWorld(world, context, viewProjection, cameraPositionWorld,
            lightDirectionWorld, lightColor, lightIntensity, ambientColor,
            enableParticles, particleCameraRight, particleCameraUp,
            sceneTimeSeconds, params, spriteSortMode);
    context.SetSceneRenderParams(params);
}
```

带 `MainCamera` 的演示常常调用 `SubmitStandardLitSceneFromWorldWithCamera`，它在填充之前先从 ECS 推出视图/投影。

### PushRigidMeshDraws——从 MeshComponent 到 SceneDrawItem

对每个刚体网格实体，SceneSubmit 用世界矩阵建一个基础绘制项，多材质槽存在时再展开子网格：

```cpp
// src/spark/scene/submit/SceneSubmit.cpp (lines 77–98)
void PushRigidMeshDraws(
        Array<SceneDrawItem>& drawList,
        SceneDrawItem baseItem,
        const Mesh& mesh,
        const MaterialComponent* mat,
        const MultiMaterialComponent* multiMat,
        SceneRenderParams& params,
        const FindSceneTextureFn& findOrAddTexture) {
    const Array<MeshSubmesh>& submeshes = mesh.GetSubmeshes();
    if (submeshes.IsEmpty() || multiMat == nullptr) {
        SceneDrawItem item = baseItem;
        item.submeshIndex = kSceneDrawFullSubmesh;
        if (mat != nullptr) {
            ApplyMaterialComponentToSceneDrawItem(item, mat, &params);
            ApplyAlbedoTexture(item, mat->GetBaseColorTexture(), mat->GetTint(), findOrAddTexture);
        }
        drawList.PushBack(item);
        return;
    }
    // ... one SceneDrawItem per submesh with material slot ...
}
```

内置槽位（`UnitCube`、`GroundPlane`）从 `MeshComponent::slot` 设置 `baseItem.mesh`；自定义资源设 `mesh = Custom`，并带上 `customMesh` 共享指针。

### 划分与排序——不透明数组与透明数组

收集之后，SceneSubmit 按材质/状态做稳定排序，再按不透明度划分进 `draws` 和 `transparentDraws`：

```cpp
// src/spark/scene/submit/SceneSubmit.cpp (lines 466–467)
    SceneSubmitDetail::StableSortDrawItems(drawList);
    PartitionSortedDrawItemsIntoSceneParams(drawList, params, cameraPositionWorld);
```

透明项按到相机的距离从远到近排序——不透明通道只读 `params.draws`；透明恢复使用 `params.transparentDraws`。

### 完整的第 2 部分帧图（CPU + GPU）

```text
Engine::Run
  game->OnUpdate(dt)
  game->OnRender:
    FillStandardLitSceneFromWorld OR manual params
    context.SetSceneRenderParams(params)
  PresentFrame → DrawFrame
    WriteUniformBuffer(resolvedLighting from params)
    RecordSceneCommandBuffer
      sceneOpaquePass.Record(params.draws)
    tonemap → vkQueuePresentKHR
```

第 1 章的契约、第 2 到第 7 章的 Vulkan 对象，加上本章的 ECS 胶水——合在一起，在 SparkDemo 里产出一帧受光的三维画面。

## 2. 核心概念

### 手工提交与 ECS 驱动的提交

| 路径 | 何时用 |
|------|-------------|
| 手工 `SceneRenderParams` | 原型、单元测试、本书练习 |
| `FillStandardLitSceneFromWorld` | 带 `GameObject` + `MeshComponent` 的演示 |

两者产出同一种结构——渲染器分不出差别。

### SceneSubmit 的职责

`FillStandardLitSceneFromWorld`：

- 解析主相机 → `viewProjection`、`cameraPositionWorld`
- 遍历启用的 `MeshComponent` / `MaterialComponent` 对
- 用变换、反照率、纹理层填写 `SceneDrawItem`
- 收集灯光（来自参数或组件的方向光）
- 可选地用场景视锥剔除（第 12 部分预告）

它**不**调用 Vulkan——只填 CPU 数组。

### 纹理登记

绘制引用 `Texture2D` 时，提交把它追加进 `params.sceneTextures`（第 2 部分范围内最多 16 张）并赋 `textureLayer`。重复纹理共用同一个层下标。

### SubmitStandardLitSceneFromWorld 便利函数

给演示把填充和 `context.SetSceneRenderParams` 包成一次调用：

```cpp
SubmitStandardLitSceneFromWorld(world, context, ...);
```

可选标志（粒子、精灵排序模式）看 `SceneSubmit.hpp` 里的签名。

### 第 2 部分端到端流程

```text
Engine::Run
  → OnUpdate (gameplay)
  → OnRender
       → build SceneRenderParams (manual or SceneSubmit)
       → context.SetSceneRenderParams
  → PresentFrame
       → DrawFrame
            → WriteUniformBuffer
            → RecordSceneCommandBuffer
                 → sceneOpaquePass.Record
  → display
```

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 用在哪里。

### SceneSubmit 做成自由函数

**概念：** SceneSubmit 的职责

**决策：** 命名空间级函数，不是 `Scene` 上的方法

**原因：** 避免 `Scene` 依赖渲染器；编辑器和演示都能调用提交逻辑。

**在 Spark 中：** `include/spark/scene/SceneSubmit.hpp`。

### ApplyMaterialComponentToSceneDrawItem

**概念：** 纹理登记

**决策：** 共享辅助函数把材质字段拷进 `SceneDrawItem`

**原因：** ECS 遍历和编辑器预览都用同一套 MaterialComponent 映射——一张映射表。

**在 Spark 中：** `SceneSubmit.hpp` 里的 `ApplyMaterialComponentToSceneDrawItem`。

### 划分不透明与透明

**概念：** 手工提交与 ECS 提交

**决策：** `PartitionSortedDrawItemsIntoSceneParams` 在收集之后按不透明度拆分

**原因：** 不透明通道需要写深度；透明通道从远到近排序。

**在 Spark 中：** `SceneSubmit.hpp`。

### 相机来自世界

**概念：** FillStandardLitSceneFromWorld

**决策：** `TryFillSceneCameraFromWorld` 优先用启用的相机组件

**原因：** 演示不必手工算矩阵；投影规则一致。

**在 Spark 中：** `SceneSubmit.cpp` 加上 `CameraComponent`。

## 4. 实现走读

按顺序做。全书都在扩展同一套迷你引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章涉及的 Spark 文件

- `include/spark/scene/SceneSubmit.hpp`
- `src/spark/scene/SceneSubmit.cpp`
- `src/spark/demo/` — 任意三维演示的 `OnRender`
- `include/spark/engine/IEngineContext.hpp`

### 步骤 1——阅读 SceneSubmit API

```cpp
// include/spark/scene/SceneSubmit.hpp (abbreviated)
void FillStandardLitSceneFromWorld(
        GameWorld& world,
        IEngineContext& context,
        const Matrix4& viewProjection,
        const Vector3& cameraPositionWorld,
        const Vector3& lightDirectionWorld,
        const Vector3& lightColor,
        float lightIntensity,
        const Vector3& ambientColor,
        bool enableParticles,
        /* camera basis for particles */,
        float sceneTimeSeconds,
        SceneRenderParams& outParams,
        ...);

void SubmitStandardLitSceneFromWorld(/* similar args, calls SetSceneRenderParams */);
```

刚开始时忽略粒子和精灵参数——传 `false` 和默认值。

### 步骤 2——手工提交（复习第 8 章）

不带 ECS 的最小演示——第 8 章已经给过。在 RenderDoc 里核对：两次绘制，每帧一次 UBO 更新。

### 步骤 3——找一个演示的 OnRender

打开一个简单的三维演示（例如材质展示或迷宫）。模式是：

```cpp
void SomeDemo::OnRender(IRenderFrame&, IEngineContext& context) {
    SceneRenderParams params{};
    FillStandardLitSceneFromWorld(
            world,
            context,
            /* matrices from camera component */,
            lightDir, lightColor, lightIntensity, ambient,
            false, /* particles */
            ...);
    context.SetSceneRenderParams(params);
}
```

或者一行 `SubmitStandardLitSceneFromWorld`。

### 步骤 4——ECS 刚体网格汇入（内部）

在 `SceneSubmit.cpp` 里，视锥遍历调用类似 `RigidDrawableSubmitSink::OnDrawable` 的汇：

```cpp
        SceneDrawItem item{};
        item.mesh = SceneMeshSlot::Custom;  // or builtin if procedural
        item.model = worldM;
        ApplyMaterialComponentToSceneDrawItem(item, mat, &params);
        drawList.PushBack(item);
```

网格匹配单位立方体 / 平面原型时使用内置槽位。

### 步骤 5——第 2 部分完整清单

跑 SparkDemo 三维模式并核对：

- [ ] 窗口打开（第 1 部分）
- [ ] 没有校验错误（第 1–2 部分）
- [ ] 地板 + 物体可见（第 8 章及以后）
- [ ] 相机随输入移动（第 5 部分预告——可选）
- [ ] 每帧都调用了 `SetSceneRenderParams`

## 5. 与引擎其余部分的关系

**第 3 部分**在同一条提交路径上提高着色器质量。**第 7 部分**解释 SceneSubmit 读取的 ECS 组件。**第 10 部分**在场景录制之后加后处理通道——提交路径不变。

第 2 部分结束于：**快照进去，受光网格出来。**

## 6. 陷阱与调试

- **空世界**——没有网格组件；场景只清成背景。
- **相机被禁用**——矩阵是零；什么都看不见。
- **忘了 SetSceneRenderParams**——GPU 用的是过期的 pendingScene。
- **纹理太多**——超过 `MaxSceneTextures`；调试构建里断言或钳制。

## 7. 练习

1. 选一个 SparkDemo，从 `OnRender` 追踪到 `vkCmdDrawIndexed`。
2. 用手工参数替换 `FillStandardLitSceneFromWorld`，只画一个立方体——画面一样吗？
3. 列出 `SceneSubmit` 读取的五种组件类型（网格、材质……）。
4. 如果在 `OnUpdate` 而不是 `OnRender` 里调用 `SetSceneRenderParams`，会发生什么？

## 小结

第 2 部分走完从游戏代码到像素的路径：手工或经 **`world.Rendering().SubmitLit`**（第 11 章）构建 `SceneRenderParams`，使用 `FillLit` 时再经 `IEngineContext` 推进去，让 `VulkanRenderer` 在 HDR 通道里录制索引绘制。

---

下一章：[WorldRendering 与光照场景提交](11-world-rendering-lit-submit-chi.md)。
