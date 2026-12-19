# 描述符绑定对照

> **同步动手里程碑：** RenderDoc 里描述符集 0 和你写下的场景通道绑定表一致。

**你将学会：**

- 把 GLSL 的 set / binding 号对上 C++ 布局条目。
- 加着色器时避免冲突。
- 用 RenderDoc 调试描述符未绑定的验证错误。

## 1. 我们要解决的问题

着色器声明 `layout(set=N, binding=M)`；C++ 必须创建匹配的 `VkDescriptorSetLayout`。差一就会黑屏，而且编译不过不了。这份附录把第 III–IX 部分**前向渲染器集 0** 的绑定收在一起。

用搜索把 GLSL、`VulkanSceneDescriptors` 和 RenderDoc 一起审计——不要靠记忆。

附录第 3 章是给正在做的开发用的——给它加书签。卡在第 XV–XVI 部分某一章中间时，先在附录里搜，再回去重读前面整部分。在 Afire 名字旁边留一列本地笔记，记下你改过的类型名。

任何改动 `SceneSubmit`、描述符布局或 `RecreateSwapchain` 的 PR 之后，安排 30 分钟刷新附录。

每次改着色器绑定之前和之后都导出 descriptor-bindings.csv——在 PR 评审里对这份 CSV 做 diff。把上游 Afire 的着色器修复合并进你的分叉时，绑定漂移是沉默的杀手。

## 2. 核心概念

### 场景通道集 0 概览

受光前向场景使用**一份描述符集布局**（集 0），在兼容的地方由场景 / 精灵 / 阴影深度阶段共享：

| 绑定 | GLSL 资源 | 阶段 |
|---------|---------------|--------|
| 0 | SceneUBO | 顶点 + 片元 |
| 1 | sceneTextures（数组） | 片元 |
| 2 | SkinSSBO | 顶点 |
| 3 | shadowMap（CSM） | 片元 |
| 4 | ClusterLightsSSBO | 片元 |
| 5 | ClusterGridSSBO | 片元 |
| 6 | punctualShadow SSBO | 片元 |
| 7 | spotShadowMap | 片元 |
| 8 | pointShadowMap（数组） | 片元 |
| 9 | SpriteInstanceBuffer | 顶点（精灵通道） |

后处理 / 色调映射通道用**不同的**集 0 布局——索引号相同，布局对象不同。

### UBO、SSBO 与 push

| 机制 | 典型数据 |
|-----------|--------------|
| SceneUBO 绑定 0 | viewProj、光源、级联、分簇网格 |
| 蒙皮 SSBO 绑定 2 | 每批绘制的关节调色板 |
| push constant | 每次绘制的模型矩阵、材质层索引 |
| 分簇 SSBO 4–5 | 按瓦片剔除后的点光源 / 聚光灯 |

改 UBO 布局要同时改 C++、GLSL，以及**所有**使用该布局的管线——改之前先搜。

### 点状阴影块

绑定 6–8 打包聚光 / 点光源阴影图集（第 IX 部分）。`punctual_shadows.glsl` 里的 GLSL 结构体必须和 C++ 描述符的大小与顺序一致——差一会让阴影采样静默失败（全黑，或打光不对）。

*点状阴影 SSBO 和采样器*

```glsl
// shaders/punctual_shadows.glsl (lines 9–28)
layout(std430, set = 0, binding = 6) readonly buffer PunctualShadowSSBO {
    uint numSpotShadows;
    uint numPointShadows;
    uint punctualShadowEnabled;
    uint _psPad0;
    int spotLightIndex[kMaxSpotShadowMaps];
    int pointLightIndex[kMaxPointShadowMaps];
    int _psPad1[2];
    mat4 spotWorldToClip[kMaxSpotShadowMaps];
    vec4 spotAtlas[kMaxSpotShadowMaps];
    vec4 pointPosRange[kMaxPointShadowMaps];
    uint pointBaseLayer[kMaxPointShadowMaps];
    uint _psPad2[2];
    mat4 pointFaceWorldToClip[kMaxPointShadowMaps][6];
    int pointShadowSlotByLight[kMaxClusteredPointLights];
    int spotShadowSlotByLight[kMaxClusteredSpotLights];
} punctualShadow;

layout(set = 0, binding = 7) uniform sampler2D spotShadowMap;
layout(set = 0, binding = 8) uniform sampler2DArray pointShadowMap;
```

### 按通道隔离布局

`tonemap.frag`：绑定 0 = hdrColor 采样器——**不是** SceneUBO。`post_common.glsl`：绑定 1–2 是颜色 / 深度。

