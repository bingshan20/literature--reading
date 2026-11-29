# 逆向工程读者（Reverse-Engineering the Reader）

> **原文**：Samuel Kiegeland, Ethan Gotlieb Wilcox, Afra Amini, David Robert Reich, Ryan Cotterell. *Reverse-Engineering the Reader*. Proceedings of EMNLP 2024, pages 9367–9389.
> **作者机构**：ETH Zürich、University of Potsdam、University of Zürich
> **PDF**：`paper/06_Inverse_Scaling_Methodology/37_Kiegeland_etal_2024_Reverse_engineering_the_reader_EMNLP.pdf`（23 页）
> **代码**：https://github.com/samuki/reverse-engineering-the-reader

---

## 摘要

- 大量先前研究试图确定**在自然语言文本上预训练的语言模型**能在多大程度上充当人类认知的有用模型。本文关心**相反的问题**：能否通过把语言模型**对齐到人类心理测量数据**，直接把它优化成一个有用的认知模型？
- 为此提出一种新颖的对齐技术：微调语言模型，使其**隐式优化一个线性回归器的参数**——该回归器用模型派生的惊异度直接预测人类对语境中语言单位（音素、语素、词）的阅读时间。
- 以词为单位、跨多个模型规模与数据集评测：该技术**提升了语言模型的心理测量预测力**。
- 但同时发现**心理测量力与下游 NLP 任务表现、与留出测试数据上的困惑度呈反向关系**。后者此前已被观察到（Oh et al., 2022; Shain et al., 2024），但**通过操纵模型对心理测量数据的对齐来诱导出这一关系，本文是第一个**。

---

## 1 引言

- 语言理解被认为是**预测性的、增量的**。反应时（Fischler & Bloom, 1979）、注视模式（Ehrlich & Rayner, 1981）与脑激活（Kutas & Hillyard, 1984; DeLong et al., 2005）的研究都表明理解者会基于语境预期即将到来的语言单位（Kuperberg & Jaeger, 2016）。大量证据显示：单位越意外，加工所需认知努力越多（Miller & McKean, 1964 等），阅读时间即认知努力的测量——单位在语境中越不可能，读得越久（Smith & Levy, 2013）。
- 本研究想**逆向工程**语言加工系统中负责预测抽象语言单位的那部分，并以"预测阅读时间的能力"检验它。为此需要建立可预测性与阅读时间之间的理论联系——惊异度理论（Hale, 2001; Levy, 2008，即 #21/#22）：加工努力正比于单位的惊异度（给定前文语境的负对数概率）。惊异度理论隐含假设理解者维持一个对即将到来单位的概率分布——即假设了一个**人类语言模型 p_H**；但 p_H 是理论构造、不可直接观测。因此大多数检验工作用大语料训练的语言模型的概率估计来替代。该范式下已发现：正则化最大似然拟合的语言模型确实给出显著的预测器，但效果随模型质量（Goodkind & Bicknell, 2018; Wilcox et al., 2020, 2023b）、规模与训练数据量（Oh et al., 2022; Shain et al., 2024）而变。一条现行研究路线因此在追问：预训练 LM 的什么特征产生更好的阅读时间预测器、这对人类语言加工系统意味着什么。
- 本文提出一个简单的问题：与其**评估**预训练 LM 能否充当心理语言学预测器，不如**直接估计（微调）**一个语言模型，使它的惊异度估计成为语言单位加工努力的更好预测器？我们把这一问题框定为把语言模型**对齐到人类数据**（Christiano et al., 2017; Schulman et al., 2017; Ouyang et al., 2022 等）。但与以往用人类–模型对齐来改善 NLP 任务（摘要、去毒化）不同，我们要对齐的是 LM 的**心理测量预测力**。
- DPO（Rafailov et al., 2023）等方法可基于人类偏好优化模型参数，但依赖**成对偏好数据**，不适用于实值心理测量数据。故提出新对齐技术：**微调语言模型，隐式优化一个直接预测单个单位阅读时间的线性回归的系数**。
- 在三个英语阅读数据集上测试：该技术在留出测试集上提升了线性回归器对阅读时间的似然。同时观察到**心理预测力与困惑度之间的正向（同步升高）关系**：此前文献发现更好的 LM 在一定范围内是更好的心理模型（Goodkind & Bicknell, 2018 等），但超过一定规模后对阅读时间的拟合下降（Oh et al., 2022; Shain et al., 2024）——即超过拐点后"更好的 LM 是更差的阅读时间预测器"。本文通过对齐程序证明了**逆否命题**：当我们因果性地让模型输出更对齐阅读时，它变得**更不擅长预测下一个词**。

## 2 心理语言学背景

- 本文目标即"从实验收集的心理测量数据中逆向工程 p_H（人的内部语言模型）"。推理是：若能把现有语言模型 p_θ 对齐到更准地预测心理测量数据，p_θ 也将更接近 p_H。

### 2.1 语言模型

