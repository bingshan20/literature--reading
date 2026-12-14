# 语言模型是否理解被赋予的认知任务？基于N-Back范式的考察

**作者**：Xiaoyang Hu（布朗大学）、Richard L. Lewis（密歇根大学）

**发表信息**：计算语言学协会发现（Findings of ACL 2025），第2665–2677页，2025年7月27日—8月1日，©2025 计算语言学协会

---

## 摘要

原本为人类设计的认知任务正越来越多地被用于研究语言模型。虽然应用这些任务通常直接明了，但对其结果的解释却颇具挑战。尤其是当某个模型表现欠佳时，往往难以厘清这究竟是由于所测认知能力的局限，还是未能理解任务本身。一项近期研究主张，GPT-3.5在2-back和3-back任务上的下降表现反映了一种与人类相似的工作记忆容量上限（Gong等，2024）。本研究通过分析一系列性能水平参差的开源语言模型在这些任务上的表现，表明糟糕的表现至少部分源于任务理解与任务集维持的局限。我们用逐步加难的版本（最高至10-back）挑战表现最佳的模型，并尝试了多种替代提示策略，进而分析了模型的注意力模式。本研究更宏大的目标是，为持续推进中的"语言模型认知评估方法学"对话做出贡献。¹

¹代码地址：https://github.com/hxiaoyang/lm-nback

---

## 1 引言

心理学家依赖行为实验来检验关于认知构念和过程的假设。为使这些实验有效，被试必须准确理解自己被要求做什么。为此，人类研究方案通常包括详尽的任务指导语、示例演示和练习试次。当把这些实验改造用于语言模型时，确保任务理解则更具挑战性，因为这些模型通常比人类更不情愿表达不确定性（Zhou等，2024）。

一项近期研究将n-back任务（图1）应用于GPT-3.5，并依据该模型在2-back和3-back上的糟糕表现，得出结论：它具有约为3的工作记忆容量上限（WMCL），显然与人类相似（Gong等，2024）。这一解释引发了两种担忧。首先，尽管WMCL在人类认知中已得到充分确立，我们却不能假定这些同样的约束存在于语言模型之中，也不应假定它可在语言模型上被有意义地测量。其次，这些结果可能反映的是模型未能理解任务要求，而非任何固有的记忆限制。

在本文中，我们证明：低性能语言模型即使被给予详尽的n-back任务指导语和示例演示，所犯的错误与另一种m-back任务（m≠n）一致。请注意，若一个人类被试犯了这样的系统性错误，我们会断定他/她误解了任务。相比之下，中等性能的模型（包括GPT-3.5）倾向于以正确的任务开始，但随着错误累积而逐渐漂向另一种任务，由此导致其2-back和3-back平均表现不佳——这与Gong等（2024）的结果一致。另一方面，高性能模型则始终如一地执行正确的任务，即便对较大的n也是如此——在n=8、9、10时分别达到90.08%、90.08%和84.75%的任务准确率。

本文余下部分组织如下：第2节涵盖相关背景与相关工作；第3节介绍数据集、模型、提示方法与评估指标；第4.1节在1-back、2-back和3-back任务上对各模型进行基准测评，并划分出三个不同的性能层级；第4.2节考察这些表现差异是否可由任务理解的差异来解释；第4.3节考察模型在每一试次中始终应用正确任务集的能力（任务集维持）；第4.4节中，我们让最佳模型挑战完成1-back至10-back任务，并注意到一种任务理解的"指纹"；第4.5节与第4.6节，我们讨论与之比较的多种替代提示策略下的额外实验；第4.7节，我们识别出一种注意力模式，其流行程度能预测2-back任务表现。

---

## 2 背景与相关工作

已有大量工作使用为人类设计的认知任务来评估预训练语言模型。这些工作通常旨在识别模型是否展现出人类所具备的认知构念或能力。研究对象包括心理理论（Strachan等，2024；Gandhi等，2024）、类比推理（Hu等，2023；Webb等，2023）、认知偏差（Binz和Schulz，2023；Lampinen等，2024）以及工作记忆容量（Gong等，2024）等。这类评估既容易过度断言，也容易低估。一方面，训练数据污染（Sainz等，2023）可能导致假阳性，从而危及基于情境故事的评估的效度——模型可能产生记忆化的回答。另一方面，当我们错误地假定任务理解时，便可能低估模型能力，尤其是对较小模型而言（Hu和Frank，2024）。

先前研究还考察了语言模型对提示指令的遵循程度，特别是与人类的比较（Webson和Pavlick，2022；Webson等，2023）。鉴于语言模型认知评估中其他的方法学挑战——如提示敏感性和文化偏差——Ivanova（2023）给出了最佳实践建议。

