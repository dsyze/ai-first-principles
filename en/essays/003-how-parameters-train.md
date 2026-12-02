> **English** | [简体中文](../../zh/essays/003-how-parameters-train.md) · [Back to Home](../../README.md)

# How Are Hundreds of Billions of Parameters Tuned? — Gradient Descent, Pre-training & RLHF

> Companion Essay · Season 1, Episode 03 (`S1-03`)

## Introduction: From Random Dials to Emergent Order

Imagine an LLM as a colossal control console covered in hundreds of billions of floating-point dials. At step 0, every dial is initialized to random noise; whatever you ask, the network emits gibberish. No human team could ever hand-tune ten thousand dials, let alone hundreds of billions. How do they tune themselves?

---

## Stage 1: Loss Function & the High-Dimensional Mountain Range

First, the system needs an objective ruler: **Cross-Entropy Loss** ($L = -\ln P$), measuring how poorly the model predicted the true next token. Treating all parameter settings as spatial coordinates and total loss as altitude turns training into navigating a dark, billion-dimensional mountain range in search of the lowest valley.

---

## Stage 2: Gradient Descent & Learning Rate

Without a god's-eye map of the landscape, **Gradient Descent** feels the steepest local downward slope ($-\nabla_\theta L$) and takes one step downhill. Step size is governed by the **Learning Rate**: too small stalls indefinitely; too large overshoots the valley and oscillates into divergence. Modern schedules combine warmup with smooth decay to stride rapidly down slopes and polish gently near the basin.

---

## Stage 3: Backpropagation & the Four-Step Loop

How can one pass assign exact left-or-right adjustments to hundreds of billions of dials simultaneously? Through **Backpropagation** (Rumelhart, Hinton & Williams, 1986), applying the calculus **Chain Rule** top-down so the final error cascades backward through every layer, computing every connection's exact partial derivative.

Training condenses into a crisp four-step cycle: **Forward Prediction → Compute Loss → Backpropagate Gradients → Nudge All Dials Slightly**. Repeated millions of times across tens of thousands of GPUs, linguistic order crystallizes out of chaos.

---

## Stage 4: Massive Pre-training & Next-Token Prediction

Consuming over 95% of total compute, **Pre-training** feeds tens of trillions of tokens—encyclopedias, books, scientific papers, and code—under a single self-supervised objective: **Next-Token Prediction**. Under extreme compression, rote memorization fails; predicting the next variable in code or conclusion in history forces the network to internalize underlying causal regularities. Yet the resulting **Base Model** is merely an untamed continuation engine, not an instruction-following assistant.

---

## Stage 5: Post-Training Alignment (SFT, RLHF, DPO & RLVR)

1. **Supervised Fine-Tuning (SFT)**: Tens of thousands of curated Q&A demonstrations reorient raw continuation into structured helpful responses.
2. **RLHF (Ouyang et al., 2022)**: For open-ended prompts with no single right answer, humans rank candidate responses to train a **Reward Model**, which then steers policy updates toward helpfulness, honesty, and safety.
3. **Modern Frontier**: **DPO (Rafailov et al., 2023)** optimizes directly on preference pairs without a separate reward model, while **RLVR (Reinforcement Learning with Verifiable Rewards)** uses objective math correctness and passing code tests as automated judges.

## Closing

No mysterious spark of soul enters the weights—only objective error measurement, chain-rule credit assignment, massive compute, and alignment. And once you grasp "massive pre-trained base + lightweight fine-tuning," Earth's 4-billion-year DNA blueprint suddenly looks strikingly familiar.

> Continue to Core Theses: [DNA as Earth's Pretrained Base Model](../theses/03-dna-as-pretrained-base-model.md) · [AI Training & Evolution as Homologous Negentropy](../theses/02-training-and-evolution-as-negentropy.md)
