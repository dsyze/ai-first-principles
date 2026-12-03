> **English** | [简体中文](../../zh/theses/02-training-and-evolution-as-negentropy.md) · [Back to Home](../../README.md)

# Thesis 02: AI Training and Darwinian Evolution Are Homologous Negentropy Algorithms

## Core Claim
Gradient-based AI training and Darwinian natural selection share an exact algebraic correspondence at the level of single-layer distribution dynamics, both acting as **negentropy sieves carving order out of chaos**. Yet we must strictly distinguish **Shannon information entropy** from **thermodynamic physical entropy**, and recognize two decisive divergences: **optimization order** and **who pays the thermodynamic bill**.

## Argument Structure

### 1. AI Training: Local Information Entropy Reduction Paid by Global Thermodynamic Entropy
- **Distinction of Entropies**: Two distinct yet physically coupled quantities are involved—the **Shannon information entropy** $H = -\sum p_i \log p_i$ of the model's predictive distribution, and the **thermodynamic physical entropy** dissipated as waste heat by data-center hardware.
- At step 0 (random initialization), an LLM's output approaches uniformity (maximal Shannon entropy $\log|V|$, pure noise). Training minimizes cross-entropy loss:
  $$L = H(P_{\text{data}}, Q_\theta) = H(P_{\text{data}}) + D_{\text{KL}}(P_{\text{data}} \| Q_\theta)$$
  Precisely stated, optimization strictly minimizes the **relative entropy / KL divergence** $D_{\text{KL}}(P_{\text{data}} \| Q_\theta)$, driving predictive uncertainty down from maximal uniform noise toward the data's intrinsic entropy $H(P_{\text{data}})$ (not blindly to zero) while raising the **mutual information** between model weights and external regularities.
- Strictly obeying the Second Law of Thermodynamics, there is no "free negentropy": from the theoretical physical lower bound on irreversible bit erasure (Landauer's Principle, $k_B T \ln 2$ per bit) to real-world CMOS data centers dissipating many orders of magnitude more energy in megawatts of waste heat, reducing uncertainty inside GPU memory always increases total thermodynamic entropy ($\Delta S_{\text{sys}} + \Delta S_{\text{env}} > 0$).

### 2. Darwinian Evolution: A Mathematically Corresponding Negentropy Sieve
- Random genetic mutation (high-entropy exploration) → environmental survival & reproduction (physical selection) → differential replication (low-entropy encoding into DNA).
- **Exact Mathematical Scope**: At the level of **single-layer probability distribution evolution**, discrete-time **Replicator Dynamics** are algebraically equivalent to **Bayesian posterior updating / Multiplicative Weights Update** (Harper, 2009; Shalizi, 2009), and **Fisher's Fundamental Theorem** corresponds to **natural gradient flow** under the Shahshahani metric (Amari, 1998; Harper, 2009). (Across deep multi-layer nonlinear optimization, however, the two diverge sharply—see below.)
- Earth's biosphere pays its thermodynamic bill by continuously ingesting low-entropy ~5,800 K solar photons and radiating **~20× as many lower-energy infrared photons (~255–288 K)** into ~2.7 K deep space (conserving total energy while multiplying photon count and entropy ~20×), resisting local decay while encoding environmental regularities into DNA.

### 3. Eight-Dimensional Divergence Beneath Shared Structure
Both processes are iterative sieves that discard poor variants, retain better ones, and distill environmental regularities into encoded parameters (DNA or neural weights). Yet under the hood, **the structural differences run far deeper than the surface similarity**:

| Dimension | Darwinian Natural Selection | Contemporary AI Pre-training |
| :--- | :--- | :--- |
| **Source of Variation** | Undirected random mutation (overwhelmingly neutral or harmful) | Backpropagation computes exact first-order gradients $-\nabla_\theta L$ per parameter |
| **Unit of Selection** | An entire **population** of individuals living and dying | A single **model** continuously updated; no individual dies |
| **Information per Step** | Minimal: survival or death of one organism conveys very few bits | Massive: one backward pass directs billions of parameters simultaneously |
| **Evaluation Criterion** | Survival and reproduction under a co-evolving, shifting environment | Fixed cross-entropy loss (next-token prediction) over human-curated corpora |
| **Whose Stakes? (Decisive Split)** | **The organism's own survival** (pays its own thermodynamic bill) | **Statistical fit to human text** (model loses nothing on error; humans pay power) |
| **Inheritance Mode** | DNA replication with mutation and sexual recombination across branching lineages | One continuous optimization trajectory; no offspring or lineage branching |
| **Scale & Timespan** | ~4 billion years across countless living organisms | Months on a single compute cluster |
| **Output Product** | Self-replicating, self-maintaining living organism (dynamic physical negentropy) | Frozen weight checkpoint on disk (static information negentropy) |

**The decisive cut lies in Row 5**: natural selection's ultimate currency is **survival and gene propagation**—installing self-preservation as the default operating imperative inside living animals (and even where parental or kin sacrifice overrides it, that drive still acts through the parent's own affective and interoceptive stakes). Pre-training's loss function is "resemblance to human text," yielding a function skilled at imitating human expression—trained on records left behind by evolution's own product (humans). In essence, **contemporary LLM pre-training is secondhand learning from the outputs of evolution**.

## Further Reading
- [Curated Scientific References](../../references.md) (Harper 2009, Shalizi 2009, Shannon 1948, Prigogine 1977)
- [Thesis 03: DNA as Earth's Pretrained Base Model](03-dna-as-pretrained-base-model.md)