绝不要假定绑定 0 在所有通道里是同一资源——始终按管线布局名来限定范围。

### UpdateDescriptorSets 的时机

场景描述符每一帧更新：

- 把 uniform 缓冲 memcpy 到已映射指针
- 指纹就绪时绑定纹理数组层
- 阴影通道之后绑定阴影图视图（或绑定占位）

深度 / HDR 视图的范围变了，RecreateSwapchain 必须重写图像视图绑定。

### 调试描述符未绑定

验证：`VUID-vkCmdDraw-*-DescriptorSet*` —— 把 RenderDoc 的 **Descriptor Set 0** 页和表对比。常见原因：上传之后忘了 Update、帧索引用错了集、布局和着色器不匹配。

### 精灵绑定 9

精灵实例 SSBO 在绑定 9——场景网格绘制不绑它；精灵通道的管线布局必须包含绑定 9，否则实例化在绘制时验证失败。给阴影通道加上蒙皮 SSBO 绑定 2，蒙皮的阴影投射者才能工作——跨管线重复的布局条目，在共享处必须逐字节一致。

### 分簇 SSBO 的尺寸

分簇缓冲按 `MaxPointLights` 定尺寸——CPU 推进去的光源不能超过 SSBO 容量；提交会夹紧或剔除多余的。不匹配时，分簇网格最后几个瓦片里会出现垃圾光。

### 动态 uniform 缓冲偏移

Afire 基线不用——所有按帧数据都在按飞行索引分开的 uniform 缓冲里。别的引擎用动态偏移进一块大 UBO——绑定模型不同；不要在同一份布局里混两种范式。

push constant 限制 128 字节——场景通道上，模型矩阵加材质索引就把大部分预算吃掉了。

### 组合图像采样器数量

每个绑定都消耗描述符池容量——定池大小时用绑定数 × framesInFlight。池内存用尽时，分配集会失败，错误还很含糊——初始化时把池大小打出来。

### 完整的描述符绑定 CSV

**场景通道集 0 —— 主参考（分叉着色器时更新）：**

| 绑定 | 名称 | 类型 | 阶段 | GLSL 文件 | C++ 更新 |
|---------|------|------|--------|-----------|------------|
| 0 | SceneUBO | uniform buffer | 顶点、片元 | scene_ubo.glsl | VulkanSceneUniformWriter |
| 1 | sceneTextures | 组合图像采样器数组[16] | 片元 | scene.frag | SceneDescriptors Update |
| 2 | SkinSSBO | storage buffer | 顶点 | skinning.glsl | 蒙皮调色板上载 |
| 3 | shadowMap | 组合图像采样器 | 片元 | scene.frag | 方向阴影通道 |
| 4 | ClusterLights | storage buffer | 片元 | clustered_lights.glsl | 分簇构建器 |
| 5 | ClusterGrid | storage buffer | 片元 | clustered_lights.glsl | 分簇构建器 |
| 6 | punctualShadowData | storage buffer | 片元 | punctual_shadows.glsl | 点状阴影通道 |
| 7 | spotShadowMap | 组合图像采样器 | 片元 | punctual_shadows.glsl | 点状图集 |
| 8 | pointShadowMap | 组合图像采样器数组 | 片元 | punctual_shadows.glsl | 点光源立方体面 |
| 9 | SpriteInstanceBuffer | storage buffer | 顶点 | sprite.vert | 仅精灵通道 |

**色调映射通道集 0（布局不同！）：**

| 绑定 | 名称 | 类型 | 阶段 |
|---------|------|------|--------|
| 0 | hdrColor | 组合图像采样器 | 片元 |
| 1 | hdrDepth | 组合图像采样器 | 片元 |

**阴影通道集 0：**

| 绑定 | 名称 | 类型 | 阶段 |
|---------|------|------|--------|
| 0 | （push constant） | push | 顶点 |
| 1–2 | 网格顶点 / 索引缓冲 | 顶点 / 索引 | 顶点 |

把 CSV 导出到 `docs/descriptor-bindings.csv`——任何一行变化，都在 PR 里做 diff。

### 阴影通道的描述符子集

阴影通道用的是场景绑定的**子集**，不是完整的集 0：

| 绑定 | 阴影通道 | 场景通道 |
|---------|-------------|------------|
| 0 | push：lightViewProj | SceneUBO |
| 1 | 静态 / 自定义顶点缓冲 | sceneTextures |
| 2 | 蒙皮 SSBO（蒙皮投射者） | 蒙皮 SSBO |
| 3 | — | 采样 shadowMap |

