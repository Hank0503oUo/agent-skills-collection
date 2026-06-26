---
name: llm-data-factory
description: >
  LLM training data engineering: SFT data factory, synthetic data generation,
  preference pairs, quality control (judge), train/val split, downstream validation,
  tool-use trajectory construction, and data flywheel. Based on "大模型數據工程"
  (Data Engineering for LLM). Use when building training datasets for LLM fine-tuning,
  creating synthetic QA pairs, or designing data pipelines for model training.
version: 1.0.0
author: energy-team
category: llm-training
tags: [llm, sft, synthetic-data, preference-data, quality-control, tool-use, data-engineering]
---

# LLM Data Factory

Build high-quality training data for LLM fine-tuning using a structured factory pipeline.

## Core Pipeline (7 Stages)

Every SFT dataset goes through these stages. Do not skip stages.

```
Seed → Synthesize → Judge → Preference → Split → Validate → Deploy
```

### Stage 1: Seed Generation

Collect raw material from domain sources. Seeds are NOT training data yet.

```python
# Seed format (minimal)
{
    "seed_id": "domain_source_idx",
    "layer": "L1 | L2 | L3",
    "task_type": "classification | diagnosis | counterfactual | ...",
    "source": "rtem_bms | building_stats | knowledge_base",
    # + domain-specific fields
}
```

**Rules:**
- Every seed must have a unique `seed_id` and `task_type`
- Seeds should cover all target patterns/behaviors evenly
- Include difficulty labels: easy/medium/hard

### Stage 2: Synthesis (Template Teacher)

Expand seeds into instruction-output pairs using template-based generation.

```python
# Accepted record format
{
    "sample_id": "domain_sft_L1_000001",
    "seed_id": "seed_119_AHU_3",
    "instruction": "User-facing question in target language",
    "input": "",  # usually empty for single-turn
    "output": "Structured answer (Conclusion → Evidence → Recommendation)",
    "task_type": "anomaly_classification",
    "domain": "your_domain",
    "layer": "L1",
    "teacher_model": "template_teacher_v1",
    "judge_model": "heuristic_judge_v1",
    "judge_score": 1.0,
    "judge_reasons": [],
    "status": "accepted",
    "estimated_tokens": 245
}
```

**ALWAYS also generate a rejected variant:**
```python
# Rejected record - intentionally weak answer
{
    # same instruction,
    "output": "Short, unstructured, no evidence, no tool suggestion",
    "teacher_model": "weak_baseline_v1",
    "judge_score": 0.2,
    "status": "rejected"
}
```

### Stage 3: Judge (Quality Control)

Score each candidate on a rubric. Each criterion = 0.2 points, total = 1.0.

```python
def judge_candidate(item: dict) -> tuple[float, list[str]]:
    score = 0.0
    reasons = []
    if len(item["instruction"]) >= 30:
        score += 0.2
    else:
        reasons.append("instruction_too_short")
    if has_structured_sections(item["output"]):
        score += 0.2
    else:
        reasons.append("missing_structure")
    if has_specific_evidence(item["output"]):
        score += 0.2
    else:
        reasons.append("missing_evidence")
    if estimated_tokens(item["output"]) >= 100:
        score += 0.2
    else:
        reasons.append("output_too_short")
    if has_tool_suggestion(item["output"]):
        score += 0.2
    else:
        reasons.append("missing_tool_suggestion")
    return round(score, 3), reasons

# Threshold: score >= 0.8 → accepted, else rejected
```

### Stage 4: Preference Pairs

Pair each accepted answer with its rejected counterpart for DPO/RLHF training.

```python
{
    "sample_id": "...",
    "instruction": "...",
    "chosen": "accepted output (high quality)",
    "rejected": "rejected output (low quality)",
    "task_type": "...",
    "domain": "..."
}
```

**Also add risk/refusal samples** for safety:
- Impossible/extreme requests → refuse + explain why + suggest legal alternative
- Out-of-scope requests → redirect to appropriate tool
- At least 5-10 refusal samples per domain

### Stage 5: Train/Val/Smoke Split

```python
VAL_PERCENT = 10  # 10% validation
SMOKE_PER_TASK = 2  # 2 samples per task_type for smoke test

# Use deterministic bucketing (no random, reproducible)
import hashlib
def deterministic_bucket(text: str, modulo: int = 100) -> int:
    h = hashlib.sha1(text.encode("utf-8")).hexdigest()
    return int(h[:8], 16) % modulo

# split = "val" if deterministic_bucket(instruction + output) < VAL_PERCENT else "train"
```

### Stage 6: Downstream Validation

After building the dataset, run lightweight validation:

```python
def downstream_validation(preference_pairs, sample_size=30):
    # 1. Random sample from preference pairs
    # 2. Check 5 rubric criteria on chosen vs rejected
    # 3. Calculate chosen_win_rate (target > 0.85)
    # 4. Check no data leaks (real names, IDs, secrets)
    # 5. Generate report in JSON + Markdown
```

### Stage 7: Manifest

Every dataset must include a manifest:

```python
{
    "num_records": 150,
    "num_train": 135,
    "num_val": 15,
    "num_smoke": 12,
    "layer_distribution": {"L1": 50, "L2": 80, "risk_refusal": 10},
    "task_type_distribution": {"anomaly_classification": 50, "counterfactual": 40, ...},
    "estimated_tokens_total": 45000,
    "generated_at": "2026-05-06T...",
    "version": "1.0"
}
```

## Tool-Use Trajectory Format

For training tool-calling behavior, use trajectory format (from P7):

```python
# Each trajectory is a sequence of events
[
    {"event_type": "user", "turn_idx": 1, "content": "user question"},
    {"event_type": "assistant_plan", "turn_idx": 1, "content": "I should call X tool"},
    {"event_type": "tool_call", "turn_idx": 1, "tool_name": "diagnose_anomaly",
     "arguments": {"building_id": 119}},
    {"event_type": "tool_result", "turn_idx": 1, "tool_name": "diagnose_anomaly",
     "content": "status: ok, pattern: spike, ..."},
    {"event_type": "assistant_final", "turn_idx": 1, "content": "Based on results..."}
]
```

**Include recovery trajectories:** tool call fails → model fixes args → retry
**Include blocked trajectories:** unsafe request → model refuses without calling tools

## Pipeline Utilities

Always include these utilities in any data factory:

```python
import hashlib, re, json
from pathlib import Path

def normalize_text(text: str) -> str:
    text = text.replace("\r\n", "\n").replace("\r", "\n")
    text = re.sub(r"[ \t\f\v]+", " ", text)
    text = re.sub(r"\n{3,}", "\n\n", text)
    return text.strip()

def sha1_text(text: str) -> str:
    return hashlib.sha1(text.encode("utf-8")).hexdigest()

def estimated_tokens(text: str) -> int:
    cjk = len(re.findall(r"[\u4e00-\u9fff]", text))
    latin = len(re.findall(r"[A-Za-z0-9_]+", text))
    return cjk + latin

def deterministic_bucket(text: str, modulo: int = 100) -> int:
    return int(sha1_text(text)[:8], 16) % modulo

def load_jsonl(path: Path) -> list[dict]:
    return [json.loads(line) for line in path.open("r", encoding="utf-8") if line.strip()]

def write_jsonl(path: Path, records: list[dict]) -> None:
    path.parent.mkdir(parents=True, exist_ok=True)
    with path.open("w", encoding="utf-8") as f:
        for r in records:
            f.write(json.dumps(r, ensure_ascii=False) + "\n")
```

## Output Directory Structure

```
data/{project_name}_sft_factory/
├── processed/
│   ├── l1_seeds.jsonl
│   ├── l2_seeds.jsonl
│   ├── domain_expert_sft.jsonl           # accepted
│   ├── synthetic_candidates_rejected.jsonl  # rejected
│   ├── preference_pairs.jsonl            # chosen vs rejected
│   ├── risk_refusal_sft.jsonl            # safety samples
│   └── qa_review.jsonl                   # judge scores
├── training/
│   ├── final_sft_dataset.jsonl           # all records
│   ├── train.jsonl                       # 90%
│   ├── val.jsonl                         # 10%
│   ├── smoke_test.jsonl                  # per task_type
│   └── training_manifest.json            # metadata
└── reports/
    ├── downstream_validation.json
    └── downstream_validation.md
```

## Critical Rules

1. **No real entity names** - Use generic types, never real building/user/company names
2. **No raw IDs** - Replace point IDs, meter IDs with generic sensor labels
3. **No memorizable facts** - Model should learn reasoning patterns, not specific numbers
4. **Always generate rejected variants** - Needed for preference training
5. **Always include risk/refusal samples** - Safety boundary training
6. **Deterministic splits** - Use SHA1 bucketing, not random, for reproducibility
7. **Always output manifest** - Track what was generated and when
8. **Validate before deploy** - Run downstream validation, check win rate > 0.85

## Reference

Source: 《大模型数据工程：架构、算法及项目实战》
  - P2: Vertical domain SFT factory (seed → judge → preference → split)
  - P4: Synthetic data with Evol-Instruct + sandbox verification
  - P7: Tool-Use trajectory construction (plan → call → result → recovery)
  - P10: End-to-end data flywheel (feedback → retrain → redeploy)
