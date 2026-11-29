# GLU 变体改进 Transformer（GLU Variants Improve Transformer）

> **文献信息**：Shazeer, N. (2020). GLU variants improve transformer. *arXiv:2002.05202* [cs.LG]. 
> **清单编号**：#31（05_Transformer 架构类）| PDF 共 5 页（正文 4 页 + 参考文献 1 页） 
> **历史地位**：SwiGLU / GEGLU 的出处——现代 LLM（Llama、Qwen、Mistral 等）前馈层的事实标准激活方案。作者 Noam Shazeer 亦是 #29 Transformer 的共同一作，本文可视为对 #29 §3.3 逐位置前馈网络的"补丁"。

**作者**：Noam Shazeer（Google）。2020 年 2 月 14 日。

---

## 摘要

门控线性单元（Gated Linear Units, GLU）[Dauphin et al., 2016] 由两个线性投影的逐分量乘积构成，其中之一先经过 sigmoid 函数。GLU 可以有变体——用其他非线性（甚至线性）函数替代 sigmoid。我们在 Transformer [Vaswani et al., 2017] 序列到序列模型的前馈子层中检验这些变体，发现其中一些相比惯用的 ReLU 或 GELU 激活产生质量提升。

---

## 1 引言

Transformer [Vaswani et al., 2017] 序列到序列模型在多头注意力与所谓"逐位置前馈网络"（FFN）之间交替。FFN 取一个向量 x（序列中某位置的隐表示），使其通过两次可学习线性变换（由矩阵 W₁、W₂ 与偏置向量 b₁、b₂ 表示），两次线性变换之间施加整流线性（ReLU）[Glorot et al., 2011] 激活：

**式（1）**　FFN(x, W₁, W₂, b₁, b₂) = max(0, xW₁ + b₁)W₂ + b₂

沿用 T5 代码库 [Raffel et al., 2019] [^1]，我们使用无偏置版本：

**式（2）**　FFN_ReLU(x, W₁, W₂) = max(xW₁, 0)W₂

后续工作提出用其他非线性激活替代 ReLU，如高斯误差线性单元 GELU(x) = xΦ(x) [Hendrycks and Gimpel, 2016]、Swish_β(x) = xσ(βx) [Ramachandran et al., 2017]：

FFN_GELU(x, W₁, W₂) = GELU(xW₁)W₂
FFN_Swish(x, W₁, W₂) = Swish₁(xW₁)W₂　　**（式 3）**

> [^1] 同样出于机器学习公平性（ML fairness）的考虑。

## 2 门控线性单元（GLU）及其变体

[Dauphin et al., 2016] 提出门控线性单元（GLU）——一个由输入的两个线性变换之逐分量乘积定义的神经网络层，其中之一经 sigmoid 激活。他们还建议省略激活，称之为"双线性"（bilinear）层，并归于 [Mnih and Hinton, 2007]：

GLU(x, W, V, b, c) = σ(xW + b) ⊗ (xV + c)
Bilinear(x, W, V, b, c) = (xW + b) ⊗ (xV + c)　　**（式 4）**

（⊗ 为逐分量乘积。）我们也可以用其他激活函数定义 GLU 变体：

ReGLU(x, W, V, b, c) = max(0, xW + b) ⊗ (xV + c)
GEGLU(x, W, V, b, c) = GELU(xW + b) ⊗ (xV + c)
SwiGLU(x, W, V, b, c, β) = Swish_β(xW + b) ⊗ (xV + c)　　**（式 5）**

本文提出对 Transformer FFN 层的额外变体：用 GLU 或其变体之一**替代第一线性变换加激活函数**。同样省略偏置项：

FFN_GLU(x, W, V, W₂) = (σ(xW) ⊗ xV)W₂
FFN_Bilinear(x, W, V, W₂) = (xW ⊗ xV)W₂
FFN_ReGLU(x, W, V, W₂) = (max(0, xW) ⊗ xV)W₂
FFN_GEGLU(x, W, V, W₂) = (GELU(xW) ⊗ xV)W₂
FFN_SwiGLU(x, W, V, W₂) = (Swish₁(xW) ⊗ xV)W₂　　**（式 6）**

所有这些层都有**三个权重矩阵**（原 FFN 为两个）。为保持参数量与计算量恒定，比较这些层与原始两矩阵版本时，我们将隐单元数 d_ff（W 与 V 的第二维、W₂ 的第一维）缩减为原来的 2/3。

## 3 在 T5（Text-to-Text Transfer Transformer）上的实验

我们在 [Raffel et al., 2019] 的迁移学习设置上检验上述 FFN 变体：先以预测缺失文本片段的去噪目标训练一个编码器-解码器 Transformer 模型 [Vaswani et al., 2017]，再在各种语言理解任务上微调。

### 3.1 模型架构

