---
name: multimodal-data-engineering
description: >
  Multimodal training data engineering: image-text pairs, video-audio captions,
  interleaved document processing, multimodal SFT/RLHF datasets, quality control
  for vision-language models, OCR grounding data, and cross-modal alignment pipelines.
  Use when building training datasets for multimodal LLMs, creating image-text QA pairs,
  constructing visual instruction-tuning data, or designing cross-modal data pipelines.
version: 1.0.0
author: borghei
category: multimodal-ai
tags: [multimodal, vision-language, image-text, video, audio, sft, rlhf, data-engineering, cross-modal]
---

# Multimodal Data Engineering

Build high-quality multimodal training data for vision-language models using a structured factory pipeline.

## Core Pipeline (7 Stages)

Every multimodal SFT dataset goes through these stages. Do not skip stages.

```
Seed → Collect & Align → Synthesize → Judge → Preference → Split → Validate
```

### Stage 1: Seed Collection

Collect raw multimodal material from domain sources. Seeds include both media and text.

```python
{
    "seed_id": "domain_source_idx",
    "modality": "image | video | audio | document | interleaved",
    "task_type": "caption | vqa | grounding | ocr | reasoning | comparison",
    "source": "web_crawl | internal_db | synthetic_render | screenshot",
    "media_path": "s3://bucket/path/to/file",
    "media_metadata": {
        "width": 1024, "height": 768,
        "format": "png", "duration_sec": null,
        "fps": null, "sample_rate": null
    },
    "text_context": "",
    "language": "zh | en | mixed",
    "difficulty": "easy | medium | hard",
    "domain": "medical | industrial | financial_chart | general"
}
```

**Rules:**
- Every seed must have a unique `seed_id`, `modality`, and `task_type`
- Seeds should cover all target modalities and task types evenly
- Include difficulty labels
- Verify media files are accessible before synthesis

### Stage 2: Collect & Align (Cross-Modal Alignment)

Align media with text annotations. This stage handles the unique challenge of multimodal data.

```python
{
    "alignment_id": "align_001",
    "seed_id": "seed_119",
    "media_segments": [
        {"start": 0.0, "end": 2.5, "region": "bbox:[100,200,400,500]", "type": "spatial"},
        {"start": 2.5, "end": 5.0, "region": "full", "type": "temporal"}
    ],
    "text_annotations": [
        {"text": "A red circuit board with visible solder joints", "type": "caption", "lang": "en"},
        {"text": "紅色電路板，可見焊點", "type": "caption", "lang": "zh"}
    ],
    "alignment_confidence": 0.92
}
```

**Alignment checks:**
- Image-text: verify caption describes visible content
- Video-text: verify temporal alignment (timestamp accuracy)
- Document-text: verify OCR + layout grounding
- Audio-text: verify transcription alignment

### Stage 3: Synthesis (Multimodal Instruction Generation)

Expand aligned seeds into multimodal instruction-output pairs.

```python
{
    "sample_id": "mm_sft_L1_000001",
    "seed_id": "seed_119",
    "modality": "image",
    "instruction": "Based on the image, identify the component and assess its condition.",
    "media_references": [
        {"type": "image", "path": "s3://bucket/images/circuit_001.png", "placeholder": "<image_1>"}
    ],
    "input": "<image_1>",
    "output": "## Component Identification\nThe image shows a printed circuit board (PCB) with...\n\n## Condition Assessment\n...\n\n## Recommendation\n...",
    "task_type": "vqa_reasoning",
    "domain": "industrial",
    "layer": "L1",
    "teacher_model": "multimodal_template_v1",
    "judge_model": null,
    "judge_score": null,
    "status": "pending",
    "estimated_tokens": 380
}
```

**ALWAYS also generate a rejected variant:**
```python
{
    # same instruction and media,
    "output": "It's a circuit board. Looks fine.",
    "teacher_model": "weak_baseline_v1",
    "judge_score": 0.15,
    "status": "rejected"
}
```

### Stage 4: Judge (Multimodal Quality Control)

Score each candidate on a multimodal-specific rubric. Each criterion = 0.2 points, total = 1.0.

