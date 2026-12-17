# 精灵动画

> **跟着做的里程碑：** 角色待机循环播放流畅，图集 UV 正确，没有渗色。

**本章你要学会：**

- 把翻页片段存成均匀网格纹理图集里的 UV 矩形。
- 在 SpriteAnimatorComponent 里每帧于 CPU 上推进动画时间。
- 接上可选的 Sprite2DCharacterAnimFsmComponent，给平台跳跃的运动片段用。

## 1. 要解决的问题

静态精灵够道具用；角色需要 **翻页动画**，随时间轮换图集格子。片段选择和帧计时归 CPU；GPU 只在实例数据里收到当前 UV 范围，绘制路径和第 1 章的实例化绘制相同。

Spark 的 `SpriteAnimatorComponent` 演示均匀网格图集；`Sprite2DCharacterAnimFsmComponent` 把片段接到二维物理速度上，做出平台跳跃的手感。里程碑：Kenney 图集上的 4 帧待机循环，边缘干净，输入时切到跳跃片段。

## 1b. 概念深挖 — CPU 管时间，GPU 管 UV 矩形

### 片段是帧范围，不是单独的纹理

动画不换网格。CPU 随时间推进帧下标，把当前图集子矩形写到 `SpriteComponent::uvRect`。静态精灵和动画精灵的实例化绘制路径相同：

```cpp
// src/spark/ecs/components/animation/SpriteAnimatorComponent.cpp (lines 12–39)
Vector4 SpriteAnimatorComponent::ComputeUniformGridUv(
        const std::uint32_t columns, const std::uint32_t rows,
        const std::uint32_t linearFrame, ...) noexcept {
    const std::uint32_t frame = linearFrame % (columns * rows);
    const std::uint32_t col = frame % columns;
    const std::uint32_t rowFromBottom = frame / columns;
    float u0 = static_cast<float>(col) / colsF;
    float v0 = static_cast<float>(rowFromBottom) / rowsF;
    // half-texel inset when atlasPixelWidth/Height known — prevents bleeding
    return {u0, v0, u1, v1};
}
```

第 0 帧在 **左下**，先沿 +X 再沿 +Y，和 Kenney 表导出一致。

### OnUpdate 推进时间；提交读 uvRect

`SpriteAnimatorComponent::OnUpdate` 选出片段下标，累加 `timeInClipSeconds`，换成线性帧，调用 `ComputeUniformGridUv`，再设置 `SpriteComponent` 的 UV 范围。提交始终读 `sc->GetUvRect()`，GPU 录制期间从不查询动画器状态。

### 状态机把速度接到片段下标，给平台跳跃用

`Sprite2DCharacterAnimFsmComponent` 把水平速度和着地状态映射到同一张图集上的走、跳、待机片段下标。Platformer2DDemo 用这个模式接 Kenney 图集：一张纹理、很多片段，每一动画帧不多一次绘制调用。

## 2. 核心概念

### 翻页片段就是 UV 矩形

**精灵动画** 不换网格，它改的是着色器每一帧采样的 **图集子矩形**。Spark 把片段存在 `SpriteAnimationClip` 里：

```cpp
struct SpriteAnimationClip {
    std::uint32_t firstFrame, frameCount;
    float framesPerSecond;
    bool loop;
};
```

CPU 随时间推进帧下标；GPU 只在 `SpriteComponent` 上收到当前 `uvRect`。顶点着色器把单位四边形 UV 重映射：`mix(uvMin, uvMax, inQuadUV)`，`sprite.vert` 里还可以半纹素内缩。这样静态和动画精灵的渲染路径相同。提交始终读 `sc->GetUvRect()`，不管这一帧是不是动画器写的。

片段的 firstFrame 是图集网格里的偏移。待机可能从整张表的第 4 帧开始。frameCount 可以小于网格总格数。不循环的片段会停在最后一帧，直到 SetClipIndex 改变。

