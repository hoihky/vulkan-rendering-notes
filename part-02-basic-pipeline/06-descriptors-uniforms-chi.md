# 描述符集与统一缓冲

> **跟着做的里程碑：** 你能解释集合 0 绑定 0（`SceneUBO`）、每飞帧一份的统一缓冲，以及绘制前何时绑定描述符集。

**你将学会：**

- 创建与着色器 `set`、`binding` 声明一致的描述符集布局。
- 为每一帧分配统一缓冲，并映射出来供 CPU 写入。
- 更新描述符集，让它们指向缓冲和纹理。

## 1. 要解决的问题

着色器需要**每帧**数据（视图矩阵、灯光）和**每次绘制**数据（模型矩阵）。Vulkan 主要有两种机制：

| 机制 | 适合 | Spark 的用法 |
|-----------|----------|-------------|
| 统一缓冲（UBO） | 小、经常变的帧数据 | 集合 0 绑定 0 的 `SceneUBO` |
| 推送常量 | 小的每次绘制数据，延迟低 | `scene.vert` 里的 `model` 矩阵 |

**描述符集**把 UBO、纹理数组和 SSBO 绑到着色器槽位上。本章讲 UBO 这条路——没有它，着色器读的是未初始化内存，画面全黑，或者出现洋红色的校验错误。

## 1b. 概念深入——场景描述符集 0

### 布局镜像 GLSL 绑定——绑定 0 是 SceneUBO

Spark 的 `VulkanSceneDescriptors::CreateSetLayout` 声明 14 个绑定，与 `scene.vert` / `scene.frag` 一致。第 2 部分关注绑定 0——两个阶段都读的每帧统一缓冲：

```cpp
// src/spark/render/scene/VulkanSceneDescriptors.cpp (lines 20–35)
void VulkanSceneDescriptors::CreateSetLayout(VkDevice device) {
    VkDescriptorSetLayoutBinding bindings[14]{};
    bindings[0].binding = 0;
    bindings[0].descriptorType = VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER;
    bindings[0].descriptorCount = 1;
    bindings[0].stageFlags = VK_SHADER_STAGE_VERTEX_BIT | VK_SHADER_STAGE_FRAGMENT_BIT;

    bindings[1].binding = 1;
    bindings[1].descriptorType = VK_DESCRIPTOR_TYPE_COMBINED_IMAGE_SAMPLER;
    bindings[1].descriptorCount = 1;
    bindings[1].stageFlags = VK_SHADER_STAGE_FRAGMENT_BIT;

    bindings[2].binding = 2;
    bindings[2].descriptorType = VK_DESCRIPTOR_TYPE_STORAGE_BUFFER;
    bindings[2].descriptorCount = 1;
    bindings[2].stageFlags = VK_SHADER_STAGE_VERTEX_BIT;
```

| 绑定 | 类型 | 第 2 部分的角色 |
|---------|------|--------------|
| 0 | UBO | `viewProj`、灯光、相机、时间 |
| 1 | 组合图像采样器 | 场景纹理数组（第 4 部分） |
| 2 | SSBO | 蒙皮关节调色板（第 6 部分） |
| 3–13 | 混合 | 灯光、阴影、IBL——后面的部分 |

这个布局句柄在任何图形管线存在之前就传给 `vkCreatePipelineLayout`。

### 每飞帧一份统一缓冲——CPU 写的时候 GPU 还在读上一帧

两帧在飞时，Spark 为每个飞帧下标分配一块主机可见的 UBO。每块缓冲在创建时映射一次，等栅栏之后每帧 `memcpy`：

```cpp
// src/spark/render/scene/VulkanSceneDescriptors.cpp (lines 101–123)
void VulkanSceneDescriptors::CreateUniformBuffers(
        VkPhysicalDevice physicalDevice, VkDevice device, std::uint32_t framesInFlight) {
    constexpr VkDeviceSize bufferSize = kSceneUniformGpuBytes;
    for (std::size_t i = 0; i < framesInFlight; ++i) {
        VulkanRendererGpu::CreateBuffer(
                physicalDevice, device, bufferSize,
                VK_BUFFER_USAGE_UNIFORM_BUFFER_BIT,
                VK_MEMORY_PROPERTY_HOST_VISIBLE_BIT | VK_MEMORY_PROPERTY_HOST_COHERENT_BIT,
                uniformBuffers[i], uniformBuffersMemory[i]);
        vkMapMemory(device, uniformBuffersMemory[i], 0, bufferSize, 0, &uniformBuffersMapped[i]);
    }
}
```

```text
Frame 0: CPU writes uniformBuffersMapped[0]  →  GPU reads descriptor set 0 (flight 0)
Frame 1: CPU writes uniformBuffersMapped[1]  →  GPU still reading flight 0 UBO — safe
```

### VulkanSceneUniformWriter——CPU 结构必须符合 std140

