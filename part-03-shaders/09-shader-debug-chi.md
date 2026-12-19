# 调试着色器

> **跟着做的里程碑：** 你有一套可重复的工作流：编译错误用 glslang，管线/描述符不匹配用校验层，像素真相用 RenderDoc。

**你将学会：**

- 把着色器 bug 分到编译时、录制时和 GPU 执行。
- 在 Afire 的场景通道上使用校验层和 RenderDoc。
- 用着色器调试可视化，又不把临时代码永久留在仓库里。

## 1. 要解决的问题

着色器 bug 痛苦，因为 GPU 是黑盒。症状含糊：“黑屏”“颜色不对”“闪烁”。失败可能在：

1. **编译时**——GLSL 语法，或阶段之间链接不匹配
2. **创建管线时**——SPIR-V 与顶点布局或推送区间不符
3. **录制时**——描述符错了，推送常量没更新
4. **执行时**——数学错误、空间错了、伽马错了

专业调试用**分层工具**——每一层推翻一种假设。本章围绕 Afire 的 `scene.vert` / `scene.frag` 做清单，让每一类 bug 花分钟，不花一下午。

### 着色器调试的四层（入门）

屏幕不对时，**从上到下**查——不要一上来就重写 BRDF 数学。

| 层 | 工具 | 回答的问题 |
|-------|------|-------------------|
| **1. 编译** | `glslangValidator`、CMake 构建 | GLSL 能编译成 SPIR-V 吗？ |
| **2. 管线** | Vulkan 校验层 | 管线与顶点布局、渲染通道、推送大小匹配吗？ |
| **3. 绑定** | 校验 + RenderDoc | 描述符、推送常量、缓冲绑定对了吗？ |
| **4. 数学** | RenderDoc 像素历史、调试色 | 着色器逻辑错了吗？ |

```text
Black screen workflow:
  1. Did CMake build .spv? (layer 1)
  2. Any validation error on vkCmdDraw? (layer 2–3)
  3. RenderDoc: is draw call present? Pipeline bound? (layer 3)
  4. Replace outColor = vec4(1,0,0,1) in frag (layer 4)
```

**调试可视化技巧：** 临时输出纯色或把 `vTexCoord` 当成 RGB。纯红出现了，管线和绑定就是好的——bug 在光照数学。仍然是黑的，问题更早。

**给初学者的 RenderDoc：** 抓一帧，找到你网格的 `vkCmdDrawIndexed`，检查绑定的顶点缓冲、推送常量，以及某个像素上的片元着色器输出。

## 1b. 概念深入——端到端调试 scene.vert / scene.frag

### 第 1 层——编译确切的翻译单元

场景着色器拉入多个包含——始终用和 CMake 相同的标志编译：

```bash
glslangValidator -V --target-env vulkan1.0 -Ishaders shaders/scene.vert -o /tmp/scene.vert.spv
glslangValidator -V --target-env vulkan1.0 -Ishaders shaders/scene.frag -o /tmp/scene.frag.spv
```

常见失败：缺 `-Ishaders`（打不开 `scene_ubo.glsl`）、`ubo` 未定义（包含顺序错）、绑定重复（忘了包含守卫）。在启动 AfireDemo 之前于编译时修好。

### 第 2 层——验证布局契约

绘制调试之前，三份大小证明必须通过：

| 契约 | 证明 | 错了的症状 |
|----------|-------|------------------|
| UBO | `sizeof(SceneUniformGpu) == 656` | 阴影剪切、太阳颜色不对 |
| 推送 | `sizeof(ModelPushConstants) == 348` | 变换 / 贴图层搅乱 |
| 顶点 | 80 字节步长，location 0–7 | 网格炸开、UV 漂 |

校验层会标出推送大小不匹配（`VUID-vkCmdPushConstants-*`）和顶点 location 缺口（`VUID-VkGraphicsPipelineCreateInfo-pVertexInput-*`）。

