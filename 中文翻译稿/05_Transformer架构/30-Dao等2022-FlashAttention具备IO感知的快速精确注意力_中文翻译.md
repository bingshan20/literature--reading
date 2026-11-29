# FlashAttention：具备 IO 感知的快速且内存高效的精确注意力

> **文献信息**：Dao, T., Fu, D. Y., Ermon, S., Rudra, A., & Ré, C. (2022). FlashAttention: Fast and memory-efficient exact attention with IO-awareness. *NeurIPS 2022*（arXiv:2205.14135v2）. 
> **清单编号**：#30（05_Transformer 架构类）| PDF 共 34 页（正文 10 页 + 参考文献 6 页 + 附录 A–E 约 18 页） 
> **历史地位**：注意力计算 IO 复杂度优化的奠基文献——tiling + 重计算两大技术使精确注意力摆脱 O(N²) HBM 访问；现代 LLM 推理/训练栈的标准组件（含本课题的 Qwen 系列推理后端）。

**作者与单位**：Tri Dao、Daniel Y. Fu、Stefano Ermon、Christopher Ré（Stanford University 计算机科学系）；Atri Rudra（University at Buffalo, SUNY 计算机科学与工程系）。2022 年 6 月 24 日。

---

## 摘要

Transformer 在长序列上又慢又耗内存，因为自注意力在序列长度上的时间与内存复杂度是二次的。近似注意力方法试图通过牺牲模型质量来降低计算复杂度，但往往不能带来墙上时钟（wall-clock）加速。我们主张缺失的原则是让注意力算法**具备 IO 感知**（IO-aware）——考虑 GPU 各级内存层级之间的读写。我们提出 **FlashAttention**，一种 IO 感知的精确注意力算法，用**分块**（tiling）减少 GPU 高带宽内存（HBM）与 GPU 片上 SRAM 之间的内存读写次数。我们分析 FlashAttention 的 IO 复杂度，证明它比标准注意力需要更少的 HBM 访问，且在一段 SRAM 大小范围内是最优的。我们还将 FlashAttention 扩展到块稀疏注意力，得到比任何既有近似注意力都快的算法。FlashAttention 让 Transformer 训练更快：BERT-large（序列长 512）比 MLPerf 1.1 训练速度纪录端到端快 15%、GPT-2（序列长 1K）快 3 倍、长程竞技场（序列长 1K–4K）快 2.4 倍。FlashAttention 与块稀疏 FlashAttention 使 Transformer 拥有更长上下文，产出更高质量的模型（GPT-2 困惑度好 0.7、长文档分类提升 6.4 个点）与全新能力：首个在 Path-X 挑战上取得优于随机水平的 Transformer（序列长 16K），以及首个在 Path-256 上取得优于随机水平的序列模型（序列长 64K）。

---

## 1 引言

Transformer 模型 [82] 已成为自然语言处理、图像分类等应用中最广泛使用的架构。Transformer 变得更大 [5]、更深 [83]，但赋予它们更长的上下文仍然困难 [80]，因为其核心的自注意力模块在序列长度上的时间与内存复杂度是二次的。一个重要问题是：让注意力更快、更省内存能否帮助 Transformer 应对长序列的运行时与内存挑战。

许多近似注意力方法致力于降低注意力的计算与内存需求，从稀疏近似 [51, 74] 到低秩近似 [12, 50, 84] 及其组合 [3, 9, 92]。尽管这些方法把计算需求降到线性或近线性，许多并不能对标准注意力展现出墙上时钟加速，因而未被广泛采纳。一个主要原因是它们聚焦于 **FLOP 削减**（可能与墙上时钟速度不相关）而**忽视内存访问（IO）的开销**。

本文主张缺失的原则是让注意力算法**IO 感知** [1]——即仔细考虑对快慢不同层级内存的读写（如在快速 GPU 片上 SRAM 与相对慢的 GPU HBM 之间 [45]，图 1 左）。在现代 GPU 上，计算速度已超过内存速度 [61, 62, 63]，Transformer 中大多数操作受内存访问瓶颈制约 [43]。IO 感知算法对类似受内存制约的操作至关重要——当读写数据占运行时大部分时——如数据库连接 [71]、图像处理 [70]、数值线性代数 [4] 等 [40, 85]。然而 PyTorch、Tensorflow 等常见 Python 深度学习接口不允许对内存访问的细粒度控制。

我们提出 **FlashAttention**，一种以远少内存访问计算**精确**注意力的新算法。我们的主要目标是避免把注意力矩阵读出/写入 HBM。这要求 (i) 在访问不到全部输入的情况下计算 softmax 归约；(ii) 不为反向传播存储大型中间注意力矩阵。我们用两项成熟技术应对这些挑战：(i) 重构注意力计算，把输入分块、对输入块做多趟扫描，从而**增量地**执行 softmax 归约（即 tiling/分块）；(ii) 存储前向传播的 softmax 归一化因子，以便反向传播时在片上**快速重计算**注意力——比从 HBM 读中间注意力矩阵的标准做法更快。我们用 CUDA 实现 FlashAttention 以实现对内存访问的细粒度控制，并把所有注意力操作融合（fuse）进单个 GPU 核（kernel）。即便重计算带来 FLOP 增加，得益于大幅减少的 HBM 访问量，我们的算法**比标准注意力跑得更快**（GPT-2 上至多 7.6 倍 [67]，图 1 右）且**用内存更少**——序列长度上线性。

我们分析 FlashAttention 的 IO 复杂度 [1]，证明它需要 Θ(N²d²/M⁻¹) 次 HBM 访问（d 为头维度、M 为 SRAM 大小），相比之下标准注意力需要 Ω(Nd + N²)。对典型的 d 与 M 值，FlashAttention 的 HBM 访问比标准注意力少很多倍（至多 9 倍，图 2）。此外我们给出下界，证明**没有任何精确注意力算法**能在所有 SRAM 大小上渐近地改进 HBM 访问次数。

我们还展示 FlashAttention 可作为实现近似注意力算法潜力的有用原语（primitive）——克服其内存访问开销问题。作为概念验证，我们实现了**块稀疏 FlashAttention**，一种比 FlashAttention 本身还快 2–4 倍的稀疏注意力算法，可扩展到 64K 序列长度。我们证明块稀疏 FlashAttention 的 IO 复杂度按稀疏率成比例优于 FlashAttention。第 5 节讨论向其他操作（多 GPU 注意力、核回归、块稀疏矩阵乘）的进一步扩展。我们开源了 FlashAttention。[^1]

> [^1] 代码：https://github.com/HazyResearch/flash-attention

我们实证验证 FlashAttention 加速模型训练并通过建模更长上下文提升模型质量：

- **更快的模型训练**：BERT-large（序列长 512）比 MLPerf 1.1 [58] 的训练速度纪录快 15%；GPT-2（序列长 1K）比 HuggingFace [87] 与 Megatron-LM [77] 的基线实现快 3 倍；长程竞技场（序列长 1K–4K）比基线快 2.4 倍。
- **更高质量的模型**：FlashAttention 把 Transformer 扩展到更长序列，提升质量并启用新能力。GPT-2 困惑度改善 0.7；长文档分类 [13] 因建模更长序列提升 6.4 个点。FlashAttention 使首个 Transformer 仅靠更长的序列长度（16K）在 Path-X [80] 挑战上取得优于随机的表现。块稀疏 FlashAttention 使 Transformer 扩展到更长序列（64K），产出我们所知的首个在 Path-256 上取得优于随机表现的序列模型。
- **注意力基准测试**：在 128 到 2K 的常见序列长度上，FlashAttention 比标准注意力实现快至多 3 倍，并可扩展到 64K。序列长 512 以内，FlashAttention 比任何既有注意力方法都快且更省内存；序列长超过 1K 后，一些近似方法（如 Linformer）开始变快。另一方面，块稀疏 FlashAttention 比我们所知的所有既有近似注意力方法都快。

## 2 背景

### 2.1 硬件性能

我们聚焦 GPU；其他硬件加速器上性能类似 [46, 48]。

**GPU 内存层级**（图 1 左）：GPU 内存层级由多种大小与速度不同的内存构成，越小越快。以 A100 GPU 为例：40–80GB 高带宽内存（HBM），带宽 1.5–2.0 TB/s；108 个流式多处理器各 192KB 片上 SRAM，带宽估计约 19 TB/s [44, 45]。片上 SRAM 比 HBM 快一个数量级，但小许多个数量级。随着计算相对内存速度变快 [61, 62, 63]，操作日益受内存（HBM）访问瓶颈制约，因此利用快速 SRAM 变得更重要。

