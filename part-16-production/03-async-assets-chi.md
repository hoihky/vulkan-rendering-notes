# 异步资源

> **跟着做的里程碑：** 关卡加载先显示占位，再换成最终纹理，主线程不会连续多帧卡住。

**本节你会学到：**

- 在工作线程上解码资源；在主线程上创建 Vulkan 资源。
- 把 `SceneManager` 的异步 `Pump` 和 `GameWorldAssetLoader` 接在一起。
- 用占位和世代编号避免过期上传。

## 1. 我们要解决的问题

同步加载 glTF / PNG 会让 `PresentFrame` **卡一下**。平均帧率看起来还行，用户仍然觉得顿。**异步资源**在线程外解码，在主线程上收进已有的 `Texture2D` / `Mesh` CPU 类型，再经 `DeferredUploadBatch` 上传。

Afire 的 `GameWorldAssetLoader` 工作线程和 `SceneManager::Pump`（第十三部分）合在一起，就是本章要扩展的正式加载管线。

里程碑：异步加载一个大场景，带 ImGui 进度条。加载期间单帧最大毫秒数保持在正常游玩帧预算的 2 倍以内。

## 1b. 概念深挖 — 两条线程的资源泵

### 工作线程解码；主线程注册并上传

```cpp
// include/afire/scene/assets/GameWorldAssetLoader.hpp
class GameWorldAssetLoader {
    void RequestGltf(const char* path);
    void OnGltfReady(const char* path, AssetLoadCallback callback);
    /** Call Pump from the main thread each frame; caches updated only in Pump. */
    void Pump(GameWorld& world);
};
```

工作线程在热路径之外解析 glTF / PNG。`Pump` 把解码后的 CPU 数据移进 `GameWorldAssetCache`，并在主线程上触发就绪回调。这时调用 `AddComponent` 和创建 Vulkan 资源才安全。

### SceneManager::Pump 把场景收尾串起来

第十三部分的异步加载和第十六部分的正式加载共用同一个泵钩子：

```cpp
void SceneManager::Pump() {
    world.GetAssetLoader().Pump(world);
    for (each LoadedSceneInstance not ready) {
        RetryPendingComponents(instance);
        FinalizeInstanceReadyState(instance);
    }
}
```

推迟的 `gltf_scene` / `skinned_mesh` 恢复会每帧重试，直到资源注册完成。不会在主线程上同步解析几百个文件，一卡就是很多帧。

### 占位和世代编号

高分辨率还在加载时，先显示低分辨率占位纹理。收尾时把世代编号加一，过期的工作线程完成结果就不能覆盖更新的请求。加载期间单帧最大毫秒数应保持在正常游玩预算的 2 倍以内。做不到的话，减少每帧 Pump 的工作量，或者增加工作线程并行度。

## 2. 核心概念

### 两段式资源管线

**异步资源**把工作拆到不同线程：

```text
Worker:  disk read → decode (PNG/glTF/WAV) → CPU-ready blob
Main:    Pump → register in GameWorld cache → queue GPU upload → mark ready
```

在 Afire 的默认模型里，Vulkan 对象创建留在**主线程**。工作线程从不调用 `vkCreateImage`。第十六部分教的是线程外解码；GPU 收尾复用第四部分的指纹门控。

### GameWorldAssetLoader

Afire 的 `GameWorldAssetLoader` 拥有一条工作线程：

| API | 线程 | 动作 |
|-----|--------|--------|
| `RequestGltf` / `RequestTexture` | 主线程 | 把任务入队 |
| `WorkerLoop` | 工作线程 | 解码文件 |
| `Pump(world)` | 主线程 | 把完成的任务提交进 `GameWorld` 缓存 |

`SceneManager::Pump` 先调用 `assetLoader.Pump(world)`，再推进场景实例的就绪状态。

### SceneManager 的异步和同步

`LoadSceneFromFile` 同步解析文档，然后一直泵到就绪。简单，但大场景会卡。

`BeginLoadSceneAsync` 立刻返回；调用方每帧轮询 `SceneManager::Pump()`。实例 id 的跟踪方式相同。**异步就是把 Pump 的工作摊开**，不是后台变魔术去调 Vulkan。

```text
Pending → LoadingDocument → ApplyingEntities → UploadingGpu → Ready
                                              ↘ Failed
```

### 占位材质

GPU 纹理层还没就绪时，用**棋盘格**或一层粉色占位来画。Afire 的场景纹理上传器会等到**指纹**和已上传内容匹配才绑定（第四部分）。描述符写入发生在 `DeferredUploadBatch` 完成拷贝时，不是工作线程上 PNG 解码结束的那一刻。

### 用世代编号取消

开放世界流式（第十二部分）给加载请求分配**世代**。玩家拐弯时把世代加一。工作线程带回的结果如果 id 过期，就在 GPU 上传之前丢掉。

没有取消的话，晚到的结果会覆盖正在用的纹理，出现“从错误街区弹进来”的 bug。

