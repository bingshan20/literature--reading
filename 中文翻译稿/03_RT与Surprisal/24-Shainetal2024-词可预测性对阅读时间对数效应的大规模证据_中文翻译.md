# 词可预测性对阅读时间对数效应的大规模证据

**Large-scale evidence for logarithmic effects of word predictability on reading time**

- **作者**：Cory Shain, Clara Meister, Tiago Pimentel, Ryan Cotterell, Roger Levy
- **出处**：PNAS, 2024（手稿版 2023-11-17；正式版 Proc. Natl. Acad. Sci. 121(4)）
- **清单编号**：#24（03_RT_and_Surprisal）
- **译注**：本文是 #23 Smith & Levy (2013) 的 21 世纪 20 年代升级版复核——**六数据集、220 万数据点、三种阅读模态、五类语言模型、CDRNN 非线性回归**，结论：对数效应再次胜出。全文含 SI 附录 15 节；其中 SI 1（Brothers & Kuperberg 再分析）与 SI 2（词跳读）为实质科学内容，**全译**；SI 3–15（图表、公式、实现细节）为**结构化要点翻译**（各节完整要点保留，逐句对照请回看原文）。

---

## 摘要

在实时语言理解中，我们的心智从词序列中迅速解码复杂含义。这样做的难度已知与词的**语境可预测性**（contextual predictability）相关，但这些可预测性效应反映的是什么认知过程？一种观点认为，可预测性效应反映对可由语境预测的词进行**预期性加工**所带来的促进。该观点预测可预测性对加工需求的**线性**效应。另一种观点认为，可预测性效应反映对句子解释做**概率推断的代价**。该观点预测可预测性对加工需求的对数或**超对数**效应——取决于它是否假设有使信息随时间均匀分布的压力。目前的实证记录是混合的。本文以规模化方式重访这一问题：我们分析**六个阅读数据集**，用**多样化的统计语言模型**估计下一词概率，并用非线性回归的新近进展对阅读时间建模。结果支持词可预测性对加工难度的**对数效应**，这有利于把**概率推断**视为人类语言加工的关键成分。

---

## 引言

理解语言涉及不断把新输入与语境整合，以便迅速形成对我们所听所读话语意义的解释。心智如何实现这一目标尚不清楚，但大量先前研究提供了重要线索：**加工一个词的难度与其在语境中的可预测性相关**。这一主张有多样证据支持，包括自定步速阅读（1–3）、阅读中的眼动追踪（4–6）、电生理（7–9）与神经成像（10–12），既用自然文本刺激（4）也用专门为操纵可预测性而设计的刺激（3）。但可预测性效应反映什么认知过程？这个问题的答案系于人类语言理解认知架构的一场重大开放争论（1, 3, 13–15）。

有人主张可预测性效应反映对未来词的**预期性加工**（如词汇检索与结构整合）带来的促进（FACILITATION，促进观；如 3, 16）。在促进观下，句子加工的主要工作是建构语言结构与意义的心智表征，加工需求与建构该表征所需认知操作的难度成比例（如识别词、从心理词典检索其表征、把表征整合进既有句法语义结构）。预测通过在词高度可预测时允许处理器**提前**处理部分负担来促进这一过程，从而更高效地利用加工资源。这一观点因此预测语境概率的**线性**效应：一个词可以被按其能被正确猜到的概率**成比例地**提前加工（串行处理器，见 1, 6 的讨论），或按概率性分配给它的处理器资源成比例地加工（并行处理器，3）。促进观的一个后果是：可预测性效应应主要由**高度可预测的词**驱动，因为这些词的预测可能正确、能带来实质收益。低概率区间的微小绝对差异对加工需求几乎没有实际影响，因为几乎无法提前加工。在完全预测失败（遇到语境概率为 0 的词）的极限，加工简单地在无预期收益下进行，不产生任何促进。

另有人主张可预测性效应主要反映一种**加工代价**——概率推断的代价（COST，代价观）。代价观取材于信息论，把预测框定为生成式概率心智处理器的内在特征，其主要工作是对展开句子的大量（甚至无限）可能分析空间做**增量概率推断**（17, 18）。在此观点下，一个**解释**就是一个概率分布，加工需求由**解释的变化量**决定：具体而言，是观察到一个词之前与之后解释器状态之间的 **Kullback-Leibler（KL）散度**。可以证明这一散度等价于词在语境中的**惊异度**（surprisal，负对数概率，亦称 Shannon 信息）（18）。因此该立场预测语境可预测性对加工难度的**对数**效应（等价地，惊异度的线性效应）（关于这一预测对数关系背后可能机制的讨论见如 1, 19, 20）。代价观的一个后果是：可预测性效应应主要由**低概率区间的微小绝对差异**驱动，因为这些差异在对数（惊异度）尺度上是大的。在完全预测失败的极限，将发生灾难性加工失败（无限加工代价）——因此在此观点下，下一词概率被假定从不真正为零。

代价观的一个变体是**均匀信息密度**（uniform information density, UID）假说（21, 22）：概率推断与一个对抗逐词惊异度变化的偏置相权衡（从而把加工负荷随时间抹平）。代价观的某些版本（如惊异度理论，18）对语言信息的时间安排不敏感，而 UID 观则额外假设信息在时间上更均匀分布的压力，以服务于交际效率（23）。若这些压力源自理解者信息加工的约束，UID 压力的一个自然基础就是语境概率与加工代价之间的**超对数**关系：若高度意外的词（信息内容的尖峰）被不成比例地难加工，则均匀信息密度受到支持（13）。虽然早期 UID 提案未指定加工机制，近期工作已表明某些推断加工算法在可预测性上具有超对数时间复杂度，从而可能把 UID 压力落实到理解过程之中（14）。

三种观点假设的可预测性—加工需求关系示意见**图 1**，同时以概率尺度（左）与惊异度尺度（右）展示。如图，促进观（蓝）预测加工需求随可预测性降到零而**线性**下降；在惊异度尺度上这表现为高原——加工需求变化的斜率随惊异度增加迅速减小。相反，代价观（绿）预测加工需求随可预测性降到零而**飙升**（惊异度攀向无穷）；在惊异度尺度上这是直线。UID 观预测更陡的增加（红），在惊异度尺度上其斜率本身还随惊异度增加。

促进观、代价观与 UID 观由此对词可预测性—加工需求关系做出**可检验的不同预测**。然而目前实证记录是混合的：一些研究报告线性可预测性效应（3），另一些报告对数效应（1, 15, 24, 25），还有一些报告超对数效应（13, 14）。这些结果差异合理地源自方法学差异，其中一些关乎实验设计。例如，研究**人类主观可预测性**这一构念的关键挑战是它不可观察、必须用语境概率模型来近似，而各研究在近似方式上不同：Smith and Levy（1）用统计语言模型量化语境词概率，而 Brothers and Kuperberg（3）用来自补空任务（cloze，26）的概率——人类基于前文预测下一词。补空估计的优点是 (i) 直接反映人类主观概率，(ii) 已被证明在预测人类阅读模式上优于基于语料库的估计（27）；尽管这两个优点都有争议（见讨论与 SI 1）。补空估计的缺点是准确估计**低语境概率**有内在的实际困难——要达到统计语言模型的精度需要每个语境数百万样本。不幸的是，这些恰恰是最能区分上述各假设实证预测的概率。

研究在**构造材料 vs. 自然文本材料**的使用上也有设计差异。Brothers and Kuperberg 用构造材料，理由是观察性（自然文本）数据对因果推断的问题。但这一推断收益的代价是：(i) 对语境概率谱系中关键**低概率区段**的覆盖有限，(ii) 因只关注关键区域而非逐词建模导致数据损失，(iii) 生态效度（另见如 28–31, SI 1）。此外，理论预测的模式至少应当在观察性数据中成立——即便这类模式的存在不足以确立因果效应。或许出于这些考虑，功能形式问题的大多数其他研究使用自然文本数据（如 1, 13–15, 25）。

设计差异之外，**所有**先前研究共享一点：依赖在应用于语言理解这类复杂连续时间过程时强加不可信简化假设的标准分析方法。这些假设包括：效应的线性与/或可加性、离散时间动力学（即词水平的溢出效应）、时间不变性与常数误差。对人类语言理解而言这些假设很可能都不成立，而未能解释其违反会实质影响效应估计与假设检验，尤其在自然文本数据中（32, 33）。虽然一些研究（如 1, 25）通过广义可加模型（GAM，34）放松了线性假设——它能灵活推断非线性效应——它们仍依赖不可信的动力学与分布假设（即同方差、可加、离散时间平稳模型）。

鉴于这些关切，我们重访词可预测性效应的功能形式，分析**迄今最大的自然文本阅读数据集合**（六个大规模公开英语数据集，合计超过 **220 万个数据点**，横跨三种阅读模态），把统计语言建模的新近进展与基于新近引入的**连续时间反卷积回归神经网络**（continuous-time deconvolutional regressive neural network, CDRNN，32, 33）的统计分析相结合。简言之，CDRNN 借助深度学习能力推断高度表达性的**脉冲响应函数**（impulse response function, IRF），把被注视词的特征与实测阅读时间关联为**连续时间中距离**的函数。例如，拟合的模型将包含某给定惊异度值在某被注视词上如何影响 500ms 之后阅读行为的估计，从而直接考虑非线性与连续延迟效应的可能。CDRNN 的架构允许放松上述所有简化假设：预测变量可对响应施加任意非线性与交互影响，响应函数可在实验进程中变化（非平稳），预测变量可影响预测分布的**所有**参数而不仅是均值（异方差）。CDRNN 由此提供了显著改善阅读行为拟合的更灵活分析路径（32, 33）。

预告结果：尽管 CDRNN 的表达力足以学到上述任何函数形式，它们**涌现地发现词可预测性的对数效应**——正如代价观所预测（17, 18）。详细模型比较显示，这一对数效应比促进观预测的线性效应或 UID 观预测的超对数效应都更受结果支持。

---

## 结果

我们在六个公开自然文本阅读数据集上评估可预测性效应：Brown 自定步速阅读（SPR）数据集（1）、Dundee 眼动（ET）数据集（35）、GECO 眼动数据集的英语单语版（36）、Natural Stories 自定步速阅读数据集（37）、Natural Stories 迷宫（Maze）数据集（38）与 Provo 眼动数据集（39）。每种情形下关键响应变量是参与者阅读连续文本中每个词的时长（三个眼动数据集上可预测性对**词跳读**的补充分析见 SI 2）。

我们考虑来自多样统计语言模型的可预测性估计——定义"给定语言语境下下一词"概率分布的计算模型。具体包括：**n-gram 模型**（用文本语料中词序列计数表预测下一词，40）、**概率上下文无关语法**（PCFG）模型（在句法树假设条件下预测下一词，41），以及三个基于 **transformer 架构**的预训练深度神经网络语言模型（42）：**GPT-2(-small)**（43）、**GPT-J**（44）与 **GPT-3**（45）。

我们用 CDRNN（32, 33）分析这些数据，在混合模型设计中控制大量知觉、动作与语言变量及参与者与项目效应（CDRNN 恢复了词长与频率控制变量的预期效应，见 SI 3）。为透视词可预测性效应的功能形式，我们既考虑能找到词惊异度**无约束函数** f(SURP) 的模型，也考虑约束为对**概率线性**（PROB）或对**惊异度固定幂次线性**（SURP^1/2、SURP^3/4、SURP^1、SURP^4/3、SURP^2）的模型。

如先前工作（如 1, 14, 25），我们部分分析基于可预测性—加工成本关系的模型估计的可视化。但我们超越视觉印象，在**关于可预测性效应性质的不同假设**下比较模型在每数据集留出部分上的表现。所有统计比较基于预训练 CDRNN 在未见过数据上的表现，把假设检验直接落实在模型**泛化能力**上。实验任务与材料、数据集、语言模型、回归分析与统计检验协议的进一步细节见"方法"。为简洁起见，除非另有说明，我们报告跨本研究全部数据集聚合的比较。本研究所有统计检验的完整结果表（含个别数据集结果）见 SI 4。

### 可预测性效应的估计形状是什么？

我们首先通过无约束 f(SURP) CDRNN 模型的可视化建立功能形式的定性印象。词惊异度对**该词注视**（即无延迟）的效应估计跨语言模型与数据集绘于**图 2**（刺激出现后随时间的效应可视化见 SI 5）。除一个例外（PCFG 惊异度对 GECO 首遍阅读时间的效应），所有估计都显示预期的惊异度—阅读时间正关系（事实上 PCFG 惊异度在 GECO 首遍时间上也显示正效应，只是在更长潜伏期上；见 SI 5 的可视化与 SI 6 的补充讨论）。此外，估计主要与**对数可预测性（线性惊异度）效应**一致。它们与线性可预测性效应不一致——后者预测加工成本在约 4 nats 惊异度（约 2% 可预测性）之后基本不再变化。虽然某些配置有超对数性（超线性惊异度效应）的迹象（如 n-gram 对 Dundee 扫描路径时长），另一些有次对数性的迹象（如 GPT-2 对 GECO 首遍时长），但**不确定区间在几乎所有情形覆盖对数效应**。在 SI 7 我们还表明，当提供线性或超对数尺度上的可预测性度量时，CDRNN 模型倾向于恢复出对数可预测性效应。这一结果与近期在部分同数据上报告超对数效应的研究相左（如 13, 14）。它们同样与"更好的语言模型找到更强超对数效应"的近期主张（14）相左——在我们的结果中，用大得多的模型（GPT-3）得到的估计并不系统性地比用更小、困惑度更差的模型（GPT-2）更超对数（另见 SI 8）。我们将在讨论中回到这些与先前工作的分歧。

### 可预测性效应在自然阅读中稳健吗？

我们现在确认分析复现了大量先前的可预测性效应发现（如 1, 4, 25, 46 等）。为此，预训练 CDRNN 模型对未见数据的拟合模式可视化于**图 3**，显示相对**不含可预测性变量基线**的测试集似然中位数变化。主要关注的 f(SURP) 模型用无约束（可能非线性）的惊异度函数。每个统计语言模型的 f(SURP) 模型都显著优于无可预测性效应的基线，所有语言模型聚合的 f(SURP) 亦然，支持词可预测性的可泛化效应。而且更受约束的 PROB、SURP^1/2、SURP^3/4、SURP^1、SURP^4/3、SURP^2 模型也显著优于基线，表明这一发现不关键依赖于功能形式假设。我们于是发现阅读行为受语境可预测性调制的强证据，与大量先前工作一致。

### 哪个语言模型最好地估计人类主观惊异度？

