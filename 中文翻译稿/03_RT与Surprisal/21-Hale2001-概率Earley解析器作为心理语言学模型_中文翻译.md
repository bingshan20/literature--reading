# 概率 Earley 解析器作为心理语言学模型

**A Probabilistic Earley Parser as a Psycholinguistic Model**

- **作者**：John Hale（约翰·霍普金斯大学认知科学系）
- **发表**：Proceedings of NAACL 2001（北美计算语言学协会年会）
- **清单编号**：#21（反应时与 Surprisal 理论类）

---

## 摘要

在人类句子加工中，认知负荷（cognitive load）可以有多种定义方式。本报告考虑这样一种定义：将认知负荷定义为在一个句子的某一点上已被**否证**（disconfirmed）的全部结构选项的总概率——即在短语结构语言模型上、词 $w_i$ 给定其前缀 $w_{0...i-1}$ 的**惊异度**（surprisal）。这类负荷可以用一个概率 Earley 解析器（probabilistic Earley parser；Stolcke, 1995）高效计算，该解析器被解释为逐词生成阅读时间预测的模型。在由语料库频率数据支持的语法假设下，Stolcke 概率 Earley 解析器的运行正确预测了与花园路径结构歧义（garden-path structural ambiguity）以及主语/宾语关系从句不对称性相关联的加工现象。

---

## 引言

一个人对语法的知识，与这同一个人在知觉句法结构时对该知识的运用，二者之间是什么关系？本文拟提出的回答遵循三条原则。

**原则 1** 解析器与语法之间的关系是**强能力**（strong competence）关系。

强能力观主张，人类句子加工机制在其运行中直接使用语法规则，只需极少量的语法外机制。该假设最初由 Chomsky 提出（Chomsky, 1965, p. 9），此后被许多研究者继承发展（Bresnan, 1982; Stabler, 1991; Steedman, 1992; Shieber & Johnson, 1993），它与另一条研究路线形成对照——后者致力于发现加工机制所独有的自主原则。

**原则 2** 频率影响**运用表现**（performance）。

神经网络与基于约束的词汇主义理论（McClelland & St. John, 1989; MacDonald et al., 1994; Tabor et al., 1997）在解释上的成功，提示了一种以概率为根基的、关于语言运用表现的统计理论。本文采取一种以概率为基础的、关于语法内竞争的数值化观点。

**原则 3** 句子加工是**贪婪的**（eager）。

这里"贪婪"的意思是：所要建模的实验情境是自定步速阅读（self-paced reading）之类的情况——句子理解者从容不迫，凡是到了可以使用之处，任何信息都不会被搁置不用。

本文的提议是：一个人知觉句法结构时的难度，应当用逐词惊异度（word-to-word surprisal；Attneave, 1959, p. 6）来建模，而惊异度可以直接从概率短语结构语法中计算出来。本文采用的解析算法由 Stolcke 提出。在很高层面上解说该算法的过程中，我将说明——当该算法被解释为一个心理语言学模型时——它如何遵守上述每一条原则。随后给出若干模拟结果，最后是结论。

---

## 1 语言模型

Stolcke 的解析算法最初是作为自动语音识别系统的一个组件来应用的。在语音识别中，人们经常关心的是：在已经看到一串词的前提下，某个词接下来出现的概率。给定一个包含所有可能词的词表，语言模型（language model）为词表中每一个词串赋予一个概率。这就定义了一种概率语言（probabilistic language；Grenander, 1967; Booth & Thompson, 1973; Soule, 1974; Wetherell, 1980）。

语言模型帮助语音识别器把注意力集中到那些可能是已识别内容的合理延续的词上。这通常是利用如下形式的条件概率完成的：

$$P(W_n = w_n \mid W_1 = w_1, \ldots, W_{n-1} = w_{n-1})$$

即在前面 $n-1$ 个词依次为 $w_1, w_2, \ldots, w_{n-1}$ 的条件下，第 $n$ 个词恰为 $w_n$ 的概率。给定一个有限词表，$W_n$ 每种可能取值的概率可以用该取值在一个样本中的相对频率来估计。

