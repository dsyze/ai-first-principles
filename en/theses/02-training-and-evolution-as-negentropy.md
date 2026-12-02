> **English** | [简体中文](../../zh/theses/02-training-and-evolution-as-negentropy.md) · [Back to Home](../../README.md)

# Thesis 02: AI Training and Darwinian Evolution Are Homologous Negentropy Algorithms

## Core Claim
Gradient-based AI training and Darwinian natural selection share an exact algebraic correspondence at the level of single-layer distribution dynamics, both acting as **negentropy sieves carving order out of chaos**. Yet we must strictly distinguish **Shannon information entropy** from **thermodynamic physical entropy**, and recognize two decisive divergences: **optimization order** and **who pays the thermodynamic bill**.

## Argument Structure

### 1. AI Training: Local Information Entropy Reduction Paid by Global Thermodynamic Entropy
- **Distinction of Entropies**: Two distinct yet physically coupled quantities are involved—the **Shannon information entropy** $H = -\sum p_i \log p_i$ of the model's predictive distribution, and the **thermodynamic physical entropy** dissipated as waste heat by data-center hardware.
- At step 0 (random initialization), an LLM's output approaches uniformity (maximal Shannon entropy, pure noise). Training minimizes cross-entropy loss:
  $$L = H(P_{\text{data}}, Q_\theta) = H(P_{\text{data}}) + D_{\text{KL}}(P_{\text{data}} \| Q_\theta)$$
  Each update compresses predictive uncertainty into structured weights.
- Strictly obeying the Second Law of Thermodynamics and Landauer's Principle, local uncertainty reduction inside GPU memory is purchased by megawatts of electricity dissipated as high-entropy waste heat ($\Delta S_{\text{sys}} + \Delta S_{\text{env}} > 0$).

### 2. Darwinian Evolution: A Mathematically Corresponding Negentropy Sieve
- Random genetic mutation (high-entropy exploration) → environmental survival & reproduction (physical selection) → differential replication (low-entropy encoding into DNA).
- **Exact Mathematical Scope**: At the level of **single-layer probability distribution evolution**, discrete-time **Replicator Dynamics** are algebraically equivalent to **Bayesian posterior updating / Multiplicative Weights Update** (Harper, 2009; Shalizi, 2009), and **Fisher's Fundamental Theorem** corresponds to **natural gradient flow** under the Shahshahani metric. (Across deep multi-layer nonlinear optimization, however, the two diverge sharply—see below.)
- Earth's biosphere pays its thermodynamic bill by continuously ingesting low-entropy 6,000 K solar photons and dumping ~20× as many high-entropy infrared photons into 3 K deep space, resisting local decay while encoding environmental regularities into DNA.

### 3. Two Decisive Divergences Beneath Shared Ancestry
| Axis | AI Training | Darwinian Evolution |
| :--- | :--- | :--- |
| **Optimization Order** | **First-order differentiable optimization**: backpropagation computes exact partial derivatives $-\nabla_\theta L$ across billions of parameters simultaneously—compressing eons into months. | **Zero-order black-box optimization**: the Central Dogma of molecular biology blocks reverse-writing phenotypic lessons back into germline DNA; selection relies on costly population-level trial and death over 4 billion years. |
| **Thermodynamic Bill-Payer** | **Static information negentropy**: humans pay the electric bill during training; once frozen, weights suffer neither decay nor hunger when unplugged. | **Dynamic physical negentropy**: evolution selects active dissipative structures that must continuously forage low-entropy energy and pay their own survival bill millisecond by millisecond. |

## Further Reading
- [Curated Scientific References](../../references.md) (Harper 2009, Shalizi 2009, Shannon 1948, Prigogine 1977)
- [Thesis 03: DNA as Earth's Pretrained Base Model](03-dna-as-pretrained-base-model.md)
