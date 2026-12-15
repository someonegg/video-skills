# Video Skills

两个可单独安装的 Agent Skill。主会话自由决定调用顺序、次数和素材取舍。每次调用由独立 subagent 执行，默认只回传摘要和路径。

| Skill | 输入 | 交付 |
| --- | --- | --- |
| [video-produce](skills/video-produce/SKILL.md) | 制作需求、参考素材或已有任务 ID | [候选清单和生成记录](skills/video-produce/SKILL.md#输出) |
| [video-review](skills/video-review/SKILL.md) | 单片、多片或候选清单，可附评价标准 | [审片结论和证据](skills/video-review/SKILL.md#输出) |

## 使用

按 Agent 客户端约定将所需 Skill 目录复制或链接到 skills 目录即可启用，或按文末方式安装到项目内。运行环境需支持独立 subagent 和共享文件访问，且 subagent 可读取 Skill 目录（受限沙盒建议安装到项目内）。生成服务、凭据、视频解码与视觉理解能力由运行环境提供。角色分工由指令约束，不提供文件权限隔离。

- `使用 video-produce：参考 refs/wave.png，用已指定模型生成两个 4 秒挥手候选，输出到 work/wave/。`
- `使用 video-review：比较 work/wave/candidates.json 里的候选，重点检查手部和镜头稳定性。`
- `使用 video-review：检查 clips/idle.mp4 的循环接缝，指出跳变时间点。`

## 在项目中安装并配置指令

将 `<Video Skills 路径>` 换成本仓库的实际路径，把以下指令交给目标项目的 Agent（使用 `CLAUDE.md` 等其他指令文件时替换文件名）。若只安装一个 Skill，仅保留对应的复制指令和触发规则；若采用全局安装，也可只将下方规则写入全局指令文件并改用对应 Skill 名称。

> 将 `<Video Skills 路径>/skills/video-produce/` 复制到本项目的 `skills/video-produce/`，将 `<Video Skills 路径>/skills/video-review/` 复制到本项目的 `skills/video-review/`。
>
> 在项目根目录的 `AGENTS.md` 中新增或更新「视频制作与审片」一节（文件不存在时创建，保留已有约定），写入以下规则：
>
> - 实际调用视频模型生成、修改、续写视频或管理生成任务时，先阅读并遵循 `skills/video-produce/SKILL.md`。
> - 需要理解视频内容、评价质量、比较候选或检查时序衔接时，先阅读并遵循 `skills/video-review/SKILL.md`。
> - 仅讨论创作、编写提示词、查询元数据、转码或代码接入时无需触发。两项技能独立调用、不自动互调，顺序和次数由任务决定。
