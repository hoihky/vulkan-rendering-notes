# 粒子着色器

> **跟着做的里程碑：** 粒子渲染成面向摄像机的柔边圆盘。

**你将学到：**

- 说明 particle.vert 里公告板角点如何重建。
- 描述 particle.frag 里没有纹理的柔边圆盘 alpha。
- 把 C++ 的 ParticleUniformGpu 布局对上 GLSL 的 ParticleUBO std140。

## 1. 我们要解决的问题

每个粒子是一块**面向摄像机的四边形**，但你要的是圆的火和烟，不是硬纸板方块。着色器必须从中心点和角偏移重建世界位置，再沿径向淡出 alpha。

跟着做：对照 Record 的顶点打包循环，读 particle.vert 和 particle.frag。

## 1b. 概念深挖——particle.vert 与 particle.frag

### 公告板重建（顶点着色器）

```glsl
// shaders/particle.vert (lines 18–25)
void main() {
    vec3 right = normalize(cameraRight.xyz);
    vec3 up = normalize(cameraUp.xyz);
    vec3 worldPos = inPos + right * inCorner.x * inSize * 0.5
                          + up   * inCorner.y * inSize * 0.5;
    gl_Position = viewProj * vec4(worldPos, 1.0);
    vColor = inColor;
    vDisc = inCorner;
}
```

`inPos` 是粒子中心（六个顶点相同）。`inCorner` 是 Record 打包的四边形角（−1..1）。没有模型矩阵：粒子直接活在世界空间。

### 没有纹理的柔边圆盘（片元着色器）

```glsl
// shaders/particle.frag (lines 8–15)
void main() {
    float d = length(vDisc);
    float edge = 1.0 - smoothstep(0.82, 1.02, d);
    if (edge < 0.004) discard;
    outColor = vec4(vColor.rgb, vColor.a * edge);
}
```

从中心到边缘的径向淡出，近似圆形精灵。`discard` 丢掉完全透明的边缘像素。加法混合时 alpha 为零的片元加进去仍是零，但会浪费填充率，所以这一步重要。

### UBO 布局对齐 ParticleUniformGpu

```cpp
// VulkanParticlePass.hpp (lines 34–39) ↔ particle.vert ParticleUBO std140
struct ParticleUniformGpu {
    float viewProj[16]{};
    float cameraPos[4]{};
    float cameraRight[4]{};
    float cameraUp[4]{};
};
```

每个帧槽分配 256 字节 UBO；Record 在绑定前 `memcpy` 这个结构。没有推送常量：整条通道是一条管线加一个描述符集。

## 2. 核心概念

### 公告板顶点数学

顶点着色器用 UBO 里归一化的摄像机轴，把每个角放在 `center + right * corner.x * size * 0.5 + up * corner.y * size * 0.5`。

### 柔边圆盘片元

片元着色器把角 UV 当成单位圆盘，用 smoothstep 从中心到边缘做 alpha，并丢掉低于阈值的片元。没有纹理也能得到圆粒子。

### UBO 布局 std140

ParticleUBO：mat4 viewProj、vec4 cameraPos、vec4 cameraRight、vec4 cameraUp。绑定 0，只在顶点阶段。

### 不采样纹理

Afire 的粒子是程序化的彩色圆盘。颜色来自插值后的逐顶点 inColor。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Afire 在哪里用它。

### 在顶点着色器里展开，不用几何着色器

**概念：** 公告板顶点数学

**决定：** 在顶点着色器里展开，不用几何着色器

**原因：** 有些移动路径没有几何着色器；显式三角形更可移植。

**Afire 中：** `shaders/particle.vert` 的 main

### smoothstep + discard

**概念：** 柔边圆盘片元

**决定：** smoothstep + discard

**原因：** 方形四边形变成圆形辉光，不需要 alpha 纹理。通道少一个采样器。

**Afire 中：** `shaders/particle.frag` 的边缘淡出

### 单一统一缓冲绑定

**概念：** UBO 布局 std140

**决定：** 单一统一缓冲绑定

**原因：** viewProj 和摄像机基向量每帧为所有粒子更新一次。

**Afire 中：** `ParticleUniformGpu` 对齐 GLSL 块

### 只用顶点色

**概念：** 不采样纹理

**决定：** 只用顶点色

**原因：** 预设调节起始 / 结束 Vector4；GPU 用径向边缘乘 alpha。

**Afire 中：** `SceneParticleInstance::color`

## 4. 实现走读

按顺序做这些步骤。全书都在扩展同一套小引擎；Afire 是你可以构建、运行、对照差异的参考实现。

### 本章涉及的 Afire 文件

- `shaders/particle.vert`
- `shaders/particle.frag`
- `src/afire/render/sprites2d/VulkanParticlePass.cpp`

### 步骤 1——读顶点着色器输入和 UBO

*属性、ParticleUBO、公告板世界位置。*

```glsl
// shaders/particle.vert (lines 1–25)
#version 450

layout(location = 0) in vec3 inPos;
layout(location = 1) in vec4 inColor;
layout(location = 2) in float inSize;
layout(location = 3) in vec2 inCorner;

layout(std140, set = 0, binding = 0) uniform ParticleUBO {
    mat4 viewProj;
    vec4 cameraPos;
    vec4 cameraRight;
    vec4 cameraUp;
};

layout(location = 0) out vec4 vColor;
layout(location = 1) out vec2 vDisc;

void main() {
    vec3 right = normalize(cameraRight.xyz);
    vec3 up = normalize(cameraUp.xyz);
    vec3 worldPos = inPos + right * inCorner.x * inSize * 0.5 + up * inCorner.y * inSize * 0.5;
    gl_Position = viewProj * vec4(worldPos, 1.0);
    vColor = inColor;
    vDisc = inCorner;
}
```

