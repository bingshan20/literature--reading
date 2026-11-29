# 注意力就是你所需要的一切（Attention Is All You Need）

> **文献信息**：Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., & Polosukhin, I. (2017). Attention is all you need. *31st Conference on Neural Information Processing Systems (NIPS 2017)*, Long Beach, CA, USA. 
> **清单编号**：#29（05_Transformer 架构类）| PDF 共 11 页（正文 9 页 + 参考文献 2 页） 
> **历史地位**：Transformer 架构的开山之作——本文提出的多头自注意力架构是后续所有 LLM/VLM（含本课题的 Qwen2.5 / Qwen3-VL 四模型矩阵）的公共祖先。

**作者与单位**：Ashish Vaswani\*（Google Brain）、Noam Shazeer\*（Google Brain）、Niki Parmar\*（Google Research）、Jakob Uszkoreit\*（Google Research）、Llion Jones\*（Google Research）、Aidan N. Gomez\*†（University of Toronto）、Łukasz Kaiser\*（Google Brain）、Illia Polosukhin\*‡（Google Research）。

> \* 同等贡献，署名顺序随机。Jakob 提出用自注意力取代 RNN 并启动了这一想法的评估工作；Ashish 与 Illia 设计并实现了最初的 Transformer 模型，并深入参与了本工作的每个方面；Noam 提出了缩放点积注意力、多头注意力与无参数位置表示，成为几乎每个细节的另一核心人物；Niki 在原始代码库与 tensor2tensor 中设计、实现、调优并评估了无数模型变体；Llion 也实验了新颖的模型变体、负责初始代码库与高效推理及可视化；Lukasz 与 Aidan 花了大量时日设计并实现 tensor2tensor 各部分，替换了早期代码库，显著改进了结果并大幅加速了研究。
> † 工作完成于 Google Brain 任职期间。‡ 工作完成于 Google Research 任职期间。

---

## 摘要

主流的序列转导模型基于包含编码器与解码器的复杂循环或卷积神经网络。表现最好的模型还通过注意力机制连接编码器与解码器。我们提出一种新的简单网络架构——**Transformer**，它完全基于注意力机制，彻底摒弃了循环与卷积。在两个机器翻译任务上的实验表明：这些模型在质量上更优，同时更具可并行性、所需训练时间显著更少。我们的模型在 WMT 2014 英德翻译任务上达到 28.4 BLEU，比包括集成模型在内的既有最佳结果提升超过 2 BLEU。在 WMT 2014 英法翻译任务上，我们的模型在 8 块 GPU 上训练 3.5 天后建立了 41.0 的单模型新纪录 BLEU 分数，训练成本仅为文献中最佳模型的一小部分。

---

## 1 引言

循环神经网络——尤其是长短期记忆网络（LSTM）[12] 与门控循环神经网络（GRU）[7]——已被牢固确立为序列建模与转导问题（如语言建模与机器翻译）的最先进方法 [29, 2, 5]。此后大量工作持续推动循环语言模型与编码器-解码器架构的边界 [31, 21, 13]。

循环模型通常沿输入输出序列的符号位置来分解计算。将位置对齐到计算时间的步进上，它们生成一个隐状态序列 h_t，h_t 是前一隐状态 h_{t−1} 与位置 t 的输入的函数。这种固有的串行性质**排除了训练样本内部的并行化**，在序列长度更长时问题变得关键，因为显存约束限制了跨样本的批处理。近期工作通过分解技巧 [18] 与条件计算 [26] 在计算效率上取得了显著改进（后者还提升了模型表现）。然而串行计算这一根本约束依然存在。

注意力机制已成为各类任务上序列建模与转导模型的重要组成部分，它允许建模不依赖输入输出序列中距离的依赖关系 [2, 16]。然而除少数例外 [22]，这些注意力机制都是与循环网络**结合使用**的。

本工作中我们提出 **Transformer**——一种摒弃循环、完全依赖注意力机制来建立输入与输出间全局依赖的模型架构。Transformer 允许显著更多的并行化，在 8 块 P100 GPU 上仅训练十二小时即可达到翻译质量的新水平。

## 2 背景

