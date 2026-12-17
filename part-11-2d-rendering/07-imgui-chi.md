# Dear ImGui

> **跟着做的里程碑：** ImGui 曝光滑条能当场调色调映射，不必重编译；输入捕获正确。

**本章你要学会：**

- 把 ImGui 接成色调映射之后录制的调试叠层。
- 经 Vulkan 后端，把 ImGui 绘制列表送进交换链渲染通道。
- 用 WantCaptureMouse 和 WantCaptureKeyboard 分流输入。

## 1. 要解决的问题

调 HDR 曝光、生成调试实体、查看帧标志，都需要 **迭代很快的 UI**。Dear ImGui 每帧生成绘制列表；引擎像屏幕 UI 一样上传它们，但用自己的 Vulkan 后端和描述符池。

Spark 在呈现通道里、紧接 `screenUi` 之后录制 ImGui。里程碑：曝光滑条当场调色调映射；鼠标悬在 ImGui 面板上时，玩法输入暂停。

## 1b. 概念深挖 — 呈现通道上的立即模式调试 UI

### ImGui 每帧重建；屏幕 UI 是保留数组

Dear ImGui 是 **立即模式**：每一拍你调用 `ImGui::Button`，ImGui 从零建出临时控件状态和绘制列表。Spark 的正式屏幕 UI（第 6 章）推的是保留的 `ScreenRectDraw` 结构体。ImGui 擅长开发工具：曝光滑条、生成菜单、帧统计。

```cpp
// Typical integration loop (concept)
ImGui_ImplVulkan_NewFrame();
ImGui_ImplGlfw_NewFrame();
ImGui::NewFrame();
// ... debug panels ...
ImGui::Render();
RecordImGuiDrawData(commandBuffer);  // after tonemap + screenUi
```

### 和屏幕 UI 同一条呈现通道，在色调映射之后

`VulkanRenderer::RecordImGuiDrawData` 跑在呈现通道末尾，控件颜色才和对显示空间一致。NewFrame 发生在演示的 `OnUpdate` 里、快照提交 **之前**。绘制数据必须在色调映射目标已绑定时再录。

### 用 WantCaptureMouse 和 WantCaptureKeyboard 捕获输入

在玩法摄像机控制之前轮询 ImGui 的 IO 标志。鼠标悬在面板上时，关掉飞行摄像机输入，滑条才不会和 WASD 打架。Spark 用 `IImGuiLayer` 包住 ImGui。发行构建可以剥掉这一层，同时保留屏幕 UI 的 HUD 美术。

## 2. 核心概念

### 立即模式与保留 UI

**Dear ImGui** 是 **立即模式**：每帧你调用 `ImGui::Button("Spawn")`，ImGui 从零建出临时控件状态、布局和绘制列表。Spark 的屏幕 UI（第 6 章）是 **保留的**：你推的 `ScreenRectDraw` 结构体是准备发行的。

ImGui 擅长 **开发者工具**：曝光滑条、生成菜单、碰撞调试叠层、帧统计。它不代替面向玩家的 HUD 美术。Spark 用 `IImGuiLayer` 包住 ImGui，绘制列表走和 `screenUi` 相同的呈现渲染通道，在色调映射之后，控件颜色才和对显示空间一致。

ImGui 每帧重建控件状态，引擎侧没有保留树。屏幕 UI 数组按帧快照保留。不要把 ImGui 混进 ScreenRectDraw，录制路径是分开的。

Dear ImGui 从 UI 函数调用 **每帧** 重建绘制列表，GPU 内存里没有持久控件树。这适合引擎工具：滑条、复选框、调试曲线。发行游戏菜单仍可以先用 ImGui 快速迭代，再迁到屏幕 UI 矩形。每一 ImGui 帧调用 `NewFrame`、面板代码，然后 `Render`，产出绘制列表交给 Vulkan 后端。状态隐含在你绑到控件上的 C++ 变量里。写下 ImGui 面板改哪些全局量（曝光、生成标志）。

