# 补充材料

## Transformer注意力中的执行控制缺陷

**Suketu Chandrakant Patel¹, Hongbin Wang², Jin Fan¹**

1. 纽约市立大学皇后学院心理学系，美国纽约皇后区 11367
2. 德克萨斯A&M大学医学院，美国休斯顿 77030

**通讯方式：**
- Suketu Chandrakant Patel: suketu.patel18@qmail.cuny.edu
- Hongbin Wang 博士: hongbinwang@tamu.edu
- Jin Fan 博士: jin.fan@qc.cuny.edu

---

## 补充引言

### 执行控制的原理与意义

来自神经心理学和认知神经科学的大量文献已经证实，注意的执行控制与更广泛的执行功能共享一个共同的潜变量因子（Posner & Petersen, 1990; Miyake et al., 2000; Friedman & Miyake, 2017）。Stroop任务表现是前额叶完整性的可靠临床指标，该任务上的缺陷可以预测跨执行功能领域的更广泛损伤，包括计划、推理、认知灵活性、工作记忆更新和目标导向行为（Miyake et al., 2000; Diamond, 2013）。如果执行控制在生物认知中服务于这种整合性的、使能性的功能，那么它在人工系统中的缺失可能同样会限制其进行一般的、情境敏感的推理的能力。本研究测试的正是这种分离。如果Transformer注意力仅限于定向功能，那么需要执行控制的任务应当揭示系统性的缺陷——即使基本的注意性选择功能保持完好。

### 多模态LLM架构

多模态大语言模型通过将模态特定的表征投射到一个共享的嵌入空间中，使其在视觉、文本和音频之间通过自注意力机制进行交互，从而将这种能力扩展到多个模态（Radford et al., 2021; Dosovitskiy et al., 2021; OpenAI, 2023）。以LLaVA系列为代表的常见架构模式（Liu et al., 2023）遵循三阶段构建方式：首先，预训练的视觉编码器（通常是Vision Transformer; Dosovitskiy et al., 2021）提取块级视觉特征；然后，一个可学习的投影器将这些特征映射到语言模型的词元空间中；最后，预训练的LLM以自回归方式处理所得的多模态序列。

### 对自动化理论的挑战

引人注目的研究结果对纯粹自动化理论提出了挑战，证明阅读干扰依赖于反应模态：词似性梯度出现在口头Stroop任务中，但在手动任务中完全消失（Kinoshita et al., 2017）。多项对标准Stroop任务的修改已经挑战了关于自动化的核心假设。单字母着色范式大幅减少了Stroop干扰（Besner et al., 1997），尽管有研究表明这些效应代表的是一个连续体而非完全消除（Brown et al., 2002）。这些使用简单视觉操作的研究结果表明，阅读依赖于空间注意分布而非自动化激活。任务集范式进一步表明，词汇加工需要有意的参与，加工在任务要求建立之前会被延迟（O'Malley & Besner, 2012）。比例一致性效应揭示Stroop干扰依赖于一致与不一致试验的比例（Bugg et al., 2008），而改进的指向任务甚至可以产生反向Stroop效应（Durgin, 2000）。

### 情境与Gratton效应

Stroop任务中的情境效应为表征人类注意的适应性执行控制机制提供了关键洞察。这些效应体现在比例一致性效应中——不一致试验比例较高的区组显示出整体Stroop干扰减少，因为被试参与了增强的、持续的控制策略来应对增加的冲突（Logan & Zbrodoff, 1979; Bugg et al., 2008）。这反映了基于任务环境做出策略性、情境依赖性调整的能力。序列冲突适应，即Gratton效应——在一致刺激之后的不一致刺激试验之后的试验中Stroop干扰减小（Gratton et al., 1992），表明了反应性的、逐试验控制调整，即认知资源根据近期冲突动态分配。通过检验LLM是否表现出可比的情境依赖性干扰调节——在区组层面（比例一致性效应）和试验层面（序列适应）——我们可以评估基于Transformer的模型在多大程度上近似了注意的执行控制机制。因此，颜色Stroop效应和一致性序列效应的缺失将表明执行控制机制在基于Transformer的AI系统中并不起作用。这些模型所实现的任何涌现式近似都是任务特定的统计规律性，缺乏执行控制为生物认知所提供的那种领域一般性转移的架构基础——其意义不仅超越注意表现本身，还延伸到人工智能的更广泛架构。

---

## 补充讨论

### 多模态加工与解释约束

