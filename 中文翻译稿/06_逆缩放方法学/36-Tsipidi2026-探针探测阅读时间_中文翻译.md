# 探针探测阅读时间（Probing for Reading Times）

> **原文**：Eleftheria Tsipidi, Samuel Kiegeland, Francesco Ignazio Re, Tianyang Xu, Mario Giulianelli, Karolina Stanczak, Ryan Cotterell. *Probing for Reading Times*. Proceedings of ACL 2026 (Volume 1: Long Papers), pages 12618–12642.
> **作者机构**：ETH Zürich、Toyota Technological Institute at Chicago、University College London
> **PDF**：`paper/06_Inverse_Scaling_Methodology/36_Tsipidi_etal_2026_Probing_for_reading_times_ACL2026.pdf`（25 页）
> **代码**：https://github.com/rycolab/llm-representations-rt

---

## 摘要

- 探针（probing）研究已表明语言模型表征编码了丰富的语言信息，但它们是否也捕捉关于**人类加工的认知信号**仍不清楚。本文对语言模型表征探测**人类阅读时间**。
- 在两个眼动语料库、五种语言（英语、希腊语、希伯来语、俄语、土耳其语）上，用正则化线性回归把**每一层**的模型表征与标量预测器——**惊异度**（surprisal）、**信息值**（information value）、**logit-lens 惊异度**——作比较。
- **核心发现**：
  - **早期层表征在预测早通过指标**（first fixation、gaze duration）**上优于惊异度**——预测力集中于早期层，提示类人加工特征由低层结构/词汇表征捕捉，指向**模型深度与人类阅读时间阶段的功能对齐**；
  - **晚通过指标**（total reading time）上**标量惊异度仍占优**——尽管它是压缩得多的表征；
  - 惊异度 + 早期层表征联用有增益；
  - 总体上，最优预测器**强烈依赖于语言与眼动指标**，不存在跨所有设置通吃的单一预测器。

---

## 1 引言

- 读者视线在一个语言单位上停留多久，被认为反映了加工它所需的认知努力（Just & Carpenter, 1980; Rayner, 1998）。眼动追踪以精细时间分辨率记录注视时间。心理语言学的一个核心问题是：哪些文本特征最能预测阅读时间？特征集的预测拟合度即其**心理测量力**（psychometric power；Smith & Levy, 2013）。
- 迄今最成功的神经语言模型预测器是**惊异度**（Hale, 2001; Levy, 2008; Wilcox et al., 2023，即本清单 #21、#22、#26）。另一支**探针**文献则证明语言模型内部表征编码了大量语言信息——句法结构、形态特征、语义属性（Alain & Bengio, 2017; White et al., 2021; Immer et al., 2022; Kim et al., 2025）。但探针研究压倒性地集中于从表征预测**语言信号自身的属性**。
- 近期工作显示语言模型表征与 fMRI/EEG 神经信号对齐（Schrimpf et al., 2021; Caucheteux & King, 2022），但语言模型内部表征能在多大程度上直接预测**行为层面的阅读时间**——读者逐单位付出的细粒度加工努力——仍不清楚。
- 本文工作：用正则化线性回归，从语言模型**每一层**提取的表征直接预测单位级阅读时间，与把内部状态压缩到单一维度的标量基线（惊异度、信息值、logit-lens 惊异度）比较。图 1 展示预测任务示意：真实的人类逐单位 gaze duration 与各类预测变量的预测值——注意阅读时间及其预测在高信息量单位（如 *presided*、*conflict*）上飙升。
- 评测在两个眼动语料库上：**Provo**（Luke & Christianson, 2018）与 **MECO**（Siegelman et al., 2022），覆盖五语言；模型用 **mGPT**（Shliazhko et al., 2024，24 层）、**GPT-2**（Radford et al., 2019，12 层）与 **cosmosGPT**（Kesgin et al., 2024，土耳其语单语，12 层）。三个阅读时间指标：**first fixation duration**（首次注视时长）、**gaze duration**（注视时长）、**total reading time**（总阅读时间）。
- 主要发现：
  - 英语中早期层表征在早通过指标（FFD/GD）上优于惊异度——初始词汇通达与局部结构编码相关的特征在内部状态中的可及性超出惊异度所捕捉的；
  - 晚通过指标（TRT）上标量预测器（尤其惊异度与 logit-lens 惊异度）常与高维表征持平或更优；
  - 标量 vs 表征的相对预测力存在可观的跨语言变异（希腊/希伯来/俄/土中标量常常不弱于或强于表征）；
  - 惊异度 + 逐层表征联用常优于单用表征（但相对标量基线的增益不太一致）；
  - 总体：语言模型的心理测量力**取决于阅读时间指标、模型层与语言**，而非由单一预测器在所有设置中捕捉。

## 2 预备知识

**语言模型（按单位表述）**：

