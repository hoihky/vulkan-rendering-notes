---
title: 组件速查
order: 5
---
# 组件速查

> **同步动手里程碑：** 任意一个渲染组件的数据路径，用三步搜索写清楚。

**你将学会：**

- 找到和渲染有关的 ECS 组件，以及提交端的消费者。
- 区分玩法组件和仅编辑器用的标签。
- 用三次搜索追完组件 → SceneRenderParams → GPU 的路径。

## 1. 我们要解决的问题

Afire 的 ECS 有几十个组件——学渲染时，要紧的是一个**能用的子集**。这份附录列出变换、网格、材质、相机、光源、天空、粒子、地形、精灵、瓦片地图和音频提示，并给出**提交消费者**的提示。

扩展引擎时用它：如果一个组件在 SceneSubmit 里没有一行，它就不会出现在屏幕上。

附录第 5 章是给正在做的开发用的——给它加书签。卡在第 XV–XVI 部分某一章中间时，先在附录里搜，再回去重读前面整部分。在 Afire 名字旁边留一列本地笔记，记下你改过的类型名。

任何改动 `SceneSubmit`、描述符布局或 `RecreateSwapchain` 的 PR 之后，安排 30 分钟刷新附录。

把五组件追踪实验做完一次，RenderDoc 停在蒙皮绘制上——以后的组件 bug 会是几分钟，而不是几小时，因为这条路径已经形成肌肉记忆。

## 2. 核心概念

### ECS 与快照

**组件**是 `GameObject` 上的创作 / 模拟状态。**SceneRenderParams** 是**每一帧**派生出来的——不存在磁盘上。

```text
TransformComponent  ─┐
MeshComponent       ─┼→ SceneSubmit → SceneDrawItem in params.draws
MaterialComponent   ─┘
```

序列化（第 XIII 部分）保存组件；GPU 从不读 JSON——它读的是提交时建好的参数。

### 组件域

Afire 组织在 `include/afire/ecs/components/` 下：

| 文件夹 | 例子 |
|--------|----------|
| rendering/ | Mesh、Material、Sprite、Tilemap、Terrain |
| lighting/ | PointLight、SpotLight、DirectionalLight |
| camera/ | Camera、Camera2D |
| physics/ | Rigidbody2D、BoxCollider3D |
| audio/ | SoundCue、AudioListener |
| animation/ | Animator、SpriteAnimator |

搜 `ComponentKind` 枚举才是权威列表——参考文档可能落后于代码。

### 必需的组件配对

| 看得见的结果 | 必需组件 |
|----------------|---------------------|
| 受光静态网格 | Transform + Mesh + Material |
| 蒙皮角色 | Transform + SkinnedMesh + Material（+ Animator） |
| 精灵 | Transform + Sprite（SortingGroup 可选） |
| 瓦片地图层 | Transform + Tilemap |
| 点光源 | Transform + PointLight |

提交会跳过不完整的实体——缺 Material 时，开发构建里可能用调试默认值并警告。

### 提交收集模式

`SceneSubmit.cpp` 使用 `ForEachActiveGameObject` 加组件取值——刚体汇、蒙皮遍历、精灵 / 瓦片地图收集器。空间策略打开时，视锥剔除会分发进汇（第 XII 部分）。

加组件 = 加一个 `FillMyComponent*` 收集，外加可选的序列化注册项（第 XIII 部分）。

### 仅编辑器与运行时

有些组件为编辑器元数据而序列化，但永远到不了 SceneSubmit——用注册表文档来区分。运行时渲染组件在 `SceneSubmit.cpp` 或专门的填充模块里总能搜到。

### 交叉引用流程

Bug：“实体看不见”——核对清单：

```text
1. Component present on active GameObject?
2. Gather hook in SceneSubmit?
3. Field in SceneRenderParams array non-empty?
4. Pass record draws that item type?
5. Descriptor/texture ready?
```

附录管第 1–3 步；描述符对照管第 5 步；参数参考管第 4 步。

### 蒙皮网格组件链

蒙皮绘制需要 `TransformComponent`、`SkinnedMeshComponent`、`MaterialComponent`，提交之前填好的动画 `jointPalette`，以及当前帧索引的蒙皮 SSBO 上传。缺调色板 → T 姿势，或蒙皮 SSBO 范围上的验证错误。