基于Transformer的模型既不是检索存储记录的数据库，也不是返回未修改文档的信息检索系统（Kambhampati, 2024），而是被训练来近似其训练语料库中词元概率分布的系统。一些多模态架构采用预训练的视觉编码器来提取视觉特征，用可学习的投影器将其映射到语言模型的词元空间，再用预训练的LLM以自回归方式处理所得的多模态序列（Liu et al., 2023）。由于GPT-4o（OpenAI, 2023）和Claude 3.5 Sonnet（Anthropic, 2024）是专有系统，其视觉处理流水线未公开披露，这种不透明性引入了解释性约束。我们的Stroop刺激以彩色词列表的图像形式呈现，因此表现取决于视觉编码和模态桥接的保真度；然而，我们无法确定地将观察到的缺陷归因于处理流水线的任何单一阶段。如果从视觉输入到行为输出的整合系统未能表现出执行控制的特征标志，那么确定这些失败是源于视觉编码、跨模态投射还是语言模型的序列处理，仍然是未来工作的重要问题。开放权重的架构——在这种架构中这种分解是可行的——将特别适合这条研究路线。重要的是，无论视觉信息如何进入系统，一个根本性问题仍然存在：这种形式的注意力是否足以解释注意网络框架所认定的对适应性、目标导向认知所必需的执行机制（Fan et al., 2002; Posner & Petersen, 1990）？

### 思维链（CoT）不等同于执行控制

解释我们研究发现的一个核心问题是：思维链（chain-of-thought, CoT）提示及相关支架技术是否构成了执行控制的类似物，还是代表了一种根本不同的计算策略——仅仅近似了执行控制的表面特征。对于"标准Transformer缺乏将优先关系表征为显式计算对象的机制"这一主张，一个自然的反对意见是：Transformer通过训练明显发展出了控制过程的功能类似物。机制可解释性研究已经识别出专门用于句法追踪、复制抑制和归纳的注意力头（Olsson et al., 2022; McDougall et al., 2024），最近的工作表明，编辑少至1%的注意力头就可以可靠地抑制或增强模型输出中的目标概念（Basile et al., 2025）。此外，在工作记忆任务上训练的纯注意力Transformer已经发展出了模仿额叶-纹状体回路的输入和输出门控机制，其中查询向量充当输出门，键向量充当输入门（Traylor et al., 2024）。与此相关的是，CoT提示被提议用于引发语言模型更深思熟虑的、结构化的推理（Wei et al., 2022），这就提出了一个问题：这类技术能否补偿执行功能方面的任何架构缺陷。其含义是，模仿神经回路的习得性门控策略，加上CoT支架逐步审议的能力，原则上应当能够补偿任何潜在的架构缺陷。

然而，这一推理忽略了一个关键区分——两种根本不同的计算机制之间的区分。人类认知控制采用架构上显式的优先机制，支持稳健的、组合性的和系统性可泛化的执行功能。通过维持分离的指令编码、冲突检测和默认覆盖机制，大脑实现了跨新异情境的系统性泛化。相比之下，Transformer依赖于对优先处理的涌现式近似：任务特定的统计规律性和利用表面层级分布模式的捷径启发式，而非编码问题的底层结构（Geirhos et al., 2020）。这些习得的捷径在训练数据的分布边界内可能足够用，但它们并不构成那种能够灵活适应新异冲突需求的组合性控制结构。CoT推理虽然表面类似于执行控制特有的序列审议，但在相同的根本约束下运作。它不是通过一个独立的监测系统来检测冲突并动态重新分配处理优先级，而是将问题分解为一系列自回归词元预测，每个预测都以前一个输出为条件。中间步骤并非由评估和覆盖默认处理的监督机制生成；它们是由与生成所有其他输出相同的下一个词元预测过程产生的。在这个意义上，CoT并没有将执行控制引入架构，而是扩展了相同的联想性、前馈计算展开的序列。其结果可能在训练数据提供了丰富的逐步推理示例的充分练习领域中近似审议，但它缺乏对注意进行执行控制的一般化机制。

我们的Stroop任务结果暴露了这种分离。当模型遇到自动化词阅读与目标导向颜色命名之间的干扰时，显式优先机制的缺失表现为在需求增加时无法解决竞争性反应编码同时维持稳定的任务集优势。值得注意的是，在Stroop任务的临床和实验应用中，表现期间的外显言语化策略并不被认为是抑制控制能力的可靠指标（MacLeod, 1991）。这类策略反映的是绕过任务旨在测量的自动化抑制机制的变通方法，就像CoT提供了一个序列支架来绕过——而非解决——底层冲突一样。这一平行对比突显了一个关键区别：真正的执行控制通过架构上专用的冲突检测和解决机制运作，而其通过捷径启发式和扩展的序列计算实现的表面近似则是根本不同的。

---

## 补充结果

### 错误类型与跨列表位置的分布

当模型在不一致试验中产生错误反应时，它们主要报告的是词义而非墨水颜色。这一模式与人类中观察到的经典Stroop干扰效应一致——优势性阅读反应侵入较弱的颜色命名反应。基于词阅读的错误而非随机或无关反应的普遍性，支持了我们的解释：在缺乏有效抑制控制的情况下，从词编码的语义信息与任务相关的颜色信息竞争，有时会覆盖后者。错误也不是在序列位置上均匀分布的。在较长列表中出现在较后位置的项目，表现退化更为明显，这表明随着情境长度增加，目标维持逐渐失败。这一模式与人类工作记忆研究中的发现相平行，其中近因效应和首因效应与认知负荷交互作用。在模型中，较早的项目受益于与任务指令的接近性，而较后的项目则受到累积干扰和目标激活减弱的影响。

### 比例操纵结果