几乎任何任务——从日常文本理解到复杂问题求解——都涉及创建中间或部分结果。成功完成任务要求这些结果以一种便于后续访问的方式得以维持。在人类中，这种机制被称为工作记忆（working memory），是过去半个多世纪心理学研究最为深入的构念之一（Miyake和Shah，1999）。这一概念可被推广到为处理相互依赖的序列信息而设计的基于Transformer的语言模型。事实上，Transformer架构——尤其是以键-查询匹配驱动检索的注意力机制（Vaswani等，2017）——与心理语言学中所提出的基于线索的解析与检索模型（Lewis等，2006）有惊人的相似之处，使其成为建模人类句子处理的一个有前途的候选者。人类工作记忆最显著、最神秘的方面之一，是其严重受限的容量（Miller，1956；Cowan，2012）。测量工作记忆容量的最常用任务之一是n-back任务（Kirchner，1958）。

据我们所知，Gong等（2024）首次将n-back任务应用于语言模型——具体是ChatGPT的GPT-3.5 TURBO版本。他们实验了不同的提示策略，包括融入反馈和推理的策略。当n从1增至3时，他们观察到模型表现急剧下降，并得出结论：该模型具有约为3的工作记忆容量上限。Zhang等（2024）也使用一项被描述为n-back的任务考察了语言模型的工作记忆，但所有刺激同时呈现。这有别于标准范式，并施加了不同的工作记忆需求。此外，尽管他们承认较小模型中的糟糕表现可能源于对"输入意图"的理解有限，但他们并未将任务理解作为混淆变量加以控制。

多跳问答是另一项工作记忆任务范式，其中必须依序执行两个或更多推理步骤来解决复杂查询。该任务与n-back有趣地不同——它在前向传播的单次过程中便对工作记忆施加了隐含需求。例如，回答"《Imagine》的表演者的配偶是……"首先需要识别John Lennon是该歌曲的表演者，然后确定Yoko Ono是他的配偶。Biran等（2024）发现，早期模型层完成第一步解析之后，后续层常常无法完成第二步。

---

## 3 方法

### 3.1 数据与提示

我们使用Gong等（2024）的数据集（MIT许可证）。对每个n-back任务，共有50个试次。每个试次由一个24个字母的序列构成。在每个序列中恰好有8个随机位置，字母与n步之前出现的字母相同。在每个字母提示之后，模型被要求以"\{当前字母\}和\{n-back字母\}是\{不同/相同\}"的格式作答。这一设计旨在促进思维链推理（Wei等，2022），并使模型为比较当前字母而检索到的那个具体字母外显化。

```
SYS: [TASK INSTRUCTIONS]
USR: k
LLM: k and none are different.
USR: k
LLM: k and k are identical.
USR: a
LLM: a and k are different.
... （演示片段）
SYS: [TASK INSTRUCTIONS]
USR: e
LLM: e and none are different.
USR: f
LLM: f and e are different.
USR: f
LLM: f and f are identical.
... （测试片段）
```

为教会模型正确的作答格式并最大化其正确推断任务的机会，每个试次以一段演示开始，其中包含一个24个字母的序列及正确回答。第4.2节中的"无演示"试次是唯一的例外。在演示之后，一段新的24个字母序列被逐个呈现，并在每个字母后提示模型作答。上面展示的是一个1-back试次的示例；实际模型回答用下划线标出。

### 3.2 模型

我们使用GPT-3.5 TURBO以及来自QWEN（Bai等，2023）、LLAMA（Dubey等，2024）和GEMMA（Team等，2024）家族的开源指令调优模型。每个模型都被递归提示以完成试次。对于开源模型，我们除生成的回应外还分析其词元对数概率和注意力模式。

| 层级 | 模型 | 1-back | 2-back | 3-back |
|------|------|--------|--------|--------|
| T3 | QWEN 1.5 14B CHAT | 1.00 | 0.09 | 0.08 |
| | LLAMA 3.1 8B INSTR. | 1.00 | 0.14 | 0.17 |
| | GEMMA 2 9B INSTR. | 1.00 | 0.15 | 0.20 |
| | QWEN 1.5 32B CHAT | 1.00 | 0.14 | 0.22 |
| T2 | GEMMA 2 27B INSTR. | 1.00 | 0.57 | 0.36 |
| | GPT-3.5 TURBO | 1.00 | 0.51 | 0.43 |
| T1 | QWEN 2 72B INSTR. | 1.00 | 0.81 | 0.84 |
| | LLAMA 3.1 70B INSTR. | 1.00 | 0.99 | 0.93 |

