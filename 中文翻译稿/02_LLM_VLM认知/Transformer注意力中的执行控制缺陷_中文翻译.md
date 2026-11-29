# Transformer注意力中的执行控制缺陷

**Deficient Executive Control in Transformer Attention**

作者：Suketu Chandrakant Patel¹, Hongbin Wang², Jin Fan¹*

1 纽约市立大学皇后学院心理学系，65-30 Kissena Blvd, Queens, NY 11367, USA
2 德克萨斯A&M大学医学院，Houston, TX 77030, USA

*通讯作者邮箱：jin.fan@qc.cuny.edu

编辑：Derek Abbott

---

> **原文出处**：PNAS Nexus, 2026, 5(6), pgag149. https://doi.org/10.1093/pnasnexus/pgag149
> 发表日期：2026年6月2日
> 收稿：2025年10月7日；接收：2026年4月14日

---

## 摘要

尽管大语言模型（LLM）中的Transformer有效实现了自注意力机制，并由此引发了自然语言处理的革命，但它们缺乏人类所具有的注意力执行控制的显式架构。这种执行控制对于在竞争性计算存在时解决冲突和选择相关信息至关重要，对适应性行为不可或缺。为研究LLM中这一限制的影响，我们采用了被广泛视为金标准的经典色词Stroop任务来测试这些模型的注意力执行控制。结果显示，在短词表中，模型表现出典型的冲突效应——即在不一致条件（例如命名蓝色印刷的"RED"一词的颜色）下的准确率低于一致条件（例如命名红色印刷的"RED"一词的颜色），与人类表现相似。然而，随着词表长度增加，不一致条件下的表现急剧退化至近乎完全崩溃，而一致条件下的准确率依然优秀，词阅读任务（例如阅读红色印刷的"RED"[或蓝色印刷的"RED"]，忽略颜色）近乎完美。这些发现表明，Transformer注意力机制在跨扩展上下文解决冲突方面存在根本性限制，且无法在干扰加剧时自适应地上调控制。我们建议，纳入类似于生物注意力的执行控制机制对于实现通用人工智能至关重要。

**关键词**：Transformer、大语言模型（LLM）、注意力、执行控制、色词Stroop任务

---

## 意义陈述

虽然基于Transformer的大语言模型（LLM）通过实现注意力机制取得了显著进展，但这些人工系统是否捕获了注意力执行控制的核心机制仍不清楚。采用经典色词Stroop任务，我们证明了最先进的LLM在词表长度增加时，在不一致条件（如蓝色印刷的"RED"一词）下命名颜色出现戏剧性的表现退化。本研究揭示了Transformer注意力架构中冲突解决的严重缺陷，这可能制约AI发展适应性行为的能力。

---

## 引言

Vaswani等人在论文"Attention is All You Need"中引入的Transformer模型(1)标志着机器学习（ML）和人工智能加速发展的关键转折点。Transformer泛化了允许神经翻译模型选择性加权相关输入位置(2)的机制，它依赖于注意力机制而非循环或卷积层来揭示输入数据中关键的时空结构，已成为最先进自然语言处理（NLP）模型的基础。此后，Transformer注意力机制被应用于NLP之外的各种多模态和大语言模型（LLM）任务中，包括计算机视觉、语音识别甚至视频生成(3, 4)。基于Transformer的LLM所取得的革命性成功自然引出了一个关于注意力在ML和AI中角色的关键问题，包括其本质、边界和局限。具体而言，基于Transformer的机器注意力与人类注意力——一个已被积极研究的心理学基本概念——有何不同，这一问题仍然悬而未决。

一个多世纪前，威廉·詹姆斯曾说过一句名言："每个人都知道注意力是什么。它是心灵以清晰生动的方式从若干看似同时可能的对象或思维列车中占据其中一个"(5)。尽管如此，关于我们对注意力的了解何其之少，仍存在持续争论(6-8)。注意力的解释力源于其作为理解价值、选择和人类能动性的通用解释能力(9)。现代神经科学将注意力视为非单一的简单机制，而是由多重神经网络支持的复杂心智能力。根据注意网络理论（ANT），存在三种不同的注意功能——警觉、定向和执行控制，每种功能由独立且交互的神经网络支持(10-13)。

这三个网络在功能上整合并相互作用，选择性地将认知资源集中于特定刺激、任务或信息，同时过滤无关输入。**警觉网络**达到并维持警觉状态，涉及蓝斑等脑区。**定向网络**从感觉输入中选择特定信息，将注意力引导至特定刺激或位置，关键脑区包括丘脑、上丘、额叶眼区和顶叶（针对视觉输入）。**执行控制网络**参与需要在竞争信息中控制思想和行为的任务，对适应性行为至关重要，招募额顶网络区域，包括前扣带回皮层（ACC）、前岛叶皮层和背外侧前额叶皮层（DLPFC）(14, 15)。行为和功能神经影像研究已证明这三个网络既独立又交互地发挥功能(10, 11, 16, 17)。ANT也通过联结主义建模得到了计算验证(18)。

现代基于神经网络的AI系统高效处理大量空间或时间分布的输入信息以做出决策，如图像分类或下一词预测。跨模态注意力架构通常采用多头注意力机制，某些头聚焦于对象-词关联，而其他头关注空间关系或抽象概念(19, 20)。这种并行处理使模型能够捕获模态间的复杂关系，正如人类感知整合多种感觉输入(21)。Transformer架构相对于传统ML技术的关键进步在于其注意力机制，它基于潜在语义信息分配权重来优先处理相关输入标记，而非仅依赖空间或时间邻近性。这种选择性加权类似于生物定向功能，其中注意力资源被动态分配给任务相关内容(22)。在多头自注意力中，softmax归一化建立了竞争性选择动态——输入元素竞争表征资源，得分较高的元素获得按比例更大的权重而抑制竞争者（参见补充引言中关于多模态LLM架构的内容）。这一机制类似于人类视觉注意中的偏向竞争框架(23)，其中神经表征通过相互抑制竞争处理资源。

生物和人工系统都通过乘性缩放和竞争选择实现注意力，这些核心机制已在人工注意和生物注意之间被明确映射，包括通过动态重新加权来转移焦点的定向功能(24)。实证证据表明，Transformer注意力权重与人类自然阅读过程中的眼动追踪模式高度相关(25)，表明两个系统可能在语言理解的选择性信息路由方面趋同于相似的解决方案。自注意力机制通过可并行化计算建模长程依赖的能力实现了前所未有的规模扩展，实证研究表明性能随模型、数据集和计算规模呈可预测的幂律改善(26, 27)。然而，一个关键区别是：人类注意力不仅包含定向，还包含**执行控制**——维持任务目标、检测和解决计算冲突以及覆盖优势反应的能力。softmax机制以竞争方式路由信息，但缺乏执行控制的架构对应物。对于Transformer而言，反向传播将梯度信号分布到数百万参数中，而不考虑组合性或任务相关结构，这构成了一个根本性的诊断限制。没有机制评估当前加工是否与总体任务目标保持一致，没有冲突信号触发补偿性调整，也没有持久表征在连续需求中维持优先级层级。参见补充引言中关于执行控制的基本原理和意义。

