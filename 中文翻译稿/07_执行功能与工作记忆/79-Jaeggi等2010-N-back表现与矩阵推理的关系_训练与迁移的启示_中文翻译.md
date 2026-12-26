# N-back 表现与矩阵推理的关系——对训练与迁移的启示

**The relationship between n-back performance and matrix reasoning — implications for training and transfer**

- **作者**：Susanne M. Jaeggi（密歇根大学）、Barbara Studer-Luethi（伯尔尼大学／台湾师范大学）、Martin Buschkuehl（密歇根大学）、Yi-Fen Su（台湾师范大学）、John Jonides（密歇根大学）、Walter J. Perrig（伯尔尼大学）
- **机构**：a 密歇根大学心理学系（美国密歇根州安娜堡）；b 伯尔尼大学心理学系（瑞士）；c 台湾师范大学教育心理与辅导系（中国台湾台北）
- **出处**：*Intelligence*, 2010, 38(6), 625–635
- **DOI**：10.1016/j.intell.2010.09.001
- **入库说明**：2026-12-17 手动下载归档并全文翻译（通信作者 Jaeggi 实验室——密歇根大学 Jonides Lab 官网作者自存档，11 页；扉页核验 PASS，md5 `f57ab6025a9bd5a73297a1595c40b4a3`）。属查找清单 N-back／执行功能线。本刊为 Elsevier 闭源，Unpaywall/S2/OpenAlex 均判无 OA，经作者实验室自存档获取。
- **与论文的关系**：
  - **e3（N-back probe）● 核心**：本文是「n-back 表现与 Gf 强相关（r≈.40–.53）、与工作记忆容量弱相关（r≈.21–.26）」的关键实证出处，且 single 与 dual n-back 共享 r=.72 方差；训练迁移到未训练刺激（近迁移 d≈1.2–1.5）但不迁移到 WMC——支撑把 e3 的 n-back 表现解释为**熟悉性/再认控制过程**而非「WM 容量不足」。
  - **e2（sequence CSI）◐ 支持**：文中明确检验「dual n-back 的任务切换成分（在两条刺激流间来回）是否驱动推理提升」，结果 single 与 dual 提升相当 → **切换本身不是 Gf 迁移的必要条件**；为 e2 加难方案提供对照证据（单纯增加切换结构未必增强控制/推理）。
  - **e1（Stroop-like）○ 背景**：无直接关系。
- **姊妹篇对照**：本文引用的 Jaeggi, Buschkuehl, Perrig, & Meier (2010)《The concurrent validity of the N-back task as a working memory measure》（*Memory*, 18(4), 394–412，DOI 10.1080/09658211003702171）是另一篇（闭源，库内尚无全文）；两篇同为 Jaeggi 团队 2010 年 N-back 系列，勿混。

---

## 摘要

我们此前已证明，dual n-back 任务训练能提升以矩阵推理任务测量的流体智力（Gf）。本研究通过两项实验探索这一迁移效应的潜在机制，并评估 single n-back 任务的迁移潜力。在第一项实验中，我们证明 single 与 dual n-back 任务表现与两项不同 Gf 任务表现的相关程度大致相当，而与一项评估工作记忆容量任务的相关则较小。基于这一结果，第二项实验旨在检验如下假设：single n-back 训练产生与 dual n-back 训练相同的 Gf 提升，但对工作记忆容量的迁移应更少。我们将两组学生分别用 single 或 dual n-back 干预训练四周，通过比较两组与未接受任何训练的对照组的表现，考察对工作记忆容量与 Gf 的迁移效应。结果表明，两个训练组在 Gf 上的提升均大于对照组，从而复制并拓展了我们此前的结果。

**关键词**：认知训练、流体智力、工作记忆

---

## 1 引言

流体智力（Gf）被定义为一种复杂的人类能力，它使我们能够调整思维以适应无法依赖既有知识的新认知问题或情境（如 Carpenter, Just, & Shell, 1990）。Gf 被认为对多种认知任务至关重要（Engle, Tuholski, Laughlin, & Conway, 1999; Gray & Thompson, 2004），且似乎是学习中最重要的因素之一（Deary, Strand, Smith, & Fernandes, 2007; Neisser et al., 1996; Rohde & Thompson, 2007; te Nijenhuis, van Vianen, & van der Flier, 2007）。学界相当一致地认为，Gf 变异中有相当比例是遗传的（Baltes, Staudinger, & Lindenberger, 1999; Cattell, 1963; Gray & Thompson, 2004），但也有研究表明社会阶层与年龄会调节 Gf 的遗传度（Haworth et al., 2009; Turkheimer, Haley, Waldron, D'Onofrio, & Gottesman, 2003）。尽管高遗传度原则上并不排除通过环境因素或干预改变 Gf（Jensen, 1981），但此类改变的证据一直稀少。然而，目前累积的证据显示，某些干预似乎能提高 Gf 任务的表现（Buschkuehl & Jaeggi, 2010），尽管这种变化的机制尚不清楚（Basak, Boot, Voss, & Kramer, 2008; Jaeggi, Buschkuehl, Jonides, & Perrig, 2008; Klingberg et al., 2005; Klingberg, Forssberg, & Westerberg, 2002; Rueda, Rothbart, McCandliss, Saccomanno, & Posner, 2005; Tranter & Koutstaal, 2007）。

例如，我们已表明 n-back 任务可用作训练工具，提升矩阵推理任务（常用作 Gf 的典型测量，如 Gray & Thompson, 2004; Kane & Engle, 2002; Snow, Kyllonen, & Marshalek, 1984）的表现。在我们的研究中，被试先接受 Gf 测量前测，随后接受长达四周的 dual n-back 任务每日训练（Jaeggi, Buschkuehl, Jonides, & Perrig, 2008）。dual n-back 任务包括一个在每一刺激帧中伪随机标记于电脑屏幕上的位置，被试须将其空间位置与序列中 n 帧前呈现的刺激相匹配；与空间任务同时，被试还须处理一个听觉刺激流，每一听觉帧呈现单个字母，须与 n 个项目前出现的字母匹配。空间与言语任务的 n 值相同，二者均须作出反应。实验过程中 n 的水平根据被试表现变化，以保持总体任务难度大致恒定。训练后，被试接受来自同一 Gf 测量工具的不重叠项目。结果显示，相较于未训练的对照组，dual n-back 训练带来了 Gf 提升。

这一训练方案为何成功？换言之，是什么机制驱动了这种迁移效应？我们认为关键在于：训练任务与迁移任务必须共享重叠的认知过程，迁移才能成功。因此我们认为，Gf 的提升之所以出现，是因为训练任务所投入的过程同时也中介了 Gf 任务的表现。我们提出 Halford、Cowan 与 Andrews（2007）的框架可作为理解「为何 Gf 能通过工作记忆任务提升」的有用模型。他们的主张是：工作记忆与智力共享一个由注意控制过程驱动的共同容量约束。其他作者也得出相关结论（Gray, Chabris, & Braver, 2003; Kane et al., 2004），尤其 Carpenter、Just 与 Shell（1990）提出，推导抽象关系的能力以及在工作记忆中维持大量可能目标的能力，解释了典型 Gf 测量任务中的个体差异。底层神经回路为工作记忆与 Gf 之间的共享方差提供了额外证据——二者似乎都依赖相似的神经网络，最一致地位于外侧前额叶与顶叶皮层（Gray, Chabris, & Braver, 2003; Kane & Engle, 2002）。因此，训练某一神经回路可能导致迁移到投入相似或至少重叠神经回路的其他任务，这似乎合理。事实上，近期证据表明，当训练与迁移任务投入重叠脑区时发生迁移，而投入不同区域时则不发生（Dahlin, Neely, Larsson, Bäckman, & Nyberg, 2008；另见 Persson & Reuter-Lorenz, 2008）。

