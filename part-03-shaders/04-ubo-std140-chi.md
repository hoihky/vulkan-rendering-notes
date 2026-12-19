# 统一缓冲对象与 std140

> **跟着做的里程碑：** CPU 上的 `SceneUniformGpu` 和 GLSL 里的 `SceneUBO` 描述同一块 656 字节——由 `static_assert` 和 RenderDoc 缓冲视图验证。

**你将学会：**

- 解释 std140 对齐规则，以及它们为什么对 Vulkan UBO 重要。
- 把 Afire 场景 UBO 的每个字段从 C++ 写入器映射到着色器的 `ubo` 访问。
- 用在飞帧缓冲安全地更新 UBO。

## 1. 要解决的问题

统一缓冲对象（UBO）携带许多绘制共享的**每帧**数据：相机矩阵、光照方向、阴影矩阵、簇网格元数据。和推送常量（小、每次绘制）不同，UBO 可以装几百字节，但必须服从严格的**内存布局**规则。

C++ 结构打包和 GLSL `std140` 不一致时，GPU 读到的是垃圾——灯光漂移、阴影剪切、簇下标指向错误的灯。症状很隐蔽：“阴影差不多能用”或“环境色染错了通道”。

Afire 的场景 UBO 是 **656 字节**，级联阴影用嵌套的 `mat4` 数组。本章在这份真实布局上讲 std140，而不是玩具式的 `vec4 color` 例子。

### 给初学者的统一缓冲

**统一缓冲**是一块 GPU 内存，着色器以 `layout(binding = 0) uniform SceneUBO { ... } ubo;` 来读。它适合**一帧里许多绘制共享**的数据：

- 相机 `viewProj` 矩阵
- 太阳方向和颜色
- 阴影级联矩阵
- 曝光、环境光、雾参数

你在 CPU 上每帧更新一次（`WriteUniformBuffer`），绑定一次描述符集 0，那一帧的每次绘制都看到同一套相机和灯光。

**和推送常量对比：** 推送常量**每次绘制**变（模型矩阵、纹理层）。UBO **每帧**变（相机）。如果每个物体的变换都用 UBO，会浪费内存和描述符更新。

### 为什么布局必须精确一致（std140）

GPU 读的是原始字节——它不知道你的 C++ 结构体名字。GLSL 和 C++ 必须在这些方面一致：

- 字段的**顺序**
- 每个字段的**大小**
- 字段之间的**填充**

容易踩的坑：

```cpp
// WRONG — vec3 followed by float may pad differently than you expect
struct Bad { Vector3 a; float b; };
```

std140 规则要求 `vec3` 对齐到 16 字节。Afire 用 `static_assert(sizeof(SceneUniformGpu) == 656)`，并在 `scene_ubo.glsl` 里写匹配的 GLSL——加字段时两边都更新，再跑断言。

**症状速查：**

| 症状 | 可能的 UBO 不匹配 |
|---------|---------------------|
| 整个场景染成错误的颜色 | `vec4` 偏移错了——把错误的字节当成颜色读 |
| 阴影剪切 / 滑动 | `mat4` 数组对齐错了 |
| 灯光随机闪烁 | GPU 还在读上一帧时就写了 UBO（同步问题，不是布局） |

## 1b. 概念深入——scene_ubo.glsl 与 SceneUniformGpu 字段图

### 两个阶段都包含的 GLSL 块

`scene.vert` 和 `scene.frag` 在集合 0 绑定 0 共用一个 std140 uniform：

```glsl
// shaders/scene_ubo.glsl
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
    vec4 iblParams;
} ubo;
```

每个字段都按 `ubo.viewProj`、`ubo.lightDir.xyz` 等方式访问——包含守卫 `AFIRE_SCENE_UBO_GLSL` 防止多个头拉入同一布局时重复定义。

### 带大小证明的 C++ 镜像

Afire 的 CPU 写入结构按字节匹配：

```cpp
// include/afire/render/scene/VulkanSceneUniformGpu.hpp
struct SceneUniformGpu {
    float viewProj[16]{};
    float lightDir[4]{};
    float cameraPos[4]{};
    float lightColor[4]{};
    float ambientColor[4]{};
    float ambientSky[4]{};
    float ambientProbe[4]{};
    float invViewProj[16]{};
    float viewportSize[4]{};
    float timeGlobal[4]{};
    float worldToShadowClip[4][16]{};
    float cascadeSplits[4]{};
    float cascadeAtlas[4][4]{};
    float shadowParams[4]{};
    float clusterGrid[4]{};
    float clusterDepth[4]{};
    float iblParams[4]{};
};
static_assert(sizeof(SceneUniformGpu) == 656);
```