加蒙皮阴影投射者，阴影管线布局里就要有绑定 2——重复的布局条目必须和场景蒙皮 SSBO 的范围完全一致。

点状阴影**图集**绑定 6–8 只存在于包含 `punctual_shadows.glsl` 的场景 / 瓦片地图 / 精灵管线——阴影深度通道不绑它们。

分叉前向+渲染器时，重复的绑定索引会弄坏 UpdateDescriptorSets——改一个文件之前，先搜所有 `CreateDescriptorSetLayout` 调用。

### 描述符池大小公式

在初始化时把池定好，避免运行时分配失败：

```text
setsPerFrame = kMaxFramesInFlight
bindingsPerSet = count(layout bindings)
poolSizes[type] = sum over layouts (count × setsPerFrame × descriptorCount)
```

**Afire 场景集 0 的粗略计数（每个帧索引）：**

| 类型 | 每集数量 |
|------|---------------|
| UNIFORM_BUFFER | 1 |
| COMBINED_IMAGE_SAMPLER | 1 + 3 个阴影采样器 |
| STORAGE_BUFFER | 4（蒙皮 + 分簇 + 点状） |

乘以 `kMaxFramesInFlight`（2）。色调映射 / UI 通道的池单独加——除非尺寸是一起算的，否则不要做成一个巨大的池。

分配集时池用尽——从 `VkDescriptorPoolCreateInfo` 按类型打出请求值和最大值。修法是在 CreateDescriptorPool 里加大计数，不是泄漏集。

RecreateSwapchain 之后，**图像视图句柄变了**——UpdateDescriptorSets 必须刷新视图指针；池本身通常还在。

### push constant 布局参考

场景不透明绘制的 push constant（典型的 Afire 布局）：

| 偏移 | 字段 | 着色器 |
|--------|-------|--------|
| 0 | modelMatrix（64 字节） | 顶点 |
| 64 | 打包的 materialIndex / 层 | 片元 |

阴影通道的 push：

| 偏移 | 字段 |
|--------|-------|
| 0 | lightViewProj（64 字节） |

超过 128 字节的 push 限制，管线创建会失败——需要的话把索引打成 uint32 位域。大块的按绘制数据优先用 std430 SSBO——精灵用 SSBO 绑定 9，而不是 push。

在 RenderDoc 里核对 push 大小——管线状态 → Push Constants 显示字节数；和带填充的 C++ `sizeof` 结构体比较。C++ 和 GLSL 的 `#pragma pack` 不一致，会造成阴影滑动或 UV 层错误。

加 push 字段时，更新**每一份**使用同一 push 范围的管线布局——阴影和场景的布局不同；不要盲目复制范围大小。

### 采样器与纹理数组绑定笔记

绑定 1 的 `sceneTextures` 是**组合图像采样器数组**——每一层可以用不同的采样器状态（反照率线性钳制，对法线重复）。Afire 通常为了简单，整个数组共用一个采样器；要各向异性过滤的分叉，可以按材质类使用单独的采样器。

**层索引 -1** 表示未绑定 / 占位——调试时着色器应当分支到平的洋红色或棋盘格；发行时可以用默认灰反照率。

加第 17 张纹理时，收集失败并 LOG——不要让层索引静默回绕。把 `kMaxSceneTextures` 在 C++、GLSL 和描述符布局里一起加大。

法线 / ORM / 自发光使用和反照率**相同的层索引空间**——不同绘制项从 MaterialComponent 收集里，为每种贴图引用不同的层。

### 色调映射与后处理描述符速查

| 通道 | 集 | 绑定 | 资源 |
|------|-----|---------|----------|
| SSAO | 0 | 0 | 深度采样器 |
| SSAO | 0 | 1 | 噪声纹理 |
| 色调映射 | 0 | 0 | hdrColor |
| 色调映射 | 0 | 1 | hdrDepth，可选 |
| 泛光（如果分叉） | 0 | 0 | 亮部提取 |

后处理通道从不绑定 SceneUBO——曝光可以来自一块小的后处理 UBO 或 push。把色调映射的绑定 0 和场景的绑定 0 搞混，是附录第 3 章的头号支持问题——CSV 的 `layout` 列里始终写上管线布局名。

SceneRenderParams 上的 SSAO 开关为假时，会整个跳过录制——描述符可能过期；通道不执行，所以是安全的。

### 分簇光照绑定的调试流程

