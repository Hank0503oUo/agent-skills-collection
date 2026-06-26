---
name: gemma-keras-lora
description: "Official Google Keras 3 + JAX LoRA/QLoRA fine-tuning for Gemma LLM. Covers LoRA rank selection, int8 quantization (QLoRA), memory optimization with SGD, and chat template formatting for Gemma instruction-tuned models."
triggers:
  - keras
  - keras-hub
  - keras_hub
  - keras lora
  - keras qlora
  - gemma keras
  - gemma fine-tuning
  - jax gemma
---

# Gemma LoRA/QLoRA Fine-Tuning with KerasHub (Official Google Tutorial)

Source: https://keras.io/examples/nlp/gemma_lora_fine_tuning/
Authors: Hongyu Chiu, Abheesht Sharma, Matthew Watson

## Overview

Parameter-efficient fine-tuning of Gemma LLM using LoRA and QLoRA via KerasHub + Keras 3 (JAX backend).

## Setup

```python
!pip install -q git+https://github.com/keras-team/keras.git git+https://github.com/keras-team/keras-hub.git

import gc
import os

os.environ["KERAS_BACKEND"] = "jax"
os.environ["TF_CPP_MIN_LOG_LEVEL"] = "3"

import keras
import keras_hub
import tensorflow as tf
import tensorflow_datasets as tfds

keras.config.set_dtype_policy("bfloat16")
```

## Key Architecture

- **Framework**: Keras 3 with JAX backend
- **Model class**: `keras_hub.models.GemmaCausalLM`
- **Preprocessor**: `keras_hub.models.GemmaCausalLMPreprocessor`
- **Precision**: bfloat16 (reduces memory + training time)
- **Backend support**: JAX, TensorFlow, PyTorch (all Keras 3 backends)

## LoRA

### What LoRA Does

Freezes pretrained weights `W0` and injects trainable low-rank decomposition matrices `A` and `B`:

```
output = W0·x + b0 + B·A·x
```

Where A is (n × rank) and B is (rank × n). Rank 1-4 proven effective.

### Memory Savings

| Component | Full Fine-tune | LoRA |
|-----------|---------------|------|
| Model weights | Same | Same (frozen) |
| Forward pass | Same | Same |
| Backward pass (gradients) | All params | Only LoRA params |
| Optimizer state (Adam) | All params | Only LoRA params |

Dense layer example (n=768, rank=4):
- Full: 768 × 768 = 589,824 trainable params
- LoRA: 768 × 4 + 4 × 768 = 6,144 trainable params (**96x reduction**)

### Enable LoRA

```python
preprocessor = keras_hub.models.GemmaCausalLMPreprocessor.from_preset(
    "gemma_1.1_instruct_2b_en", sequence_length=256
)
gemma_lm = keras_hub.models.GemmaCausalLM.from_preset(
    "gemma_1.1_instruct_2b_en", preprocessor=preprocessor
)

# One-line LoRA enable
gemma_lm.backbone.enable_lora(rank=4)
gemma_lm.summary()
# Result: 2.5B total → 1.3M trainable (2.60 MB)
```

### Training with LoRA

```python
optimizer = keras.optimizers.SGD(learning_rate=1e-4)
gemma_lm.compile(
    loss=keras.losses.SparseCategoricalCrossentropy(from_logits=True),
    optimizer=optimizer,
    weighted_metrics=[keras.metrics.SparseCategoricalAccuracy()],
)
gemma_lm.fit(train_ds, epochs=1)
```

**Tip**: SGD instead of AdamW to save memory (no momentum/variance states).

## QLoRA (Quantized LoRA)

### What QLoRA Adds

Quantizes model weights from float32 → int8 for even more memory savings.

### Limitations vs Original QLoRA Paper

- No 4-bit NormalFloat format (no backend support)
- No double quantization
- No paged optimizers

### Enable QLoRA

```python
preprocessor = keras_hub.models.GemmaCausalLMPreprocessor.from_preset(
    "gemma_1.1_instruct_2b_en", sequence_length=256
)
gemma_lm = keras_hub.models.GemmaCausalLM.from_preset(
    "gemma_1.1_instruct_2b_en", preprocessor=preprocessor
)

# Quantize then LoRA (two steps)
gemma_lm.quantize("int8")
gemma_lm.backbone.enable_lora(rank=4)
gemma_lm.summary()
# Result: 2.5B total (2.34 GB quantized) → 1.3M trainable (2.60 MB)
```

### Memory Comparison

| Method | Total Params Size | Trainable |
|--------|------------------|-----------|
| Full fine-tune | 4.67 GB (float16) | 2.5B |
| LoRA (rank=4) | 4.67 GB (float16) | 1.3M |
| QLoRA (rank=4, int8) | **2.34 GB** (int8) | 1.3M |

## Chat Template (Gemma Instruction Format)

```python
template = (
    "<start_of_turn>user\n"
    "Translate French into English:\n"
    "{inputs}"
    "<end_of_turn>\n"
    "<start_of_turn>model\n"
    "Translation:\n"
)
```

Gemma 3+ uses `<start_of_turn>user`, `<start_of_turn>model`, `<end_of_turn>`.
Gemma 4 uses `<|turn>user\n`, `<|turn>model\n` (check specific model docs).

## Inference

```python
prompt = template.format(inputs="Bonjour, je m'appelle Morgane.")
outputs = gemma_lm.generate(prompt, max_length=256)
print(outputs.replace(prompt, ""))
```

## Dataset Formatting

Format data as instruction-tuned text before training:

```python
train_ds = train_ds.map(
    lambda x: tf.strings.join([
        "<start_of_turn>user\n",
        "Translate French into English:\n",
        x["src"],
        "<end_of_turn>\n",
        "<start_of_turn>model\n",
        "Translation:\n",
        x["dst"],
        "<end_of_turn>",
    ])
)
```

## Tips for Better Results

1. **Increase dataset size** - more data > more epochs
2. **More training steps** - but watch for overfitting
3. **Higher LoRA rank** - rank 8-32 for complex tasks
4. **Tune hyperparameters** - learning_rate, weight_decay
5. **Use SGD for memory-constrained setups** - AdamW uses 2-3x more memory

## Key Differences: KerasHub vs Unsloth/PyTorch

| Aspect | KerasHub | Unsloth/TRL |
|--------|----------|-------------|
| Backend | JAX (or TF/PyTorch) | PyTorch |
| LoRA API | `backbone.enable_lora(rank=4)` | `FastModel.get_peft_model()` |
| QLoRA | `model.quantize("int8")` | `load_in_4bit=True` |
| Training | `model.fit()` | `SFTTrainer.train()` |
| Response masking | Manual | `train_on_responses_only()` |
| Batch training | `model.fit(dataset)` | SFTTrainer handles it |

## When to Use This vs Unsloth

- **Use KerasHub** when: JAX ecosystem, TPU, or need Keras 3 multi-backend
- **Use Unsloth** when: PyTorch ecosystem, SFTTrainer features, response-only masking, HuggingFace integration
- **Your router task**: Unsloth is better (response-only masking, SFTTrainer, HF integration)
- **Future report generation**: KerasHub could work if you want JAX/TPU speed