片段是一段 **时间范围** 加上有序帧下标，不是单独的纹理。`SpriteAnimationClip` 存起止帧号和每秒帧数；`SpriteAnimatorComponent` 把经过的时间换成帧下标，再换成 UV 矩形。不均匀的片段（8 帧奔跑、2 帧跳跃）可以共处一张图集，因为 UV 数学按帧算，不按片段纹理算。从 Aseprite 或 TexturePacker 导出时，把片段边界对齐网格格，`ComputeUniformGridUv` 就不必自定义逐帧表。存归一化的 0–1 坐标，分辨率变了动画也不会坏。

导出管线应产出 **对齐网格的格子**，像素尺寸一致，这样 `AddClip` 的帧范围和图像坐标一一对应。同一张图集里片段长度不同时，用重复的最后一帧把短片段补齐，不要留空格，空格会把 UV 数学搞乱。运行时片段混合（走和跑之间交叉淡入）不在 Spark 基线里。状态机切换时直接换片段下标。内存保持扁平，因为每帧只改 UV 矩形，不改顶点缓冲。


### 均匀网格图集的约定

`SpriteAnimatorComponent` 假定图集是 **规则网格**：`columns × rows` 个等大格子。帧下标 0 在 **左下**，先沿 +X 再沿 +Y。很多精灵表工具按底部原点导出时就是这样：

```cpp
Vector4 ComputeUniformGridUv(columns, rows, linearFrame);
// returns (u0, v0, u1, v1)
```

Spark 的 `Platformer2DDemo` 里 Kenney 平台跳跃表用的就是这个布局。宽度不一的帧（变宽字形图集）需要一张逐帧显式 UV 矩形的片段表。片段结构体可以不变，只换 UV 查找函数。存归一化的 0–1 坐标，分辨率变化不会弄坏动画。

ComputeUniformGridUv 用左下原点。Tiled 的左上导出要在导入时翻转 Y。columns 或 rows 为零时护到 1，避免除以零。

Spark 的网格原点在 UV 空间的 **左下**：帧 (0,0) 在图集角上，列下标增大沿 +U，行下标增大沿 +V。导出原点在左上的工具，导入时要翻行。在资源管线说明里写一次就够。`SetUniformGrid(cols, rows)` 把单位正方形均分。PNG 里格子不是正方形也行，只要网格元数据和像素布局一致。PNG 格子之间的留白应大于 GPU 线性过滤的足迹；再配合 `sprite.vert` 的半纹素内缩，1080p 的像素画能保持干脆，4K 也不会闪。


### 时间积分与循环策略

`OnUpdate` 累加 `timeInClipSeconds += deltaTime`。循环片段用 `fmod(time, clipDuration)` 包回。一次性片段（攻击、受击）把时间钳在最后一帧，直到状态机换片段：

```cpp
localFrame = min(localFrame, frameCount - 1);  // non-loop
```

调试器暂停之后要封住 delta 时间的尖峰，否则一帧可能跳过很多下标。`SpriteAnimatorComponent` 跑在 `ComponentUpdatePriority::AnimatorPlayback`，在物理之后、渲染快照之前。兄弟组件 `SpriteComponent` 的 UV 每次更新都被覆盖；提交在 `OnRender` 期间读最终矩形。

SetClipIndex 会重置 timeInClipSeconds。从跑切到跳时，有意重新开始片段计时。fmod 循环避免长时间奔跑后的漂移累积。

动画时间用引擎时钟的 **增量时间**，不是固定的 60 Hz 步进。卡顿之后，封住每次推进的最大量，避免战斗系统跳过攻击帧。循环策略按片段：待机用取模包回；死亡片段停在最后一帧，直到玩法重置状态。切换片段时，要决定是否保留 `timeInClipSeconds`。跳跃切换通常重置为零，起手才干脆；方向奔跑的混合可能要保住脚步周期相位。提交只读当前 UV 矩形，看不到片段名或状态机状态，快照边界因此保持住。


### Sprite2DCharacterAnimFsmComponent

