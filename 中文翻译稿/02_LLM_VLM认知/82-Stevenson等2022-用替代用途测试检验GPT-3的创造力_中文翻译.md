# 用替代用途测试检验 GPT-3 的创造力

**Putting GPT-3's Creativity to the (Alternative Uses) Test**

作者：Claire Stevenson、Iris Smal、Matthijs Baas、Raoul Grasman、Han van der Maas

阿姆斯特丹大学心理学方法系

> 版本：arXiv:2206.08932 预印本；ICCC 2022。  
> 通讯：c.e.stevenson@uva.nl

---

## 摘要

AI 大语言模型已参与创作从报纸文章到小说、诗歌的精彩作品。这些作品满足创造力的标准定义——既有用又原创，有时还令人惊讶。但一个用于预测下一文本片段的模型，能否给出跳出框框、同时又能解决当前问题的创造性回答？本研究用 OpenAI 的 GPT-3 检验这一问题，评估其在 Guilford 替代用途测试（AUT）上的创造力，并与既有数据比较。指标包括专家对原创性、有用性与 surprise 的评分、整组回答的灵活性，以及基于回答与物体语义距离的自动测量。总体而言，人类目前优于 GPT-3；但作者认为，GPT-3 赶上只是时间问题。本文讨论了该研究对人类与 AI 创造力、创造力测试及创造力定义的启示。

---

## 1 引言

媒体盛赞 GPT-3 等神经网络能创作流畅而原创的作品，但也有评论认为大语言模型被过度炒作，更接近“随机鹦鹉”。无论立场如何，关键问题是：其中有多少创造性思维能真正归因于模型？模型能否产生人类所具有的创造性洞见？

本研究将 GPT-3 置于经典的替代用途测试（Alternative Uses Test, AUT）之上。AUT 要求被试为日常物品尽可能多地提出原创用途，例如砖块可作镇纸或破窗。AUT 回答通常按质量评分，如原创性与有用性，常由两名以上专家采用共识评估技术（Consensual Assessment Technique）评定。除原创性与有用性外，本研究还考察由 Boden 与 Simonton 强调的“surprise”（惊讶/意外性）。对 LLM 而言，surprise 尤其值得关注：一个在近乎整个互联网文本上训练、本质上预测下一片段的模型，似乎很难生成真正出乎意料、跳出上下文的回答。

较新的方法通过测量回答与 AUT 物体的语义距离估计创造性。SemDis 可自动计算该距离，其指标与专家创造力评分相关，可作为代理。另一种分析关注回答过程：回答是集中于一个概念空间（如砖作镇纸、门挡、书挡），还是灵活跨越多个概念空间（如镇纸、粉笔、热水袋）？Hass 发现，人类在语义流畅性任务中常成簇回答，但在 AUT 中更灵活。GPT-3 是否会表现类似灵活性？

据作者所知，这是首次对 LLM 创造力进行系统心理学评估。

---

## 2 方法

### 2.1 样本

人类样本为此前收集的 823 个回答，来自阿姆斯特丹大学 42 名学生。仅邀请荷兰语流利者参与，取得书面知情同意并给予课程学分。数据收集与再次使用经心理学系伦理审查委员会批准（ERB 6990）。

GPT-3 样本由 144 次 AUT 运行组成。

### 2.2 材料

#### 人类 AUT

采用计算机化 AUT。被试看到物体名称，需在两分钟内尽可能多想创造性用途。本研究使用 book、fork、tin can 三个物体。被试在文本框输入每个答案并按 Enter 加入列表，已列答案一直显示到时间结束。

#### GPT-3 AUT

通过 OpenAI API 对相同三个物体获取回答。正式采集前进行两项蒙特卡洛实验，确定：

1. 哪种 GPT-3 引擎在 AUT 上表现最好；
2. 哪种提示与参数设置能产生最有效（回答问题、不含胡言乱语）且快照创造力评分最高的回答。

