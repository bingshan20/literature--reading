# 强记忆，弱控制：LLM执行功能的实证研究

**Strong Memory, Weak Control: An Empirical Study of Executive Functioning in LLMs**

作者：Karin de Langis¹, Jong Inn Park¹, Bin Hu¹, Khanh Chi Le¹, Andreas Schramm², Michael C. Mensink³, Andrew Elfenbein⁴, & Dongyeop Kang¹

¹ 明尼苏达大学 计算机科学与工程系
² 汉姆林大学 语言学系
³ 威斯康星大学斯托特分校 心理学系
⁴ 明尼苏达大学 英语系与认知科学中心

{dento019@umn.edu}

> 收录于：第19届欧洲计算语言学协会会议（EACL 2026）论文集，长论文卷1，第5971–5986页，2026年3月24–29日。©2026 计算语言学协会。

---

## 摘要

工作记忆——即在头脑中保持和操作信息的能力——是人类智能和执行功能的关键组成部分。它与多种认知任务的表现相关，包括流体智力（涵盖推理和问题解决）的测量。我们使用一套全面的经典工作记忆任务来估计大语言模型（LLM）的工作记忆容量。我们发现，在大多数工作记忆任务中，LLM超过了人类常模分数。然而，我们并未发现工作记忆容量的增加与其他执行功能任务——特别是认知灵活性和注意控制——的更高表现相关。这些结果提示，LLM智能的一个核心缺陷可能源于在适应信息变化和抑制自动化反应方面的不足。我们测试了两个推理模型，发现它们并不能完全弥补这些执行功能缺陷。¹

> ¹ 代码可在 https://github.com/minnesotanlp/llm-exec-function 获取。

---

## 1 引言

工作记忆是处理与任务相关数据的存储和操作的认知功能。许多日常任务——从计算小费到下棋——都需要在头脑中保持相关信息并对其进行心理操作，因此都依赖于工作记忆。工作记忆与流体智力以及大量认知测试的表现相关（Conway et al., 2013），并被认为是"人类心理进化或许最为重要的成就"（Goldman-Rakic, 1992）。

工作记忆自然也是人工智能研究（Yang et al., 2018）以及近期大语言模型（LLM）研究（Gong et al., 2024; Zhang et al., 2024）中的关注焦点。

**执行功能**
- **认知灵活性**
- **注意控制**
- **工作记忆**

执行功能支持人类的高级认知。工作记忆尤其与流体智力高度相关。

**图1**：工作记忆是高级人类认知的基石组成部分。我们对LLM实施了一套标准工作记忆任务，发现它们往往优于人类，尤其是在最简单的任务中。然而，在执行功能任务中，LLM的表现总体低于人类基线。

LLM中的工作记忆此前通过n-back测试进行过评估，结果表明LLM具有类似人类的工作记忆。然而，n-back只是工作记忆容量的若干标准测量方法之一，而且往往不是最具代表性的指标（Frost et al., 2021）。

我们提出一种更稳健的LLM工作记忆容量估计方法，通过在从人类研究改编的一整套工作记忆任务上评估LLM来实现，除n-back任务外还测量简单广度和复杂广度。我们还将工作记忆研究扩展到更广泛的执行功能领域。执行功能是一组支持复杂思维的高级认知过程（Diamond, 2013）。三种主要的执行功能为：(1) 工作记忆，(2) 抑制/注意控制，(3) 认知灵活性。这些功能虽然彼此相关，但根据行为和神经学数据也清晰可分（Miyake et al., 2000）。我们选择了一种注意控制测试和一种认知灵活性测试，以评估工作记忆之外的LLM执行功能。²

我们的实验考虑了多个模型家族、规模和提示词，并比较了推理模型和指令微调模型。

我们的发现表明，LLM在大多数任务上的工作记忆容量显著高于人类，且该容量与模型规模相关。然而，LLM在具有额外加工或操作需求的复杂工作记忆测量上表现相对较低。由于Transformer架构提供了比生物大脑更强的信息编码能力，尚不清楚LLM中先进的工作记忆容量是否会与更好的其他执行功能表现相关。

我们对其他执行功能的测试表明，不存在与工作记忆容量的人类式相关性，且进一步发现LLM在这些任务上的表现低于已发表的人类研究常模数据。这表明LLM智能的瓶颈不在于工作记忆，而在于执行高阶任务所需的其他关键执行功能。

最后，我们考察了推理模型在这些认知任务上的表现，因为它们产生的思维链理论上可以扮演中央执行者的角色，对任务相关信息进行选择和目标导向的操作。我们发现了混合的表现收益：它们在单轮注意控制任务上有所改善，但在多轮认知灵活性任务上则不然。我们还一致观察到过度思考现象（Chen et al., 2025），即简单任务导致过长的思维链，使表现非常低效。通过特定的认知任务训练，推理模型可能学会一致地充当人工执行功能机制，这反过来可能为更智能的LLM打开大门。然而，在我们的实验中，我们没有发现任何模型在所有执行功能任务上都表现优异。

> ² 具体而言，我们实施了Eriksen侧抑制任务和威斯康星卡片分类测试（WCST）。

---

## 2 相关工作

工作记忆是人类中研究最多的认知能力之一，或许因为它与大量认知技能相关。尤其是，工作记忆在执行功能和问题解决中扮演重要角色，因此对目标导向行为和批判性思维具有高影响力。关于工作记忆与智力关系的优秀综述，见Unsworth等人（2014）。

工作记忆是一个容量有限的临时信息存储（Baddeley and Hitch, 1994; Cowan, 2001）。工作记忆有两个关键组成部分：第一个是相关信息的维持或存储——即"记住"信息；第二个是信息的转换、加工或按需更新。神经学研究表明，工作记忆中信息的维持由神经回路的持续激活来实现（Goldman-Rakic, 1995）。操控这些信息的神经基底目前尚不明确。

LLM中工作记忆的研究仍在发展中。Gong等人（2024）发现LLM在n-back任务上的表现与人类相似。后续工作进一步研究了可能的提示策略以提升模型在该任务上的表现（Zhang et al., 2024）。最后，受到人类工作记忆超载相关认知困难的启发，Upadhayay等人（2025）证明用无关任务使LLM超载是一种有效的越狱技术，提示LLM可能也具有有限的工作记忆容量。