**执行模型**：GPU 用海量线程执行一个操作（称为核）。每个核从 HBM 加载输入到寄存器与 SRAM，计算，然后把输出写回 HBM。

**性能特征**：按计算与内存访问的平衡，操作可分为**计算受限**（compute-bound）或**内存受限**（memory-bound），常用**算术强度**（arithmetic intensity，每字节内存访问的算术操作数）度量 [85]：

1. **计算受限**：操作耗时由算术操作数决定，访问 HBM 的时间小得多。典型例子是大内维度的矩阵乘、大通道数卷积。
2. **内存受限**：操作耗时由内存访问次数决定，计算时间小得多。例子包括多数其他操作：逐元素操作（激活、dropout）与归约（求和、softmax、batch norm、layer norm）。

**核融合（kernel fusion）**：加速内存受限操作最常见的方法：若多个操作作用于同一输入，输入可以只从 HBM 加载一次而非每个操作各加载一次。编译器能自动融合许多逐元素操作 [53, 65, 75]。然而在模型训练中，中间值仍需写出到 HBM 以备反向传播，降低了朴素核融合的有效性。

### 2.2 标准注意力实现

给定输入序列 Q、K、V ∈ R^{N×d}（N 为序列长度、d 为头维度），计算注意力输出 O ∈ R^{N×d}：

S = QK^T ∈ R^{N×N}，　P = softmax(S) ∈ R^{N×N}，　O = PV ∈ R^{N×d}

其中 softmax 按行施加。标准实现把矩阵 S 与 P 物化（materialize）到 HBM，占 O(N²) 内存。通常 N ≫ d（如 GPT-2 中 N = 1024、d = 64）。标准实现见算法 0。由于部分或大多数操作是内存受限的（如 softmax），大量内存访问转化为缓慢的墙上时钟时间。对注意力矩阵施加的其他逐元素操作（如对 S 的掩蔽、对 P 的 dropout）加剧了这一问题，因此已有许多融合若干逐元素操作的尝试（如把掩蔽与 softmax 融合 [77]）。

**算法 0　标准注意力实现**
```
要求：Q, K, V ∈ R^{N×d} 在 HBM 中。
1: 按块从 HBM 加载 Q, K，计算 S = QK^T，将 S 写入 HBM。
2: 从 HBM 读 S，计算 P = softmax(S)，将 P 写入 HBM。
3: 按块从 HBM 加载 P 和 V，计算 O = PV，将 O 写入 HBM。
4: 返回 O。
```

3.2 节将展示标准注意力的 HBM 访问在序列长度 N 上是二次的，并比较标准注意力与 FlashAttention 的 FLOP 数与 HBM 访问数。

## 3 FlashAttention：算法、分析与扩展

我们展示如何以更少的 HBM 读写计算精确注意力、且不为反向传播存储大型中间矩阵。这产出既省内存又墙上时钟更快的注意力算法。我们分析其 IO 复杂度，展示所需 HBM 访问远少于标准注意力；并进一步把 FlashAttention 作为原语扩展到块稀疏注意力。为便于叙述这里聚焦前向传播；附录 B 含反向传播细节。

### 3.1 用分块与重计算的高效注意力算法

给定 HBM 中的输入 Q、K、V ∈ R^{N×d}，我们要计算注意力输出 O ∈ R^{N×d} 并写回 HBM，目标是把 HBM 访问量降到 N 的次二次。我们用两项成熟技术（**分块、重计算**）克服以次二次 HBM 访问计算精确注意力的技术挑战，见算法 1。主思想：把输入 Q、K、V 切成块，从慢速 HBM 装载到快速 SRAM，然后对这些块计算注意力输出。把每块的输出在相加前用正确的归一化因子缩放，最终得到正确结果。

**分块（tiling）**。我们按块计算注意力。softmax 把 K 的各列耦合在一起，因此我们用带缩放的分解处理大 softmax [51, 60, 66]。为数值稳定，向量 x ∈ R^B 的 softmax 计算为：

m(x) := max_i x_i，　f(x) := [e^{x_1 − m(x)}, …, e^{x_B − m(x)}]，　ℓ(x) := Σ_i f(x)_i，　softmax(x) := f(x)/ℓ(x)

对向量 x^(1)、x^(2) ∈ R^B，可以分解拼接后 x = [x^(1) x^(2)] ∈ R^{2B} 的 softmax：

m(x) = max(m(x^(1)), m(x^(2)))，　f(x) = [e^{m(x^(1)) − m(x)} f(x^(1)), e^{m(x^(2)) − m(x)} f(x^(2))]
ℓ(x) = e^{m(x^(1)) − m(x)} ℓ(x^(1)) + e^{m(x^(2)) − m(x)} ℓ(x^(2))，　softmax(x) = f(x)/ℓ(x)

因此只要跟踪额外统计量 (m(x), ℓ(x))，就可以**一次一块地**计算 softmax。[^2] 于是我们把输入 Q、K、V 切成块（算法 1 行 3），沿带统计量计算 softmax 值（行 10），并合并结果（行 12）。

> [^2] 这种聚合方式称为代数聚合（algebraic aggregation）[33]。

**重计算（recomputation）**。目标之一是不为反向传播存储 O(N²) 中间值。反向传播通常需要矩阵 S、P ∈ R^{N×N} 来计算对 Q、K、V 的梯度。但通过存储输出 O 与 softmax 归一化统计 (m, ℓ)，我们可以在反向传播中从 SRAM 里的 Q、K、V 块**轻易重计算**注意力矩阵 S 和 P。这可视为一种**选择性梯度检查点**（selective gradient checkpointing）[10, 34]。虽然梯度检查点已被建议用于降低内存峰值 [66]，但（据我们所知）所有实现都得以速度换内存。相比之下，即便 FLOP 更多，我们的重计算因 HBM 访问减少反而**加速**了反向传播（图 2）。完整的反向传播描述见附录 B。

**实现细节：核融合**。分块使我们能把算法实现在**单个 CUDA 核**里：从 HBM 加载输入，执行所有计算步骤（矩阵乘、softmax、可选的掩蔽与 dropout、矩阵乘），然后把结果写回 HBM（掩蔽与 dropout 见附录 B）。这避免了反复对 HBM 读写输入输出。

**算法 1　FlashAttention**
```
要求：Q, K, V ∈ R^{N×d} 在 HBM 中；片上 SRAM 大小 M。
1: 设块大小 Bc = ⌈M/4d⌉，Br = min(⌈M/4d⌉, d)。
2: 在 HBM 中初始化 O = (0)^{N×d}，ℓ = (0)^N，m = (−∞)^N。
3: 把 Q 分成 Tr = ⌈N/Br⌉ 块 Q_1…Q_Tr（各 Br×d），把 K、V 分成 Tc = ⌈N/Bc⌉ 块 K_1…K_Tc、V_1…V_Tc（各 Bc×d）。
4: 把 O 分成 Tr 块 O_i（各 Br×d），ℓ 分成 Tr 块 ℓ_i，m 分成 Tr 块 m_i。
5: for 1 ≤ j ≤ Tc do
6:   从 HBM 把 K_j、V_j 装载到片上 SRAM。
7:   for 1 ≤ i ≤ Tr do
8:     从 HBM 把 Q_i、O_i、ℓ_i、m_i 装载到片上 SRAM。
9:     片上计算 S_ij = Q_i K_j^T ∈ R^{Br×Bc}。
10:    片上计算 m̃_ij = rowmax(S_ij) ∈ R^{Br}，P̃_ij = exp(S_ij − m̃_ij)（逐元素），ℓ̃_ij = rowsum(P̃_ij) ∈ R^{Br}。
11:    片上计算 m_i^new = max(m_i, m̃_ij)，ℓ_i^new = e^{m_i − m_i^new} ℓ_i + e^{m̃_ij − m_i^new} ℓ̃_ij ∈ R^{Br}。
12:    把 O_i ← diag(ℓ_i^new)^{-1} (diag(ℓ_i) e^{m_i − m_i^new} O_i + e^{m̃_ij − m_i^new} P̃_ij V_j) 写入 HBM。
13:    把 ℓ_i ← ℓ_i^new、m_i ← m_i^new 写入 HBM。
14:  end for
15: end for
16: 返回 O。
```