但重叠的过程与神经回路可能并非迁移的唯一前提。我们认为训练任务必须以某种方式非常精心地设计以促进迁移。第一，成功的训练任务必须尽量减少特定于该任务的策略的发展，因为训练对象必须是信息处理系统的改变，而非执行某一特定任务方式的改变（cf. Ericsson & Delaney, 1998）。第二，我们认为保持持续高水平的训练要求、同时考虑个体间表现差异非常重要。这可以通过自适应训练方法实现——持续根据每个被试的实际表现调整当前训练难度。第三，我们认为训练期间必须给信息处理系统施加压力，例如同时 taxed 不止一种输入模态，或让被试同时从事两项任务（Oberauer, Lange, & Engle, 2004）。如我们在工作中所示，dual n-back 训练范式正是满足这些要求并随后产生预期迁移效应的任务（Jaeggi et al., 2007; Jaeggi, Buschkuehl, Jonides, & Perrig, 2008）。

尽管如此，虽然各种版本的 n-back 任务在研究中被广泛使用，但只有少数研究考察了 n-back 表现所涉过程（如 Hockey & Geffen, 2004; Jaeggi, Buschkuehl, Perrig, & Meier, 2010; Kane, Conway, Miura, & Colflesh, 2007）。因此，关于中介该任务表现、并进而构成 n-back 训练最终促进向 Gf 迁移之基础的过程，我们知之甚少。此外，尽管 n-back 任务通常被视为工作记忆的测量，其聚合效度仍存疑（Jaeggi, Buschkuehl, Perrig, & Meier, 2010; Jarrold & Towse, 2006; Kane, Conway, Miura, & Colflesh, 2007; Oberauer, 2005）。例如，Kane 实验室以及我们自己的工作表明，n-back 任务与更传统的工作记忆容量测量（如阅读广度或运算广度任务）并不共享大量共同方差，尽管二者都能独立预测 Gf 任务表现（Jaeggi, Buschkuehl, Perrig, & Meier, 2010; Kane, Conway, Miura, & Colflesh, 2007）。这与 n-back 训练带来 Gf 提升（Jaeggi, Buschkuehl, Jonides, & Perrig, 2008）、却不带来工作记忆容量测量提升的结果一致（Jaeggi, Buschkuehl, Jonides, & Perrig, 2008; Li et al., 2008）。因此，我们不知道 n-back 训练导致向 Gf 迁移，究竟是源于基本工作记忆过程的改善，还是存有其他更能预测此类迁移的过程。

**研究一（Study 1）**：研究一的主要目标是记录一项相关研究的结果，考察 n-back 任务与所选认知任务之间的关系，这些任务的选择旨在揭示我们此前通过 dual n-back 训练观察到的迁移效应的底层因素。基于我们自己的研究与 Kane 的工作，我们纳入了矩阵推理测量与一项工作记忆容量测量（Jaeggi, Buschkuehl, Perrig, & Meier, 2010; Kane, Conway, Miura, & Colflesh, 2007）。此外，由于我们既想考察更简单 n-back 版本的迁移潜力，也想考察 dual n-back 的迁移潜力，我们同时纳入了 single 与 dual n-back 任务版本。考察 single n-back 任务迁移潜力有四个理由：第一，dual n-back 任务相对较新，对其组成过程所知不多（Jaeggi et al., 2007; Jaeggi, Buschkuehl, Jonides, & Perrig, 2008; Jaeggi, Schmid, Buschkuehl, & Perrig, 2009; Jaeggi et al., 2003）。第二，dual n-back 任务本身复杂，不易拆解其底层过程。第三，dual n-back 任务包含一个明显的**任务切换成分**（即在必须追踪的两条刺激流之间来回切换）。这一任务切换成分可能有助于提升推理表现，因为在许多矩阵推理问题中，在不同表征之间来回切换似乎很重要。然而，任务切换过程是否是 Gf 的必要成分尚不清楚；因此，若任务切换过程对矩阵推理并不关键，那么 single n-back 任务与 Gf 的相关应当与 dual n-back 一样好。最后，dual n-back 任务对被试极具挑战性，使其应用范围主要限于健康年轻成人。我们从既往研究中得知，一个常用且成熟的 single n-back 任务会招募与 dual n-back 相似的神经网络（Jaeggi et al., 2003），且 single n-back 任务与 Gf 任务共享共同方差（如 Gray, Chabris, & Braver, 2003; Hockey & Geffen, 2004; Jaeggi, Buschkuehl, Perrig, & Meier, 2010; Kane, Conway, Miura, & Colflesh, 2007）。因此，我们考察了 single n-back 表现与 Gf 测量之间的关系，以及这种关系与 dual n-back 和 Gf 的关系有何不同。我们还考察了工作记忆容量的作用，假设工作记忆容量能预测 n-back 任务表现，但程度小于 Gf。

---

## 2 方法（研究一）

### 2.1 被试

共 104 名参与者（65 名女性），平均年龄 21.3 岁（SD = 2.2）。被试从密歇根大学学生群体中招募， participation 按每小时 14 美元付费。

### 2.2 任务与程序

#### 2.2.1 N-back 任务

**2.2.1.1 Single n-back 任务**：向参与者呈现一系列视觉刺激，每当当前刺激与序列中 n 个位置之前呈现的刺激相同时须作反应。刺激材料为 8 个随机图形（Vanderplas & Garvin, 1959），我们此前使用过（Jaeggi et al., 2003）。图形均为黄色，居中呈现于黑色背景，每个 500 ms，随后为 2500 ms 的刺激间间隔。参与者须对目标按预设键，反应窗口从刺激呈现开始至下一刺激呈现（3000 ms）；非目标无需反应。参与者按 2-back、3-back、4-back 顺序施测，每个水平连续呈现 3 个 block，共 9 个 block。每个 block 含 20+n 个刺激，其中包括 6 个目标和 14+n 个非目标。因变量为所有 n-back 水平上平均的击中率减去虚报率。

**2.2.1.2 Dual n-back 任务**：与 single n-back 任务不同，参与者须对两条独立的刺激流作出反应——一条视觉、一条听觉。视觉模态采用 8 个空间位置，听觉模态采用 8 个字母（cf. Jaeggi et al., 2007; Jaeggi, Buschkuehl, Jonides, & Perrig, 2008; Jaeggi, Schmid, Buschkuehl, & Perrig, 2009）。每当当前呈现的方块与序列中 n 个刺激前的位置相同时须按一键，每当呈现的字母与序列中 n 个刺激前出现的字母相同时须按另一键。非目标无需反应。视觉与听觉刺激的 n 值始终相同。每个试次 block 含 6 个听觉目标与 6 个视觉目标（其中 4 个仅出现于单一模态，2 个同时出现于两种模态；即目标可仅出现在一条模态流，或同时出现在两条模态流），位置随机确定。其余程序、计时、block 数量与水平均与 single n-back 任务相似。因变量为跨两种模态与所有 n-back 水平平均的击中率减去虚报率。

#### 2.2.2 工作记忆任务

我们采用运算广度任务（OSPAN）的自动化版本作为 WMC 的复杂测量（Kane et al., 2004; Unsworth, Heitz, Schrock, & Engle, 2005）。该任务要求参与者在完成一项分心加工任务的同时，按正确顺序回忆刺激序列（cf. Conway et al., 2005）。每种集合大小（即待回忆刺激数）呈现三组刺激，集合大小从 3 到 7。得分（即所有完美回忆集合之和）作为代表复杂工作记忆广度的因变量（Unsworth, Heitz, Schrock, & Engle, 2005）。

