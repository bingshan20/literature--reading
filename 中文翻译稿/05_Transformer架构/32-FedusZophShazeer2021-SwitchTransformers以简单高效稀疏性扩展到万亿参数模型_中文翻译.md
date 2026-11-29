# Switch Transformers：以简单高效的稀疏性扩展到万亿参数模型

> **Switch Transformers: Scaling to Trillion Parameter Models with Simple and Efficient Sparsity**
> William Fedus*, Barret Zoph*, Noam Shazeer（Google, Mountain View, CA）
> *Journal of Machine Learning Research* 23 (2022) 1–40. 提交 8/21；修回 3/22；录用发表 4/22。
> 编辑：Alexander Clark。*同等贡献。
>
> **译注**：本文是稀疏专家模型（Mixture-of-Experts, MoE）谱系的现代奠基文献之一——将 top-k 路由简化为 top-1（"Switch"层），首次实现 bfloat16 精度下稳定训练大规模稀疏模型，并扩展到 1.6 万亿参数。作者之一 Noam Shazeer 亦是 #29《Attention is All You Need》与 #31《GLU 变体》的作者，本文表 9 中 Switch 模型全部采用 FFN GEGLU（即 #31 的成果）。文中 5.6 节的 Switch-C / Switch-XXL 双模型设计与 7 节的 FAQ 式讨论（"不就是参数多吗？——对，而且是刻意设计的！"）均为方法论精品。

---

## 摘要

深度学习中，模型通常对所有输入复用同一套参数。混合专家（Mixture-of-Experts, MoE）模型反其道而行之，为每个输入样本**选择不同的参数**。其结果是一个**稀疏激活**的模型——参数数量惊人，但计算成本恒定。然而，尽管 MoE 已取得若干显著成功，其广泛采用一直受制于复杂性、通信成本与训练不稳定。我们通过引入 **Switch Transformer** 来解决这些问题：简化 MoE 路由算法、设计通信与计算成本降低的直观改进模型。我们提出的训练技术缓解了不稳定性，并首次展示大型稀疏模型可以用更低精度（bfloat16）格式训练。我们基于 T5-Base 与 T5-Large（Raffel et al., 2019）设计模型，在相同计算资源下获得最高 **7 倍**的预训练加速。这些改进同样延伸到多语言场景：在全部 101 种语言上相对 mT5-Base 取得增益。最后，我们在"Colossal Clean Crawled Corpus"（C4）上预训练最高达**一万亿参数**的模型，将语言模型的现有规模推进一步，相对 T5-XXL 实现 4 倍加速。

**关键词**：混合专家、自然语言处理、稀疏性、大规模机器学习、分布式计算

> 脚注 1（原文脚注 1/2 合并）：Switch Transformer 的 JAX 代码与全部模型检查点见 https://github.com/google-research/t5x ；TensorFlow 代码见 https://github.com/tensorflow/mesh/blob/master/mesh_tensorflow/transformer/moe.py 。

---

## 1 引言

大规模训练一直是通往灵活强大神经语言模型的有效路径（Radford et al., 2018; Kaplan et al., 2020; Brown et al., 2020）。简单架构——辅以充裕的计算预算、数据集规模与参数量——胜过更复杂的算法（Sutton, 2019）。Radford et al. (2018)、Raffel et al. (2019)、Brown et al. (2020) 所采用的路径是扩大**稠密激活** Transformer（Vaswani et al., 2017）的模型尺寸。这虽然有效，但计算上也极其昂贵（Strubell et al., 2019）。受模型规模成功的启发、同时追求更高的计算效率，我们转而提出一种**稀疏激活的专家模型**：Switch Transformer。在我们的设计中，稀疏性来自为每个输入样本只激活神经网络权重的**一个子集**。

**图 1**：Switch Transformer 的扩展性与样本效率。左图：专家数递增（越来越稀疏）的 Switch Transformer 的扩展特性。右图：相同计算预算下 Switch Transformer 与 T5（Raffel et al., 2019）模型的负对数困惑度对比。（左图横轴为稀疏模型参数量 10⁹–10¹⁰，纵轴为测试损失 4.8–6.0，专家数从 1e 到 256e 一致改善；右图横轴为训练步数 0–4×10⁵，Switch-Base 128e/64e/32e/16e 各曲线均在 T5-Base 之上。）

稀疏训练是研究与工程的活跃领域（Gray et al., 2017; Gale et al., 2020），但时至今日，机器学习库与硬件加速器仍以稠密矩阵乘法为中心。为获得高效的稀疏算法，我们从混合专家（MoE）范式（Jacobs et al., 1991; Jordan and Jacobs, 1994; Shazeer et al., 2017）出发并加以**简化**，以收获训练稳定性与计算收益。MoE 模型在机器翻译上已有显著成功（Shazeer et al., 2017, 2018; Lepikhin et al., 2020），但其广泛采用受阻于复杂性、通信成本与训练不稳定。

我们解决了这些问题，并进一步超越翻译，发现这类算法在自然语言领域具有广泛价值。我们在多样化的自然语言任务与 NLP 三种训练范式（预训练、微调、多任务训练）上测得更优的扩展特性。虽然本文聚焦规模，我们同样表明 Switch Transformer 架构不仅在超级计算机领域出色，在仅有少量计算核心时同样有益。此外，我们的大型稀疏模型可被**蒸馏**（Hinton et al., 2015）为小型稠密版本，同时保留稀疏模型质量增益的 30%。我们的贡献如下：

- **Switch Transformer 架构**：对混合专家的简化与改进。
- **扩展特性**及与强力调优的 T5 模型（Raffel et al., 2019）的基准对比：在每 token FLOPS 相同的前提下测得 **7 倍以上**预训练加速。并进一步表明，即使在有限计算资源下（少至两个专家）改进依然成立。
- 稀疏预训练模型与专项微调模型向小型稠密模型的**成功蒸馏**：模型尺寸最高缩减 99%，同时保留大型稀疏教师 30% 的质量增益。
- **改进的预训练与微调技术**：(1) 选择性精度训练，使低精度 bfloat16 训练成为可能；(2) 一种初始化方案，可扩展到更多专家数；(3) 增强的专家正则化，改进稀疏模型微调与多任务训练。
- **多语言数据**上的预训练收益测量：全部 101 种语言上均获普遍改进，其中 91% 的语言相对 mT5 基线（Xue et al., 2020）获益 4 倍以上加速。
- **模型规模的推进**：高效组合数据、模型与专家并行，创建最高一万亿参数的模型，将强力调优的 T5-XXL 基线预训练速度提高 4 倍。

## 2 Switch Transformer

Switch Transformer 的指导性设计原则：以**简单且计算高效**的方式最大化 Transformer 模型（Vaswani et al., 2017）的参数量。规模收益已在 Kaplan et al. (2020) 中被详尽研究，揭示了模型尺寸、数据集规模与计算预算的幂律扩展特性。重要的是，该工作主张在相对较少的数据上训练大模型是计算最优的路径。

遵循这些结果，我们研究**第四根轴**：在保持每样本浮点运算量（FLOPs）恒定的同时增加参数量。我们的假设是：**参数量——独立于总计算量——是一条单独重要的扩展轴**。我们通过设计一个稀疏激活的模型来实现这一点，它高效利用为稠密矩阵乘法设计的硬件（如 GPU 与 TPU）。我们的工作聚焦 TPU 架构，但这类模型同样可在 GPU 集群上训练。在我们的分布式训练设置中，稀疏激活层把不同权重切分到不同设备上。因此，**模型权重随设备数增加而增加**，同时保持每台设备可管理的内存与计算足迹。

**图 2**（结构图解）：Switch Transformer 编码器块示意。我们将 Transformer 中的稠密前馈网络（FFN）层替换为稀疏的 Switch FFN 层（浅蓝色）。该层对序列中的各 token 独立操作。图中示意两个 token（x₁ = "More" 与 x₂ = "Parameters"）被路由（实线）到四个 FFN 专家，路由器对每个 token 独立路由。Switch FFN 层返回所选 FFN 的输出乘以路由器门值（虚线：p = 0.65 / p = 0.8）。

### 2.1 简化稀疏路由

**混合专家路由（MoE Routing）**。Shazeer et al. (2017) 提出了自然语言混合专家层：以 token 表示 x 为输入，将其路由到从 N 个专家 {Eᵢ(x)}ᵢ₌₁ᴺ 中选出的最佳 top-k 个。路由变量 W_r 产生 logits h(x) = W_r·x，经 softmax 在该层可用的 N 个专家上归一化。专家 i 的门值为：

$$p_i(x) = \frac{e^{h(x)_i}}{\sum_{j}^{N} e^{h(x)_j}} \tag{1}$$

选出 top-k 个门值用于路由 token x。若 T 为选中的 top-k 索引集合，则该层输出为各专家对该 token 计算按门值的线性加权组合：

$$y = \sum_{i \in T} p_i(x) E_i(x) \tag{2}$$

**Switch 路由：重新思考混合专家**。Shazeer et al. (2017) 曾推测路由到 k > 1 个专家是必要的，否则路由函数得不到非平凡梯度。作者的直觉是：若不能比较至少两个专家，学不会路由。Ramachandran and Le (2018) 进一步研究 top-k 决策，发现对含大量路由层的模型，低层的更高 k 值很重要。**与这些想法相反**，我们采用简化策略：**只路由到单个专家**。我们表明这一简化保留了模型质量、降低了路由计算且效果更好。这个 k = 1 路由策略后文称为 **Switch 层**。注意对 MoE 与 Switch 路由，式 2 中的门值 pᵢ(x) 都保证了路由器的可微性。

Switch 层的收益有三重：(1) **路由计算减少**——每个 token 只路由到单个专家；(2) 每个专家的批量（专家容量）**至少减半**，因为每个 token 只被路由到一个专家；(3) **路由实现简化、通信成本降低**。图 3 展示了不同容量因子下的路由示例。

**图 3**（结构图解）：token 路由动态示意。每个专家处理由容量因子调制的固定批量。每个 token 被路由到路由概率最高的专家，但每个专家的固定批量为 (总 token 数 / 专家数) × 容量因子。若 token 分派不均，某些专家将**溢出**（红色虚线标示），这些 token 不会被该层处理。更大的容量因子缓解溢出问题，但也增加计算与通信成本（以填充的白色/空槽位表示）。术语：**专家（Experts）**切分在设备上、各有独立参数、执行标准前馈计算；**专家容量（Expert Capacity）**为每个专家的批量，按 (每批 token 数 / 专家数) × 容量因子 计算；**容量因子（Capacity Factor）**用于计算专家容量，专家容量提供额外缓冲以缓解路由中的 token 溢出。

### 2.2 高效稀疏路由

我们使用 Mesh-TensorFlow（MTF）（Shazeer et al., 2018）——一个语义与 API 类似 TensorFlow（Abadi et al., 2016）的库，便于高效的分布式数据与模型并行架构。它将物理核心集合抽象为逻辑处理器网格，张量与计算可按命名维度切分，便于模型按维度划分。我们的模型以 TPU 为设计对象（TPU 要求静态声明尺寸）。下面描述分布式 Switch Transformer 实现。