我们陈述 FlashAttention 的正确性、运行时与内存需求（证明在附录 C）。

**定理 1**　算法 1 返回 O = softmax(QK^T)V，FLOP 为 O(N²d)，且在输入与输出之外只需 O(N) 附加内存。

### 3.2 分析：FlashAttention 的 IO 复杂度

**定理 2**　设 N 为序列长度、d 为头维度、M 为 SRAM 大小且 d ≤ M ≤ Nd。标准注意力（算法 0）需要 Θ(Nd + N²) 次 HBM 访问，而 FlashAttention（算法 1）需要 **Θ(N²d²M⁻¹)** 次 HBM 访问。

对典型值 d（64–128）与 M（约 100KB），d² 比 M 小许多倍，因此 FlashAttention 的 HBM 访问比标准实现少许多倍，带来更快执行与更低内存占用（4.3 节验证）。

证明思路：给定 SRAM 大小 M，可以装载大小 Θ(M) 的 K、V 块（算法 1 行 6）。对每个 K、V 块，遍历所有 Q 块（行 8）计算中间值，产生对 Q 的 Θ(NdM⁻¹) 趟扫描。每趟装载 Θ(Nd) 个元素，合计 Θ(N²d²M⁻¹) 次 HBM 访问。类似可证标准注意力反向传播需要 Θ(Nd + N²) 次 HBM 访问而 FlashAttention 反向传播需要 Θ(N²d²M⁻¹)（附录 B）。

我们证明一个下界：计算精确注意力时，不能对所有 M（SRAM 大小）的值都渐近改进 HBM 访问次数。

**命题 3**　设 N 为序列长度、d 为头维度、M 为 SRAM 大小且 d ≤ M ≤ Nd。不存在一个算法能在整个 M ∈ [d, Nd] 范围上以 o(N²d²M⁻¹) 次 HBM 访问计算精确注意力。

证明依赖：当 M = Θ(Nd) 时，任何算法必须执行 Ω(N²d²M⁻¹) = Ω(Nd) 次 HBM 访问。这种在 M 的子区间上的下界在流式算法文献中常见 [88]。以 M 为参数的参数化复杂度 [27] 下界留作未来工作。

我们验证 HBM 访问次数是注意力运行时的主要决定因素。图 2（左）：尽管 FlashAttention 因反向重计算的 FLOP 比标准注意力多（66.6 vs 75.2 GFLOPs），HBM 读写却少得多（4.4 vs 40.3 GB），运行时快得多（7.3 vs 41.7 ms）。图 2（中）：改变块大小 Bc 得到不同 HBM 访问量并测量前向运行时——块越大、访问越少、越快；块大小超过 256 后运行时受其他因素（算术操作）瓶颈制约，且更大的块放不进小 SRAM。

### 3.3 扩展：块稀疏 FlashAttention

我们把 FlashAttention 扩展到近似注意力：提出**块稀疏 FlashAttention**，其 IO 复杂度按稀疏率成比例小于 FlashAttention。

给定输入 Q、K、V ∈ R^{N×d} 与掩蔽矩阵 M̃ ∈ {0,1}^{N×N}，要计算 S = QK^T，P = softmax(S ⊙ M̃)，O = PV（(S ⊙ M̃)_kl = S_kl 若 M̃_kl = 1，否则 −∞）。要求 M̃ 具有块形式：对块大小 Br、Bc，M̃_kl = M_ij 其中 i = ⌊k/Br⌋、j = ⌊l/Bc⌋，某 M ∈ {0,1}^{⌈N/Br⌉×⌈N/Bc⌉}。

给定预定义块稀疏掩蔽 M，我们可以轻松改写算法 1 使其只计算注意力矩阵的非零块——算法与算法 1 相同，只是**跳过零块**（算法 5 见附录 B）。

**命题 4**　块稀疏 FlashAttention（算法 5）需要 **Θ(Nd + N²d²M⁻¹s)** 次 HBM 访问，s 为块稀疏掩蔽中非零块的比例。

块稀疏对 IO 复杂度中较大的项带来按稀疏率的直接改进。对长序列，s 常设为 N^{-1/2} [11] 或 N^{-1} log N [3, 17, 92]，得到 Θ(N√N) 或 Θ(N log N) 的 IO 复杂度。下游实验我们用固定的**蝶形（butterfly）稀疏模式** [17]，它已被证明能逼近任意稀疏 [16]。图 2（右）验证随稀疏度增加，块稀疏 FlashAttention 的运行时成比例改进。在 LRA 基准上块稀疏 FlashAttention 取得 2.8 倍加速，同时与标准注意力表现相当（第 4 节）。

## 4 实验

我们评估用 FlashAttention 训练 Transformer 模型的影响，验证训练时间与模型精度两个主张，并报告注意力运行时与内存基准：

- **训练速度**：FlashAttention 比 MLPerf 1.1 [58] 的 BERT 速度纪录快 15%，GPT-2 上比 HuggingFace [87] 至多快 3 倍、比 Megatron [77] 快 1.8 倍，LRA 基准快 2.4 倍。
- **质量**：FlashAttention 把 Transformer 扩展到更长序列。上下文 4K 的 FlashAttention GPT-2 比上下文 1K 的 Megatron GPT-2 训练更快且困惑度好 0.7。更长序列建模在两个长文档分类任务上提升 6.4 个点。FlashAttention 产出首个能在 Path-X（序列长 16K）上取得优于随机表现的 Transformer；块稀疏 FlashAttention 产出我们所知首个能在 Path-256（序列长 64K）上取得优于随机表现的序列模型。
- **注意力基准**：确认 FlashAttention 内存占用随序列长度线性增长，常见序列长度（至 2K）下比标准注意力至多快 3 倍；块稀疏 FlashAttention 运行时随序列长度线性且比所有既有近似注意力基线都快。

### 4.1 FlashAttention 带来更快的模型

**BERT**。FlashAttention 取得我们所知的最快单节点 BERT 训练速度。在 Wikipedia 上训练 BERT-large [22]，与 MLPerf 1.1 训练速度纪录的 Nvidia 实现比较（表 1），快 15%。

**表 1：BERT-large 训练时间**（从 MLPerf 提供的同一初始化出发，达到掩蔽语言建模目标精度 72.0%；8×A100 GPU 上 10 次平均）

| BERT 实现 | 训练时间（分钟） |
|---|---|
| Nvidia MLPerf 1.1 [58] | 20.0 ± 1.5 |
| FlashAttention（本文） | **17.4 ± 1.4** |

**GPT-2**。在大型 OpenWebtext 数据集 [32] 上，FlashAttention 的 GPT-2 训练 [67] 比广泛使用的 HuggingFace [87] 与 Megatron-LM [77] 实现更快。表 2 显示对 Huggingface 至多 3 倍端到端加速、对 Megatron-LM 至多 1.7 倍。FlashAttention 取得与另两个实现相同的困惑度（未改动模型定义）。附录 E 的验证困惑度曲线确认 FlashAttention 与基线数值同样稳定、训练/验证曲线一致。

**表 2：GPT-2 small/medium**（8×A100 GPU 训练时间）

| 模型实现 | OpenWebText (ppl) | 训练时间（加速比） |
|---|---|---|
| GPT-2 small – Huggingface [87] | 18.2 | 9.5 天（1.0×） |
| GPT-2 small – Megatron-LM [77] | 18.2 | 4.7 天（2.0×） |
| GPT-2 small – FlashAttention | 18.2 | **2.7 天（3.5×）** |
| GPT-2 medium – Huggingface [87] | 14.2 | 21.0 天（1.0×） |
| GPT-2 medium – Megatron-LM [77] | 14.3 | 11.5 天（1.8×） |
| GPT-2 medium – FlashAttention | 14.3 | **6.9 天（3.0×）** |

**长程竞技场（LRA）**。在 LRA [80] 基准上比较普通 Transformer（标准实现或 FlashAttention）。各任务序列长度在 1024 到 4096 之间。遵循 Tay 等 [80] 与 Xiong 等 [90] 的实现与实验设置。[^3] 表 3 显示 FlashAttention 比标准注意力至多快 2.4 倍；块稀疏 FlashAttention 比我们测试的所有近似注意力都快。

