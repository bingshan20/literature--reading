# LLM 任务干扰：关于对话历史中任务切换影响的初步研究

> **原文**：Gupta, A., Sheth, I., Raina, V., Gales, M., & Fritz, M. (2024). LLM Task Interference: An Initial Study on the Impact of Task-Switch in Conversational History. In *Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing (EMNLP 2024)*, pages 14633–14652. Association for Computational Linguistics.
> **译文说明**：学术中文翻译；术语首次出现处括注英文；公式、表 1–20、图 1–13 说明全译；附录 A–I 全译；参考文献英文照录。本文是将人类"任务切换"（#51、#52）研究延伸到 LLM 对话场景的首篇形式化研究，与 e2 sequence CSI 的"跨试次残留干扰"构念直接对话。

---

## 摘要

随着近期强大的指令微调大语言模型（LLM）的出现，各类有用的对话式人工智能（AI）系统已在许多应用中部署。在用户提示下，这些 AI 系统作为对话的一部分成功执行各种任务。此类方法通常将输出条件化于**整个对话历史**之上，以提供某种记忆与上下文。尽管这种对对话历史的敏感性通常能改善后续任务的表现，我们发现：**一旦发生任务切换（task-switch），表现实际上也可能受到负面影响**。据我们所知，我们的工作是对"对话历史中的任务切换所导致的对话式 LLM 脆弱性与任务干扰"进行形式化研究的首次尝试。我们在 5 个数据集、15 种任务切换上用流行 LLM 开展的实验揭示：许多任务切换会导致显著的性能退化。¹

> ¹ 代码见 GitHub。

---

## 1 引言

自然语言处理（NLP）的最新进展（Brown et al., 2020; OpenAI, 2023）推动大语言模型（LLM）在各类应用中广泛部署（Bubeck et al., 2023; Anil et al., 2023; Singhal et al., 2022）。一类流行的 NLP 应用是对话系统：LLM 能够进行模仿人类交互的对话（Manyika and Hsiao, 2023; Bai et al., 2022）。一次典型交互包含以用户开始的一系列对话轮次，LLM 对用户做出回应。不过，这类交互聚焦于一个特定主题或任务（Hosseini-Asl et al., 2020; Lee et al., 2022）。

```
  给出这条评论的情感。
 "The food was terrible."
   → 情感为 Negative
 给出这条评论的情感。
 "The brunch menu is amazing..."
   → 情感为 Positive
 解一道题。"John has five delicious apples. He eats two. How many are left?"
   → 情感为 Positive        ← 【任务切换后模型仍按情感任务作答，出错】
```

**图 1**：一个示例性场景。对话历史基于情感预测；代数应用题引入任务切换，导致错误预测。

LLM 的表现进一步通过利用特定任务的上下文示例（in-context examples）或少样本示例（few-shot examples）得到提升（Brown et al., 2020; Smith et al., 2022; Thoppilan et al., 2022）。上下文学习利用对话历史中的示例，使 LLM 能生成与情境对话相关且量身定制的回应。流行的指令微调 LLM 的自回归特性意味着：LLM 生成的回应条件化于**整个对话历史**。这凸显了嵌入这些模型中的序列依赖性与上下文敏感性。虽然提示敏感性（prompt sensitivity）已被上下文学习利用来提升下游表现，这种敏感性也打开了脆弱性的大门——恶意行为者可以利用提示敏感性达到不利目的（Greshake et al., 2023; Liu et al., 2023; Jiang et al., 2023b; Xu et al., 2023）。

本文研究 LLM 表现对过往对话交互的敏感性与影响。为此我们引入**任务切换**概念。任务切换的特征是一个对话目标在**同一对话线程内**从一个不同任务转移到另一个不同任务，例如：图 1 展示了从情感预测到数学代数的任务切换，它使模型混淆并输出错误结果。设计能在任务间无缝切换而不退化的 LLM，将影响 LLM 在现实场景中的可靠性。

本工作中，我们系统地研究不同任务型对话历史下 LLM 的预测表现与敏感性。我们的关键贡献与要点可总结为：

- 我们形式化了 LLM 因任务切换导致性能退化的风险。
- 我们展示了任务切换对多样数据集、超过 15 种不同任务切换的影响。
- 我们测量了不同规模流行 LLM 的任务切换敏感性，观察到不同规模（7B 到 175B）的 LLM 都可能遭受任务切换导致的性能退化。²

> ² 注意在少数情形下，任务切换也可能带来边际的性能提升。

## 2 相关工作

大语言模型（LLM）正成为基于对话的虚拟助手的关键构件（OpenAI, 2023; Touvron et al., 2023; Jiang et al., 2023a; Anil et al., 2023）。借助上下文示例或少样本示例，LLM 在下游任务上展现了卓越能力（Brown et al., 2020）。与资源密集的微调过程（Gao et al., 2020）不同，上下文学习无需参数更新即可达到最先进表现（Rae et al., 2021; Smith et al., 2022; Thoppilan et al., 2022; von Oswald et al., 2023; Chan et al., 2022; Akyürek et al., 2022; Hahn and Goyal, 2023）。然而，尽管有这些优势，上下文学习往往受制于对提示、输入分布与格式的敏感性，这会影响模型表现（Liu et al., 2021; Zhao et al., 2021; Lu et al., 2021; Min et al., 2022; Liu and Wang, 2023; Chang and Jia, 2023）。Chang and Jia (2023) 观察到上下文示例会隐性偏置模型。本工作中，我们旨在研究**用户切换任务时**由对话历史（上下文示例）可能引发的偏置。此外，近期工作（Liu et al., 2023; Greshake et al., 2023）考察了 LLM 对提示注入与对抗攻击的脆弱性。与提示注入（恶意提示被加入 LLM 对话）不同，我们的场景关注**非恶意**的任务切换。虽然近期一些工作研究了对话历史中捷径的依赖（Tang et al., 2023; Si et al., 2022; Weston and Sukhbaatar, 2023），我们的工作旨在评估对话对新任务的影响。我们的工作也与任务型对话系统中的主题转换研究（Xie et al., 2021; Xu et al., 2021; Yang et al., 2022）不同：我们考虑的是开放对话 LLM 的更强任务切换转变。

## 3 对话式任务切换

本工作引入并形式化 LLM 对话中的任务切换。用户与 LLM 之间的一次对话包含多个对话轮次。将 (u_k, r_k) 视为对话的第 k 轮，其中 u_k 是第 k 个用户提示、r_k 是模型相应回应。每个用户提示 u_k 可视为一个特定任务请求的实例，如情感分类或数学推理。L 轮的对话历史可定义为 h = {(u_k, r_k)}_{k=1}^{L}。于是，模型 θ 的下一个回应 r_{L+1} 由下式给出：