> 脚注 3：技术性描述见 2.2 节。

**分布式 Switch 实现**。我们所有张量形状在编译时静态确定，但计算因训练与推理时的路由决策而**动态**。由此产生的一个重要技术考量是专家容量的设置。专家容量——每个专家计算的 token 数——按批内 token 数均分给各专家、再乘以容量因子扩张：

$$\text{expert capacity} = \left(\frac{\text{tokens per batch}}{\text{number of experts}}\right) \times \text{capacity factor} \tag{3}$$

容量因子大于 1.0 创建额外缓冲，以应对 token 在专家间不完美均衡的情形。若过多 token 被路由到某一专家（后称**被丢弃的 token**，dropped tokens），则跳过计算、token 表示经残差连接直接传到下一层。但提高专家容量并非没有代价：过高的值造成计算与内存浪费。这一权衡见图 3。经验上我们发现，确保较低的 token 丢弃率对稀疏专家模型的扩展很重要。在我们全部实验中，未注意到 token 丢弃率（通常 < 1%）对专家数的依赖。使用系数足够大的辅助负载均衡损失（下一节）保证了良好的负载均衡。这些设计决策对模型质量与速度的影响见表 1。

**可微的负载均衡损失**。为鼓励专家间负载均衡，我们加入一个辅助损失（Shazeer et al., 2017, 2018; Lepikhin et al., 2020）。与 Shazeer et al. (2018)、Lepikhin et al. (2020) 一样，Switch Transformer 简化了 Shazeer et al. (2017) 中负载均衡与重要性加权损失分离的原设计。对每个 Switch 层，该辅助损失在训练中加到总模型损失上。给定 N 个专家（索引 i = 1..N）与含 T 个 token 的批次 B，辅助损失计算为向量 f 与 P 的缩放点积：

$$\text{loss} = \alpha \cdot N \cdot \sum_{i=1}^{N} f_i \cdot P_i \tag{4}$$

其中 fᵢ 是分派到专家 i 的 token 比例：

$$f_i = \frac{1}{T} \sum_{x \in B} \mathbb{1}\{\arg\max p(x) = i\} \tag{5}$$

Pᵢ 是分配给专家 i 的路由概率比例：

$$P_i = \frac{1}{T} \sum_{x \in B} p_i(x) \tag{6}$$

由于我们期望批内 token 在 N 个专家间均匀路由，两个向量的理想取值都是 1/N。式 4 的辅助损失鼓励均匀路由，因为它在均匀分布下最小。该目标也可微——P 向量可微而 f 向量不可微。最终损失乘以专家数 N，使损失在专家数变化时保持恒定：均匀路由下 Σᵢ(fᵢ·Pᵢ) = Σᵢ(1/N · 1/N) = 1/N。最后，超参数 α 是辅助损失的乘性系数；本文全程使用 α = 10⁻²，足够大以保证负载均衡、又足够小不至于压过主交叉熵目标。我们在 10⁻¹ 到 10⁻⁵（按 10 的幂）间扫描 α，发现 10⁻² 能快速均衡负载且不干扰训练损失。

> 脚注 2：一个易混淆之处：pᵢ(x) 是 token x 路由到专家 i 的概率；Pᵢ 是批 B 内全部 token 分给专家 i 的概率比例。

### 2.3 组装成型：Switch Transformer

我们对 Switch Transformer 的第一个检验从"Colossal Clean Crawled Corpus"（C4）（Raffel et al., 2019）上的预训练开始。预训练目标采用掩码语言建模（Taylor, 1953; Fedus et al., 2018; Devlin et al., 2018）——训练模型预测缺失 token。按 Raffel et al. (2019) 确定的最优设置，我们丢弃 15% token 并以单个哨兵 token 替换被掩码的序列。模型比较采用**负对数困惑度**。全文所有表格中 ↑ 表示该指标越高越好，↓ 相反。本文研究的全部模型比较见表 9。

表 1 给出 Switch Transformer 与 MoE Transformer 的正面对比。Switch Transformer 模型与 T5-Base **FLOP 匹配**（每 token 计算量相同）。MoE Transformer 采用 top-2 路由，两个专家各对每个 token 施加独立 FFN，因此其 FLOPS 更大。所有模型在相同硬件上训练相同步数。注意 MoE 模型容量因子从 2.0 降到 1.25 反而变慢（840 → 790），这出乎意料（脚注 5 详述）。

**表 1：Switch 对比 MoE 基准**（正面对比，衡量 Switch Transformer 相对 MoE Transformer 与 T5 稠密基线的每步与每时收益。质量以负对数困惑度衡量；"到达阈值时间"以到达任意选定的质量阈值 Neg. Log Perp. = −1.50 计。所有 MoE 与 Switch Transformer 模型用 128 个专家、每隔一个 FFN 层放专家。Switch-Base+ 把隐藏尺寸从 768 增至 896、头数从 14 增至 16，直到速度匹配 MoE 模型。所有模型以相同计算量（32 核）在相同硬件（TPUv3）上训练。注意所有模型都需要超过 100k 步才能达到 −1.50 的阈值。† T5-Base 在训练的 100k 步内未达到该负对数困惑度）：

| 模型 | 容量因子 | 质量@100k 步（↑） | 到达阈值时间（小时）（↓） | 速度（样本/秒） |
|---|---|---|---|---|
| T5-Base | — | −1.731 | 未达到 † | 1600 |
| T5-Large | — | −1.550 | 131.1 | 470 |
| MoE-Base | 2.0 | −1.547 | 68.7 | 840 |
| Switch-Base | 2.0 | −1.554 | 72.8 | 860 |
| MoE-Base | 1.25 | −1.559 | 80.7 | 790 |
| **Switch-Base** | **1.25** | **−1.553** | **65.0** | **910** |
| MoE-Base | 1.0 | −1.572 | 80.1 | 860 |
| **Switch-Base** | **1.0** | **−1.561** | **62.8** | **1000** |
| Switch-Base+ | 1.0 | **−1.534** | 67.6 | 780 |

表 1 三个关键发现：(1) **在速度—质量意义上，Switch Transformer 同时优于精心调优的稠密模型与 MoE Transformer**——固定计算量与墙上时钟时间下 Switch Transformer 取得最佳结果。(2) Switch Transformer 计算足迹小于 MoE 对应物。若增大其尺寸以匹配 MoE Transformer 的训练速度（Switch-Base+），它在每步意义上也超过所有 MoE 与稠密模型。(3) **Switch Transformer 在更低容量因子（1.0, 1.25）下表现更好**。更小的专家容量对应大规模模型场景——模型内存非常稀缺、容量因子要尽可能小。

> 脚注 4：该指标用自然对数（底为 e），单位为 nats。
> 脚注 5：注意速度测量同时是算法与实现细节的函数。Switch Transformer 相对 MoE 减少了必要计算（算法），但最终速度差异受低层优化（实现）影响。

### 2.4 改进的训练与微调技术

稀疏专家模型相对朴素 Transformer 可能引入训练困难。每层的硬切换（路由）决策可能导致不稳定。此外，bfloat16 等低精度格式（Wang and Kanwar, 2019）会加剧路由器 softmax 计算中的问题。我们在此描述训练困难及克服方法，以实现稳定且可扩展的训练。

**大型稀疏模型的选择性精度**。模型不稳定阻碍了高效 bfloat16 精度的使用，因此 Lepikhin et al. (2020) 的 MoE Transformer 全程用 float32 训练。但我们表明：只在模型的**局部**选择性地转换为 float32 精度，即可实现稳定性，且不产生 float32 张量的昂贵通信成本。该技术与现代混合精度训练策略一致——模型特定部分与梯度更新以更高精度执行（Micikevicius et al., 2017）。表 2 显示我们的方法达到与 bfloat16 训练几乎相同的速度，同时赋予 float32 的训练稳定性。

具体做法：把**路由器输入转为 float32 精度**。路由器函数以 token 为输入，产生用于专家计算选择与重组的分派（dispatch）与合并（combine）张量（细节见附录代码块 15）。重要的是，float32 精度只在路由器函数体内使用——只作用于该设备局部的计算。由于输出的 dispatch 与 combine 张量在函数末尾被转回 bfloat16 精度，**不会有昂贵的 float32 张量经 all-to-all 通信广播**，而我们仍享受 float32 带来的稳定性提升。

**表 2：选择性精度**（把局部路由操作转为 float32、其余保持 bfloat16，以在获得几乎与 bfloat16 相同速度的同时稳定模型。测量 32 专家模型在训练早期固定步数的质量与速度。float32 与选择性精度的 Switch-Base 呈现相近的学习动态）：

| 模型（精度） | 质量（↑） | 速度（样本/秒）（↑） |
|---|---|---|
| Switch-Base（float32） | −1.718 | 1160 |
| Switch-Base（bfloat16） | −3.780 [发散] | 1390 |
| Switch-Base（选择性精度） | −1.716 | 1390 |

**更小的参数初始化以稳定训练**。合适的初始化对深度学习训练至关重要，对 Switch Transformer 尤其如此。我们的权重矩阵初始化为截断正态分布：均值 µ = 0、标准差 σ = √(s/n)，其中 s 是尺度超参、n 是权重张量的输入单元数（如 fan-in）。

> 脚注 6：距均值超过两个标准差的值被重采样。

作为对不稳定性的额外补救，我们建议把默认 Transformer 初始化尺度 **s = 1.0 缩小 10 倍**。这在我们的实验中同时改进质量并降低训练失稳的可能性。表 3 测量了训练早期模型质量的改进与方差的降低。以负对数困惑度衡量，平均模型质量显著改善、跨运行的方差大幅降低。此外，同一初始化方案对跨越若干数量级的模型都广泛有效——从我们 223M 参数的基线到超过一万亿参数的巨型模型，同一方法均稳定训练。

**表 3：缩小初始化尺度提升稳定性**（32 专家模型在 3.5k 步后的质量均值与标准差，各 3 个随机种子）：

| 模型（初始化尺度） | 质量均值 | 质量标准差 |
|---|---|---|
| Switch-Base（0.1x-init） | −2.72 | 0.01 |
| Switch-Base（1.0x-init） | −3.60 | 0.68 |

**大稀疏模型的正则化**。本文遵循常见 NLP 做法：大语料预训练 + 小下游任务（如摘要、问答）微调。由于许多微调任务样本很少，**过拟合**是自然出现的问题。标准 Transformer 微调时，Raffel et al. (2019) 在每层使用 dropout（Srivastava et al., 2014）防过拟合。我们的 Switch Transformer 参数量显著多于 FLOP 匹配的稠密基线，在这些较小下游任务上可能导致更严重的过拟合。

我们因此提出微调期间缓解该问题的简单办法：**提高专家内部的 dropout**，称之为**专家 dropout（expert dropout）**。微调时只在每个专家层的中间前馈计算上大幅提高 dropout 率。表 4 是专家 dropout 方案的结果。我们观察到，单纯提高所有层的 dropout 导致更差的表现；但在**非专家层用较小 dropout（0.1）、专家层用大得多 dropout（0.4）**则在四个较小的下游任务上带来性能提升。