更高一层的 **运动状态机** 按玩法状态选片段下标。`Sprite2DCharacterAnimFsmComponent` 读取 `Rigidbody2DComponent` 的速度（若存在），在 `SpriteAnimatorComponent` 上切换待机和移动片段。战斗叠层（攻击、受击）通过黑板整数或一次性 API，暂时盖过运动片段。

把状态机加在同一个 `GameObject` 上、并且加在 `SpriteAnimatorComponent` **之前**，这样 `OnUpdate` 优先级先跑驱动，再让动画器推进选中的片段。平台跳跃演示在加载时把待机、跑、跳、攻击的下标接一次。玩法从不直接碰 UV 数学。

UpdatePriority 里 AnimationDriver 跑在 AnimatorPlayback 之前。优先级打平时，GameObject 上的组件顺序才重要。LocomotionSource 的 HorizontalAbsVelX 适合横版；SpeedSq 适合俯视。

状态机把 **物理信号**（水平速度、着地标志、按下跳跃）映射成 `SpriteAnimatorComponent` 上的片段下标。Platformer2DDemo 接上 `HorizontalAbsVelX` 阈值，走和跑的手感灵敏，又不必把速度镜像进着色器。状态机转换留在 C++ 里，单测可以断言片段变化。第十三部分的编辑器工具出现之前，不要把状态机编进 JSON。空中控制在跳跃中途改速度时，状态机应对走和跑的阈值加滞回，避免在过零处闪。朝向通常翻转 `TransformComponent` 的 X 缩放，而不是镜像 UV。渲染上的朝向和动画帧选择是两件事。


### 图集渗色与半纹素内缩

线性过滤跨过格子边界时，相邻图集像素会渗进来。Spark 在 **CPU 网格 UV 和顶点着色器两边** 都做半纹素内缩（`sprite.vert` 里假定 `kLayerSize = 512`）。从 Tiled 或 TexturePacker 导入时，在 **构建片段时** 内缩，不要在玩法里逐帧做。

渗色的症状：相邻帧的鬼影像素，动画过程中闪烁。修法是把 UV 范围每边向内收 `0.5 / atlasWidth`。用 ImGui 帧拖动条（第 7 章）停在每个格子边界上核对。

sprite.vert 的半纹素内缩用 kLayerSize 512。和真实图集尺寸不符时，内缩会错。更稳妥的是在 CPU 上按真实像素尺寸内缩。

半纹素内缩把采样的 UV 矩形每边向内收 `0.5 / atlasSize`，线性过滤就不会取到相邻格子。在 `sprite.vert` 里，重映射后的角点先内缩，再把 varying 传给片元着色器。用调试 mip 核对：把单帧放大，直到边缘颜色稳定。像素画用 `NEAREST` 过滤时，内缩仍然有帮助，尤其是美术留的单像素沟不够。相邻格子色相差很大时，渗色会变成彩色光晕。先在美术上修，再确认着色器里的内缩。


### 事件与不循环片段

不循环片段到达最后一帧后，`IsCurrentClipFinished()` 返回真。用它在攻击动画之后让状态机回到运动。玩法事件（脚步声、伤害帧）在 **帧下标变化** 时触发，不要在累加溢出的循环上触发，否则 dt 尖峰时会触发两次。

片段定义可以导出成 JSON，或嵌成 constexpr 表，供编辑器构建热重载（第十三部分）。渲染路径不变：每帧只改 `SpriteComponent::SetUvRect`。

IsCurrentClipFinished 把时间和片段时长比较，用于攻击恢复到待机。玩法特效在帧下标变化的边沿触发，不要在帧保持期间每帧都触发。

不循环片段用 **组件回调** 或玩法轮询 `IsClipFinished()` 表示完成，不读 GPU 栅栏。攻击连招在同一帧里听片段结束事件，要赶在输入缓冲吃掉下一次攻击之前。停在最后一帧的片段（死亡、胜利）保持最终 UV 矩形，直到 `SetClipIndex` 明确改状态。片段中途消失时，提交直接省略该实体，不必按精灵做 GPU 拆除。循环的环境动画（火把）应低频换片段，避免 SSBO 搅动；每帧只改 UV 矩形，不重绑管线或纹理。