减少串行计算的目标同样构成了 Extended Neural GPU [20]、ByteNet [15] 与 ConvS2S [8] 的基础——它们都以卷积神经网络为基本构件，对所有输入输出位置并行计算隐表示。在这些模型中，关联两个任意输入或输出位置信号所需的操作数随位置间距离增长——ConvS2S 线性增长，ByteNet 对数增长。这使得学习远距离位置间的依赖更加困难 [11]。在 Transformer 中，这被降低为**常数次操作**，代价是注意力加权位置的平均化导致有效分辨率下降——我们用 3.2 节所述的**多头注意力**来抵消这一效应。

**自注意力**（self-attention，有时称 intra-attention）是一种关联单个序列内部不同位置以计算该序列表示的注意力机制。自注意力已在阅读理解、生成式摘要、文本蕴含、任务无关句子表示学习等多种任务中成功使用 [4, 22, 23, 19]。端到端记忆网络（End-to-end memory networks）基于循环注意力机制而非按序列对齐的循环，已被证明在简单语言问答与语言建模任务上表现良好 [28]。

然而据我们所知，**Transformer 是第一个完全依赖自注意力来计算输入与输出表示、而不使用按序列对齐的 RNN 或卷积的转导模型**。以下各节将描述 Transformer、论证自注意力的动机，并讨论其相对于 [14, 15] 与 [8] 等模型的优势。

## 3 模型架构

大多数有竞争力的神经序列转导模型采用编码器-解码器结构 [5, 2, 29]。编码器将符号表示的输入序列 (x_1, …, x_n) 映射为连续表示序列 z = (z_1, …, z_n)。给定 z，解码器再每次生成一个元素地产出符号输出序列 (y_1, …, y_m)。在每一步模型是**自回归的**（auto-regressive）[9]，生成下一个符号时把先前生成的符号作为额外输入。

Transformer 遵循这一总体架构，编码器与解码器都用堆叠的自注意力与逐位置全连接层实现，分别见图 1 的左右两半。

### 3.1 编码器与解码器堆叠

**编码器**：编码器由 N = 6 个相同层的堆叠组成。每层有两个子层。第一个是**多头自注意力机制**，第二个是简单的**逐位置全连接前馈网络**。我们在两个子层各采用一个残差连接（residual connection）[10]，随后做层归一化（layer normalization）[1]。即每个子层的输出为 LayerNorm(x + Sublayer(x))，其中 Sublayer(x) 是子层自身实现的函数。为便于这些残差连接，模型中所有子层以及嵌入层的输出维度均为 d_model = 512。

**解码器**：解码器同样由 N = 6 个相同层的堆叠组成。除每个编码器层的两个子层外，解码器插入第三个子层，对编码器堆叠的输出执行多头注意力。与编码器类似，我们在各子层周围采用残差连接，随后做层归一化。我们还修改了解码器堆叠中的自注意力子层，**防止各位置关注后续位置**。这种掩蔽（masking）与输出嵌入偏移一个位置相结合，确保对位置 i 的预测只依赖于位置小于 i 的已知输出。

**【图 1：Transformer 模型架构（结构化转写）】**

```
输入嵌入 ──(×√d_model)──┐
                        ├── 加 ──► 位置编码 ──► 编码器堆叠 ×N
输入 → 嵌入层 ──────────┘
编码器层（×6）：
  输入 → 多头自注意力 → Add & Norm → 前馈网络 → Add & Norm → 输出
  （每子层均有残差连接 + 层归一化）
解码器层（×6）：
  输出嵌入（偏移一位）+ 位置编码
  → 带掩蔽的多头自注意力 → Add & Norm
  → 编码器-解码器注意力（K、V 来自编码器输出）
  → Add & Norm → 前馈网络 → Add & Norm
输出端：Linear → Softmax → 下一词概率
```

### 3.2 注意力

注意力函数可以描述为**将一个查询（query）与一组键-值对（key-value pairs）映射到一个输出**，其中查询、键、值和输出都是向量。输出被计算为值的加权和，其中分配给每个值的权重由查询与相应键的兼容性函数（compatibility function）计算。

#### 3.2.1 缩放点积注意力

我们把本文的注意力称为"**缩放点积注意力**"（Scaled Dot-Product Attention）（图 2）。输入包括维度为 d_k 的查询与键、维度为 d_v 的值。我们计算查询与所有键的点积、每个除以 √d_k，再施加 softmax 函数得到值上的权重。

实践中我们同时对一组查询计算注意力函数，将其打包为矩阵 Q；键与值同样打包为矩阵 K 与 V。输出矩阵为：

