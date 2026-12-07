---
author: JZ
pubDatetime: 2026-12-07T19:30:00Z
modDatetime: 2026-12-07T19:30:00Z
title: AI/ML - How LoRA Fine-Tuning Works
tags:
  - aiml-llm
  - design-system
description: "A beginner-friendly walkthrough of Low-Rank Adaptation (LoRA): why full fine-tuning is expensive, how two small matrices replace a big weight update, rank and alpha, QLoRA, adapter merging, and multi-adapter serving."
---

## Table of contents

## The problem: you want a custom model, not a new data center

Imagine you just joined a team. Your manager says: "We have a 7-billion-parameter open model. Make it answer customer tickets in our style." The obvious answer is **fine-tuning**: keep training the model on your own examples.

Then you do the math for **full fine-tuning**:

```
7B parameters
x  2 bytes (bf16 weights)
x  ~8 total (weights + gradients + Adam's two moments + fp32 master copy)
-----------------------------------------------
~ 100+ GB of GPU memory, before activations
```

And every customer gets its own 14 GB copy of the weights. Ten customers, 140 GB of checkpoints. That is the problem **LoRA** (Low-Rank Adaptation, Hu et al., 2021) solves.

## The key observation: the change is simple

A linear layer in a transformer computes `y = W x`, where `W` is, say, a `4096 x 4096` matrix (about 16.7M numbers). Fine-tuning learns a change `ΔW`, so the new layer is:

```
y = (W + ΔW) x
```

The LoRA paper's bet: for adapting to a new task, `ΔW` does not need all 16.7M degrees of freedom. It has a low **intrinsic rank**: it can be written well as the product of two thin matrices.

```
         d x d                 d x r      r x d
      +---------+            +---+    +---------+
      |         |            |   |    |    A    |
      |   ΔW    |    ~=      | B | x  +---------+
      |         |            |   |
      +---------+            +---+

  d = 4096, r = 8
  full  ΔW : 4096 * 4096       = 16,777,216 params
  LoRA B,A : 4096 * 8 * 2      =     65,536 params   (~0.4%)
```

So the layer becomes:

```
y = W x + (alpha / r) * B (A x)
        ^                  ^
     frozen           trainable
```

## Walking one token through a LoRA layer

```
                 x (input, size d)
                 |
        +--------+---------+
        |                  |
        v                  v
  +-----------+      +-----------+
  |  W frozen |      |  A (r x d)|   down-project to r dims
  |  (d x d)  |      +-----------+
  +-----------+            |
        |                  v
        |            +-----------+
        |            |  B (d x r)|   up-project back to d dims
        |            +-----------+
        |                  |
        |             * alpha / r
        |                  |
        +------> (+) <-----+
                  |
                  v
                  y
```

Three details make training stable:

1. **Initialization.** `A` starts random (Kaiming/Gaussian), `B` starts as **all zeros**. So `B A = 0` at step 0, and the model starts *exactly* as the base model. Training only moves it away gradually.
2. **Scaling `alpha / r`.** `alpha` is a constant (often 16 or 32). Dividing by `r` means that when you change the rank, you don't have to re-tune the learning rate as much. (rsLoRA later suggested `alpha / sqrt(r)` for large ranks.)
3. **Only `A` and `B` get gradients.** The optimizer state (Adam keeps 2 extra numbers per parameter) is now stored only for 0.4% of the parameters. That is where most of the memory savings come from.

## Where do adapters go?

A transformer block has many linear layers. You choose which ones get LoRA via `target_modules`:

```
 Transformer block
 +-------------------------------------------+
 |  Attention:  q_proj  k_proj  v_proj  o_proj|  <- original paper: q, v
 |  MLP:        gate_proj up_proj down_proj   |  <- common today: all linear
 +-------------------------------------------+
```

The original paper found adapting `q` and `v` was enough for GPT-3. Later practice (e.g. the QLoRA paper) showed that putting LoRA on **all linear layers** usually closes most of the gap with full fine-tuning.

## A small code picture

Here is the core idea in about 15 lines of PyTorch:

```python
class LoRALinear(nn.Module):
    def __init__(self, base: nn.Linear, r=8, alpha=16, dropout=0.05):
        super().__init__()
        self.base = base
        self.base.weight.requires_grad_(False)          # freeze W
        self.A = nn.Parameter(torch.randn(r, base.in_features) * 0.01)
        self.B = nn.Parameter(torch.zeros(base.out_features, r))
        self.scale = alpha / r
        self.drop = nn.Dropout(dropout)

    def forward(self, x):
        return self.base(x) + self.drop(x) @ self.A.T @ self.B.T * self.scale
```