`WriteUniformBuffer` 调用 `VulkanSceneUniformWriter::Write`，把 `SceneRenderParams` 和解析后的光照按 GPU 布局打包，并对每个字段偏移做静态断言：

```cpp
// src/spark/render/scene/VulkanSceneUniformWriter.cpp (lines 15–42)
void VulkanSceneUniformWriter::Write(
        void* mappedUbo,
        const SceneRenderParams& scene,
        const ResolvedSceneLighting& lighting,
        const VkExtent2D swapchainExtent,
        /* ... */) const {
    using Ubo = SceneUniformGpu;
    static_assert(offsetof(Ubo, ambientSky) == 128);
    static_assert(sizeof(Ubo) == 656);
    std::memset(mappedUbo, 0, static_cast<std::size_t>(kSceneUniformGpuBytes));

    SceneUniformGpu u{};
    std::memcpy(u.viewProj, scene.viewProjection.m, sizeof(u.viewProj));
    u.lightDir[0] = lightDir.x;
    // ... shadow matrices, cluster grid, IBL — zeroed in Part II
}
```

CPU 打包没对齐会造成隐蔽的 bug——光照方向错了，却没有校验错误。

### 绘制前绑定描述符集

`VulkanSceneOpaquePass::Record` 每个通道绑定一次集合 0，然后用推送常量循环各次绘制，传递每个物体的数据：

```cpp
// src/spark/render/scene/VulkanSceneOpaquePass.cpp (lines 99–107)
    vkCmdBindDescriptorSets(
            commandBuffer,
            VK_PIPELINE_BIND_POINT_GRAPHICS,
            ctx.pipelineLayout,
            0,
            1,
            &ctx.descriptorSet,
            0,
            nullptr);
```

推送常量（`model` 矩阵、反照率）每次绘制更新，不必动描述符集。

## 2. 核心概念

### 描述符集布局

着色器声明：

```glsl
// shaders/scene_ubo.glsl
layout(std140, set = 0, binding = 0) uniform SceneUBO {
    mat4 viewProj;
    vec4 lightDir;
    // ...
} ubo;
```

CPU 创建匹配的 `VkDescriptorSetLayoutBinding`：

| binding | 类型 | 阶段 |
|---------|------|--------|
| 0 | `UNIFORM_BUFFER` | 顶点 + 片元 |
| 1 | `COMBINED_IMAGE_SAMPLER` | 片元（纹理——第 4 部分） |
| ... | 灯光、阴影 | 后面的部分 |

布局在创建**管线布局**时指定。

### std140 对齐

GLSL 的 `std140` 有严格的对齐规则：

- `vec3` 从 16 字节边界开始
- `mat4` 是 64 字节
- 结构体数组的步长凑到 16 字节的倍数

`VulkanSceneUniformWriter` 里的 CPU 结构必须完全一致——用静态断言或生成的头文件。第 3 部分会展开对齐规则。

### 每飞帧的统一缓冲

两帧在飞时，你需要**两块统一缓冲区域**——CPU 写第 N 帧，GPU 还在读第 N-1 帧：

```text
uniformBuffers[0]  ← written when currentFrame == 0
uniformBuffers[1]  ← written when currentFrame == 1
```

创建时映射一次（`HOST_VISIBLE`），等栅栏之后每帧 `memcpy`。

### 描述符池与集合

`VkDescriptorPool` 按布局分配 `VkDescriptorSet` 句柄。Spark 为每个飞帧下标创建一个集合，纹理变化时再更新绑定（第 4 部分）。

常见分配标志：`FREE_DESCRIPTOR_SET` 可选；池的大小要数上 UBO 和组合图像采样器槽位。

### 绘制前绑定

```cpp
vkCmdBindDescriptorSets(cmd, VK_PIPELINE_BIND_POINT_GRAPHICS, pipelineLayout, 0, 1, &descriptorSet, 0, nullptr);
```

集合下标 `0` 对应 GLSL 里的 `set = 0`。推送常量另用 `vkCmdPushConstants`——不属于描述符集。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 用在哪里。

### VulkanSceneDescriptors 拥有布局、池和集合

**概念：** 描述符集布局

**决策：** 一个类创建布局、统一缓冲、池和每飞帧的集合

**原因：** 绑定槽 0–9 一起演化；拆开会让布局和更新对不上。

**在 Spark 中：** `include/spark/render/scene/VulkanSceneDescriptors.hpp`。

### 第 2 部分只在绑定 0 放 SceneUBO 的必要字段

**概念：** std140 UBO

**决策：** `VulkanSceneUniformWriter` 填写 viewProj、相机、方向光、环境光

**原因：** 这些数据足够第 2 部分的受光立方体；阴影和簇绑定以后按同一模式加上。

**在 Spark 中：** `VulkanSceneUniformWriter.cpp` 加上 `scene_ubo.glsl`。

### 映射好的统一内存

**概念：** 每飞帧缓冲

**决策：** 初始化时 `vkMapMemory`；`UniformMapped(frameIndex)` 返回供 `memcpy` 的指针