**式（1）**　Attention(Q, K, V) = softmax(QK^T / √d_k) V

最常用的两种注意力函数是加性注意力（additive attention）[2] 与点积（乘性）注意力。点积注意力与我们的算法相同，只是缺少 1/√d_k 的缩放因子。加性注意力用带一个隐藏层的前馈网络计算兼容性函数。虽然二者理论复杂度相似，但点积注意力在实践中**快得多且更省空间**，因为它可以用高度优化的矩阵乘法代码实现。

在 d_k 较小时两种机制表现相近；d_k 较大时，不加缩放的点积注意力劣于加性注意力 [3]。我们怀疑对较大的 d_k，点积的量级变大，把 softmax 推入梯度极小的区域 [^注4]。为抵消这一效应，我们将点积缩放 1/√d_k。

> [^注4] 为说明点积为何变大：设 q 与 k 的各分量是均值 0、方差 1 的独立随机变量，则点积 q·k = Σ_{i=1}^{d_k} q_i k_i 的均值为 0、方差为 d_k。

**【图 2：结构化转写】**
- **左：缩放点积注意力**——输入 Q、K、V → MatMul（QK^T）→ Scale（÷√d_k）→ [Mask（可选，将非法连接置 −∞）] → SoftMax → MatMul（×V）→ 输出。
- **右：多头注意力**——输入 V、K、Q → 线性投影（h 份并行）→ 缩放点积注意力 ×h → 拼接（Concat）→ 线性层 → 输出。

#### 3.2.2 多头注意力

与用 d_model 维的键、值和查询执行单一注意力函数不同，我们发现将查询、键和值用**不同的、可学习的线性投影**分别投影 h 次（到 d_k、d_k、d_v 维）是有益的。在这些投影后的查询、键和值上并行执行注意力函数，得到 d_v 维的输出值；将其拼接并再次投影，得到最终值，如图 2 所示。

**MultiHead(Q, K, V) = Concat(head_1, …, head_h) W^O**

其中　head_i = Attention(QW_i^Q, KW_i^K, VW_i^V)

投影为参数矩阵 W_i^Q ∈ R^{d_model×d_k}、W_i^K ∈ R^{d_model×d_k}、W_i^V ∈ R^{d_model×d_v}，以及 W^O ∈ R^{h·d_v×d_model}。

**多头注意力允许模型在不同位置联合关注不同表示子空间的信息**。若只有单个注意力头，平均化会抑制这一点。

本文采用 h = 8 个并行注意力层（头）。对每个头使用 d_k = d_v = d_model/h = 64。由于每头维度降低，**总计算成本与全维度的单头注意力相似**。

#### 3.2.3 注意力在本模型中的三种应用

Transformer 以三种不同方式使用多头注意力：

- 在"**编码器-解码器注意力**"层中，查询来自前一个解码器层，记忆键与值来自编码器的输出。这使解码器的每个位置都能关注输入序列的所有位置。这模仿了 seq2seq 模型（如 [31, 2, 8]）中典型的编码器-解码器注意力机制。
- 编码器包含**自注意力层**。在自注意力层中，所有键、值和查询来自同一处——此处即编码器前一层的输出。编码器的每个位置可以关注编码器前一层的所有位置。
- 类似地，解码器中的自注意力层允许解码器的每个位置关注解码器中直至并包括该位置的所有位置。我们需要**阻止解码器中的左向信息流以保持自回归性质**。这在缩放点积注意力内部实现：将 softmax 输入中对应非法连接的所有值掩蔽（置为 −∞）。见图 2。

### 3.3 逐位置前馈网络

除注意力子层外，编码器与解码器的每层还包含一个全连接前馈网络，**独立且相同地**施加于每个位置。它由两次线性变换及中间的 ReLU 激活组成。

**式（2）**　FFN(x) = max(0, xW_1 + b_1)W_2 + b_2

不同位置的线性变换相同，但层与层之间使用不同参数。另一种描述是：两个核大小为 1 的卷积。输入输出维度为 d_model = 512，内层维度为 d_ff = 2048。

### 3.4 嵌入与 Softmax

