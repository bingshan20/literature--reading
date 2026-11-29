# 论预期对阅读时间的影响

**On the Effect of Anticipation on Reading Times**

- **作者**：Tiago Pimentel（剑桥大学，英国）、Clara Meister（苏黎世联邦理工学院，瑞士）、Ethan G. Wilcox（苏黎世联邦理工学院，瑞士）、Roger P. Levy（MIT，美国）、Ryan Cotterell（苏黎世联邦理工学院，瑞士）
- **发表**：Transactions of the Association for Computational Linguistics (TACL)，vol. 11，pp. 1624–1642，2023
- **DOI**：https://doi.org/10.1162/tacl_a_00603
- **许可**：CC-BY 4.0
- **代码**：https://github.com/rycolab/anticipation-on-reading-times

---

## 摘要

过去二十年间，大量研究证明更不可预测（即更高惊异度，surprisal）的词需要更多时间阅读。总体而言，这些研究隐含地假设阅读过程是**纯响应式的（responsive）**：读者观察到一个新词，并按需分配时间来处理它。我们论证，以往结果同样兼容一种**至少部分是预期式的（anticipatory）**阅读过程：读者可以对未来词做出预测，并基于其预期来分配处理该词的时间。在本工作中，我们将这种预期操作化为词的**上下文熵（contextual entropy）**。我们通过比较惊异度与上下文熵在四个自然阅读数据集（两个自定步速、两个眼动）上对阅读时间的预测能力，评估预期对阅读的影响。实验上，跨数据集与跨分析，我们都发现了上下文熵在词的阅读时间（RT）上超越惊异度的实质证据：事实上，熵有时比惊异度更好地预测词的 RT。然而，**溢出效应（spillover effects）总体上不能被熵捕捉，只能被惊异度捕捉**。此外，我们假设了上下文熵影响 RT 的四种认知机制——其中三种我们能够设计实验加以分析。总体而言，我们的结果支持一种**不仅是响应式、而且也是预期式的**阅读观。[^1]

[^1]: 代码可在 https://github.com/rycolab/anticipation-on-reading-times 获取。

---

## 1 引言

语言理解——以及作为其代理的阅读过程——被假定为增量且动态的：读者一次接收一个词，处理它，然后移到下一个词（Hale, 2001, 2006; Rayner and Clifton, 2009; Boston et al., 2011）。由于每个词所需的加工努力不同，读者必须在阅读过程中动态地为词分配不同的时间量。事实上，这一效应已被大量研究证实：一个词的阅读时间是该词长度与惊异度的单调递增函数（Hale, 2001; Smith and Levy, 2008; Shain, 2019 等）。

然而，以往大多数工作（如 Levy, 2008; Demberg and Keller, 2008; Fernandez Monsalve et al., 2012; Wilcox et al., 2020）聚焦于阅读过程的**响应式**性质，即只考察读者行为如何被**已经观察到的**词的属性所影响。这类分析假设读者会动态分配资源以提前预测未来词的身份，但这些预测的分布本身并不直接影响阅读行为。然而，对 RT 数据的更细致分析表明，上述理论可能并未捕捉全貌。除了响应式之外，阅读行为还可能是**预期式的**：读者的预测可能影响一个词的阅读行为，而无论其实际身份如何。

理论上，预期式阅读行为可能是对**眼动约束（oculomotor constraints）**的适应性反应，因为识别一个词与编程越过它的运动反应都需要时间。预期行为的一个例子是：阅读中眼睛常常跳过词——这一决策必须在该词身份尚不确定时做出（Ehrlich and Rayner, 1981; Schotter et al., 2012）。我们识别出四种本质上是预期式的、可能影响阅读行为的机制：

- **(i) 词跳读（word skipping）**：读者可能完全省略对某词的注视；
- **(ii) 预算（budgeting）**：读者可能在到达某词之前预先分配其 RT；
- **(iii) 抢占式加工（preemptive processing）**：读者可能基于其预期开始处理未来词（在其身份已知之前）；
- **(iv) 不确定性代价（uncertainty cost）**：读者在高不确定性语境中可能承受额外的加工负荷。

在本工作中，我们超越响应性，研究预期式阅读行为及上述机制。具体而言，我们考察读者对一个词惊异度的预期——操作化为该词的**上下文熵**——如何影响阅读它所需的时间。然而，由于种种原因，读者的预期可能并不精确等于词的期望惊异度值，这会使上下文熵成为对预期的不良操作化。更可能的是，读者依赖于**偏斜的近似**，例如预期下一个词的惊异度就是最可能下一个词的惊异度。我们使用 **Rényi 熵**（Shannon 熵的推广）来操作化这些不同的偏斜预期策略。然后我们设计若干实验研究上述机制，分析读者对词惊异度的预期与其观测 RT 之间的关系。

我们在四个自然数据集上进行分析：两个自定步速阅读、两个眼动。与以往工作一致，我们发现词的惊异度在所有数据集中对其 RT 有显著效应，重申了阅读的响应式本质。此外，我们发现词的上下文熵在四个分析数据集中的三个里是其 RT 的显著预测因子——事实上在其中两个里，熵是比惊异度更强的预测因子；见表 3。然而与惊异度不同，总体上熵不能预测溢出效应。我们进一步发现，特定的 Rényi 熵（α = 1/2）一致地导致比 Shannon 熵更强的预测因子。这一发现提示，读者可能预期未来词的惊异度是**合理词级续写数量**的函数（而非实际的期望惊异度）。

## 2 预测阅读行为

心理语言学中一个值得关注的行为是**阅读时间（RT）分配**，即读者在文本每个词上花费多少时间。RT 及其他眼动测量（如词跳读，§5.4）对心理语言学很重要，因为它们提供了对驱动阅读过程机制的洞察。事实上，存在大量此类分析的文献（Rayner, 1998; Hale, 2001, 2003, 2016; Keller, 2004; van Schijndel and Linzen, 2018; Shain, 2019, 2021; Shain and Schuler, 2021, 2022; Wilcox et al., 2020; Meister et al., 2021, 2022; Kuribayashi et al., 2021, 2022; Hoover et al., 2022 等）。[^2]

阅读行为分析的标准流程是：先选择一组被认为影响阅读的变量 x ∈ ℝᵈ——例如可以选择 xₜ = [|wₜ|, u(wₜ)]ᵀ，其中 |wₜ| 是词 wₜ 的长度，u(wₜ) 是其频率（量化为单字组对数概率）。然后用这些变量拟合阅读测量 y 的回归器 f_φ(x)：

> y(wₜ | w₍ₜ₎) ∼ f_φ(xₜ)　　(1)

其中 f_φ: ℝᵈ → ℝ，φ 为可学习参数，y 在此处是阅读时间或词跳读率。然后通过回归器的表现来评估它，表现通常操作化为 f_φ(x) 对留存数据赋予的平均对数似然（Goodkind and Bicknell, 2018; Wilcox et al., 2020）。

比较阅读过程的不同理论时，每个理论可能预测不同的架构 f_φ 或应在式 (1) 中使用的变量集 x。我们可以通过比较各自回归器的表现来比较这些理论。具体而言，我们把在留存数据上导致更高对数似然的模型，当作支持其对应底层认知机制理论的证据。此外，模型 f_φ(x) 还可用于理解所用预测因子 x 与 RT 之间的关系。

[^2]: 更全面的计算阅读时间分析介绍参见 Rayner (1998) 与 Rayner et al. (2005)。

### 2.1 响应式阅读

上述范式中最受研究的变量之一是**惊异度**，它度量词的信息内容。惊异度理论（Hale, 2001; Levy, 2008）主张词的惊异度应直接影响其加工代价。直观上这说得通：词的信息内容越高，处理该词所需资源越多。惊异度理论由此引发了一系列探索惊异度与加工代价关系的研究，其中词的加工代价通常量化为 RT。[^3]

形式上，词的惊异度（或信息内容）定义为其情境负对数似然（Shannon, 1948）：

> hₜ(w) ≜ −log₂ p(w | w₍ₜ₎)　　(2)

其中 p 是自然语言话语的真值概率分布。我们用 hₜ(w) 作为避免记号混乱的简便缩写。用文字表述，式 (2) 说明：一个词越不可能——因而传递越多信息——它就越令人意外，反之亦然。

惊异度一次次在 RT 分析中证明是强预测因子（Smith and Levy, 2008, 2013; Goodkind and Bicknell, 2018; Wilcox et al., 2020; Shain et al., 2022 等）。重要的是，惊异度（以及词的其他属性如频率或长度）是**只能在读者遇到该词之后**才可能影响其行为的量。[^4] 因此，通过将分析限制于此类特征，这些以往工作假设 RT 分配发生在词识别之后，是对读者所处情境的响应，并按处理词的需要即时发生。