- 设字母表 Σ，增广串尾符号后 Σ̄ = Σ ∪ {EOS}。语言模型 p_θ 是 Σ* 上的概率分布。遵循 Opedal et al. (2024) 定义**归一化前缀概率**：π_θ(c) = (1/Z_π) Σ_u p_θ(cu)（式 1），归一化常数 Z 保证概率和为一；该式只在期望长度有限的 LM 中良定义。

### 2.2 心理测量

- ψ(u, c) ∈ R 表示语境 c 中单位 u 的测量——本文中为各种阅读时间测量（gaze duration、first fixation duration、total fixation duration），是单位加工努力的标准近似。

### 2.3 惊异度理论

- 加工时间是单位在人类语言模型下惊异度 ι_H(u|c) = −log₂ p_H(u|c)（式 2）的**仿射**函数³。已被跨数据集（Smith & Levy, 2013; Wilcox et al., 2020; Shain et al., 2024）、跨测量类型（Pimentel et al., 2023）、跨语言（Kuribayashi et al., 2021; Meister et al., 2021; Wilcox et al., 2023b）的经验研究支持。实践中用 ι_θ(u|c) = −log₂ p_θ(u|c)（式 3）替代 ι_H。

**注 3**：先前工作常把关系描述为线性；此处用"仿射"因链接两者需要一个加性常数。（关于链接函数形状的不同观点见 Hoover et al., 2023。）

### 2.4 线性建模

- 假设仿射函数链接惊异度与阅读时间，用线性回归预测。预测向量 x_θ(u,c) = [ι_θ(u|c), x₂, …, x_D]^⊤（式 4）——首项为惊异度估计，其余为**基线预测器**（建模者按检验目的选择）。线性模型 ψ(u,c) ~ N(x_θ(u,c)^⊤β_θ, σ²)（式 5–6）。
- **评估**：训练集拟合、测试集对数似然度量预测力。为量化惊异度的贡献，比较两个回归器：
  - **基线预测器 x_b**：惊异度置零，典型为单位 unigram 惊异度⁵ + 长度（字符数）；
  - **目标预测器 x_θ**：基线 + 单位惊异度估计。
  - 两者系数分别估计。量化指标为 **Δllh（delta 对数似然）**：单位级两模型对阅读时间测量赋予的平均对数似然差（式 7）。Δllh 越高，惊异度对预测力的贡献越大（Frank & Bod, 2011）。

## 3 把语言模型对齐到心理测量数据

- 本文不评估、而是微调语言模型以提升其心理测量预测力，视之为对齐问题。设 p_ref 为预训练参考模型；p_θ 为待微调模型（初始化为 p_ref）。目标：对齐 p_θ 使其惊异度估计比 p_ref 更直接关联心理测量数据。经隐式微分推导目标函数。

### 3.1 推导目标

- **奖励函数**：灵感来自 DPO——隐式优化奖励模型参数以预测成对比较结果。但这里不是隐式拟合 Bradley–Terry 模型，而是**隐式拟合线性回归器 f_{β_θ}** 建模心理测量。定义奖励为期望均方误差（MSE）负的最小值：

  r(θ) = − min_{β_θ} E_{(u,c)∼π_ref} (ψ(u,c) − x_θ(u,c)^⊤β_θ)²　（式 8）

  在式 (5) 的线性模型下，最大化 r(θ) 等价于最大化式 (7) 的 Δllh（即最大似然估计；基线模型不含 θ，可省略）。

- **KL 散度正则**：防止微调后的 p_θ 过度偏离参考模型 p_ref，按 RLHF 惯例加 KL 正则（式 9）：期望逐语境 KL[p_ref(·|c) ‖ p_θ(·|c)]。

- **合成目标**：

  J(θ) = r(θ) − λ·φ(θ)　（式 10）

  λ ≥ 0 为超参数。因 r(θ) 对应 Δllh，J(θ) 在"更贴合人类心理测量数据"与"偏离预训练模型的 KL 距离"之间权衡。

### 3.2 奖励函数的近似

- 实践中用 N 个单位–语境对 (u_n, c_n) ∼ π_ref 的 Monte Carlo 估计近似期望（式 11）。利用著名闭式解直接计算最优系数：为保证 X_θ^⊤X_θ 可逆，加小正则项 ρI（ρ > 0）：

  β_θ^⋆ = (X_θ^⊤X_θ + ρI)^(−1) X_θ^⊤ψ　（式 12）

  得简单奖励项 r̃(θ) = −(1/N)‖ψ − X_θβ_θ^⋆‖²（式 13）。**关键性质：最优系数现在被语言模型参数 θ 参数化**——微调 θ 即隐式优化回归系数。⁸（为高效计算 β_θ^⋆ 用 Cholesky 分解，见附录 A.2。）

## 4 实验设计

### 4.1 模型

- GPT-2 家族（Radford et al., 2019）：Small / Medium / Large（HuggingFace 版，分别为 117M / 345M / 762M 参数）。

### 4.2 数据