与其他序列转导模型类似，我们用可学习嵌入把输入输出 token 转为 d_model 维向量；用惯常的可学习线性变换与 softmax 函数把解码器输出转为预测的下一 token 概率。本模型中，**两个嵌入层与 pre-softmax 线性变换共享同一权重矩阵**（类似 [24]）。在嵌入层中，我们将这些权重乘以 √d_model。

### 3.5 位置编码

由于模型不含循环与卷积，为利用序列的顺序，必须注入 token 相对或绝对位置的某种信息。为此我们在编码器与解码器堆叠底部向输入嵌入加"**位置编码**"（positional encodings）。位置编码与嵌入维度相同（d_model），二者可以相加。位置编码有多种选择，可学习的与固定的都有 [8]。

本工作使用不同频率的正弦与余弦函数：

PE_{(pos, 2i)} = sin(pos / 10000^{2i/d_model})
PE_{(pos, 2i+1)} = cos(pos / 10000^{2i/d_model})

其中 pos 是位置、i 是维度。即位置编码的每个维度对应一个正弦波，波长从 2π 到 10000·2π 形成**几何级数**。选这个函数是因为我们推测它能让模型轻松学会按相对位置关注——对任意固定偏移 k，PE_{pos+k} 可表示为 PE_pos 的线性函数。

我们也实验了用可学习位置嵌入 [8] 替代，发现两个版本结果几乎相同（见表 3 行 (E)）。选正弦版本是因为它可能让模型**外推到比训练中遇到的更长的序列长度**。

## 4 为什么用自注意力

本节将自注意力层与常用于映射一个变长符号表示序列 (x_1, …, x_n) 到等长序列 (z_1, …, z_n)（x_i, z_i ∈ R^d，如典型序列转导编码器或解码器中的一个隐层）的循环层与卷积层做多方面比较。促使我们使用自注意力的考量有三项：

- 每层的总计算复杂度；
- 可并行化的计算量，以**最少串行操作数**衡量；
- 网络中**长程依赖间的路径长度**。学习长程依赖是许多序列转导任务的关键挑战；影响学习此类依赖能力的关键因素之一是前向与反向信号在网络中必须穿越的路径长度。任意输入输出位置组合间的路径越短，长程依赖越易学 [11]。

**表 1：不同层类型的最大路径长度、每层复杂度与最少串行操作数**（n 为序列长度、d 为表示维度、k 为卷积核大小、r 为受限自注意力的邻域大小）

| 层类型 | 每层复杂度 | 串行操作数 | 最大路径长度 |
|---|---|---|---|
| 自注意力 | O(n²·d) | O(1) | O(1) |
| 循环 | O(n·d²) | O(n) | O(n) |
| 卷积 | O(k·n·d²) | O(1) | O(log_k(n)) |
| 受限自注意力 | O(r·n·d) | O(1) | O(n/r) |

如表 1 所示，自注意力层以常数个串行操作连接所有位置，而循环层需要 O(n) 个串行操作。计算复杂度上，当序列长度 n 小于表示维度 d 时自注意力层快于循环层——机器翻译最先进模型所用的句子表示（如 word-piece [31] 与 byte-pair [25] 表示）大多如此。为改善甚长序列任务的计算表现，自注意力可以限制为只考虑以相应输出位置为中心、大小为 r 的输入邻域，这会使最大路径长度增至 O(n/r)。我们计划在未来工作中进一步研究该方法。

核宽 k < n 的单卷积层不能连接所有输入输出位置对。要做到这一点需要 O(n/k) 个连续核卷积层（dilated 卷积则需 O(log_k(n)) 层 [15]），加大了网络中任意两位置间最长路径。卷积层通常比循环层贵 k 倍；**可分离卷积**（separable convolutions）[6] 大幅降低复杂度至 O(k·n·d + n·d²)。然而即便 k = n，可分离卷积的复杂度也等于一个自注意力层加一个逐位置前馈层的组合——正是我们模型采用的方案。

作为附带收益，自注意力可以产出**更可解释的模型**。我们检视了模型的注意力分布并在附录中展示与讨论示例：不仅各个注意力头明显学到执行不同任务，许多头还表现出与句子句法和语义结构相关的行为。

## 5 训练

### 5.1 训练数据与批处理

我们在标准 WMT 2014 英德数据集（约 450 万句对）上训练。句子用 byte-pair 编码 [3]，共享源-目标词表约 37000 个 token。英法任务用显著更大的 WMT 2014 英法数据集（3600 万句），token 切分为 32000 word-piece 词表 [31]。句对按近似序列长度分批。每个训练批包含约 25000 个源 token 与 25000 个目标 token 的句对集合。