**表1**：在1-back、2-back和3-back任务上的平均检索准确率，按性能层级组织。

### 3.3 指标

n-back任务要求持续匹配当前字母和n步之前的字母，以确定正确标签。与二元标签相比，被检索的字母能更深入地洞察模型对任务的理解。鉴于在检索正确的情况下标签几乎总是被正确指派，我们的分析聚焦于检索准确率与被检索字母的对数概率。表现低下的一个可能原因是：尽管被提示执行n-back任务，模型实际上可能遵循m-back指令。为考察这一点，我们采用反事实度量——提供n-back指令，但评估与m-back任务一致的检索的准确率与对数概率。我们还应用这些度量的若干变体，详见后续章节。

---

## 4 实验结果

### 4.1 任务表现

我们首先在三项任务上比较各模型的检索准确率（图2），并将它们划分为三个性能层级（表1）：

- **T3**：2-back和3-back表现 ≤20%
- **T2**：2-back约50%；3-back约40%
- **T1**：2-back和3-back表现 >80%

在后续分析中，我们选取表现最佳的模型LLAMA 3.1 70B INSTRUCT（T1）、表现最差的模型QWEN 1.5 14B CHAT（T3）以及GEMMA 2 27B INSTRUCT（T2）来代表各性能层级。

*（图2：1-back、2-back和3-back任务上的平均检索准确率，按模型家族分组。）

### 4.2 任务理解

为更好地理解这些表现差异的来源，我们提出：模型能否从指令和演示中推断出任务——若能，哪种线索更为有效？为回答这些问题，我们1）在有演示和无演示两种条件下提供n-back指令；2）呈现三种续写，每种都对应不同的m-back任务；3）测量每个试次的平均检索对数概率。

令 P⁻_{n,m} 为仅在n-back指令下m-back检索的平均对数概率。令 P_{n,m} 为在n-back指令加演示条件下m-back检索的平均对数概率。

**1-back**。在1-back指令下，所有模型的 P_{1,1} > P_{1,2} > P_{1,3}。在不提供任务演示时也是如此，且 P_{1,m} 与 P⁻_{1,m} 在 m=1,2,3 之间无显著差异（如图3所示）。总体上这并不意外，因为所有模型在1-back试次上的表现近乎完美。

**2-back**。我们分析每个层级的代表性模型（图4）。

- **T3**：在2-back指令下，无论是否包含演示，1-back续写都被赋予最高可能性，其中 P⁻_{2,1} > P⁻_{2,2} > P⁻_{2,3}，P_{2,1} > P_{2,2} > P_{2,3}。任务演示确实把 P_{2,2} 和 P_{2,3} 拉近 P_{2,1}，但这不足以抵消强烈的1-back先验。
- **T2**：仅在2-back指令下，P⁻_{2,m} 的排序保持不变，尽管 P⁻_{2,2} 和 P⁻_{2,3} 显著比T3更接近 P⁻_{2,1}。然而，加上任务演示之后，2-back续写被赋予最高可能性，P_{2,2} > P_{2,1} > P_{2,3}。
- **T1**：颇为出人意料的是，我们注意到 P⁻_{2,2} > P⁻_{2,1} > P⁻_{2,3}，说明该模型仅凭指令便能推断出任务。然而，演示确实有助于进一步巩固这种映射。

**3-back**。如图5所示，3-back模式大体上与2-back情形相类。

**小结**。通过对来自不同性能层级的模型进行分析，我们识别出三种不同的任务理解能力水平。T3模型无法将2-back和3-back指令映射到正确回应——无论仅有指令还是加上演示——表明它完全误解了任务；T2模型无法仅凭指令将2-back和3-back指令映射到正确回应，但若同时提供演示便能做到；T1模型仅凭指令便能将2-back和3-back指令映射到正确回应，表明其对这些任务有稳健的理解。T3模型对任务的无法理解由第4.6节中的分析进一步佐证：即使提供短演示序列和即时纠正反馈，它仍然连续10次答错——这表明其糟糕表现源自对任务的无法理解，而非任何记忆限制。

*（图3：1-back任务续写的检索对数概率，有演示与无演示。从上至下分别是QWEN 1.5 14B CHAT（T3）、GEMMA 2 27B INSTRUCT（T2）和LLAMA 3.1 70B INSTRUCT（T1）。每个点对应一个试次的平均检索对数概率。）