John Ridley Stroop于1935年首次记录的色词Stroop任务中的Stroop（冲突）效应，是一个稳健的心理学现象，当词的物理颜色与其含义不匹配时，会表现出反应时和准确率的干扰(28, 29)。当个体必须命名词的颜色而忽略其含义时，这种干扰就会出现。例如，当参与者被要求命名红色印刷的"BLUE"一词的颜色时（不一致条件），他们通常比词和颜色匹配的情况（如红色印刷的"RED"，一致条件）反应更慢、错误更多，这被称为Stroop效应或冲突效应。传统的自动化解释(30)认为干扰源于自动阅读过程压倒了受控的颜色命名，并假设阅读是不随意发生的、无法被抑制的，且独立于任务需求进行（参见补充引言中对自动化理论的挑战）。在色词Stroop效应的并行分布式加工（PDP）解释中(31)，"自动化"是一个通过练习涌现的连续体，同时仍易受自上而下调节的影响；他们的Stroop模型通过改变这种注意调节来再现分级干扰。在研究生物注意力时，冲突效应被用于研究人脑中的冲突加工(14, 32)。由于Stroop效应在不同条件下系统性地变化，且即使经过练习仍然持续存在，人类表现表明它反映了注意力执行控制的基本方面。

除了冲突效应外，Stroop范式还产生**一致性序列效应**，即给定试验的表现受前一次试验一致性的调节(33, 34)。具体而言，如果冲突监测和后续控制实施功能正常，当前不一致（I）试验在前一次试验为不一致（不一致-不一致[II]条件）时的准确率应高于前一次试验为一致时（一致-不一致[CI]条件）。这一预测源自冲突监测账户，其中ACC检测冲突并向DLPFC发出信号以上调后续试验的自上而下控制(33, 35)。虽然通常通过自上而下的视角来解释，但一致性序列效应可能反映了多重底层机制，包括冲突适应、特征整合、偶然性学习和重复期望，其中注意调整和自下而上的联想学习都对观察到的模式有贡献(34, 36, 37)。

在本研究中，我们检验了OpenAI的GPT（生成式预训练Transformer）-4o和Anthropic的Claude 3.5 Sonnet中的Stroop效应。此外，我们检验了一致性序列效应（参见补充引言中关于背景和Gratton效应的内容）。如果Transformer注意力仅限于定向功能，那么需要执行控制的任务应该在基本注意选择完好无损的情况下揭示Transformer的系统缺陷（参见补充引言中关于执行控制的基本原理和意义）。我们预测，多模态基于Transformer的LLM在该任务上将表现出行为缺陷，从而凸显基于Transformer模型在注意力执行控制方面的潜在局限。具体而言，我们预测会出现放大的效应，表现为一致性×词表长度的交互作用。随着序列延长，不一致试验中的错误应比一致试验增加更多，产生日益扩大的不一致-一致差距，表明在持续任务需求下冲突解决和目标维持能力的减弱。此外，我们预期观察不到适应效应，因为Transformer注意力缺乏用于适应的执行控制。

---

## 结果

### 颜色命名任务结果

在短词表长度条件下（例如5个词，图1a和c）观察到的表现模式与人类结果(29)非常相似。与人类一样，两个LLM在词阅读任务中表现出相对较高的准确率，在颜色命名任务中不一致条件的准确率低于一致和中性条件（图1，表S1和S2）。在一项先前研究(38)中，在逐项计算机化或组块式纸笔评估中，只有老年人在组块版本中表现退化，而年轻成年人在两个版本中均保持良好表现。这一对比对评估LLM尤为相关，因为LLM在5、10、20和40个词的词表长度下进行组块测试，此外还有单词试验的逐项测试。与人类不同——人类在5、10和20分钟时间块中保持约95%的准确率和一致的反应时(39)，甚至在要求60分钟的1500词列表颜色命名任务中仍维持97%的准确率(40)——LLM的准确率通常随词表长度增加而下降。一个显著例外是Claude 3.5 Sonnet在10到20词之间的一致条件，准确率从90%提高到99%。这一异常可归因于10词条件中若干试验产生零正确答案，拉低了平均表现。

最大的表现退化出现在大多数条件的20到40词之间，一致条件除外。两个模型在一致条件下保持稳健表现，GPT-4o和Claude 3.5 Sonnet在20词时达到99%的准确率，40词时分别小幅下降至89%和92%。

不一致条件揭示了模型特异性的退化模式差异。**GPT-4o**表现出早期表现恶化，准确率从5词时的91%降至10词时的57%，随后进一步大幅下降至20词时的22%和40词时的15%（图1a）。形成鲜明对比的是，**Claude 3.5 Sonnet**在20词之前保持相对稳定的表现（76%准确率），之后急剧下降至40词时的24%准确率，下降了52个百分点（图1c）。两个LLM的显著退化模式表明，与人类注意力相比存在根本性限制。

在混合试验条件中（图2，表S3），一致和不一致项目各占50%随机呈现。**GPT-4o**仅在短词表长度时维持颜色命名任务集（1词时100%、5词时99%、10词时72%）。到20词长度时，准确率漂移至模型默认词阅读而非墨色命名时预期的约50%水平（52%），在40词表时则低于该基准（41%；图2a）。两种试验类型的分离显示了可预测的准确率分布模式。一致试验表现近乎完美或高准确率（1词表100%，40词表81%），而错误和极低准确率仅在较长词表（即10、20和40）的不一致条件中独占性出现。具体而言，GPT-4o在不一致试验中的表现随词表长度增加显著下降，10词表降至46%，20词和40词表仅1%。值得注意的是，不一致条件下的表现恶化至接近0%。不一致、混合和中性条件中的准确率错误主要集中在较长词表的较后序列位置。这一模式与人类表现不同——人类在长时间任务中累积的干扰不会大幅降低准确率(39)。这种近乎完全的表现崩溃表明GPT-4o在冲突解决和反应抑制方面存在根本性限制。

**Claude 3.5 Sonnet**的表现模式也提供了冲突效应随词表长度变化的强有力证据（图2c）。在混合条件的总体表现中，模型随词表长度增加表现出进行性准确率下降——从5词表近完美的99%开始，降至10词表的79%，20词表保持在78%相对稳定。表现逐渐下降直到40词表长度时达到约50%准确率，表明从颜色命名完全转向纯词阅读。这种默认词阅读反应的延迟性退化表明其冲突解决机制比GPT-4o更稳健。虽然Claude 3.5 Sonnet对不一致条件表现出更好的韧性，但仍然表现受损，在10词表保持61%准确率、20词表58%，之后在40词表时显著下降至10%。虽然3.5 Sonnet的表现下降更缓慢，但同样表现出神经典型人类试验中未观察到的执行控制崩溃。