代码库、模型架构与训练任务均与 [Raffel et al., 2019] 的 base 模型相同。编码器与解码器各 12 层，d_model = 768。注意力层 h = 12、d_k = d_v = 64。FFN 层隐维 d_ff = 3072。如上所述，对基于 GLU 变体的 FFN 层（三个权重矩阵而非两个），将隐层缩减为 d_ff = 2048，以维持与 base 模型相同的参数量与操作数。

### 3.2 预训练与困惑度结果

与 [Raffel et al., 2019] 完全相同：在 C4 数据集上以片段填充（span-filling）目标预训练 524,288 步。每个训练批 128 个样本，每个样本输入 512 token、输出 114 token（输出包含从输入中删除的多个 token 片段）[^2]。同样使用 Adafactor 优化器 [Shazeer and Stern, 2018] 与逆平方根学习率日程，最后 10% 训练步线性衰减学习率。与 [Raffel et al., 2019] 的主要偏离是：**预训练不使用 dropout**——我们发现这样结果更好。我们在 C4 的保留分片上计算训练目标的对数困惑度，我们认为这是模型质量的良好指标。对每个模型架构，另训练 4 个较短周期（65,536 步）的模型以测量跨次运行变异。结果见表 1。

> [^2] 每训练步在 32 核 TPUv2 集群上约 0.15 秒。

**表 1：[Raffel et al., 2019] 片段填充任务上 Transformer 模型的保留集对数困惑度**（所有模型参数量与计算量匹配）

| FFN 变体 | 65,536 步 | 524,288 步 |
|---|---|---|
| FFN_ReLU（基线） | 1.997 (0.005) | 1.677 |
| FFN_GELU | 1.983 (0.005) | 1.679 |
| FFN_Swish | 1.994 (0.003) | 1.683 |
| FFN_GLU | 1.982 (0.006) | 1.663 |
| FFN_Bilinear | 1.960 (0.005) | 1.648 |
| FFN_GEGLU | **1.942** (0.004) | **1.633** |
| FFN_SwiGLU | 1.944 (0.010) | 1.636 |
| FFN_ReGLU | 1.953 (0.003) | 1.645 |

（括号内为 4 次短周期运行的标准差。）**GEGLU 与 SwiGLU 变体产生最好的困惑度。**

### 3.3 微调

随后对每个完整训练的模型，在斯坦福问答数据集（SQuAD）[Rajpurkar et al., 2016] 与 GLUE [Wang et al., 2018]、SuperGLUE [Wang et al., 2019] 基准中所有语言理解任务的按样本比例混合上各微调一次 [^3]。微调 131,072 步、学习率 10⁻³。与训练一样，每步输入序列合并长度约 65,536 token。沿用 [Raffel et al., 2019]：层输出、前馈隐层与注意力权重上用 dropout 率 0.1；嵌入矩阵在微调期间固定。

> [^3] 这偏离了 [Raffel et al., 2019] 的做法——他们是对不同任务分别微调。为简单起见我们选择一次微调运行。

表 2、3、4 给出开发集结果。对每个任务报告微调期间记录的检查点中的最佳分数。结果虽有噪声，但**新的 GLU 变体在大多数任务上表现最好**。作为对照，各表底部列出 [Raffel et al., 2019] 的结果——该模型与我们的 FFN_ReLU 模型完全相同，其结果显著更差，我们认为是**预训练时使用 dropout** 所致。同时列出 [Raffel et al., 2019] 测得的跨次运行标准差。

**表 2：GLUE 语言理解基准（dev）** [Wang et al., 2018]