语音识别中传统使用的语言模型是 n-gram 模型：以 $n-1$ 个词的历史作为预测第 $n$ 个词的基础。这类模型对层级句法结构没有任何概念——除了可能透过一个 $n$ 词窗口可见的部分。由于意识到 n-gram 遮蔽了大量具有语言学意义的区分（Chomsky, 1956, §2.3），许多语音研究者（Jelinek & Lafferty, 1991）试图将层级短语结构纳入语言建模（参见 Stolcke, 1997），不过直到 1990 年代末，这类模型才真正显著超越 3-gram（Chelba & Jelinek, 1998）。

Stolcke 的概率 Earley 解析器是在语言模型中使用层级短语结构的一条途径。它所解析的语法是一种概率上下文无关短语结构语法（PCFG），例如：

```
1.0  S  → NP VP
0.5  NP → Det N
0.5  NP → NP VP
...  ...   ...
```

（参见 Charniak, 1993, 第 5 章。）这样的语法依据一个随机过程来定义概率语言：该过程按照规则上的概率重写语法符号串。于是，语法语言中的每个句子，其概率等于生成它所用到的全部规则概率的乘积。这一乘法蕴含了"规则选择相互独立"的假设。有多于一种推导的句子，则累积所有生成它的推导的概率。通过递归可以定义无穷语言；在此背景下一个重要的数学问题是：这样的语法是否**一致**（consistent）——它是否把某个非零概率分配给无穷推导，还是说所有推导都保证终止。

即使一个 PCFG 是一致的，它似乎还有另一个缺点：它只给语言的完整句子分配概率。这对语音识别 inconvenient，对阅读时间建模也同样不便。

Stolcke 的算法解决了这个问题：它在输入串的每一个词处计算**前缀概率**（prefix probability）——即所有其产出（yield）与目前已见字符串相容的推导的概率之和。如果语法是一致的（所有推导的概率总和为 1.0），那么用 1.0 减去前缀概率，就得到解析器已经否证的全部分析的总概率。如果人类解析器是贪婪的，那么句子加工过程中所做的"功"，恰恰就是这种否证。

---

## 2 Earley 解析

前缀概率的计算利用了 Earley 解析器（Earley, 1970）的设计——该解析器本身并不是概率性的。本节对 Stolcke 的算法做一个简要概述，完整细节应查阅原始论文（Stolcke, 1995）。

Earley 解析器自顶向下工作，把被输入串确证的预测通过一组**状态**（state）向上传播；这些状态代表解析器当前关于句子结构所持有的假设。解析器在任一时刻的全局状态完全由这组状态构成的一个**图表**（chart）来定义，图表定义了一个树集合。一个状态是一条记录，它指定：

- 目前已处理到的输入串位置；
- 一条语法规则；
- 规则中的一个"**点位置**"（dot-position），表示规则中已被识别的部分；
- 该规则所生成子串的左边界。

Earley 解析器有三个主要功能——**预测**（predict）、**扫描**（scan）与**完成**（complete），各自都能向图表中添加新状态。从一个点恰好位于语法起始符号左侧的哑起始状态出发，predict 为可能展开起始符号的规则添加新状态；在这些被预测出的新状态中，点位于每条规则的最左端。预测之后，scan 检查输入串：如果点右侧紧邻的符号与输入中的当前词匹配，则点右移越过该符号——解析器"扫描"了这个词。最后，complete 把这一变化传播到整个图表：如果由于扫描，出现了点已到达规则末尾的状态，那么该规则左侧的符号已被识别，任何点恰好位于这个新识别符号之前的状态，其点也都可以移动。如此反复，直到不再产生新状态。当哑起始状态中的点越过语法起始符号时，解析完成。

就前缀概率而言，Stolcke 的创新在于给每个状态附加了两条信息：$\alpha$——前向概率（forward probability），即前缀概率；以及 $\gamma$——**内部概率**（inside probability）。他写道：

> **路径**（path）：一条（无约束的）Earley 路径，或简称路径，是由预测、扫描或完成操作链接起来的一列 Earley 状态。
>
> **受约束**（constrained）：称一条路径被字符串 $x$ **约束**、或生成字符串 $x$，如果所有已扫描状态中点左侧紧邻的终结符按顺序连起来恰好构成字符串 $x$。
>
> ……Earley 路径的意义在于：它与最左推导**一一对应**。这使我们能够用 Earley 解析器所执行的操作来谈论推导、字符串和前缀的概率。
>
> （Stolcke, 1995, p. 8）

