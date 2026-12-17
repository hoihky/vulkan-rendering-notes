# 骨骼与关节

> **跟着做的里程碑：** 为导入角色求出绑定姿势的蒙皮调色板，关节数不超过 128。

**本章你会学会：**

- 在 CPU 上表示关节层级、逆绑定矩阵和动画片段。
- 求关节的世界矩阵，并组装蒙皮调色板。
- 把 `Skeleton::MaxJoints` 和 glTF 导入上限联系起来。

## 1. 我们要解决的问题

蒙皮网格靠 **骨骼层级** 和绑定姿势的逆矩阵变形。没有清楚的 CPU 骨骼类型，动画片段就无法对准关节，GPU 也无法混合顶点。

跟着做：导入一个蒙皮 glTF（下一章），查看关节数和片段名，再求绑定姿势调色板。

### 给初学者的骨骼与蒙皮

**刚性网格** 整块一起动。**蒙皮网格**（角色）会变形：肘部弯曲、布料起皱，因为顶点跟着 **骨骼** 走。

**骨骼 = 关节树：**

```text
Root (hips)
  ├─ Spine
  │    └─ Head
  └─ Leg_L
       └─ Foot_L
```

每个关节有：

- **局部变换** — 相对父节点的位置 / 旋转
- **逆绑定矩阵** — 抵消导出时网格的姿势，动画才能重新加上去

**蒙皮权重：** 每个顶点最多存 4 个骨骼索引加权重（和为 1.0）：

```text
Vertex on elbow influenced 70% by "Forearm" bone, 30% by "UpperArm"
```

**调色板：** 每帧为每个关节算一张 4×4 矩阵，再上传到 GPU（第 9 章）。

**MaxJoints 上限（Spark 里是 128）：** 关节超过 128 的 glTF 会导入失败。报错提到关节数时，查 `Skeleton::MaxJoints` 和 `VulkanSceneDescriptors::kMaxSkinJoints`。

## 1b. 概念深挖 — 绑定姿势、动画和蒙皮矩阵

### 为什么要有逆绑定矩阵

美术在 Blender 里绑骨时，顶点存在 **绑定姿势**（通常是 T 姿势或 A 姿势）。动画在层级里移动关节。要正确变形一个顶点，GPU 必须：

1. 用 `inverseBind` 把顶点从绑定空间变到 **关节局部空间**
2. 乘上 **动画后的关节变换**（`worldJoint`）
3. 再乘上任何 **场景图校正**（`jointGlobalPrefix`，glTF 骨架偏移）

Spark 把这些合成每个关节一张调色板矩阵：

```text
palette[j] = jointGlobalPrefix[j] × worldJoint[j] × inverseBind[j]
```

顶点着色器再按权重混合四张这样的矩阵，这就是 **线性混合蒙皮（LBS）**。

### jointGlobalPrefix — glTF 骨架的坑

glTF 蒙皮经常挂在一个变换不是单位矩阵的场景节点下面。Spark 在导入时把这个烘进 `inverseBind`（`GltfSkinNodeLoader`），也可能再存 `jointGlobalPrefix`，这样在关节局部空间制作的动画片段仍然能和世界空间里的网格对齐：

```cpp
// src/spark/scene/assets/gltf/GltfSkinNodeLoader.cpp (lines 99–105)
    cgltf_node_transform_world(skinNode, wm);
    const Matrix4 bakeWorld = Matrix4FromCgltf(wm);
    Matrix4 invBake{};
    if (!bakeWorld.TryInvert(invBake)) {
        invBake = Matrix4::Identity;
    }
    // inverseBind[i] = ibm * invBake  — adjusts IBM for skin-node world transform
```

没有这次烘焙，角色会相对碰撞胶囊偏移、缩放或旋转。

### BuildPaletteFromPose — 蒙皮在 CPU 上的心脏

每一帧（或绑定姿势），Spark 把关节的 **局部姿势** 变成 **世界矩阵**，再变成 **蒙皮调色板**：