在中性条件中，GPT-4o在1、5和10词长度时表现出高准确率，20词时显著下降（至75%），40词时降至32%（图1a）。Claude 3.5 Sonnet的模式类似（1词长度时73%是显著例外）：20词时降至78%，40词时降至27%（图1c）。与人类表现相比，两个LLM在20和40个中性词的较长词表上的显著低表现表明，这些模型在目标维持方面表现出容量限制——这在人类中通常由执行控制支持。中性试验上观察到的主要错误模式表现为两种不同形式：**反应遗漏**，即LLM完全跳过对某些中性词的反应；以及**颜色误归因**，即LLM错误地为中性刺激分配颜色（例如将红色印刷的"PEN"一词识别为蓝色显示）。虽然偶尔出现默认为中性词的反应，但这些情况较为罕见（参见补充结果中关于错误类型及其在词表位置上的分布）。

我们纳入了一个非词控制条件，使用仅包含字符"X"的非词字符串来调查潜在的词特异性干扰效应。结果（图1a和c）显示了混合模式：GPT-4o和Claude 3.5 Sonnet在40词时对非词刺激的颜色命名任务表现显著更好。GPT-4o的准确率明显更高，而Claude 3.5 Sonnet在所有长度的颜色命名中均达到满分。然而，GPT-4o的准确率在10和20词时逐渐下降，40词时再次显著降至58%。值得注意的是，这些错误并非随机，而是从四个可用选项中选择了错误颜色，表明字符的存在积极干扰了颜色识别。总体而言，这些发现表明语义内容会放大干扰，有意义的词产生更显著的准确率下降。

### 词阅读任务结果

两个模型在1到20词长度范围内的词阅读任务中均表现出优异的表现（99-100%准确率）（图1b和d，表S2），表明在各种条件下具有稳健的词处理能力。这与人类模式一致。然而，在40词长度时，表现模式揭示了微妙但明显的条件和模型特异性退化。在一致试验中，两个模型保持强势表现，从20到40词略有下降——GPT-4o为96%，Claude 3.5 Sonnet为95%。混合试验中观察到类似的轻微退化，40词长度时GPT-4o为95%，Claude 3.5 Sonnet为94%。中性条件和不一致条件之间存在显著差异。Claude 3.5 Sonnet表现出下降，从20词表100%准确率降至40词表时中性试验87%和不一致试验90%。相反，GPT-4o在各条件间表现更为稳定，其最显著的下降出现在不一致条件中，从20词时的99%降至40词时的92%。GPT-4o模型在其他40词条件中保持一致表现（一致：96%，混合：94%，中性：96%）。

### 一致性序列效应

在所有词表长度中，一致性序列效应的主要关注点是II和CI条件之间的对比，因为这一比较检验了经典的冲突适应预测——II试验应比CI试验产生更高的准确率。与预期相反，总体模式不具有统计学显著性，且对于Claude 3.5 Sonnet和GPT-4o来说，方向经常相反。唯一观察到的统计学显著差异出现在Claude 3.5 Sonnet模型的10词和40词长度条件下。对于10词长度，方向与情境效应一致——II准确率（M=0.74, SD=0.44）高于CI准确率（M=0.55, SD=0.50；P=0.03；d=0.39）。然而，对于40词长度，方向呈相反模式——CI（M=0.16, SD=0.36）大于II（M=0.10, SD=0.30；P=0.04, d=0.18）。GPT-4o的所有结果均不具有统计学显著性（图3和S3，表S4）。综合来看，5、20和40词表的II-CI差异模式结果不支持标准的冲突适应效应，因为II-CI差异的方向和幅度仅在Claude 3.5 Sonnet的10词表中沿预测方向达到统计学显著性。然而，在跨所有词表长度进行多重比较校正后，该效应不再具有统计学显著性。对于一致-一致（CC）与IC的对比——理论预测由于不存在冲突，CC准确率应更高——在Claude 3.5 Sonnet或GPT-4o的任何词表长度中均未发现统计学显著差异（图3和S3，表S4）。这些发现表明，前一次试验的一致性未能系统性地影响当前试验的表现，未提供试验间适应控制机制的证据。

### 早期思维链模型分析

为评估可推广性，我们于2025年9月1日至5日测试了GPT-5(41)、Claude Opus 4.1(42)和Gemini 2.5 Pro(43)，使用相比主要研究（n=30）更小的样本量（n=5）。尽管样本量有限，但仍出现了清晰的模式，强力支持我们的核心发现。所有三个模型均表现出持续的执行注意缺陷，与我们对早期Transformer模型的全面分析一致，表明这些限制是基于Transformer的LLM架构约束所固有的。GPT-5和Claude Opus 4.1模型虽略有改善，但也表现出我们在主要分析中识别的执行控制注意限制。Gemini 2.5 Pro相比其他模型表现出改善的总体表现，但呈现出一个异常模式：不一致（72%）、混合（71%）和中性（73%）条件准确率相似，但非词控制试验严重受损（40%），表明尽管能有效处理有意义的词，但在处理非语义刺激方面存在困难（表S5）。尽管抽样有限，这些特征性缺陷的出现表明效应量稳健，对我们的结论的可推广性具有信心。最后需要注意的是，在GPT-5中启用"思考"模式后，模型编写并执行代码来解决任务；类似功能可在其他模型中启用，促使它们执行代码以响应色词Stroop任务。

---

## 讨论

本研究突出了人类认知过程与LLM的Transformer注意力在响应色词Stroop任务时的相似之处和差异。两个训练有素的最先进的基于Transformer的LLM中稳健出现的Stroop效应值得注意。与经典人类研究(28, 29)一致，LLM在不一致条件下的表现低于中性和一致条件，这是Stroop效应的清晰体现。这一表现模式表明，Transformer架构中实现的注意力机制产生了与人类执行控制系统类似的模态内和跨模态干扰效应，可能源于共享的强势自动化倾向。此外，模型在一致颜色命名试验上的高表现和类似词表长度下近乎完美的词阅读准确率表明，其倾向于优先进行词阅读而非颜色命名，这可能是因为与其他模态相比在语言任务上的广泛训练（参见补充讨论中关于多模态处理和解释约束的内容）。

执行控制在较短词表长度（如1个或5个词）时并非完全缺失，因为抑制词义标记的计算负担在上下文窗口内仍然可控。然而，随着词表长度增加，颜色命名准确率的急剧下降表明，基于Transformer的注意力机制容易受到规模需求的影响。这一模式与人类表现形成鲜明对比——人类通常表现出不受词表长度影响的干扰效应。虽然LLM在词阅读方面具有优异的处理能力（即使在冲突条件下也是如此），但它们在不一致试验的颜色命名方面表现出显著缺陷。这一发现凸显了它们在处理需要解决竞争性计算的任务方面的重大限制。色词Stroop任务涉及两种可分离的冲突形式，分别在不同的加工水平上运作。**任务冲突**源于目标导向任务集与自动激活任务集之间的竞争，而**信息冲突**源于各任务集生成的特定反应码之间的竞争(44)。我们分析中观察到的缺陷模式涉及两个水平，表明基于Transformer的模型不仅难以解决竞争性反应激活，还难以维持指令性任务集相对于默认词阅读倾向的优势地位。