[^3]: 例如 Levy (2005) 证明词的惊异度量化了读者对句子续写信念的变化，并进而主张这种信念变化可反映为加工代价。
[^4]: 这遵循标准因果理论。例如 Granger (1969) 主张未来材料不能影响当前行为。

### 2.2 预期式阅读

然而，并非所有阅读行为都能刻画为反应性的。一个具体例子：读者经常跳过词——这一决策必须在下一个词身份未知时做出。此外，以往工作表明，对句子续写的不确定性会影响 RT（该不确定性量化为上下文熵，我们稍后明确；Roark et al., 2009; Angele et al., 2015; van Schijndel and Schuler, 2017; van Schijndel and Linzen, 2019）。这两个观察都提供了初步证据：读者正在执行某种形式的**预期式规划**，影响其阅读文本的方式。

此类预期式加工的存在提示，除词的惊异度外，读者对词的预测可能影响处理它的时间。例如，一个词的 RT 可能（至少部分地）在到达它之前就被规划好，基于读者对处理该词所需工作量的预期。这一预期有形式化定义，即**上下文熵**：

> H(Wₜ | W₍ₜ₎ = w₍ₜ₎) ≜ 𝔼_{w∼p(·|w₍ₜ₎)}[hₜ(w)] = −Σ_{w∈W̅} p(w | w₍ₜ₎) log₂ p(w | w₍ₜ₎)　　(3)

其中 Wₜ 为 W 值随机变量，以分布 p(·| w₍ₜ₎) 取值 w ∈ W。具体而言，我们假设一个（可能无限的）词表 W，并将其扩充以包含特殊 EOS ∉ W 词元，标记话语结束。为此定义 W̅ ≜ W ∪ {EOS}。语境明确时，我们将 H(Wₜ | W₍ₜ₎ = w₍ₜ₎) 简写为 H(Wₜ)。

以往工作也研究过熵在 RT 中的作用。例如 Hale (2003, 2006) 研究了**熵减（entropy reduction）**对阅读时间的作用；Hale 将熵减定义为词 t 引起的句子解析条件熵的变化，与我们此处研究的词熵是不同测量。更近的工作（Roark et al., 2009; van Schijndel and Schuler, 2017; Aurnhammer and Frank, 2019）研究了**后继熵（successor entropy）**（即词 t+1 的熵）对 RT 的作用。Linzen and Jaeger (2014) 研究了熵减、总未来熵（句子解析上的条件熵）与单步句法熵（句法推导下一步的熵）。本工作中，我们关注的是**词 t 本身的熵**，因为其理论动机是惊异度理论下的期望加工难度。与我们类似，Cevoli et al. (2022) 也研究词 t 的熵对词 t RT 的作用；更具体地，Cevoli et al. 通过研究惊异度与熵在预测 RT 时的交互来分析预测误差代价。最后，Smith and Levy (2010) 也研究词 t 的上下文熵如何影响 RT，但进一步将读者预测条件在词 t 视觉信号的含噪版本上。

### 2.3 偏斜的预期

式 (3) 假设读者在只知上下文 w₍ₜ₎ 的情况下，会用期望来估计被预期词 wₜ 的惊异度。然而，读者在做预期式预测时可能采用不同策略。一种可能是读者可能**过度自信**，在做此预测时相信其最佳（即最可能）猜测。此时读者会转而预期下一个词的惊异度为：

> H∞(Wₜ | W₍ₜ₎ = w₍ₜ₎) ≜ min_{w∈W̅} hₜ(w) = min_{w∈W̅} −log₂ p(w | w₍ₜ₎)　　(4)

使用记号 H∞ 的原因将在本节稍后明晰。另一种可能是读者在预期未来惊异度时忽略每个词的具体概率值，转而聚焦于具有非零概率的**竞争可能词的数量**：[^5]

> H₀(Wₜ | W₍ₜ₎ = w₍ₜ₎) ≜ −log₂ (1/|supp(p)|)　　(5)

其中 supp(p) ≜ {w ∈ W̅ | p(w | w₍ₜ₎) > 0}。

如下标记号所示，上述预期式预测可统一写入**上下文 Rényi 熵**（Rényi, 1961）框架：

> Hα(Wₜ | W₍ₜ₎ = w₍ₜ₎) ≜ lim_{β→α} 1/(1−β) · log₂ Σ_{w∈W̅} (p(w | w₍ₜ₎))ᵝ　　(6)

我们同样将 Hα(Wₜ | W₍ₜ₎ = w₍ₜ₎) 简写为 Hα(Wₜ)。值得注意的是，α 取不同值时，Rényi 熵对应读者预期策略的不同解释：

- **α = 0** 时等价于式 (5)，度量 p(·| w₍ₜ₎) 支持集的大小，即一个时间步上竞争的（词级）续写数量；
- **α = ∞** 时等价于式 (4)，度量语境中最大概率词的惊异度；
- **α = 1** 时（通过洛必达法则）等价于式 (3)，即 Shannon 熵。

一般而言，α ∉ {0, 1, ∞} 时 Rényi 熵没有同样清晰的直观含义。值得注意的是，**α = 1/2 的 Rényi 熵与我们的结果部分相关**：此时它可被视为度量分布 p 支持集的一个"软化"版本。

[^5]: 尽管多数最先进语言模型由于其最后层使用 softmax 而无法给词赋予零概率，但人类是有可能做到的。

## 3 预期式机制

本文主要关注预期对 RT 的影响，其中预期以上述上下文（Rényi）熵操作化。我们考虑预期可能影响 RT 的四种主要机制：**词跳读、预算、抢占式加工、不确定性代价**。我们逐一讨论。

**词跳读**。预期影响 RT 的第一种方式是让读者完全跳过词，给该词分配零阅读时间。按定义，读者必须在注视一个词之前决定是否跳过它。[^6] 我们假设读者可能在对其身份有信心时——即该词的上下文熵低时——决定跳过它。若此假设为真，则上下文熵应是读者何时跳词的良好预测因子。

**预算**。阅读过程可描述为注视与扫视的序列。[^7] 然而扫视不是即时发生的：平均而言，它们必须至少提前 **125 毫秒**被规划（Reichle et al., 2009）。此外，眼到脑平均延迟 50 ms（Pollatsek et al., 2008）。据此我们可估计，词的惊异度及其他词属性（如频率）对 RT 分配的影响，只会在该词被注视 **175 ms 之后或更晚**显现。[^8] 考虑到扫视执行上的这一延迟，RT 在更早之前——当读者尚不知道词 wₜ 身份时——被决定（或预算）并非不合理。若读者确实预先预算阅读时间，RT 应——至少部分地——可由上下文熵预测。然而加工代价可能仍由惊异度驱动。此时我们可能观察到预算效应：例如若读者为某词**预算不足**（即该词上下文熵小于其实际惊异度），我们可能看到补偿，表现为下一词更大的溢出效应。

**抢占式加工**。近期工作（如 Willems et al., 2015; Goldstein et al., 2022）提示——尤其对低熵语境——大脑会在到达未来词之前**抢占式地**开始处理它。[^9] 因此，t+1 时刻低熵词上更短的阅读时间，可能被前一词 wₜ 上更长的时间所补偿。然而，近期研究后继熵（词 t+1 的熵）对 RT 影响的工作发现了矛盾结果。[^10] 同样关于预处理，Smith and Levy (2008) 从第一性原理推导出读者在给定语境下的最优预处理努力应当是多少：在其"阅读时间应为尺度无关、且读者最优地权衡预处理与阅读代价"的假设下，读者应总是为预处理未来词分配**恒定**数量的资源。[^11] 我们将在 §5.6 研究后继熵对 RT 的影响。

**不确定性代价**。最后，对词身份的不确定性（量化为其上下文熵）可能直接引起加工负荷的增加。例如，同时保持大量竞争词续写可能需要额外认知资源，在观测词惊异度效应之外影响读者加工负荷。然而，我们不知道如何在我们的实验设置下直接检验该假设。因此我们不专门分析该机制；只在主实验（§5.2）中以与其他机制聚合的方式研究它。

[^6]: 这是在假设读者无法通过副中央凹视觉识别即将到来的词的前提下。
[^7]: 注视（fixation）是目光聚焦于一个词；扫视（saccade）是把目光从一点快速移到另一点的眼睛运动。在自定步速阅读中，扫视类似于鼠标点击。
[^8]: 同样假设读者未在副中央凹识别该词。关于此分析的第二个告诫是：扫视一旦启动，存在一个可以取消或重新规划到不同目标的初始阶段（Van Gisbergen et al., 1987）。
[^9]: 具体而言，他们显示词起始前大脑的加工负荷与其熵负相关。
[^10]: Roark et al. (2009) 与 van Schijndel and Schuler (2017) 发现后继熵对 RT 有正向影响（wₜ₊₁ 熵越低、wₜ 读得越快），但 Linzen and Jaeger (2014) 与 Aurnhammer and Frank (2019) 未发现效应。
[^11]: 我们在附录 A 中给出完整推导（含必要假设）以求完整。