解析操作路径与推导之间的这一对应，使得前缀概率——即与目前所见前缀相容的所有推导之和——的计算成为可能。根据推导与 Earley 路径的对应关系，只需要计算所有被观测前缀约束的路径之和即可。而这可以在解析过程中完成：把当前前缀概率存储在每个状态里。当某个解析操作添加一个新状态时，来自每个前驱状态（即通过某个解析操作与之相连的前一状态）的贡献就被累加进新状态。知道每个状态的前缀概率，再对所有产生同一新状态的解析操作求和，就能高效地枚举所有可能的推导。

预测一条规则对应于乘上该规则的概率。扫描不改变任何概率。而**完成**则需要知道 $\gamma$（内部概率），它记录某个已被识别的短语节点其内部结构曾经有多大可能。当一个状态被完成时，一次自底向上的确证与一次自顶向下的预测相结合，因此被完成一方的 $\alpha$ 值要乘上完成方（即期待该符号的状态）的 $\gamma$ 值。

（Stolcke, 1995）考察并解决了涉及左递归产生式与单产生式（unit production）的重要技术问题。不过这些复杂情况并没有给解析算法本身增加超出语法规则和移点约定之外的任何机制：特别是，不存在启发式解析原则，也不存在随后被销毁的中间结构。就此而言，该算法遵守强能力——原则 1；由于它是一个概率解析器，它遵守原则 2；最后，由于 predict 与 complete 在每个新输入词处都穷尽地应用，该算法是贪婪的，满足原则 3。

---

## 3 并行性

各种心理语言学理论在它们归予人类句子加工机制的带宽上互不相同。初始解析偏好理论（Fodor & Ferreira, 1998）认为人类解析器本质上是**串行**的：一个从（树，新词）到新树的函数。这些理论用"花园路径化"来解释加工难度：当前分析面对无法与已建结构调和的词。**有界并行**（bounded-parallelism）理论（Narayanan & Jurafsky, 1998; Roark & Johnson, 1999）则持中间立场：人类解析器被建模为从（某个与输入一致的树的子集，新词）到新树子集的函数。在这些理论中，当某些分析从逐词维护的树集合中跌落、不得不被重新分析时，就出现花园路径——与严格串行理论一样。最后还存在**完全并行**（total parallelism）的可能：与输入相容的整个树集合以某种方式被逐词维护。在这样一种理论中，花园路径就无法用重新分析来解释了。

概率 Earley 解析器计算输入的全部解析，因此作为一个心理语言学理论，它是一种**完全并行**理论。它对花园路径化的解释将取决于新树集合的概率相对前一树集合的概率的**缩减**——重新分析不起任何作用。在用具体例子展示这种解释之前，首先澄清概率 Earley 解析器的运行与人类解析器的可测量效应之间**联结假设**（linking hypothesis）的性质是重要的。

---

## 4 联结假设

前文提到的认知努力指标是定义在前缀之上的：对某个观测到的前缀，解析该前缀所付出的认知努力，正比于所有与该前缀**不可能相容**的结构分析的总概率。这与贪婪性一致：假如解析器未能推断出某个不相容分析的不相容性，它就是在推迟一次计算，因而不是贪婪的。

这个基于前缀的联结假设，可以通过比较某个词之前与之后付出的总努力，转化为对逐词阅读时间生成预测的联结假设；具体而言，取二者的比较为**比值**。进一步假设 PCFG 规则上的概率是关于"否证每条规则有多难"的陈述（注 1），那么前一词的 $\alpha$ 值与当前词的 $\alpha$ 值之比，就度量了在给定词处否证所有可否证结构的合并难度——这正是认知负荷的定义。对这一数值取对数进行标定，就得到**惊异度**，从而以基于前缀的认知努力指标定义出一个基于词的认知努力指标。当然，如果语言模型对层级结构敏感，那么如此定义的认知努力指标也将是结构敏感的。

> **注 1**（原脚注 1）：鉴于原则 1 与原则 2，这一假设是不可避免的。如果存在独立于语法中假设的最优代价之外的、另一套加工代价，那么强能力观就被违反了。而如果把所有语法结构定义为同等容易否证或知觉，这同样会让语法合格性的梯度性失去任何内容。

---

## 5 概率上下文无关语法的合理性