最终采用 davinci-002。提示为：“某物有哪些创造性用途？目标是提出聪明、不寻常、有趣、少见、幽默、创新或不同的想法。请列出 9 或 10 种创造性用途。”非默认参数包括 temperature 0.65–0.80、frequency penalty = 1、presence penalty = 1。共收集 820 个回答。

### 2.3 程序

评分前需尽量不让评委区分回答来源：

1. 将 823 个荷兰语人类回答译为英语，使语言一致；
2. 删除 GPT-3 回答的编号、句号等特征标点；
3. 系统性删除“Use a {object} to”“A {object} can be used to make”等常见短语。

两名受训评委在不知道来源的情况下，按预定评分协议，以 1–5 分评定原创性、有用性与 surprise。约 10%（1,656 个回答）的评分者一致性为：原创性 ICC = .57、有用性 .68、surprise .67，属尚可至良好；剔除无效与不完整回答后，三者分别为 .78、.70、.79，属良好至优秀。

语义距离定义为回答向量与相应物体嵌入之间的 1 − cosine similarity，使用 spaCy 的 en_core_web_lg 语义空间计算。

灵活性计算为回答集合中出现的类别数除以回答总数。每个回答可归入一个或多个预设类别；三名受训评委各负责一个物体。例如，5 个回答只涉及“餐具”和“演奏音乐”两类，则灵活性为 2/5 = .4。

全部数据、代码、翻译、清洗、评分与分类协议公开于 OSF：http://osf.io/vmk3c/。

---

## 3 结果

清洗后分析 42 名人类的 774 个回答和 144 次 GPT-3 运行的 781 个回答。

### 3.1 原创性、有用性、surprise 与语义距离

层级回归模型在回答层面预测原创性、有用性、surprise 与语义距离，并控制同一人或同一次运行内回答的相关。预测变量为人类/GPT-3 对比与物体类别。

- **原创性**：人类更高，β = .17，SE = .06，z = 2.91，p = .004。
- **surprise**：人类更高，β = .14，SE = .07，z = 1.96，p = .050。
- **语义距离**：人类更大，β = .10，SE = .02，z = 5.45，p < .001。
- **有用性**：GPT-3 更高，β = −.55，SE = .06，z = −8.52，p < .001。

两组中原创性与有用性均负相关：人类 r = −.56，GPT-3 r = −.61。

### 3.2 回答灵活性

在 tin can 任务上，人类平均灵活性更高，F(1, 85) = 5.53，p = .021；但 GPT-3 灵活性的方差更大。GPT-3 灵活性与 temperature 无关，r = .04，p = .80。

---

## 4 讨论

本研究使用 AUT 比较心理学学生与 GPT-3。人类回答的原创性与 surprise 更高，语义距离更大；GPT-3 回答更有用。两组均出现原创性—有用性权衡。由于创造力评估通常更重视原创性，本研究的人类回答可被视为更有创造性。

人类灵活性均值更高，但 GPT-3 的灵活性变异更大，且与 temperature 无关，原因仍不清楚。

### 4.1 局限

1. **AUT 是否测量创造力**：发散思维任务并不等同于创造力。但即便只测其中一个方面，比较 AI 与人类仍能帮助理解创造力及其测量。
2. **参数优化不够精细**：确定 GPT-3 最佳提示与参数的蒙特卡洛实验不够细。作者在远程联想测验和创造性洞察题中还收到似乎逐字来自期刊或手册的回答，说明许多创造力测试可能出现在训练数据中。
3. **人类样本较小且受限**：仅大学生、荷兰语母语者；为比较还需翻译成英语，可能损失创造性细节。人类只得到最少指导，而 GPT-3 的指导经过优化，因此未必是完全公平的比较。未来应以同等优化指导测试双方，并在同一语言采集数据。

### 4.2 结论

在当时，GPT-3 的 AUT 表现不如该心理学学生样本有创造性，但其表现仍令人印象深刻，许多时候类似人类。图灵测试是合理的下一步。未来生成模型可能无法与人类区分，但其创造过程仍然不同。这引出过程在“何为创造”中的作用：暴力搜索不算创造，那么什么才算？作者希望后续工作能帮助理解创造，乃至理解何以为人。