- 式 (10) 假设单位–语境对采自 p_ref，但 LM 生成文本没有心理测量数据；改用现有眼动语料库的文本（p_ref 对这些文本赋予高概率，视为合理近似；未来工作应更彻底地检验该假设）。
- 微调与评估用三个常用眼动语料库：
  - **Dundee**（Kennedy et al., 2003）：10 名英语被试读《The Independent》报纸文章 2368 句；
  - **Provo**（Luke & Christianson, 2018）：84 名被试读 55 段各类文本（虚构/非虚构）；
  - **ZuCo**（ZuCo 1.0，Hollenstein et al., 2018 + ZuCo 2.0，Hollenstein et al., 2020）：分别为 12 与 18 名被试，读维基百科文章与影评句子。
- 主指标为 **gaze duration**（首次通过时对单位的全部注视之和）；附录 D.1 另有 total reading duration 与 first fixation duration 实验；附录 D.2 用随机阅读时间排除随机效应。
- **数据划分**：每语料抽 40% 作测试集；剩余 60% 按 3 个随机种子再抽 70% 构建训练集（bootstrap 近似误差棒）。三语料两两组合共 **9 个数据划分**（表 1/4：如 Dundee→Dundee 训练 20894.7 token/测试 20207 token；Provo→Dundee 训练仅 1113.7 token 等）。

### 4.3 微调

- 微调时计算句中每单位的语境惊异度，剔除零阅读时间与零频次的单位（心理语言学惯例：丢弃首过被跳读的词）。预测器 X_θ = 语境惊异度 + unigram 惊异度（wordfreq 工具包估计）+ 长度；**不含 spillover 系数**（眼动数据受 spillover 影响小于自定步速阅读，Shain & Schuler, 2021——作者承认这是局限）。
- 全部配置微调 5k 步、3 个随机种子重复；超参数见附录 B.3。

### 4.4 评估

- 每 50 步在测试划分上评估：先从对齐后的 LM 取测试数据的惊异度估计，再在测试数据上做 5 折交叉验证（普通最小二乘拟合基线与目标回归器），计算单位级平均 Δllh。

## 5 结果

### 5.1 预测阅读时间

- **MSE**（图 1）：微调过程中所有模型在所有留出数据集上的 MSE 都下降（例外：Dundee→Provo 与 ZuCo→Provo，可能因测试集小）。注意 MSE 数值高是因为阅读时间以毫秒计——MSE=4000 只相当于预测偏差约 1/20 秒。ZuCo 上 MSE 最低、Provo 次之、Dundee 最高。
- **Δllh**（图 1、表 2/7）：多数划分上上升（例外：Dundee/ZuCo 微调后在 Provo 上评估）。**更小的模型起始 Δllh 更高**——与既往文献一致（Oh & Schuler, 2023b）。
- **提升幅度**（表 2，初始→最大 Δllh 的百分比增幅，3 种子平均）：范围 2%–81%，如 GPT2-L ZuCo→ZuCo 达 81.39%、GPT2-M 41.80%。有趣的是 **GPT2-S 的百分比增幅常高于 GPT2-M**——说明模型规模单独不能完全解释这些差异。

### 5.2 系数估计

- 微调让模型对惊异度及基线特征的作用隐式学到了什么？图 3 可视化交叉验证的回归系数 β_θ：
  - 情境惊异度与长度的系数为**正**（单位越不可预测、越长，读得越久）；unigram 惊异度系数为正意味着**越频繁的单位读得越快**——与文献一致（Wilcox et al., 2023b）。
  - **微调过程中惊异度系数趋于上升、长度系数下降**；unigram 惊异度与截距的轨迹混合（Dundee/ZuCo 评估下降、Provo 评估上升）。总体表明惊异度对阅读时间的预测力随微调增强。跨划分系数与正则目标系数见附录 E。

### 5.3 困惑度 vs 质量

- 近期多篇论文发现：超过一定规模后，语言模型困惑度下降、预测力反而下降（Oh et al., 2022; Shain et al., 2024），后续工作将其归因于模型的**超人类预测能力**（尤其对命名实体等低频名词，Oh & Schuler, 2023b）。其因果因素仍是开放问题。此前研究通过选择不同规模预训练模型（Oh & Schuler, 2023b）或训练逐次变小的模型（Wilcox et al., 2023a）操纵质量；**我们的微调方法允许把因果箭头反过来**。
- 图 2：微调起点与达到最大 Δllh 时（通常在微调末尾附近）的困惑度与 Δllh 对比——**Δllh 的升高普遍对应困惑度的升高**。即当我们让语言模型的预测更对齐阅读时间，它变得更不擅长建模文本。

### 5.4 Kullback–Leibler 正则

- 比较 KL 系数 λ ∈ {0, 5, 50, 500} 下 Δllh、KL 散度与 log 困惑度的轨迹（图 4）。本文系数大于 RLHF 常用值，因奖励（负 MSE）量级大。
- 清晰趋势：**更高的 λ → 困惑度与 KL 散度的增幅更低、Δllh 的增幅也更低**。高系数抑制 p_θ 偏离初始分布 p_ref；虽然牺牲部分 Δllh 增幅，仍一致高于基线（λ=500 全划分结果见附录 C.5 / 图 9，且随机种子间标准误更小——正则化让微调更稳定）。

## 6 附加分析