### 第 3 层——RenderDoc 场景通道清单

对不透明通道里的一次 `vkCmdDrawIndexed`，按顺序核对：

1. **管线**——`pipelineLit`、`pipelineSky` 还是 `pipelineLitTransparent`
2. **描述符集 0**——UBO 绑定 0，`sceneTextures` 绑定 1，蒙皮 SSBO 绑定 2（仅蒙皮）
3. **推送常量**——前 64 字节是 `model` 矩阵；`textureLayer` 在偏移 68；`shadingModel` 在偏移 104
4. **顶点输入**——按网格类型是六个或八个属性

### 第 4 层——在 scene.frag 里做外科式调试输出

临时替换 `main()` 函数体——每次改完重编 SPIR-V：

```glsl
// Normal visualization
outColor = vec4(normalize(vNormal) * 0.5 + 0.5, 1.0);

// UV visualization
outColor = vec4(vTexCoord0, 0.0, 1.0);

// Push constant reach test
if (push.shadingModel == 99) outColor = vec4(1.0, 0.0, 1.0, 1.0);
```

纯洋红出现了但 PBR 是黑的，绑定和管线就是好的——把 `#include "clustered_lights.glsl"` 注释掉，只用 `ubo.lightDir` 的方向太阳来隔离光照。

### 过期的 SPIR-V——沉默的第零层

编译成功了调试色却从不出现，就把 `${CMAKE_BINARY_DIR}/shaders/` 里 `.spv` 的时间戳和你改过的 `.glsl` 比一比。包含文件缺 CMake DEPENDS 是最常见原因——碰一下 `scene.frag`，或跑 `cmake --build . --target AfireShaders` 做干净构建。

### 逐步 RenderDoc 抓帧指南（Afire）

**RenderDoc** 是免费的 GPU 调试器。它录下一帧 Vulkan 命令，让你检查每次绘制、绑定的缓冲、着色器和像素输出——像 GPU 的时光机。

**“抓帧指南”是什么意思：** 编号步骤，从“看起来不对”走到“我能精确看到哪次 `vkCmdDrawIndexed` 失败，以及着色器收到了什么数据”。

#### 一次性设置（macOS / Linux）