- 沿用 Kiegeland et al. (2026) 的表述：区分人类加工的抽象语言**单位**（units，阅读时间在其上建模）与语言模型输出的**符号**（symbols）。设 U 为可数单位集，串 u = u₁…u_T 为单位的有限序列；u_{<t} 表示 t 之前的全部单位。语言模型是 U* 上的概率分布 p。
- p 诱导**前缀概率**（prefix probability）−→p(u) = Σ_{u′∈U*} p(uu′)（式 1）；**条件前缀概率** −→p(ū|u) = −→p(uū)/−→p(u)（式 2）。由概率链式法则，语言模型自回归分解为 p(u) = −→p(EOS|u) · Π_t −→p(u_t|u_{<t})（式 3），EOS 为串尾符号，Ū = U ∪ {EOS}。

**神经语言模型**：

- 现代 Transformer（Vaswani et al., 2017）以 L 层堆叠参数化上述条件分布。输入层把符号映射为向量 h⁰(u) ∈ R^D；每层计算 h^ℓ(u) = f^ℓ(h^{ℓ−1}(u¹), …, h^{ℓ−1}(u^T))（式 4）。末层表征经投影得输出分布（式 5，含最终非线性变换 g、投影矩阵 W 与偏置 b）。
- 末层表征 h^L 直接用于计算下一符号分布。¹ 但中间表征 h¹, …, h^{L−1} 本身编码语言信息（Alain & Bengio, 2017; Immer et al., 2022）——本文研究它们是否也编码**预测人类阅读行为**的信息。

**注 1**：参数化 LM 通常含特殊串尾 token，可计算其表征并以其为条件做下一 token 预测。但从「LM 作为串上分布」的视角，以 EOS 为条件并不良定义。本文中 EOS 只作为串的最终单位出现，用于建模 wrap-up（收尾）效应（§3）。

## 3 心理测量数据

- 对在语境 u_{<t} 中读到的单位 u_t，观测阅读时间 r(u_t, u_{<t}) ∈ R；u_t = EOS 时对应**句末收尾成本**（wrap-up cost；Rayner et al., 2000; Meister et al., 2022），反映整合整个语句的额外加工成本。
- 眼动实验每单位产生多个测量，对应不同加工阶段：
  - **first fixation duration（FFD，首次注视时长）**：首次注视的时长；
  - **gaze duration（GD，注视时长）**：视线离开该单位前所有注视之和；
  - **total reading time（TRT，总阅读时间）**：含回视（regression）的全部注视之和。

### 3.1 既有预测器

- **惊异度理论**（Hale, 2001; Levy, 2008，即 #21/#22）：阅读时间是单位在读者内隐语言模型下负对数概率（**惊异度**）的仿射函数。人类语言模型 p_H 不可直接观测，标准做法是用训练好的 LM p 近似；其预测已获跨数据集、跨语言的经验支持（Wilcox et al., 2023，#26）。注意 p 派生惊异度的预测力取决于 p 对 p_H 的逼近质量，而这一质量可能因语言与模型而异。
- **信息值**（Information Value；Giulianelli et al., 2023, 2024b）：Shannon 惊异度是量化单位意外性的标准度量，但信息内容有其他操作化。本文纳入**下一单位信息值**：观测到的下一单位 u_t 与从模型预测分布采样的备选延续 u 之间的**期望距离**——

  v(u_t, u_{<t}) = E_{u∼−→p(·|u_{<t})}[d(u_t, u)]　（式 7）

  其中距离 d 通常操作化为给定层 ℓ 上情境表征 h^ℓ(u_{<t}u_t) 与 h^ℓ(u_{<t}u) 的**余弦距离**。这使信息值成为表征型预测器的天然比较点。

- **Logit Lens**（nostalgebraist, 2020; Kuribayashi et al., 2025）：标准惊异度由末层下一 token 分布计算；logit lens 问的是——把中间层表征**直接喂给输出头**会得到什么分布？即对早层 ℓ 的表征套用与末层相同的投影矩阵 W、偏置 b 与层归一化：q_ℓ(·|u) = softmax(Wh^ℓ(u) + b)（式 8）。² W、b 只为解码末层表征而估计，不保证该投影在早层产生有意义的分布（中间表征未必在词表空间线性可解码）；但实践中 logit lens 在许多层产生可解释的预测。第 ℓ 层的 **logit-lens 惊异度**定义为 s^LL_ℓ(u_t, u_{<t}) = −log q_ℓ(u_t|u_{<t})（式 9）。

**注 2**：即便在末层 ℓ=L，logit-lens 分布 q_L 也未必等于模型真实输出分布 −→p，因为式 (5) 含 logit lens 所没有的非线性变换 g（如层归一化）。

### 3.2 标量预测器的局限