```cpp
// src/spark/animation/Skeleton.cpp (lines 255–276)
void Skeleton::BuildPaletteFromPose(
        const Array<Transform>& pose,
        Matrix4* outPalette,
        std::uint32_t paletteMax) const {
    Array<Matrix4> locals;
    locals.Resize(jointCount);
    for (std::uint32_t j = 0; j < jointCount; ++j) {
        locals[j] = pose[j].ToMatrix4();
    }
    Array<Matrix4> world;
    ComputeJointWorldMatrices(jointCount, jointParents, locals, world);

    const bool usePrefix = jointGlobalPrefix.GetSize() == jointCount;
    for (std::uint32_t j = 0; j < jointCount; ++j) {
        const Matrix4& pre = usePrefix ? jointGlobalPrefix[j] : Matrix4::Identity;
        outPalette[j] = pre * world[j] * inverseBind[j];
    }
}
```

`ComputeJointWorldMatrices` 迭代地走父链。glTF 的关节数组不保证按拓扑排序。

### 关节上限：到处都是 128

| 位置 | 常量 | 值 |
|----------|----------|-------|
| CPU 骨骼 | `Skeleton::MaxJoints` | 128 |
| GPU SSBO | `VulkanSceneDescriptors::kMaxSkinJoints` | 128 |
| SSBO 字节数 | `kSkinSsboBytes` | 8192（128 × 64 字节的 `mat4`） |
| 导入守卫 | `GltfSkinNodeLoader` | 拒绝 `jointCount > 128` |

提高上限要同时改 C++、SSBO 分配，以及 `scene.vert` 里 `push.jointCount` 的守卫。

## 2. 核心概念

### 关节层级

**骨骼** 是一棵关节树：父索引、静止局部变换，以及来自 glTF 蒙皮的 **逆绑定矩阵**。动画片段存稀疏的 TRS 关键帧通道，目标是关节下标。

### 蒙皮矩阵的定义

GPU 调色板一项：`skinMatrix[j] = jointGlobalPrefix[j] * worldJoint[j] * inverseBind[j]`。顶点在 CPU 上留在绑定姿势；着色器用混合后的蒙皮矩阵去乘。

### 按拓扑求值

`ComputeJointWorldMatrices` 解开父链：父节点必须先于子节点就绪。Spark 用带 `done[]` 守卫的迭代 `SolveWorldMatrix`，应付顺序乱的关节列表。

### MaxJoints = 128

`Skeleton::MaxJoints` 限制调色板大小，既为了 SSBO 打包，也为了推送常量 `jointCount`。关节超过 128 的 glTF 蒙皮会在 `GltfSkinNodeLoader` 里提早失败。

### 片段采样

`SampleClipPose` 对平移和缩放做线性插值，对旋转按通道做球面插值，时间被夹紧。缺通道时回退到 `restLocal` 绑定姿势。

## 3. 设计决策

下面每条决策都回指第 2 节的概念，并标出 Spark 落在哪里。

### 带 jointParents 和 inverseBind 的 Skeleton 类

**概念：** 关节层级

**决策：** 带 jointParents 和 inverseBind 的 Skeleton 类

**原因：** 一种 CPU 类型同时持有层级、片段和调色板构建器。Animator 读 `SharedPtr<Skeleton>`。

**在 Spark 中：** `include/spark/animation/Skeleton.hpp`

### BuildPaletteFromPose

**概念：** 蒙皮矩阵的定义

**决策：** BuildPaletteFromPose

**原因：** 用 glTF 场景图来的 jointGlobalPrefix，把绑定空间校正集中在一处。

**在 Spark 中：** `Skeleton::BuildPaletteFromPose` — Skeleton.cpp

### ComputeJointWorldMatrices

**概念：** 按拓扑求值

**决策：** ComputeJointWorldMatrices

**原因：** 能处理未排序的 glTF 关节数组，导入时不必强制严格的拓扑顺序。

**在 Spark 中：** `Skeleton.cpp` — SolveWorldMatrix 辅助函数

### 导入和 GPU 上的静态上限

**概念：** MaxJoints = 128

**决策：** 导入和 GPU 上的静态上限

**原因：** 和蒙皮 SSBO 尺寸、scene.vert 的 jointCount 守卫一致。

**在 Spark 中：** `Skeleton::MaxJoints`，加上 skinned_mesh_gltf 的 jointCount 检查

## 4. 实现走读