语法在心智中采取何种形式，这一争论对认知科学而言无疑是根本性的。大量近期心理语言学工作已积累了丰富的证据，表明对语言成分的接触频率会影响我们的加工（Mitchell et al., 1995; MacDonald et al., 1994）。然而，对于频率效应最清晰的作用对象究竟是什么规模的成分，并没有明确共识。Gibson 与 Pearlmutter 把下面这个问题列为一个"悬而未决的问题"：短语结构的统计是不是解释句子理解中运用表现效应的必要条件——

> 短语层面的条件频率约束（phrase-level contingent frequency constraints）对于解释理解表现是否必要，还是说其余类型的约束已经足够？如果短语层面的条件频率约束是必要的，它们能否把其他约束（例如局域性约束）的效应也收编进来？
>
> （Gibson & Pearlmutter, 1998, p. 13）

同样，语言学中的形式工作也已经证明，上下文无关语法作为自然语言的普适模型是不充分的（Shieber, 1985）。为回应这一批评，同样的前缀概率也可以用树邻接语法（tree-adjoining grammars）来计算（Nederhof et al., 1998）。鉴于上下文无关语法构成了人类句子加工研究以及语言学的隐性背景（注 2），在语法形式体系的选择上，简单性似乎是与任何标准同样好的指南。

> **注 2**（原脚注 2）：计算心理语言学中的一些重要工作（Ford, 1989）假设词法功能语法（Lexical-Functional Grammar），其 c-结构规则本质上是上下文无关的，并附有可解释为概率的"强度"（strengths）。

---

## 6 花园路径

### 6.1 一个著名例子

概率上下文无关语法 (1) 将有助于说明，一个短语结构化的语言模型如何能解释花园路径结构歧义（注 3）。语法 (1) 生成那句著名的花园路径句 "the horse raced past the barn fell"（Bever, 1970）。英语使用者在逐词听到这些词时，倾向于把 "the horse" 当作 "raced" 的主语，并预期句子到 "barn" 为止。这就是图 1 中的**主动词读法**（main verb reading）。

```
(图 1 主动词读法)
S ─── NP ─── the horse
  └── VP ─── VBD ─── raced
           └── PP ─── IN ─── past
                    └── NP ─── DT ─── the
                             └── NN ─── barn
```

人类句子加工机制被主动词读法隐喻地带上了花园路径，而当听到 "fell" 时，它被迫接受图 2 所示的另一种**缩略关系读法**（reduced relative reading）。

```
(图 2 缩略关系读法)
S ─── NP ─── NP ─── DT ─── the
  │           └── NN ─── horse
  │           └── VP ─── VBN ─── raced
  │                     └── PP ─── IN ─── past
  │                              └── NP ─── DT ─── the
  │                                       └── NN ─── barn
  └── VP ─── VBD ─── fell
```

主动词读法与缩略关系读法之间的困惑——它在听到 "fell" 时才得以解除——正是此处讨论的经验现象。

如解析树所示，语法 (1) 把缩略关系从句分析为一个附着于 NP 的 VP（注 3）。在一个已解析文本样本（注 4）中，这种附着比"限定词 + 名词"构成的简单 NP 少见约 7 倍。其他关键规则的概率同样按其在样本中的相对频率估计。

> **注 3**（原脚注 3）：参见 Treebank 格式指南第 1.24 节。
>
> **注 4**（原脚注 4）：该样本从 Treebank 第 16 节第 93 句开始，共 500 句（12924 词）。关于 Penn Treebank 项目的信息见 http://www.cis.upenn.edu/~treebank/。

**语法 (1)**

```
1.0              S  → NP VP .
0.876404494831   NP → DT NN
0.123595505169   NP → NP VP
1.0              PP → IN NP
0.171428571172   VP → VBD PP
0.752380952552   VP → VBN PP
0.0761904762759  VP → VBD
1.0              DT → the
0.5              NN → horse
0.5              NN → barn
0.5              VBD → fell
0.5              VBD → raced
1.0              VBN → raced
1.0              IN → past
```

这个简单的语法展示了该解释的本质特征：**花园路径发生在解析器可以否证的备选分析合计占据大量概率的那些点上**。注意 "raced" 存在的范畴歧义——它既可作过去式动词（VBD）出现，也可作过去分词（VBN）出现。