**表 4：微调正则化结果**（在 C4 上预训练 34B token 的 Switch Transformer 微调时扫描 dropout 率，数值越高越好）：

| 模型（dropout） | GLUE | CNNDM | SQuAD | SuperGLUE |
|---|---|---|---|---|
| T5-Base（d=0.1） | 82.9 | 19.6 | 83.5 | 72.4 |
| Switch-Base（d=0.1） | 84.7 | 19.1 | 83.7 | 73.0 |
| Switch-Base（d=0.2） | 84.4 | 19.2 | 83.9 | 73.2 |
| Switch-Base（d=0.3） | 83.9 | 19.6 | 83.4 | 70.7 |
| **Switch-Base（d=0.1, ed=0.4）** | **85.2** | 19.6 | 83.7 | 73.0 |

## 3 扩展特性

我们呈现 Switch Transformer 架构预训练期间的扩展特性研究。按 Kaplan et al. (2020)，我们考虑模型既不受计算预算也不受数据量瓶颈限制的 regime。为避免数据瓶颈，我们使用超过 180B 目标 token 的大型 C4 语料（Raffel et al., 2019），训练到收益递减为止。

**专家数是扩展本模型最有效的维度**。增加专家数保持计算成本近似固定——模型对每个 token 只选一个专家，与可选专家数无关。路由器须对更多专家计算概率分布，但这是 O(d_model × num_experts) 的轻量计算（d_model 是层间传递的 token 嵌入维度）。本节考虑固定计算预算下按步与按时的扩展特性。

### 3.1 按步的扩展结果

**图 4**（同图 1 数据）：固定步数训练下专家数的扩展收益。左图：稀疏模型参数与测试损失间的一致扩展特性（固定每 token FLOPS），揭示了沿稀疏参数这条额外轴扩展的优势。右图：一个稠密模型变体与四个 FLOP 匹配稀疏变体的样本效率。专家数增加带来更高的样本效率。**Switch-Base 64 专家模型在 450k 步达到 T5-Base 60k 步的相同表现——步时意义上的 7.5 倍加速**。此外，与 Kaplan et al. (2020) 一致，更大的模型样本效率也更高——固定观测 token 数下学得更快。（左图横轴从 1e 到 256e 专家，对应 T5-Base 223M 到 256 专家 14.7B 参数。）

### 3.2 按时的扩展结果

步数意义上专家越多性能越好，但 Switch Transformer 有跨设备的额外通信成本与路由机制的计算开销。因此步数意义上的样本效率提升**不一定**转化为墙上时钟测量的更好质量。这引出问题：

> **对固定训练时长与计算预算，应训练稠密模型还是稀疏模型？**

**图 5**（按时扩展）：全部模型在 32 个 TPUv3 核上训练、每样本 FLOPS 相同。固定计算量与训练时间下，Switch Transformer 显著超过稠密 Transformer 基线。64 专家 Switch-Base 模型达到 T5-Base 相近困惑度只需**七分之一**的时间，且继续改进（图中标注 7x Speedup）。

### 3.3 对比更大的稠密模型

以上分析显示计算量匹配的稠密模型被 Switch 对应物超越。图 6 考虑另一情形：如果资源改为分配给**更大的稠密模型**呢？我们让 Switch-Base 对阵下一个强基线 T5-Large。尽管 T5-Large 每 token 施加 3.5 倍 FLOPS，Switch-Base 依然样本效率更高并给出 **2.5 倍加速**。此外，只需设计一个更大的稀疏版本 Switch-Large（与 T5-Large FLOP 匹配）即可获得更多收益——我们在下一节展示其卓越的扩展与微调表现。

**图 6**：用 Switch 层扩展 vs 标准稠密模型扩展。左图：Switch-Base 样本效率高于 T5-Base 与施加 3.5 倍 FLOPS 的 T5-Large。右图：墙上时钟意义上 Switch-Base 仍更快，相对 T5-Large 有 2.5 倍加速（另见 7 倍速对 T5-Base）。

## 4 下游结果

第 3 节展示了预训练的卓越扩展特性，现在验证这些增益能否转化为下游语言学习能力的改进。我们先在多样化 NLP 任务上微调；接着研究通过蒸馏把稀疏模型内存足迹降低 90% 以上；最后在多任务、多语言场景测量改进——Switch Transformer 是强多任务学习者，在全部 101 种语言上超过多语言 T5-Base。

### 4.1 微调

**用于微调的基线与 Switch 模型**。基线是精调的 223M 参数 T5-Base 与 739M 参数 T5-Large（Raffel et al., 2019）。对两者我们都设计了 FLOP 匹配、参数量多得多的 Switch Transformer（汇总于表 9）。我们的基线与 Raffel et al. (2019) 略有差异：预训练用改进版 C4——去除了样例内文本重复、提高了预训练任务效力（Lee et al., 2021）。预训练每批 2²⁰（1,048,576）个 token、550k 步、共 576B token。微调在多样化任务集上以 dropout 0.1（Switch 层 0.4，见表 4）执行，批大小 1M、16k 步，每 200 步在验证集上评估并报告峰值表现。

> 脚注 7：FLOPS 按前向传播计算，同 Kaplan et al. (2020)。

**微调任务与数据集**。选取探测语言能力的任务：问答、摘要与世界知识。GLUE（Wang et al., 2018）与 SuperGLUE（Wang et al., 2019）按各子任务 token 量混合比例作为复合混合体处理，涵盖情感分析（SST-2）、词义消歧（WIC）、句相似（MRPC、STS-B、QQP）、自然语言推理（MNLI、QNLI、RTE、CB）、问答（MultiRC、RECORD、BoolQ）、共指消解（WNLI、WSC）、句子补全（COPA）与句子可接受性（CoLA）。CNNDM（Hermann et al., 2015）与 BBC XSum（Narayan et al., 2018）测摘要能力；SQuAD（Rajpurkar et al., 2016）与 ARC 推理挑战（Clark et al., 2018）探测问答；如 Roberts et al. (2020)，以三个**闭卷问答**数据集评估模型知识：Natural Questions（Kwiatkowski et al., 2019）、Web Questions（Berant et al., 2013）与 Trivia QA（Joshi et al., 2017）——闭卷指问题不带补充参考或上下文材料。常识推理用 Winogrande Schema Challenge（Sakaguchi et al., 2020）；自然语言推理用对抗性 ANLI 基准（Nie et al., 2019）。

**微调指标**。GLUE 与 SuperGLUE 报告全部子任务均分；CNNDM 与 XSum 用 Rouge-2；SQuAD 与闭卷任务报告答案精确匹配百分比（见 Roberts et al. 2020 的细节与该度量的缺陷）；ARC Easy/Challenge、ANLI、Winogrande 报告生成回答的准确率。

**微调结果**。我们在许多自然语言任务上观察到显著下游改进。SuperGLUE 上 FLOP 匹配的 Switch 变体相对 T5-Base / T5-Large 分别提升 4.4 / 2 个百分点；Winogrande、闭卷 Trivia QA、XSum 也有大改进。唯一未见增益的是 ARC：T5-Base 在 Challenge 上超过 Switch-Base、T5-Large 在 Easy 上超过 Switch-Large。总体上，推理与知识密集任务均有显著改进，验证了该架构不只预训练好、还能通过微调把质量提升传导到下游任务。

> 脚注 8：T5 与 Switch 模型均在修订版 C4 上以每批 2²⁰ token 预训练 550k 步，以保证公平比较。

**表 5：微调结果**（T5 基线与 Switch 模型在多样化自然语言测试上的微调结果，验证集，数值越高越好）：

| 模型 | GLUE | SQuAD | SuperGLUE | Winogrande (XL) |
|---|---|---|---|---|
| T5-Base | 84.3 | 85.5 | 75.1 | 66.6 |
| Switch-Base | 86.7 | 87.2 | 79.5 | 73.3 |
| T5-Large | 87.8 | 88.1 | 82.7 | 79.1 |
| Switch-Large | 88.5 | 88.6 | 84.7 | 83.0 |

| 模型 | XSum | ANLI (R3) | ARC Easy | ARC Challenge |
|---|---|---|---|---|
| T5-Base | 18.7 | 51.8 | 56.7 | 35.5 |
| Switch-Base | 20.3 | 54.0 | 61.3 | 32.8 |
| T5-Large | 20.9 | 56.6 | 68.8 | 35.5 |
| Switch-Large | 22.3 | 58.6 | 66.0 | 35.5 |

| 模型 | 闭卷 Web QA | 闭卷 Natural QA | 闭卷 Trivia QA |
|---|---|---|---|
| T5-Base | 26.6 | 25.8 | 24.5 |
| Switch-Base | 27.4 | 26.8 | 30.7 |
| T5-Large | 27.7 | 27.6 | 29.5 |
| **Switch-Large** | **31.3** | **29.5** | **36.9** |

### 4.2 蒸馏

部署数十亿乃至万亿参数的巨型网络并不方便。为缓解这一点，我们研究把大稀疏模型**蒸馏**（Hinton et al., 2015）为小稠密模型。未来工作还可研究蒸馏为更小的稀疏模型。

**蒸馏技术**。表 6 研究多种蒸馏技术，建立在 Sanh et al. (2019)（BERT 蒸馏）之上。我们发现：用**非专家权重初始化**稠密模型带来适度改进——由于所有模型 FLOP 匹配，非专家层维度相同，而专家层通常只加在每个或每隔一个 FFN 层，大量权重可用训练好的参数初始化。此外，教师概率 0.25 与真实标签 0.75 的**混合损失**带来蒸馏改进。两者结合，我们以约 1/20 的参数保留了大稀疏模型约 **30% 的质量增益**（质量增益指 Switch-Base 教师与 T5-Base 学生之间质量差的百分比；100% 意味着学生达到教师水平）。

**表 6：Switch Transformer 语言建模蒸馏**（用 Switch-Base 非专家权重初始化 T5-Base，并用教师与真实标签混合损失，取得最佳表现。100 倍参数的大稀疏模型的性能改进有 30% 可被蒸馏回小稠密模型。最后一行：非专家权重初始化但不蒸馏，无改进）：

| 技术 | 参数 | 质量（↑） |
|---|---|---|
| T5-Base | 223M | −1.636 |
| Switch-Base | 3,800M | −1.444 |
| 蒸馏 | 223M（3%） | −1.631 |
| + 用教师非专家权重初始化 | 223M（20%） | −1.598 |
| + 0.75 硬软损失混合 | 223M（29%） | −1.580 |
| 初始化基线（无蒸馏）：非专家权重初始化 | 223M | −1.639 |

**可实现的压缩率**。用表 6 最佳蒸馏技术，我们把多种稀疏模型蒸馏为稠密模型。对专家数递增（1.1B 到 14.7B 参数）的 Switch-Base 各版本：1.1B 参数模型压缩 82% 时保留 37% 质量增益；极端情况下**压缩 99% 仍维持教师模型质量改进的 28%**。