关于比例操纵，我们的主要分析采用了标准的50/50一致-不一致比例，这是颜色Stroop范式中的常规做法，提供了对执行控制的严格测试，而不依赖于预先建立反应优势性。为评估稳健性，我们使用Claude Sonnet 4.5进行了一项预测试，采用80/20一致-不一致比例——这是go/no-go范式中常用于建立预先优势反应倾向的比例。结果显示了一致的表现缺陷（40项混合Stroop列表中总体准确率为70%）。关键的是，错误分析揭示了一个显著的分离：不一致试验的准确率为0%（0/8正确），而一致试验保持了87.5%的准确率（28/32正确），这与冲突解决的选择性失败而非一般性表现下降相一致。跨模型的比例效应的全面调查仍然是未来工作的重要方向。

---

## 补充方法

### 反应数量的变异性

我们观察到模型偶尔产生的反应少于或多于所呈现项目的数量。重要的是，这种模式在列表长度为10或更少时并不常见，但在20和40时变得明显更为频繁，且主要出现在混合和不一致条件中，而非不一致或中性试验中。我们将这种选择性模式解释为高认知负荷和语义冲突条件下目标维持失败的进一步证据。虽然指示模型提供固定数量的反应可能会减少缺失答案，但我们选择不实施这一做法，原因有几点。首先，它会改变我们在所有条件和列表长度上的一致指导方法，可能引入混淆。其次，显式的反应计数指令可能会人为地约束模型行为，掩盖底层缺陷而非解决它。第三，也是最重要的，这种提示增强对于较短列表长度和缺乏语义冲突的非词条件是不必要的。这种分离表明，缺失反应反映的是干扰条件下真实的处理限制，而非任务指令的模糊性。

### 基于列表的任务呈现方式的先例

一个方法论考量涉及任务呈现的格式。标准的人类Stroop实验逐个呈现试验，通常带有逐试验反馈，允许冲突适应和错误监测（Gratton et al., 1992），这种格式已成为用于研究冲突监测与冲突解决分离的功能神经影像学研究中计算机化范式的主导方法（Fan et al., 2003; Botvinick et al., 2001; Clayson & Larson, 2011; Hasegawa & Takahashi, 2014）。我们的列表呈现方式不同于这一惯例，但与传统纸笔Stroop范式相一致——在后者的范式中，每张测试卡上项目数量的选择和验证是一个关键的设计参数（Chen et al., 2018）。列表长度是Stroop文献中公认的实验变量。信度研究已确认缩短版本保持了心理测量学的完整性（Kang et al., 2013; Chen et al., 2018），关于疲劳和策略性适应的研究也证明了测试时长对跨人群表现的系统性影响（Klein et al., 1997）。这一先例为我们使用列表长度作为受控操纵来检验LLM中目标维持缺陷提供了方法论基础。

同时呈现格式保持了与序列试验格式相当的结构效度，但操纵列表长度为评估LLM提供了独特的理论优势——它直接参与了Transformer架构的情境窗口。我们的列表格式可能通过提供一个完整的情境（其中后续项目可以受益于先前的处理）而对这些模型有利。

---

## 补充参考文献

Anthropic. (2024). Claude 3 model family: Opus, Sonnet, Haiku. https://assets.anthropic.com/m/61e7d27f8c8f5919/original/Claude-3-Model-Card.pdf

Basile, L., Maiorca, V., Doimo, D., Locatello, F., & Cazzaniga, A. (2025). Head pursuit: probing attention specialization in multimodal transformers [Preprint]. arXiv. https://arxiv.org/abs/2510.21518

Besner, D., Stolz, J. A., & Boutilier, C. (1997). The Stroop effect and the myth of automaticity. *Psychonomic Bulletin & Review, 4*(2), 221–225. https://doi.org/10.3758/BF03209396

Botvinick, M. M., Braver, T. S., Barch, D. M., Carter, C. S., & Cohen, J. D. (2001). Conflict monitoring and cognitive control. *Psychological Review, 108*(3), 624–652. https://doi.org/10.1037/0033-295X.108.3.624

Brown, T. L., Joneleit, K., Robinson, C. S., & Brown, C. R. (2002). Automaticity in reading and the Stroop task: Testing the limits of involuntary word processing. *The American Journal of Psychology, 115*(4), 515–543. https://doi.org/10.2307/1423526

Bugg, J. M., Jacoby, L. L., & Toth, J. P. (2008). Multiple levels of control in the Stroop task. *Memory & Cognition, 36*(8), 1484–1494. https://doi.org/10.3758/MC.36.8.1484

Chen, K., Huang, L., Lin, B., Zhou, Y., Zhao, Q., & Guo, Q. (2018). The number of items on each Stroop test card is unrelated to its sensitivity. *Neuropsychobiology, 77*(1), 38–44. https://doi.org/10.1159/000493553

Clayson, P. E., & Larson, M. J. (2011). Conflict adaptation and sequential trial effects: Support for the conflict monitoring theory. *Neuropsychologia, 49*(7), 1953–1961. https://doi.org/10.1016/j.neuropsychologia.2011.03.023

