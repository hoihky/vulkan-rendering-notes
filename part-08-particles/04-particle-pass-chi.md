# Vulkan 粒子通道

> **跟着做的里程碑：** RenderDoc 里能看到粒子绘制，顶点步长正确，管线是加法的。

**你将学到：**

- 说明 VulkanParticlePass 的资源创建：着色器、UBO、主机可见顶点缓冲。
- 解释 CPU 侧如何从 SceneParticleInstance 展开成四边形顶点数据。
- 指出 Record 里的提前返回条件和缓冲容量限制。

## 1. 我们要解决的问题

受光网格管线假设刚体变换和材质描述符。粒子需要**公告板展开、加法混合，以及轻量顶点格式**。这些捆进 `VulkanParticlePass`，而不是在场景绘制里写特例。

跟着做：顺着 Record，从 `scene.particles` 经 scratchVertices 到 `vkCmdDraw`。

## 1b. 概念深挖——VulkanParticlePass::Record

### 主机可见的 10 MB 顶点环

```cpp
// src/spark/render/sprites2d/VulkanParticlePass.cpp (lines 13–15, 106–117)
constexpr VkDeviceSize kParticleVertexBytes = 10 * 1024 * 1024;
constexpr std::uint32_t kParticleFloatsPerVertex = 10;
// CreateBuffer(... HOST_VISIBLE | HOST_COHERENT, vertexBuffer, vertexBufferMemory);
// vkMapMemory → vertexMapped (persistent map for the pass lifetime)
```

没有暂存缓冲。Record 每帧把展开后的顶点直接 memcpy 进已映射的环。10 个 float × 6 个顶点 × 8192 个粒子，最坏大约 1.9 MB，远低于容量。

### CPU 展开四边形，一次绘制

```cpp
// Record (lines 362–412)
const float corners[4][2] = { {-1,-1}, {1,-1}, {1,1}, {-1,1} };
const std::uint32_t idx0[] = {0, 1, 2, 0, 2, 3};
for (std::size_t pi = 0; pi < nPart; ++pi) {
    const SceneParticleInstance& p = scene.particles[pi];
    for (int t = 0; t < 6; ++t) {
        // push: pos.xyz, color.rgba, size, corner.xy  (10 floats)
    }
}
std::memcpy(vertexMapped, scratchVertices.GetData(), vbBytes);
vkCmdDraw(commandBuffer, vertCount, 1, 0, 0);
```

每个粒子变成六个顶点（两个三角形）。顶点布局：location 0 = 中心位置，1 = 颜色，2 = 尺寸，3 = 角偏移（−1..1）。顶点着色器用中心加摄像机轴重建世界角点。

### 提前返回的守卫

`!sceneParamsValid`、管线为空、`scene.particles` 为空，或 `nPart` 同时超出 `MaxParticles` 和缓冲容量（`maxByBuffer = vertexCapacityBytes / (40 * 4)`）时，Record 立刻返回。

## 2. 核心概念

### 主机可见顶点环

Spark 把一块 10 MB 的主机一致顶点缓冲映射一次。Record 每帧 memcpy 展开后的四边形，粒子不做暂存拷贝，也不用设备本地缓冲。

### CPU 四边形展开

每个 SceneParticleInstance 变成六个顶点（两个三角形）。每个顶点携带中心位置、颜色、尺寸，以及角偏移（公告板角，-1..1）。

### 10 个 float 的顶点布局

position(3) + color(4) + size(1) + corner(2) = 每个顶点 10 个 float，对齐 VkVertexInputAttributeDescription。

### 每帧 UBO

ParticleUniformGpu 持有 viewProj、cameraPos、cameraRight、cameraUp。飞行中的每一帧一个描述符集。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 在哪里用它。

### HOST_VISIBLE | HOST_COHERENT 顶点缓冲

**概念：** 主机可见顶点环

**决定：** HOST_VISIBLE | HOST_COHERENT 顶点缓冲

**原因：** 粒子数量变化很大；这个规模下 memcpy 比环形缓冲的设备上传更简单。

**Spark 中：** `VulkanParticlePass::CreateGpuResources` 的顶点缓冲

### 在 Record 展开，不在着色器里

**概念：** CPU 四边形展开

**决定：** 在 Record 展开，不在着色器里

**原因：** 带 SSBO 的程序化顶点着色器是以后的事；Spark 选显式展开，为了清楚，也更安全于 MoltenVK。

**Spark 中：** `VulkanParticlePass::Record` 的 scratchVertices 循环

### 四个属性 location

**概念：** 10 个 float 的顶点布局

**决定：** 四个属性 location

**原因：** 角偏移让顶点着色器不用实例化 API 就能重建公告板。所有顶点一次 `vkCmdDraw`。

