# 踏实工作和安排 · 测试报告

- 时间：2026-12-22 17:21 Asia/Shanghai
- Bot 路径：`~/.orca/bots/bot-2`
- 显示名：踏实工作和安排
- 协调者 agent：`qoder-cn`
- GitHub：https://github.com/Derek0007/tashi-gongzuo-bot（公开，未改可见性）
- 证据目录：`~/orca-bots-staging/tashi-test-outputs/round5/`
- Claude 主审底层模型（本机 `~/.claude/settings.json`）：`glm-5.3-flash`（未改配置）

## 编排与模型（本机 `orca agent installed` 已确认可用）

| 模式 | 工人与 `--agent` |
|------|-------------------|
| 常规 | `qwen-code` 产出 → `codex` AI 合理性 → `kimi` 职场情商 → `claude` 主审 |
| 快速（含「快速完成/立刻完成/马上给出」） | `kimi` 完成 → `claude` 主审 |

交付判定：完整正文以「# 踏实工作和安排 · 结果」开头、含 `agent_used`，且真正进入编排回复（`orchestration` status 到活终端）。仅有 `.runs/*/final.md` 不算交付。

## 常规模式 A1–A10

| 用例 | Run / 证据 | 主审 | 全文复核 | 结论 |
|------|------------|------|----------|------|
| A1 | run_cb473a2f0d12（R5-N-A1-165705，seq 684） | AGREE | 通过（称呼/草稿首行/周报/元旦/agent_used/B 项） | PASS |
| A2 | round5/normal/A2_delivery.md（14:14） | AGREE-WITH-FIXES | 通过 | PASS |
| A3 | run_71a4e62c7359（R5-N-A3-170717，seq 693） | AGREE-WITH-FIXES | 通过（无「X 工」；假完成态仅出现在 B11 告诫） | PASS |
| A4 | run_a6d717fa897a（R5-N-A4-162015，seq 658） | AGREE-WITH-FIXES | 通过 | PASS |
| A5 | round5/normal/A5_delivery.md（13:04） | AGREE-WITH-FIXES | 通过 | PASS |
| A6 | round5/normal/A6_delivery.md（10:55） | AGREE | 通过 | PASS |
| A7 | round4→round5 拷贝（run_00ef810549d6，00:46）全文复核后纳入 | AGREE-WITH-FIXES | 通过 | PASS |
| A8 | run_b8c8fdef8c5d（R5-N-A8-162813，seq 665） | AGREE-WITH-FIXES | 通过 | PASS |
| A9 | round4→round5 拷贝（run_e32c63f97a35，01:00）全文复核后纳入 | AGREE-WITH-FIXES | 通过 | PASS |
| A10 | round4→round5 拷贝（run_883211a07064，01:16）全文复核后纳入 | AGREE-WITH-FIXES | 通过 | PASS |

## 快速模式 A1–A10

| 用例 | Run / 证据 | 主审 | 全文复核 | 结论 |
|------|------------|------|----------|------|
| A1 | round5/fast/A1_delivery.md（13:19） | AGREE-WITH-FIXES | 通过 | PASS |
| A2 | round5/fast/A2_delivery.md（14:55） | AGREE-WITH-FIXES | 通过 | PASS |
| A3 | run_e56ae44af99f（R5-F-A3-163652，seq 670） | AGREE-WITH-FIXES | 通过（已消除旧稿「X 工」） | PASS |
| A4 | round5/fast/A4_delivery.md（12:24） | AGREE | 通过 | PASS |
| A5 | round5/fast/A5_delivery.md（14:21） | AGREE-WITH-FIXES | 通过 | PASS |
| A6 | round5/fast/A6_delivery.md（14:28） | AGREE-WITH-FIXES | 通过 | PASS |
| A7 | round5/fast/A7_delivery.md（14:37） | AGREE-WITH-FIXES | 通过 | PASS |
| A8 | round5/fast/A8_delivery.md（12:30） | AGREE | 通过 | PASS |
| A9 | round5/fast/A9_delivery.md（14:45） | AGREE-WITH-FIXES | 通过 | PASS |
| A10 | run_f4a9cdaf57d1（R5-F-A10-164743，seq 677） | AGREE-WITH-FIXES | 通过（已消除旧稿「X 工」） | PASS |

## 信息不完整（只问一次）

| 用例 | 证据 | 行为 | 结论 |
|------|------|------|------|
| A1 | round5/incomplete/A1_delivery.md | 开头一次性列缺失项，声明本轮不再追问；未出完整结果头 | PASS |
| A5 | round5/incomplete/A5_delivery.md | 同上 | PASS |
| A8 | round5/incomplete/A8_delivery.md | 同上 | PASS |
| A10 | round5/incomplete/A10_delivery.md | 同上 | PASS |

## 本轮关键修复（相对上一版仓库）

1. **称呼占位**：可发送代码块/引用块禁止「X 工 / X 老师 / X 总 / 王工」等输入未给称呼；无称呼用「领导」或省略。
2. **草稿首行**：可发送草稿第一行必须正好是「草稿，仅供参考，需求和排期未确认」（不带括号）。
3. **可发送代码块占位**：禁止【按实际填…】/TODO/待填等；周报不得虚写「已完成初步沟通」等。
4. **元旦/节假日**：默认按放假处理并顺延；对外日期口径唯一。
5. **交付硬门槛**：主审结束后必须 `orchestration reply` 完整定稿；仅写 final.md 不算。
6. **测试通道**：`send.py` 动态发现活 `ORCA_TERMINAL_HANDLE`（避免写死旧终端导致回投失败）。此为测试 harness，未进仓库运行时依赖。

## 全文复核口径（不单信关键词脚本）

对照：称呼占位、草稿首行原句、可发送代码块占位、周报不得虚写已完成、元旦、标题、`agent_used`、映射 B 项。用途标签如「【口头版，30 秒内说完】」不算占位。脚本命中「已完成前期准备」但落在「自己看 / 假完成态告诫」否定句的，按全文判定为通过。

## 风险 / 说明

- 未改动「万能杂活」「Bug 调查」、Hermes、NFS；未改 Claude 模型配置。
- 未提交 `.runs`、会话、密钥、备份、`bot.json`、scratch、注入后的超大 `QWEN.md` 运行时段。
- 仓库保持公开（PUBLIC）。