```python
def judge_multimodal_candidate(item: dict) -> tuple[float, list[str]]:
    score = 0.0
    reasons = []

    # 1. Media-reference consistency
    if media_referenced_in_output(item["output"], item["media_references"]):
        score += 0.2
    else:
        reasons.append("output_does_not_reference_media")

    # 2. Spatial/grounding accuracy
    if has_spatial_grounding(item["output"]) or item["task_type"] not in ["grounding", "ocr"]:
        score += 0.2
    else:
        reasons.append("missing_spatial_grounding")

    # 3. Structured answer format
    if has_structured_sections(item["output"]):
        score += 0.2
    else:
        reasons.append("missing_structure")

    # 4. Sufficient detail (token count)
    if estimated_tokens(item["output"]) >= 100:
        score += 0.2
    else:
        reasons.append("output_too_short")

    # 5. Cross-modal reasoning depth
    if has_cross_modal_reasoning(item["output"]):
        score += 0.2
    else:
        reasons.append("shallow_reasoning_no_visual_evidence")

    return round(score, 3), reasons

# Threshold: score >= 0.8 → accepted, else rejected
```

**Additional multimodal-specific checks:**
- OCR samples: verify extracted text matches actual text in image
- Grounding samples: verify bounding box coordinates are within image bounds
- Video samples: verify temporal references match actual timestamps
- No hallucinated visual details not present in the media

### Stage 5: Preference Pairs

Pair each accepted answer with its rejected counterpart for multimodal DPO/RLHF.

```python
{
    "sample_id": "mm_pref_000001",
    "instruction": "...",
    "media_references": [...],
    "chosen": "accepted output (detailed, grounded, structured)",
    "rejected": "rejected output (vague, ungrounded, unstructured)",
    "task_type": "vqa_reasoning",
    "domain": "industrial",
    "preference_source": "template_teacher"
}
```

**Risk/refusal samples for multimodal safety:**
- Blurry/unreadable images → model should state inability and suggest better capture
- Manipulated/deepfake images → model should flag as potentially altered
- Out-of-scope media (e.g., medical image in industrial domain) → redirect
- At least 5-10 refusal samples per domain

### Stage 6: Train/Val/Smoke Split

```python
VAL_PERCENT = 10
SMOKE_PER_TASK = 2

import hashlib

def deterministic_bucket(text: str, modulo: int = 100) -> int:
    h = hashlib.sha1(text.encode("utf-8")).hexdigest()
    return int(h[:8], 16) % modulo

# split = "val" if deterministic_bucket(instruction + output) < VAL_PERCENT else "train"
# Ensure each task_type has at least SMOKE_PER_TASK in smoke_test
```

### Stage 7: Downstream Validation

```python
def multimodal_downstream_validation(preference_pairs, sample_size=30):
    # 1. Random sample from preference pairs
    # 2. Check 5 rubric criteria on chosen vs rejected
    # 3. Calculate chosen_win_rate (target > 0.85)
    # 4. Check media-reference consistency (no broken paths)
    # 5. Check grounding accuracy (bounding boxes within bounds)
    # 6. Check no data leaks (real faces, license plates, signatures)
    # 7. Generate report in JSON + Markdown
```

## Task Type Reference

| Task Type | Input | Output | Key Quality Check |
|-----------|-------|--------|-------------------|
| Caption | Image/Video | Text description | Covers main objects, actions, scene |
| VQA (factual) | Image + Question | Short answer | Answer is factually grounded in image |
| VQA (reasoning) | Image + Question | Detailed reasoning chain | Evidence → Inference → Conclusion |
| Grounding | Image + Text query | Bounding box + label | Box coordinates within image bounds |
| OCR | Document image | Extracted text + layout | Text matches image, layout preserved |
| Comparison | 2+ images | Similarities/differences | References both images explicitly |
| Interleaved | Multi-image + text | Integrated response | Correctly references each image |
| Video QA | Video + Question | Temporal answer | Timestamps align with video content |

## Modality-Specific Pipeline Utilities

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

def validate_bbox(bbox: list[float], width: int, height: int) -> bool:
    x1, y1, x2, y2 = bbox
    return 0 <= x1 < x2 <= width and 0 <= y1 < y2 <= height

def validate_timestamp(ts: float, duration: float) -> bool:
    return 0 <= ts <= duration

def media_referenced_in_output(output: str, media_refs: list[dict]) -> bool:
    if not media_refs:
        return True
    for ref in media_refs:
        placeholder = ref.get("placeholder", "<image_1>")
        if placeholder in output:
            return True
    return len(media_refs) == 0

def has_spatial_grounding(output: str) -> bool:
    return bool(re.search(r"\[\d+,\s*\d+,\s*\d+,\s*\d+\]", output))

def has_structured_sections(output: str) -> bool:
    return bool(re.search(r"^#{1,3}\s+", output, re.MULTILINE))