### 5.2 硬件与日程

我们在一台 8 块 NVIDIA P100 GPU 的机器上训练。按全文所述超参数的 base 模型每步约 0.4 秒，共训练 100,000 步（12 小时）。big 模型（表 3 末行）每步 1.0 秒，训练 300,000 步（3.5 天）。

### 5.3 优化器

我们用 Adam 优化器 [17]（β_1 = 0.9、β_2 = 0.98、ϵ = 10⁻⁹），训练过程中按以下公式变化学习率：

**式（3）**　lrate = d_model^{−0.5} · min(step_num^{−0.5}, step_num · warmup_steps^{−1.5})

即前 warmup_steps 步学习率线性上升，此后按步数倒数平方根成比例下降。我们取 warmup_steps = 4000。

### 5.4 正则化

训练中使用三种正则化：

**残差 Dropout**：我们在每个子层输出与子层输入相加并归一化之前对其施加 dropout [27]。此外，对编码器与解码器堆叠中嵌入与位置编码之和也施加 dropout。base 模型的比率 P_drop = 0.1。

**标签平滑**：训练中采用值 ϵ_ls = 0.1 的标签平滑（label smoothing）[30]。这会损害困惑度（模型学得更不确定），但提升准确率与 BLEU 分数。

## 6 结果

### 6.1 机器翻译

WMT 2014 英德任务上，big Transformer（表 2 中 Transformer (big)）超过此前最佳模型（含集成模型）2.0 BLEU 以上，树立 28.4 的新纪录。该模型配置见表 3 末行，在 8 块 P100 GPU 上训练 3.5 天。**即便是我们的 base 模型也超过所有已发表模型与集成模型，且训练成本只及有竞争力模型的一小部分。**

WMT 2014 英法任务上，big 模型达到 41.0 BLEU，超过所有已发表单模型，训练成本不到此前最佳模型的 1/4。英法 big 模型的 dropout 率用 P_drop = 0.1（而非 0.3）。

base 模型用最后 5 个检查点（每 10 分钟存一次）平均得到的单模型；big 模型平均最后 20 个检查点。推理用束搜索（beam = 4、长度惩罚 α = 0.6 [31]），这些超参数在开发集上实验选定。推理时最大输出长度设为输入长度 + 50，可能时提前终止 [31]。

**表 2：Transformer 在 newstest2014 英德与英法上以一小部分训练成本取得超过此前最先进模型的 BLEU 分数**

| 模型 | EN-DE BLEU | EN-FR BLEU | EN-DE 训练成本 (FLOPs) | EN-FR 训练成本 (FLOPs) |
|---|---|---|---|---|
| ByteNet [15] | 23.75 | — | — | — |
| Deep-Att + PosUnk [32] | — | 39.2 | — | 1.0·10²⁰ |
| GNMT + RL [31] | 24.6 | 39.92 | 2.3·10¹⁹ | 1.4·10²⁰ |
| ConvS2S [8] | 25.16 | 40.46 | 9.6·10¹⁸ | 1.5·10²⁰ |
| MoE [26] | 26.03 | 40.56 | 2.0·10¹⁹ | 1.2·10²⁰ |
| Deep-Att + PosUnk Ensemble [32] | — | 40.4 | — | 8.0·10²⁰ |
| GNMT + RL Ensemble [31] | 26.30 | 41.16 | 1.8·10²⁰ | 1.1·10²¹ |
| ConvS2S Ensemble [8] | 26.36 | 41.29 | 7.7·10¹⁹ | 1.2·10²¹ |
| **Transformer（base）** | **27.3** | 38.1 | **3.3·10¹⁸** | — |
| **Transformer（big）** | **28.4** | **41.0** | **2.3·10¹⁹** | — |

> 训练成本估计方法：训练时间 × GPU 数 × 每块 GPU 的持续单精度浮点算力估计值 [^注5]（K80、K40、M40、P100 分别取 2.8、3.7、6.0、9.5 TFLOPS）。

### 6.2 模型变体

为评估 Transformer 不同组件的重要性，我们以多种方式改变 base 模型，在英德开发集 newstest2013 上测量表现变化。束搜索同前节，但不做检查点平均。结果见表 3。