- 三个预测器（惊异度、信息值、logit-lens 惊异度）共享一个根本局限：**都把语言模型提取的表征压缩为单一标量**。标量预测器虽是人类加工努力的有用代理，但用整个表征作预测器自然可能更有用。
- 此外：(i) 更大模型在留出文本上交叉熵更低，但对人类阅读时间的拟合往往更差（Oh & Schuler, 2023; Kuribayashi et al., 2024）；(ii) 近期细粒度建模表明，通常归因于惊异度的方差很大部分可由跳读率解释（Re et al., 2025）；(iii) 近期证据表明语言模型内部层的表征比从中导出的任何单一标量**更贴近人类行为与神经信号**（Schrimpf et al., 2021; Caucheteux & King, 2022; Kuribayashi et al., 2025）。
- 综上：**标量压缩**——无论经惊异度（把末层压缩为对数概率）、信息值（把表征距离概括为单一期望）还是 logit-lens 惊异度（把中间层经输出头投影）——都丢弃了模型内部表征中大量心理测量相关信息。

## 4 方法

- 用各类**正则化线性回归**评估语言模型表征是否为人类加工努力的有用预测器；控制标准心理语言学因素后比较表征、信息值、标准惊异度与逐层惊异度的预测力。

### 4.1 线性回归

- 遵循标准心理语言学实践用线性模型（Goodkind & Bicknell, 2018; Wilcox et al., 2020）预测阅读时间：r̂_β(u_t, u_{<t}) = x(u_t, u_{<t})^⊤β（式 10）。对 N 条串的语料按逐串平方损失（含 EOS 单位）估计 β（式 11）；普通最小二乘最小化总损失。遵循 Wilcox et al. (2023) 与 Opedal et al. (2024)，拟合前**不对阅读时间做任何变换**（如对数或 z 分数），使 r̂_β 直接以毫秒解释。³
- **正则化变体**：Ridge（L2 惩罚，式 12）；LASSO（L1 惩罚，式 13，诱导稀疏解，相当于特征选择）。
- **调参**：选择 (i) 是否正则化、(ii) LASSO 或 ridge、(iii) 惩罚权重。模型选择用固定训练–测试划分上的测试 MSE（式 14）；调参文档（Provo 5 篇、MECO 2 篇）从后续实验中排除以防泄漏。惩罚权重在 [0.001, 10] 内搜索，对每类预测器、每层、每个因变量独立调参——覆盖基线与惊异度模型，以及信息值 / logit lens / 表征预测器的每个逐层实例（mGPT 1–24 层，GPT-2 与 cosmosGPT 1–12 层）。
- **交叉验证**：每类预测器 × 阅读时间指标组合用 10 折交叉验证，在 Provo 与 MECO 各语言子集上分别运行。

## 5 实验设置

### 5.1 特征估计

**模型**：主实验 **mGPT**——基于 GPT-3 架构的多语言模型，25 语系 61 种语言训练，24 层、嵌入维 2048，使 Provo 与 MECO 均可实验。补充实验用两个单语模型：英语 **GPT-2 Small**（Provo + MECO 英语子集）与土耳其语 **cosmosGPT**（MECO 土耳其语子集），均 12 层、嵌入维 768。

**从 token 到单位**：

- 记 token 级语言模型为 p_Σ（token 字母表 Σ 上的分布），φ: U* → Σ* 把单位串映射为 token 串。假设 φ 尊重单位边界（无 token 跨两单位）⁴，即 tokenization 分解为 φ(u¹…u_T) = σ¹…σ^T。
- 遵循标准做法（Wilcox et al., 2023），**单位级惊异度 / logit-lens 惊异度 = 对应单位各 token 惊异度之和**。⁶ 不含 tuned lens（Belrose et al., 2025）——mGPT 无预训练 tuned-lens；纳入末层 logit-lens 惊异度（它可能异于标准惊异度⁷）。
- **单位级表征**：对单位 u_t 的 n_t 个 token 取层 ℓ 隐藏状态的**均值池化**（mean-pooling，式 15）。信息值的距离 d 用池化表征的余弦距离计算，期望用 Monte Carlo 近似（从 p_Σ 采样 k=50 个延续⁸）。

**注 4–8**（要点）：token 化与 token 级 LM 的形式化见 Gastaldi et al. (2025) 与 Vieira et al. (2025)；本语料库以空格分词、且 mGPT/GPT-2/cosmosGPT 的 token 字母表下每个 token 都在单个词内，该假设成立；单位级惊异度求和做法的讨论见 Giulianelli et al. (2024a)、Pimentel & Meister (2024)、Oh & Schuler (2024)、Kiegeland et al. (2026)；HF 文档指出某些模型对返回的末层状态会施加函数 g 或进一步处理，可能使惊异度异于末层 logit lens；每个延续生成至单位结束标记或 3 个 token 为止。

### 5.2 数据

- **Provo 语料库**（Luke & Christianson, 2018）：84 名英语母语者读 55 篇英语短篇（虚构与非虚构）的眼动记录。
- **MECO**（Multilingual Eye Movement Corpus；Siegelman et al., 2022）：13 种语言 L1 读者读 12 篇维基百科式文章的大规模多语眼动语料。为覆盖不同语系，选取英语、希腊语、希伯来语、俄语、土耳其语五种子集。

**数据预处理——三类标准眼动指标**：