def has_cross_modal_reasoning(output: str) -> bool:
    visual_keywords = ["shown", "visible", "appears", "depicted", "indicated",
                       "顯示", "可見", "出現", "標示", "圖中"]
    return any(kw in output.lower() for kw in visual_keywords)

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
data/{project_name}_multimodal_sft/
├── raw/
│   ├── images/
│   ├── videos/
│   ├── documents/
│   └── metadata.jsonl
├── processed/
│   ├── seeds.jsonl
│   ├── alignments.jsonl
│   ├── multimodal_sft.jsonl                  # accepted
│   ├── synthetic_candidates_rejected.jsonl   # rejected
│   ├── preference_pairs.jsonl                # chosen vs rejected
│   ├── risk_refusal_sft.jsonl                # safety samples
│   └── qa_review.jsonl                       # judge scores
├── training/
│   ├── final_sft_dataset.jsonl               # all records
│   ├── train.jsonl                           # 90%
│   ├── val.jsonl                             # 10%
│   ├── smoke_test.jsonl                      # per task_type
│   └── training_manifest.json                # metadata
└── reports/
    ├── downstream_validation.json
    └── downstream_validation.md
```

## Manifest Format

```python
{
    "num_records": 200,
    "num_train": 180,
    "num_val": 20,
    "num_smoke": 16,
    "modality_distribution": {"image": 120, "video": 50, "document": 30},
    "task_type_distribution": {"caption": 40, "vqa_reasoning": 60, "grounding": 50, ...},
    "layer_distribution": {"L1": 80, "L2": 110, "risk_refusal": 10},
    "media_stats": {
        "total_media_files": 200,
        "formats": {"png": 120, "mp4": 50, "pdf": 30},
        "avg_resolution": "1024x768"
    },
    "estimated_tokens_total": 76000,
    "generated_at": "2026-05-06T...",
    "version": "1.0"
}
```

## Multimodal Tool-Use Trajectory Format

For training tool-calling with visual grounding:

```python
[
    {"event_type": "user", "turn_idx": 1, "content": "What's wrong with this equipment?",
     "media": [{"type": "image", "placeholder": "<image_1>"}]},
    {"event_type": "assistant-plan", "turn_idx": 1,
     "content": "I need to analyze the equipment image for anomalies."},
    {"event_type": "tool_call", "turn_idx": 1, "tool_name": "analyze_image",
     "arguments": {"image_ref": "<image_1>", "analysis_type": "anomaly_detection"}},
    {"event_type": "tool_result", "turn_idx": 1, "tool_name": "analyze_image",
     "content": "anomalies: [{\"bbox\": [120,300,280,450], \"label\": \"corrosion\", \"confidence\": 0.91}]"},
    {"event_type": "assistant_final", "turn_idx": 1,
     "content": "I detected corrosion at [120,300,280,450] on the equipment. This indicates..."}
]
```

## Critical Rules

1. **No real faces or PII** - Blur/detect faces, license plates, signatures before inclusion
2. **Verify media accessibility** - All media paths must be reachable at training time
3. **Validate bounding boxes** - All coordinates must be within image/video bounds
4. **No hallucinated visual details** - Output must only describe what's actually in the media
5. **Always generate rejected variants** - Needed for preference training
6. **Always include risk/refusal samples** - Safety boundary training for visual inputs
7. **Deterministic splits** - Use SHA1 bucketing, not random, for reproducibility
8. **Always output manifest** - Track what was generated, modality distribution, and when
9. **Validate before deploy** - Run downstream validation, check win rate > 0.85
10. **Cross-modal consistency** - Text must faithfully represent visual/audio content

## Integration Points

- **LLM Data Factory** (`llm-data-factory`): Text-only SFT stages reuse the same pipeline utilities
- **Data Scientist** (`data-scientist`): Multimodal model evaluation metrics and experiment tracking
- **Energy Expert** (`energy-expert`): Domain-specific multimodal data (equipment images, sensor dashboards)
- **Construction Expert** (`construction-expert`): BIM model screenshots, site photos, blueprint OCR

## Scope & Limitations

**In scope:** Multimodal training data pipeline (seed → judge → preference → split), image-text pairs, video-text alignment, OCR grounding, visual instruction tuning, cross-modal quality control, and multimodal preference data.

**Out of scope:** Model training itself, inference optimization, real-time media processing pipelines, and 3D/point-cloud data processing.

**Limitations:** The pipeline handles 2D images, video, and documents. 3D point clouds, LiDAR, and depth data require specialized tooling not covered here. Audio-only pipelines (speech recognition, speaker diarization) are partially covered but may need domain-specific extensions.
