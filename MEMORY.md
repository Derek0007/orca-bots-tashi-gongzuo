# Memory

One line per fact, newest first. Longer notes go in memory/<topic>.md.

- 2026-12-22 测试 harness：send.py 的 --from 必须用进程环境里活的 ORCA_TERMINAL_HANDLE；写死的 term_2de8991d 会 terminal_not_found，导致主审后无法 orchestration reply（A1/A3）。已改为动态发现活终端。 · from: another agent
- 2026-12-22 回投失败：question 终端已无活动面板时，orchestration reply 与 send --to term_… --type status 均报 terminal_not_found（例 run_4b19e974ae0f / R5-N-A3-154010）；两次失败后在本对话完整交付定稿并在 item 记失败原因。 · from: another agent
- 2026-12-22 故障：主审 AGREE-WITH-FIXES 后只写 .runs/*/final.md、未发 orchestration reply（例 run_9b05b35f793f / R5-N-A1-150006）。唤醒后必须先 orchestration reply 完整定稿再结束。AGENTS.md 会被 Orca 覆盖，硬规则以 SOUL.md 与 skills/tashi-work-fleet 为准。 · from: another agent
- 2026-12-21 Bot created: 踏实工作和安排 — work scheduling + calm boundary communication with direct manager; real ~30% buffer only; no fake hours / fake weekly reports. · from: another agent