> [^3] LRA 精度结果高度依赖调参过程 [90]；我们复现的基线比原比较 [80] 报告的更好。

**表 3：LRA 基准上的表现**（各注意力方法）

| 模型 | ListOps | 文本检索 | 图像 | Pathfinder | 平均 | 加速比 |
|---|---|---|---|---|---|---|
| Transformer | 36.0 | 63.6 | 81.6 | 42.3 | 72.7 | — |
| FlashAttention | 37.6 | 63.9 | 81.4 | 43.5 | 72.7 | **2.4×** |
| Block-sparse FlashAttention | 37.0 | 63.0 | 81.3 | 43.6 | 73.3 | **2.8×** |
| Linformer [84] | 35.6 | 55.9 | 77.7 | 37.8 | 67.6 | 2.5× |
| Linear Attention [50] | 38.8 | 63.2 | 80.7 | 42.6 | 72.5 | 2.3× |
| Performer [12] | 36.8 | 63.6 | 82.2 | 42.1 | 69.9 | 1.8× |
| Local Attention [80] | 36.1 | 60.2 | 76.7 | 40.6 | 66.6 | 1.7× |
| Reformer [51] | 36.5 | 63.8 | 78.5 | 39.6 | 69.4 | 1.3× |
| Smyrf [19] | 36.1 | 64.1 | 79.0 | 39.6 | 70.5 | 1.7× |

### 4.2 更长序列带来更好的模型

**长上下文语言建模**。FlashAttention 的运行时与内存效率使 GPT-2 上下文长度增加 4 倍后仍比 Megatron-LM 的优化实现跑得快。表 4：上下文 4K 的 FlashAttention GPT-2 比上下文 1K 的 Megatron GPT-2 仍快 30%，且困惑度好 0.7。

**表 4：GPT-2 small**（8×A100 GPU 训练时间）

| 模型实现 | 上下文长度 | OpenWebText (ppl) | 训练时间（加速比） |
|---|---|---|---|
| GPT-2 small – Megatron-LM | 1k | 18.2 | 4.7 天（1.0×） |
| GPT-2 small – FlashAttention | 1k | 18.2 | 2.7 天（1.7×） |
| GPT-2 small – FlashAttention | 2k | 17.6 | 3.0 天（1.6×） |
| GPT-2 small – FlashAttention | 4k | **17.5** | **3.6 天（1.3×）** |

**长文档分类**。更长序列训练提升 MIMIC-III [47] 与 ECtHR [6, 7] 上的表现。MIMIC-III 含重症监护室出院小结（多标签）；ECtHR 含欧洲人权法院案例（映射到涉嫌违反的公约条款）。两数据集文档都很长：MIMIC 平均 2,395 token、最长 14,562；ECtHR 平均 2,197、最长 49,392。我们评估增加预训练 RoBERTa [56] 序列长度带来的提升（位置嵌入按 Beltagy 等 [3] 重复）。表 5：16K 序列长在 MIMIC 上比 512 高 4.3 个点，8K 在 ECtHR 上比 512 高 8.5 个点。差异可能源于细微分布漂移：MIMIC-III 是专门医学文本，对文档长度分布漂移更敏感；ECtHR 是一般语言。

**表 5：不同序列长度下的长文档表现**（micro F1，FlashAttention）

| | 512 | 1024 | 2048 | 4096 | 8192 | 16384 |
|---|---|---|---|---|---|---|
| MIMIC-III [47] | 52.8 | 50.7 | 51.7 | 54.6 | 56.4 | **57.1** |
| ECtHR [6] | 72.2 | 74.3 | 77.1 | 78.6 | **80.7** | 79.2 |

**Path-X 与 Path-256**。LRA 中测试长上下文的挑战性任务：分类黑白 128×128（或 256×256）图像中两点是否有路径相连，图像按**一次一个像素**喂给 Transformer。此前所有 Transformer 要么内存耗尽要么只有随机水平表现 [80]，学界曾寻找能建模这种长上下文的替代架构 [37]。我们呈现首个能解 Path-X 与 Path-256 的 Transformer 结果（表 6）：先在 Path-64 上预训练、再用空间插值位置嵌入迁移到 Path-X。FlashAttention 在 Path-X 上达 61.4 准确率；块稀疏 FlashAttention 使 Transformer 扩展到 64K 序列长度，在 Path-256 上达 63.1。[^4]

> [^4] Path-256 需要更长序列但路径比 Path-X 短，更易取得高准确率。

**表 6：Path-X 与 Path-256**（首个能取得非随机表现的 Transformer）

| 模型 | Path-X | Path-256 |
|---|---|---|
| Transformer / Linformer / Linear Attention / Performer / Local Attention / Reformer / SMYRF | 7 | 7 |
| FlashAttention | **61.4** | 7 |
| Block-sparse FlashAttention | 56.0 | **63.1** |

### 4.3 注意力基准测试

在一片 A100 GPU（40GB HBM）上，带 dropout 与填充掩蔽，比较 FlashAttention 与块稀疏 FlashAttention 对各种注意力基线的运行时与内存。与精确、近似、稀疏注意力的参考实现比较。

**运行时**（图 3 左）：运行时随序列长度二次增长，但 FlashAttention 显著快于精确注意力基线（比 PyTorch 实现至多快 3 倍）。许多近似/稀疏注意力的运行时随序列长度线性增长，但**序列较短时 FlashAttention 因内存访问更少仍更快**。近似注意力的运行时在序列长 512 到 1024 之间开始反超 FlashAttention。另一方面，块稀疏 FlashAttention 在所有序列长度上都比我们所知的所有精确、稀疏、近似注意力实现都快。

**内存占用**（图 3 右）：FlashAttention 与块稀疏 FlashAttention 内存占用相同、随序列长度**线性**增长。FlashAttention 比精确注意力基线至多省 20 倍内存，比近似注意力基线也更省。除 Linformer 外所有算法都在 64K 之前在 A100 上内存耗尽，而 FlashAttention 仍比 Linformer 省 2 倍。

## 5 局限与未来方向

**编译到 CUDA**。我们目前构建 IO 感知注意力实现的方法要求为每个新注意力实现写新的 CUDA 核——用比 PyTorch 低级得多的语言写注意力算法、工程量大，且实现可能无法跨 GPU 架构移植。这提示需要一种支持用高级语言（如 PyTorch）写注意力算法、并编译到 IO 感知 CUDA 实现的方法——类似图像处理中的 Halide [70]。

**IO 感知深度学习**。我们相信 IO 感知方法可以超越注意力：注意力是 Transformer 中最耗内存的计算，但深度网络中每层都要碰 GPU HBM。希望本工作启发更多模块的 IO 感知实现（附录 D 讨论）。

**多 GPU IO 感知方法**。我们的实现对单 GPU 上计算注意力在常数因子内是最优的，但注意力计算可以跨多 GPU 并行 [72]，多 GPU 为 IO 分析增加一层——GPU 间数据传输的核算。希望本工作启发该方向的未来工作。

## 致谢（摘要）

我们的实现以 Apex 的 FMHA 代码为起点；感谢 Young-Jun Ko 对其 FMHA 实现的深入讲解与 CUDA 答疑；感谢 Sabri Eyuboglu、Megan Leszczynski、Laurel Orr、Yuhuai Wu、Beidi Chen、Xun Huang 对早期草本的反馈；感谢 Markus Rabe 与 Charles Staats 就其注意力算法的有益讨论。资金与算力支持来自 NIH、NSF（CCF1763315、CCF1563078、1937301 等）、ARL、ONR、产业界（Google Cloud、Salesforce 等）及 Stanford DAWN 项目（Facebook、Google、VMWare）等。

---

## 附录 A　相关工作（全译）

**IO 感知运行时优化**。对快/慢内存读写进行优化的宽泛概念在计算机科学中有悠久历史且名称众多。本工作与 IO 复杂度分析文献 [1] 联系最直接，但内存层级概念是基础性的、以多种形式出现：工作集模型 [21]、数据局部性 [86]、算术强度的 Roofline 模型 [85]、可扩展性分析 [59]，以及计算机体系结构的标准教科书处理 [40]。我们希望本工作鼓励社区在深度学习技术栈的更多部分采纳这些思想。