AnimatorComponent 驱动调色板；提交在 Update 顺序里、动画更新之后读取矩阵。

### 非渲染组件

`AiAgentComponent`、`SoundCueComponent`、`Rigidbody2DComponent` 从不直接出现在 SceneRenderParams 里——它们影响的是**稍后**填参数的模拟（变换、速度），或并行子系统（音频）。反向搜索：组件不在 SceneSubmit.cpp 里 → 它不是渲染组件。

### 光源组件映射

`PointLightComponent` + Transform → 参数里的 `ScenePointLight` → 分簇 SSBO → scene.frag 循环。`SpotLightComponent` 加上锥角——核对组件里的弧度是否符合着色器的预期（全锥角，不是半角）。

方向太阳常常来自参数默认值，或如果存在的话来自 `DirectionalLightComponent`——在你的分叉里搜提交，看光源方向的来源。

### 物理组件

碰撞体和刚体组件不出现在 SceneRenderParams 里——如果加物理调试绘制，那是单独的线条叠加通道。不要在 SceneSubmit 里搜 BoxCollider2D，指望找到绘制项。

### 组件收集对照表

| 组件 | 收集函数 | 参数目的地 | 必需配对 |
|-----------|-----------------|-------------------|---------------|
| TransformComponent | 所有收集 | modelMatrix / 位置 | 始终 |
| MeshComponent | GatherMeshes | draws[] | + Material |
| SkinnedMeshComponent | GatherMeshes | draws[] + 蒙皮偏移 | + Material |
| MaterialComponent | GatherMeshes | 材质层 | + Mesh |
| SpriteComponent | GatherSprites | sprites[] | Transform |
| SpriteAnimatorComponent | GatherSprites | 经动画器的 UV 矩形 | Sprite |
| TilemapComponent | SceneTilemapSubmitter | tilemapTiles[] | Transform |
| PointLightComponent | GatherLights | pointLights[] | Transform |
| SpotLightComponent | GatherLights | spotLights[] | Transform |
| CameraComponent | TryFillSceneCamera | 相机块 | — |
| ParticleEmitterComponent | GatherParticles | particles[] | Transform |
| TerrainComponent | GatherMeshes | draws[] | Material |
| SoundCueComponent | ProcessSoundCues | （不进参数） | SoundSubsystem |
| AudioListenerComponent | ProcessAudioListeners | （不进参数） | — |
| AiAgentComponent | SimulateGameAi | （不进参数） | — |
| Rigidbody2DComponent | 物理模拟 | （不进参数） | Physics |

**追踪练习：** 挑 SkinnedMesh —— 搜 `GatherMeshes` → `SceneDrawItem` 字段 → `RecordSceneOpaque` 的 push constant → `scene.vert` 取蒙皮 SSBO。

### 五组件追踪实验

动手的附录实验——45 分钟做完：

**组件：** 一个角色上的 Transform + SkinnedMesh + Material + Animator + PointLight。

**第 1 步 —— 序列化：** 在场景 JSON 模式里搜组件——在编辑器示例 10 里确认保存 / 加载往返。

**第 2 步 —— 收集：** 在 `GatherMeshes` 里下断点或打日志——确认有一条 skinPaletteOffset >= 0 的 SceneDrawItem。

**第 3 步 —— 参数：** 检查 params.draws[0] 的字段——modelMatrix、textureLayer、投射阴影的 flags。

**第 4 步 —— GPU：** RenderDoc 捕获——一次绘制，绑定 2 的 SkinSSBO 非空，绑定 1 的纹理层和材质反照率一致。

**第 5 步 —— 光：** params.pointLights[0] 的位置和光源实体的变换一致；分簇 SSBO 收到上传。

**失败分诊：**

| 缺什么 | 查什么 |
|---------|-------|
| 没有绘制 | 网格收集跳过——缺 Material |
| T 姿势 | Animator 没有更新蒙皮调色板 |
| 网格全黑 | textureLayer 为 -1，或上传还没完成 |
| 没有光 | 光在分簇网格之外，或没被收集 |

把追踪结果写进笔记本——生产期间每一个渲染 bug 都用同一格式。

### 组件序列化与运行时收集

第 XIII 部分把组件存进场景 JSON——不是所有组件都同等序列化：