- **FFD**：首次通过阅读中该单位上首次注视的时长；**GD**：从首次进入该单位到注视首次离开之间所有连续注视之和；**TRT**：整个试验中对单位的全部注视之和（含回视造成的再读）。
- 按既有理论（Rayner & Fischer, 1996）分**早通过**（early-pass）与**晚通过**（late-pass）指标：FFD 与 GD 是早通过指标——主要敏感于单位识别与词汇通达的初始阶段（FFD 尤其被视为正字法与语音激活的标记，Rayner, 2009）；TRT 是晚通过指标——被解释为**后词汇高水平加工**的标记，反映句法整合、语篇理解与加工困难消解所需的认知努力（Clifton et al., 2007）。

## 6 结果

（主结果基于 mGPT；GPT-2 与 cosmosGPT 见附录 C。）

### 6.1 表征的预测力

- 图 2 与表 1 比较各层与各眼动指标的预测力（Provo）：**早层表征（1–10）最高，中间层下降，末层回升**。最佳表征层与惊异度相当或更强，但惊异度有时胜出——尽管其维度低得多。**表征 + 惊异度联用优于任一单用**；增益相对表征倾向显著、相对标量不显著（附录 B）。

### 6.2 信息值与 Logit Lens

- 信息值与 logit-lens 惊异度的预测力**跨层变异性小于表征**。FFD 与 TRT 上，信息值在**早至中间层**计算时比晚层更有预测力；logit-lens 惊异度则在**最后几层**表现最佳。

### 6.3 跨语言的预测力

- MECO 五语言与 Provo 一致：早层表征最有预测力、中间层下降、末层回升。例外：希腊语 GD/TRT 与土耳其语 TRT 中**末层表征最佳**。同样地，信息值在早/中间层最佳，logit-lens 惊异度在晚层最佳。
- 俄语与土耳其语是仅有的两个「表征 + 惊异度」联用（表 2）**不是** FFD/GD 最佳预测器的语言。
- 总体：最优预测器随语言与眼动指标强烈变化。

### 6.4 阅读时间置换检验

- 为检验观测的预测表现是否反映 LM 派生预测器与阅读时间数据间的有意义关系，对因变量做**置换检验**：训练集的阅读时间跨词随机置换、验证集不置换后重拟合。跨层趋势与非置换结果有相似处，但 MSE 全面更高、预测器间的差异更小（附录 E）。

### 6.5 线性混合效应模型（LMM）

- 把式 (10) 扩展为带被试与文档**随机截距**的 LMM（MECO 数据）；高维表征先降为 25 个主成分（scree 图肘部准则，Cattell, 1966）。结果（表 9）与主分析大体一致、对置换阅读时间的显著性保留；但同一阈值（α=0.001）下显著优于基线的预测器更少——可能因 LMM 的效应估计更保守：显式建模读者与文档变异后，隔离出预测器净贡献，而较简单的模型可能把这些来源混入效应本身。

## 7 讨论

- 跨预测器（表征、信息值、logit-lens 惊异度），从不同模型层提取时预测力差异可观。
- **Logit lens 的相反趋势**：Kuribayashi et al. (2025) 报告 logit-lens 惊异度在大模型的早层、小模型的晚层更好。本文在 mGPT（1.3B）与 GPT-2（117M）上证实 logit-lens 惊异度在**晚层**达峰；但**表征呈相反模式——早层预测力更高**——说明心理测量预测力取决于**预测器的选择**而非仅模型大小。
- 该对比需谨慎解读：表征经原始向量的线性回归评估，而 logit-lens 预测器经历额外变换（层归一化、投影到词表空间），差异可能部分反映**线性解码器的可及性**而非表征内容本身。早层表征对早通过指标的优越性与「初始阅读阶段依赖早层保留的词汇与形态-句法特征」的观点一致。⁹
- **跨语言差异**：MECO 上 FFD 的表现在语言间及与 Provo 间大体一致；但 GD/TRT 跨语言不一致——尽管所有非基线预测器都派生自 mGPT。¹⁰ Kuribayashi et al. (2025) 在多语设置中也观察到混合结果，可能因英语对目标语言加工的潜在影响（Wendler et al., 2024）。用土耳其语单语模型（cosmosGPT）做的对照实验（附录 C）**未发现与 mGPT 土耳其语结果的明显差异**。定性示例（附录 D）观察到一些语内模式：希腊语更冗长、更倾向以低信息量成分开头结构性单位（偏好使用冠词，甚至用在专有名词前）；土耳其语从句动词居末。但这些模式与表征阅读时间表现的差异之间是否有关尚不清楚。
- **预测器的跨层方差**：信息值与 logit-lens 惊异度的验证 MSE 跨层变化小于表征型预测器——合理原因：前者把每层状态压缩为标量，而表征暴露高维特征，其有用性随层深变化更剧烈。
- **未来工作**：核 PCA 等非线性降维/特征选择后再探测——评估阅读时间相关信息是否存在但**线性不可及**；比较变换前后逐层表现可分离**表征内容**与**线性可解码性**。实验可扩展到其他单语/更大模型；表征与 logit-lens 惊异度跨层的分歧表现为不同预测器组合提供了有趣测试方向。