#### 2.2.3 流体智力任务

我们用两项不同的矩阵推理任务评估 Gf：Bochumer 矩阵测验（BOMAT；A 或 B 版本；29 个项目；Hossiep, Turck, & Hasella, 1999），以及 Raven 高级渐进矩阵（APM；偶数或奇数项目；18 个项目；Raven, 1990），二者均作平衡处理。两项测验均有时限，这是许多研究者采用的程序（如 Jaeggi, Buschkuehl, Jonides, & Perrig, 2008; Kane, Conway, Miura, & Colflesh, 2007; Kane et al., 2004; Salthouse, 1993; Salthouse, Atkinson, & Berish, 2003; Unsworth & Engle, 2005; Unsworth, Heitz, Schrock, & Engle, 2005）。选择限时版本有两点理由：第一，在我们实验室中以标准时限或无时限施测 APM，通常会使相当数量参与者出现天花板表现；BOMAT 的天花板问题较小，但尤其对 BOMAT 而言标准测试时间相当长；因此第二个理由是尽量缩短总测试时间。不过应当指出，限时版 APM 得分能很好预测无时限版得分（Frearson & Eysenck, 1986; Hamel & Schmittmann, 2006; Heron & Chown, 1967; Salthouse, 1993; Unsworth & Engle, 2005）。

经过若干练习试次（BOMAT 10 个项目，APM 来自第一组的 2 个项目）后，参与者有 10 分钟完成 BOMAT、10 分钟完成 APM（第二组）。时限内提供的正确解答数作为因变量。

#### 2.2.4 分析

所有数据分析使用 SPSS（Release 15）。检查数据是否满足多元线性回归所需假设：我们核验了单变量与多变量正态性、多重共线性、异方差性、误差独立性及误差正态分布，发现均在适当范围内。我们计算了若干多元线性回归模型，以确定哪些变量最适合预测 n-back 表现，以及哪些变量对 BOMAT 与 APM 表现最具预测力。我们采用直接法，先将所有变量纳入模型，再逐一移除不显著的预测变量，直至仅剩显著预测变量。对显著预测变量，我们运行前向逐步分析以确定各预测变量的个体贡献。

---

## 3 结果（研究一）

所有测量的均值、标准差与信度估计见**表 1**；回归分析所用变量间的 Pearson 相关见**表 2**。

总体上，我们的数据揭示了 single 与 dual n-back 任务之间的强关系，相关 r = .72，表明两版本共享相当数量的共同方差（见表 2）。此外，两项 n-back 任务与矩阵任务的相关强于 n-back 与工作记忆任务的相关，尽管差异仅在 single n-back 任务上达到统计显著（single n-back：BOMAT vs OSPAN：Steiger's Z = 2.92，p < .01；APM vs OSPAN：Z = 2.04，p < .05；dual n-back：BOMAT vs OSPAN：Z = 1.20，p = ns.；APM vs OSPAN：Z = 1.12，p = ns.）。

为预测 single n-back 任务表现，我们首先在回归模型中纳入全部 3 个预测变量（OSPAN、APM、BOMAT）。模型见表 3，显示 single n-back 表现最佳预测因子为 BOMAT。前向逐步分析结果见表 4，显示 APM 与 BOMAT（而非工作记忆测量）均显著预测 n-back 表现。

如表 5 所示，我们纳入相同预测变量，但以 dual n-back 表现为结果变量。与 single n-back 表现类似，dual n-back 表现的最佳预测因子同样是 BOMAT。但这一次，三个预测变量均对模型方差有显著贡献。前向逐步分析结果见表 6。

表 7 与表 8 显示了我们以两项矩阵任务表现为结果变量的回归分析结果。

### 表 1 各任务的均值、标准差、范围与信度估计（Cronbach's α）

| 任务 | 均值 | SD | 范围 | 信度 |
|---|---|---|---|---|
| **n-back** | | | | |
| Single n-back（2–4back 平均） | 0.45 | 0.19 | −0.01–0.89 | 0.79 |
| Dual n-back（2–4back 平均） | 0.45 | 0.16 | 0.07–0.82 | 0.91 |
| **工作记忆** | | | | |
| OSPAN | 55.58 | 13.92 | 20–75 | 0.73 |
| **流体智力** | | | | |
| Raven's APM | 10.88 | 2.87 | 4–18 | 0.74 |
| BOMAT | 7.44 | 2.42 | 2–12 | 0.58 |

注：N = 104。

### 表 2 回归模型所用测量的 Pearson 相关系数

|  | Single n-back | Dual n-back | OSPAN | APM |
|---|---|---|---|---|
| Dual n-back | 0.72** | | | |
| OSPAN | 0.21* | 0.26** | | |
| Raven's APM | 0.44** | 0.41** | 0.24* | |
| BOMAT | 0.53** | 0.40** | 0.05 | 0.42** |

注：N = 104；** p < .01；* p < .05。

### 表 3 以 single n-back 任务为结果变量的直接多元回归模型

|  | B | SE B | β |
|---|---|---|---|
| **模型 1（R² = .35）** | | | |
| 常数 | −0.05 | 0.08 | |
| OSPAN | 0.00 | 0.00 | 0.14 |
| Raven's APM | 0.01 | 0.01 | 0.23* |
| BOMAT | 0.03 | 0.01 | 0.42** |
| **模型 2（R² = .33）** | | | |
| 常数 | 0.03 | 0.06 | |
| Raven's APM | 0.02 | 0.01 | 0.26* |
| BOMAT | 0.03 | 0.01 | 0.41** |

注：** p < .01；* p < .05。

### 表 4 以 single n-back 任务为结果变量的逐步前向分析

（相关正文结果：APM 与 BOMAT 均显著，工作记忆测量不显著；逐步分析中各预测变量的个体贡献见原文表 4。）

### 表 5 以 dual n-back 任务为结果变量的直接多元回归模型

（正文结果：与 single n-back 类似，BOMAT 为最佳预测因子；但与 single 不同，三个预测变量均显著贡献。）

### 表 6 以 dual n-back 任务为结果变量的逐步前向分析

|  | B | SE B | β |
|---|---|---|---|
| **步骤 1** | | | |
| 常数 | 0.20 | 0.06 | |
| Raven's APM | 0.02 | 0.01 | 0.41*** |
| **步骤 2** | | | |
| 常数 | 0.13 | 0.06 | |
| Raven's APM | 0.02 | 0.01 | 0.29** |
| BOMAT | 0.02 | 0.01 | 0.28** |
| **步骤 3** | | | |
| 常数 | 0.03 | 0.07 | |
| Raven's APM | 0.01 | 0.01 | 0.24* |
| BOMAT | 0.02 | 0.01 | 0.29** |
| OSPAN | 0.00 | 0.00 | 0.18* |

注：步骤 1 R² = .16；步骤 2 ΔR² = .06；步骤 3 ΔR² = .03（p's < .01）；*** p < .001；** p < .01；* p < .05。

### 表 7 以 Raven's APM 为结果变量的直接多元回归模型

|  | B | SE B | β |
|---|---|---|---|
| **模型 1（R² = .23）** | | | |
| 常数 | 6.05 | 1.14 | |
| Single n-back | 4.56 | 1.96 | 0.29* |
| OSPAN | 0.03 | 0.02 | 0.13 |
| Dual n-back | 2.79 | 2.24 | 0.16 |
| **模型 2（R² = .21）** | | | |
| 常数 | 6.33 | 1.12 | |
| Single n-back | 6.28 | 1.40 | 0.41* |
| OSPAN | 0.03 | 0.02 | 0.15 |
| **模型 3（R² = .19）** | | | |
| 常数 | 7.83 | 0.67 | |
| Single n-back | 6.78 | 1.38 | 0.44*** |