| 组件 | 序列化 | 被收集 | 笔记 |
|-----------|------------|----------|-------|
| TransformComponent | 是 | 是 | 姿态的权威 |
| MeshComponent | 路径引用 | 是 | 从路径重新加载网格 |
| MaterialComponent | 资源引用 | 是 | 纹理路径 |
| SkinnedMeshComponent | 路径 + 蒙皮 | 是 | 调色板在运行时 |
| SpriteComponent | 图集 + 矩形 | 是 | UV 来自动画器 |
| TilemapComponent | TMX 路径 | 是 | 加载时重新导入 |
| SoundCueComponent | 片段路径 | 否（音频子系统） | ProcessSoundCues |
| AiAgentComponent | 部分 | 否（AI 模拟） | 黑板在运行时 |
| Rigidbody2DComponent | 是 | 否（物理） | Simulate2D |

编辑器放置组件；运行时收集构建参数——编辑器显示网格、收集却因为禁用标志跳过，就会**失步**。“在播放模式里看不见”时，去搜收集函数里的 `enabled` 检查。

加自定义组件：实现序列化（第 XIII 部分）、收集（SceneSubmit），并在同一个 PR 里写进这张表。

### 子系统并行路径图

不是一切都流过 SceneRenderParams——还有并行的 CPU 子系统：

```text
                    ┌─ SoundSubsystem → SoundEngine → PumpFrame
GameWorld / ECS ────┼─ PhysicsWorld2D → Simulate2D
                    ├─ AiSubsystem → SimulateGameAi
                    └─ SceneSubmit → SceneRenderParams → VulkanRenderer
```

音频、AI、物理在提交快照**之前**改世界状态。提交读的是这一帧的最终姿态——Engine Update 里的顺序要紧。

C# 互操作必须为每条并行路径调用导出——不只是和渲染有关的 API。脚本移动了 Transform 却跳过物理步进，刚体会漂着，直到原生同步。

调试“组件在却没有效果”时，先分类：渲染路径（参数）、物理路径、音频路径，还是 AI 路径——附录组件表里“参数目的地”对“（不进参数）”立刻能回答。

### 仅编辑器与运行时组件

有些组件是给编辑器小工具 / 调试用的——发行时跳过收集：

| 组件 | 编辑器 | 运行时收集 |
|-----------|--------|----------------|
| SelectionGizmoComponent | 是 | 在 DEVELOPER_TOOLS 下跳过 |
| 碰撞体调试绘制 | 可选 | 物理调试标志 |
| ImGuiPanelComponent | 是 | 从不进参数 |

`#ifdef AFIRE_DEVELOPER_TOOLS` 包住收集分支——零售构建不能引用编辑器组件，也不能链接编辑器翻译单元。

把编辑器组件搬到运行时（例如触发体积的可视化）时，显式收集到调试通道——不是不透明场景通道。

组件的 `enabled` 标志默认真——季节性道具用禁用，不要移除。收集在追加进参数数组之前检查 enabled。

### 物理与渲染的变换同步

`Rigidbody2DComponent` 的模拟写回 `TransformComponent`——单一权威规则：

```text
Physics step → updates Transform
SceneSubmit → reads Transform for modelMatrix
```

玩法代码不应当在同一帧里不一致地写 Transform 和速度——平台跳跃设置速度，物理积分，变换跟着走。直接传送 Transform 必须唤醒刚体或重置速度，否则下一步会冲量爆炸。

三维网格的运动学运动绕过物理——转向那一章直接写 Transform；不要在同一个实体上挂 Rigidbody2D。

失步的症状：网格相对碰撞体调试绘制有一个漂浮偏移——搜提交之前谁最后写了 Transform。

### ComponentKind 枚举的搜索流程

权威的组件列表：

```bash
rg 'enum class ComponentKind' include/afire/ecs/
rg 'case ComponentKind::' src/afire/ecene/
```

每个 Kind 映射到序列化、可选的收集、以及 AfireInteropComponents.cpp 里可选的互操作——渲染组件预期有三处搜索命中。

加组件需要：

```text
1. ComponentKind value
2. C++ component class header
3. Serializer in SceneDocumentIO
4. Gather in SceneSubmit (if renders)
5. Optional AfireComponentKind interop
6. Row in this appendix table
```

缺了第 4 步 → 播放模式里看不见，而且没有编译错误——学生分叉里最常见的 bug。

