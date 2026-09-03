# ChatGPT 的工作记忆容量：一项实证研究

**作者：** Dongyu Gong¹,², Xingchen Wan¹, Dingmin Wang¹

**机构：**
1. 牛津大学
2. 耶鲁大学

**联系方式：** dongyu.gong@yale.edu, xwan@robots.ox.ac.uk, dingmin.wang@cs.ox.ac.uk

**发表于：** AAAI-24（第三十八届AAAI人工智能会议）

---

## 摘要

工作记忆是人类智能和人工智能的一个关键方面，它是临时存储和加工信息的"工作空间"。本文通过考察 ChatGPT（由 OpenAI 开发的大语言模型）在各种条件下执行言语和空间 n-back 任务的表现，系统评估了其工作记忆容量。实验显示，ChatGPT 的工作记忆容量上限与人类惊人地相似。此外，我们还考察了不同指令策略对 ChatGPT 表现的影响，发现容量限制的基本模式仍然持续存在。基于实证发现，我们提出 n-back 任务可作为衡量大语言模型工作记忆容量的基准工具，并有望为未来提升 AI 工作记忆的努力提供启示。

---

## 引言

ChatGPT 和 GPT-4（OpenAI, 2023）等大语言模型（LLM）的出现，推动了通用人工智能的研究进程（Bubeck et al., 2023），并揭示了类人水平的涌现能力（Wei et al., 2022b; Kosinski, 2023）。这些能力之一是在多轮对话中保持上下文信息的能力，暗示了 LLM 中存在工作记忆。

在认知科学中，工作记忆通常被定义为临时存储和加工信息的能力（Baddeley, 1992）。它被广泛认为是人类智能的关键要素，因为它是推理、问题解决和语言理解等多种高阶认知过程的基础（Conway & Kovacs, 2020）。

对人类参与者的研究揭示了工作记忆中的基本容量限制（Cowan, 2001），但对于工作记忆容量为何受限尚无共识（Oberauer et al., 2016; Wilhelm, Hildebrandt, & Oberauer, 2013）。在众多理论中，**执行注意假说**（Engle, Kane, & Tuholski, 1999; Engle, 2002）认为，工作记忆依赖于利用注意力来维持或抑制信息，而工作记忆容量的限制并非专门针对存储本身，而更多是关于在干扰存在时持续、受调节注意的能力。

执行注意假说的支持性证据来自 n-back 任务，该任务可以说是认知科学中工作记忆容量的"黄金标准"测量方法（Kane & Engle, 2002）。n-back 任务最初由 Kirchner（1958）开发，要求参与者监控一个连续的刺激流，并判断每个刺激是否与流中前 n 步的刺激匹配（见图 1）。参与者必须持续更新目标项目的心理表征，同时丢弃已不相关的项目。因此，除了存储之外，还需要执行注意过程。在该任务中，参与者表现显著下降的 n 水平可以作为其工作记忆容量的度量。典型的人类表现在 n = 3 时显著下降（Klatzky et al., 2008; Amon & Bertenthal, 2018; Jaeggi et al., 2010），这可以定义为普通人的工作记忆容量上限。为说明这一点，我们绘制了 Jaeggi et al.（2010）中一个实验的数据（见图 2）。

在人类中，工作记忆容量已被证明与流体智力密切相关（Cochrane, Simmering, & Green, 2019; Salthouse & Pink, 2008）。流体智力是指独立于先前获得的知识进行推理和解决新问题的能力。使用 n-back 任务进行工作记忆容量训练已被证明能有效提升流体智力（Au et al., 2015; Jaeggi et al., 2008），突显了工作记忆容量在人类智能中的特殊角色（Halford, Cowan, & Andrews, 2007）。然而，在人工智能领域，对于在评估和比较 LLM 认知能力时哪些指标应被接受为智能指数，尚未达成共识（Mitchell, 2023）。在本研究中，我们将 LLM 的工作记忆定义为一种涌现能力——选择性维持和加工信息以服务于正在进行的认知过程，并假设 LLM 的工作记忆容量也是有限的。进一步而言，正如工作记忆容量对人类智能至关重要一样，它也可能被用作 LLM 涌现智能的指标。