**注 9**：该模式提示 Transformer 层级与人类阅读时间阶段之间的**功能对齐**——早层对应早通过指标、晚层对应晚通过指标——令人联想到神经科学中的深度–时间对应（Caucheteux & King, 2022）。
**注 10**：Shliazhko et al. (2024) 报告 mGPT 在希腊语/土耳其语上下游表现更差；Arnett & Bergen (2025) 发现语言模型下游表现差异似乎源于数据量差距而非模型架构。

## 8 结论

- 本文重访「阅读时间由惊异度这一标量最佳预测」的假说，检验神经语言模型**内部表征**是否为人类加工努力更准的预测器。控制标准心理语言学因素后，比较了语言模型表征、信息值与逐层惊异度。
- 在两个眼动语料库、五种类型学上迥异的语言上，识别出**跨阅读时间模态的差异**：mGPT 与 GPT-2 的**早层表征在预测早通过指标（FFD、GD）上更优，而标量惊异度在晚通过指标（TRT）上仍更优**。
- 这些结果表明语言模型的部分心理测量力编码于内部表征中、超出惊异度所捕捉的内容。值得注意的是：语言模型表征的跨层变异性高于信息值与 logit-lens 惊异度；最有效预测器随语言与眼动指标而变。

## 局限性（Limitations）

- **仅眼动数据**：高保真但需检验是否推广到自定步速阅读或神经成像（EEG/fMRI）等其他模态。
- **算力限制**：评测限于至多 1.3B 参数（mGPT）。表征与惊异度的功能分歧在更大、更高维模型中是持续还是演变尚不清楚。此前工作发现小模型的惊异度常比大 LM 更拟合阅读时间（Oh & Schuler, 2023; Shain et al., 2024; Kuribayashi et al., 2024），但该缩放行为未必推广到内部表征。
- **探针的假发现风险**：表征中的随机噪声若未被妥善处理可致假发现（Méloux et al., 2025）。与随机初始化的 mGPT/GPT-2/cosmosGPT 基线对比在算力上不可行；以**置换检验**缓解（控制预测器与阅读时间的随机关联），且各实验设置下观察到随机噪声无法复现的一致趋势。
- **原始 MSE 依赖量纲**：同一眼动指标内的预测器间比较有意义，但 FFD/GD/TRT 数值量纲不同，MSE 差异的幅度不可跨指标直接比较。
- **聚合方式**：除混合效应模型（PCA 降维至 25 维）外用原始表征，未系统探索降维；多 token 单位的隐藏状态用均值池化，其他聚合（max-pool、首/末 token 池化、拼接）可能不同，留待未来工作。

## 伦理声明与致谢

- 未预见伦理问题。感谢 Alex Warstadt 的讨论，Taiga Someya 与 Andreas Opedal 提示 Kuribayashi et al. (2025)，以及匿名审稿人。Tsipidi 受 SNSF 基金 204667 资助；Stanczak 受 ETH AI Center 博后资助。披露使用生成式 AI 工具做轻度编辑改写，原文为作者自撰，所有建议修改均经仔细审阅。

---

## 参考文献（References）

