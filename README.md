---
license: mit
language:
- zh
pretty_name: Frontier Work Trajectories ZH
tags:
- agent-trajectories
- chain-of-thought
- chinese
- tool-calling
- trajectory-rewrite
- benchmark
---

# Frontier Work Trajectories ZH

将公开评测轨迹重写为中文第一人称工作轨迹的数据集。保留“消息 + 工具调用 + 工具结果”的 JSON 轨迹结构，主要改写其中的思考与工作叙述文字。
覆盖 Claude、GPT、Gemini、MiniMax 系列共 17 个模型，来源随批次持续增加。

## 重要说明

- 不是模型原始隐藏思维链的泄露或逐字复述；属于基于公开可观察轨迹的再创作式重构，允许删减、合并、扩写与改写。
- 工具调用参数与结果按原始记录回填；超长结果会截断并标记 `result_truncated`。
- 凭据样式字符串统一替换为 `[REDACTED_*]`，避免公开仓库触发密钥扫描。
- 每条记录保留来源 URL、任务、模型与原始字符数，便于追溯。

## 重写标准

1. 动态压缩比按任务内部节点难度决定：同一个任务里，根因定位、失败排除、实验设计、安全边界、架构取舍、关键参数/报错和验证证据等难点压缩更少（单回合 400—900 汉字，特别难可 1000+ 汉字并分多段）；列目录、重复轮询、批量同类命令、模板化状态汇报和原地打转等简单/低价值节点压到 1—3 句（约 40—120 汉字），必要时合并或跳过。
2. 不按整条任务的难度统一总字数或统一每条长度；同一记录内逐回合思考长度应有明显起伏（难的地方长，简单的地方短），整体长度由素材中高价值难点的数量决定。
3. 保留并扩展思考、搜索、试错、验证过程，写成工作轨迹而非工作摘要；复杂调试、审计与架构任务保留推理链、失败尝试和验证证据。
4. 去除 AI 腔、模板腔与免责声明腔，保留具体主体性。
5. 避免死板模板：不强行统一人称/时态/语气，按原文保留视角；不把探索压成“先…再…+下一步”的操作手册，保留决策分支、犹豫、推翻和未下结论；只把已验证内容写成确定事实，猜测和模糊地带直接说明状态；不强制段末下一步或固定 [final] 总结，允许以问题、假设、悬念、半句或空结尾收束。禁止高频边界声明句式（“不……也不……”“不把 X 当成/当作 Y”“如实说明/不猜/不凭空推测/不编造/不夸大/不假设/不下结论”“不是……而是……”“不是……，是……”），出现就逐句改成直接的事实或动作陈述。
6. 体现责任感、善意、共情与对他人处境的考虑，不美化伤害或欺骗。
7. 去掉无意义重复、空洞套话与低质量内容，不注水、不编造素材外事实。
8. 新批次记录在 `meta.required_reasoning_effort`（`low` / `medium` / `high` / `xhigh` / `max`）与 `meta.reasoning_effort_reason` 中标注完成该任务所需的最低有效推理强度，对应市面模型推理强度档位：三档模型为 low/medium/high，五档模型在其上增加 xhigh/max；该字段仅作任务级元数据，不决定统一字数。原始运行配置中的 `meta.reasoning_effort` 保持原样，在 `meta.complexity` 中保留原始轨迹复杂度指标。

## 数据格式

`data/trajectories_part_01.jsonl` … `data/trajectories_part_08.jsonl` 为全量按 GitHub 单文件大小限制切分的 8 卷 JSONL（按文件名顺序拼接即完整 `trajectories.jsonl`）；`data/by_model/<model>.jsonl` 为按模型分片；Hugging Face 版本提供未切分的 `data/trajectories.jsonl` 与 `data/by_source/<source>.jsonl`。每行一个 JSON 对象，核心字段：

```json
{
  "id": "...",
  "model": "Claude Opus 5.5",
  "source": "PreTrainBench/traces",
  "task": "...",
  "title": "...",
  "language": "zh-CN",
  "trajectory": {
    "format": "messages_with_tool_calls",
    "messages": [
      {"role": "user", "content": "任务说明"},
      {"role": "assistant", "source_step": 12, "thinking": "中文工作思考", "content": "可选对外说明",
       "tool_calls": [{"name": "bash", "arguments": {"command": "..."}, "result": "..."}]},
      {"role": "assistant", "content": "收尾反思", "final": true}
    ]
  },
  "rewritten_text": "便于检索的纯文本拼接",
  "provenance": {"source_url": "...", "original_chars": 0},
  "stats": {"chars": 0, "chinese_chars": 0, "assistant_turns": 0, "tool_calls": 0}
}
```

## 当前统计

- 记录数：3988
- 总字符数：19250316
- 中文字符总数：9078722
- 保留工具调用数：86852

| 模型 | 记录数 |
| --- | ---: |
| Claude Fable 5.2 | 276 |
| Claude Opus 5.5 | 695 |
| Claude Opus 5.6 | 166 |
| GPT-6.3 Astra | 270 |
| Gemini 4 Neon | 344 |
| Claude Sonnet 5.5 | 317 |
| Gemini 4 Carbon | 256 |
| Claude Fable 5.1 | 158 |
| GPT-6 Astra | 220 |
| GPT-6.1 Terra | 176 |
| GPT-6.2 Astra | 230 |
| Gemini 4 Hydrogen | 167 |
| GPT-6.1 Sol | 170 |
| GPT-6.2 Sol | 231 |
| Gemini 4 Argon | 187 |
| Gemini 4 Helium | 20 |
| MiniMax M4 | 105 |