控件 ID 字符串（`ImGui::PushID`）防止多个面板露出同名滑条时撞车。用实体 id 或通道名当 ID 作用域。调试窗口里的多列布局，便于并排对比精灵光照预设，控件不会叠在一起。ImGui 的 `.ini` 布局文件只在开发构建里保留。发行构建不应在可执行文件旁边写 imgui.ini。


### 每一拍的帧流程

典型集成循环：

```cpp
ImGui_ImplVulkan_NewFrame();
ImGui_ImplGlfw_NewFrame();  // or your window backend
ImGui::NewFrame();
// ... widgets ...
ImGui::Render();
backend->RecordDrawData(commandBuffer);
```

Spark 在呈现通道末尾调用 `RecordImGuiDrawData`（第 369 行）。NewFrame 发生在演示 `OnUpdate` 或编辑器挂钩里，**早于** 快照提交。绘制数据必须在色调映射目标已绑定 **之后** 再录。否则控件会继承错误的色彩空间和渲染通道兼容性。

先 NewFrame，再写控件；先 Render，再 RecordDrawData。Spark 的 RecordImGuiDrawData 在呈现通道末尾，和 screenUi 同一条命令缓冲。

顺序重要：**`ImGui_ImplVulkan_NewFrame`**、**`ImGui_ImplGlfw_NewFrame`**、`ImGui::NewFrame`、玩法 ImGui 代码、`ImGui::Render`，然后引擎在呈现通道里 `RecordImGuiDrawData`。NewFrame 调用两次，或跳过 Render，会留下过期的绘制列表。输入轮询应跟上 ImGui IO 的捕获标志，悬在控件上时关掉摄像机控制。多视口 ImGui 不在 Spark 基线里，只有单视口。把 ImGui 开销和玩法提交分开剖析。很重的调试窗口会把帧卡在 CPU 上。

在 ImGui NewFrame 之前轮询 GLFW 事件，鼠标位置才和 ImGui 读到的输入状态一致。若上传发生在录制之前，在玩法提交之后、命令缓冲录制之前 Render ImGui，滑条改动能影响同一帧的 GPU 常量。提早返回的路径上漏了 `ImGui::End()`，会把栈弄坏。快速迭代时，在调试面板函数里用 RAII 作用域守卫。


### Vulkan 后端负责什么

`imgui_impl_vulkan`（由 Spark 的 `IImGuiVulkanBackend` 包住）处理：

| 任务 | 为什么重要 |
|------|----------------|
| 字体图集上传 | 字形纹理加采样器绑定 |
| 与呈现通道格式兼容的管线 | UNORM 交换链，不是 RGBA16F HDR |
| 来自 ImDrawCmd 的动态剪裁 | 被裁切的面板 |
| 每次绘制的纹理 ID | 图像按钮 |

给 ImGui 用 **单独的描述符池**。UI 动态纹理把游戏池耗尽时，网格绘制会分配描述符失败。创建管线时必须列出和交换链呈现通道相同的渲染通道句柄，否则启动时兼容性校验会失败。

管线必须列出呈现 renderPass 和子通道 0。HDR 通道不兼容。imgui_impl_vulkan 文档建议单独的描述符池。

后端创建 **字体图像**、采样器、描述符集，以及和色调映射之后所用交换链渲染通道兼容的管线。`RecordImGuiDrawData` 把 ImDrawData 译成索引绘制，用动态顶点、索引缓冲，或每帧的暂存缓冲。若你加图像控件，描述符池大小必须算上 ImGui 纹理上传。默认字体是一张纹理。管线混合状态符合 ImGui 绘制列表对预乘 alpha 的预期。创建管线时渲染通道句柄错了，绘制时会失败，校验错误往往不透明。句柄要和 `VulkanScreenUiPass` 的通道句柄一致。

