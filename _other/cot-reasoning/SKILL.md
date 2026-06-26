---
name: cot-reasoning
description: >
  Chain-of-Thought reasoning data engineering: step-level verification, error classification,
  difficulty curriculum, process reward models, and reasoning trajectory construction.
  Based on Chapter 18 of "大模型數據工程". Use when building CoT training data,
  designing reasoning traces, or constructing step-level verification pipelines.
version: 1.0.0
author: energy-team
category: llm-training
tags: [cot, reasoning, chain-of-thought, process-reward, step-verification, curriculum]
---

# Chain-of-Thought Reasoning Data Engineering

Build training data that teaches models HOW to think, not just WHAT to answer.

## Core Principle

**Correct answer ≠ Correct reasoning.** A model that gets the right answer through
a broken reasoning chain is MORE dangerous than one that gets it wrong — because
you can't detect the failure until it catastrophically fails in production.

## Why Result-Only Supervision Fails

| Problem | Symptom | Root Cause |
|---|---|---|
| Shortcut learning | Model memorizes patterns, can't generalize | No process constraint |
| Hidden errors | Right answer, wrong reasoning | No step verification |
| Unstable deployment | Correct on benchmarks, fails in production | Process not trained |
| Misleading metrics | Accuracy goes up but reasoning degrades | Rewarding wrong behavior |

The key insight: **In long-chain tasks, every step is the foundation for the next.**
One early error corrupts everything downstream.

## Reasoning Trace Formats

### 1. Chain-of-Thought (CoT) — Linear Steps

```json
{
    "instruction": "Analyze this sensor anomaly",
    "input": "[24.3, 24.5, 24.2, 45.8, 24.3, 24.4]",
    "reasoning_trace": [
        {"step": 1, "action": "observe", "content": "Values mostly stable around 24.3-24.5"},
        {"step": 2, "action": "detect_outlier", "content": "Value 45.8 is ~9x the local median"},
        {"step": 3, "action": "classify", "content": "Single-point extreme deviation = spike pattern"},
        {"step": 4, "action": "evaluate_severity", "content": "Magnitude suggests sensor fault, not physical event"},
        {"step": 5, "action": "recommend", "content": "Check sensor wiring, verify with adjacent sensors"}
    ],
    "output": "Spike anomaly detected. Likely sensor fault at index 3.",
    "trace_verified": true,
    "each_step_correct": [true, true, true, true, true]
}
```

### 2. Scratchpad — Working Memory

```json
{
    "scratchpad": "
        Baseline: median=24.35, std=0.14
        Candidate outliers: [45.8]
        Z-score of 45.8: (45.8-24.35)/0.14 = 153.2 → extreme
        Pattern: single-point, rapid return → spike
        Physical plausibility: temp jump 24→45°C in 15min = impossible
        Conclusion: sensor fault
    "
}
```

### 3. Program-of-Thought (PoT) — Executable Reasoning

```python
# Model generates executable verification code
def verify_anomaly(values):
    import numpy as np
    arr = np.array(values)
    median = np.median(arr)
    mad = np.median(np.abs(arr - median))
    z_scores = 0.6745 * np.abs(arr - median) / max(mad, 0.001)
    outlier_idx = np.where(z_scores > 3.0)[0]
    pattern = "spike" if len(outlier_idx) <= 2 else "oscillation"
    return {"outliers": outlier_idx.tolist(), "pattern": pattern}

# Sandbox execution verifies the reasoning
assert verify_anomaly([24.3, 24.5, 24.2, 45.8, 24.3])["pattern"] == "spike"
```

## Step-Level Verification

Every reasoning step must be individually verifiable:

```python
def verify_trace(trace: list[dict]) -> dict:
    results = []
    for step in trace:
        check = {
            "step": step["step"],
            "logically_valid": check_logical_consistency(step, previous_steps=trace[:step["step"]-1]),
            "factually_correct": check_facts(step["content"]),
            "necessary": check_step_is_needed(step, trace),
            "sufficient": check_step_covers_requirement(step),
        }
        check["passed"] = all(check.values())
        results.append(check)
    return {
        "all_steps_passed": all(r["passed"] for r in results),
        "step_results": results,
        "failure_steps": [r["step"] for r in results if not r["passed"]],
    }
```

## Error Classification for Reasoning

| Error Type | Description | Example |
|---|---|---|
| Premise error | Wrong starting assumption | Assuming sensor is calibrated |
| Logic jump | Skipping necessary intermediate step | "Value high → broken" without checking range |
| Rule misuse | Applying wrong rule/formula | Using °F formula on °C data |
| State confusion | Losing track of variables | Forgetting which sensor is which |
| Hallucinated fact | Stating something not in evidence | "The sensor was installed in 2019" |
| Shortcut | Correct conclusion, insufficient reasoning | "Spike = broken" without magnitude check |

## Difficulty Curriculum

Organize training data by difficulty to enable curriculum learning:

```python
DIFFICULTY_LEVELS = {
    "easy": {
        "description": "Single-variable, single-step reasoning",
        "example": "Is 999°C a normal room temperature?",
        "steps_required": 1,
        "distractors": 0,
    },
    "medium": {
        "description": "Multi-variable, multi-step reasoning",
        "example": "AHU shows 24°C but room is 30°C — what's wrong?",
        "steps_required": 3,
        "distractors": 1,
    },
    "hard": {
        "description": "Cross-system diagnosis with conflicting signals",
        "example": "Chiller power up 20% but CHWS temp normal — diagnose",
        "steps_required": 5,
        "distractors": 2,
    },
    "expert": {
        "description": "Multi-system cascading failure analysis",
        "example": "Campus baseline shifted 5% after retrofit — verify effectiveness",
        "steps_required": 7,
        "distractors": 3,
    },
}
```

## Process Reward Model (PRM) Data

For training step-level reward models:

```python
{
    "problem": "Sensor reads 999°F — diagnose",
    "steps": [
        {"step": "Check if value is in physical range", "label": "+1"},
        {"step": "Compare with adjacent sensors", "label": "+1"},
        {"step": "999°F = 537°C, impossible for HVAC", "label": "+1"},
        {"step": "Just replace the sensor", "label": "-1"},  # too hasty, no diagnosis
        {"step": "Verify signal integrity, then recommend recalibration", "label": "+1"},
    ]
}
```

## Anti-Patterns (DO NOT)

1. ❌ Only reward final answer — model learns shortcuts
2. ❌ Accept all "correct" answers without checking process — hidden errors accumulate
3. ❌ Same difficulty for all samples — model plateaus
4. ❌ No error classification — can't diagnose what went wrong
5. ❌ Single reasoning format for all task types — different tasks need different traces

## Integration with SFT Factory

When building SFT data that includes reasoning:

```python
# In your synthesize_accepted() function
def synthesize_with_cot(seed):
    return {
        "instruction": seed["question"],
        "reasoning_trace": build_trace(seed),  # step-by-step
        "output": build_structured_answer(seed),
        "trace_verified": True,
        "difficulty": seed["difficulty"],
        "error_types_tested": [],  # no errors in accepted
    }

# In your synthesize_rejected() function
def synthesize_rejected_with_error(seed, error_type="logic_jump"):
    trace = build_trace_with_error(seed, error_type)
    return {
        "instruction": seed["question"],
        "reasoning_trace": trace,
        "output": build_answer_from_trace(trace),
        "trace_verified": False,
        "injected_error": error_type,
    }
```