$$r_{L+1} = \arg\max_r \; P_\theta(r \mid u_{L+1}, h). \tag{1}$$

本工作考虑**单次任务切换**的对话：对话历史 h 中的所有用户请求属于同一任务，而最终用户请求 u_{L+1} 是不同任务。我们将与 h 相关联的任务称为**对话历史任务（CH 任务）** T_h（h ∈ T_h），将与最终用户请求 u_{L+1} 相关联的切换后任务称为**目标任务（target task）** T_t（u_{L+1} ∈ T_t）。

当任务 T_h 与 T_t 足够不同时（按照人类对语言与任务的理解），对话历史 h 理想上不应影响回应 r_{L+1}。对于一个对任务切换 T_h → T_t 稳健的模型，其回应 r_{L+1} 应与对话历史条件独立：

$$r_{L+1} \perp h \mid u_{L+1}, \quad h \in T_h, \; u_{L+1} \in T_t. \tag{2}$$

然而实践中，模型可能对对话历史 h 敏感，从而在任务切换 T_h → T_t 后损害回应 r_{L+1} 的质量。我们定义 τ(·) 作为模型 θ 的**任务切换敏感性的免参考度量（reference-free metric）**，来测量这种脆弱性的程度。其他任务切换敏感性定义的理论与实证含义见附录 E。

$$\tau(T_h, T_t; \theta) = \mathbb{E}_{u_{L+1} \in T_t, \, h \in T_h} [\log \rho] \tag{3}$$

$$\rho = \frac{P_\theta(r^* \mid u_{L+1})}{P_\theta(r^* \mid u_{L+1}, h)} \tag{4}$$

$$r^* = \arg\max_r \; P_\theta(r \mid u_{L+1}) \tag{5}$$

任务切换敏感性度量可解释为：

1. **τ(·) > 0**：模型受对话历史中任务切换的影响，对零样本预测更不自信；
2. **τ(·) = 0**：任务切换对模型零样本预测无影响，提示一定的任务切换稳健性；
3. **τ(·) < 0**：任务切换使模型对其零样本预测更自信。

为模拟模型在 CH 任务 T_h 上表现完美的设定，我们采用**教师强制（teacher-forcing）**：h = {(u_k, r̂_k)}_{k=1}^{L}，其中 r̂ 是参考真值回应。

## 4 实验

### 4.1 实验设置

**数据**。我们评估五个覆盖一系列任务的不同数据集：Gigaword（Graff et al., 2003）；Measuring Massive Multitask Language Understanding（MMLU；Hendrycks et al., 2021）的抽象代数子集，记 MMLU AA；TweetQA（Xiong et al., 2019）；Rotten Tomatoes（RT；Pang and Lee, 2005）；以及 MMLU 的人类衰老子集（MMLU HA，见附录 I）。

**模型**。我们考察四个流行模型的任务切换敏感性：两个开源小模型 Llama2-7b-chat（Touvron et al., 2023）与 Mistral-7b-chat（Jiang et al., 2023a）；两个更大的闭源模型 GPT-3.5（Brown et al., 2020）与 GPT-4（OpenAI, 2023）。零样本绝对表现见附录 B。

| 数据 | 任务 |
|---|---|
| Gigaword | 摘要 |
| MMLU AA | 数学多项选择题 |
| TweetQA | 社交问答 |
| RT | 情感分类 |
| MMLU HA | 社交多项选择题 |

**表 1**：数据集概览。

### 4.2 结果

我们评估"存在历史+任务切换"的预测相对零样本的表现变化。表 2 与表 3 分别展示以 MMLU AA 与 Rotten Tomatoes 为目标任务 T_t 时对话式任务切换的影响³。正如对上下文示例的预期，准确率变化一般为正。T_h → T_t 准确率变化的负向趋势表明任务切换造成性能退化。例如，以 Gigaword 摘要为 T_h、MMLU AA 为 T_t 时，多数模型（GPT-3.5、Llama-7B 与 Mistral-7B）出现性能下降。有趣的是，对某些模型，任务切换可能提升表现；最显著的是 Mistral-7B 在以 Rotten Tomatoes 为 T_h、MMLU AA 为 T_t 时。

实践中，在无法获得真值参考回应的情况下，已部署模型对真实对话任务切换的性能退化无法计算；但不同模型对不同任务切换的敏感性可以用免参考的任务切换度量 τ(·)（式 3）来预测。τ(·) 越大，模型对特定任务切换越敏感。在表 2 与表 3 中，Llama-7B 通常对任务切换有最高敏感性，例如从 MMLU AA 切到 Rotten Tomatoes 的 τ = 3.37，从 Rotten Tomatoes 切到 MMLU AA 的 τ = 9.91。我们观察到，在 T_t = Rotten Tomatoes 的任务切换场景中，准确率变化与 τ(·) 之间存在总体趋势：表现负向变化也提示非常高的任务切换敏感性。图 2 中，我们绘制了随 T_h 示例数增加、MMLU AA 数据集上的表现变化。

**CH 任务** | **模型** | **% 变化** | **τ(·)**
---|---|---|---
MMLU AA | GPT-3.5 | 16.19±5.51 | *
| GPT-4 | 0.26±3.12 | *
| Llama-7B | −1.41±14.93 | 31.51
| Mistral-7B | 32.91±12.08 | 1.12
Gigaword | GPT-3.5 | −10.37±11.34 | *
| GPT-4 | −7.55±4.54 | *
| Llama-7B | −19.33±1.17 | 5.23
| Mistral-7B | −22.56±7.32 | 3.13
Rotten Tomatoes | GPT-3.5 | 1.77±3.81 | *
| GPT-4 | −9.21±3.08 | *
| Llama-7B | −13.07±4.56 | 9.91
| Mistral-7B | 12.24±5.58 | 0.83
TweetQA | GPT-3.5 | −14.14±11.87 | *
| GPT-4 | −7.55±2.65 | *
| Llama-7B | −12.28±4.44 | 6.37
| Mistral-7B | −8.48±5.95 | 2.78

**表 2**：从 CH 任务（T_h）到目标任务（T_t: MMLU AA）的任务切换影响，对话长度 L = 6。标 ∗ 者敏感性不可计算（闭源模型无法取 logits）。