- 此前工作发现：在认知数据（眼动 Yang & Hollenstein, 2023; Deng et al., 2023；脑数据 Toneva & Wehbe, 2019）上微调的 LM **可改善下游 NLP 任务**。本文评估（按测试集最低损失选出的）微调模型：**未观察到改善**。

### 6.1 定向句法评测（BLiMP）

- BLiMP（Warstadt et al., 2020）⁹ 检验 LM 行为是否与人类对合语法句子的偏好一致（成对的最小对，报告模型把更高概率赋予合语法版本的正确率）。图 5：KL 正则可缓解准确率下降，但**微调模型的 BLiMP 准确率普遍略低于未微调版本**——微调程序没有带来英语语法规则的更好泛化。

### 6.2 文本生成

- 考察微调对生成能力的影响，聚焦两方面：**信息均匀性**与**多样性**。
- 均匀性依据 **UID 假设**（uniform information density；Fenk & Fenk, 1980; Levy & Jaeger, 2006）：语言使用者偏好信息在话语中均匀分布。Meister et al. (2021) 为自然语料中的 UID 提供了经验支持并建立了语言可接受性与信息均匀性的联系。
- 实验：对 CNN/DailyMail 前缀生成补全（最多 50 token），报告平均惊异度方差 UID_v 与唯一 unigram 比率（表 3 / 表 11）：
  - **无正则（λ=0）**：惊异度方差高于预训练模型——生成文本的信息分布**更不均匀**；
  - **有正则（λ=500）**：趋势反转，方差更低（例外 GPT2-L Dundee→Dundee）——信息分布**更均匀**；
  - 唯一 unigram 比率下降——**微调模型生成更重复的文本**。
  - 总体：对齐阅读时间可能促进更均匀的信息分布（UID），但 UID 与阅读时间对齐之间的联系需进一步研究。多样性下降与均匀性并非必然关联。

## 7 讨论

- 本文反复出现的主题：**p_θ（大语料估计的串上分布）与 p_H（认知任务中涉及的分布）的关系**。
- **认知建模视角**：为检验和精炼心理学理论，获得尽可能接近 p_H 的 p_θ 广被认为有用。此前心理语言学领域一般直接选用当前最强的模型；最近才有工作开始搜索什么训练数据/规模/架构组合产生最佳认知对齐（Oh & Schuler, 2023a; Steuer et al., 2023）。本文结果提示一条替代路线——**直接把语言模型对齐到心理测量数据**。乐观看待：这类对齐模型将使心理语言学理论的评估更精确。当然，阅读上的对齐能否推广到其他认知任务仍是开放问题——p_H 是单一假设构造，但人的预测很可能随任务需求变化（略读 vs 校对）。检验其他类型的心理测量预测任务是未来研究的重要问题。
- **技术贡献**：受 DPO 隐式参数优化启发，本文方法超越了原始 Bradley–Terry 假设，证明可以在**其他隐式统计模型**下微调。探索更广的这类模型与探索新的人类心理测量数据源相辅相成——心理学家已发展出 EEG、fMRI、鼠标追踪、自定步速阅读等多种认知信号采集方法；用本文方法对齐这些数据（或组合）是重要下一步。
- **与 NLP 的关系**：乍看之下，对齐阅读时间不是广泛提升 NLP 任务表现的有效策略——尽管 KL 正则减少了困惑度升高，下游任务表现仍下降。但受限于缺少 LM 生成文本的阅读时间数据（未来可用 LM 生成文本的眼动新数据集，Bolliger et al., 2024）。另外 DPO 推导了 KL 正则 RL 目标的最优解，而本文在推导最优系数时排除了 KL 项；未来可研究更接近 DPO 的最优系数计算方式。

## 8 结论

- 提出把语言模型与人类阅读数据对齐的新技术：**隐式优化线性回归模型的参数**。留出测试集实验表明：该方法可靠提升不同参数规模的语言模型对人类阅读时间的预测力。
- 同时，本文发现证实了困惑度与心理测量预测力之间的反向关系——并且是**第一个通过操纵心理测量对齐来因果性诱导出这一关系**的工作。
- 这些结果为用更具认知对齐性的语言模型更好地评估心理学理论铺平道路。

## 局限性（Limitations）

- 只包含当前单位的预测器——未来可加入先前单位的预测器及情境熵（contextual entropy，Pimentel et al., 2023）等附加预测器。
- 只测试英语数据——扩展到更多语言是确立方法泛化性的重要下一步。
- 惊异度基于单句估计——整段的估计可能因额外语境而更准。

## 伦理声明

- 使用眼动数据需考虑隐私风险（Jäger et al., 2020; Lohr & Komogortsev, 2022）。本文所用数据集均已匿名化。意识到语言模型与人类阅读数据的潜在偏差，目标是确保模型与评估不传播或放大既有偏差。

## 致谢

- 感谢 ARR 审稿人与领域主席。Afra Amini 受 ETH AI Center 博士资助；David Robert Reich 受瑞士国家科学基金会 IZCOZ0_220330/1（EyeNLG）资助。

---

## 参考文献（References）