## 4 实验设置

### 4.1 估计器

不幸的是，我们无法计算 §2 讨论的值，因为我们没有真实自然语言分布 p(·| w₍ₜ₎) 的访问权。但我们可以用语言模型 p_θ(·| w₍ₜ₎) 估计这些值。我们将用 p_θ 代替 p 来估计 §2 所有信息论量。使用基于语言模型的估计器是研究 RT 与信息论量关系的标准做法（如惊异度）。

**语言模型**。我们在所有实验中使用 **GPT-2 small**（Radford et al., 2019）作为语言模型 p_θ。[^12] 尽管一些工作显示语言模型质量与其心理测量预测力相关（Goodkind and Bicknell, 2018; Wilcox et al., 2020），但 Shain et al. (2022) 与 Oh and Schuler (2022) 近期发现 GPT-2 small 的惊异度估计实际上比更大版本的 GPT-2 和 GPT-3 都更能预测 RT。注意 GPT-2 每步预测的是**子词（subword）**而非完整词。因此要得到词级惊异度，必须对子词惊异度估计求和。某些情况下，多个不同子词序列可表示同一个词；此时我们只考虑 GPT-2 分词器输出的规范子词序列。估计词的上下文熵更难，因为计算它需要对整个（可能无限基数的）词表 W 求和。我们改为在**子词**上计算熵来近似上下文熵。[^13] 实践中这等价于计算真实上下文熵的**下界**，如附录 B 所示。

[^12]: 我们使用 Wolf et al. (2020) 的库。
[^13]: 估计 Rényi 熵有很多方式，例如也可以假设固定有限词表 W，然后计算词规范分词的概率。

### 4.2 数据

我们在两个眼动和两个自定步速阅读数据集上进行分析。研究的自定步速语料是 **Natural Stories Corpus**（Futrell et al., 2018）与 **Brown Corpus**（Smith and Levy, 2013）。眼动语料是 **Provo Corpus**（Luke and Christianson, 2018）与 **Dundee Corpus**（Kennedy et al., 2003）。语料详情、数据集统计与预处理步骤见附录 C。对眼动数据，我们聚焦**前进注视时长（Progressive Gaze Duration）**：一个词的 RT 取为读者首次越过它之前在其上所有注视之和，即只考虑读者第一次正向通过时的注视。此外，第一组实验中，被跳过词的 RT 记为 0（遵循 Rayner et al., 2011）；[^14] 我们将这些数据集记为 Provo (✓) 与 Dundee (✓)。后续实验中我们丢弃被跳过词，将数据集记为 (✗)。遵循以往工作（如 Wilcox et al., 2020），我们对读者取 RT 平均，每词符分析一个 RT 值。

[^14]: 这一选择违背了更常见的、直接从分析中丢弃跳过词的做法。我们的实验范式基于两点：其一，我们感兴趣词跳读作为预期影响 RT 的机制；其二，我们想让眼动设置与自定步速阅读更可比——后者完全跳过一个词是不可能的。

### 4.3 线性建模

以往工作显示惊异度–RT 关系大体是线性的（Smith and Levy, 2008, 2013; Shain et al., 2022）。假设该线性延伸到上下文熵–RT 关系，我们将预测函数限制为线性：[^15] f_φ(x) = φᵀx，其中 φ 是参数化 f_φ 的列向量。给定数据 D = {(xₙ, yₙ)}ₙ₌₁..N，回归器 f_φ(x) 在 D 上的平均对数似然为：

> llh(f_φ(x)) = −log √(2πσ²) − Σₙ (yₙ − f_φ(xₙ))² / (2Nσ²)　　(7)

假设高斯误差方差 σ² > 0。[^16]

[^15]: 由于 Shannon 熵与 Rényi 熵都是惊异度的线性函数，我们相信该假设是合理的。
[^16]: 注意 RT 不能为负，因此预测误差实际不会是高斯的。

### 4.4 评估

我们通过相关回归器的预测力来评估不同句子加工假设。预测力量化为模型对留存数据赋予的对数似然。使用 **10 折交叉验证**：每次用 9 折数据估计式 (1) 的回归器，在第 10 折上评估。此外，按 RT 分析的标准做法，通过比较**目标模型**与**基线模型**来检验假设的预测力。两模型唯一区别在于目标模型包含感兴趣的预测因子，而基线模型不包含。我们的关注度量是两模型留存数据对数似然之差：[^17]

> Δllh = llh(f_φ(x_model)) − llh(f_φ(x_base))　　(8)

其为正时表明目标模型比基线更好地解释数据。

[^17]: 显著性用配对置换检验评估。我们做多重假设检验校正（Benjamini and Hochberg, 1995），并用绿色标注变量增加预测力的显著 Δllh（预测因子更多的模型更好），红色标注变量导致过拟合的显著 Δllh（预测因子更多的模型更差）。* p<0.05，** p<0.01，*** p<0.001。

## 5 实验与结果

### 5.1 实验 1：确认性分析

第一个实验确认以往显示惊异度对 RT 预测力的结果。首先定义以下预测因子集：

> x_cmnₜ = [|wₜ|, u(wₜ), …, |wₜ₋₃|, u(wₜ₋₃)]ᵀ　　(9a)
> x_surpₜ = [hₜ(wₜ), …, hₜ₋₃(wₜ₋₃)]ᵀ　　(9b)
> x_surp≠ₜₜ′ = [hₜ₋₁(wₜ₋₁), …, hₜ₋₃(wₜ₋₃)]ᵀ　　(9c)

其中 |wₜ| 是词的字符长度，u(wₜ) 是第 t 词的单字组频率。值得注意的是，我们纳入词 wₜ₋₁、wₜ₋₂、wₜ₋₃ 的预测因子，因为以往工作表明词的 RT 不仅受自身惊异度影响，也受之前词的惊异度影响——这些效应称为**溢出效应**。然后我们估计 x_model = x_cmn ⊕ x_surp（⊕ 为向量纵向拼接）与逐一移除单个惊异度项的基线 x_base 之间的 Δllh。结果见表 1。

**表 1**：比较含全部惊异度项的模型与逐一移除单个惊异度项的基线的 Δllh（单位 10⁻² nats）。绿色（译注：原文以颜色标注）表示惊异度对模型预测力的显著正向影响。

| | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ |
|---|---|---|---|---|
| Brown | 0.33*** | 0.47*** | 2.58*** | 0.50* |
| Natural Stories | 0.20* | 0.34* | 1.05*** | 1.54*** |
| Provo (✓) | 0.07 | 0.18 | 0.83* | 3.22** |
| Dundee (✓) | −0.00 | 0.04** | 0.25*** | 0.89*** |

结果显示：词 wₜ 的惊异度在全部四个数据集中都是 RT 的强预测因子。此外，自定步速语料中前三个词的惊异度有显著溢出效应，Dundee 中前两个词有，Provo 中仅前一个词有。有趣且与以往工作（Smith and Levy, 2008, 2013）一致的是，Brown 中溢出效应强于当前词效应；而在其他三个数据集中，当前词的惊异度效应强于溢出效应。

### 5.2 实验 2：惊异度 vs. 熵

第二个实验分析上下文 Shannon 熵对 RT 的预测力。表 2 给出基线 x_base = x_cmn ⊕ x_surp 与两个目标模型之间的 Δllh：第一个在 x_base 已有预测因子之外**加入**熵项 H(Wₜ)；第二个用熵项 H(Wₜ) **替换**惊异度项 hₜ(wₜ)。

**表 2**：用 Shannon 熵替换基线中的惊异度项（上）或额外加入熵（下）后的 Δllh（单位 10⁻² nats）。

*替换为熵¹：*

| | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ |
|---|---|---|---|---|
| Brown | −0.30* | −0.35** | −1.68*** | −0.03 |
| Natural Stories | −0.03 | −0.19* | −0.41* | 0.37 |
| Provo (✓) | −0.08 | 0.18 | −0.66* | −2.58* |
| Dundee (✓) | −0.00 | 0.03* | −0.21*** | −0.07 |

*额外加入熵²：*

| | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ |
|---|---|---|---|---|
| Brown | −0.03* | −0.01 | 0.04 | 0.15* |
| Natural Stories | 0.04 | 0.01 | 0.14*** | 0.89*** |
| Provo (✓) | −0.04* | 0.16 | −0.03 | −0.06 |
| Dundee (✓) | −0.00** | 0.03** | −0.00 | 0.25*** |