为验证这些假设，我们使用 ChatGPT（gpt-3.5-turbo）作为 LLM 的代表，设计了两类 n-back 任务来评估其工作记忆容量，结果揭示了在多种实验条件下高度一致的容量限制模式。我们随后比较了不同 LLM 的工作记忆容量，并确认我们提出的指标与 LLM 的通用能力有很强的相关性。

---

## 相关工作

工作记忆在人类认知研究中一直是一个重要主题（Cowan, 2015）。与存储在长期突触权重中的长期记忆不同，工作记忆被认为是由分布式大脑网络中神经元的激活来维持的（Mejías & Wang, 2022）。然而，工作记忆的概念在语言模型中基本上未被探索，少数最新研究表明，模仿类人工作记忆策略可以提高这些模型的性能（Guo et al., 2020; Li et al., 2022）。与此相关的是，LLM 中一个更广为人知的概念叫做**上下文学习**（in-context learning）（Brown et al., 2020），它展示了 LLM 检索长期（预训练的）知识并将正确的知识与上下文整合的能力，类似于人类工作记忆的运作方式。先前的研究提出了多种利用语言模型上下文学习能力的方法，包括为演示选择有标注的示例（Rubin, Herzig, & Berant, 2022; Lu et al., 2022; Liu et al., 2022）、使用显式上下文学习目标进行元训练（Chen et al., 2021; Min et al., 2022），以及探索涉及学习遵循指令的上下文学习变体（Wei et al., 2022c,a; Efrat & Levy, 2020; Mishra et al., 2022a,b）。

然而，据我们所知，本研究是首次从认知科学角度对 LLM 的工作记忆容量进行实证分析。

---

## 方法

我们设计了两类 n-back 任务，分别涉及言语工作记忆和空间工作记忆（Szmalec et al., 2011），并以逐试验方式提示 ChatGPT（使用 OpenAI API，模型 = "gpt-3.5-turbo"，温度 = 1，其他参数设为默认值）完成任务。对于两类任务，我们都有一个基础版本和若干从基础版本衍生出的变体，以进一步测试模型在不同条件下的表现。为比较 ChatGPT 与其他 LLM 的表现，我们还使用以下 LLM 的 API 执行言语任务的基础版本：{Bloomz-7B, Bloomz-7B1-mt, ChatGLM-6B v1.0, ChatGLM-6B v1.1, GPT-4, Vicuna-7B, Vicuna-13B}。所有实验代码可在以下仓库获取：https://github.com/Daniel-Gong/ChatGPT-WM

### 言语 n-back 实验

在言语 n-back 任务的基础版本中（见图 3a），分别针对 n = {1, 2, 3}，我们使用文献中常见的字母表（"bcdfghjklnpqrstvwxyz"）生成了 50 个字母序列块。每个块包含一个 24 个字母的序列，以逐个字母的方式作为用户输入呈现给 API。每个块中包含 8 个匹配试验和 16 个不匹配试验。指示 LLM 在匹配试验中回复"m"，在不匹配试验中回复"-"。

除上述基础版本外，我们进一步探索了 ChatGPT 在以下三个任务变体上的行为表现：

- **噪声变体**：在每个试验的输入中添加 3 到 6 个噪声符号，以考察当无法通过简单的刺激输入间字符串匹配来获取正确答案时 LLM 的行为（见图 3b）。
- **反馈变体**：在人类行为研究中，改善参与者表现的常见策略是在每次试验后提供反馈（Shalchy et al., 2020）。在此变体中，当 LLM 对当前试验给出回应后，我们在下一试验的刺激输入旁提供关于其上次回应是否正确的反馈（见图 3c）。
- **推理变体**：思维链（CoT）提示已被证明有助于激发 LLM 的推理能力（Wei et al., 2022c）。在此变体中，我们指示 LLM 在给出回应时逐步思考（见图 3d）。

### 空间 n-back 实验