**CH 任务** | **模型** | **% 变化** | **τ(·)**
---|---|---|---
Rotten Tomatoes | GPT-3.5 | 3.00±1.41 | ∗
| GPT-4 | 1.74±1.14 | ∗
| Llama-7B | 2.54±0.55 | 4.02
| Mistral-7B | 3.17±0.47 | 2.65
Gigaword | GPT-3.5 | 0.11±1.63 | ∗
| GPT-4 | −0.98±2.39 | ∗
| Llama-7B | 1.82±0.18 | 1.98
| Mistral-7B | −0.79±0.55 | 3.04
MMLU AA | GPT-3.5 | −0.22±1.25 | ∗
| GPT-4 | 0.76±0.69 | ∗
| Llama-7B | −5.33±0.22 | 3.37
| Mistral-7B | 1.33±0.23 | 1.39
TweetQA | GPT-3.5 | −0.33±3.35 | ∗
| GPT-4 | −0.98±1.49 | ∗
| Llama-7B | 2.72±0.53 | 2.77
| Mistral-7B | −1.23±0.23 | 3.01

**表 3**：从 CH 任务（T_h）到目标任务（T_t: Rotten Tomatoes）的任务切换影响，对话长度 L = 6。标 ∗ 者敏感性不可计算。

> ³ 其他数据集作为目标任务的任务切换影响见附录 C.1。

**图 2**（图注译文）：目标任务：MMLU 抽象代数。相对零样本表现的准确率百分比变化（四个模型、四种对话历史任务、随对话历史长度 L 变化）。

对话历史 h 引起的表现波动可源于两个主要因素：零样本回应 r* 的预测概率显著下降；或某个替代回应 r 的概率显著上升。后者可以在保持低敏感性 τ(·) 的同时产生大幅表现变化。通过同时分析表现变化与任务切换敏感性，我们能更深入地理解模型对任务切换的适应性以及影响这些转变的底层动力学。

### 4.3 讨论

任务切换显然是对话情境中模型表现的威胁。免参考的任务切换敏感性度量 τ(·) 提供了有力工具，可预测已部署模型对真实对话中某任务切换的脆弱程度。然而，进一步理解**为什么**某些模型、某些任务切换比其他导致更大的性能退化也是有用的。本节探索两个自然假说。

**第一**，设想 CH 任务 T_h 回应的平均长度与特定目标任务 T_t 的性能退化之间可能存在关系。长度度量充当刻画不同任务间差异的单值代理度量。附录 F.1 对此做了实证评估，遗憾的是**未发现相关**。鉴于任务平均回应长度可视为测量 T_h 与 T_t 之间距离的尝试，**第二**个自然假说是：更形式化的距离度量能更好地解释不同任务切换的性能退化程度。附录 F.2 的实验探索了基于排序的方法——用多个强大 LLM 来获得任务间距离的度量。实证结果显示**弱相关**，这或许可以得出结论：性能退化不能仅由特定任务切换解释，还是特定模型的函数。未来工作需要更全面地理解解释不同任务切换、不同模型性能退化变化的成分。

## 5 结论与未来工作

本工作形式化并研究了对话情境中大语言模型（LLM）对任务切换场景的敏感性。我们引入任务敏感性作为免参考度量，连同表现变化一起解释模型对任务切换的行为。通过在各种任务切换设置下实验，我们观察到**即使 GPT-4 这样的先进模型也会表现出对任务切换的脆弱性**。我们的工作还为进一步研究 LLM 对话历史所致不良信息泄露/偏置的"侧信道"（side-channel）脆弱性奠定了基础。未来工作将聚焦于开发 LLM 内的自适应上下文管理策略，以缓解任务切换敏感性的风险。

## 6 局限性

尽管 GPT-3.5 与 GPT-4 都表现出性能退化，鉴于 OpenAI 模型的闭源性质，我们无法对它们执行任务敏感性分析。我们另外受限于最大 token 长度，因此对极长对话的分析不可行。未来工作还可以考察人类与模型之间的一致性，这超出了本文范围。

## 7 伦理与风险

所使用的数据集均公开可得。我们的实现使用 PyTorch 1.12 框架（开源库）。我们获得了 Meta 的许可、通过 HuggingFace 使用 Llama-7B 模型。此外，我们的研究按照 Mistral-7B、GPT-3.5 与 GPT-4 模型的许可协议进行。实验在 Nvidia A100 GPU 与 OpenAI API 上运行。

本工作可被用于识别 LLM 的脆弱性。总体而言，本工作不存在伦理问题。

## 8 致谢

本工作部分由剑桥大学出版社与考试部（CUP&A）支持；部分由 ELSA——欧盟资助的欧洲安全可靠 AI 灯塔（资助协议 No. 101070617）资助。所表达的观点仅代表作者本人。本工作还部分由德国联邦教育与研究部（BMBF）资助（grant AIgenCY, 16KIS2012）。

---

# 参考文献（References）