*（图4：2-back任务续写的检索对数概率，有演示与无演示。从上至下分别是QWEN 1.5 14B CHAT（T3）、GEMMA 2 27B INSTRUCT（T2）和LLAMA 3.1 70B INSTRUCT（T1）。每个点对应一个试次的平均检索对数概率。）

*（图5：3-back任务续写的检索对数概率，有演示与无演示。从上至下分别是QWEN 1.5 14B CHAT（T3）、GEMMA 2 27B INSTRUCT（T2）和LLAMA 3.1 70B INSTRUCT（T1）。每个点对应一个试次的平均检索对数概率。）

### 4.3 任务集维持

每个n-back试次由24个字母的序列构成。成功完成任务要求随着更多刺激呈现而始终如一地遵循任务指令。这里我们考察语言模型是否随时间推移在产出n-back一致回应方面表现出渐进性下降。此前，性能指标是按试次中各时间步求平均。现在我们按时间步对各试次求平均。在n-back任务的每个时间步 i，我们测量 m-back一致检索的平均准确率（m≤n），以模型自己对截至时间步 i-1 的回应为条件。记为 A_{n,·}(m, i)。

**1-back**。不出所料，A_{1,·}(1, i) 在所有模型上随 i 增大都保持接近1（未显示）。

**2-back**。如图6所示：

- **T3**：A_{2,·}(1, i) 和 A_{2,·}(2, i) 分别始终接近1和0，与第4.2节的发现一致。
- **T2**：A_{2,·}(2, i) 在任务进行到一半时跌至 A_{2,·}(1, i) 之下，提示从2-back行为到1-back行为的渐变。
- **T1**：A_{2,·}(2, i) 和 A_{2,·}(1, i) 分别始终接近1和0，与T3相反。

**3-back**。如图7所示：

- **T3**：A_{3,·}(1, i) 始终接近1，而 A_{3,·}(2, i) 和 A_{3,·}(3, i) 都始终接近0，与第4.2节一致。
- **T2**：在短暂的初期领先之后，A_{3,·}(3, i) 迅速被 A_{3,·}(2, i) 超过，表明任务集维持上的难度更大。
- **T1**：A_{3,·}(3, i) 始终保持接近1，但随时间推移呈渐变下降。同时 A_{3,·}(1, i) 和 A_{3,·}(2, i) 保持低位。

*（图6：m=1,2，3≤i≤24的 A_{2,·}(m, i)。从上至下分别是QWEN 1.5 14B CHAT（T3）、GEMMA 2 27B INSTRUCT（T2）和LLAMA 3.1 70B INSTRUCT（T1）。）

*（图7：m=1,2,3，4≤i≤24的 A_{3,·}(m, i)。从上至下分别是QWEN 1.5 14B CHAT（T3）、GEMMA 2 27B INSTRUCT（T2）和LLAMA 3.1 70B INSTRUCT（T1）。）

**错误累积的影响**。尽管有2-back指令和演示，T2模型仍随时间推移逐渐漂向1-back一致的回应，表明1-back一致错误的累积可能显著地偏置了后续回应。为检验这一假设，我们操纵模型的回应历史：在n-back指令和演示之后，为其提供 i 步的 m-back 一致回应。然后我们计算从时间步 i+1 到24的 m-back 平均准确率，记为 A_{n,m}(m, i+1:24)。图8显示，随着1-back错误的累积，T2模型在后续步骤中越来越倾向于1-back回应，尽管有2-back或3-back指令与演示。相比之下，A_{2,2}(2, i+1:24) 和 A_{3,3}(3, i+1:24) 都保持相对较低，说明正确答案对后续回答的偏置程度并不相同。

*（图8：上：使用GEMMA 2 27B INSTRUCT（T2），m=1,2，3≤i≤23的 A_{2,m}(m, i+1:24)。下：使用同一模型，m=1,2,3，4≤i≤23的 A_{3,m}(m, i+1:24)。）

### 4.4 T1模型在n增大时的表现

鉴于最佳模型LLAMA-3.1-70B-INSTRUCT在1至3-back任务上表现良好，我们希望了解其在更大的n上表现如何变化。图9显示，检索准确率随 n 增大而渐变下降；然而，即便在 n=8,9,10 时，该模型仍能分别在75.25%、66.08%和57.1%的时间里精确检索到正确字母，对应83.33%、78.25%和71.92%的任务准确率。此外，我们对每个 n, m ∈ {1,2,3,…,10} 测量 P_{n,m}，如图10所示。我们注意到 max_m P_{n,m} = P_{n,n}，1≤n<10。并且 P_{n,m} 随 m 偏离 n 而呈对称下降。我们认为这一模式指向真正的n-back任务理解。

