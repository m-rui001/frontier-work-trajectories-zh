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

- 记录数：1082
- 总字符数：5039463
- 中文字符总数：2065748
- 保留工具调用数：27897

| 模型 | 记录数 |
| --- | ---: |
| Claude Fable 5.2 | 53 |
| Claude Opus 5.5 | 111 |
| GPT-6.3 Astra | 34 |
| Gemini 4 Neon | 128 |
| Claude Sonnet 5.5 | 81 |
| Gemini 4 Carbon | 116 |
| Claude Fable 5.1 | 50 |
| GPT-6 Astra | 99 |
| GPT-6.1 Terra | 63 |
| GPT-6.2 Astra | 95 |
| Gemini 4 Hydrogen | 66 |
| GPT-6.1 Sol | 50 |
| GPT-6.2 Sol | 52 |
| Gemini 4 Argon | 84 |

| 来源 | 记录数 |
| --- | ---: |
| BespokeBench traces (embucket.com/bespokebench/traces) | 11 |
| BinceQu/RoboHarness-assets (astra-v2-behavior) | 3 |
| FrontierCS2/FrontierCS-2-runs | 108 |
| FrontierML | 90 |
| FrontierML (frontierml.org, Induction Labs) official trial trajectories | 10 |
| FrontierSWE official traces | 21 |
| MaxxBench Trajectories & Patches (Kaggle unlap/maxxbench-trajectories) | 382 |
| OSWorld v2.1 / ALE v1.1 GPT-6.2 Sol trajectory showcase (newshawn/osworld-v21-showcase) | 2 |
| OWE-Bench (Mercor) official trajectory | 236 |
| One-Shot 3D Bench Traces (cfahlgren1/oneshot-3d-bench-traces) | 14 |
| PostTrainBench-Trajectories (aisa-group/PostTrainBench-Trajectories) | 41 |
| PreTrainBench/traces | 76 |
| Search-SWE trajectories (ubowang/search-swe-gemini-4-argon) | 2 |
| SeekBio/DogmaBench-Trajectories | 3 |
| WebArena-Pro/neurips_2026_traces_coding_agents | 4 |
| WebArena-Pro/traces_codex_gpt-6.2_astra_high | 19 |
| WebArena-Pro/traces_codex_gpt-6.2_sol_high | 18 |
| WebArena-Pro/traces_gemini_cli_gemini-4-carbon_high | 19 |
| WebArena-Pro/traces_gemini_cli_gemini-4-neon_high | 21 |
| techfren/pelican-astra-trace | 1 |
| techfren/pelican-fable-trace | 1 |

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
| SeekBio/DogmaBench-Trajectories | 3 | 已处理（GPT-6.2 Sol 3 条通过质检） |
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