**表 3：Transformer 架构变体**（未列出的值与 base 模型相同；均在英德开发集 newstest2013 上测得；所列困惑度为按 byte-pair 编码的每 word-piece 困惑度，不应与每词困惑度比较）

| 变体 | N | d_model | d_ff | h | d_k | d_v | P_drop | ϵ_ls | 训练步数 | 训练 PPL (dev) | BLEU (dev) | 参数量 ×10⁶ |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| base | 6 | 512 | 2048 | 8 | 64 | 64 | 0.1 | 0.1 | 100K | 4.92 | 25.8 | 65 |
| (A) | | | | 1 | 512 | 512 | | | | 5.29 | 24.9 | |
| | | | | 4 | 128 | 128 | | | | 5.00 | 25.5 | |
| | | | | 16 | 32 | 32 | | | | 4.91 | 25.8 | |
| | | | | 32 | 16 | 16 | | | | 5.01 | 25.4 | |
| (B) | | | | 8 | 16 | 16 | | | | 5.16 | 25.1 | 58 |
| | | | | 8 | 32 | 32 | | | | 5.01 | 25.4 | 60 |
| (C) | 2 | | | | | | | | | 6.11 | 23.7 | 36 |
| | 4 | | | | | | | | | 5.19 | 25.3 | 50 |
| | 8 | | | | | | | | | 4.88 | 25.5 | 80 |
| | | 256 | | 8 | 32 | 32 | | | | 5.75 | 24.5 | 28 |
| | | 1024 | | 8 | 128 | 128 | | | | 4.66 | 26.0 | 168 |
| | | | 1024 | | | | | | | 5.12 | 25.4 | 53 |
| | | | 4096 | | | | | | | 4.75 | 26.2 | 90 |
| (D) | | | | | | 0.0 | | | 5.77 | 24.6 | |
| | | | | | | 0.2 | | | 4.95 | 25.5 | |
| | | | | | | | 0.0 | | 4.67 | 25.3 | |
| | | | | | | | 0.2 | | 5.47 | 25.7 | |
| (E) 用位置嵌入替代正弦 | | | | | | | | | 4.92 | 25.7 | |
| big | 6 | 1024 | 4096 | 16 | | | 0.3 | | 300K | 4.33 | 26.4 | 213 |

表 3 行 (A)：在计算量恒定的前提下（见 3.2.2 节）改变注意力头数与键值维度。**单头注意力比最佳设置差 0.9 BLEU，头数太多质量也会下降**。行 (B)：减小注意力键维度 d_k 有损质量，表明判断兼容性并不容易，比点积更精细的兼容性函数可能有益。行 (C)、(D)：如预期，更大的模型更好，dropout 对避免过拟合非常有帮助。行 (E)：用可学习位置嵌入 [8] 替代正弦位置编码，结果与 base 模型几乎相同。

## 7 结论

本工作提出了 **Transformer——第一个完全基于注意力的序列转导模型**，用多头自注意力取代编码器-解码器架构中最常用的循环层。

在翻译任务上，Transformer 的训练显著快于基于循环或卷积层的架构。在 WMT 2014 英德与英法两个任务上都达到新的最先进水平；前者上我们的最佳模型甚至超过所有已发表的集成模型。

我们对注意力模型的未来感到兴奋，计划将其应用于其他任务：把 Transformer 扩展到输入输出模态不限于文本的问题、研究局部受限注意力机制以高效处理图像、音频、视频等大型输入输出。让生成过程不那么串行是我们的另一个研究目标。

训练与评估代码见 https://github.com/tensorflow/tensor2tensor 。

## 致谢

感谢 Nal Kalchbrenner 与 Stephan Gouws 富有成效的评论、修正与启发。

---

## 参考文献（原文照录）