我们接下来评估各语言模型的心理测量学质量（对阅读时间的预测拟合）差异。总体数值上最优的是 **GPT-2(-small)**，在 f(SURP) 配置下显著优于除 GPT-J 外的所有其他语言模型（图 3），且在更受约束的 SURP^3/4 与 SURP^1 配置中对其他模型有格外显著的性能优势。**GPT-2-small 实质优于 GPT-3** 这一发现令人瞩目——GPT-3 参数多过 GPT-2-small 一千倍以上、训练数据多得多、总体困惑度更好（见图 2 惊异度密度图；各语言模型各数据集的困惑度见 SI 9）。这一结果表明先前报告的语言模型语言学—心理测量学性能相关（25, 47）可能不适用于更近期的大型 transformer 语言模型，并提示语言模型困惑度对建模人类主观词概率的收益存在**限制**（另见 48）。鉴于这些性能差异，虽然余下部分考虑跨语言模型的结果，我们特别强调 **GPT-2** 的结果，因为它们最可靠地表征总体阅读行为。

### 主问题：加工难度对词可预测性是线性、对数还是超对数？

现在转向关系核心问题的统计分析，用**样本外模型性能**评估可预测性效应的假设功能形式。如图 3，我们比较无约束 f(SURP) 模型与受约束于某固定可预测性—成本函数的模型：对**原始概率线性**（PROB，促进观所预测）与对**惊异度幂次线性**（SURP^1/2 至 SURP^2）的模型，其中 SURP^1 实例化代价观预测的**对数**模式，SURP^4/3 与 SURP^2 实例化与 UID 观一致的**超对数**模式。SURP^1/2 与 SURP^3/4 实例化次对数效应，为完整性而纳入（无现有理论预测这些形式）。

跨语言模型与数据集的总体结果（**图 4**；按模型与数据集的完整检验结果见 SI 4）表明： PROB 显著劣于所有基于惊异度的模型； **SURP^1 是总体表现最好的受约束模型**，显著优于次对数模型（SURP^1/2 与 SURP^3/4）与超对数模型（SURP^4/3 与 SURP^2）； 无约束 f(SURP) 模型对约束为对数效应的 SURP^1 模型**无显著优势**。因此本研究中没有系统证据表明可预测性效应是**对数以外**的任何形式，且在受约束模型中，对数效应比代价观……比促进观预测的线性效应或 UID 观预测的超对数效应都更好地拟合数据。这项大规模调查的结果因此**有利于对数可预测性效应**。

一种逻辑可能是两类过程（预期性促进与推断性代价）同时作用，产生线性与对数效应的叠加。这一观点曾获一项电生理 ERP 可预测性效应研究（50）的支持——线性和对数可预测性效应均显著。该立场预测在低惊异度区间因高度可预测词的额外线性促进而出现更陡的加工需求下降。类似模式在阅读数据中成立吗？图 2 的视觉估计似乎不支持这一假设。为直接检验，我们聚焦 GPT-2（心理测量学表现最强的语言模型），拟合同时含 GPT-2 概率与 GPT-2 惊异度（或各含其一）严格线性预测变量的模型，比较泛化性能（见 Table S5–S8 的 Prob vs. Surp）。只在两个数据集（Natural Stories SPR 与 Maze）中发现 GPT-2 概率在 GPT-2 惊异度之上有显著贡献。但在其中最大的（Natural Stories SPR），GPT-2 概率效应**方向与预测相反**：更可能的词关联**更长**阅读时间（Figure S11）。因此，虽然 GPT-2 概率跨数据集在惊异度之上的总体贡献显著（Table S9），这一显著性主要由与促进观预测**相反**的模式驱动。我们因此未找到支持（50）报告的线性+对数可加效应的证据——这一差异可能源于模态差异（我们的阅读 vs. 他们的电生理）。总体结果主要与**纯对数可预测性效应**一致。

尽管如此，个别数据集与语言模型之间的检验结果存在潜在重要差异（可视化于 Figure S8）。例如超对数模型在 Natural Stories SPR 数据集倾向于更强：跨语言模型聚合时 SURP^4/3 优于 SURP^1。此外跨所有数据集，更大的 transformer（GPT-J 与 GPT-3）偏向超对数模型：用 GPT-J 概率估计时 SURP^4/3 胜 SURP^1，用 GPT-3 时 SURP^2 胜 SURP^1。以上两个结果（Natural Stories SPR 的超对数效应与更大语言模型偏向超对数）都与（14）的近期发现一致。但解释它们应谨慎，因为 我们没有发现这些数据集特定的超对数性是**一般阅读**的特征（跨我们整个样本；深入讨论见 SI 8）； GPT-J 与 GPT-3 在总体心理测量比较中表现**差于** GPT-2（尤其关键的 SURP^1 条件，图 3），而 GPT-2 不偏向超对数。在缺乏表现更好的 GPT-2 模型中类似模式的情况下，GPT-J/GPT-3 的模式是关于人类可预测性效应的**可疑基础**。此外 GPT-3 尤其训练于不公开的大型网络语料；鉴于这些实验的阅读刺激全部在线可得，GPT-3 很可能训练过其中部分或全部文本，这可能人为压低其对这些文本的惊异度估计——尤其对贡献大训练梯度的高度意外词。当底层成本函数对人类主观概率是对数时，高惊异度区间的压缩会人为产生更陡的加工成本上升，即人为的超对数性。因此尽管这些例外值得注意并值得未来研究，本研究呈现的总体模式**最有利于对数可预测性效应**。

### 用补空估计的可预测性会改变结果吗？

本文结果来自执行下一词预测的统计语言模型。但当前实验"金标准"的词可预测性度量是补空任务（26）——从人类参与者收集给定语境下的预测续词（如 3, 6, 27, 46, 51–53）。补空估计由人产生，避免了统计估计与人类主观概率之间错配的潜在混淆。确实，使用统计而非补空可预测性估计曾被引用为对功能形式先前工作的批评（3，延伸讨论见 SI 1）。但也有观点认为补空任务测量的认知过程可能与实时语言理解的不同（27, 52），且补空估计作为人类加工难度估计器究竟更好（27, 51, 53）还是更差（54, 55）目前存在争论（另见 SI 1）。

在当前实验设置下彻底调查这一问题成本过高——需要对本研究所有大型自然文本逐词补空分布（GECO 数据集甚至包含一整本小说）。但 **Provo 数据集**在设计时做了完整补空规范化（6）。我们因此用 Provo 回答两个问题： 结果是否关键依赖于统计可预测性估计的使用？ 我们最好的统计语言模型（GPT-2）相对补空表现如何？

关于 (i)，Provo 用补空惊异度的估计绘于图 2。如图，估计如果说有什么的话，比用任何统计语言模型的**更超对数**，且 f(SURP) 模型对所有时长类型显著优于 PROB。尽管图 2 中估计视觉上超对数，补空的性能剖面与其他可预测性估计相似（图 3）：峰值性能来自对数（SURP^1）或略次对数（SURP^3/4）模型，超对数模型（SURP^4/3 与 SURP^2）都更差。因此补空下的结果仍**最一致于对数可预测性效应**。

关于 (ii)，GPT-2 惊异度在所有比较中数值上优于补空惊异度，首遍与 go-past 时长上显著（图 3）。这一结果表明：在此研究的训练语料规模、语言模型架构与补空规范数据集规模下，人工模型惊异度估计的优点（如区分低概率的程度，或捕捉补空分布可能代表性不足的变异性，见 SI 1）可能已经超过模型估计相对补空规范原则上可能有的任何缺点——至少对自然文本数据集而言（另见 54, 55）。

---

## 讨论

本研究中我们重访了语言理解中预测性加工的一个长期问题：**可预测性效应对增量理解难度度量的功能形式是什么？**我们在六个大规模阅读数据集上用五种统计语言模型（n-gram、PCFG、GPT-2、GPT-J、GPT-3）与自然语言数据非线性回归建模的新近进展（CDRNN，32, 33）评估。与该问题大多数先前工作不同（参较 13），我们的统计检验**完全基于样本外模型拟合**，把检验结果落实在效应的泛化性上。

结果支持词可预测性的**对数效应**（线性惊异度效应，1），优于线性（3）或超对数（13, 14）效应。非线性 CDRNN 模型**涌现地**发现与对数可预测性效应一致的估计，优于约束为线性或超对数效应的模型，且一般**不**优于约束为对数效应的模型。类似地，约束为对数效应的模型总体优于约束为线性、略次对数或超对数效应的模型。补充分析（SI 7）表明这一对数效应不是 CDRNN 模型的归纳偏置所致。而且，当我们重分析 Brothers and Kuperberg（3）的数据——支持线性而非对数效应的最强现存反证——我们发现（SI 1）GPT-2 可预测性估计反而有利于对数效应，且拟合其自定步速阅读数据的效果与原研究用的补空估计一样好。

我们的发现对当前关于可预测性效应认知过程的理解有如下含义：有利于"可预测性效应**主要反映概率推断代价**"（17）的观点，而不利于"主要反映预期性促进"（3）的观点。此外，我们的结果不支持加工需求对可预测性超对数、从而可能产生 UID 压力的假设（13, 14, 22）。

在此主张下，我们强调本文对"促进"一词的用法比领域内有时用的**更窄**："促进观"特指可预测性—成本关系呈**线性形式**、可预测性效应主要由高度可预测词驱动的理论，而不是"被语境预激活的词读得更快"这一更一般观念。我们的发现与后一意义上一致的"可预测词被促进"相容：惊异度低时，代价观也预测快速阅读（因为推断更新小）。

### 对语言理解理论的含义

心理语言学家中常见的一种立场是：预测在一个由增量组装越来越丰富的句子结构与意义表征的需求主导的理解过程中，起主要**促进性**（3）——甚至可能**可选的**（56）作用。这些假设的需求包括词汇检索（如 57）与句法整合（如 58），成功的预测或允许处理器提前卸下这些需求、从而更高效利用计算资源。当词可预测性趋近零时，处理器几乎得不到这种预期收益，收敛到"等着瞧"模式。这一观点预测 p = 0.001 与 p = 0.0001 的下一词概率在加工上差别不大：两种情形全部加工负担都落在词本身。**我们的结果挑战这一促进观，转而表明低概率区间内的微小绝对差异可造成加工成本的巨大变化。**

相反，我们的结果支持一种**信息论观点**（17, 18）：加工成本的一个主要驱动是对展开句子解释空间（可能包括句法分析、谓词逻辑及任何其他认知相关的句子表征形式）的概率推断。在此观点下，一个解释是该表征空间上的概率分布；由于观察词前后解释器状态之间 KL 散度的**对数形式**，绝对概率差异微小的词在它们要求的解释分布更新量上可以有巨大差异。我们的结果通过支持阅读潜伏期随这一对数散度（惊异度）线性增加而印证这一预测，从而支持代价观：**预测不只是理解的辅助，而是"理解"本身意味着什么的内在后果。**

概率推断的重要性从计算句法分析算法获得支持——它们的设计被"**寻找**（而非组装）句子正确分析"的问题主导（如 59–67）。计算实现的方法由此提示：句子解释中的局部歧义问题远超花园路径结构与依存歧义这些心理语言学处理主要关注的对象（如 68–78），而可能是成功理解的**主要障碍**（另见如 79–81）。因此发现概率推断也可能是人类语言理解系统的主要关注并不奇怪。

尽管如此，必须强调两点澄清。**第一**，我们的主张不与预激活（preactivation）概念本身相左，只与其对加工成本的**促进性解释**相左。多样实验证据支持可预测的语言单元在被遇到之前就表征于心智和脑中（82–87）。概率推断与这一证据完全相容，因为处理器分配概率质量的候选解释可能含有关于尚未观察材料的信息。本研究只是约束了这些表征影响增量加工需求的假设空间。**第二**，我们的主张与增量加工需求的其他**惊异度无关**决定因素的存在相容。换言之，我们的主张不蕴含对"惊异度是表征与加工需求之间唯一因果瓶颈"的强观点的承诺（参较 18）。实验已识别多样的惊异度无关影响：词汇启动（88, 89）、重复启动（90）、词频（91, 92）、依存局域性（93, 94）与花园路径结构（95）。所有这些影响能否与惊异度理论调和目前不明（近期尝试见 96, 97）。但本研究结果与此问题正交：我们不主张惊异度是加工难度的唯一决定因素，只主张它是**重要**的一个，且自然阅读中的可预测性效应不能还原为高度可预测词的单纯促进。因此，无论构造句子记忆表征还有什么别的约束，**概率推断机制都应在语言理解理论中占据显著位置**。

对我们所主张代价观的一个潜在挑战是得到充分复制的发现：**无效副中央凹预览**（把当前注视附近的词替换为其他词或随机字符）消除早期眼动测量（首注视时长与首遍时长）中的可预测性效应（如 98–100）。这一发现被解读为：至少在早期测量中，可预测性主要只影响词汇加工的最早阶段——当词身份的视觉线索在副中央凹分辨不清、必须由自上而下预测信号补充时（100）。这一解读难以与我们把可预测性效应主要解释为**高水平结构与语义推断**相调和。由于我们所有数据用的是有效预览，无法实证处理这一关切，但我们提出三点评论。**第一**，我们六个数据集中三个用**无预览**的自定步速设计（仍显示强可预测性效应），且上述实验研究同样发现无效预览下**晚期测量**（go-past 时长与 N400 波幅）的可预测性效应保留（99, 100）。因此可预测性效应在合理反映高水平推断加工的晚期测量中**一致呈现**。**第二**，我们在有效预览下于扫描路径与首遍等早期眼动测量中发现可预测性效应，可能反映**始于副中央凹预览、持续至注视之后**的推断加工（某些惊异度效应模型，如 1，假定推断被连续更新而非严格后词汇，与预览期间的推断一致）。无效预览会推迟这类加工的起点，可能把可预测性效应推出早期测量正常捕捉的时间窗（但保留在晚期测量中）。**第三**，操纵预览有效性的研究有一个解释性挑战：副中央凹提供了关于文本未来实现的**错误**信息。虽然参与者通常对预览有效性操纵无意识，无效预览仍可能向语言加工系统发送"预测异常频繁出错"的信号（而实际并非如此）。这可能导致策略性适应——加工系统更少依赖预测（或者信息论地说，生成更熵的预测）——从而衰减可预测性效应。这类实验常用的高补空（高度可预测）项目可能尤其易受这种衰减，因为它们诱发强预测而暂被副中央凹否证。当前关于预览有效性的证据因此可能与我们所主张的可预测性效应观相容，尽管上述讨论提供了大量后续研究的空间。