**表 7：蒸馏压缩率**（把越来越大的稀疏教师蒸馏进同一 T5-Base 架构（基线质量 −1.636）。权重初始化 + 硬软损失混合的组合可将稀疏教师缩小 95% 以上并保留 30% 质量增益。但对显著更强更大的预训练教师，预期需要更大的学生模型才能达到这些压缩率）：

| | 稠密 | 稀疏教师 |
|---|---|---|---|---|---|---|
| 参数量 | 223M | 1.1B | 2.0B | 3.8B | 7.4B | 14.7B |
| 预训练 Neg. Log Perp.（↑） | −1.636 | −1.505 | −1.474 | −1.444 | −1.432 | −1.427 |
| 蒸馏后 Neg. Log Perp.（↑） | — | −1.587 | −1.585 | −1.579 | −1.582 | −1.578 |
| 教师表现保留率 | — | 37% | 32% | 30% | 27% | 28% |
| 压缩百分比 | — | 82% | 90% | 95% | 97% | 99% |

**微调模型的蒸馏**。最后研究把微调后的稀疏模型蒸馏为稠密模型。表 8 展示把在 SuperGLUE 上微调的 7.4B 参数 Switch-Base 蒸馏进 223M 的 T5-Base。与预训练结果类似，蒸馏进 FLOP 匹配稠密变体保留稀疏模型 30% 的增益。一个未被考虑的未来方向：检查微调任务实际用到哪些专家并提取它们，以实现更好的模型压缩。

**表 8：微调 SuperGLUE 模型的蒸馏**（Switch-Base（7410M 参数、124B FLOPS、SuperGLUE 81.3）蒸馏进 T5-Base（223M、124B）得 76.6，即教师表现的 30%，压缩率 97%。小数据集上大稀疏模型可以是有效的蒸馏教师）：

| 模型 | 参数 | FLOPS | SuperGLUE（↑） |
|---|---|---|---|
| T5-Base | 223M | 124B | 74.6 |
| Switch-Base | 7410M | 124B | 81.3 |
| 蒸馏 T5-Base | 223M | 124B | 76.6（30%） |

### 4.3 多语言学习

最后一组下游实验测量 101 种语言混合预训练的质量—速度权衡。我们基于 mT5（Xue et al., 2020，T5 的多语言扩展）构建与基准测试，在 mT5 引入的 101 语言 Common Crawl 多语变体（mC4）上预训练；由于某些语言的文字变体，混合共含 107 个任务。

**图 7**（101 语言条形图）：多任务训练下 mSwitch-Base 相对 mT5-Base 的负对数困惑度改进——全部 101 种语言均获提升。

预训练 1M 步后，所有 101 种语言上 Switch Transformer 的最终负对数困惑度都超过基线。**图 8** 换一个视角：对每种语言作 Switch Transformer 相对 mT5-Base 的每步加速直方图。**平均加速 5 倍，91% 的语言达到至少 4 倍加速**。这表明 Switch Transformer 是有效的多任务、多语言学习者。

> 脚注 9：步数意义上的加速 = 基线达到某质量所需步数 ÷ 我们的模型达到同质量所需步数。

## 5 用数据、模型与专家并行设计模型

任意增加专家数会遭遇收益递减（图 4）。这里我们描述互补的扩展策略。扩展 Transformer 的常见方式是同步增大维度（如 d_model 或 d_ff），但这同时增加参数与计算，并最终受限于每加速器的内存。一旦超过加速器内存，可采用单程序多数据（SPMD）模型并行。本节研究组合数据、模型与专家并行的权衡。

**回顾前馈网络（FFN）层**。我们以 FFN 层为例说明数据、模型与专家并行在 Mesh TensorFlow 中的运作。设批内 B 个 token、各维度 d_model。FFN 的输入 x 与输出 y 尺寸 [B, d_model]，中间量 h 尺寸 [B, d_ff]（d_ff 通常数倍于 d_model）。FFN 中 h = xW_in，层输出 y = ReLU(h)W_out。W_in 与 W_out 独立作用于每个 token，尺寸分别为 [d_model, d_ff] 与 [d_ff, d_model]。

我们描述切分的两个方面：权重与数据批次如何在核心间划分（图 9）。设总核心数为 N，Mesh TensorFlow 可将其重映射为逻辑多维处理器网格。这里创建二维逻辑网格：一维是数据并行切分数（n），一维是模型并行切分数（m）。总核心数须等于两个维度切分方式之积：N = n × m。切分该层时，含 B 个 token 的批张量切分到 n 个数据并行核心（每核 B/n 个 token）；d_ff 相关张量与变量切分到 m 个模型并行核心。对含专家层的变体，设 E 个专家、每个最多处理 C 个 token。

| 记号 | 描述 |
|---|---|
| B | 批内 token 数 |
| N | 总核心数 |
| n | 数据并行切分数 |
| m | 模型并行切分数 |
| E | Switch 层的专家数 |
| C | 专家容量（每专家批量） |

**图 9**（4×4 虚线网格 = 16 核，阴影方块 = 该核上的数据/权重）：数据与权重切分策略示意。第一行为模型权重在核心间的划分（不同形状代表 FFN 层更大的权重矩阵，如更大的 d_ff；不同颜色标识不同权重矩阵；每核参数量固定，但更大权重矩阵对每 token 施加更多计算）。第二行为数据批在核心间的划分（每核持有相同数量 token、所有策略下内存使用固定；不同颜色表示各核上是相同还是不同的 token）。

### 5.1 数据并行

标准分布式训练时全部核心分配给数据并行维度：n = N, m = 1。其优势是**直到整个前向与反向传播完成、需要跨核聚合梯度之前都不需要通信**。对应图 9 最左列。

### 5.2 模型并行

现在全部核心只分配给模型并行维度：n = 1, m = N。所有核心须保留全部 B 个 token，每核持有权重的一个独特切片。每次前向反向传播都要付出通信成本：每核发送 [B, d_model] 张量以计算第二个矩阵乘 ReLU(h)W_out，因为 d_ff 维度被分区、必须求和。**一般规则：凡是跨核分区的维度必须求和，前向与反向各加一次 all-reduce 操作**。这与纯数据并行形成对比——数据并行只在整个前向反向结束时才有一次 all-reduce。

### 5.3 模型与数据并行

大规模模型通常混合模型与数据并行——最大的 T5 模型（Raffel et al., 2019; Xue et al., 2020）与 GPT-3（Brown et al., 2020）皆然。总核心 N = n × m，每核负责 B/n 个 token 及 1/m 的 d_ff 权重与中间激活。前向反向中每核通信 [B/n, d_model] 张量（all-reduce）。

### 5.4 专家与数据并行

接下来是专家与数据并行的切分策略。Switch Transformer 把全部核心分配到数据分区维度 n（同时对应模型中的专家数）。每核的路由器对本地 token 计算专家分派，输出 [n, B/n, E, C] 的二值矩阵（按第一维分区）确定专家分配。该二值矩阵与 [n, B/n, d_model] 输入张量做矩阵乘 gather：

$$\text{einsum}([n, B/n, d_{model}], [n, B/n, E, C], \text{dimension}=[B/n]) \tag{7}$$

得到 [n, E, C, d_model] 张量（按第一维分区）。由于每核有自己的专家，我们做尺寸 [E, C, d_model] 的 **all-to-all 通信**，把切分维度从 n 换成 E。前向中另有 E×C×d_model 的 bfloat16 张量通信成本，用于类似地从位于不同核的专家接收 token。专家分区代码的详细分析见附录 F。

### 5.5 专家、模型与数据并行

设计最佳模型时，我们寻求平衡每 token FLOPS 与参数量。增加专家数增加参数但不改变每 token FLOPS；要增加 FLOPS 必须增大 d_ff（它也增加参数，但速率更慢）。这构成一个权衡：d_ff 增大将耗尽每核内存，从而必须增大 m；但核心总数 N 固定且 N = n × m，增大 m 必须减小 n，迫使使用更小的批量（以保持每核 token 恒定）。

组合模型与专家并行时，既有路由 token 到正确专家的 all-to-all 通信成本，也有模型并行的内部 all-reduce。三者组合时平衡 FLOPS、通信成本与每核内存变得相当复杂，最佳映射靠经验确定。专家数如何影响下游表现亦见 5.6 节的进一步分析。

### 5.6 迈向万亿参数模型

组合专家、模型与数据并行，我们设计两个大型 Switch Transformer 模型：**395B** 与 **1.6 万亿（1.6T）**参数。我们研究其作为语言模型的上游预训练与下游微调表现。参数、每序列 FLOPs 与超参数见表 9。表中描述了标准 Transformer 超参（d_model、d_ff、d_kv、头数、层数）以及一个不那么常见的特性 **FFN GEGLU**——FFN 层的变体，扩展矩阵被替换为两组以非线性方式组合的权重（Shazeer, 2020；即本清单 #31 文献）。

**表 9：Switch 模型设计与预训练表现**（T5 模型与 Switch Transformer 变体的超参数与 C4 上 250k / 500k 步的预训练质量。Switch-C 变体在固定困惑度上（相同计算预算）比 T5-XXL 快 4 倍，且随训练进行差距扩大）：

| 模型 | 参数 | FLOPs/seq | d_model | FFN GEGLU | d_ff | d_kv | 头数 |
|---|---|---|---|---|---|---|---|
| T5-Base | 0.2B | 124B | 768 | ✓ | 2048 | 64 | 12 |
| T5-Large | 0.7B | 425B | 1024 | ✓ | 2816 | 64 | 16 |
| T5-XXL | 11B | 6.3T | 4096 | ✓ | 10240 | 64 | 64 |
| Switch-Base | 7B | 124B | 768 | ✓ | 2048 | 64 | 12 |
| Switch-Large | 26B | 425B | 1024 | ✓ | 2816 | 64 | 16 |
| Switch-XXL | 395B | 6.3T | 4096 | ✓ | 10240 | 64 | 64 |
| Switch-C | 1571B | 890B | 2080 | — | 6144 | 64 | 32 |

| 模型 | 专家频率 | 层数 | 专家数 | Neg. Log Perp. @250k | Neg. Log Perp. @500k |
|---|---|---|---|---|---|
| T5-Base | — | 12 | — | −1.599 | −1.556 |
| T5-Large | — | 24 | — | −1.402 | −1.350 |
| T5-XXL | — | 24 | — | −1.147 | −1.095 |
| Switch-Base | 1/2 | 12 | 128 | −1.370 | −1.306 |
| Switch-Large | 1/2 | 24 | 128 | −1.248 | −1.177 |
| Switch-XXL | 1/2 | 24 | 64 | **−1.086** | **−1.008** |
| Switch-C | 1 | 15 | 2048 | −1.096 | −1.043 |

**Switch-C 只用专家并行、无模型并行**（如 5.4 节所述），因此控制宽度、深度、头数等的超参都远小于 T5-XXL。相比之下，**Switch-XXL 与 T5-XXL FLOP 匹配**，可用更大的超参维度，但代价是模型并行引入的额外通信成本（见 5.5 节）。

