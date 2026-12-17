# Frontier Work Trajectories ZH

将公开评测轨迹重写为中文第一人称工作轨迹的数据集。保留“消息 + 工具调用 + 工具结果”的 JSON 轨迹结构，主要改写其中的思考与工作叙述文字，覆盖 Claude、GPT、Gemini 系列共 14 个模型。

**Hugging Face 数据集：** https://huggingface.co/datasets/m-rui001/frontier-work-trajectories-zh

**许可证：** MIT

## 当前统计

- 记录数：617
- 总字符数：2897917
- 中文字符总数：1200038
- 保留工具调用数：15182
- 来源数：21
- 覆盖模型：14 / 14

## 重要说明

- 不是模型原始隐藏思维链的泄露或逐字复述；属于基于公开可观察轨迹的再创作式重构，允许删减、合并、扩写与改写。
- 工具调用参数与结果按原始记录回填；超长结果会截断并标记 `result_truncated`。
- 凭据样式字符串统一替换为 `[REDACTED_*]`，避免公开仓库触发密钥扫描。
- 每条记录保留来源 URL、任务、模型与原始字符数，便于追溯。
- 所有轨迹均来自公开可访问来源；未纳入禁止训练或无法验证来源的仓库。

## 重写标准

1. 去除冗余，保持克制简洁。
2. 保留并扩展思考、搜索、试错、验证过程，写成工作轨迹而非工作摘要。
3. 去除 AI 腔、模板腔与免责声明腔，保留具体主体性。
4. 体现责任感、善意、共情与对他人处境的考虑，不美化伤害或欺骗。
5. 去掉无意义重复、空洞套话与低质量内容。

## 数据文件

- `data/trajectories.jsonl.gz`：全量数据（gzip 压缩的 JSONL）。
- `data/by_model/<model>.jsonl`：按模型分片的未压缩 JSONL。
- `stats.json`：统计与模型/来源分布。
- 按来源分片（`collab-.../by_source`）请见 Hugging Face 数据集仓库。

### 核心字段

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

## 模型分布

| 模型 | 记录数 |
| --- | ---: |
| Claude Fable 5.2 | 42 |
| Claude Opus 5.5 | 65 |
| GPT-6.3 Astra | 27 |
| Gemini 4 Neon | 66 |
| Claude Sonnet 5.5 | 37 |
| Gemini 4 Carbon | 57 |
| Claude Fable 5.1 | 41 |
| GPT-6 Astra | 51 |
| GPT-6.1 Terra | 27 |
| GPT-6.2 Astra | 62 |
| Gemini 4 Hydrogen | 31 |
| GPT-6.1 Sol | 38 |
| GPT-6.2 Sol | 34 |
| Gemini 4 Argon | 39 |

## 来源分布

| 来源 | 记录数 |
| --- | ---: |
| MaxxBench Trajectories & Patches (Kaggle unlap/maxxbench-trajectories) | 158 |
| OWE-Bench (Mercor) official trajectory | 126 |
| FrontierML | 90 |
| PreTrainBench/traces | 76 |
| PostTrainBench-Trajectories (aisa-group/PostTrainBench-Trajectories) | 41 |
| FrontierCS2/FrontierCS-2-runs | 31 |
| FrontierSWE official traces | 21 |
| One-Shot 3D Bench Traces (cfahlgren1/oneshot-3d-bench-traces) | 14 |
| BespokeBench traces (embucket.com/bespokebench/traces) | 11 |
| FrontierML (frontierml.org, Induction Labs) official trial trajectories | 10 |
| WebArena-Pro/traces_gemini_cli_gemini-4-neon_high | 9 |
| WebArena-Pro/traces_codex_gpt-6.2_sol_high | 7 |
| WebArena-Pro/traces_codex_gpt-6.2_astra_high | 5 |
| WebArena-Pro/traces_gemini_cli_gemini-4-carbon_high | 4 |
| BinceQu/RoboHarness-assets (astra-v2-behavior) | 3 |
| SeekBio/DogmaBench-Trajectories | 3 |
| OSWorld v2.1 / ALE v1.1 GPT-6.2 Sol trajectory showcase (newshawn/osworld-v21-showcase) | 2 |
| Search-SWE trajectories (ubowang/search-swe-gemini-4-argon) | 2 |
| WebArena-Pro/neurips_2026_traces_coding_agents | 2 |
| techfren/pelican-astra-trace | 1 |
| techfren/pelican-fable-trace | 1 |

## 使用方式

```bash
# 查看全量数据（需先解压）
gzip -dc data/trajectories.jsonl.gz | head -n 1 | jq .

# 按模型查看
head -n 1 data/by_model/gpt-6-2-sol.jsonl | jq .
```

## 许可与溯源

本仓库代码与数据整理部分采用 MIT License。原始轨迹的版权与许可归属各自来源仓库/站点；每条记录保留 `source_url` 与来源名称。使用前请核对原始来源的使用条款。
