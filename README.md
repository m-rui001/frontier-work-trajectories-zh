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
覆盖 Claude、GPT、Gemini 系列共 14 个模型，来源随批次持续增加。

## 重要说明

- 不是模型原始隐藏思维链的泄露或逐字复述；属于基于公开可观察轨迹的再创作式重构，允许删减、合并、扩写与改写。
- 工具调用参数与结果按原始记录回填；超长结果会截断并标记 `result_truncated`。
- 凭据样式字符串统一替换为 `[REDACTED_*]`，避免公开仓库触发密钥扫描。
- 每条记录保留来源 URL、任务、模型与原始字符数，便于追溯。

## 重写标准

1. 去除冗余，保持克制简洁。
2. 保留并扩展思考、搜索、试错、验证过程，写成工作轨迹而非工作摘要。
3. 去除 AI 腔、模板腔与免责声明腔，保留具体主体性。
4. 体现责任感、善意、共情与对他人处境的考虑，不美化伤害或欺骗。
5. 去掉无意义重复、空洞套话与低质量内容。

## 数据格式

`data/trajectories.jsonl` 为全量；`data/by_model/<model>.jsonl` 与 `data/by_source/<source>.jsonl` 为分片。每行一个 JSON 对象，核心字段：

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

- 记录数：1838
- 总字符数：8219766
- 中文字符总数：3539179
- 保留工具调用数：45712

| 模型 | 记录数 |
| --- | ---: |
| Claude Fable 5.2 | 98 |
| Claude Opus 5.5 | 228 |
| GPT-6.3 Astra | 103 |
| Gemini 4 Neon | 178 |
| Claude Sonnet 5.5 | 160 |
| Gemini 4 Carbon | 148 |
| Claude Fable 5.1 | 81 |
| GPT-6 Astra | 139 |
| GPT-6.1 Terra | 103 |
| GPT-6.2 Astra | 149 |
| Gemini 4 Hydrogen | 112 |
| GPT-6.1 Sol | 112 |
| GPT-6.2 Sol | 119 |
| Gemini 4 Argon | 108 |