### 加载画面的体验约定

| 元素 | 发行时的预期 |
|---------|---------------------|
| 进度 | `Pump()` 推进已就绪 / 总数，进度条 0–100% |
| 取消 | 增加世代编号，返回按钮中止且不崩溃 |
| 占位 | 普通资源在 3 秒内能看见棋盘格 |
| 错误 | `instance->failed` 标志，给出消息并回到菜单 |
| 主线程预算 | 加载画面期间把 `Pump` 的工作封顶在每帧约 2 毫秒 |

量的是加载期间的**单帧最大毫秒数**，不是平均值。平均值会把单次 200 毫秒的尖峰藏起来，而那种尖峰才会被报成“游戏卡死”。

### 工作线程和主线程的交接约定

工作线程**绝不**碰 `GameWorld`、`VkDevice` 或 `PumpFrame`。交接始终是：

```text
Worker                          Main thread
  Read file                       SceneManager::Pump()
  Decode PNG/glTF                 assetLoader.Pump(world)
  Push to completed queue         Mark needsGpuUpload
                                  deferredUploadBatch.Prepare (DrawFrame)
                                  GPU copy in Record (DrawFrame)
```

`GameWorld` 上没有互斥锁。主线程是唯一消费者。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Afire 落在哪里。

### 工作线程解码，主线程上传

**概念：** 两段式资源管线

**决策：** `GameWorldAssetLoader` 的工作线程产出 CPU 数据块；主线程提交进缓存。

**原因：** 命令缓冲录制和 Vulkan 分配留在一条线程上，锁更少。

**在 Afire 中：** `GameWorldAssetLoader.hpp` 的类注释加 `Pump`。

### BeginLoadSceneAsync 加 Pump

**概念：** SceneManager 的异步和同步

**决策：** 异步入口返回 id；调用方每帧泵一次。

**原因：** 和同步走同一份文档路径，加载器代码不必写两套。

**在 Afire 中：** `SceneManager.cpp` 的 `BeginLoadSceneAsync` 和 `Pump`。

### 上传器里的指纹门控

**概念：** 占位材质

**决策：** 上传完成之前推迟描述符绑定。

**原因：** 避免绑定上传到一半的图像，否则会校验报错或像素是垃圾。

**在 Afire 中：** 第四部分的 `SceneTextureUploader` 模式。

### 流式用的世代编号

**概念：** 用世代编号取消

**决策：** 把模式写给地形块加载用。

**原因：** Afire 的地形流式（第十二部分）复用同一套丢弃过期结果的模型。

**在 Afire 中：** 地形块加载请求上的扩展点。

### 单帧最大毫秒数这项指标

**概念：** 加载画面的体验约定

**决策：** 验收用最大毫秒数，不用平均值。

**原因：** 哪怕平均帧率看起来很好，卡一帧也过不了发行。

**在 Afire 中：** 对比同步 `LoadSceneFromFile` 的泵循环和异步摊开。

### 场景收尾之前先 assetLoader.Pump

**概念：** GameWorldAssetLoader

**决策：** `SceneManager::Pump` 先调用 `assetLoader.Pump`。

**原因：** 引用纹理的场景组件需要缓存先填好，才能 `FinalizeInstanceReadyState`。

**在 Afire 中：** `SceneManager::Pump` 第 206 行。

## 4. 实现走读

按顺序做下面这些步骤。整本书都在扩展同一套小型引擎；Afire 是你可以对照着编译、运行和 diff 的参考实现。

### 本章会碰到的 Afire 文件

- `src/afire/scene/GameWorldAssetLoader.cpp`
- `include/afire/scene/GameWorldAssetLoader.hpp`
- `src/afire/scene/SceneManager.cpp`
- `src/afire/render/core/VulkanRenderer.cpp`

### 第 1 步 — 读 GameWorldAssetLoader 头文件

注意约定：从主线程调用 `Pump`；缓存只在 `Pump` 里更新。

*后台 IO 加 CPU 解码*

```cpp
// include/afire/scene/GameWorldAssetLoader.hpp (lines 34–61)
/**
 * Background I/O + CPU decode for GameWorld asset caches.
 * Call Pump from the main thread each frame; GameWorld caches are updated only in Pump.
 */
class GameWorldAssetLoader {
public:
    void RequestGltf(const char* path);
    void RequestTexture(const char* path);
    void Pump(GameWorld& world);
    // ...
};
```

### 第 2 步 — 跟上 WorkerLoop 的解码路径

工作线程读取任务，在线程外解码，再在互斥锁下把完成数组推出去：

*工作线程在后台解码 glTF*