**相对 T5-XXL 的样本效率**。表 9 最后两列记录 C4 上 250k 与 500k 步的负对数困惑度。250k 步后两个 Switch 变体都比 T5-XXL 高出 0.061 以上。为说明 0.061 的差距之大：T5-XXL 需**再训练 250k 步**才提高 0.052。差距随训练继续扩大——500k 步时 Switch-XXL 超过 T5-XXL 0.087。

> 脚注 10：此处报告的质量差异是下界，实际可能更大。T5-XXL 预训练用的 C4 更容易，包含样例内重复、因而易于复制的片段。

**训练不稳定性**。如引言所述，大型稀疏模型可能不稳定，规模增大后我们遇到一些偶发问题。1.6T 参数、2048 专家的 **Switch-C 完全没有表现出训练不稳定**；反而是每序列 FLOPS 大近 10 倍的 **Switch-XXL 有时不稳定**。因此，尽管后者是每步意义上更好的模型，我们未做完整 1M 步预训练——与 T5（Raffel et al., 2019）最终报告结果的训练量一致。

**推理类微调表现**。作为模型质量的初步评估，我们用一个在 503B token（约为 T5-XXL 文本量一半）上部分预训练的 Switch-XXL 检查点做效率导向的**多任务训练**（所有任务联合学习而非单独微调）。SQuAD 验证集准确率升到 89.7（SOTA 为 91.3）；SuperGLUE 测试均分 87.5（T5 为 89.3，SOTA 90.0，Wang et al., 2019）；ANLI（Nie et al., 2019）上 Switch-XXL 超越先前 SOTA 达 65.7（先前最佳 49.4，Yang et al., 2020）。我们注意到：Switch-XXL 虽在上游预训练任务上有 SOTA 负对数困惑度，其增益**尚未完全转化**为下游 SOTA 表现。该问题在附录 E 进一步研究。

**知识类微调表现**。最后做模型知识的早期检验：三个闭卷知识任务（Natural Questions、WebQuestions、TriviaQA），不使用 Salient Span Masking 的额外预训练（Guu et al., 2020）。三者均超过先前 SOTA 的 T5-XXL（无 SSM）：Natural Questions 精确匹配 34.4（先前 32.8）、Web Questions 41.0（先前 37.2）、TriviaQA 47.5（先前 42.9）。

总结：尽管训练数据不到其他模型的一半，我们已得到相当、有时是 SOTA 的模型质量。目前 Switch Transformer 把上游增益更好地转化为**知识类**任务而非**推理类**任务（见附录 E）。从大型专家模型提取更强的微调表现是活跃的研究问题，预训练困惑度表明未来改进应该可能。

## 6 相关工作

神经网络规模的重要性广受认可，已有多种途径提出。近期工作通过模型并行（权重与张量切分到多核）扩展到数十亿参数（Shazeer et al., 2018; Rajbhandari et al., 2019; Raffel et al., 2019; Brown et al., 2020; Shoeybi et al., 2019）。另一些（Harlap et al., 2018; Huang et al., 2019）采用**流水线**模型并行——不同层切分到不同设备、微批次流水化。Product Key 网络（Lample et al., 2019）通过基于层内 token 表示检索可学嵌入来扩大网络容量。

我们的工作研究**条件计算**（conditional computation）方法类中的一个具体模型——计算决策基于输入动态做出。Cho and Bengio (2014) 提出基于模型隐状态中的位模式自适应选择权重；Eigen et al. (2013) 用稠密矩阵乘与 ReLU 构建堆叠专家层，在抖动 MNIST 与单调语音上有可期结果；计算机视觉中 Puigcerver et al. (2020) 在上游预训练期间按语义类手工路由 token，再按下游任务选择相关专家。

现代深度学习架构语境下的混合专家（MoE）在 Shazeer et al. (2017) 中被证明有效——在 LSTM（Hochreiter and Schmidhuber, 1997）层之间堆叠 MoE 层，token 分别路由到专家组合，取得语言建模与机器翻译的 SOTA。Mesh TensorFlow 库（Shazeer et al., 2018）把 MoE 层重新引入 Transformer 架构、以 MoE 层替代 FFN 层，但未附 NLP 结果。更近期，借助机器学习基础设施的进展，GShard（Lepikhin et al., 2020，扩展 XLA 编译器）用 MoE Transformer 大幅改进 100 种语言的机器翻译。最后 Fan et al. (2021) 选择不同的确定性 MoE 策略，把模型参数切分为不重叠的语言组。

沿**序列长度维度（L）**的注意力模式稀疏化是降低注意力 O(L²) 复杂度的成功技术（Child et al., 2019; Correia et al., 2019; Sukhbaatar et al., 2019; Kitaev et al., 2020; Zaheer et al., 2020; Beltagy et al., 2020），使学习比以前更长的序列成为可能。本版 Switch Transformer **未采用注意力稀疏**，但这些技术是互补的，未来可以组合以改进需要长上下文的任务。

## 7 讨论

我们提出并讨论关于 Switch Transformer 与稀疏专家模型（此处稀疏指**权重**而非注意力模式）的问题：

**"Switch Transformer 好不就是参数多吗？"——对，而且是刻意设计的！** 独立于总 FLOPS 的参数量是扩展神经语言模型的有用轴。大模型更好这一点已被详尽证明（Kaplan et al., 2020）；而在这里，我们的模型在使用相同计算资源时**同时**更样本高效、更快。

**"我没有超级计算机——这对我还有用吗？"** 尽管本文聚焦超大模型，我们发现**少至两个专家**的模型也能提升表现，且轻松容纳于常见 GPU/TPU 的内存限制（细节见附录 D）。因此我们相信这些技术在中小规模场景同样有用。

**"稀疏模型在速度—精度 Pareto 曲线上超过稠密模型吗？"——是。** 在多种模型尺寸上，稀疏模型在每步与墙上时钟时间上都超过稠密模型。受控实验表明：固定计算量与时间，稀疏模型优于稠密模型。

**"我部署不了一万亿参数的模型——能缩小吗？"** 无法完全保留模型质量，但通过把稀疏模型蒸馏为稠密模型，10 到 100 倍的压缩率可实现，同时获得专家模型约 30% 的质量增益。

**"为什么用 Switch Transformer 而不是模型并行的稠密模型？"** 按时间基点，Switch Transformer 可远比切分参数的稠密模型高效（图 6）。且这一选择并不互斥——我们在 Switch Transformer 中**确实也用**模型并行来增加每 token FLOPS，代价是常规模型并行的减速。

**"为什么稀疏模型至今未被广泛使用？"** 尝试稀疏模型的动力被稠密模型扩展的巨大成功所抑制（其成功部分来自与深度学习硬件的协同适应，见 Hooker 2020"硬件彩票"）。此外稀疏模型受制于多个问题：(1) 模型复杂性、(2) 训练困难、(3) 通信成本。Switch Transformer 在缓解这些问题上迈出了步伐。

## 8 未来工作

本文给出了简化的架构、改进的训练程序与稀疏模型扩展研究，但仍有许多开放方向：

1. **最大模型的训练稳定性**是重大挑战。我们的稳定性技术对 Switch-Base/Large/C 有效（未见不稳定），但对 Switch-XXL 不足。我们已采取初步步骤（改进稳定性的正则化、改造形式的梯度裁剪），但问题未解决。
2. 总体上预训练质量改进会带来更好的下游结果（附录 E），但有时遇到显著异常。例如 C4 上困惑度相近，1.6T 参数的 Switch-C 在 SQuAD 上只得到 87.7 精确匹配，不敌更小的 Switch-XXL 的 89.6。一个显著差异是 Switch-XXL 每 token FLOPS 约为 Switch-C 的 10 倍，尽管其独特参数少约 4 倍（395B vs 1.6T）。这提示**微调质量、每 token FLOPS 与参数量之间存在未被理解的依赖关系**。
3. 开展全面的扩展关系研究，以指导融合数据、模型与专家并行的架构设计。理想情况下，给定硬件配置的规格（计算、内存、通信），可以更快设计出最优模型；反之亦然，这也有助于未来硬件的设计。
4. 我们的工作属于**自适应计算**算法家族。我们的方法始终用同质的专家，但未来设计（依托更灵活的基础设施）可支持**异质专家**——需要更多计算时（也许是对更难的样本）路由到更大的专家，实现更灵活的适配。
5. 检验 Transformer FFN 层之外的专家层。我们有初步证据表明这同样能提升模型质量。附录 A 报告了把它们加入自注意力层的质量改进——我们的层替换产生 Q、K、V 的权重矩阵；但由于 bfloat16 格式的训练不稳定，我们将其留作未来工作。
6. 在新模态与跨模态上检验 Switch Transformer。我们至今只考虑了语言，但相信模型稀疏性在新模态以及多模态网络中同样能带来优势。

这份清单还可轻易延长，但我们希望它给出了我们正在思考的挑战类型与我们认为有前景的方向的风味。

## 9 结论

Switch Transformer 是可扩展且有效的自然语言学习者。我们简化混合专家，产出一个易于理解、训练稳定、且比同等规模稠密模型样本效率高得多的架构。我们发现这些模型在多样化的自然语言任务与不同训练范式（预训练、微调、多任务训练）中都表现出色。这些进展使训练数千亿到万亿参数、相对稠密 T5 基线取得实质加速的模型成为可能。我们希望本文的工作确立稀疏模型作为一种有效的架构，并鼓励研究者与实践者在自然语言任务乃至更广的领域考虑这些灵活的模型。

## 致谢

作者感谢 Margaret Li 数月来对算法改进与实证研究建议的关键洞察；Hugo Larochelle 的睿智指导与对草稿的澄清性评论；Irwan Bello 的详细评论与细致修订；Colin Raffel 与 Adam Roberts 对神经语言模型与 T5 代码库的及时建议；Yoshua Bengio 对自适应计算研究的指导与鼓励；Jascha Sohl-dickstein 对稳定新大规模模型的新方向与论文修订；以及 Google Brain 团队对本文的有益讨论。感谢 Blake Hechtman 在分析与改进我们模型训练性能上的宝贵帮助。

---

## 附录 A　注意力中的 Switch

Shazeer et al. (2018)、Lepikhin et al. (2020) 设计 MoE Transformer（Shazeer et al., 2017）的方式是把 MoE 层加入 Transformer 的稠密前馈（FFN）计算。我们的工作同样替换 Transformer 的 FFN 层，但这里简要探索另一个设计：**把 Switch 层加入自注意力层**——把产生 queries、keys、values 的可训练权重矩阵替换为 Switch 层（图 10）。

**图 10**（结构图解）：注意力中的 Switch 层。每个 token（这里示意 x₁ = "More"、x₂ = "Parameters"），一组权重产生 query，另一组独特权重产生共享的 keys 与 values。我们试验了每个专家为线性操作（如本文全程的 FFN 那样）的两种设置。虽然发现质量提升，但该设计在低精度数字格式下更不稳定，故留作未来工作。

