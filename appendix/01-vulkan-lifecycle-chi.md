# Vulkan 对象生命周期速查

> **同步动手里程碑：** 一次改窗口大小的会话之后，应用干净退出，对象追踪验证错误为零。

**你将学会：**

- 设备空闲之后，按依赖的相反顺序销毁 Vulkan 对象。
- 把句柄映射到 Spark 的主人类。
- 区分交换链重建和整个应用关机。

## 1. 我们要解决的问题

Vulkan 句柄类型有严格的父子规则。验证在退出或改大小时报告晦涩错误，工程师需要的是一份**生命周期速查**，而不是再开一章教程。

第 I 部分做启动审计、第 XVI 部分做拆解复查时，用这份附录。Spark 把设备和交换链集中在 `VulkanDeviceContext`，把部分拆解放在 `RecreateSwapchain`。

附录第 1 章是给正在做的开发用的——给它加书签。卡在第 XV–XVI 部分某一章中间时，先在附录里搜，再回去重读前面整部分。在 Spark 名字旁边留一列本地笔记，记下你改过的类型名。

任何改动 `SceneSubmit`、描述符布局或 `RecreateSwapchain` 的 PR 之后，安排 30 分钟刷新附录。

把生命周期对照表打印出来，在第 XVI 部分加固那一周贴在显示器旁边——销毁顺序不用翻 PDF 就能看见，改大小的 bug 和退出泄漏会好查得多。

## 2. 核心概念

### 创建顺序（由外到内）

Vulkan 对象构成一棵**依赖树**。先创建父，再创建子：

```text
VkInstance
  → VkSurfaceKHR
    → VkPhysicalDevice (selected)
      → VkDevice + queues
        → VkSwapchainKHR + image views
          → VkRenderPass / VkFramebuffer
            → VkPipelineLayout → VkPipeline
              → VkDescriptorPool → VkDescriptorSet
                → VkCommandPool → VkCommandBuffer
                  → VkSemaphore / VkFence
```

Spark 把前面几步集中在 `VulkanDeviceContext`；`VulkanRenderer` 拥有通道和管线。示例从不直接调用 `vkCreateDevice`。

### 销毁顺序（由内到外）

`vkDeviceWaitIdle` 之后，按创建的**相反**顺序销毁：

```text
WaitIdle
  → sync objects (fences/semaphores in flight)
  → command buffers + pool
  → descriptor sets + pool
  → pipelines + pipeline layout
  → framebuffers
  → render pass
  → image views → images → memory
  → swapchain
  → device
  → surface
  → debug messenger
  → instance
```

父还活着、子已经被销毁的反面——子还活着就销毁父——会得到验证 `VUID-*-object-in-use`，或静默损坏。

### 重建与完全关机

**交换链改大小**是部分拆解：

| 保留 | 销毁 / 重建 |
|------|---------------------|
| `VkDevice`、`VkInstance` | 交换链图像视图 |
| 队列句柄 | 按范围定尺寸的深度 / HDR |
| 大部分描述符池布局 | 帧缓冲、部分管线 |

**应用退出**会把设备整个销毁——没有设备就没有交换链。验证在改大小**或**退出时开火，修法清单不一样；这份附录就是给这两种情况用的。

### 单一主人规则

| 句柄 | Spark 主人 |
|--------|-------------|
| 实例、设备、交换链 | `VulkanDeviceContext` |
| 按功能划分的渲染通道和管线 | 通道类（`HdrTonemapPass`、`ShadowPass`） |
| 场景描述符 | `VulkanSceneDescriptors` |
| 命令缓冲 | `VulkanRenderer` |

玩法从不持有 `VkDevice`。这和第 I 部分的三层架构一致——GPU 句柄留在后端模块。

### 常见验证主题

| 消息主题 | 通常的修法 |
|---------------|-----------|
| 对象仍在使用 | 等到空闲，或等栅栏 |
| 子在父之后才销毁 | 反过来销毁 |
| 图像布局不匹配 | 使用前加屏障 |
| 交换链过期 | RecreateSwapchain |
| 退出时内存泄漏 | 通道关机时缺了 Destroy |

在 `Shutdown()` 旁边贴一份个人核对清单——每条 `vkDestroy*` 打一个勾。

### RAII 与手工顺序