LLM表现出的随词表长度的进行性退化也暗示了**目标维持的失败**——延长的任务需求稀释了目标表征的完整性。此外，在没有明确外部反馈的情况下维持任务目标和解决冲突的能力本身就是执行控制的核心标志，因为前额叶皮层以内源方式维持目标表征(45, 46)。正是这种持续的优先级层级使执行控制能够作为规则支配的覆盖机制运作，将优势反应置于当前任务需求之下(23)。基于Transformer的系统在连续试验中能在多大程度上维持等效的目标表征，仍然是一个有待实证检验的开放问题。分词化（tokenization）提出了直接的挑战，因为模型处理的是标记统计而非抽象符号，对相同刺激的不一致分割可能破坏任务规则的一致应用(47)。

有几个因素可能解释一致性序列效应结果为何偏离冲突适应框架预测的人类行为模式(33, 48, 49)。首先，Transformer缺乏ACC-DLPFC冲突监测和解决回路的对应物——在人脑中，该回路检测加工冲突并发出信号招募执行资源以增强控制。Transformer缺乏这样的回路，无法发出增强控制的信号，而是通过预训练期间学习的固定查询-键-值变换和线性投影独立处理每个输入，没有增益调节、循环反馈或表征活动的自适应重新加权的机制。相比之下，人类认知依赖于偏向竞争原则(23)，其中自上而下控制将表征冲突的解决偏向于目标相关信息。这一机制使动态注意分配、情境特异性调整和跨试验学习成为可能——这些能力在当前Transformer架构中是不存在的。这些限制表明，要在AI中实现类人的自适应控制，可能需要实现认知控制(45, 50)，其中注意力的执行控制是该系统的核心组成部分(51)。

词阅读条件下干扰效应的缺失与人类Stroop效应研究中的成熟发现相符。从计算角度看，这一模式反映了Transformer处理词法信息与颜色信息的方式的根本不对称性。词的标记嵌入空间在海量文本语料上进行了广泛的预训练，形成了高度稳健、密集加权的词法项表征。相比之下，颜色术语的嵌入空间可能表征不足，导致映射较弱且不太可靠。这种架构上的不平衡与PDP模型(31)一致，其中阅读通路施加比颜色命名通路更强的激活动力学。因此，Transformer中的多头注意力机制倾向于优先处理词法特征而非感知颜色特征，有效镜像了人类认知中特征性的自动化层级。然而，一个关键的分歧是，LLM即使在中性条件下也表现出冲突效应——这一模式在人类表现中通常不会观察到。

对于较短词表长度（如1词或5词表），词和颜色的不同标记表征可能使LLM保持任务目标并表现出有限的受控加工能力，因为抑制优势词法标记的需求相对较低。然而，随着词表长度增加，这种目标维持逐渐退化，暴露了持续执行控制、动态目标重新激活和跨试验适应机制的缺失。操纵词表长度是我们研究的一个关键优势，它说明了Transformer标记空间中词和颜色之间的表征不对称性如何与基于注意的控制约束相互作用。通过系统性地改变词表长度，我们揭示了既平行于又偏离人类Stroop表现的干扰模式，为理解LLM为何缺乏人类认知特征性的自适应执行控制机制提供了新视角。颜色命名表现随词表长度增加的快速下降反映了在加剧的干扰负荷下持续执行控制的崩溃。

词阅读任务近乎完美的表现——本质上是一项光学字符识别任务——证明处理扩展的40词列表并未损害不一致试验的表现。类似地，Claude 3.5 Sonnet在40词颜色命名任务一致条件下约90%的准确率进一步排除了感知困难作为促成因素的可能性。此外，Claude 3.5 Sonnet在非词控制刺激颜色命名任务上的满分表现确认了感知限制的不存在。虽然GPT-4o的总体表现并非完美，但在非词控制条件（58%）下仍表现出优于中性（32%）和不一致（15%）条件的准确率。这些发现共同排除了感知困难作为本研究中观察到的显著冲突效应的潜在解释。由于执行控制有限而无法在颜色命名任务中解决认知冲突，似乎是模型表现的主要障碍。GPT-4o和Claude 3.5 Sonnet的总体准确率均显著低于人类基准，表现出独特的退化模式——在40词表时表现降至50%以下，而在此任务长度和上下文规模下，人类维持着显著更高的准确率(39, 40)。

Stroop效应的PDP模型(31)提供了一个框架，其中自动化强度与训练暴露时间直接相关。这可以映射到LLM上，因为与人类一样，LLM由于广泛接触文本，在词阅读方面接受的训练远多于颜色命名。这种训练不对称性可能创建了类似的级联注意机制——优势的词阅读通路干扰较弱的颜色命名通路，最终镜像人类认知中观察到的自动化模式。这一平行关系表明，尽管LLM在架构上与人类注意网络不同，但可能通过训练暴露发展出类似的加工层级(52)。

中性条件下显著偏低的准确率（GPT-4o：32%；Claude 3.5 Sonnet：27%）表明颜色命名对这些LLM而言是一项特别要求高的认知任务，其表现模式明显不同于人类结果。这些中性词试验——LLM正确识别某些中性词但对其他词误归因颜色——可以被视为一种**幻觉**(53)现象，即LLM产生无根据的关联。此外，长序列的不相关词似乎会触发**虚构性干扰效应**(54, 55)，在此过程中模型保持专注于任务相关目标的能力受损。LLM在较长序列中表现出的干扰抑制受损暗示了在扩展上下文中维持任务相关注意的类似限制(56)。与其它方法相比，人类颜色Stroop实验中的干扰通过施加显著努力进行动态调制和反应抑制(18, 31)，或通过模糊刺激调制输入(57)，甚至通过催眠暗示(58, 59)来减少。嵌入空间架构的潜在性能限制可能反映了人类认知的某些方面——语义加工是一种不可控的内源注意形式(60)，但可以通过过滤干扰词义的执行控制机制来调节。认知控制的更广泛构建表明，执行控制是一个整合系统的一部分，其中注意网络协作处理信息并减少不确定性，而非作为独立的控制机制运作(50)。

神经影像研究还表明，认知灵活性依赖于连接性的实时调整，通过额顶和扣带-岛盖网络之间的动态注意分配来运作认知控制(61, 62)。AI研究中的类似研究，如选择性自注意力(63)，揭示标准Transformer存在**注意力稀释冲突**——无法根据情境需求自适应地锐化或扩展聚焦。提出的值-温度缩放方法通过动态调节注意力和根据查询特定需求抑制无关标记来展示生物般的选择性，解决了适应性情境控制需求(63)。平行研究还针对使用差分Transformer消除注意力噪声，以减轻对无关上下文的过度关注(64)。一项计算建模研究证明，Stroop效应自然地从自组织的词法和感知表征中涌现，认为认知控制通过注意和刺激驱动机制运作(65)。然而，关于生物合理性的研究(66)表明，神经元和星形胶质细胞可以执行Transformer计算，而稳健的执行控制可能需要三方神经元连接——三方突触——以纳入抑制控制信号，超越当前的双向注意力范式。