¹ x_model = x_cmn ⊕ x_surp≠ₜₜ′ ⊕ [H(Wₜ′)]ᵀ；² x_model = x_cmn ⊕ x_surp ⊕ [H(Wₜ′)]ᵀ；两种情况 x_base = x_cmn ⊕ x_surp。

从表 2 可见，**加入当前词熵在四个分析数据集中的三个里显著提升预测力**。此外，用熵替换惊异度只在其中一个数据集（Provo）导致更差的预测力；在其他三个数据集上，熵的预测力与惊异度一样好——更精确地说，无统计显著差异。合起来，这些结果提示阅读过程**既是响应式的也是预期式的**。

分析之前词的熵 H(Wₜ₋₁)、H(Wₜ₋₂)、H(Wₜ₋₃)（"溢出熵"效应 [^18]）对 RT 的影响，则呈现不同图景。加入溢出熵项作为额外预测因子时，预测力无一致提升。自定步速数据集上加入 H(Wₜ₋₁) 见到微弱改善，但仅在 Natural Stories 上显著。眼动数据上加入 H(Wₜ₋₂) 见到类似微弱效应，仅在 Dundee 显著。与大体显著的惊异度溢出效应（表 1）对照，这一预测力的缺乏更加突出。此外，用相应熵项替换惊异度溢出项总体上导致更弱的预测力。合起来，这些结果表明**熵（期望惊异度）对 RT 的效应大体是局部的**：对词惊异度的期望影响该词的 RT，但不影响未来词的 RT。

[^18]: 我们类比惊异度的情形称这些预测因子为溢出熵效应。同样为记号简洁起见，省略这些熵的条件项，即写 H(Wₜ₋₁) 而非 H(Wₜ₋₁ | W₍ₜ₋₁₎ = w₍ₜ₋₁₎)。

### 5.3 实验 3：偏斜的预期

我们现在比较 α ≠ 1 的 Rényi 熵对 RT 的影响。设置与之前类似：计算多个 α 值的上下文 Rényi 熵，训练或加入 Rényi 熵作为额外预测因子、或替换当前词惊异度 hₜ(wₜ) 的回归器。结果绘于图 1。

分析该图可见，Provo 再次呈现与其他数据集不同的趋势。在其他三个数据集上有清晰趋势：**预期的预测力在 α 更小时更好**。更精确地说，Brown、Natural Stories 和 Dundee 中，α = 1/2 比 α > 1/2 导致更强的预测力。

基于这些结果，我们随后制作与前一实验类似的表格，但使用 α = 1/2 的 Rényi 熵。结果见表 3。与之前类似，加入熵作为额外预测因子仍在三个数据集上带来显著改善。但与之前不同的是，**用 Rényi 熵替换（时间步 t 的）惊异度预测因子在两个分析数据集上显著改善对数似然**。换言之，Rényi 熵在这两个数据集上有比惊异度更强的预测力。我们现在转而研究其成因，分析 §3 提出的机制。

**表 3**：用上下文 Rényi 熵（α = 1/2）替换基线中的惊异度项（左）或额外加入 Rényi 熵（右）后的 Δllh（单位 10⁻² nats）。

*替换为 Rényi 熵¹：*

| | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ |
|---|---|---|---|---|
| Brown | −0.35*** | −0.37** | −1.76*** | 0.03 |
| Natural Stories | −0.16 | −0.27* | −0.19 | 1.30** |
| Provo (✓) | −0.05 | 0.47 | −0.89* | −3.25** |
| Dundee (✓) | −0.00 | 0.07* | −0.25*** | 0.32* |

*额外加入 Rényi 熵²：*

| | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ |
|---|---|---|---|---|
| Brown | −0.01 | 0.00 | 0.14 | 0.26* |
| Natural Stories | −0.00 | −0.00 | 0.44*** | 2.04*** |
| Provo (✓) | −0.01 | 0.45* | −0.01 | −0.04 |
| Dundee (✓) | −0.00 | 0.08* | 0.05 | 0.64*** |

¹ x_model = x_cmn ⊕ x_surp≠ₜₜ′ ⊕ [Hα(Wₜ′)]ᵀ；² x_model = x_cmn ⊕ x_surp ⊕ [Hα(Wₜ′)]ᵀ；两种情况 x_base = x_cmn ⊕ x_surp。

### 5.4 实验 4：词跳读

§3 讨论了预期可能影响 RT 的四种潜在机制。本实验分析词跳读效应对结果的影响。由于自定步速阅读不允许词跳读，本实验只考虑两个眼动数据集。与之前实验类似，考察基线模型与捕捉目标效应的附加模型之间的 Δllh。不同的是，我们采用**逻辑回归器**预测读者初始通过时是否跳过了某词。预测函数写作：

> f_φ(x) = σ(φᵀx)　　(12)

其中 φ 是模型参数列向量，σ 是 sigmoid 函数。给定数据 D = {(xₙ, yₙ)}ₙ₌₁..N（y 代表跳过该词的读者比例），预测器的平均对数似然为：

> llh(f_φ(x)) = (1/N) Σₙ [yₙ log f_φ(xₙ) + (1−yₙ) log(1−f_φ(xₙ))]　　(13)

值得注意的是，让 y 代表跳过词的读者比例——而非逐读者二分的跳/不跳——等价于在读者间平均预测特征，与预测阅读时间时的做法相同。

**表 4**：预测词是否被跳过时，目标模型（列为预测因子）与基线（行为预测因子）之间的 Δllh（单位 10⁻⁴ nats）。所有模型还包含之前词的惊异度、长度与单字组频率作为预测因子。

*Provo：*

| | hₜ(wₜ) | Hα(Wₜ) | 两者 |
|---|---|---|---|
| ∅ | 2.60 | 1.76 | 2.66 |
| hₜ(wₜ) | – | −1.76 | 0.06 |
| Hα(Wₜ) | – | – | 1.82 |

*Dundee：*

| | hₜ(wₜ) | Hα(Wₜ) | 两者 |
|---|---|---|---|
| ∅ | 1.30* | 5.10*** | 5.14*** |
| hₜ(wₜ) | – | 3.79*** | 3.83*** |
| Hα(Wₜ) | – | – | 0.04 |

表 4 呈现结果。第一，惊异度在 Dundee 是词是否被跳过的显著预测因子，但在 Provo 不显著。第二，Dundee 中用当前词 Rényi 熵预测跳读的预测力**显著强于**用其惊异度。最后，加入熵（在惊异度之外）作为预测因子见到预测力改善，但从熵出发加入惊异度则无显著改善。这意味着——至少对 Dundee——**词跳读效应仅由熵预测，当前词惊异度不提供额外预测力**。

注意我们之前眼动实验将被跳过词的 RT 记为 0 ms。因此之前的结果可能纯粹由词跳读效应驱动。我们现在重跑 §5.2 与 §5.3 的实验，但**从分析中移除被跳过词**。结果见表 5。简言之，不考虑被跳过词时，Rényi 熵对 RT 的预测力不再超过惊异度。事实上惊异度似乎略强，但在 Dundee 不显著。然而，向已有惊异度的模型加入 Rényi 熵仍在 Dundee 显著增加预测力。总之，该表说明：虽然部分由词跳读驱动，预期对 RT 仍有其他潜在效应。

**表 5**：在移除跳过词的眼动数据集 Provo (✗) 与 Dundee (✗) 上预测 RT 的 Δllh（单位 10⁻² nats）。

*Shannon 熵（α = 1）：*

| | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ |
|---|---|---|---|---|
| 替换¹ Provo | 0.02 | −0.03 | −0.18 | −2.23*** |
| 替换¹ Dundee | −0.01 | −0.02 | −0.15*** | −0.32** |
| 加入² Provo | −0.02 | −0.07 | 0.03 | −0.01 |
| 加入² Dundee | −0.00* | 0.01 | 0.01 | 0.17** |

*Rényi 熵（α = 1/2）：*

| | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ |
|---|---|---|---|---|
| 替换¹ Provo | 0.02 | 0.10 | −0.27 | −2.43** |
| 替换¹ Dundee | −0.01 | 0.01 | −0.19*** | −0.18 |
| 加入² Provo | −0.02 | 0.07 | 0.01 | 0.32 |
| 加入² Dundee | −0.00* | 0.05* | 0.01 | 0.36*** |

¹ x_model = x_cmn ⊕ x_surp≠ₜₜ′ ⊕ [Hα(Wₜ′)]ᵀ；² x_model = x_cmn ⊕ x_surp ⊕ [Hα(Wₜ′)]ᵀ；两种情况 x_base = x_cmn ⊕ x_surp。