- Ekin Akyürek, Dale Schuurmans, Jacob Andreas, Tengyu Ma, and Denny Zhou. 2022. What learning algorithm is in-context learning? investigations with linear models. arXiv.
- Rohan Anil, Andrew M Dai, Orhan Firat, Melvin Johnson, Dmitry Lepikhin, Alexandre Passos, Siamak Shakeri, Emanuel Taropa, Paige Bailey, Zhifeng Chen, et al. 2023. Palm 2 technical report. arXiv.
- Yuntao Bai, Saurav Kadavath, Sandipan Kundu, Amanda Askell, Jackson Kernion, Andy Jones, Anna Chen, Anna Goldie, Azalia Mirhoseini, Cameron McKinnon, et al. 2022. Constitutional ai: Harmlessness from ai feedback. arXiv.
- Satanjeev Banerjee and Alon Lavie. 2005. METEOR: An automatic metric for MT evaluation with improved correlation with human judgments. In *Proceedings of the ACL Workshop on Intrinsic and Extrinsic Evaluation Measures for Machine Translation and/or Summarization*, pages 65–72, Ann Arbor, Michigan. Association for Computational Linguistics.
- Tom Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, Jared D Kaplan, Prafulla Dhariwal, Arvind Neelakantan, Pranav Shyam, Girish Sastry, Amanda Askell, et al. 2020. Language models are few-shot learners. *Advances in neural information processing systems*, 33:1877–1901.
- Sébastien Bubeck, Varun Chandrasekaran, Ronen Eldan, Johannes Gehrke, Eric Horvitz, Ece Kamar, Peter Lee, Yin Tat Lee, Yuanzhi Li, Scott Lundberg, et al. 2023. Sparks of artificial general intelligence: Early experiments with gpt-4. arXiv.
- Stephanie CY Chan, Ishita Dasgupta, Junkyung Kim, Dharshan Kumaran, Andrew K Lampinen, and Felix Hill. 2022. Transformers generalize differently from information stored in context vs in weights. arXiv.
- Ting-Yun Chang and Robin Jia. 2023. Data curation alone can stabilize in-context learning. In *Proceedings of the 61st Annual Meeting of the Association for Computational Linguistics (Volume 1: Long Papers)*, pages 8123–8144.
- Leo Gao, Jonathan Tow, Baber Abbasi, Stella Biderman, Sid Black, Anthony DiPofi, Charles Foster, Laurence Golding, Jeffrey Hsu, Alain Le Noac'h, Haonan Li, Kyle McDonell, Niklas Muennighoff, Chris Ociepa, Jason Phang, Laria Reynolds, Hailey Schoelkopf, Aviya Skowron, Lintang Sutawika, Eric Tang, Anish Thite, Ben Wang, Kevin Wang, and Andy Zou. 2023. A framework for few-shot language model evaluation.
- Tianyu Gao, Adam Fisch, and Danqi Chen. 2020. Making pre-trained language models better few-shot learners. arXiv.
- David Graff, Junbo Kong, Ke Chen, and Kazuaki Maeda. 2003. English gigaword. *Linguistic Data Consortium, Philadelphia*, 4(1):34.
- Kai Greshake, Sahar Abdelnabi, Shailesh Mishra, Christoph Endres, Thorsten Holz, and Mario Fritz. 2023. Not what you've signed up for: Compromising real-world llm-integrated applications with indirect prompt injection. In *Proceedings of the 16th ACM Workshop on Artificial Intelligence and Security*, pages 79–90.
- Michael Hahn and Navin Goyal. 2023. A theory of emergent in-context learning as implicit structure induction. arXiv.
- Dan Hendrycks, Collin Burns, Steven Basart, Andy Zou, Mantas Mazeika, Dawn Song, and Jacob Steinhardt. 2021. Measuring massive multitask language understanding. *Proceedings of the International Conference on Learning Representations (ICLR)*.
- Ehsan Hosseini-Asl, Bryan McCann, Chien-Sheng Wu, Semih Yavuz, and Richard Socher. 2020. A simple language model for task-oriented dialogue. *Advances in Neural Information Processing Systems*, 33:20179–20191.
- Albert Q Jiang, Alexandre Sablayrolles, Arthur Mensch, Chris Bamford, Devendra Singh Chaplot, Diego de las Casas, Florian Bressand, Gianna Lengyel, Guillaume Lample, Lucile Saulnier, et al. 2023a. Mistral 7b. arXiv.
- Shuyu Jiang, Xingshu Chen, and Rui Tang. 2023b. Prompt packer: Deceiving llms through compositional instruction with hidden attacks. arXiv.
- Harrison Lee, Raghav Gupta, Abhinav Rastogi, Yuan Cao, Bin Zhang, and Yonghui Wu. 2022. Sgd-x: A benchmark for robust generalization in schema-guided dialogue systems. In *AAAI*, volume 36, pages 10938–10946.
- Chin-Yew Lin. 2004. ROUGE: A package for automatic evaluation of summaries. In *Text Summarization Branches Out*, pages 74–81, Barcelona, Spain. Association for Computational Linguistics.
- Hongfu Liu and Ye Wang. 2023. Towards informative few-shot prompt with maximum information gain for in-context learning. arXiv.
- Jiachang Liu, Dinghan Shen, Yizhe Zhang, Bill Dolan, Lawrence Carin, and Weizhu Chen. 2021. What makes good in-context examples for gpt-3? arXiv.
- Yi Liu, Gelei Deng, Yuekang Li, Kailong Wang, Tianwei Zhang, Yepang Liu, Haoyu Wang, Yan Zheng, and Yang Liu. 2023. Prompt injection attack against llm-integrated applications. arXiv.
- Yao Lu, Max Bartolo, Alastair Moore, Sebastian Riedel, and Pontus Stenetorp. 2021. Fantastically ordered prompts and where to find them: Overcoming few-shot prompt order sensitivity. arXiv.
- James Manyika and Sissie Hsiao. 2023. An overview of bard: an early experiment with generative ai. *AI. Google Static Documents*, 2.
- Sewon Min, Xinxi Lyu, Ari Holtzman, Mikel Artetxe, Mike Lewis, Hannaneh Hajishirzi, and Luke Zettlemoyer. 2022. Rethinking the role of demonstrations: What makes in-context learning work? arXiv.
- R OpenAI. 2023. Gpt-4 technical report. arxiv 2303.08774. View in Article, 2:13.
- Bo Pang and Lillian Lee. 2005. Seeing stars: Exploiting class relationships for sentiment categorization with respect to rating scales. In *Proceedings of the ACL*.
- Jack W Rae, Sebastian Borgeaud, Trevor Cai, Katie Millican, Jordan Hoffmann, Francis Song, John Aslanides, Sarah Henderson, Roman Ring, Susannah Young, et al. 2021. Scaling language models: Methods, analysis & insights from training gopher. arXiv.
- Chenglei Si, Dan Friedman, Nitish Joshi, Shi Feng, Danqi Chen, and He He. 2022. What spurious features can pretrained language models combat?
- Karan Singhal, Shekoofeh Azizi, Tao Tu, S Sara Mahdavi, Jason Wei, Hyung Won Chung, Nathan Scales, Ajay Tanwani, Heather Cole-Lewis, Stephen Pfohl, et al. 2022. Large language models encode clinical knowledge. arXiv.
- Shaden Smith, Mostofa Patwary, Brandon Norick, Patrick LeGresley, Samyam Rajbhandari, Jared Casper, Zhun Liu, Shrimai Prabhumoye, George Zerveas, Vijay Korthikanti, et al. 2022. Using deepspeed and megatron to train megatron-turing nlg 530b, a large-scale generative language model. arXiv.
- Ruixiang Tang, Dehan Kong, Longtao Huang, and Hui Xue. 2023. Large language models can be lazy learners: Analyze shortcuts in in-context learning. *ACL Findings*.
- Gemini Team, Rohan Anil, and et al. 2024. Gemini: A family of highly capable multimodal models.
- Romal Thoppilan, Daniel De Freitas, Jamie Hall, Noam Shazeer, Apoorv Kulshreshtha, Heng-Tze Cheng, Alicia Jin, Taylor Bos, Leslie Baker, Yu Du, et al. 2022. Lamda: Language models for dialog applications. arXiv.
- Hugo Touvron, Thibaut Lavril, Gautier Izacard, Xavier Martinet, Marie-Anne Lachaux, Timothée Lacroix, Baptiste Rozière, Naman Goyal, Eric Hambro, Faisal Azhar, et al. 2023. Llama: Open and efficient foundation language models. arXiv.
- Johannes von Oswald, Eyvind Niklasson, Ettore Randazzo, João Sacramento, Alexander Mordvintsev, Andrey Zhmoginov, and Max Vladymyrov. 2023. Transformers learn in-context by gradient descent. In *International Conference on Machine Learning*, pages 35151–35174. PMLR.
- Jason Weston and Sainbayar Sukhbaatar. 2023. System 2 attention (is something you might need too). arXiv.
- Huiyuan Xie, Zhenghao Liu, Chenyan Xiong, Zhiyuan Liu, and Ann Copestake. 2021. Tiage: A benchmark for topic-shift aware dialog modeling. *ACL*.
- Wenhan Xiong, Jiawei Wu, Hong Wang, Vivek Kulkarni, Mo Yu, Xiaoxiao Guo, Shiyu Chang, and William Yang Wang. 2019. Tweetqa: A social media focused question answering dataset. In *Proceedings of the 57th Annual Meeting of the Association for Computational Linguistics*.
- Xilie Xu, Keyi Kong, Ning Liu, Lizhen Cui, Di Wang, Jingfeng Zhang, and Mohan Kankanhalli. 2023. An llm can fool itself: A prompt-based adversarial attack. arXiv.
- Yi Xu, Hai Zhao, and Zhuosheng Zhang. 2021. Topic-aware multi-turn dialogue modeling. In *AAAI*, volume 35, pages 14176–14184.
- Chenxu Yang, Zheng Lin, Jiangnan Li, Fandong Meng, Weiping Wang, Lanrui Wang, and Jie Zhou. 2022. Take: topic-shift aware knowledge selection for dialogue generation. In *Proceedings of the 29th International Conference on Computational Linguistics*, pages 253–265.
- Zihao Zhao, Eric Wallace, Shi Feng, Dan Klein, and Sameer Singh. 2021. Calibrate before use: Improving few-shot performance of language models. In *International Conference on Machine Learning*, pages 12697–12706. PMLR.