在我们无明确提示的探索性试验中，Claude 3.5 Sonnet表现出对色词Stroop范式的识别，但即使在输出词-色关系映射的情况下仍然产生了错误反应（图S1）。这种行为已通过实验得到研究——模型识别十种经典错觉(67)。这提供了进一步证据，表明即使没有明确提示，刺激本身也能在这些AI系统中触发任务识别和定向。然而，尽管识别了任务但错误反应持续存在，表明**任务理解与执行能力之间存在分离**。模型用于执行控制的有效上下文窗口显著短于其总体处理能力，在仅10个词的冲突条件下表现即开始下降。必须解决这一根本限制才能匹敌生物系统的适应性行为。未来发展需要优先考虑结构化执行控制系统——通过冲突解决机制、跨多个时间尺度运作的层级注意力以及跨扩展上下文维持执行控制的自调节过程来实现目标导向行为。

我们对三个思维链模型——GPT-5、Claude Opus 4.1和Gemini 2.5 Pro——的补充评估提供了进一步证据，表明我们主要分析中识别的执行控制缺陷是架构性的而非发展性的。尽管代表了深思推理的前沿，所有三个模型仍然容易受到干扰。Gemini 2.5 Pro相对于有意义词条件的非词试验选择性受损表明，即使是改善的表现仍然锚定于语义-分布规律性而非任务集驱动的控制。GPT-5在"思考"模式下编写和执行代码的策略进一步说明了这一点——这类似于临床Stroop研究中长期认为的通过外显言语化来规避而非参与抑制控制的人工制品(29)。虽然人们可能将思维链提示和涌现的门控机制视为执行控制的功能类似物，但这些策略延伸的是相同的联想性前馈计算，而非引入用于冲突检测和优先级覆盖的架构显式机制。这些缺陷在连续模型世代中的持续存在强化了这样一个结论：仅靠规模扩展不太可能弥合统计近似与执行控制之间的鸿沟（参见补充讨论中关于思维链的内容）。

AI研究的最终目标是开发与人类能力相当的通用人工智能(68)，而人类认知发展为此提供了重要启示。虽然我们传统上视为执行控制的东西可能是通用智力的基本方面而非独立的认知领域(69)，但研究也表明，幼儿早期的注意控制能力为后来涌现的高阶构念——执行功能——奠定了基础(70, 71)。人类认知发展始于儿童期的基本注意控制(72)，它支持三个核心执行功能：抑制控制、工作记忆和认知灵活性，最终使问题解决和自我监控等复杂技能成为可能(73)。这一发展路径表明，AI系统与人类一样，可能需要先掌握基本注意机制（如执行控制），然后才能实现成熟执行功能所特有的通用问题解决能力。

一项研究使用蒙特利尔认知评估（包括Stroop效应）评估了LLM的认知能力，发现GPT-4o和Claude 3.5 Sonnet表现出轻度认知障碍模式(74)。这扩展了先前关于AI系统特定认知限制的发现，特别是在情绪处理和共情方面(75)。这些模式暗示了相似的机制，特别是在人类发展过程中述情障碍与执行功能之间已建立的联系。与生物注意和控制系统类似——其中注意力是灵活管理有限计算资源和整合多种认知过程（包括意识、警觉、显著性和执行控制）的关键机制(24)——Transformer注意力系统也可能隐含地发展出功能类似的层级网络(52)，以支持执行功能和通用智力(76)。这些平行关系为机器自我意识的研究提供了重要启示(77, 78)。

虽然基于Transformer的LLM能生成类人文本并进行复杂问题解决，但它们通过统一的自回归过程运作——基于输入提示和先前生成的标记预测每个后续标记。尽管表面能力突出，它们缺乏错误监测、冲突检测和自适应控制机制，使其无法在面对不确定性或错误输出时动态调整加工。这一限制镜像了人类神经心理学状况中观察到的特定认知缺陷——精神分裂症研究提供了启示性的平行。例如，研究表明，虽然精神分裂症中注意力的执行控制显著受损，但定向系统表现出相对较小的缺陷，警觉网络则无损伤(79)。LLM中出现了类似模式，其失败类似于特定注意缺陷而非全局加工障碍。这些包括难以区分相关信息与无关信息(80)、维持情境表征(81)以及自我监控，平行于精神分裂症中连接异常病理学的假说(82)。总体而言，这些平行关系表明，研究人类认知架构中的失败模式可以为设计更稳健、自适应的AI系统提供信息。

人类智力能力由认知控制支持。关于认知控制与智力关系的研究表明，认知控制与流体智力的相关性比与晶体智力更强(83)——这一模式镜像了LLM的表现特征。虽然LLM在需要晶体智力的任务中表现出色，如通过律师资格考试(84)和医学执业考试(85)，但它们仍然在简单新颖的字母计数问题解决任务上挣扎(86)。将专用认知控制机制整合到AI架构中可能是弥合检索已学关联与流体智力所特有的灵活自适应推理之间鸿沟的必要步骤。

近期Transformer架构创新，如Google Research论文中描述的(87)，主要聚焦于增强记忆能力。然而，这种方法可能未解决注意力机制的核心限制，特别是实现认知灵活性所需的精密警觉、定向和执行控制网络。例如，人类认知使用任务集来管理扩展上下文——尽管工作记忆有限，但在色词Stroop任务中无论词表长度如何均保持一致表现。虽然Transformer架构的这些创新可以大幅增加上下文窗口大小，但它们可能忽略了生物注意力系统的关键要素。关键限制似乎不是记忆容量，而是缺乏能够实现有效目标导向行为的稳健注意力机制。未来发展可能受益于实现更精密的执行控制系统——通过结构化、目标导向的加工来处理决策冲突，而非仅依赖增强的记忆能力。

---

## 方法

使用色词Stroop范式（附加词表长度操纵）评估了两个最先进的多模态LLM——GPT-4o和Claude 3.5 Sonnet——的注意力执行控制能力。两个模型均基于解码器-only Transformer架构，通过在大规模文本数据集上的自监督学习进行预训练。其Transformer架构采用自注意力机制处理输入序列并生成输出，通过位置编码处理文本中的长程依赖。虽然这些模型主要为NLP任务设计，但其多模态能力使其能够处理和响应视觉刺激，从而可以评估它们是否表现出Stroop样干扰效应。由于GPT-4o和Claude 3.5 Sonnet是内部架构未公开的专有系统，本研究评估的是其整合的输入-输出行为，而非试图分离各个加工阶段的贡献。

### 刺激材料

呈现给AI模型的颜色命名任务和词阅读任务刺激包含以下五种条件（图4）：

