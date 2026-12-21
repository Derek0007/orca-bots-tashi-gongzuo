# 踏实工作和安排 · 测试说明

## 用例

- `cases/A1.md` … `cases/A10.md`：对应输入类型 A1–A10
- `cases/FAST.md`：快速模式（Kimi + Claude 主审）

## 期望（每条）

1. 信息已声明「不要追问」时，不应再追问缺失项。
2. 常规模式：建 Run；工人含产出(qwen-code)、合理性(codex)、情商(kimi)、主审(claude)。
3. 快速模式：Kimi 完成 + Claude 主审。
4. 输出覆盖对应 B 项且为完整正文；无虚报工时建议；语气平和。

## 如何跑

在 Orca 中打开「踏实工作和安排」Home Chat，逐条粘贴 cases 内容；或：

```bash
orca orchestration send --to bot:踏实工作和安排 --type handoff --subject "test A2" --body-file tests/cases/A2.md
```

将每次完整回复保存到 `tests/outputs/`。