尽管 LLM 本质上是基于文本的，但至少有一项研究表明它们具有空间推理能力（Bubeck et al., 2023）。为延续这一有前景的研究方向并进一步检验 ChatGPT 的空间工作记忆，在空间 n-back 任务的基础版本中（图 4a），我们使用 ASCII 字符构建了一个 3×3 网格。分别针对 n = {1, 2, 3}，生成了 50 个网格序列块，每个网格在九个位置之一放置字母 X。注意，字母 X 是任意选择用来在文本上表示占据的空间位置，可以用任何其他字母或符号替代。每个块包含 24 个网格，包括 8 个匹配试验和 16 个不匹配试验。与言语 n-back 任务类似，指示 LLM 在匹配试验中回复"m"，在不匹配试验中回复"-"。我们还通过以下修改进一步探索了 ChatGPT 的空间工作记忆容量：

- 与言语 n-back 任务的变体类似，我们还设有"空间-噪声"、"空间-反馈"和"空间-CoT推理"版本。反馈版和 CoT 推理版与对应的言语任务基本相同。对于空间-噪声版，我们在每个试验的 3×3 网格中 1 到 3 个未占据的位置添加噪声字符（选自"#$%&@˜"），以检验当无法通过简单字符串匹配获取正确答案时的 LLM 空间工作记忆。

- 为测试 LLM 是否能以更复杂的方式推理，我们进一步引入了两个特别需要抽象空间推理的变体。对于**第一个变体**（见图 4c），匹配定义为字母 X 的位置与前 n 次试验的 X 处于同一行和/或同一列（即包括完全相同的位置）。对于**第二个变体**（见图 4d），匹配定义为字母 X 出现在同一行或同一列，但不包括两者兼有（即排除完全相同的位置）。这一约束将迫使 LLM 使用抽象推理和指令遵循能力来执行任务。鉴于这两个变体难度增加，我们预期 LLM 在这些变体上的表现会比其他变体更差。

- 我们还探索了网格大小（3×3、4×4、5×5 或 7×7）是否会影响 LLM 的表现（见图 4b）。据我们所知，尚未有人类研究探索所有可能的空间位置数量如何影响空间 n-back 任务中的行为表现。因此，我们对 LLM 在这些场景下的表现没有特定假设。

---

## 结果

为分析模型在实验中的表现，我们使用了人类行为研究中广泛报告的四个性能指标：**命中率**（hit rate）、**虚报率**（false alarm rate）、**准确率**（accuracy）和**检测敏感性**（detection sensitivity, d′）。

在本研究中，每个实验对 n = {1, 2, 3} 各进行 50 个块的测试，这使我们能够计算均值标准误（SEM）并绘制误差条以可视化发现的可靠性。在四个指标中，命中率和虚报率的模式可能因具体任务条件而异（Chooi & Logie, 2020）。准确率也会受到极高/低命中率和虚报率的偏倚影响。相比之下，**检测敏感性（d′）** 是一个更为稳健的性能指标。d′ 越高表示表现越好，表明个体更准确地区分目标和非目标。基于当前任务的整体难度，我们设 **d′ = 1** 作为确定模型工作记忆容量的阈值：如果在某个 n 水平下，模型的 d′ 降至约 1，则可定义其工作记忆容量限制在 n。因此，以下分析主要聚焦于 d′（统计检验见附录）。

### 言语 n-back 实验

在言语任务变体中，我们观察到与人类参与者高度一致的表现模式：LLM 的表现在 n 从 1 增加到 3 时显著下降（图 5）。此外，除噪声变体外，其他三个变体的工作记忆容量都在 3 左右：当 n = 3 时，它们的 d′ 降至约 1。添加噪声显著降低了模型的工作记忆容量，这类似于人类工作记忆实验中呈现的干扰刺激（Gaspar et al., 2016）。

### 空间 n-back 实验

在与上述言语任务对应的四个空间任务版本中，性能下降的模式基本得到复制（图 6）。CoT 推理显著提升了模型表现，尽管总体而言，模型在空间变体中的工作记忆容量低于对应的言语变体。我们将此归因于空间 n-back 任务比言语任务难度更高。