**表 10：Switch 注意力层结果**（所有模型 32 个专家、每批 524k token。Experts FF = 专家替换 FFN（本文标准设置）；Expert Attention = 专家替换自注意力中的 QKV 权重；bfloat16 下含专家注意力的模型发散）：

| 模型 | 精度 | 质量@100k 步（↑） | 质量@16H（↑） | 速度（样本/秒）（↑） |
|---|---|---|---|---|
| Experts FF | float32 | −1.548 | −1.614 | 1480 |
| Expert Attention | float32 | −1.524 | −1.606 | 1330 |
| Expert Attention | bfloat16 | [发散] | [发散] | — |
| Experts FF + Attention | float32 | −1.513 | −1.607 | 1240 |
| Expert FF + Attention | bfloat16 | [发散] | [发散] | — |

表 10 记录了若干变体在固定步数的质量与训练时间。虽然发现改进，但这些层用 bfloat16 精度时更不稳定，故未纳入最终版本。不过当这些层确实稳定训练时，我们认为初步的正面结果提示了一个有前景的未来方向。

## 附录 B　用"不落下一个 token"防止 token 丢弃

由于 TPU 加速器的软件约束，张量形状必须静态确定，每个专家处理 token 表示的容量有限且固定。这对运行时动态路由 token、可能导致专家间分布不均的模型构成问题。若送到某专家的 token 少于其容量，计算可简单填充（padding）——对硬件是低效使用，但数学上正确。但当送到某专家的 token 超过其容量（**专家溢出**）时，需要一个协议处理。Lepikhin et al. (2020) 的做法（我们也遵循）：溢出 token 的表示不经处理、经残差连接传到下一层。

我们怀疑对 token 不施加任何计算可能非常浪费——尤其当某专家溢出时，别的专家往往有多余容量。基于这一直觉，我们创建了 **No-Token-Left-Behind**（不落下一个 token）：迭代地重新路由最初被路由到溢出专家的 token。图 11 给出该方法的图示——它保证训练与推理期间几乎没有 token 被丢弃。我们假设这能提升性能并进一步稳定训练，但**未发现实证收益**。我们怀疑：一旦网络学会了 token 与专家间的关联，改变这种关联（如把 token 送到其第二高专家）就可能损害性能。

**图 11**（结构图解）：No-Token-Left-Behind 路由。阶段 1 等同于 Switch 路由（token 送到路由概率最高的专家）；阶段 2 把所有溢出的 token 送到其**第二高**概率的专家。若第二高专家也满了 token 仍可能溢出，但这让大多数 token 得以路由。该过程可迭代，保证几乎没有任何 token 被丢弃。

## 附录 C　鼓励跨专家探索

每个专家层由路由器决定把 token 送到哪个专家——这是基于 token 表示的条件下的离散决策。路由器按输入表示选出最佳专家，但它**得不到反事实信息**：不知道当初选另一个专家会有多好。如同强化学习，经典的探索—利用困境出现（Sutton and Barto, 2018）。这些问题同样被 Rosenbaum et al. (2017) 注意到并以不同方式处理（多任务学习上取得成功）。这一特定场景最贴近**情境老虎机**（contextual bandit，Robbins, 1952）。确定性选择 top 专家永远是利用策略——我们考虑平衡探索以寻求更好的专家分配。

为引入探索，我们考虑若干方法：1) 确定性 argmax；2) 从 softmax 分布采样；3) 输入表示上的 dropout；4) 输入表示上的乘性抖动噪声。对模型质量的影响见表 11。本文全程使用**输入抖动（input jitter）**注入噪声——其经验表现最好。

**表 11：路由器探索策略**（不同随机策略下 Switch Transformer 的质量。各变体无实质速度差异。**译注**：表中 Sample softmax 一行质量 −1.570 反而低于 Argmax 的 −1.471，可见采样策略最差；input jitter −1.468 与 argmax 相当而略优）：

| 模型 | 质量（Neg. Log Perp.）（↑） |
|---|---|
| Argmax | −1.471 |
| Sample softmax | −1.570 |
| Input dropout | −1.480 |
| Input jitter | −1.468 |

## 附录 D　低计算量场景下的 Switch Transformer

Switch Transformer 在小规模、以及数千核心与万亿参数的 regime 下都是有效架构。我们先前许多实验在 10B+ 参数规模，但图 12 显示**少至 2 个专家**就能对 FLOP 匹配的对照物产生可观增益。即使没有超级计算机，用 2、4、8 个专家训练 Switch Transformer（我们通常建议每核一个专家）也带来对 T5 稠密基线的扎实改进。

**图 12**：少专家数的 Switch Transformer。极小规模下的扩展特性——2、4、8 个专家均改进 T5-Base（横轴训练步数 0–0.8×10⁵，纵轴负对数困惑度）。

## 附录 E　上游与下游模型表现的关系

预训练目标上的模型质量**不保证**转化为下游任务结果。图 13 呈现稠密与 Switch 模型在 C4 预训练任务的上游质量与两个下游指标的关联：SuperGLUE 均分（探测推理）与 TriviaQA 分数（探测事实知识）。

**图 13**：上游预训练质量与下游质量的关联（SuperGLUE 与 TriviaQA，验证集；SOTA 均未用 SSM 记录）。与基线一样，Switch 模型随上游预训练改进而扩展。对 SuperGLUE，负对数困惑度与均分呈**松散线性**关系；但**固定困惑度下稠密模型常常更好**，尤其在大规模 regime。相反，知识密集的 TriviaQA 上，**Switch Transformer 可能遵循更优的扩展关系——给定上游困惑度，它比稠密对照做得更好**。确认这些观察需要更多统计量（收集昂贵，留作未来工作）。

我们发现一致的关联：对基线与 Switch 模型，预训练改进都带来更好的下游结果。此外，固定上游困惑度下，中小规模 regime 中 Switch 与稠密表现相近；但最大规模 regime（T5-11B/T5-XXL）中，如 5.6 节所述，我们最大的 Switch 模型不总能把上游困惑度良好地转化到 SuperGLUE 微调。这值得未来调查研究，以充分实现稀疏模型的潜力。理解专家模型的微调动力学非常复杂，依赖正则化、负载均衡与微调超参数。

## 附录 F　Switch Transformer 伪代码

以下是 Switch Transformer 在 Mesh TensorFlow（Shazeer et al., 2018）中的伪代码。以下代码未使用模型并行（详见 5.4 节）。

**图 14：负载均衡损失伪代码**（译注：原文伪代码经 PDF 提取有下划线丢失等伪影，此处按语义重排）：

```python
import mesh_tensorflow as mtf

def load_balance_loss(router_probs, expert_mask):
    """计算负载均衡损失，确保多样化的专家路由。"""
    # router_probs 是每个 token 对每个专家的概率
    # router_probs 形状: [num_cores, tokens_per_core, num_experts]
    # expert_index 是 one-hot 格式的最高路由概率专家
    # expert_mask 形状: [num_cores, tokens_per_core, num_experts]
    # 对每个核，取得路由到每个专家的 token 比例
    # density_1 形状: [num_cores, num_experts]
    density_1 = mtf.reduce_mean(expert_mask, reduced_dim=tokens_per_core)
    # 对每个核，取得路由器在全部 token 上分给每个专家的概率质量比例
    # density_1_proxy 形状: [num_cores, num_experts]
    density_1_proxy = mtf.reduce_mean(router_probs, reduced_dim=tokens_per_core)
    # 单核的 density_1: 长度为 num_experts、和为 1 的向量
    # 单核的 density_1_proxy: 长度为 num_experts、和为 1 的向量
    # 希望两向量在全部 num_experts 个元素上均匀分配 (1/num_experts)
    # 当点积最小化时，两向量被推向均匀分配
    loss = mtf.reduce_mean(density_1_proxy * density_1) * (num_experts ** 2)
    return loss
```

**图 15：路由器伪代码**：

```python
import mesh_tensorflow as mtf

def router(inputs, capacity_factor):
    """产生用于向最高概率专家发送与接收 token 的 combine 与 dispatch 张量。"""
    # 核布局：所有张量与运算按 num_cores 切分
    # inputs 形状: [num_cores, tokens_per_core, d_model]
    router_weights = mtf.Variable(shape=[d_model, num_experts])
    # router_logits 形状: [num_cores, tokens_per_core, num_experts]
    router_logits = mtf.einsum([inputs, router_weights], reduced_dim=d_model)
    if is_training:
        # 为跨专家探索加噪声
        router_logits += mtf.random_uniform(
            shape=router_logits.shape, minval=1-eps, maxval=1+eps)
    # 为稳定性把 softmax 运算的输入从 bfloat16 转为 float32
    router_logits = mtf.to_float32(router_logits)
    # 每个 token 应被送到哪个专家的概率
    router_probs = mtf.softmax(router_logits, axis=1)
    # 取每个 token 的 top-1 专家
    # expert_gate 是路由器对每个 token 的 top-1 概率
    # expert_index 是每个 token 将被路由到的专家
    # expert_gate 形状: [num_cores, tokens_per_core]
    # expert_index 形状: [num_cores, tokens_per_core]
    expert_gate, expert_index = mtf.top_1(router_probs, reduced_dim=num_experts)
    # expert_mask 形状: [num_cores, tokens_per_core, num_experts]
    expert_mask = mtf.one_hot(expert_index, dimension=num_experts)
    # 计算负载均衡损失
    aux_loss = load_balance_loss(router_probs, expert_mask)
    # 专家容量固定，确保不超出：构造每个专家内的 batch 索引与位置
    # 确保每个专家路由的样本不超过专家容量
    position_in_expert = mtf.cumsum(
        expert_mask, dimension=tokens_per_core) * expert_mask
    # 只保留容量内的 token
    expert_mask *= mtf.less(position_in_expert, expert_capacity)
    expert_mask_flat = mtf.reduce_sum(expert_mask, reduced_dim=experts_dim)
    # 屏蔽溢出专家容量的专家
    expert_gate *= expert_mask_flat
    # combine 张量用于合并专家输出并按路由概率缩放
    # combine_tensor 形状: [num_cores, tokens_per_core, num_experts, expert_capacity]
    combine_tensor = (
        expert_gate * expert_mask_flat *
        mtf.one_hot(expert_index, dimension=num_experts) *
        mtf.one_hot(position_in_expert, dimension=expert_capacity))
    # 输出转回 bfloat16 供层其余部分使用
    combine_tensor = mtf.to_bfloat16(combine_tensor)
    # 创建二值 dispatch 张量：token 被路由到对应专家则为 1
    # dispatch_tensor 形状: [num_cores, tokens_per_core, num_experts, expert_capacity]
    dispatch_tensor = mtf.cast(combine_tensor, tf.bool)
    return dispatch_tensor, combine_tensor, aux_loss
```

**图 16：Switch Transformer 层伪代码**：