RAII 包装（`UniqueVkBuffer`）有帮助，但 C++ 里**成员声明顺序**仍然决定销毁顺序。通道对象作为渲染器的成员，会在析构函数里先于 `VulkanDeviceContext` 被销毁。

Spark 把通道上显式的 `Destroy()` 和上下文析构混在一起——加新的通道成员时，去读析构函数体。

### 调试信使的生命周期

`VkDebugUtilsMessengerEXT` 必须在 `vkDestroyInstance` **之前**销毁——Spark 在 VulkanDeviceContext 启动时创建它。信使泄漏会在每个测试进程退出时，用验证把 CI 日志刷屏。

验证层本身不是 Vk 对象——但信使回调在实例开始拆解之后，不能再调用 Vulkan。

### 销毁交换链之前的 surface

关机时，交换链要在 surface **之前**销毁；但改大小时 surface 比交换链活得久（同一个 surface，新的交换链）。把这两条路搞混，在重建期间销毁 surface，在 Android 上会造成 “surface lost”。

### 信号量与栅栏速查

**栅栏**让 CPU 等 GPU（帧完成）。**信号量**是获取 / 提交 / 呈现这些队列操作之间的 GPU–GPU 同步。关机时，栅栏在等待之后销毁，信号量在设备空闲之后销毁。

等错了对象，就会验证报错或死锁——Spark 的 `VulkanFrameSync` 把这包起来；抄的是这个模式，不是散落在玩法里的个别 `vkWait` 调用。

### 对象命名

`VK_EXT_debug_utils` 的对象名会出现在验证消息里——学习时把交换链图像命名为 `SwapchainImage[i]`；和 RenderDoc 捕获对起来会快很多。

### 速查的用法

附录章节用在**调试**时，不是第一次阅读时——验证报告销毁顺序，就打开生命周期；阴影全黑，就打开描述符对照；实体看得见但没有绘制，就打开 SceneRenderParams。

分叉着色器时，把绑定表的 CSV 本地副本跟着更新——你一旦偏离 Spark，附录就会落后于代码。

### 先搜再问

```bash
rg 'SceneDrawItem' src/scene/SceneSubmit.cpp
rg 'binding = 0' shaders/
rg 'RecreateSwapchain' src/spark/render/
```

三次搜索能解开大多数学生卡住的地方——教初级同事先搜，再来问人。

### 和书中各部分的交叉链接

附录每一节都对应前面的部分——扩展引擎时，在改代码的同一个 PR 里更新附录笔记，下一个读者才能继承准确的绑定索引和组件收集列表。

过期的附录比没有附录更糟——绑定号写错会浪费几个小时。

### 可打印的速查

把 Markdown 各节导出成一页 PDF《Spark GPU 速查》，放在桌上——生命周期图一页，绑定表一页，示例目录一页。

通宵时 IDE 崩了，纸质打印还在。

### 分叉后的命名

在你的引擎里给 Spark 类型改名时，仍然保留附录里的角色表（相机块、绘制数组），哪怕结构体改了名——从 Spark 换成你们工作室的引擎名之后，概念地图还在。

### 生产调试纪律

发布里程碑失败时，对半切：验证开 / 关、ImGui 开 / 关、单个示例模式、默认画质预设。“零售构建坏了”的报告里，有一半追到的是资源拷贝步骤缺了，不是渲染器逻辑。

留一个 `known-good` 的 git 标签，附上 RenderDoc 捕获和分析器 JSON——查第 XVI 部分加固期间引入的回归时，拿它和功能分支比。

### 边做边 diff 的习惯

每一节之后，把你的引擎和 Spark 被引用的那个文件做 `diff`——不是整份照抄，而是逐行理解。书教的是模式；你的类名可以不同。行为一旦分叉，先修数据契约，再读下一章——第 IX–XVI 部分叠起来的错误，拆起来很痛。

维护一份个人变更记录，把你分叉的文件映射到 Spark 的对应文件——附录引用假定的是 Spark 路径。

### 附录第 1 章的维护

你分叉着色器或给组件改名之后，附录第 1 章会过期——绑定布局或 SceneSubmit 收集一变，就在同一个 PR 里安排附录复查。以后的你（和同事）会在里程碑冲刺的凌晨两点去搜附录 PDF——准确性能省下几个小时。

把绑定表和生命周期图打印出来放在桌上；在自定义前向+通道里加到绑定 10 及以上时，更新便签。