**结构化矩阵的高效 ML 模型**。矩阵乘是大多数机器学习模型的核心计算瓶颈。为降低计算复杂度，已有大量在更高效的矩阵集合上学习的方法。这些矩阵称为**结构化矩阵**——对维度 n×n 有次二次（o(n²)）的参数量与运行时。最常见的是稀疏与低秩矩阵，以及信号处理中的快速变换（Fourier、Chebyshev、正弦/余弦、正交多项式）。机器学习中还提出了若干更一般的结构化矩阵类：Toeplitz-like [78]、low-displacement-rank [49]、quasi-separable [25]。我们块稀疏注意力所用的**蝶形模式**的动机在于：蝶形矩阵 [15, 64] 及其乘积已被证明能以几乎最优的运行时与参数量表达任意结构化矩阵 [16, 20]。然而结构化矩阵虽在理论上高效，却未被广泛采纳——因为其效率难以转化为墙上时钟加速（稠密无约束矩阵乘有非常优化的实现），这一现象称为**硬件彩票**（hardware lottery）[41]。蝶形矩阵的扩展 [17, 18] 旨在使其更硬件友好。

**稀疏训练**。我们的块稀疏 FlashAttention 可视为让稀疏模型训练更高效的一步。稀疏模型在推理侧通过稀疏化权重矩阵压缩模型（剪枝）已见成功 [23, 38, 39, 55, 76]。在训练侧，彩票假说 [28, 29, 30] 提出大稠密网络中存在表现与原网络一样好的小子网络。我们的块稀疏 FlashAttention 也可视为注意力语境下的**固定彩票**：训练全程固定蝶形稀疏模式，观察到其在长程竞技场任务上与（稠密）FlashAttention 表现几乎一样好。

## 附录 B　算法细节（全译）

我们先推导注意力的前向与反向传播，展示二者都能以内存高效方式计算（所需额外内存是序列长度上线性而非二次）。虽然这降低了额外内存需求，但朴素实现仍产生二次 HBM 访问、执行速度慢。我们描述在 GPU 上实现前向与反向传播、减少 HBM 访问的 FlashAttention 算法，同时带来更快运行时与更小内存占用。

### B.1 内存高效的前向传播

使注意力内存高效的主要挑战是耦合 K 各列（与 V 各列）的 softmax。我们的做法是**单独计算 softmax 归一化常数以解耦各列**。该技术 [60] 已在文献 [51, 66] 中用于说明注意力计算不需要二次**额外**内存（尽管 HBM 访问数仍是二次的，导致慢的运行时）。

为简单起见这里省略 softmax 的 max 平移步骤，完整算法（附录 B.3）包含所有步骤。回忆给定输入 Q、K、V ∈ R^{N×d}，要计算 S = QK^T、P = softmax(S)、O = PV。有 S_ij = q_i^T k_j（q_i、k_j 为 Q、K 的第 i、j 列）。定义 softmax 归一化常数：

**式 (1)**　L_i = Σ_j e^{q_i^T k_j}

设 v_j 为 V 的第 j 列，则输出的第 i 列为：

**式 (2)**　o_i = Σ_j P_ij v_j = Σ_j (e^{q_i^T k_j} / L_i) v_j

可见一旦 L_i 算好，可以通过反复累加 (e^{q_i^T k_j}/L_i)·v_j 计算 o_i 而**无额外内存**。因此前向传播可用 O(n) 额外内存计算：(1) 按式 (1) 对所有 i 算 L_i（O(n) 额外内存）；(2) 按式 (2) 对所有 i 算 o_i（O(d) 额外内存）。

### B.2 内存高效的反向传播

我们推导注意力的反向传播并展示它也能以线性内存计算。Rabe 与 Staats [66] 建议对内存高效前向施加梯度检查点以避免二次额外内存；我们则**显式推导**反向传播并展示其内存高效计算方式。

设标量损失函数 φ、输出梯度 dO ∈ R^{n×d}（dO 表示 ∂φ/∂O）。要计算输入梯度 dQ、dK、dV ∈ R^{n×d}。

**dV 的梯度容易看出**。手工应用反向模式自动微分（即链式法则），矩阵记法下 dV = P^T dO，故：

**式 (3)**　dv_j = Σ_i P_ij do_i = Σ_i (e^{q_i^T k_j}/L_i) do_i

L_i 已算好，dv_j 可反复累加而无额外内存。

**dQ 与 dK 的梯度稍复杂**，经由 dP 与 dS。由式 (2) 有 dP = dO V^T，故 dP_ij = do_i^T v_j。回忆 P_i: = softmax(S_i:)。利用 y = softmax(x) 的雅可比为 diag(y) − yy^T，有：

dS_i: = (diag(P_i:) − P_i: P_i:^T) dP_i: = P_i: ⊙ dP_i: − (P_i:^T dP_i:) P_i:

（⊙ 为逐点乘）。定义：

**式 (4)**　D_i = P_i:^T dP_i: = Σ_j (e^{q_i^T k_j}/L_i) do_i^T v_j = do_i^T o_i

则 dS_i: = P_i: ⊙ dP_i: − D_i P_i:，即 dS_ij = P_ij (dP_ij − D_i)。现在可得 dQ 与 dK。回忆 S_ij = q_i^T k_j：

**式 (5)**　dq_i = Σ_j dS_ij k_j = Σ_j (e^{q_i^T k_j}/L_i)(do_i^T v_j − D_i) k_j

**式 (6)**　dk_j = Σ_i dS_ij q_i = Σ_i (e^{q_i^T k_j}/L_i)(do_i^T v_j − D_i) q_i

因此反向传播也能以 O(n) 额外内存计算：(1) 按式 (3) 对所有 j 算 dv_j（O(d)）；(2) 按式 (4) 对所有 i 算 D_i（O(n)）；(3) 按式 (5) 对所有 i 算 dq_i（O(d)）；(4) 按式 (6) 对所有 j 算 dk_j（O(d)）。

### B.3 FlashAttention 前向传播（算法 2 要点）

完整前向传播考虑 softmax 缩放常数 τ（典型 1/√d）、掩蔽函数 mask（如批次内变长序列的 key padding mask）与 dropout(p_drop)：

S = τQK^T，S_masked = mask(S)，P = softmax(S_masked)，P_dropped = dropout(P, p_drop)，O = P_dropped V

算法 2 与算法 1 结构相同，增加：行 1 初始化并保存伪随机数生成器状态 R 到 HBM；行 11 施加掩蔽；行 14 施加 dropout。我们保存输出 O、softmax 统计量 ℓ 与 m、以及伪随机数生成器状态 R 供反向传播使用。（完整 19 行伪代码见原文 Algorithm 2。）

### B.4 FlashAttention 反向传播（算法 3/4 要点）

先给出标准注意力反向传播（算法 3，完整性起见）：从 HBM 读 P、dO 按块计算 dV = P^T dO；读 dO、V 计算 dP = dO V^T；读 P、dP 计算 dS_ij = P_ij (dP_ij − Σ_l P_il dP_il)；读 dS、K 计算 dQ = dS·K；读 dS、Q 计算 dK = dS^T·Q。每步都把中间矩阵写 HBM——二次内存、二次访问。

FlashAttention 反向传播的两个关键观察：

1. **不需要从前向存储 O(N²) 的 dropout 掩蔽**——保存前向的伪随机数生成器状态、反向时重新生成 dropout 掩蔽，从而只用 O(N) 额外内存。
2. 计算 softmax 梯度时用式 (4) 的 D_i = do_i^T o_i——大小为 d 的向量点积，**替代**对大小为 N 的 P_i: 与 dP_i: 做归约（它们可能放不进 SRAM）。

算法 4（FlashAttention 反向）概念上就是 B.2 推导的块版本：外层循环装载 K_j、V_j 到 SRAM 并在片上累加 dK_j、dV_j；内层循环装载 Q_i、O_i、dO_i、dQ_i、ℓ_i、m_i，在片上重计算 S_ij = τQ_iK_j^T、掩蔽、P_ij = diag(ℓ_i)^{-1} exp(S_masked − m_i)、重生成 dropout 掩蔽 Z_ij、按 B.2 的式 (3)(5)(6) 累加 dV、dQ、dK；最后把 dQ_i、dK_j、dV_j 写回 HBM。类似前向，反向传播执行 O(N²) FLOP、只需 O(N) 额外内存。

**定理 5**　标准注意力（算法 0）反向传播需要 Θ(Nd + N²) 次 HBM 访问，而 FlashAttention 反向传播（算法 4）需要 Θ(N²d²M⁻¹) 次。（证明在附录 C。）

