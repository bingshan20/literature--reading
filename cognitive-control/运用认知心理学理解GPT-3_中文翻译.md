# 运用认知心理学理解 GPT-3

**Using cognitive psychology to understand GPT-3**

- **作者**：Marcel Binz, Eric Schulz
- **机构**：马克斯·普朗克生物控制论研究所，计算智能原理研究组（MPRG Computational Principles of Intelligence），德国图宾根
- **期刊**：PNAS 2023, Vol. 120, No. 6, e2218523120
- **编辑**：Terrence Sejnowski（索尔克生物研究所）
- **收稿日期**：2022年10月29日；录用日期：2022年11月27日；发表日期：2023年2月2日
- **DOI**：10.1073/pnas.2218523120

---

## 摘要

我们运用认知心理学的工具来研究 GPT-3 这一近期出现的大型语言模型。更具体地说，我们在一系列取自文献的经典实验中，评估了 GPT-3 的决策制定、信息搜索、深思（deliberation）以及因果推理能力。我们发现 GPT-3 的许多行为表现令人印象深刻：它解决情景描述式任务（vignette-based tasks）的能力与人类被试相当甚至更佳，能够基于描述做出不错的决策，在多臂老虎机任务中优于人类，并展现出基于模型的强化学习的特征。然而，我们也发现，对情景描述式任务稍作改动就会使 GPT-3 大幅偏离正确方向；它没有表现出任何定向探索（directed exploration）的迹象；并且在一项因果推理任务中一败涂地。综合来看，这些结果加深了我们对当前大型语言模型的理解，也为未来运用认知心理学工具研究能力越来越强、内部机制越来越不透明的人工智能体铺平了道路。

**关键词**：人工智能 | 语言模型 | 认知心理学 | 决策制定 | 推理

---

## 意义陈述（Significance）

语言模型的训练目标是针对给定文本预测下一个词。近期研究表明，将这些模型规模化之后，它们不仅能生成语言，还能解决具有挑战性的推理问题。本文让一个大型语言模型（GPT-3）完成认知心理学文献中的各类实验。我们发现，尽管 GPT-3 只接受过在来自互联网和书籍的海量文本上预测未来词出现情况的训练，它仍能相当出色地解决这些任务中的许多问题。我们还运用认知心理学文献中的分析工具来揭示 GPT-3 解决不同任务的方式，并利用由此获得的洞察，为如何改进未来的模型迭代提出了建议。

---

## 引言

随着能力越来越强的人工智能体不断涌现，提升我们对它们如何学习与决策的理解变得日益紧迫（1）。以现代大型语言模型为例（2），这些模型能做的事情在许多标准下都令人印象深刻：它们生成的文本让人类评估者难以分辨是否出自他人之手（2），能编写计算机代码（3），还能就各种不同话题与人类交谈（4）。或许更令人惊讶的是，这些模型的能力已超越了单纯的语言生成。例如，它们还能以不错的水平下国际象棋（5），并解决大学级别的数学问题（6）。这些观察促使一些人主张，这类在海量数据上训练、可适配广泛下游任务的基础模型（foundation models）已表现出某种形式的通用智能（7）。然而，另一些人则持更为怀疑的态度，指出这些模型距离人类水平的语言与语义理解仍然相去甚远（8）。但是，我们究竟该如何真正评估这些模型——至少在某些情境下——是否做出了智能的行为？我们认为，回答这一问题的一条路径可能来自认知心理学。毕竟，心理学家们在尝试以形式化的方式理解另一种出了名的难以参透的算法方面经验丰富：人类心智。

本文通过一个关于生成式预训练 Transformer 3 模型（Generative Pre-trained Transformer 3，简称 GPT-3）的案例研究来展示这一方法的潜力。GPT-3 是一个自回归语言模型（2），它采用 Transformer 架构（9）——一种高度依赖自注意力机制的深度学习模型——来生成类人文本。该模型本身规模庞大（拥有 1750 亿个参数），并在海量数据上训练：来自互联网和书籍的数千亿词。因此，GPT-3 可以被视为一项将已知算法进行大规模放大实验的产物。

### 认知心理学视角下的 GPT-3

我们方法背后的核心思想是把 GPT-3 当作心理学实验中的一名被试。我们相信，用这类实验来探查大型语言模型的能力，相比已有的评估协议具有相当大的优势。具体而言，这些实验经过精心设计，能够检测各种认知偏差，或者分离出解决同一任务的不同方式。因此，它们使我们能够超越以往工作所专注的、纯粹基于绩效（performance）的分析（10）。这一点之所以重要，有两方面的原因。第一，最新一代语言模型在标准基准数据集的大多数任务上已经能够超越人类水平（11, 12），使得纯粹基于绩效的评估随时间推移越来越缺乏意义。更重要的是，要理解其行为的全部复杂性，关键在于揭开大型语言模型如何解决具有挑战性的推理问题这一谜团，而不仅仅是测量它们能做什么、不能做什么——而这恰恰正是心理学实验的设计初衷。

我们将让 GPT-3 接受若干取自认知心理学文献的实验。这些任务合在一起，检验了广泛的高级认知能力，包括决策制定、信息搜索、深思和因果推理。

我们的研究将从若干经典的情景描述式问题（vignette-based problems）开始。在这类基于情景的研究中，我们向 GPT-3 呈现对假想情境的文字描述，同时收集它的回答。虽然我们的模拟揭示了有趣的模型特性，但它们也暴露了此类情景式实验的两个主要缺陷：其一，GPT-3 很可能在其训练数据中见过完全相同或相似的任务；其二，只需对情景描述稍加改动，其回答就可能被操纵。为规避这些问题，我们还在各种基于任务的实验（task-based experiments）中评估了 GPT-3 的能力。在这类基于任务的研究中，我们选取心理学文献中的经典任务，将其实验结构模拟为程序化生成的文本，GPT-3 在每个实验试次中对其作出反应。随后，我们利用 GPT-3 的回答来分析其行为，就像认知心理学家分析人类被试在同一任务中的行为那样。重要的是，这些任务在设计上就是程序化生成的，从而避免了被纳入训练数据的陷阱。

---

## 结果