### 步骤 2——读片元柔边圆盘

*径向边缘淡出，并 discard 方形四边形的角。*

```glsl
// shaders/particle.frag (lines 1–15)
#version 450

layout(location = 0) in vec4 vColor;
layout(location = 1) in vec2 vDisc;

layout(location = 0) out vec4 outColor;

void main() {
    float d = length(vDisc);
    float edge = 1.0 - smoothstep(0.82, 1.02, d);
    if (edge < 0.004) {
        discard;
    }
    outColor = vec4(vColor.rgb, vColor.a * edge);
}
```

### 步骤 3——对齐 C++ UBO 打包

*把 viewProj 和摄像机基向量 memcpy 进 ParticleUniformGpu。*

```cpp
// src/afire/render/sprites2d/VulkanParticlePass.cpp (lines 346–360)
    ParticleUniformGpu ubo{};
    std::memcpy(ubo.viewProj, scene.viewProjection.m, sizeof(ubo.viewProj));
    ubo.cameraPos[0] = scene.cameraPositionWorld.x;
    ubo.cameraPos[1] = scene.cameraPositionWorld.y;
    ubo.cameraPos[2] = scene.cameraPositionWorld.z;
    ubo.cameraPos[3] = 0.0F;
    ubo.cameraRight[0] = scene.particleCameraRight.x;
    ubo.cameraRight[1] = scene.particleCameraRight.y;
    ubo.cameraRight[2] = scene.particleCameraRight.z;
    ubo.cameraRight[3] = 0.0F;
    ubo.cameraUp[0] = scene.particleCameraUp.x;
    ubo.cameraUp[1] = scene.particleCameraUp.y;
    ubo.cameraUp[2] = scene.particleCameraUp.z;
    ubo.cameraUp[3] = 0.0F;
    std::memcpy(uniformBuffersMapped[frameIndex], &ubo, sizeof(ParticleUniformGpu));
```

### 步骤 4——把顶点属性对上 GLSL location

*VkVertexInputAttributeDescription：位置、颜色、尺寸、角。*

```cpp
// src/afire/render/sprites2d/VulkanParticlePass.cpp (lines 214–236)
    constexpr std::uint32_t kStride = sizeof(float) * kParticleFloatsPerVertex;
    VkVertexInputBindingDescription bind{};
    bind.binding = 0;
    bind.stride = kStride;
    bind.inputRate = VK_VERTEX_INPUT_RATE_VERTEX;

    VkVertexInputAttributeDescription attrs[4]{};
    attrs[0].binding = 0;
    attrs[0].location = 0;
    attrs[0].format = VK_FORMAT_R32G32B32_SFLOAT;
    attrs[0].offset = 0;
    attrs[1].binding = 0;
    attrs[1].location = 1;
    attrs[1].format = VK_FORMAT_R32G32B32A32_SFLOAT;
    attrs[1].offset = sizeof(float) * 3;
    attrs[2].binding = 0;
    attrs[2].location = 2;
    attrs[2].format = VK_FORMAT_R32_SFLOAT;
    attrs[2].offset = sizeof(float) * 7;
    attrs[3].binding = 0;
    attrs[3].location = 3;
    attrs[3].format = VK_FORMAT_R32G32_SFLOAT;
    attrs[3].offset = sizeof(float) * 8;
```

### 步骤 5——实验：硬边

临时把 particle.frag 里的 smoothstep 换成 step。看方块四边形，然后改回去。

### 步骤 6——实验：过大的公告板

在顶点着色器输出里把 inSize 加倍做调试。确认所有粒子都从中心均匀放大。

## 5. 与引擎其余部分如何衔接

**Vulkan 粒子通道**加载 SPIR-V 模块并设置顶点属性。**混合与深度状态**把片元 alpha 和加法混合合在一起。将来的 **GPU 粒子路线图**可能把展开挪到 SSBO 加程序化顶点着色器。

## 6. 陷阱与调试

- **UBO 里的 cameraRight / Up 没归一化**——公告板歪斜；提交会归一化基向量。
- **std140 填充不匹配**——mat4 加三个 vec4 要对齐仔细；比较 C++ 结构体大小和 GLSL。
- **discard 太狠**——边缘阈值 0.004 会吃掉淡光晕；按美术调 smoothstep 范围。
- **角的范围**——角是 ±1；顶点着色器里尺寸减半必须符合美术对尺寸的预期。

## 7. 练习

1. 只在片元里把粒子染成蓝色，确认颜色插值有效。
2. 加宽 smoothstep 带，截一张更软和更硬边缘的对比。
3. 打印 `sizeof(ParticleUniformGpu)`，核对 UBO 分配大小。
4. 把 UBO 里的 `cameraRight` 置零，描述公告板如何塌掉。
5. 把角范围从 ±1 改成 ±0.5，看对圆盘尺寸的影响。

## 小结

particle.vert 从中心加角偏移做公告板；particle.frag 做径向 alpha 淡出；UBO 每帧提供 viewProj 和摄像机基向量。

---

下一章：[混合与深度状态](06-blend-depth-chi.md)。
