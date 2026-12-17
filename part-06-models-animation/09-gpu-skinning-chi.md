# GPU 蒙皮

> **跟着做的里程碑：** 动画中的蒙皮角色在前向通道里变形正确，并投下蒙皮阴影。

**本章你会学会：**

- 用关节调色板 SSBO 说明 GPU 上的线性混合蒙皮（LBS）。
- 从 `AnimatorComponent` 经提交追到 `vkCmdDrawIndexed`，看清 `jointPalette` 的去向。
- 把打包的关节顶点属性和 `SkinnedMesh`、`VulkanSceneVertexLayout` 对上。
- 在 RenderDoc 里区分绑定姿势剪影和动画后的剪影。

## 1. 我们要解决的问题

蒙皮网格有成千上万个顶点，每个顶点最多受四根骨骼影响。如果每帧在 CPU 上更新每个顶点——用混合后的骨骼矩阵去乘绑定空间位置——主角角色到不了 60 FPS。

**GPU 蒙皮** 把这件事交给顶点着色器：每次绘制上传每个关节一张矩阵，让 GPU 并行地按顶点混合。Spark 在 `scene.vert` 里用 **线性混合蒙皮**（LBS）：

- 顶点缓冲里的关节索引和权重（来自 `VulkanCustomMeshPool`）
- SSBO 绑定 2 里的关节矩阵（`SkinSSBO`）
- `push.useSkinning` 和 `push.jointCount` 用来分支刚性和蒙皮路径

这一章把第六部分的动画（`jointPalette`）接到第三部分的着色器（`scene.vert`），以及 `VulkanSceneOpaquePass` 里的不透明通道上传。

### 给初学者的 GPU 蒙皮

**CPU 蒙皮**（慢）：对每个顶点混合 4 张骨骼矩阵，写出新位置。每个角色每帧是百万次运算。

**GPU 蒙皮**（Spark）：每次绘制上传最多 **128** 张关节矩阵；**顶点着色器** 并行地按顶点混合：

```glsl
// Simplified LBS in scene.vert
vec4 skinnedPos = vec4(0);
for (int i = 0; i < 4; ++i)
  skinnedPos += jointPalette[joints[i]] * vec4(position, 1.0) * weights[i];
gl_Position = ubo.viewProj * model * skinnedPos;
```

**数据路径：**

```text
AnimatorComponent.jointPalette (CPU)
  → SceneSubmit copies to draw item
  → VulkanSceneOpaquePass uploads SSBO binding 2
  → scene.vert reads jointPalette
```

**调试剪影：**

| 看起来 | 含义 |
|------|---------|
| T 姿势，外形正确 | 绑定姿势，蒙皮关掉，或调色板是单位矩阵 |
| 炸成意大利面 | 权重或逆绑定错了 |
| 在地板上滑，腿僵硬 | 动画没在更新，或片段不对 |
| 动作正确 | 整条路径通了 |

**阴影：** 蒙皮角色在 `shadow_depth.vert` 里用同一份调色板，阴影才和变形后的网格重合。

## 1b. 概念深挖 — Spark 里完整的 GPU 蒙皮路径

### 为什么关节在顶点缓冲里按 float 打包

有些平台（尤其是 MoltenVK）对整数顶点属性格式很挑剔。Spark 在 `SkinnedMesh::Vertex` 里把关节索引存成 `uint32`，交错进 GPU 池时再 **按位转成 float**：

```cpp
// src/spark/render/gpu/VulkanGpuMeshInterleaved.cpp
interleaved.PushBack(std::bit_cast<float>(v.joints[0]));
// ...
interleaved.PushBack(v.weights[0]);
```

顶点着色器用 `floatBitsToUint` 转回来：

```glsl
// shaders/scene.vert (lines 38–42)
uvec4 inJoints = uvec4(
        floatBitsToUint(inJointsPacked.x),
        floatBitsToUint(inJointsPacked.y),
        floatBitsToUint(inJointsPacked.z),
        floatBitsToUint(inJointsPacked.w));
```

### scene.vert 里完整的蒙皮分支

Spark 用同一个顶点着色器画刚性和蒙皮，`push.useSkinning` 选择路径：

```glsl
// shaders/scene.vert (lines 44–78)
    if (push.useSkinning != 0) {
        vec4 sp = vec4(0.0);
        mat3 acc = mat3(0.0);
        for (int k = 0; k < 4; k++) {
            float w = inWeights[k];
            if (w <= 0.0) continue;
            uint ji = inJoints[k];
            if (int(ji) >= push.jointCount) continue;
            mat4 BM = skin.bones[ji];
            sp += w * BM * vec4(inPosition, 1.0);
            acc += w * mat3(BM);
        }
        vec3 nLin = acc * inNormal;
        worldNrm = length(nLin) > 1e-5 ? normalize(nLin) : normalize(inNormal);
        // ... tangent skinning ...
        vec4 wp = push.model * vec4(sp.xyz, 1.0);
        worldPos = wp.xyz;
        // ... normal matrix from push.model ...
    } else {
        vec4 wp = push.model * vec4(inPosition, 1.0);
        // ... rigid path ...
    }
```