### 完整生命周期对照表

| 阶段 | Vk 对象 | Spark 主人 | 创建触发 | 销毁触发 |
|-------|----------|-------------|----------------|-----------------|
| 启动 | VkInstance | VulkanDeviceContext | 引擎初始化 | 引擎关机 |
| Surface | VkSurfaceKHR | VulkanDeviceContext | 窗口创建 | 交换链之后 |
| 设备 | VkDevice | VulkanDeviceContext | 选出队列之后 | 实例之前 |
| 交换链 | VkSwapchainKHR | VulkanPresentationSwapchain | 初始化 / 重建 | 重建 / 关机 |
| 深度 | VkImage | VulkanRenderer | 初始化 / 重建 | RecreateSwapchain |
| HDR 颜色 | VkImage | HdrFlightTargets | 初始化 / 重建 | RecreateSwapchain |
| RenderPass | VkRenderPass | 通道类 | 初始化 / 重建 | 通道 Destroy |
| 管线 | VkPipeline | 通道类 | 初始化 / 重建 | 通道 Destroy |
| DescriptorPool | VkDescriptorPool | VulkanSceneDescriptors | 初始化 | 设备之前 |
| CommandPool | VkCommandPool | VulkanRenderer | 初始化 | 重建 / 关机 |
| 栅栏 / 信号量 | 同步对象 | VulkanFrameSync | 初始化 | 关机 |

**重建子集（改大小）：** 交换链、图像视图、深度、HDR、帧缓冲、与渲染通道兼容性绑在一起的管线、命令缓冲释放后再分配。

**改大小时从不重建：** VkDevice、VkInstance、描述符池布局（通常）、GPU 上的网格顶点缓冲 / 索引缓冲。

把这张表打印出来——你在自定义分叉里加的行，用星号标上。

### 退出验证仪式

每个候选发布之前跑一遍：

```text
1. Enable validation layers
2. Launch demo 17 — play 60 s, resize twice, toggle SSAO
3. Exit via menu (not kill -9)
4. Grep log for "Validation Error" — must be zero
5. Grep object tracker for leaked VkDeviceMemory — zero
6. Repeat with retail config on clean machine (layers off, no leak spam)
```

**常见的退出泄漏和修法：**

| 泄漏的对象 | 缺的调用 | 主人文件 |
|---------------|--------------|------------|
| VkImageView | DestroyImageView | 通道 Destroy |
| VkFramebuffer | DestroyFramebuffer | 重建清理 |
| VkPipeline | DestroyPipeline | 通道 Destroy |
| VkDescriptorPool | DestroyDescriptorPool | 渲染器关机 |
| VkDebugUtilsMessengerEXT | 在实例之前 Destroy | DeviceContext |

如果泄漏只在改大小的会话之后出现，bug 在 **RecreateSwapchain 清理**分支，不在 Shutdown。复现：只改大小，然后退出，比较泄漏列表。

把这套仪式写进 `CONTRIBUTING.md`——新工程师第一天就跑。

### RecreateSwapchain 部分拆解核对清单

验证在**改大小期间**开火（不是退出时），按这个有序清单对照 Spark 的 `RecreateSwapchain`：

| 步骤 | 动作 | 跳过时的验证 |
|------|--------|----------------------|
| 1 | WaitDeviceIdle | 对象仍在使用 |
| 2 | 释放命令缓冲 | 命令缓冲仍在录制 |
| 3 | 销毁帧缓冲 | 帧缓冲尺寸不匹配 |
| 4 | 销毁深度图像 + 视图 | 附件范围 |
| 5 | 销毁 HDR 颜色 + 视图 | 色调映射采样坏了 |
| 6 | RecreateHdrFlightTargets | SSAO 范围错误 |
| 7 | deviceContext.RecreateSwapchain | OUT_OF_DATE 一直在 |
| 8 | 重建深度 + 视图 | 深度测试不对 |
| 9 | 格式变了才重建渲染通道 | 少见 |
| 10 | 重建管线 | 与渲染通道不兼容 |
| 11 | 重建帧缓冲 | 画到错误的尺寸 |
| 12 | 更新 ImGui DisplaySize | UI 命中框漂移 |

自定义通道（泛光、运动模糊）必须插在第 8–10 步——在你的分叉里搜消费 `extent.width` 的地方。