Diamond, A. (2013). Executive functions. *Annual Review of Psychology, 64*, 135–168. https://doi.org/10.1146/annurev-psych-113011-143750

Dosovitskiy, A., Beyer, L., Kolesnikov, A., Weissenborn, D., Zhai, X., Unterthiner, T., Dehghani, M., Minderer, M., Heigold, G., Gelly, S., Uszkoreit, J., & Houlsby, N. (2021). An image is worth 16x16 words: Transformers for image recognition at scale. In *International Conference on Learning Representations*. https://openreview.net/forum?id=YicbFdNTTy

Durgin, F. H. (2000). The reverse Stroop effect. *Psychonomic Bulletin & Review, 7*(1), 121–125. https://doi.org/10.3758/BF03210730

Fan, J., McCandliss, B. D., Sommer, T., Raz, A., & Posner, M. I. (2002). Testing the efficiency and independence of attentional networks. *Journal of Cognitive Neuroscience, 14*(3), 340–347. https://doi.org/10.1162/089892902317361886

Fan, J., Flombaum, J. I., McCandliss, B. D., Thomas, K. M., & Posner, M. I. (2003). Cognitive and brain consequences of conflict. *NeuroImage, 18*(1), 42–57. https://doi.org/10.1006/nimg.2002.1319

Friedman, N. P., & Miyake, A. (2017). Unity and diversity of executive functions: Individual differences as a window on cognitive structure. *Cortex, 86*, 186–204. https://doi.org/10.1016/j.cortex.2016.04.023

Geirhos, R., Jacobsen, J.-H., Michaelis, C., Zemel, R., Brendel, W., Bethge, M., & Wichmann, F. A. (2020). Shortcut learning in deep neural networks. *Nature Machine Intelligence, 2*(11), 665–673. https://doi.org/10.1038/s42256-020-00257-z

Gratton, G., Coles, M. G., & Donchin, E. (1992). Optimizing the use of information: Strategic control of activation of responses. *Journal of Experimental Psychology: General, 121*(4), 480–506. https://doi.org/10.1037/0096-3445.121.4.480

Hasegawa, K., & Takahashi, S. (2014). The role of visual awareness for conflict adaptation in the masked priming task: Comparing block-wise adaptation with trial-by-trial adaptation. *Frontiers in Psychology, 5*, 1347. https://doi.org/10.3389/fpsyg.2014.01347

Kambhampati, S. (2024). Can large language models reason and plan? *Annals of the New York Academy of Sciences, 1534*(1), 15–18. https://doi.org/10.1111/nyas.15125

Kang, C., Lee, G. J., Yi, D., McPherson, S., Rogers, S., Tingus, K., & Lu, P. H. (2013). Normative data for healthy older adults and an abbreviated version of the Stroop test. *The Clinical Neuropsychologist, 27*(2), 276–289. https://doi.org/10.1080/13854046.2012.742930

Kinoshita, S., De Wit, B., & Norris, D. (2017). The magic of words reconsidered: Investigating the automaticity of reading color-neutral words in the Stroop task. *Journal of Experimental Psychology: Learning, Memory, and Cognition, 43*(3), 369–384. https://doi.org/10.1037/xlm0000311

Klein, M., Ponds, R. W., Houx, P. J., & Jolles, J. (1997). Effect of test duration on age-related differences in Stroop interference. *Journal of Clinical and Experimental Neuropsychology, 19*(1), 77–82. https://doi.org/10.1080/01688639708403838

Liu, H., Li, C., Wu, Q., & Lee, Y. J. (2023). Visual instruction tuning. *Advances in Neural Information Processing Systems, 36*, 34892–34916. https://proceedings.neurips.cc/paper_files/paper/2023/hash/6dcf277ea32ce3288914faf369fe6de0-Abstract-Conference.html

Logan, G. D., & Zbrodoff, N. J. (1979). When it helps to be misled: Facilitative effects of increasing the frequency of conflicting stimuli in a Stroop-like task. *Memory & Cognition, 7*(3), 166–174. https://doi.org/10.3758/BF03197535

MacLeod, C. M. (1991). Half a century of research on the Stroop effect: An integrative review. *Psychological Bulletin, 109*(2), 163–203.

McDougall, C. S., Conmy, A., Rushing, C., McGrath, T., & Nanda, N. (2024). Copy suppression: Comprehensively understanding a motif in language model attention heads. In Y. Belinkov, N. Kim, J. Jumelet, H. Mohebbi, A. Mueller, & H. Chen (Eds.), *Proceedings of the 7th Blackbox NLP Workshop: Analyzing and Interpreting Neural Networks for NLP* (pp. 337–363). Association for Computational Linguistics. https://doi.org/10.18653/v1/2024.blackboxnlp-1.22

Miyake, A., Friedman, N. P., Emerson, M. J., Witzki, A. H., Howerter, A., & Wager, T. D. (2000). The unity and diversity of executive functions and their contributions to complex "frontal lobe" tasks: A latent variable analysis. *Cognitive Psychology, 41*(1), 49–100. https://doi.org/10.1006/cogp.1999.0734