**原因：** 避免每帧 `vkMapMemory`；一致的主机内存在写入后对 GPU 可见。

**在 Spark 中：** `VulkanSceneDescriptors::UniformMapped`。

### 描述符集在不透明通道里绑定

**概念：** 绘制前绑定

**决策：** `VulkanSceneOpaquePass::Record` 绑定 `sceneDescriptors.DescriptorSet(frameIndex)`

**原因：** 所有受光绘制共用这一帧的 UBO；每个物体的模型在绑定之后用推送常量。

**在 Spark 中：** `VulkanSceneOpaquePass.cpp`。

## 4. 实现走读

按顺序做。全书都在扩展同一套迷你引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章涉及的 Spark 文件

- `include/spark/render/scene/VulkanSceneDescriptors.hpp`
- `shaders/scene_ubo.glsl`
- `src/spark/render/scene/VulkanSceneUniformWriter.cpp`
- `src/spark/render/scene/VulkanSceneOpaquePass.cpp`

### 步骤 1——着色器 UBO 块

```glsl
// shaders/scene_ubo.glsl (lines 4–23, abbreviated)
layout(std140, set = 0, binding = 0) uniform SceneUBO {
    mat4 viewProj;
    vec4 lightDir;
    vec4 cameraPos;
    vec4 lightColor;
    vec4 ambientColor;
    // shadow matrices, clusters, IBL — later chapters
} ubo;
```

顶点着色器做乘法：`gl_Position = ubo.viewProj * worldPos`。

### 步骤 2——描述符类 API

```cpp
// VulkanSceneDescriptors.hpp (abbreviated)
class VulkanSceneDescriptors {
public:
    void CreateSetLayout(VkDevice device);
    void CreateUniformBuffers(VkPhysicalDevice physicalDevice, VkDevice device, std::uint32_t framesInFlight);
    void CreatePoolAndSets(VkDevice device, std::uint32_t framesInFlight, const BindingSources& sources);

    [[nodiscard]] VkDescriptorSet DescriptorSet(std::uint32_t frameIndex) const;
    [[nodiscard]] void* UniformMapped(std::uint32_t frameIndex) const;
};
```

### 步骤 3——每帧写入 uniform

`DrawFrame` 里 `WaitForCurrentFrameFence` 之后，Spark 调用 `WriteUniformBuffer(currentFrame)`，把解析后的光照和 `pendingScene.viewProjection` 拷进该飞帧下标对应的映射缓冲。

**跟着做：** 在 `VulkanRenderer.cpp` 里找到 `WriteUniformBuffer`，列出哪些 `SceneRenderParams` 字段喂给了 UBO。

### 步骤 4——在通道里绑定描述符集

```cpp
// VulkanSceneOpaquePass.cpp (after pipeline bind)
    vkCmdBindDescriptorSets(
            commandBuffer,
            VK_PIPELINE_BIND_POINT_GRAPHICS,
            ctx.pipelineLayout,
            0,
            1,
            &ctx.descriptorSet,
            0,
            nullptr);
```

### 步骤 5——给你的三角形准备最小 UBO

第 7 章没有变换的三角形，可以用**空的**管线布局，不带描述符。等你要加 `viewProj` 矩阵去移动网格时，再加一个 UBO 绑定——不要一上来就跳到十个绑定。

## 5. 与引擎其余部分的关系

**第 3 部分**深入 std140 和推送常量布局。**第 4 部分**在同一集合上增加绑定 1 的纹理数组。**第 9 部分**在更高的绑定上加阴影贴图采样器。

描述符让帧级着色器输入可以扩展，又不必每次绘制都重编译管线。

## 6. 陷阱与调试

- **布局不匹配**——着色器绑定 0 是 UBO，布局绑定 1 却是 COMBINED_IMAGE_SAMPLER。
- **写错飞帧缓冲**——灯光闪烁；只在等栅栏之后用 `currentFrame` 做下标。
- **std140 填充不对**——矩阵列错位；在 RenderDoc 里对比 CPU/GPU 布局。
- **忘了绑定集合**——垃圾数据，或默认的全零缓冲。

## 7. 练习

1. 打开 RenderDoc，抓一帧，在某次绘制处查看描述符集 0 的内容。
2. 两帧在飞时，Spark 分配多少块统一缓冲？
3. 为什么 `model` 用推送常量，`viewProj` 不用？
4. 列出 `VulkanSceneDescriptors` 注释里的绑定 0–3——哪些属于第 2 部分，哪些属于第 4 部分？

## 小结

描述符集把 CPU 拥有的缓冲接到着色器绑定上。Spark 在集合 0 绑定 0 的 `SceneUBO` 携带每帧的视图和光照；每飞帧一块缓冲避免和 GPU 竞态。每个通道绑定一次描述符集，再用推送常量发出携带每个物体数据的绘制。

---

下一章：[画出第一个三角形](07-first-triangle-chi.md)。