注：*** p < .001；* p < .05。

### 表 8 以 BOMAT 为结果变量的直接多元回归模型

|  | B | SE B | β |
|---|---|---|---|
| **模型 1（R² = .28）** | | | |
| 常数 | 4.82 | 0.93 | |
| Single n-back | 6.50 | 1.59 | 0.50*** |
| OSPAN | −0.01 | 0.02 | −0.07 |
| Dual n-back | 0.87 | 1.82 | 0.06 |
| **模型 2（R² = .28）** | | | |
| 常数 | 4.91 | 0.90 | |
| Single n-back | 7.04 | 1.13 | 0.54*** |
| OSPAN | −0.01 | 0.02 | −0.07 |
| **模型 3（R² = .28）** | | | |
| 常数 | 4.35 | 0.54 | |
| Single n-back | 6.86 | 1.10 | 0.52*** |

注：*** p < .001。

---

## 4 讨论（研究一）

研究一结果表明，single 与 dual n-back 任务表现均与两项 Gf 测量强相关，而 single n-back 与工作记忆容量测量的相关要小得多。这些相关为如下假设提供了初步支持：驱动我们训练范式迁移效应的共同过程，更多见于 n-back 与推理之间，而非 n-back 与经典 WM 容量测量之间。（研究一的完整讨论并入第 7 节总讨论。）

---

## 研究二（Study 2）引言

研究二的目标是考察 single n-back 干预是否可作为我们此前用来证明向 Gf 测验迁移效应的复杂 dual n-back 任务的有效替代。我们对 single n-back 任务有效性的假设，基于我们早先的发现——dual 与 single n-back 任务招募相似神经网络（Jaeggi et al., 2003）——以及 single n-back 表现与 Gf 的相关程度与 dual n-back 相当这一事实（实验一；Jaeggi, Buschkuehl, Perrig, & Meier, 2010）。

我们预测：由于研究一中相关较小，工作记忆容量的迁移效应应小于 Gf 的迁移效应。我们让 46 名本科生在一个月内接受 single 或 dual n-back 训练，评估其在受训任务、使用不同刺激材料的任务变体、一项工作记忆测量，以及研究一所用两项矩阵任务上的表现。为控制重测效应，训练组的表现与对照组（N = 43）比较——对照组在前测与后测完成相同迁移任务，但在两次测试之间不接受训练。

---

## 5 方法（研究二）

### 5.1 参与者

99 名来自中国台湾台北台湾师范大学的本科生（平均年龄 19.4 岁；SD = 1.5；76 名女性）自愿参加。52 名（41 名女性）被分配到对照组，47 名（35 名女性）被分配到实验组。参与者以课程学分作为回报；此外，训练组在研究完成后获得新台币 600 元（约 20 美元）及训练软件。

前测后，实验组参与者被分配到 single 或 dual n-back 训练干预。两组使用软件「Match」（Van Casteren & Davis, 2007）依据以下标准匹配：年龄、性别、n-back 基线任务（single 与 dual）前测表现，以及其中一项矩阵任务（BOMAT）前测表现。dual 任务训练组有 1 名参与者在若干训练场次后退出，其数据被剔除。最终 single n-back 训练组 21 人（平均年龄 19.0 岁，SD = 1.5；17 名女性），dual n-back 组 25 人（平均年龄 19.1 岁，SD = 1.2；18 名女性）。由于无接触对照组也有退出，该组最终 n = 43（平均年龄 19.4，SD = 1.0；34 名女性）。

### 5.2 训练与迁移任务

#### 5.2.1 训练

我们使用两种 n-back 干预：此前使用的自适应 dual n-back 任务（Jaeggi, Buschkuehl, Jonides, & Perrig, 2008），以及仅使用视空材料的自适应 single n-back 任务（Jaeggi, Schmid, Buschkuehl, & Perrig, 2009）。

**5.2.1.1 Dual n-back 任务**：自适应 dual n-back 任务使用与研究一相同的视觉刺激；听觉刺激则改用 8 个汉语拼音音节，而非拉丁字母。为使任务匹配每个参与者的能力，通过改变 n 水平调整难度（Jonides et al., 1997）：每个 block 后分析参与者个体表现，下一 block 相应调整 n 水平——若每个模态错误少于 3 次，n 增加 1；若多于 5 次错误，n 减少 1；其余情况 n 不变。一次训练包含 15 个 block，每 block 20+n 试次，每日训练时间约 17–20 分钟。每个 block 后向参与者提供表现反馈（每模态正确率）。此外，每次训练结束时提供反馈，包括已完成每次训练的表现分数，以及一条代表参考组分数的曲线——参考组由本实验室此前其他实验中完成可比训练的全体参与者构成。

**5.2.1.2 Single n-back 任务**：作为第二种干预，我们采用自适应 single 任务版 n-back，仅要求处理视空模态。其余一切（即训练时长、基于被试表现的 n-back 水平自适应性、反馈）与上述 dual n-back 干预相同。

#### 5.2.2 迁移任务

**5.2.2.1 N-back**：为评估基线 n-back 表现，我们使用研究一中相同的随机图形 single n-back 任务（n-back 水平 2、3、4）。由于两个训练组均未用此类刺激训练过，我们用此任务评估近迁移。

**5.2.2.2 工作记忆广度**：使用研究一中的自动化 OSPAN。

**5.2.2.3 矩阵推理**：与研究一相同，我们施测两项标准矩阵推理任务以测量 Gf：Bochumer 矩阵测验简版（BOMAT；Hossiep, Turck, & Hasella, 1999）与 Raven 高级渐进矩阵（APM；Raven, 1990）。采用平行版本（BOMAT 的 A 与 B 版各 29 项，APM 的奇偶项各 18 项），以防止参与者在前测与后测得到相同项目（te Nijenhuis, van Vianen, & van der Flier, 2007）。版本顺序作平衡处理。我们的测试时间比研究一略充裕，因此在若干练习试次（BOMAT 10 项，APM 3 项即第一组）后，参与者有 16 分钟完成 BOMAT、11 分钟完成 APM。因变量为时限内正确解答的问题数。

#### 5.2.3 程序

为评估认知表现变化，所有参与者在相同间隔接受前测与后测（训练开始前 3 天、训练完成后 3 天；无接触对照组间隔 5 周），使用上述测验。参与者以 30–40 人小组施测，并分为每组 15–20 名学生两组：一组（含三个干预组参与者）先完成 n-back 与 OSPAN，再完成矩阵推理任务（APM、BOMAT）；第二组先做矩阵任务，后完成 n-back 与 OSPAN。

前测后，两个训练组参与者每日训练，每周 5 次（周末除外），持续 4 周。参与者在大学计算机实验室以 10–15 人的小组训练。

---

## 6 结果（研究二）

各干预组与测试 session 的描述性数据见**表 9**。注意，任何标准测量在前测均无显著组间差异。

### 6.1 训练数据

我们首先考察具体训练效应，检验训练组之间是否存在差异训练效应。如**图 1** 所示，两个训练组在四周训练中均提升了表现，但 single 任务组在更高 n-back 水平上训练，反映了 single 任务相较 dual 任务的较低复杂度。

### 6.2 近迁移效应