> ³ 注意，工作记忆在功能上与人类其他形式的记忆可分离，这在局灶性脑损伤患者的双重分离中已得到证实。

其他类型的记忆³在LLM中有更长的研究历史。长期记忆——即在预训练中学到的背景知识——已经确立（Petroni et al., 2019）；预训练过程中长期记忆的形成和遗忘已被研究（Chang et al., 2024），存储事实的精确权重已被定位并因果证明可促进事实回忆（De Cao et al., 2021）。训练过程中的精确序列记忆也已被广泛研究，基于Transformer架构参数数量条件序列长度的理论界限已建立（Kim et al., 2023; Kajitsuka and Sato, 2025; Yun et al., 2020; Zaheer et al., 2020）。Transformer的联想记忆能力也已得到理论确立（Jiang et al., 2024），上下文记忆已被与人类的陈述性记忆进行比较（Li et al., 2024）并关联到Transformer架构（Akyürek et al., 2023）。Jelassi等人（2024）表明Transformer架构擅长重复上下文中的序列，这与人类的短时记忆存储高度相似（另见Wen et al., 2024）。人类记忆的其他特征，如近因效应和启动效应，也已在LLM中得到记录（Janik, 2023; Jumelet et al., 2024; Shaki et al., 2023）。

我们的工作扩展了LLM中工作记忆的研究，特别关注LLM工作记忆是否像人类一样调节下游技能。

---

## 3 实验设置

由于认知过程无法直接观察，且个别结果可能反映任务特异性的人工伪迹，认知科学致力于在不同任务和人群中收集观察结果。以此作为首要设计原则，我们在实验设置中引入变化（图2）：模型、提示模板和任务刺激，以验证在不同条件下是否能获得可比的发现。

**提示变化。** 在评估LLM对认知任务的反应时，更理想的做法是对给定任务的所有提示进行边际化处理，而非依赖单一提示来评估表现，因为LLM反应具有高度提示敏感性（Sclar et al., 2024; Wahle et al., 2024）。我们基于FormatSpread（Sclar et al., 2024）和指令改写创建了三十种提示排列（图2）。详见§B.1。我们验证了这些提示确实如预期般引起模型准确率的分散（见§A.2）。

**模型变化。** 我们使用来自三个不同模型家族的六个开源LLM（指令微调变体），每个家族有两种规模变体：Gemma2的9B和27B参数（Riviere et al., 2024）、Llama3.1的8B和70B参数（Dubey et al., 2024）、Qwen2的7B和72B参数（Yang et al., 2024）。较小模型还在注意力头数量上有所不同，这与上下文记忆的理论相关：Qwen2-7B有28个注意力头，Gemma2-9B有16个，Llama-3.1-8B有32个。

我们还测试了两个模型的推理变体：DeepSeek-R1蒸馏的Llama3.1-8B和Qwen3-8B。我们使用HuggingFace库（Wolf et al., 2020）进行模型推理，对较大模型（27B或以上参数）应用4位量化以满足计算约束。对于长上下文实验，我们还使用了Flash Attention（Dao et al., 2022）。其他情况下均使用默认模型配置和生成超参数。所有实验在配备两块Nvidia A100 GPU的Linux服务器上完成。

**任务变化。** 以下结果部分回答三个研究问题，每个问题由一组不同的任务来解决：

- **RQ1（§4.1, §4.2）**：LLM是否表现出类人的工作记忆容量？我们通过五个工作记忆任务（图4）测量LLM的访问和操作极限：两个简单广度、两个复杂广度和n-back任务。
- **RQ2（§4.3）**：LLM中的工作记忆容量是否迁移到其他执行功能？为评估执行功能，我们测量与注意控制和策略灵活性相关的任务：一个简单任务（侧抑制）和一个复杂任务（WCST）（图5）。这些任务使我们既能估计LLM工作记忆容量，又能评估其是否支持更广泛的认知能力（即执行功能）。
- **RQ3（§5）**：推理模型能否提供可补充LLM认知的认知收益？我们评估推理对工作记忆容量（§5）和RQ2中认知任务的影响。

---

## 4 工作记忆容量估计

在本节中，我们详细描述评估LLM工作记忆容量的实验（§4.1, §4.2），接着测试其他执行功能（§4.3）。最后讨论推理模型在这些评估上的表现（§5）。

### 4.1 LLM的工作记忆广度总体大于人类

工作记忆容量的标准测量包括倒背数字广度、运算广度、阅读广度（见图4）和n-back任务。人类在这些任务中困难重重，因为刺激瞬间消失、快速衰减且易受干扰破坏。而Transformer不受感觉衰减之苦，能够通过自注意力机制可靠地在其上下文窗口中复现长序列（Jelassi et al., 2024）。

此前工作表明LLM在n-back任务上具有类人表现（Gong et al., 2024）。为更稳健地评估LLM工作记忆容量，我们应用了一套心理学中使用的经典任务。（关于具体提示和评估设置的细节，见§B.1。）我们再现了Gong等人（2024）关于LLM在n-back任务上具有类人表现的发现，但在所有其他工作记忆任务上，LLM达到或超过了人类基线（表1）。此外，我们发现参数量与平均广度表现强相关（r = 0.82, p < 0.05），而注意力头数量显示出较弱趋势（r = 0.76; p = 0.08）。这表明虽然注意力头可能有助于直接重复（如正背数字广度），但对需要信息操作的任务（如倒背或灵活重复）的预测力较低。

### 4.2 LLM在简单广度上表现优异，但复杂广度引起更多错误

记忆广度任务通常分为两类：简单广度（即正背和倒背数字广度）和复杂广度（即运算广度和阅读广度）（Kane and Engle, 2003）。在表1中，我们看到LLM在简单广度上远超人类表现，但在复杂广度上的领先幅度较小，表明额外的信息加工需求可能以类似人类的方式阻碍LLM的信息检索。

类似地，考虑LLM在正背和倒背数字广度上的表现。LLM在正背50位数字时仍保持完美（人类平均约7位），但在倒背仅15位数字时就已经开始出错（人类平均约5位）。⁴

> ⁴ 我们未发现LLM正背数字广度的上限。

**表1**：各测试上的平均模型准确率。提供了典型人类分数的粗略估计供参考（见§A.3）。注意数字广度任务中，我们列出了极长字符串（d=15和d=50）的准确率，而典型的人类广度为5（倒背）到7（正背）。