### 5.5 实验 5：预算效应

我们现在分析预算效应。若 RT 通过预算机制受熵影响，当读者预算不足时——即熵小于词惊异度、导致分配的时间少于处理所需——我们可能见到**预算溢出效应**。此处我们将预算不足操作化为惊异度与熵之差的正值部分。类似地，预算过量可能导致负溢出效应，因为在一个词上花额外时间可能让读者开始清偿部分处理债务（该词与之前词尚未处理的溢出效应）。我们将几种潜在预算效应操作化为：

> (Δ−budget): hₜ₋₁(wₜ₋₁) − H(Wₜ₋₁)　　(14a)
> (under−budget): r(hₜ₋₁(wₜ₋₁) − H(Wₜ₋₁))　　(14b)
> (over−budget): r(H(Wₜ₋₁) − hₜ₋₁(wₜ₋₁))　　(14c)
> (|·|−budget): |hₜ₋₁(wₜ₋₁) − H(Wₜ₋₁)|　　(14d)

其中 r(x) = max(0, x)。然后计算在基线（含当前词熵与全部四项惊异度）之上加入这些效应作为 RT 预测因子的 Δllh。与之前实验不同，此处基线已含熵作为预测因子。此外，对眼动数据集我们同时给出含（✓）与不含（✗）跳过词的结果。

**表 6**：在以熵与惊异度为预测因子的基线之上，加入预算效应预测因子预测 RT 的 Δllh（单位 10⁻² nats）。

*Shannon 熵（α = 1）：*

| | Δ-budget | | | Over-budget | | | Under-budget | | | \|·\|-budget | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ |
| Brown | −0.03 | −0.01 | 0.02 | −0.01 | −0.01 | 0.07 | −0.02 | −0.01*** | −0.02** | 0.01 | −0.01 | 0.03 |
| Natural Stories | 0.04 | 0.00 | 0.05 | −0.01 | −0.00 | 0.02 | 0.04 | −0.00 | 0.02 | −0.01 | −0.01 | −0.02* |
| Provo (✓) | −0.04*** | 0.16 | −0.04 | −0.03** | 0.06 | −0.03 | −0.03 | 0.07 | −0.02 | −0.01 | −0.04 | −0.01 |
| Dundee (✓) | −0.00 | 0.03** | 0.01 | −0.00 | 0.02 | 0.04 | −0.00 | 0.01 | −0.00 | −0.00 | −0.00 | 0.03* |
| Provo (✗) | −0.02*** | −0.05 | 0.07 | −0.01 | 0.05 | −0.02 | −0.04 | −0.06 | 0.10 | −0.03 | 0.04 | 0.03 |
| Dundee (✗) | −0.00** | 0.01 | 0.00 | −0.00 | 0.01 | −0.00 | −0.00 | 0.00 | 0.02 | 0.00 | −0.00 | 0.02 |

*Rényi 熵（α = 1/2）：*

| | Δ-budget | | | Over-budget | | | Under-budget | | | \|·\|-budget | | |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ | wₜ₋₃ | wₜ₋₂ | wₜ₋₁ |
| Brown | −0.00 | −0.00 | 0.11 | 0.01 | 0.00 | 0.14 | −0.01 | −0.01* | −0.02 | 0.01 | 0.00 | 0.16 |
| Natural Stories | −0.00 | −0.01 | 0.21*** | −0.01 | −0.01* | 0.23*** | 0.00 | −0.00 | −0.01 | −0.02 | −0.01* | 0.21** |
| Provo (✓) | −0.01 | 0.48* | −0.03 | −0.01 | 0.42* | −0.02 | −0.02 | 0.05 | −0.04** | −0.02 | 0.26 | −0.01 |
| Dundee (✓) | −0.00 | 0.08* | 0.09* | −0.00 | 0.07* | 0.10** | −0.00*** | 0.01 | −0.00*** | −0.00 | 0.06 | 0.10** |
| Provo (✗) | −0.01 | 0.10 | 0.04 | −0.03 | 0.15 | 0.01 | 0.03 | −0.03* | 0.04 | −0.05 | 0.15 | −0.01 |
| Dundee (✗) | −0.00 | 0.04* | 0.00 | −0.00 | 0.04* | −0.00 | −0.00 | −0.00 | 0.01 | −0.00*** | 0.04* | −0.00 |

（x_base = x_cmn ⊕ x_surp ⊕ [Hα(Wₜ)]ᵀ。）

表 6 呈现结果。简言之，我们确实在两个自定步速数据集与 Dundee (✓) 中发现词 t−1 的预算效应。但在 Dundee (✗) 上未发现。这可能意味着预算效应影响词跳读，而不影响词被注视后的实际 RT。此外，我们在 (✗) 眼动数据集中发现词 t−2 的微弱预算效应，但仅在 Dundee 显著。我们的结论是：这些结果没有提供预算机制影响 RT 的具体证据，只有其影响词跳读的证据。我们将在讨论部分（§6）进一步分析这些效应。

### 5.6 实验 6：抢占式加工

在抢占式加工分析中，我们将分析**后继熵** Hα(Wₜ₊₁) 对 RT 的影响。虽然以往工作分析过该影响，但文献结果相互矛盾。表 7 呈现我们的分析结果。简言之，该表显示**后继熵仅在 Natural Stories 显著**。[^19] 相比之下，当前词上下文熵在 4 个分析数据集中的 3 个里是 RT 的显著预测因子——即使加入已含后继熵的模型也是如此。此外，虽然我们多数结果提示读者依赖偏斜预期做预测（Rényi α = 1/2 总体强于 Shannon 熵），但后继 Shannon 熵对 RT 的预测力似乎强于 Rényi。不过我们完整模型用 Rényi 熵时对数似然仍更高。总体而言，我们的结果支持 Smith and Levy (2008) 的发现——**抢占式加工代价相对后继熵是恒定的**。因此我们结论：抢占式加工很可能不是 H(Wₜ) 影响 wₜ 阅读时间的主要机制。

**表 7**：向列中预测因子的基线加入顶部预测因子后的 Δllh（单位 10⁻² nats）。所有模型均含惊异度作为预测因子。

*熵¹：*

| | ∅³ | [Hα(Wₜ₊₁)]⁴ |
|---|---|---|
| Brown (Shannon) | 0.15* | 0.14* |
| Natural Stories (Shannon) | 0.89*** | 0.44* |
| Provo ✓ (Shannon) | −0.06 | −0.05 |
| Dundee ✓ (Shannon) | 0.25*** | 0.26*** |
| Provo ✗ (Shannon) | −0.01 | 0.01 |
| Dundee ✗ (Shannon) | 0.17** | 0.16** |
| Brown (Rényi α=1/2) | 0.26* | 0.27* |
| Natural Stories (Rényi) | 2.04*** | 1.52*** |
| Provo ✓ (Rényi) | −0.04 | −0.01 |
| Dundee ✓ (Rényi) | 0.64*** | 0.64*** |
| Provo ✗ (Rényi) | 0.32 | 0.38 |
| Dundee ✗ (Rényi) | 0.36*** | 0.34*** |

*后继熵²：*

| | ∅³ | [Hα(Wₜ)]⁵ |
|---|---|---|
| Brown (Shannon) | 0.01 | −0.01 |
| Natural Stories (Shannon) | 2.27*** | 1.83*** |
| Provo ✓ (Shannon) | −0.06 | −0.06* |
| Dundee ✓ (Shannon) | −0.00 | −0.00 |
| Provo ✗ (Shannon) | −0.08* | −0.06 |
| Dundee ✗ (Shannon) | 0.02 | 0.00 |
| Brown (Rényi) | −0.01 | −0.00 |
| Natural Stories (Rényi) | 1.95*** | 1.44*** |
| Provo ✓ (Rényi) | −0.03 | −0.00 |
| Dundee ✓ (Rényi) | 0.00 | −0.00 |
| Provo ✗ (Rényi) | 0.06 | 0.12 |
| Dundee ✗ (Rényi) | 0.03 | 0.01 |

¹ x_model = x_base ⊕ [Hα(Wₜ)]ᵀ；² x_model = x_base ⊕ [Hα(Wₜ₊₁)]ᵀ；³ x_base = x_cmn ⊕ x_surp；⁴ x_base = x_cmn ⊕ x_surp ⊕ [Hα(Wₜ₊₁)]ᵀ；⁵ x_base = x_cmn ⊕ x_surp ⊕ [Hα(Wₜ)]ᵀ。

[^19]: 注意这恰是 van Schijndel and Linzen (2019) 此前分析并发现后继熵显著效应的数据集。

## 6 讨论

