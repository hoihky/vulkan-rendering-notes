# UV 映射

> **跟着做的里程碑：** 网格 UV 从 `Mesh::Vertex::texCoord` 经交错的 GPU 缓冲流到 `vTexCoord`，再进入 `texture(sceneTextures, vec3(uv, layer))`。

**本章你会学会：**

- 把二维纹理坐标和顶点数据一起存储并上传。
- 让 `VkVertexInputAttributeDescription` 对齐 GLSL 的 `layout(location = 2) in vec2`。
- 理解 UV 约定、平铺，以及基于导数的切线重建。
- 用 UV 调试视图在开光照之前验证纹理管线。

## 1. 要解决的问题

纹理是二维图像；网格表面是三维的。**UV 映射** 给每个顶点一个二维坐标 `(u, v)`，用来索引纹素。UV 错了会出现漂移、接缝或镜像材质——常常被误当成着色器或描述符的 bug。

Spark 把 glTF 和程序化网格上的 UV，经固定的交错顶点布局送进片元着色器。本章把资源制作、顶点缓冲打包和着色器采样接起来——贴图的几何这一半（色彩空间是第 5 章）。

### 不用行话解释 UV 映射

想象用花纸包一个礼盒：

- **三维盒子** 是你的网格表面。
- **二维包装纸** 是你的纹理图像。
- **UV 映射** 是那条指令：“盒子的角 A 用纸的这个角。”

每个顶点存一个二维坐标 `(u, v)`：

- `u = 0` 是纹理左缘；`u = 1` 是右缘。
- `v = 0` 通常是底边；`v = 1` 是顶边（DCC 工具的约定并不统一）。

GPU 在每个三角形上 **插值** UV。两个顶点正中间的像素，拿到的 UV 也在这两个顶点 UV 的正中间。片元着色器用这个 UV 去读纹素颜色。

```text
Vertex A: position (1,0,0), uv (0,0)  ─┐
Vertex B: position (2,0,0), uv (1,0)   ├─ triangle → rasterizer → fragment uv ≈ (0.5, 0.2)
Vertex C: position (1,1,0), uv (0,1)  ─┘
                                              ↓
                              texture(brick, uv) → orange pixel
```

没有 UV，`texture()` 就没有坐标——每个像素都会采到图像的同一个角（UV 为零时则是未定义行为）。

### UV 在哪里产生，又在哪里被消费

| 阶段 | 谁设置 UV | 格式 |
|-------|-------------|--------|
| Blender / Maya | 美术展开网格 | 导出在 glTF 的 `TEXCOORD_0` |
| glTF 导入 | `AppendPrimitive` 读 accessor | `Mesh::Vertex::texCoord` |
| GPU 上传 | `VulkanCustomMeshPool` memcpy | 交错的 `VkBuffer` |
| 顶点着色器 | 直通 | `out vec2 vTexCoord` |
| 片元着色器 | 采样 | `texture(sceneTextures, vec3(vTexCoord, layer))` |

砖纹看起来被拉长，去 Blender 里修 UV——不要在片元着色器里修。图案完全不见，就顺着导入 → 顶点布局 → 着色器 location 这条链查。

## 1b. 概念深入 — 顶点 UV 到着色器的路径

### 权威的 CPU 字段

每张刚体网格都把 UV 存在顶点记录上：

```cpp
// include/spark/scene/mesh/Mesh.hpp
struct Vertex {
    Vector3 position;
    Vector3 normal;
    Vector2 texCoord;   // primary UV set (glTF TEXCOORD_0)
    Vector2 texCoord1;  // secondary set (lightmaps, detail)
    Vector4 color;
    Vector4 tangent;    // xyz + handedness for normal mapping
};
```

glTF 导入从 accessor 索引 0 写入 `texCoord`。程序化网格（`CreateQuad`、砖纹）显式设置 UV——整张纹理包裹用 `(0,0)`–`(1,1)`。

### Vulkan 顶点属性 location 2

场景管线在 location 2 声明 `texCoord`，与 `scene.vert` 对齐：

```glsl
layout(location = 2) in vec2 inTexCoord;
layout(location = 0) out vec2 vTexCoord;
void main() {
    vTexCoord = inTexCoord;
    // ...
}
```

C++ 的 `VkVertexInputAttributeDescription` 和 GLSL 的 location 号一旦错位，位置仍能画对，UV 却变成垃圾——这是常见的“网格变成纯色”bug。

### 上传之后的场景层 UV 缩放

大纹理被适配进正方形 GPU 层时会留边。`Texture2D::GetSceneLayerUvScale()` 返回被占用的比例；提交把它抄到 `SceneDrawItem::textureUvScale`。着色器把插值后的 UV 乘上它，美术就填进层里可见的子矩形，而不是填进填充边。

### w = 0 时的切线回退

当 `tangent.xyz` 为零（没有 glTF 切线），`scene.frag` 用 `vTexCoord` 和世界位置的屏幕空间导数重建 TBN——UV 质量直接决定掠射角处法线贴图是否稳定。