加字段时，**两个**文件都更新，再跑断言。一个 `vec4` 没对齐，后面每个字段都会移位——阴影剪切，相机矩阵看起来却还对。

### 每组字段在哪里被消费

| 字段组 | 主要消费者 | 角色 |
|-------------|------------------|------|
| `viewProj`、`cameraPos` | `scene.vert` | 裁剪变换；片元光照里的 `V` 向量 |
| `invViewProj`、`viewportSize` | `scene.frag` 天空分支 | 逐像素视线重建 |
| `lightDir`、`lightColor`、`ambient*` | `scene.frag` | 方向太阳 + 半球填充 |
| `worldToShadowClip`、`cascadeSplits`、`shadowParams` | `scene.frag` | CSM PCF 阴影采样 |
| `clusterGrid`、`clusterDepth` | `clustered_lights.glsl` | 点光源迭代守卫 |
| `iblParams` | `ibl.glsl` | 环境探针开关 + 层 |

大的点光源**数组**住在 SSBO（绑定 3+）里，不在 UBO 里——std140 会把每个数组元素填充到 16 字节边界，每帧浪费上千字节。

### 顶点与片元对 UBO 的读取

顶点着色器用 `ubo.viewProj`（以及与天空相关的裁剪输出）。片元着色器读其余大部分字段——太阳方向、阴影矩阵、簇元数据、IBL 参数。两个阶段声明同一个包含，管线布局把绑定 0 一次暴露给 `VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT`；没有重复的 UBO 槽。

## 2. 核心概念

### UBO、推送常量与 SSBO

| 机制 | 典型大小 | 更新频率 | 布局 |
|-----------|--------------|-------------|--------|
| 推送常量 | ≤ 128–256 B（设备限制） | 每次绘制 | 紧凑打包，没有 std140 |
| 统一缓冲 | ≤ 64 KB（规范下限） | 每帧 / 每材质 | **std140** |
| 存储缓冲 | 大 | 每帧 / 每物体 | **std430** |

Afire 把帧全局数据放在 UBO（绑定 0），把点光源**数组**放在 SSBO（绑定 3+），因为 std140 在大数组上会浪费填充。

### std140 对齐规则（必要子集）

| 类型 | 基本对齐 | 在数组中的大小 |
|------|----------------|---------------|
| `float`、`int` | 4 | 4 |
| `vec2` | 8 | 8 |
| `vec3`、`vec4` | 16 | 16 |
| `mat4` | 16（列对齐） | 64 |
| `struct` | 向上取整到 16 | 每个元素从 16 字节边界开始 |

咬到初学者的规则：

1. **`vec3` 被填充到 16 字节**——下一个标量可能浪费 4 字节。
2. **`mat4` 从 16 字节偏移开始**——`viewProj` 在偏移 0 正好合适。
3. **`mat4` 数组**——每个矩阵 64 字节，步长 64（不是 16）。
4. **不能紧凑打包**——你不能 memcpy 一个带 `#pragma pack(1)` 的 C 结构，就指望它匹配 GLSL。

### Afire 的 SceneUBO GLSL 声明

```glsl
layout(std140, set = 0, binding = 0) uniform SceneUBO {
    mat4 viewProj;           // offset 0
    vec4 lightDir;           // 64
    vec4 cameraPos;          // 80
    vec4 lightColor;         // 96
    vec4 ambientColor;       // 112
    vec4 ambientSky;         // 128
    vec4 ambientProbe;       // 144
    mat4 invViewProj;        // 160
    vec4 viewportSize;       // 224
    vec4 timeGlobal;         // 240
    mat4 worldToShadowClip[4]; // 256
    vec4 cascadeSplits;      // 512
    vec4 cascadeAtlas[4];    // 528
    vec4 shadowParams;       // 592
    vec4 clusterGrid;        // 608
    vec4 clusterDepth;       // 624
    vec4 iblParams;          // 640
} ubo;
```

合计：**656 字节**。C++ 镜像是 `SceneUniformGpu`，用 `float` 数组而不是 GLSL 类型——字段顺序相同时偏移相同。