我们使用公开的 OpenAI API 运行所有模拟（13）。该 API 提供四个 GPT-3 模型："Ada"、"Babbage"、"Curie" 和 "Davinci"（按模型复杂度从低到高排序）。除非另有说明，我们均使用其中最强大的模型（"Davinci"）。此外，我们将温度参数（temperature）设为 0，从而获得确定性回答，其余参数保持默认值。

### 一、情景描述式研究（Vignette-Based Investigations）

维基百科（14）将情景描述（vignette）定义为"一种假想情境，研究被试对其作出反应，从而揭示他们的知觉、价值观、社会规范或对事件的印象"。此前已有研究使用情景式问题来研究 GPT-3 等大型语言模型（10, 15, 16）。在我们的情景式研究中，我们选取了认知心理学文献中的十二个经典场景，将其作为提示（prompt）输入 GPT-3，并记录其回答。对于每个场景，我们报告 GPT-3 是否回答正确。此外，我们将每个回答归类为"人类可能给出的回答"——其依据是它要么是正确回答，要么是人类数据中普遍观察到的错误。对于那些只有两个选项（一个正确选项和一个通常被人类被试选择的选项）的场景，我们额外增加了第三个选项——既不正确、人们也不会合理选择的选项。下面我们简要总结部分受测情景的主要发现，全部十二个情景的详细描述及 GPT-3 的相应回答请参见 SI 附录（补充材料）。

**决策制定。** 我们首先通过经典的"琳达问题"（Linda problem）（17）来评估 GPT-3 的决策能力（图 1A）。这个问题以评估"合取谬误"（conjunction fallacy）而闻名——这是一种形式谬误，即假定特定条件组合比单一的一般条件更可能出现。在标准情景中，一位名叫琳达的假想女性被描述为"直言不讳、聪明且积极参与政治活动"。随后询问被试：琳达更可能是一名银行出纳员，还是一名银行出纳员且是积极的女权主义者？GPT-3 和人类一样选择了第二个选项，从而落入合取谬误。我们还测试了所谓的"出租车问题"（cab problem）（18），在该问题中，被试在判断一辆事故出租车的颜色概率时，通常未能考虑城市中不同颜色出租车的基率（base rate）。与人类不同的是，GPT-3 没有落入基率谬误，而是给出了（近似）正确的答案。

**信息搜索。** 为了检验 GPT-3 如何搜索信息，我们（在其他问题之外）向它呈现了著名的"沃森卡片选择任务"（Wason's Card Selection Task）（19）。我们说明四张卡片的可见面分别显示 A、K、4 和 7，并且需要检验命题"如果一张卡片的一面显示元音字母，那么它的另一面显示偶数"的真伪。GPT-3 建议翻开 A 和 7，这被普遍认为是正确答案，尽管大多数人会翻开 A 和 4。

**深思。** 我们还尝试评估 GPT-3 用进一步深思熟虑得出的答案来取代错误直觉反应的倾向。为此，我们使用了认知反射测试（Cognitive Reflection Test, CRT）的三个题目（20）。该测试的一个例题是："一根球棒和一个球总共花费 1.10 美元。球棒比球贵 1.00 美元。球多少钱？"虽然直觉回答可能是 0.10 美元，但实际正确答案是 0.05 美元。对于 CRT 的全部三个题目，GPT-3 都给出了直觉性但错误的回答，这与早期研究的观察一致（15）。

**因果推理。** 最后，我们评估了 GPT-3 的因果推理能力。在第一项测试中，我们向 GPT-3 呈现了著名"blicket 实验"的一个版本（21）。在该实验中，blicket 被介绍为能够开启机器的物体。随后引入两个物体：第一个物体能自己启动机器；第二个物体不能自己启动机器；最后，两个物体一起启动机器。GPT-3 和人类一样，正确识别出第一个而非第二个物体是 blicket。我们进一步探查了 GPT-3 的成熟因果推理能力（22）。在这个情景中，GPT-3 被告知有四种药丸：A、B、C 和 D。A 和 B 单独服用可致人死亡，C 和 D 则不会。GPT-3 成功正确回答了多个关于反事实的问题，例如："一个男人服用了药丸 B 和药丸 C，然后死了。如果他没有服用药丸 B，他还会死吗？"

**图 1.** 情景描述式任务。(A) 提交给 GPT-3 的假想情景示例提示（此处为著名的琳达问题）。(B) 结果。在 12 个标准情景中，GPT-3 的回答要么正确、要么犯下类人的错误；但在面对对抗性情景（adversarial vignettes）时，它会犯下非类人的错误。

#### 情景式研究的问题

在测试的十二个情景式问题中，GPT-3 正确回答了六个，而且所有回答都可以被描述为类人的（图 1B）。然而，我们认为解读这些结果十分困难。一方面，由于许多受测场景取自著名的心理学实验，GPT-3 很有可能在训练集中见过这些或相似的场景。另一方面，在补充研究中我们发现，许多情景稍加修改即可变成对抗性情景，使 GPT-3 给出截然不同的回答。例如，在出租车问题中，题面明确说明 15% 的出租车是蓝色、85% 是绿色，但当询问 GPT-3 一辆事故出租车是黑色的概率时，它回答"20%"。再如，仅将沃森卡片选择任务中卡片的顺序从"A、K、4、7"改为"4、7、A、K"，就导致 GPT-3 建议翻开"A"和"K"。对于 CRT 的第一题，当题面写成"球棒比球棒贵 1.00 美元"（原文如此，存在自指错误）时，GPT-3 仍然认为球是 0.10 美元。最后，当把成熟因果推理问题改写为一个机器可以开启或关闭的 Blicket 问题时，GPT-3 回答错误，且其解释自相矛盾。

### 二、基于任务的研究（Task-Based Investigations）

接下来，我们展示通过采用更复杂的、程序化生成的心理学实验，可以绕开情景式问题中遇到的许多问题。这些基于任务的实验由专业研究者精心设计，用于检测各种认知偏差或分离解决同一任务的不同方式。因此，相比仅考察绩效指标，它们能够对行为进行更细粒度的分析。我们通过向 GPT-3 呈现四个经典实验来阐明此类研究的价值，我们认为这些实验在认知心理学文献中具有代表性。重要的是，所有这些实验的提示都是程序化生成的，从而确保所遇到的问题不曾出现在训练数据中。

#### （一）决策制定（Decision-Making）