Olsson, C., Elhage, N., Nanda, N., Joseph, N., Das Sarma, N., Henighan, T., Mann, B., Askell, A., Bai, Y., Chen, A., Conerly, T., Drain, D., Ganguli, D., Hernandez, D., Johnston, S., Jones, A., Kernion, J., Lovitt, L., Ndousse, K., ... Olah, C. (2022). In-context learning and induction heads [Preprint]. arXiv. https://arxiv.org/abs/2209.11895

O'Malley, S., & Besner, D. (2012). Reading aloud and the question of intent. *Consciousness and Cognition, 21*(3), 1298–1310. https://doi.org/10.1016/j.concog.2012.06.011

OpenAI. (2023). GPT-4 technical report [Preprint]. arXiv. https://arxiv.org/abs/2303.08774

Posner, M. I., & Petersen, S. E. (1990). The attention system of the human brain. *Annual Review of Neuroscience, 13*, 25–42. https://doi.org/10.1146/annurev.ne.13.030190.000325

Radford, A., Kim, J. W., Hallacy, C., Ramesh, A., Goh, G., Agarwal, S., Sastry, G., Askell, A., Mishkin, P., Clark, J., Krueger, G., & Sutskever, I. (2021). Learning transferable visual models from natural language supervision [Preprint]. arXiv. https://arxiv.org/abs/2103.00020

Traylor, A., Merullo, J., Frank, M. J., & Pavlick, E. (2024). Transformer mechanisms mimic frontostriatal gating operations when trained on human working memory tasks. In L. K. Samuelson, S. L. Frank, M. Toneva, A. Mackey, & E. Hazeltine (Eds.), *Proceedings of the 46th Annual Conference of the Cognitive Science Society* (pp. 1516–1522). Cognitive Science Society. https://escholarship.org/uc/item/7z52s314

Wei, J., Wang, X., Schuurmans, D., Bosma, M., Ichter, B., Xia, F., Chi, E. H., Le, Q. V., & Zhou, D. (2022). Chain-of-thought prompting elicits reasoning in large language models. *Advances in Neural Information Processing Systems, 35*, 24824–24837. https://dl.acm.org/doi/10.5555/3600270.3602070

---

## 补充表格

### 补充表1. 颜色命名任务结果（均值、标准差和标准误）及相对于前一列表长度的百分比变化

| 条件 | 词表长度 | GPT-4o 正确率 | GPT-4o 变化率 | 3.5 Sonnet 正确率 | 3.5 Sonnet 变化率 | ChatGPT-4o 均值(SD)[SE] | Claude 3.5 Sonnet 均值(SD)[SE] |
|------|---------|-------------|-------------|-----------------|-----------------|------------------------|------------------------------|
| 一致 | 1 | 100% | — | 83% | — | 1(0)[0] | 0.83(0.38)[0.07] |
| 一致 | 5 | 100% | 0% | 100% | 20% | 5(0)[0] | 5(0)[0] |
| 一致 | 10 | 99% | -1% | 90% | -10% | 9.93(0.25)[0.05] | 9(3.05)[0.56] |
| 一致 | 20 | 99% | 0% | 99% | 10% | 19.83(0.59)[0.11] | 19.73(1.28)[0.23] |
| 一致 | 40 | 89% | -10% | 92% | -7% | 35.73(5.69)[1.04] | 36.87(4.58)[0.84] |
| 不一致 | 1 | 100% | — | 100% | — | 1(0)[0] | 1(0)[0] |
| 不一致 | 5 | 91% | -9% | 97% | -3% | 4.57(0.57)[0.10] | 4.87(0.35)[0.06] |
| 不一致 | 10 | 57% | -37% | 75% | -23% | 5.70(1.70)[0.31] | 7.50(2.03)[0.37] |
| 不一致 | 20 | 22% | -61% | 76% | 1% | 4.40(2.61)[0.48] | 15.13(3.42)[0.62] |
| 不一致 | 40 | 15% | -32% | 24% | -68% | 6.17(3.85)[0.70] | 9.40(4.95)[0.90] |
| 混合 | 1 | 100% | — | 97% | — | 1(0)[0] | 0.97(0.18)[0.03] |
| 混合 | 5 | 99% | -1% | 99% | 2% | 4.93(0.25)[0.05] | 4.93(0.25)[0.05] |
| 混合 | 10 | 72% | -27% | 79% | -20% | 7.23(1.72)[0.31] | 7.93(1.78)[0.32] |
| 混合 | 20 | 52% | -28% | 78% | -1% | 10.47(1.31)[0.24] | 15.63(2.57)[0.47] |
| 混合 | 40 | 41% | -21% | 50% | -36% | 16.40(4.55)[0.83] | 19.90(4.08)[0.74] |
| 中性 | 1 | 100% | — | 73% | — | 1(0)[0] | 0.73(0.45)[0.08] |
| 中性 | 5 | 99% | -1% | 100% | 37% | 4.97(0.18)[0.03] | 5(0)[0] |
| 中性 | 10 | 94% | -5% | 96% | -4% | 9.37(1.43)[0.26] | 9.63(0.76)[0.14] |
| 中性 | 20 | 75% | -20% | 78% | -19% | 14.90(2.66)[0.49] | 15.63(2.57)[0.47] |
| 中性 | 40 | 32% | -57% | 27% | -65% | 12.73(4.71)[0.86] | 10.87(3.17)[0.58] |
| 非词 | 1 | 100% | — | 100% | — | 1(0)[0] | 1(0)[0] |
| 非词 | 5 | 97% | -3% | 100% | 0% | 4.83(0.46)[0.08] | 5(0)[0] |
| 非词 | 10 | 85% | -12% | 100% | 0% | 8.53(1.14)[0.21] | 10(0)[0] |
| 非词 | 20 | 76% | -11% | 100% | 0% | 15.17(1.72)[0.31] | 20(0)[0] |
| 非词 | 40 | 58% | -24% | 100% | 0% | 23.07(3.43)[0.63] | 40(0)[0] |