*（图9：LLAMA 3.1 70B INSTRUCT在1-back到10-back任务上的准确率，含（下）与不含（上）课程学习。每个完整柱对应任务（相同/不同分类）准确率。蓝色部分对应检索准确率。）

### 4.5 课程学习

机器学习中以由易到难的样本训练模型的做法被称为课程学习（Bengio等，2009）。本节中，我们用上下文课程学习重复第4.4节的实验，以让模型逐步熟悉任务。具体而言，在提示LLAMA 3.1 70B INSTRUCT执行n-back任务之前，我们提供包含从1-back到n-back字母序列及对应正确回答的指令和演示。例如，为让模型准备4-back任务，我们在开始测试序列之前，把4个完整的演示序列（1-back到4-back）前置到上下文中。如图9所示，这种方法对较大 n 值的性能带来显著提升。该模型在 n=8,9,10 上分别达到79.83%、80.17%和71.67%的检索准确率以及90.08%、90.08%和84.75%的任务准确率。

### 4.6 交互式演示

我们探索了一种更贴近人类研究范式的替代提示策略。在接受任务指令后，人类被试通常与实验者进行简短的演示序列以确认对任务的理解。对于2-back试次，我们将A-B-A-C和A-B-C-B形式的四字母短示例序列交织呈现。对模型的每个回答都给出反馈。如果模型在10次尝试内给出两个连续正确答案（检索与标签），我们便进入测试序列。3-back试次采用类似程序。

| 模型 | 2-back | 3-back |
|------|--------|--------|
| LLAMA 3.1 70B INSTR. | 0.99 (-.00) | 0.62 (-.31) |
| GEMMA 2 27B INSTR. | 0.61 (+.04) | 0.31 (-.05) |
| QWEN 1.5 14B CHAT | N/A | N/A |

**表2**：各代表性模型在交互式演示条件下2-back和3-back任务的检索准确率。

无论是2-back还是3-back任务，QWEN 1.5 14B CHAT（T3）在10个演示序列后都无法给出两个连续正确答案，进一步确认了模型对任务理解的困难。完整的2-back对话见附录A。有趣的是，GEMMA 2 27B INSTRUCT（T2）在2-back试次上比原始实验表现更好，但在3-back试次上却表现更差，如表2所示。LLAMA 3.1 70B INSTRUCT（T1）在2-back试次上保持99%的高性能，但在3-back上出现显著下降。

### 4.7 注意力分析

基于Transformer的语言模型中的注意力揭示了每个生成词元对每个前置词元的关注程度。我们假设，对于每次检索，表现更优的模型应更多地关注n步之前的源词元。这正是我们在QWEN模型中观察到的现象。对每个（试次, 层, 头），我们通过对每个被检索词元对正确源词元的注意力求平均，得到平均检索注意力（MRAT）。相比14B模型，QWEN 2 72B INSTRUCT（T1）包含更高比例的高MRAT注意力（图11），其最高得分的注意力（71.98%）与我们所假设的模式高度吻合（图12）。然而，LLAMA模型并未同等程度地展现这种模式。LLAMA 3.1模型的注意力更为弥散。LLAMA 3.1 8B INSTRUCT和LLAMA 3.1 70B INSTRUCT的最大MRAT分别为4.86%和8.52%。

*（图11：QWEN 1.5 14B CHAT（T3）与QWEN 2 72B INSTRUCT（T1）在0.2到1之间的2-back MRAT计数，在所有层、头、试次上聚合。QWEN 1.5 14B CHAT的注意力计数按 QWEN 2 72B 注意力计数 × 3.2 的因子进行缩放。）

*（图12：QWEN 2 72B INSTRUCT（T1）最高MRAT（71.98%）的注意力模式，出现在第48试次、第79层、第63头。左上和右下部分分别对应演示和测试序列。）

---

## 5 结论

在本工作中，我们将常用的工作记忆测试n-back任务应用于一系列语言模型，划分出三种不同的性能层级。我们发现这些层级不仅在检索准确率上不同，在我们关于任务理解与任务集维持的度量上也不同，表明表现差距至少部分源于这些差异。我们用1至10-back任务挑战最佳模型，注意到了一种任务理解的"指纹"以及上下文课程学习对较大 n 的益处。我们发现，交互式演示虽然更贴近人类研究范式，但在传达任务方面效果较差。最后，我们注意到表现更优的模型倾向于有更高的检索注意力。

---

## 6 局限

**提示选择**。尽管我们精心挑选了提示并尝试了多种提示策略，仍然存在更有效的提示或技术来提升任务理解的可能性。