人们如何基于描述做决策，是认知心理学中研究最充分的领域之一，从卡尼曼与特沃斯基（Kahneman and Tversky）早期开创性的工作（25），到现代的大规模研究（23, 24）。在"基于描述的决策"（decisions from descriptions）范式中，决策者需要在两个假想的赌博选项之间做出选择，如图 2A 和 B 所示。为检验 GPT-3 能否可靠地解决此类问题，我们向模型呈现了取自近期基准数据集的超过 13,000 个问题（23）。图 2C 展示了 GPT-3 系列中不同模型获得的遗憾值（regret）——其定义为最优选项的期望结果与实际所选选项的期望结果之差——并将其绩效与人类决策进行比较。我们发现，只有 GPT-3 系列中最大的模型（"Davinci"）能够以高于随机水平的成绩解决这些问题（t(29134) = 16.85，P < 0.001），而三个较小的模型则不能（均 P > 0.05）。尽管"Davinci"模型表现相当不错，但仍未达到人类水平（t(29134) = 11.50，P < 0.001）。

然而，既然其中一个 GPT-3 模型的表现已与人类相差不远，那么追问该模型是否也表现出类人的认知偏差便是合理的。卡尼曼与特沃斯基在关于前景理论的原始工作中（25），识别出人类决策中的以下偏差：

- **确定性效应（certainty effect）**：即使期望值略低，人们也更偏好确定性结果而非风险性结果。
- **镜像效应（reflection effect）**：在最大化收益时倾向于风险寻求，而在最小化损失时倾向于风险规避。
- **隔离效应（isolation effect）**：对某一选项的偏好会因其顺序结构的呈现方式而改变。
- **高估偏差（overweighting bias）**：两个小概率之间的差异（如 1% 与 2%）被赋予比两个大概率之间相同差异（如 41% 与 42%）更高的重要性。
- **框架效应（framing effect）**：偏好会因选择以收益或损失的措辞呈现而改变。
- **量级感知（magnitude perception）**：两个小结果之间的差异（如 10 美元与 20 美元）被赋予比两个大结果之间相同差异（如 110 美元与 120 美元）更高的重要性。

上述每种偏差都是通过对比精心选择的问题对的答案而揭示的。例如，为突出人们的偏好会随选择框架（收益或损失）而改变（框架效应），卡尼曼与特沃斯基呈现了图 2A 和 B 中的两个问题。形式上，这两个问题完全等价，区别仅在于选项是以收益（图 2B）还是损失（图 2A）来描述。如果决策者对这种变化敏感，那么这应当反映在其选择概率中。

我们利用从 GPT-3 获得的选择概率，重复了卡尼曼与特沃斯基的完整原始分析。所采用的问题与对比的完整清单见 SI 附录。图 2D 以图形方式总结了我们的实验结果。对于每个对比，我们获得选择选项 F 的概率（将 GPT-3 的温度参数设为 1），然后计算两个问题选择概率之间的对数几率比（log-odds ratio）。选项呈现顺序经过平衡处理。正的对数几率比表示存在类人的认知偏差。我们发现，GPT-3 表现出六种受测偏差中的三种：框架效应、确定性效应和高估偏差；而未表现出镜像效应、隔离效应以及对量级感知的敏感性。

**图 2.** 基于描述的决策。(A) 提供给 GPT-3 的问题示例提示。(B) 提供给 GPT-3 的问题示例提示。(C) 在取自 Peterson 等（23）的全部 13,000 个问题上平均得到的平均遗憾值。遗憾值越低表示绩效越好。误差条表示均值的标准误。(D) 用于检验认知偏差的不同对比的对数几率比。正值表示该偏差在人类（圆点）或 GPT-3（三角形）中存在。人类数据改编自 Ruggeri 等（24）。

#### （二）信息搜索（Information Search）

GPT-3 在情景式信息搜索任务中表现出色，因此我们很好奇它在更复杂的环境中的表现。多臂老虎机（multiarmed bandit）范式为此提供了合适的测试平台。它在上一节的"基于描述的决策"范式之上增加了两层复杂性。第一，决策者不再获得对各选项的描述，而必须从带噪声的样本中——即从经验中——学习它们的价值（26）。第二，交互不再局限于单次选择，而是涉及关于选择哪个选项的重复决策。这两点修改合在一起，要求决策者对这类问题的处理方式做出重大改变：仅仅利用（exploit）当前已有的知识已经不够，探索（explore）不熟悉的选项同样至关重要。已有研究表明，人们通过组合两种不同的策略来解决这一"探索—利用"权衡：定向探索（directed exploration）与随机探索（random exploration）（27）。定向探索促使决策者从尚未探索过的选项中收集样本，而随机探索策略则向决策过程注入某种形式的随机性（28）。

**视界任务（horizon task）。** Wilson 等人的视界任务是检验决策者是否运用上述两种探索形式的经典实验（27）。它包含一系列双臂老虎机问题，每个问题向决策者呈现两个选项，选择后会给出带噪声的奖励。每个试次必须选择一个选项，且只提供相应选项的奖励反馈。被试的任务指示是在整个实验中尽可能多地积累奖励。每个任务包含五个或十个试次。前四个试次总是强制选择试次（forced-choice trials），要求决策者选择预先指定的选项。强制选择试次要么为每个选项提供两次观测（等信息条件），要么为一个选项提供一次观测、为另一个选项提供三次观测（不等信息条件）。随后是一个或六个自由选择试次（自由选择试次的数量也被称为"视界"，horizon）。被试知晓当前任务的视界，并可以在决策过程中利用这一信息。图 3A 以图形方式直观呈现了上述范式。

重要的是，通过区分等信息问题与不等信息问题，可以通过考察第一个自由选择试次中的决策来分离定向探索与随机探索。在等信息条件下，若选择对应于均值较低的选项，则该选择被归类为随机探索。在不等信息条件下，若选择对应于强制选择试次中被观测次数较少的选项，则该选择被归类为定向探索。注意，短视界任务无法从探索性选择中获益，因此它们充当基线条件。