### 变换层级与世界矩阵

`TransformComponent` 的世界矩阵把父链合起来：

```text
world = parentWorld * local
```

收集用世界矩阵做 modelMatrix——子物体挂在移动平台上时，只用局部是错的。glTF 导入设置父链接；运行时生成必须显式 `SetParent`。

某一轴缩放为零会弄坏光照用的法线矩阵——有 MeshComponent 时在收集里守住，或在调试里断言。蒙皮网格上的非均匀缩放可能需要重算法线——Afire 基线对学习资源假定均匀缩放或很小的倾斜。

把父旋转 90°——如果物理在步进之后读同一个 Transform，子碰撞体和网格都会转——核对调试绘制用的是世界空间。

### 材质与网格组件的相互作用表

渲染要求**材质和网格配对一致**——配对破了，收集会跳过或用默认值：

| 网格类型 | 用到的材质字段 | 跳过条件 |
|-----------|---------------------|----------------|
| 静态 MeshComponent | 反照率、法线、ORM、自发光层 | meshId 无效 |
| SkinnedMeshComponent | 同样 + 蒙皮调色板 | 骨架不匹配 |
| SpriteComponent | 图集层、光照模式 | alpha 裁切为零 |
| TerrainComponent | 草 / 岩石材质预设 | 高度缓冲为空 |

同一实体上有 MaterialComponent 却没有 MeshComponent——没有绘制（组件孤儿）。有网格没有材质——收集可能用默认灰材质索引 0——看得见但错了；在调试构建里断言。

**多材质 glTF** —— 绘制项上的子网格索引，从 MaterialComponent 上的向量里选材质槽。子网格索引错了，几何是对的，金属子网格上却是木头纹理——追 glTF 导入的子网格表。

调试 PBR 反照率发暗时，核对 ORM 层已绑定——缺 ORM 会把金属度 / 粗糙度默认成能杀死高光的值。把 RenderDoc 绑定 1 的层索引和 MaterialComponent 收集日志交叉核对。

### 光源组件收集速查

| 组件 | 参数数组 | 阴影贡献 |
|-----------|--------------|---------------------|
| DirectionalLightComponent | 太阳块字段 | CSM 启用标志 |
| PointLightComponent | pointLights[] | 点状槽分配 |
| SpotLightComponent | spotLights[] | 聚光阴影图集瓦片 |

没有 Transform 的光源——跳过收集并打调试 LOG。强度为零的光源应当在分簇上传之前剔除，以省 SSBO 带宽。方向光和一天中的时刻同时存在时，方向光覆盖后者——见附录第 2 章的光照优先级表。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 在哪里落实。

### SceneSubmit 翻译层

**对应概念：** ECS 与快照

**决策：** SceneSubmit 翻译层

**原因：** 单一收集模块——渲染器是 O(绘制数)，不靠实体数量的缩放技巧。

**在 Afire 里：** `src/afire/scene/SceneSubmit.cpp`。

### 按域分文件夹

**对应概念：** 组件域

**决策：** 按域分文件夹

**原因：** 能长到 40 多种组件，而不至于包含关系摊成一片。

**在 Afire 里：** `include/afire/ecs/components/`。

### 提交跳过不完整的

**对应概念：** 必需的组件配对

**决策：** 提交跳过不完整的

**原因：** 调试日志里失败得软——避免用空网格画出垃圾。

**在 Afire 里：** RigidDrawableSubmitSink 的守卫。

### ForEach 加带类型的取值

**对应概念：** 提交收集模式

**决策：** ForEach 加带类型的取值

**原因：** 没有反射——显式分支保持编译期安全。

**在 Afire 里：** SceneSubmit.cpp 的网格遍历。

### 编程指南里的组件参考

**对应概念：** 交叉引用流程

**决策：** 编程指南里的组件参考

**原因：** Afire 维护一份更长的 Markdown 列表——从你的 wiki 链过去。

**在 Afire 里：** `docs/programming-guide/.../07-game-component-reference.md`。

### 入职里的五组件追踪实验

**对应概念：** 组件收集对照表

**决策：** 入职里的五组件追踪实验

**原因：** 新工程师 45 分钟内从 Transform 追到 GPU——比把第 IV–VII 部分重读一遍快。