**不销毁：** VkDevice、网格顶点缓冲、描述符池（通常）、场景纹理数组图像（内容保留——如果只有交换链那条通道，重新绑定视图）。

和**完全关机**对比——关机还会销毁设备、池和全部网格。把这两种心智模型混在一起，就会困惑“为什么我的网格改大小还在、退出却没了”——两条路径都写到 wiki 上。

### 栅栏与信号量的销毁时机

同步对象的销毁时机错了，退出验证会吵：

| 对象 | 销毁前等待 | 何时销毁 |
|--------|---------------------|--------------|
| VkFence（每帧） | vkWaitForFences(无限) | 等待之后、池销毁之前 |
| VkSemaphore（获取） | vkDeviceWaitIdle | 仅关机 |
| VkSemaphore（渲染完成） | vkDeviceWaitIdle | 仅关机 |

Spark 的 `VulkanFrameSync` 拥有栅栏环——除了关机，不要在会话中途销毁单个栅栏。RecreateSwapchain 等到空闲——等于隐式等待了所有栅栏。

**死锁模式：** CPU 等一个永远不会发出信号的栅栏，因为命令缓冲根本没提交——获取返回 OUT_OF_DATE 提前返回、又没有推进帧索引时会发生；核对 Spark 的提前返回路径没有跳过栅栏发信号的安排。

在调试工具里把栅栏命名为 `FrameFence[i]`——验证里 “fence in use” 就能对上帧索引。

### 实例与层枚举速查

| 步骤 | API | Spark 位置 |
|------|-----|----------------|
| 启用层 | VkInstanceCreateInfo ppEnabledLayerNames | VulkanDeviceContext 启动 |
| 扩展 | VK_KHR_surface、swapchain、debug utils | 同一处 |
| 物理设备 | vkEnumeratePhysicalDevices + 打分 | PickDiscreteGpu 辅助函数 |
| 队列族 | 图形与呈现相同或不同 | QueueFamilyIndices |
| 逻辑设备 | VkDeviceCreateInfo | 选出队列之后 |

验证层**不是** Vk 对象——零售版在创建实例时不写层名来关掉它们，不是靠“忘了销毁层”。

macOS 上的 MoltenVK 可能报告不同的内存堆布局——生命周期顺序相同；预算表里的数字不同（附录第 2 章显存那一行注明了统一内存）。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 在哪里落实。

### VulkanDeviceContext 启动

**对应概念：** 创建顺序（由外到内）

**决策：** VulkanDeviceContext 启动

**原因：** 一条代码路径从实例创建到交换链——示例不能跳过队列族选择。

**在 Spark 里：** `include/spark/render/core/VulkanDeviceContext.hpp`。

### RecreateSwapchain 部分拆解

**对应概念：** 重建与完全关机

**决策：** RecreateSwapchain 部分拆解

**原因：** 改大小不能重建设备——太慢；只重建按范围定尺寸的附件。

**在 Spark 里：** `VulkanRenderer::RecreateSwapchain`。

### 通道 Destroy() 在设备之前

**对应概念：** 销毁顺序（由内到外）

**决策：** 通道 Destroy() 在设备之前

**原因：** 每个通道在 `Destroy(device)` 里释放管线；渲染器先调用所有通道，再处理上下文。

**在 Spark 里：** ShadowPass、HdrTonemapPass 的析构函数。

### 玩法里没有 VkDevice

**对应概念：** 单一主人规则

**决策：** 玩法里没有 VkDevice

**原因：** 由包含策略强制——只有 `render/core` 和 `render/gpu` 包含 vulkan.h。

**在 Spark 里：** 第 I 部分的架构规则。

### 为了教学使用显式的通道 Destroy

**对应概念：** RAII 与手工顺序

**决策：** 为了教学使用显式的通道 Destroy

**原因：** 对学习者来说，在调试器里比单靠隐式析构链更清楚。

**在 Spark 里：** VulkanRenderer 的关机序列。

### CONTRIBUTING.md 里的退出验证仪式

**对应概念：** 完整生命周期对照表

**决策：** CONTRIBUTING.md 里的退出验证仪式

**原因：** 改大小之后的泄漏和退出泄漏不一样——这套仪式两边都能抓住。

**在 Spark 里：** VulkanDeviceContext 的析构顺序。

## 4. 实现导读