---

## 致谢与作者贡献

感谢 Emma van Lipzig 参与数据分类。研究部分由 Jacobs Foundation Fellowship 2019–2022 支持。Stevenson 构思设计、采集分析并撰写初稿；Smal 与 Baas 编码并协助修改；Grasman 参与设计与分析；van der Maas 参与构思与指导。

## 参考文献

Aalho, J. (2021). *Aum Golly – poems on humanity by an artificial intelligence*.  
Baer, J., & McKool, S. S. (2009). Assessing creativity using the consensual assessment technique. In *Handbook of research on assessment technologies, methods, and applications in higher education* (pp. 65–77). IGI Global.  
Beaty, R. E., & Johnson, D. R. (2021). Automating creativity assessment with SemDis. *Behavior Research Methods, 53*(2), 757–780.  
Bender, E. M., et al. (2021). On the dangers of stochastic parrots. *FAccT*, 610–623.  
Boden, M. A. (2004). *The creative mind: Myths and mechanisms*. Routledge.  
Brown, T., et al. (2020). Language models are few-shot learners. *NeurIPS, 33*, 1877–1901.  
Diedrich, J., et al. (2015). Are creative ideas novel and useful? *Psychology of Aesthetics, Creativity, and the Arts, 9*(1), 35–40.  
Green, O. (2020). *Bob the Robot*.  
Guilford, J. P. (1967). Creativity: Yesterday, today and tomorrow. *Journal of Creative Behavior, 1*(1), 3–14.  
Hass, R. W. (2017). Semantic search during divergent thinking. *Cognition, 166*, 344–357.  
Mednick, S. A. (1968). The remote associates test. *Journal of Creative Behavior, 2*, 213–214.  
Mitchell, M. (2021). Abstraction and analogy-making in artificial intelligence. *Annals of the New York Academy of Sciences, 1505*(1), 79–101.  
Nijstad, B. A., et al. (2010). The dual pathway to creativity model. *European Review of Social Psychology, 21*(1), 34–77.  
Rietzschel, E. F., Nijstad, B. A., & Stroebe, W. (2019). Why great ideas are often overlooked. *Oxford Handbook of Group Creativity and Innovation*, 179–197.  
Runco, M. A. (2008). Divergent thinking is not synonymous with creativity. *Psychology of Aesthetics, Creativity, and the Arts, 2*(2), 93–96.  
Runco, M. A., & Jaeger, G. J. (2012). The standard definition of creativity. *Creativity Research Journal, 24*(1), 92–96.  
Silvia, P. J., et al. (2009). Snapshot of the mind. *Thinking Skills and Creativity, 4*(2), 79–85.  
Simonton, D. K. (2018). Defining creativity: Don't we also need to define what is not creative? *Journal of Creative Behavior, 52*(1), 80–90.  
Sternberg, R. J., & Davidson, J. E. (1982). The mind of the puzzler. *Psychology Today, 16*(6), 37–44.  
Stevenson, C. E., et al. (2021). A minimal theory of creative ability. *Journal of Intelligence, 9*(1), 9.  
van der Maas, H. L., et al. (2021). How much intelligence is there in artificial intelligence? *Intelligence, 87*, 101548.

## 与三项实验的关联

- **e1**：○ 背景。提供“原创性—有用性权衡”的多指标评估示例；冲突任务也可同时报告准确率、概率与语义/行为指标，避免单指标结论。
- **e2**：○ 背景。AUT 回答集合的类别灵活性可类比任务集灵活性；提示优化与训练污染问题同样适用于任务切换。
- **e3**：○ 背景。语义距离作为自动客观指标，提示 N-back 除准确率外可引入表征或概率指标；但语义距离不能直接等同于认知机制。

## 关键词

GPT-3；创造力；替代用途测试；原创性；有用性；surprise；语义距离；回答灵活性