- David A. Balota, Alexander Pollatsek, and Keith Rayner. 1985. The interaction of contextual constraints and parafoveal visual information in reading. Cognitive Psychology, 17(3).
- Stella Biderman, Hailey Schoelkopf, Quentin Gregory Anthony, et al. 2023. Pythia: A suite for analyzing large language models across training and scaling. ICML 202.
- Lena Sophia Bolliger, Patrick Haller, Isabelle Caroline Rose Cretton, David Robert Reich, Tannon Kew, and Lena Ann Jäger. 2024. Emtec: A corpus of eye movements on machine-generated texts. arXiv:2408.04289.
- Ralph Allan Bradley and Milton E. Terry. 1952. Rank analysis of incomplete block designs: I. the method of paired comparisons. Biometrika, 39(3/4).
- Paul F. Christiano, Jan Leike, Tom Brown, Miljan Martic, Shane Legg, and Dario Amodei. 2017. Deep reinforcement learning from human preferences. NeurIPS 30.
- Thomas Hikaru Clark, Clara Meister, Tiago Pimentel, Michael Hahn, Ryan Cotterell, Richard Futrell, and Roger Levy. 2023. A cross-linguistic pressure for Uniform Information Density in word order. TACL, 11.
- Katherine A. DeLong, Thomas P. Urbach, and Marta Kutas. 2005. Probabilistic word pre-activation during language comprehension inferred from electrical brain activity. Nature Neuroscience, 8.
- Shuwen Deng, Paul Prasse, David Reich, Tobias Scheffer, and Lena Jäger. 2023. Pre-trained language models augmented with synthetic scanpaths for natural language understanding. EMNLP 2023.
- B. Efron. 1979. Bootstrap Methods: Another Look at the Jackknife. The Annals of Statistics, 7(1).
- Susan F. Ehrlich and Keith Rayner. 1981. Contextual effects on word perception and eye movements during reading. JVLVB, 20(6).
- August Fenk and Gertraud Fenk. 1980. Konstanz im Kurzzeitgedächtnis - Konstanz im sprachlichen Informationsfluß? Zeitschrift für experimentelle und angewandte Psychologie, 27(3).
- Ira Fischler and Paul A. Bloom. 1979. Automatic and attentional processes in the effects of sentence contexts on word recognition. JVLVB, 18(1).
- Stefan L. Frank and Rens Bod. 2011. Insensitivity of the human sentence-processing system to hierarchical structure. Psychological Science, 22(6).
- Lyn Frazier and Keith Rayner. 1982. Making and correcting errors during sentence comprehension. Cognitive Psychology, 14(2).
- Leo Gao, Jonathan Tow, Baber Abbasi, Stella Biderman, et al. 2024. A framework for few-shot language model evaluation.
- Mario Giulianelli, Luca Malagutti, Juan Luis Gastaldi, Brian DuSell, Tim Vieira, and Ryan Cotterell. 2024. On the proper treatment of tokenization in psycholinguistics. arXiv:2410.02691.
- Adam Goodkind and Klinton Bicknell. 2018. Predictive power of word surprisal for reading times is a linear function of language model quality. CMCL Workshop.
- John Hale. 2001. A probabilistic Earley parser as a psycholinguistic model. NAACL.
- Karl Moritz Hermann, Tomas Kocisky, Edward Grefenstette, et al. 2015. Teaching machines to read and comprehend. NeurIPS 28.
- Arthur E. Hoerl and Robert W. Kennard. 1970. Ridge regression: Biased estimation for nonorthogonal problems. Technometrics, 12(1).
- Nora Hollenstein, Federico Pirovano, Ce Zhang, Lena Jäger, and Lisa Beinborn. 2021. Multilingual language models predict human reading behavior. NAACL: HLT.
- Nora Hollenstein, Jonathan Rotsztejn, Marius Troendle, Andreas Pedroni, Ce Zhang, and Nicolas Langer. 2018. ZuCo, a simultaneous EEG and eye-tracking resource for natural sentence reading. Scientific Data, 5.
- Nora Hollenstein, Marius Troendle, Ce Zhang, and Nicolas Langer. 2020. ZuCo 2.0: A dataset of physiological recordings during natural reading and annotation. LREC.
- Jacob Louis Hoover, Morgan Sonderegger, Steven T. Piantadosi, and Timothy J. O'Donnell. 2023. The Plausibility of Sampling as an Algorithmic Theory of Sentence Processing. Open Mind, 7.
- Lena A. Jäger, Silvia Makowski, Paul Prasse, et al. 2020. Deep Eyedentification: biometric identification using micro-movements of the eye. ECML-PKDD.
- Marcel A. Just and Patricia A. Carpenter. 1980. A theory of reading: From eye fixations to comprehension. Psychological Review, 87(4).
- Alan Kennedy, Robin Hill, and Joël Pynte. 2003. The Dundee corpus. Proceedings of the 12th European Conference on Eye Movement.
- Gina R. Kuperberg and T. Florian Jaeger. 2016. What do we mean by prediction in language comprehension? Language, Cognition and Neuroscience, 31(1).
- Tatsuki Kuribayashi, Yohei Oseki, Takumi Ito, Ryo Yoshida, Masayuki Asahara, and Kentaro Inui. 2021. Lower perplexity is not always human-like. ACL-IJCNLP.
- Marta Kutas and Steven A. Hillyard. 1984. Brain potentials during reading reflect word expectancy and semantic association. Nature, 307.
- Roger Levy. 2008. Expectation-based syntactic comprehension. Cognition, 106(3).
- Roger Levy and T. Florian Jaeger. 2006. Speakers optimize information density through syntactic reduction. NeurIPS 19.
- Xiaochen Li, Zheng-Xin Yong, and Stephen H. Bach. 2024. Preference tuning for toxicity mitigation generalizes across languages. arXiv:2406.16235.
- Dillon Lohr and Oleg V. Komogortsev. 2022. Eye know you too: Toward viable end-to-end eye movement biometrics for user authentication. IEEE TIFS, 17.
- Ilya Loshchilov and Frank Hutter. 2017. SGDR: Stochastic gradient descent with warm restarts. ICLR.
- Steven G. Luke and Kiel Christianson. 2018. The Provo corpus: A large eye-tracking corpus with predictability norms. Behavior Research Methods, 50.
- Clara Meister, Tiago Pimentel, Patrick Haller, Lena Jäger, Ryan Cotterell, and Roger Levy. 2021. Revisiting the uniform information density hypothesis. EMNLP 2021.
- George A. Miller and Kathryn Ojemann McKean. 1964. A chronometric study of some relations between sentences. QJEP, 16(4).
- Byung-Doh Oh, Christian Clark, and William Schuler. 2022. Comparison of structural parsers and neural language models as surprisal estimators. Frontiers in Artificial Intelligence, 5.
- Byung-Doh Oh and William Schuler. 2023a. Transformer-based language model surprisal predicts human reading times best with about two billion training tokens. Findings of EMNLP 2023.
- Byung-Doh Oh and William Schuler. 2023b. Why does surprisal from larger transformer-based language models provide a poorer fit to human reading times? TACL, 11.
- Byung-Doh Oh and William Schuler. 2024. Leading whitespaces of language models' subword vocabulary poses a confound for calculating word probabilities. arXiv:2406.10851.
- Andreas Opedal, Eleanor Chodroff, Ryan Cotterell, and Ethan Gotlieb Wilcox. 2024. On the role of context in reading time prediction. arXiv:2409.08160.
- Long Ouyang, Jeffrey Wu, Xu Jiang, et al. 2022. Training language models to follow instructions with human feedback. NeurIPS 35.
- Denis Paperno, Germán Kruszewski, Angeliki Lazaridou, et al. 2016. The LAMBADA dataset: Word prediction requiring a broad discourse context. ACL.
- Tiago Pimentel and Clara Meister. 2024. How to compute the probability of a word. arXiv:2406.14561.
- Tiago Pimentel, Clara Meister, Ethan G. Wilcox, Roger P. Levy, and Ryan Cotterell. 2023. On the Effect of Anticipation on Reading Times. TACL, 11.
- Alec Radford, Jeff Wu, Rewon Child, David Luan, Dario Amodei, and Ilya Sutskever. 2019. Language models are unsupervised multitask learners. OpenAI blog, 1(8).
- Rafael Rafailov, Archit Sharma, Eric Mitchell, Christopher D Manning, Stefano Ermon, and Chelsea Finn. 2023. Direct preference optimization: Your language model is secretly a reward model. NeurIPS 36.
- Keith Rayner. 1998. Eye movements in reading and information processing: 20 years of research. Psychological Bulletin, 124(3).
- John Schulman, Filip Wolski, Prafulla Dhariwal, Alec Radford, and Oleg Klimov. 2017. Proximal policy optimization algorithms. arXiv:1707.06347.
- Abigail See, Peter J. Liu, and Christopher D. Manning. 2017. Get to the point: Summarization with pointer-generator networks. ACL.
- Cory Shain, Clara Meister, Tiago Pimentel, Ryan Cotterell, and Roger Levy. 2024. Large-scale evidence for logarithmic effects of word predictability on reading time. PNAS, 121(10).
- Cory Shain and William Schuler. 2021. Continuous-time deconvolutional regression for psycholinguistic modeling. Cognition, 215.
- Nathaniel J. Smith and Roger Levy. 2013. The effect of word predictability on reading time is logarithmic. Cognition, 128(3).
- Robyn Speer. 2022. rspeer/wordfreq: v3.0.
- Julius Steuer, Marius Mosbach, and Dietrich Klakow. 2023. Large GPT-like models are bad babies: A closer look at the relationship between linguistic competence and psycholinguistic measures. BabyLM Challenge at CoNLL 27.
- Nisan Stiennon, Long Ouyang, Jeffrey Wu, et al. 2020. Learning to summarize with human feedback. NeurIPS 33.
- Mariya Toneva and Leila Wehbe. 2019. Interpreting and improving natural-language processing (in machines) with natural language-processing (in the brain). NeurIPS.
- Alex Warstadt, Alicia Parrish, Haokun Liu, Anhad Mohananey, Wei Peng, Sheng-Fu Wang, and Samuel R. Bowman. 2020. BLiMP: The benchmark of linguistic minimal pairs for English. TACL, 8.
- Ethan Wilcox, Clara Meister, Ryan Cotterell, and Tiago Pimentel. 2023a. Language model quality correlates with psychometric predictive power in multiple languages. EMNLP 2023.
- Ethan G. Wilcox, Tiago Pimentel, Clara Meister, Ryan Cotterell, and Roger P. Levy. 2023b. Testing the predictions of surprisal theory in 11 languages. TACL, 11.
- Ethan Gotlieb Wilcox, Jon Gauthier, Jennifer Hu, Peng Qian, and Roger Levy. 2020. On the predictive power of neural language models for human real-time comprehension behavior. CogSci.
- Thomas Wolf, Lysandre Debut, Victor Sanh, et al. 2020. Transformers: State-of-the-art natural language processing. EMNLP: System Demonstrations.
- Duo Yang and Nora Hollenstein. 2023. PLM-as: Pre-trained language models augmented with scanpaths for sentiment classification. Northern Lights Deep Learning Workshop.
- Daniel M. Ziegler, Nisan Stiennon, Jeffrey Wu, et al. 2020. Fine-tuning language models from human preferences. arXiv:1909.08593.