### C++ 镜像与 static_assert

```cpp
struct SceneUniformGpu {
    float viewProj[16]{};
    float lightDir[4]{};
    // ... same field order as GLSL ...
    float iblParams[4]{};
};
static_assert(sizeof(SceneUniformGpu) == 656);
```

`VulkanSceneUniformWriter.cpp` 还加了偏移检查：

```cpp
static_assert(offsetof(Ubo, ambientSky) == 128);
static_assert(offsetof(Ubo, worldToShadowClip) == 256);
static_assert(offsetof(Ubo, iblParams) == 640);
```

加字段时，更新**三处**：GLSL 头、C++ 结构、static_assert 块——否则校验层保持沉默，像素却在说谎。

### 字段语义（着色器实际读什么）

| 字段 | 着色器用途 |
|-------|--------------|
| `viewProj` / `invViewProj` | 顶点裁剪变换；天空射线重建 |
| `lightDir`、`lightColor` | 方向太阳/月亮 |
| `cameraPos` | 视线、IBL、天空 |
| `ambientColor`、`ambientSky`、`ambientProbe` | 半球环境混合 |
| `viewportSize` | NDC 重建、阴影淡出、翻转标志 |
| `timeGlobal` | 动画时间、阴影混合、一天中的时刻 |
| `worldToShadowClip[4]` | 级联阴影贴图采样 |
| `cascadeSplits`、`cascadeAtlas` | 哪一级联、图集 UV 变换 |
| `shadowParams` | 偏移、法线偏移、纹素大小 |
| `clusterGrid`、`clusterDepth` | 三维灯光簇索引 |
| `iblParams` | 环境贴图层与强度 |

### 描述符绑定与更新流程

```text
CPU: VulkanSceneUniformWriter::Write → mapped host-visible buffer
GPU: vkCmdBindDescriptorSets (set 0) → scene.frag reads ubo.*
```

Afire 使用**在飞帧** UBO 切片：每个交换链帧下标映射到更大 `VkBuffer` 的不同区域，这样 GPU 读上一帧时 CPU 写这一帧——除了等栅栏，不必再加显式同步。

UBO 最小对齐：`VkPhysicalDeviceLimits::minUniformBufferOffsetAlignment`（常常是 256）。Afire 为每个帧槽分配 `kSceneUniformGpuBytes`，向上取整到对齐。

### std140 与 std430

| 布局 | 用途 | 数组步长 |
|--------|----------|--------------|
| std140 | 统一缓冲 | 每个元素至少 16 字节 |
| std430 | 存储缓冲 | 紧凑打包 |

Afire 的蒙皮骨骼用 `layout(std430) buffer SkinSSBO`——`mat4 bones[]` 的步长更小。不要把大的动态数组放进 UBO；填充会爆炸。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 用在哪里。

### 共享的 scene_ubo.glsl 包含

**概念：** GLSL SceneUBO 声明

**决策：** 单个头文件被 `scene.vert`、`scene.frag`、阴影着色器包含

**原因：** 绑定 0 只有一处定义；各阶段不可能在布局上不一致。

**在 Afire 中：** `shaders/scene_ubo.glsl`，包含守卫 `AFIRE_SCENE_UBO_GLSL`。

### GPU 结构用 float[16]，不用 Matrix4

**概念：** C++ 镜像

**决策：** `SceneUniformGpu` 用原始浮点，从 `Matrix4::m` memcpy

**原因：** GPU 结构保持 POD，与 GLSL 内存精确匹配；没有类对齐带来的隐藏 C++ 填充。

**在 Afire 中：** `VulkanSceneUniformWriter::Write` 的开头几行。

### 对 offsetof 做积极的 static_assert

**概念：** std140 对齐

**决策：** 断言关键偏移，不只断言总大小

**原因：** 总大小 656 可以碰巧相等，中间字段却移位了——offsetof 能抓住插入。

**在 Afire 中：** `VulkanSceneUniformWriter.cpp` 第 24–33 行。

### 阴影矩阵放在 UBO，不放推送常量

**概念：** UBO 与推送常量

**决策：** 四份 `worldToShadowClip` 矩阵放在帧 UBO 里

**原因：** 256 字节矩阵超出实用的推送常量预算；一帧里所有绘制相同。

**在 Afire 中：** 统一缓冲写入器里的级联更新 + 阴影通道集成（第 5 部分）。