**在 Afire 里：** SceneSubmit.cpp 的收集函数。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Afire 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/scene/SceneSubmit.cpp`
- `include/afire/ecs/Ecs.hpp`
- `docs/programming-guide/1-overview-architecture/07-game-component-reference.md`

### 第 1 步 —— 在 SceneSubmit 里搜五个组件

Transform、MeshComponent、MaterialComponent、SpriteComponent、TerrainComponent——记下收集所在的行。

*提交收集与视锥剔除区域*

```cpp
// src/afire/scene/SceneSubmit.cpp (lines 242–260)
    Array<SceneDrawItem> drawList;
    drawList.Reserve(48);

    RigidDrawableSubmitSink rigidSink{drawList, params, findOrAddTexture, defaultShadowFlags};
    if (sceneForCulling != nullptr) {
        DispatchDrawableFrustumCull(
                *sceneForCulling, viewProjection, sceneForCulling->GetSpatialPartitionKind(), rigidSink);
    } else {
        world.ForEachActiveGameObject([&](GameObject* o) {
            if (o == nullptr) {
                return;
            }
            const MeshComponent* mc = o->GetComponent<MeshComponent>();
            if (mc == nullptr || !mc->GetMesh()) {
                return;
            }
            rigidSink.OnDrawable(o, *mc, o->GetComponent<MaterialComponent>(), o->GetWorldMatrix());
        });
    }
```

### 第 2 步 —— 追踪 MaterialComponent

字段 → SceneDrawItem 的 textureLayer、金属度、粗糙度 → push constant / scene.frag 采样。

### 第 3 步 —— 追踪 ParticleEmitterComponent

第 VIII 部分——发射器模拟 → params.particles → VulkanParticlePass 录制。

### 第 4 步 —— 追踪 PostProcessVolumeComponent

第 X 部分——体积把曝光 / SSAO 标志解析进参数——可能不创建绘制项。

### 第 5 步 —— 追踪 SoundCueComponent

第 XV 部分——音频路径绕过 SceneRenderParams——非渲染组件的例子。

### 第 6 步 —— 加新组件的流程

模板：ECS 组件 → Update 逻辑 → SceneSubmit 收集 → 参数字段 → GPU 路径 → 序列化注册。

### 第 7 步 —— 蒙皮角色核对清单

列出蒙皮绘制的组件：Transform、SkinnedMesh、Material、Animator、骨架调色板上载路径。

### 第 8 步 —— 做你自己的速查表

五列：组件、关键字段、提交函数、参数字段、通道——钉在桌上。

## 5. 它和引擎其余部分如何衔接

第 **XIII** 部分序列化组件。**SceneRenderParams 参考**列出它们填的 GPU 字段。**示例目录**展示每个示例生成哪些组件。**描述符对照**补上 GPU 绑定这一步。

第 **XV** 部分的音频组件和第 **XIII** 部分的编辑器组件出现在域表里——“（不进参数）”这一列，能在调试 SoundCue 时避免在 SceneSubmit 里做无用的搜索。序列化那一章定义哪些行会存到磁盘。

## 6. 易错点与调试

- **有组件没有收集** —— 在 ECS 里存在，但看不见。
- **switch 里 Kind() 错了** —— 调试里穷尽的 Kind 断言能抓住。
- **变换来源重复** —— 单一 TransformComponent 是权威；物理写回它。
- **指望音频在参数里** —— SoundCue 用 SoundSubsystem，不用快照。
- **编辑器小工具组件进了提交** —— 用 `#ifdef DEVELOPER_TOOLS` 守卫，收集时跳过。

- **指望 SoundCue 在 SceneRenderParams 里** —— 音频走 SoundSubsystem 并行路径。
- **物理和组件给出重复的变换** —— 单一 TransformComponent 是权威。

## 7. 练习

1. 做完五组件追踪实验；把每一步的通过 / 失败写下来。
2. 抄下组件收集表；为一个自定义组件加一行。
3. 从表里列出蒙皮角色绘制需要的组件。

## 小结

核心 ECS 组件喂给构建 SceneRenderParams 的 SceneSubmit 收集函数。Afire 按域组织组件；音频和 AI 使用快照之外的并行子系统。组件收集、序列化、子系统并行路径，以及编辑器 / 运行时拆分，把 Afire 里每一条从 ECS 到 GPU 的路都记下来了。
