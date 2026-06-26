---
name: data-flywheel
description: >
  Data flywheel engineering: online feedback collection, event classification,
  knowledge update loops, version management, experiment tracking, and DataOps team
  organization. Based on Chapters 23-26 of "大模型數據工程". Use when designing
  feedback loops, building data versioning systems, or setting up data operations.
version: 1.0.0
author: energy-team
category: data-engineering
tags: [dataops, flywheel, feedback-loop, versioning, experiment-tracking, observability]
---

# Data Flywheel & Operations

Build a self-improving data system that gets better with use.

## Core Principle

**Deployment is not the end — it's the starting point of the data flywheel.**

Without a feedback loop, even a good system degrades over time:
- Knowledge drifts (regulations change, equipment replaced)
- User questions evolve (simple → complex → edge cases)
- System components change (new chunks, new indices, new models)

## The Flywheel Cycle

```
         ┌──────────────┐
         │  Deploy Model │
         └──────┬───────┘
                ↓
    ┌───────────────────────┐
    │  Collect Real Usage    │ ← queries, retrievals, answers, feedback
    └───────────┬───────────┘
                ↓
    ┌───────────────────────┐
    │  Classify & Triage     │ ← knowledge gap? retrieval miss? generation error?
    └───────────┬───────────┘
                ↓
    ┌───────────────────────┐
    │  Prioritize & Fix      │ ← by frequency × impact × cost
    └───────────┬───────────┘
                ↓
    ┌───────────────────────┐
    │  Validate & Reploy     │ ← regression test → canary → full rollout
    └───────────┬───────────┘
                ↓
    ┌───────────────────────┐
    │  Retrain / Update Data │ ← new samples → retrain → redeploy
    └───────────┴───────────┘
```

## Stage 1: Feedback Event Collection

### Event Model

```python
@dataclass
class FeedbackEvent:
    event_id: str
    timestamp: str
    event_type: str  # "explicit" | "implicit" | "system"

    # Query context
    user_query: str
    retrieved_chunks: list[str]
    generated_answer: str
    cited_sources: list[str]

    # Feedback
    thumbs_up: bool | None     # explicit
    user_followup: bool        # implicit: did user ask again?
    copy_action: bool          # implicit: did user copy the answer?
    dwell_time_seconds: float  # implicit: how long did they read?

    # System state
    model_version: str
    index_version: str
    retrieval_scores: list[float]
    latency_ms: float
```

### Feedback Types

| Type | Examples | Value | Collection Cost |
|---|---|---|---|
| Explicit | Thumbs up/down, corrections | Direct but sparse | Low |
| Implicit | Follow-up questions, re-search, dwell time | Abundant but noisy | Near-zero |
| System | Retrieval scores, latency, error rates | Objective, continuous | Zero (automatic) |
| Expert | Domain expert review, audit samples | Gold standard | High |

## Stage 2: Classification & Triage

### Error Taxonomy

```python
ERROR_CATEGORIES = {
    "knowledge_gap": {
        "description": "Information not in knowledge base",
        "fix": "Add new document or update existing",
        "priority": "high if frequent",
    },
    "retrieval_miss": {
        "description": "Correct info exists but wasn't retrieved",
        "fix": "Improve chunking or embedding",
        "priority": "high if recall drops",
    },
    "retrieval_noise": {
        "description": "Wrong chunks retrieved, diluting context",
        "fix": "Improve ranking/filtering",
        "priority": "medium",
    },
    "generation_hallucination": {
        "description": "Model generates info not in context",
        "fix": "Add faithfulness training samples",
        "priority": "critical",
    },
    "generation_style": {
        "description": "Correct but wrong tone/format",
        "fix": "Add style examples to SFT data",
        "priority": "low",
    },
    "safety_violation": {
        "description": "Model gives dangerous advice",
        "fix": "Add refusal samples + safety guardrails",
        "priority": "critical",
    },
    "stale_knowledge": {
        "description": "Info was correct but is now outdated",
        "fix": "Update document + version index",
        "priority": "high",
    },
}
```

### Priority Scoring

```python
def priority_score(event, error_type):
    frequency = count_similar_events(event, window_days=7)
    impact = estimate_business_impact(event)
    fix_cost = estimate_fix_cost(error_type)
    return frequency * impact / max(fix_cost, 0.1)
```

## Stage 3: Knowledge Update

### Update Process

```
New/Updated Document
    ↓
1. Parse & chunk (same pipeline as initial build)
    ↓
2. Diff detection: what changed since last version?
    ↓
3. Incremental index update (not full rebuild)
    ↓
4. Regression test: run affected queries, compare before/after
    ↓
5. If pass → deploy; if fail → rollback to previous version
```

### Versioning

