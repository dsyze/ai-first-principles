> **English** | [简体中文](../../zh/theses/02-training-and-evolution-as-negentropy.md) · [Back to Home](../../README.md)

# Thesis 02: AI Training and Darwinian Evolution Are Homologous Negentropy Algorithms

## Core Claim
Gradient-based AI training and Darwinian natural selection are not merely poetic metaphors for each other—they are **mathematically isomorphic instantiations of the same universal negentropy search algorithm** across silicon and carbon substrates. Yet they diverge sharply along two fundamental axes: **optimization order** and **who pays the thermodynamic bill**.

## Argument Structure

### 1. AI Training as Local Information Negentropy Paid by Global Entropy
- At step 0 (random initialization), an LLM's output distribution approaches uniformity across the vocabulary—maximal Shannon entropy $H = -\sum p_i \log p_i$, producing pure noise.
- Training minimizes cross-entropy loss:
  $$L = H(P_{\text{data}}, Q_\theta) = H(P_{\text{data}}) + D_{\text{KL}}(P_{\text{data}} \| Q_\theta)$$
  Each update squeezes uncertainty out of the predictive distribution, folding statistical regularities of the world into compact, low-entropy weights.
- Strictly obeying the Second Law of Thermodynamics, every bit of local entropy reduction inside GPU memory is purchased by megawatts of electrical energy dissipated as high-entropy waste heat into the environment ($\Delta S_{\text{sys}} + \Delta S_{\text{env}} > 0$).

### 2. Darwinian Evolution as a Mathematically Isomorphic Negentropy Sieve
- Random genetic mutation (high-entropy exploration) → environmental survival & reproduction (physical loss function) → differential replication (low-entropy encoding into DNA).
- Information geometry proves this is not loose analogy: discrete-time **Replicator Dynamics** in population genetics are mathematically isomorphic to **Bayesian posterior updating / Multiplicative Weights Update** (Harper, 2009; Shalizi, 2009), and **Fisher's Fundamental Theorem of Natural Selection** corresponds to **natural gradient ascent** on the probability simplex under the Shahshahani metric.
- Earth's biosphere pays its thermodynamic bill by absorbing low-entropy 6,000 K solar photons and dumping ~20× as many high-entropy infrared photons into 3 K deep space.

### 3. Two Decisive Divergences Beneath Shared Ancestry
| Axis | AI Training | Darwinian Evolution |
| :--- | :--- | :--- |
| **Optimization Order** | **First-order differentiable optimization**: backpropagation computes exact partial derivatives $-\nabla_\theta L$ across billions of parameters simultaneously—compressing eons into months. | **Zero-order black-box optimization**: the Central Dogma of molecular biology blocks reverse-writing phenotypic lessons back into germline DNA; selection relies on costly population-level trial and death over 4 billion years. |
| **Thermodynamic Bill-Payer** | **Static information negentropy**: humans pay the electric bill during training; once frozen, weights suffer neither decay nor hunger when unplugged. | **Dynamic physical negentropy**: evolution selects active dissipative structures that must continuously forage low-entropy energy and pay their own survival bill millisecond by millisecond. |

## Further Reading
- [Curated Scientific References](../../references.md) (Harper 2009, Shalizi 2009, Shannon 1948, Prigogine 1977)
- [Thesis 03: DNA as Earth's Pretrained Base Model](03-dna-as-pretrained-base-model.md)
