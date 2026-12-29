# Soul Killer 网页重制

从[重制总计划与 AI 执行约定](research/SoulKiller-网页重制调研计划.md)开始。当前处于调研阶段，网页端引擎尚未选定。

| 位置 | 用途 |
|---|---|
| [research](research/) | 重制计划、专项研究与草图。新结论更新至对应专题 |
| [original/unity](original/unity/) | 原版 Unity 工程根目录，版本见 [ProjectVersion.txt](original/unity/ProjectSettings/ProjectVersion.txt)。从 [Assets/Scripts](original/unity/Assets/Scripts/) 查实现 |
| [original/design](original/design/) | 原团队设计资料。入口为[整体设计草案](original/design/系统文档/整体设计草案.docx)和[关卡指标](original/design/关卡文档/关卡总Metric.xlsx) |
| `original/windows` | 原版 Windows 发行包，入口为 `original/windows/SoulKiller.exe`。不入库，从 [原版运行包 Release](https://github.com/Yabaa233/SoulKiller/releases/tag/original-windows) 下载 `SoulKiller-original-windows.zip` 解压到此处 |

## 仓库与多端开发

- 仓库：`https://github.com/Yabaa233/SoulKiller.git`，重制工作在 `remake` 分支。`main` 与 `JP` 分支是原仓库的日化版本，保持不变。`original/unity` 历史可用 `git log --follow` 追溯到原根目录路径。
- 新设备：先执行 `git lfs install`，再执行 `git clone -b remake https://github.com/Yabaa233/SoulKiller.git`。设计资料和 Unity 音频库都走 Git LFS。
- `original/unity` 是 2022-08 中文原版快照，调研文档中的行号都基于这个版本。

## 调研索引

1. [原版调研与重制计划](research/SoulKiller-原版调研与重制计划.md)
2. [分模块参考与体验方向](research/SoulKiller-分模块参考与体验方向.md)
3. [《哈迪斯》战斗与关卡专项调研](research/SoulKiller-哈迪斯战斗与关卡专项调研.md) · [三房草图](research/SoulKiller-战斗房间草图.svg)
4. [美术与视觉专项调研](research/SoulKiller-美术与视觉专项调研.md) · [交互视觉参考板](research/SoulKiller-视觉参考板.html)

`original/` 作为原版基线保留，后续网页实现与其分开存放。文档中的脚本短路径以 `original/unity/Assets/Scripts/` 为根，工程内 `Assets/` 路径以 `original/unity/` 为根。