```python
import mesh_tensorflow as mtf

def switch_layer(inputs, n, capacity_factor, num_experts):
    """分布式 Switch Transformer 前馈层。"""
    # num_cores (n) = 训练模型的总核数（标量）
    # d_model = 模型隐藏尺寸（标量）
    # num_experts = 专家总数
    # capacity_factor = 每个专家的额外缓冲
    # inputs 形状: [batch, seq_len, d_model]
    batch, seq_len, d_model = inputs.get_shape()
    # 每核将 tokens_per_core 个 token 路由到正确专家
    tokens_per_core = batch * seq_len / num_cores
    # 每个专家形状 [num_cores, expert_capacity, d_model]
    # 每核负责向每个专家发送 expert_capacity 个 token
    expert_capacity = tokens_per_core * capacity_factor / num_experts
    # 重整形状以设置每核专家分派
    # 形状: [batch, seq_len, d_model] => [num_cores, tokens_per_core, d_model]
    inputs = mtf.reshape(inputs, [num_cores, tokens_per_core, d_model])
    # dispatch_tensor (布尔) 形状: [num_cores, tokens_per_core, num_experts, expert_capacity]
    # dispatch_tensor 用于把 token 路由到正确专家
    # combine_tensor (浮点) 形状: [num_cores, tokens_per_core, num_experts, expert_capacity]
    # combine_tensor 用于合并专家输出并按路由概率缩放
    dispatch_tensor, combine_tensor, aux_loss = router(inputs, expert_capacity)
    # 用大布尔张量矩阵乘，把 token 分派到正确专家
    # expert_inputs 形状: [num_experts, num_cores, expert_capacity, d_model]
    expert_inputs = mtf.einsum(
        [inputs, dispatch_tensor], reduce_dims=[tokens_per_core])
    # All-to-All 通信：核心当前按 num_cores 切分，现在要按 num_experts 切分
    # 这把本地路由的 token 发送到现已切分在不同核心上的正确专家
    expert_inputs = mtf.reshape(
        expert_inputs, [num_experts, num_cores, expert_capacity, d_model])
    # 标准前馈计算，每个专家拥有自己独特的参数集
    # 创建的总独特参数量: num_experts * (d_model * d_ff * 2)
    # expert_outputs 形状: [num_experts, num_cores, expert_capacity, d_model]
    expert_outputs = feed_forward(expert_inputs)
    # All-to-All 通信：核心当前按专家维度切分，需要换回按 num_cores 切分
    expert_outputs = mtf.reshape(
        expert_outputs, [num_experts, num_cores, expert_capacity, d_model])
    # 转回输入形状并把专家输出乘以路由概率
    # expert_outputs_combined 形状: [num_cores, tokens_per_core, d_model]
    expert_outputs_combined = mtf.einsum(
        [expert_outputs, combine_tensor], reduce_dims=[tokens_per_core])
    # 移除局部路由分派用的 tokens_per_core 形状以匹配输入形状
    outputs = mtf.reshape(expert_outputs_combined, [batch, seq_len, d_model])
    return outputs, aux_loss
```

---

## 术语速查表（中英对照）

| 英文 | 中文 | 说明 |
|---|---|---|
| Mixture-of-Experts (MoE) | 混合专家 | 每 token 选不同参数的条件计算范式 |
| sparsely-activated | 稀疏激活 | 每 token 只激活参数子集 |
| Switch layer | Switch 层 | top-1 路由的 MoE 简化 |
| top-k routing | top-k 路由 | 选 k 个专家路由 |
| router | 路由器 | 产生专家分配概率的模块 |
| gate value | 门值 | 路由概率，保证可微 |
| expert capacity | 专家容量 | 每专家处理的 token 数 |
| capacity factor | 容量因子 | 容量的缓冲倍数 |
| dropped tokens | 被丢弃的 token | 溢出专家、经残差直传的 token |
| load balancing loss | 负载均衡损失 | 辅助损失，鼓励均匀路由 |
| selective precision | 选择性精度 | 路由器局部 float32、其余 bfloat16 |
| bfloat16 | bfloat16 | 16 位脑浮点格式 |
| expert dropout | 专家 dropout | 仅专家层大幅提高 dropout |
| FLOP-matched | FLOP 匹配 | 每 token 计算量相同（公平对比） |
| sample efficiency | 样本效率 | 固定观测 token 数下的学习速度 |
| distillation | 蒸馏 | 大稀疏教师 → 小稠密学生 |
| data / model / expert parallelism | 数据/模型/专家并行 | 三种切分策略 |
| all-to-all communication | all-to-all 通信 | 专家路由的核心通信原语 |
| all-reduce | 全归约 | 分区维度求和的通信操作 |
| Mesh-TensorFlow (MTF) | Mesh-TensorFlow | Google 的分布式张量库 |
| SPMD | 单程序多数据 | 模型并行的执行模式 |
| negative log perplexity | 负对数困惑度 | 预训练质量指标（越高越好） |
| GEGLU | GEGLU | 门控 FFN 变体（#31 文献） |
| No-Token-Left-Behind | 不落下一个 token | 迭代重路由溢出 token（无实证收益） |
| contextual bandit | 情境老虎机 | 路由决策的理论模型 |
| input jitter | 输入抖动 | 路由探索的噪声注入 |
| hardware lottery | 硬件彩票 | 算法成功受硬件协同适应影响 |
| conditional computation | 条件计算 | 按输入动态决定计算 |

## 与三项实验的关联

1. **参数量独立于 FLOPS 是单独的扩展轴**（本文核心论点）——四模型矩阵比较 3B vs 7B（Qwen2.5）与 4B vs 8B（Qwen3-VL）时，控制"每 token 计算量"与"参数量"两轴的混淆是设计前提；本文 5.6 节 Switch-C（1.6T 参数、低 FLOPS）vs Switch-XXL（395B、高 FLOPS）的下游反转正是这一混淆的活教材——**微调质量、每 token FLOPS 与参数量之间存在未被理解的依赖关系**（原文第 8 节第 2 条），跨规模比较 RT/认知指标时必须同时报告两轴。
2. **e1/e2 的注意力分析**：本文附录 A 证明把 Switch 层放进自注意力 QKV 权重同样可行但训练不稳定——若四模型实验观察到注意力头表现出"专家分化"（部分头特化于词维度、部分头特化于色维度），其机制背景与本文"路由器学习按 token 表示分派专家"同构；附录 C 的"路由器得不到反事实信息"恰是 e3 **基于 logprob drift 的反事实分析**在架构层的对应物——e3 的 probe 设计正是给"假如走另一条路会怎样"提供经验证据。
3. **训练稳定性技术**的可迁移性：选择性精度（路由器 float32）与 0.1x 初始化是 L20 服务器上微调/继续预训练 Qwen 系列时可直接借用的工程手段；若在自建实验中遇到 bfloat16 发散，本文给出的是"局部升精度"而非全局退回 float32 的方案。

## 译注汇总

1. **伪代码重构**：原文图 14–16 的伪代码在 PDF 提取中存在系统性伪影（下划线丢失，如 `density 1` 应为 `density_1`；`minval=1 =eps` 应为 `minval=1-eps`；`mtf.top 1` 应为 `mtf.top_1`；乘号 `∗` 与 `ˆ` 误植），译文按代码语义重排，建议对照原文图 14–16 核对。
2. **表 11 注**：原文表注"lower is better"与正文表格标题"(↑)"及全文约定（负对数困惑度越高越好）矛盾，应为笔误，译文按全文约定处理并加注。
3. **图 1 与图 4 数据相同**（原文如此），译文在两处分别按原意转写。


---

## 参考文献（原文照录）

> 共 69 条。原文为 JMLR 排版提取，存在少量 OCR 瑕疵（重音符位置偏移如 "Mart́ın"、断词残留如 "Santi-ago"、连字已修复），照录未作改动；引用时请以原始 PDF 为准。