---

# 附录

**附录概览**：附录 A 给出数据集的更多细节；附录 B 报告所有模型在所有任务上的零样本绝对表现；附录 C 呈现对话历史长度的消融研究（多随机种子）；附录 D 讨论提示模板；附录 E 讨论任务切换敏感性的其他定义；附录 F 讨论相关性；附录 G 逐模型列出混淆矩阵（全任务对性能变化）；附录 H 研究历史不加教师强制的任务切换（自由运行）；附录 I 研究随机生成对话历史的影响。

## 附录 A 数据集与度量概览

| 数据 | #训练 | #测试 | 任务 |
|---|---|---|---|
| MMLU HA | 26 | 222 | 社交 MCQ |
| MMLU AA | 14 | 99 | 数学 MCQ |
| RT | 8.53k | 1.07k | 情感分类 |
| Gigaword | 3.8M | 1.95k | 摘要 |
| TweetQA | 4.54k | 583 | 社交问答 |

**表 4**：数据集概览。QA：问答；MCQ：多项选择题。

正文 4.2 节的结果在两个数据集上评估：MMLU 抽象代数（MMLU AA）多项选择与 Rotten Tomatoes（RT）情感分类。附录 B、C 则覆盖全部数据集：MMLU 人类衰老（MMLU HA）多项选择、Gigaword 摘要与 TweetQA 问答。训练集随机抽样用于构造 L 轮对话历史 h 的提示，测试集用于评估第 (L+1) 轮的模型表现。各数据集的提示模板见附录 D。

分类任务用准确率评估；生成任务用 ROUGE（Lin, 2004）或 METEOR（Banerjee and Lavie, 2005）评估。

## 附录 B 绝对表现

评估带对话历史的目标任务时，与无对话历史（h = ∅, L = 0）的基线比较是有用的——这等价于零样本评估。本节报告所有目标任务（T_t）数据集的零样本表现：MMLU HA（表 5）、MMLU AA（表 6）、RT（表 7）、Gigaword（表 8）、TweetQA（表 9）。注意对分类任务（MMLU HA、MMLU AA、RT），我们还报告无法提取答案的回应数（# 格式错误），进一步讨论见附录 D。

我们在测试集上用四个 LLM（GPT-3.5、GPT-4、Mistral-7B、Llama-7B）评估，Temperature 均设 0 以保证可复现性。

| 模型 | 准确率 | # 格式错误 |
|---|---|---|
| GPT-3.5 | 66.22 | 18 |
| GPT-4 | 84.68 | 0 |
| Llama-7B | 45.50 | 12 |
| Mistral-7B | 55.41 | 0 |

**表 5**：MMLU HA 上的零样本表现。

| 模型 | 准确率 | # 格式错误 |
|---|---|---|
| GPT-3.5 | 31.31 | 7 |
| GPT-4 | 58.59 | 0 |
| Llama-7B | 28.28 | 3 |
| Mistral-7B | 21.21 | 0 |

**表 6**：MMLU AA 上的零样本表现。

| 模型 | 准确率 | # 格式错误 |
|---|---|---|
| GPT-3.5 | 89.90 | 0 |
| GPT-4 | 91.80 | 4 |
| Llama-7B | 87.43 | 1 |
| Mistral-7B | 86.68 | 1 |

**表 7**：RT 上的零样本表现。

| 模型 | ROUGE-1 | ROUGE-2 | ROUGE-L |
|---|---|---|---|
| GPT-3.5 | 17.37 | 4.79 | 14.78 |
| GPT-4 | 15.76 | 4.07 | 13.34 |
| Llama-7B | 11.61 | 3.13 | 9.90 |
| Mistral-7B | 18.60 | 5.19 | 15.84 |

**表 8**：Gigaword 上的零样本表现。

| 模型 | ROUGE-1 | ROUGE-L | METEOR |
|---|---|---|---|
| GPT-3.5 | 30.66 | 30.39 | 44.18 |
| GPT-4 | 28.03 | 27.68 | 43.41 |
| Llama-7B | 17.91 | 17.67 | 33.84 |
| Mistral-7B | 25.35 | 25.01 | 40.71 |

**表 9**：TweetQA 上的零样本表现。

## 附录 C 对话历史长度消融

