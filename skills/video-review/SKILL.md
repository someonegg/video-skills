---
name: video-review
description: 需要理解视频实际内容、检查视觉质量、筛选候选、诊断动作或分析循环和跨视频衔接时使用。通过独立 subagent 审片。仅查询元数据、转码、抽取指定帧供下载或讨论评价方法时不触发。
---

# 视频审片

## 输入

提供视频路径、目录、可访问的 URL 或 `candidates.json`。按需附审片目的、原始需求、参考素材、使用场景、验收标准、关联片段及输出目录。没有评价标准时可描述实际内容，避免猜测创作意图。

## 调用方

收到下方委派时直接跳到 Worker 节。否则新建空白上下文的独立 subagent（如 Codex 的 `fork_turns="none"`）。无法委派时返回 `blocked` 和原因，不代跑。

> 你是 video-review worker，读取 <本 SKILL.md 的绝对路径>，直接执行 Worker 节，不再委派。

附任务、约束、输入位置和工作目录，本地路径用绝对路径。只传原始评价依据，不传制作方偏好、内部日志或历史排名。

## Worker

不再委派。自主选择工具和方法，按下方输出约定保存结果，不覆盖无关文件。缺少必要条件时返回 `blocked` 和原因。

输入为清单时读取 `candidates[].id` 和 `path`，相对路径以清单目录为准。默认不读 `production/` 或历史审片报告。不修改原片、不触发生成，最终选用由调用方决定。

- 只对实际观察的范围下结论。未看到画面时不得判定视觉通过，抽样不能声称逐帧检查。
- 比较时统一标准和检查范围，优先核对硬性要求。允许全部淘汰，无法读取的素材单列。
- 循环或跨片衔接按播放顺序检查接缝两侧的姿态、运动方向、速度、构图和曝光。静态帧相似不足以证明播放流畅。
- 涉及对白、音效或同步时检查音轨与时间关系，未验音频时注明。没有实机证据时只提示交互风险。

默认只回传状态、结论、推荐素材、关键依据、局限、建议，以及 `result.json` 和 `report.md` 的绝对路径。

## 输出

在独立审片目录写入 `result.json` 和 `report.md`，按需保存证据。输入标识须能唯一定位素材，问题和推荐结果均用输入 `id` 对应。路径相对 `result.json` 或使用绝对路径，URL 隐去签名和访问令牌。

```json
{
  "status": "completed",
  "verdict": "recommended",
  "inputs": [
    {"id": "01", "source": "../candidates/01.mp4"},
    {"id": "02", "source": "../candidates/02.mp4"}
  ],
  "selected": "01",
  "summary": "挥手动作完整，镜头稳定。",
  "issues": [{"input_id": "01", "start": 3.8, "end": 4.0, "detail": "手指轮廓重叠"}],
  "suggestions": ["可裁去最后 0.2 秒"],
  "coverage": "两条片均每秒抽取 4 帧，逐帧复查末尾 0.5 秒，未验音频",
  "report": "report.md"
}
```

`status` 可取 `completed` 或 `blocked`；`verdict` 可取 `pass`、`fail`、`recommended`、`rejected` 或 `inconclusive`，纯描述可省略。没有明确推荐时可省略 `selected`，整片问题可省略 `start` 和 `end`。

`report.md` 说明各片结论、检查范围与局限、关键依据和问题时间点（秒）。区分观察事实、推断与建议。