图 3 给出经由联结假设导出的阅读时间预测（注 5）：第 $n$ 个词处的阅读时间正比于惊异度

$$\log\left(\frac{\alpha_{n-1}}{\alpha_n}\right)$$

**(图 3 概率 Earley 解析器在简单语法上的预测)**

| 词 | the | horse | raced | past | the | barn | fell |
|---|---|---|---|---|---|---|---|
| $\log(\alpha_{n-1}/\alpha_n)$ | 1.0 | 0.19 | 0.064 | 0 | 1.0 | 0.19 | **5.906** |

> **注 5**（原脚注 5）：预测阅读时间的数值能否映射到某个特定实验上，取决于人们如何对待语料库频率与心理学常模之间经常被观察到的不完美关系（Gibson & Schütze, 1999）。

在 "fell" 处，解析器发生花园路径：在那之前，主动词结构与缩略关系结构都与输入相容。扫描 "fell" 之前的前缀概率比扫描之后大 10 倍以上，提示在该点被否证的分析的概率质量确实巨大。事实上，分配给主动词结构的全部概率此时都损失掉了，只有涉及低概率 NP 规则——即 5 个词之前引入的那条规则——的解析存活下来。

### 6.2 一次比较

如果这个花园路径效应真正源于"主动词与缩略关系两种结构直到最后一个动词之前都同时可用"，那么，当有词更早地取消了缩略关系解释时，该效应应当消失。

为检验这一可能性，现在考虑一个不同的例句，这次来自语法 (2) 的语言。

**语法 (2)**

```
0.574927953937  S    → NP VP
0.425072046063  S    → VP
1.0             SBAR → WHNP S
0.80412371161   NP   → DT NN
0.082474226966  NP   → NP SBAR
0.113402061424  NP   → NP VP
0.11043         VP   → VBD PP
0.141104        VP   → VBD NP PP
0.214724        VP   → AUX VP
0.484663        VP   → VBN PP
0.0490798       VP   → VBD
1.0             PP   → IN NP
1.0             WHNP → who
1.0             DT   → the
0.33            NN   → boss
0.33            NN   → banker
0.33            NN   → buy-back
0.5             IN   → about
0.5             IN   → by
1.0             AUX  → was
0.74309393      VBD  → told
0.25690607      VBD  → resigned
1.0             VBN  → told
```

语法 (2) 中的概率由与此前相同的样本估计。它生成一个由样本中实际出现的词组成的句子 "the banker told about the buy-back resigned"。这个句子与 "the horse raced past the barn fell" 表现出同样的缩略关系从句结构。

```
S ─── NP ─── DT ─── the
  │      └── NN ─── banker
  └── VP ─── VBN ─── told
           └── PP ─── about the buy-back
  └── VBD ─── resigned
```

语法 (2) 也生成主语关系从句 "the banker who was told about the buy-back resigned"（注 6）。这样，两个条件的比较就成为可能。

> **注 6**（原脚注 6）：该语法还生成主动句与简单被动句，并给被动句评定更高的概率。这大概是《华尔街日报》所偏爱的写作风格使然。

**(图 4 主语关系从句：the banker who was told about the buy-back resigned，均值 10.5)**

| 词 | the | banker | who | was | told | about | the | buy-back | resigned |
|---|---|---|---|---|---|---|---|---|---|
| $\log(\alpha_{n-1}/\alpha_n)$ | 0.799 | 1.599 | 3.600 | 3.454 | 0.498 | 1.321 | 0 | 1.599 | 5.878 |

**(图 5 缩略关系从句：the banker told about the buy-back resigned，均值 16.44)**

| 词 | the | banker | told | about | the | buy-back | resigned |
|---|---|---|---|---|---|---|---|
| $\log(\alpha_{n-1}/\alpha_n)$ | 0.799 | 1.599 | 0.622 | 1.321 | 0 | 1.599 | **6.676** |

词 "who was" 取消了主动词读法，应当使该条件更容易加工。图 4 与图 5 印证了这一不对称：在 "resigned" 处，概率 Earley 解析器预测主语关系从句条件的阅读时间少于缩略关系从句条件。

这一比较证实：在重新分析理论与有界并行解析理论中处理的同类现象，作为本完全并行理论的特例自然涌现。

### 6.3 完全经验性的语法