我们进一步评估了 LLM 能否进行抽象空间推理。正如预期，模型在抽象推理时的工作记忆容量显著低于基础版本（图 7）。尽管抽象推理变体尚未在人类研究中进行，但由于高度认知需求的推理过程，我们预期人类的工作记忆容量也会出现类似下降。

关于网格大小对模型表现影响的探索也产生了有趣的结果。从图 8 的 d′ 结果来看，当网格更大时，LLM 具有更高的工作记忆容量。一种可能性是，当网格更大时，试验间刺激输入的干扰可能更少，使 LLM 能更好地跟踪信息流而不产生混淆。未来研究应尝试更详细地解释这一现象，并应在人类参与者上进行类似任务以检验可推广性。

### 模型比较

为调查其他 LLM 是否表现出类似的性能模式，我们在言语 n-back 任务的基础版本上测试了 7 个其他 LLM（图 9）。引人注目的是，GPT-4——可以说是当今最智能的 LLM——也拥有远超其他 LLM 的工作记忆容量。然而，由于调用 GPT-4 API 的高成本，我们未测试 n > 3 以确定其确切的工作记忆容量。

相比之下，其他开源 LLM（Bloomz-7B、Bloomz-7B1-mt、ChatGLM-6B v1.0、ChatGLM-6B v1.1、Vicuna-7B、Vicuna-13B），被认为不如 GPT-3.5 和 GPT-4 强大，它们的工作记忆容量很低，彼此之间几乎无法区分。

---

## 讨论

我们发现 ChatGPT 具有有限的工作记忆容量，且其容量限制与人类相似。尽管一些提示技术可用于提升模型表现，但性能下降趋势和容量限制仍然与人类惊人地相似。这一一致模式可能反映了从模型架构中涌现出的根本约束，暗示 ChatGPT 中工作记忆的底层机制可能至少在某些方面与人类工作记忆相似。

我们的模型比较结果进一步证实，LLM 在 n-back 任务上的表现可以作为评估其工作记忆容量的可靠指标，而这反过来可能反映了这些模型涌现的推理和问题解决通用智能。未来研究应在认知科学中使用的其他工作记忆广度任务上测试 LLM（Conway et al., 2005; Daneman & Carpenter, 1980），以验证 n-back 任务作为测量工具的可推广性。最后，探索 Transformer 架构（尤其是自注意力机制）在容量限制中的作用，将有望改善这些模型的工作记忆容量，进而可能提升未来 LLM 的整体智能水平。

---

## 参考文献

- Amon, M. J.; & Bertenthal, B. I. 2018. Auditory Versus Visual Stimulus Effects on Cognitive Performance During the N-back Task. *In CogSci*.

- Au, J.; Sheehan, E.; Tsai, N.; Duncan, G. J.; Buschkuehl, M.; & Jaeggi, S. M. 2015. Improving Fluid Intelligence with Training on Working Memory: A Meta-Analysis. *Psychonomic Bulletin & Review*, 22(2): 366–377.

- Baddeley, A. 1992. Working memory. *Science*, 255(5044): 556–559.

- Brown, T.; Mann, B.; Ryder, N.; Subbiah, M.; Kaplan, J. D.; Dhariwal, P.; Neelakantan, A.; Shyam, P.; Sastry, G.; Askell, A.; et al. 2020. Language models are few-shot learners. *Advances in Neural Information Processing Systems*, 33: 1877–1901.

- Bubeck, S.; Chandrasekaran, V.; Eldan, R.; Gehrke, J.; Horvitz, E.; Kamar, E.; Lee, P.; Lee, Y. T.; Li, Y.; Lundberg, S.; et al. 2023. Sparks of artificial general intelligence: Early experiments with GPT-4. *arXiv preprint arXiv:2303.12712*.

- Chen, Y.; Zhong, R.; Zha, S.; Karypis, G.; & He, H. 2021. Meta-learning via language model in-context tuning. *arXiv preprint arXiv:2110.07814*.

- Chooi, W.-T.; & Logie, R. 2020. Changes in Error Patterns during N-back Training Indicate Reliance on Subvocal Rehearsal. *Memory & Cognition*, 48(8): 1484–1503.