| 模型 | 平均分 | CoLA MCC | SST-2 Acc | MRPC F1 | MRPC Acc | STSB PCC | STSB SCC | QQP F1 | QQP Acc | MNLI_m Acc | MNLI_mm Acc | QNLI Acc | RTE Acc |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FFN_ReLU | 83.80 | 51.32 | 94.04 | 93.08 | 90.20 | 89.64 | 89.42 | 89.01 | 91.75 | 85.83 | 86.42 | 92.81 | 80.14 |
| FFN_GELU | 83.86 | 53.48 | 94.04 | 92.81 | 90.20 | 89.69 | 89.49 | 88.63 | 91.62 | 85.89 | 86.13 | 92.39 | 80.51 |
| FFN_Swish | 83.60 | 49.79 | 93.69 | 92.31 | 89.46 | 89.20 | 88.98 | 88.84 | 91.67 | 85.22 | 85.02 | 92.33 | 81.23 |
| FFN_GLU | 84.20 | 49.16 | 94.27 | 92.39 | 89.46 | 89.46 | 89.35 | 88.79 | 91.62 | 86.36 | 86.18 | 92.92 | 84.12 |
| FFN_GEGLU | 84.12 | 53.65 | 93.92 | 92.68 | 89.71 | 90.26 | 90.13 | 89.11 | 91.85 | 86.15 | 86.17 | 92.81 | 79.42 |
| FFN_Bilinear | 83.79 | 51.02 | 94.38 | 92.28 | 89.46 | 90.06 | 89.84 | 88.95 | 91.69 | 86.90 | 87.08 | 92.92 | 81.95 |
| FFN_SwiGLU | 84.36 | 51.59 | 93.92 | 92.23 | 88.97 | 90.32 | 90.13 | 89.14 | 91.87 | 86.45 | 86.47 | 92.93 | 83.39 |
| FFN_ReGLU | **84.67** | **56.16** | 94.38 | 92.06 | 89.22 | 89.97 | 89.85 | 88.86 | 91.72 | 86.20 | 86.40 | 92.68 | 81.59 |
| [Raffel et al., 2019] | 83.28 | 53.84 | 92.68 | 92.07 | 88.92 | 88.02 | 87.94 | 88.67 | 91.56 | 84.24 | 84.57 | 90.48 | 76.28 |
| 同上 标准差 | 0.235 | 1.111 | 0.569 | 0.729 | 1.019 | 0.374 | 0.418 | 0.108 | 0.070 | 0.291 | 0.231 | 0.361 | 1.393 |

**表 3：SuperGLUE 语言理解基准（dev）** [Wang et al., 2019]

| 模型 | 平均分 | BoolQ Acc | CB F1 | CB Acc | CoPA Acc | MultiRC F1 | MultiRC EM | ReCoRD F1 | ReCoRD EM | RTE Acc | WiC Acc | WSC Acc |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| FFN_ReLU | 72.76 | 80.15 | 83.37 | 89.29 | 70.00 | 76.93 | 39.14 | 73.73 | 72.91 | 83.39 | 67.71 | 77.88 |
| FFN_GELU | 72.98 | 80.64 | 86.24 | 91.07 | 74.00 | 75.93 | 38.61 | 72.96 | 72.03 | 81.59 | 68.34 | 75.96 |
| FFN_Swish | 72.40 | 80.43 | 77.75 | 83.93 | 67.00 | 76.34 | 39.14 | 73.34 | 72.36 | 81.95 | 68.18 | 81.73 |
| FFN_GLU | 73.95 | 80.95 | 77.26 | 83.93 | 73.00 | 76.07 | 39.03 | 74.22 | 73.50 | 84.12 | 67.71 | 87.50 |
| FFN_GEGLU | 73.96 | 81.19 | 82.09 | 87.50 | 72.00 | 77.43 | 41.03 | 75.28 | 74.60 | 83.39 | 67.08 | 83.65 |
| FFN_Bilinear | 73.81 | 81.53 | 82.49 | 89.29 | 76.00 | 76.04 | 40.92 | 74.97 | 74.10 | 82.67 | 69.28 | 78.85 |
| FFN_SwiGLU | **74.56** | 81.19 | 82.39 | 89.29 | 73.00 | 75.56 | 38.72 | 75.35 | 74.55 | **85.20** | 67.24 | 86.54 |
| FFN_ReGLU | 73.66 | 80.89 | 86.37 | 91.07 | 67.00 | 75.32 | 40.50 | 75.07 | 74.18 | 84.48 | 67.40 | 79.81 |
| [Raffel et al., 2019] | 71.36 | 76.62 | 91.22 | 91.96 | 66.20 | 66.13 | 25.78 | 69.05 | 68.16 | 75.34 | 68.04 | 78.56 |
| 同上 标准差 | 0.416 | 0.365 | 3.237 | 2.560 | 2.741 | 0.716 | 1.011 | 0.370 | 0.379 | 1.228 | 0.850 | 2.029 |

**表 4：SQuAD v1.1（dev）** [Rajpurkar et al., 2016]

| 模型 | EM | F1 |
|---|---|---|
| FFN_ReLU | 83.18 | 90.87 |
| FFN_GELU | 83.09 | 90.79 |
| FFN_Swish | 83.25 | 90.76 |
| FFN_GLU | 82.88 | 90.69 |
| FFN_GEGLU | 83.55 | 91.12 |
| FFN_Bilinear | **83.82** | 91.06 |
| FFN_SwiGLU | 83.42 | 91.03 |
| FFN_ReGLU | 83.53 | **91.18** |
| [Raffel et al., 2019] | 80.88 | 88.81 |
| 同上 标准差 | 0.343 | 0.226 |

## 4 结论

我们扩展了 GLU 家族的层并提出其在 Transformer 中的使用。在迁移学习设置中，新变体似乎为预训练所用的去噪目标带来更好的困惑度，也在许多下游语言理解任务上带来更好的结果。这些架构实现简单、无明显的计算弊端。**我们不对这些架构为何有效提供解释；我们将其成功——如同其他一切——归功于神的恩典。**（We offer no explanation as to why these architectures seem to work; we attribute their success, as all else, to divine benevolence.）