---

## 附录 A 推导

### A.1 最优系数推导

- 对 β_θ^⋆ = argmin (1/N)‖ψ − X_θβ_θ‖²（式 14）求导置零求解：X_θ^⊤X_θβ_θ^⋆ = X_θ^⊤ψ ⇒ β_θ^⋆ = (X_θ^⊤X_θ)^(−1)X_θ^⊤ψ（式 15）。理论上 (X_θ^⊤X_θ)^(−1) 未必可逆，故加正则 ρI：所得估计器即**岭回归估计器**（Hoerl & Kennard, 1970），等价于带 γ‖β_θ‖² 惩罚的最小化问题（式 16–17，ρ = Nγ）。

### A.2 高效求解

- 因 X_θ^⊤X_θ + ρI 对称正定，做 Cholesky 分解 = LL^⊤（ρ = 1e−5）；先解 Lz = X_θ^⊤ψ 再解 L^⊤β_θ^⋆ = z（式 18–21）。

## 附录 B 数据集、阅读时间与参数

### B.1 数据集

- ZuCo 用 ZuCo 1.0 的 task 1、2 与 ZuCo 2.0 的 task 1。Dundee 与 ZuCo 用 Hollenstein et al. (2021) 处理的数据（词级平均注视数与阅读时长、按句切分）；Provo 从官方仓库计算平均阅读时间。剔除重复句与少于 4 词的短句。各划分的句子/词数见表 4。