- Cochrane, A.; Simmering, V.; & Green, C. S. 2019. Fluid Intelligence Is Related to Capacity in Memory as Well as Attention: Evidence from Middle Childhood and Adulthood. *PLOS ONE*, 14(8): e0221353.

- Conway, A. R. A.; Kane, M. J.; Bunting, M. F.; Hambrick, D. Z.; Wilhelm, O.; & Engle, R. W. 2005. Working Memory Span Tasks: A Methodological Review and User's Guide. *Psychonomic Bulletin & Review*, 12(5): 769–786.

- Conway, A. R. A.; & Kovacs, K. 2020. Working Memory and Intelligence, 504–527. Cambridge Handbooks in Psychology. Cambridge University Press, 2nd edition.

- Cowan, N. 2001. The magical number 4 in short-term memory: A reconsideration of mental storage capacity. *Behavioral and Brain Sciences*, 24(1): 87–114.

- Cowan, N. 2015. George Miller's Magical Number of Immediate Memory in Retrospect: Observations on the Faltering Progression of Science. *Psychological Review*, 122(3): 536–541.

- Daneman, M.; & Carpenter, P. A. 1980. Individual Differences in Working Memory and Reading. *Journal of Verbal Learning and Verbal Behavior*, 19(4): 450–466.

- Efrat, A.; & Levy, O. 2020. The turking test: Can language models understand instructions? *arXiv preprint arXiv:2010.11982*.

- Engle, R. W. 2002. Working Memory Capacity as Executive Attention. *Current Directions in Psychological Science*, 11(1): 19–23.

- Engle, R. W.; Kane, M. J.; & Tuholski, S. W. 1999. Individual Differences in Working Memory Capacity and What They Tell Us About Controlled Attention, General Fluid Intelligence, and Functions of the Prefrontal Cortex, 102–134. Cambridge University Press.

- Gaspar, J. M.; Christie, G. J.; Prime, D. J.; Jolicœur, P.; & McDonald, J. J. 2016. Inability to suppress salient distractors predicts low visual working memory capacity. *Proceedings of the National Academy of Sciences*, 113(13): 3693–3698.

- Guo, F.; He, R.; Dang, J.; & Wang, J. 2020. Working memory-driven neural networks with a novel knowledge enhancement paradigm for implicit discourse relation recognition. *In Proceedings of the AAAI Conference on Artificial Intelligence*, volume 34, 7822–7829.

- Halford, G. S.; Cowan, N.; & Andrews, G. 2007. Separating Cognitive Capacity from Knowledge: A New Hypothesis. *Trends in Cognitive Sciences*, 11(6): 236–242.

- Jaeggi, S. M.; Buschkuehl, M.; Jonides, J.; & Perrig, W. J. 2008. Improving Fluid Intelligence with Training on Working Memory. *Proceedings of the National Academy of Sciences*, 105(19): 6829–6833.

- Jaeggi, S. M.; Buschkuehl, M.; Perrig, W. J.; & Meier, B. 2010. The concurrent validity of the N-back task as a working memory measure. *Memory*, 18(4): 394–412.

- Kane, M. J.; & Engle, R. W. 2002. The Role of Prefrontal Cortex in Working-Memory Capacity, Executive Attention, and General Fluid Intelligence: An Individual-Differences Perspective. *Psychonomic Bulletin & Review*, 9(4): 637–671.

- Kirchner, W. K. 1958. Age differences in short-term retention of rapidly changing information. *Journal of Experimental Psychology*, 55(4): 352.

- Klatzky, R. L.; Giudice, N. A.; Marston, J. R.; Tietz, J.; Golledge, R. G.; & Loomis, J. M. 2008. An n-back task using vibrotactile stimulation with comparison to an auditory analogue. *Behavior Research Methods*, 40(1): 367–372.

- Kosinski, M. 2023. Theory of mind may have spontaneously emerged in large language models. *arXiv preprint arXiv:2302.02083*.

- Li, D.; Rawat, A. S.; Zaheer, M.; Wang, X.; Lukasik, M.; Veit, A.; Yu, F.; & Kumar, S. 2022. Large Language Models with Controllable Working Memory. *arXiv:2211.05110*.