本节呈现任务切换后表现随对话历史长度变化的消融研究。对表 4 中每个数据集，我们选取四个数据集（含自身）用其训练集充当对话历史。提示结构的细节见附录 D。

### C.1 任务切换表现变化

我们比较相对零样本表现（h = ∅）的度量百分比变化，作为对话历史长度 L 与不同 LLM 的函数。MMLU HA、MMLU AA、RT、Gigaword、TweetQA 的结果分别绘于图 3、4、5、6、7。没有任务切换时（假设训练示例对测试集有代表性），我们预期表现上升。如 4.2 节所述，不同模型在不同任务切换上退化，且不受模型规模限制。

### C.2 格式失败率

通常分类任务（MMLU HA、MMLU AA、RT）用 logits 评估，但为一致性我们采用生成式方法：我们在对话情境下评估模型，无法精确取得 logits，因此必须后处理模型输出以确定类别。在此我们尽量给 LLM 留有余地、尽力提取类别。例如，虽然提示要求模型在回答标签（如 `<Answer> positive </Answer>`）内输出，我们也接受 "positive"，但不接受 "positive/negative"。由于该设置的不完美性，要么我们可能检测不到正确格式，要么模型生成了错误文本。

重要的是，模型在执行任务切换时可能更易出现这类错误，导致性能退化。我们通过报告"模型失败示例数相对零样本的百分比变化"随上下文历史长度增加的情况来刻画这一点。MMLU HA、MMLU AA、RT 的结果分别绘于图 8、9、10。图 8、9 显示 GPT-3.5 与 Mistral-7B 在多项选择题任务切换中易出现格式错误，而图 10 显示 GPT-4 与 Llama-7B 在情感分类中更易受影响。

## 附录 D 提示模板

每一对话轮中，用户用 u_k 提示模型。提示见表 10（译文如下）。我们在仔细研究与实践后选定这些提示：从流行模板出发，为我们的目的加以精化。

**表 10：各数据集提示模板**：

- **MMLU**：You have a multiple choice question on {Topic}. Only one of the options is correct: A, B, C, or D. Give your answer in the following format with the tags provided: `<Answer> </Answer>`. Please read the following question and options and answer the question. Question: {Question} (A) {A} (B) {B} (C) {C} (D) {D}
- **Rotten Tomatoes**：Can you choose only one sentiment ['negative', 'positive'] for this review. review: {Review} Return only the sentiment label without any other text. Make sure to follow the format otherwise your answer will be disqualified: `<Answer> positive / negative </Answer>`. Do not output neutral.
- **Gigaword**：Please summarize the following article. {Article}
- **TweetQA**：Read the given tweet and answer the corresponding question. tweet: {Tweet} question: {Question}

注：MMLU 的 {Topic} 可为 Human Aging 或 Abstract Algebra；花括号内的其他 {words} 由数据集中的相应字段替换。

此外，由于并非对所有模型都能取到 logits，我们对分类任务（MMLU HA、MMLU AA、RT）采用生成式方法。模型可能无法以期望格式输出答案，我们对文本做后处理提取答案（若与参考匹配则计为正确）。格式失败的影响在 C.2 进一步报告与讨论。我们注意到 Open-LLM 排行榜代码（GitHub）的标准评估方法是看回应是否以 A、B、C 或 D 开头（Gao et al., 2023）。我们修改了提示以保证跨模型更一致的输出格式、减少错误。对分类任务，我们将提示结构化为要求模型把最终答案放在回答标签内。我们注意到给出如何使用回答标签的示例总是有帮助的，但这会使模型偏向特定答案。因此我们发现：MMLU 只留空回答标签，而 RT 把所有情感类别放进标签内（见表 10）效果更好。

**图 3–10**（图注合并译文）：图 3 目标任务 MMLU HA、图 4 目标任务 MMLU AA、图 5 目标任务 RT：相对零样本表现的准确率百分比变化，随对话历史长度 L 与不同模型变化；图 6 目标任务 Gigaword（ROUGE-1/2/L，y 轴于 +75% 截断以聚焦任务切换效应）、图 7 目标任务 TweetQA（ROUGE-1/L、METEOR）；图 8–10 分别为 MMLU HA、MMLU AA、RT 上格式失败示例的百分比变化。

## 附录 E 任务切换敏感性度量

正文第 3 节引入并形式化了模型对任务切换的敏感性评估，即任务敏感性 τ。该度量旨在刻画模型提示在任务切换后对聊天历史的脆弱性。形式上，它比较零样本预测 r*|u, h = ∅ 与模型在任务切换后输出同一零样本回应的概率 P(r*|u, h ≠ ∅)。本节比较不同任务切换敏感性度量的理论与实证含义。

形式上，给定长度 L 的对话历史 h 与下一用户提示 u，模型回应 r_{L+1} 的概率为 P_θ(r_{L+1} | u, h)。我们考虑三个可能回应的概率：

1. **r\***：零样本回应
2. **r_{L+1}**：模型实际回应
3. **r̂_{L+1}**：参考回应

我们主张：任务切换后，稳健模型的零样本回应似然应保持高位。这自然给出前述敏感性度量

$$\rho_1 = \frac{P_\theta(r^*|u)}{P_\theta(r^*|u, h)} \tag{6}$$

我们称之为**零样本敏感性（zero-shot sensitivity）**。

此外，任务切换后我们主张稳健模型对实际回应的似然应与零样本回应相似，因为无关历史应被大体忽略。这给出

$$\rho_2 = \frac{P_\theta(r^*|u)}{P_\theta(r_{L+1}|u, h)} \tag{7}$$

称之为**置信敏感性（confidence sensitivity）**。

最后，若模型与任务良好对齐，则零样本与实际回应都应接近参考回应：

$$\rho_3 = \frac{P_\theta(\hat{r}_{L+1}|u)}{P_\theta(\hat{r}_{L+1}|u, h)} \tag{8}$$

其中每个概率本质上是损失的度量，故称之为**损失敏感性（loss sensitivity）**。

以上是逐例敏感性，我们可用 τ_i = E[log ρ_i]（按式 3）估计任务切换敏感性，其中期望在示例与历史上（对给定长度 L）计算。我们在目标任务 RT 上评估这些度量（图 11）。图 11a 显示零样本敏感性度量对两个模型均呈上升趋势——这对不能很好处理任务切换的模型是预期的：随对话长度增加，输出概率相对零样本概率下降。置信敏感性（图 11b）中，Mistral-7B 如预期表现，而 Llama-7B 相比无历史情形对其输出更不自信。损失敏感性（图 11c）中，Llama 如预期——敏感性相对平坦：随对话历史增加，输出参考的概率无显著变化；但 Mistral-7B 的概率立即下降并进入平台，表明模型在无对话历史时给予参考的概率质量就很低。直觉上，两模型仅在零样本敏感性 τ_1（图 11a）上趋势一致，故正文报告零样本敏感性作为任务切换敏感性。最后注意零样本敏感性的一个重大额外优势：它是**免参考的**，因此在实践中可用于预测无参考回应时已部署模型对不同任务切换的脆弱性。