## 2. 核心概念

### UV 坐标的定义

| 符号 | 典型范围 | 含义 |
|--------|-----------------|--------|
| `u` | 沿纹理宽度的 [0, 1] | 水平轴 |
| `v` | 沿纹理高度的 [0, 1] | 垂直轴 |

采样器 `addressMode` 为 `REPEAT` 时，[0, 1] 以外的值会 **重复**——砖墙可以平铺，不必复制顶点。

```text
Vertex (position, normal, texCoord)
    → rasterizer interpolates texCoord across triangle
        → fragment receives vTexCoord
            → texture(sampler, vec3(vTexCoord, layer))
```

### CPU 上的网格表示

刚体网格把 UV 存在 `Mesh::Vertex` 上：

```cpp
struct Vertex {
    Vector3 position;
    Vector3 normal;
    Vector2 texCoord;  // UV
};
```

蒙皮的 glTF 网格还会加上切线、关节、权重——UV 不变。导出器（Blender、glTF）定义 UV 岛；Spark 按原样导入。

### GPU 交错布局

`VulkanSceneVertexLayout` 把 UV 放在 20 个 float 步长里的第 6–7 个 float：

| Location | 属性 | 偏移（float） | 格式 |
|----------|-----------|-----------------|--------|
| 0 | position | 0 | `R32G32B32_SFLOAT` |
| 1 | normal | 3 | `R32G32B32_SFLOAT` |
| **2** | **texCoord** | **6** | **`R32G32_SFLOAT`** |
| 3 | tangent | 8 | `R32G32B32A32_SFLOAT` |
| 4–5 | joints、weights | 12–16 | `R32G32B32A32_SFLOAT` |

`VulkanScenePipeline.cpp` 和 `scene.vert` 必须在 location 2 上一致——第三部分讲过这份契约；这里关注的是 **UV 数值对贴图意味着什么**。

### 顶点着色器直通

```glsl
layout(location = 2) in vec2 inTexCoord;
layout(location = 3) out vec2 vTexCoord;

void main() {
    vTexCoord = inTexCoord;
    // ...
}
```

基础 UV 映射不在顶点着色器里做变换——缩放和偏移属于材质系统（Spark 直接用纹理；扩展引擎可以用推送常量加上 UV 变换）。

### 片元着色器采样

```glsl
vec2 uv = vTexCoord;
int layer = clamp(vTextureLayer, 0, 15);
vec4 tex = texture(sceneTextures, vec3(uv, float(layer)));
```

`texture()` 应用采样器过滤（线性）和地址包裹。**透视校正插值** 让 UV 在深度上保持一致——`vTexCoord` 不是 `flat` 时，GPU 硬件会处理这件事。

### UV 约定与垂直翻转

纹理坐标 **v = 0** 对应图像的一条水平边；**v = 1** 对应另一条。图像文件和 API 对哪条边是“顶”并不一致：

| 阶段 | 第 0 行的含义 |
|-------|---------------|
| glTF / Vulkan 图像上传（Spark 内存加载） | 图像顶部 |
| 开启翻转的 stb 默认文件加载 | 翻转之后的顶部 |
| 旧式 OpenGL | 常常底边 = 0 |

Spark 在第 1 章按加载路径写明翻转。反照率上下颠倒时，在 **加载或 UV 导出** 处修，不要在不理解整条管线的情况下在着色器里对 `v` 取负。

### 切线空间与法线贴图

法线贴图需要 **TBN 矩阵**（切线、副切线、法线）。Spark 把切线存成 `vec4`，`w` 是手性（+1 或 -1）。

切线缺失时，`scene.frag` 用屏幕空间导数重建 TBN：

```glsl
vec3 dp1 = dFdx(vWorldPos);
vec3 dp2 = dFdy(vWorldPos);
vec2 duv1 = dFdx(vTexCoord);
vec2 duv2 = dFdy(vTexCoord);
float det = duv1.x * duv2.y - duv1.y * duv2.x;
// build T, B from gradient chain rule
```

这要求表面上的 UV **连续**——接缝会破坏导数重建。做法线贴图的资源时，UV 岛要仔细展开。

### 天空 UV 的特例

程序化天空模式可能把 `vTexCoord.y` 当作从地面到地平线的渐变参数——不是纹理查找。等距柱状天空用 **视线** 重建（第三部分），不用网格 UV。通过 `push.skyMode` 弄清你的绘制走哪条路径。

### UV 调试可视化

在相信反照率之前：

```glsl
outColor = vec4(fract(vTexCoord), 0.0, 1.0);           // tiling check
outColor = vec4(vTexCoord.x, vTexCoord.y, 0.0, 1.0);   // raw UV
```

第 0 层放棋盘格纹理，接缝和缩放就一目了然。

## 3. 设计决策