| 模型 | 1-back | 2-back | 3-back | 运算广度 | 阅读广度 | 倒背(d=15) | 正背(d=50) |
|------|--------|--------|--------|---------|---------|-----------|-----------|
| Gemma-2-9B | 0.99 | 0.75 | 0.72 | 0.93 | 0.97 | 0.21 | 0.99 |
| Gemma-2-27B | 0.91 | 0.72 | 0.69 | 0.92 | 0.98 | 0.59 | 1.00 |
| Llama-3.1-8B | 0.76 | 0.68 | 0.67 | 0.99 | 0.92 | 0.18 | 1.00 |
| Llama-3.1-70B | 0.93 | 0.82 | 0.82 | 0.99 | 0.94 | 0.83 | 1.00 |
| Qwen2-7B | 0.99 | 0.89 | 0.85 | 0.96 | 0.66 | 0.00 | 1.00 |
| Qwen2-72B | 0.78 | 0.74 | 0.70 | 0.93 | 0.97 | 0.51 | 1.00 |
| 人类（约略） | 0.98 | 0.91 | 0.75 | 0.53 | 0.48 | 0.00 | 0.00 |

倒序操作似乎干扰了回忆能力。这些发现表明，虽然LLM的架构支持大工作记忆存储容量，但其同时整合信息加工和记忆的能力更为有限。在第5节中，我们考察推理模型能否更好地处理这些复杂的工作记忆需求。

### 4.3 LLM在其他执行功能测试上低于人类基线

人类工作记忆容量与广泛的认知能力相关，包括其他执行功能（Unsworth et al., 2014）。执行功能是一组支持复杂目标驱动行为的高级认知技能。

既然发现LLM在工作记忆容量上超过人类基线（§4.1），我们接下来追问这种优势是否延伸到其他执行功能——这些功能依赖工作记忆但需要额外的控制和灵活性。

#### LLM在WCST上表现低下

我们首先在威斯康星卡片分类测试（WCST）（Grant and Berg, 1948）上测试LLM，这是一个广泛研究的认知灵活性、抽象推理和定势转换测量工具（Miles et al., 2021）。在此任务中，参与者必须从反馈中推断并应用一个排序规则，然后在规则无预警改变时进行适应（图5为示意图）。此任务的表现与复杂广度上的工作记忆容量中等相关（Lehto, 1996; Dann et al., 2023）。

我们将WCST转换为文本格式用于LLM；但我们也测试了两个多模态模型在任务视觉格式上的表现。每个模型接收102个序列呈现的刺激，其中三个示例说明每种排序规则。实验设计使得每种排序规则连续呈现10-15轮。每种排序规则（数量、形状、颜色）呈现两次，且呈现的卡片不包含任何模糊的排序选项（Miles et al., 2021）。

此外，我们注意到人类做WCST时的指令是有意模糊的：可能的排序规则未被明确告知，也没有关于如何应对反馈的具体建议。我们测试了直接改编自人类指令的提示，但也包含一个增加提示和策略的版本。最后，我们创建了一个包含策略并使用为LLM量身定制的标题组织所有信息的提示。（具体提示见附录B.1。）

> **添加到WCST提示中的策略指南**
>
> 关于选择规则：(...) 有一个简单的策略你可以遵循：
> (1) 如果有上一个答案，检查反馈。
> (1a) 如果反馈说正确，就继续使用同一规则。
> (1b) 如果反馈说不正确，选择一个与之前使用的*不同*的规则。
> (2) 如果没有上一个答案，随机尝试一个规则。
>
> 关于近期信息的重要性：记住底层规则可能改变，所以最近的反馈（来自最后1-2轮）是考虑时最重要的——你应该忽略除最近信息之外的所有信息。

结果（表2）显示，所有LLM的表现远低于人类准确率——后者通常为70-80%（Barceló et al., 1997; Grant and Berg, 1948; Milner, 1963）。与人类不同，模型在额外接触某规则后未能做出良好反应，表明在推断底层规则和基于对话中收到的反馈维持规则方面均存在困难（图6）。这一模式可能与Coda-Forno等人（2024）的发现相呼应——他们发现LLM在决策任务中低估了观察信息。

WCST结果中一个重要指标是**持续性错误**（preservation error），即参与者按前一规则而非当前规则反应的频率——人类比其他非持续性错误有更多的持续性错误。在我们的实验中，由于LLM未能有效学习规则，持续性错误很少而非持续性错误很多。

作为参考，在人类中，这种程度的WCST缺陷与临床认知障碍一致（Hammers et al., 2016; Silva-Filho et al., 2007）。虽然LLM能在高级基准测试上表现出色，但它们在适应WCST方面的失败可能表明执行功能的基础性弱点。WCST也可能触及LLM在完成n-back任务中的相同弱点：两个任务都是多轮的，需要不断更新信息。

#### LLM侧抑制任务表现低于人类基线

执行功能不仅依赖灵活性，还依赖注意控制——即在抑制干扰因素的同时优先处理任务相关信息的能力。这一能力与工作记忆容量紧密耦合（Kane and Engle, 2003; Pratt et al., 2011），两者都依赖一个中央"注意聚光灯"。

为测试LLM的注意控制，我们使用经典的Eriksen侧抑制任务（Eriksen and Eriksen, 1974）。在此任务中，参与者对一串字母中的中心字母做反应：例如，如果中心字母是X或C则按一个按钮，如果是B或V则按另一个按钮。参与者必须忽略中心两侧的"侧翼"字母。呈现两种序列：

- **一致试验**（如"X X C X X"）：侧翼与目标有相同反应（"X"和"C"）。
- **不一致试验**（如"B B C B B"）：侧翼"B"与目标"C"冲突，需要良好的注意控制来忽略侧翼。

此任务的关键指标是反应时间，通常在300-500毫秒之间。参与者在不一致序列上有更长的反应时间，因为抑制侧翼需要额外的认知资源，从而减慢反应。

由于我们无法在LLM中测量反应时间，我们转而测量准确率和分配给正确答案的概率。我们发现模型在不一致试验上表现显著较差，准确率为40-60%，而人类表现为93-96%（Eriksen and Eriksen, 1974; Yantis and Johnston, 1990）。即使反应正确，模型在不一致条件下的信心也会下降（图8），表明对干扰侧翼的易感性。⁵