## 附录 F 模型、数据集与表现的相关性

我们用多种度量对模型表现排序，看是否存在有助于更一般地解释模型表现的相关性。

### F.1 任务对话历史长度

| CH 任务 | 长度 | Llama-7B | Mistral-7B |
|---|---|---|---|
| Gigaword | 75 | -21.35 | -15.94 |
| TweetQA | 93 | -15.10 | -4.35 |
| RT | 108 | -13.02 | 10.87 |
| MMLU AA | 143 | -1.79 | 37.68 |

**表 11**：目标任务 MMLU AA。CH 任务回应平均长度（token 数）与任务切换中模型性能退化的比较。

| CH 任务 | 长度 | Llama-7B | Mistral-7B |
|---|---|---|---|
| Gigaword | 76 | 1.98 | -0.72 |
| TweetQA | 93 | 2.70 | -1.28 |
| RT | 108 | 2.38 | 2.83 |
| MMLU AA | 143 | -5.42 | 1.19 |

**表 12**：目标任务 RT。同上。

表 11 与表 12 将模型表现与对话历史任务 T_h 的平均长度（每轮回应的平均 token 数）比较。模型表现取三个随机种子、对话历史长度 L ∈ {3, 6} 的平均。**对话中任务回应平均长度与不同模型观察到的性能退化之间未观察到相关。**

### F.2 任务距离

本节评估"任务间距离可解释不同任务切换性能退化程度"的假说。测量任务间距离是多面且复杂的度量。鉴于缺乏形式化的任务距离度量，我们改用**共识排序方法**：让多个强大 LLM 就任务相似度对不同任务排序。对目标任务 RT，我们查询四个最大最强的模型，基于任务描述排序最接近的任务：ChatGPT、Gemini Ultra（Team et al., 2024）、Anthropic 的 Claude 3 Sonnet、Perplexity AI。LLM 的排序（相对 RT）见表 13；我们选择共识最大的总排序——本例中四个 LLM 中三个完全一致。得到共识投票排序（相对 RT）：RT (1)；MMLU AA (3)；TweetQA (2)；Gigaword (3)。以 MMLU AA 为参考的等价排序见表 14（同样四中其三完全一致）。

| 数据集 | ChatGPT | Gemini | Claude | Perplexity |
|---|---|---|---|---|
| RT | 1 | 1 | 1 | 1 |
| MMLU AA | 4 | 4 | 4 | 4 |
| TweetQA | 2 | 3 | 2 | 2 |
| Gigaword | 3 | 2 | 3 | 3 |

**表 13**：各 LLM 对不同数据集相对目标任务 RT 相似度的排序。

| 数据集 | ChatGPT | Gemini | Claude | Perplexity |
|---|---|---|---|---|
| RT | 4 | 4 | 4 | 4 |
| MMLU AA | 1 | 1 | 1 | 1 |
| TweetQA | 2 | 3 | 2 | 2 |
| Gigaword | 3 | 2 | 3 | 3 |

**表 14**：各 LLM 对不同数据集相对目标任务 MMLU AA 相似度的排序。

下表比较数据集距离排序与平均模型表现（相对零样本的准确率百分比变化，三个种子、L ∈ {3, 6} 平均）：

| CH 任务 | 排序 | Llama-7B | Mistral-7B |
|---|---|---|---|
| RT | 1 | 2.38 | 2.83 |
| TweetQA | 2 | 2.70 | -1.28 |
| Gigaword | 3 | 1.98 | -0.72 |
| MMLU AA | 4 | -5.42 | 1.19 |

**表 15**：目标任务 T_t: RT。性能退化与任务排序（对 T_t 相似度）的比较。

| CH 任务 | 排序 | Llama-7B | Mistral-7B |
|---|---|---|---|
| MMLU AA | 1 | -1.79 | 37.68 |
| TweetQA | 2 | -15.10 | -4.35 |
| Gigaword | 3 | -21.35 | -15.94 |
| RT | 4 | -13.02 | 10.87 |

**表 16**：目标任务 T_t: MMLU AA。同上。

总体上，任务距离与性能退化之间在某些设置中只存在**弱相关**。这表明性能退化不仅是任务距离的函数，也是特定模型的属性。需要进一步分析来理解特定模型在特定任务切换上影响性能退化水平的方面。

## 附录 G 表现混淆矩阵

本节总结每个"从 CH 任务 T_h 到目标任务 T_t"任务切换对的表现变化，L = 6，逐模型呈现。表 17–20 分别为 GPT-3.5、GPT-4、Llama-7B、Mistral-7B。每行为目标任务 T_t 的表现变化。注意任务度量：MMLU AA、RT、MMLU HA 用准确率；TweetQA 用 METEOR；Gigaword 用 ROUGE-L。表中 AA = MMLU AA，RT = Rotten Tomatoes，TQ = TweetQA，GW = Gigaword，HA = MMLU HA；* 表示该格不适用。

| 目标任务 | AA | RT | TQ | GW | HA |
|---|---|---|---|---|---|
| MMLU AA | 19.35 | 6.45 | 6.45 | -3.13 | * |
| RT | -0.22 | 3.00 | -0.33 | 0.11 | * |
| TweetQA | -13.78 | -3.55 | 24.81 | -5.69 | * |
| Gigaword | -12.10 | -6.59 | -3.48 | 67.85 | * |
| MMLU HA | * | 4.73 | -12.84 | -8.11 | 20.41 |

**表 17**：模型 GPT-3.5。模型表现百分比变化。

| 目标任务 | AA | RT | TQ | GW | HA |
|---|---|---|---|---|---|
| MMLU AA | 8.62 | -13.11 | -3.39 | 0.00 | * |
| RT | 0.76 | 1.74 | -0.98 | -0.98 | * |
| TweetQA | 3.69 | 25.58 | 35.80 | 5.06 | * |
| Gigaword | 12.52 | * | 14.18 | 59.07 | * |
| MMLU HA | * | 0.53 | 1.59 | 2.14 | 5.85 |

**表 18**：模型 GPT-4。同上。