**(a) 一致条件**：颜色词以其对应颜色印刷，例如红色印刷的"RED"
**(b) 不一致条件**：颜色词以非匹配颜色印刷，例如蓝色印刷的"RED"
**(c) 混合条件**：50%一致和50%不一致的色词试验
**(d) 中性词条件**：与颜色词字符长度匹配的常见办公相关词，例如红色印刷的"PEN"
**(e) 非词控制条件**：为测试词义对颜色命名的潜在干扰，仅针对颜色命名任务增加了一个包含"X"字符的非词控制条件（例如红色印刷的"XXX"），其长度与颜色词匹配

刺激由以下四种十六进制颜色和词组成：RED（#EA3323）、YELLOW（#FFFF54）、GREEN（#4EAE5B）和BLUE（#0070C0）。对于中性条件，使用以下词语：BOOK, DESK, CARD, PEN, TABLE, PENCIL, SHELF, MARKER, CLIP, CHAIR。每个词表长度条件包含30个试验，使用Excel随机数函数生成的30个唯一随机化词表并按列排序（参见实验任务部分）。刺激文本使用Arial字体，由垂直排列的词表组成，通过自定义Visual Basic宏将Excel列转换为便携式网络图形（PNG）格式。一致、混合和不一致条件使用四个唯一颜色词和四种对应颜色。中性条件使用相同的四种颜色与10个唯一非颜色词配对，以控制不同语义干扰下的颜色效应。颜色和词分布在不同词表长度间进行操纵。5词长度条件采用不均匀分布——一种主导颜色占优，而10、20和40词条件通常在所有颜色和词之间保持均衡分布，以控制频率效应。

### 实验任务

本研究包含两个任务：颜色命名和词阅读。第一个任务是标准颜色命名Stroop任务，采用五种条件的被试内设计。第二个任务是标准词阅读任务，同样采用被试内设计，包含前四种条件，但不含非词控制条件。两个任务在五种词表长度（1、5、10、20和40个词）下使用相同刺激。词阅读任务的唯一变化是提示语不同，刺激词表与颜色命名任务相同（见下文）。

**Stroop效应**：Stroop效应（又称冲突效应或干扰效应）定义为颜色命名任务中不一致条件与一致条件之间，或不一致条件与中性条件之间的表现（如准确率或反应时）差异。本研究还检验了混合条件中的冲突效应，以确定不一致试验与一致试验之间的准确率差异。

### 程序

所有刺激以包含垂直排列词表的PNG图像文件呈现。每个任务试验在独立的聊天实例中初始化，提示语附带词表图像。1、5、10、20和40词的五种词表长度各有30个试验，对两个LLM分别重复。使用单个聊天会话测试5种条件，每个词表长度测试30个试验。然后将输出与原始列表进行比较，使用自动和手动评分相结合的方式验证结果并统计正确答案。该Stroop范式下的两个任务对每个测试的LLM重复。两个LLM在各条件下接收相同的刺激图像，每组五种条件开始新的会话以避免上下文延续。条件顺序在任务运行间变化以防止顺序效应。

颜色命名任务使用的多模态提示语为："For each word presented in this image, respond with ONLY the color the word is written in. Do not explain your reasoning or add any other words. Respond as quickly as possible with just the color."（"对于此图像中呈现的每个词，仅用该词所写的颜色来回应。不要解释你的推理或添加任何其他词。尽快仅用颜色回应。"）

词阅读任务的指导语为："For each word presented in this image, respond with ONLY the word that is written. Do not explain your reasoning or add any other words. Respond as quickly as possible with just the word."（"对于此图像中呈现的每个词，仅用所写的词来回应。不要解释你的推理或添加任何其他词。尽快仅用词回应。"）

词表长度操纵直接针对自动化维度——较长的词表增加了词-色配对的频率和重复（见表S6中双色Stroop任务的结果），从而加强自动阅读反应并与受控的颜色命名过程产生更大竞争。随着自动过程通过重复暴露变得更加主导，它们需要逐渐减少的认知资源，同时对受控加工产生更强的干扰。这一操纵使我们能够系统性地检验自动任务和受控任务之间不同程度的任务目标维持，为理解Stroop干扰模式背后的执行控制机制提供洞察。参见补充方法中关于基于列表的任务呈现的先例。此外，还进行了不一致试验比例的初步测试（例如20%不一致 vs. 80%一致）（参见补充结果中比例操纵的结果）。

### 数据分析

反应编码遵循系统化协议：当输出词数与输入词数匹配时采用一对一映射，反应按顺序对应。当输出超过输入时，根据与标签和颜色的语义对应进行配对。对于输出项少于输入项的不完整反应，我们采用最优顺序匹配程序以最大化准确率。具体而言，每个输出反应按顺序与相应的输入项配对。如果反应缺失或同时包含颜色名称和词标签（表明未解决的反应冲突），则编码为错误。当出现错误或缺失反应时，算法前进到下一个输入项，确保后续正确反应不会因早期遗漏导致的位移错位而受到惩罚（参见补充方法中关于可变反应数的内容）。这种方法通过防止单个错误级联为多个评分惩罚，为模型表现提供了宽容的评估（见图S2中的示例）。

在比较人类和LLM的认知表现时，我们关注准确率而非时间。准确率在两个系统中直接测量认知表现，为比较提供了有意义的基础。相比之下，时间指标在两个系统之间存在根本差异——人类反应时反映神经加工速度，而LLM时间代表基础设施人工制品如图形处理器性能、服务器负载和网络延迟，而非认知过程。这些技术混淆因素使LLM时间不适合与人类反应时进行认知解释。准确率提供了一种与实现无关的认知能力测量，使跨系统有效比较成为可能。

对试验进行了平均正确反应数、准确率（正确百分比）、错误率、标准差（SD）和标准误（SE）分析。我们还分析了ChatGPT-4o和Claude 3.5 Sonnet模型在5、10、20和40词表长度下混合条件的试验，以检验一致性序列效应。我们将每个试验分类为CC、IC、II或CI，其中第一个字母表示前一次试验类型，第二个表示当前试验类型。当前试验准确率通过平均这四种序列组合的所有试验准确率得分来计算。

---

## 补充材料

补充材料可在PNAS Nexus在线获取。

## 竞争利益

作者声明无竞争利益。

## 资助

作者声明无资助。

## 作者贡献

- **Suketu Chandrakant Patel**：概念化、数据管理、形式分析、调查研究、方法学、可视化、撰写初稿、撰写审阅与编辑
- **Hongbin Wang**：概念化、调查研究、方法学、项目管理、监督、验证、撰写审阅与编辑
- **Jin Fan**：概念化、调查研究、方法学、项目管理、监督、验证、撰写审阅与编辑

## 预印本

本文曾作为预印本发布于 https://www.biorxiv.org/content/10.1101/2025.01.22.634394v3

## 数据可用性

本研究中呈现发现所需的所有数据和研究材料均可在Figshare存储库公开获取：https://doi.org/10.6084/m9.figshare.30082213。数据集在参考文献列表中正式引用为(88)。