- Guillaume Alain and Yoshua Bengio. 2017. Understanding intermediate layers using linear classifier probes. ICLR.
- Catherine Arnett and Benjamin Bergen. 2025. Why do language models perform worse for morphologically complex languages? Proceedings of the International Conference on Computational Linguistics.
- Nora Belrose, Igor Ostrovsky, Lev McKinney, Zach Furman, Logan Smith, Danny Halawi, Stella Biderman, and Jacob Steinhardt. 2025. Eliciting latent predictions from transformers with the tuned lens.
- Tom Brown, Benjamin Mann, Nick Ryder, Melanie Subbiah, et al. 2020. Language models are few-shot learners. NeurIPS 33.
- Raymond B. Cattell. 1966. The scree test for the number of factors. Multivariate Behavioral Research, 1(2):245–276.
- Charlotte Caucheteux and Jean-Rémi King. 2022. Brains and algorithms partially converge in natural language processing. Communications Biology, 5(1).
- Charles Clifton, Adrian Staub, and Keith Rayner. 2007. Eye movements in reading words and sentences. In Eye Movements. Elsevier.
- Anne E. Cook and Wencl Wei. 2019. What can eye movements tell us about higher level comprehension? Vision, 3(3).
- Juan Luis Gastaldi, John Terilla, Luca Malagutti, Brian DuSell, Tim Vieira, and Ryan Cotterell. 2025. The foundations of tokenization: Statistical and computational concerns. ICLR.
- Mario Giulianelli, Luca Malagutti, Juan Luis Gastaldi, Brian DuSell, Tim Vieira, and Ryan Cotterell. 2024a. On the proper treatment of tokenization in psycholinguistics. EMNLP 2024.
- Mario Giulianelli, Andreas Opedal, and Ryan Cotterell. 2024b. Generalized measures of anticipation and responsivity in online language processing. Findings of ACL: EMNLP 2024.
- Mario Giulianelli, Sarenne Wallbridge, Ryan Cotterell, and Raquel Fernández. 2026. Incremental alternative sampling as a lens into the temporal and representational resolution of linguistic prediction. Journal of Memory and Language, 148.
- Mario Giulianelli, Sarenne Wallbridge, and Raquel Fernández. 2023. Information value: Measuring utterance predictability as distance from plausible alternatives. EMNLP 2023.
- Adam Goodkind and Klinton Bicknell. 2018. Predictive power of word surprisal for reading times is a linear function of language model quality. Workshop on Cognitive Modeling and Computational Linguistics.
- John Hale. 2001. A probabilistic Earley parser as a psycholinguistic model. NAACL.
- Alexander Immer, Lucas Torroba Hennigen, Vincent Fortuin, and Ryan Cotterell. 2022. Probing as quantifying inductive bias. ACL.
- Marcel A. Just and Patricia A. Carpenter. 1980. A theory of reading: From eye fixations to comprehension. Psychological Review, 87(4).
- H. Toprak Kesgin, M. Kaan Yuce, Eren Dogan, et al. 2024. Introducing cosmosGPT: Monolingual training for Turkish language models. INISTA.
- Samuel Kiegeland, Vésteinn Snæbjarnarson, Tim Vieira, and Ryan Cotterell. 2026. On the proper treatment of units in surprisal theory. ACL.
- Junsol Kim, James Evans, and Aaron Schein. 2025. Linear representations of political perspective emerge in large language models. ICLR.
- Tatsuki Kuribayashi, Yohei Oseki, and Timothy Baldwin. 2024. Psychometric predictive power of large language models. Findings of ACL: NAACL 2024.
- Tatsuki Kuribayashi, Yohei Oseki, Souhaib Ben Taieb, Kentaro Inui, and Timothy Baldwin. 2025. Large language models are human-like internally. TACL, 13.
- Roger Levy. 2008. Expectation-based syntactic comprehension. Cognition, 106(3).
- Steven G. Luke and Kiel Christianson. 2018. The Provo corpus: A large eye-tracking corpus with predictability norms. Behavior Research Methods, 50.
- Clara Meister, Tiago Pimentel, Thomas Clark, Ryan Cotterell, and Roger Levy. 2022. Analyzing wrap-up effects through an information-theoretic lens. ACL (Vol. 2: Short Papers).
- Maxime Méloux, Silviu Maniu, François Portet, and Maxime Peyrard. 2025. Everything, everywhere, all at once: Is mechanistic interpretability identifiable? ICLR.
- nostalgebraist. 2020. Interpreting GPT: The logit lens.
- Byung-Doh Oh and William Schuler. 2023. Why does surprisal from larger transformer-based language models provide a poorer fit to human reading times? TACL, 11.
- Byung-Doh Oh and William Schuler. 2024. Leading whitespaces of language models' subword vocabulary pose a confound for calculating word probabilities. EMNLP.
- Andreas Opedal, Eleanor Chodroff, Ryan Cotterell, and Ethan Wilcox. 2024. On the role of context in reading time prediction. EMNLP.
- Tiago Pimentel and Clara Meister. 2024. How to compute the probability of a word. EMNLP.
- Alec Radford, Jeffrey Wu, Rewon Child, David Luan, Dario Amodei, and Ilya Sutskever. 2019. Language models are unsupervised multitask learners.
- Keith Rayner. 1998. Eye movements in reading and information processing: 20 years of research. Psychological Bulletin, 124(3).
- Keith Rayner. 2009. Eye movements and attention in reading, scene perception, and visual search. QJEP, 62(8).
- Keith Rayner and Martin H. Fischer. 1996. Mindless reading revisited: Eye movements during reading and scanning are different. Perception & Psychophysics, 58(5).
- Keith Rayner, Gretchen Kambe, and Susan A. Duffy. 2000. The effect of clause wrap-up on eye movements during reading. QJEP Section A, 53(4).
- Francesco Ignazio Re, Andreas Opedal, Glib Manaiev, Mario Giulianelli, and Ryan Cotterell. 2025. A spatio-temporal point process for fine-grained modeling of reading behavior. ACL (Vol. 1: Long Papers).
- Martin Schrimpf, Idan Asher Blank, Greta Tuckute, et al. 2021. The neural architecture of language: Integrative modeling converges on predictive processing. PNAS, 118(45).
- Cory Shain, Clara Meister, Tiago Pimentel, Ryan Cotterell, and Roger Levy. 2024. Large-scale evidence for logarithmic effects of word predictability on reading time. PNAS, 121(10).
- Oleh Shliazhko, Alena Fenogenova, Maria Tikhonova, et al. 2024. mGPT: Few-shot learners go multilingual. TACL, 12.
- Noam Siegelman, Sascha Schroeder, Cengiz Acartürk, et al. 2022. Expanding horizons of cross-linguistic research on reading: The Multilingual Eye-movement Corpus (MECO). Behavior Research Methods, 54(6).
- Nathaniel J. Smith and Roger Levy. 2013. The effect of word predictability on reading time is logarithmic. Cognition, 128(3).
- Ashish Vaswani, Noam Shazeer, Niki Parmar, et al. 2017. Attention is all you need. NeurIPS 30.
- Tim Vieira, Benjamin Lebrun, Mario Giulianelli, et al. 2025. From language models over tokens to language models over characters. ICML 267.
- Chris Wendler, Veniamin Veselovsky, Giovanni Monea, and Robert West. 2024. Do Llamas work in English? On the latent language of multilingual transformers. ACL.
- Jennifer C. White, Tiago Pimentel, Naomi Saphra, and Ryan Cotterell. 2021. A non-linear structural probe. NAACL: HLT.
- Ethan G. Wilcox, Tiago Pimentel, Clara Meister, Ryan Cotterell, and Roger P. Levy. 2023. Testing the predictions of surprisal theory in 11 languages. TACL, 11.
- Ethan Gotlieb Wilcox, Jon Gauthier, Jennifer Hu, Peng Qian, and Roger Levy. 2020. On the predictive power of neural language models for human real-time comprehension behavior. CogSci.