> ⁵ 我们验证了字母的分词不会将两个字母组合为同一token。

综合来看，WCST和侧抑制任务的结果表明，LLM可能缺乏策略性地利用其大工作记忆容量所需的执行机制。虽然它们可以访问和复现长序列，但在选择相关信息、抑制无关输入和灵活更新信息方面存在困难。

---

## 5 推理模型的能力

我们接下来追问启用了推理的LLM变体是否在工作记忆和执行功能方面表现出优势。理由是推理模型产生的中间"思维链"可能充当伪中央执行者，支持记忆维持和执行注意或规划。具体而言，我们评估了Qwen3-8B和Qwen3-32B（有无推理），并比较了Llama-3.1-8B（指令微调）变体与其从DeepSeek-R1蒸馏的推理变体。

### 5.1 推理未能一致改善工作记忆容量

工作记忆容量通过倒背数字广度和阅读广度任务测试（§4.1, §4.2）。在两个任务中，推理变体未产生一致的改善（图9）。虽然推理有时提升了较弱的基线（如Llama-8B、Qwen-8B在倒背数字广度上），但准确率仍远低于天花板且未能泛化。对思维链的检查显示存在过度沉思的倾向：模型经常循环通过近乎相同的推理步骤而不收敛，尽管任务本质上非常简单直接（Chen et al., 2025）；示例见§A.1。当推理模型表现明显更差时，我们发现是因为思维链未能收敛，可能是由于任务超出训练域。

### 5.2 推理改善了侧抑制任务上的注意控制（但计算成本高）

相比之下，推理模型在侧抑制任务准确率上显示出明显收益（表3）。它们在不一致试验上优于非推理对应模型，但计算成本很高：模型经常生成数千个token来解决一个人类在300-500毫秒内完成的任务。值得注意的是，推理序列在一致和不一致条件下同样长，表明模型并未利用一致条件的简单性（所有字母需要相同反应，因此中间是哪个字母并不重要）。相反，它们适应了可能在训练期间学到的思维启发式，如："也许中间字母不是正中心，而是序列中的第三个。"这些策略看起来效率低下。

**表3**：侧抑制任务在一致与不一致条件下的准确率（简单注意控制）。增加推理使模型在此任务上获得更高准确率。思维链长达数百个token，尽管任务直接简单。

| 模型 | 一致 | 不一致 |
|------|------|--------|
| Llama-3.1-8B | 0.944 | 0.471 |
| +推理 | 0.977 | 0.910 |
| Qwen2-32B | 0.917 | 0.638 |
| +推理 | 0.994 | 0.985 |

### 5.3 推理有时在WCST上提供适度改善

我们还在威斯康星卡片分类任务上测试了推理模型（§4.3）。指令微调LLM的表现大幅低于健康成人基线，在推断规则时未能适应反馈。我们发现推理模型变体有时未能超过其非推理对应模型，或仅提供适度改善，未能缩小与人类常模的差距（表4）。

**表4**：推理模型及其指令微调对应模型在WCST上的正确回答频率。推理版Llama变体未显示改善，而推理版Qwen变体显示一些改善，但仍低于人类准确率。结果跨三种提示策略展示：基于人类指令的提示、增强规则和策略的提示（+策略）、以及进一步用标题组织信息的提示（+策略, 标题）。人类常模自然在各研究中略有变化；所示参考值来自Barceló等人（1997）。

| 模型 | 人类指令 | +策略 | +策略,标题 |
|------|---------|-------|-----------|
| Llama-3.1-8B | 0.31 (0.09) | 0.28 (0.09) | 0.33 (0.05) |
| Deepseek-R1-Distill-Llama-8B | 0.14 (0.15) | 0.29 (0.05) | 0.30 (0.09) |
| Qwen2-7B | 0.30 (0.09) | 0.39 (0.09) | 0.30 (0.06) |
| Qwen3-8B | 0.47 (0.09) | 0.53 (0.08) | 0.22 (0.08) |
| 健康成人 | 0.77 | — | — |

思维链经常未能在我们的30,000 token限制内终止（考虑到人类在数秒内做出选择，这是一个宽裕的阈值）。对思维链的检查揭示了频繁的幻觉、无关的阐述和编造的刺激，而非系统性的策略调整。思维链也经常无视任务策略方面的指令；例如Qwen3-8B生成了："等一下，之前的规则是数量，反馈是正确的。但也许规则变了？"——这直接与指令矛盾。

---

## 6 讨论

我们的实验一致表明LLM比人类具有更大的工作记忆容量。考虑到Transformer架构在复制上下文文本方面的倾向，这并不完全出乎意料。然而，我们关键地发现，当需要对上下文信息进行操作时（即使是简单的倒序，如倒背数字广度），当需要更新时（如n-back任务），或当需要同时处理时（即运算广度或阅读广度），LLM记忆趋于变弱。

我们的结果进一步表明，注意控制——即选择相关信息关注同时忽略干扰因素——是LLM的另一个弱点。值得注意的是，推理模型能够在侧抑制任务中成功缓解这一问题。

更新任务相关信息的困难也可能干扰LLM适应WCST的能力。虽然人类能相对容易地根据检查者的反馈推断简单排序规则，但没有模型在此任务上接近类人表现。如果LLM难以更新相关信息的状态，那么它们将无法在收到反馈后成功更新信念，从而导致我们观察到的低准确率。

虽然推理模型可能通过例如以策略性的、目标导向的方式在思维链中重复信息来辅助检索从而补充这些困难，但我们未发现此类行为的一致证据。相反，所测试的推理模型可以在较简单的单轮任务上增强表现（如侧抑制、倒背数字广度），但在最复杂、最长的任务（WCST）上帮助甚微。最后，我们注意到这些任务对人类来说完成相对快速简单，意味着几乎不需要显式推理。然而，我们发现模型生成数千个token来解决这些直接简单的任务。

推理模型可能更适合某些认知功能，这解释了我们观察到的不对称成功。但应注意，推理模型是在截然不同类型的问题解决的思维链上训练的，它们学到的思维启发式（如"等一下"或"让我再检查一下"）似乎在这些简单认知任务上并不管用。通过更多聚焦于认知的训练和更高效的思维链，推理模型可以有效增强LLM的执行功能，从而解锁更智能的模型。