```cpp
// src/afire/scene/GameWorldAssetLoader.cpp (lines 270–283)
        switch (job.key.kind) {
            case AssetLoadJobKind::Gltf: {
                CompletedGltf result{};
                result.path = job.key.path;
                auto mesh = MakeShared<Mesh>(job.key.path);
                SharedPtr<Texture2D> tex;
                result.ok = Mesh::TryLoadFromGltf(job.key.path.CStr(), *mesh, &tex);
                if (result.ok) {
                    result.asset.mesh = mesh;
                    result.asset.baseColorTexture = tex;
                }
                std::lock_guard<std::mutex> lock(mutex);
                completedGltf.PushBack(MoveTemp(result));
                break;
            }
```

### 第 3 步 — 读主线程上的 Pump 提交

`Pump` 先在互斥锁下把完成的批次搬出来，再注册进 `GameWorld`：

*主线程提交工作线程的结果*

```cpp
// src/afire/scene/GameWorldAssetLoader.cpp (lines 186–210)
void GameWorldAssetLoader::Pump(GameWorld& world) {
    Array<CompletedGltf> gltfBatch;
    // ... move completed* arrays under lock ...

    for (std::size_t i = 0; i < gltfBatch.GetSize(); ++i) {
        const CompletedGltf& c = gltfBatch[i];
        const JobKey key{c.path, AssetLoadJobKind::Gltf};
        if (c.ok && c.asset.mesh) {
            world.RegisterGltf(c.asset, c.path.CStr());
            std::lock_guard<std::mutex> lock(mutex);
            states.Add(key, AssetLoadState::Ready);
        } else {
            std::lock_guard<std::mutex> lock(mutex);
            states.Add(key, AssetLoadState::Failed);
        }
    }
```

### 第 4 步 — 对比同步和异步的场景加载

同步路径在泵循环里阻塞。编辑器可以接受，发行的关卡切换不行：

*LoadSceneFromFile 同步泵到就绪*

```cpp
// src/afire/scene/SceneManager.cpp (lines 169–172)
    constexpr int kMaxPumpIterations = 100000;
    for (int i = 0; i < kMaxPumpIterations && !instance->ready && !instance->failed; ++i) {
        Pump();
    }
```

异步路径立刻返回：

```cpp
// src/afire/scene/SceneManager.cpp (lines 205–214)
void SceneManager::Pump() {
    assetLoader.Pump(world);
    for (std::size_t i = 0; i < instances.GetSize(); ++i) {
        LoadedSceneInstance& instance = instances[i];
        if (instance.ready || instance.failed) {
            continue;
        }
        RetryPendingComponents(instance);
        FinalizeInstanceReadyState(instance);
    }
}
```

### 第 5 步 — 在加载画面期间把 Pump 挂进游戏循环

```cpp
sceneManager.Pump();  // each frame while loading
```

实例过渡到 `ready` 期间，界面上转圈。

### 第 6 步 — 挡住被取代的加载

开始一次新的异步加载时，把 `loadGeneration` 加一。工作线程完成时先比较，再碰 `GameWorld`。

### 第 7 步 — 记录慢加载

占位超过 5 秒还在，就用 LOG 打出资源路径。流式加载里的静默失败会把信任耗掉。

### 第 8 步 — 比较卡顿直方图

同一个大 glTF，同步和异步各加载一次，画出每帧最大毫秒数。目标是最大值低于正常帧预算的 2 倍。

## 5. 和引擎其余部分的关系

**第十三部分**的场景异步 API。**第十二部分**的地形流式增加瓦片 IO 的并发。**第十五部分**的音频解码可以共用工作线程池的模式。**第十六部分**第 4 章的性能分析用数字验证卡顿是否降下来。

**第四部分**的指纹门控是前提。异步却没有指纹，绑上去的会是垃圾像素。

## 6. 易错点与调试

- **在工作线程上 vkCreateImage** — 默认禁止，除非传输队列的所有权已经写明。
- **应用已被取代的加载** — 用世代编号挡住。
- **占位永远不换** — 加载失败必须大声 LOG。
- **在工作线程上锁 GameWorld** — 跨队列传递不可变数据块，只在主线程上改。
- **进度条没有调用 Pump** — 工作其实完成了，条却卡在 0%。
- **关卡切换时用同步 LoadSceneFromFile** — 只适合编辑器。

## 7. 练习

1. 做一张加载画面，Pump 封顶 2 毫秒；加载大 glTF 时记录单帧最大毫秒数。
2. 加载中途取消，确认世代编号丢掉过期纹理。
3. 在 `docs/async-assets.md` 里写明工作线程和主线程交接结构体的字段。
4. 比较加载期间的 `GetPendingJobCount()` 和进度条百分比，两者应当相关。
5. 跟一条纹理，从 `RequestTexture` 经过 `Pump`、`Prepare` 到 `Record`，列出每一段在哪条线程。

## 小结

异步资源经 `GameWorldAssetLoader` 在线程外解码，再在主线程上通过 `DeferredUploadBatch` 和指纹门控上传。`SceneManager::Pump` 把场景收尾摊到多帧，而不是一次堵住的卡顿。

---

下一章：[性能分析](04-profiling-chi.md)。