- [1] Jimmy Lei Ba, Jamie Ryan Kiros, and Geoffrey E Hinton. Layer normalization. arXiv preprint arXiv:1607.06450, 2016.
- [2] Dzmitry Bahdanau, Kyunghyun Cho, and Yoshua Bengio. Neural machine translation by jointly learning to align and translate. CoRR, abs/1409.0473, 2014.
- [3] Denny Britz, Anna Goldie, Minh-Thang Luong, and Quoc V. Le. Massive exploration of neural machine translation architectures. CoRR, abs/1703.03906, 2017.
- [4] Jianpeng Cheng, Li Dong, and Mirella Lapata. Long short-term memory-networks for machine reading. arXiv preprint arXiv:1601.06733, 2016.
- [5] Kyunghyun Cho, Bart van Merrienboer, Caglar Gulcehre, Fethi Bougares, Holger Schwenk, and Yoshua Bengio. Learning phrase representations using rnn encoder-decoder for statistical machine translation. CoRR, abs/1406.1078, 2014.
- [6] Francois Chollet. Xception: Deep learning with depthwise separable convolutions. arXiv preprint arXiv:1610.02357, 2016.
- [7] Junyoung Chung, Çaglar Gülçehre, Kyunghyun Cho, and Yoshua Bengio. Empirical evaluation of gated recurrent neural networks on sequence modeling. CoRR, abs/1412.3555, 2014.
- [8] Jonas Gehring, Michael Auli, David Grangier, Denis Yarats, and Yann N. Dauphin. Convolutional sequence to sequence learning. arXiv preprint arXiv:1705.03122v2, 2017.
- [9] Alex Graves. Generating sequences with recurrent neural networks. arXiv preprint arXiv:1308.0850, 2013.
- [10] Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun. Deep residual learning for image recognition. In Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition, pages 770–778, 2016.
- [11] Sepp Hochreiter, Yoshua Bengio, Paolo Frasconi, and Jürgen Schmidhuber. Gradient flow in recurrent nets: the difficulty of learning long-term dependencies, 2001.
- [12] Sepp Hochreiter and Jürgen Schmidhuber. Long short-term memory. Neural computation, 9(8):1735–1780, 1997.
- [13] Rafal Jozefowicz, Oriol Vinyals, Mike Schuster, Noam Shazeer, and Yonghui Wu. Exploring the limits of language modeling. arXiv preprint arXiv:1602.02410, 2016.
- [14] Łukasz Kaiser and Ilya Sutskever. Neural GPUs learn algorithms. In International Conference on Learning Representations (ICLR), 2016.
- [15] Nal Kalchbrenner, Lasse Espeholt, Karen Simonyan, Aaron van den Oord, Alex Graves, and Koray Kavukcuoglu. Neural machine translation in linear time. arXiv preprint arXiv:1610.10099v2, 2017.
- [16] Yoon Kim, Carl Denton, Luong Hoang, and Alexander M. Rush. Structured attention networks. In International Conference on Learning Representations, 2017.
- [17] Diederik Kingma and Jimmy Ba. Adam: A method for stochastic optimization. In ICLR, 2015.
- [18] Oleksii Kuchaiev and Boris Ginsburg. Factorization tricks for LSTM networks. arXiv preprint arXiv:1703.10722, 2017.
- [19] Zhouhan Lin, Minwei Feng, Cicero Nogueira dos Santos, Mo Yu, Bing Xiang, Bowen Zhou, and Yoshua Bengio. A structured self-attentive sentence embedding. arXiv preprint arXiv:1703.03130, 2017.
- [20] Samy Bengio Łukasz Kaiser. Can active memory replace attention? In Advances in Neural Information Processing Systems, (NIPS), 2016.
- [21] Minh-Thang Luong, Hieu Pham, and Christopher D Manning. Effective approaches to attention-based neural machine translation. arXiv preprint arXiv:1508.04025, 2015.
- [22] Ankur Parikh, Oscar Täckström, Dipanjan Das, and Jakob Uszkoreit. A decomposable attention model. In Empirical Methods in Natural Language Processing, 2016.
- [23] Romain Paulus, Caiming Xiong, and Richard Socher. A deep reinforced model for abstractive summarization. arXiv preprint arXiv:1705.04304, 2017.
- [24] Ofir Press and Lior Wolf. Using the output embedding to improve language models. arXiv preprint arXiv:1608.05859, 2016.
- [25] Rico Sennrich, Barry Haddow, and Alexandra Birch. Neural machine translation of rare words with subword units. arXiv preprint arXiv:1508.07909, 2015.
- [26] Noam Shazeer, Azalia Mirhoseini, Krzysztof Maziarz, Andy Davis, Quoc Le, Geoffrey Hinton, and Jeff Dean. Outrageously large neural networks: The sparsely-gated mixture-of-experts layer. arXiv preprint arXiv:1701.06538, 2017.
- [27] Nitish Srivastava, Geoffrey E Hinton, Alex Krizhevsky, Ilya Sutskever, and Ruslan Salakhutdinov. Dropout: a simple way to prevent neural networks from overfitting. Journal of Machine Learning Research, 15(1):1929–1958, 2014.
- [28] Sainbayar Sukhbaatar, arthur szlam, Jason Weston, and Rob Fergus. End-to-end memory networks. In C. Cortes, N. D. Lawrence, D. D. Lee, M. Sugiyama, and R. Garnett, editors, Advances in Neural Information Processing Systems 28, pages 2440–2448. Curran Associates, Inc., 2015.
- [29] Ilya Sutskever, Oriol Vinyals, and Quoc VV Le. Sequence to sequence learning with neural networks. In Advances in Neural Information Processing Systems, pages 3104–3112, 2014.
- [30] Christian Szegedy, Vincent Vanhoucke, Sergey Ioffe, Jonathon Shlens, and Zbigniew Wojna. Rethinking the inception architecture for computer vision. CoRR, abs/1512.00567, 2015.
- [31] Yonghui Wu, Mike Schuster, Zhifeng Chen, Quoc V Le, Mohammad Norouzi, Wolfgang Macherey, Maxim Krikun, Yuan Cao, Qin Gao, Klaus Macherey, et al. Google's neural machine translation system: Bridging the gap between human and machine translation. arXiv preprint arXiv:1609.08144, 2016.
- [32] Jie Zhou, Ying Cao, Xuguang Wang, Peng Li, and Wei Xu. Deep recurrent models with fast-forward connections for neural machine translation. CoRR, abs/1606.04199, 2016.