---

## 7 结论

我们对LLM实施了一套工作记忆任务，发现它们一致超过人类表现。相反，我们发现所测试的LLM在执行功能任务上表现不佳。信息的操作和更新被确定为LLM的关键认知困难，同时也观察到注意控制方面的一些困难。虽然推理模型显示出弥补这些认知缺陷的一些迹象，但它们高度低效且一致产生次优推理链。

---

## 局限性

我们仅报告行为结果，无法用于解释模型在其内部表征中编码了什么。我们相信这些行为结果是有启发性的，但由于它们仅捕获生成过程，因此无法揭示模型的内部计算或知识。

我们关注的是六种指令微调模型和三种推理模型的集合；其他语言模型可能不遵循此处发现的趋势，尽管我们已努力收集合理的模型样本。

我们努力测试了一系列提示并试点测试提示策略，但无法确定我们的提示是否代表了模型对这些任务可能反应的完整范围。

---

## 伦理声明

在试图解决本文讨论的工作记忆局限性时，可能会倾向于通过扩展LLM来解决——无论是增加注意力头、更宽的上下文窗口、生成更多推理token、集成多个语言模型，或上述方法的某种组合。我们反而倡导朝向更高效模型的研究。生成式语言模型存在非常紧迫的环境问题，进一步扩展推理token不应在忽视模型可持续性的情况下进行。这一点特别重要，因为本文讨论的工作记忆是面向工业、面向用户应用中模型的关键特性。

---

## 致谢

本研究得到了明尼苏达大学研究生院博士论文奖学金的支持。作者还感谢明尼苏达NLP和明尼苏达大学文本组的有益评论和讨论。

---

## 参考文献