**顺序很重要：** 蒙皮矩阵 `BM` 变换绑定空间位置；`push.model` 在蒙皮 **之后** 施加实体的世界变换。

### VulkanSceneOpaquePass 里每次绘制上传 SSBO

蒙皮 SSBO **按帧槽**，每次蒙皮绘制都会覆盖（顺序绘制，不是实例化调色板）：

```cpp
// src/spark/render/scene/VulkanSceneOpaquePass.cpp (concept)
if (!d.jointPalette.IsEmpty() && d.skinnedMesh) {
    const std::uint32_t jc = static_cast<std::uint32_t>(d.jointPalette.GetSize());
    push.useSkinning = 1;
    push.jointCount = static_cast<std::int32_t>(jc);
    std::memcpy(skinSsboMapped[frameIndex], d.jointPalette.GetData(),
                jc * sizeof(Matrix4));
}
```

### SSBO 尺寸

```cpp
// include/spark/render/scene/VulkanSceneDescriptors.hpp
static constexpr std::uint32_t kMaxSkinJoints = 128;
static constexpr VkDeviceSize kSkinSsboBytes = 8192;  // 128 × 64 bytes per mat4
```

## 2. 核心概念

### 线性混合蒙皮的数学

顶点位置 **p** 在绑定姿势里，骨骼下标 **jᵢ**，权重 **wᵢ**（Σwᵢ = 1）：

```text
p' = Σ wᵢ · M[jᵢ] · p
```

| 符号 | 含义 |
|--------|---------|
| **p** | 网格绑定空间里的位置 |
| **M[j]** | 关节 j 的蒙皮矩阵（调色板一项） |
| **p'** | 绑定空间里蒙皮后的位置，还没乘 `push.model` |

法线和切线用混合骨骼矩阵的 **线性 3×3 部分**，再做模型的逆转置。这比每根骨骼做完整逆转置便宜。

### CPU 上的蒙皮矩阵

`Skeleton::BuildPaletteFromPose` 填的是：

```text
palette[j] = jointGlobalPrefix[j] * worldJoint[j] * inverseBind[j]
```

`SceneSubmit` 调用 `anim->ComputeJointPalette`，结果进 `SceneDrawItem.jointPalette`。这个数组 **不在** 自定义网格池里。它每帧都变，顶点属性（关节索引 / 权重）则保持静态。

### 每次蒙皮绘制的数据流

```text
AnimatorComponent::ComputeJointPalette
    → SceneDrawItem.jointPalette (CPU, per draw)
        → memcpy → Skin SSBO (GPU, binding 2, per draw)
            → scene.vert reads skin.bones[ji]
                → worldPos → ubo.viewProj → clip
```

刚性绘制：`useSkinning = 0`，不用 SSBO，位置只用 `push.model`。

### 单一着色器分支

Spark **不** 为蒙皮另编译一条管线。一对 `scene.vert` / `scene.frag` 同时服务刚性道具和角色：

```glsl
if (push.useSkinning != 0) {
    // 4-bone accumulation loop
} else {
    // standard model * attribute
}
```

`VulkanCustomMeshPool` 总是打包关节 / 权重槽。刚性网格在骨骼 0 上得到零权重。

### 蒙皮 SSBO 布局

```glsl
layout(std430, set = 0, binding = 2) readonly buffer SkinSSBO {
    mat4 bones[];
} skin;
```

C++ 分配：

```cpp
static constexpr std::uint32_t kMaxSkinJoints = 128;
static constexpr VkDeviceSize kSkinSsboBytes = 8192;  // 128 × 64 bytes
```

每个飞行中的帧有一块映射的 SSBO；**每次蒙皮绘制** 在 `vkCmdDrawIndexed` 之前覆盖这块缓冲（不会跨绘制保持）。

### 打包的关节索引（MoltenVK）

```glsl
layout(location = 4) in vec4 inJointsPacked;  // float bits → uint
uvec4 inJoints = uvec4(
    floatBitsToUint(inJointsPacked.x), ...);
```

整数顶点属性在某些 Apple / MoltenVK 路径上读取有问题。Spark 在交错缓冲里把索引存成 float 的位模式。

### 阴影通道要对齐

`shadow_depth.vert` 包含同一份 `SkinSSBO` 和蒙皮循环，级联阴影才能跟上变形后的剪影。阴影通道跳过 GPU 蒙皮，就会得到 **绑定姿势的阴影**，走路角色上一眼就能看出来。

### jointCount 守卫

着色器跳过 `ji >= push.jointCount` 的影响。CPU 必须把 `jointCount` 设成调色板大小，并至少上传那么多矩阵。对不上的话，肢体冻住，或变形变成垃圾。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Spark 落在哪里。

### 每个顶点四个影响

**概念：** 线性混合蒙皮

**决策：** 顶点着色器里固定循环 `k = 0..3`

**原因：** 对齐 glTF 的 `JOINTS_0` / `WEIGHTS_0` vec4；实时渲染的行业标准。

**在 Spark 中：** `scene.vert` 蒙皮循环。