字体纹理上传用和第四部分纹理一样的暂存缓冲。第一次引用字体描述符的绘制之前，要跟踪完成。每个在飞帧一个动态顶点缓冲环，避免 GPU 还在读上一帧时把 ImGui 几何孤儿化。后端关闭顺序：等待空闲，销毁管线，销毁池，再销毁 ImGui 上下文。顺序反了，退出时会有校验错误。开发里无害，但很吵。


### 输入捕获的分流

ImGui 在控件需要焦点时设置 `io.WantCaptureMouse` 和 `io.WantCaptureKeyboard`。Spark 演示在玩法摄像机或移动处理 **之前** 检查这些标志：

```cpp
if (!ImGui::GetIO().

WantCaptureMouse) {
    camera.

OnMouseMove(...);
}
```

没有分流的话，点曝光滑条同时也会在场景里点选实体，或转动飞行摄像机。键盘焦点冲突（文本框里的 WASD 对玩家移动）用同一道门。在 `OnUpdate` 里处理捕获，不要在 Vulkan 录制里处理。

WantCaptureKeyboard 在 ImGui 文本框打字时挡住玩法移动。在壳演示的输入处理里分流，要在平台跳跃移动之前。`ImGui::GetIO().WantCaptureMouse` 和 `WantCaptureKeyboard` 在 ImGui 帧建完之后给玩法输入把门。Spark 演示在捕获为真时跳过摄像机鼠标拖动。在你的引擎输入门面里照做。没有分流时，点滑条也会点到面板后面的世界物体。若把 GLFW 模式移植到移动构建，触摸输入需要平行的捕获标志。诊断调节时摄像机“卡住”，把捕获状态记在调试叠层里。

文本输入控件的键盘焦点需要 WantCaptureKeyboard。在 ImGui 文本框里给实体改名时，平台跳跃的跳跃键不得触发。ImGui 的手柄支持需要单独的 IO 后端接线，Spark 基线桌面路径没覆盖。全屏 ImGui 窗口重叠、调节时摄像机漂移，把输入捕获标志打出来。


### 当场调节的挂钩

ImGui 滑条常常直接绑到已经上传给 GPU 的 CPU 指针，例如 `ResolvedLighting` 里的色调映射曝光浮点，或场景参数里的 SSAO 半径。因为 ImGui 跑在提交之前，改动 **同一帧** 就出现，不必重编译。写下哪些指针可以安全地当场改（每帧拷贝的值），哪些需要重建（交换链尺寸、渲染通道句柄）。

ThreeDDemo 和 TerrainDemo 用这种方式暴露光照开关。给二维演示调第 2 章的精灵光照参数时，照这个模式做。

滑条绑在栈上的局部变量，下一帧会把 GPU 写坏。绑到提交时会拷贝的成员变量。色调映射曝光住在每帧上传的解析光照结构体里。

曝光、雾密度和精灵光照参数很适合暴露给 ImGui 滑条，因为它们改的是渲染前上传的 **场景参数或 UBO 字段**。不要在 ImGui 回调里调用 Vulkan。把参数变化排队，下一帧再上传。滑条标上单位（曝光档、脉冲的赫兹），设计师才能和工程沟通。离开调节场次时把调好的值序列化成 JSON，玩法默认才能变好，不必再拖一遍滑条。ImGui 调节在发行构建里只属于开发。用 `#ifdef SPARK_EDITOR` 或等价物把面板剥掉。

滑条直接绑到场景参数浮点，会传到下一次 UBO 上传。若以后拆线程，不要在没有同步的情况下从 ImGui 线程改 GPU 映射内存。恢复默认的按钮应拷贝写好的演示基线结构体，不要把内存清零。曝光清零会把场景打黑。把调好的参数和关卡文件一起序列化成 JSON，设计师报 bug 才能复现。


### 发行与编译标志

Spark 用 `SPARK_ENABLE_IMGUI` 给 ImGui 把门。宏关掉时，`RecordImGuiDrawData` 编译成空。正式构建剥掉开发者叠层，同时保留 `screenUi` 游戏 HUD。字体图集上传的代价在初始化时付一次；每帧代价是把绘制列表译成 Vulkan。在第十六部分剖析低端目标时，面板数量要克制。