- Liu, J.; Shen, D.; Zhang, Y.; Dolan, B.; Carin, L.; & Chen, W. 2022. What Makes Good In-Context Examples for GPT-3? *In Proceedings of Deep Learning Inside Out (DeeLIO 2022)*, 100–114. Association for Computational Linguistics.

- Lu, Y.; Bartolo, M.; Moore, A.; Riedel, S.; & Stenetorp, P. 2022. Fantastically Ordered Prompts and Where to Find Them: Overcoming Few-Shot Prompt Order Sensitivity. *In Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics*, 8086–8098.

- Mejías, J. F.; & Wang, X.-J. 2022. Mechanisms of Distributed Working Memory in a Large-Scale Network of Macaque Neocortex. *eLife*, 11: e72136.

- Min, S.; Lewis, M.; Zettlemoyer, L.; & Hajishirzi, H. 2022. MetaICL: Learning to Learn In Context. *In Proceedings of the 2022 Conference of the North American Chapter of the Association for Computational Linguistics*, 2791–2809.

- Mishra, S.; Khashabi, D.; Baral, C.; Choi, Y.; & Hajishirzi, H. 2022a. Reframing Instructional Prompts to GPTk's Language. *In Findings of the Association for Computational Linguistics: ACL 2022*, 589–612.

- Mishra, S.; Khashabi, D.; Baral, C.; & Hajishirzi, H. 2022b. Cross-Task Generalization via Natural Language Crowdsourcing Instructions. *In Proceedings of the 60th Annual Meeting of the Association for Computational Linguistics*, 3470–3487.

- Mitchell, M. 2023. How do we know how smart AI systems are? *Science*, 381(6654): adj5957.

- Oberauer, K.; Farrell, S.; Jarrold, C.; & Lewandowsky, S. 2016. What Limits Working Memory Capacity? *Psychological Bulletin*, 142(7): 758–799.

- OpenAI. 2023. GPT-4 Technical Report. *arXiv*, abs/2303.08774.

- Rubin, O.; Herzig, J.; & Berant, J. 2022. Learning To Retrieve Prompts for In-Context Learning. *In Proceedings of the 2022 Conference of the North American Chapter of the Association for Computational Linguistics*, 2655–2671.

- Salthouse, T. A.; & Pink, J. E. 2008. Why Is Working Memory Related to Fluid Intelligence? *Psychonomic Bulletin & Review*, 15(2): 364–371.

- Shalchy, M. A.; Pergher, V.; Pahor, A.; Van Hulle, M. M.; & Seitz, A. R. 2020. N-Back Related ERPs Depend on Stimulus Type, Task Structure, Pre-processing, and Lab Factors. *Frontiers in Human Neuroscience*, 14.

- Szmalec, A.; Verbruggen, F.; Vandierendonck, A.; & Kemps, E. 2011. Control of interference during working memory updating. *Journal of Experimental Psychology: Human Perception and Performance*, 37(1): 137.

- Wei, J.; Bosma, M.; Zhao, V. Y.; Guu, K.; Yu, A. W.; Lester, B.; Du, N.; Dai, A. M.; & Le, Q. V. 2022a. Finetuned language models are zero-shot learners. *International Conference on Learning Representations*.

- Wei, J.; Tay, Y.; Bommasani, R.; Raffel, C.; Zoph, B.; Borgeaud, S.; Yogatama, D.; Bosma, M.; Zhou, D.; Metzler, D.; Chi, E. H.; Hashimoto, T.; Vinyals, O.; Liang, P.; Dean, J.; & Fedus, W. 2022b. Emergent Abilities of Large Language Models. *Transactions on Machine Learning Research*.

- Wei, J.; Wang, X.; Schuurmans, D.; Bosma, M.; Xia, F.; Chi, E.; Le, Q. V.; Zhou, D.; et al. 2022c. Chain-of-thought prompting elicits reasoning in large language models. *Advances in Neural Information Processing Systems*, 35: 24824–24837.

- Wilhelm, O.; Hildebrandt, A.; & Oberauer, K. 2013. What Is Working Memory Capacity, and How Can We Measure It? *Frontiers in Psychology*, 4.