### 每次绘制 memcpy SSBO

**概念：** 数据流

**决策：** 每次蒙皮绘制覆盖蒙皮 SSBO，不是每帧只写一次

**原因：** 多个蒙皮角色可能在同一帧槽里顺序共享；没有按绘制的偏移时，后一次绘制会赢（简单，示例规模够用）。

**在 Spark 中：** `VulkanSceneOpaquePass.cpp` 第 127–138 行。

### 不用对偶四元数蒙皮

**概念：** LBS 的局限

**决策：** 只用矩阵 LBS

**原因：** 着色器更简单；极端权重下的糖果纸伪影在教学范围内可以接受。

**在 Spark 中：** 设计注释里写了以后的质量升级路径。

### 共享的 20 个 float 顶点布局

**概念：** 打包的关节索引

**决策：** 刚性和蒙皮共用 `VulkanSceneVertexLayout`

**原因：** 一个自定义池，一套管线顶点输入状态。

**在 Spark 中：** `VulkanSceneVertexLayout.hpp` — 步长 20 个 float。

### 推送常量里的 useSkinning

**概念：** 单一着色器分支

**决策：** 在顶点着色器里分支，不用特化常量

**原因：** 按绘制开关，不必多出管线变体。

**在 Spark 中：** `ModelPushConstants::useSkinning` — 192 字节的推送块。

## 4. 实现走读

### 本章会碰到的 Spark 文件

- `shaders/scene.vert`、`shaders/shadow_depth.vert`
- `src/spark/render/scene/VulkanSceneOpaquePass.cpp`
- `include/spark/render/scene/VulkanSceneDescriptors.hpp`
- `src/spark/scene/SceneSubmit.cpp`（填充关节调色板）
- `include/spark/scene/SkinnedMesh.hpp`

### 步骤 1 — 核对顶点输入

确认 location 0–5 和池打包器的输出一致。在 RenderDoc 网格查看器里看蒙皮绘制，肢体上的关节属性应该非零。

### 步骤 2 — 读蒙皮循环

看 `scene.vert` 里的累加，注意 `w <= 0` 和 `ji >= jointCount` 时的 `continue`。

### 步骤 3 — 追提交时的调色板

在 `SkinnedSubmitSink` 里 `ComputeJointPalette` 运行时下断点。走路片段期间，比较根关节和手指关节的矩阵。

### 步骤 4 — 追 GPU 上传

在不透明通道录制里，确认 `memcpy` 大小是 `jc * sizeof(Matrix4)`，发生在推送和绘制之前。

### 步骤 5 — 开关 useSkinning

在 C++ 里对蒙皮绘制强制 `push.useSkinning = 0`。网格会弹回绑定姿势，说明分支和属性都接上了。

### 步骤 6 — 抓阴影

RenderDoc 阴影通道绘制：确认 `shadow_depth.vert` 阶段开了蒙皮。

### 步骤 7 — 里程碑

在方向光下播放走路动画（第四部分）。光照和法线跟着变形走；地面上没有绑定姿势的阴影。

## 5. 它和引擎其余部分怎么接

**自定义网格池**（第 5 章）打包静态的关节索引和权重。**Animator**（第 8 章）产出调色板。**第四部分** 的光照用变形后的 `vWorldPos` / `vNormal`。**第五部分** 的相机不用改。**第七部分及以后** 的材质在变形后的 UV 上采样贴图。

GPU 蒙皮是动画管线在光栅化之前的 **最后一程**。

## 6. 坑与调试

- **网格炸开** — `inverseBind` 或调色板公式错了；先单独看绑定姿势。
- **肢体冻住** — 权重落在下标 ≥ `jointCount` 的关节上，或调色板那一行是零。
- **接缝抖动** — 导入时权重没有归一化到 1.0。
- **阴影是刚性的，颜色是蒙皮的** — 阴影着色器缺蒙皮分支。
- **绘制之间 SSBO 过期** — 两个角色，如果绘制批错了，第二个会覆盖第一个。核对绘制顺序，以及每次绘制的 memcpy。

## 7. 练习

1. 把 `inWeights` 的和可视化成灰度。干净的 glTF 上应该到处都是 1.0。
2. 在片元着色器里把某一次绘制的 `jointCount` 输出成调试颜色。
3. 比较 `sizeof(Matrix4)` 和 SSBO 里 std430 `mat4` 的步长，确认是 64 字节。
4. 调色板里只动画根关节，整块网格应该刚性跟着动。
5. 列出 Spark 当前“每次绘制上传”模型里，每帧最多多少次蒙皮绘制之后，SSBO 覆盖会变成 bug。

## 小结

Spark 的 GPU 蒙皮在 `scene.vert` 里为每个顶点混合最多四个骨骼影响，关节矩阵来自绑定 2 的 SSBO，每次绘制从 `SceneDrawItem.jointPalette` 上传。推送常量选择蒙皮分支并守卫关节下标。阴影通道走同一条路径，剪影才正确。调试着色器变形之前，先把 CPU 调色板公式掌握住。

---

下一章：[移动状态机](10-locomotion-fsm-chi.md)。
