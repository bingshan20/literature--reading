# 探究 AI 模型的心理学

**Probing the Psychology of AI Models**

作者：Richard Shiffrin¹ 与 Melanie Mitchell²

¹ 印第安纳大学布卢明顿分校  
² 圣塔菲研究所

> 期刊：*Proceedings of the National Academy of Sciences*，2023，120(10)：e2300963120。  
> DOI：10.1073/pnas.2300963120  
> 文献类型：评论（Commentary），对应 Binz & Schulz (2023) *Using cognitive psychology to understand GPT-3* 的配套评论。

---

## 摘要

GPT-3、ChatGPT 等大语言模型在生成类人文本、解决数学问题、编写计算机代码以及推理世界知识方面取得了惊人成功，也出现了一些奇特失败。然而，无论是这些系统的成功还是失败，其背后机制仍然神秘，即使对创建它们的研究者也是如此。尽管人们尚不清楚这些系统如何完成所做之事，它们已即将被广泛部署为搜索引擎、写作工具和其他商业产品的组件，并可能对生活产生重大影响。更深刻的是，它们令人惊讶的能力可能改变人类对智能本质的理解。

评估机器学习系统的标准方式，是在人类创建的基准上测试准确率。按此标准，GPT-3 等模型在许多任务上接近或超过人类水平。但基准上的人类水平表现很少转化为更广泛任务上的人类水平表现；许多流行基准含有微妙的“伪相关”，使系统能够“因错误原因而答对”，而简单准确率也不必然预测稳健泛化。

Binz 与 Schulz 主张，不应只依赖这类表现基准，而应运用认知心理学方法深入理解大语言模型。其核心是把 GPT-3 当作心理学实验中的“被试”，以揭示其决策、推理、认知偏差及其他重要心理特质。作者认为，这一方向若成功，可能带来 AI 系统评估与理解方式的重大转变；但该研究仍未充分解释 GPT-3 为何成功或失败，这可以理解，因为行为科学家用百年实验理解人类，也仍有很长的路。

---

## 1 两组实验及其解释困境

Binz 与 Schulz进行了两组实验。第一组给 GPT-3 呈现来自心理学文献的“情境短文”（vignettes），用于评估概率推理、直觉与审慎推理、因果推理等认知属性。每篇短文要求读者从少量选项中选择。例如，沃森选择任务要求被试判断必须翻哪些卡片，以检验“若一面是元音，则另一面是偶数”的规则。GPT-3 回答“A 和 7”，这是正确答案。

在 12 篇短文中，GPT-3 答对 6 篇；其 6 个错误也恰好是人类常犯的错误。但这种对应意味着什么？作者指出，GPT-3 的回答高度依赖上下文：仅把卡片顺序从 A、K、4、7 改为 4、7、A、K，回答就变成“A 和 K”。人类也会依赖上下文，但方式未必相同。

这种结果可能显示 AI 与人类的某种对应：人类存储大量经验并据此建立知识；AI 接触大量实例（GPT-3 的文本词元）并建立表征；两者都可能利用实例和事件的相关结构。然而，GPT-3 不太可能像某些人类被试那样使用显式推理策略。人类在有时间和动机时可能运用逻辑、心理模拟和工作记忆尝试不同选择，而 GPT-3 没有工作记忆。当然，工作记忆内容可能反映长期记忆中的内容，因为阅读问题或指令时，首先会从长期记忆提取信息。

### 1.1 额外注意事项

- **训练污染**：短文、正确答案及人类常犯错误均来自著名心理学研究，很可能以某种形式出现在 GPT-3 训练语料中。
- **提示敏感性**：无关紧要的微小改动也可能显著改变 GPT-3 的回答。
- **第二组实验**：使用似乎未出现在训练语料中的提示，结果混合。多臂老虎机任务中 GPT-3 胜过人类；因果推理任务中则明显更差。
- **被试单位不清**：GPT-3 究竟应视为一个“被试”，还是许多被试的平均？
- **读出指标不清**：应比较言语回答、候选词元概率，还是内部神经表征？

---

## 2 能否把 AI 当被试来理解其机制？

作者同意理解大语言模型很重要，认知科学家应发挥重要作用。但将 AI 系统当作心理学被试，是否比标准表现指标更能理解其工作机制，仍有待证明。