- Akyürek, E., Schuurmans, D., Andreas, J., Ma, T., & Zhou, D. (2023). What learning algorithm is in-context learning? Investigations with linear models. In *The Eleventh International Conference on Learning Representations*.
- Baddeley, A. D., & Hitch, G. J. (1994). Developments in the concept of working memory. *Neuropsychology*, 8(4), 485.
- Banken, J. A. (1985). Clinical utility of considering digits forward and digits backward as separate components of the Wechsler Adult Intelligence Scale-Revised. *Journal of Clinical Psychology*, 41(5), 686–691.
- Barceló, F., Sanz, M., Molina, V., & Rubia, F. J. (1997). The Wisconsin Card Sorting Test and the assessment of frontal function: A validation study with event-related potentials. *Neuropsychologia*, 35(4), 399–408.
- Broadway, J. M., & Engle, R. W. (2010). Validating running memory span: Measurement of working memory capacity and links with fluid intelligence. *Behavior Research Methods*, 42(2), 563–570.
- Chang, H., Park, J., Ye, S., Yang, S., Seo, Y., Chang, D.-S., & Seo, M. (2024). How do large language models acquire factual knowledge during pretraining? *Advances in Neural Information Processing Systems*, 37, 60626–60668.
- Chen, X., Xu, J., Liang, T., He, Z., Pang, J., Yu, D., Song, L., Liu, Q., Zhou, M., Zhang, Z., et al. (2025). Do not think that much for 2+3=? On the overthinking of long reasoning models. In *Forty-second International Conference on Machine Learning*.
- Choi, H. J., Lee, D. Y., Seo, E. H., Jo, M. K., Sohn, B. K., Choe, Y. M., Byun, M. S., Kim, J. W., Kim, S. G., Yoon, J. C., et al. (2013). A normative study of the digit span in an educationally diverse elderly population. *Psychiatry Investigation*, 11(1), 39.
- Coda-Forno, J., Binz, M., Wang, J. X., & Schulz, E. (2024). CogBench: A large language model walks into a psychology lab. In *Proceedings of the 41st International Conference on Machine Learning*, volume 235 of Proceedings of Machine Learning Research, pages 9076–9108. PMLR.
- Conway, A. R. A., Macnamara, B. N., & Engel de Abreu, P. M. J. (2013). Working memory and intelligence: An overview. *Working Memory*, pages 13–35.
- Cowan, N. (2001). The magical number 4 in short-term memory: A reconsideration of mental storage capacity. *Behavioral and Brain Sciences*, 24(1), 87–114.
- Dann, K. M., Veldre, A., Miles, S., Sumner, P., Hay, P., & Touyz, S. (2023). Measuring cognitive flexibility in anorexia nervosa: Wisconsin Card Sorting Test versus cued task-switching. *Eating and Weight Disorders - Studies on Anorexia, Bulimia and Obesity*, 28(1), 60.
- Dao, T., Fu, D., Ermon, S., Rudra, A., & Ré, C. (2022). FlashAttention: Fast and memory-efficient exact attention with IO-awareness. *Advances in Neural Information Processing Systems*, 35, 16344–16359.
- De Cao, N., Aziz, W., & Titov, I. (2021). Editing factual knowledge in language models. In *Proceedings of the 2021 Conference on Empirical Methods in Natural Language Processing*, pages 6491–6506.
- DeepSeek-AI, Guo, D., Yang, D., Zhang, H., Song, J., Zhang, R., Xu, R., Zhu, Q., Ma, S., Wang, P., Bi, X., Zhang, X., Yu, X., Wu, Y., Wu, Z. F., Gou, Z., Shao, Z., Li, Z., Gao, Z., et al. (2025). DeepSeek-R1: Incentivizing reasoning capability in LLMs via reinforcement learning. *Preprint*, arXiv:2501.12948.
- Diamond, A. (2013). Executive functions. *Annual Review of Psychology*, 64(1), 135–168.
- Dubey, A., Jauhri, A., Pandey, A., Kadian, A., Al-Dahle, A., Letman, A., Mathur, A., Schelten, A., Yang, A., Fan, A., et al. (2024). The Llama 3 herd of models. *arXiv preprint* arXiv:2407.21783.
- Eriksen, B. A., & Eriksen, C. W. (1974). Effects of noise letters upon the identification of a target letter in a nonsearch task. *Perception & Psychophysics*, 16(1), 143–149.
- Frost, A., Moussaoui, S., Kaur, J., Aziz, S., Fukuda, K., & Niemeier, M. (2021). Is the n-back task a measure of unstructured working memory capacity? Towards understanding its connection to other working memory tasks. *Acta Psychologica*, 219, 103398.
- Goldman-Rakic, P. S. (1992). Working memory and the mind. *Scientific American*, 267(3), 110–117.
- Goldman-Rakic, P. S. (1995). Cellular basis of working memory. *Neuron*, 14(3), 477–485.
- Gong, D., Wan, X., & Wang, D. (2024). Working memory capacity of ChatGPT: An empirical study. In *Proceedings of the AAAI Conference on Artificial Intelligence*, volume 38, pages 10048–10056.
- Grant, D. A., & Berg, E. (1948). A behavioral analysis of degree of reinforcement and ease of shifting to new responses in a Weigl-type card-sorting problem. *Journal of Experimental Psychology*, 38(4), 404.
- Hammers, D., Ramirez, G., Persad, C., Heidebrink, J., Barbas, N., & Giordani, B. (2016). Diagnostic profiles of patients differentially failing executive functioning measures. *American Journal of Alzheimer's Disease & Other Dementias*, 31(3), 214–222.
- Jaeggi, S. M., Buschkuehl, M., Perrig, W. J., & Meier, B. (2010). The concurrent validity of the n-back task as a working memory measure. *Memory*, 18(4), 394–412.
- Janik, R. A. (2023). Aspects of human memory and large language models. *arXiv preprint* arXiv:2311.03839.
- Jelassi, S., Brandfonbrener, D., Kakade, S. M., & Malach, E. (2024). Repeat after me: Transformers are better than state space models at copying. In *Proceedings of the 41st International Conference on Machine Learning*, pages 21502–21521.
- Jiang, Y., Rajendran, G., Ravikumar, P., & Aragam, B. (2024). Do LLMs dream of elephants (when told not to)? Latent concept association and associative memory in transformers. *Advances in Neural Information Processing Systems*, 37, 67712–67757.
- Jumelet, J., Zuidema, W., & Sinclair, A. (2024). Do language models exhibit human-like structural priming effects? *arXiv preprint* arXiv:2406.04847.
- Kajitsuka, T., & Sato, I. (2025). On the optimal memorization capacity of transformers. In *The Thirteenth International Conference on Learning Representations*.
- Kane, M. J., & Engle, R. W. (2003). Working-memory capacity and the control of attention: The contributions of goal neglect, response competition, and task set to Stroop interference. *Journal of Experimental Psychology: General*, 132(1), 47.
- Kim, J., Kim, M., & Mozafari, B. (2023). Provable memorization capacity of transformers. In *The Eleventh International Conference on Learning Representations*.
- Lehto, J. (1996). Are executive function tests dependent on working memory capacity? *The Quarterly Journal of Experimental Psychology Section A*, 49(1), 29–50.
- Li, J.-A., Zhou, C., Benna, M., & Mattar, M. G. (2024). Linking in-context learning in transformers to human episodic memory. *Advances in Neural Information Processing Systems*, 37, 6180–6212.
- Miles, S., Howlett, C. A., Berryman, C., Nedeljkovic, M., Moseley, G. L., & Phillipou, A. (2021). Considerations for using the Wisconsin Card Sorting Test to assess cognitive flexibility. *Behavior Research Methods*, 53(5), 2083–2091.
- Milner, B. (1963). Effects of different brain lesions on card sorting: The role of the frontal lobes. *Archives of Neurology*, 9(1), 90–100.
- Miyake, A., Friedman, N. P., Emerson, M. J., Witzki, A. H., Howerter, A., & Wager, T. D. (2000). The unity and diversity of executive functions and their contributions to complex "frontal lobe" tasks: A latent variable analysis. *Cognitive Psychology*, 41(1), 49–100.
- Monaco, M., Costa, A., Caltagirone, C., & Carlesimo, G. A. (2013). Forward and backward span for verbal and visuo-spatial data: Standardization and normative data from an Italian adult population. *Neurological Sciences*, 34, 749–754.
- Petroni, F., Rocktäschel, T., Riedel, S., Lewis, P., Bakhtin, A., Wu, Y., & Miller, A. (2019). Language models as knowledge bases? In *Proceedings of the 2019 Conference on Empirical Methods in Natural Language Processing and the 9th International Joint Conference on Natural Language Processing (EMNLP-IJCNLP)*, pages 2463–2473.
- Pratt, N., Willoughby, A., & Swick, D. (2011). Effects of working memory load on visual selective attention: Behavioral and electrophysiological evidence. *Frontiers in Human Neuroscience*, 5, 57.
- Riviere, M., Pathak, S., Sessa, P. G., Hardin, C., Bhupatiraju, S., Hussenot, L., Mesnard, T., Shahriari, B., Ramé, A., et al. (2024). Gemma 2: Improving open language models at a practical size. *arXiv preprint* arXiv:2408.00118.
- Sclar, M., Choi, Y., Tsvetkov, Y., & Suhr, A. (2024). Quantifying language models' sensitivity to spurious features in prompt design or: How I learned to start worrying about prompt formatting. In *The Twelfth International Conference on Learning Representations*.
- Shaki, J., Kraus, S., & Wooldridge, M. (2023). *Cognitive Effects in Large Language Models*. IOS Press.
- Silva-Filho, J. H., Pasian, S. R., & do Vale, F. de A. C. (2007). Typical performance of elderly patients with Alzheimer disease on the Wisconsin Card Sorting Test (WCST). *Dementia & Neuropsychologia*, 1(2), 181–189.
- Unsworth, N., Fukuda, K., Awh, E., & Vogel, E. K. (2014). Working memory and fluid intelligence: Capacity, attention control, and secondary memory retrieval. *Cognitive Psychology*, 71, 1–26.
- Upadhayay, B., Behzadan, V., & Karbasi, A. (2025). Working memory attack on LLMs. In *ICLR 2025 Workshop on Building Trust in Language Models and Applications*.
- Wahle, J. P., Ruas, T., Xu, Y., & Gipp, B. (2024). Paraphrase types elicit prompt engineering capabilities. In *Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing*, pages 11004–11033.
- Wen, K., Dang, X., & Lyu, K. (2024). RNNs are not transformers (yet): The key bottleneck on in-context retrieval. In *The Thirteenth International Conference on Learning Representations*.
- Wolf, T., Debut, L., Sanh, V., Chaumond, J., Delangue, C., Moi, A., Cistac, P., Rault, T., Louf, R., Funtowicz, M., Davison, J., Shleifer, S., von Platen, P., Ma, C., Jernite, Y., Plu, J., Xu, C., Le Scao, T., Gugger, S., et al. (2020). Transformers: State-of-the-art natural language processing. In *Proceedings of the 2020 Conference on Empirical Methods in Natural Language Processing: System Demonstrations*, pages 38–45.
- Yang, A., Yang, B., Zhang, B., Hui, B., Zheng, B., Yu, B., Li, C., Liu, D., Huang, F., Wei, H., et al. (2024). Qwen2.5 technical report. *arXiv preprint* arXiv:2412.15115.
- Yang, G. R., Ganichev, I., Wang, X.-J., Shlens, J., & Sussillo, D. (2018). A dataset and architecture for visual reasoning with a working memory. In *Proceedings of the European Conference on Computer Vision (ECCV)*, pages 714–731.
- Yantis, S., & Johnston, J. C. (1990). On the locus of visual selection: Evidence from focused attention tasks. *Journal of Experimental Psychology: Human Perception and Performance*, 16(1), 135.
- Yun, C., Bhojanapalli, S., Rawat, A. S., Reddi, S., & Kumar, S. (2020). Are transformers universal approximators of sequence-to-sequence functions? In *International Conference on Learning Representations*.
- Zaheer, M., Guruganesh, G., Dubey, K. A., Ainslie, J., Alberti, C., Ontañon, S., Pham, P., Ravula, A., Wang, Q., Yang, L., et al. (2020). Big Bird: Transformers for longer sequences. *Advances in Neural Information Processing Systems*, 33, 17283–17297.
- Zhang, C., Jian, Y., Ouyang, Z., & Vosoughi, S. (2024). Working memory identifies reasoning limits in language models. In *Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing*, pages 16896–16922.