**Spark 中：** `kParticleFloatsPerVertex = 10`

### 飞行中每帧一个描述符集

**概念：** 每帧 UBO

**决定：** 飞行中每帧一个描述符集

**原因：** 避免统一缓冲写入的 GPU 竞争。模式和场景描述符一样。

**Spark 中：** Record 里的 `uniformBuffers[frameIndex]`

## 4. 实现走读

按顺序做这些步骤。全书都在扩展同一套小引擎；Spark 是你可以构建、运行、对照差异的参考实现。

### 本章涉及的 Spark 文件

- `include/spark/render/sprites2d/VulkanParticlePass.hpp`
- `src/spark/render/sprites2d/VulkanParticlePass.cpp`

### 步骤 1——读通道公开 API

*CreateGpuResources、CreateGraphicsPipeline、Record。*

```cpp
// include/spark/render/sprites2d/VulkanParticlePass.hpp (lines 13–31)
/** GPU particle billboards rendered into the HDR pass. */
class VulkanParticlePass {
public:
    void CreateGpuResources(
            VkPhysicalDevice physicalDevice,
            VkDevice device,
            std::uint32_t framesInFlight,
            const VulkanSpvShaderLoader& shaders);
    void DestroyGpuResources(VkDevice device);

    void CreateGraphicsPipeline(VkDevice device, VkRenderPass hdrRenderPass);
    void DestroyGraphicsPipeline(VkDevice device);

    void Record(
            VkCommandBuffer commandBuffer,
            std::uint32_t frameIndex,
            VkExtent2D extent,
            const SceneRenderParams& scene,
            bool sceneParamsValid) const;
```

### 步骤 2——创建 GPU 资源

*描述符布局、池、每帧 UBO 缓冲。*

```cpp
// src/spark/render/sprites2d/VulkanParticlePass.cpp (lines 19–40)
void VulkanParticlePass::CreateGpuResources(
        const VkPhysicalDevice physicalDevice,
        const VkDevice device,
        const std::uint32_t framesInFlight,
        const VulkanSpvShaderLoader& shaders) {
    if (device == VK_NULL_HANDLE) {
        return;
    }

    VkDescriptorSetLayoutBinding uboBinding{};
    uboBinding.binding = 0;
    uboBinding.descriptorType = VK_DESCRIPTOR_TYPE_UNIFORM_BUFFER;
    uboBinding.descriptorCount = 1;
    uboBinding.stageFlags = VK_SHADER_STAGE_VERTEX_BIT;

    VkDescriptorSetLayoutCreateInfo dslInfo{};
    dslInfo.sType = VK_STRUCTURE_TYPE_DESCRIPTOR_SET_LAYOUT_CREATE_INFO;
    dslInfo.bindingCount = 1;
    dslInfo.pBindings = &uboBinding;
    if (vkCreateDescriptorSetLayout(device, &dslInfo, nullptr, &descriptorSetLayout) != VK_SUCCESS) {
        throw std::runtime_error("vkCreateDescriptorSetLayout (particle) failed");
    }
```

### 步骤 3——加载粒子着色器

*从着色器加载器读 particle.vert.spv 和 particle.frag.spv。*

```cpp
// src/spark/render/sprites2d/VulkanParticlePass.cpp (lines 119–122)
    const Array<char> pv = shaders.ReadSpvFile("particle.vert.spv");
    const Array<char> pf = shaders.ReadSpvFile("particle.frag.spv");
    vertModule = shaders.CreateShaderModule(pv);
    fragModule = shaders.CreateShaderModule(pf);
```

### 步骤 4——研究 Record 的提前返回和上限

*空则跳过；按 MaxParticles 和顶点缓冲容量夹取数量。*

```cpp
// src/spark/render/sprites2d/VulkanParticlePass.cpp (lines 322–344)
void VulkanParticlePass::Record(
        const VkCommandBuffer commandBuffer,
        const std::uint32_t frameIndex,
        const VkExtent2D extent,
        const SceneRenderParams& scene,
        const bool sceneParamsValid) const {
    if (!sceneParamsValid || pipeline == VK_NULL_HANDLE || vertexMapped == nullptr ||
        frameIndex >= descriptorSets.GetSize() || scene.particles.IsEmpty()) {
        return;
    }

    const std::size_t maxByBuffer =
            static_cast<std::size_t>(vertexCapacityBytes / (sizeof(float) * kParticleFloatsPerVertex)) / 4U;
    std::size_t nPart = scene.particles.GetSize();
    if (nPart > static_cast<std::size_t>(SceneRenderParams::MaxParticles)) {
        nPart = static_cast<std::size_t>(SceneRenderParams::MaxParticles);
    }
    if (nPart > maxByBuffer) {
        nPart = maxByBuffer;
    }
    if (nPart == 0) {
        return;
    }
```