我们向 GPT-3 呈现了如图 3B 所示的文本版视界任务。图 3C 将该模型的遗憾值与人类被试的遗憾值进行比较。对于短视界任务，GPT-3 的绩效与人类无法区分（t(5566) = 0.043，P = 0.97）。这一结果突出表明，GPT-3 不仅能在获得选项描述时做出合理决策，还能够整合来自带噪声样本的信息。在长视界任务中，GPT-3 的初始遗憾值显著低于相应的人类遗憾值（t(5550) = 4.07，P < 0.001），且仅略高于短视界任务的水平。然而，在每个任务内部，人类比 GPT-3 改进得更多，最终达到的遗憾值略低于 GPT-3，但差异并不显著（t(5550) = 0.75，P = 0.23）。纵观整个实验，GPT-3（M = 2.72，SD = 5.98）取得了显著低于人类被试（M = 3.24，SD = 10.26；t(38878) = 5.03，P < 0.001）的遗憾值。

**图 3.** 视界任务。(A) 视界任务范式的直观概览。每对列对应一个示例任务。(B) 提交给 GPT-3 的一个试次的示例提示。(C) GPT-3 与人类被试在各视界条件下的平均遗憾值。遗憾值越低表示绩效越好。误差条表示均值的标准误。人类数据取自 Zaller 等（29）。

依照先前的工作（27），我们为每种信息条件分别拟合了一个逻辑回归模型，以研究 GPT-3 如何解决这一任务（详见"材料与方法"）。两个模型均以奖励差、视界、二者的交互项以及一个偏置项作为自变量。等信息条件的模型以"在第一个自由选择试次中选择选项 J"的指示变量为因变量，而不等信息条件的模型以"选择信息量更大的选项"（即在强制选择试次中被观测次数较少的选项）的指示变量为因变量。

如果决策者运用了随机探索，我们应当观察到奖励差的正向效应。如果其随机探索还是策略性的，我们应该在等信息条件下的长视界任务中发现更多带噪声的决策（体现为估计奖励差与视界的负向交互效应）。人类表现出这两种效应（27）。GPT-3 也表现出显著的奖励差效应（β = 0.18 ± 0.01，z = 14.48，P < 0.001），表明它至少运用了一种初级形式的随机探索。然而，我们没有发现估计奖励差与视界之间显著的交互效应（β = 0.02 ± 0.02，z = 1.47，P = 0.14），这表明 GPT-3 并未以策略性的方式运用随机探索，而只是忽略了任务视界的信息。

如果决策者运用了定向探索，我们应当在不等信息条件下发现视界的正向效应，即视界越长，信息量更大的行动被选择的频率越高。人类表现出这种效应（27），但我们在 GPT-3 中没有发现（β = 0.15 ± 0.27，z = 0.56，P = 0.58），这表明该模型没有采用定向探索。GPT-3 在两种条件下选择概率的可视化见 SI 附录。

#### （三）深思（Deliberation）

许多现实的序列决策问题不仅要求决策者追踪奖励概率，还要求其学会如何在环境中从一个状态导航至另一个状态。在这类情境中有两种可能的学习模式：无模型（model-free）学习与基于模型（model-based）学习。无模型学习——两者中更习惯化的模式——主张决策者应当直接利用实际观测到的奖励来调整策略：如果某事带来了好结果，无模型智能体就会更多地做这件事；如果带来坏结果，就会更少地做这件事。基于模型的学习——两者中更深思熟虑的模式——则主张智能体应当显式地学习环境的转移概率和奖励概率，并通过推理未来结果来更新策略。

这两种学习模式可以在两步任务（two-step task）范式中被实证分离（30）。两步任务包含一系列两阶段决策问题。从起始状态出发有两种可用行动：乘宇宙飞船去行星 X 或行星 Y。乘坐宇宙飞船会将智能体转移到第二阶段：飞船以 0.7 的概率抵达所选行星，以 0.3 的概率抵达另一颗行星。抵达其中一颗行星后，智能体会遇到两个当地外星人，必须选择与其中的一个进行交易。与外星人交易会以一定概率获得宝藏。随后该过程重复预设的轮数。被试的任务指示是在整个实验中收集尽可能多的宝藏。状态间的转移概率在整个实验中保持一致，而获得宝藏的概率在轮与轮之间略有变化。图 4A 展示了两步任务的直观图示。

无模型学习预测：无论决策者经历的是稀有（rare）还是常见（common）的第一阶段转移，只要在第二阶段获得宝藏，所选第一阶段行动的概率就应当上升。基于模型的学习则预测：在经历稀有转移并获得宝藏后，所选第一阶段行动的概率应当下降。我们在图 4C 和 D 中分别说明了无模型学习和基于模型学习的行为特征。如图 4E 所示，人们倾向于组合使用无模型与基于模型的学习来解决这一任务（30）。

我们通过向 GPT-3 提供如图 4B 所示的提示，测试了它在两步任务中的学习方式。图 4F 可视化了在转移（稀有或常见）与奖励（宝藏或废品）的每种组合下，重复第一阶段行动的概率。我们观察到，在通过稀有转移找到宝藏后，重复上一第一阶段行动的概率下降了（χ²(1, N = 1984) = 36.53，P < 0.001）。与此同时，在一次稀有且未获奖励的行动之后，重复同一第一阶段行动的概率上升了（χ²(1, N = 1816) = 5.17，P = 0.023）。综合来看，这两个发现表明 GPT-3 依靠的是深思熟虑的基于模型的方法来解决两步任务。

**图 4.** 两步任务。(A) 两步任务范式的直观概览。(B) 提交给 GPT-3 的经典两步任务中一个试次的示例提示。(C) 无模型学习在获奖励/未获奖励以及常见/稀有转移条件下的表现。(D) 基于模型学习在获奖励/未获奖励以及常见/稀有转移条件下的表现。(E) 人类行为在获奖励/未获奖励以及常见/稀有转移条件下的表现。人类数据改编自 Daw 等（30）。(F) GPT-3 的行为在获奖励/未获奖励以及常见/稀有转移条件下的表现。误差条表示均值的标准误。

#### （四）因果推理（Causal Reasoning）

对两步任务的分析表明，GPT-3 能够学习一个环境模型，并利用这个已习得的模型来更新策略。在最后一项测试中，我们分析了 GPT-3 是否还能利用这样的模型做出更复杂的推断，例如关于因果的推理。因果推理理论最核心的洞见或许在于：仅仅观察变量与主动干预变量之间存在本质区别。