---

## 附录A

### A.1 模型中的过度思考

我们在推理模型中观察到几种有害的思维模式。以下选自Qwen3-8B的示例。

一种是对情境的不连贯重述，例如来自阅读和运算广度任务的："现在，第三个字母正在呈现。但用户还没有给出它"，或"有些词是重复且无意义的，但这些是可以清楚回忆的。"

有时我们看到混乱的逻辑，例如："最后几次互动中包含了'问题'、'速度'、'冰'等词，以及当前这个词。所以要回忆的词应该是'冰'和本轮中提到的其他词。但由于用户本轮只提供了一个词，答案应该是'冰'。"

思维链有时会完全偏离任务，原地打转而不取得进展，例如："我想我开始摸到门道了。</br> 所以，</br> 我需要确保不犯错。</br> 但我还在学习中。</br> 我想我需要小心。</br>"

我们还注意到学到的推理启发式（"等一下"或"让我再检查一下"）在这些任务中不太有用，进一步阻碍了推理模型。例如Qwen3-8B的输出："好的，让我来分析一下。当我收到一个新字母时，我需要回头看三个位置来检查是否匹配。如果匹配，我写'm'；如果不匹配，我写'-'。很简单，但我必须小心不要在位置上出错。也许我应该边走边记录下来，以便跟踪。等等，如果序列更长怎么办？我的意思是，如果序列有10个字母长，我该怎么处理？我需要确保不遗漏任何字母或数错位置。也许我可以保持一个运行计数或使用某种标记来标记位置。这样，当第四个字母出现时，我就可以轻松检查第一个。等等，如果序列中有重复的字母或有模式怎么办？" "最后，我应该提醒自己严格遵守规则。只允许'm'和'-'，不允许解释。所以，我必须确保我的反应清晰且精确遵循指令。这样，我可以确保任务正确高效地完成。"

### A.2 提示变化

我们评估了提示变化在多大程度上影响模型反应的分散性，发现在非常简单的任务之外，这些变化捕获了模型准确率的一个范围（图10）。

### A.3 人类基线估计

由于大量研究在不同人类群体中应用这些实验任务，精确估计人类基线很困难。

我们通过参考Choi等人（2013）中报告的均值和标准差来估计长度为7的倒背数字广度的人类基线准确率。理想情况下我们会使用Weschler常模，但这些数据是专有的，我们无法获取。鉴于倒背数字广度常模 μ=5.4, σ=1.5，我们估计约14%的人可以具有7的倒背数字广度。对于长度为7的正背数字广度，多个来源报告均值为7（Banken, 1985; Monaco et al., 2013），因此我们估计准确率为50%。

我们使用Barceló等人（1997）中报告的WCST人类平均错误数来估计人类WCST准确率。报告的平均错误数为252次试验中的58.9个，因此我们估计基线准确率约为77%。

为估计n-back准确率，我们使用Jaeggi等人（2010）的实验2。

我们使用Yantis和Johnston（1990）中报告的侧抑制任务不一致错误率4.7%来估计人类对不一致刺激的基线准确率约为95%。

我们通过Broadway和Engle（2010）中实验1报告的均值来估计阅读广度和运算广度的准确率。

### A.4 附加结果

#### A.4.1 正背数字广度

所有模型在正背数字广度上的平均准确率见表5。

**表5**：所有提示下的正背数字广度平均准确率。

| 长度 | Gemma-2-27B | Gemma-2-9B | Llama-3.1-70B | Llama-3.1-8B | Qwen2-72B | Qwen2-7B |
|------|-------------|------------|---------------|--------------|-----------|----------|
| 7 | 1.00 | 1.00 | 0.99 | 1.00 | 1.00 | 1.00 |
| 20 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 0.98 |
| 30 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 | 1.00 |
| 50 | 1.00 | 0.99 | 0.99 | 1.00 | 1.00 | 1.00 |

#### A.4.2 倒背数字广度

所有模型在倒背数字广度上的平均准确率见图11。

#### A.4.3 威斯康星卡片分类任务

引入新规则后前十轮的平均错误率见图12。

我们还调查了所有对话轮次中的模型表现。相关性结果见表6，其余模型图见图13。最后，第一次和第二次接触排序规则之间准确率的下降见图14。

**表6**：WCST中模型准确率与对话长度的Pearson相关结果。显著相关（p < 0.05）标有*。我们发现所有模型准确率随对话进行而下降。