LLM 与人类是性质不同的研究对象。GPT-3 接受明确训练以预测提示中的下一词元，使用数千亿参数对词元及其相关的统计分布建模。人类也存储大量生活事件并建立知识，但人类对事件的提取并不完美，且容易出错。LLM 的回答是否来自类似人类的加工过程，仍是开放问题。若不是，把 LLM 当人类被试来理解它们的努力就可能失败。

心理学家关于人类使用直觉与审慎反思的假设，未必适用于 LLM。即使模型生成与人类相似的回答，为评估人类高级认知而设计的任务——决策、信息搜索、审慎和因果推理——也未必真的测到了模型的这些能力。

用人类认知术语描述 AI 还会加剧解释困难。人类在赌博任务中的“后悔”、由输赢结构引起的“偏好”或“风险厌恶”变化，是对词语所唤起的真实情境的反应。LLM 除训练语料中的文本外与现实世界没有联系，那么谈论它们“做决策”“搜索信息”“有偏好”“后悔”或“风险厌恶”是否有意义？或许只能问：“给定一段文本，按照你对人类语言统计的模型，接下来最可能出现什么词？”

---

## 3 结论

Binz 与 Schulz 的研究是重要且有价值的第一步，但还没有证明心理学实验能深入揭示 LLM 的工作机制。GPT-3 的成功引人深思，失败则强调其用于人类社会任务时的危险。未来模型会更复杂，更善于模仿人类言语，尤其当它们能与真实环境或模拟环境交互时。更准确的模仿会增加还是减少社会应用风险，尚不确定；系统越复杂，人类理解它们可能越困难。

---

## 参考文献

1. Binz, M., & Schulz, E. (2023). Using cognitive psychology to understand GPT-3. *PNAS, 120*(6), e2218523120.
2. Wang, A., et al. (2019). SuperGLUE: A stickier benchmark for general-purpose language understanding systems. *NeurIPS, 33*, 3261–3275.
3. Talmor, I., et al. (2019). CommonsenseQA: A question answering challenge targeting commonsense knowledge. *NAACL*, 4149–4158.
4. Hendrycks, D. (2021). Measuring mathematical problem solving with the math dataset. arXiv:2103.03874.
5. McCoy, T. (2019). Right for the wrong reasons: Diagnosing syntactic heuristics in natural language inference. *ACL*, 3428–3448.
6. Linzen, T. (2020). How can we accelerate progress towards human-like linguistic generalization? *ACL*, 5210–5217.
7. Wason, P. C. (1968). Reasoning about a rule. *Quarterly Journal of Experimental Psychology, 20*, 273–281.
8. Nelson, A. B., & Shiffrin, R. M. (2013). The co-evolution of knowledge and event memory. *Psychological Review, 120*, 356–394.
9. Dasgupta, I. (2022). Language models show human-like content effects on reasoning. arXiv:2207.07051.
10. Hagendorff, T. (2022). Machine intuition: Uncovering human-like intuitive decision-making in GPT-3.5. arXiv:2212.05206.
11. Han, S. J. (2022). Human-like property induction is a challenge for large language models. *CogSci*.
12. Stevenson, C., et al. (2022). Putting GPT-3's creativity to the (alternative uses) test. arXiv:2206.08932.
13. Kosoy, E. (2022). Towards understanding how machines can learn causal overhypotheses. arXiv:2206.08353.
14. Atkinson, R. C., & Shiffrin, R. M. (1968). Human memory: A proposed system and its control processes. *The Psychology of Learning and Motivation, 2*, 89–195.
15. Raaijmakers, J. G. W., & Shiffrin, R. M. (1981). Search of associative memory. *Psychological Review, 88*, 93–134.
16. Shanahan, M. (2022). Talking about large language models. arXiv:2212.03551.

## 与三项实验的关联

- **e1**：○ 背景。提醒研究者：类人冲突效应不等于类人机制，提示敏感性与训练污染会制造“伪对应”。
- **e2**：○ 背景。情境短文的上下文依赖与选项顺序效应，提示任务切换实验必须操纵并报告提示结构。
- **e3**：○ 背景。工作记忆与显式推理的区分，要求 N-back 结果同时报告行为、概率与机制指标，避免单一准确率解释。