### B.2 阅读时间

- Dundee/ZuCo 取被试平均的 first pass duration；Provo 取平均 gaze duration——两定义非常相似但未必完全相同。表 5：三库阅读时间均值/标准差/零值数——Dundee 140.59/88.49/854；Provo 164.16/77.77/0（被试多故无零值）；ZuCo 92.28/52.21/176（整体均值更低）。

### B.3 微调参数（表 6）

- AdamW；Cosine Annealing With Warm Restarts（最大学习率 1.5e-5、最小 2e-7、衰减因子 0.8、周期放大 1.8）；batch size 1 + 梯度累积 2；总步数 5000（优化步 2500）；warmup 100。随机种子 42/8/64。GPU 为 RTX 3090/4090/2080 Ti；最短（GPT-2 Small，Provo→Provo）约 12 分钟、最长（GPT-2 Large，Dundee→Dundee）4 小时。

### B.4 评估

- 每 50 步在留出划分上计算惊异度估计、回归器系数与每批困惑度；用惊异度估计做 5 折交叉验证（OLS）计算 Δllh。**预测变量不做尺度变换**——为保持线性回归与式 (13) 奖励计算的一致性（批级惊异度估计阻止全局缩放）。

## 附录 C 详细结果

### C.1 Δllh 变化（表 7）

- 各模型 × 各划分的初始/最大 Δllh（10⁻² nats，含标准误）。要点：最大增幅多出现在同库训练-测试（GPT2-L ZuCo→ZuCo +81.39%）；跨库（域偏移）时增幅小且不稳（GPT2-L ZuCo→Provo 仅 +2.12%）。

### C.2 困惑度与 Δllh（图 6）

- 全部模型与划分的 log 困惑度 vs Δllh：**Δllh 的升高对应困惑度升高**——跨所有划分成立。

### C.3 BLiMP（图 7）

- 全部划分上微调均致准确率下降；λ=500 缓解但不逆转。

### C.4 叙事理解（LAMBADA，图 8）

- LAMBADA（Paperno et al., 2016）要求模型生成叙事的末词——需要更广语境理解（人给全叙事可轻易做到、只给前句则不能）。微调模型表现同样略逊于未微调基线。

### C.5 正则目标结果（表 8、图 9）

- λ=500 时最大 Δllh 与百分比增幅普遍低于无正则（表 7 vs 表 8，如 GPT2-L ZuCo→ZuCo 由 +81.39% 降为 +35.24%），但标准误一致更小（跨种子更稳定）；且 Dundee→Provo、ZuCo→Provo 的 MSE/Δllh 轨迹比无正则时更一致。