---

## 附录 A 可复现性

- **数据源**：两数据集均为 CC-By 4.0 许可。Provo 从 Open Science Framework 获取；MECO 用 Opedal et al. (2024) 提供的预处理版。
- **算力**：预测器估计（惊异度、表征、信息值、logit lens）用 RTX 2080 Ti（11GB）约 30 小时；预测建模用同一 GPU（按特征设置预留 1–8GB，mGPT 表征最耗算力）总计约两个月机时。
- **预测建模**：线性建模用 statsmodels 包实现；调参超参数见补充材料。

## 附录 B mGPT 联用设置结果

- 原文图 3 / 表 2：基线、惊异度与联用设置（表征 + 惊异度 repr+s、表征 + 信息值 repr+v、表征 + logit-lens 惊异度 repr+s^LL）在 Provo 与 MECO 各语言 × 各眼动指标 × 24 层上的 MSE。
- **表 2 概览**（每指标取跨层最优 MSE 的 ΔMSE，ΔMSE = 基线 − 目标为正即优于基线；括号为最优层号）：
  - **Provo 英语**：FFD 最优为 repr+s(ℓ=2)（−20.44）；GD 最优为 repr+s(ℓ=6)（−98.01，显著优于表征 ‡）；TRT 最优为 repr+s(ℓ=1)（−389.00）。
  - **MECO 英语**：FFD 最优 repr(ℓ=2)；GD 最优 repr+s(ℓ=5)（−199.65）；TRT 最优 repr+s(ℓ=8)（−1327.41）。
  - **MECO 希腊语**：GD/TRT 最优均在末层（ℓ=24），repr+s 与 repr 基本持平。
  - **MECO 希伯来语**：FFD 最优 repr+s^LL(ℓ=5)；GD/TRT 最优 repr(ℓ=1)/(ℓ=2)。
  - **MECO 俄语**：FFD 最优 repr+s(ℓ=24)；GD 最优 repr+s(ℓ=3)；TRT 最优 repr+s(ℓ=6)（−914.07）。
  - **MECO 土耳其语**：FFD 所有预测器均差于或近于基线（最优 repr+s 仅 4.01）；GD 最优 repr+s(ℓ=20)；TRT 最优 repr+s(ℓ=3)（−2176.55）。
  - 表注：* = 显著优于置换阅读时间模型（单侧配对 t 检验，α=0.001）；• = 显著优于基线；‡ = 联用显著优于表征模型。**联用设置无一显著优于对应标量**（如 repr+s 不显著优于惊异度）。

## 附录 C 单语模型结果

- 原文图 4/5、表 3/4：GPT-2（Provo + MECO 英语）与 cosmosGPT（MECO 土耳其语）跨 12 层的个体与联用结果。要点：
  - GPT-2 在 Provo 上与 mGPT 模式一致：早层表征占优（FFD 最佳层 3、GD 层 2、TRT 层 3）；土耳其语 cosmosGPT 与 mGPT 土耳其语结果无明显差异（回应「多语模型中英语潜在影响」的疑问）。
  - cosmosGPT 土耳其语 FFD 上所有预测器（含联用）均差于基线——与 mGPT 土耳其语 FFD 的模式一致。
  - GPT-2 联用设置与 mGPT 类似：repr+s 常优于单用表征（如 Provo TRT −474.29 vs 表征 −264.17），且 ‡ 显著性多出现。

## 附录 D 定性示例

