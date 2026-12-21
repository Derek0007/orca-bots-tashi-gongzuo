# 踏实工作和安排（Orca Bot）

帮用户理清工作安排，并在直属领导认知不足、习惯性加活时，准备平和、可执行的沟通说法与带**真实缓冲**的排期。

## 安装位置（Mac）

- Orca bot 目录：`~/.orca/bots/<自动生成或 ta-shi-gong-zuo-yu-an-pai>/`
- 显示名：`踏实工作和安排`
- 协调者 agent：`qoder-cn`

## 编排

| 模式 | 工人 |
|------|------|
| 常规 | `qwen-code` 产出 → `codex` AI 合理性 → `kimi` 职场情商 → `claude` 主审 |
| 快速（含「快速完成/立刻完成/马上给出」） | `kimi` 完成 → `claude` 主审 |

模型通过 `orca orchestration worker-start --agent <id>` 指定；`orca agent installed` 可核对本机是否安装。

## 边界

- 约 30% **真实**缓冲（验证/联调/返工/等资源/澄清）
- **禁止**虚报工时、假周报、「排上但不做」
- 不替用户对外发消息，只给可复制草稿

## 关键文件

- `SOUL.md` — 身份、A/B 规格、Never
- `skills/tashi-work-fleet/SKILL.md` — 建 Run、派工、验收门
- `specs/` — 工人 spec 模板
- `tests/cases/` — A1–A10 与 FAST 用例

## 测试

见 `tests/README.md`。完整跑法：在 Orca 打开本 bot，粘贴 `tests/cases/*.md`。
