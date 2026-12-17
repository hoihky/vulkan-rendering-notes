# 第十五部分：音频、AI 与脚本

接上播放和空间音频，加上基于转向的移动 AI，并托管 C# 脚本。脚本每帧改的是游戏状态，不是 Vulkan 句柄。

| # | 章节 |
|---|---------|
| 1 | [声音引擎](01-audio-chi.md) |
| 2 | [空间音频](02-spatial-audio-chi.md) |
| 3 | [AI 转向](03-ai-steering-chi.md) |
| 4 | [C# 脚本](04-scripting-chi.md) |

**脉络：** `SoundEngine` 的 PumpFrame → 空间听者加上 `SoundCueComponent` 刷新 → `SteeringComposer` 读 `AiBlackboard` → `SparkInterop` 的 C ABI 给托管玩法用。

下一篇：[第十六部分 — 上线加固](../part-16-production/index-chi.md)。