### 簇元数据在 UBO，灯光在 SSBO

**概念：** std140 与 std430

**决策：** `clusterGrid` / `clusterDepth` 的 vec4 在 UBO；灯光列表在 SSBO

**原因：** 网格尺寸很小；成百上千盏灯需要 std430 打包。

**在 Afire 中：** `clustered_lights.glsl` 读取 SSBO 绑定 3+。

## 4. 实现走读

### 本章涉及的 Afire 文件

- `shaders/scene_ubo.glsl`
- `include/afire/render/scene/VulkanSceneUniformGpu.hpp`
- `src/afire/render/scene/VulkanSceneUniformWriter.cpp`
- 场景渲染器里的描述符设置（绑定 0，`VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER`）

### 步骤 1——从着色器倾倒 UBO

在 `scene.frag` 里临时写：

```glsl
outColor = vec4(ubo.lightColor.rgb, 1.0);
```

在 CPU 上改 `lightColor`——如果你改的是红色，绿色通道却动了，偏移就错了。

### 步骤 2——验证 viewProj

在 CPU 上把 `viewProj` 写成单位矩阵。网格应出现在规范裁剪空间。写入已知平移——物体应可预测地移动。

### 步骤 3——扩展时加上 offsetof

要在末尾加 `vec4 debugColor`：

1. 追加到 GLSL 和 C++ 结构
2. `static_assert(offsetof(Ubo, debugColor) == 656)`（新大小 672）
3. 更新 `kSceneUniformGpuBytes` 和缓冲分配
4. 重编所有包含这个头的着色器

### 步骤 4——在飞帧切片

如果两帧在飞，分配 `2 * alignedSize` 字节。帧 `i` 上：

```text
offset = i * alignedSize
vkCmdBindDescriptorSets(..., dynamicOffset = offset)  // if using dynamic uniform buffer
```

Afire 可能每个帧用单独的描述符集，或用动态偏移——照着做时检查你的描述符池实现。

### 步骤 5——用 RenderDoc 检查缓冲

抓一帧。在资源检查器里打开这次绘制绑定的统一缓冲。把偏移 64（`lightDir`）处的十六进制转储和 CPU 写入器的值比一比。

## 5. 与引擎其余部分的关系

**第 2–3** 章消费 `ubo.viewProj`、`ubo.lightDir` 和阴影字段。**第 5** 章处理**不属于** UBO 的每次绘制数据。**第 5 部分**从阴影通道填写 `worldToShadowClip`。**第 4 部分**用 `clusterGrid` 做灯光循环。

UBO 是光照和相机的**帧快照**——不要把每个物体的变换放进去。

## 6. 陷阱与调试

- **只有片元阶段大小不对**——包含文件不同，或重复的 `SceneUBO` 块顺序不同。
- **自定义结构里 `vec3` 后面跟 `float`**——意外的 4 字节空洞；共享头里优先用 `vec4` 打包。
- **矩阵转置**——把列主序 C++ memcpy 到 GLSL `mat4` 是对的；行主序数学库则不是。
- **第 N 帧的 UBO 过期**——GPU 在读槽 1 时你写了槽 0；帧下标要和栅栏槽一致。
- **minUniformBufferOffsetAlignment**——对齐要求 256 时绑定偏移 64，在某些设备上会校验错误或读到垃圾。

## 7. 练习

1. 打印 `sizeof(SceneUniformGpu)` 和每个 `offsetof`——做一张与 GLSL 注释匹配的 markdown 表。
2. 只在 C++ 里交换 `lightDir` 和 `cameraPos`——描述画面症状。
3. 在末尾新的 `vec4` 里加一个 `debugMode` 浮点；接到着色器的伪彩色模式。
4. 比较 `struct Light { vec4 pos; vec3 color; }` 的 64 盏灯数组在 std140 和 std430 下的大小——算出填充浪费。
5. 用 `spirv-cross` 或 RenderDoc 反汇编生成的 SPIR-V 里 UBO 成员偏移。

## 小结

Afire 的场景 UBO 是经 `scene_ubo.glsl` 在顶点和片元阶段共享的 656 字节 std140 块。C++ 按匹配布局写入 `SceneUniformGpu`，并用 `static_assert` 守住。在加阴影或簇字段之前，先理解 vec4 对齐、mat4 数组步长，以及在飞帧缓冲。

---

下一章：[推送常量](05-push-constants-chi.md)。