为评估近迁移效应，我们对近迁移测量（即未训练的 single n-back 任务）进行重复测量方差分析：session（前 vs 后）为被试内因素，干预（dual n-back、single n-back、对照）为被试间因素。出于后勤原因，并非所有参与者都能完成该任务，最终样本量见表 9。表现（Pr）计算为 2-back、3-back、4-back 正确率的合成分数。结果显示 session × 干预交互高度显著（F(2,82) = 15.74；p < .001，ηp² = .28）¹。成对比较显示，dual n-back 训练组增益最大（t(24) = 8.42；p < .001；d = 1.54），其次是 single n-back 训练组（t(18) = 4.61；p < .001；d = 1.23），但两个训练组之间的增益没有差异（d = .34）。训练组的提升大于无接触对照组（d > 1），后者在该任务上无显著表现提升（t(40) = 1.72；p = .09；d = .19）。

### 6.3 运算广度任务

session × 干预交互不显著（F(2,82) = 2.11；p = ns.，ηp² = .05）。注意三组在前测与后测之间均无显著表现差异（所有 t < 2）。

### 6.4 矩阵推理任务

为评估向矩阵推理的迁移效应，我们对每项矩阵任务（BOMAT 与 APM；见图 2）分别进行重复测量方差分析：session（前 vs 后）为被试内因素，干预（dual n-back、single n-back、对照）为被试间因素。结果显示每项任务均有显著的干预 × session 交互（BOMAT：F(2,85) = 3.45；p < .05，ηp² = .08；APM：F(2,85) = 5.03；p < .01，ηp² = .11）²。成对比较显示，两个训练组在两项任务上均显著提升（dual n-back 训练组：BOMAT：t(24) = 2.38；p < .05；d = 0.49；APM：t(24) = 4.58；p < .001；d = .98；single n-back 训练组：BOMAT：t(20) = 5.04；p < .001；d = 0.70；APM：t(20) = 3.13；p < .01；d = 0.65），且两组在两项任务上的增益均无差异（d < .32）。相比之下，对照组仅在 BOMAT 上显示出边缘显著的重测效应，APM 上没有（BOMAT：t(42) = 2.08；p < .05；d = 0.26；APM：t(42) = 0.61；p = ns.；d = 0.10）。

¹ 尽管前测无显著组间差异，我们仍对每项迁移测量运行了控制前测表现的额外协方差分析，结果类似。
² 任务顺序（前测 A/奇项、后测 B/偶项，或相反）作为协变量纳入方差分析。

### 图 1 具体训练效应

各训练组分别显示的受训任务表现提升。每一 session 呈现参与者达到的平均 n-back 水平。误差棒为均值的标准误。

### 图 2 向矩阵推理的迁移效应

每一 session 各组、各 Gf 测验的平均解题数。注意前测无显著组间差异。

### 表 9 各迁移测量按组的描述性数据