我们以对结果的总体讨论收尾。表 2 与表 3 可见的一个关键总体发现是：**熵（期望惊异度）的效应大体是局部的**，即在当前词 RT 上最清晰、最显著。另一方面，惊异度的效应也会出现在后续词上（如溢出效应）。这与我们的总体假设一致：熵效应捕捉预期式阅读行为。

为使这一点更具体，我们在图 2 中绘制各数据集最佳回归器的参数 φ 值——未纳入某数据集的预测变量效应显示为零。由于上下文 Rényi 熵模型总体数据对数似然更高，我们在此聚焦它们。图 2 显示：对 Brown、Natural Stories 与 Dundee——熵不仅有与惊异度相似（或更强）的心理测量预测力，其**效应量**也相似或更大。换言之，上下文熵每增加 1 比特导致的 RT 增量，与惊异度每增加 1 比特的增量相似或更大。

图 2 还显示：在 Natural Stories（唯一显著的 数据集）中，后继熵对 RT 的效应大于惊异度且方向为正。这提示下一词熵的增加可能导致当前词 RT 的增加。这进而可能意味着读者**抢占式地处理未来词**，且当合理未来备选更多时需要更多时间。此外，后继 Rényi 熵的效应与当前词 Rényi 熵相似（或略小）。后继熵为何仅在 Natural Stories 数据集显著，留作开放问题。

图 2 进一步显示 Brown、Natural Stories 与 Dundee 中预算过量对 RT 的影响。[^20] 我们看到预算过量的操作化在 Dundee (✓) 导致 RT 的负效应，但在 Dundee (✗) 无效应。合起来，这些结果提示：当读者为某词预算过量时，更可能跳过下一个词。而在 Brown 与 Natural Stories 中，预算过量似乎导致下一词 RT 的正效应。由于这仅出现在自定步速数据集，我们怀疑这可能与该实验设置的特殊性质有关，例如读者因对特定词预算过量而空闲时，其注意可能中断。

最后，虽然 Brown、Natural Stories 与 Dundee 中所有预测因子的效应量大体一致，但 Provo 结果不同。我们注意到 Provo 是所分析数据集中最小的（按标注词符数量；见附录 C 表 8），但这可能不是这些不同结果背后的完整故事。由于诊断这些差异来源并非易事，我们把该任务留给未来工作。

[^20]: 虽然预算过量在 Brown 不是显著预测因子，它导致略强的模型，我们将其加入该数据集的回归器以改善比较。

## 7 局限与告诫

本文讨论了预期对 RT（以及更广义的阅读过程）的影响——其中读者预期量化为上下文熵。然而，我们没有计算该熵所需的真实分布 p 的访问权，而是依赖语言模型 p_θ 来近似。这一近似如何影响我们的结果是一个不平凡的问题——尤其因为我们不知道我们的估计器可能犯什么错误。例如，若假设 p_θ 等价于 p 加上 logits 上的白噪声，[^21] 那么熵的估计可能良好（噪声被部分平均掉），而惊异度的估计不那么良好（惊异度估计会受 p_θ(wₜ | w₍ₜ₎) 估计中全部噪声的影响）。[^22]

我们相信这不是我们结果背后的主要原因，理由有二。第一，若熵帮助预测 RT 仅仅因为我们的估计中含有噪声版惊异度，那么预测溢出效应也应如此——溢出效应同样可由惊异度预测。但事实并非如此：熵 H(Wₜ) 帮助预测 RT，而溢出熵 H(Wₜ₋₁) 不行。第二，即使估计有噪声，假设噪声并非大得不合理，惊异度的含噪估计仍应比上下文熵的估计更好地逼近真实惊异度。既然用上下文熵替换惊异度最终导致更好的 RT 预测，这不太可能是我们结果所依赖的唯一机制。

我们工作的另一个局限是：估计词 wₜ 的上下文熵与惊异度时总是考虑其完整上下文 w₍ₜ₎。然而，将跳过词纳入惊异度与熵效应的建模，是分析阅读中预期的重要未来步骤。例如，van Schijndel and Schuler (2016) 显示当词 wₜ₋₁ 被跳过时，后续词 wₜ 的 RT 不仅正比于其自身惊异度 hₜ(wₜ)，而正比于两词惊异度之和 hₜ(wₜ) + hₜ₋₁(wₜ₋₁)。他们论证读者阅读时需要一次性吸收两词的信息。但阅读过程的另一种模型可能预测读者只是对 (t−1) 位置的词做边缘化，直接按

> log p(wₜ | w₍ₜ₋₁₎) = log Σ_{w∈W̅} p(wₜ | w₍ₜ₋₁₎ ∘ w) p(w | w₍ₜ₋₁₎)　　(15)

计算词 wₜ 的惊异度。我们把使用模型 p_θ 的影响以及跳过词对结果的影响留给未来工作。

[^21]: 即 p_θ(·| w₍ₜ₎) ∝ p(·| w₍ₜ₎) e^{N(0;σ²)}，其中 N(0; σ²) 是均值为 0、方差为 σ² 的正态噪声。
[^22]: 用惊异度与熵估计的均方误差讨论会更清楚。估计器的均方误差等于其偏差平方加方差。由于上下文熵只是惊异度的平均，我们应预期加白噪声导致的偏差项在熵与惊异度估计中相同；但方差项在惊异度上更大。这可能使我们的分析偏向偏好熵作为预测因子。

## 8 结论

本工作研究阅读过程的**预期式**本质。我们在四个自然数据集上考察期望信息内容（量化为上下文熵）与 RT 的关系，特别关注该量在惊异度之上提供的额外预测力。虽然我们的结果确认了阅读的响应式本质，它们也凸显了其预期式本质。我们观察到上下文熵对阅读行为有显著预测力——最可靠地体现在当前词加工上——这给了我们阅读具有非平凡预期成分的证据。

## 致谢

我们感谢 Simone Teufel 在本项目早期阶段的讨论。也感谢我们的责任编辑 Ehud Reiter 与审稿人对本文的细致反馈。TP 受 Facebook PhD Fellowship 支持；CM 受 Google PhD Fellowship 支持；EGW 受 ETH Zürich 博士后基金支持；RPL 受 NSF 基金 BCS-2121074 与 Newton Brain Science Award 支持。

## 伦理考量

作者预见本文所呈研究不存在伦理问题。

---

## 参考文献（英文照录）