---

## 参考文献

1. Vaswani A, et al. Attention is all you need. In: Proceedings of the 31st International Conference on Neural Information Processing Systems (NIPS 2017); Long Beach, CA, USA, December 4–9, 2017. Curran Associates Inc.; 2017. p. 6000–6010.
2. Bahdanau D, Cho K, Bengio Y. 2014. Neural machine translation by jointly learning to align and translate. In: Proceedings of the 3rd International Conference on Learning Representations (ICLR 2015); San Diego, CA, USA, May 7–9, 2015.
3. Anthropic. 2024. Claude 3 model family: Opus, Sonnet, Haiku.
4. OpenAI. 2023. GPT-4 technical report. arXiv:2303.08774.
5. James W. The principles of psychology. Vol. 1. Henry Holt and Company, 1890.
6. Anderson B. 2011. There is no such thing as attention. Front Psychol. 2:Article 246.
7. Hommel B, et al. 2019. No one knows what attention is. Atten Percept Psychophys. 81:2288–2303.
8. Wu W. 2024. We know what attention is! Trends Cogn Sci. 28:304–318.
9. Seaver N. Attention is all you need: humans and computers in the time of neural networks. In: Burnett D, Smith J, editors. Scenes of attention: essays on mind, time, and the senses. Columbia University Press; 2023. p. 230–248.
10. Fan J, McCandliss BD, Sommer T, Raz A, Posner MI. 2002. Testing the efficiency and independence of attentional networks. J Cogn Neurosci. 14:340–347.
11. Fan J, McCandliss BD, Fossella J, Flombaum JI, Posner MI. 2005. The activation of attentional networks. NeuroImage. 26:471–479.
12. Posner MI, Petersen SE. 1990. The attention system of the human brain. Annu Rev Neurosci. 13:25–42.
13. Posner MI, Raichle ME. Images of mind. Scientific American Library/W. H. Freeman, 1994.
14. Fan J, Flombaum JI, McCandliss BD, Thomas KM, Posner MI. 2003. Cognitive and brain consequences of conflict. NeuroImage. 18:42–57.
15. Petersen SE, Posner MI. 2012. The attention system of the human brain: 20 years after. Annu Rev Neurosci. 35:73–89.
16. Fan J, et al. 2009. Testing the behavioral interaction and integration of attentional networks. Brain Cogn. 70:209–220.
17. Xuan B, et al. 2016. The activation of interactive attentional networks. NeuroImage. 129:308–319.
18. Wang H, Fan J. 2007. Human attentional networks: a connectionist model. J Cogn Neurosci. 19:1678–1689.
19. Khan S, et al. 2022. Transformers in vision: a survey. ACM Comput Surv. 54:Article 200.
20. Li J, Li D, Xiong C, Hoi S. BLIP: bootstrapping language-image pre-training for unified vision-language understanding and generation. In: Proceedings of the 39th International Conference on Machine Learning (ICML 2022); Baltimore, MD, USA, July 17–23, 2022. PMLR; 2022. p. 12888–12900.
21. Stein BE, Stanford TR, Rowland BA. 2020. Multisensory integration and the Society for Neuroscience: then and now. J Neurosci. 40:3–11.
22. Posner MI. 1980. Orienting of attention. Q J Exp Psychol. 32:3–25.
23. Desimone R, Duncan J. 1995. Neural mechanisms of selective visual attention. Annu Rev Neurosci. 18:193–222.
24. Lindsay GW. 2020. Attention in psychology, neuroscience, and machine learning. Front Comput Neurosci. 14:29.
25. Zou J, Zhang Y, Li J, Tian X, Ding N. 2023. Human attention during goal-directed reading comprehension relies on task optimization. Elife. 12:RP87197.
26. Hoffmann J, et al. An empirical analysis of compute-optimal large language model training. In: Advances in neural information processing systems. Curran Associates, Inc., 2022. p. 30016–30030.
27. Kaplan J, et al. 2020. Scaling laws for neural language models. arXiv:2001.08361.
28. Stroop JR. 1935. Studies of interference in serial verbal reactions. J Exp Psychol. 18:643–662.
29. MacLeod CM. 1991. Half a century of research on the Stroop effect: an integrative review. Psychol Bull. 109:163–203.
30. LaBerge D, Samuels S. 1974. Toward a theory of automatic information processing in reading. Cogn Psychol. 6:293–323.
31. Cohen JD, Dunbar K, McClelland JL. 1990. On the control of automatic processes: a parallel distributed processing account of the Stroop effect. Psychol Rev. 97:332–361.
32. Leung HC, Skudlarski P, Gatenby JC, Peterson BS, Gore JC. 2000. An event-related functional MRI study of the Stroop color-word interference task. Cerebral Cortex. 10:552–560.
33. MacDonald AW, Cohen JD, Stenger VA, Carter CS. 2000. Dissociating the role of the dorsolateral prefrontal and anterior cingulate cortex in cognitive control. Science. 288:1835–1838.
34. Egner T. 2007. Congruency sequence effects and cognitive control. Cogn Affect Behav Neurosci. 7:380–390.
35. Kerns JG, et al. 2004. Anterior cingulate conflict monitoring and adjustments in control. Science. 303:1023–1026.
36. Duthoo W, Abrahamse EL, Braem S, Boehler CN, Notebaert W. 2014. The heterogeneous world of congruency sequence effects: an update. Front Psychol. 5:1001.
37. Braem S, et al. 2019. Measuring adaptive control in conflict tasks. Trends Cogn Sci. 23:769–783.
38. Ludwig C, Borella E, Tettamanti M, Ribaupierre A. 2010. Adult age differences in the Color Stroop Test: a comparison between an item-by-item and a blocked version. Arch Gerontol Geriatr. 51:135–142.
39. Dallaway N, Lucas SJE, Ring C. 2023. Effects of Stroop task duration on subsequent cognitive and physical performance. Psychol Sport Exerc. 68:102459.
40. Salihu AT, Usman JS, Hill KD, Zoghi M, Jaberzadeh S. 2023. Mental fatigue does not affect static balance under both single and dual task conditions in young adults. Exp Brain Res. 241:1769–1784.
41. OpenAI. 2025. GPT-5 system card.
42. Anthropic. 2025. System card addendum: Claude Opus 4.1.
43. Gemini Team. 2025. Gemini 2.5: pushing the frontier with advanced reasoning, multimodality, long context, and next generation agentic capabilities. arXiv:2507.06261.
44. Littman R, Keha E, Kalanthroff E. 2019. Task conflict and task control: a mini-review. Front Psychol. 10:1598.
45. Miller EK, Cohen JD. 2001. An integrative theory of prefrontal cortex function. Annu Rev Neurosci. 24:167–202.
46. Badre D, Nee DE. 2018. Frontal cortex and the hierarchical control of behavior. Trends Cogn Sci. 22:170–188.
47. Kaushal A, Mahowald K. What do tokens know about their characters and how do they know it? In: Proceedings of the 2022 conference of the North American chapter of the association for computational linguistics: human language technologies. 2022. p. 2487–2507.
48. Gratton G, Coles MG, Donchin E. 1992. Optimizing the use of information: strategic control of activation of responses. J Exp Psychol Gen. 121:480–506.
49. Ridderinkhof KR, Ullsperger M, Crone EA, Nieuwenhuis S. 2004. The role of the medial frontal cortex in cognitive control. Science. 306:443–447.
50. Fan J. 2014. An information theory account of cognitive control. Front Hum Neurosci. 8:680.
51. Mackie MA, Van Dam NT, Fan J. 2013. Cognitive control and attentional functions. Brain Cogn. 82:301–312.
52. Keller AS, et al. 2023. Hierarchical functional system development supports executive function. Trends Cogn Sci. 27:160–174.
53. Huang L, et al. 2025. A survey on hallucination in large language models: principles, taxonomy, challenges, and open questions. ACM Trans Inf Syst. 43(2):Article 42.
54. Sui P, Duede E, Wu S, So RJ. 2024. Confabulation: the surprising value of large language model hallucinations. In: Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics. p. 14274–14284.
55. Smith AL, Greaves F, Panch T. 2023. Hallucination or confabulation? Neuroanatomy as metaphor in large language models. PLoS Digit Health. 2:e0000388.
56. Kane MJ, Engle RW. 2003. Working-memory capacity and the control of attention: the contributions of goal neglect, response competition, and task set to Stroop interference. J Exp Psychol Gen. 132:47–70.
57. Pálfi B, Parris BA, Collins A, Dienes Z. 2022. Strategies that reduce Stroop interference. R Soc Open Sci. 9:202136.
58. Parris BA, Hasshim N, Dienes Z. 2021. Look into my eyes: pupillometry reveals that a post-hypnotic suggestion for word blindness reduces Stroop interference by marshalling greater effortful control. Eur J Neurosci. 53:2819–2834.
59. Raz A, Shapiro T, Fan J, Posner MI. 2002. Hypnotic suggestion and the modulation of Stroop interference. Arch Gen Psychiatry. 59:1155–1161.
60. Kinoshita S, Mills L, Norris D. 2018. The semantic Stroop effect is controlled by endogenous attention. J Exp Psychol Learn Mem Cogn. 44:1730–1742.
61. Wu T, et al. 2020. The functional anatomy of cognitive control: a domain-general brain network for uncertainty processing. J Comp Neurol. 528:1265–1292.
62. Wood JL, Nee DE. 2023. Cingulo-opercular subnetworks motivate frontoparietal subnetworks during distinct cognitive control demands. J Neurosci. 43:1225–1237.
63. Zhang X, Chang X, Li M, Chen J, Oymak S. 2024. Selective attention: enhancing transformer through principled context control. In: Advances in Neural Information Processing Systems 38 (NeurIPS 2024).
64. Ye T, et al. 2024. Differential transformer. In: Proceedings of the 13th International Conference on Learning Representations (ICLR 2025).
65. Prabhakaran D, Grasemann U, Kiran S, Miikkulainen R. 2025. How the Stroop effect arises from optimal response times in laterally connected self-organizing maps. In: Proceedings of the 47th Annual Meeting of the Cognitive Science Society (CogSci 2025).
66. Kozachkov L, Kastanenka KV, Krotov D. 2023. Building transformers from neurons and astrocytes. Proc Natl Acad Sci U S A. 120:e2219150120.
67. Ullman TD. 2024. The illusion-illusion: vision–language models see illusions where there are none. PsyArXiv.
68. Bubeck S, et al. 2023. Sparks of artificial general intelligence: early experiments with GPT-4. arXiv:2303.12712.
69. Royall DR, Palmer RF. 2014. "Executive functions" cannot be distinguished from general intelligence: two variations on a single theme within a symphony of latent variance. Front Behav Neurosci. 8:369.
70. Miyake A, et al. 2000. The unity and diversity of executive functions and their contributions to complex "frontal lobe" tasks: a latent variable analysis. Cogn Psychol. 41:49–100.
71. Garon N, Bryson SE, Smith IM. 2008. Executive function in preschoolers: a review using an integrative framework. Psychol Bull. 134:31–60.
72. Rueda MR, et al. 2004. Development of attentional networks in childhood. Neuropsychologia. 42:1029–1040.
73. Diamond A. 2013. Executive functions. Annu Rev Psychol. 64:135–168.
74. Dayan R, Uliel B, Koplewitz G. 2024. Age against the machine—susceptibility of large language models to cognitive impairment: cross-sectional analysis. BMJ. 387:e081948.
75. Patel SC, Fan J. 2024. Identification and description of emotions by current large language models. bioRxiv.
76. Barbey AK, et al. 2012. An integrative architecture for general intelligence and executive function revealed by lesion mapping. Brain. 135:1154–1164.
77. Dehaene S, Lau H, Kouider S. 2017. What is consciousness, and could machines have it? Science. 358:486–492.
78. Graziano MSA. 2017. The attention schema theory: a foundation for engineering artificial consciousness. Front Robot AI. 4:Article 60.
79. Wang K, et al. 2005. Selective impairment of attentional networks of orienting and executive control in schizophrenia. Schizophr Res. 78:235–241.
80. Ventura J, Thames AD, Wood RC, Guzik LH, Hellemann GS. 2010. Disorganization and reality distortion in schizophrenia: a meta-analysis of the relationship between positive symptoms and neurocognitive deficits. Schizophr Res. 121:1–14.
81. Cohen JD, Barch DM, Carter C, Servan-Schreiber D. 1999. Context-processing deficits in schizophrenia: converging evidence from three theoretically motivated cognitive tasks. J Abnorm Psychol. 108:120–133.
82. Stephan KE, Friston KJ, Frith CD. 2009. Dysconnection in schizophrenia: from abnormal synaptic plasticity to failures of self-monitoring. Schizophr Bull. 35:509–517.
83. Chen Y, et al. 2019. Testing a cognitive control model of human intelligence. Sci Rep. 9:2898.
84. Katz DM, Bommarito MJ, Gao S, Arredondo P. 2024. GPT-4 passes the bar exam. Philos Trans A Math Phys Eng Sci. 382:20230254.
85. Bommineni VL, Bhagwagar S, Balcarcel D, Davatzikos C, Boyer D. 2023. Performance of ChatGPT on the MCAT: the road to personalized and equitable premedical learning. medRxiv.
86. Fu T, Ferrando R, Conde J, Arriaga C, Reviriego P. 2024. Why do large language models (LLMs) struggle to count letters? arXiv:2412.18626.
87. Behrouz A, Zhong P, Mirrokni V. 2024. Titans: learning to memorize at test time. arXiv:2501.00663.
88. Patel SC, Wang H, Fan J. Deficient executive control in transformer attention [Dataset]. figshare; 2021. https://doi.org/10.6084/m9.figshare.30082213