我们的结果还在既存信息论模型之间做出裁决：支持标准惊异度理论预测的**对数**效应（17, 18），不利于被假设产生 UID 压力的**超对数**效应（13, 14）。虽然某些模型估计中视觉上有超对数性（图 2 与 S12），超对数模型总体劣于对数或次对数模型（图 3）。我们的结果仍突显了基于阅读数据区分假设功能形式**细微差异**的挑战：尽管对数效应形状有统计显著优势，我们倾向于发现次对数—超对数谱系上**宽泛的近等价**，且精确峰值随语言模型与数据集变化（图 3）。由于 UID 不对超对数性应有多强做精确主张（因此与对数概率上任意衰减的幂指数相容），可能无法基于这类数据排除 UID 压力。我们的证据只是比对数**更一致于**对数而非超对数效应，同时对超对数性的强度设了一些约束（如惊异度平方可能太强）。

为什么我们的结果与近期使用部分重叠数据的研究（13, 14）不同？就 Meister et al.（13）：超对数性的最强证据来自**离线可接受度判断**；在线阅读测量的证据更模棱两可。在线与离线测量之间的关系目前理解甚少，我们把这一分歧留给未来研究。就 Hoover et al.（14）：他们的超对数性主张基于**只拟合 Natural Stories SPR 数据集**的模型的视觉估计（及由此导出的描述统计）。我们的结果实际上部分复现了他们：Natural Stories SPR 的估计倾向于视觉上超对数（尤其惊异度长右尾，见 Figure S13），且该数据集上略超对数模型（SURP^4/3）跨语言模型聚合优于对数模型。但这一结果**大体局限于 Natural Stories SPR**，不泛化到更广的阅读样本。此外近期一项跨语言可预测性效应研究（15）在**十个非英语语言**中获得强对数估计（毫无超对数迹象）。在缺乏理由认为 Natural Stories SPR 是该问题特别可靠证据源的情况下（反论见 SI 8），我们的结果表明 Hoover et al. 报告的模式可能不是一般阅读的特征。

### 对人类主观词概率统计建模的含义

我们的结果还区分了人类下一词预测的计算模型。**GPT-2(-small)** 的惊异度估计实质优于 n-gram、PCFG、GPT-J 与 GPT-3。GPT-2 因此似乎位于心理测量学性能的"**金发姑娘**"（Goldilocks）区间——介于一方面太受约束（n-gram 与 PCFG）与另一方面太强大（GPT-J 与 GPT-3）之间。这一结果挑战"语言模型的语言学—心理测量学性能相关将外推到尺寸、复杂度与训练数据量不断增长的模型"这一观念（如 25, 47, 101；另见 48）。相反，用语言模型预测估计人类阅读时间的任务可能类似 NLP 中显示"**逆缩放**"（inverse scaling）性质的任务——任务表现与模型尺寸**负**相关（102–104）。这一结果兼具方法学与科学含义。方法学上，**更大不总是更好**；心理语言学研究的语言模型选择可能需要考虑困惑度之外的维度。科学上，锁定最接近模仿人类加工模式的模型类，为洞见人类语言能力的学习与加工机制提供新机会（9, 105）——这一方向留给未来工作。

此外，我们的结果也涉及把补空规范视为估计人类下一词可预测性金标准方法的普遍认知。先前工作已提出理论关切：补空预测可能反映与实时语言理解不同的认知过程（27, 106）。相应地，一些近期研究发现补空估计在预测人类语言加工测量上**劣于**基于模型的估计（54, 55）。我们的结果与这些先前发现一致：作为人类阅读努力的估计器，GPT-2 的惊异度值平均达到或超过补空规范（基于 Provo 数据集）。虽然进一步刻画统计 vs. 补空可预测性估计各自优势的研究在特定情形仍是需要的，我们的结果表明：在语言加工研究中使用统计可预测性估计（尤其来自 GPT-2 这类增量 transformer 语言模型）**不应**被视为相对补空规范的设计弱点（延伸讨论见 SI 1）。

虽然这一 GPT-2 与补空的比较看似纯方法学，它实际上与我们关于词可预测性效应认知来源的核心理论问题**纠缠**。原因在于促进观与代价观对**低概率事件**赋予的不对称重要性——而补空任务（在现实样本量下）对低概率提供的估计质量很差。在促进观（线性可预测性）下，可预测性效应的主要驱动是高概率词。若此观正确，准确估计低概率的程度无关紧要，补空是首选估计器。在代价观（对数可预测性即惊异度）下，主要驱动是**低概率词**——低可预测性的微小绝对差异可对应惊异度的巨大差异。若此观正确，准确估计低概率的程度**必不可少**，补空不是首选估计器。因此代价观的一个后果是：准确估计低概率的细粒度差异（例如经由 GPT-2）应比准确估计高概率区间的人类主观概率（经由补空）更重要。**我们的结果支持这一立场。**

### 结论

总之，借助计算语言建模与时间序列分析的新近进展与多样的大规模自然阅读数据集，我们的结果支持词可预测性对加工难度的**对数效应**（1），因此支持**概率推断作为人类语言理解的核心成分**。

---

## 方法

### 数据

本研究考虑的数据集横跨三种模态：自定步速阅读、迷宫任务（Maze）与阅读眼动追踪。**自定步速阅读**任务中，参与者阅读词或字符被遮挡的文本，按按键从左到右逐词揭示。**迷宫任务**（107）中，像自定步速阅读一样按键逐词推进，但文本每个词位呈现真下一词与干扰词的**强迫选择**，参与者须选出正确续词。**阅读眼动追踪**任务中，文本呈现在屏幕上供参与者自然阅读，眼动仪记录其对文本词的注视序列。

自定步速与迷宫任务产生单一逐词因变量：**阅读时间**（反应时，RT）——刺激呈现（自定步速的词或迷宫的强迫选择）与按键决策之间的时间。自由阅读的眼动建模更困难，因为眼睛不以线性方式穿过文本词序列。眼动研究使用了多种从阅读记录导出的测量，各有不同的认知解释（综述见 108）。本研究考虑三种注视时长测量：

- **扫描路径时长**（scan path duration，如 109）：眼睛从左侧或右侧**进入**任一词区域到下一次进入不同词区域的时间，不论该注视是否为回退眼动的一部分。此定义对同一词区域的连续注视求和（我们不希望把同一词的三次连续注视当作三个独立事件）。在此定义（及不同于下述首遍/go-past）下，同一参与者对同一词例可有多条观测（词被重新注视时）。例如 ABC 以 A C B B C 顺序被注视，扫描路径记录含四个事件：A 的注视时长、C 首次注视时长、B 的注视时长之和、C 第二次注视时长。扫描路径时长按**时间**而非文本顺序编码整个词注视序列，含回退眼动的注视。回退与非回退扫描路径事件由二元指示变量区分（见 SI 10）。
- **首遍时长**（first pass duration，如 108）：眼睛**首次从左侧**进入词区域到进入不同词区域的时间。首遍时长序列排除所有回退眼动（重新注视与初遍跳读词的注视不建模）。
- **go-past 时长**（如 108）：眼睛首次从左侧进入词区域到进入**其右侧**不同词区域的时间（含中间所有回退注视）。与首遍一样排除回退眼动（除通过其对初遍被注视词的 go-past 的影响间接进入）。

扫描路径与首遍时长都是**早期测量**，限于单词注视时长（108），区别只在回退眼动计入（扫描路径）或舍弃（首遍）。go-past 是**晚期测量**，旨在捕捉越过当前"前沿"所涉及的全部加工（含回退）。

除 GECO 外的所有眼动数据集中，刺激"事件"是文本词区域的**任何注视**。因此进入目标词区域前的完整注视序列（回退与否）都用于预测该区域三种注视时长。注意这不同于首遍/go-past 时长的标准回归分析——后者通常舍弃完整注视序列、只考虑词的线性序列。能用完整扫描路径记录预测所有响应变量是下述反卷积回归方法的优点。

所有数据集按先前对 Dundee 与 Natural Stories SPR 的分析（109）划分为训练/验证/测试分割（约 50%/25%/25%），用参与者索引 p 与句子索引 s 的函数 i = (s + p) mod 4（公式 1）：i∈{0,1} 训练、i=2 验证、i=3 测试。模型只拟合训练集；验证集用于调参与早停（依 33）；测试集只用于模型间统计比较。依（109），为使反卷积有效，所有分割与过滤只施加于响应向量（被建模的阅读时间）；整个预测变量矩阵（词注视特征序列）在所有模型中保留。

预处理数据集见 https://osf.io/6wvqe/；预处理流水线复现见 https://github.com/coryshain/cdr。

**Brown SPR**（1）：35 名参与者阅读 Brown 美国英语语料短文（292–902 词），共 450 句、7,188 词、136,907 条响应。按 Natural Stories SPR 协议剔除 <100ms 或 >3,000ms 的 RT 及句边界词。

**Dundee ET**（111）：10 名参与者读 The Independent 报纸文章，共 2,388 句、51,501 词、408,439 次词区域注视。剔除大异常扫视（>20 词）后的注视、屏/行/句边界邻接词的注视及眨眼打断的注视。

**GECO ET**（36）：参与者阅读阿加莎·克里斯蒂《斯泰尔斯庄园奇案》。只用 14 名英语单语读者数据（19 名荷英双语者未用）。GECO 不提供完整扫描路径，只有首遍与 go-past 的提炼格式，故不分析扫描路径时长，并把每个被注视词按文本顺序作为刺激"事件"。分析部分共 5,300 句、56,440 词、374,179 个事件。

**Natural Stories SPR**（37）：178 名众包参与者对 10 篇自然叙事/非虚构文本的自定步速阅读（文本经修改以**过采样罕见词与句法结构**而不损自然度），共 485 句、10,256 词、1,013,377 条响应。剔除 <100ms 或 >3,000ms 的 RT、句边界邻接词、理解题 <5/8 的参与者、有效 RT 少于 100 条的参与者。

**Natural Stories Maze**（38）：95 名众包参与者对相同材料的迷宫任务反应（用 A-Maze 技术为长自然文本生成高质量强迫选择备选，112），共 97,527 条响应。剔除 <100ms 或 >5,000ms 的 RT、句边界邻接词、错误反应（选错续词）；准确率低于 80% 的不专注被试剔除。

**Provo ET**（39）：84 名参与者阅读 55 篇短文（39–62 词），共 134 句、2,745 词、213,224 次注视。按 Dundee 协议过滤。Provo 在设计时做过**完整补空规范**。

### 惊异度估计

我们从三族语言模型获得惊异度估计。**第一**，n-gram 模型：对固定长度前缀计数插值的简单计数方法。5-gram，KenLM（116）默认超参，Kneser–Essen–Ney 平滑（115），WikiText-103 训练（114）。**第二**，PCFG 增量句法分析器（41）：在句法结构假设而非词序列条件下预测下一词；训练于 Penn Treebank（118）的广义范畴语法重标注（117）。近期工作表明增量生成式句法分析器作为语言模型总体很差，但作为句子加工测量模型意外地好（48）。**第三**，大自回归 transformer 语言模型（42）：GPT-2(-small)（1.5B 参数，43，HuggingFace 实现）、GPT-J（6B，44）与 GPT-3（175B 专有，45；本研究用 GPT-3-davici-002）。GPT-2/GPT-J 计算前文本经 Moses 分词器与标点规范化预处理；GPT-3 无预处理。transformer 的子词预测按链式法则对词内 token 求和得到词级惊异度。文本尽量整篇输入（PCFG 除外，需分句）；超长文本用滑动窗口保证每次预测至少 200 词上下文。

模型还含 SI 10 描述的控制预测变量；详细模型公式见 SI 11。

### 分析

**连续时间反卷积回归**。所有分析用 CDRNN（32, 33；形式定义见 SI 12）。简言之，CDRNN 用深度神经网络生成的**连续时间滤波器**卷积实验中预测变量（词特征）的近期历史，以参数化某时刻响应（如扫描路径时长）的分布。CDRNN 由此隐式估计连续时间**脉冲响应函数**（IRF）——一个脉冲（一个词）在某延迟上对响应（理解难度）的效应。IRF 的性质可用扰动分析（121）与 Monte Carlo dropout（122）查询，使黑箱深度神经网络可解释。与标准时间序列回归（线性混合模型 LME 123、GAM 34）不同，CDRNN 同时放松 IRF 为离散时间、线性与平稳（时间不变）的假设，且在分布回归框架（124）中捕捉刺激驱动效应对因变量分布**所有**参数的影响而非仅期望值。关键的是，CDRNN 可对特定预测变量**强制线性**，通过比较放松与强制线性的模型拟合实现非线性的统计评估。完整描述见（33），实现细节见 SI 13，复现代码见 https://github.com/coryshain/cdr。SI 14 表明更常用的 GAM 得到与 CDRNN 相似的结果。

**响应分布**。阅读时间分布严重右偏（如 8），故假设 **exGaussian**（指数高斯）响应分布（5, 125 证明其对人类句子阅读的强分布拟合）。exGaussian 有三个参数：位置 μ、尺度 σ、偏度 τ；均值 = μ + τ（公式 2）。惊异度对 μ 或 τ 的线性影响都将产生对均值的线性影响。SI 15 表明 exGaussian 假设显著改善拟合且正态假设下主要结果仍然成立。

**基线模型**。主 CDRNN 模型对惊异度完全非线性（f(SURP)），对照系列：**∅ 基线**（不含任何可预测性效应）；**PROB**（对概率线性）；**SURP^1/2 … SURP^2**（对惊异度各幂次线性，构成从次对数经对数到超对数的谱系）。

**统计程序**。检验依赖**样本外模型比较**：实例化零假设与备择假设的模型在训练集上训练，其在未见数据（测试集）上的条件似然做统计比较（109）。所有结果基于 **10 模型集成**以降低随机初始化与优化的变异。依（33），集成间用**分层配对置换检验**比较样本外条件似然。完整协议见 SI 13。

## 致谢

C.S. 受 MIT Simons Center for the Social Brain 博士后基金（Simons 基金会）资助；C.M. 受 Google PhD Fellowship 资助；T.P. 受 Meta PhD Fellowship 资助；R.L. 受 NSF 基金 #BCS-2121074 资助。观点属作者本人。并感谢 Jacob Hoover、Morgan Sonderegger、Steve Piantadosi、Tim O'Donnell、Adrian Staub 与一位匿名审稿人的宝贵讨论与评论。

---

## 参考文献（英文照录）