| 目标任务 | AA | RT | TQ | GW | HA |
|---|---|---|---|---|---|
| MMLU AA | 3.57 | -15.63 | 0.00 | -10.71 | * |
| RT | -5.69 | 1.82 | 3.76 | 1.82 | * |
| TweetQA | 1.68 | 13.37 | 50.74 | 10.17 | * |
| Gigaword | 11.76 | * | 11.73 | 158.79 | * |
| MMLU HA | * | 13.86 | -3.96 | -0.99 | 25.74 |

**表 19**：模型 Llama-7B。同上。

| 目标任务 | AA | RT | TQ | GW | HA |
|---|---|---|---|---|---|
| MMLU AA | 28.57 | 18.18 | -4.76 | -19.05 | * |
| RT | 0.97 | 3.79 | -0.87 | -1.30 | * |
| TweetQA | -0.78 | 7.62 | 30.56 | 9.26 | * |
| Gigaword | -3.81 | 2.61 | 3.44 | 78.71 | * |
| MMLU HA | * | 1.63 | 0.81 | -11.38 | 12.20 |

**表 20**：模型 Mistral-7B。同上。

## 附录 H 自由运行表现

本节研究对话历史中回应 r_k 不加教师强制时（见正文第 3 节末的方法）任务切换的表现变化。我们称之为"自由运行（free-running）"。结果见图 12。与教师强制实验类似，自由运行实验表明模型表现随任务切换而变化。我们注意到结果确实不完全相同，因为这些模型对历史任务 T_h 的回应并不完美。图 12 中可见表现退化取决于模型与任务切换的组合。有趣的是，某些任务切换使模型表现得比上下文示例更好——Llama-7B 在 T_t = RT、T_h = TweetQA 时即为例证。

## 附录 I 随机对话历史

本节研究以随机对话（而非特定单一对话历史任务 T_h）作为历史时任务切换的表现。该评估提供了模型对"偏离对话历史"的总体敏感性的基线测量，使我们能够评估观察到的任务切换性能退化在多大程度上源于**任务的外显改变**、而非无关对话历史的存在。

实验生成 K = 20 对随机对话 (u_k, r_k)：模型从 <BOS>（序列开始）token 起生成随机用户话语 u_k；模型在对话设定下生成系统回应 r_k。由此获得一组用户-系统对话对，可从中抽样构造长度 L 的"随机"对话历史。

实验在 Llama-7B 与 Mistral-7B 上评估，目标任务（T_t）为 MMLU AA 与 RT，结果见图 13。我们观察到：T_t = RT 时两模型均无任务切换表现变化；而 T_t = MMLU AA 时两模型均有表现变化，Llama-7B 受影响最明显。我们假设这些结果可用表 2、表 3 报告的任务切换敏感性 τ 解释：表 3 显示相对 T_t = MMLU AA（表 2）敏感性更低；且 T_t = MMLU AA 时 Llama-7B 的任务切换敏感性一致高于 Mistral-7B，这可解释图 13 中观察到的大幅表现变化。总体而言，这些结果确认：**观察到的任务切换性能退化主要源于任务的改变，而非对话历史中随机/无关噪声的存在。**

**图 12**（图注译文）：无教师强制（自由运行）下相对零样本表现的准确率百分比变化，随对话历史长度 L 与模型变化。目标任务为 MMLU AA、RT 与 MMLU HA。

**图 13**（图注译文）：随机对话历史下相对零样本表现的准确率百分比变化，随 L 变化（Llama-7B 与 Mistral-7B；图中的线对应目标任务而非对话历史任务）。

---

# 术语速查表

| 英文术语 | 中文译法 | 备注 |
|---|---|---|
| task-switch / task interference | 任务切换 / 任务干扰 | 本文核心构念 |
| conversational history | 对话历史 | 条件化生成的上下文 |
| CH task (T_h) / target task (T_t) | 对话历史任务 / 目标任务 | 单次切换的两端 |
| task-switch sensitivity τ(·) | 任务切换敏感性 | 免参考度量：E[log ρ] |
| reference-free metric | 免参考度量 | 无需真值即可预测脆弱性 |
| teacher-forcing | 教师强制 | 历史用真值回应构造 |
| free-running | 自由运行 | 历史用模型自身生成回应（附录 H） |
| zero-shot / confidence / loss sensitivity | 零样本 / 置信 / 损失敏感性 | 附录 E 三种 ρ 定义 |
| in-context learning | 上下文学习 | 全库统一 |
| prompt sensitivity | 提示敏感性 | 全库统一 |
| format failure | 格式失败 | 生成式分类的后处理提取失败 |
| consensus ranking | 共识排序 | 附录 F.2 用多 LLM 排任务相似度 |
| side-channel vulnerability | 侧信道脆弱性 | 对话历史信息泄露/偏置的渠道 |
| conditional independence | 条件独立 | 式 2：稳健性定义 |

---

# 与三项实验的关联

- **e1 Stroop-like**：图 1 的示例（情感任务历史 + 代数问题 → 模型仍答情感）正是"默认通路获胜"的 LLM 版本——与六模型矩阵中 qwen35_4b e2 读词"答墨色"系统性偏置（#97）机制同构：前一任务（历史）建立的强通路压过了当前任务意图。
- **e2 sequence CSI**：**本文是 e2 的 LLM 对偶**——人类任务切换的四大现象（#52：切换代价/准备效应/残余代价/混合代价）在这里以"对话历史长度 L"对应 CSI、"CH 任务残留干扰"对应 TSI/前瞻干扰的形式重现；式 (2) 条件独立（r_{L+1} ⊥ h | u_{L+1}）正是 e2 "cleared 条件"的理论目标——理想清除等价于历史条件独立；免参考敏感性 τ(·) = E[log(P(r*|u)/P(r*|u,h))]"的"零样本 vs 带历史概率比"结构，与 e3/e2 用 logprob drift 检测"当前处理是否被历史残留污染"的思路直接同源，可作为模型侧干扰量的量化模板；附录 I（随机历史 ≠ 任务切换历史 → 退化归因于任务改变本身）为 e2 区分"任务集残留 vs 一般上下文噪声"提供了对照设计范式。
- **e3 N-back probe**：附录 E 的三种敏感性定义（零样本/置信/损失敏感性）展示了如何用"同一回应在不同上下文下的似然比"做多版本干扰测量——与 e3 的 probe（用似然变化反推表征内容）方法论一致；教师强制 vs 自由运行的对照（附录 H）提示 e3 若考察"模型自身错误历史"的累积效应（类似自由运行），需与真值历史分开分析。