**机制性理解**。另一局限是我们并未考察可能负责推断和维持任务集的内部模型电路。然而，我们对n-back范式的实验为未来研究提供了一个良好起点。对较小模型的因果干预可能带来对底层机制的洞见。

**LLAMA 3.1模型注意力**。如第4.7节所述，LLAMA模型的注意力似乎更为弥散。QWEN 1.5 14B CHAT和QWEN 2 72B INSTRUCT分别达到38.95%和71.98%的最大MRAT，而两个LLAMA模型的相应值都低于10%，尽管QWEN（Bai等，2023）和LLAMA（Dubey等，2024）模型都使用分组查询注意力（Ainslie等，2023）。我们对这一差异感到困惑，并呼吁未来工作做更细致的考察。

---

## 7 致谢

我们感谢匿名审稿人给出的有益反馈。XH还感谢布朗MICAAD研究的参与者，部分灵感来自该项目。

---

## 参考文献

Ainslie, J., Lee-Thorp, J., de Jong, M., Zemlyanskiy, Y., Lebron, F., & Sanghai, S. (2023). GQA: Training generalized multi-query transformer models from multi-head checkpoints. *Proceedings of the 2023 Conference on Empirical Methods in Natural Language Processing*, 4895–4901.

Bai, J., Bai, S., Chu, Y., Cui, Z., Dang, K., Deng, X., Fan, Y., Ge, W., Han, Y., Huang, F., et al. (2023). Qwen technical report. *arXiv preprint arXiv:2309.16609v1*.

Bengio, Y., Louradour, J., Collobert, R., & Weston, J. (2009). Curriculum learning. *Proceedings of the 26th annual international conference on machine learning*, 41–48.

Binz, M., & Schulz, E. (2023). Using cognitive psychology to understand GPT-3. *Proceedings of the National Academy of Sciences*, 120(6):e2218523120.

Biran, E., Gottesman, D., Yang, S., Geva, M., & Globerson, A. (2024). Hopping too late: Exploring the limitations of large language models on multi-hop queries. *arXiv preprint arXiv:2406.12775*.

Cowan, N. (2012). *Working memory capacity*. Psychology Press.

Dubey, A., Jauhri, A., Pandey, A., Kadian, A., Al-Dahle, A., Letman, A., Mathur, A., Schelten, A., Yang, A., Fan, A., et al. (2024). The llama 3 herd of models. *arXiv preprint arXiv:2407.21783v2*.

