> **English** | [简体中文](../../zh/essays/002-why-ai-hallucinates.md) · [Back to Home](../../README.md)

# Why Does AI Confidently Hallucinate? — The Probabilistic Anatomy of LLM Fabrication

> Companion Essay · Season 1, Episode 02 (`S1-02`)

## Introduction: There Is No Fact Database Inside an LLM

Ask an LLM for the magnum opus of an obscure researcher and it may calmly emit a spotless citation—title, journal volume, even page numbers—that is 100% fabricated. Contrary to popular intuition, this does not happen because of a corrupted backend SQL lookup: **large language models contain no database and no ground-truth verification table.** Hallucination is a structural shadow cast by five interlocking mathematical gears.

---

## Gears 1 & 2: Flat Distributions, Stochastic Sampling & Temperature

For high-frequency facts ("Where was Einstein born?"), Softmax concentrates probability sharply on a single peak (`Ulm: 96%`). On rare queries, probability flattens across thousands of candidates (`3%–4%` each).

Why not always pick the #1 token (**Greedy Decoding**)? As Holtzman et al. (2020) demonstrated, greedy decoding rapidly collapses into repetitive loops. Inference engines must sample stochastically, governed by **Temperature**—making creativity and fabrication two readings on the exact same mathematical dial. Even after Top-K / Top-P truncation removes absurd tails, a residual 2% error token will inevitably be sampled over long outputs.

---

## Gear 3: Autoregressive Snowballing & Self-Attention Rationalization

Autoregressive models have no backspace key: any erroneous token immediately becomes immutable context for every subsequent step. Even at 99% per-token accuracy, the probability of an error-free 200-token run decays exponentially:

$$P_{\text{error-free}} = 0.99^{200} \approx 13.4\%$$

Worse, **Self-Attention** locks onto the fabricated book title to preserve local coherence, inventing matching dates, journals, and summaries to keep the narrative seamless (Zhang et al., 2023). The network directly optimizes **linguistic fluency** along the X-axis while possessing zero native ground-truth sensor on the orthogonal Y-axis.

---

## Gear 4: Extreme Lossy Compression & High-Dimensional Interpolation

Compressing tens of terabytes of human text into a few hundred gigabytes of floating-point weights enforces hundred-fold **lossy compression**—preserving macroscopic laws while blurring arbitrary low-frequency details, much like a heavily compressed JPEG preserves a building's silhouette while smudging its street number.

When queried on unseen inputs, the model performs **geometric interpolation** across its semantic manifold:
- Interpolation landing on general laws is praised as **generalization and intelligence**;
- Interpolation landing on un-deducible arbitrary facts manifests as **hallucination** (Kalai & Vempala, 2024).

Stripping away geometric interpolation would instantly reduce the model to a rigid search index.

---

## Gear 5: Forced Continuation & Engineering Crutches

Trained relentlessly to predict the next token without an independent biological metacognitive monitor, LLMs feel no internal hesitation. Modern engineering therefore anchors the probabilistic core with deterministic scaffolds: **RAG (Retrieval-Augmented Generation)**, **External Tool Execution** (search & code interpreters), and **Step-by-Step Verification**.

> Next Essay: [How Are Hundreds of Billions of Parameters Tuned?](003-how-parameters-train.md)