点光源看起来不对（最后几个分簇格子里是垃圾，或全黑）时，把绑定 4 和 5 一起调——不是场景 UBO 里的太阳项。

**RenderDoc 步骤：**

1. 在夜间预设、放了多盏点光源的情况下捕获示例 17。
2. 选一条不透明场景绘制 → 描述符集 0 → 绑定 4 ClusterLights SSBO —— 确认字节大小非零。
3. 绑定 5 ClusterGrid —— 瓦片数和 SceneUBO 里的 `clusterDepth` 一致。
4. 片元着色器 `clustered_lights.glsl` 的循环上界 —— 比较 GLSL 里的 `kMaxClusteredPointLights` 和 C++ 的 `MaxPointLights`。

**CPU 侧搜索：**

```bash
rg 'pointLights' src/afire/scene/SceneSubmit.cpp
rg 'ClusterGrid' src/afire/render/
```

提交必须把光源数量夹到 SSBO 容量——多余的光源会让着色器去读未初始化的尾部格子。关掉分簇路径（`clusterDepth.w < 0.5`）应当退化成只有方向光，且没有验证错误——光照通道回归时，用它做对半切的一步。

分簇结构体布局一变，就更新附录 CSV 的第 4–5 行——std430 对齐填充会静默弄坏。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 在哪里落实。

### VulkanSceneDescriptors

**对应概念：** 场景通道集 0 概览

**决策：** VulkanSceneDescriptors

**原因：** C++ 的 CreateSetLayout 镜像 scene.vert / frag 的包含——单一维护点。

**在 Afire 里：** `include/afire/render/scene/VulkanSceneDescriptors.hpp`。

### punctual_shadows.glsl 由 scene.frag 包含

**对应概念：** 点状阴影块

**决策：** punctual_shadows.glsl 由 scene.frag 包含

**原因：** 让阴影 SSBO 的定义靠近采样函数。

**在 Afire 里：** 绑定 6–8 与 C++ 布局同步。

### 每个通道单独 CreateDescriptorSetLayout

**对应概念：** 按通道隔离布局

**决策：** 每个通道单独 CreateDescriptorSetLayout

**原因：** 色调映射和 UI 不继承场景绑定——减少意外耦合。

**在 Afire 里：** HdrTonemapPass 对 VulkanSceneDescriptors。

### 模型放 push，帧数据放 UBO

**对应概念：** UBO、SSBO 与 push

**决策：** 模型放 push，帧数据放 UBO

**原因：** 128 字节的 push 预算——每次绘制的模型加材质索引放得下；按帧数据对 push 来说太大。

**在 Afire 里：** 第 III 部分的 push constant 章。

### 上传批次之后再 Update

**对应概念：** UpdateDescriptorSets 的时机

**决策：** 上传批次之后再 Update

**原因：** 描述符图像视图必须引用布局已就绪的图像——DeferredUploadBatch 的顺序。

**在 Afire 里：** RecordSceneCommandBuffer 流程。

### 导出 docs/descriptor-bindings.csv

**对应概念：** 完整的描述符绑定 CSV

**决策：** 导出 docs/descriptor-bindings.csv

**原因：** 绑定 0 在不同通道里是不同资源——CSV 按管线布局限定范围。

**在 Afire 里：** VulkanSceneDescriptors.hpp 加上 shaders/。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Afire 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `include/afire/render/scene/VulkanSceneDescriptors.hpp`
- `shaders/scene.frag`
- `shaders/scene_ubo.glsl`
- `shaders/punctual_shadows.glsl`

### 第 1 步 —— 搜索场景着色器绑定

```bash
rg 'layout\(set = 0, binding' shaders/scene*.glsl shaders/*ubo*.glsl shaders/clustered*.glsl
```

在表格里建主表。

### 第 2 步 —— 读 SceneUBO 布局

把 std140 块和 C++ 结构体写入器对上。

*场景 UBO 的 std140 块，绑定 0*

```glsl
// shaders/scene_ubo.glsl (lines 4–23)
layout(std140, set = 0, binding = 0) uniform SceneUBO {
    mat4 viewProj;
    vec4 lightDir;
    vec4 cameraPos;
    vec4 lightColor;
    vec4 ambientColor;
    vec4 ambientSky;
    vec4 ambientProbe;
    mat4 invViewProj;
    vec4 viewportSize;
    vec4 timeGlobal;
    mat4 worldToShadowClip[4];
    vec4 cascadeSplits;
    vec4 cascadeAtlas[4];
    vec4 shadowParams;
    vec4 clusterGrid;
    vec4 clusterDepth;
    /** x = env equirect layer (-1 = procedural sky); y = intensity; w = enabled (1). */
    vec4 iblParams;
} ubo;
```