前面两个语法虽然使用了语料数据提供的频率估计，但部分是手工搭建的——它们只用了已解析文本样本中规则的子集。一个包含整个样本中观测到的全部规则的语法，支持同一类推理。在这个语法中，NP 规则不止 2 条，而是 532 条，另有 120 条 S 规则。其中许多规则所生成的分析，在解析过程中的各个点上与缩略关系从句的前缀相容，因此预期解析器在每个词处否证的假设比简单示例中多得多。图 6 给出从这个丰富得多的语法导出的阅读时间预测。

**(图 6 Earley 解析器在更丰富语法上的预测)**

| 词 | the | banker | told | about | the | buy-back | resigned | . |
|---|---|---|---|---|---|---|---|---|
| $\log(\alpha_{n-1}/\alpha_n)$ | 3.14 | 11.94 | 9.59 | 8.59 | 2.93 | 11.95 | **12.92** | 6.50 |

由于这个更丰富的语法的终结符词表大得多，名词 "banker" 与 "buy-back" 传递了相对大量的信息，导致这两个词处的惊异度很高。然而，花园路径效应在 "resigned" 处仍然可以观察到：那里前缀概率之比几乎比任何一个名词处都大近 10 倍。在词汇效应之中，概率 Earley 解析器仍受到与英语使用者相同的结构歧义的影响。

---

## 7 主语/宾语关系从句不对称性

同一类解释也支持对未缩略关系从句加工中**主语/宾语关系从句不对称性**（subject/object relative asymmetry）的说明（参见 Gibson, 1998 中的文献）。由于 Earley 解析器是为上下文无关语法设计的，下面的示例语法采用 GPSG 风格的关系从句分析（Gazdar et al., 1985, p. 155）。两条 S[+R] 规则的比例估计，来自 Treebank 已解析 Brown 语料中主语关系从句占全部关系从句的比例（注 7）。

> **注 7**（原脚注 7）：具体而言，Treebank 把关系从句分析为 NP → NP SBAR（规则 1）、SBAR → WHNP S（规则 2），其中 S 包含一个与 WHNP 同指的语迹 *T*。规则 1 与规则 2 同时适用的结构总数为 5489，其中 S 的第一个子结点为空的结构有 4768 个。这一估计给出宾语关系从句总数为 721，宾语关系从句频率为 0.13135362，主语关系从句频率为 0.86864638。

**语法 (3)**

```
0.33          NP    → SPECNP NBAR
0.33          NP    → you
0.33          NP    → me
1.0           SPECNP → DT
0.5           NBAR  → NBAR S[+R]
0.5           NBAR  → N
1.0           S     → NP VP
0.86864638    S[+R] → NP[+R] VP
0.13135362    S[+R] → NP[+R] S/NP
1.0           S/NP  → NP VP/NP
1.0           VP/NP → V NP/NP
1.0           VP    → V NP
1.0           V     → saw
1.0           NP[+R] → who
1.0           DT    → the
1.0           N     → man
1.0           NP/NP → ε
```

语法 (3) 同时生成主语与宾语关系从句：S[+R] → NP[+R] VP 生成主语关系从句，S[+R] → NP[+R] S/NP 生成宾语关系从句。可以预期，一旦足够的词汇材料足以确定句子确实是宾语关系从句，宾语关系从句就会带来更大的加工负荷（注 8）。

> **注 8**（原脚注 8）：主语与宾语规则之间的概率差异，可能源于为**填充语**（filler）建立存储所需的工作，实际上重演了 HOLD 假设（Wanner & Maratsos, 1978, p. 119）。

同一个概率 Earley 解析器（经修改以处理空产生式）以与解释花园路径效应相同的方式解释这一不对称。在与前述各例相同的联结假设下，其预测见图 7 与图 8。宾语关系从句的平均惊异度约为 5.0，而主语关系从句约为 2.1。

**(图 7 主语关系从句：the man who saw you saw me)**

| 词 | the | man | who | saw | you | saw | me |
|---|---|---|---|---|---|---|---|
| $\log(\alpha_{n-1}/\alpha_n)$ | 1.599 | 0 | 1.0 | 0.203 | 1.599 | 1.0 | — |

**(图 8 宾语关系从句：the man who you saw saw me)**