下面每条决策都回指第 2 节的一个概念，并标出 Spark 落在哪里。

### UV 和位置在同一个绑定里

**概念：** 交错布局

**决策：** 单个顶点缓冲绑定 0，步长 80 字节

**原因：** 每个网格一次 `vkCmdBindVertexBuffers`；位置在前，变换对缓存友好。

**Spark 中：** `VulkanGpuMeshInterleaved.cpp` 的打包器。

### vec2 UV 用 location 2

**概念：** 顶点着色器直通

**决策：** 对齐 glTF 的 TEXCOORD_0 → location 2

**原因：** 刚体和蒙皮路径都稳定；六个属性统一。

**Spark 中：** `scene.vert` location 2。

### 采样器重复寻址

**概念：** [0,1] 以外的 UV

**决策：** `VK_SAMPLER_ADDRESS_MODE_REPEAT`

**原因：** 地形和墙面可以平铺，不必在 1.0 处裁 UV。

**Spark 中：** `CreateTextureSampler`。

### TBN 的导数回退

**概念：** 切线重建

**决策：** 切线长度接近零时走 `dFdx` / `dFdy`

**原因：** 没有切线的旧网格仍能得到近似法线贴图。

**Spark 中：** `scene.frag` 的法线贴图块。

### 不同贴图用不同的层

**概念：** 片元采样

**决策：** 反照率、法线、MR、自发光用不同的 `*MapLayer` 推送字段

**原因：** glTF 材质带的是分开的图像；同一数组，不同索引。

**Spark 中：** `ModelPushConstants` 的贴图层整数。

## 4. 实现走读

### 本章会碰到的 Spark 文件

- `include/spark/scene/mesh/Mesh.hpp`
- `include/spark/render/scene/VulkanSceneVertexLayout.hpp`
- `src/spark/render/gpu/VulkanGpuMeshInterleaved.cpp`
- `shaders/scene.vert`、`shaders/scene.frag`
- `src/spark/render/scene/VulkanScenePipeline.cpp`

### 步骤 1 — 给一个四边形制作 UV

做一个单位四边形，角为 (0,0)、(1,0)、(1,1)、(0,1)。用棋盘格绘制——应当在四边形上刚好铺一次。

### 步骤 2 — 核对缓冲打包

十六进制转储第一个顶点：下标 6–7 的 float 应与制作的 UV 一致。绘制后再和 RenderDoc 网格查看器比较。

### 步骤 3 — UV 渐变调试

把 `vTexCoord` 输出成颜色。旋转摄像机——渐变应贴在网格表面上（透视校正），而不是滑动。

### 步骤 4 — 带切线的法线贴图

加载带切线的 glTF。启用法线贴图层。和仅导数路径比较光照——看轮廓和 UV 接缝处的质量。

### 步骤 5 — REPEAT 测试

平面上的 UV 从 0 到 3。确认 REPEAT 采样器下出现三块平铺。

### 步骤 6 — 翻转诊断

纹理上下颠倒时，顺着这条链查：导出器 UV → CPU 加载翻转 → 采样。只修一个阶段。

## 5. 与引擎其余部分的衔接

第 **1–3** 章交付了图像和绑定；本章交付 **坐标**。第 **5** 章把采样到的 RGB 解释成 sRGB 反照率。第 **6** 章把光照结果乘上 UV 查到的反照率。

UV 错误看起来像光照错误——在 BRDF 之前先把 UV 调对。

## 6. 陷阱与调试

- **UV 调试全黑** — 属性 location 2 不匹配；UV 被读成零。
- **法线贴图有接缝** — UV 岛边界；导数 TBN 断开。
- **文字镜像** — DCC 工具里 UV 缩放为负，或导出时翻转了 U。
- **天空误用了网格 UV** — 等距柱状的 `skyMode` 路径不该用反照率 UV。
- **给 UV 加了 flat** — `vTexCoord` 绝不要用 `flat`（只给层索引用）。

## 7. 练习

1. 给单位立方体每个面做独立 UV——在一张纹理图集上核对六个区域。
2. 在顶点着色器里用推送常量 `vec2 uvScale` 实现 UV 缩放。
3. 在着色器里测量立方体边上的最大 UV 导数（`fwidth(vTexCoord)`）——什么时候 mip 才重要？
4. 从 Blender 用不同的 UV 展开导出同一网格——在棋盘格上比较。
5. 在 Blender 里画出 UV 线框并截图，和 Spark 的 `fract(vTexCoord)` 调试比较。

## 小结

UV 从 `Mesh::Vertex::texCoord` 经交错 GPU 缓冲到 `vTexCoord`，再作为 `vec3` 的前两个分量进入 `texture()`，第三分量是层。对齐顶点属性 location 2，遵守加载时的垂直翻转约定，开 PBR 之前先用伪彩色 UV 调试。法线贴图需要切线或导数重建——两者都依赖制作良好的 UV。

---

下一章：[色彩空间](05-color-space-chi.md)。