### 第 3 步 —— 打开 VulkanSceneDescriptors

把绑定索引、数量、阶段标志和 GLSL 对上——有漂移就修。

*场景描述符类 —— 绑定 0–9 的注释*

```cpp
// include/afire/render/scene/VulkanSceneDescriptors.hpp (lines 18–40)
/**
 * Scene descriptor set layout, per-flight uniform/skin SSBOs, pool, and bound descriptor sets.
 * Binding slots 0–9 match the lit-scene shader layout (UBO, textures, lights, shadows, sprites).
 */
class VulkanSceneDescriptors {
public:
    static constexpr std::uint32_t kMaxSkinJoints = 64;
    /** std430 mat4 skinPalette[kMaxSkinJoints] — 64 joints × 64 bytes. */
    static constexpr VkDeviceSize kSkinSsboBytes = 4096;

    struct BindingSources {
        const VulkanSceneTextureUploader& sceneTextureUploader;
        const VulkanClusteredForwardLights& clusteredForwardLights;
        const VulkanDirectionalShadowPass& directionalShadow;
        const VulkanPunctualShadowPass& punctualShadow;
        const VulkanSpritePass& spritePass;
    };

    void CreateSetLayout(VkDevice device);
    void CreateUniformBuffers(VkPhysicalDevice physicalDevice, VkDevice device, std::uint32_t framesInFlight);
    void CreateSkinSsboBuffers(VkPhysicalDevice physicalDevice, VkDevice device, std::uint32_t framesInFlight);
    void CreatePoolAndSets(VkDevice device, std::uint32_t framesInFlight, const BindingSources& sources);
    void Destroy(VkDevice device) noexcept;
```

### 第 4 步 —— RenderDoc 核对

捕获 ThreeDDemo 的一次绘制——对一条不透明网格绘制，把描述符集 0 和你的表比。

### 第 5 步 —— 故意弄坏绑定 1

跳过一次纹理写入——把验证消息文本存进入职文档。

### 第 6 步 —— 加绑定 10 的核对清单

布局条目 → GLSL 声明 → UpdateDescriptorSets → 重建**所有**使用该布局的管线 → 更新附录表。

### 第 7 步 —— 和后处理通道对比

把色调映射的绑定 0 单独写下来——学生会把它和 SceneUBO 的绑定 0 搞混。

### 第 8 步 —— 导出 CSV

列：绑定、类型、阶段、着色器文件、C++ 更新函数——布局变化时附在 PR 上。

## 5. 它和引擎其余部分如何衔接

第 **III** 部分是 UBO；第 **IV** 部分是纹理数组；第 **IX** 部分是阴影和分簇光照。**SceneRenderParams** 喂给描述符写入。**生命周期**附录——管线之后销毁池。

附录**生命周期**的销毁顺序要求描述符池在管线之后释放——集还在用时池被销毁，绑定表就没用了。第 **III** 部分引入了布局；这份附录在分叉期间维持索引的真相。

## 6. 易错点与调试

- **同一绑定索引，跨通道类型不同** —— 布局被混成一个的 bug。
- **改大小之后图像视图过期** —— 在 RecreateSwapchain 上重写描述符。
- **假定有全局的集 0** —— 色调映射的集 0 ≠ 场景的集 0。
- **忘了片元阶段标志** —— UBO 在片元里看不见。
- **蒙皮 SSBO 大小不匹配** —— kMaxSkinJoints × mat4 必须和 GLSL 一致。

- **假定色调映射通道的绑定 0 是 SceneUBO** —— 布局是隔离的；看管线名。
- **加了绑定 10 却没重建所有场景管线** —— 第一次绘制就验证报错。

## 7. 练习

1. 从附录表导出 descriptor-bindings.csv；和你的分叉做 diff。
2. 在示例 17 的一次不透明绘制上，用 RenderDoc 核对绑定 0–3。
3. 故意弄坏绑定 1；把 VUID 存进入职文档。

## 小结

让场景、阴影和后处理的描述符布局与 GLSL 保持同步。Afire 把场景绑定集中在 VulkanSceneDescriptors 和 punctual_shadows.glsl。主绑定 CSV、阴影子集、池大小和 push 布局参考，能防止绑定在各通道之间静默漂移。

---

下一章：[AfireDemo 模式目录](04-demo-catalog-chi.md)。