按顺序做。整本书你都在扩展同一台迷你引擎；Spark 是可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/animation/Skeleton.hpp`
- `src/spark/animation/Skeleton.cpp`
- `src/spark/scene/skinned_mesh_gltf.cpp`

### 步骤 1 — 读 Skeleton 的公开 API

*MaxJoints、片段查询、SampleClipPose、BuildPaletteFromPose。*

```cpp
// include/spark/animation/Skeleton.hpp (lines 18–50)
/**
 * Joint hierarchy + inverse bind matrices + sampled glTF animations.
 * Palettes are computed in bind/character space for the vertex shader (world = model * skinnedPos).
 */
class Skeleton {
public:
    static constexpr std::uint32_t MaxJoints = 128;

    Skeleton() = default;

    [[nodiscard]] std::uint32_t GetJointCount() const noexcept { return jointCount; }
    [[nodiscard]] std::uint32_t GetClipCount() const noexcept { return clipNames.GetSize(); }
    [[nodiscard]] float GetClipDuration(std::uint32_t clipIndex) const;
    [[nodiscard]] const Utf8String& GetClipName(std::uint32_t clipIndex) const;
    /** Returns -1 when no clip matches (case-sensitive UTF-8 name). */
    [[nodiscard]] std::int32_t FindClipIndexByName(const char* name) const;
    /** Case-insensitive exact name match; returns -1 when no clip matches. */
    [[nodiscard]] std::int32_t FindClipIndexByNameCaseInsensitive(const char* name) const;
    /** First clip whose name contains <c>substring</c> (case-insensitive); returns -1 when none match. */
    [[nodiscard]] std::int32_t FindClipIndexIfNameContains(const char* substring) const;

    /**
     * Fills the first jointCount entries: skinMatrix[j] = worldJoint[j] * inverseBind[j].
     * clipIndex must be < GetClipCount(); timeSec wraps with fmod (legacy sampling).
     */
    void ComputePalette(std::uint32_t clipIndex, float timeSec, Matrix4* outPalette, std::uint32_t paletteMax)
            const;

    /** Samples clip pose at timeSec (clamped to [0, duration], no wrap). */
    void SampleClipPose(std::uint32_t clipIndex, float timeSec, Array<Transform>& outPose) const;