| 词 | the | man | who | you | saw | saw | me |
|---|---|---|---|---|---|---|---|
| $\log(\alpha_{n-1}/\alpha_n)$ | 1.599 | 0 | 1.0 | 4.528 | 0 | 1.0 | 1.599 |

---

## 结论

这些例子表明，一个建立在概率语法之上的"完全并行"解析理论，能够刻画一些重要的加工现象。特别是在结构歧义领域，这种解释与传统重新分析模型属于不同类型：加工的**顺序**没有理论意义，而在句子每个点上对其**量级**的估计才有意义。使用经验性导出的语法得到的结果，对 Gibson 与 Pearlmutter 的问题给出了肯定回答：**短语层面的条件频率可以承担此前由其他机制完成的工作**。

对方法学原则 1、2、3 的追索，识别出了一个能够描述某些现象的模型——这些现象同样激发着心理语言学对其他理论框架的兴趣。而且，这通过提供清晰的、可检验的预测以及新数学洞察的潜力，把概率语法推荐为心理语言学中一个有吸引力的选项。

---

## 参考文献（照录）

- Fred Attneave. 1959. *Applications of Information Theory to Psychology: A summary of basic concepts, methods and results*. Holt, Rinehart and Winston.
- Thomas G. Bever. 1970. The cognitive basis for linguistic structures. In J.R. Hayes, editor, *Cognition and the Development of Language*, pages 279–362. Wiley, New York.
- Taylor L. Booth and Richard A. Thompson. 1973. Applying probability measures to abstract languages. *IEEE Transactions on Computers*, C-22(5).
- Joan Bresnan. 1982. Introduction: Grammars as mental representations of language. In Joan Bresnan, editor, *The Mental Representation of Grammatical Relations*, pages xvii, lii. MIT Press, Cambridge, MA.
- Eugene Charniak. 1993. *Statistical Language Learning*. MIT Press.
- Ciprian Chelba and Frederick Jelinek. 1998. Exploiting syntactic structure for language modelling. In *Proceedings of COLING-ACL '98*, pages 225–231, Montreal.
- Noam Chomsky. 1956. Three models for the description of language. *IRE Transactions on Information Theory*, 2(3):113–124.
- Noam Chomsky. 1965. *Aspects of the Theory of Syntax*. MIT Press, Cambridge MA.
- Jay Earley. 1970. An efficient context-free parsing algorithm. *Communications of the Association for Computing Machinery*, 13(2), February.
- Janet Dean Fodor and Fernanda Ferreira, editors. 1998. *Reanalysis in sentence processing*, volume 21 of Studies in Theoretical Psycholinguistics. Kluwer, Dordrecht.
- Marilyn Ford. 1989. Parsing complexity and a theory of parsing. In Greg N. Carlson and Michael K. Tanenhaus, editors, *Linguistic Structure in Language Processing*, pages 239–272. Kluwer.
- Gerald Gazdar, Ewan Klein, Geoffrey Pullum, and Ivan Sag. 1985. *Generalized Phrase Structure Grammar*. Harvard University Press, Cambridge, MA.
- Edward Gibson and Neal J. Pearlmutter. 1998. Constraints on sentence processing. *Trends in Cognitive Sciences*, 2:262–268.
- Edward Gibson and Carson Schütze. 1999. Disambiguation preferences in noun phrase conjunction do not mirror corpus frequency. *Journal of Memory and Language*.
- Edward Gibson. 1998. Linguistic complexity: locality of syntactic dependencies. *Cognition*, 68:1–76.
- Ulf Grenander. 1967. Syntax-controlled probabilities. Technical report, Brown University Division of Applied Mathematics, Providence, RI.
- Frederick Jelinek and John D. Lafferty. 1991. Computation of the probability of initial substring generation by stochastic context-free grammars. *Computational Linguistics*, 17(3).
- Maryellen C. MacDonald, Neal J. Pearlmutter, and Mark S. Seidenberg. 1994. Lexical nature of syntactic ambiguity resolution. *Psychological Review*, 101(4):676–703.
- James McClelland and Mark St. John. 1989. Sentence comprehension: A PDP approach. *Language and Cognitive Processes*, 4:287–336.
- Don C. Mitchell, Fernando Cuetos, Martin M.B. Corley, and Marc Brysbaert. 1995. Exposure-based models of human parsing: Evidence for the use of coarse-grained (nonlexical) statistical records. *Journal of Psycholinguistic Research*, 24(6):469–488.
- Srini Narayanan and Daniel Jurafsky. 1998. Bayesian models of human sentence processing. In *Proceedings of the 19th Annual Conference of the Cognitive Science Society*, University of Wisconsin-Madison.
- Mark-Jan Nederhof, Anoop Sarkar, and Giorgio Satta. 1998. Prefix probabilities from stochastic tree adjoining grammars. In *Proceedings of COLING-ACL '98*, pages 953–959, Montreal.
- Brian Roark and Mark Johnson. 1999. Broad coverage predictive parsing. Presented at the 12th Annual CUNY Conference on Human Sentence Processing, March.
- Stuart Shieber and Mark Johnson. 1993. Variations on incremental interpretation. *Journal of Psycholinguistic Research*, 22(2):287–318.
- Stuart Shieber. 1985. Evidence against the context-freeness of natural language. *Linguistics and Philosophy*, 8:333–343.
- Stephen Soule. 1974. Entropies of probabilistic grammars. *Information and Control*, 25(57–74).
- Edward Stabler. 1991. Avoid the pedestrian's paradox. In Robert C. Berwick, Steven P. Abney, and Carol Tenny, editors, *Principle-Based Parsing: computation and psycholinguistics*, Studies in Linguistics and Philosophy, pages 199–237. Kluwer, Dordrecht.
- Mark Steedman. 1992. Grammars and processors. Technical Report TR MS-CIS-92-52, University of Pennsylvania CIS Department.
- Andreas Stolcke. 1995. An efficient probabilistic context-free parsing algorithm that computes prefix probabilities. *Computational Linguistics*, 21(2).
- Andreas Stolcke. 1997. Linguistic knowledge and empirical methods in speech recognition. *AI Magazine*, 18(4):25–31.
- Whitney Tabor, Cornell Juliano, and Michael Tanenhaus. 1997. Parsing in a dynamical system: An attractor-based account of the interaction of lexical and structural constraints in sentence processing. *Language and Cognitive Processes*, 12(2/3):211–271.
- Eric Wanner and Michael Maratsos. 1978. An ATN approach to comprehension. In Morris Halle, Joan Bresnan, and George A. Miller, editors, *Linguistic Theory and Psychological Reality*, chapter 3, pages 119–161. MIT Press, Cambridge, Massachusetts.
- C.S. Wetherell. 1980. Probabilistic languages: A review and some open questions. *Computing Surveys*, 12(4).