- Bernhard Angele, Elizabeth R. Schotter, Timothy J. Slattery, Tara L. Tenenbaum, Klinton Bicknell, and Keith Rayner. 2015. Do successor effects in reading reflect lexical parafoveal processing? Evidence from corpus-based and experimental eye movement data. *Journal of Memory and Language*, 79–80:76–96.
- Christoph Aurnhammer and Stefan L. Frank. 2019. Evaluating information-theoretic measures of word prediction in naturalistic sentence reading. *Neuropsychologia*, 134:107198.
- Yoav Benjamini and Yosef Hochberg. 1995. Controlling the false discovery rate: A practical and powerful approach to multiple testing. *Journal of the Royal Statistical Society. Series B (Methodological)*, 57(1):289–300.
- Marisa Ferrara Boston, John T. Hale, Shravan Vasishth, and Reinhold Kliegl. 2011. Parallel processing and sentence comprehension difficulty. *Language and Cognitive Processes*, 26(3):301–349.
- Benedetta Cevoli, Chris Watkins, and Kathleen Rastle. 2022. Prediction as a basis for skilled reading: Insights from modern language models. *Royal Society Open Science*, 9(6):211837.
- Vera Demberg and Frank Keller. 2008. Data from eye-tracking corpora as evidence for theories of syntactic processing complexity. *Cognition*, 109(2):193–210.
- Susan F. Ehrlich and Keith Rayner. 1981. Contextual effects on word perception and eye movements during reading. *Journal of Verbal Learning and Verbal Behavior*, 20(6):641–655.
- Irene Fernandez Monsalve, Stefan L. Frank, and Gabriella Vigliocco. 2012. Lexical surprisal as a general predictor of reading time. In *Proceedings of the 13th Conference of the European Chapter of the Association for Computational Linguistics*, pages 398–408.
- Richard Futrell, Edward Gibson, Harry J. Tily, Idan Blank, Anastasia Vishnevetsky, Steven Piantadosi, and Evelina Fedorenko. 2018. The natural stories corpus. In *Proceedings of the Eleventh International Conference on Language Resources and Evaluation*.
- Ariel Goldstein, Zaid Zada, Eliav Buchnik, et al. 2022. Shared computational principles for language processing in humans and deep language models. *Nature Neuroscience*, 25(3):369–380.
- Adam Goodkind and Klinton Bicknell. 2018. Predictive power of word surprisal for reading times is a linear function of language model quality. In *Proceedings of the 8th Workshop on Cognitive Modeling and Computational Linguistics (CMCL 2018)*, pages 10–18.
- Clive W. J. Granger. 1969. Investigating causal relations by econometric models and cross-spectral methods. *Econometrica*, 37(3):424–438.
- John Hale. 2001. A probabilistic Earley parser as a psycholinguistic model. In *Second Meeting of the North American Chapter of the Association for Computational Linguistics*, pages 1–8.
- John Hale. 2003. The information conveyed by words in sentences. *Journal of Psycholinguistic Research*, 32(2):101–123.
- John Hale. 2006. Uncertainty about the rest of the sentence. *Cognitive Science*, 30(4):643–672.
- John Hale. 2016. Information-theoretical complexity metrics. *Language and Linguistics Compass*, 10(9):397–412.
- Jacob Louis Hoover, Morgan Sonderegger, Steven T. Piantadosi, and Timothy J. O'Donnell. 2022. The plausibility of sampling as an algorithmic theory of sentence processing. *PsyArXiv preprint*.
- Frank Keller. 2004. The entropy rate principle as a predictor of processing effort: An evaluation against eye-tracking data. In *Proceedings of the 2004 Conference on Empirical Methods in Natural Language Processing*, pages 317–324.
- Alan Kennedy, Robin Hill, and Joel Pynte. 2003. The Dundee corpus. In *Proceedings of the 12th European Conference on Eye Movements*.
- Tatsuki Kuribayashi, Yohei Oseki, Ana Brassard, and Kentaro Inui. 2022. Context limitations make neural language models more human-like. In *Proceedings of the 2022 Conference on Empirical Methods in Natural Language Processing*, pages 10421–10436.
- Tatsuki Kuribayashi, Yohei Oseki, Takumi Ito, Ryo Yoshida, Masayuki Asahara, and Kentaro Inui. 2021. Lower perplexity is not always human-like. In *Proceedings of the 59th Annual Meeting of the Association for Computational Linguistics*, pages 5203–5217.
- Roger Levy. 2005. *Probabilistic Models of Word Order and Syntactic Discontinuity*. Ph.D. thesis, Stanford University.
- Roger Levy. 2008. Expectation-based syntactic comprehension. *Cognition*, 106(3):1126–1177.
- Tal Linzen and Florian Jaeger. 2014. Investigating the role of entropy in sentence processing. In *Proceedings of the Fifth Workshop on Cognitive Modeling and Computational Linguistics*, pages 10–18.
- Steven G. Luke and Kiel Christianson. 2018. The Provo corpus: A large eye-tracking corpus with predictability norms. *Behavior Research Methods*, 50(2):826–833.
- Clara Meister, Tiago Pimentel, Thomas Clark, Ryan Cotterell, and Roger Levy. 2022. Analyzing wrap-up effects through an information-theoretic lens. In *Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics (Volume 2: Short Papers)*, pages 20–28.
- Clara Meister, Tiago Pimentel, Patrick Haller, Lena Jäger, Ryan Cotterell, and Roger Levy. 2021. Revisiting the uniform information density hypothesis. In *Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing*.
- Byung-Doh Oh and William Schuler. 2022. Why does surprisal from larger transformer-based language models provide a poorer fit to human reading times? *arXiv preprint arXiv:2112.11446*.
- Alexander Pollatsek, Barbara Juhasz, Erik Reichle, Debra Machacek, and Keith Rayner. 2008. Immediate and delayed effects of word frequency and word length on eye movements in reading: A reversed delayed effect of word length. *Journal of Experimental Psychology: Human Perception and Performance*, 34:726–750.
- Alec Radford, Jeffrey Wu, Rewon Child, David Luan, Dario Amodei, and Ilya Sutskever. 2019. Language models are unsupervised multitask learners. *OpenAI Blog*, 1(8):9.
- Keith Rayner. 1998. Eye movements in reading and information processing: 20 years of research. *Psychological Bulletin*, 124(3):372–422.
- Keith Rayner and Charles Clifton. 2009. Language processing in reading and speech perception is fast and incremental: Implications for event-related potential research. *Biological Psychology*, 80(1):4–9.
- Keith Rayner, Barbara J. Juhasz, and Alexander Pollatsek. 2005. Eye movements during reading. In *The Science of Reading: A Handbook*, chapter 5, pages 79–97.
- Keith Rayner, Timothy J. Slattery, Denis Drieghe, and Simon P. Liversedge. 2011. Eye movements and word skipping during reading: Effects of word length and predictability. *Journal of Experimental Psychology: Human Perception and Performance*, 37(2):514–528.
- Erik D. Reichle, Tessa Warren, and Kerry McConnell. 2009. Using E-Z reader to model the effects of higher level language processing on eye movements during reading. *Psychonomic Bulletin & Review*, 16(1):1–21.
- Alfréd Rényi. 1961. On measures of entropy and information. In *Proceedings of the Fourth Berkeley Symposium on Mathematical Statistics and Probability, Volume 1*.
- Brian Roark, Asaf Bachrach, Carlos Cardenas, and Christophe Pallier. 2009. Deriving lexical and syntactic expectation-based measures for psycholinguistic modeling via incremental top-down parsing. In *Proceedings of the 2009 Conference on Empirical Methods in Natural Language Processing*, pages 324–333.
- Marten van Schijndel and Tal Linzen. 2018. A neural model of adaptation in reading. In *Proceedings of the 2018 Conference on Empirical Methods in Natural Language Processing*, pages 4704–4710.
- Marten van Schijndel and Tal Linzen. 2019. Can entropy explain successor surprisal effects in reading? In *Proceedings of the Society for Computation in Linguistics (SCiL) 2019*, pages 1–7.
- Marten van Schijndel and William Schuler. 2016. Addressing surprisal deficiencies in reading time models. In *Proceedings of the Workshop on Computational Linguistics for Linguistic Complexity (CL4LC)*, pages 32–37.
- Marten van Schijndel and William Schuler. 2017. Approximations of predictive entropy correlate with reading times. In *Proceedings of the Cognitive Science Society*, pages 1260–1265.
- Elizabeth R. Schotter, Bernhard Angele, and Keith Rayner. 2012. Parafoveal processing in reading. *Attention, Perception, & Psychophysics*, 74(1):5–35.
- Cory Shain. 2019. A large-scale study of the effects of word frequency and predictability in naturalistic reading. In *Proceedings of NAACL-HLT 2019*, pages 4086–4094.
- Cory Shain. 2021. CDRNN: Discovering complex dynamics in human language processing. In *Proceedings of the 59th Annual Meeting of the ACL and the 11th IJCNLP*, pages 3718–3734.
- Cory Shain, Clara Meister, Tiago Pimentel, Ryan Cotterell, and Roger Levy. 2022. Large-scale evidence for logarithmic effects of word predictability on reading time. *PsyArXiv preprint*.
- Cory Shain and William Schuler. 2021. Continuous-time deconvolutional regression for psycholinguistic modeling. *Cognition*, 215:104735.
- Cory Shain and William Schuler. 2022. A deep learning approach to analyzing continuous-time systems. *arXiv preprint arXiv:2209.12128*.
- Claude E. Shannon. 1948. A mathematical theory of communication. *The Bell System Technical Journal*, 27(3):379–423.
- Nathaniel J. Smith and Roger Levy. 2008. Optimal processing times in reading: A formal model and empirical investigation. In *Proceedings of the Cognitive Science Society*, volume 30, pages 595–600.
- Nathaniel J. Smith and Roger Levy. 2010. Fixation durations in first-pass reading reflect uncertainty about word identity. In *Proceedings of the Cognitive Science Society*, volume 32, pages 1313–1318.
- Nathaniel J. Smith and Roger Levy. 2013. The effect of word predictability on reading time is logarithmic. *Cognition*, 128(3):302–319.
- J. A. M. Van Gisbergen, A. J. Van Opstal, and J. G. H. Roebroek. 1987. Stimulus-induced midflight modification of saccade trajectories. In *Eye Movements from Physiology to Cognition*, pages 27–36. Elsevier.
- Ethan Gotlieb Wilcox, Jon Gauthier, Jennifer Hu, Peng Qian, and Roger Levy. 2020. On the predictive power of neural language models for human real-time comprehension behavior. In *Proceedings of the Cognitive Science Society*.
- Roel M. Willems, Stefan L. Frank, Annabel D. Nijhof, Peter Hagoort, and Antal van den Bosch. 2015. Prediction during natural language comprehension. *Cerebral Cortex*, 26(6):2506–2516.
- Thomas Wolf, Lysandre Debut, Victor Sanh, et al. 2020. Transformers: State-of-the-art natural language processing. In *Proceedings of EMNLP 2020: System Demonstrations*, pages 38–45.