按顺序做下面这些步骤。全书你都在扩展同一套迷你引擎；Spark 是可以编译、运行、对着 diff 的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/render/core/VulkanDeviceContext.hpp`
- `src/spark/render/core/VulkanRenderer.cpp`

### 第 1 步 —— 追踪 RecreateSwapchain 的部分拆解

对比什么能活过完全关机——注意设备还在。

*空闲等待和交换链清理的开头*

```cpp
// src/spark/render/core/VulkanRenderer.cpp (lines 96–110)
void VulkanRenderer::RecreateSwapchain() {
    deviceContext.WaitDeviceIdle();

    if (!commandBuffers.IsEmpty()) {
        vkFreeCommandBuffers(
                device(),
                commandPool,
                static_cast<std::uint32_t>(commandBuffers.GetSize()),
                commandBuffers.GetData());
        commandBuffers.Clear();
    }

    CleanupSwapchain();

    deviceContext.RecreateSwapchain();
```

### 第 2 步 —— 读 VulkanDeviceContext 析构函数

列出交换链、设备、surface、信使、实例的销毁调用——在纸上编成 1 到 N。

### 第 3 步 —— 给你的 Shutdown() 加注释

加上 `// step 7: destroy pipelines` 这类注释，和速查对上——代码评审会强制这个顺序。

### 第 4 步 —— 把验证错误映射到修法

故意复现一次泄漏（跳过 DestroyImageView）——把验证文本和修法列一起存进团队文档。

### 第 5 步 —— 加新通道的核对清单

创建：渲染通道 → 布局 → 管线 → 帧缓冲。
销毁：管线 → 布局 → 渲染通道（如果还挂着，就在帧缓冲之前）。
如果按范围定尺寸，插进 RecreateSwapchain 列表。

### 第 6 步 —— RenderDoc 里的对象主人

捕获一帧——点图像→如果设了调试名就能看到——和 C++ 主人类对上，用来追泄漏。

### 第 7 步 —— 改大小与退出测试

跑应用，改大小，退出——两次验证会话；生命周期正确的话，两边都应当零错误。

### 第 8 步 —— 写进 README

把创建 / 销毁的 ASCII 图贴进项目 wiki——加后处理通道时更新。

## 5. 它和引擎其余部分如何衔接

第 **I** 部分走过创建；第 **XVI** 部分记录重建子集。**描述符对照**附录讲管线之后销毁池。**SceneRenderParams** 附录是另一份 CPU 契约——不是 Vulkan 句柄。

附录条目彼此交叉引用：生命周期 ↔ 描述符销毁顺序；SceneRenderParams ↔ 组件参考；示例目录 ↔ 分析基线。第 **XVI** 部分的发布模板应当把打印出来的附录 PDF 放进新工程师的入职包。

第 **XVI** 部分第 1 章的 RecreateSwapchain 部分清单，是这一章完整生命周期表的延伸——两份都打印；改大小的 bug 用部分清单，退出的 bug 用完整销毁顺序。

## 6. 易错点与调试

- **在交换链之前销毁 surface** —— 在某些加载器上父链无效。
- **不等空闲就重建** —— 闪烁，或在移动端 DEVICE_LOST。
- **泄漏调试信使** —— 每次测试运行 CI 都很吵。
- **移动之后销毁两次** —— 第一次 Destroy 之后把句柄置空；赋成 `VK_NULL_HANDLE`。
- **命令池在缓冲还在录制时被销毁** —— 先结束录制。

- **把重建清理和关机搞混** —— 泄漏签名不同；两套仪式都跑。
- **录制期间销毁命令池** —— 重建释放缓冲之前先结束录制。

## 7. 练习

1. 打印生命周期对照表；标出你自定义分叉加的东西。
2. 示例 17 跑 60 秒并改大小之后，跑退出验证仪式；泄漏为零。
3. 故意泄漏 VkImageView；在团队文档里记下 VUID 和修法。

## 小结

由外到内创建；`vkDeviceWaitIdle` 之后由内到外销毁。Spark 把设备和交换链集中在 VulkanDeviceContext，把部分拆解放在 RecreateSwapchain。生命周期表、重建的部分清单，以及同步对象的销毁时机，覆盖改大小和退出两种验证失败。

---

下一章：[SceneRenderParams 字段参考](02-scene-params-ref-chi.md)。