[1] NJ Smith, R Levy, The effect of word predictability on reading time is logarithmic. Cognition 128, 302–319 (2013).
[2] C Shain, A large-scale study of the effects of word frequency and predictability in naturalistic reading. NAACL HLT (1), 4086–4094 (2019).
[3] T Brothers, GR Kuperberg, Word predictability effects are linear, not logarithmic: Implications for probabilistic models of sentence comprehension. J. Mem. Lang. 116, 104174 (2021).
[4] SL Frank, R Bod, Insensitivity of the human sentence-processing system to hierarchical structure. Psychol. Sci. (2011).
[5] A Staub, The effect of lexical predictability on distributions of eye fixation durations. Psychon. Bull. Rev. 18, 371–376 (2011).
[6] SG Luke, K Christianson, Limits on lexical prediction during reading. Cogn. Psychol. 88, 22–60 (2016).
[7] M Kutas, SA Hillyard, Brain potentials during reading reflect word expectancy and semantic association. Nature 307, 161–163 (1984).
[8] SL Frank, LJ Otten, G Galli, G Vigliocco, The ERP response to the amount of information conveyed by words in sentences. Brain Lang. 140, 1–11 (2015).
[9] M Heilbron, K Armeni, JM Schoffelen, P Hagoort, FP de Lange, A hierarchy of linguistic predictions during natural language comprehension. Proc. Natl. Acad. Sci. 119, e2201968119 (2022).
[10] RM Willems, SL Frank, AD Nijhof, P Hagoort, A den Bosch, Prediction during natural language comprehension. Cereb. Cortex 26, 2506–2516 (2015).
[11] JM Henderson, W Choi, MW Lowder, F Ferreira, Language structure in the brain: A fixation-related fMRI study of syntactic surprisal in reading. Neuroimage 132, 293–300 (2016).
[12] C Shain, I Blank, M van Schijndel, W Schuler, E Fedorenko, fMRI reveals language-specific predictive coding during naturalistic sentence comprehension. Neuropsychologia 138, 107307 (2020).
[13] C Meister, et al., Revisiting the Uniform Information Density Hypothesis. EMNLP, 963–980 (2021).
[14] JL Hoover, M Sonderegger, ST Piantadosi, TJ O'Donnell, The Plausibility of Sampling as an Algorithmic Theory of Sentence Processing. Open Mind 7, 350–391 (2023).
[15] EG Wilcox, T Pimentel, C Meister, R Cotterell, RP Levy, Testing the Predictions of Surprisal Theory in 11 Languages. arXiv:2307 (2023).
[16] GR Kuperberg, TF Jaeger, What do we mean by prediction in language comprehension? Lang. Cogn. Neurosci. 31, 32–59 (2016).
[17] J Hale, A Probabilistic Earley Parser as a Psycholinguistic Model. NAACL, 159–166 (2001).
[18] R Levy, Expectation-based syntactic comprehension. Cognition 106, 1126–1177 (2008).
[19] R Levy, Memory and surprisal in human sentence comprehension. Sentence Processing, 78–114 (2013).
[20] NE Rasmussen, W Schuler, Left-Corner Parsing With Distributed Associative Memory Produces Surprisal and Locality Effects. Cogn. Sci. 42, 1009–1042 (2018).
[21] A Fenk, G Fenk, Konstanz im Kurzzeitgedächtnis – Konstanz im sprachlichen Informationsfluß? Z. Exp. Angewandte Psychol. 27, 400–414 (1980).
[22] R Levy, TF Jaeger, Speakers optimize information density through syntactic reduction. NIPS 19 (2007).
[23] R Levy, Communicative Efficiency, Uniform Information Density, and the Rational Speech Act Theory. CogSci (2018).
[24] NJ Smith, R Levy, Optimal processing times in reading. CogSci 30 (2008).
[25] EG Wilcox, J Gauthier, J Hu, P Qian, R Levy, On the Predictive Power of Neural Language Models for Human Real-Time Comprehension Behavior. CogSci, 1707–1713 (2020).
[26] WL Taylor, Cloze procedure: A new tool for measuring readability. Journalism Bull. 30, 415–433 (1953).
[27] NJ Smith, R Levy, Cloze but no cigar: The complex relationship between cloze, corpus, and subjective probabilities in language processing. CogSci 33 (2011).
[28] U Hasson, J Chen, CJ Honey, Hierarchical process memory: memory as an integral component of information processing. Trends Cogn. Sci. 19, 304–313 (2015).
[29] KL Campbell, LK Tyler, Language-related domain-specific and domain-general systems in the human brain. Curr. Opin. Behav. Sci. 21, 132–137 (2018).
[30] U Hasson, G Egidi, M Marelli, RM Willems, Grounding the neurobiology of language in first principles. Cognition 180, 135–157 (2018).
[31] LS Hamilton, AG Huth, The revolution will not be controlled: natural stimuli in speech neuroscience. Lang. Cogn. Neurosci. 35, 573–582 (2020).
[32] C Shain, CDRNN: Discovering Complex Dynamics in Human Language Processing. ACL-IJCNLP (1), 3718–3734 (2021).
[33] C Shain, W Schuler, A Deep Learning Approach to Analyzing Continuous-Time Systems. arXiv:2209.12128 (2022).
[34] SN Wood, Generalized Additive Models: An Introduction with R. Chapman and Hall/CRC (2006).
[35] A Kennedy, J Pynte, Parafoveal-on-foveal effects in normal reading. Vis. Res. 45, 153–168 (2005).
[36] U Cop, N Dirix, D Drieghe, W Duyck, Presenting GECO: An eyetracking corpus of monolingual and bilingual sentence reading. Behav. Res. Methods 49, 602–615 (2017).
[37] R Futrell, et al., The Natural Stories corpus. Lang. Resour. Eval. 1–15 (2020).
[38] V Boyce, RP Levy, A-maze of Natural Stories: Comprehension and surprisal in the Maze task. Glossa Psycholinguist. 2 (2023).
[39] SG Luke, K Christianson, The Provo Corpus: A large eye-tracking corpus with predictability norms. Behav. Res. Methods 50, 826–833 (2018).
[40] K Heafield, I Pouzyrevsky, JH Clark, P Koehn, Scalable modified Kneser-Ney language model estimation. ACL, 690–696 (2013).
[41] M van Schijndel, A Exley, W Schuler, A model of language processing as hierarchic sequential prediction. Top. Cogn. Sci. 5, 522–540 (2013).
[42] A Vaswani, et al., Attention is all you need. NIPS, 5998–6008 (2017).
[43] A Radford, et al., Language models are unsupervised multitask learners. OpenAI Blog 1, 9 (2019).
[44] B Wang, A Komatsuzaki, GPT-J-6B: A 6 Billion Parameter Autoregressive Language Model (2021).
[45] TB Brown, et al., Language models are few-shot learners. NeurIPS 33 (2020).
[46] SF Ehrlich, K Rayner, Contextual effects on word perception and eye movements during reading. J. Verbal Learn. Verbal Behav. 20, 641–655 (1981).
[47] A Goodkind, K Bicknell, Predictive power of word surprisal for reading times is a linear function of language model quality. CMCL, 10–18 (2018).
[48] BD Oh, C Clark, W Schuler, Comparison of Structural Parsers and Neural Language Models as Surprisal Estimators. Front. Artif. Intell. 5 (2022).
[49] Y Benjamini, D Yekutieli, The control of the false discovery rate in multiple testing under dependency. Ann. Stat. 29, 1165–1188 (2001).
[50] JM Szewczyk, KD Federmeier, Context-based facilitation of semantic access follows both logarithmic and linear functions of stimulus probability. J. Mem. Lang. 123, 104311 (2022).
[51] S Frisson, K Rayner, MJ Pickering, Effects of contextual predictability and transitional probability on eye movements during reading. JEP:LMC 31, 862 (2005).
[52] A Staub, M Grant, L Astheimer, A Cohen, The influence of cloze probability and item constraint on cloze task response time. J. Mem. Lang. 82, 1–17 (2015).
[53] A Lopukhina, K Lopukhin, A Laurinavichyute, Morphosyntactic but not lexical corpus-based probabilities can substitute for cloze probabilities in reading experiments. PLoS One 16, e0246133 (2021).
[54] MJ Hofmann, S Remus, C Biemann, R Radach, L Kuchinke, Language models explain word reading times better than empirical predictability. Front. Artif. Intell. 4 (2021).
[55] JA Michaelov, S Coulson, BK Bergen, So Cloze yet so Far: N400 amplitude is better predicted by distributional information than human predictability judgements. IEEE Trans. Cogn. Dev. Syst. (2022).
[56] F Huettig, N Mani, Is prediction necessary to understand language? Probably not. Lang. Cogn. Neurosci. 31, 19–31 (2016).
[57] M Coltheart, K Rastle, C Perry, R Langdon, J Ziegler, DRC: a dual route cascaded model of visual word recognition and reading aloud. Psychol. Rev. 108, 204 (2001).
[58] E Gibson, The Dependency Locality Theory: A distance-based theory of linguistic complexity. Image, Language, Brain, 95–106 (2000).
[59] S Aït-Mokhtar, JP Chanod, C Roux, Robustness beyond shallowness: incremental deep parsing. Nat. Lang. Eng. 8, 121–144 (2002).
[60] J Nivre, Algorithms for deterministic incremental dependency parsing. Comput. Linguist. 34, 513–553 (2008).
[61] B Roark, A Bachrach, C Cardenas, C Pallier, Deriving lexical and syntactic expectation-based measures for psycholinguistic modeling via incremental top-down parsing. EMNLP, 324–333 (2009).
[62] M Purver, A Eshghi, J Hough, Incremental semantic construction in a dialogue system. IWCS (2011).
[63] L Schwartz, C Callison-Burch, W Schuler, STI Wu, Incremental Syntactic Language Models for Phrase-based Translation. ACL-HLT, 620–631 (2011).
[64] K Zhao, L Huang, Type-Driven Incremental Semantic Parsing with Polymorphism. NAACL HLT, 1416–1421 (2015).
[65] J Buys, P Blunsom, Robust Incremental Neural Semantic Graph Parsing. ACL (1), 1215–1226 (2017).
[66] M Stanojević, M Steedman, Max-margin incremental CCG parsing. ACL, 4111–4122 (2020).
[67] N Kitaev, T Lu, D Klein, Learned Incremental Representations for Parsing. ACL (1), 3086–3095 (2022).
[68] L Frazier, JD Fodor, The sausage machine: a new two-stage parsing model. Cognition 6, 291–325 (1978).
[69] BL Pritchett, Garden path phenomena and the grammatical basis of language processing. Language, 539–576 (1988).
[70] F Ferreira, JM Henderson, Recovery from misanalyses of garden-path sentences. J. Mem. Lang. 30, 725–745 (1991).
[71] GTM Altmann, A Garnham, Y Dennis, Avoiding the garden path: Eye movements in context. J. Mem. Lang. 31, 685–712 (1992).
[72] M Spivey-Knowlton, J Sedivy, Resolving Attachment Ambiguities with Multiple Constraints. Cognition, 227–267 (1995).
[73] GS Waters, D Caplan, Processing resource capacity and the comprehension of garden path sentences. Mem. Cogn. 24, 342–355 (1996).
[74] MJ Traxler, MJ Pickering, C Clifton Jr, Adjunct attachment is not a form of lexical ambiguity resolution. J. Mem. Lang. 39, 558–592 (1998).
[75] JA Van Dyke, RL Lewis, Distinguishing effects of structure and decay on attachment and repair. J. Mem. Lang. 49, 285–316 (2003).
[76] JE Arnold, T Wasow, A Asudeh, P Alrenga, Avoiding attachment ambiguities: The role of constituent ordering. J. Mem. Lang. 51, 55–70 (2004).
[77] TJ Slattery, P Sturt, K Christianson, M Yoshida, F Ferreira, Lingering misinterpretations of garden path sentences arise from competing syntactic representations. J. Mem. Lang. 69, 104–120 (2013).
[78] BR Payne, et al., Aging and individual differences in binding during sentence understanding. Cognition 130, 157–173 (2014).
[79] JL McClelland, M St. John, R Taraban, Sentence comprehension: A parallel distributed processing approach. Lang. Cogn. Process. 4, SI287–SI335 (1989).
[80] GTM Altmann, Ambiguity in sentence processing. Trends Cogn. Sci. 2, 146–152 (1998).
[81] T Wasow, A Perfors, D Beaver, The puzzle of ambiguity. Morphol. Web Grammar, 265–282 (2005).
[82] MK Tanenhaus, MJ Spivey-Knowlton, KM Eberhard, JCE Sedivy, Integration of visual and linguistic information in spoken language comprehension. Science 268, 1632–1634 (1995).
[83] GTM Altmann, Y Kamide, Incremental interpretation at verbs: Restricting the domain of subsequent reference. Cognition 73, 247–264 (1999).
[84] NYY Wicha, EM Moreno, M Kutas, Anticipating words and their gender. J. Cogn. Neurosci. 16, 1272–1288 (2004).
[85] MJ Pickering, C Gambi, Predicting while comprehending language: A theory and review. Psychol. Bull. 144, 1002 (2018).
[86] A Goldstein, et al., Shared computational principles for language processing in humans and deep language models. Nat. Neurosci. 25, 369–380 (2022).
[87] T Pimentel, C Meister, EG Wilcox, R Levy, R Cotterell, On the Effect of Anticipation on Reading Times. arXiv:2211.14301 (2022).
[88] R Metusalem, et al., Generalized event knowledge activation during online sentence comprehension. J. Mem. Lang. 66, 545–567 (2012).
[89] A Ito, M Corley, MJ Pickering, AE Martin, MS Nieuwland, Predicting form and meaning: Evidence from brain potentials. J. Mem. Lang. 86, 157–171 (2016).
[90] WY Chow, et al., Additive effects of repetition and predictability during comprehension. PLoS One 9, e99199 (2014).
[91] A Goodkind, K Bicknell, Local word statistics affect reading times independently of surprisal. arXiv:2103.04469 (2021).
[92] C Shain, Word Frequency and Predictability Dissociate in Naturalistic Reading. PsyArXiv (2023).
[93] R Levy, E Fedorenko, E Gibson, The syntactic complexity of Russian relative clauses. J. Mem. Lang. 69, 461–495 (2013).
[94] C Shain, IA Blank, E Fedorenko, E Gibson, W Schuler, Robust effects of working memory demand during naturalistic language comprehension. J. Neurosci. (2022).
[95] M Van Schijndel, T Linzen, Single-stage prediction models do not explain the magnitude of syntactic disambiguation difficulty. Cogn. Sci. 45, e12988 (2021).
[96] R Futrell, E Gibson, RP Levy, Lossy-context surprisal: An information-theoretic model of memory effects in sentence processing. Cogn. Sci. 44, e12814 (2021).
[97] M Hahn, R Futrell, R Levy, E Gibson, A resource-rational model of human processing of recursive linguistic structure. Proc. Natl. Acad. Sci. 119, e2122602119 (2022).
[98] SG Luke, Influences on and consequences of parafoveal preview in reading. Atten. Percept. Psychophys. 80, 1675–1682 (2018).
[99] A Staub, K Goddard, The role of preview validity in predictability and frequency effects on eye movements in reading. JEP:LMC 45, 110 (2019).
[100] J Burnsky, F Kretzschmar, E Mayer, A Staub, The influence of predictability, visual contrast, and preview validity on eye movements and N400 amplitude. Lang. Cogn. Neurosci. 38, 821–842 (2023).
[101] Y Hao, S Mendelsohn, R Sterneck, R Martinez, R Frank, Probabilistic Predictions of People Perusing. CMCL Workshop, 75–86 (2020).
[102] I McKenzie, et al., The Inverse Scaling Prize (2022).
[103] I McKenzie, et al., Inverse Scaling Prize: First Round Winners (2022).
[104] I McKenzie, et al., Inverse Scaling Prize: Second Round Winners (2023).
[105] M Schrimpf, et al., Integrative Benchmarking to Advance Neurally Mechanistic Models of Human Intelligence. Neuron (2020).
[106] A Staub, The effect of lexical predictability on eye movements in reading: Critical review and theoretical interpretation. Lang. Linguist. Compass 9, 311–327 (2015).
[107] SE Freedman, KI Forster, The psychological status of overgenerated sentences. Cognition 19, 101–131 (1985).
[108] K Rayner, Eye Movements in Reading and Information Processing: 20 Years of Research. Psychol. Bull. 124, 372–422 (1998).
[109] C Shain, W Schuler, Continuous-Time Deconvolutional Regression for Psycholinguistic Modeling. Cognition 215, 104735 (2021).
[110] H Kučera, WN Francis, Computational analysis of present-day American English. Brown University Press (1967).
[111] A Kennedy, J Pynte, R Hill, The Dundee corpus. Proc. 12th European Conference on Eye Movement (2003).
[112] V Boyce, R Futrell, RP Levy, Maze Made Easy: Better and easier measurement of incremental processing difficulty. J. Mem. Lang. 111, 104082 (2020).
[113] M van Schijndel, B Murphy, W Schuler, Evidence of syntactic working memory usage in MEG data. CMCL (2015).
[114] S Merity, C Xiong, J Bradbury, R Socher, Pointer Sentinel Mixture Models. ICLR (2017).
[115] H Ney, U Essen, R Kneser, On structuring probabilistic dependences in stochastic language modelling. Comput. Speech Lang. 8, 1–38 (1994).
[116] K Heafield, KenLM: Faster and Smaller Language Model Queries. WMT, 187–197 (2011).
[117] L Nguyen, M van Schijndel, W Schuler, Accurate Unbounded Dependency Recovery using Generalized Categorial Grammars. COLING (2012).
[118] MP Marcus, B Santorini, MA Marcinkiewicz, Building a large annotated corpus of English: the Penn Treebank. Comput. Linguist. 19, 313–330 (1993).
[119] M Schrimpf, et al., The neural architecture of language: Integrative modeling converges on predictive processing. Proc. Natl. Acad. Sci. 118, e2105646118 (2021).
[120] T Wolf, et al., Transformers: State-of-the-Art Natural Language Processing. EMNLP: System Demonstrations, 38–45 (2020).
[121] MT Ribeiro, S Singh, C Guestrin, "Why should I trust you?" Explaining the predictions of any classifier. KDD, 1135–1144 (2016).
[122] Y Gal, Z Ghahramani, Dropout as a Bayesian approximation. ICML, 1050–1059 (2016).
[123] D Bates, M Mächler, B Bolker, S Walker, Fitting linear mixed-effects models using lme4. J. Stat. Softw. 67, 1–48 (2015).
[124] PC Bürkner, Advanced Bayesian Multilevel Modeling with the R Package brms. R J. 10 (2018).
[125] A Staub, SJ White, D Drieghe, EC Hollway, K Rayner, Distributional effects of word frequency on eye fixation durations. JEP:HPP 36, 1280 (2010).
[126] K Rayner, A Pollatsek, D Drieghe, TJ Slattery, ED Reichle, Tracking the mind during reading via eye movements. JEP:Gen 136, 520–529 (2007).
[127] D Drieghe, Parafoveal-on-foveal effects on eye movements in reading. Oxford Handbook of Eye Movements (2011).
[128] B Angele, et al., Do successor effects in reading reflect lexical parafoveal processing? J. Mem. Lang. 79, 76–96 (2015).
[129] T Brothers, LJ Hoversten, MJ Traxler, Looking back on reading ahead: No evidence for lexical parafoveal-on-foveal effects. J. Mem. Lang. 96, 9–22 (2017).
[130] S Frade, A Santi, A Raposo, Filling the gap: Cloze probability and sentence constraint norms for 807 European Portuguese sentences. Behav. Res. Methods 1–10 (2023).
[131] DA Balota, et al., The English lexicon project. Behav. Res. Methods 39, 445–459 (2007).
[132] D Graff, J Kong, K Chen, K Maeda, English Gigaword Third Edition LDC2007T07 (2007).
[133] A Gokaslan, V Cohen, OpenWebText Corpus.
[134] HH Clark, The language-as-fixed-effect fallacy. J. Verbal Learn. Verbal Behav. 12, 335–359 (1973).
[135] U Hasson, CJ Honey, Future trends in Neuroimaging: Neural processes as expressed within real-life contexts. NeuroImage 62, 1272–1278 (2012).
[136] DJ Barr, R Levy, C Scheepers, HJ Tily, Random effects structure for confirmatory hypothesis testing: Keep it maximal. J. Mem. Lang. 68, 255–278 (2013).
[137] S Jain, VA Vo, L Wehbe, AG Huth, Computational language modeling and the promise of in silico experimentation. Neurobiol. Lang. 1–65 (2023).
[138] E Diachek, I Blank, M Siegelman, E Fedorenko, The domain-general multiple demand (MD) network does not support core aspects of language comprehension. J. Neurosci. 40, 4536–4550 (2020).
[139] DG Mook, In defense of external invalidity. Am. Psychol. 38, 379 (1983).
[140] PA Carpenter, MA Just, What your eyes do while your mind is reading. Eye Movements in Reading, 275–307 (1983).
[141] M Brysbaert, F Vitu, Word skipping: Implications for theories of eye movement control in reading. Eye Guidance in Reading and Scene Perception, 125–147 (1998).
[142] K Rayner, TJ Slattery, D Drieghe, SP Liversedge, Eye movements and word skipping during reading. JEP:HPP 37, 514 (2011).
[143] Y Duan, K Bicknell, A rational model of word skipping in reading. Top. Cogn. Sci. 12, 387–401 (2020).
[144] G Fitzsimmons, D Drieghe, How fast can predictability influence word skipping during reading? JEP:LMC 39, 1054 (2013).
[145] K Rayner, GW McConkie, What guides a reader's eye movements? Vis. Res. 16, 829–837 (1976).
[146] A Veldre, ED Reichle, R Wong, S Andrews, The effect of contextual plausibility on word skipping during reading. Cognition 197, 104184 (2020).
[147] ER Schotter, B Angele, K Rayner, Parafoveal processing in reading. Atten. Percept. Psychophys. 74, 5–35 (2012).
[148] GW McConkie, K Rayner, The span of the effective stimulus during a fixation in reading. Percept. Psychophys. 17, 578–586 (1975).
[149] RK Morris, K Rayner, A Pollatsek, Eye movement guidance in reading: the role of parafoveal letter and space information. JEP:HPP 16, 268 (1990).
[150] HE Blanchard, A Pollatsek, K Rayner, The acquisition of parafoveal word information in reading. Percept. Psychophys. 46, 85–94 (1989).
[151] M van Schijndel, W Schuler, Addressing surprisal deficiencies in reading time models. CL4LC, 32–37 (2016).
[152] R Kliegl, A Nuthmann, R Engbert, Tracking the mind during reading. JEP:Gen 135, 12 (2006).
[153] M van Schijndel, T Linzen, Can Entropy Explain Successor Surprisal Effects in Reading? SCiL, 1–7 (2019).
[154] JJS Barton, HM Hanif, L Eklinder Björnström, C Hills, The word-length effect in reading: A review. Cogn. Neuropsychol. 31, 378–412 (2014).
[155] M Brysbaert, et al., The word frequency effect. Exp. Psychol. (2011).
[156] A Staub, Do effects of visual contrast and font difficulty on readers' eye movements interact with effects of word frequency or predictability? JEP:HPP 46, 1235 (2020).
[157] I Tenney, D Das, E Pavlick, BERT rediscovers the classical NLP pipeline. ACL (2019).
[158] J Hewitt, CD Manning, A structural probe for finding syntax in word representations. NAACL HLT, 4129–4138 (2019).
[159] J Brennan, EP Stabler, SE Van Wagenen, WM Luh, JT Hale, Abstract linguistic structure correlates with temporal activity during naturalistic comprehension. Brain Lang. 157, 81–94 (2016).
[160] T Hastie, R Tibshirani, Generalized additive models. Stat. Sci. 1, 297–310 (1986).
[161] RA Rigby, DM Stasinopoulos, Generalized additive models for location, scale and shape. Appl. Stat. 54, 507–554 (2005).
[162] DC Mitchell, An evaluation of subject-paced reading tasks and other methods. New Methods in Reading Comprehension Research, 69–89 (1984).
[163] M Breen, Empirical investigations of the role of implicit prosody in sentence processing. Lang. Linguist. Compass 8, 37–50 (2014).
[164] MJ Nelson, et al., Neurophysiological dynamics of phrase-structure building during sentence processing. Proc. Natl. Acad. Sci. 114, E3669–E3678 (2017).
[165] D Hendrycks, K Gimpel, Gaussian error linear units (GELUs). arXiv:1606.08415 (2016).
[166] N Srivastava, G Hinton, A Krizhevsky, I Sutskever, R Salakhutdinov, Dropout: A simple way to prevent neural networks from overfitting. JMLR 15, 1929–1958 (2014).
[167] AM Winkler, GR Ridgway, MA Webster, SM Smith, TE Nichols, Permutation inference for the general linear model. Neuroimage 92, 381–397 (2014).