---

## 附录 A　Smith and Levy (2008) 的常数预处理努力

**命题 1**。假设阅读时间与预处理努力（PE）按如下分配：

> y(w | w₍ₜ₎) = hₜ(w) / log₂ k　　(16a)
> pe(w | w₍ₜ₎) ∝ k^(−y(w|w₍ₜ₎))　　(16b)

其中 y 代表阅读时间，k > 1 为自由参数。则预处理词表中所有词的总努力，即 Σ_{w∈W̅} pe(w | w₍ₜ₎)，为**常数**。

**证明**。将式 (16a) 代入式 (16b) 并对词表求和，可见预处理代价应正比于常数。推导如下：

> Σ_{w∈W̅} pe(w | w₍ₜ₎) ∝ Σ_{w∈W̅} k^(−hₜ(w)/log₂ k)　　(17a)
> = Σ_{w∈W̅} k^(log_k p(w|w₍ₜ₎))　　(17b)
> = Σ_{w∈W̅} p(w | w₍ₜ₎) = 1　　(17c)

证毕。■

## 附录 B　Rényi 熵的子词下界

**定理 1**。设 p 为词表 S（子词字母表）上的语言模型。设 W ⊆ S* 为可由 S 中子词构造的词集。进一步假设对每个 w ∈ W 存在唯一的子词分词 s₁, …, s_T ∈ S 使其拼接为 w，即 w = s₁···s_T。由于此唯一性假设，我们可将 p 视为 S* 上或 W* 上的分布。则对所有 α ∈ ℝ₊：

> Hα(Wₜ | W₍ₜ₎ = w₍ₜ₎) ≥ Hα(Sₜ | W₍ₜ₎ = w₍ₜ₎)　　(18)

其中 Sₜ 是取第 t 位置词的**第一个子词**值的随机变量，S̄ ≜ S ∪ {EOS}。

**证明**。在每词 w ∈ W 存在唯一分词的假设下，可将词表 W 划分为 W = ∪_{s∈S̄} W_s，其中 W_s 是以子词 s 开头的词集。这允许我们将 Rényi 熵重写为：

> Hα(Wₜ | W₍ₜ₎) = 1/(1−α) log Σ_{w∈W} p(w | w₍ₜ₎)ᵅ　　(19b)
> = 1/(1−α) log Σ_{s∈S̄} Σ_{w∈W_s} p(w | w₍ₜ₎)ᵅ　　(19c)
> ≥ 1/(1−α) log Σ_{s∈S̄} (Σ_{w∈W_s} p(w | w₍ₜ₎))ᵅ　　(19d)
> = 1/(1−α) log Σ_{s∈S̄} p(s | w₍ₜ₎)ᵅ　　(19e)
> = Hα(Sₜ | W₍ₜ₎)　　(19f)

其中用到 p(s | w₍ₜ₎) = Σ_{w∈W_s} p(w | w₍ₜ₎)。式 (19c) 到 (19d) 这一步对 α ∈ ℝ₊\{1} 成立：α > 1 时 1/(1−α) < 0 且 xᵅ 对 x ≥ 0 是超可加的；类似地 0 < α < 1 时 1/(1−α) > 0 且 xᵅ 是次可加的。[^23] 最后 α = 1 时，可用熵的链式法则将 Wₜ 与 Sₜ 的联合熵写为两种方式：

> H₁(Wₜ, Sₜ | W₍ₜ₎) = H₁(Wₜ | W₍ₜ₎) + H₁(Sₜ | Wₜ, W₍ₜ₎)　（后项 = 0）
> = H₁(Sₜ | W₍ₜ₎) + H₁(Wₜ | Sₜ, W₍ₜ₎)　（后项 ≥ 0）

其中 H₁(Sₜ | Wₜ, W₍ₜ₎) = 0，因为 Sₜ 由 Wₜ 决定性导出。由此得：

> H₁(Wₜ | W₍ₜ₎) ≥ H₁(Sₜ | W₍ₜ₎)　　(21)

这完成了对所有 α ∈ ℝ₊ 的证明。■

[^23]: 超可加指 f(a) + f(b) ≤ f(a+b)，次可加指 f(a) + f(b) ≥ f(a+b)。

## 附录 C　数据集

除非另有说明，我们遵循 Meister et al. (2021) 的数据预处理步骤（含清洗与分词）。实验使用以下语料：

- **Brown Corpus**。该语料首见于 Smith and Levy (2013)，包含对 Brown 美国英语语料选段的移动窗口自定步速 RT。被试为 35 名 UCSD 英语母语本科生，每人阅读短篇（292–902 词）选段。阅读后有理解问题，表现处于随机水平的参与者被排除。
- **Natural Stories**。该语料基于 10 篇由不太可能但语法正确的句子构成的故事。由于其包含罕见构句的心理测量数据，该语料让我们更广泛地理解不同句子如何被加工。从 180 名英语母语者收集这些文本的自定步速 RT。我们使用该数据集 2021 年作者发布修正的版本。
- **Provo Corpus**。该数据集包含来自多种来源与体裁的 55 段英语文本。使用高分辨率眼动仪（1000 Hz）收集 84 名美国英语母语者阅读时的眼动数据。
- **Dundee Corpus**。我们使用该语料的英语部分，包含 10 名英语母语者的眼动记录（1000 Hz）。我们剔除其中一名读者（ID sg）的所有测量，因为如 Smith and Levy (2013) 所报告，该读者未显示任何惊异度效应。每位参与者阅读 20 篇《The Independent》报纸文章，共 2,377 句。

**表 8**：数据集统计。# RTs 为 RT 测量总数；# Words 为跨读者平均后的 RT 数。

| 数据集 | # RTs | # Words | # Texts | # Readers |
|---|---|---|---|---|
| Brown | 136,907 | 6,907 | 13 | 35 |
| Natural Stories | 848,767 | 9,325 | 10 | 180 |
| Provo (✓) | 225,624 | 2,422 | 55 | 84 |
| Dundee (✓) | 463,236 | 48,404 | 20 | 9 |
| Provo (✗) | 125,884 | 2,422 | 55 | 84 |
| Dundee (✗) | 246,031 | 46,583 | 20 | 9 |

## 附录 D　惊异度 vs. 熵

惊异度与上下文熵必然强相关，因为后者是前者的期望值。为考察其相关程度，我们按数据集计算二者的 Spearman 相关并展示于图 3。该图显示这些值确实强相关，且 Shannon 熵与惊异度的相关强于 Rényi（α = 1/2）熵。鉴于 Rényi 熵总体上是比 Shannon 熵更强的 RT 预测因子，这一发现提供了进一步证据：**我们的结果并非仅依赖于熵"平均掉"惊异度估计中的噪声**。

---

## 译注：与三项实验的关联

1. **e3 N-back logprob drift**：本文将"预期"操作化为上下文熵（期望惊异度），与 e3 用 logprob 漂移做检测的反事实分析直接互补——若模型 RT 行为同时受期望惊异度驱动，则 logprob drift 指标需区分"已实现惊异度"与"期望惊异度"两种成分。
2. **"响应式 vs 预期式"二分**：与 Handbook 中的门控/前摄控制框架同构——响应式加工对应刺激驱动控制，预期式加工对应前摄（proactive）控制；本文为其在阅读领域提供了信息论操作化。
3. **α = 1/2 的 Rényi 熵优于 Shannon 熵**：提示"合理续写数量"这一软化支持集度量更贴近人类预期——对 e3 probe 设计中"竞争假设数量"的操作化有直接借鉴意义。
4. **眼动 vs 自定步速的效应分离**（溢出仅由惊异度捕捉、熵效应局部）：对 e2/e3 中 RT/TTFT 测量"计算时间 vs 认知时间 vs 干扰时间"的分离论证提供方法学参照。

## 术语速查表

| 英文 | 中文 |
|---|---|
| anticipation / anticipatory | 预期 / 预期式 |
| responsive | 响应式 |
| contextual entropy | 上下文熵 |
| expected surprisal | 期望惊异度 |
| Rényi entropy | Rényi 熵（含阶参数 α 的熵推广） |
| word skipping | 词跳读 |
| budgeting (under-/over-budget) | 预算（预算不足/过量） |
| preemptive processing | 抢占式加工 |
| uncertainty cost | 不确定性代价 |
| successor entropy | 后继熵（词 t+1 的熵） |
| spillover effects | 溢出效应 |
| progressive gaze duration | 前进注视时长 |
| first-pass | 首次通过（第一遍阅读） |
| parafoveal | 副中央凹（视觉） |
| supp(p) | 分布 p 的支持集（非零概率词集） |
| permutation test | 置换检验 |
| paired permutation test | 配对置换检验 |