| 来源 | 记录数 |
| --- | ---: |
| 0xBakeer/halo-competition-trajectories (Antigravity carbon-strategist log) | 1 |
| AI Village public agent archive (theaidigest.org/village, actual-launch-1_2026-12-17, real open-ended multi-agent society logs) | 34 |
| AI Village public agent archive (theaidigest.org/village, frontier-village_2026-12-18, real open-ended multi-agent society logs) | 5 |
| AI Village public agent archive (theaidigest.org/village, open-chat_2026-12-18, real open-ended multi-agent society logs) | 9 |
| AI Village public agent archive (theaidigest.org/village, real open-ended multi-agent society logs) | 33 |
| AgentLogs (risenlab/agentlogs) real GitHub Copilot agent sessions | 10 |
| Baldanders / Talos severian.dev redacted agent transcripts | 26 |
| BespokeBench traces (embucket.com/bespokebench/traces) | 11 |
| BinceQu/RoboHarness-assets (astra-v2-behavior) | 3 |
| DevMortimer/warden-omen-v2-trajectories (White Circle Halo multi-agent sessions) | 12 |
| Docs-over-Priors Halo coding-agent session export (Kaggle emreocell/docs-over-priors-trajectories) | 32 |
| FlaneAI/Claude-Code-Opus-5.5-Reasoning-summaries-Scientific-Research-Agents | 2 |
| FrontierCS2/FrontierCS-2-runs | 108 |
| FrontierML | 90 |
| FrontierML (frontierml.org, Induction Labs) official trial trajectories | 10 |
| FrontierSWE official traces | 21 |
| GPT-6.1 Sol real coding runs in omgisgithub/chinese-ai-cheaper (GitHub, OpenCode harness) | 2 |
| GitHub: JacksonDutton/claude-plays-emerald-kaizo (real Claude Code cloud session event logs playing Pokemon Emerald Kaizo) | 16 |
| GitHub: abuango/gemini-4-model-tests (real Antigravity CLI runs of Gemini 4 Hydrogen on coding/reasoning tasks) | 2 |
| GitHub: binaryninja/bar-lineage (real multi-agent Claude Code / Codex / Antigravity session transcripts) | 23 |
| GitHub: entfane/armed_delivery_robot (LessWrong open-ended delivery-robot agent sessions) | 16 |
| GitHub: harris-nyc/neon-autoresearch (real overnight autonomous ML research logs) | 3 |
| GitHub: scottnarmstrong/FPP-fluctuations (real Codex session transcript, GPT-6.3 Astra mathematical research) | 15 |
| GitHub: shapor/film-that-filmed-itself (real open-ended coding-agent session logs) | 1 |
| GitHub: yurijmikhalevich/weight-space-sycophancy-repair (real autonomous research agent transcripts) | 5 |
| HargenZ/whitecircle-halo-trajectories-30k (White Circle Halo 竞赛团队真实会话) | 5 |
| HuggingFace non-benchmark: Bojun-Feng/sonic-swss-static-audit-experiment | 6 |
| HuggingFace non-benchmark: Dream-Folding-Bench/casp17-rna-agent-sessions (CASP17 RNA coding-agent sessions) | 7 |
| HuggingFace non-benchmark: F-VermiLion/minecraft-astra-completed-2026-09-08_to_2026-10-09 | 1 |
| HuggingFace non-benchmark: FlaneAI/Claude-Code-Opus-5.5-Reasoning-summaries-Scientific-Research-Agents | 4 |
| HuggingFace non-benchmark: FlaneAI/Opus-5.5-YouTube-Video-Creation | 4 |
| HuggingFace non-benchmark: HargenZ/whitecircle-halo-trajectories-30k (White Circle Halo competition coding-agent provenance trajectories) | 13 |
| HuggingFace non-benchmark: KMCLabs/fable-5.1-premium-v2-dataset | 4 |
| HuggingFace non-benchmark: MasterZhou/autoresearch-scaling | 6 |
| HuggingFace non-benchmark: NeurIPS 2026 Lor reproduction agent traces | 7 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/karthur-agent-traces (2026 reproduction hackathon Claude Code sessions) | 2 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/neurips2026-repro-agent-traces (Antigravity coordinator session) | 1 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/neurips26-repro-2607.04389-walla-agent-trace (2026 reproduction hackathon) | 2 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/repro-2605-12978-memory-collapse-traces (Antigravity agent session) | 1 |
| HuggingFace non-benchmark: Neurips-2026-MLIntern-Repro/repro-conformal-elo-traces (Trackio agent trace) | 1 |
| HuggingFace non-benchmark: PrometheusML1256/Fable-5.1-Curated | 5 |
| HuggingFace non-benchmark: WhitehatD/cortex-trajectories | 8 |
| HuggingFace non-benchmark: b09501048/dexverse-opus-5.5-runs (Claude Opus 5.5 policy-search runs on DexVerse) | 17 |
| HuggingFace non-benchmark: binzhango/neurips-2026-*-trace | 10 |
| HuggingFace non-benchmark: eldergenix/signoff-agent-trajectories (SignOff Halo Codex/Claude sessions) | 2 |
| HuggingFace non-benchmark: ethduke/okc-gpu-kernel-sglang-agent-traces | 9 |
| HuggingFace non-benchmark: gangadhar-payyavula/halo-competition-trajectories (White Circle Halo coding-agent sessions) | 36 |
| HuggingFace non-benchmark: haowjy/halo-medical-agent-trajectories (biomedical lab analysis agent sessions) | 11 |
| HuggingFace non-benchmark: jomasego/neurips-2026-exploring-starts-trace | 15 |
| HuggingFace non-benchmark: korapando/halo-context-agent-sessions (White Circle Halo team agent sessions) | 2 |
| HuggingFace non-benchmark: krush420/sovereign-code-audit-sft | 5 |
| HuggingFace non-benchmark: lockoutgate/3model-mainnet-traces | 10 |
| HuggingFace non-benchmark: micro1-inc/Dual-ArmSim | 2 |
| HuggingFace non-benchmark: naazimsnh02/blender-bpy-trajectories (White Circle Halo competition Blender bpy entry) | 1 |
| HuggingFace non-benchmark: s42chen/sci-run | 6 |
| HuggingFace non-benchmark: shail-2512/halo-competition-trajectories (White Circle Halo ft-meta Codex rollouts) | 7 |
| HuggingFace non-benchmark: t14n/chess-autoresearch-30m3m | 21 |
| HuggingFace non-benchmark: zork4/llm-minecraft-runs | 4 |
| HuggingFriends/PixelWorld (Hugging Face) | 16 |
| INONONO/fable-5.1-mario-trajectory | 1 |
| Imeminereza/virtual-cell-reproduction-traces (Hugging Face) | 8 |
| Investment-banking deck agent trajectories in LuLu1016/ib-deck-agent-eval (GitHub) | 10 |
| JOHNISKING/claude-fable-5-2-real-bugs (GitHub run logs) | 8 |
| LayerLens/agent-handoff-refund-test (Hugging Face) | 14 |
| MCP task event streams & programmatic tool calling traces (olaservo/mcp-task-event-streams-traces) | 8 |
| Math-To-Manim Fable 5.2 pipeline agent traces (HarleyCooper/math-to-manim-fable-traces) | 1 |
| MaxxBench Trajectories & Patches (Kaggle unlap/maxxbench-trajectories) | 382 |
| NeurIPS 2026 ML Intern Reproduction Hackathon agent trace datasets (Hugging Face) | 35 |
| OSWorld v2.1 / ALE v1.1 GPT-6.2 Sol trajectory showcase (newshawn/osworld-v21-showcase) | 2 |
| OWE-Bench (Mercor) official trajectory | 236 |
| One-Shot 3D Bench Traces (cfahlgren1/oneshot-3d-bench-traces) | 14 |
| PeVM1986 homelab-ladder trajectories (Hugging Face, community Halo session export) | 9 |
| PostTrainBench-Trajectories (aisa-group/PostTrainBench-Trajectories) | 41 |
| PreTrainBench/traces | 76 |
| RAX robot session logs (robot-agent-exploration/robot-session-logs) | 7 |
| RikiyaT/lm_understand-logs (Sparks of Weight-Space Programming, Codex CLI) | 10 |
| RoboCasa365 robot-manipulation tool traces, GPT-6.3 Astra via Codex CLI (devpotatopotato/robocasa365-astra-sample) | 8 |
| Search-SWE trajectories (ubowang/search-swe-gemini-4-argon) | 2 |
| SeekBio/DogmaBench-Trajectories | 4 |
| Sir-Olexander/lm_understand-logs-claude (Zenodo 10.5281/zenodo.24058885, Claude Code CLI) | 10 |
| SolshineCode/weight-space-programming-replication | 10 |
| WebArena-Pro/neurips_2026_traces_coding_agents | 4 |
| WebArena-Pro/traces_codex_gpt-6.2_astra_high | 19 |
| WebArena-Pro/traces_codex_gpt-6.2_sol_high | 18 |
| WebArena-Pro/traces_gemini_cli_gemini-4-carbon_high | 19 |
| WebArena-Pro/traces_gemini_cli_gemini-4-neon_high | 21 |
| Weight-space sycophancy repair agent transcripts (GitHub yurijmikhalevich/weight-space-sycophancy-repair) | 4 |
| YAM dual-arm robot public tool-call traces (vovw/yam-astra-traces, RoboCurve runs) | 19 |
| abhinandanbuilds/halo-competition-trajectories (Halo 竞赛代码库只读审计会话) | 1 |
| achen2089/halo-competition-trajectories (Antigravity Gemini 4 Neon logs) | 2 |
| alvarobartt/hf-mem-traces (real user model-memory Q&A agent traces) | 3 |
| gudman1/patchproof-trajectories (White Circle Halo Competition team logs) | 31 |
| hesamation/crusader-arena-runs (Gemini 4 Argon construction episodes) | 3 |
| mattmotoki/halo-agent-trajectories (Halo optimization Codex CLI sessions) | 9 |
| mbdalpha/nemotron-4b-fhe-trajectories (Halo competition Antigravity sessions) | 1 |
| mbdalpha/nemotron-4b-fhe-trajectories (Halo competition Claude Code sessions) | 8 |
| mbdalpha/nemotron-4b-fhe-trajectories (Halo competition Codex sessions) | 1 |
| mucahitrtn/repro-agent-traces-claude-codex (NeurIPS 2026 reproduction rollouts) | 6 |
| owenqwenllmwine/claude-code-sonnet-games (real Claude Code sessions) | 7 |
| owenqwenllmwine/claude-code-sonnet-opus (real Claude Code sessions) | 8 |
| pqc-migration-model/pqc-agent-logs (White Circle Halo Competition team logs) | 9 |
| shapor/film-that-filmed-itself (Gemini 4 Neon session_log.json) | 1 |
| shawnghu/fable-weight-space-programming (exp8/p10) | 1 |
| techfren/pelican-astra-trace | 1 |
| techfren/pelican-astra-trace (render/debug slice) | 1 |
| techfren/pelican-fable-trace | 1 |
| techfren/pelican-fable-trace (subagent sessions) | 2 |
| zereraz/halo-competition-trajectories (真实用户 AWS 跨区 GPU 查价会话) | 1 |

