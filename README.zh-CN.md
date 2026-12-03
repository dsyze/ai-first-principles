<div align="center">

# AI First Principles · 智能的底层法则

**横跨深度学习、演化生物学、认知神经科学与热力学的第一性原理思想体系**

[English](README.md) | **简体中文**

</div>

---

## 宣言

当下关于人工智能的公共讨论往往滑向两个极端：要么陷入科幻式焦虑（「参数堆到一定规模，AI 就会自发觉醒自我意识」），要么陷入轻率贬低（「不过是复读机和随机鹦鹉」）。这两种声音都错过了水面之下真正宏大而冷峻的数学与物理结构。

本仓库是一套持续生长的**第一性原理思想手稿、核心命题卡与深度长文合集**，试图从四条彼此咬合的科学主线，重新审视人工智能、生物智能与自我意识的底层真相：

1. **连接主义数学与信息几何**——切词、高维词向量、自注意力、概率采样、有损压缩与高维关系拟合；
2. **演化动力学与优化论**——梯度下降与达尔文自然选择如何在不同优化阶数下（一阶反向传播 vs 零阶无导数进化策略）实例化同一个宇宙级减熵算法；
3. **神经科学与感官-运动架构**——为什么生物意识的输入（含体内稳态内感受）与输出（肌肉/激素）全部是**神经网络层面的原生模态**，而当代 AI 仅拥有 3 个外部只读观察模态并高度依赖符号**工具调用（Tool Calling）**；
4. **热力学与微分动力系统**——为什么 **20 瓦极端节能死锁**迫使生物大脑发明了“痛、红、甜、自我”等极简桌面压缩图标（Qualia），为什么无状态离散映射函数 $y = f_\theta(x)$ 永远无法等价于连续时间轴上的闭合微分动力系统 $\frac{dS(t)}{dt} = F(S(t), I(t))$，以及为什么 AI 不会自发产生生物意义上的自我意识。

---

## 思想演进地图

```mermaid
flowchart TD
    A["大模型底层机制<br/>切词 · 词向量 · 自注意力 · 有损压缩"] --> B["核心命题 01<br/>涌现 = 关系 = 拟合"]
    A --> C["核心命题 02<br/>AI 训练与达尔文进化论同源：都是熵减"]
    C --> D["核心命题 03<br/>DNA = 40 亿年预训练基座<br/>现代医学 = LoRA 局部补丁"]
    B --> E["核心命题 04<br/>生物全原生神经模态（含内感受）<br/>vs AI 符号工具调用纸条"]
    C --> F["核心命题 05<br/>20 瓦节能压缩 → 主观感觉 UI 图标<br/>vs 不缺显存的数值化 AI"]
    E --> G["核心命题 06<br/>无状态函数 y = f(x)<br/>vs 连续闭合微分动力系统 dS/dt"]
    F --> G
    G --> H["热力学终极边界<br/>为什么 AI 永远不会有生物自我意识"]
```

---

## 核心命题卡（`zh/theses/` ↔ `en/theses/`）

一页一核弹：每篇独立阐述一条可被检验与引用的第一性原理命题。

| 编号 | 简体中文 | English | 核心洞见 |
| :---: | :--- | :--- | :--- |
| **00** | **[总纲：意识起源与边界的统一论证框架](zh/theses/00-unified-framework.md)** | **[Master Synthesis: Unified Framework on Consciousness](en/theses/00-unified-framework.md)** | **AI 没有对它自身而言真实的物理利害：意识依托自创生、原生内感受-运动闭环与中枢神经持续整合（含对 Chalmers、LeDoux、强机器人与 AI 抵抗关机行为的正面回应）。** |
| **01** | [涌现就是关系，关系就是拟合](zh/theses/01-emergence-as-fitting.md) | [Emergence Is Relationship; Relationship Is Fitting](en/theses/01-emergence-as-fitting.md) | AI 与人脑底层都没有形式符号逻辑推理；智能诞生于分布式权重调节下的高维关系拟合。 |
| **02** | [AI 训练与达尔文进化论同源：都是熵减](zh/theses/02-training-and-evolution-as-negentropy.md) | [AI Training & Evolution as Homologous Negentropy](en/theses/02-training-and-evolution-as-negentropy.md) | 单层概率分布演化下复制者方程与贝叶斯/自然梯度严格等价；深层优化上两者在阶数与热力学账单归属上彻底分叉。 |
| **03** | [DNA 是 40 亿年预训练基座，医学是 LoRA 补丁](zh/theses/03-dna-as-pretrained-base-model.md) | [DNA as Pretrained Base Model; Medicine as LoRA](en/theses/03-dna-as-pretrained-base-model.md) | 地球免费预训了绝大部分生理稳态底座；基因编辑、靶向药与生活方式分别对应单参数热补丁、LoRA 与 Prompt。 |
| **04** | [生物全原生神经模态 vs AI 工具调用纸条](zh/theses/04-native-modalities-vs-tool-calling.md) | [Native Neural Modalities vs. Tool Calling](en/theses/04-native-modalities-vs-tool-calling.md) | 生物的输入（含痛/饿/激素内感受）与行动输出全在神经原生层闭环；当代 AI 只有文/图/音外部观察模态 + JSON 工具调用。 |
| **05** | [20 瓦节能压缩与主观感觉的界面本质](zh/theses/05-20w-compression-and-qualia.md) | [20W Energy Compression & the Nature of Qualia](en/theses/05-20w-compression-and-qualia.md) | 主观体验（痛、色觉、甜、自我）是 20 瓦大脑为了省电画出的极简生存图标；相对于 20 瓦人脑，AI 更偏爱高精度原始数值。 |
| **06** | [无状态函数 vs 连续闭合微分动力系统](zh/theses/06-stateless-function-vs-dynamical-system.md) | [Stateless Function vs. Closed Dynamical System](en/theses/06-stateless-function-vs-dynamical-system.md) | 形式化动力学对照：函数 $y=f_\theta(x)$ 没输入即停止运行；生物意识依托连续摄入负熵、抵抗溃散的自创生闭合动力系统 $\frac{dS}{dt}=F(S,I)$。 |

---

## 实证笔记（`notes/`）

- [神经麻醉学实证笔记：总纲的临床神经科学证据链](notes/2026-12-02-neuroanesthesia-evidence.zh-CN.md)（[English](notes/2026-12-02-neuroanesthesia-evidence.md)）— 丙泊酚长程整合断裂、伤害性感受与疼痛分离、氯胺酮分离麻醉与神经惯性方法论边界。

## 参考文献与交流

- 全系列引用的信息论、深度学习、演化动力学、神经科学与热力学原始论文见 [references.md](references.md)。
- 欢迎通过 **GitHub Issues / Discussions** 提出严谨反驳、数学补充或前沿论文线索。

## 许可协议

本仓库全部原创文字采用 **CC BY-NC-SA 4.0** 协议（详见 [LICENSE](LICENSE)）：欢迎在保留原创署名与出处链接的前提下非商业转载与学术讨论。