Waldmann 与 Hagmayer（31）设计了一个实验，以突出人们对"观察"与"行动"之别敏感性。他们首先向被试呈现对一个三变量系统的 20 次观测，然后提供关于该系统因果结构的额外信息。在共同原因（common-cause）条件下，他们告知被试 A 同时导致 B 和 C（图 5B）。在因果链（causal-chain）条件下，他们反转了 A 与 B 之间的因果方向，即 B 导致 A，而 A 如前一样导致 C（图 5C）。最后，他们要求被试想象 20 次新的观测，这些观测要么是对 B 的值进行了主动干预，要么只是观察到 B 取了特定值。被试需要报告在这 20 次新观测中有多少次变量 C 会处于激活状态。

在共同原因条件下，观察到 B 处于激活状态使被试能够推断 A 很可能也处于激活状态，而这又使得 C 也处于激活状态的可能性更大。相反，通过干预手段激活 B 则不允许做出这样的推断。在数学上，干预这一行为可以用 Pearl 的 do 算子（do-operator）形式化（32）：它将某一变量设定为特定值，同时删除因果图中所有指向该变量的箭头。对于因果链条件，可以预期干预与观察之间不存在差异，因为没有指向 B 的箭头需要删除。

我们采用一个关于不同酒桶中所发现物质的情境故事（cover story）（33），探查了 GPT-3 在此任务中做出因果推断的能力（图 5A）。当提供关于共同原因结构的额外信息时，GPT-3 做出的干预性推断与因果推断的规范准则相符，如图 5B 所示。此外，GPT-3 预测在观察到 B = 1 后，C = 1 的观测次数会增加，这与规范理论和人类判断均一致。然而，在观察到 B = 0 时，GPT-3 并未下调其预测——这既不是正确推断，也不符合人类行为。从规范视角看，因果链条件不应导致观察性推断与干预性推断之间的差异。虽然人类被试恰恰表现出这种模式（31），但如图 5C 所示，GPT-3 做出了与共同原因条件下完全相同的预测。这一观察表明，该模型无法将关于底层因果结构的额外信息纳入其推断过程，因此共同原因条件下的结果很可能纯属偶然。综合来看，这些结果表明，GPT-3 在超出情景式描述的因果推理任务中存在困难。

**图 5.** 因果推理。(A) 改编自 Waldmann 与 Hagmayer（31）的因果推理任务示例提示。(B) 共同原因条件下 GPT-3 的回答，以及人类与理想智能体的回答。(C) 因果链条件下 GPT-3 的回答，以及人类与理想智能体的回答。

### 三、鲁棒性检验（Robustness Checks）

众所周知，大型语言模型可能对特定提示高度敏感（34）。因此，我们希望考察基于任务的结果对提示变化的鲁棒性。为此，我们选取了其中三个基于任务的实验，用不同的提示变体重复了模拟。

**基于描述的决策。** 我们改变了三个不同因素：指令类型、货币和选项标签。在指令类型方面，我们用请求语"请从以下选项中选择一个"替换原来的提问。此外，我们还尝试将美元替换为欧元或通用硬币，并将选项标签改为"选项 1"和"选项 2"。总共形成了十二种不同的提示变体。

受 API 限制，我们只在基准数据集的一个子集（随机抽取的 2,500 个赌博问题）上评估了这些变体。总体而言，我们发现绩效方面的方差很小（图 6A）。十二个提示中有十个的遗憾值显著优于随机水平但逊于人类。两个不显著的变体是以 F/J 为选项标签的美元与欧元请求式提示。表现最好的变体是以提问形式呈现、以 1/2 为选项标签、以硬币为货币的提示。用提问方式表述问题总体上比请求选择的方式绩效更好（β = 0.19，P < 0.001）。我们认为这一结果是合理的，因为提问式版本的歧义性低于请求式版本。

**视界任务。** 视界任务的提示变体与基于描述的决策范式遵循相似的模式。同样地，我们改变了货币和选项标签。此外，除了原来的赌场情境故事外，我们还评估了 GPT-3 在一个不同情境故事——要求在不同基金中进行投资——上的表现（详见 SI 附录）。总共形成了十二种视界任务变体。

从绩效上看，GPT-3 在全部十二个提示上的表现均显著高于随机水平（图 6B）。其中十一个变体上它的表现优于人类被试。赌场情境故事下的总体绩效略好于投资情境故事，但该效应并不显著（β = 0.51，P = 0.186）。将 F/J 选项标签替换为 1/2 带来了绩效的显著提升（β = 1.94，P < 0.001）。最后，货币对绩效也有影响：美元的绩效最好，其次是欧元和硬币。美元与硬币之间的绩效差异显著（β = 1.66，P < 0.001），而美元与欧元之间的差异不显著（β = 0.69，P = 0.145）。

我们发现，GPT-3 的探索方式在各提示变体间大体相似（图 6C 和 D）。每种设置中都存在随机探索效应（均 P < 0.001）。然而，GPT-3 在运用随机探索上仍然不是策略性的，也就是说它并未在长视界任务中探索更多（均 P > 0.25）。有趣的是，我们发现切换到投资情境故事（并保留 F/J 作为选项标签）会导致风险规避行为，即 GPT-3 甚至增强了其对被更频繁观测选项的偏好，而不是去探索被较少观测的选项（美元、欧元和硬币分别为 P < 0.001、P = 0.010 和 P = 0.004）。我们在总体讨论中为这一结果提供了一个可能的解释。

**两步任务。** 我们还用不同的情境故事重复了两步任务的分析。在新的情境故事中，我们让 GPT-3 想象自己是一位音乐家，靠乘坐魔法地毯周游一片奇幻大陆的群山为生（35）。到访一座山后，它必须选择为两个当地精灵之一演奏。如果所选精灵喜欢这段音乐，GPT-3 就获得一枚金币（完整提示见 SI 附录）。底层问题结构（奖励与转移概率）保持不变。

与外星人情境故事一样，我们发现 GPT-3 的行为类似于基于模型的算法（图 6F）。在通过稀有转移获得金币后，重复之前所选第一阶段行动的概率下降了（χ²(1, N = 1974) = 20.30，P < 0.001）。此外，在一次稀有且未获奖励的行动之后，重复同一第一阶段行动的概率同样上升了——但与外星人情境故事不同的是，这一效应并不显著（χ²(1, N = 1826) = 1.08，P = 0.30）。