- Mart́ın Abadi, Paul Barham, Jianmin Chen, Zhifeng Chen, Andy Davis, Jeffrey Dean, Matthieu Devin, Sanjay Ghemawat, Geoffrey Irving, Michael Isard, et al. Tensorflow: A system for large-scale machine learning. In 12th{USENIX} symposium on operating systems design and implementation ({OSDI} 16), pages 265–283, 2016.
- Iz Beltagy, Matthew E Peters, and Arman Cohan. Longformer: The long-document trans-former. arXiv preprint arXiv:2004.05150 , 2020.
- Jonathan Berant, Andrew Chou, Roy Frostig, and Percy Liang. Semantic parsing on free-base from question-answer pairs. In Proceedings of the 2013 conference on empirical methods in natural language processing , pages 1533–1544, 2013.
- Tom B Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, Jared Kaplan, Prafulla Dhariwal, Arvind Neelakantan, Pranav Shyam, Girish Sastry, Amanda Askell, et al.
- Language models are few-shot learners. arXiv preprint arXiv:2005.14165 , 2020.
- Rewon Child, Scott Gray, Alec Radford, and Ilya Sutskever. Generating long sequences with sparse transformers. arXiv preprint arXiv:1904.10509 , 2019.
- Kyunghyun Cho and Yoshua Bengio. Exponentially increasing the capacity-to-computation ratio for conditional computation in deep learning. arXiv preprint arXiv:1406.7362, 2014.
- Peter Clark, Isaac Cowhey, Oren Etzioni, Tushar Khot, Ashish Sabharwal, Carissa Schoenick, and Oyvind Tafjord. Think you have solved question answering? try arc, the ai2 reasoning challenge. arXiv preprint arXiv:1803.05457 , 2018.
- Gon¸ calo M Correia, Vlad Niculae, and Andŕe FT Martins. Adaptively sparse transformers. arXiv preprint arXiv:1909.00015 , 2019.
- Jacob Devlin, Ming-Wei Chang, Kenton Lee, and Kristina Toutanova. Bert: Pre-training of deep bidirectional transformers for language understanding. arXiv preprint arXiv:1810.04805, 2018.
- David Eigen, Marc’Aurelio Ranzato, and Ilya Sutskever. Learning factored representations in a deep mixture of experts. arXiv preprint arXiv:1312.4314 , 2013.
- Angela Fan, Shruti Bhosale, Holger Schwenk, Zhiyi Ma, Ahmed El-Kishky, Siddharth Goyal, Mandeep Baines, Onur Celebi, Guillaume Wenzek, Vishrav Chaudhary, et al. Beyond english-centric multilingual machine translation. Journal of Machine Learning Research, 22(107):1–48, 2021.
- William Fedus, Ian Goodfellow, and Andrew M Dai. Maskgan: Better text generation via filling in the . arXiv preprint arXiv:1801.07736 , 2018.
- Trevor Gale, Matei Zaharia, Cliff Young, and Erich Elsen. Sparse gpu kernels for deep learning. arXiv preprint arXiv:2006.10901 , 2020.
- Scott Gray, Alec Radford, and Diederik P Kingma. Gpu kernels for block-sparse weights. https://openai.com/blog/block-sparse-gpu-kernels/, 2017.
- Kelvin Guu, Kenton Lee, Zora Tung, Panupong Pasupat, and Ming-Wei Chang. Realm: Retrieval-augmented language model pre-training. arXiv preprint arXiv:2002.08909 , 2020.
- Aaron Harlap, Deepak Narayanan, Amar Phanishayee, Vivek Seshadri, Nikhil Devanur, Greg Ganger, and Phil Gibbons. Pipedream: Fast and efficient pipeline parallel dnn training. arXiv preprint arXiv:1806.03377 , 2018.
- Karl Moritz Hermann, Tomas Kocisky, Edward Grefenstette, Lasse Espeholt, Will Kay, Mustafa Suleyman, and Phil Blunsom. Teaching machines to read and comprehend.
- In C. Cortes, N. Lawrence, D. Lee, M. Sugiyama, and R. Garnett, editors, Ad-vances in Neural Information Processing Systems , volume 28, pages 1693–1701. Cur-ran Associates, Inc., 2015. URL https://proceedings.neurips.cc/paper/2015/file/ afdec7005cc9f14302cd0474fd0f3c96-Paper.pdf.
- Geoffrey Hinton, Oriol Vinyals, and Jeff Dean. Distilling the knowledge in a neural network. arXiv preprint arXiv:1503.02531 , 2015.
- Sepp Hochreiter and J¨ urgen Schmidhuber. Long short-term memory. Neural computation, 9(8):1735–1780, 1997.
- Sara Hooker. The hardware lottery. arXiv preprint arXiv:2009.06489 , 2020.
- Yanping Huang, Youlong Cheng, Ankur Bapna, Orhan Firat, Dehao Chen, Mia Chen, HyoukJoong Lee, Jiquan Ngiam, Quoc V Le, Yonghui Wu, et al. Gpipe: Efficient training of giant neural networks using pipeline parallelism. In Advances in neural information processing systems, pages 103–112, 2019.
- Robert A Jacobs, Michael I Jordan, Steven J Nowlan, and Geoffrey E Hinton. Adaptive mixtures of local experts. Neural computation, 3(1):79–87, 1991.
- Michael I Jordan and Robert A Jacobs. Hierarchical mixtures of experts and the em algorithm. Neural computation, 6(2):181–214, 1994.
- Mandar Joshi, Eunsol Choi, Daniel S Weld, and Luke Zettlemoyer. Triviaqa: A large scale distantly supervised challenge dataset for reading comprehension. arXiv preprint arXiv:1705.03551, 2017.
- Jared Kaplan, Sam McCandlish, Tom Henighan, Tom B Brown, Benjamin Chess, Rewon Child, Scott Gray, Alec Radford, Jeffrey Wu, and Dario Amodei. Scaling laws for neural language models. arXiv preprint arXiv:2001.08361 , 2020.
- Nikita Kitaev, Lukasz Kaiser, and Anselm Levskaya. Reformer: The efficient transformer. arXiv preprint arXiv:2001.04451 , 2020.
- Tom Kwiatkowski, Jennimaria Palomaki, Olivia Redfield, Michael Collins, Ankur Parikh, Chris Alberti, Danielle Epstein, Illia Polosukhin, Jacob Devlin, Kenton Lee, et al. Natural questions: a benchmark for question answering research. Transactions of the Association for Computational Linguistics , 7:453–466, 2019.
- Guillaume Lample, Alexandre Sablayrolles, Marc’Aurelio Ranzato, Ludovic Denoyer, and Herv́e J́egou. Large memory layers with product keys. InAdvances in Neural Information Processing Systems, pages 8548–8559, 2019.
- Katherine Lee, Daphne Ippolito, Andrew Nystrom, Chiyuan Zhang, Douglas Eck, Chris Callison-Burch, and Nicholas Carlini. Deduplicating training data makes language models better. arXiv preprint arXiv:2107.06499 , 2021.
- Dmitry Lepikhin, HyoukJoong Lee, Yuanzhong Xu, Dehao Chen, Orhan Firat, Yanping Huang, Maxim Krikun, Noam Shazeer, and Zhifeng Chen. Gshard: Scaling giant models with conditional computation and automatic sharding. arXiv preprint arXiv:2006.16668, 2020.
- Paulius Micikevicius, Sharan Narang, Jonah Alben, Gregory Diamos, Erich Elsen, David Garcia, Boris Ginsburg, Michael Houston, Oleksii Kuchaiev, Ganesh Venkatesh, et al.
- Mixed precision training. arXiv preprint arXiv:1710.03740 , 2017.
- Shashi Narayan, Shay B Cohen, and Mirella Lapata. Don’t give me the details, just the summary! topic-aware convolutional neural networks for extreme summarization. arXiv preprint arXiv:1808.08745, 2018.
- Yixin Nie, Adina Williams, Emily Dinan, Mohit Bansal, Jason Weston, and Douwe Kiela.
- Adversarial nli: A new benchmark for natural language understanding. arXiv preprint arXiv:1910.14599, 2019.
- Joan Puigcerver, Carlos Riquelme, Basil Mustafa, Cedric Renggli, Andŕe Susano Pinto, Sylvain Gelly, Daniel Keysers, and Neil Houlsby. Scalable transfer learning with expert models. arXiv preprint arXiv:2009.13239 , 2020.
- Alec Radford, Karthik Narasimhan, Tim Salimans, and Ilya Sutskever. Improving language understanding by generative pre-training, 2018.
- Colin Raffel, Noam Shazeer, Adam Roberts, Katherine Lee, Sharan Narang, Michael Matena, Yanqi Zhou, Wei Li, and Peter J Liu. Exploring the limits of transfer learning with a unified text-to-text transformer. arXiv preprint arXiv:1910.10683 , 2019.
- Samyam Rajbhandari, Jeff Rasley, Olatunji Ruwase, and Yuxiong He. Zero: Memory opti-mization towards training a trillion parameter models. arXiv preprint arXiv:1910.02054, 2019.
- Pranav Rajpurkar, Jian Zhang, Konstantin Lopyrev, and Percy Liang. Squad: 100,000+ questions for machine comprehension of text. arXiv preprint arXiv:1606.05250 , 2016.
- Prajit Ramachandran and Quoc V Le. Diversity and depth in per-example routing models.
- In International Conference on Learning Representations, 2018.
- Herbert Robbins. Some aspects of the sequential design of experiments. Bulletin of the American Mathematical Society, 58(5):527–535, 1952.
- Adam Roberts, Colin Raffel, and Noam Shazeer. How much knowledge can you pack into the parameters of a language model? arXiv preprint arXiv:2002.08910 , 2020.
- Clemens Rosenbaum, Tim Klinger, and Matthew Riemer. Routing networks: Adaptive selection of non-linear functions for multi-task learning. arXiv preprint arXiv:1711.01239, 2017.
- Keisuke Sakaguchi, Ronan Le Bras, Chandra Bhagavatula, and Yejin Choi. Winogrande: An adversarial winograd schema challenge at scale. In Proceedings of the AAAI Conference on Artificial Intelligence , volume 34, pages 8732–8740, 2020.
- Victor Sanh, Lysandre Debut, Julien Chaumond, and Thomas Wolf. Distilbert, a distilled version of bert: smaller, faster, cheaper and lighter, 2019.
- Noam Shazeer. Glu variants improve transformer, 2020.
- Noam Shazeer, Azalia Mirhoseini, Krzysztof Maziarz, Andy Davis, Quoc Le, Geoffrey Hin-ton, and Jeff Dean. Outrageously large neural networks: The sparsely-gated mixture-of-experts layer. arXiv preprint arXiv:1701.06538 , 2017.
- Noam Shazeer, Youlong Cheng, Niki Parmar, Dustin Tran, Ashish Vaswani, Penporn Koanantakool, Peter Hawkins, HyoukJoong Lee, Mingsheng Hong, Cliff Young, et al.
- Mesh-tensorflow: Deep learning for supercomputers. In Advances in Neural Information Processing Systems, pages 10414–10423, 2018.
- Mohammad Shoeybi, Mostofa Patwary, Raul Puri, Patrick LeGresley, Jared Casper, and Bryan Catanzaro. Megatron-lm: Training multi-billion parameter language models using gpu model parallelism. arXiv preprint arXiv:1909.08053 , 2019.
- Nitish Srivastava, Geoffrey E. Hinton, Alex Krizhevsky, Ilya Sutskever, and Ruslan Salakhutdinov. Dropout: a simple way to prevent neural networks from overfitting.
- Journal of Machine Learning Research , 15(1):1929–1958, 2014. URL http://www.cs. toronto.edu/~rsalakhu/papers/srivastava14a.pdf.
- Emma Strubell, Ananya Ganesh, and Andrew McCallum. Energy and policy considerations for deep learning in nlp. arXiv preprint arXiv:1906.02243 , 2019.
- Sainbayar Sukhbaatar, Edouard Grave, Piotr Bojanowski, and Armand Joulin. Adaptive attention span in transformers. arXiv preprint arXiv:1905.07799 , 2019.
- Rich Sutton. The Bitter Lesson.http://www.incompleteideas.net/IncIdeas/BitterLesson.html, 2019.
- Richard S Sutton and Andrew G Barto. Reinforcement learning: An introduction. Stanford University, 2018.
- Wilson L Taylor. “cloze procedure”: A new tool for measuring readability. Journalism quarterly, 30(4):415–433, 1953.
- Ashish Vaswani, Noam Shazeer, Niki Parmar, Jakob Uszkoreit, Llion Jones, Aidan N Gomez, Lukasz Kaiser, and Illia Polosukhin. Attention is all you need. In Advances in neural information processing systems , pages 5998–6008, 2017.
- Alex Wang, Amanpreet Singh, Julian Michael, Felix Hill, Omer Levy, and Samuel R Bow-man. Glue: A multi-task benchmark and analysis platform for natural language under-standing. arXiv preprint arXiv:1804.07461 , 2018.
- Alex Wang, Yada Pruksachatkun, Nikita Nangia, Amanpreet Singh, Julian Michael, Felix Hill, Omer Levy, and Samuel Bowman. Superglue: A stickier benchmark for general-purpose language understanding systems. In Advances in Neural Information Processing Systems, pages 3266–3280, 2019.
- Shibo Wang and Pankaj Kanwar. Bfloat16: The secret to high performance on cloud tpus.
- Google Cloud Blog, 2019.
- Linting Xue, Noah Constant, Adam Roberts, Mihir Kale, Rami Al-Rfou, Aditya Siddhant, Aditya Barua, and Colin Raffel. mt5: A massively multilingual pre-trained text-to-text transformer. arXiv preprint arXiv:2010.11934 , 2020.
- Zhilin Yang, Zihang Dai, Yiming Yang, Jaime Carbonell, Ruslan Salakhutdinov, and Quoc V. Le. Xlnet: Generalized autoregressive pretraining for language understanding, 2020.
- Manzil Zaheer, Guru Guruganesh, Avinava Dubey, Joshua Ainslie, Chris Alberti, Santi-ago Ontanon, Philip Pham, Anirudh Ravula, Qifan Wang, Li Yang, et al. Big bird: Transformers for longer sequences. arXiv preprint arXiv:2007.14062 , 2020.