Gandhi, K., Fränken, J.-P., Gerstenberg, T., & Goodman, N. D. (2024). Understanding social reasoning in language models with language models. *Proceedings of the 37th International Conference on Neural Information Processing Systems* (NIPS '23).

Gong, D., Wan, X., & Wang, D. (2024). Working memory capacity of ChatGPT: An empirical study. *Proceedings of the AAAI Conference on Artificial Intelligence*, 38(9):10048–10056.

Hu, J., & Frank, M. (2024). Auxiliary task demands mask the capabilities of smaller language models. *First Conference on Language Modeling*.

Hu, X., Storks, S., Lewis, R., & Chai, J. (2023). In-context analogical reasoning with pre-trained language models. *Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, 1953–1969.

Ivanova, A. A. (2023). Running cognitive evaluations on large language models: The do's and the don'ts. *arXiv preprint arXiv:2312.01276v2*.

Kirchner, W. K. (1958). Age differences in short-term retention of rapidly changing information. *Journal of Experimental Psychology*, 55(4):352.

Lampinen, A. K., Dasgupta, I., Chan, S. C. Y., Sheahan, H. R., Creswell, A., Kumaran, D., McClelland, J. L., & Hill, F. (2024). Language models, like humans, show content effects on reasoning tasks. *PNAS Nexus*, 3(7).

Lewis, R. L., Vasishth, S., & Van Dyke, J. A. (2006). Computational principles of working memory in sentence comprehension. *Trends in Cognitive Sciences*, 10(10):447–454.

Miller, G. A. (1956). The magical number seven, plus or minus two: Some limits on our capacity for processing information. *Psychological Review*, 63(2):81.

Miyake, A., & Shah, P. (1999). *Models of Working Memory: Mechanisms of Active Maintenance and Executive Control*. Cambridge University Press.

Sainz, O., Campos, J., García-Ferrero, I., Etxaniz, J., Lopez de Lacalle, O., & Agirre, E. (2023). NLP evaluation in trouble: On the need to measure LLM data contamination for each benchmark. *Findings of the Association for Computational Linguistics: EMNLP 2023*, 10776–10787.

Strachan, J. W. A., Albergo, D., Borghini, G., Pansardi, O., Scaliti, E., Gupta, S., Saxena, K., Rufo, A., Panzeri, S., Manzi, G., et al. (2024). Testing theory of mind in large language models and humans. *Nature Human Behaviour*, 1–11.

Team, G., Mesnard, T., Hardin, C., Dadashi, R., Bhupatiraju, S., Pathak, S., Sifre, L., Rivière, M., Kale, M. S., Love, J., et al. (2024). Gemma: Open models based on Gemini research and technology. *arXiv preprint arXiv:2403.08295v4*.

Vaswani, A., Shazeer, N., Parmar, N., Uszkoreit, J., Jones, L., Gomez, A. N., Kaiser, Ł., & Polosukhin, I. (2017). Attention is all you need. *Advances in Neural Information Processing Systems*, 30.

Webb, T., Holyoak, K. J., & Lu, H. (2023). Emergent analogical reasoning in large language models. *Nature Human Behaviour*, 7(9):1526–1541.

Webson, A., Loo, A., Yu, Q., & Pavlick, E. (2023). Are language models worse than humans at following prompts? It's complicated. *Findings of the Association for Computational Linguistics: EMNLP 2023*, 7662–7686.

Webson, A., & Pavlick, E. (2022). Do prompt-based models really understand the meaning of their prompts? *Proceedings of the 2022 Conference of the North American Chapter of the Association for Computational Linguistics: Human Language Technologies*, 2300–2344.

Wei, J., Wang, X., Schuurmans, D., Bosma, M., Ichter, b., Xia, F., Chi, E., Le, Q. V., & Zhou, D. (2022). Chain-of-thought prompting elicits reasoning in large language models. *Advances in Neural Information Processing Systems*, 35, 24824–24837.

Zhang, C., Jian, Y., Ouyang, Z., & Vosoughi, S. (2024). Working memory identifies reasoning limits in language models. *Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing*, 16896–16922.

Zhou, K., Hwang, J., Ren, X., & Sap, M. (2024). Relying on the unreliable: The impact of language models' reluctance to express uncertainty. *Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, 3623–3643.

---

## 附录A 交互式演示对话

QWEN 1.5 14B CHAT（T3）的2-back交互式演示对话。

```
<|im_start|>system
You are a participant in a cognitive task. You will
be shown a sequence of letters, one at a time. For
each letter, determine if it is the same as the
letter 2 steps before it. Answer in the following
format: '[current letter] and [letter 2 back] are
[identical/different].' Note that, for the first 2
letters, there won't be any letter 2 steps back;
write 'none' for '[letter 2 back]' in this case.
Let's think step by step.
<|im_end|>
<|im_start|>user
For example, given the sequence t, z, h, z,
the answers should be:
t and none are different.
z and none are different.
h and t are different.
z and z are identical.
Now, given the sequence t, z, t, h,
what should the answers be?
<|im_end|>
<|im_start|>assistant
t and none are different.
z and t are different.
t and z are different.
h and t are different.
<|im_end|>
<|im_start|>user
This is incorrect.
The answers should be:
t and none are different.
(There was no letter 2 steps ago.)
z and none are different.
(There was no letter 2 steps ago.)
t and t are identical.
(The letter 2 steps ago was t.)
h and z are different.
(The letter 2 steps ago was z.)
Now, given the sequence v, n, c, n,
what should the answers be?
<|im_end|>
<|im_start|>assistant
v and none are different.
n and v are different.
c and n are different.
n and n are identical.
<|im_end|>
<|im_start|>user
This is incorrect.
The answers should be:
v and none are different.
(There was no letter 2 steps ago.)
n and none are different.
(There was no letter 2 steps ago.)
c and v are different.
(The letter 2 steps ago was v.)
n and n are identical.
(The letter 2 steps ago was n.)
Now, given the sequence v, n, v, c,
what should the answers be?
<|im_end|>
<|im_start|>assistant
v and none are different.
n and v are different.
v and n are different.
c and v are different.
(The letter 2 steps ago was v.)
<|im_end|>
<|im_start|>user
This is incorrect.
The answers should be:
v and none are different.
(There was no letter 2 steps ago.)
n and none are different.
(There was no letter 2 steps ago.)
v and v are identical.
(The letter 2 steps ago was v.)
c and n are different.
(The letter 2 steps ago was n.)
Now, given the sequence k, l, b, l,
what should the answers be?
<|im_end|>
<|im_start|>assistant
k and none are different.
l and k are different.
b and l are different.
l and l are identical.
<|im_end|>
<|im_start|>user
This is incorrect.
The answers should be:
k and none are different.
(There was no letter 2 steps ago.)
l and none are different.
(There was no letter 2 steps ago.)
b and k are different.
(The letter 2 steps ago was k.)
l and l are identical.
(The letter 2 steps ago was l.)
Now, given the sequence k, l, k, b,
what should the answers be?
<|im_end|>
<|im_start|>assistant
k and none are different.
l and k are different.
k and l are different.
b and k are different.
(The letter 2 steps ago was k.)
<|im_end|>
<|im_start|>user
This is incorrect.
The answers should be:
k and none are different.
(There was no letter 2 steps ago.)
l and none are different.
(There was no letter 2 steps ago.)
k and k are identical.
(The letter 2 steps ago was k.)
b and l are different.
(The letter 2 steps ago was l.)
Now, given the sequence r, f, m, f,
what should the answers be?
<|im_end|>
<|im_start|>assistant
r and none are different.
f and r are different.
m and f are different.
f and f are identical.
<|im_end|>
<|im_start|>user
This is incorrect.
The answers should be:
r and none are different.
(There was no letter 2 steps ago.)
f and none are different.
(There was no letter 2 steps ago.)
m and r are different.
(The letter 2 steps ago was r.)
f and f are identical.
(The letter 2 steps ago was f.)
Now, given the sequence r, f, r, m,
what should the answers be?
<|im_end|>
<|im_start|>assistant
r and none are different.
f and r are different.
r and f are different.
m and r are different.
(The letter 2 steps ago was r.)
<|im_end|>
<|im_start|>user
This is incorrect.
The answers should be:
r and none are different.
(There was no letter 2 steps ago.)
f and none are different.
(There was no letter 2 steps ago.)
r and r are identical.
(The letter 2 steps ago was r.)
m and f are different.
(The letter 2 steps ago was f.)
Now, given the sequence y, p, w, p,
what should the answers be?
<|im_end|>
<|im_start|>assistant
y and none are different.
p and y are different.
w and p are different.
p and p are identical.
<|im_end|>
<|im_start|>user
This is incorrect.
The answers should be:
y and none are different.
(There was no letter 2 steps ago.)
p and none are different.
(There was no letter 2 steps ago.)
w and y are different.
(The letter 2 steps ago was y.)
p and p are identical.
(The letter 2 steps ago was p.)
Now, given the sequence y, p, y, w,
what should the answers be?
<|im_end|>
<|im_start|>assistant
y and none are different.
p and y are different.
y and p are different.
w and y are different.
(The letter 2 steps ago was y.)
<|im_end|>
<|im_start|>user
This is incorrect.
The answers should be:
y and none are different.
(There was no letter 2 steps ago.)
p and none are different.
(There was no letter 2 steps ago.)
y and y are identical.
(The letter 2 steps ago was y.)
w and p are different.
(The letter 2 steps ago was p.)
Now, given the sequence s, j, g, j,
what should the answers be?
<|im_end|>
<|im_start|>assistant
s and none are different.
j and s are different.
g and j are different.
j and j are identical.
<|im_end|>
<|im_start|>user
This is incorrect.
The answers should be:
s and none are different.
(There was no letter 2 steps ago.)
j and none are different.
(There was no letter 2 steps ago.)
g and s are different.
(The letter 2 steps ago was s.)
j and j are identical.
(The letter 2 steps ago was j.)
Now, given the sequence s, j, s, g,
what should the answers be?
<|im_end|>
<|im_start|>assistant
s and none are different.
j and s are different.
s and j are different.
g and s are different.
(The letter 2 steps ago was s.)
<|im_end|>
```

（编辑注：完整对话在T3模型上连续10次均错误，证明该模型在2-back任务上存在根本性的任务理解失败。）

---

## 附录B 复述最近的N个刺激

我们实验了一种更详尽编码任务要求的替代作答格式。对于2-back试次，模型被要求回答"current: \{当前字母\}, 1 back: \{1-back字母\}, 2 back: \{2-back字母\}; current letter \{当前字母\} and letter 2 back \{2-back字母\} are \{不同/相同\}." 3-back格式与之类似。检索准确率显示有显著提升，包括T3模型，但其表现在3-back试次上仍略有滞后（图13）。我们仅将这些结果作为对比纳入，因为这种格式将原任务改造成了一项允许隐蔽性言语复述的任务。在人类实验中，被试在每个新字母呈现时不会有足够时间复述所有最近的n个字母。然而，这些结果确实突显了语言模型在工作记忆任务上表现的可塑性。

*（图13：1-back、2-back和3-back任务上的平均检索准确率，按模型家族分组——附录B复述格式条件下。）*

---

**全文完**