```python
{
    "knowledge_version": "2026-05-06-v3",
    "parent_version": "2026-04-15-v2",
    "changes": [
        {"action": "add", "document": "NTU_HVAC_code_2026.pdf", "chunks_added": 45},
        {"action": "update", "document": "EEWH_regulation.pdf", "chunks_updated": 12},
        {"action": "remove", "document": "deprecated_procurement_spec.pdf", "chunks_removed": 8},
    ],
    "regression_test": {
        "queries_tested": 50,
        "recall_before": 0.82,
        "recall_after": 0.87,
        "regressions": 0,
    },
    "deployed_at": "2026-05-06T10:30:00Z",
}
```

## Stage 4: Model Retraining Loop

### When to Retrain

| Trigger | Frequency | Action |
|---|---|---|
| New feedback samples > 50 | Weekly | Incremental SFT update |
| New failure patterns detected | As needed | Add targeted samples |
| Knowledge base updated > 10% | Monthly | Full SFT + evaluation |
| Model performance degrades | Quarterly | Full retrain with new data |

### Data Flywheel for Training

```
Production feedback (1000 failed cases)
    ↓
Classify error types
    ↓
Generate targeted training samples for each error type
    ↓
Add to SFT factory → accepted/rejected/judged
    ↓
Retrain model with new + old data
    ↓
Evaluate on held-out set + production-like scenarios
    ↓
Deploy canary → monitor → full rollout
```

## Stage 5: Observability Dashboard

### Key Metrics

```python
DASHBOARD_METRICS = {
    # Retrieval health
    "retrieval_recall_7d": "Weekly recall on test queries",
    "retrieval_latency_p95": "Retrieval latency (p95)",
    "empty_result_rate": "% of queries with no results",

    # Generation health
    "faithfulness_score": "How often answer sticks to context",
    "hallucination_rate": "% of answers with fabricated info",
    "refusal_rate": "% of queries correctly refused",

    # User satisfaction
    "thumbs_up_rate": "Explicit positive feedback rate",
    "followup_rate": "% of queries followed by another question",
    "expert_audit_score": "Expert review pass rate",

    # Data pipeline health
    "knowledge_freshness_days": "Days since last knowledge update",
    "pending_feedback_count": "Unprocessed feedback events",
    "index_coverage_ratio": "Indexed chunks / total documents",
}
```

### Alerting Rules

- Recall drops > 5% in 7 days → investigate retrieval
- Hallucination rate > 2% → add faithfulness training data
- Knowledge freshness > 30 days → schedule update cycle
- Pending feedback > 100 → triage session needed

## Data Versioning & Experiment Tracking

### Version Control for Data

```
data/
├── v1.0/ (2026-03-01) — initial dataset
│   ├── train.jsonl (130 samples)
│   └── manifest.json
├── v1.1/ (2026-03-15) — + feedback samples
│   ├── train.jsonl (180 samples)
│   ├── diff_from_v1.0.json
│   └── manifest.json
└── v2.0/ (2026-05-06) — major update
    ├── train.jsonl (350 samples)
    ├── diff_from_v1.1.json
    └── manifest.json
```

### Experiment Tracking

```python
{
    "experiment_id": "exp_2026_05_06_cot_v2",
    "base_model": "gemma-4-e2b-it",
    "training_data_version": "v2.0",
    "training_params": {
        "epochs": 3,
        "learning_rate": 2e-4,
        "batch_size": 4,
        "lora_rank": 16,
    },
    "eval_results": {
        "smoke_test_pass": true,
        "val_loss": 0.42,
        "downstream_win_rate": 0.88,
    },
    "deploy_status": "canary",
    "canary_metrics": {
        "user_satisfaction_delta": "+3.2%",
        "latency_delta": "+50ms",
        "error_rate_delta": "-1.5%",
    }
}
```

## Team Organization (DataOps)

### Roles

| Role | Responsibility | Cadence |
|---|---|---|
| Data Engineer | Pipeline maintenance, chunking, indexing | Daily |
| Domain Expert | Content review, answer validation | Weekly |
| ML Engineer | Model training, evaluation, deployment | Per cycle |
| Product Owner | Priority setting, user feedback triage | Bi-weekly |

### Weekly Rhythm

- **Monday:** Review last week's feedback dashboard, triage top failures
- **Tuesday-Wednesday:** Fix high-priority issues (data + model)
- **Thursday:** Regression test + evaluation
- **Friday:** Deploy updates + plan next week

## Integration with Energy SFT Factory

```python
# In energy_sft_factory.py, add feedback loop stage:
def ingest_production_feedback(feedback_events: list[dict]) -> dict:
    """
    Stage 8: Feedback ingestion
    - Load feedback events from production logs
    - Classify error type per event
    - Generate new training samples for failure cases
    - Add to seed pool for next factory run
    """
    new_seeds = []
    for event in feedback_events:
        error_type = classify_error(event)
        if error_type in ("knowledge_gap", "hallucination", "safety_violation"):
            new_seeds.append(feedback_to_seed(event, error_type))
    return {
        "events_processed": len(feedback_events),
        "new_seeds": len(new_seeds),
        "error_distribution": Counter(s["error_type"] for s in new_seeds),
    }
```