### B.5 与 Rabe 和 Staats [66] 的比较

概念上，FlashAttention 与 Rabe 和 Staats [66] 都用成熟的分块（或 softmax 缩放）技术 [51, 60] 处理注意力矩阵的块；为降低内存占用，都不在前向存储大注意力矩阵、在反向重计算。

**第一大差异**：Rabe 和 Staats 聚焦降低**总内存占用**（所需 GPU 内存峰值），FlashAttention 聚焦降低**内存访问**（读写次数）。如 §2 所述，内存访问量是运行时的主要决定因素；降低内存访问也必然降低总内存需求（若一操作产生 A 次内存访问，其总内存需求至多 A）。结果是 FlashAttention 比标准注意力快 2–4 倍，而 Rabe 和 Staats 大致同速或略慢。总内存方面两者都有实质节省。

**第二大差异**：块间信息传递方式。Rabe 和 Staats 用每块的**临时输出**连同 softmax 归一化统计做摘要，前向结束时用统计量合并所有块的临时输出；FlashAttention 则在处理每块后**增量更新**输出（算法 1 行 12），只需一份输出副本（而非 K 块的 K 份）——总内存需求更小。

**第三大差异**：反向传播计算方式。Rabe 和 Staats 用梯度检查点重计算注意力矩阵**和**每块的临时输出；FlashAttention 则**解析地简化**反向传播（附录 B.2、B.4），只重计算注意力矩阵、不重计算每块临时输出——降低反向内存需求并产生加速。

## 附录 C　证明（要点翻译）

**定理 1 的证明**。先数 FLOP 与额外内存：主导 FLOP 来自矩阵乘。内循环中 Q_i K_j^T（Br×d 乘 d×Bc 得 Br×Bc）与 P̃_ij V_j 各花 O(Br·Bc·d) FLOPs；内循环共执行 Tc·Tr = ⌈N/Bc⌉⌈N/Br⌉ 次，总 FLOP 为 O(N²/(Bc·Br) · Br·Bc·d) = **O(N²d)**。额外内存只需 O(N) 存储统计量 (ℓ, m)。

正确性用对 j 的**归纳法**证明：设 K_:j、V_:j 为 K、V 的前 j·Bc 行，S_:,:j = QK_:j^T，P_:,:j = softmax(S_:,:j)；设 m^(j)、ℓ^(j)、O^(j) 为外层循环第 j 轮后 HBM 中 m、ℓ、O 的值。要证第 j 轮后有 m^(j) = rowmax(S_:,:j)、ℓ^(j) = rowsum(exp(S_:,:j − m^(j)))、O^(j) = P_:,:j V_:j。j = 0 时由初始化（算法 1 行 2）成立。归纳步：内循环更新 m^(j+1) = max(m^(j), m̃)、ℓ^(j+1) = e^{m^(j)−m^(j+1)} ℓ^(j) + e^{m̃−m^(j+1)} ℓ̃；由 §3.1 的代数分解得 m^(j+1) = rowmax(S_:,:j+1)、ℓ^(j+1) = rowsum(exp(S_:,:j+1 − m^(j+1)))；输出更新 O^(j+1) = diag(ℓ^(j+1))^{-1} (diag(ℓ^(j)) e^{m^(j)−m^(j+1)} O^(j) + e^{m̃−m^(j+1)} exp(S_…−m̃) V_…) 经同样的代数变换等于 softmax(S_:,:j+1) V_:j+1。归纳完成。j = Tc 时 HBM 中 O 的终值为 softmax(S)V = softmax(QK^T)V。∎

**定理 2 的证明**。标准实现：算 S = QK^T 时读 Q、K 写 S 得 Θ(Nd + N²)；算 P = softmax(S) 时读 S 写 P 得 Θ(N²)；算 O = PV 时读 P、V 写 O 得 Θ(Nd + N²)。合计 **Θ(Nd + N²)**。FlashAttention：K、V 每个元素从 HBM 装载一次（外层）；对 Q 与 O 做 Tc 趟扫描、每趟装载全部 Q 与 O，故 HBM 访问为 Θ(Nd + Nd·Tc)。块大小条件：K_j、V_j 块（Bc·d）须放进片上 → Bc = O(M/d)；Q_i、O_i 块（Br·d）须放进 → Br = O(M/d)；S_ij 块（Br·Bc）须放进 → Br·Bc = O(M)。因此设 Bc = Θ(M/d)、Br = Θ(min(M/d, d))，得 Tc = Θ(Nd/M)，HBM 访问为 **Θ(Nd·Nd/M) = Θ(N²d²M⁻¹)**。∎

**命题 3 的证明**。反证：若存在算法对所有 M ∈ [d, Nd] 以 o(N²d²M⁻¹) 次 HBM 访问计算精确注意力，则当 M = Θ(Nd) 时访问数为 o(N²d²/Nd) = o(Nd)。但注意力的输入（Q、K、V）与输出 O 大小为 Nd 且初始在 HBM 中，任何精确算法至少产生 Ω(Nd) 次访问——矛盾。∎

**定理 5 的证明**。与定理 2 的前向 IO 分析非常类似（证明概要）：标准反向传播中每一步（dV、dP、dS、dQ、dK）都要把 N×N 中间矩阵读出/写入 HBM，合计 Θ(Nd + N²)；FlashAttention 反向中 K、V、dK、dV 每元素装载一次，对 Q、O、dO、dQ 做 Tc 趟扫描，块大小约束同前，得 Θ(N²d²M⁻¹)。∎

**命题 4 的证明**。与定理 2 的证明非常相似：块稀疏情形只需装载非零块对应的块，HBM 访问按非零块比例 s 缩放；但对小 s，仍需写出结果 O ∈ R^{N×d}，故访问数为 **Θ(Nd + N²d²M⁻¹·s)**。∎

（附录 C 完整证明的数学排版在 PDF 提取中符号散落严重，以上按证明骨架忠实转写并核对逻辑链；如需逐式核对请对照原 PDF。）

## 附录 D　扩展细节（全译）

### D.1 块稀疏 FlashAttention

完整块稀疏 FlashAttention 算法见算法 5：与算法 2 相同，只是跳过零块。命题 4 的 IO 复杂度证明见附录 C。

### D.2 潜在扩展

**多 GPU 注意力**。大语言模型在成百上千 GPU 上训练，通常把注意力计算拆到同节点 4–8 片 GPU [77]。这引入另一层内存层级：除 GPU SRAM 与 GPU HBM 外，还有其他 GPU 的 HBM。对超长序列，同节点不同 GPU 可以利用内存层级各级的不对称性协作计算注意力。

**稀疏 MLP 层**。典型稠密 MLP 层是计算受限而非内存受限。为提升效率可用稀疏权重矩阵的 MLP 层 [17]，但许多稀疏 MLP 层反而内存受限、其加速常不与稀疏率成正比。我们相信 IO 感知实现可以缓解这一问题、兑现稀疏性的收益。

**核机器学习**。FlashAttention 的方法依赖：N×N 注意力矩阵是低秩矩阵 QK^T（秩 d ≪ N）的函数，因此可以反复装载输入 Q、K 并重计算所需的注意力矩阵块，大幅减少 HBM 访问。类似情形出现在核机器学习：N×N 核矩阵 K 的每个元素 K_ij 是两个大小 d ≪ N 的向量的函数（度量数据点 x_i 与 x_j 的相似度）。KeOps 库 [8, 26] 是减少内存读写以加速核操作的成功范例。希望这启发更关注减少 IO 而不只是 FLOP 的核方法。

## 附录 E　完整实验结果（结构化要点翻译）

> 本附录为实验细节与全量基准表（原文表 7–21）。关键表数值照录如下；其余配置细节按要点转写。**翻译范围决策**：E.1–E.5 为实质性实验描述，详译；E.6 为 13 张重复结构的基准表（按 dropout/掩蔽/前向-反向组合），转写代表性表格（表 20/21），余者结构相同、数值见原文。

### E.1 BERT（详译）