## 来源覆盖矩阵（目标库与新增公开来源）

| 来源 | 已用记录 | 状态与说明 |
| --- | ---: | --- |
| PreTrainBench/traces | 76 | 已处理（HF parquet 抽样分段） |
| aisa-group/PostTrainBench-Trajectories | 41 | 已处理（抽取各模型 Humaneval 运行片段） |
| oneshot-3d-bench-traces（实际仓库 cfahlgren1/oneshot-3d-bench-traces） | 14 | 已处理（boeing / steam 任务） |
| unlap/maxxbench-trajectories（Kaggle） | 382 | 已处理（通过 Kaggle 单文件接口按模型抽样，未下载 24.9 GB 整包） |
| WebArena-Pro/neurips_2026_traces_coding_agents | 4 | 已处理（HTTP 分段 + 流式 zstd/tar 解压抽取任务轨迹，未下载整包） |
| BinceQu/RoboHarness-assets | 3 | 已处理（astra-v2-behavior t00） |
| FrontierSWE 官方 Traces | 21 | 已处理（多模型、多任务抽样：Astronomy、Cranelift、Flash FS、Qubit、FFmpeg 等） |
| WebArena-Pro 各模型 traces | 77 | 已处理（Neon / Sol / Astra / Carbon 公开归档抽样） |
| FrontierML（frontierml.ai） | 100 | 已处理（15 任务 × 6 目标模型全量） |
| FrontierML（frontierml.org / Induction Labs） | 10 | 已处理（10 条公开 trial 轨迹） |
| FrontierCS2/FrontierCS-2-runs | 108 | 已处理（多任务、多目标模型 PASS 轨迹） |
| BespokeBench traces | 11 | 已处理（查询加速 episode） |
| SeekBio/DogmaBench-Trajectories | 4 | 已处理（GPT-6.2 Sol 3 条通过质检） |
| Search-SWE（HF ubowang/search-swe-gemini-4-argon） | 2 | 已处理（Gemini 4 Argon 2 条） |
| OSWorld / ALE showcase | 2 | 已处理（GPT-6.2 Sol 2 条） |
| MoreThought/GrandThought | 0 | 未找到：HF 404；其他 MoreThought 仓库为合成或风格迁移数据 |
| Gridexis/Claude-5.5-sft-mixture | 0 | 暂未纳入：纯问答 SFT 混合，无逐条模型标签、无工具轨迹 |
| Capable yet Parsimonious（arXiv:2609.26637） | 0 | 无公开轨迹语料；复现品为单轮 dummy tool，质量不足 |
| OWE-Bench（Mercor） | 236 | 已处理（按目标模型从官方 traj 索引抽样） |
| Mini-Frontier-Lab（站点+GitHub） | 0 | 仅公开榜单与参考解，未发现可下载的智能体原始轨迹 |
| Gemini 4 Neon Safety Report（内部） | 0 | 内部 209 条 trajectory replay，无公开入口 |

## 状态

持续更新中。每个批次按来源逐个抓取、重写、质检后推送；暂缓来源可后续按模型/任务单独抽样。
