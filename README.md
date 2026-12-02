<div align="center">

# AI First Principles · 智能的底层法则

**A First-Principles Theoretical Framework Bridging Deep Learning, Evolutionary Biology, Neuroscience, and Thermodynamics**

**English** | [简体中文](README.zh-CN.md)

</div>

---

## Manifesto

Modern discourse around Artificial Intelligence is polarized between blind hype ("scaling parameters will spontaneously awaken silicon consciousness") and shallow dismissal ("it is merely a stochastic parrot"). Both miss the deeper mathematical and physical structure underneath.

This repository is an open, living collection of **first-principles theses, companion essays, and research notes** examining the nature of artificial intelligence, biological intelligence, and consciousness from four unified pillars:

1. **Connectionist Mathematics & Information Geometry** — token embeddings, attention routing, probability sampling, lossy compression, and high-dimensional relationship fitting.
2. **Evolutionary Dynamics & Optimization** — how gradient descent and Darwinian natural selection instantiate the same negentropy search over different optimization orders (first-order backpropagation vs. zero-order evolutionary strategies).
3. **Neuroscience & Sensorimotor Architecture** — why biological consciousness operates across *fully native neural modalities* (exteroception, motor/endocrine output, and interoceptive homeostasis), whereas modern AI relies on read-only observation modalities and symbolic *tool calling*.
4. **Thermodynamics & Dynamical Systems** — why a 20-watt metabolic ceiling forces biological brains to invent ultra-compressed survival UI ("qualia"), why an unpowered stateless function $y = f_\theta(x)$ cannot constitute a continuous closed dynamical system $\frac{dS(t)}{dt} = F(S(t), I(t))$, and why AI will never spontaneously awaken biological self-consciousness.

---

## Conceptual Architecture

```mermaid
flowchart TD
    A["LLM Foundations<br/>Tokens · Vectors · Attention · Lossy Compression"] --> B["Core Axiom 01<br/>Emergence = Relationship = Fitting"]
    A --> C["Core Axiom 02<br/>AI Training & Evolution = Homologous Negentropy"]
    C --> D["Core Axiom 03<br/>DNA = 4B-Year Pretrained Base Model<br/>Modern Medicine = LoRA Patches"]
    B --> E["Core Axiom 04<br/>Native Neural Modalities (Incl. Interoception)<br/>vs. Symbolic Tool Calling"]
    C --> F["Core Axiom 05<br/>20W Energy Bottleneck -> Qualia UI<br/>vs. High-Memory Numerical AI"]
    E --> G["Core Axiom 06<br/>Stateless Function y = f(x)<br/>vs. Closed Dynamical System dS/dt"]
    F --> G
    G --> H["Thermodynamic Boundary<br/>Why AI Will Never Have Biological Self-Consciousness"]
```

---

## Core Theses (`en/theses/` ↔ `zh/theses/`)

Concise, self-contained theoretical cards — one core first-principles argument per document.

| # | English | 简体中文 | Core Claim |
| :---: | :--- | :--- | :--- |
| **01** | [Emergence Is Relationship; Relationship Is Fitting](en/theses/01-emergence-as-fitting.md) | [涌现就是关系，关系就是拟合](zh/theses/01-emergence-as-fitting.md) | Neither AI nor human brains run symbolic formal logic natively; intelligence emerges from high-dimensional relational fitting. |
| **02** | [AI Training & Evolution as Homologous Negentropy](en/theses/02-training-and-evolution-as-negentropy.md) | [AI 训练与达尔文进化论同源：都是熵减](zh/theses/02-training-and-evolution-as-negentropy.md) | Gradient descent and natural selection share mathematically isomorphic negentropy mechanics, diverging in optimization order and thermodynamic bill-payer. |
| **03** | [DNA as Pretrained Base Model; Medicine as LoRA](en/theses/03-dna-as-pretrained-base-model.md) | [DNA 是 40 亿年预训练基座，医学是 LoRA 补丁](zh/theses/03-dna-as-pretrained-base-model.md) | Earth pretrained 99.99% of human biological homeostasis; CRISPR, targeted therapy, and lifestyle act as parameter patches, LoRA, and prompts. |
| **04** | [Native Neural Modalities vs. Tool Calling](en/theses/04-native-modalities-vs-tool-calling.md) | [生物全原生神经模态 vs AI 工具调用纸条](zh/theses/04-native-modalities-vs-tool-calling.md) | Biological inputs (incl. interoception) and motor/hormonal outputs are native neural modalities; current AI relies on 3 read-only modalities plus JSON tool calling. |
| **05** | [20W Energy Compression & the Nature of Qualia](en/theses/05-20w-compression-and-qualia.md) | [20 瓦节能压缩与主观感觉的界面本质](zh/theses/05-20w-compression-and-qualia.md) | Subjective feelings (pain, red, sweet) are ultra-lossy desktop icons invented to fit causal survival inside a 20W brain; memory-abundant AI prefers raw numbers. |
| **06** | [Stateless Function vs. Closed Dynamical System](en/theses/06-stateless-function-vs-dynamical-system.md) | [无状态函数 vs 连续闭合微分动力系统](zh/theses/06-stateless-function-vs-dynamical-system.md) | A function $y=f_\theta(x)$ ceases to exist without input; consciousness is a continuous closed dynamical system $\frac{dS}{dt}=F(S,I)$ fighting thermodynamic decay. |

---

## Companion Essays (`en/essays/` ↔ `zh/essays/`)

Full-length readable essays corresponding to published episodes of the first-principles video series.

| Ep | English | 简体中文 | Status |
| :---: | :--- | :--- | :---: |
| **01** | [How Does an LLM Actually "Read" a Sentence?](en/essays/001-how-llm-reads.md) | [大模型到底怎么“读懂”一句话？](zh/essays/001-how-llm-reads.md) | Published |
| **02** | [Why Does AI Confidently Hallucinate?](en/essays/002-why-ai-hallucinates.md) | [为什么 AI 总爱“一本正经胡说八道”？](zh/essays/002-why-ai-hallucinates.md) | Published |
| **03** | [How Are Hundreds of Billions of Parameters Tuned?](en/essays/003-how-parameters-train.md) | [几千亿个参数是怎么“拧”准的？](zh/essays/003-how-parameters-train.md) | Published |

---

## Repository Structure

```text
ai-first-principles/
├── README.md              # English front page
├── README.zh-CN.md        # 简体中文首页
├── references.md          # Curated academic bibliography
├── LICENSE                # CC BY-NC-SA 4.0
├── en/
│   ├── theses/            # Core first-principles thesis cards (English)
│   └── essays/            # Full-length companion essays (English)
├── zh/
│   ├── theses/            # 核心第一性原理命题卡（简体中文）
│   └── essays/            # 深度配套长文（简体中文）
└── notes/                 # Timestamped raw thought sparks & work-in-progress
```

## References & Discussion

- Curated scientific citations and primary papers are maintained in [references.md](references.md).
- Critiques, counterarguments, and references from ML, neuroscience, evolutionary biology, and physics are welcome via **GitHub Issues / Discussions**.

## License

All written materials in this repository are licensed under **CC BY-NC-SA 4.0** (see [LICENSE](LICENSE)). Attribution is required for sharing or adaptation.