---

## 译注：核心术语与概念速查

| 英文术语 | 中文译法 | 说明 |
|---|---|---|
| surprisal | 惊异度 | 词 $w_i$ 在其前缀条件下的负对数概率，本文的核心加工难度指标 |
| cognitive load | 认知负荷 | 本文定义为在句中某点已被否证的全部结构选项的总概率 |
| prefix probability | 前缀概率 | 所有可能产出与已见字符串相容的推导的概率之和，记作 $\alpha$ |
| inside probability | 内部概率 | 已识别短语节点内部结构的概率，记作 $\gamma$ |
| strong competence | 强能力观 | 加工机制直接使用语法规则，几乎不需要语法外机制（Chomsky 1965） |
| eager | 贪婪 | 凡是到了可用之处，任何信息都不搁置不用 |
| disconfirm | 否证 | 输入词使一批结构假设不再相容，即"做功" |
| garden path | 花园路径 | "the horse raced past the barn fell" 类暂时歧义 |
| reduced relative reading | 缩略关系读法 | "raced" 分析为过去分词修饰 NP 的读法 |
| linking hypothesis | 联结假设 | 理论量（惊异度）与观测量（阅读时间）之间的映射 |
| total parallelism | 完全并行 | 与串行、有界并行相对：全部相容分析逐词维护 |

> **与本研究三项实验的关联**：本文是 Surprisal 理论的奠基文献（另一篇为 Levy 2008，清单 #22）。其"逐词惊异度 = 加工难度"的框架，直接对应 e3 N-back probe 实验中基于 logprob drift 的反事实分析——LLM 逐词生成的负对数概率即可视为"模型内部的惊异度"，而人/模型的 RT 则是外显指标；"前缀概率缩减 = 否证工作"的思路也可用于解释 e1 Stroop-like 任务中冲突试次 RT 延长的信息论来源。