### 步骤 5——顺着四边形展开和绘制

*建 scratchVertices，memcpy 到已映射顶点缓冲，绑管线，vkCmdDraw。*

```cpp
// src/spark/render/sprites2d/VulkanParticlePass.cpp (lines 362–412)
    scratchVertices.Clear();
    const float corners[4][2] = { {-1.0F, -1.0F}, {1.0F, -1.0F}, {1.0F, 1.0F}, {-1.0F, 1.0F}};
    const std::uint32_t idx0[] = {0, 1, 2, 0, 2, 3};
    for (std::size_t pi = 0; pi < nPart; ++pi) {
        const SceneParticleInstance& p = scene.particles[pi];
        for (int t = 0; t < 6; ++t) {
            const int k = static_cast<int>(idx0[t]);
            scratchVertices.PushBack(p.position.x);
            scratchVertices.PushBack(p.position.y);
            scratchVertices.PushBack(p.position.z);
            scratchVertices.PushBack(p.color.x);
            scratchVertices.PushBack(p.color.y);
            scratchVertices.PushBack(p.color.z);
            scratchVertices.PushBack(p.color.w);
            scratchVertices.PushBack(p.size);
            scratchVertices.PushBack(corners[k][0]);
            scratchVertices.PushBack(corners[k][1]);
        }
    }

    const VkDeviceSize vbBytes = sizeof(float) * static_cast<VkDeviceSize>(scratchVertices.GetSize());
    std::memcpy(vertexMapped, scratchVertices.GetData(), static_cast<std::size_t>(vbBytes));

    VkViewport viewport{};
    viewport.x = 0.0F;
    viewport.y = 0.0F;
    viewport.width = static_cast<float>(extent.width);
    viewport.height = static_cast<float>(extent.height);
    viewport.minDepth = 0.0F;
    viewport.maxDepth = 1.0F;
    vkCmdSetViewport(commandBuffer, 0, 1, &viewport);

    VkRect2D fullScissor{};
    VulkanScreenUiClip::BindScenePassScissor(commandBuffer, &scene, extent, fullScissor);

    vkCmdBindPipeline(commandBuffer, VK_PIPELINE_BIND_POINT_GRAPHICS, pipeline);
    vkCmdBindDescriptorSets(
            commandBuffer,
            VK_PIPELINE_BIND_POINT_GRAPHICS,
            pipelineLayout,
            0,
            1,
            &descriptorSets[frameIndex],
            0,
            nullptr);

    const VkDeviceSize vbOff = 0;
    vkCmdBindVertexBuffers(commandBuffer, 0, 1, &vertexBuffer, &vbOff);

    const std::uint32_t vertCount = static_cast<std::uint32_t>(scratchVertices.GetSize() / kParticleFloatsPerVertex);
    vkCmdDraw(commandBuffer, vertCount, 1, 0, 0);
```

### 步骤 6——RenderDoc 抓帧

确认精灵之后有一次绘制；绑定的顶点缓冲步长为 40 字节（10 个 float）。

## 5. 与引擎其余部分如何衔接

**收集粒子**填入输入数组。**粒子着色器**解释这 10 个 float 的顶点布局。**混合与深度状态**在 CreateGraphicsPipeline 里配置。**帧图**在 HDR 子通道内部调用 Record。

## 6. 陷阱与调试

- **sceneParamsValid 为 false**——Record 立刻返回；检查提交是否跑过。
- **顶点缓冲溢出**——nPart 按缓冲字节 /（10 个 float × 每个粒子 6 个顶点）夹取。
- **缩放后管线为空**——HDR 渲染通道变了就要重建管线。
- **忘了恢复裁剪**——Record 用 VulkanScreenUiClip；绘制之后必须恢复。

## 7. 练习

1. 算 10 MB 缓冲里，每个粒子 6 个顶点 × 10 个 float，最多能放多少粒子。
2. 对一帧很重的发射器，记下传给 `vkCmdDraw` 的 `vertCount`。
3. 抓 RenderDoc：确认粒子管线和场景光照管线不是同一条。
4. 强制 `scene.particles.IsEmpty()`，确认 `Record` 提前返回。
5. 按顺序列出一个展开后顶点的 10 个 float。

## 小结

VulkanParticlePass 映射一块主机可见顶点缓冲，在 Record 时把每个粒子展开成六个顶点，写入每帧 UBO，并向 HDR 子通道发出一次 vkCmdDraw。

---

下一章：[粒子着色器](05-particle-shaders-chi.md)。