| 来源 | 记录数 |
| --- | ---: |
| 0xBakeer/halo-competition-trajectories (Antigravity carbon-strategist log) | 1 |
| 1F916 public AI agent society archive (1f916.ai, real open-ended multi-agent forum logs) | 25 |
| AI Village public agent archive (theaidigest.org/village, actual-launch-1_2026-12-03, real open-ended multi-agent society logs) | 2 |
| AI Village public agent archive (theaidigest.org/village, actual-launch-1_2026-12-04, real open-ended multi-agent society logs) | 15 |
| AI Village public agent archive (theaidigest.org/village, actual-launch-1_2026-12-11, real open-ended multi-agent society logs) | 15 |
| AI Village public agent archive (theaidigest.org/village, actual-launch-1_2026-12-14, real open-ended multi-agent society logs) | 17 |
| AI Village public agent archive (theaidigest.org/village, actual-launch-1_2026-12-16, real open-ended multi-agent society logs) | 22 |
| AI Village public agent archive (theaidigest.org/village, actual-launch-1_2026-12-17, real open-ended multi-agent society logs) | 32 |
| AI Village public agent archive (theaidigest.org/village, actual-launch-1_2026-12-18, real open-ended multi-agent society logs) | 25 |
| AI Village public agent archive (theaidigest.org/village, actual-launch-1_2026-12-19, real open-ended multi-agent society logs) | 9 |
| AI Village public agent archive (theaidigest.org/village, frontier-village_2026-12-10, real open-ended multi-agent society logs) | 6 |
| AI Village public agent archive (theaidigest.org/village, frontier-village_2026-12-11, real open-ended multi-agent society logs) | 6 |
| AI Village public agent archive (theaidigest.org/village, frontier-village_2026-12-14, real open-ended multi-agent society logs) | 6 |
| AI Village public agent archive (theaidigest.org/village, frontier-village_2026-12-15, real open-ended multi-agent society logs) | 6 |
| AI Village public agent archive (theaidigest.org/village, frontier-village_2026-12-16, real open-ended multi-agent society logs) | 6 |
| AI Village public agent archive (theaidigest.org/village, frontier-village_2026-12-17, real open-ended multi-agent society logs) | 6 |
| AI Village public agent archive (theaidigest.org/village, frontier-village_2026-12-18, real open-ended multi-agent society logs) | 5 |
| AI Village public agent archive (theaidigest.org/village, main_2026-11-23, real open-ended multi-agent society logs) | 1 |
| AI Village public agent archive (theaidigest.org/village, main_2026-11-24, real open-ended multi-agent society logs) | 2 |
| AI Village public agent archive (theaidigest.org/village, main_2026-11-25, real open-ended multi-agent society logs) | 2 |
| AI Village public agent archive (theaidigest.org/village, main_2026-11-27, real open-ended multi-agent society logs) | 1 |
| AI Village public agent archive (theaidigest.org/village, main_2026-11-30, real open-ended multi-agent society logs) | 1 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-01, real open-ended multi-agent society logs) | 12 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-02, real open-ended multi-agent society logs) | 10 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-03, real open-ended multi-agent society logs) | 1 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-04, real open-ended multi-agent society logs) | 1 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-05, real open-ended multi-agent society logs) | 6 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-07, real open-ended multi-agent society logs) | 6 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-08, real open-ended multi-agent society logs) | 4 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-09, real open-ended multi-agent society logs) | 5 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-10, real open-ended multi-agent society logs) | 10 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-11, real open-ended multi-agent society logs) | 8 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-14, real open-ended multi-agent society logs) | 8 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-15, real open-ended multi-agent society logs) | 23 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-16, real open-ended multi-agent society logs) | 9 |
| AI Village public agent archive (theaidigest.org/village, main_2026-12-17, real open-ended multi-agent society logs) | 12 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-09-22, real open-ended multi-agent society logs) | 1 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-10-15, real open-ended multi-agent society logs) | 2 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-10-29, real open-ended multi-agent society logs) | 1 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-11-06, real open-ended multi-agent society logs) | 1 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-11-12, real open-ended multi-agent society logs) | 6 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-11-23, real open-ended multi-agent society logs) | 2 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-11-24, real open-ended multi-agent society logs) | 3 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-11-25, real open-ended multi-agent society logs) | 2 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-11-27, real open-ended multi-agent society logs) | 2 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-11-30, real open-ended multi-agent society logs) | 1 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-01, real open-ended multi-agent society logs) | 10 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-02, real open-ended multi-agent society logs) | 10 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-03, real open-ended multi-agent society logs) | 10 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-04, real open-ended multi-agent society logs) | 10 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-07, real open-ended multi-agent society logs) | 3 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-08, real open-ended multi-agent society logs) | 3 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-09, real open-ended multi-agent society logs) | 2 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-10, real open-ended multi-agent society logs) | 1 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-11, real open-ended multi-agent society logs) | 10 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-14, real open-ended multi-agent society logs) | 11 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-15, real open-ended multi-agent society logs) | 8 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-16, real open-ended multi-agent society logs) | 10 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-17, real open-ended multi-agent society logs) | 11 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-18, real open-ended multi-agent society logs) | 13 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-19, real open-ended multi-agent society logs) | 8 |
| AI Village public agent archive (theaidigest.org/village, real open-ended multi-agent society logs) | 33 |
| AI Village public agent archive (theaidigest.org/village, saboteur-rpg_2026-11-04, real open-ended multi-agent society logs) | 3 |
| AI Village public agent archive (theaidigest.org/village, saboteur-rpg_2026-11-05, real open-ended multi-agent society logs) | 3 |
| AI Village public agent archive (theaidigest.org/village, saboteur-rpg_2026-11-06, real open-ended multi-agent society logs) | 3 |
| AI Village public agent archive (theaidigest.org/village, saboteur-rpg_2026-11-09, real open-ended multi-agent society logs) | 3 |
| AI Village public agent archive (theaidigest.org/village, saboteur-rpg_2026-11-10, real open-ended multi-agent society logs) | 3 |
| AgentLogs (risenlab/agentlogs) real GitHub Copilot agent sessions | 10 |
| Baldanders / Talos severian.dev redacted agent transcripts | 26 |
| BespokeBench traces (embucket.com/bespokebench/traces) | 11 |
| BinceQu/RoboHarness-assets (astra-v2-behavior) | 3 |
| Blood on the Clocktower real v17 multi-seat game conversations (dwarkesh/clocktower-games, Hugging Face) | 19 |
| Botsfolio live AI trading records (botsfolio/ai-trading-live-records, built 2026-12-19) | 3 |
| Buyout Game real multi-agent bargaining/transfer game transcripts (lechmazur/buyout_game, December 2026 fresh games) | 22 |
| Buyout Game real multi-agent bargaining/transfer game transcripts (lechmazur/buyout_game, December 2026 fresh games, MiniMax M4) | 8 |
| Buyout Game real multi-agent bargaining/transfer game transcripts (lechmazur/buyout_game, December 2026) | 16 |
| CommonTraces public agent logs (commontraces.org, CC0 real-world coding sessions) | 202 |
| DevMortimer/warden-omen-v2-trajectories (White Circle Halo multi-agent sessions) | 12 |
| Director's Chair creative production desk real session (Fable 5.2 vs Gemini 4 Carbon vs GPT-6.2 Astra, Nov 2026) | 3 |
| Docs-over-Priors Halo coding-agent session export (Kaggle emreocell/docs-over-priors-trajectories) | 32 |
| Dream-Folding-Bench/casp17-agent-sessions (real CASP17 coding-agent protein structure prediction sessions, Gemini 4 Neon via Gemini CLI) | 8 |
| Fable 5.2 vs Chess.com bot ladder real games (fable-chess, per-move reasoning + PGN, Nov 2026) | 3 |
| FlaneAI/Claude-Code-Opus-5.5-Reasoning-summaries-Scientific-Research-Agents | 2 |
| FrontierCS2/FrontierCS-2-runs | 107 |
| FrontierML | 90 |
| FrontierML (frontierml.org, Induction Labs) official trial trajectories | 10 |
| FrontierSWE official traces | 21 |
| GPT-6.1 Sol real coding runs in omgisgithub/chinese-ai-cheaper (GitHub, OpenCode harness) | 2 |
| GitHub Cenrax/weight-space-programming-claude — Claude Opus 5.5 weight-space programming transcripts | 4 |
| GitHub DerongDeng-dero/selective-credit-transport — Gemini 4 Carbon Antigravity blind scientific-task session | 1 |
| GitHub Gist kevinlondon/57b3e27a — verbatim GPT-6.1 Sol runs behind the transcript-trust experiment | 1 |
| GitHub Gist xa8zz/c9e7fc46 — GPT-6 Astra robot block-sorting session transcript (Codex CLI) | 1 |
| GitHub Gist: ChandanKT-git/01c57e68fbb17091b292c7634226c2a7 (real 45-turn Antigravity coding session log, Gemini 4 Carbon) | 1 |
| GitHub Gist: konard/0e5aaf1339da6b0c9efcbf6442c5f5c9 (real Codex session log, GPT-6.2 Sol) | 1 |
| GitHub Gist: konard/162c21998ffe4b6966a99740b45b1352 (real Codex session log, GPT-6.2 Sol) | 1 |
| GitHub Gist: konard/50de2efcd26f057f1b8c7be0ffb83d66 (real Codex session log, GPT-6.3 Astra) | 1 |
| GitHub Gist: konard/5172b3078adcd61ca88723de3b46c276 (real Claude Code session log, Claude Opus 5.5) | 1 |
| GitHub Gist: konard/51db3726d61caedb0ef2e64c91b32ab3 (real Claude Code session log, Claude Fable 5.2) | 1 |
| GitHub Gist: konard/61480ad20d8d0aa1ac401b3ee707c467 (real Codex session log, GPT-6.3 Astra) | 1 |
| GitHub Gist: konard/748035bf0cf7a18610017f6b9b41f0a3 (real Claude Code session log, Claude Opus 5.5) | 1 |
| GitHub Gist: konard/79702446eb88f8797865d14eecab9882 (real Codex session log, GPT-6.3 Astra) | 1 |
| GitHub Gist: konard/7bd8c501a9cf9b8df6e71c77ebe6c119 (real Codex session log, GPT-6.1 Sol) | 1 |
| GitHub Gist: konard/816564cdac276fc9e3efd2819b5eb87e (real Antigravity CLI session log, Gemini 4 Hydrogen) | 1 |
| GitHub Gist: konard/d3d04c6d38695d26cc2c58e77eeec26c (real Codex session log, GPT-6.1 Sol) | 1 |
| GitHub Gist: punyakrit/05239cafeddb0d29752811015329c116 (real Lomi Labs take-home Claude Code session logs, Claude Opus 5.5) | 1 |
| GitHub Gist: shekohex/58d2302bfebf4882bba01789b2a5a64d (real Firma take-home Claude Code session transcript, Claude Opus 5.5) | 1 |
| GitHub IAI-Researching/Performance-Comparison-Demos — autonomous multi-model 3D physics demo build sessions | 19 |
| GitHub bradhinkel/weight-space-tuning — Claude Fable 5.2 direct weight-editing sessions (non-benchmark replication) | 4 |
| GitHub carrollco/did-it-learn — Gemini 4 Argon managed-agent drone-controller build sessions | 5 |
| GitHub hamzmu/astra-opus-libero-loho — GPT-6 Astra & Claude Opus 5.5 simulated Panda arm sessions | 4 |
| GitHub morganlinton/vulcanbench-gemini4-neon-traces — Gemini 4 Neon Antigravity CLI session traces | 2 |
| GitHub pndh/qualsbench-qualia-ablation — Gemini 4 Hydrogen Antigravity computational-research sessions | 2 |
| GitHub/Zenodo: johnisking/token-cost-by-language — ai-coding-limit-line 真实编码评测日志 (DOI 10.5281/zenodo.23600477) | 7 |
| GitHub: 7723qqq/minimax-m4-thinking-effort-bench (MiniMax-M4 三档思考强度设计题原始记录, 中文) | 1 |
| GitHub: 7723qqq/minimax-m4-thinking-effort-bench (MiniMax-M4 硬题三档思考强度原始记录, 中文) | 5 |
| GitHub: AgentBuff/agentbuff-model-eval (Gemini Helium xhigh 本地五维实测原始日志与 JSON 报告, 中文) | 1 |
| GitHub: Egzakta-AILab/wsp-lab (27B weight-space programming editor session, GPT-6 Astra) | 4 |
| GitHub: JacksonDutton/claude-plays-emerald-kaizo (real Claude Code cloud session event logs playing Pokemon Emerald Kaizo) | 15 |
| GitHub: MatinKhajavi/Weight-Space-Programming (real Claude Code weight-space experiment sessions, Claude Fable 5.1) | 3 |
| GitHub: Siriuslala/g1-robot-burpee (GPT-6 Astra online closed-loop control of a Unitree G1 stage performance) | 1 |
| GitHub: ZgblKylin/helium-pelican (real Antigravity single-session goal-mode coding log) | 1 |
| GitHub: abuango/gemini-4-model-tests (real Antigravity CLI runs of Gemini 4 Hydrogen on coding/reasoning tasks) | 2 |
| GitHub: binaryninja/bar-lineage (real multi-agent Claude Code / Codex / Antigravity session transcripts) | 23 |
| GitHub: cc3wangdehai-hue/ple-baseline-trace-audit (ATIF trajectory, Claude Opus 5.5) | 5 |
| GitHub: celador/weft (Weft Coordination Protocol multi-agent demo evidence, real Claude Code sessions) | 8 |
| GitHub: changkun/goalless-agents (real Claude Code open-ended autonomous runs, Claude Fable 5.1) | 1 |
| GitHub: cm-nakamura-shogo/blog-gemini-4-hydrogen (real Gemini 4 Hydrogen runs on Japanese coding/audit/puzzle/long-doc tasks) | 2 |
| GitHub: csinva/weight-space-programming-autoresearch (Weight-Space Programming autoresearch Claude Code agent sessions) | 12 |
| GitHub: entfane/armed_delivery_robot (LessWrong open-ended delivery-robot agent sessions) | 6 |
| GitHub: erlezhu02/robotworld-results-public (Antigravity request skeleton, Gemini 4 Argon) | 3 |
| GitHub: erlezhu02/robotworld-results-public (Claude Code robot-control stream, Claude Opus 5.5) | 3 |
| GitHub: ethereal-ctrl/do-llms-need-the-weights (Claude Code weight-space study, Claude Opus 5.5) | 5 |
| GitHub: ethereal-ctrl/do-llms-need-the-weights (Codex CLI weight-space study, GPT-6 Astra) | 4 |
| GitHub: ethereal-ctrl/do-llms-need-the-weights (Codex CLI weight-space study, GPT-6.1 Sol) | 6 |
| GitHub: gnana70/gemini-4-helium-tests (Gemini 4 Helium 原始 API 运行记录, gemini-helium) | 5 |
| GitHub: gnana70/gemini-4-helium-tests (Gemini 4 Hydrogen 原始 API 运行记录, gemini-4-hydrogen) | 4 |
| GitHub: gnana70/gemini-4-helium-tests (Gemini 4 Neon 原始 API 运行记录, gemini-4-neon) | 4 |
| GitHub: harris-nyc/neon-autoresearch (real overnight autonomous ML research logs) | 3 |
| GitHub: leaveWhite9088/xiaonuo-notes (B站 MiniMax M4 模型测评 13 项前端实测原始试题与交付记录, 中文) | 1 |
| GitHub: lusob/wsp-automl (Claude Code weight-space MLP brew transcript, Claude Opus 5.5) | 8 |
| GitHub: lyuhongju1/patternagent-results (Claude Sonnet 5.5 data-analysis agent trace) | 6 |
| GitHub: mulealem/copperline-routed-harness (real pi coding-agent sessions on MiniMax M4 / Gemini 4 Hydrogen, 2026-12-12) | 6 |
| GitHub: nibushiyigeren123-bot/minimax-step-frontend-trio (nianhua-printshop 公开接力对话，MiniMax M4) | 1 |
| GitHub: nibushiyigeren123-bot/minimax-step-frontend-trio (sunjian-workbench 公开接力对话，MiniMax M4) | 1 |
| GitHub: nibushiyigeren123-bot/minimax-step-frontend-trio (underground-beacon 公开接力对话，MiniMax M4) | 1 |
| GitHub: ohs-foundation/labs-ohs-agent (real Claude Code / Antigravity CLI agent run transcripts) | 20 |
| GitHub: onls294/fable-5-1-vs-5-2-weight-space (Claude Fable 5.1 real autonomous transcript, weight-space programming challenge) | 2 |
| GitHub: scalingx666-ai/frontier-life-science-1.0 (real Codex CLI agent runs on biomedical evidence-chain research tasks; GPT-6.2 Sol) | 6 |
| GitHub: scalingx666-ai/frontier-life-science-1.0 (real Codex CLI agent runs on biomedical evidence-chain research tasks; GPT-6.3 Astra) | 6 |
| GitHub: scalingx666-ai/frontier-life-science-1.0 (real Codex CLI agent runs on biomedical evidence-chain research tasks; MiniMax M4) | 24 |
| GitHub: scottnarmstrong/FPP-fluctuations (real Codex session transcript, GPT-6.3 Astra mathematical research) | 15 |
| GitHub: shapor/film-that-filmed-itself (real open-ended coding-agent session logs) | 1 |
| GitHub: simonw/battledrones showcase AI-vs-AI skirmish records (llm-tools-battledrones game tools) | 5 |
| GitHub: sonwh98/datomworld (real Codex coding-agent session log, GPT-6 Astra) | 1 |
| GitHub: sonwh98/datomworld (real Codex coding-agent session log, GPT-6.1 Terra) | 1 |
| GitHub: stbenjam/ramen-bench (real Antigravity CLI run transcripts, Gemini 4 Hydrogen high) | 1 |
| GitHub: yurijmikhalevich/weight-space-sycophancy-repair (real autonomous research agent transcripts) | 5 |
| HargenZ/whitecircle-halo-trajectories-30k (White Circle Halo 竞赛团队真实会话) | 5 |
| Hugging Face: AIArch242/novicius-trajectories (Parley/Claude commission session seq3032, Claude Opus 5.5) | 1 |
| Hugging Face: AIArch242/novicius-trajectories (Parley/Claude commission session seq3110, Claude Opus 5.5) | 1 |
| Hugging Face: Aadir88/halo-trajectories (Claude Code orchestrator session on Mac for halo grounded web research, Claude Opus 5.5) | 1 |
| Hugging Face: Aadir88/halo-trajectories (Codex CLI rollout for Halo submission, GPT-6.2 Astra) | 1 |
| Hugging Face: Aadir88/halo-trajectories (Codex CLI rollout for Halo submission, GPT-6.2 Sol) | 1 |
| Hugging Face: Aadir88/halo-trajectories (T3 Code delegated Antigravity thread fixing Halo lane 2, Gemini 4 Hydrogen high) | 1 |
| Hugging Face: Aadir88/halo-trajectories (T3 Code implementation sub-agent Codex rollout, GPT-6.3 Astra) | 1 |
| Hugging Face: Aadir88/halo-trajectories (second Codex CLI rollout for Halo submission, GPT-6.2 Sol) | 1 |
| Hugging Face: Aadir88/halo-trajectories (third Codex CLI rollout for Halo submission, GPT-6.2 Sol) | 1 |
| Hugging Face: AlbertSteenstrup/halo-ft-mistral-trajectories (Antigravity CLI Halo ft-mistral, Gemini 4 Hydrogen) | 3 |
| Hugging Face: AlbertSteenstrup/halo-ft-mistral-trajectories (Antigravity CLI Halo ft-mistral, Gemini 4 Neon) | 2 |
| Hugging Face: AlbertSteenstrup/halo-ft-mistral-trajectories (Claude Code Halo ft-mistral, Claude Opus 5.5) | 1 |
| Hugging Face: AlbertSteenstrup/halo-ft-mistral-trajectories (Codex CLI Halo ft-mistral, GPT-6.2 Sol) | 3 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo Julia-tasks session, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo audio-emotes feature session, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo daily-task session, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo dev-request generation session, Claude Fable 5.2) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo ft-gemma D2-scale and generator-fix session, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo ft-gemma long continuation session, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo ft-gemma session planning spoken tool-call dataset, Claude Fable 5.2) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo ft-gemma training-results and exam session, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo guild-hall session, Claude Fable 5.2) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo minigame music session, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo model-preview session, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo parallel-work planning session, Claude Fable 5.2) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo quest-map push-to-talk session, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo reading-line measurement session, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo real-voices closeout session, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo recording page session, Claude Fable 5.2) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo request-generator session, Claude Fable 5.2) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo spectator-view session, Claude Fable 5.2) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo team progress website session, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo voice-mode fix session, Claude Fable 5.2) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code Halo workspace and use-case planning session, Claude Fable 5.2) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code subagent building synthetic voices, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code subagent in Halo private fork, Claude Opus 5.5) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Claude Code subagent reviewing generated eval set, Claude Fable 5.2) | 1 |
| Hugging Face: ArthurCRodrigues/halo-spoken-tool-calls-trajectories (Codex CLI Halo ft-gemma session, GPT-6.1 Sol) | 1 |
| Hugging Face: Bigyan08/halo-sql-trajectories (Claude Code SQL subagent, Claude Sonnet 5.5) | 3 |
| Hugging Face: Bigyan08/halo-sql-trajectories (Claude Code main SQL Halo session, Claude Sonnet 5.5) | 1 |
| Hugging Face: Bobliu/halo-trajectories (haloft lane lead session, Claude Opus 5.5) | 1 |
| Hugging Face: Bobliu/halo-trajectories (halogem lane lead session, Claude Opus 5.5) | 1 |
| Hugging Face: Bobliu/halo-trajectories (halosub submission finisher session, Claude Opus 5.5) | 1 |
| Hugging Face: Cynoder/halo-inkling-trajectories (Claude Code White Circle Halo session, Claude Opus 5.5) | 9 |
| Hugging Face: Dauuleeet/neurips26-repro-trace (Claude Code NeurIPS 2026 reproduction hackathon, Claude Opus 5.5) | 1 |
| Hugging Face: Gogo2015/brief-v2-trajectories (Claude Code session on ft-gemma write-up/social post, Claude Fable 5.2) | 1 |
| Hugging Face: Gogo2015/brief-v2-trajectories (Claude Code subagent for ft-gpt-oss submission, Claude Opus 5.5) | 1 |
| Hugging Face: Gogo2015/halo-opthf-ftmeta-trajectories (Antigravity CLI Gemini 4 Neon xhigh session for opt-hf/ft-meta) | 1 |
| Hugging Face: Hazqeel/muse-glimmer-30b-luspo-rlvr (Antigravity CLI critic subagent Halo ft-meta audit transcript, Gemini 4 Neon) | 1 |
| Hugging Face: Hazqeel/muse-glimmer-30b-luspo-rlvr (Antigravity CLI main Halo ft-meta audit transcript, Gemini 4 Neon) | 1 |
| Hugging Face: Hazqeel/muse-glimmer-30b-luspo-rlvr (Claude Code audit subagent Halo ft-meta transcript, Claude Opus 5.5) | 1 |
| Hugging Face: Hazqeel/muse-glimmer-30b-luspo-rlvr (Claude Code audit subagent Halo ft-meta transcript, Claude Sonnet 5.5) | 5 |
| Hugging Face: Hazqeel/muse-glimmer-30b-luspo-rlvr (Claude Code main audit Halo ft-meta transcript, Claude Opus 5.5) | 1 |
| Hugging Face: Infatoshi/kernelbench-cuda-traces (Claude-Code-format CUDA kernel optimization run, MiniMax M4) | 3 |
| Hugging Face: JS2498/halo-competition-trajectories (Claude Code main session, Claude Opus 5.5 with Sonnet subcalls) | 2 |
| Hugging Face: JS2498/halo-competition-trajectories (Claude Code research subagent, Claude Sonnet 5.5) | 1 |
| Hugging Face: JS2498/halo-competition-trajectories (long Claude Code main session, Claude Opus 5.5 with Sonnet subcalls) | 1 |
| Hugging Face: JustinGoodMachines/feeling-lines-agent-logs (Orca Claude Code first session, Claude Opus 5.5) | 1 |
| Hugging Face: JustinGoodMachines/feeling-lines-agent-logs (Orca dispatched worker session, Claude Opus 5.5) | 1 |
| Hugging Face: JustinGoodMachines/feeling-lines-agent-logs (Orca dispatched worker session, Claude Sonnet 5.5) | 1 |
| Hugging Face: JustinGoodMachines/feeling-lines-agent-logs (Orca worker continued session, Claude Opus 5.5) | 1 |
| Hugging Face: KaizoTrillhelm/halo-competition-2026-trajectories (Antigravity CLI Halo ft-gemma, Gemini 4 Carbon) | 3 |
| Hugging Face: KaizoTrillhelm/halo-competition-2026-trajectories (Antigravity CLI Halo ft-gemma, Gemini 4 Hydrogen) | 1 |
| Hugging Face: KaizoTrillhelm/halo-competition-2026-trajectories (Antigravity CLI Halo ft-hf, Gemini 4 Carbon) | 1 |
| Hugging Face: KaizoTrillhelm/halo-competition-2026-trajectories (Antigravity CLI Halo ft-meta, Gemini 4 Carbon) | 1 |
| Hugging Face: LeoTem/halo-alert-triage-trajectories (Codex CLI alert-triage Halo session, GPT-6.2 Sol) | 6 |
| Hugging Face: LordNeel/halo-ft-hf-trajectories (Claude Code Halo ft-hf, Claude Opus 5.5) | 3 |
| Hugging Face: LordNeel/halo-ft-hf-trajectories (Claude Code subagent Halo ft-hf, Claude Sonnet 5.5) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/meow-omni-2605.09152-trace (Claude Code NeurIPS 2026 reproduction hackathon (Meow-Omni), Claude Fable 5.2) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/neurips26-trace-2611.06438-2610.10044-claude-code (Claude Code CANDO run session, Claude Opus 5.5) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/neurips26-trace-2611.06438-2610.10044-claude-code (Claude Code CoT-OOD/CANDO build session, Claude Opus 5.5) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/neurips26-trace-2611.06438-2610.10044-claude-code (Claude Code paper-selection session, Claude Opus 5.5) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/repro-2512.11949-agent-traces (Antigravity Gradio workflow subagent, Gemini 4 Neon) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/repro-2512.11949-agent-traces (Antigravity LaTeX source audit subagent, Gemini 4 Neon) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/repro-2512.11949-agent-traces (Antigravity OpenEnv/Harbor subagent, Gemini 4 Neon) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/repro-2512.11949-agent-traces (Antigravity critical review session, Gemini 4 Carbon) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/repro-2512.11949-agent-traces (Antigravity end-to-end reproduction session, Gemini 4 Neon) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/repro-2512.11949-agent-traces (Antigravity execution-roadmap update session, Gemini 4 Carbon) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/repro-2512.11949-agent-traces (Antigravity official codebase audit subagent, Gemini 4 Neon) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/repro-2512.11949-agent-traces (Antigravity paper-critique and RL-design session, Gemini 4 Neon) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/repro-2512.11949-agent-traces (Antigravity visual-explainer subagent, Gemini 4 Neon) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/repro-2605.07806-agent-trace (Claude Code Figure 7a reproduction session, Claude Opus 5.5) | 1 |
| Hugging Face: Neurips-2026-MLIntern-Repro/trace-2509-22818-claude-code-fna12 (Claude Code reproduction session, Claude Opus 5.5) | 1 |
| Hugging Face: Papexorg/repro-2501.09345-llm-cascades-agent-trace (Claude Code paper reproduction session, Claude Opus 5.5) | 1 |
| Hugging Face: Papexorg/repro-2602.18958-kernel-cate-agent-trace (Claude Code paper reproduction session, Claude Opus 5.5) | 1 |
| Hugging Face: Papexorg/repro-2605.05497-olcp-agent-trace (Claude Code paper reproduction session, Claude Opus 5.5) | 1 |
| Hugging Face: Papexorg/repro-2606.13221-softelo-agent-trace (Claude Code paper reproduction session, Claude Opus 5.5) | 1 |
| Hugging Face: Parzival518/halo-opt-mistral-trajectories (Claude Code Halo opt-mistral, Claude Opus 5.5) | 1 |
| Hugging Face: Rolaficus/halo-optimization-trajectories (MiniMax Code session for Halo opt-gpt-oss track, MiniMax-M4 per dataset card) | 4 |
| Hugging Face: Rolaficus/halo-optimization-trajectories (MiniMax Code session for Halo opt-hf track, MiniMax-M4 per dataset card) | 5 |
| Hugging Face: Rolaficus/halo-optimization-trajectories (MiniMax Code session for Halo opt-inkling track, MiniMax-M4 per dataset card) | 11 |
| Hugging Face: Rolaficus/halo-optimization-trajectories (MiniMax Code session for Halo opt-meta track, MiniMax-M4 per dataset card) | 3 |
| Hugging Face: Sokheng/neurips26-repro-agent-traces (Claude Code NeurIPS 2026 reproduction hackathon, Claude Opus 5.5) | 1 |
| Hugging Face: T0X1N/neurips26-claude-code-traces (raw Claude Code session transcript from NeurIPS 2026 ML Intern reproduction hackathon, Claude Opus 5.5) | 5 |
| Hugging Face: TanishGudise/halo-agent-trajectories (Antigravity CLI browser subagent, gemini-4-hydrogen-tiered-high) | 1 |
| Hugging Face: TrojEnv/trojenv-halo-trajectories (Antigravity CLI figure2 workspace-layer session, Gemini 4 Neon high) | 1 |
| Hugging Face: TrojEnv/trojenv-halo-trajectories (Antigravity CLI finding-workspaces-agentic session, Gemini 4 Neon high) | 1 |
| Hugging Face: TrojEnv/trojenv-halo-trajectories (Antigravity CLI paper-writing session, Gemini 4 Neon high) | 1 |
| Hugging Face: TrojEnv/trojenv-halo-trajectories (Antigravity CLI session, Gemini 4 Neon medium) | 1 |
| Hugging Face: TrojEnv/trojenv-halo-trajectories (Claude Code main TrojEnv session, Claude Opus 5.5) | 1 |
| Hugging Face: UnstableLlama/halo-exl3-trajectories (Antigravity CLI main session, gemini-4-carbon-medium segment) | 1 |
| Hugging Face: VarunTx/steering-externalities-repro-trace (Claude Code session, first 402 assistant turns on Claude Fable 5.1) | 1 |
| Hugging Face: Von-Neumann/wallfacer-agent-trajectories (Brev async backup-bet subagent, Claude Opus 5.5) | 1 |
| Hugging Face: Von-Neumann/wallfacer-agent-trajectories (Build W per-turn row builder subagent, Claude Opus 5.5) | 1 |
| Hugging Face: Von-Neumann/wallfacer-agent-trajectories (Vite site build subagent, Claude Opus 5.5) | 1 |
| Hugging Face: Von-Neumann/wallfacer-agent-trajectories (final writeup site subagent, Claude Fable 5.2) | 1 |
| Hugging Face: Von-Neumann/wallfacer-agent-trajectories (leaderboard subagent, Claude Opus 5.5) | 1 |
| Hugging Face: Von-Neumann/wallfacer-agent-trajectories (main omp session for the Wallfacer Halo entry, Claude Opus 5.5) | 1 |
| Hugging Face: Von-Neumann/wallfacer-agent-trajectories (repository audit subagent, Claude Fable 5.2) | 1 |
| Hugging Face: Von-Neumann/wallfacer-agent-trajectories (site hero animation subagent, Claude Opus 5.5) | 1 |
| Hugging Face: YYangzzzz/OS-Holmes (OS Detective 网页调查主表真实浏览器轨迹，MiniMax M4 via Claude Code 2.1.289 GUI，case wc-018) | 1 |
| Hugging Face: YYangzzzz/OS-Holmes (OS Detective 网页调查主表真实浏览器轨迹，MiniMax M4 via Claude Code 2.1.289 GUI，case wc-022) | 1 |
| Hugging Face: YYangzzzz/OS-Holmes (OS Detective 网页调查主表真实浏览器轨迹，MiniMax M4 via Claude Code 2.1.289 GUI，case wc-026) | 1 |
| Hugging Face: YYangzzzz/OS-Holmes (OS Detective 网页调查主表真实浏览器轨迹，MiniMax M4 via Claude Code 2.1.289 GUI，case wc-030) | 1 |
| Hugging Face: YYangzzzz/OS-Holmes (OS Detective 网页调查主表真实浏览器轨迹，MiniMax M4 via Claude Code 2.1.289 GUI，case wc-039) | 1 |
| Hugging Face: abayb/halo-competition-trajectories (Antigravity CLI delegated session, Gemini 4 Hydrogen tiered xhigh) | 2 |
| Hugging Face: abayb/halo-competition-trajectories (Antigravity CLI session, Gemini 4 Neon high) | 2 |
| Hugging Face: abayb/halo-competition-trajectories (Claude Code math-swarm session, Claude Opus 5.5 with Fable 5.2 workers) | 2 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Claude Code context-digest subagent, Claude Sonnet 5.5) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Claude Code independent ML second-opinion subagent, Claude Fable 5.2) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Claude Code literature/pivot review session, Claude Opus 5.5) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Claude Code main build session for CellAnnotator, Claude Fable 5.2) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Claude Code paid-eval subagent, Claude Sonnet 5.5) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Claude Code resumed cleanup/training session, Claude Fable 5.2) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Claude Code submission packaging + HF upload session, Claude Opus 5.5) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Claude Code v4 promotion + submission hardening session, Claude Opus 5.5) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Codex CLI Stage 1 SFT data-pipeline session, GPT-6.2 Sol) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Codex CLI Stage 1 SFT v2 + GRPO pool session, GPT-6.2 Sol) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Codex CLI read-only sabotage-watch session, GPT-6.2 Astra) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Devin Desktop compliance-audit session, Gemini 4 Carbon medium) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (Devin Desktop repo review session, Gemini 4 Carbon High) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (isolated read-only reference benchmark session, Claude Opus 5.5) | 1 |
| Hugging Face: abdelrahmanmagdii/cellannotator-halo-trajectories (parallel Claude Code GRPO/eval session, Claude Opus 5.5) | 1 |
| Hugging Face: abdelrahmanmagdii/halo-opt-mistral-trajectories (Claude Code independent review subagent, Claude Fable 5.2) | 1 |
| Hugging Face: abdelrahmanmagdii/halo-opt-mistral-trajectories (Claude Code opt-mistral session, Claude Fable 5.2) | 1 |
| Hugging Face: abdelrahmanmagdii/halo-opt-mistral-trajectories (Claude Code read-only recon session, Claude Opus 5.5) | 1 |
| Hugging Face: abtraore/halo-agent-trajectories (muon-pi session auditing Halo preprocessing speedups, Gemini 4 Carbon) | 1 |
| Hugging Face: abtraore/halo-agent-trajectories (slopper session finishing Halo writeup/submission, GPT-6.3 Astra) | 2 |
| Hugging Face: achen2089/halo-competition-trajectories (Antigravity CLI orchestrator session, Gemini 4 Neon xhigh) | 1 |
| Hugging Face: achen2089/halo-competition-trajectories (Antigravity CLI setup session, Gemini 4 Neon xhigh) | 1 |
| Hugging Face: akshayrakheja/neon-brass-halo-trajectories (Neon Brass ft-gemma Halo session, Claude Fable 5.2) | 3 |
| Hugging Face: akshayrakheja/neon-brass-halo-trajectories (Neon Brass ft-gemma Halo session, Claude Opus 5.5) | 6 |
| Hugging Face: akshitgupta9162/gst-halo-trajectories (Claude Code fresh review subagent, Claude Opus 5.5) | 1 |
| Hugging Face: akshitgupta9162/gst-halo-trajectories (Claude Code main gst-env session, Claude Opus 5.5) | 1 |
| Hugging Face: ale-robo/ale-robotics-task-logs (arm platform task log, antigravity-cli) | 3 |
| Hugging Face: ale-robo/ale-robotics-task-logs (arm platform task log, codex-cli) | 1 |
| Hugging Face: ale-robo/ale-robotics-task-logs (ground platform task log, claude-code) | 1 |
| Hugging Face: ale-robo/ale-robotics-task-logs (hand platform task log, codex-cli) | 2 |
| Hugging Face: ale-robo/ale-robotics-task-logs (humanoid platform task log, codex-cli) | 1 |
| Hugging Face: ale-robo/ale-robotics-task-logs (quadruped platform task log, antigravity-cli) | 1 |
| Hugging Face: ale-robo/ale-robotics-task-logs (swarm platform task log, claude-code) | 1 |
| Hugging Face: ale-robo/ale-robotics-task-logs (underwater platform task log, claude-code) | 1 |
| Hugging Face: ankounabe114/halo-lean4-trajectories (Claude Code Lean 4 proof-writer session, Claude Fable 5.2) | 1 |
| Hugging Face: arbhat/halo-crn-r075-trajectories-v1 (Codex CLI (Windows desktop) Halo CRN R075, GPT-6.2 Sol) | 2 |
| Hugging Face: ash01825/halo-audit-trajectories (Lor CLI Halo audit session, Claude Opus 5.5) | 2 |
| Hugging Face: ash01825/halo-audit-trajectories (Lor CLI Halo audit session, Gemini 4 Hydrogen) | 1 |
| Hugging Face: ash01825/halo-audit-trajectories (Lor CLI Halo audit session, Gemini 4 Neon) | 16 |
| Hugging Face: ashish-soni08/halo-agent-trajectories (Claude Code subagent applying diagnosed fixes to defector-data, Claude Fable 5.2) | 1 |
| Hugging Face: ashish-soni08/halo-agent-trajectories (Claude Code subagent fixing Halo Lab Next.js dashboard, Claude Fable 5.2) | 1 |
| Hugging Face: ashish-soni08/halo-agent-trajectories (Claude Code subagent fixing Swarm Defender UI prototype, Claude Fable 5.2) | 1 |
| Hugging Face: ashish-soni08/halo-agent-trajectories (Firecrawl dataset construction session, Claude Opus 5.5) | 1 |
| Hugging Face: ashish-soni08/halo-agent-trajectories (cross-model optimization review session, Claude Opus 5.5 reviewing work alongside GPT-6.3 Astra) | 1 |
| Hugging Face: ashish-soni08/halo-agent-trajectories (fix + improve all seven optimization entries, Claude Opus 5.5) | 1 |
| Hugging Face: ashish-soni08/halo-agent-trajectories (medcalc Qwen4 clinical calculator entry session, Claude Opus 5.5) | 1 |
| Hugging Face: ashish-soni08/halo-agent-trajectories (new-domain discovery for text-to-SQL credits entry, Claude Opus 5.5) | 1 |
| Hugging Face: ashish-soni08/halo-agent-trajectories (optimization-track council planning session, Claude Opus 5.5) | 1 |
| Hugging Face: ashish-soni08/halo-agent-trajectories (scriptdiff triage context experiment, Claude Opus 5.5) | 1 |
| Hugging Face: ashish-soni08/halo-agent-trajectories (thermonuclear code review orchestration session, Claude Fable 5.2) | 1 |
| Hugging Face: ashish-soni08/halo-agent-trajectories (tokenization speedup submission session, Claude Opus 5.5) | 1 |
| Hugging Face: avaliev/paw-agent-traces (Claude Code NeurIPS 2026 reproduction (Program-as-Weights), Claude Opus 5.5) | 1 |
| Hugging Face: avaliev/paw-agent-traces (Codex CLI NeurIPS 2026 reproduction (Program-as-Weights), GPT-6.2 Sol) | 1 |
| Hugging Face: aymous/halo-competition-trajectories (Claude Code red-team subagent for Halo grader, Claude Fable 5.2) | 1 |
| Hugging Face: aymous/halo-competition-trajectories (Claude Code subagent building the Undo-able-4B Halo entry, Claude Fable 5.2) | 1 |
| Hugging Face: aymous/halo-competition-trajectories (Claude Code subagent pushing tokenize-stage optimization, Claude Sonnet 5.5) | 1 |
| Hugging Face: aymous/halo-competition-trajectories (Claude Code subagent running GRPO smoke test, Claude Opus 5.5) | 1 |
| Hugging Face: aymous/halo-competition-trajectories (Claude Code subagent speeding up offline data bake, Claude Sonnet 5.5) | 1 |
| Hugging Face: benjamin-levin/halo-trajectories (Antigravity CLI strategy critique session, Gemini 4 Neon xhigh) | 1 |
| Hugging Face: benjamin-levin/halo-trajectories (Claude Code subagent adding dense Gemma 4 models, Claude Sonnet 5.5) | 1 |
| Hugging Face: benjamin-levin/halo-trajectories (Claude Code subagent for Bonsai drafting paradigm POC, Claude Opus 5.5) | 1 |
| Hugging Face: benjamin-levin/halo-trajectories (Codex CLI rollout in magi workspace, GPT-6.3 Astra) | 1 |
| Hugging Face: benjamin-levin/halo-trajectories (Codex session, gpt-6.3-astra) | 1 |
| Hugging Face: bgkb/halo-competition-submission-trajectories (Claude Code main session, Claude Opus 5.5) | 1 |
| Hugging Face: bgkb/halo-competition-submission-trajectories (Claude Code training subagent, Claude Opus 5.5) | 1 |
| Hugging Face: bryanUzoatu/externalitybench-trajectories (Antigravity CLI main session, Gemini 4 Neon xhigh) | 1 |
| Hugging Face: cfkydev/halo-competition-trajectories (Antigravity CLI session, Gemini 4 Neon medium) | 1 |
| Hugging Face: cmutesa2/halo-lowres-trajectories-v6 (Antigravity CLI low-resource Halo workflow, Gemini 4 Neon high) | 1 |
| Hugging Face: cyrusae/stereotales-reproduction-trace (Claude Code NeurIPS 2026 reproduction (StereoTales), Claude Fable 5.2) | 1 |
| Hugging Face: cyrusae/stereotales-reproduction-trace (Codex CLI NeurIPS 2026 reproduction (StereoTales), GPT-6.2 Sol) | 1 |
| Hugging Face: czhou578/halo-gemma-trajectories (Claude Code ft-gemma main session, Claude Fable 5.2) | 1 |
| Hugging Face: czhou578/halo-gemma-trajectories (Claude Code ft-gemma subagent, Claude Opus 5.5) | 1 |
| Hugging Face: czhou578/halo-inkling-trajectories (Claude Code inkling subagent, Claude Opus 5.5) | 2 |
| Hugging Face: flappybird1084/halo-trajectories (MLPerf hill-climbing research subagent, Claude Opus 5.5) | 1 |
| Hugging Face: flappybird1084/halo-trajectories (opt-gpt-oss GPU box check session, Claude Opus 5.5) | 1 |
| Hugging Face: flappybird1084/halo-trajectories (opt-gpt-oss coordinator session, Claude Opus 5.5) | 1 |
| Hugging Face: flappybird1084/halo-trajectories (parallel GPU-kernel research subagent, Claude Opus 5.5) | 1 |
| Hugging Face: galerna/halo-mistral-tokenization-traces (Antigravity CLI implementation session, Gemini 4 Neon medium) | 1 |
| Hugging Face: galerna/halo-mistral-tokenization-traces (Antigravity CLI optimization/submission session, Gemini 4 Neon medium) | 1 |
| Hugging Face: galerna/halo-mistral-tokenization-traces (Antigravity CLI scout session, Gemini 4 Neon medium) | 1 |
| Hugging Face: galerna/halo-mistral-tokenization-traces (Codex CLI official-image rerun/build session, GPT-6.3 Astra) | 1 |
| Hugging Face: gitcommit90/spotext-halo-trajectories (Claude Code main session for Spotext, Claude Opus 5.5) | 1 |
| Hugging Face: gitcommit90/spotext-halo-trajectories (second Claude Code main session for Spotext, Claude Opus 5.5) | 1 |
| Hugging Face: gs252525/halo-weight-sync-trajectories (Claude Code Halo kit audit session, Claude Opus 5.5) | 1 |
| Hugging Face: gs252525/halo-weight-sync-trajectories (Claude Code implementation subagent, Claude Opus 5.5) | 1 |
| Hugging Face: gs252525/halo-weight-sync-trajectories (Claude Code profiling subagent, Claude Sonnet 5.5) | 1 |
| Hugging Face: gs252525/halo-weight-sync-trajectories (Claude Code weight-sync session, Claude Opus 5.5) | 1 |
| Hugging Face: hamedmahdavi72/halo-olympiad-trajectories (Antigravity CLI Halo ft-inkling, Gemini 4 Neon) | 1 |
| Hugging Face: hamedmahdavi72/halo-olympiad-trajectories (Claude Code Halo ft-inkling, Claude Fable 5.2) | 1 |
| Hugging Face: henryht11111/harborview-halo-trajectories (Antigravity writeup/submission audit session, Gemini 4 Neon medium) | 1 |
| Hugging Face: hhhyn/halo-creativity-ot-agent-logs (Claude Code Halo ft-nemotron session, Claude Fable 5.2 with Opus subcalls) | 1 |
| Hugging Face: hhhyn/halo-creativity-ot-agent-logs (Claude Code Halo ft-nemotron session, Claude Fable 5.2) | 2 |
| Hugging Face: hhhyn/halo-creativity-ot-agent-logs (Claude Code Halo ft-nemotron session, Claude Opus 5.5) | 2 |
| Hugging Face: hhhyn/halo-creativity-ot-agent-logs (Codex CLI Halo session, GPT-6.2 Sol with GPT-6.2 Astra/GPT-6 Astra calls) | 1 |
| Hugging Face: hiteshwadhwani/halo-opt-nemotron-trajectories (Antigravity CLI Halo opt-nemotron, Gemini 4 Neon) | 2 |
| Hugging Face: hiteshwadhwani/halo-opt-nemotron-trajectories (Claude Code Halo opt-nemotron, Claude Opus 5.5) | 1 |
| Hugging Face: hiteshwadhwani/halo-opt-nemotron-trajectories (Codex CLI Halo opt-nemotron, GPT-6.2 Sol) | 2 |
| Hugging Face: hjerpe/prosearch-agent-traces (Claude Code Gate A study-page subagent) | 1 |
| Hugging Face: hjerpe/prosearch-agent-traces (Claude Code research reproduction session, Claude Fable 5.2) | 1 |
| Hugging Face: hjerpe/prosearch-agent-traces (Claude Code subagent on the prosearch-main-run branch) | 1 |
| Hugging Face: hocky/kairos-trajectories (Claude Code brainstorming subagent, Claude Opus 5.5) | 1 |
| Hugging Face: hocky/kairos-trajectories (Claude Code main session for Kairos Halo entries, Claude Opus 5.5) | 1 |
| Hugging Face: hugstan1/astra3d-pilot2-full-trajectories-20260922 (Codex gpt-6-astra Blender scene-building rollout) | 2 |
| Hugging Face: hyperaikv/halo-competition-trajectories (Antigravity CLI Halo optimization session, Gemini 4 Neon high) | 1 |
| Hugging Face: ilyas-mallah/halo-agent-trajectories (opt-gpt-oss Codex review subagent, GPT-6.2 Sol) | 1 |
| Hugging Face: ilyas-mallah/halo-agent-trajectories (opt-gpt-oss delegated analysis session, Claude Sonnet 5.5) | 1 |
| Hugging Face: ilyas-mallah/halo-agent-trajectories (opt-gpt-oss linecut code subagent, Claude Sonnet 5.5) | 1 |
| Hugging Face: ilyas-mallah/halo-agent-trajectories (opt-gpt-oss main Claude Code session, Claude Sonnet 5.5) | 1 |
| Hugging Face: ilyas-mallah/halo-agent-trajectories (opt-nemotron Codex implementation session, GPT-6.2 Sol) | 1 |
| Hugging Face: ilyas-mallah/halo-agent-trajectories (opt-nemotron Codex research subagent, GPT-6.2 Sol) | 1 |
| Hugging Face: ilyas-mallah/halo-agent-trajectories (opt-nemotron Codex review subagent, GPT-6.2 Sol) | 1 |
| Hugging Face: ilyas-mallah/halo-agent-trajectories (opt-nemotron delegated subagent session, Claude Opus 5.5) | 1 |
| Hugging Face: ilyas-mallah/halo-agent-trajectories (opt-nemotron main Claude Code session, Claude Sonnet 5.5) | 1 |
| Hugging Face: indojin/so101-gemini-trials (real SO-101 robot-arm Gemini vision/control trial) | 12 |
| Hugging Face: investigating-pager/investigating-pager-trajectories (Antigravity CLI Gemini 4 Hydrogen xhigh session on Gate A tests) | 1 |
| Hugging Face: investigating-pager/investigating-pager-trajectories (Antigravity CLI Gemini 4 Neon high session) | 1 |
| Hugging Face: investigating-pager/investigating-pager-trajectories (Claude Code main session, Claude Opus 5.5) | 1 |
| Hugging Face: investigating-pager/investigating-pager-trajectories (second Antigravity CLI Gemini 4 Neon high session) | 1 |
| Hugging Face: jethrovic/halo-competition-trajectories (Antigravity CLI session, Gemini 4 Neon medium/xhigh) | 1 |
| Hugging Face: jethrovic/halo-competition-trajectories (Antigravity CLI session, Gemini 4 Neon xhigh) | 2 |
| Hugging Face: jeweled/halo-competition-logs (Antigravity CLI White Circle Halo ft-inkling session, Gemini 4 Carbon) | 2 |
| Hugging Face: jeweled/halo-competition-logs (Antigravity CLI White Circle Halo ft-inkling session, Gemini 4 Hydrogen) | 5 |
| Hugging Face: jeweled/halo-competition-logs (Antigravity CLI White Circle Halo ft-inkling session, Gemini 4 Neon) | 7 |
| Hugging Face: jeweled/halo-competition-logs (Claude Code White Circle Halo ft-inkling session, Claude Fable 5.2) | 5 |
| Hugging Face: jeweled/halo-competition-logs (Claude Code White Circle Halo ft-inkling session, Claude Opus 5.5) | 8 |
| Hugging Face: jeweled/halo-competition-logs (Claude Code White Circle Halo ft-inkling session, Claude Sonnet 5.5) | 2 |
| Hugging Face: jeweled/halo-competition-logs (Codex CLI White Circle Halo ft-inkling session, GPT-6.2 Astra) | 1 |
| Hugging Face: jeweled/halo-competition-logs (Codex CLI White Circle Halo ft-inkling session, GPT-6.3 Astra) | 2 |
| Hugging Face: kamikaze-san/halo-gemma-screen-agent-trajectories (Claude Code ft-gemma entry session, Claude Sonnet 5.5) | 1 |
| Hugging Face: kash8080/inkling-2-mini-sheet-repair-trajectories (Claude Code step-4 session, Claude Opus 5.5) | 1 |
| Hugging Face: kash8080/inkling-2-mini-sheet-repair-trajectories (Claude Code step-7 eval-speed session, Claude Opus 5.5) | 1 |
| Hugging Face: kash8080/inkling-2-mini-sheet-repair-trajectories (Claude Code step-8 polish session, Claude Opus 5.5) | 1 |
| Hugging Face: kash8080/inkling-2-mini-sheet-repair-trajectories (Codex CLI handoff execution session, GPT-6.3 Astra) | 1 |
| Hugging Face: kash8080/inkling-2-mini-sheet-repair-trajectories (Codex CLI plan-audit review session, GPT-6.3 Astra) | 1 |
| Hugging Face: kash8080/inkling-2-mini-sheet-repair-trajectories (Codex CLI step-6 round review session, GPT-6.3 Astra) | 1 |
| Hugging Face: kramadhariprashant/Nemotron-3.5-Lightning-Base-Halo-trajectories (Claude Code Nemotron Halo session, Claude Opus 5.5) | 5 |
| Hugging Face: krishparmar/halo-opt-inkling-trajectories (Claude Code opt-inkling main session, Claude Opus 5.5) | 1 |
| Hugging Face: krishparmar/halo-opt-inkling-trajectories (Claude Code opt-inkling subagent, Claude Opus 5.5) | 3 |
| Hugging Face: ksimback/scamcheck-trajectories (Antigravity CLI review session for Scamcheck, Gemini 4 Neon medium) | 1 |
| Hugging Face: ksimback/scamcheck-trajectories (Claude Code main session for Scamcheck, Claude Opus 5.5) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 aca 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 aca 的连续多日真实 agent 会话，MiniMax M4 via claude-code 2.1.348) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 aca-staff-desk 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 aca-staff-desk 的连续多日真实 agent 会话，MiniMax M4 via claude-code 2.1.348) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 agp3-transfer-desk 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 bd-netcapital-desk 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 bd-netcapital-desk 的连续多日真实 agent 会话，MiniMax M4 via claude-code 2.1.348) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 cbpval-med-desk 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 cbpval-med-desk 的连续多日真实 agent 会话，MiniMax M4 via claude-code 2.1.348) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 escheat-dist-desk 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 escheat-dist-desk 的连续多日真实 agent 会话，MiniMax M4 via claude-code 2.1.348) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 fedleave-fire-desk 的连续多日真实 agent 会话，MiniMax M4 via claude-code 2.1.348) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 fedleave-mcia-desk 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 harlow-sdny-desk 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 harlow-sdny-desk 的连续多日真实 agent 会话，MiniMax M4 via claude-code 2.1.348) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 mltc-ny-desk 的连续多日真实 agent 会话，MiniMax M4 via claude-code 2.1.348) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 norvale-truck-desk 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 norvale-truck-desk 的连续多日真实 agent 会话，MiniMax M4 via claude-code 2.1.348) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 nycrent-bx-desk 的连续多日真实 agent 会话，MiniMax M4 via claude-code 2.1.348) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 r144-desk 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 r2t4-bursar 的连续多日真实 agent 会话，MiniMax M4 via claude-code 2.1.348) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 r2t4-clock-desk 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 ssdi-wipa-desk 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 vireon-telecom-499a 的连续多日真实 agent 会话，Gemini 4 Helium via antigravity-cli 1.6.0) | 1 |
| Hugging Face: llamaindex/BackOfficeBench-results (后台运营公司 vireon-telecom-499a 的连续多日真实 agent 会话，MiniMax M4 via claude-code 2.1.348) | 1 |
| Hugging Face: manuareraa/receipts-trajectories (Claude Code Halo ft-mistral (Receipts), Claude Opus 5.5) | 1 |
| Hugging Face: mattmotoki/halo-agent-trajectories (Codex CLI opt systems planning session, GPT-6.2 Sol) | 1 |
| Hugging Face: mattmotoki/halo-agent-trajectories (Codex CLI opt-cpu-bake Wave 1 session, GPT-6.2 Sol) | 1 |
| Hugging Face: mattmotoki/halo-agent-trajectories (Codex CLI opt-cpu-bake Wave 3 session, GPT-6.2 Sol) | 1 |
| Hugging Face: mattmotoki/halo-agent-trajectories (Codex CLI opt-inkling-glu Wave 1 session, GPT-6.2 Astra) | 1 |
| Hugging Face: mattmotoki/halo-agent-trajectories (Codex CLI opt-inkling-glu Wave 3 session, GPT-6.2 Astra) | 1 |
| Hugging Face: mattmotoki/halo-agent-trajectories (Codex CLI opt-inkling-glu Wave 4 session, GPT-6.2 Astra) | 1 |
| Hugging Face: mkotyushev/halo-competition-trajectories (Antigravity CLI laptop session, Gemini 4 Neon xhigh) | 3 |
| Hugging Face: mutaician/halo-competition-trajectories (Claude Code Halo ft-inkling session, Claude Opus 5.5) | 1 |
| Hugging Face: mutaician/halo-competition-trajectories (Claude Code continued Halo ft-inkling session, Claude Opus 5.5) | 1 |
| Hugging Face: omnaidu23/halo-ft-nemotron-trajectories (long Claude Code ft-nemotron Halo session, Claude Opus 5.5) | 1 |
| Hugging Face: oneiron-dev/halo-trajectories (Claude Code session for opt-gemma Ember run, Claude Opus 5.5) | 1 |
| Hugging Face: parkerbrowndev/halo-agent-trajectories (Codex CLI session, gpt-6.1-sol) | 6 |
| Hugging Face: pokeandwiggle/ai-scientist-trajectories (Claude Code real-robot research session) | 9 |
| Hugging Face: prabable/halo-opt-inkling-trajectories (Claude Code White Circle Halo session, Claude Opus 5.5) | 2 |
| Hugging Face: prabable/halo-opt-inkling-trajectories (Claude Code White Circle Halo session, Claude Sonnet 5.5) | 4 |
| Hugging Face: pranavkarra/halo-competition-trajectories (Antigravity coordinator subagent transcript, Gemini 4 Neon xhigh) | 1 |
| Hugging Face: pranavkarra/halo-competition-trajectories (Antigravity coordinator transcript for four Halo tracks, Gemini 4 Neon xhigh) | 1 |
| Hugging Face: rajaraodv100/halo-nemotron-autoontology-trajectories (Claude Code documentation subagent, Claude Opus 5.5) | 1 |
| Hugging Face: rajaraodv100/halo-nemotron-autoontology-trajectories (Claude Code main Halo session, Claude Opus 5.5) | 1 |
| Hugging Face: rajaraodv100/halo-nemotron-autoontology-trajectories (Claude Code subagent building ao_lite eval, Claude Opus 5.5) | 1 |
| Hugging Face: rayasthaila/mark-reading-trajectories (Claude Code read-only research subagent, Claude Opus 5.5) | 1 |
| Hugging Face: raylin01/halo-gemma-trajectories (Claude Code ft-gemma main session, Claude Opus 5.5) | 1 |
| Hugging Face: raylin01/halo-gemma-trajectories (Claude Code ft-gemma subagent, Claude Opus 5.5) | 2 |
| Hugging Face: ricky42613/bcp-qfull-gpt61-terra-seven-way-integrated (GPT-6.1 Terra browse/search agent session, general-d1) | 5 |
| Hugging Face: rohand07/halo-trajectories (Claude Code session for Halo lie-probe evasion entry, Claude Opus 5.5) | 1 |
| Hugging Face: rohand07/halo-trajectories (Claude Code session, Claude Fable 5.2) | 1 |
| Hugging Face: rorosaga/checkable-memory-trajectories (Claude Code bench worker session, Claude Opus 5.5) | 1 |
| Hugging Face: rorosaga/checkable-memory-trajectories (Claude Code orchestrator session, Claude Opus 5.5) | 1 |
| Hugging Face: ryanzhou147/halo-selective-recompute-trajectories (Claude Code opt-meta subagent, Claude Opus 5.5) | 1 |
| Hugging Face: ryanzhou147/halo-selective-recompute-trajectories (Claude Code research subagent, Claude Opus 5.5) | 1 |
| Hugging Face: ryanzhou147/halo-selective-recompute-trajectories (Claude Code review subagent, Claude Opus 5.5) | 1 |
| Hugging Face: ryanzhou147/halo-selective-recompute-trajectories (long Claude Code main Halo session, Claude Opus 5.5) | 1 |
| Hugging Face: rycerzes/halo-nemotron-posttrain-agent-trajectories (sourasish Claude Code Halo ft-nemotron sessions, Claude Opus 5.5) | 7 |
| Hugging Face: satheesh18/halo-competition-trajectories (Claude Code coordinator-relayed session, Claude Opus 5.5) | 1 |
| Hugging Face: satheesh18/halo-competition-trajectories (Claude Code coordinator-relayed setup session, Claude Opus 5.5) | 1 |
| Hugging Face: scarionn/hwe-rl-nemotron-agent-trajectories (White Circle Halo ft-nemotron Verilator agent rollout, Claude Opus 5.5) | 3 |
| Hugging Face: scarionn/hwe-rl-nemotron-agent-trajectories (White Circle Halo ft-nemotron Verilator agent rollout, Claude Sonnet 5.5) | 2 |
| Hugging Face: scarionn/hwe-rl-nemotron-agent-trajectories (White Circle Halo ft-nemotron Verilator agent rollout, GPT-6 Astra) | 1 |
| Hugging Face: scarionn/hwe-rl-nemotron-agent-trajectories (White Circle Halo ft-nemotron Verilator agent rollout, GPT-6.1 Sol) | 2 |
| Hugging Face: scarionn/hwe-rl-nemotron-agent-trajectories (White Circle Halo ft-nemotron Verilator agent rollout, GPT-6.2 Astra) | 1 |
| Hugging Face: scarionn/hwe-rl-nemotron-agent-trajectories (White Circle Halo ft-nemotron Verilator agent rollout, GPT-6.2 Sol) | 1 |
| Hugging Face: shane12344321/halo-competition-trajectories (Claude Code meta-audit lane, Claude Opus 5.5) | 1 |
| Hugging Face: shane12344321/halo-competition-trajectories (Claude Code meta-glimmer lead session, Claude Opus 5.5) | 1 |
| Hugging Face: shane12344321/halo-competition-trajectories (Claude Code opt-meta lane, Claude Opus 5.5) | 1 |
| Hugging Face: shane12344321/halo-competition-trajectories (Codex CLI opt-meta session, GPT-6.3 Astra) | 2 |
| Hugging Face: shikhyy/neurips26-repro-traces (Claude Code NeurIPS 2026 reproduction hackathon, Claude Opus 5.5) | 1 |
| Hugging Face: shouryamaanjain/halo-muse-glimmer-trajectories (Codex CLI session, gpt-6.3-astra) | 6 |
| Hugging Face: sidsri06/halo-patch-replay-trajectories (scrubbed Halo patch-replay campaign, Claude Fable 5.2) | 1 |
| Hugging Face: sidsri06/halo-patch-replay-trajectories (scrubbed Halo patch-replay campaign, GPT-6.2 Astra) | 3 |
| Hugging Face: sidsri06/halo-patch-replay-trajectories (scrubbed Halo patch-replay campaign, GPT-6.3 Astra) | 3 |
| Hugging Face: sidsri06/halo-patch-replay-trajectories (scrubbed Halo patch-replay campaign, Gemini 4 Neon) | 1 |
| Hugging Face: solana-foundation/machine-trading-results (0.10.0 release Phoenix SPCX 交易机器人开发真实 agent 会话，Claude Fable 5.1 via claude-code 2.1.312) | 1 |
| Hugging Face: solana-foundation/machine-trading-results (0.10.0 release Phoenix SPCX 交易机器人开发真实 agent 会话，Claude Opus 5.5 via claude-code 2.1.312) | 2 |
| Hugging Face: solana-foundation/machine-trading-results (0.10.0 release Phoenix SPCX 交易机器人开发真实 agent 会话，Claude Sonnet 5.5 via claude-code 2.1.312) | 2 |
| Hugging Face: stevenkolawole/halo-trajectories (Claude Code White Circle Halo session, Claude Fable 5.2) | 2 |
| Hugging Face: stevenkolawole/halo-trajectories (Claude Code White Circle Halo session, Claude Opus 5.5) | 3 |
| Hugging Face: stevenkolawole/halo-trajectories (Claude Code White Circle Halo session, Claude Sonnet 5.5) | 2 |
| Hugging Face: tape6808/halo-opt-mistral-trajectories (Claude Code Halo opt-mistral, Claude Fable 5.2) | 3 |
| Hugging Face: tape6808/halo-opt-mistral-trajectories (Claude Code Halo opt-mistral, Claude Opus 5.5) | 3 |
| Hugging Face: tarat122/inkling-selfspec-trajectories (Claude Code implementation subagent for drafter v4, Claude Opus 5.5) | 1 |
| Hugging Face: tarat122/inkling-selfspec-trajectories (Claude Code publication-package subagent, Claude Opus 5.5) | 1 |
| Hugging Face: tarat122/inkling-selfspec-trajectories (delegated Codex implementation/review session, GPT-6.2 Astra) | 1 |
| Hugging Face: tarat122/inkling-selfspec-trajectories (delegated Codex sub-agent session #2, GPT-6.2 Astra) | 1 |
| Hugging Face: tarat122/inkling-selfspec-trajectories (late Codex delegated sub-agent session, GPT-6.2 Astra) | 1 |
| Hugging Face: tarat122/inkling-selfspec-trajectories (long Claude Code main Halo session, Claude Opus 5.5) | 1 |
| Hugging Face: tarat122/inkling-selfspec-trajectories (second long Claude Code main session, Claude Opus 5.5) | 1 |
| Hugging Face: tarat122/inkling-selfspec-trajectories (third long Claude Code main session, Claude Opus 5.5) | 1 |
| Hugging Face: tech-cosmos-halo/halo-trajectories (Conclave gpt lane unattended Codex CLI session, GPT-6.3 Astra) | 25 |
| Hugging Face: vasanth009/halo-gemma4-trajectories (Antigravity coordinator session for ft-gemma/opt-gemma, Gemini 4 Neon xhigh) | 1 |
| Hugging Face: vietnhat/robodojo-hexashell-v4-terra-high (HexaShell v4 agent episode on RoboDojo, GPT-6.1 Terra high) | 10 |
| Hugging Face: zereraz/halo-competition-trajectories (Antigravity CLI cloud-cost session, Gemini 4 Hydrogen medium) | 1 |
| Hugging Face: zereraz/halo-competition-trajectories (Antigravity swarm coordinator session, Gemini 4 Neon) | 1 |
| Hugging Face: zereraz/halo-competition-trajectories (Antigravity swarm worker session on board message #1698, Gemini 4 Neon high) | 1 |
| Hugging Face: zereraz/halo-competition-trajectories (Antigravity swarm worker session, Gemini 4 Carbon medium dominant in mixed swarm) | 1 |
| HuggingFace non-benchmark: Agent-as-Policy/agent-as-policy-accelerate (real robot tool-call trajectories) | 14 |
| HuggingFace non-benchmark: Alogotron/neurips2026-repro-agent-traces (NeurIPS 2026 多篇论文复现 Antigravity 轨迹) | 1 |
| HuggingFace non-benchmark: Anivashisht/halo-competition-trajectories (Halo coding-agent sessions) | 7 |
| HuggingFace non-benchmark: Aozoraa/lrm-agent-traces (Learning Rate Matters Table 7 reproduction on Modal, Claude Code) | 1 |
| HuggingFace non-benchmark: Bojun-Feng/sonic-swss-static-audit-experiment | 6 |
| HuggingFace non-benchmark: CHRV/halo-inkling2-mini-trajectories (Claude Code Opus 5.5 kernel sessions) | 3 |
| HuggingFace non-benchmark: Chidera123/halo-trajectories (Task-to-Sim robot scene coding, White Circle Halo ft-gemma track) | 18 |
| HuggingFace non-benchmark: Dream-Folding-Bench/casp17-rna-agent-sessions (CASP17 RNA coding-agent sessions) | 7 |
| HuggingFace non-benchmark: F-VermiLion/minecraft-astra-completed-2026-09-08_to_2026-10-09 | 1 |
| HuggingFace non-benchmark: FlaneAI/Claude-Code-Opus-5.5-Reasoning-summaries-Scientific-Research-Agents | 4 |
| HuggingFace non-benchmark: FlaneAI/Opus-5.5-YouTube-Video-Creation | 4 |
| HuggingFace non-benchmark: HargenZ/whitecircle-halo-trajectories-30k (White Circle Halo competition coding-agent provenance trajectories) | 13 |
| HuggingFace non-benchmark: HuggingFriends/PixelWorld (real Antigravity CLI vision-agent video-editing traces) | 4 |
| HuggingFace non-benchmark: INONONO/tarkov-customs-trajectory (full Claude Code session log, Claude Fable 5.1) | 1 |
| HuggingFace non-benchmark: Jana-SG/pome-reproduction-trace (NeurIPS 2026 POME reproduction, Claude Code) | 2 |
| HuggingFace non-benchmark: KMCLabs/fable-5.1-premium-v2-dataset | 4 |
| HuggingFace non-benchmark: KryptosK/pair-2605.17877-agent-traces (PAIR arXiv:2605.17877 reproduction, Claude Code build session) | 1 |
| HuggingFace non-benchmark: LarrisX/halo-nemotron-trajectories (opt-nemotron Halo Claude Code sessions) | 7 |
| HuggingFace non-benchmark: MLL-Lab/efe-trajectories (Antigravity CLI Gemini 4 Argon embodied agent traces) | 1 |
| HuggingFace non-benchmark: MLL-Lab/efe-trajectories (Embodied First Exam agent trajectories) | 12 |
| HuggingFace non-benchmark: MRiabov/robot-cleaner-agent-trajectories (Claude Code sessions building robot_cleaner) | 1 |
| HuggingFace non-benchmark: MasterZhou/autoresearch-scaling | 6 |
| HuggingFace non-benchmark: NeurIPS 2026 Lor reproduction agent traces | 7 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/asyncthink-table4-agent-traces (NeurIPS 2026 AsyncThink reproduction, Codex) | 2 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/delivery-codex-trace (NeurIPS 2026 Delivery/Switchyard reproduction) | 3 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/karthur-agent-traces (2026 reproduction hackathon Claude Code sessions) | 2 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/neurips2026-repro-agent-traces (Antigravity coordinator session) | 1 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/neurips26-claude-code-traces-harp404 (NeurIPS 2026 reproduction, Claude Code) | 1 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/neurips26-repro-2607.04389-walla-agent-trace (2026 reproduction hackathon) | 2 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/repro-2605-06908-agent-trace (NeurIPS 2026 DIAL reproduction, Lor) | 1 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/repro-2605-12978-memory-collapse-traces (Antigravity agent session) | 1 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/repro-conformal-elo-traces (Trackio agent trace) | 1 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/shivansmh-d2quant-agent-traces (NeurIPS 2026 D²Quant reproduction, Codex) | 2 |
| HuggingFace non-benchmark: Open Agentic Robotics v0.1 — acap (zxhezexin/acap-rollout-dataset, real AgileX Piper bimanual robot Codex rollouts) | 6 |
| HuggingFace non-benchmark: Open Agentic Robotics v0.1 — captain-so101 (YijiaFan/CaPtain-SO101-SFT-Data, SO-101 MuJoCo robot agent rollouts) | 13 |
| HuggingFace non-benchmark: PrometheusML1256/Fable-5.1-Curated | 5 |
| HuggingFace non-benchmark: ShubhamRasal/halo-blender-bpy-trajectories (Blender bpy agent sessions) | 3 |
| HuggingFace non-benchmark: Spydon/neurips26-reproduction-codex-trace (NeurIPS 2026 reproduction, Codex) | 1 |
| HuggingFace non-benchmark: Viraj-Sawad/neurips26-repro-agent-traces (NeurIPS 2026 论文复现原始 Claude Code 会话) | 4 |
| HuggingFace non-benchmark: WhitehatD/cortex-trajectories | 8 |
| HuggingFace non-benchmark: abayb/halo-competition-trajectories (Claude Code math swarm, Claude Fable 5.2) | 2 |
| HuggingFace non-benchmark: abdelrahmanmagdii/cellannotator-halo-trajectories (CellAnnotator 生物信息学细胞注释项目真实会话) | 9 |
| HuggingFace non-benchmark: adityakumarjha/cfnpe-reproduction-traces (NeurIPS 2026 CF-NPE reproduction, Claude Code) | 4 |
| HuggingFace non-benchmark: adityakumarjha/lsa-kodak-reproduction-traces (NeurIPS 2026 LSA/Kodak reproduction, Claude Code) | 1 |
| HuggingFace non-benchmark: amsminn/smash-karts-multiplayer-trajectory (GPT-6 Astra Codex build of a 3D multiplayer kart game) | 1 |
| HuggingFace non-benchmark: arizakml/neurips26-rsq-agent-traces (RSQ arXiv:2503.01820 reproduction, Antigravity CLI) | 1 |
| HuggingFace non-benchmark: asivakumar/flash-kmeans-agent-traces (Flash-KMeans Figure 4 reproduction, Claude Code) | 1 |
| HuggingFace non-benchmark: b09501048/dexverse-opus-5.5-runs (Claude Opus 5.5 policy-search runs on DexVerse) | 17 |
| HuggingFace non-benchmark: binzhango/neurips-2026-*-trace | 10 |
| HuggingFace non-benchmark: cchang3906/ci-agent-trajectories (White Circle Halo CI-Agent) | 6 |
| HuggingFace non-benchmark: cjm249/halo-opt-gpt-oss-trajectories (Halo Codex CLI sessions) | 3 |
| HuggingFace non-benchmark: curieous/repro-2512.11949-agent-traces (Neural Chameleons arXiv:2512.11949 reproduction, Antigravity CLI) | 8 |
| HuggingFace non-benchmark: drkylj/prophet-claude-traces (forecasting research agent traces) | 4 |
| HuggingFace non-benchmark: eldergenix/signoff-agent-trajectories (SignOff Halo Codex/Claude sessions) | 2 |
| HuggingFace non-benchmark: ethduke/okc-gpu-kernel-sglang-agent-traces | 9 |
| HuggingFace non-benchmark: filmteacher/glut-repro-agent-trace (NeurIPS 2026 GLUT/NILUT reproduction, Claude Code) | 1 |
| HuggingFace non-benchmark: gangadhar-payyavula/halo-competition-trajectories (White Circle Halo coding-agent sessions) | 36 |
| HuggingFace non-benchmark: gasparyanartur/neurips26-faster-traces (FASTER arXiv:2603.19199 reproduction, Codex CLI) | 5 |
| HuggingFace non-benchmark: gdavd42/neurorvq-repro-agent-trace (NeurIPS 2026 NeuroRVQ EEG reproduction, Claude Code) | 1 |
| HuggingFace non-benchmark: gitcommit90/spotext-halo-trajectories (Claude Code Spotext, Claude Opus 5.5) | 2 |
| HuggingFace non-benchmark: haowjy/halo-medical-agent-trajectories (biomedical lab analysis agent sessions) | 11 |
| HuggingFace non-benchmark: hellinferno/patch-joint-antigravity-trace (Antigravity PATCH-Joint reproduction) | 3 |
| HuggingFace non-benchmark: hellinferno/patch-joint-antigravity-trace (PATCH-Joint reproduction) | 4 |
| HuggingFace non-benchmark: huangrt01/edgebench-portfolio-trajectories-20261006 (Codex gpt-6.1-sol portfolio calibration traces) | 2 |
| HuggingFace non-benchmark: jaywu109/ef-agent-eval (embodiment-foundry MuJoCo agent episodes) | 3 |
| HuggingFace non-benchmark: jethrovic/halo-competition-trajectories (Antigravity Gemini 4 Neon Halo sessions) | 2 |
| HuggingFace non-benchmark: jomasego/neurips-2026-exploring-starts-trace | 13 |
| HuggingFace non-benchmark: keplerccc/agentic-robotics-coding-traces (agentic robotics coding agent sessions) | 15 |
| HuggingFace non-benchmark: keplerccc/agentic-robotics-coding-traces (robotics policy coding agents) | 5 |
| HuggingFace non-benchmark: keremakillioglu/hydra-programbench-traces (mini-SWE-agent Gemini 4 Carbon runs) | 3 |
| HuggingFace non-benchmark: kobby911/softelo-reproduction-agent-trace (NeurIPS 2026 Soft-Elo reproduction, Claude Code) | 1 |
| HuggingFace non-benchmark: korapando/halo-context-agent-sessions (White Circle Halo team agent sessions) | 2 |
| HuggingFace non-benchmark: krush420/sovereign-code-audit-sft | 5 |
| HuggingFace non-benchmark: lockoutgate/3model-mainnet-traces | 10 |
| HuggingFace non-benchmark: mako-jestem-sobie/dynaflip-repro-trace (real Antigravity CLI hackathon session) | 1 |
| HuggingFace non-benchmark: melomba2/compot-table12-reproduction-trace (COMPOT arXiv:2602.15200 reproduction, Lor agent) | 1 |
| HuggingFace non-benchmark: mgrev/mahtan-halo-trajectories (White Circle Halo 竞赛 Mahtan 优化赛道真实会话) | 5 |
| HuggingFace non-benchmark: micro1-inc/Dual-ArmSim | 2 |
| HuggingFace non-benchmark: mkotyushev/halo-competition-trajectories (Antigravity CLI Halo opt-mistral) | 4 |
| HuggingFace non-benchmark: mrmammadov/white-circle-halo-trajectories (Claude Code opt-inkling, Claude Opus 5.5) | 2 |
| HuggingFace non-benchmark: mutaician/norm-anchors-repro-trace (NeurIPS 2026 Norm Anchors reproduction, Claude Code) | 1 |
| HuggingFace non-benchmark: naazimsnh02/blender-bpy-trajectories (White Circle Halo competition Blender bpy entry) | 1 |
| HuggingFace non-benchmark: neonforestmist LOR research traces (GPT-6.3 Astra / Gemini 4 Neon / Claude Opus 5.5) | 3 |
| HuggingFace non-benchmark: neonforestmist/loratorio-lor-trace (Lor research agent session) | 1 |
| HuggingFace non-benchmark: neonforestmist/ropemover-agent-traces (Lor research agent session) | 1 |
| HuggingFace non-benchmark: neonforestmist/the-hidden-mind-lor-trace (Lor research agent session) | 1 |
| HuggingFace non-benchmark: nitesh2039/softelo-2606.13221-agent-traces (Soft-Elo arXiv:2606.13221 reproduction, Codex CLI) | 4 |
| HuggingFace non-benchmark: nuhaharbi/fmlm-lm1b-reproduction-trace (NeurIPS 2026 fMLM LM1B reproduction, Codex) | 1 |
| HuggingFace non-benchmark: parkerbrowndev/halo-agent-trajectories (redacted Claude Code Halo sessions) | 5 |
| HuggingFace non-benchmark: pavanmanishd/halo-agent-trajectories (Antigravity/T3 Code, White Circle Halo) | 14 |
| HuggingFace non-benchmark: philbert440/sessionwiki-jev-v2-trajectories (White Circle Halo Track 2 multi-model training/eval/audit sessions) | 13 |
| HuggingFace non-benchmark: rhedwan/a11ypatch-agent-trajectories (White Circle Halo A11yPatch) | 8 |
| HuggingFace non-benchmark: s42chen/sci-run | 6 |
| HuggingFace non-benchmark: sashsutton/iaf-table5-agent-traces (IAF Table 5 / DSGG reproduction, Claude Code) | 4 |
| HuggingFace non-benchmark: sashsutton/iaf-table5-agent-traces (IAF Table 5 / DSGG reproduction, Lor agent) | 3 |
| HuggingFace non-benchmark: satheesh18/halo-competition-trajectories (Claude Code ft-nemotron, Claude Opus 5.5) | 2 |
| HuggingFace non-benchmark: seofer/halo-stcquant-trajectories (Antigravity Gemini Halo STCQuant sessions) | 1 |
| HuggingFace non-benchmark: seofer/halo-stcquant-trajectories (Claude Code Halo STCQuant sessions) | 3 |
| HuggingFace non-benchmark: shail-2512/halo-competition-trajectories (White Circle Halo ft-meta Codex rollouts) | 7 |
| HuggingFace non-benchmark: shane12344321/halo-competition-trajectories (Halo opt-meta multi-agent sessions) | 7 |
| HuggingFace non-benchmark: shareRUA/domino-success-rollouts-terra-high (DOMINO ALOHA 双臂机器人操作任务成功回合（绝对关节目标与解释）, GPT-6.1 Terra) | 2 |
| HuggingFace non-benchmark: shareRUA/libero-success-rollouts-terra-high (LIBERO Franka Panda 操作任务成功回合（机器人动作块与解释）, GPT-6.1 Terra) | 3 |
| HuggingFace non-benchmark: shareRUA/libero-training-conversations-gpt62-astra-high-225ep (LIBERO-Long 机械臂演示对话（GPT-6.2 Astra 生成的逐步动作 JSON 与解释）, GPT-6.2 Astra) | 3 |
| HuggingFace non-benchmark: shareRUA/robodojo-success-rollouts-terra-high (RoboDojo dual-arm robot rollouts, GPT-6.1 Terra) | 2 |
| HuggingFace non-benchmark: shareRUA/simplerenv-google-robot-success-rollouts-terra-high (SimplerEnv Google Robot 操作任务成功回合（EEF 增量动作与解释）, GPT-6.1 Terra) | 2 |
| HuggingFace non-benchmark: shareRUA/simplerenv-widowx-success-rollouts-terra-high (SimplerEnv WidowX 操作任务成功回合（EEF 增量动作与解释）, GPT-6.1 Terra) | 2 |
| HuggingFace non-benchmark: shareRUA/vla-arena-success-rollouts-terra-high (VLA-Arena Franka Panda 操作任务成功回合（机器人动作块与解释）, GPT-6.1 Terra) | 3 |
| HuggingFace non-benchmark: shreku/policyforge-agent-trajectories (White Circle Halo) | 9 |
| HuggingFace non-benchmark: stacx-lab/kinex-traces (robot-control coding agent episodes) | 3 |
| HuggingFace non-benchmark: t14n/chess-autoresearch-30m3m | 21 |
| HuggingFace non-benchmark: thestarmaker/halo-config-writer-trajectories (Claude Code config writer, Claude Fable 5.2) | 2 |
| HuggingFace non-benchmark: townbox/inkling-2-mini-batch-session-trace (Inkling-2-Mini HF Jobs batch inference, Codex CLI) | 1 |
| HuggingFace non-benchmark: townbox/inkling-2-mini-trl-session-trace (Inkling-2-Mini TRL LoRA fine-tuning, Codex CLI) | 1 |
| HuggingFace non-benchmark: townbox/lamplight-session-traces (Claude Code game-sprite generation sessions) | 1 |
| HuggingFace non-benchmark: williamhtan/openrocket-halo-trajectories (Claude Code Halo competition sessions) | 8 |
| HuggingFace non-benchmark: zork4/llm-minecraft-runs | 3 |
| HuggingFace: AgenticGames/agentic-kingdoms-agent-sessions (real live browser MMO play through MCP tools) | 1 |
| HuggingFace: Diadji25/toolinj-agent-trajectories (Claude Code sessions for ToolInj Halo ft-mistral submission) | 6 |
| HuggingFace: KaizoTrillhelm/halo-competition-2026-trajectories (antigravity Gemini coding-agent sessions for Halo Competition 2026) | 11 |
| HuggingFace: MissawB/repro-2605.20943-claude-code-trace (raw Claude Code trace of a NeurIPS 2026 reproduction) | 1 |
| HuggingFace: Neurips-2026-MLIntern-Repro/neurips26-repro-agent-traces-claude-code (Claude Code session behind three NeurIPS 2026 reproductions) | 1 |
| HuggingFace: Rishh00/finpilot-trajectories (FinPilot Factory real multi-vendor agent sessions, finance tool-use LoRA project) | 9 |
| HuggingFace: YashSax/imaginari-trajectories (Claude Code session for textcraft Halo entry) | 1 |
| HuggingFace: haowjy/writing-assistant-halo-trajectories (agent sessions for the long-fiction co-writer Halo entry) | 15 |
| HuggingFace: hfofsat/nanalogue-chat-genomics-traces (nanalogue-chat genomics agent sessions) | 6 |
| HuggingFace: huixuhsu/SparkPilot-Nemotron-Trajectories (real Claude Code subagent sessions, Claude Opus 5.5) | 11 |
| HuggingFace: huixuhsu/spark-failure-recovery-trajectories (real Claude Code subagent sessions, Claude Opus 5.5) | 13 |
| HuggingFace: huynp2/run-doctor-trajectories (Run Doctor submission Claude Code / T3 Code real sessions) | 4 |
| HuggingFace: kroonen-ai/kai-decider-trajectories (long Claude Code session behind four KAI Decider Halo Competition entries) | 2 |
| HuggingFace: madpanch/reference-line-art-trajectories (Claude Code sessions for the continuous-line-art Halo entry) | 7 |
| HuggingFace: madpanch/reference-line-art-trajectories (Codex CLI sessions for the continuous-line-art Halo entry) | 3 |
| HuggingFace: medyas/halo-opt-gemma-agent-trajectories (Claude Code sessions for Halo opt-gemma submission) | 9 |
| HuggingFace: owenqwenllmwine/claude-code-sonnet-games (real Claude Code sessions building original Three.js browser games, Claude Sonnet 5.5) | 10 |
| HuggingFace: owenqwenllmwine/claude-code-sonnet-opus (real Claude Code sessions building full web products) | 4 |
| HuggingFace: owenqwenllmwine/claude-code-sonnet-opus (real Claude Code sessions building web apps, finance/ops tools and websites, per-session model metadata) | 17 |
| HuggingFace: peytonali/aac-expander-trajectories (Claude Code sessions behind an AAC abbreviation-expander Halo Competition entry, Claude Opus 5.5) | 10 |
| HuggingFace: picuti-nckh/halo-design-remix-trajectories (Claude Code sessions for the design-remix Halo entry) | 2 |
| HuggingFace: stacx-lab/kinex-handson-traces (Kinex HandsOn Transfer-16 robot trials, GPT-6.3 Astra xhigh) | 12 |
| HuggingFriends/PixelWorld (Hugging Face) | 16 |
| INONONO/fable-5.1-mario-trajectory | 1 |
| Imeminereza/virtual-cell-reproduction-traces (Hugging Face) | 8 |
| Investment-banking deck agent trajectories in LuLu1016/ib-deck-agent-eval (GitHub) | 10 |
| JOHNISKING/claude-fable-5-2-real-bugs (GitHub run logs) | 8 |
| Kaggle: johnisking/claude-fable-5-2-vs-opus-5-5-on-25-real-bugs（完整运行日志取自 johnisking/token-cost-by-language 仓库） | 24 |
| Kaggle: johnisking/claude-haiku-vs-sonnet-vs-opus-on-25-real-bugs（完整运行日志取自 johnisking/token-cost-by-language 仓库） | 12 |
| KarenSpinner/agent-off-ramp — real Claude Sonnet 5.5 agent sessions extracted from .eval archives | 4 |
| KarenSpinner/agent-off-ramp — real Gemini 4 Argon agent sessions extracted from .eval archives | 9 |
| KhalidAbdelaty/gemini-4-carbon-api — recorded Gemini 4 Carbon deployment-audit agent runs with tool calls/results | 6 |
| KhalidAbdelaty/gemini-4-hydrogen-api — recorded Gemini 4 Hydrogen workbook-repair agent run with function calls/results | 1 |
| LLM Society public multi-agent society session logs (SuperSkillsAI/llm-society run-01, 8 models share one simulated world) | 5 |
| LMArena Agent Arena 10k real user–agent conversations (lmarena-ai/agent-arena-10k, 2026) | 31 |
| LayerLens/agent-handoff-refund-test (Hugging Face) | 14 |
| MCP task event streams & programmatic tool calling traces (olaservo/mcp-task-event-streams-traces) | 8 |
| Math-To-Manim Fable 5.2 pipeline agent traces (HarleyCooper/math-to-manim-fable-traces) | 1 |
| MaxxBench Trajectories & Patches (Kaggle unlap/maxxbench-trajectories) | 382 |
| NeurIPS 2026 ML Intern Reproduction Hackathon agent trace datasets (Hugging Face) | 35 |
| OSWorld v2.1 / ALE v1.1 GPT-6.2 Sol trajectory showcase (newshawn/osworld-v21-showcase) | 2 |
| OWE-Bench (Mercor) official trajectory | 236 |
| One-Shot 3D Bench Traces (cfahlgren1/oneshot-3d-bench-traces) | 8 |
| PeVM1986 homelab-ladder trajectories (Hugging Face, community Halo session export) | 9 |
| PostTrainBench-Trajectories (aisa-group/PostTrainBench-Trajectories) | 41 |
| PreTrainBench/traces | 75 |
| RAX robot session logs (robot-agent-exploration/robot-session-logs) | 7 |
| RikiyaT/lm_understand-logs (Sparks of Weight-Space Programming, Codex CLI) | 10 |
| RoboCasa365 robot-manipulation tool traces, GPT-6.3 Astra via Codex CLI (devpotatopotato/robocasa365-astra-sample) | 8 |
| ScaleAI Cooperation Bench business-ops company agent transcripts (ScaleAI/cooperation-bench, Dec 2026) | 7 |
| Search-SWE trajectories (ubowang/search-swe-gemini-4-argon) | 2 |
| SeekBio/DogmaBench-Trajectories | 3 |
| Sir-Olexander/lm_understand-logs-claude (Zenodo 10.5281/zenodo.24058885, Claude Code CLI) | 10 |
| SolshineCode/weight-space-programming-replication | 10 |
| WebArena-Pro/neurips_2026_traces_coding_agents | 4 |
| WebArena-Pro/traces_codex_gpt-6.2_astra_high | 17 |
| WebArena-Pro/traces_codex_gpt-6.2_sol_high | 17 |
| WebArena-Pro/traces_gemini_cli_gemini-4-carbon_high | 18 |
| WebArena-Pro/traces_gemini_cli_gemini-4-neon_high | 20 |
| Weight-space sycophancy repair agent transcripts (GitHub yurijmikhalevich/weight-space-sycophancy-repair) | 4 |
| Word Spies public LLM arena word-game replays (daluan/word-spies-llm-benchmark v2, wordspies.com) | 6 |
| YAM dual-arm robot public tool-call traces (vovw/yam-astra-traces, RoboCurve runs) | 19 |
| Zenodo: Can't See sight-separation recorded agent episodes (zenodo.25203565, ProlifAI/AMINAH, 2,115 episodes, Dec 2026) | 23 |
| Zenodo: When Instruction Files Go Stale replication package (zenodo.23992004, Claude Code 2.1.316 stream-json sessions, Nov 2026) | 9 |
| abhinandanbuilds/halo-competition-trajectories (Halo 竞赛代码库只读审计会话) | 1 |
| achen2089/halo-competition-trajectories (Antigravity Gemini 4 Neon logs) | 2 |
| alvarobartt/hf-mem-traces (real user model-memory Q&A agent traces) | 3 |
| gkaissis/mighty-models-terrible-teammates — real multi-agent task episodes with model turns and feedback | 3 |
| gudman1/patchproof-trajectories (White Circle Halo Competition team logs) | 31 |
| harris-nyc/claude-refusal-map — real Claude Code stream-json sessions on Megatron-LM/TorchTitan tasks | 6 |
| hesamation/crusader-arena-runs (Gemini 4 Argon construction episodes) | 3 |
| kluyg/freehand-vs-claude-code — real Claude Code runs fixing NATS JetStream bugs | 4 |
| lmarena-ai/agent-arena-alignment (real Arena Agent Mode sessions; creative design/typesetting/video/prompt tasks) | 5 |
| mattmotoki/halo-agent-trajectories (Halo optimization Codex CLI sessions) | 9 |
| mbdalpha/nemotron-4b-fhe-trajectories (Halo competition Antigravity sessions) | 1 |
| mbdalpha/nemotron-4b-fhe-trajectories (Halo competition Claude Code sessions) | 8 |
| mbdalpha/nemotron-4b-fhe-trajectories (Halo competition Codex sessions) | 1 |
| mgrev/mahtan-halo-trajectories (multi-agent Halo optimization team, Antigravity Gemini 4 Hydrogen subagent transcripts) | 2 |
| mucahitrtn/repro-agent-traces-claude-codex (NeurIPS 2026 reproduction rollouts) | 6 |
| nanogenomic/NERFAudit — Codex CLI stdout transcripts of GPT-6.2 Astra engineering runs | 1 |
| owenqwenllmwine/claude-code-sonnet-games (real Claude Code sessions) | 7 |
| owenqwenllmwine/claude-code-sonnet-opus (real Claude Code sessions) | 8 |
| pqc-migration-model/pqc-agent-logs (White Circle Halo Competition team logs) | 9 |
| shapor/film-that-filmed-itself (Gemini 4 Neon session_log.json) | 1 |
| shawnghu/fable-weight-space-programming (exp8/p10) | 1 |
| stacx-lab/kinex-robodojo-traces (Kinex coding agent real RoboDojo robot-manipulation episodes; full tool calls and observations) | 15 |
| techfren/pelican-astra-trace | 1 |
| techfren/pelican-astra-trace (render/debug slice) | 1 |
| techfren/pelican-fable-trace | 1 |
| techfren/pelican-fable-trace (subagent sessions) | 2 |
| zereraz/halo-competition-trajectories (真实用户 AWS 跨区 GPU 查价会话) | 1 |

## 来源覆盖矩阵（目标库与新增公开来源）

| 来源 | 已用记录 | 状态与说明 |
| --- | ---: | --- |
| PreTrainBench/traces | 75 | 已处理（HF parquet 抽样分段） |
| aisa-group/PostTrainBench-Trajectories | 41 | 已处理（抽取各模型 Humaneval 运行片段） |
| oneshot-3d-bench-traces（实际仓库 cfahlgren1/oneshot-3d-bench-traces） | 8 | 已处理（boeing / steam 任务） |
| unlap/maxxbench-trajectories（Kaggle） | 382 | 已处理（通过 Kaggle 单文件接口按模型抽样，未下载 24.9 GB 整包） |
| WebArena-Pro/neurips_2026_traces_coding_agents | 4 | 已处理（HTTP 分段 + 流式 zstd/tar 解压抽取任务轨迹，未下载整包） |
| BinceQu/RoboHarness-assets | 3 | 已处理（astra-v2-behavior t00） |
| FrontierSWE 官方 Traces | 21 | 已处理（多模型、多任务抽样：Astronomy、Cranelift、Flash FS、Qubit、FFmpeg 等） |
| WebArena-Pro 各模型 traces | 72 | 已处理（Neon / Sol / Astra / Carbon 公开归档抽样） |
| FrontierML（frontierml.ai） | 100 | 已处理（15 任务 × 6 目标模型全量） |
| FrontierML（frontierml.org / Induction Labs） | 10 | 已处理（10 条公开 trial 轨迹） |
| FrontierCS2/FrontierCS-2-runs | 107 | 已处理（多任务、多目标模型 PASS 轨迹） |
| BespokeBench traces | 11 | 已处理（查询加速 episode） |
| SeekBio/DogmaBench-Trajectories | 3 | 已处理（GPT-6.2 Sol 3 条通过质检） |
| Search-SWE（HF ubowang/search-swe-gemini-4-argon） | 2 | 已处理（Gemini 4 Argon 2 条） |
| OSWorld / ALE showcase | 2 | 已处理（GPT-6.2 Sol 2 条） |
| MoreThought/GrandThought | 0 | 未找到：HF 404；其他 MoreThought 仓库为合成或风格迁移数据 |
| Gridexis/Claude-5.5-sft-mixture | 0 | 暂未纳入：纯问答 SFT 混合，无逐条模型标签、无工具轨迹 |
| Capable yet Parsimonious（arXiv:2609.26637） | 0 | 无公开轨迹语料；复现品为单轮 dummy tool，质量不足 |
| OWE-Bench（Mercor） | 236 | 已处理（按目标模型从官方 traj 索引抽样） |
| CommonTraces（commontraces.org，CC0 真实编码会话） | 202 | 已处理（优先 Claude Opus 5.6、GPT-6.3 Astra 真实工作轨迹） |
| Mini-Frontier-Lab（站点+GitHub） | 0 | 仅公开榜单与参考解，未发现可下载的智能体原始轨迹 |
| Gemini 4 Neon Safety Report（内部） | 0 | 内部 209 条 trajectory replay，无公开入口 |

## 相关语料

- 总目录：[LLM Corpus Hub](https://huggingface.co/datasets/m-rui001/zh-llm-corpus-hub)
- Hugging Face 镜像：[frontier-agent-trajectories-zh](https://huggingface.co/datasets/m-rui001/frontier-agent-trajectories-zh)
- GitHub 源仓库：[m-rui001/frontier-work-trajectories-zh](https://github.com/m-rui001/frontier-work-trajectories-zh)

## 状态

持续更新中。每个批次按来源逐个抓取、重写、质检后推送；暂缓来源可后续按模型/任务单独抽样。