---

## 参考文献（原文照录）

- Yann N. Dauphin, Angela Fan, Michael Auli, and David Grangier. Language modeling with gated convolutional networks. CoRR, abs/1612.08083, 2016.
- Xavier Glorot, Antoine Bordes, and Yoshua Bengio. Deep sparse rectifier neural networks. In Proceedings of the fourteenth international conference on artificial intelligence and statistics, pages 315–323, 2011.
- Dan Hendrycks and Kevin Gimpel. Bridging nonlinearities and stochastic regularizers with gaussian error linear units. CoRR, abs/1606.08415, 2016.
- Andriy Mnih and Geoffrey Hinton. Three new graphical models for statistical language modelling. In Proceedings of the 24th international conference on Machine learning, pages 641–648, 2007.
- Colin Raffel, Noam Shazeer, Adam Roberts, Katherine Lee, Sharan Narang, Michael Matena, Yanqi Zhou, Wei Li, and Peter Liu. Exploring the limits of transfer learning with a unified text-to-text transformer. arXiv e-prints, 2019.
- Pranav Rajpurkar, Jian Zhang, Konstantin Lopyrev, and Percy Liang. Squad: 100,000+ questions for machine comprehension of text. arXiv preprint arXiv:1606.05250, 2016.
- Prajit Ramachandran, Barret Zoph, and Quoc V Le. Searching for activation functions. arXiv preprint arXiv:1710.05941, 2017.
- Noam Shazeer and Mitchell Stern. Adafactor: Adaptive learning rates with sublinear memory cost. arXiv preprint arXiv:1804.04235, 2018.
- Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N. Gomez, Lukasz Kaiser, and Illia Polosukhin. Attention is all you need. In NIPS, 2017.
- Alex Wang, Amapreet Singh, Julian Michael, Felix Hill, Omer Levy, and Samuel R. Bowman. GLUE: A multi-task benchmark and analysis platform for natural language understanding. arXiv preprint arXiv:1804.07461, 2018.
- Alex Wang, Yada Pruksachatkun, Nikita Nangia, Amanpreet Singh, Julian Michael, Felix Hill, Omer Levy, and Samuel R. Bowman. Superglue: A stickier benchmark for general-purpose language understanding systems. arXiv preprint arXiv:1905.00537, 2019.

---

## 术语速查表（中英对照）

| 英文 | 中文 | 说明 |
|---|---|---|
| Gated Linear Units (GLU) | 门控线性单元 | 式 (4) |
| bilinear layer | 双线性层 | 无激活的 GLU |
| component-wise product | 逐分量乘积 | ⊗ |
| SwiGLU / GEGLU / ReGLU | Swish/GELU/ReLU 门控变体 | 式 (5)(6)，现代 LLM FFN 标准 |
| position-wise feed-forward network (FFN) | 逐位置前馈网络 | #29 §3.3 |
| activation function | 激活函数 | sigmoid/ReLU/GELU/Swish |
| log-perplexity | 对数困惑度 | 表 1 指标 |
| span-filling objective | 片段填充目标 | T5 预训练任务 |
| fine-tuning | 微调 | §3.3 |
| dropout | 丢弃 | 预训练不用反而更好 |
| Adafactor | Adafactor 优化器 | 省内存自适应学习率 |
| heldout shard | 保留分片 | C4 的评估分片 |
| EM / F1 | 精确匹配 / F1 | SQuAD 指标 |
| MCC / PCC / SCC | 马修斯相关 / 皮尔逊 / 斯皮尔曼相关系数 | GLUE 子任务指标 |

## 与三项实验的关联

1. **四模型矩阵的 FFN 层**：Qwen2.5 / Qwen3-VL 的前馈层均采用 SwiGLU 或 GEGLU 类门控变体（三个权重矩阵、d_ff 缩减 2/3 补偿参数量）——本文是该设计决策的原始出处。比较四模型的"计算时间 vs 认知时间"时，FFN 门控带来的额外矩阵乘法是 RT/TTFT 中计算成分的已知来源之一。
2. **§3.2 预训练不用 dropout 更好**：与 #29（训练用 P_drop=0.1）形成鲜明对照——"正则化损害预训练困惑度"的实证信号，提示模型容量充足时（如 3B–8B 矩阵）过拟合不是主要矛盾。
3. **结论的幽默**：作者明言"不解释为何有效"——诚实的方法论姿态，提醒我们 GLU 门控属于"经验有效但机制未明"的架构组件；对以"机制可解释性"为卖点的注意力钩子分析（e1/e2/e3），FFN 层的黑箱性质是注意力信号之外的剩余变异来源。