---

# 补充信息（SI 附录）

> **译注**：SI 1 与 SI 2 为实质性科学再分析，**全译**；SI 3–15 为图表、公式与实现细节，**结构化要点翻译**——各节核心内容与结论完整保留，逐句与逐表核对请回看原文。

## SI 1　重访 Brothers & Kuperberg (2021) 的线性可预测性效应

对线性（而非我们主张的对数）可预测性效应的最强现存实证支持来自 Brothers and Kuperberg（3），他们报告了三个独立实验的显著证据汇聚。其研究实施严谨，两个关键设计特征区别于该问题的大多数其他工作（包括我们，亦包括 1, 13, 14, 25）： 用构造刺激句关键区域中**规范化过的可预测性操纵**（实验/控制研究），而非对不受控文本的逐词响应建模（自然文本/语料/观察/相关研究，如我们）； 用关键区域的**大样本（n≈90）补空**可预测性估计，而非基于模型的估计。这两个设计特征自然相伴：自由文本的逐词补空规范化是庞大且少有人尝试的工程（但见 6）。因此除非异常大的资源投入，补空规范化对自然研究实际上不可行，对实验研究可行——后者需规范的关键区域数量相对少。

援引（126–129），Brothers and Kuperberg 主张这些设计特征是相对自然文本+模型估计研究（包括我们）的优势，并特别强调：自然研究尤其易受**相关—因果**问题影响——不受控文本在长度、频率、可预测性、句法复杂度、语义属性等语言特征上广泛共变，底层原因仍理解甚少；自然研究定义上缺乏对这些混淆的实验控制，而统计上控制所有似乎合理的混淆在系统复杂性下困难（甚至不可能）；且已实现的统计模型对相关控制变量集及控制变量—响应关系做大量假设，这些假设可能缺乏强的理论或经验支持。这些关切被认为使相关研究的因果推断本质上不如实验研究可靠。重要的是，跨三个实验（自定步速阅读、图片命名、以及可预测性效应控制研究的元分析），他们发现了线性而非对数形式。那么我们（及其他人）发现的对数效应是否只是自然阅读不受控混淆的人为产物？

我们通过重分析其两个关键实验（自定步速阅读与图片命名）的数据来处理这一关切。简言之： **我们证明其实验数据比原研究给人的印象更模棱两可**——用 GPT-2（我们研究中心理测量学表现最好的语言模型）建模时支持对数（而非线性）效应； 我们论证其对设计的辩护有所选择：全面考虑实验 vs. 自然研究、补空 vs. 模型估计各自的相对优缺点，得到的是更两可的图景，没有一种设计无歧义地更可靠。

### 1.1 背景

Brothers and Kuperberg 构造 648 个刺激句（9–16 词，平均 13 词），对 216 个关键词各呈现低补空（更不可预测）、中补空、高补空（更可预测）语境。关键词后总跟至少两个词。示例（关键词加粗）：

- 高补空：Her vision is terrible and she has to wear **glasses** in class.
- 中补空：She looks very different when she has to wear **glasses** in class.
- 低补空：Her mother was adamant that she has to wear **glasses** in class.

刺激经构造读来自然，同时仔细匹配关键词条长度与左右语境。各实验参与者对每个目标词至多见一个条件。关键词补空概率来自约每语境 90 条续写的众包补空任务，估计分辨率约 p = 1/90 ≈ 0.01。刺激用于：众包**自定步速阅读**实验（实验 1，n = 216），因变量为从关键词起 3 词关键区域的**求和阅读时间**（含后两词以捕捉溢出）；其中 84 个名词关键词子集（36 名被试）用于**跨通道图片命名**实验（实验 2）——听句子前缀（到关键词前）录音，250ms 延迟后命名关键词图片（因变量为命名反应时）。命名实验比 SPR 更不同于逐词阅读的正常条件：离线、外显任务，可能调用与增量语言理解不同的认知过程（有意识反思、视觉客体识别、发音）。两实验均用 GAM（34）推断功能形式、用 LME（123）检验先验假设（线性 vs. 对数）。他们还做了 8 个实验（5 项先前研究）的**元分析**（研究 3），从条件级效应量推断功能形式。数据公开于 https://osf.io/b9kns/。