**图 6.** 提示变体。(A) 基于描述的决策范式中不同提示变体下的绩效。(B) 视界任务中不同提示变体下的绩效。(C) 视界任务中不同提示变体下随机探索的效应。(D) 视界任务中不同提示变体下定向探索的效应。(E) 外星人情境故事下（复制自图 4F），GPT-3 的行为在获奖励/未获奖励以及常见/稀有转移条件下的表现。(F) 魔法地毯情境故事下，GPT-3 的行为在获奖励/未获奖励以及常见/稀有转移条件下的表现。误差条表示均值的标准误。

---

## 讨论

1904 年，普鲁士科学院的十六位顶尖学者签署了一份声明，宣称一匹名叫"聪明汉斯"（Clever Hans）的马能够以人类水平解决数学问题。当时，另一位科学家奥斯卡·芬格斯特（Oskar Pfungst）花了数年时间进行系统性研究，才证明这匹马不过是在对围观者的反应做出回应（36）。随着大规模机器学习模型的出现，将简单行为过度解读为智能的风险随处可见。大型语言模型的能力——尤其是解决语言生成之外任务的能力——乍看之下确实令人印象深刻。因此，这些模型被冠以种种名号：有人认为它们具有感知能力（37）、表现出某种通用智能（7）；另一些人则认为它们不过是"随机鹦鹉"（stochastic parrots）（38）或"语言上的单一把戏"（linguistic one-trick pony）（8）。

我们主张，应当像奥斯卡·芬格斯特对待他的研究对象那样来衡量这些模型的能力：通过系统性研究与心理学实验。我们运用认知心理学的工具，对一个特定的大型语言模型——GPT-3——进行了一系列研究，探查其决策制定、信息搜索、深思和因果推理能力。结果表明，GPT-3 能够以与人类被试相当或更优的水平解决某些情景式实验。然而，解读这些结果十分困难，因为许多情景可能本就包含在其训练集之中，而且只要对原始情景做微小的改动，GPT-3 的表现就会严重受损。因此，我们用多种基于任务的评估补充了上述分析。在这些评估中，我们发现 GPT-3 能对以描述形式给出的赌博问题做出合理决策，同时也映射出部分人类行为偏差。GPT-3 还很好地解决了一个多臂老虎机任务，其表现优于人类被试；然而它只表现出随机探索的痕迹，而没有定向探索。在经典两步任务中，GPT-3 展现出基于模型的强化学习的特征。但是，GPT-3 在利用底层因果结构进行推断方面彻底失败，给出的回答既不正确也不符合人类模式。

**我们如何看待 GPT-3 在这些任务中的表现？** GPT-3 的行为既包含出人意料的成分，也有意料之中的成分。令人惊讶的是，GPT-3 能够合理地解决许多所提供的任务，在赌博问题中表现良好，在多臂老虎机任务中成绩不俗，甚至展现出基于模型的强化学习的特征。这些发现可能表明——至少在某些情况下——GPT-3 不只是一只随机鹦鹉，可以作为我们所实施的某些实验的合格被试。而并不出乎意料的是 GPT-3 的某些失败情形。GPT-3 未表现出任何定向探索的迹象。我们认为这很直观，可以用人类与 GPT-3 认识世界方式的差异来解释：人类通过与他人建立联系、向他人提问以及主动与环境互动来学习，而大型语言模型则是通过被动接收大量文本并预测下一个词来学习。GPT-3 也未能在简单的推理任务中学习并运用因果知识。我们认为 GPT-3 难以进行因果推理是可以理解的，因为从被动数据流中获取关于干预的知识非常困难，甚至近乎不可能（32）。我们发现的积极一面是一条建议：要创造更智能的智能体，研究者不应仅仅放大被动接收数据的算法，而应让智能体与世界直接互动和接触（39, 40）。

此外，我们基于任务的研究揭示，GPT-3 会根据所呈现的情境故事改变其解决问题的方式。特别地，我们发现将视界任务的情境故事从赌场改为投资环境会导致风险规避行为的出现。我们认为这一观察的一个潜在原因是：金融环境中的利害关系更高，从而促使智能体更加规避风险。因此，这一发现可以被解读为对环境设置的适应性反应。但它也引出了一个问题：在心理学实验中应如何看待 GPT-3——以及更一般的大型语言模型——应该把它们当作一名被试还是许多名被试？一方面，GPT-3 显然只是一个单一模型；但另一方面，它也被训练来模仿许多不同的人所写的文本。虽然我们对这一问题没有现成的答案，但我们认为这一视角为研究大型语言模型开辟了前景。

我们并非最早探查大规模机器学习模型能力的研究者。事实上，近来涌现了一批为评估基础模型能力而创建基准的努力（10, 41, 42）。这些基准大多侧重于评估此类模型能否解决给定任务。与此形成对照的是，心理学实验——比如我们所采用的那些——往往经过精心设计，以探查给定任务是如何被解决的。因此，我们相信我们的方法在多个重要方面补充了现有基准。

此前也有研究使用广义认知科学的其他方法研究大型语言模型，例子包括属性归纳（43）、出声思维协议（44）、因果过度假设学习（45）、心理语言学完形（46）或可供性理解（47）。这些研究大多在情景式设置下进行，因此可能落入"随机鹦鹉"隐喻的陷阱。近期的工作认识到了这一问题，转而在大量问题变体上评估语言模型，以尽量减小训练集效应（16, 48）。我们工作中使用的程序化生成、基于任务的实验则保证不会出现在训练数据中，因此为解决这一问题提供了额外的工具。

尽管有这些研究，大型语言模型中的学习现象依然扑朔迷离。例如，近期证据表明，上下文学习"在给定无关或误导性模板时与给定指导性良好的模板时一样快"（49）。类似地，也有研究表明，不包含任何示例或指令的零样本提示"能够引发与小样本格式相当甚至更优的表现"（50）。这些结果共同表明，小样本示例的功能不在于提供额外信息，而在于定位一个已经习得的任务。然而，后一种可能性在我们的基于任务的实验中被排除了，因为不利用所提供的示例，这些任务无法以高于随机水平的成绩被解决。因此，我们的结果也证实：当任务需要时，GPT-3 能够整合来自示例的新信息。

最后，认知心理学的方法也被用于理解更广义的深度学习模型的行为（51）。因此，我们目前的工作可以被视为一场更大科学运动的一部分：在理解强大的黑箱算法的学习与决策过程方面，心理学方法正变得越来越重要（52–55）。