SPARK_ENABLE_IMGUI 关掉时，RecordImGuiDrawData 编译成空。核对发行配置把宏关掉。字体图集的 GPU 内存在渲染器关闭时释放。

发行配置里关掉 ImGui 的 **初始化和录制**，才能丢掉描述符池和后端内存。面向玩家的 HUD 保留屏幕 UI，它的依赖比 ImGui 少。若 PC 调试构建仍保留 ImGui，用编译标志守住，认证路径里不要链接进去。嵌入字体对二进制体积影响不大；纹理图集在运行时生成。确认禁用时呈现通道录制干净地跳过 ImGui。后端指针上的空检查，能防止初始化顺序变化时崩溃。

发行时用编译定义剥掉 ImGui 链接依赖。所有包含用同一个宏守住。面向玩家的元素仍用屏幕 UI，第三方足迹比完整 ImGui 小。主机认证构建常常禁止 ImGui 里暴露的运行时着色器重编译开关。需要的话，单独做 QA 可执行文件。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 落在哪里。

### IImGuiLayer 抽象

**概念：** 立即模式与保留 UI

**决策：** IImGuiLayer 抽象

**为什么：** 游戏代码只在演示或编辑器翻译单元里包含 ImGui 头。若要剥构建，核心引擎库里不包含。

**在 Spark 里：** `include/spark/imgui/IImGuiLayer.hpp`。

### 记在 screenUi 之后

**概念：** 每一拍的帧流程

**决策：** 记在 screenUi 之后

**为什么：** 游戏 HUD 先画；ImGui 把调试叠在上面，不必重排 paintOrder 数组。

**在 Spark 里：** `VulkanRenderer.cpp` 第 363–369 行。

### 专用的 ImGui Vulkan 后端实现

**概念：** Vulkan 后端负责什么

**决策：** 专用的 ImGui Vulkan 后端实现

**为什么：** 把描述符池和管线与游戏资源隔开。

**在 Spark 里：** `RecordImGuiDrawData` 转到 `IImGuiVulkanBackend::RecordDrawData`。

### 演示里检查 WantCapture*

**概念：** 输入捕获的分流

**决策：** 演示里检查 WantCapture*

**为什么：** 防止调试 UI 弄坏玩法输入路径。

**在 Spark 里：** ThreeDDemo 和壳演示的输入处理。

### 色调映射和曝光上的 Float*

**概念：** 当场调节的挂钩

**决策：** 色调映射和曝光上的 Float*

**为什么：** 给美术调 HDR 后处理链的同一帧反馈回路。

**在 Spark 里：** 第十部分的色调映射 uniform 路径。

### SPARK_ENABLE_IMGUI 守卫

**概念：** 发行与编译标志

**决策：** SPARK_ENABLE_IMGUI 守卫

**为什么：** 宏关掉时，发行里录制代价为零。

**在 Spark 里：** `VulkanRenderer::RecordImGuiDrawData` 第 835–841 行。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `src/spark/render/core/VulkanRenderer.cpp`
- `include/spark/imgui/IImGuiLayer.hpp`

### 步骤 1 — 找到 RecordImGuiDrawData

后端的 RecordDrawData 挂钩。