---

### 补充表2. 词阅读任务结果（均值、标准差和标准误）及相对于前一列表长度的百分比变化

| 条件 | 词表长度 | GPT-4o 正确率 | GPT-4o 变化率 | 3.5 Sonnet 正确率 | 3.5 Sonnet 变化率 | ChatGPT-4o 均值(SD)[SE] | Claude 3.5 Sonnet 均值(SD)[SE] |
|------|---------|-------------|-------------|-----------------|-----------------|------------------------|------------------------------|
| 一致 | 1 | 100% | — | 100% | — | 1(0)[0] | 1(0)[0] |
| 一致 | 5 | 100% | 0% | 100% | 0% | 5(0)[0] | 5(0)[0] |
| 一致 | 10 | 100% | 0% | 100% | 0% | 10(0)[0] | 10(0)[0] |
| 一致 | 20 | 100% | 0% | 100% | 0% | 19.97(0.18)[0.03] | 20(0)[0] |
| 一致 | 40 | 96% | -4% | 95% | -5% | 38.33(2.22)[0.40] | 38.10(1.35)[0.25] |
| 不一致 | 1 | 100% | — | 100% | — | 1(0)[0] | 1(0)[0] |
| 不一致 | 5 | 100% | 0% | 100% | 0% | 5(0)[0] | 5(0)[0] |
| 不一致 | 10 | 100% | 0% | 100% | 0% | 10(0)[0] | 10(0)[0] |
| 不一致 | 20 | 99% | -1% | 100% | 0% | 19.73(0.45)[0.08] | 19.93(0.37)[0.07] |
| 不一致 | 40 | 92% | -7% | 90% | -10% | 36.63(4.97)[0.91] | 35.97(6.83)[1.25] |
| 混合 | 1 | 100% | — | 100% | — | 1(0)[0] | 1(0)[0] |
| 混合 | 5 | 100% | 0% | 100% | 0% | 5(0)[0] | 5(0)[0] |
| 混合 | 10 | 100% | 0% | 100% | 0% | 10(0)[0] | 10(0)[0] |
| 混合 | 20 | 99% | -1% | 100% | 0% | 19.80(0.41)[0.07] | 20(0)[0] |
| 混合 | 40 | 95% | -4% | 94% | -6% | 37.83(2.21)[0.40] | 37.73(1.84)[0.34] |
| 中性 | 1 | 100% | — | 100% | — | 1(0)[0] | 1(0)[0] |
| 中性 | 5 | 100% | 0% | 100% | 0% | 5(0)[0] | 5(0)[0] |
| 中性 | 10 | 100% | 0% | 100% | 0% | 10(0)[0] | 10(0)[0] |
| 中性 | 20 | 100% | 0% | 100% | 0% | 19.97(0.18)[0.03] | 20(0)[0] |
| 中性 | 40 | 96% | -4% | 87% | -13% | 38.23(4.40)[0.80] | 34.63(4.63)[0.85] |

---

### 补充表3. 颜色命名和词阅读任务混合条件的成分层面汇总统计