## 3. 设计决策

下面每条决策都对应第 2 节的一个概念，并标出 Spark 落在哪里。

### SpriteAnimatorComponent 拥有计时

**概念：** 翻页片段就是 UV 矩形

**决策：** SpriteAnimatorComponent 拥有计时

**为什么：** 动画是模拟，在 OnUpdate 里更新，绝不在 Vulkan 录制里更新。

**在 Spark 里：** `include/spark/ecs/components/animation/SpriteAnimatorComponent.hpp`。

### ComputeUniformGridUv 静态辅助

**概念：** 均匀网格图集的约定

**决策：** ComputeUniformGridUv 静态辅助

**为什么：** 纯函数，没有 GPU 也能测。把线性下标映射成归一化矩形。

**在 Spark 里：** `SpriteAnimatorComponent.cpp` 第 11–27 行。

### 循环用 fmod，一次性用钳制

**概念：** 时间积分与循环策略

**决策：** 循环用 fmod，一次性用钳制

**为什么：** 战斗和待机的播放可预期，不必另做时钟类型。

**在 Spark 里：** `SpriteAnimatorComponent::OnUpdate` 第 89–106 行。

### 更新优先级高于动画器

**概念：** Sprite2DCharacterAnimFsmComponent

**决策：** 更新优先级高于动画器

**为什么：** 驱动选出片段下标；动画器只在该片段内推进时间。

**在 Spark 里：** `include/spark/ecs/components/animation/Sprite2DCharacterAnimFsmComponent.hpp`。

### 在 sprite.vert 的 UV 重映射里内缩

**概念：** 图集渗色与半纹素内缩

**决策：** 在 sprite.vert 的 UV 重映射里内缩

**为什么：** 即使 CPU 导入片段时忘了内缩，GPU 侧仍有一道保险。

**在 Spark 里：** `shaders/sprite.vert` 第 25–29 行。

### IsCurrentClipFinished 查询

**概念：** 事件与不循环片段

**决策：** IsCurrentClipFinished 查询

**为什么：** 玩法轮询完成，而不是用和帧率对不齐的硬编码计时器。

**在 Spark 里：** `SpriteAnimatorComponent.hpp` 第 52 行。

## 4. 实现走读

按顺序做。整本书都在扩展同一台小型引擎；Spark 是你可以编译、运行、对照差异的参考实现。

### 本章会碰到的 Spark 文件

- `include/spark/ecs/components/animation/SpriteAnimatorComponent.hpp`
- `src/spark/ecs/components/animation/SpriteAnimatorComponent.cpp`
- `include/spark/ecs/components/animation/Sprite2DCharacterAnimFsmComponent.hpp`

### 步骤 1 — 读片段结构体和网格 API

SpriteAnimationClip，以及网格 UV 辅助。

*SpriteAnimatorComponent*

