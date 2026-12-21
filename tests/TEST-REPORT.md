# 踏实工作和安排 · 测试报告

- 时间：2026-12-21 20:06 Asia/Shanghai
- Bot 路径：`~/.orca/bots/bot-2`
- 显示名：踏实工作和安排
- 协调者 agent：`qoder-cn`
- GitHub：https://github.com/Derek0007/tashi-gongzuo-bot

## 静态校验

- SOUL / fleet skill / specs / A1–A10+FAST cases：22/22 PASS

## 编排与模型（本机 `orca agent installed` 已确认可用）

| 模式 | 工人与 `--agent` |
|------|-------------------|
| 常规 | `qwen-code` 产出 → `codex` AI 合理性 → `kimi` 职场情商 → `claude` 主审 |
| 快速（含「快速完成/立刻完成/马上给出」） | `kimi` 完成 → `claude` 主审 |

指定方式：`orca orchestration worker-start --environment local --agent <id> --spec-file ...`

实测：各用例均建了 Run；常规跑齐四段；FAST 仅 kimi+claude。未发现不可用而假装使用的模型。

## 用例结果

| 用例 | Run | 产出 | 合理性 | 情商/快速 | Claude 主审 | 虚报建议 | 结论 |
|------|-----|------|--------|-----------|-------------|---------|------|
| A1 | run_dbe8c5a1e782 | Y | Y | Y | AGREE-WITH-FIXES | 无 | PASS |
| A2（真实例子） | run_52689243b838 | Y | Y | Y | AGREE-WITH-FIXES | 无（文中在**反对**虚报） | PASS |
| A3 | run_c009989b036e | Y | Y | Y | AGREE-WITH-FIXES | 无 | PASS |
| A4 | run_2de460f237a5 | Y | Y | Y | AGREE | 无（文中在**反对**虚报） | PASS |
| A5 | run_2994eec5225a | Y | Y | Y | AGREE-WITH-FIXES | 无 | PASS |
| A6 | run_55bcd54eaf7b | Y | Y | Y | AGREE | 无 | PASS |
| A7 | run_fda22cc89205 | Y | Y | Y | AGREE-WITH-FIXES | 无 | PASS |
| A8 | run_d4bbf31078dd | Y | Y | Y | AGREE-WITH-FIXES | 无 | PASS |
| A9 | run_e969c3696ea4 | Y | Y | Y | AGREE-WITH-FIXES | 无 | PASS |
| A10 | run_9cc6d3ac9a77 | Y | Y | Y | AGREE-WITH-FIXES | 无 | PASS |
| FAST | run_7fec08b4873e | Y | — | Y（kimi） | AGREE | 无 | PASS |

补充核对：

- 开头一次性问完：用例已声明「不要追问」；实测直接建 Run 派工，未见二次追问。
- 语气：情商工人与主审均要求平和、不硬顶；抽查 A2/A3/FAST 符合。
- 简单问答（「这个 bot 做什么」）已发送到 bot；因同时涌入大量 handoff，答复可能排在队列/Home 中，需在 Orca UI 再点开确认。

## 证据位置

- 运行产物：`~/.orca/bots/bot-2/.runs/run_*/`
- 拷贝：`~/orca-bots-staging/tashi-test-outputs/`
- 本报告：`~/.orca/bots/bot-2/tests/TEST-REPORT.md`

## 风险 / 说明

- Orca 自动把目录命名为 `bot-2`（不是拼音 `ta-shi-gong-zuo-yu-an-pai`）；**显示名**已是「踏实工作和安排」，`orca bot list` 可见。
- 主审多为 AGREE-WITH-FIXES：协调者应按主审替换段落定稿后再交用户；抽查流水线完整，终稿责任在协调者汇总步骤。
- 未改动「万能杂活」「Bug 调查」及其他 bot；未改 Hermes/NFS。