其发现跨实验汇聚支持线性优于对数：SPR 与命名实验中，可预测性—反应时关系的 GAM 平滑样条在补空概率上近似线性、在补空惊异度上**次对数**（我们的分析复现了这一点，见 Figure S5A 顶行）；LME 中补空线性表示优于对数表示（我们亦复现，见 Table S1）。元分析中，高/中/低补空条件的相对效应量更一致于线性。

### 1.2 方法

我们用其公开数据重访 SPR 与命名实验（元分析仅有聚合度量、无项目级数据，搁置）。聚焦 SPR（更接近增量理解），命名数据为完整性纳入。遵循原研究用 mgcv 的 GAM 与 lme4 的 LME——选这些而非主研究的 CDRNN，既为可比性，也因公开数据缺词级时间信息、无法做连续时间反卷积。

我们以两个关键方式超越原研究。**第一**，GAM 额外在**其他可预测性模型**下估计效应（不只补空）： 原研究用作控制的**三元组**估计； 对其刺激应用我们主研究程序算出的 **GPT-2** 估计； **GPT-2-区域**可预测性——GPT-2 对 3 词关键区域整体的联合概率（惊异度之和）。第三个变体出于对关键区域响应可能不只由关键词惊异度驱动、也受区域内其余词惊异度驱动的关切。区域级度量只适用于 SPR（命名实验被试未听到关键词及其后任何词）。

原研究未公开 GAM 代码，我们按文章描述近似实现（见我们的公开仓库），并紧密复现了其可视化（Figure S5A）。**第二**，统计比较用**样本外似然**（如主分析）：原研究的关键比较（线性 vs. 对数补空效应）基于**样本内**似然数值差。我们用 5 折交叉验证：4 折估计 LME、给留出折赋似然；折按句子 ID mod 5 划分。交叉验证样本外似然差做置换检验，支持非嵌套比较（线性 vs. 对数）与嵌套比较（在对数模型上再加线性的独特贡献）。只含关键可预测性变量；加入额外控制（关键词长度、区域总词长、关键词一元惊异度、区域总一元惊异度、句位、与先行语境内容词的平均语义距离）对可视化与拟合均影响甚微。所有模型含按被试与项目的随机截距（更丰富结构频发收敛错误）。约 15% 的项目关键词无任何被试产出、补空概率为 0；其对数（惊异度）无定义，遵循原研究给半条响应（约 0.01 最低补空概率、约 5.2 最高补空惊异度）。

### 1.3 结果

**1.3.1 可预测性效应的估计形状是什么？**（Figure S5A）补空可预测性/惊异度的估计（顶行）与原研究一致支持**线性**效应：尽管 GAM 灵活，两实验都找到补空概率对反应时的清晰直线效应；给惊异度尺度补空值时则找到高惊异度处特征性的"高原"——线性效应投影到对数尺度的预期形态（图 1）。但**基于模型的估计（下三行）呈现截然不同的模式**：SPR 实验中 GPT-2 惊异度效应**强线性**（三元组不确定度太大不足为凭）；命名实验中模型估计（含原研究自己的三元组）大体一致于线性效应，唯高惊异度处（数据点很少）有向下弯曲——我们的数据中 GAM 有时也出现类似弯曲（Figure S14）。尽管如此，命名实验的模型估计与线性可预测性效应**不一致**：估计的 GPT-2 效应在自然对数尺度近 **10 个数量级**（p = 1 至约 0.0005，涵盖大部分数据）上本质为对数（惊异度线性）。且概率尺度上（左列），两实验都显示概率从右侧趋零时加工成本的特征性**尖峰**——对数效应投影到线性尺度的预期形态。**要旨：Brothers and Kuperberg 的线性发现与我们对数发现之间的分歧，主要不是实验 vs. 自然方法的错位，而是可预测性模型的选择——其结论关键依赖补空，同一数据基于模型的分析支持对数。**

这可能因为模型低估了高补空词对人类的可预测性（如其论证）。我们同意某些情形确实如此，但至少对（全上下文）GPT-2 不是全部故事： GPT-2 确实捕捉到部分高补空项（部分 GPT-2 概率接近 1）； 补空可能因任务特异策略效应（27）——如原型性偏置（130）——**高估**人类实时理解时对未来词的确定性，压缩（外显）补空反应相对（内隐）理解预期的方差； 如图 S5B，GPT-2 并非单纯压低补空概率（那样项目秩会稳定），也非完全未捕捉补空直觉（二者概率的 Spearman 秩相关 0.55）。关系是复杂的：共享大量结构，但双向都有质的差异—— 既有很多高补空被 GPT-2 低估（符合其框架）， 也有很多**低补空被 GPT-2 高估**（表 S2 底部那些"先知"项）。GPT-2 的秩变化带来建模收益（Figure S5D）：GPT-2 相对补空认为更意外的项目读得更久（弱而显著的趋势）。且按补空 vs. GPT-2 惊异度分箱（Figure S5C），补空惊异度中段的一些项目同时有长阅读时间（深红）与高 GPT-2 惊异度——**这很关键，因为中等惊异度项目对函数估计是决定性的**：若模型高估某些项目的可预测性，会把长阅读时间项目沿惊异度尺度左推，可能产生促进观预测的更"高原"的效应。

**1.3.2 其实验中难度对可预测性是线性还是对数？**（Table S1，关键数字保留）

| 比较 | SPR ∆LL / p | 命名 ∆LL / p |
|---|---|---|
| Cloze PROB vs. ∅ | 83 / 0.0012 | 1477 / 0.0006 |
| Cloze SURP¹ vs. ∅ | 62 / 0.0012 | 1077 / 0.0006 |
| Trigram PROB vs. ∅ | −4 / — | 44 / 0.0006 |
| Trigram SURP¹ vs. ∅ | 2 / 1.0 | 46 / 0.0038 |
| GPT-2 PROB vs. ∅ | 37 / 0.0007 | 402 / 0.0005 |
| GPT-2 SURP¹ vs. ∅ | 74 / 0.0007 | 836 / 0.0005 |
| GPT-2-Region SURP¹ vs. ∅ | 73 / 0.0007 | — |
| Cloze SURP¹ vs. Cloze PROB | −21 / 0.0107 | −400 / 0.0011 |
| GPT-2 SURP¹ vs. GPT-2 PROB | **37 / 0.0012** | **434 / 0.0007** |
| GPT-2-Region SURP¹ vs. Region PROB | **74 / 0.0012** | — |
| Cloze PROB+CLOZE SURP¹ vs. SURP¹ | 20 / 0.0107 | 395 / 0.0007 |
| Cloze PROB+CLOZE SURP¹ vs. PROB | −1 / — | −5 / — |
| GPT-2 PROB+GPT-2 SURP¹ vs. SURP¹ | −2 / — | 18 / 0.06 |
| GPT-2 PROB+GPT-2 SURP¹ vs. PROB | **35 / 0.0012** | **452 / 0.0007** |
| Trigram SURP¹ vs. Cloze PROB | −81 / 0.0015 | −1431 / 0.0005 |
| GPT-2 SURP¹ vs. Cloze PROB | −9 / 0.98 | −641 / 0.0005 |
| Cloze PROB+GPT-2 SURP¹ vs. Cloze PROB | 4 / 0.61 | 16 / 0.0276 |
| GPT-2-Region SURP¹ vs. Cloze PROB | −10 / 1.0 | — |

可预测性效应普遍显著优于基线（例外：SPR 的三元组估计——其本身就是差代理，或解释了原研究中三元组未能超越补空）。**GPT-2 在两实验都提供强拟合**。线性 vs. 对数：补空结果复现原研究（两实验中补空概率优于补空惊异度；加在惊异度模型上概率有显著贡献，反之无）——**补空支持线性**。但基于模型的结果呈**相反模式**：跨实验与模型，惊异度尺度数值上优于概率尺度（GPT-2 比较中显著）；GPT-2 模型中惊异度加在概率模型上有显著贡献、概率加在惊异度模型上无显著贡献。

**哪种模式可信？**也许补空确是更好的人类主观可预测性近似，补空结果更可信。但 SPR 结果削弱这一立场：虽然补空概率优于三元组惊异度（如原研究），补空概率与 GPT-2 或 GPT-2-Region **无显著差异**。命名数据上补空概率确实显著优于 GPT-2 惊异度——但图片命名是离线任务，比逐词阅读**更像补空任务**，补空对这类数据拟合更好并不意外，且命名潜伏期对在线语言加工的相关性不如 SPR 或眼动直接。结合其他发现（包括我们自己的，另见 54, 55）——补空有时比 GPT-2 等**更差**地拟合人类数据，以及补空任务与逐刻语言加工的认知机制可能有重要差异的论证（52）——Table S1 的两可结果不能令人信服地支持"补空是实时理解中人类主观可预测性的系统更可靠代理"。

**1.3.3 补空与基于模型的估计如何不同？**（Figure S5A 核密度 + Table S2/S3）补空概率/惊异度呈设计所致的三峰分布（高/中/低补空条件；概率尺度上中低合并为一个大峰），全谱有充分经验支持——按补空估计，其操纵相对均匀地变化了可预测性。模型估计则不同：概率空间强烈集中于低值、惊异度空间集中于中等值，**惊异度连续统两端代表性很低**。

为建立定性直觉，Table S2 给出补空→GPT-2 概率**秩下降**最大的前 10 项与**秩上升**最大的前 10 项。秩下降项（高补空、GPT-2 低估）确实像失败案例——模型本应预期的强候选词未预期到，或许源于人类一般具有的**习语知识**（"say grace"）或**世界知识**（"proposing" 此语境指含戒指的浪漫姿态）的缺失。Table S3 逐项给出 GPT-2 的前 10 续词及概率：模型给高补空续词的概率低得离谱，且前 10 预测多荒诞（"Bill raked up all the headlines"）或显示误解（"he had everyone sign his **name**"——不理解通常不会替别人签名）。**然而即便在这些失败案例中，模型也显示出对补空任务不太可能产出、但普通文本中合理、因而可能在人类阅读预期中登记的现象的敏感性**： 并列（"the large **and**"）； 修饰语（"using its **own**"）； 隐喻（"the large **multinational**"）； 句外语境外效应——GPT-2 训练中常收到截断文本、须应对相关语境缺失的可能（"would need a **passport**"——也许伴侣分居两国），而人类补空被试知道自己是被试、句子无语境。

这些例子说明通用句子理解系统在典型阅读中必须应对的语言输入多样性——模型在训练中也必须应对，而补空产出可能代表性不足。鉴于此多样性，把概率质量分布到许多续词上（即便对"高补空"实验项）可能常常是最优的——对机器如此，对人类读者亦然。对多样结果的更大容忍甚至可能是秩上升（"先知"）案例的根源（当然也可能是偶然）。总之：**模型估计不只分辨率高于补空，且定性不同——不只因为其弱点，也合理地因为其相对补空规范作为人类预测模型的强项。**

### 1.4 讨论

我们重访了 Brothers and Kuperberg（3）——支持线性优于对数的现存最强证据——的数据与论证。我们证明其两个关键实验发现**取决于分析选择**（用补空而非统计语言模型表示可预测性）：用统计语言模型重分析时，结果有利于对数。**于是即便其控制实验，用我们倡导的更类似方法分析时也复现了我们的对数效应。**虽然公开数据的限制使直接验证不可行，其仅基于补空估计的元分析也可能有同样分歧。我们进一步表明：其 SPR 实验（最接近增量句子理解的实验任务）中补空概率与 GPT-2 惊异度对阅读时间的拟合**无统计差异**——这一统计结果的两可性削弱了其数据解释的关键支柱（其解释系于补空的使用）。我们主研究来自 Provo 语料的发现（补空估计既非线性也不强心理测量学——被 GPT-2 显著超越）强化了这一关切。其他近期研究得出相似结论（54, 55）。最后，我们定性分析了补空与 GPT-2 差异最强的项目，不仅识别出 GPT-2 给高补空项不可信低概率的明确失败案例，也识别出基于模型估计在表征普通文本续词**完整多样性**上的可能优势——这一多样性对人类理解中的预期也很可能相关。鉴于这些考虑，我们认为没有强理由偏向其对数据的线性补空解读而非对数模型解读，因而不认为其研究是我们"可预测性效应对数甚于线性"主张的强反证。

虽然我们已论证其线性发现主要源于分析选择而非实验 vs. 观察数据（在同样合理的不同分析下两项研究实际一致），我们还回应其（附录 B 详述的）"相关研究本质上不如实验研究可靠"的论证。其论证（及所引 126, 127）援引科学推断的无争议原则：相关不蕴含因果；假设纯操纵可行，设计良好的实验研究对因果的信息严格多于可比的相关研究。他们用一个精巧的概念验证分析展示该问题的实际意义：把 SPR 实验因变量换成关键词在独立实验（131）中的平均**词汇判断时间**。这些词汇判断时间不可能与其实验中关键词的三元组可预测性有因果关系（不同刺激不同任务），但线性模型中三元组对数概率（在控制了与之共变的一元对数概率后）对词汇判断时间有显著效应。他们归因于**残余混淆**——非因果变量与因果变量测量误差的系统共变导致虚假效应。缓解此类问题可能需要深度领域知识，但即便如此也常无法完全消除系统性不受控混淆的可能。在其观点中，自然研究系统性地发现对数效应是由与词频的残余混淆驱动的（词频已知对反应时有对数效应）。

**但存在一个能产生类似结果的更无害的问题：非因果变量与特定实验样本中随机噪声的相关。**虽然标准检验考虑了效应估计的方差，任意模型对任意有限数据集的过拟合程度无法先验知晓。幸运的是，这个问题可以用我们贯穿本研究使用的**样本外检验**直接处理——而且这些程序正好修复上述虚假三元组发现：把我们分析 SPR 与命名的 5 折交叉验证用于该词汇判断数据，一元对数概率仍显著优于三元组（p < 0.001），而三元组对数概率不再显著优于一元（p = 0.309）。这一结果不否定其一般关切（我们同意相关不蕴含因果、混淆可影响结果），我们的要点是**审慎的分析设计可以降低该关切的实际意义**。