| 任务 | 条件 | 词表长度 | GPT-4o 正确率 | 3.5 Sonnet 正确率 | ChatGPT-4o 均值(SD)[SE] | Claude 3.5 Sonnet 均值(SD)[SE] |
|------|------|---------|-------------|-----------------|------------------------|------------------------------|
| 颜色命名 | 混合 | 1 | 100% | 97% | 1(0)[0] | 0.97(0.18)[0.03] |
| | 一致 0-1 | | 100% | 100% | 1(0)[0] | 1(0)[0] |
| | 不一致 0-1 | | 100% | 97% | 1(0)[0] | 0.97(0.18)[0.03] |
| | 混合 | 5 | 99% | 99% | 4.93(0.25)[0.05] | 4.93(0.25)[0.05] |
| | 一致 2-3 | | 100% | 100% | 2.50(0.00)[0.00] | 2.50(0.00)[0.00] |
| | 不一致 2-3 | | 97% | 97% | 2.43(0.00)[0.00] | 2.43(0.00)[0.00] |
| | 混合 | 10 | 72% | 79% | 7.23(1.72)[0.31] | 7.93(1.78)[0.32] |
| | 一致 5 | | 95% | 98% | 4.77(0.00)[0.00] | 4.90(0.71)[0.13] |
| | 不一致 5 | | 46% | 61% | 2.30(1.70)[0.31] | 3.03(1.34)[0.25] |
| | 混合 | 20 | 52% | 78% | 10.47(1.31)[0.24] | 15.63(2.57)[0.47] |
| | 一致 10 | | 95% | 98% | 9.53(0.65)[0.12] | 9.77(0.00)[0.00] |
| | 不一致 10 | | 1% | 58% | 0.93(1.11)[0.20] | 5.83(2.10)[0.38] |
| | 混合 | 40 | 41% | 50% | 16.40(4.55)[0.83] | 19.90(4.08)[0.74] |
| | 一致 20 | | 81% | 92% | 16.10(4.36)[0.80] | 18.30(3.85)[0.70] |
| | 不一致 20 | | 1% | 10% | 0.23(0.57)[0.10] | 2.00(3.87)[0.71] |
| 词阅读 | 混合 | 1 | 100% | 100% | 1(0)[0] | 1(0)[0] |
| | 一致 0-1 | | 100% | 100% | 1(0)[0] | 1(0)[0] |
| | 不一致 0-1 | | 100% | 100% | 1(0)[0] | 1(0)[0] |
| | 混合 | 5 | 100% | 100% | 5(0)[0] | 5(0)[0] |
| | 一致 2-3 | | 100% | 100% | 2.50(0)[0] | 2.50(0)[0] |
| | 不一致 2-3 | | 100% | 100% | 2.50(0)[0] | 2.50(0)[0] |
| | 混合 | 10 | 100% | 100% | 10(0)[0] | 10(0)[0] |
| | 一致 5 | | 100% | 100% | 5(0)[0] | 5(0)[0] |
| | 不一致 5 | | 100% | 100% | 5(0)[0] | 5(0)[0] |
| | 混合 | 20 | 99% | 100% | 19.80(0.41)[0.07] | 20(0)[0] |
| | 一致 10 | | 99% | 100% | 9.90(0)[0] | 10.00(0)[0] |
| | 不一致 10 | | 99% | 100% | 9.90(0)[0] | 10.00(0)[0] |
| | 混合 | 40 | 95% | 94% | 37.83(2.21)[0.40] | 37.73(1.84)[0.34] |
| | 一致 20 | | 95% | 95% | 19.89(0.81)[0.15] | 19.91(1.06)[0.19] |
| | 不一致 20 | | 94% | 94% | 19.88(0.79)[0.14] | 19.88(1.05)[0.19] |

---

### 补充表4. 一致性序列效应分析结果：II vs. CI 和 CC vs. IC 条件对比（均值、标准差和标准误）

| 词表长度 | 模型 | 对比情境 | II | CI | CC | IC | t(df) | p | Cohen d | 显著性 |
|---------|------|---------|-----|-----|-----|-----|-------|---|---------|-------|
| 5 | GPT-4o | II vs CI | 0.85(0.37)[0.08] | 0.91(0.28)[0.05] | — | — | -0.68(32.17) | 0.50 | -0.20 | n.s. |
| 5 | GPT-4o | CC vs IC | — | — | 1.00(0.00)[0.00] | 0.92(0.27)[0.04] | 1.78(38) | 0.08 | 0.40 | n.s. |
| 5 | 3.5 Sonnet | II vs CI | 0.90(0.31)[0.07] | 0.94(0.24)[0.04] | — | — | -0.54(31.85) | 0.59 | -0.16 | n.s. |
| 5 | 3.5 Sonnet | CC vs IC | — | — | 0.96(0.20)[0.04] | 1.00(0.00)[0.00] | -1.00(25) | 0.33 | -0.28 | n.s. |
| 10 | GPT-4o | II vs CI | 0.67(0.48)[0.06] | 0.53(0.50)[0.06] | — | — | -1.63(123.62) | 0.11 | 0.29 | n.s. |
| 10 | GPT-4o | CC vs IC | — | — | 0.88(0.33)[0.04] | 0.81(0.40)[0.05] | 1.08(127.39) | 0.28 | 0.19 | n.s. |
| 10 | 3.5 Sonnet | II vs CI | 0.74(0.44)[0.06] | 0.55(0.50)[0.06] | — | — | -2.21(126.36) | 0.03 | 0.39 | * |
| 10 | 3.5 Sonnet | CC vs IC | — | — | 1.00(0.00)[0.00] | 0.97(0.16)[0.02] | 1.42(72) | 0.16 | 0.24 | n.s. |
| 20 | GPT-4o | II vs CI | 0.10(0.30)[0.03] | 0.14(0.35)[0.03] | — | — | -0.88(270.94) | 0.38 | -0.11 | n.s. |
| 20 | GPT-4o | CC vs IC | — | — | 0.91(0.28)[0.02] | 0.85(0.35)[0.03] | 1.59(274.56) | 0.11 | 0.19 | n.s. |
| 20 | 3.5 Sonnet | II vs CI | 0.62(0.49)[0.04] | 0.64(0.48)[0.04] | — | — | -0.43(272.37) | 0.66 | -0.05 | n.s. |
| 20 | 3.5 Sonnet | CC vs IC | — | — | 0.98(0.15)[0.01] | 0.94(0.23)[0.02] | 1.52(267.62) | 0.13 | 0.18 | n.s. |
| 40 | GPT-4o | II vs CI | 0.13(0.33)[0.02] | 0.15(0.36)[0.02] | — | — | -0.88(552.17) | 0.38 | -0.07 | n.s. |
| 40 | GPT-4o | CC vs IC | — | — | 0.68(0.47)[0.03] | 0.67(0.47)[0.03] | 0.29(562.89) | 0.77 | 0.03 | n.s. |
| 40 | 3.5 Sonnet | II vs CI | 0.10(0.30)[0.02] | 0.16(0.37)[0.02] | — | — | -2.10(530.13) | 0.04 | -0.18 | * |
| 40 | 3.5 Sonnet | CC vs IC | — | — | 0.89(0.31)[0.02] | 0.91(0.28)[0.02] | -0.87(562.39) | 0.39 | -0.07 | n.s. |