1. 安装 [RenderDoc](https://renderdoc.org/)（1.29+ 经 MoltenVK 在 Apple Silicon 上支持 Vulkan）。
2. 用 **Debug** 或 **RelWithDebInfo** 构建 Afire，这样有校验层和符号。
3. 启动 RenderDoc → **File → Launch Application**。
4. **Executable：** 演示二进制的路径（例如 `build/bin/ThreeDDemo`）。
5. **Working directory：** Afire 仓库根（相对资源路径才能解析）。
6. **Environment：** 如果引擎内没开，可选 `VK_INSTANCE_LAYERS=VK_LAYER_KHRONOS_validation`。

#### 抓一帧

1. 点 **Launch**——演示窗口在 RenderDoc 的钩子里打开。
2. 复现 bug（黑网格、纹理不对等）。
3. 按 **F12**（默认）或在 RenderDoc 叠层里点 **Capture Frame**——保存 `.rdc` 文件。
4. 抓帧自动在事件浏览器里打开。

#### 导航到你的绘制调用

```text
Event Browser (left)
  └── Queue 0
        └── vkQueueSubmit
              └── Command Buffer N
                    ├── vkCmdBeginRenderPass  (HDR scene pass)
                    ├── vkCmdBindPipeline     (pipelineLit)
                    ├── vkCmdBindDescriptorSets (set 0)
                    ├── vkCmdPushConstants
                    └── vkCmdDrawIndexed      ← select this
```

**Afire 的提示：**

- 在搜索框输入 `DrawIndexed` 过滤事件。
- 天空绘制用 `pipelineSky`；不透明网格用 `pipelineLit`；粒子用另一条管线。
- 一帧多次绘制——选 **Pipeline** 名字与你关心的通道匹配的那次。

#### 检查管线状态（第 3 层）

选中一次 `vkCmdDrawIndexed`，打开 **Pipeline State** 页：

| 页 | Afire 场景通道要核对什么 |
|-----|-------------------------------------|
| **Vertex Input** | location 0–2（刚体）或 0–7（蒙皮）；自定义池步长 80 字节 |
| **Shader Stages** | `scene.vert` + `scene.frag` 的 SPIR-V；点 **Edit** 看反汇编 |
| **Descriptor Sets** | 集合 0：UBO（绑定 0）、`sceneTextures`（1）、蒙皮 SSBO（蒙皮时为 2） |
| **Push Constants** | 偏移 0 是 `model` 矩阵；第 68 字节是 `textureLayer`；104 是 `shadingModel` |

红色高亮表示绑定的资源为空或不兼容——描述符没更新时很常见。

#### 检查网格数据

1. **Mesh Output** 页 → 在预览上点一个顶点。
2. 看 **VS Input** 属性：位置、法线、UV、关节索引（蒙皮）。
3. **VS Output** / **PS Input**：到达片元着色器的插值变量。

VS Input 位置看起来对，但 VS Output 的 `gl_Position` 在屏幕外，就怀疑 `ubo.viewProj` 或 `push.model`。

#### 像素调试（第 4 层）

1. **Texture Viewer** 页 → 在网格上点一个像素。
2. **History** 显示哪次绘制写了这个像素（被挡住时有用）。
3. **Debug** 选择器 → 选 **PS Output**，看混合之前的最终片元颜色。
4. 打开 **Highlight Drawcall**，只看选中绘制的几何。

**“黑网格”工作流：**

```text
1. Is there a DrawIndexed for your mesh?  → No: submit/cull bug (CPU)
2. Pipeline bound?                        → No: record order bug
3. Push model matrix sane?                → No: SceneSubmit transform
4. textureLayer = -1 but expecting map?   → Material submit / upload
5. PS output black but VS OK?             → lighting math — try debug color in frag
```

#### 导出与分享

**File → Export** 保存 `.rdc` 给同事。抓帧包含着色器和缓冲——附在 bug 报告上就不必在本地复现。

## 2. 核心概念

### 第 1 层：离线编译（glslangValidator）

在跑应用之前抓住语法和类型错误：

```bash
glslangValidator -V --target-env vulkan1.0 -Ishaders shaders/scene.frag -o /tmp/scene.frag.spv
```

| 错误类 | 例子消息 | 修法 |
|-------------|-----------------|-----|
| 语法 | `error: syntax error` | GLSL 里的行号 |
| 包含 | `cannot find include file` | 加上 `-Ishaders` |
| 链接（创建管线） | 插值不匹配 | 对齐顶点 out / 片元 in |
| 绑定 | 重复的 `binding` | 包含守卫或合并布局 |

CMake 会自动跑这个——`AfireShaders` 失败时**读构建输出**。

### 第 2 层：校验层

在 Afire 开发构建里启用（`VK_LAYER_KHRONOS_validation`）。与着色器相关的类别：

| 消息主题 | 常常意味着 |
|---------------|-------------|
| `VUID-VkGraphicsPipelineCreateInfo-*` | 顶点输入与着色器 location |
| `VUID-vkCmdPushConstants-*` | 大小/阶段不匹配 |
| `VUID-vkCmdDraw-*` | 绑定的管线/布局/描述符不对 |
| `UNASSIGNED-CoreValidation-Shader-*` | 接口没被消费 |

校验抓住的是**录制时**的错误。它抓不住 `normalize(zeroVector)` 或光照方向符号错了。

### 第 3 层：RenderDoc 抓帧

[RenderDoc](https://renderdoc.org/) 抓一帧：每次绘制、管线状态、描述符、推送常量、网格输入。

工作流：

1. 经 RenderDoc 启动 `AfireDemo`
2. 抓帧（F12 或触发）
3. 事件浏览器 → 选场景网格的 `vkCmdDrawIndexed`
4. 检查：
   - **Pipeline State** → 着色器反汇编、推送常量十六进制
   - **Mesh Viewer** → 顶点着色器之后的顶点输入
   - **Texture Viewer** → 绑定的 `sceneTextures` 数组
   - **Pixel History** → 深度测试为什么失败

画面和你的心智模型不一致时，RenderDoc 是地面真相。

### 第 4 层：着色器调试输出模式

临时的片元着色器输出可以诊断，而不必 printf（GLSL 的 `debugPrintfEXT` 存在，但需要设置）：

| 调试模式 | 代码模式 | 揭示什么 |
|------------|--------------|---------|
| 法线可视化 | `outColor = vec4(N*0.5+0.5, 1)` | 法线方向、手性 |
| UV 棋盘 | `fract(vTexCoord*10)` | UV 接缝、朝向 |
| 下标热度 | `outColor = vec4(push.textureLayer/15.0, ...)` | 材质层错了 |
| 光照 NdotL | `outColor = vec4(vec3(diff), 1)` | 光照方向符号、阴影过暗 |
| 纯洋红 | `outColor = vec4(1,0,1,1)` | 绘制究竟有没有到达 GPU |

用推送的 `shadingModel` 或 UBO 调试标志切换模式，不必重编十个变体——或者本地会话用 C 预处理器 `#define DEBUG_VIEW 1`。

### 第 5 层：管线状态对齐清单

一次绘制看起来不对时，按顺序核对：

```text
□ Correct VkPipeline (lit / sky / transparent)
□ VkPipelineLayout matches descriptor set layout
□ Descriptor set 0 bound with current frame's UBO + textures
□ Push constants size 192, updated this draw
□ Vertex buffer bound, index count > 0
□ Viewport/scissor match render area
□ Render pass begun on correct framebuffer (HDR vs swapchain)
```

Afire 的多通道渲染器让**通道用错**成为常见错误——绑的是色调映射通道，期望的却是场景着色器。

### Afire 特有的常见失败模式

| 症状 | 可能原因 |
|---------|--------------|
| HDR 全黑 | 自发光为零、光照强度为零，或色调映射曝光 |
| 粉/洋红占位 | 缺少纹理描述符 |
| 网格炸开 | 蒙皮 SSBO 是垃圾，或关节索引不对 |
| 天空漂 | 等距柱状用了 `vWorldPos`，没有重建射线 |
| 阴影痤疮 | `shadowParams` 偏移；用法线点积可视化调试 |
| 材质不对 | 两次绘制之间没更新 `textureLayer` 推送 |

### SPIR-V 检查工具

glslang 成功但行为古怪时：

- RenderDoc → 着色器上的编译统计
- `spirv-dis` / SPIRV-Cross 反汇编 `.spv`，检查优化有没有删掉你的分支

桌面上少见；在激进优化的移动驱动上有用。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 用在哪里。

### 只有离线 SPIR-V

**概念：** 第 1 层编译

**决策：** 引擎里没有运行时 GLSL 编译

**原因：** 错误出现在 CI/构建；抓帧和发布用同一份 SPIR-V。

**在 Afire 中：** 第 1 章的 CMake 管线。

### 开发预设里开校验

**概念：** 第 2 层校验

**决策：** 在调试 CMake 预设里启用 Khronos 校验

**原因：** 尽早抓住描述符和推送错误；发布版开销不可接受。

**在 Afire 中：** 设备引导里的实例创建标志（第 1 部分）。

### 发布着色器里不用 printf

**概念：** 调试输出模式

**决策：** 用伪彩色模式，不用 `GL_EXT_debug_printf`

**原因：** printf 需要扩展、缓冲设置和同步；伪彩色到处都能用。

**在 Afire 中：** 开发时临时的 `outColor` 赋值。

### CPU-GPU 布局上的 static_assert

**概念：** 管线对齐清单

**决策：** C++ 里检查 UBO 和推送的 offsetof

**原因：** 校验不会把 C++ 结构和 GLSL 比较；断言在到 GPU 之前抓住。

**在 Afire 中：** `VulkanSceneUniformWriter.cpp`、`VulkanSceneOpaquePass.cpp`。

### 方便 RenderDoc 的单次绘制

**概念：** RenderDoc 工作流

**决策：** 场景演示可以用场景配置隔离一次网格绘制

**原因：** 上千次绘制的抓帧很难导航；先隔离假设。

**在 Afire 中：** 在测试场景里缩短 `SceneDrawItem` 列表。

## 4. 实现走读

### 本章涉及的 Afire 文件

- 构建：`CMakeLists.txt`、`glslangValidator`
- 运行时：启用了校验的实例
- 着色器：`scene.vert`、`scene.frag`（临时调试修改）
- 工具：RenderDoc，可选 `spirv-dis`

### 步骤 1——故意弄坏编译

在 `scene.frag` 里加 `syntax error`。构建 `AfireShaders`。读 glslang 行号。还原。

### 步骤 2——故意弄坏链接

只在片元里把 `vNormal` 改成 `vec4`。跑应用——创建管线失败。读 location 不匹配的校验消息。

### 步骤 3——抓基线帧

用默认场景对 AfireDemo 做 RenderDoc 抓帧。给一次不透明绘制事件 ID 做书签。

### 步骤 4——推送常量差异

在场景 JSON/代码里改一个材质的 `metallic`。重新抓帧。RenderDoc 里偏移 88 的推送常量十六进制应该变了。

### 步骤 5——伪彩法线通道

```glsl
outColor = vec4(normalize(vNormal) * 0.5 + 0.5, 1.0);
```

抓帧——和预期的平滑球体渐变比较。

### 步骤 6——写下你的清单

把第 2 节第 5 层做成个人 markdown 清单——贴进以后的 bug 单。

## 5. 与引擎其余部分的关系

第 3 部分每一章都假定你能用工具**验证**说法。**第 4 部分**的纹理 bug 需要 RenderDoc 纹理查看器。**第 5 部分**的阴影需要像素历史里的深度比较。**第 16 部分**的性能调优需要在正确性证明之后再看 GPU 时间戳。

调试是和写着色器平行的技能——尽早花时间学 RenderDoc 快捷键。

## 6. 陷阱与调试

- **在发布构建里调试**——校验关着，变量被优化掉；用调试预设。
- **SPIR-V 过期**——着色器改了没重编；始终核对 `.spv` 时间戳。
- **抓错了进程**——多个 Vulkan 应用；在 RenderDoc 里确认 PID。
- **对齐之前就追数学**——重写 BRDF 之前先确认描述符/推送。
- **调试 `outColor` 留在里面**——弄坏光照测试；用 `#ifdef` 或 git stash 纪律。

## 7. 练习

1. 抓帧，导出一次绘制的管线状态 JSON——列出全部混合/深度设置。
2. 在 Afire 启动日志里找一条校验警告——用白话解释。
3. 用 Pixel History 看一个片元为什么在墙后面深度测试失败。
4. 做三种调试模式，用键盘更新 UBO 里的 `debugMode` 整数来切换。
5. 反汇编 `scene.frag.spv`——找到数组层的 `texture` 指令。

## 小结

按这个顺序调试着色器：glslang 编译，管线/录制时的校验，执行时的 RenderDoc。用伪彩片元输出隔离插值变量、法线和材质 ID。每次绘制 bug 都过一遍管线—描述符—推送清单。Afire 的离线 SPIR-V 和 static_assert 布局守卫，尽可能把失败提前到构建时。

---

下一章：[着色器路线图与后续步骤](10-shader-roadmap-chi.md)。