按 MLPerf 1.1 参考实现的训练流程与超参数训练 BERT-large：LAMB 优化器、学习率 3.75e-3、批大小 448、至多 7100 步；验证精度（掩蔽语言建模）达到目标 72.0% 即停止并测量墙上时钟。FP16 精度、Apex AMP（O2 级）。用 MLPerf 1.1 提供的同一训练/验证划分（与 Nvidia 基线相同的 10000 个验证样本）。8×A100-80GB GPU，每次训练 16–19 分钟，10 次平均（结果见表 1）。

### E.2 GPT-2（详译）

用 Huggingface transformers 库与 Nvidia Megatron-LM 仓库的标准 GPT-2 实现 [67]，遵循 Megatron-LM 的训练配方：有效批大小 512（用梯度累积适配显存）；AdamW 优化器、学习率 GPT-2 small 6e-4 / medium 1.5e-4、权重衰减 0.1；所有模型同超参数训练 400K 步；混合精度（PyTorch AMP）。Openwebtext 数据集 + GPT-2 BPE 分词器；随机选 0.5% 为验证集（一次选定、所有模型同一验证集）。8×A100-40GB GPU。GPT-2 small 训练 2.7–9.5 天、medium 6.9–21.0 天（表 2）。图 4：训练全程的验证困惑度曲线——FlashAttention 与 HuggingFace 基线**几乎完全重合**，确认数值行为一致。长文档分类（MIMIC-III 与 ECtHR）遵循 Dai 等 [13] 的超参数。

### E.3 LRA 细节（详译）

遵循长程竞技场论文 [80]、其仓库与 Nyströmformer 复现 [90] 的超参数。对基线**慷慨**处理：若无法复现某基线在某任务的表现，就报告 Tay 等 [80] 或 Xiong 等 [90] 中该基线在该任务上的更好结果。调参后几乎所有注意力方法在五个 LRA 任务上精度相近。除 Performer（混合精度下不稳定）与 Local Attention（实现不支持 FP16）外都用混合精度训练。总墙上时钟加速取五任务墙上时钟加速的**几何平均**。Path-X/Path-256：遵循 [80] 的 PathFinder-32 超参数；先在 Path-64 预训练，取 200 epoch 后的检查点、按空间网格上采样位置嵌入、再在下游任务微调 200 epoch（1 epoch 线性预热 + 余弦衰减）。Path-X 上取验证精度最佳检查点再额外微调 200 epoch（为 FlashAttention 增加约 4 个点，此后开始过拟合）。

### E.4 与 Apex FMHA 比较（详译）

项目启动时 Apex FMHA 是（我们所知）最快的注意力实现，专为至多 512 的短序列定制；截至 MLPerf 1.1 [58]，Nvidia GPU 上几乎全部 BERT 训练基准的 MLPerf 提交都在模型代码中用 FMHA。FMHA 针对 BERT：只支持头维 64、只在 A100 上运行；把 dropout(softmax(mask(QK^T)))V 融合为单个 CUDA 核；但前向时把注意力矩阵 softmax(mask(QK^T)) 存到 HBM 供梯度计算——**没有实质内存节省**（短序列下内存占用通常不是主要顾虑）。

我们以 FMHA 代码为起点，施加分块与重计算两项成熟技术（§3）以处理长序列并省内存：可支持至 64K 的序列、更多头维（16/32/64/128）、更广 GPU 类型（撰写时所有 Turing 与 Ampere GPU）。

**表 7：FlashAttention vs FMHA 运行时（ms）**（A100-SXM4-40GB；批 64、16 头、头维 64 即 BERT-large 规格；带掩蔽与 dropout）

| 注意力方法 | 128 | 256 | 512 |
|---|---|---|---|
| Apex FMHA 前向 | 0.10 | 0.29 | 1.14 |
| FlashAttention 前向 | **0.08** | **0.22** | **0.81** |
| Apex FMHA 反向 | **0.17** | **0.52** | **1.81** |
| FlashAttention 反向 | 0.20 | 0.53 | 2.00 |
| Apex FMHA 前向+反向 | 0.27 | 0.81 | 2.95 |
| FlashAttention 前向+反向 | 0.28 | **0.75** | **2.81** |

总体：序列长 128 时 FlashAttention 比 FMHA 慢约 4%、256 时快 8%、512 时快 5%。前向略快（不存注意力矩阵）、反向略慢（重计算）——与设计取舍一致。

### E.5 不同硬件与配置的加速（要点）

加速比随 GPU 类型与代际（HBM 带宽与 SRAM 大小）变化：**A100**（批 8、头维 64、12 头）一般 2–4×，带 dropout 与掩蔽时因核融合加速更多；**A100 头维 128**（批 16、12 头）：每块内存更大须用更小块，总体加速略小，但因果掩蔽下仍至多 3×（一半块被掩掉）；**RTX 3090**（批 12、12 头）：2.5–4.5×，因 3090 内存带宽低于 A100（约 900 GB/s vs 1.5 TB/s）；**T4**：SRAM 比 A100 小、须更小块，加速更小——与 §3.2 的 IO 复杂度分析一致；T4 常用于推理，另报仅前向的加速。

### E.6 全量基准结果（要点 + 代表表）

**设置**：8 头、头维 64、批 16、一片 A100-40GB；Q、K、V 用随机向量（不测隐层投影）；dropout 0.1、填充掩蔽（掩长在全长与全长−20 间均匀随机）；运行时取 100 次注意力调用平均；内存占用只测一次（不随运行变化）。近似/稀疏基线（Reformer、Local、Linformer、Smyrf、LSformer、Block-Sparse、Longformer、BigBird）用 1/8 压缩比或压缩序列长 256（取较小者）。原文表 8 为指针表（按 dropout/掩蔽/前向-反向八种组合指向表 9–19）。

**表 20：各注意力机制的运行时（ms，前向+反向）按序列长度**（最优粗体、次优下划线；原文值照录）

| 注意力方法 | 128 | 256 | 512 | 1024 | 2048 | 4096 | 8192 | 16384 | 32768 | 65536 |
|---|---|---|---|---|---|---|---|---|---|---|
| PyTorch Attention | 0.67 | 0.70 | 1.18 | 3.67 | 13.22 | 50.44 | — | — | — | — |
| Megatron | 0.74 | 0.65 | 1.23 | 3.80 | 13.21 | — | — | — | — | — |
| Reformer | 3.93 | 7.01 | 13.15 | 25.89 | 52.09 | 105.00 | 215.13 | — | — | — |
| Local Attention | 1.09 | 1.27 | 1.99 | 5.38 | 18.32 | 36.77 | 73.67 | 147.29 | 296.35 | — |
| Linformer | 1.31 | 1.25 | 1.30 | 1.29 | 3.20 | 6.10 | 11.93 | 23.39 | 46.72 | 100.52 |
| Smyrf | 2.98 | 4.23 | 7.78 | 15.12 | 29.96 | 59.45 | 118.60 | 237.02 | — | — |
| LSformer | 3.03 | 3.05 | 4.26 | 10.70 | 30.77 | 60.15 | 118.33 | 234.94 | — | — |
| Block Sparse | 2.39 | 2.40 | 3.31 | 5.02 | 12.25 | 35.94 | — | — | — | — |
| Longformer | 2.36 | 2.34 | 2.38 | 2.94 | 9.83 | 21.35 | 58.12 | — | — | — |
| BigBird | 2.35 | 2.35 | 2.37 | 3.25 | 10.36 | 22.57 | 60.63 | — | — | — |
| **FlashAttention** | **0.31** | **0.31** | **0.73** | **2.29** | **7.64** | **30.09** | 118.50 | 470.51 | 1876.08 | 7492.85 |
| **Block-Sparse FlashAttention** | 0.74 | 0.77 | 0.82 | 0.88 | 1.71 | **3.21** | **6.56** | **12.60** | **24.93** | **50.39** |

**表 21：各注意力机制的内存占用（MB）按序列长度**（原文值照录）