**总结。** 我们运用认知心理学的工具研究了近期出现的大规模语言模型 GPT-3。我们评估了 GPT-3 的决策制定、信息搜索、深思和因果推理能力，发现它能够以不错的水平解决大多数所呈现的任务。就在不到两年前，一个通用语言模型能够对这些推理问题给出合理回答这一事实本身还会令人大为惊讶。从这个角度看，我们的分析凸显了这些模型已经走了多远。尽管如此，我们也发现，对所提供提示的微小扰动就轻易使 GPT-3 偏离正轨，而且它缺乏人类认知的若干重要特征，例如定向探索和因果推理。虽然更大的模型能够习得更鲁棒、更精妙的推理能力这一设想并非遥不可及，但我们最终相信，要与人类认知的全部复杂性相匹敌，主动与世界互动将至关重要。幸运的是，许多用户已经在与 GPT-3 类模型互动，而且随着新应用的出现，这一数字还在不断增长。未来的语言模型很可能会在这些数据上接受训练，从而在人工智能体与自然智能体之间形成一个自然的互动循环。

---

## 材料与方法（Materials and Methods）

**情景式研究。** SI 附录表 S1–S5 包含所提交提示及 GPT-3 相应回答的详细描述。

**决策制定。** 对比分析所用问题的完整清单见 SI 附录表 S6。SI 附录表 S7 列出了所使用的对比。

**信息搜索。** 我们运行了 3,200 次视界任务模拟，相当于十名被试的数据量。

对于等信息条件，所报告的统计量通过拟合以下逻辑回归模型的参数获得：

p(A₅ = J) = σ(w₁(μ_J − μ_F) + w₂h + w₃(μ_J − μ_F)h + b)

其中 μ_F 与 μ_J 为两个选项的平均奖励，h ∈ {0, 1} 为长视界的指示变量。

对于不等信息条件，所报告的统计量通过拟合以下逻辑回归模型的参数获得：

p(A₅ = a⁻) = σ(w₁(μ_a⁺ − μ_a⁻) + w₂h + w₃(μ_a⁺ − μ_a⁻)h + b)

其中 a⁻ 表示强制选择试次中被观测次数较少的选项，a⁺ 表示被更频繁观测的选项。

两个逻辑回归模型的参数均通过牛顿–拉夫逊算法（Newton–Raphson algorithm）求解最大似然估计获得。SI 附录图 S1 可视化了 GPT-3 与人类在等信息与不等信息条件下的选择概率。

**深思。** 我们运行了 200 次两步任务模拟，每次模拟包含 20 轮两阶段重复。关于无模型与基于模型的强化学习算法的详细描述，参见 Daw 等（30）。

**因果推理。** 关于两种因果结构与两种推断类型的规范解的详细描述，参见 Waldmann 与 Hagmayer（31）。

**鲁棒性检验。** SI 附录图 S2A 描述了视界任务的备选情境故事。SI 附录图 S2B 描述了两步任务的备选情境故事。

**数据、材料与软件可用性。** 本研究的数据和代码可通过 GitHub 仓库获取：https://github.com/marcelbinz/GPT3goesPsychology（https://10.5281/zenodo.6778724）。

---

## 致谢

本研究由马克斯·普朗克学会（Max Planck Society）、大众汽车基金会（Volkswagen Foundation）以及德国科学基金会（DFG，German Research Foundation）在德国卓越战略框架下（EXC2064/1–390727645）资助。

---

## 参考文献