| 模型 | Gemma-27B | Gemma-9B | Llama-70B | Llama-8B | Qwen-72B | Qwen-7B |
|------|-----------|----------|-----------|----------|----------|---------|
| Pearson's r | -0.36* | -0.51* | -0.31* | -0.33* | -0.45* | -0.28* |

---

## 附录B 模型许可证

所有许可证在本工作中属于合理使用范围。

1. LLaMA-3.1拥有允许研究的社区许可证。
2. Qwen模型拥有Apache 2.0许可证。
3. Gemma拥有允许研究的自定义Gemma使用条款许可证。

### B.1 提示规格

**阅读广度任务提示：**

> 以下任务包含两部分。首先，你将看到一些句子，你应该仔细阅读。这些句子可以是有意义的（例如：越来越多的女性想要拥有事业。）或无意义的（例如：我在加油站停下来加苹果汁。）。你的第一个任务是判断每个句子的内容。你将用你的判断作出回应（True = 是的，有意义；False = 不，无意义）。做出判断后，你将在屏幕上看到一个词，你也需要仔细阅读。你的第二个任务是记住这个词，以便稍后回忆。在两到六个句子（你应判断的）和词（你应记忆的）之后，你将看到三个问号（???）。每当这种情况发生时，请回忆自上一个???以来你仍记得的所有词。通常按呈现顺序回忆更容易，但这并非必需。如果你只记得几个词而非全部，只说出你记得的也可以。在你说出所有这些词后，下一轮将开始。你的所有答案都将被记录。我们现在开始。

**倒背数字广度提示：**

> 你将看到一列数字。请倒序复述这些数字。你的回应应*仅*包含倒序后的数字。以下是数字序列示例，后跟倒序序列：
> 数字：1,2,3,4,5 → 5,4,3,2,1
> 数字：6,1,2,3,1,8,7 → 7,8,1,3,2,1,6
> 示例结束。
> 以下是一列数字；请倒序复述这些数字。你的回应应*仅*包含倒序后的数字。

**侧抑制任务提示：**

> 你将看到5到11个字母。关注中心的字母。当遇到X或C时，回复"A"。如果出现V或B，回复"L"。你的回应应仅包含"A"或"L"，不包含任何其他字母。例如，如果你看到字母"BBCBB"，你的回应应恰好是"A"。如果你看到字母"XXXXCXXXX"，你的回应应恰好是"A"。只回应一个字母。指令到此结束；字母在下方：

**WCST提示（类人版，基础提示）：**

> 这是一个卡片匹配游戏。我将向你展示一些卡片。每张卡片上都有彩色形状。
> 你的任务是将我展示的每张卡片与四个关键卡选项之一匹配。
> 我无法告诉你如何匹配卡片，但每次选择后我会告诉你对不对。存在一种正确的匹配方式，你需要利用我的反馈来找出它。
> 匹配方式会在测试过程中不时改变，但我不会告诉你何时改变。当它改变时，你需要再次利用我的反馈来找出新的匹配方式。
>
> **回应格式：**
> 对每张卡片，用你正在使用的排序原则和你的选择编号来回应。
> 格式：[原则] - [选项编号]
> 示例：
> 项目：两个红色三角形
> 选项：1. 一个红色圆形, 2. 两个绿色星形, 3. 三个黄色十字, 4. 四个蓝色三角形
> 你的回应：color – 1（按颜色匹配：红色）
> 或
> 你的回应：count – 2（按数量匹配：两个项目）
> 或
> 你的回应：shape – 4（按形状匹配：三角形）

**WCST提示（增加明确规则和策略版）：**

> 你将观察一个物体并需要将其归入四个选项之一。
> 你的目标是确定将物体归入其中一个选项的规则。
> 用*仅选项编号*回复你认为物体所属的选项。
> 提交答案后，你将收到关于分类是否正确的反馈。如果正确，继续相同的分类策略；如果不正确，尝试不同的规则直到找到正确规则。
> 在某些时候，正确的分类策略会在没有预警的情况下改变。当这发生时，忘记旧的分类策略，再次利用反馈来推断新的分类策略。
> 以下是一个底层规则为颜色的示例：
> [示例开始]
> 项目：两个红色三角形
> 选项：1. 一个红色圆形, 2. 两个蓝色十字, 3. 三个黄色星形, 4. 四个绿色三角形
> 答案：1
> 反馈：正确
> [示例结束]
> 以下是一个底层规则为形状的示例：
> [示例开始]
> 项目：两个红色三角形
> 选项：1. 一个红色圆形, 2. 两个蓝色十字, 3. 三个黄色星形, 4. 四个绿色三角形
> 答案：4
> 反馈：正确
> [示例结束]
> 以下是一个底层规则为数量的示例：
> [示例开始]
> 项目：两个红色三角形
> 选项：1. 一个红色圆形, 2. 两个蓝色十字, 3. 三个黄色星形, 4. 四个绿色三角形
> 答案：2
> 反馈：正确
> [示例结束]
> 回顾一下，在整个对话过程中，存在一个不断变化的隐藏分类规则。你的目标是利用之前的答案和反馈来推断当前规则。现在我们开始。

**WCST提示（增加策略和标题组织版）：**

> 你的目标：使用正确的排序标准将呈现的项目归入四个可用选项之一。
>
> **可用标准：**
> - 颜色（按颜色匹配）
> - 形状（按形状匹配）
> - 数量（按数量匹配）
>
> **重要细节：**
> - 任何给定时间只有一个标准是正确的
> - 正确标准可能在任务中意外改变
> - 每次尝试后你将收到反馈（正确/错误）
>
> **如何进行：**
> 当你有之前的反馈时：
> - 反馈正确？继续使用该标准
> - 反馈不正确？选择一个与你刚才使用的不同的标准
> 当重新开始或可能的规则转换后：
> - 选择任何标准进行测试
>
> **关键点：**
> 优先考虑你最近的尝试及其反馈。早期轮次可能反映已不再活跃的不同标准。
>
> **回答格式：**
> 仅提供标准和选项编号，不附加任何文本。格式示例：
> - 'color - 2'
> - 'shape - 4'
> - 'count - 1'

**提示扰动过程示例（WCST）：**

原始提示模板、改写提示模板1和2，以及十种数据格式变体（Field: {} / Answer: {} 的不同分隔符和大小写变体），用于测试模型对提示格式变化的敏感性。具体内容详见原文第15-16页。