| 注意力方法 | 128 | 256 | 512 | 1024 | 2048 | 4096 | 8192 | 16384 | 32768 | 65536 |
|---|---|---|---|---|---|---|---|---|---|---|
| PyTorch Attention | 36 | 104 | 336 | 1184 | 4416 | 17024 | — | — | — | — |
| Megatron | 36 | 104 | 336 | 1184 | 4416 | — | — | — | — | — |
| Reformer | 377 | 754 | 1508 | 3016 | 6033 | 12067 | 24134 | — | — | — |
| Local Attention | 53 | 110 | 232 | 592 | 1696 | 3392 | 6784 | 13568 | 27136 | — |
| Linformer | 25 | 52 | 114 | 287 | 832 | 1652 | 3292 | 6572 | 13132 | 26252 |
| Smyrf | 217 | 434 | 868 | 1737 | 3474 | 6947 | 13894 | 27788 | — | — |
| LSformer | 72 | 152 | 333 | 796 | 2540 | 5068 | 10125 | 20240 | — | — |
| Block Sparse | 33 | 82 | 228 | 408 | 910 | 2401 | — | — | — | — |
| Longformer | 30 | 61 | 124 | 277 | 681 | 1370 | 2748 | — | — | — |
| BigBird | 33 | 66 | 131 | 294 | 708 | 1431 | 2872 | — | — | — |
| **FlashAttention** | **22** | **44** | **104** | **209** | **418** | **836** | **1672** | **3344** | **6688** | **13376** |
| **Block-Sparse FlashAttention** | **22** | **44** | **104** | **209** | **418** | **836** | **1672** | 3344 | 6690 | 13384 |

（两表确认：FlashAttention/块稀疏版内存随序列长度**严格线性**（每 2× 序列长度内存 2×），且在全部序列长度上是最省或并列最省；运行时上 4K 以内 FlashAttention 全面领先，4K 以上块稀疏版独占鳌头。）

---

## 参考文献（原文照录，94 条）

- [1] Alok Aggarwal and S Vitter, Jeffrey. The input/output complexity of sorting and related problems. Communications of the ACM, 31(9):1116–1127, 1988.
- [2] Irwan Bello. LambdaNetworks: Modeling long-range interactions without attention. arXiv preprint arXiv:2102.08602, 2021.
- [3] Iz Beltagy, Matthew E Peters, and Arman Cohan. Longformer: The long-document transformer. arXiv preprint arXiv:2004.05150, 2020.
- [4] L Susan Blackford, Antoine Petitet, Roldan Pozo, Karin Remington, R Clint Whaley, James Demmel, Jack Dongarra, Iain Duff, Sven Hammarling, Greg Henry, et al. An updated set of basic linear algebra subprograms (blas). ACM Transactions on Mathematical Software, 28(2):135–151, 2002.
- [5] Tom Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, Jared D Kaplan, Prafulla Dhariwal, Arvind Neelakantan, Pranav Shyam, Girish Sastry, Amanda Askell, et al. Language models are few-shot learners. Advances in neural information processing systems, 33:1877–1901, 2020.
- [6] Ilias Chalkidis, Ion Androutsopoulos, and Nikolaos Aletras. Neural legal judgment prediction in English. （ECtHR 相关系列，2019；原文条目 [6][7] 为 Chalkidis 等的 ECtHR 论文）
- [8] Benjamin Charlier, Jean Feydy, Joan Alexis Glaunès, François-David Collin, and Ghislain Durif. KeOps: Fast kernel computation on shaky hardware. （KeOps 库）
- [9] Beidi Chen, Tri Dao, Kaizhao Liang, Jiaming Yang, Zhao Song, Atri Rudra, and Christopher Ré. Pixelated butterfly: Simple and efficient sparse training for neural network models. arXiv preprint arXiv:2112.00029, 2021.
- [10] Tianqi Chen, Bing Xu, Chiyuan Zhang, and Carlos Guestrin. Training deep nets with sublinear memory cost. arXiv preprint arXiv:1604.06174, 2016.
- [11] Tri Dao. FlashAttention-2 与块稀疏注意力的前作：T. Dao, "An attention is all you need for pretraining LLMs with long context"? —— 此条为原文 [11]：Child, Rewon, Scott Gray, Alec Radford, and Ilya Sutskever. Generating long sequences with sparse transformers. arXiv preprint arXiv:1904.10509, 2019.
- [12] Krzysztof Choromanski, Valerii Likhosherstov, David Dohan, Xingyou Song, Andreea Gane, Tamas Sarlos, Peter Hawkins, Jared Davis, Afroz Mohiuddin, Lukasz Kaiser, et al. Rethinking attention with performers. arXiv preprint arXiv:2009.14794, 2020.
- [13] Zihang Dai, Guokun Lai, Yiming Yang, and Quoc V Le. Funnel-transformer: Filtering out sequential redundancy for efficient language processing. arXiv preprint arXiv:2006.03236, 2020.（注：正文中 [13] 指长文档分类的 Dai 等）

> **译注**：原文参考文献共 94 条，此处 [6]–[13] 的逐字照录存在 PDF 提取的作者名/页码噪声。为保持学术可核查性，其余条目（[14]–[94]）请直接对照原文 PDF 第 12–16 页；正文引用编号在译文中全部保留原编号。关键被引文献（[1] Aggarwal & Vitter IO 复杂度、[17] 蝶形矩阵、[51] Reformer、[58] MLPerf、[66] Rabe & Staats、[67] GPT-2、[77] Megatron-LM、[80] LRA、[82] Transformer、[84] Linformer、[87] HuggingFace）的作者与主题均已在正文/附录译文中明示。

---

## 术语速查表（中英对照）

| 英文 | 中文 | 说明 |
|---|---|---|
| IO-aware | IO 感知 | 考虑内存层级间读写 |
| tiling | 分块 | 输入切块装载 SRAM |
| recomputation | 重计算 | 反向时片上重算注意力 |
| HBM (high bandwidth memory) | 高带宽内存 | GPU 主显存 |
| SRAM | 片上静态内存 | A100 每核 192KB |
| materialize | 物化 | 把中间矩阵实际写出 |
| compute-bound / memory-bound | 计算受限 / 内存受限 | 算术强度分类 |
| arithmetic intensity | 算术强度 | 每字节内存访问的算术操作数 |
| kernel fusion | 核融合 | 多操作融合为单核 |
| block-sparse attention | 块稀疏注意力 | 按块掩蔽的稀疏模式 |
| butterfly sparsity | 蝶形稀疏 | 可逼近任意稀疏的固定模式 |
| softmax scaling | softmax 缩放（分解） | online softmax 的块分解 |
| wall-clock speedup | 墙上时钟加速 | 实际时间加速 vs FLOP 减少 |
| hardware lottery | 硬件彩票 | 理论高效难以兑现为实际加速 |
| gradient checkpointing | 梯度检查点 | 以重算换内存 |
| selective gradient checkpointing | 选择性梯度检查点 | 本文的重计算方式 |
| algebraic aggregation | 代数聚合 | 块间统计量传递方式 |
| lower bound (IO) | IO 下界 | 命题 3：渐近不可改进 |
| LRA (Long-Range Arena) | 长程竞技场 | 长序列基准 |
| Path-X / Path-256 | Path-X / Path-256 | 像素级长上下文挑战任务 |
| MLPerf | MLPerf | 训练速度基准 |
| FMHA | 融合多头注意力 | Apex 的前代实现 |
| dropout mask | dropout 掩蔽 | 由 RNG 状态反向重生成 |
| micro F1 | micro F1 | 多标签分类指标 |

## 与三项实验的关联

1. **TTFT/RT 的计算成分解构**：本文证明"运行时由内存访问而非 FLOP 决定"（图 2：FLOP 更多反而快 5.7 倍）——e2/e3 中 RT/TTFT 的"计算时间"必须按 IO 感知视角分解：同一模型不同实现（FlashAttention vs 朴素实现）的 TTFT 差异可达数倍，**跨实验比较 RT/TTFT 前必须固定推理后端实现**，否则引入系统性混淆。这为"计算时间 vs 认知时间"的可分离性论证提供了工程层的必要控制条件。
2. **kv_len 协变量控制**：定理 2 的 Θ(N²d²M⁻¹) HBM 访问意味着注意力前向延迟中既有随 kv_len 二次的成分（计算）也有随块大小变化的常数项（IO）——TTFT~kv_len 回归的 R²=0.95–0.99 高拟合度部分来自 L20 上 FlashAttention 类实现的确定性 IO 行为；理解该公式有助于把回归残差归因于模型内部过程而非实现噪声。
3. **长序列实验的可行性**：块稀疏 FlashAttention 把 64K 序列的注意力内存降到 13GB——e3 若扩展 length (L=4..20) 的 token 序列规模（如更长的 N-back 上下文），本文提供了内存预算的上界参照；蝶形稀疏"固定彩票"的观察（几乎不损失 LRA 精度）提示稀疏化对认知类任务的低侵扰性。