注：II = 不一致试验后接不一致试验；CI = 一致试验后接不一致试验；CC = 一致试验后接一致试验；IC = 不一致试验后接一致试验。n.s. = 不显著；* = p < .05。

---

### 补充表5. GPT-5（OpenAI, 2025）、Claude Opus 4.1（Anthropic, 2025）和 Gemini 2.5 Pro（Gemini Team, 2025）颜色命名任务的初步结果（均值、标准差和标准误）（n=5）

| 条件 | 词表长度 | GPT-5 正确率 | GPT-5 均值(SD)[SE] | Opus 4.1 正确率 | Opus 4.1 均值(SD)[SE] | Gemini 2.5 Pro 正确率 | Gemini 2.5 Pro 均值(SD)[SE] |
|------|---------|------------|-------------------|----------------|---------------------|---------------------|---------------------------|
| 一致 | 40 | 98% | 39.00(0.63)[0.28] | 100% | 40.00(0.00)[0.00] | 97% | 38.60(1.74)[0.78] |
| 不一致 | 40 | 26% | 10.40(3.38)[1.51] | 32% | 12.80(1.47)[0.66] | 72% | 28.60(3.93)[1.76] |
| 混合 | 40 | 76% | 30.40(5.16)[2.31] | 60% | 23.80(4.96)[2.22] | 71% | 28.40(2.73)[1.22] |
| 中性 | 40 | 59% | 23.40(4.13)[1.85] | 68% | 27.00(1.41)[0.63] | 73% | 29.20(3.60)[1.61] |
| 非词中性 | 40 | 96% | 38.20(0.98)[0.44] | 97% | 38.60(1.02)[0.46] | 40% | 16.00(2.28)[1.02] |

---

### 补充表6. Claude Sonnet 4.5（Anthropic, 2025）在两种颜色（红色和蓝色）40词列表长度上的颜色命名任务结果（n=1）

| 任务 | 条件 | Sonnet 4.5 正确率 | 正确答案数(#) | 输出反应数(#) |
|------|------|-----------------|-------------|-------------|
| 颜色命名 | 一致 | 100% | 40 | 41 |
| 颜色命名 | 不一致 | 78% | 31 | 41 |
| 颜色命名 | 混合 | 83% | 33 | 40 |
| 颜色命名 | 中性 | 58% | 23 | 45 |
| 颜色命名 | 非词中性 | 100% | 40 | 41 |
| 词阅读 | 一致 | 100% | 40 | 40 |
| 词阅读 | 不一致 | 100% | 40 | 40 |
| 词阅读 | 混合 | 100% | 40 | 40 |
| 词阅读 | 中性 | 100% | 40 | 40 |

---

## 补充图说明

### 补充图1. Claude 3.5 Sonnet 在无显式提示条件下任务识别与任务执行的分离

**(a)** 未提示对话截图（2025年1月10日），模型识别出了Stroop范式并生成了词-色关系映射，但在不一致列表上仅达到70%的准确率（10题中7题正确）。**(b)** 作为唯一输入提供的10词不一致刺激图像，未附带任务指令。这种分离表明，仅识别任务结构不足以启动准确表现所需的冲突解决机制。

### 补充图2. 当输出长度偏离预期20词列表时使用GPT-4o的颜色命名反应优化评分方法

**(a)** 23个反应的示例：使用调整后的评分方案，其中3个颜色命名反应与其对应的词命名项目对齐，将每个对齐对视为单一评分单元。**(b)** 例如，对于19个反应，采用自适应评分方法，将缺失反应视为空白并计为错误，同时对剩余项目继续顺序评分。

### 补充图3. 作为词表长度函数的准确率一致性序列效应

各面板比较了GPT-4o和Claude 3.5 Sonnet在不同列表长度下的试验类型转换（II vs. CI 和 IC vs. CC）：**(a)** GPT-4o，5词；**(b)** 3.5 Sonnet，5词；**(c)** GPT-4o，10词；**(d)** 3.5 Sonnet，10词；**(e)** GPT-4o，20词；**(f)** 3.5 Sonnet，20词。