In practice you use Hugging Face [PEFT](https://github.com/huggingface/peft):

```python
from peft import LoraConfig, get_peft_model
config = LoraConfig(r=16, lora_alpha=32, lora_dropout=0.05,
                    target_modules=["q_proj", "k_proj", "v_proj", "o_proj"])
model = get_peft_model(base_model, config)
model.print_trainable_parameters()
# trainable params: ~0.2% of all params
```

The real implementation lives in [`peft/tuners/lora/layer.py`](https://github.com/huggingface/peft/blob/main/src/peft/tuners/lora/layer.py): look at `LoraLayer.update_layer` (creates `lora_A`, `lora_B`, sets `scaling`) and `Linear.forward` (adds the adapter output to the base output).

## The knobs, explained

| Knob | What it means | Typical value |
| --- | --- | --- |
| `r` | Rank of `B A`. Bigger = more capacity, more memory | 8 to 64 |
| `lora_alpha` | Scale of the update (`alpha / r`) | 1x to 2x of `r` |
| `target_modules` | Which linear layers get adapters | attention or all linear |
| `lora_dropout` | Dropout on the adapter input | 0.0 to 0.1 |
| learning rate | Higher than full fine-tune, since few params | 1e-4 to 3e-4 |

A rule of thumb: if the new task is "change style/format," small `r` works. If it is "learn a lot of new knowledge," LoRA struggles more and larger rank or full fine-tuning helps (see "LoRA Learns Less and Forgets Less," 2024).

## QLoRA: shrink the frozen part too

LoRA freezes `W`, but `W` still has to sit in GPU memory. **QLoRA** (Dettmers et al., 2023) stores the frozen `W` in **4-bit NF4** format, and dequantizes it on the fly to bf16 for each matmul. Gradients flow through the frozen 4-bit weights into the bf16 LoRA matrices.

```
memory for a 65B model
  full fine-tune (16-bit)  : > 780 GB
  QLoRA (4-bit base + LoRA): ~  48 GB  -> one large GPU
```

QLoRA also added *double quantization* (quantize the quantization constants) and *paged optimizers* (spill optimizer state to CPU memory during spikes).

## After training: merge or keep separate

Because the update is just a matrix, you have two deployment options:

```
Option 1: merge                      Option 2: keep adapters separate
 W' = W + (alpha/r) * B A             one base model in GPU memory
 -> zero extra latency                + many small adapters (tens of MB)
 -> one model per customer            -> pick adapter per request
```

Option 2 is how systems like [S-LoRA](https://arxiv.org/abs/2311.03285) and vLLM's multi-LoRA serving handle thousands of tenants: requests in the same batch share the base `W x`, and a custom kernel applies different `B A` per request.

## Common pitfalls

- **Forgetting to freeze** the base model: memory blows up, defeating the purpose.
- **Too high learning rate with high alpha**: the update scale is `lr * alpha / r`; adjust together.
- **Merging into a quantized base**: merge into the original fp16 weights, not into 4-bit weights, or you lose precision.
- **Expecting new facts**: LoRA is great at behavior and format; injecting large amounts of knowledge is harder.

## Summary

```
Full fine-tune : learn ΔW (d x d)   -> huge memory, huge checkpoints
LoRA           : learn B (d x r), A (r x d), keep W frozen
                 start at B=0, scale by alpha/r
QLoRA          : same, but W stored in 4-bit
Serving        : merge for speed, or hot-swap many small adapters
```

## References

- Hu et al., [LoRA: Low-Rank Adaptation of Large Language Models](https://arxiv.org/abs/2106.09685), 2021
- Dettmers et al., [QLoRA: Efficient Finetuning of Quantized LLMs](https://arxiv.org/abs/2305.14314), 2023
- Aghajanyan et al., [Intrinsic Dimensionality Explains the Effectiveness of Language Model Fine-Tuning](https://arxiv.org/abs/2012.13255), 2020
- Kalajdzievski, [A Rank Stabilization Scaling Factor for Fine-Tuning with LoRA (rsLoRA)](https://arxiv.org/abs/2312.03732), 2023
- Biderman et al., [LoRA Learns Less and Forgets Less](https://arxiv.org/abs/2405.09673), 2024
- Sheng et al., [S-LoRA: Serving Thousands of Concurrent LoRA Adapters](https://arxiv.org/abs/2311.03285), 2023
- Hugging Face [PEFT LoRA documentation](https://huggingface.co/docs/peft/main/en/conceptual_guides/lora) and [source](https://github.com/huggingface/peft/tree/main/src/peft/tuners/lora)