    /** Builds skin palette from a local joint pose (size must be jointCount). */
    void BuildPaletteFromPose(const Array<Transform>& pose, Matrix4* outPalette, std::uint32_t paletteMax) const;
```

### 步骤 2 — 顺着 SampleClipPose 走

*静止姿势，再加上平移 / 缩放 / 旋转通道采样。*

```cpp
// src/spark/animation/Skeleton.cpp (lines 208–244)
void Skeleton::SampleClipPose(std::uint32_t clipIndex, float timeSec, Array<Transform>& outPose) const {
    if (jointCount == 0 || clipIndex >= clips.GetSize()) {
        outPose.Clear();
        return;
    }
    const AnimationClip& clip = clips[clipIndex];
    const float dur = clip.duration > 0.0F ? clip.duration : 1.0e-4F;
    float t = timeSec;
    if (t < 0.0F) {
        t = 0.0F;
    }
    if (t > dur) {
        t = dur;
    }

    outPose.Resize(jointCount);
    for (std::uint32_t j = 0; j < jointCount; ++j) {
        outPose[j] = restLocal[j];
    }

    for (std::size_t ci = 0; ci < clip.translations.GetSize(); ++ci) {
        const Vec3Channel& ch = clip.translations[ci];
        if (ch.jointIndex < jointCount) {
            outPose[ch.jointIndex].translation = SampleVec3Linear(ch.times, ch.values, t);
        }
    }
    for (std::size_t ci = 0; ci < clip.scales.GetSize(); ++ci) {
        const Vec3Channel& ch = clip.scales[ci];
        if (ch.jointIndex < jointCount) {
            outPose[ch.jointIndex].scale = SampleVec3Linear(ch.times, ch.values, t);
        }
    }
    for (std::size_t ci = 0; ci < clip.rotations.GetSize(); ++ci) {
        const QuatChannel& ch = clip.rotations[ci];
        if (ch.jointIndex < jointCount) {
            outPose[ch.jointIndex].rotation = SampleQuatSlerp(ch.times, ch.values, t);
        }
```

### 步骤 3 — 跟着世界矩阵求值

*ComputeJointWorldMatrices：解开父链。*

```cpp
// src/spark/animation/Skeleton.cpp (lines 189–206)
void Skeleton::ComputeJointWorldMatrices(
        std::uint32_t jc,
        const Array<std::int32_t>& parents,
        const Array<Matrix4>& locals,
        Array<Matrix4>& outWorld) {
    if (jc == 0) {
        return;
    }
    outWorld.Resize(jc);
    Array<bool> done;
    done.Resize(jc);
    for (std::uint32_t j = 0; j < jc; ++j) {
        done[j] = false;
    }
    for (std::uint32_t j = 0; j < jc; ++j) {
        SolveWorldMatrix(j, parents, locals, outWorld, done);
    }
}
```

### 步骤 4 — 构建蒙皮调色板

*局部 → 世界 → prefix * world * inverseBind。*

```cpp
// src/spark/animation/Skeleton.cpp (lines 248–269)
void Skeleton::BuildPaletteFromPose(
        const Array<Transform>& pose,
        Matrix4* outPalette,
        std::uint32_t paletteMax) const {
    if (outPalette == nullptr || jointCount == 0 || paletteMax < jointCount || pose.GetSize() < jointCount) {
        return;
    }

    Array<Matrix4> locals;
    locals.Resize(jointCount);
    for (std::uint32_t j = 0; j < jointCount; ++j) {
        locals[j] = pose[j].ToMatrix4();
    }

    Array<Matrix4> world;
    ComputeJointWorldMatrices(jointCount, jointParents, locals, world);

    const bool usePrefix = jointGlobalPrefix.GetSize() == jointCount;
    for (std::uint32_t j = 0; j < jointCount; ++j) {
        const Matrix4& pre = usePrefix ? jointGlobalPrefix[j] : Matrix4::Identity;
        outPalette[j] = pre * world[j] * inverseBind[j];
    }
```

### 步骤 5 — 看 glTF 蒙皮导入上限

*拒绝关节数为零或超过 MaxJoints 的蒙皮。*

```cpp
// src/spark/scene/skinned_mesh_gltf.cpp (lines 541–546)
    cgltf_skin* skin = skinNode->skin;
    const std::uint32_t jointCount = static_cast<std::uint32_t>(skin->joints_count);
    if (jointCount == 0 || jointCount > Skeleton::MaxJoints) {
        cgltf_free(data);
        return false;
    }
```

### 步骤 6 — 调试单个关节的旋转

导入之后，在 t=0 和 t=0.5 调用 `SampleClipPose`；打印一条肢体关节的平移差，确认通道打到预期的下标。

### 步骤 7 — 里程碑检查：绑定姿势调色板

片段时间为 0 时，蒙皮矩阵应该几乎不变形（静止外形）。对一个 T 姿势角色，把关节 0 的矩阵和单位矩阵对比着打日志。

## 5. 它和引擎其余部分怎么接

**蒙皮 glTF** 在 `TryLoadSkinnedCharacterFromGltf` 里填 Skeleton。**Animator** 把片段采样成局部姿势，再调用 BuildPaletteFromPose。**GPU 蒙皮** 在 scene.vert 里消费这份调色板。

## 6. 坑与调试

- **关节顺序错了** — 父索引必须和 glTF skin.joints 数组顺序一致。
- **缺逆绑定** — 网格会塌掉或炸开；确认 inverseBindMatrices 访问器已加载。
- **超过 128 个关节** — 导入失败；简化骨骼，或在 C++、SSBO 大小和 GLSL 里一致地提高上限。
- **欧拉旋转关键帧** — Spark 对四元数做球面插值；确认 glTF 旋转是四元数通道。

## 7. 练习

1. 蒙皮导入后打印关节数和前三个片段名。
2. 在 t=0 和 t=1 采样片段，比较根关节平移。
3. 手工改姿势里的一个局部旋转，确认调试绘制里有一条肢体动了。

## 小结

Skeleton 存放关节树、逆绑定和片段；BuildPaletteFromPose 输出 GPU 蒙皮矩阵。

---

下一章：[蒙皮 glTF](07-skinned-gltf-chi.md)。