- 原文图 6：同一段 MECO 文本（"Janus presided over the beginning and ending of conflict"）在五种语言中的逐单位 GD 及其预测（基线 / 惊异度 / repr+s 最优层）。观察：
  - 希腊语更冗长、倾向以低信息量成分（冠词，甚至在专有名词前）开启结构单位；
  - 土耳其语动词居句末；
  - 希伯来语自右向左书写阅读，图中单位按阅读顺序排列；
  - 各语言的预测线在高信息单位处随真实 GD 上升。
  - 这些语内模式与表征预测表现的跨语言差异是否相关尚不清楚。

## 附录 E 置换结果

- 原文图 7–10、表 5–8：mGPT 与单语模型在「训练时阅读时间随机置换」条件下的个体与联用结果。要点：
  - 跨层趋势与未置换时有相似之处（如表征在早层的相对优势仍隐约可见），但 MSE 全面更高、各预测器间差异更小；
  - 未置换结果中大量 * 显著性（优于置换模型）在置换后消失，证明原观测的预测力确实来自预测器与阅读时间的真实关联而非随机关联；
  - 表 5 中希腊语 GD 的 logit-lens(ℓ=23) 与表 8 中土耳其语 GD 的 repr+s(ℓ=1) 在置换下仍显著优于基线（•）——为置换检验本身的假阳性率提供了直观参照。

## 附录 F 线性混合效应模型

- 原文表 9：MECO 逐被试阅读时间上 LMM（被试与文档随机截距；表征 PCA 25 维）的 10 折 CV ΔMSE。要点：
  - 与主分析大体一致（英语 GD 最优 repr(ℓ=6)；土耳其语 GD 最优 repr(ℓ=12) 等）；显著性标记保留；
  - 同一 α=0.001 阈值下显著优于基线的预测器少于主分析——LMM 更保守（见 §6.5 讨论）；
  - 俄语表征结果跨折方差很高——可能因 25 个 PCA 分量在较小的俄语数据集上过拟合。

---

## 术语速查表

| 英文术语 | 中文译法 | 备注 |
|---|---|---|
| probing | 探针（探测） | 从表征预测外部属性的方法 |
| psychometric power | 心理测量力 | 特征集对阅读时间的预测拟合度 |
| surprisal | 惊异度 | 沿用 #21–26 译法 |
| information value | 信息值 | 与备选延续的期望表征距离 |
| logit lens | logit lens（logit 透镜） | 中间层表征直接过输出头 |
| logit-lens surprisal | logit-lens 惊异度 | 由 q_ℓ 计算的惊异度 |
| first fixation duration (FFD) | 首次注视时长 | 早通过指标 |
| gaze duration (GD) | 注视时长 | 早通过指标（首次离开前注视之和） |
| total reading time (TRT) | 总阅读时间 | 晚通过指标（含回视） |
| early-pass / late-pass measures | 早通过 / 晚通过指标 | 对应词汇通达 / 后词汇整合 |
| wrap-up (cost) | 收尾（成本） | 句末整合的额外加工成本 |
| regression | 回视 | 返回先前单位的注视 |
| prefix probability | 前缀概率 | −→p(u) = Σ p(uu′) |
| unit / symbol | 单位 / 符号 | Kiegeland et al. 2026 的区分 |
| mean-pooling | 均值池化 | 多 token 单位聚合 |
| ridge / LASSO regression | 岭回归 / LASSO 回归 | L2 / L1 正则化 |
| permutation test | 置换检验 | 对因变量随机置换做对照 |
| linear mixed-effects model (LMM) | 线性混合效应模型 | 被试/文档随机截距 |
| scree plot / elbow criterion | 碎石图 / 肘部准则 | 主成分数选择 |
| functional alignment | 功能对齐 | 模型深度 ↔ 阅读时间阶段 |

---

## 与三项实验的关联

- **e1 Stroop-like**：本文的**「早层表征优于标量、层深与阅读阶段功能对齐」**是 e1 用 attention hooks 抓逐层信号时的核心参照——冲突解决的层定位（早期层 vs 晚期层）应与行为指标（类 FFD vs 类 TRT）的选择匹配；「表征内容 vs 线性可解码性」的区分（§7 未来工作）提醒 hook 分析需区分信息存在与信息可读。
- **e2 sequence CSI**：跨语言变异（同一 mGPT 在不同语言上预测力结构不同，单语模型对照未消除差异）提示**任务/材料层面的调节变量**（如序列结构、词序）会改变模型内部预测信号的可用性——e2 的四条件块（retained/cleared/CSI/decouple）间比较时须警惕类似的语言/结构层面调节。
- **e3 N-back probe**：最直接的关联——本文把「probe」从预测语言属性扩展到预测**行为测量**（阅读时间），正是 e3 用 probe + logprob drift 检测模型内部信息维持的同类方法论；**均值池化、置换检验、LMM 随机截距（被试/文档→可类比 trial/条目随机效应）**都是 e3 探测设计可直接借用的统计工具；「早层 vs 末层信号可分离」提示 probe 应多层布点而非只取末层。