*RecordImGuiDrawData*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 835–841)
void VulkanRenderer::RecordImGuiDrawData(const VkCommandBuffer commandBuffer) {
#if SPARK_ENABLE_IMGUI
    if (IImGuiVulkanBackend* backend = TryGetImGuiVulkanBackend(imguiLayer.Get())) {
        backend->RecordDrawData(commandBuffer);
    }
#endif
    (void)commandBuffer;
```

### 步骤 2 — 确认呈现通道顺序

色调映射、screenUi、ImGui。

*呈现顺序*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 355–371)
    hdrTonemapPass.RecordTonemap(
            commandBuffer,
            imageIndex,
            frameIndex,
            presentRenderPass.vkPass,
            presentSwapchain().extent,
            presentationFramebuffers,
            resolvedLighting.exposure);
    screenUi.Record(
            commandBuffer,
            frameIndex,
            presentSwapchain().extent,
            pendingScene,
            sceneParamsValid);
    RecordImGuiDrawData(commandBuffer);

    vkCmdEndRenderPass(commandBuffer);
```

### 步骤 3 — 初始化 Vulkan 后端一次

描述符池，以及呈现通道管线。

### 步骤 4 — 上传字体图集

GetTexDataAsRGBA32 的上传路径。

### 步骤 5 — 加曝光滑条

当场调色调映射曝光。

### 步骤 6 — 输入分流测试

WantCaptureMouse 挡住摄像机。

### 步骤 7 — 显示演示窗口

在 ThreeDDemo 上打开 ImGui 演示窗口。

### 步骤 8 — 里程碑：当场调曝光

滑条同一帧生效。

## 5. 和引擎其余部分怎么接

ImGui 和第 6 章的屏幕 UI 共用 **呈现通道**，两者都在第十部分色调映射之后。不在 HDR 场景通道里。它可以和 **帧抓取**（第十部分）以及 **剖析器**（第十六部分）一起用。**精灵光照** 参数可以在二维演示里暴露 ImGui 滑条，调节模式 1 到 3。

**帧图提醒：** 模拟和组件更新发生在 `OnUpdate`；快照填充在 `OnRender` 或专门的提交里；GPU 工作在 `PresentFrame`。第十一部分和第十二部分没有任何一章从玩法里引入新的 Vulkan 调用，只是快照上的新数组，以及 `VulkanRenderer` 里的录制槽。每加一种绘制，都对照第十部分的 HDR 顺序：世界内容属于 HDR 子通道；显示 UI 属于色调映射之后。

ImGui 和第 6 章共用呈现通道，两者都是显示参考。HDR 调节滑条改场景参数，色调映射和受光精灵在接上的地方，经共享 UBO 字段间接读到它们。

## 6. 陷阱与调试

- **渲染通道兼容性错了** — 管线创建失败，或绘制时校验大叫。
- **字体纹理没绑定** — 字形变成洋红方块。
- **ImGui 在色调映射之前** — HDR 链改曝光时，控件亮度不对。
- **共享描述符池耗尽** — 规模上来之后，单独的 ImGui 池是必须的。
- **忘了 WantCapture*** — 调试时摄像机“有 bug”；始终分流输入。

**调试流程：** 画面不对时，抓 RenderDoc 并列出 (1) 通道名，(2) 附件格式，(3) 绑定的管线，(4) 一次失败绘制的推送常量或 SSBO 字节。和同一演示上的 Spark 抓帧对照。校验错误带 VUID，去查 Khronos 规范。在 CPU 侧记下快照数组大小（`sprites`、`tilemaps`、`draws`），常常能在进 GPU 调试之前发现提交是空的。

管线渲染通道对不上，是 ImGui Vulkan 失败的首要模式。交换链通道句柄变化时重建管线。RecordDrawData 之前忘了 `Render()`，叠层是空的，而且没有校验错误。

## 7. 练习

1. 在 ThreeDDemo 上显示 ImGui 演示窗口。
2. 加一个滑条，钩到 SSAO 或曝光 uniform。
3. 关掉 `SPARK_ENABLE_IMGUI`，确认链接和 ImGui 录制代价为零。
4. 抓 RenderDoc：ImGui 绘制在色调映射之后使用交换链格式。
5. 确认悬在面板上时，`WantCaptureMouse` 挡住玩法输入。

## 小结

Dear ImGui 生成立即模式叠层绘制列表。Spark 在色调映射之后，经 RecordImGuiDrawData 和专用 Vulkan 后端录制它们，并在演示更新循环里用输入捕获把门。

---

下一章：[二维游戏管线](08-platformer-2d-chi.md)。