```cpp
// include/spark/ecs/components/animation/SpriteAnimatorComponent.hpp (lines 15–55)
struct SpriteAnimationClip {
    std::uint32_t firstFrame = 0;
    std::uint32_t frameCount = 1;
    float framesPerSecond = 8.0F;
    bool loop = true;
};

/**
 * Advances 2D sprite frame time and updates SpriteComponent UV for a uniform grid atlas (cols × rows).
 */
class SpriteAnimatorComponent final : public GameComponent {
public:
    static constexpr ComponentKind TypeKind = ComponentKind::SpriteAnimator;

    [[nodiscard]] ComponentKind Kind() const noexcept override { return TypeKind; }

    [[nodiscard]] int UpdatePriority() const noexcept override {
        return ComponentUpdatePriority::AnimatorPlayback;
    }

    SpriteAnimatorComponent() = default;

    void OnUpdate(const FrameTiming& timing, GameObject& owner, IEngineContext& context) override;

    /** Each cell is 1/(cols) × 1/(rows); frame 0 is bottom-left, increasing along +X then +Y. */
    void SetUniformGrid(std::uint32_t columns, std::uint32_t rows) noexcept;

    void ClearClips() noexcept;
    void AddClip(const SpriteAnimationClip& clip);

    void SetClipIndex(std::uint32_t index) noexcept;
    [[nodiscard]] std::uint32_t GetClipIndex() const noexcept { return currentClipIndex; }
    [[nodiscard]] std::uint32_t GetClipCount() const noexcept {
        return static_cast<std::uint32_t>(clips.GetSize());
    }

    /** For the current clip: when <c>loop == false</c>, true once playback reaches the last frame. */
    [[nodiscard]] bool IsCurrentClipFinished() const noexcept;

    [[nodiscard]] static Vector4 ComputeUniformGridUv(
            std::uint32_t columns, std::uint32_t rows, std::uint32_t linearFrame) noexcept;
```

### 步骤 2 — 看 ComputeUniformGridUv

网格原点在左下。

*ComputeUniformGridUv*

```cpp
// src/spark/ecs/components/animation/SpriteAnimatorComponent.cpp (lines 11–27)
Vector4 SpriteAnimatorComponent::ComputeUniformGridUv(
        std::uint32_t columns, std::uint32_t rows, std::uint32_t linearFrame) noexcept {
    if (columns == 0 || rows == 0) {
        return {0.0F, 0.0F, 1.0F, 1.0F};
    }
    const std::uint32_t cells = columns * rows;
    linearFrame %= cells;
    const std::uint32_t col = linearFrame % columns;
    const std::uint32_t rowFromBottom = linearFrame / columns;
    const float colsF = static_cast<float>(columns);
    const float rowsF = static_cast<float>(rows);
    const float u0 = static_cast<float>(col) / colsF;
    const float u1 = static_cast<float>(col + 1U) / colsF;
    const float v0 = static_cast<float>(rowFromBottom) / rowsF;
    const float v1 = static_cast<float>(rowFromBottom + 1U) / rowsF;
    return {u0, v0, u1, v1};
}
```

### 步骤 3 — 走一遍 OnUpdate

推进片段；在精灵上 SetUvRect。

*OnUpdate*

```cpp
// src/spark/ecs/components/animation/SpriteAnimatorComponent.cpp (lines 68–112)
void SpriteAnimatorComponent::OnUpdate(const FrameTiming& timing, GameObject& owner, IEngineContext& /*context*/) {
    SpriteComponent* sprite = owner.GetComponent<SpriteComponent>();
    if (sprite == nullptr) {
        return;
    }
    if (clips.IsEmpty() || currentClipIndex >= clips.GetSize()) {
        return;
    }
    const SpriteAnimationClip& clip = clips[currentClipIndex];
    if (clip.frameCount == 0U) {
        return;
    }
    const std::uint32_t cells = columns * rows;
    if (cells == 0U) {
        return;
    }

    const float fps = (clip.framesPerSecond > 1.0e-6F) ? clip.framesPerSecond : 8.0F;
    const float frameDur = 1.0F / fps;
    const float clipDur = frameDur * static_cast<float>(clip.frameCount);

    timeInClipSeconds += timing.deltaTimeSeconds;
    if (clip.loop) {
        if (clipDur > 1.0e-6F) {
            timeInClipSeconds = std::fmod(timeInClipSeconds, clipDur);
        }
    } else {
        timeInClipSeconds = std::min(timeInClipSeconds, std::max(clipDur - 1.0e-4F, 0.0F));
    }

    std::uint32_t localFrame = 0U;
    if (frameDur > 1.0e-8F) {
        localFrame = static_cast<std::uint32_t>(timeInClipSeconds / frameDur);
    }
    if (!clip.loop) {
        localFrame = std::min(localFrame, clip.frameCount - 1U);
    } else {
        localFrame %= clip.frameCount;
    }

    std::uint32_t linear = clip.firstFrame + localFrame;
    linear %= cells;

    sprite->SetUvRect(ComputeUniformGridUv(columns, rows, linear));
}
```