| 组／测量 | N | 前测 M | 前测 SD | 前测 Min | 前测 Max | 后测 M | 后测 SD | 后测 Min | 后测 Max | 效应量 (Cohen's d) |
|---|---|---|---|---|---|---|---|---|---|---|
| **Single n-back 训练组** | | | | | | | | | | |
| Single n-back | 20 | .42 | .15 | .18 | .68 | .64 | .18 | .19 | .91 | 1.33 |
| Operation span | 21 | 57.60 | 12.83 | 13 | 75 | 55.14 | 13.91 | 7 | 75 | −0.18 |
| Raven's APM | 21 | 11.33 | 2.28 | 7 | 14 | 12.81 | 2.27 | 9 | 18 | 0.65 |
| BOMAT | 21 | 11.48 | 3.11 | 6 | 16 | 13.67 | 3.17 | 8 | 20 | 0.70 |
| **Dual n-back 训练组** | | | | | | | | | | |
| Single n-back | 25 | .37 | .17 | .00 | .72 | .64 | .18 | .30 | 1.00 | 1.54 |
| Operation span | 25 | 57.79 | 14.46 | 14 | 75 | 56.92 | 9.50 | 37 | 71 | −0.07 |
| Raven's APM | 25 | 11.32 | 1.93 | 8 | 15 | 13.36 | 2.22 | 9 | 18 | 0.98 |
| BOMAT | 25 | 10.88 | 2.60 | 5 | 17 | 12.28 | 3.09 | 8 | 19 | 0.49 |
| **无接触对照组** | | | | | | | | | | |
| Single n-back | 41 | .33 | .17 | −.10 | .63 | .37 | .22 | −.12 | .76 | 0.20 |
| Operation span | 40 | 52.73 | 11.93 | 21 | 75 | 55.50 | 12.36 | 29 | 75 | 0.23 |
| Raven's APM | 43 | 11.58 | 2.60 | 2 | 17 | 11.81 | 2.27 | 6 | 17 | 0.09 |
| BOMAT | 43 | 10.79 | 2.50 | 6 | 16 | 11.44 | 2.58 | 8 | 19 | 0.26 |

---

## 7 讨论（研究二）

研究二的目标是考察 single n-back 干预是否可作为我们此前用来证明向 Gf 测验迁移效应的复杂 dual n-back 任务的有用替代。我们对 single n-back 任务有效性的假设，基于早先发现——dual 与 single n-back 任务招募相似神经网络（Jaeggi et al., 2003）——以及 single n-back 表现与 Gf 的相关与 dual n-back 相当（实验一；Jaeggi, Buschkuehl, Perrig, & Meier, 2010）。

关于近迁移结果，尽管两个干预组都未用这些刺激训练过，它们在随机图形变体的基线 single n-back 任务上提升几乎相当。相反，对照组表现提升可忽略。因此，两个干预组都能将 n-back 训练表现泛化到不熟悉的刺激材料与呈现格式，为干预作用于 n-back 表现所涉某些一般底层过程、而非仅仅建立高度任务与材料特异技能提供了证据。

如预测所示，我们发现 single n-back 任务组没有向工作记忆容量测量的迁移。dual n-back 任务组也未发现迁移，尽管研究一显示 dual n-back 表现部分由工作记忆容量预测。不过我们指出，OSPAN 与 dual 任务表现的相关远小于该任务与两项矩阵任务的相关。

这一发现或许令人惊讶，因为 OSPAN 与 n-back 任务都被视为 WM 任务。然而既往研究表明，这些任务并不共享可观的共同方差，尽管二者似乎都能预测 Gf 任务方差（如 Jaeggi, Buschkuehl, Perrig, & Meier, 2010; Kane, Conway, Miura, & Colflesh, 2007）。两项 WM 任务之间缺乏相关，最可能源于二者涉及不同过程：驱动 n-back 任务表现的主要过程是**基于熟悉性与再认的辨别过程**（Oberauer, 2005; Smith & Jonides, 1998），而复杂 WM 广度任务（如 OSPAN）需要**主动回忆过程**而非再认。这一模式也与我们此前关于复杂广度无效应的发现一致（Jaeggi et al., 2008）。事实上，Li 等（2008）甚至报告 single n-back 训练后在一项相关复杂广度测量（旋转广度）上出现显著表现下降。因此，尽管本研究中任一组的前后测表现均无显著差异，但可以推测 n-back 训练某种程度上干扰了复杂广度任务表现——因为参与在后测中可能更多依赖再认而非回忆过程，这可能阻止任何表现增益。不过，既然两项 WM 任务似乎都通过其与 Gf 测量的关系而相关联，人们或许认为也可训练复杂广度任务以获得向 Gf 的迁移。然而 Chein 与 Morrison（2010）训练被试完成复杂广度任务，却未发现向矩阵推理的任何迁移。

但最有趣的是，我们的结果显示训练后两项矩阵推理任务均出现迁移效应。这复制了我们此前的结果（Jaeggi, Buschkuehl, Jonides, & Perrig, 2008），但也通过以下两点拓展了发现：a）迁移效应存在于不止一项 Gf 任务中；b）通过 single n-back 训练同样获得。

尽管 APM 与 BOMAT 等矩阵任务被视为测量 Gf 的典型任务（APM 代表 Gf 负荷最高的任务，如 Gray & Thompson, 2004; Kane & Engle, 2002; Snow, Kyllonen, & Marshalek, 1984），它们只是 Gf 的近似。因此我们承认，为捕捉 Gf 的完整范围，应使用更详尽的测验组。也就是说，当前数据不允许我们确定本研究中矩阵推理的提升是否代表 Gf 的真正提升，还是因为训练的某些方面使参与者能更好应对矩阵任务本身的特定内容。一个相关问题是：我们用限时版矩阵任务捕捉到的是否是 Gf，抑或我们「只是」提升了某些任务特异能力。在这些测验的限时版本中，多数被试未做到测验末尾，BOMAT 尤其如此。Moody（2009）认为，将测验限制在前面项目会遗漏 Gf 负荷更高的项目。这一问题此前已被其他研究者处理——他们考察 APM 不同部分是否存在差异年龄效应或工作记忆投入（Salthouse, 1993; Unsworth & Engle, 2005）。这些研究发现，至少在该任务前三个四分位中，APM 各项目之间无差异过程证据；因此 APM 中某一项目子集测量不同于 Gf 的东西似乎不太可能。在我们自己的数据中，迁移效应实际上在 APM 后半部分更为明显，反映为显著的三阶交互（session × APM 部分 × 干预；F(2,86) = 5.31；p < .01；ηp² = .11）。在 BOMAT 中，我们未观察到早/晚项目的差异迁移效应（F(2,86) = .64；p = ns.；ηp² = .02）。因此，若矩阵任务各部分确实存在 Gf 负荷差异，本数据提示迁移效应在声称 Gf 负荷较高与较低的部分大致等同。

由于我们将干预限定在 n-back 任务各版本，人们可能想知道是否任何种类的认知训练都能提升矩阵推理。当然，这仍是经验问题，但认知训练后迁移报告的稀少本身提示，本研究的迁移效应并不代表无论何种训练任务都发生的一般迁移效应（如 Barnett & Ceci, 2002; Salomon & Perkins, 1989; Verhaeghen, Marcoen, & Goossens, 1992; Zelinski, 2009）。

研究二的一个局限是我们使用了无接触对照组。有人可能认为训练组仅仅因为获得更多实验者关注而更有动机，因而表现出更多迁移（霍桑效应）。然而，如果迁移仅由动机因素驱动，训练组应在所有迁移测量上都优于对照组。因此，训练组在工作记忆容量上缺乏提升，可被视作反对单纯动机或唤醒之非特异效应的一个论据。尽管如此，未来研究应通过精心选择适当的主动对照组来复制本研究效应，以排除任何安慰剂或霍桑效应（Buschkuehl & Jaeggi, 2010; Shipstead, Redick, & Engle, 2010）。

### 7.1 总讨论

在两项研究中，我们旨在探索 n-back 任务与 WMC、Gf 等能力测量之间的关系，并评估 single n-back 任务向这些结果测量的迁移潜力。在第一项研究中，我们证明 dual 与 single n-back 任务表现与两项不同 Gf 测验的相关同样好，而这些 n-back 任务与评估工作记忆容量任务的相关则小得多。基于这一结果，我们进而检验如下假设：single n-back 训练可能产生与 dual n-back 训练相同的 Gf 提升，且向工作记忆容量测量的迁移应更少。因此，在研究二中，我们通过让参与者接受 single 或 dual n-back 训练，考察对工作记忆容量与 Gf 的迁移效应。与假设一致，我们的结果显示：尽管在工作记忆容量测量上没有迁移，两个训练组在 Gf 上的提升均大于无接触对照组。这一模式复制了我们此前的结果（Jaeggi, Buschkuehl, Jonides, & Perrig, 2008），但也超越它们——证明在两项不同矩阵推理任务上存在迁移，且 single n-back 训练似乎与 dual n-back 训练同样有效。

由于训练与迁移仍有许多未知因素（Willis & Schaie, 2009），本研究的一个目标是阐明驱动我们此前发现的迁移效应的底层机制。我们概述了若干我们认为对训练获得迁移很重要的特征。首先，我们提出训练与迁移任务应投入重叠过程。我们关于向矩阵推理（而非 OSPAN）迁移的差异结果支持了这一假设，因为研究一数据以及更早研究显示 n-back 与工作记忆容量测量不共享多少共同方差（Jaeggi, Buschkuehl, Perrig, & Meier, 2010; Kane, Conway, Miura, & Colflesh, 2007）。相反，n-back 表现与矩阵推理共享大量共同方差；因此，n-back 训练产生了迁移。我们还提出，重要的是参与者只学习极少的任务特异策略，以防止特定技能习得。我们认为，除向矩阵推理的迁移外，近迁移测量的提升提供了额外证据，表明参与者训练的是任务底层过程，而非依赖材料特异策略。此外，我们提出，通过使用非常复杂的训练范式（本例中为 dual n-back 任务）来最大化信息处理系统的压力很重要。然而两项研究的结果都表明，这对获得迁移并非必要：研究一显示 single n-back 任务与矩阵推理的相关同样好，研究二显示 single n-back 训练同样向我们的 Gf 任务产生迁移。因此，使用 dual 任务训练似乎并非获得向矩阵推理迁移的必要条件。

当然，还有许多研究问题有待解决。例如，我们仍不知道是否有必要根据参与者提升中的表现水平变化来定制训练任务难度。我们认为自适应性可能是迁移的关键因素，因为它确保参与者的执行控制系统受到充分负荷，以防止自动化加工。此外，我们不知道迁移效应有多普遍、是否延伸到日常生活或学业/职业成就测量、效应持续多久、哪些执行成分是关键训练对象，以及是否存在调节训练与迁移的个体差异。这些及其他问题有待进一步研究。尽管如此，当前工作在检验我们最初研究提出的关键问题之一上取得了进展：**无需依赖 dual 任务即可实现矩阵推理提升**。因此，我们的发现对训练研究传达了一条重要信息：由于 dual n-back 任务投入的过程相当复杂，除年轻成人外，它并非适合许多参与者群体的理想任务。本研究结果为「提升 Gf 无需用此复杂任务训练」提供了经验支持，从而为我们的训练方法开辟了更广应用范围——single n-back 任务可用于儿童或老年人等会觉得 dual n-back 过于复杂、负担过重的参与者。此外，它使训练与迁移过程的研究更易进行，因为 single n-back 任务所投入的过程比 dual n-back 任务的过程更易理解。

---

## 参考文献

Baltes, P. B., Staudinger, U. M., & Lindenberger, U. (1999). Lifespan psychology: theory and application to intellectual functioning. *Annual Review of Psychology, 50*, 471–507.

Barnett, S. M., & Ceci, S. J. (2002). When and where do we apply what we learn? A taxonomy for far transfer. *Psychological Bulletin, 128*(4), 612–637.

Basak, C., Boot, W. R., Voss, M. W., & Kramer, A. F. (2008). Can training in a real-time strategy video game attenuate cognitive decline in older adults? *Psychology and Aging, 23*(4), 765–777.

Buschkuehl, M., & Jaeggi, S. M. (2010). Improving intelligence: a literature review. *Swiss Medical Weekly, 140*(19–20), 266–272.

Carpenter, P. A., Just, M. A., & Shell, P. (1990). What one intelligence test measures: a theoretical account of the processing in the Raven Progressive Matrices Test. *Psychological Review, 97*(3), 404–431.

Cattell, R. B. (1963). Theory of fluid and crystallized intelligence: a critical experiment. *Journal of Educational Psychology, 54*(1), 1–22.

Chein, J. M., & Morrison, A. B. (2010). Expanding the mind's workspace: training and transfer effects with a complex working memory span task. *Psychonomic Bulletin & Review, 17*(2), 193–199.

Conway, A. R. A., Kane, M. J., Bunting, M. F., Hambrick, D. Z., Wilhelm, O., & Engle, R. W. (2005). Working memory span tasks: a methodological review and user's guide. *Psychonomic Bulletin & Review, 12*(5), 769–786.

Dahlin, E., Neely, A. S., Larsson, A., Bäckman, L., & Nyberg, L. (2008). Transfer of learning after updating training mediated by the striatum. *Science, 320*(5882), 1510–1512.

Deary, I. J., Strand, S., Smith, P., & Fernandes, C. (2007). Intelligence and educational achievement. *Intelligence, 35*(1), 13–21.

Engle, R. W., Tuholski, S. W., Laughlin, J. E., & Conway, A. R. A. (1999). Working memory, short-term memory, and general fluid intelligence: a latent-variable approach. *Journal of Experimental Psychology: General, 128*(3), 309–331.

Ericsson, K. A., & Delaney, P. F. (1998). Working memory and expert performance. In R. Logie, & K. J. Gilhooly (Eds.), *Working Memory and Thinking* (pp. 93–114). Hillsdale, NJ: Erlbaum.

Frearson, W., & Eysenck, H. J. (1986). Intelligence, reaction time (RT), and a new odd-man-out RT paradigm. *Personality and Individual Differences, 7*, 807–818.

Gray, J. R., Chabris, C. F., & Braver, T. S. (2003). Neural mechanisms of general fluid intelligence. *Nature Neuroscience, 6*(3), 316–322.

Gray, J. R., & Thompson, P. M. (2004). Neurobiology of intelligence: science and ethics. *Nature Reviews. Neuroscience, 5*(6), 471–482.

Halford, G. S., Cowan, N., & Andrews, G. (2007). Separating cognitive capacity from knowledge: a new hypothesis. *Trends in Cognitive Sciences, 11*(6), 236–242.

Hamel, R., & Schmittmann, V. D. (2006). The 20-minute version as a predictor of the Raven Advanced Progressive Matrices Test. *Educational and Psychological Measurement, 66*(6), 1039–1046.

Haworth, C. M., Wright, M. J., Luciano, M., Martin, N. G., de Geus, E. J., van Beijsterveldt, C. E., et al. (2009). The heritability of general cognitive ability increases linearly from childhood to young adulthood. *Molecular Psychiatry*, 1–9.

Heron, A., & Chown, S. M. (1967). *Age and Function*. Boston: Little-Brown.

Hockey, A., & Geffen, G. (2004). The concurrent validity and test–retest reliability of a visuospatial working memory task. *Intelligence, 32*, 591–605.

Hossiep, R., Turck, D., & Hasella, M. (1999). *Bochumer Matrizentest. BOMAT-advanced-short version*. Göttingen: Hogrefe.

Jaeggi, S. M., Buschkuehl, M., Etienne, A., Ozdoba, C., Perrig, W. J., & Nirkko, A. C. (2007). On how high performers keep cool brains in situations of cognitive overload. *Cognitive, Affective & Behavioral Neuroscience, 7*(2), 75–89.

Jaeggi, S. M., Buschkuehl, M., Jonides, J., & Perrig, W. J. (2008). Improving fluid intelligence with training on working memory. *Proceedings of the National Academy of Sciences of the United States of America, 105*(19), 6829–6833.

Jaeggi, S. M., Buschkuehl, M., Perrig, W. J., & Meier, B. (2010). The concurrent validity of the N-back task as a working memory measure. *Memory, 18*(4), 394–412.

Jaeggi, S. M., Schmid, C., Buschkuehl, M., & Perrig, W. J. (2009). Differential age effects in load-dependent memory processing. *Neuropsychology, Development, and Cognition. Section B: Aging, Neuropsychology and Cognition, 16*(1), 80–102.

Jaeggi, S. M., Seewer, R., Nirkko, A. C., Eckstein, D., Schroth, G., Groner, R., et al. (2003). Does excessive memory load attenuate activation in the prefrontal cortex? Load-dependent processing in single and dual tasks: functional magnetic resonance imaging study. *Neuroimage, 19*(2), 210–225.

Jarrold, C., & Towse, J. N. (2006). Individual differences in working memory. *Neuroscience, 139*(1), 39–50.

Jensen, A. R. (1981). Raising the IQ: The Ramey and Haskins study. *Intelligence, 5*(1), 29–40.

Jonides, J., Schumacher, E. H., Smith, E. E., Lauber, E. J., Awh, E., Minoshima, S., et al. (1997). Verbal working memory load affects regional brain activation as measured by PET. *Journal of Cognitive Neuroscience, 9*(4), 462–475.

Kane, M. J., Conway, A. R. A., Miura, T. K., & Colflesh, G. J. (2007). Working memory, attention control, and the N-back task: a question of construct validity. *Journal of Experimental Psychology. Learning, Memory, and Cognition, 33*(3), 615–622.

Kane, M. J., & Engle, R. W. (2002). The role of prefrontal cortex in working-memory capacity, executive attention, and general fluid intelligence: an individual-differences perspective. *Psychonomic Bulletin & Review, 9*(4), 637–671.

Kane, M. J., Hambrick, D. Z., Tuholski, S. W., Wilhelm, O., Payne, T. W., & Engle, R. W. (2004). The generality of working memory capacity: a latent-variable approach to verbal and visuospatial memory span and reasoning. *Journal of Experimental Psychology: General, 133*(2), 189–217.

Klingberg, T., Fernell, E., Olesen, P. J., Johnson, M., Gustafsson, P., Dahlström, K., et al. (2005). Computerized training of working memory in children with ADHD—a randomized, controlled trial. *Journal of the American Academy of Child and Adolescent Psychiatry, 44*(2), 177–186.

Klingberg, T., Forssberg, H., & Westerberg, H. (2002). Training of working memory in children with ADHD. *Journal of Clinical and Experimental Neuropsychology, 24*(6), 781–791.

Li, S. C., Schmiedek, F., Huxhold, O., Rocke, C., Smith, J., & Lindenberger, U. (2008). Working memory plasticity in old age: practice gain, transfer, and maintenance. *Psychology and Aging, 23*(4), 731–742.

Neisser, U., Boodoo, G., Bouchard, T. J. J., Boykin, A. W., Brody, N., Ceci, S. J., et al. (1996). Intelligence: knowns and unknowns. *The American Psychologist, 51*(2), 77–101.

Oberauer, K. (2005). Binding and inhibition in working memory: individual and age differences in short-term recognition. *Journal of Experimental Psychology: General, 134*(3), 368–387.

Oberauer, K., Lange, E., & Engle, R. W. (2004). Working memory capacity and resistance to interference. *Journal of Memory and Language, 51*(1), 80–96.

Persson, J., & Reuter-Lorenz, P. A. (2008). Gaining control: training executive function and far transfer of the ability to resolve interference. *Psychological Science, 19*(9), 881–889.

Raven, J. C. (1990). *Advanced Progressive Matrices. Sets I, II*. Oxford: Oxford University Press.

Rohde, T. E., & Thompson, L. A. (2007). Predicting academic achievement with cognitive ability. *Intelligence, 35*, 83–92.

Rueda, M. R., Rothbart, M. K., McCandliss, B. D., Saccomanno, L., & Posner, M. I. (2005). Training, maturation, and genetic influences on the development of executive attention. *Proceedings of the National Academy of Sciences of the United States of America, 102*(41), 14931–14936.

Salomon, G., & Perkins, D. N. (1989). Rocky roads to transfer: rethinking mechanisms of a neglected phenomenon. *Educational Psychologist, 24*(2), 113–142.

Salthouse, T. A. (1993). Influence of working memory on adult age differences in matrix reasoning. *British Journal of Psychology, 84*(Pt 2), 171–199.

Salthouse, T. A., Atkinson, T. M., & Berish, D. E. (2003). Executive functioning as a potential mediator of age-related cognitive decline in normal adults. *Journal of Experimental Psychology: General, 132*(4), 566–594.

Shipstead, Z., Redick, T. S., & Engle, R. W. (2010). Does working memory training generalize? *Psychologica Belgica, 50*, 245–276.

Smith, E. E., & Jonides, J. (1998). Neuroimaging analyses of human working memory. *Proceedings of the National Academy of Sciences of the United States of America, 95*(20), 12061–12068.

Snow, R. E., Kyllonen, P. C., & Marshalek, B. (1984). The topography of ability and learning correlations. In R. J. Sternberg (Ed.), *Advances in the Psychology of Human Intelligence, Vol. 2* (pp. 47–103). Hillsdale, NJ: Lawrence Erlbaum Associates.

te Nijenhuis, J., van Vianen, A. E. M., & van der Flier, H. (2007). Score gains on g-loaded tests: no g. *Intelligence, 35*, 283–300.

Tranter, L. J., & Koutstaal, W. (2007). Age and flexible thinking: an experimental demonstration of the beneficial effects of increased cognitively stimulating activity on fluid intelligence in healthy older adults. *Neuropsychology, Development, and Cognition. Section B: Aging, Neuropsychology and Cognition*, 1–24.

Turkheimer, E., Haley, A., Waldron, M., D'Onofrio, B., & Gottesman, I. I. (2003). Socioeconomic status modifies heritability of IQ in young children. *Psychological Science, 14*(6), 623–628.

Unsworth, N., & Engle, R. W. (2005). Working memory capacity and fluid abilities: examining the correlation between Operation Span and Raven. *Intelligence, 33*, 67–81.

Unsworth, N., Heitz, R. P., Schrock, J. C., & Engle, R. W. (2005). An automated version of the operation span task. *Behav Res Methods, 37*(3), 498–505.

Van Casteren, M., & Davis, M. H. (2007). Match: a program to assist in matching the conditions of factorial experiments. *Behavior Research Methods, 39*(4), 973–978.

Vanderplas, J. M., & Garvin, E. A. (1959). The association value of random shapes. *Journal of Experimental Psychology, 3*, 147–154.

Verhaeghen, P., Marcoen, A., & Goossens, L. (1992). Improving memory performance in the aged through mnemonic training: a meta-analytic study. *Psychology and Aging, 7*(2), 242–251.

Willis, S. L., & Schaie, K. W. (2009). Cognitive training and plasticity: theoretical perspective and methodological consequences. *Restorative Neurology and Neuroscience, 27*(5), 375–389.

Zelinski, E. M. (2009). Far transfer in cognitive training of older adults. *Restorative Neurology and Neuroscience, 27*(5), 455–471.

---

## 术语对照

| 英文 | 中文 | 说明 |
|---|---|---|
| n-back task | n-back 任务 | 连续再认工作记忆任务 |
| single n-back | 单一通道 n-back | 仅视空模态 |
| dual n-back | 双通道 n-back | 视空＋听觉双流 |
| fluid intelligence (Gf) | 流体智力 | 不依赖既有知识的推理能力 |
| matrix reasoning | 矩阵推理 | Gf 的典型测量 |
| BOMAT / APM (Raven) | Bochumer 矩阵测验／Raven 高级渐进矩阵 | 两项 Gf 测验 |
| working memory capacity (WMC) | 工作记忆容量 | |
| OSPAN (operation span) | 运算广度任务 | 复杂 WM 广度测量 |
| near transfer | 近迁移 | 向未训练刺激变体的迁移 |
| far transfer | 远迁移 | 向日常生活/学业等的迁移 |
| adaptive training | 自适应训练 | 依表现动态调整 n 水平 |
| familiarity-/recognition-based discrimination | 基于熟悉性/再认的辨别 | n-back 的主要过程 |
| active recall | 主动回忆 | 复杂广度任务的主要过程 |
| Hawthorne effect | 霍桑效应 | 因受关注而提升表现 |
| hit minus false alarm | 击中率减虚报率 | n-back 因变量 |
| Steiger's Z | Steiger Z 检验 | 比较相关系数差异 |

---

## 与三项实验的关联

| 实验 | 关联度 | 具体依据 |
|---|---|---|
| **e1** Stroop-like | ○ 背景 | 无直接关系；仅在讨论 Gf 与执行控制的一般框架时间接涉及 |
| **e2** sequence CSI | **◐ 支持** | ① 文中明确检验「dual n-back 的任务切换成分（两刺激流间来回）是否驱动推理提升」，并推理：若切换对矩阵推理不关键，则 single 应与 dual 一样相关——结果支持后者（两组 Gf 提升无差异，d < .32），即**切换本身不是 Gf 迁移的必要条件**，为 e2 加难方案提供对照证据（单纯增加切换结构未必增强控制/推理，须落到任务集重构而非反应类别）；② dual/single n-back 共享 r = .72 方差，可作 e2 任务对跨度讨论的背景 |
| **e3** N-back probe | **● 核心** | ① **n-back ↔ Gf 强相关（single: APM .44/BOMAT .53；dual: APM .41/BOMAT .40）、n-back ↔ WMC 弱相关（.21/.26）**——论文讨论「n-back 表现不等于 WM 容量、而是熟悉性/再认控制」时必引；② 反向回归中 single n-back 是两项矩阵任务唯一显著预测因子（β = .44/.52***），dual 与 OSPAN 均不显著；③ **近迁移证据**：训练后向未训练的随机图形 n-back 提升 d = 1.23–1.54，但向 OSPAN 无迁移（d < 0）——支撑 e3 把 n-back 变化解释为**可泛化的一般控制过程**而非材料特异技能或容量变化；④ 与 e3 的 logprob drift 反事实呼应：熟悉性辨别过程可随训练改变，为「token 级熟悉性 vs 控制」的分离提供人类证据 |

**引用提示**：
1. 本文是 Jaeggi 团队双通道 n-back 训练系列的**机制拆解篇**——结论「single 与 dual 等效、均提升 Gf 但不提升 WMC」是把 e3 结果解释为控制过程而非容量的直接人类支撑。
2. 与库内 **#50 Owen 2005**（n-back 元分析）、**#59b Ni & Ma 2024**（n-back 计算方法）、**#67 Kane 2007**（构念效度）、**#71 Levens & Gotlib 2010**（更新）构成 e3 的完整的「n-back 效度/过程」证据链；本文提供**训练迁移**维度的独有证据。
3. 姊妹篇 Jaeggi et al. (2010, *Memory*, 18(4):394–412) 是 n-back 同时效度（信度不足、不适合作个体差异测量）那篇，闭源未入库——勿与本文混淆；本文讨论的「n-back 与 WMC 弱相关」与姊妹篇的「n-back 信度不足」是两条独立论据。