---

## 术语速查表（中英对照）

| 英文 | 中文 | 说明 |
|---|---|---|
| sequence transduction | 序列转导 | 输入序列→输出序列的映射任务 |
| self-attention / intra-attention | 自注意力 | 序列内部位置间相互关注的机制 |
| scaled dot-product attention | 缩放点积注意力 | 本文核心，式 (1) |
| multi-head attention | 多头注意力 | h 份并行投影注意力 |
| query / key / value | 查询 / 键 / 值 | 注意力三元组 |
| additive attention | 加性注意力 | Bahdanau 注意力 |
| auto-regressive | 自回归 | 生成时消费已生成的符号 |
| residual connection | 残差连接 | x + Sublayer(x) |
| layer normalization | 层归一化 | LayerNorm |
| position-wise feed-forward network | 逐位置前馈网络 | FFN 子层 |
| positional encoding | 位置编码 | 正弦/余弦几何级数 |
| masking | 掩蔽 | 防止解码器左向信息流 |
| beam search | 束搜索 | 解码策略 |
| label smoothing | 标签平滑 | ϵ_ls = 0.1 |
| byte-pair encoding (BPE) | 字节对编码 | 子词切分 |
| word-piece | 词片 | GNMT 词表方案 |
| maximum path length | 最大路径长度 | 表 1 的可学习性指标 |
| separable convolution | 可分离卷积 | 复杂度对照 |
| per-layer complexity | 每层复杂度 | O(n²·d) vs O(n·d²) |
| checkpoint averaging | 检查点平均 | base 取 5 个、big 取 20 个 |
| heldout / dev set | 保留集 / 开发集 | newstest2013 |

## 与三项实验的关联

1. **e1 / e2 / e3 公共底座**：四模型矩阵（Qwen2.5-3B/7B + Qwen3-VL-4B/8B）全部构建在本文的编码器-解码器架构与多头自注意力之上。表 3 行 (A) 的"头数-质量"关系（8 头最优、太多下降）是四模型跨规模比较时注意力容量差异的原始参照。
2. **注意力钩子（attention hooks）**：§4 末尾"自注意力可产出更可解释的模型、各头学到不同任务"是本课题用 attention hooks 抓取注意力信号的正当性原点——抓取的对象正是本文定义的 softmax(QK^T/√d_k) 权重分布。
3. **RT/TTFT 与复杂度**：表 1 的 O(n²·d) 每层复杂度与"n < d 时快于循环层"的论证，是 TTFT~kv_len 回归（R²=0.95-0.99）的理论背景——自注意力的常数次操作数使其前向延迟对序列长度（kv_len）的依赖不同于 RNN 的 O(n) 串行链。