### 步骤 4 — 定义一个 4 帧待机片段

SetUniformGrid(4,1)；AddClip 并循环。

### 步骤 5 — 给跑和跳接上状态机

Sprite2DCharacterAnimFsmComponent 的片段下标。

### 步骤 6 — ImGui 帧拖动条

调试面板显示帧下标和 UV 矩形。

### 步骤 7 — 输入时从跑切到跳

SetClipIndex，不重置变换。

### 步骤 8 — 里程碑：待机循环没有渗色

循环流畅，图集不渗色。

## 5. 和引擎其余部分怎么接

动画通过 `SpriteComponent::uvRect` 喂给 **精灵提交**（第 1 章）。**二维光照**（第 2 章）与帧下标无关。**瓦片地图**（第 4 章）用 `TilemapTileAnimatorComponent` 做动画，不用翻页。第十四部分的物理给动画状态机提供速度。

**帧图提醒：** 模拟和组件更新发生在 `OnUpdate`；快照填充在 `OnRender` 或专门的提交里；GPU 工作在 `PresentFrame`。第十一部分和第十二部分没有任何一章从玩法里引入新的 Vulkan 调用，只是快照上的新数组，以及 `VulkanRenderer` 里的录制槽。每加一种绘制，都对照第十部分的 HDR 顺序：世界内容属于 HDR 子通道；显示 UI 属于色调映射之后。

动画 UV 在 `OnUpdate` 里更新，早于提交读取 `SpriteComponent::uvRect`。物理（第十四部分）可以驱动状态机切换；渲染对此无感知。瓦片动画（第 4 章）改的是格子 ID，不是翻页。每种会动的对象选一套系统。

## 6. 陷阱与调试

- **图集渗色** — UV 内缩半个纹素；在 sprite.vert 的重映射里核对。
- **增量时间尖峰** — 卡顿后封住最大推进步数；限制 `timeInClipSeconds` 的跳跃。
- **网格尺寸错了** — `SetUniformGrid(cols, rows)` 必须和 PNG 布局一致，否则帧会斜着滑。
- **状态机在组件顺序上排在动画器之后** — 驱动必须先跑；检查 UpdatePriority。
- **在累加溢出上发事件** — 脚步在帧下标变化时触发，不要在循环把同一帧包两次时触发。

**调试流程：** 画面不对时，抓 RenderDoc 并列出 (1) 通道名，(2) 附件格式，(3) 绑定的管线，(4) 一次失败绘制的推送常量或 SSBO 字节。和同一演示上的 Spark 抓帧对照。校验错误带 VUID，去查 Khronos 规范。在 CPU 侧记下快照数组大小（`sprites`、`tilemaps`、`draws`），常常能在进 GPU 调试之前发现提交是空的。

断点之后帧被跳过时，封住增量推进，避免一整段片段在一帧里放完。在图像编辑器叠层里核对网格尺寸和 PNG。测得比较熟的演示里，状态机片段下标越界会退回待机。开发期间在你的引擎里断言。

## 7. 练习

1. 用一张横向条带 PNG（4×1 网格）做 4 帧待机循环。
2. 空格时从跑切到跳；确认不循环片段停在最后一帧，直到着地状态机接管。
3. 导出片段 JSON，运行时重载，不必重启演示。
4. 每帧记录 UV 矩形，确认在 8 fps 下格子单调变化，容差 1% 以内。
5. 写下 `SpriteAnimatorComponent` 相对 `TransformComponent` 的更新顺序。

## 小结

精灵动画在 CPU 上用 SpriteAnimatorComponent 和可选的二维动画状态机，随时间选出图集 UV 矩形，把当前矩形交给提交，GPU 实例化路径不变。

---

下一章：[瓦片地图](04-tilemaps-chi.md)。