此外，我们看不到对其"他研究表面的对数性源于频率控制不良"立场的外部支持： 其数据用模型估计重分析后出现同样的对数模式（其设计在项目集内保持关键词——从而频率——恒定，集内无频率相关方差可供 GPT-2 惊异度共变）； 自然研究常规纳入统计频率控制且实现多样（日益精确）——我们自己从 35 亿词 Gigaword 3 语料估计频率（132），相关研究（92）用大约大一个量级的 Open Web Text 语料的频率估计直接比较对数频率与 GPT-2 惊异度效应，在多样自然数据集上发现两变量的可加、量级相近的效应； 报告英语对数效应的其他研究也用了其他语料的强频率控制（14, 25）； 近期研究在**英语与十个其他语言**的自然阅读数据、大规模频率控制下得到强对数效应（15）。虽然其主张无法直接证伪，我们认为"人类主观频率估计误差在如此多样的训练语料、语言与统计模型间系统而相似地与惊异度共变，虚假驱动日益增长的偏好对数的证据体"**不可信**。

而且，相关—因果问题对语言研究并非只（或尤其）适用于自然研究，因为理论相关变量（如可预测性）的**纯操纵通常不可能**——操纵必须落实为对语言（词、语素、句法结构）的操纵，而语言单位是复杂对象，与多样且常共线的语言变量（频率、可预测性、句法类别、习得年龄、正字法邻域、词汇语义等）、感知词及其指称物的感觉系统、连接词句与知识表征的概念系统、用这些知识控制行为的执行系统都有大量知之甚少的关系。**语言操纵因此牵动一张可能巨大的相互关联认知现象之网。**其自己的词汇判断演示说明了该问题的普遍性：连词汇判断时间的控制研究也须应对关键变量可能与任何实验或统计控制的尝试中的误差共变、产生虚假结果的可能。这些潜在混淆在实验研究中必须像在自然研究中一样被预见和处理。**在心理语言学中，研究的类型（实验或相关）对因果推断可靠性的信息，可能少于其实验与统计设计的质量。**

更广地看，其对实验与自然研究相对强项的讨论可能有所选择：未承认认知科学与心理语言学中实验研究已知的推断挑战（29–31, 134–137）——尤其**项目效应与任务效应**。简言之，实验研究许可对特定任务中特定项目集的**窄因果推断**（如图片命名任务中特定高低补空项），但不必然许可对理论构念的**宽因果推断**（如增量句子加工中的预测）——部分因为语言本身的复杂性（项目效应），部分因为人类灵活适应实验情境、可能调用新颖或启发式任务特异策略（任务效应）。**语言加工实验与人们现实中用语言做的事有多接近，可能要紧。**人们经常为内容读连贯文本，但极少为理解测验读几十个孤立句子，且两种情境的认知策略可能有质的不同。这一关切被神经科学证据强化：被动语言理解时基本沉寂的**领域一般执行脑区**，在语言理解叠加其他任务时强烈上线（138）。实验（任务）与推断目标（人类语言理解系统）之间脑区参与的系统差异可能产生可测响应（如阅读行为）的系统差异。因此有理由怀疑实验研究可能以自然研究可疑不会的方式易受任务效应影响（31）。这不是说实验研究无信息量（我们作者团队也做实验工作），而是确立：语言加工的实验研究也有推断局限——与自然研究面临的**不同但可能同样严重**。

换言之，实验与自然研究大体是**互补**的强弱：实验支持强（窄）因果推断但生态效度可能差；自然研究生态效度强但因果推断只是间接的、且比例于其统计设计排除其他因果因素的程度。且两类方法各自然适于不同问题：许多实验的科学价值恰在其"不自然"——蓄意不合常理的设计可检验真实世界很少或从不发生事件的理论预测（139）。实验适合这类问题，自然研究不适合。但对**系统对经常发生事件的正常响应**的问题（如阅读中的词可预测性效应），自然研究在功效与生态效度上有实质优势，与实验的因果差距可用审慎的统计设计收窄（31）。我们因此同意其立场的精髓（引 126）："回归分析技术得出的主张在经控制实验技术确认之前不应被接受"（p. 9）。但我们也认为平衡的视角应承认**其逆命题**——至少对适于自然研究的问题。更一般地，心理语言学科学将受益于：既在汇聚发现上建立共识，也在设计良好但方法细节（含实验—自然轴）不同的研究间**理解分歧**。我们相信关于增量加工需求可预测性效应功能形式的共识正在浮现。

## SI 2　词跳读行为分析

本研究针对语言加工难度构念（我们循大量先前工作把阅读时间当作可靠实验代理），主分析只关注阅读时间测量，未考虑阅读眼动文献的相关现象：**词跳读**（word skipping）——首遍通过文本时眼睛完全跳过（不落在）某词（108, 140–143）。

主分析不含词跳读有三个原因： 自定步速范式（Brown、Natural Stories SPR 与 Maze）不可能跳词，跳读只与数据子集相关； 对跳读概率，加工难度理论的预测不如阅读时间直接——所有理论下可预测性效应都被认为源于预测与观察词的匹配程度，但可预测性对"是否观察（注视）一个词"的决定有什么效应并不显然； 或许因此，先前功能形式研究重阅读时间（1, 3, 14, 25）。尽管如此，受发现可预测性影响跳读的先前工作驱动（46, 51, 142, 144），我们报告三个眼动数据集（Dundee、GECO、Provo）的补充分析。

### 2.1 方法

与主分析相同的 CDRNN 设计，改动： **首遍跳过的词**作为事件加入预测与响应矩阵（主分析只考虑被注视词）； 响应为"词是否首遍被跳过"的布尔指示（首遍跳过、之后回退注视的词仍算跳过），建模为**二项分布**而非 exGaussian——IRF 描述首遍跳过的 logit（对数发生比）随连续延迟的期望变化； **移除扫视长度预测变量**——跳过的词没有被注视、没有入射扫视，长度无定义；且若把跳过词的扫视长度设 0，"扫视长度 = 0"就成了近乎完美的跳过决策规则（唯一其余 0 值是文本首注视），会使回归问题平凡化。

跳词需要一个时间戳（它们是从未被注视的"非事件"）：我们把**紧随其后的首遍注视**的时间戳赋予所有中间被跳过的词——这是被跳过词本可被注视（而实际没有）的时间点。为简洁只考虑最佳语言模型 GPT-2-small 的三种形式：f(SURP)、PROB、SURP¹。

### 2.2 结果（Figure S6 + Table S4，关键数字保留）

| 比较 | Dundee ∆LL/p | GECO ∆LL/p | Provo ∆LL/p |
|---|---|---|---|
| GPT-2 f(SURP) vs. ∅ | 18 / 0.0005 | 49 / 0.0004 | 496 / 0.0002 |
| GPT-2 PROB vs. ∅ | 17 / 0.0005 | −7 / — | 586 / 0.0002 |
| GPT-2 SURP¹ vs. ∅ | 12 / 0.0005 | 35 / 0.0004 | 301 / 0.0002 |
| f(SURP) vs. PROB | 0 / 1.0 | 56 / 0.0004 | −90 / — |
| f(SURP) vs. SURP¹ | 6 / 0.098 | 14 / 0.025 | 195 / 0.0002 |
| SURP¹ vs. PROB | −5 / 0.098 | 42 / 0.0004 | −285 / 0.0002 |

CDRNN 首先恢复了已知效应：短词更常被跳过（词长效应，顶行）——模型灵敏度足够。**可预测性对跳读的估计效应实质更弱**：Dundee 无可见关系；GECO 与 Provo 显示不太意外的词小幅更常被跳。地表图（底行）提示**峰值可预测性效应可能是延迟的**：词的可预测性与其自身跳读概率（延迟 0s）关联弱，但与其后短时间窗（约 0–0.3s）内后续词的跳读概率关联更强。模型比较支持效应的可泛化性：9 组比较中 8 组含可预测性的模型显著优于不含的（唯一例外：GECO 的 PROB）。**即：可预测性效应主要体现为先前词的可预测性对当前词跳读率的影响**——支持（46）的先前主张——而某词可预测性影响其自身跳读的证据弱得多。联系可预测性与跳读概率的函数形式结果不清晰：f(SURP) 在惊异度—跳读 logit 间找到大致线性关系，但 f(SURP) 在半数比较中优于 PROB 与 SURP¹，且二者直接比较三数据集各执一词（Dundee 均不显著、GECO 上 SURP¹ 胜、Provo 上 PROB 胜）——最优形式可能既非线性也非对数，留待未来研究。

### 2.3 讨论

跳读结果对核心问题（可预测性对加工需求的影响）的启示取决于可预测性与跳读为何相关。先前理论化集中在两个可能原因。**第一：副中央凹预览**（46）。尚未进入中央凹注意的词仍被一定程度加工（147；预览有效性研究 99, 148–150；跳过词间接效应 151；副中央凹内容效应 152，但见 129）。预览可能提供足够信息部分（否）证预测，使可预测性影响是否跳过副中央凹已获取的词。假设预览机制，促进观与代价观都与跳读概率的可预测性效应相容（副中央凹足以确定后续词被语境强激活 [促进观] 或贡献信息很少 [代价观] 时，读者可能跳过）。至于定量形式，需要关于（副中央凹获取的）词加工成本如何影响跳读决策的额外理论承诺——尤其加工成本原则上无界而跳读概率限于 [0,1]、**数学上不可能对可预测性对数尺度化**；期望的功能形式取决于映射成本与跳读概率的非线性选择（log？logit？），这又取决于理论家必须阐明的机制或优雅性原则。据我们所知这是未开垦的理论领域，超出本研究范围。**第二：可预测性与熵的部分共线**（143）——熵度量给定语境下预测分布的展布程度；低熵即概率质量更集中于少数结果，是"语境约束"构念的形式化，合理影响跳读决策（对下一词更确定 [低熵] 时更可能跳过）。自然文本中熵与惊异度正相关（153）。最近一项研究发现计入熵后惊异度对跳读率无效应（87）。假设熵机制（不考虑预览），两观都**不**预测熵独立的可预测性效应：没有即将到来的词的身份，预测（错）配程度无法计算、无法指导跳读。**总之，跳读不区分本研究争议的理论类**：预览机制下两观对跳读行为预测广泛相似（熵机制下都无独特可预测性效应）；跳读概率的功能形式两观也无明确差别承诺。我们的发现支持跳读概率的可预测性效应存在，但主要定位于**后续词**的跳读率——这一结果似乎未被任何理论预期。跳读分析因此在很大程度上与我们的核心主张正交，主要作为探索可预测性—成本关系中被 understudied 的维度（跳读率），值得进一步理论分析。

## SI 3　词长与频率效应的可视化（要点）

阅读时间已知受词长（154）与频率（155）影响，模型把二者作为控制协变量（词长 + 一元惊异度，见 SI 10）。本节可视化同时估计 GPT-2 惊异度（及其他控制）时长与频率预测变量的估计（Figure S7）：**跨数据集，长词与低频词（高一元惊异度）阅读时间增加，效应量与惊异度相近**——CDRNN 分析恢复了可预测性之外的加工难度已知特征。词长、频率与可预测性在语言中共变，其可分离性是核心理论关切：近期研究用相似方法（自然阅读的 CDRNN 分析）发现频率与可预测性**可加分离**的证据（92；实验设计的汇聚发现见 106, 156），为概率推断在句子解释中的角色设界（存在推断无关的词汇检索难度），尽管可能存在推断式解释（见 92）。

## SI 4　完整显著性检验结果（要点）

Tables S5–S9 提供本研究全部统计检验的完整结果（按数据集×语言模型×功能形式的成对比较，含 ∆LL 与 FDR 校正 p 值）。Figure S8 把关键比较按个别模型与数据集可视化，右下子图与主文图 4 相同（全数据集聚合）。要点：总体结论（SURP¹ 最优、PROB 最差、f(SURP) 不显著优于 SURP¹）在个别数据集上大体成立；个别数据集的偏离（Natural Stories SPR 上 SURP^4/3 偏好、GPT-J/GPT-3 偏超对数）已在主文讨论。**逐表数值请回看原文 Tables S5–S9。**

## SI 5　完整 IRF 地表图（要点）

按语言模型与数据集绘制 CDRNN 估计的惊异度效应随刺激出现后**连续延迟**（0–1s+）的完整 IRF 地表（Figure S9–S11 类）。要点：效应的时间进程跨模态分离（与 #23 一致）——眼动数据效应即刻开始、数百 ms 内衰减；自定步速与 Maze 数据效应延迟出现、持续更长。PCFG 对 GECO 首遍的正效应出现在更长潜伏期。

## SI 6　GPT-2 与 PCFG 的直接比较（要点）

虽然 GPT-2 实质优于 PCFG，近期证据表明增量生成式句法分析器的惊异度可能含有 GPT-2 未完全捕捉的信号（48）。为检验，把 PCFG 惊异度加到含 GPT-2 惊异度的 f(SURP) 模型上：**跨数据集无显著提升**，个别数据集 11 组比较中仅 2 组显著（其一为 Natural Stories SPR——正是先前用于论证 PCFG 互补效应的数据集）。未发现 PCFG 相对 transformer 的独特贡献，但**不应**解读为反证人类惊异度对句法因素的敏感性（另见 12, 159）——更成熟的生成式增量分析器确有实质心理测量学增益（48）。

## SI 7　对数可预测性效应能从非对数尺度恢复吗？（要点）

若 CDRNN 能把非对数尺度的可预测性度量**反转**为对数形状，即为对数效应的汇聚证据。拟合输入为 GPT-2 **概率**（线性尺度）或 **惊异度平方**（超对数尺度）的非线性 CDRNN [f(PROB) 与 f(SURP²)]，检验模型是否把估计推向对数形状（惊异度线性）。从线性概率尺度恢复对数惊异度尺度对神经网络是**困难估计问题**（须在很小的数值区间 0 < p < 0.05 内找到急升至渐近无穷的曲线；反向则容易——只需找到高原）；为此把正则强度降低 500 倍。结果（Figure S12）：f(PROB) 模型跨数据集估计出强非线性概率效应——低概率项关联**极高**成本（与促进观相反）；把这些估计重绘到惊异度尺度后，在最大的三个数据集（Dundee、GECO、Natural Stories SPR）上**大致线性**。惊异度平方输入的结果较混合（Brown 与 GECO 被反转为线性，其他不然）。**总之：模型倾向于找到对数效应，即便从非对数表示的可预测性出发。**

## SI 8　与 Hoover et al. (2023) 的比较（要点）

Hoover et al.（14）的两项关键贡献：**理论**上从**采样算法**作为语言理解模型导出超对数可预测性效应，为 UID 压力提供机制解释；**实证**上在 Natural Stories SPR（尤其 GPT-3 等大模型）显示超对数估计。其方法严谨（位置—尺度 GAMM + 溢出回归量 + 6 折交叉验证），但我们的方法有优势： 更广数据集（六个）与模态（三种），避免从单一数据集/模态的特异模式得出结论； exGaussian CDRNN 假设更少——连续时间延迟（而非词位索引延迟）、任意预测变量交互、响应函数非平稳、控制阅读时间分布的偏度（偏度在 Natural Stories SPR 上作用巨大：exGaussian 比正态模型好 **120,000+ 对数似然点**）； 主张基于**预训练模型泛化性能**而非视觉估计——这提供防止不可复现的关键保险（高表达模型对大数据集的样本内检验易发现小而不显著泛化的效应，尤其分析集中于经验尾部时；其交叉验证有部分保护，但泛化性能未被评估，且任意两折间共享 5/6 训练数据）。