## 附录 D 其他阅读时间测量

### D.1 总阅读时长与首次注视时长（表 9、图 10–11）

- 预测总阅读时长的模型起始 Δllh 更高、预测首次注视时长的起始 Δllh 更低（相对注视时长）。平均而言总阅读时长增幅更低。总阅读时长轨迹与注视时长类似（MSE 降、Δllh 升）；首次注视时长轨迹较不一致（尤其 ZuCo 微调的模型 MSE 趋于上升）。

### D.2 随机阅读时间（图 12、表 10）

- 从均值/标准差匹配训练集的高斯分布采样"阅读时间"替代真实数据微调：MSE 上升、Δllh 下降——与真实阅读时间的效果**相反**；百分比增幅极小或为零。证明观测到的改善确来自与真实阅读时间的对齐而非随机噪声。

## 附录 E 系数（图 13）

- 无正则（λ=0）全划分系数轨迹：unigram 惊异度与截距混合，**惊异度系数上升、长度系数下降**；增幅最大（同库训练-测试）的实验中趋势最一致；域偏移实验无明显模式。
- 正则（λ=500）下：惊异度与截距系数清晰上升、unigram 惊异度系数清晰下降——轨迹更一致。

## 附录 F 文本生成（表 11）

- 500 个 CNN/DailyMail 三词前缀、生成至多 50 token 补全；剔除 |u|<3 的短补全；惊异度用独立模型 **Pythia-70m** 估计（Pimentel & Meister, 2024 代码）。指标：
  - **UID_v**：平均惊异度方差（式 22）；**UID_lv**：平均局部惊异度方差（式 24）；**n-Gram%**：唯一 n 元比率。
- 结果：λ=0 时方差与局部方差普遍升高（信息更不均匀）、唯一 unigram 比率下降（更重复）；λ=500 时趋势反转（信息更均匀，例外 GPT2-L Dundee→Dundee）。多样性与信息均匀性并非必然关联——无正则微调既降低多样性又降低均匀性。

---

## 术语速查表

| 英文术语 | 中文译法 | 备注 |
|---|---|---|
| reverse-engineering | 逆向工程 | 从心理测量数据反推内部语言模型 |
| alignment / aligned | 对齐 | LM 参数向人类数据优化 |
| psychometric data / power | 心理测量数据 / 预测力 | 眼动等认知测量 |
| surprisal | 惊异度 | 沿用 #21–26、#36 译法 |
| unigram surprisal | unigram 惊异度 | 词频基线预测器 |
| delta log-likelihood (∆llh) | Δ对数似然 | 惊异度超越基线的贡献 |
| implicit differentiation | 隐式微分 | 奖励最优系数经 θ 参数化 |
| direct preference optimization (DPO) | 直接偏好优化 | 隐式优化奖励模型的先例 |
| Bradley–Terry model | Bradley–Terry 模型 | 成对比较的经典模型 |
| reward function | 奖励函数 | 负最小 MSE |
| KL regularization | KL 正则 | 约束偏离 p_ref |
| normalized prefix probability | 归一化前缀概率 | Opedal et al. 2024 |
| gaze duration / first fixation duration / total reading time | 注视时长 / 首次注视时长 / 总阅读时间 | 与 #36 译法统一 |
| spillover | 溢出效应 | 前一单位加工延到当前 |
| affine function | 仿射函数 | 线性 + 截距 |
| uniform information density (UID) | 均匀信息密度 | 信息在话语中均匀分布偏好 |
| BLiMP | BLiMP | 最小对句法基准 |
| LAMBADA | LAMBADA | 广语境末词预测数据集 |
| Cholesky decomposition | Cholesky 分解 | 高效解正规方程 |
| cosine annealing | 余弦退火 | 学习率调度 |

---

## 与三项实验的关联

- **e1 Stroop-like**：本文证明「对齐心理数据会牺牲语言能力」（Δllh 升 ↔ 困惑度升）——对 e1 的启示是**任务专门化与通用能力存在权衡**：若用 e1 类 Stroop 数据微调模型，须警惕其一般语言能力的退化（可用困惑度/BLiMP 类指标监控）；KL 正则提供工程上的权衡旋钮。
- **e2 sequence CSI**：式 (8) 的「隐式优化线性探针/回归器」架构（模型参数 θ 经由最优系数 β_θ^⋆ 参数化）可移植到 e2——把「任务集线索切换后的行为指标」当作 ψ(u,c)，微调模型使其内部状态隐式携带任务集信息，直接检验 CSI 操纵在表征层的可实现性。
- **e3 N-back probe**：方法论上同属「以 probe/回归器读出模型内部认知相关量」的范式（与 #36 构成一对：#36 只读出、#37 进一步反哺微调）；「系数轨迹分析」（惊异度系数↑、长度系数↓随微调）提示 e3 可用同类系数演化追踪模型对 load 的敏感化过程；附录 D.2 的**随机数据对照**（置换思想）是 e3 探测设计中排除假阳性的必备控制，与 #36 的置换检验互为印证。