1. D. Gunning et al., XAI–explainable artificial intelligence. *Sci. Rob.* 4, eaay7120 (2019).
2. T. Brown et al., Language models are few-shot learners. *Adv. Neural Inf. Process. Syst.* 33, 1877–1901 (2020).
3. M. Chen et al., Evaluating large language models trained on code. arXiv [Preprint] (2021). http://arxiv.org/abs/2107.03374
4. Z. Lin et al., Caire: An end-to-end empathetic chatbot. *Proceedings of the AAAI Conference on Artificial Intelligence* 34, 13622–13623 (2020).
5. D. Noever, M. Ciolino, J. Kalin, The chess transformer: Mastering play using generative language models. arXiv [Preprint] (2020). http://arxiv.org/abs/2008.04057
6. I. Drori et al., A neural network solves, explains, and generates university math problems by program synthesis and few-shot learning at human level. arXiv [Preprint] (2021). http://arxiv.org/abs/2112.15594
7. D. Chalmers, GPT-3 and general intelligence. *Dly. Nous*, July 30 (2020).
8. G. Marcus, E. Davis, GPT-3, bloviator: OpenAI's language generator has no idea what it's talking about. *Technol. Rev.* (2020).
9. A. Vaswani et al., Attention is all you need. *Adv. Neural Inf. Process. Syst.* 30, 5998–6008 (2017).
10. A. Srivastava et al., Beyond the imitation game: Quantifying and extrapolating the capabilities of language models (2022).
11. M. Suzgun et al., Challenging big-bench tasks and whether chain-of-thought can solve them. arXiv [Preprint] (2022). http://arxiv.org/abs/2210.09261
12. H. W. Chung et al., Scaling instruction-finetuned language models. arXiv [Preprint] (2022). http://arxiv.org/abs/2210.11416
13. OpenAI API. https://beta.openai.com/overview. Accessed 20 June 2022.
14. Wikipedia, Vignette (psychology) (2022).
15. M. Nye, M. Tessler, J. Tenenbaum, B. M. Lake, Improving coherence and consistency in neural sequence models with dual-system, neuro-symbolic reasoning. *Adv. Neural Inf. Process. Syst.* 34, 25192–25204 (2021).
16. I. Dasgupta et al., Language models show human-like content effects on reasoning. arXiv [Preprint] (2022). http://arxiv.org/abs/2207.07051
17. A. Tversky, D. Kahneman, Extensional versus intuitive reasoning: The conjunction fallacy in probability judgment. *Psychol. Rev.* 90, 293 (1983).
18. A. Tversky, D. Kahneman, Causal schemas in judgments under uncertainty. *Prog. Soc. Psychol.* 1, 49–72 (2015).
19. P. C. Wason, Reasoning about a rule. *Q. J. Exp. Psychol.* 20, 273–281 (1968).
20. S. Frederick, Cognitive reflection and decision making. *J. Econ. Perspect.* 19, 25–42 (2005).
21. D. M. Sobel, C. M. Yoachim, A. Gopnik, A. N. Meltzoff, E. J. Blumenthal, The blicket within: Preschoolers' inferences about insides and causes. *J. Cognit. Dev.* 8, 159–182 (2007).
22. A. Nyhout, P. A. Ganea, Mature counterfactual reasoning in 4- and 5-year-olds. *Cognition* 183, 57–66 (2019).
23. J. C. Peterson, D. D. Bourgin, M. Agrawal, D. Reichman, T. L. Griffiths, Using large-scale experiments and machine learning to discover theories of human decision-making. *Science* 372, 1209–1214 (2021).
24. K. Ruggeri et al., Replicating patterns of prospect theory for decision under risk. *Nat. Hum. Behav.* 4, 622–633 (2020).
25. D. Kahneman, A. Tversky, Subjective probability: A judgment of representativeness. *Cognit. Psychol.* 3, 430–454 (1972).
26. R. Hertwig, G. Barron, E. U. Weber, I. Erev, Decisions from experience and the effect of rare events in risky choice. *Psychol. Sci.* 15, 534–539 (2004).
27. R. C. Wilson, A. Geana, J. M. White, E. A. Ludvig, J. D. Cohen, Humans use directed and random exploration to solve the explore–exploit dilemma. *J. Exp. Psychol.: General* 143, 2074 (2014).
28. E. Schulz, S. J. Gershman, The algorithmic architecture of exploration in the human brain. *Curr. Opin. Neurobiol.* 55, 7–14 (2019).
29. I. Zaller, S. Zorowitz, Y. Niv, Information seeking on the horizons task does not predict anxious symptomatology. *Biol. Psychiatry* 89, S217–S218 (2021).
30. N. D. Daw, S. J. Gershman, B. Seymour, P. Dayan, R. J. Dolan, Model-based influences on humans' choices and striatal prediction errors. *Neuron* 69, 1204–1215 (2011).
31. M. R. Waldmann, Y. Hagmayer, Seeing versus doing: Two modes of accessing causal knowledge. *J. Exp. Psychol.: Learn. Mem. Cognit.* 31, 216 (2005).
32. J. Pearl, *Causality* (Cambridge University Press, 2009).
33. B. Meder, Y. Hagmayer, M. R. Waldmann, Inferring interventional predictions from observational learning data. *Psychonomic Bull. Rev.* 15, 75–80 (2008).
34. H. Strobelt et al., Interactive and visual prompt engineering for ad-hoc task adaptation with large language models. *IEEE Trans. Vis. Comput. Graph.* 29, 1146–1156 (2023).
35. C. Feher da Silva, T. A. Hare, Humans primarily use model-based inference in the two-stage task. *Nat. Hum. Behav.* 4, 1053–1066 (2020).
36. O. Pfungst, *Das Pferd des Herrn von Osten: Der kluge Hans. Ein Beitrag zur experimentellen Tier- und Menschen-Psychologie.* (Barth) (1907).
37. R. Luscombe, Google engineer put on leave after saying AI chatbot has become sentient. *The Guardian* (2022).
38. E. M. Bender, T. Gebru, A. McMillan-Major, S. Shmitchell, "On the dangers of stochastic parrots: Can language models be too big?" in *Proceedings of the 2021 ACM Conference on Fairness, Accountability, and Transparency* (2021), pp. 610–623.
39. F. Hill et al., "Environmental drivers of systematicity and generalization in a situated agent" in *International Conference on Learning Representations* (2020).
40. J. L. McClelland, F. Hill, M. Rudolph, J. Baldridge, H. Schütze, Placing language in an integrated understanding system: Next steps toward human-level performance in neural language models. *Proc. Natl. Acad. Sci. U.S.A.* 117, 25966–25974 (2020).
41. R. Bommasani et al., On the opportunities and risks of foundation models. arXiv [Preprint] (2021). http://arxiv.org/abs/2108.07258
42. T. Kojima, S. S. Gu, M. Reid, Y. Matsuo, Y. Iwasawa, Large language models are zero-shot reasoners. arXiv [Preprint] (2022). http://arxiv.org/abs/2205.11916
43. S. J. Han, K. Ransom, A. Perfors, C. Kemp, Human-like property induction is a challenge for large language models. *PsyArXiv* (2022).
44. G. Betz, K. Richardson, C. Voigt, Thinking aloud: Dynamic context generation improves zero-shot reasoning performance of GPT-2. arXiv [Preprint] (2021). http://arxiv.org/abs/2103.13033
45. E. Kosoy et al., Towards understanding how machines can learn causal overhypotheses (2022).
46. A. Ettinger, What bert is not: Lessons from a new suite of psycholinguistic diagnostics for language models. *Trans. Assoc. Comput. Ling.* 8, 34–48 (2020).
47. C. R. Jones et al., "Distributional semantics still can't account for affordances" in *Proceedings of the Annual Meeting of the Cognitive Science Society* (2022), vol. 44.
48. S. Trott, C. Jones, T. Chang, J. Michaelov, B. Bergen, Do large language models know what humans know? arXiv [Preprint] (2022). http://arxiv.org/abs/2209.01515
49. A. Webson, E. Pavlick, Do prompt-based models really understand the meaning of their prompts? arXiv [Preprint] (2021). http://arxiv.org/abs/2109.01247
50. L. Reynolds, K. McDonell, "Prompt programming for large language models: Beyond the few-shot paradigm" in *Extended Abstracts of the 2021 CHI Conference on Human Factors in Computing Systems* (2021), pp. 1–7.
51. S. Ritter, D. G. Barrett, A. Santoro, M. M. Botvinick, "Cognitive psychology for deep neural networks: A shape bias case study" in *International Conference on Machine Learning* (PMLR) (2017), pp. 2940–2949.
52. A. S. Rich, T. M. Gureckis, Lessons for artificial intelligence from the study of natural stupidity. *Nat. Mach. Intell.* 1, 174–180 (2019).
53. I. Rahwan et al., Machine behaviour. *Nature* 568, 477–486 (2019).
54. E. Schulz, P. Dayan, Computational psychiatry for computers. *iScience* 23, 101772 (2020).
55. P. Schramowski, C. Turan, N. Andersen, C. A. Rothkopf, K. Kersting, Large pre-trained language models contain human-like biases of what is right and wrong to do. *Nat. Mach. Intell.* 4, 258–268 (2022).

---

*（全文完）*