我们的程序**部分复现**了其在 Natural Stories SPR 的发现：估计跨语言模型倾向超对数（全经验范围比主文的十分位间范围更明显，Figure S13）；聚合下 f(SURP) 优于 SURP¹，SURP^4/3（但非 SURP²）也优于 SURP¹——不同团队不同方法在同一数据集上大体汇聚，令人放心。**但拉远看，总体图景对超对数大为不利，提示 Natural Stories SPR 可能是离群数据集**：其他数据集即便最高惊异度处也少有超对数迹象（Figure S13）；跨所有数据集 SURP¹ 优于 SURP^4/3、SURP² 与超对数集成（SURP>¹），后者不优于次对数+对数集成；该图景换用 GAM（如 Hoover）也不变（SI 14）。

**能否论证 Natural Stories SPR 有特权地位？**（它是最大数据集 >100 万点；其材料专为用罕见词与句法结构"使加工系统吃紧"而设计，可能更好检验高惊异度区间。）我们提出四个问题： 其文本**并非**总体更意外——跨语言模型，其惊异度值在我们样本中属于**最低**之列（困惑度 Table S10、十分位间范围、总范围、密度皆然），无证据表明其材料更适合研究惊异度连续统的极端； 相同材料的 **Maze 版**（不同被试样本、不同模态）**无超对数迹象**（估计与模型性能皆然，最优模型甚至次对数）——超对数模式不来自文本材料，而特定于该样本和/或自定步速模态； 已知 Natural Stories SPR 响应有**强连续阅读速率效应**，量级远大于语言效应（33, 109），可能由运动习惯化而非语言加工驱动，离散时间方法（如 Hoover）无法估计——控制速率效应的研究显示语言效应仍可检测但**微弱**； 它与众包（MTurk）数据特有的质量控制问题：有被试对一个词注视超过一小时，另一被试平均反应时 35ms（远快于形成并执行按键运动计划、更不用说加工词义所需时间）——极端个案被离群过滤移除，但它们指示的更广泛质量问题未必总能被过滤器捕获（35ms 被试理解题平均仍答对 6/8）。这些在实验室环境中不太会出现。与 一致，我们的结果显示 Natural Stories SPR 上模型性能的**大变异**（尽管其体量大）——信号微弱。这不是说它是坏数据（我们有保留地纳入分析），而是它不该相对其他数据集被特权化，尤其其他数据集给出关于预测加工的更清晰信号。**总之：Hoover et al. 的超对数效应可能特异于其分析的数据集，而非一般阅读的特征。**

**分歧之外的大局相似性**：两项研究都同意自然阅读的可预测性效应**至少对数**，从而都同意代价观（vs. 促进观）——概率推断是人类语言加工系统的主要关注。分歧只在于额外的 UID 压力是否存在。且如主文所论，我们的设计**不能证伪 UID 观**，只能约束超对数模式的强度（如 SURP² 可能太强）；与结果模式一致的超对数函数仍有无穷空间。我们希望这项工作鼓励能进一步阐明该问题的实验与分析创新。

## SI 9　语言模型困惑度（要点）

各语言模型×数据集的困惑度（指数化平均惊异度，Table S10）：

| 数据集 | n-gram | PCFG | GPT-2 | GPT-J | GPT-3 |
|---|---|---|---|---|---|
| Brown | 1560 | 6379 | 98 | 32 | 23 |
| Dundee | 1142 | 4028 | 74 | 28 | 20 |
| GECO | 1702 | 6444 | 86 | 23 | 10 |
| Natural Stories | 645 | 4216 | 43 | 18 | 12 |
| Provo | 796 | 3172 | 72 | 32 | 23 |

（**译注**：困惑度越低越好。GPT-3 语言学上最好但心理测量学最差之一——逆缩放。）

## SI 10　统计控制（要点）

所有模型含：**速率**（"反卷积截距"，仅依赖刺激时机的平均响应）；**词长**（字符数）；**一元惊异度**（Gigaword 3 训练的 KenLM 一元模型）；**句末**（二元指示）。眼动数据集另含：**扫视长度**（入射扫视的词数）、**回退**（是否回退注视）。Dundee 另含行末/屏末指示。Maze 数据集另含**错误**（是否选错续词）。CDRNN 灵活捕捉这些变量的任意组合交互——如回退注视中惊异度/词长效应不同于非回退（回退涉及大概率已被中央凹或副中央凹看过的材料）。

## SI 11　模型公式（要点）

CDRNN 模型公式形式（变量名自代码库改写以便阅读；C(·, NN(·)) 表示反卷积神经网络算子；CONTROLS 为各数据集控制变量之和）：∅ / f(SURP) / f(PROB) / f(SURP²) / PROB / SURP^1/2 / SURP^3/4 / SURP^1 / SURP^4/3 / SURP^2 / GPT-2+PCFG 各模型的完整公式照录于原文——共同结构为：**y ~ C(CONTROLS [+ 可预测性项], NN([对可预测性项强制线性则 inputs to drop])) + (按被试的随机 CDRNN 效应) + (按词例的随机截距)**。逐式请回看原文。

## SI 12　CDRNN 模型定义（要点）

形式定义转引自（33）：y ∈ R^Y 为 Y 维响应；F 为 S 维参数向量的概率分布（y ~ F(s)）；X ∈ R^{N×K} 为 N 个 K 维预测向量；t_y 为响应时间戳，t 为预测变量时间戳向量，d 为延迟向量。CDRNN 用深度网络对每个预测变量生成连续时间滤波器（IRF），把预测历史与响应分布的参数关联；对被强制线性的预测变量，从 IRF 中移除对该预测变量的依赖（网络无法依其值调整卷积权重），实现严格线性效应。**完整形式化定义请回看原文 SI 12。**

## SI 13　CDRNN 实现与统计程序（要点）

实现依（33），关键设置：前馈 IRF 两个 32 单位隐层；按被试的**完全随机效应**（截距、线性系数、逐层偏置的零中心偏差——允许 IRF 形状的个体变异）+ 按词例随机截距；dropout 0.1（隐层与随机分组变量）；L2 权重正则 5、随机 IRF 偏置项 L2 正则 10；响应 z 分数化、预测变量按标准差重缩放；固定与随机系数的正态先验（随机者 SD = 0.1），变分 EM 估计变分后验；历史截断于 32 词或 60s（取短）；收敛诊断用时间—损失相关准则（每 10 epoch 评估验证似然，250 epoch 窗口内至少 13/25 次评估验证似然非增则宣告收敛，α = 0.5）；收敛后用验证性能最佳的模型状态。

**统计检验**：检验在测试集上评估，每个响应变量分别检验。零假设为某固定函数的线性效应、备择为非线性。为计入优化噪声，统计上比较**每假设 10 个模型复制的集成**，用受（167）启发的分层配对置换检验；组合假设（如"超对数"= 幂指数 4/3 与 2 的集成 vs. 1/2、3/4、1 的集成）把各简单假设的全部模型集成（例中零假设 30 复制、备择 20 复制）。置换程序：对每个评估项把 A+B 个对数似然重新随机分为两组、取组内求和似然的中位数、计算两组绝对差，重复 10,000 次构造经验零分布，与观测的集成间平均似然差比较得 p 值。因基于样本外性能，备择不保证优于零假设；方向性假设中备择解空间包含零假设的（如 f(SURP) vs. SURP¹），若测试集似然反而退化则 p 记 1。跨数据集—响应对的联合检验把逐项似然矩阵垂直拼接（本研究 D = 11）。

## SI 14　用 GAM 重访主要发现（要点）

GAM 是功能形式相关工作的方法学选择（1, 3, 14, 25），但标准实现保留若干阅读领域的可疑简化假设（离散时间溢出、常数误差、可加效应）。为澄清结果在多大程度上依赖建模选择，我们用 GAM 重访关键分析，设计尽可能匹配 CDRNN：纳入相同预测变量与随机效应；每个预测变量附**两个额外溢出位置**（当前词与前两词）以部分捕捉延迟；薄板样条（布尔与强制线性项除外）；相同的样本外置换检验与剔除标准。实践偏离：按词例随机截距与按被试随机样条导致内存溢出，故 GAM 只含按被试随机截距与固定效应随机斜率（允许响应量级而非形状的个体变异）。**结果：GAM 复现 CDRNN 的主要发现**（对数/次对数优于超对数、PROB 最差的整体模式保持；个别数据集差异见原文详表）。**即主要结论不依赖 CDRNN 这一特定模型类。**

## SI 15　正态误差重分析（要点）

为理解 exGaussian 假设的影响，用正态分布重跑 GPT-2 子集的主分析（Figure S15）：两种分布下 GPT-2 惊异度效应的估计形状**高度稳定**。Tables S5–S9 的正态版结果：总体定性模式保持（f(SURP) 优于 ∅ 与 PROB；线性/次对数优于超线性），但显著性变少——**exGaussian 分析更敏感**；且 exGaussian 更可信（exGaussian GPT-2 f(SURP) 模型的测试集对数似然显著高于正态版，最终行）。

---

## 图注（主文）

**图 1**　按促进观、代价观与 UID 观的词可预测性（x 轴）—加工需求（y 轴）预期关系，同时以概率尺度（左）与惊异度尺度（右）表示。促进观下预测服务于高度可预测词的提前加工，收益与概率成比例；代价观与 UID 观把可预测性效应源于更新句子解释概率分布的过程，其代价对词可预测性是对数或超对数的。左图：代价观与 UID 观都预测概率趋 0 时加工需求急增（渐近无穷），增速不同。右图：促进观预测惊异度增加时加工成本出现高原；代价观与 UID 观分别预测线性或超线性增长。

**图 2**　CDRNN 估计的惊异度（x 轴）对阅读时间（y 轴）的功能形式，跨语言模型（n-gram、PCFG、GPT-2、GPT-J、GPT-3 与人类补空），无延迟（即惊异词本身）。图为各训练数据集的十分位间范围（全范围见图 S13）。核密度图显示训练数据中惊异度的分布。

**图 3**　测试集对数似然的变化，作为 (i) 语言模型与 (ii) 可预测性—成本函数的函数，相对不含可预测性度量的基线模型。包括无约束 f(SURP)、概率线性（PROB）与惊异度幂次线性（SURP^1/2 至 SURP^2）模型。柱为关键与基线集成（各 10 模型，每柱 100 个似然差）间的中位数成对似然差；误差棒为中位数的 95% 自助置信区间。

**图 4**　所有数据集与语言模型间、可预测性效应假设形式两两比较的统计结果。青色：行模型显著优于列模型；品红：列显著优行；白色：无显著差异。仅显示下三角。检验用 FDR 多重比较校正（49）。

---

## 术语速查表（译者整理）

| 英文 | 中文 | 备注 |
|---|---|---|
| FACILITATION view | 促进观 | 线性预测；驱动在高概率词 |
| COST view | 代价观 | 对数预测；KL 散度 = 惊异度 |
| UID view | 均匀信息密度观 | 超对数预测 |
| predictability | 可预测性 | P(w\|C) |
| surprisal | 惊异度 | −log P(w\|C) |
| superlogarithmic / sublogarithmic | 超对数 / 次对数 | 幂指数 >1 / <1 |
| cloze task | 补空任务 | 人类续词估计概率 |
| CDRNN | 连续时间反卷积回归神经网络 | 深度学习回归，放松线性/离散时间/平稳/同方差假设 |
| IRF (impulse response function) | 脉冲响应函数 | 词脉冲对响应的连续时间延迟效应 |
| scan path duration | 扫描路径时长 | 含回退、按时间序的早期测量 |
| first pass duration | 首遍时长 | 不含回退的早期测量 |
| go-past duration | go-past 时长 | 越过当前前沿的晚期测量 |
| spillover | 溢出 | 延迟到后续词的效应 |
| word skipping | 词跳读 | 首遍不落词 |
| parafoveal preview | 副中央凹预览 | 无效预览消除早期可预测性效应 |
| exGaussian | 指数高斯分布 | μ+σ+τ，右偏阅读时间 |
| Maze task | 迷宫任务 | 逐词强迫选择 |
| inverse scaling | 逆缩放 | 模型越大心理测量越差 |
| naturalistic study | 自然文本研究 | vs. 构造材料的实验研究 |
| perplexity | 困惑度 | 指数化平均惊异度 |
| Goldilocks | "金发姑娘"区间 | GPT-2：不太弱也不太强 |

### 与三项实验的关联（译者注）

1. **对数效应的三连确认**：#21（理论奠基）→ #23（两数据集首证）→ 本文（六数据集、三模态、220 万点复核 + Brothers & Kuperberg 反证再分析）。**e3 用 logprob drift 检测 N-back 负荷的度量合法性已无实质争议空间**——本条研究链构成 RT ~ −log P 的完整证据体。
2. **模型选择的两条警示 ↔ 四模型矩阵**： GPT-2 在"金发姑娘"区间——**困惑度与心理测量学拟合负相关（逆缩放）**：Qwen2.5-3B/7B + Qwen3-VL-4B/8B 跨规模比较时，不应假设更大模型更贴近人类加工； GPT-3 可能训练过刺激文本造成人为效应——**四模型实验的刺激材料须核查是否进入训练语料**（尤其对公开语料构造的试次）。
3. **连续时间 IRF ↔ e2 序列设计与 RT/TTFT 分离**：CDRNN 证明效应是**连续时间延迟**而非词位索引延迟，且时间进程跨模态分离（眼动即刻、自定步速延迟）——为"计算时间 vs 认知时间"的可分离性提供方法论范本：**e2/e3 的 RT 建模应考虑连续时间反卷积而非仅逐词溢出回归**。
4. **预览有效性 ↔ VLM 刺激呈现**：无效预览消除早期测量中的可预测性效应但保留晚期——提示 e1 视觉刺激的呈现时长/预览控制本身会调制效应窗口，实验设计需明示。
5. **Brothers & Kuperberg 再分析 ↔ 方法学防御**：本文对"观察性数据混淆"质疑的回应（样本外检验 + 同数据换估计器翻转结论）是学位论文方法学讨论的有力引证。
