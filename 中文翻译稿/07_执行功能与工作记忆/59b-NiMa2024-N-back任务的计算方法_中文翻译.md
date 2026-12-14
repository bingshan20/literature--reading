# N-back 任务的计算方法

**A computational approach to the N-back task**

- **作者**：Long Ni（NI, L.）¹² & Wei Ji Ma（马维杰）¹²
- **机构**：¹ 纽约大学神经科学中心（Center for Neural Science, New York）；² 纽约大学心理学系
- **出处**：*Scientific Reports*, 2024, 14: 30211
- **DOI**：10.1038/s41598-024-80537-5（Nature 开放获取，CC BY-NC-ND 4.0）
- **通讯作者**：ln957@nyu.edu
- **入库说明**：2026-12-14 归档并全文翻译。来源为 Nature OA 正式出版 PDF（19 页），已核验扉页（标题、双作者、DOI 全吻合）。属「配比依据 × 实验三」查找清单 一1。
- **与论文的关系**：**配比直接依据**——本文方法部分明文规定「探针与目标在**恰好 1/3 的试次**上匹配」（"The probe matched the target on exactly 1/3 of total trials"），是 e3（N-back probe）target 比例 1/3 的**第一手实验依据**（此前清单仅标为「间接支持」，本次全文核验后升级为直接依据）。同时，本文的「干扰源于 WM 提取时的刺激混淆」机制与 e3 的 probe 判断 / logprob drift 反事实分析直接对应。

**作者简介**：第一作者 Long Ni 时为纽约大学神经科学中心博士生，与 Wei Ji Ma 实验室合作从事视觉工作记忆与贝叶斯决策建模研究。本文提出「模拟 N-back 任务」（analog N-back task），把经典 N-back 的离散类别刺激换成连续变化的刺激，使干扰强度可在连续统上测量，并用计算模型定位干扰来源。

---

## 摘要

N-back 任务是研究工作记忆（working memory, WM）认知机制最常用的范式之一。任务要求观察者观看一系列刺激，并判断当前刺激（探针，probe）是否与 N 个刺激之前呈现的刺激（目标，target）匹配。一个关键现象是：介于两者之间的刺激（干扰项，distractors）会干扰任务表现。遗憾的是，经典 N-back 任务使用复杂的类别刺激，无法量化**特征相似性**对干扰强度的影响。为此，我们引入「**模拟 N-back 任务**（analog N-back task）」，使用在朝向或颜色上连续变化的刺激。该变式使我们能在连续统上测量干扰强度，产出适合用计算模型识别干扰来源的数据。在模拟 2-back 任务中，我们发现干扰随探针与**任务相关**（1-back）及**任务无关**（3-back）干扰刺激的特征相似性增加而增强。随后我们开发并检验了三个主要模型，每个模型都包含一个贝叶斯决策步骤，且各自仅在一个成分上不同于最优「无干扰」模型：早期混合模型（early-pooling）、晚期混合模型（late-pooling）与替换模型（substitution）。模型比较表明，干扰产生于加工的**晚期**，最可能源于工作记忆提取时刺激之间的混淆。我们的工作把 N-back 任务的干扰研究置于更坚实的计算基础之上，并为跨领域考察干扰来源提供了统一框架。

**关键词**：N-back 任务、干扰、混合、交换错误、特征相似性

---

## 引言

N-back 任务是研究工作记忆容量与机制最流行的范式之一¹⁻⁶。在 Web of Science 上检索「N-back task」，过去十年（2015–2024）有 2000 余篇文章，几乎是前十年（2005–2014）的三倍。它被广泛用于测量临床人群的 WM 缺陷⁷⁸、评估不同年龄组的 WM 表现⁹⁻¹²、考察 WM 表征的神经关联³⁵，以及开展 WM 训练¹³¹⁴。

N-back 任务要求观察者判断序列中的当前刺激（探针）是否与 N 个刺激之前呈现的刺激匹配。随着序列展开，一个给定刺激最初是探针，随后变成干扰项（除非 N = 1），再变成目标，最终变得无关。因此，要在任务中表现良好，观察者必须持续编码、维持并更新探针、目标与介于其间的刺激，同时保护目标表征免受干扰项诱发的干扰¹⁵¹⁶。

几乎所有既往研究使用的典型 N-back 任务（我们称之为「**经典**」N-back 任务）采用数字、字母等复杂类别刺激。随着 N 被参数化变化，研究者常报告表现随 N 增大而下降，推测源于工作记忆负荷的增加。文献中另一个普遍观察到的关键现象是：序列中的非目标刺激会诱发干扰并降低表现。干扰通常通过引入「诱饵」（lure）——与探针匹配的非目标刺激——来研究。含诱饵的序列中表现下降，且诱饵越近期下降越大¹⁷¹⁸。以 2-back 为例，与探针相同的 1-back 干扰项（如 A-B-B）比与探针不同的 1-back 干扰项（如 A-B-C）引发更多虚报与漏报⁴¹⁷。非近期的诱饵刺激（如 2-back 任务中的 3-back 刺激）虽然已不再需要，仍会负面影响表现，只是程度轻于近期诱饵¹⁷¹⁸。

尽管使用广泛，经典 N-back 任务存在若干局限，妨碍对其底层认知过程的深入理解：

- **第一**，视觉刺激在工作记忆中的内部表征本质上是**有噪声的**¹⁹⁻²¹。目标的有噪声表征会反映在任务反应中：当目标与探针越相似，观察者越可能报告「相同」。然而经典 N-back 使用类别刺激，难以把任务表现测量为探针—目标相似性的函数。
- **第二**，在多种视觉知觉与视觉 WM 任务中，干扰强度受目标—干扰项特征相似性调节²²⁻²⁷。同样，N-back 中的干扰强度可能取决于探针与干扰项的特征相似性。但简单地在序列中引入类别诱饵刺激，使研究者无法测量探针—干扰项相似性对干扰强度的影响。
- **第三**，每个序列中诱饵刺激的数量通常远少于非诱饵刺激，这种设计对量化序列中不同位置诱饵诱发的干扰效率很低。
- **第四**，从经典 N-back 收集的数据不适合数学建模。这或许解释了为何迄今无人致力于精确定位 N-back 任务中干扰的位置。相比之下，在其他 WM 任务（如延迟估计²⁰²⁸⁻³¹）与视觉知觉任务（如拥挤 crowding²²²⁴²⁵³²⁻³⁶）中，使用模拟刺激并拟合计算模型已在识别干扰机制方面取得进展。

这些局限促使我们设计经典 N-back 的**模拟版本**：序列中每个刺激的特征值在连续统上变化。模拟 N-back 任务使我们能精确测量探针—目标相似性与探针—干扰项相似性对表现的影响。与经典 N-back 相比，这一模拟变式提供了更高效的设计——序列中不同刺激对任务表现的相对贡献可用较少试次量化。最后，模拟 N-back 提供的数据适合用计算模型识别 N-back 中干扰的来源。

受拥挤（crowding）文献建模工作的启发，我们考虑关于干扰来源的两大类假设。在干扰项存在时，观察者可能无意中混合了目标与干扰项的某些方面（**混合假设**，pooling hypothesis），或错误地把干扰项识别为目标（**替换假设**，substitution hypothesis）。在混合假设下，我们考虑两个变体：其一是观察者混合目标与干扰项的**特征**（早期混合，Early Pooling，这是拥挤混合模型的典型假设）；其二是观察者混合分别基于目标与干扰项的**证据强度**（晚期混合，Late Pooling）。早期混合模型假定，尽管编码中存在「非最优」混合，观察者仍通过执行**解混合**（de-mixing）实现最优决策策略——这一假设使我们的早期混合模型区别于其他任务中那些假定无解混合的、更为特设的对应模型²²³²³⁵⁻³⁷。据我们所知，晚期混合模型在其他任务的文献中尚无对应物。替换模型则认为，观察者偶尔把目标与干扰项**互换**，同时对目标与干扰项分别采用最优决策策略。这三个主要干扰模型各自仅在一个成分上不同于最优无干扰模型，使我们能把模型表现的任何差异唯一归因于该成分。

### 干扰模型概览

我们在模拟 2-back 任务的数据上检验了三个主要干扰模型与一个无干扰模型（图 1）。每个模型由**编码阶段**与**决策阶段**组成（详见「方法·建模」）。编码阶段的核心是把目标（sₜ）、干扰项（s_d）与探针（s_p）表征为有噪声的测量值（分别为 xₜ、x_d、x_p）。决策阶段的核心是观察者基于这些测量值做出类别反应。

各模型的差异体现在其**决策变量**上（图 2）：

- **无干扰模型（NI）**假定干扰项在编码与决策阶段均不起作用。观察者的决策变量仅由探针与目标测量值之间的变化 d(Δxₜ) 决定（式 4）。模型预测：当 Δxₜ 落在以 0° 为中心的小范围内（因测量有噪声）时，观察者报告「相同」。
- **早期混合模型（EP）**预测观察者的决策变量共同取决于探针测量值 x_p 与目标—干扰项混合测量值 x_mix（式 9）。我们可用 Δxₜ ≡ x_p − xₜ 与 Δx_d ≡ x_p − x_d 重写其决策变量，因为 x_mix 是 xₜ 与 x_d 的加权圆形平均（式 13）。当 Δxₜ 的权重 w 小于 0.5 时观察者随机猜测；随 w 增大，Δxₜ 对决策变量的影响逐渐变大。重要的是，EP 模型通过执行解混合实现最优决策策略，尽管其编码是「非最优」的。
- 与 EP 相对，我们还检验了一个更简单的**朴素早期混合模型（EPn）**：它假定观察者简单地把目标与干扰项的混合测量值当作目标，并与探针测量值比较（式 15），这是既往混合模型中实现的非最优决策策略。
- **晚期混合模型（LP）**中，观察者的决策变量是基于 Δxₜ 与 Δx_d 分别得到的决策变量的加权平均。因此当 w 较小时反应主要由 Δx_d 决定，随 w 增大逐渐转向 Δxₜ。
- **替换模型（Sub）**假定观察者对目标与干扰项分别采用与 NI 模型相同的决策变量（故未在图 2 中画出），但由于提取阶段刺激身份的混淆，偶尔做出错误决策。

---

## 结果

九名被试完成模拟 2-back 任务的三种条件：两种纯刺激序列条件（相关刺激特征为朝向的 Orientation-Only，或为颜色的 Color-Only），以及一种交替刺激序列条件（刺激特征在朝向与颜色间交替）。交替刺激条件作为有效的基线「对照」变式——它要求相似的认知负荷，使我们能测量序列中所有非目标刺激贡献的干扰总幅度。

一个试次以注视十字开始，随后呈现三种序列条件之一的视觉刺激。每个视觉刺激（800 ms）之后是反应期（1000 ms），被试在此期间判断刚看到的刺激（探针）的特征值是否与序列中两个刺激之前的那一个（2-back 刺激或目标）匹配。**在每种序列条件下，探针与目标在恰好 1/3 的试次上匹配（exactly 1/3 of total trials）**。序列中每个刺激的特征值从离散均匀分布中随机抽取：朝向为 0°–179° 的整数，颜色为沿圆周均匀分布的 360 个值。因此，在非匹配试次中，探针与目标的特征差在朝向上均匀分布于 −90° 到 90°，在颜色上均匀分布于 −180° 到 180°。

### 行为表现

三种序列类型产生四种试次条件：纯朝向序列中的朝向试次（Ori）、纯颜色序列中的颜色试次（Col）、交替序列中的朝向试次（Ori-A）与颜色试次（Col-A）。

我们首先报告各试次条件的总体表现（图 4）。多数被试在交替刺激条件（Ori-A、Col-A）下的表现优于纯刺激条件（Ori、Col），表现为朝向（图 4a）与颜色（图 4b）的正确率、命中率与正确拒斥率（CR）均提高。计划 t 检验显示：Ori-A 条件正确率（0.799 ± 0.024，均值 ± SEM）显著高于 Ori 条件（0.730 ± 0.021，t(8)=4.59, p=0.0018）；Col-A（0.863 ± 0.012）显著高于 Col（0.815 ± 0.022，t(8)=2.88, p=0.021）。交替刺激条件表现的改善也反映在 d′ 值上（图 A5）。

颜色的正确拒斥率在 Col（0.865 ± 0.019）与 Col-A（0.879 ± 0.013）间相似（t(8)=1.02, p=0.34），但 Ori-A（0.839 ± 0.019）显著高于 Ori（0.782 ± 0.019，t(8)=4.06, p=0.0036）。命中率在 Col-A（0.829 ± 0.030）显著高于 Col（0.715 ± 0.043，t(8)=3.88, p=0.0047）；而 Ori（0.625 ± 0.054）与 Ori-A（0.715 ± 0.078）的差异未达显著（t(8)=2.04, p=0.075）。无论在纯刺激（t(8)=5.18, p<0.010）还是交替刺激（t(8)=3.27, p=0.011）条件下，颜色的决策正确率始终高于朝向（图 4c），且在所有四个实验场次中保持稳定（图 A6）。

### 任务相关与任务无关干扰项诱发的干扰

在 2-back 任务中，干扰可由**任务相关干扰项**（1-back 刺激）与序列中的**任务无关干扰项**（如 3-back 刺激）诱发。我们把探针与 1-back 干扰项、探针与 2-back 目标、探针与 3-back 干扰项之间的绝对圆形差分别记为 |Δd1b|、|Δt|、|Δd3b|。为评估 1-back 与 3-back 刺激对表现的影响，我们按 |Δt|、|Δd1b|、|Δd3b| 把试次分组（bin），计算每个 bin 中「相同」反应的比例（图 5）。

正如预期，报告「相同」的比例在 |Δt| = 0° 时最高，并随 |Δt| 增大而下降——这在纯刺激（Ori、Col）与交替刺激（Ori-A、Col-A）条件下均成立（图 5a,d）。交替刺激条件下更高的命中率与更低的虚报率表明：当目标与干扰项在类别上特征不同时，干扰最小。

1-back 干扰项在纯刺激条件下诱发干扰，其强度受 |Δd1b| 调节（图 5b,e）。二因素（7 个 |Δt| bin × 3 个 |Δd1b| bin）重复测量方差分析显示，|Δd1b| 的主效应在朝向上（F(2,6)=7.21, p=0.0059）与颜色上（F(2,6)=4.87, p=0.022）均显著：Δd1b 越小时「相同」反应比例越高。

尽管完全任务无关，3-back 干扰项同样诱发干扰，强度由 |Δd3b| 决定（图 5c,f）。与 1-back 干扰项的效应相呼应，当 |Δd3b| 较小时被试更常报告「相同」——这在朝向上（F(2,6)=95.03, p<0.001）与颜色上（F(2,6)=9.01, p=0.0024）都很明显，表明探针—干扰项相似性高时干扰更强。

为量化 1-back 与 3-back 刺激各自对干扰强度的贡献，我们先用描述性模型。我们对每个被试纯刺激条件的数据拟合多元逻辑回归模型，检验三个回归模型：仅以 |Δt| 为预测变量的基线模型、额外包含 |Δd1b| 的双预测变量模型、以及包含 |Δt|、|Δd1b|、|Δd3b| 的三预测变量模型。我们计算基线与双/三预测变量模型之间预测对数似然（LL）、AIC、BIC 的差异。跨被试的 −2ΔLL（未对自由参数数目校正）、ΔAIC、ΔBIC 之和作为各模型的证据——数值越低模型越好。

三预测变量回归模型在朝向与颜色上产生最低的 −2ΔLL 之和（图 6a,d）。ΔAIC 之和表明三预测变量模型在朝向上更优（图 6b），但颜色上不然（图 6e）。作为更保守的指标，ΔBIC 之和显示三预测变量模型在朝向与颜色上均无优势（图 6c,f）。总之，描述性模型结果表明：任务相关（1-back）与任务无关（3-back）刺激都对 2-back 任务中的干扰有贡献，尽管 3-back 的贡献较小（尤其对颜色）。

### 模拟 2-back 任务中干扰的来源

为识别干扰来源，我们转向过程模型——它逐步追踪观察者心智中的信息加工。我们把每个模型（EP 模型除外）的**单干扰项**与**双干扰项**版本，对 Ori 与 Ori-A 条件联合、以及 Col 与 Col-A 条件联合的数据进行拟合。比较单干扰项与双干扰项模型的表现，使我们能分离 1-back 与 3-back 干扰项对干扰的相对贡献。我们把 EPn、LP、Sub 模型的单干扰项版本记为 EPn1D、LP1D、Sub1D，相应的双干扰项模型记为 EPn2D、LP2D、Sub2D。每个被试的数据单独拟合。

我们首先比较单干扰项模型的表现。LP1D 与 Sub1D 比 NI、EP、EPn1D 更好地捕捉了 1-back 干扰项对表现的影响（图 7、8）。两个模型都预测纯刺激条件下表现低于交替刺激条件（图 7、8a,d），且当 |Δd1b| 较小时（朝向 < 30°、颜色 < 60°，图 8b,e）虚报率更高——与数据定量吻合。然而，没有任何单干扰项模型预测出 3-back 干扰项的效应（图 8c,f）。

接着我们评估包含 1-back 与 3-back 干扰项的干扰模型。这些双干扰项模型（EPn2D、LP2D、Sub2D）总体上优于其单干扰项对应模型（EPn1D、LP1D、Sub1D），这反映在其预测正确率（图 7）与 3-back 干扰项诱发的干扰强度上（朝向图 9a–c、颜色图 9d–f）。这种表现提升在 LP2D 与 Sub2D 中最为显著——两者现在都预测干扰强度受 |Δd3b| 调节。与数据一致，当 |Δd3b| 较小时（朝向 < 30°、颜色 < 60°，图 9c,f），其预测虚报率更高。此外，Sub2D 模型似乎比 LP2D 更好地解释正确率（图 7c,d）。相比之下，EPn2D 并不比其单干扰项版本好多少。

读者可能注意到数据与最佳拟合模型预测之间存在轻微差异：我们的模型倾向于**高估**纯刺激条件的正确率，而**低估**交替刺激条件的正确率。这一差异源于我们同时拟合纯刺激与交替刺激条件的数据——基于「编码噪声在两种条件下一致」的前提，我们选择这种联合拟合为模型增加约束。然而该假设可能不成立：与我们模型中编码噪声交织的**记忆噪声**，在纯刺激条件下可能比交替刺激条件更明显。对每种条件分别拟合可改善拟合（图 A7），而模型比较结果保持不变。

LP2D 与 Sub2D 相对于其他模型的优越性，进一步被模型比较指标 AIC 与 BIC 证实。我们对每个被试计算 NI 模型与各干扰模型之间的对数似然（LL）、AIC、BIC 差异。与描述性模型一样，跨被试的 −2ΔLL、ΔAIC、ΔBIC 之和作为各干扰模型的证据。

出现两个一般性结果（图 10）：（a）**晚期混合模型与替换模型优于所有其他模型**；（b）这两个双干扰项干扰模型各自都提供比其单干扰项对应模型更好的拟合。具体而言，对朝向而言，LP2D 与 Sub2D 表现最佳，其聚合 −2ΔLL 与 ΔAIC 最低（图 10a,b）。ΔBIC 之和显示 LP2D 与 Sub2D 相对其单干扰项对应模型的优势较小（图 10c）。此外，Sub2D（及 Sub1D）模型虽幅度甚微但持续优于 LP2D（及 LP1D）模型（Sub2D 与其他模型间的 −2ΔLL、ΔAIC、ΔBIC 另见图 A8；每个被试的模型比较结果见图 A9）。颜色的模型比较结果类似，只是这些双干扰项干扰模型的优势较小，尤其以 ΔBIC 之和衡量时（图 10d–f）。（各模型参数估计汇总见表 A1、A2；更详细的成对模型比较见表 A3–A6。）Sub2D 模型相对于其他模型的优越性，进一步被组水平贝叶斯模型选择结果证实：朝向的超越概率（exceedance probability）为 93.1%，颜色为 98.3%（表 A7）。

过程模型的结果与逻辑回归分析一致，表明 3-back 干扰项对干扰的贡献总体较小，尤其对颜色。

---

## 讨论

我们引入了模拟 N-back 任务，它使我们能基于探针—目标相似性测量工作记忆表现，并评估序列中近期（1-back）与非近期（3-back）干扰项诱发的干扰强度。我们报告了在朝向与颜色上均成立的三个主要经验发现：

- **第一**，表现（即正确拒斥率）随探针与目标的特征不相似性增加而提高，与工作记忆中视觉刺激的有噪声表征一致。
- **第二**，交替刺激条件下的表现高于纯刺激条件，表明当刺激具有相同特征时干扰更强。这一结果与早先的发现一致——与不同特征关联的干扰项比与相同特征关联的干扰项干扰更小³⁸⁻⁴⁰，支持「刺激间干扰促成了工作记忆中的组大小效应」这一论点³¹⁴¹。
- **第三**，1-back 与 3-back 干扰项都诱发干扰，但后者效应更弱。这与经典 N-back 中「近期诱饵诱发更大干扰」的发现一致¹⁷¹⁸。重要的是，两类干扰项诱发的干扰强度都由其与探针的相似性决定：探针与干扰项相似性越高，干扰越强。

总之，N-back 任务的模拟变式使我们能全面分析特征相似性对工作记忆表现的影响。因此，若研究目标是细致考察工作记忆的认知与神经机制，我们主张采用模拟 N-back 任务；不过经典 N-back 在考察类别特异性工作记忆（如面孔或词语）方面仍保有其价值。

模拟设计使我们能开展系统的模型比较。对朝向与颜色而言，晚期混合模型与替换模型都能很好捕捉数据并优于其他模型，表明干扰产生于加工的**晚期**阶段。具体而言，目标与干扰项的内部表征保持**分离**，但这些已解开纠缠的表征的**读出**被混合（晚期混合）或被交换（替换）。替换模型相对晚期混合模型持续存在（尽管轻微）的优势提示：干扰最可能源于工作记忆**提取**时刺激测量值之间的混淆。

### 与视觉拥挤、视觉工作记忆模型的比较

早期混合模型在概念上类似于拥挤模型——后者假定干扰是目标与干扰项特征的有噪声测量值混合的结果²²³⁷。但早期混合模型与既往混合模型有一个重要区别：它**仅在编码部分**偏离最优的无干扰模型。具体而言，尽管其编码「非最优」，早期混合模型仍通过从混合测量值中重建纯目标与纯干扰项测量值，做出尽可能好的决策。拥挤文献中检验的启发式混合模型不具备这种最优解混合，因而更接近朴素早期混合模型。这个朴素早期混合模型实现了一种更简单但始终更劣的混合策略：它假定观察者混合目标与干扰项的测量值，并把混合测量值当作目标。这种次优策略因其直观、易实现而有吸引力，因而被用作拥挤模型的默认策略²²³²³⁵⁻³⁷。

晚期混合假设此前从未被检验。既往所有混合模型都断言观察者在加工的**早期**阶段混合目标与干扰项的特征测量，且混合发生在达到觉知之前²²⁻²⁵³⁷⁴²⁴³。相比之下，晚期混合模型假定观察者在**决策阶段**混合来自目标与干扰项的证据强度。模型比较表明，晚期混合是干扰位置的一个强有力候选假设，应在未来的计算工作中加以考虑。

尽管在概念上类似于拥挤文献中的替换模型——后者假定观察者在失去对刺激身份的追踪时有时把目标换成干扰项²²²⁴²⁵³⁶——我们的替换模型假定：观察者仍对目标与干扰项**独立**采用最优决策策略，尽管偶尔因刺激混淆而做出错误决策。

总之，我们的干扰模型在若干方面改进了既往模型：

- 无干扰模型为模型比较提供了**基准**，因为每个干扰模型仅在一个成分上不同于它；这与既往模型在多个方面偏离最优模型、使模型比较结论性减弱形成对比。
- 早期混合模型表征了当多个刺激的表征被混合时**可能达到的最佳决策策略**。
- 晚期混合模型扩展了混合假设，提出目标与干扰项的平均可能发生在**特征空间之外**。
- 我们的模型可以很容易地被修改，以捕捉跨各种任务中多个干扰项的干扰。

因此，我们的模型为在模拟 N-back 任务之内及之外分离干扰来源提供了统一框架。

### 混合与替换机制的神经基础

混合与替换过程的神经基础尚不清楚。传统上假定，一个神经元对多个刺激的反应是它对单独呈现的每个刺激反应的加权平均⁴⁴⁻⁴⁶——如果单个刺激的神经表征即使在早期编码阶段就纠缠在一起，这可能是**早期混合**的神经基础。近期一些研究通过考察单个试次中不同时间点对多个刺激的神经反应表明，视觉皮层神经元在其感受野内对各个组成刺激的反应之间**交替**⁴⁷⁻⁵⁰。这种不同反应模式之间的交替，可能是晚期混合与替换过程的神经机制——其中刺激表征在编码期间保持区分，干扰在更晚阶段产生。考察逐试次神经反应模式与行为选择之间的对应关系，可为所提出的神经基础提供更直接的证据。

### 经典 N-back 任务的模型

已有若干神经模型被提出以阐明经典 N-back 任务中的决策过程⁵¹⁻⁵⁴。执行 N-back 任务要求观察者编码并维持序列中的任务相关刺激、把它们正确绑定到其情境（即序列顺序），并持续更新工作记忆中的刺激列表。相应地，这些模型通常由多个不同的执行模块（推测对应不同脑区）组成，每个模块负责一个专门过程（如刺激的编码、维持、更新与提取）。虽然这些网络模型在其生物物理细节上各不相同，但都没有明确针对探查 N-back 任务内部的干扰来源。在这些模型中，干扰可能产生于不同加工阶段。例如，在工作记忆中表征一个额外刺激，可能使目标的维持不那么可靠（因噪声放大）和/或使绑定与更新过程更易出错。值得注意的是，Chatham 等⁵² 通过分析其训练过的神经网络中近期诱饵诱发的错误，发现 2-back 任务中的大多数错误可归因于把近期诱饵（即 1-back 刺激）报告为目标，提示了一个**替换**过程。

### 其他干扰模型

多个刺激表征之间的干扰在各种任务中都有报告，最近被提出作为工作记忆容量限制的替代解释⁵⁵⁻⁵⁸。Oberauer 与 Lin³¹ 提出了一个针对连续视觉信息的工作记忆干扰模型。该模型的特征是一个两层连接主义网络：**特征层**表征所有记忆内容（如颜色或朝向），**情境层**表征相应记忆内容被编码时的（时间或空间）情境。单个项目通过把每项绑定到其情境（即项目出现的时间点或特定位置）来编码。绑定通过 Hebbian 学习规则形成与修改。之后每个项目通过先重新激活其对应情境、再唤起其关联记忆内容来提取。在该模型下，当一个提取线索不仅重新激活目标表征、还（在较小程度上）重新激活与目标情境相近的某些非目标表征时，干扰就可能发生。结果是，提取到的信息是目标与非目标表征的加权和，提示了一个**早期混合**过程。理论上，当项目错误绑定到不正确情境时，干扰也可能表现为交换错误，导致非目标被回忆出来。

Wei 等⁵⁹ 提出了一个生物物理上真实的工作记忆网络模型。该网络由一组脉冲兴奋性锥体细胞与抑制性中间神经元组成。模拟刺激由分布式神经集群编码，并通过不同、局域化神经集群的持续活动（即离散的 bump 吸引子）在工作记忆中维持。该模型把工作记忆容量的限制归因于这些 bump 吸引子的衰减或相邻 bump 的融合。在此模型中，合并（我们的术语即混合）概率随相邻 bump 之间距离的减小而显著增加——这可能对应于探针—干扰项相似性效应。

这些网络模型为工作记忆中干扰的潜在机制提供了有价值的洞见。尽管我们的模型与这些网络模型从不同层面（从纯数学到生物真实）刻画工作记忆过程，它们在干扰来源上殊途同归：干扰要么由多个刺激之间的**混淆**、要么由对它们的**混合**造成。因此，考察干扰来源有助于区分不同的工作记忆模型。

### 局限

我们的工作旨在分离模拟 N-back 任务中干扰来源的混合假设与替换假设。然而，替换与混合机制**同时**促成本任务中观察到的干扰也是可能的。有证据表明，拥挤无法单独由替换模型或混合模型解释，而能更好地由包含两个过程的**混合模型**捕捉³⁵³⁶。考察模拟 N-back 任务中混合与替换是否共同促成干扰，是我们未来的方向之一。

我们的研究聚焦于理解工作记忆中竞争性项目（如 2-back 任务中的 1-back 与 3-back 刺激）触发的干扰的本质，其机制可能不同于用次级任务给工作记忆施加负荷所造成的干扰。此外，尽管我们探索了关于干扰项诱发干扰来源的三个主要假设，我们绝不认为它们是唯一可能的来源。鉴于 2-back 任务 engages 多种认知过程，其他因素也可能诱发干扰。一个突出的「其他因素」是**试次间依赖**（intertrial dependence）。虽然我们的模型假定实验试次间刺激随机选取，现实环境常呈现逐渐变化的刺激，导致局部统计规律性。因此，试次间依赖造成的干扰可能源于系统对刺激规律性的利用⁶⁰。既往决策研究一致识别出试次间依赖——过去选择影响后续决策⁶¹⁻⁶³。例如，先前一次错误决策可能促使观察者在后续试次改变选择。在我们的实验中，每次决策后提供的反馈可能提示被试根据上一试次结果修改当前选择。虽然这不是我们的主要关注点，这些替代性干扰来源值得进一步研究。

### 结论

本研究引入了模拟 N-back 任务，它使研究者能测量完整的心理测量函数曲线，并在刺激特征沿连续统变化时量化干扰强度。这一新的任务变式为研究工作记忆中干扰的认知与神经机制提供了有用的实验工具。我们的建模方法代表了朝着开发一个统一的计算框架——以分离跨领域干扰来源——迈出的重要一步。

---

## 方法

### 模拟 N-back 任务

**被试**：九名被试（五女四男，平均年龄 21 岁）参加。所有被试视力正常或矫正至正常。每人完成四个 1 小时场次，每场报酬 10 美元，另加 10 美元完成奖金。研究遵循《赫尔辛基宣言》并经纽约大学机构审查委员会批准。

**仪器与刺激**：刺激呈现在 iPad Retina 屏幕上（分辨率 1280×960 像素，刷新率 60 Hz）。屏幕固定在安装于轨道的可调支架上，同一轨道上装有下颌托。被试坐在暗室中，距屏幕 40 cm 观看，使屏幕上 1 cm 约对应 1.4 度视角（dva）。所有刺激用 MATLAB 的 Psychophysics Toolbox 3 生成⁶⁴。背景为中灰（亮度约 39 cd/m²）；注视十字为白色（亮度约 195 cd/m²），由横竖两条各 0.33 dva 的线段构成。朝向刺激是一个定向椭圆（长轴 2.9 dva、短轴 1.7 dva、亮度约 120 cd/m²），其朝向从 0°–179° 的整数 discrete uniform 分布中抽取。颜色刺激是一个彩色圆盘（直径 2.9 dva），颜色从 360 个色值的 discrete uniform 分布中抽取——这些色值在 CIE 1976 (L*, a*, b*) 色彩空间的固定 L 平面（L=54 中心，a=18，b=8）上沿半径 59 的圆周均匀分布（亮度约 40 cd/m²）。注视点、椭圆或圆盘的中心位于屏幕中央。

**试次、序列与流程**：Orientation-Only（或 Color-Only）序列以注视十字呈现 1000 ms 开始，随后是一系列定向椭圆（或彩色圆盘）。每个椭圆（圆盘）呈现 800 ms，之后是 1000 ms 的刺激间间隔（ISI），其间被试须判断刚看到的刺激（探针）的朝向（或颜色）是否与序列中两个刺激之前呈现的那一个（目标）相同，按 J 表示「相同」、F 表示「不同」。若 1000 ms 内未反应则计为超时。反应或超时后给出听觉反馈（正确＝高音，错误＝低音，超时＝嗡鸣声）。交替序列流程相同，只是注视十字后是椭圆与圆盘交替的序列——被试须在「把椭圆朝向与前一个椭圆朝向比较」和「把圆盘颜色与前一个圆盘颜色比较」之间交替。

Orientation-Only（Color-Only）序列含 53 个刺激，交替序列含 56 个刺激。每个序列的前两个刺激因无 2-back 刺激而从分析中剔除。因此 Orientation-Only（Color-Only）序列有 51 个有效刺激，交替序列（含 27 个椭圆与 27 个圆盘）有 54 个有效刺激。**序列长度的选择确保：在一个序列中，探针的朝向或颜色与目标相同的试次恰好占 1/3（exactly 1/3 of trials），其余 2/3 为不同（非匹配）试次。** 非匹配试次中，探针与目标的特征差从朝向 −90°–90° 的整数、或颜色 −180°–180° 的均匀分布中随机抽样。

三种序列类型产生四种试次条件（Ori、Col、Ori-A、Col-A）。在 Ori-A 与 Col-A（交替刺激）条件中，1-back 刺激不具有与探针相同的特征。

实验含 16 个 Orientation-Only 序列、16 个 Color-Only 序列、32 个交替序列，共 64 个序列。序列被分入 block，每个 block 由 4 个同类型序列组成。因此实验由 4 个 Orientation-Only block、4 个 Color-Only block、8 个交替 block 构成——16 个 block 均分为 4 个场次。第一场次中，每个被试先各做一个三类序列的 block，第四个 block 的序列类型随机选取；其余三个场次中每个 block 的序列类型随机选取。总体上，每个被试完成 848 个 Ori 试次、848 个 Col 试次、896 个 Ori-A 试次、896 个 Col-A 试次。第一场次中，在每种新序列类型开始时，被试在实验员在场下练习一个 20 刺激的序列——因此第一场次有三个独立的练习序列，后续场次无练习。

### 建模

**无干扰模型（NI）**：1-back 干扰项对观察者反应无影响。编码阶段：目标记为 sₜ、探针记为 s_p，观察者的有噪声测量记为 xₜ、x_p，假定分别服从以 sₜ、s_p 为均值、共享浓度参数 κ 的 von Mises 分布（式 1，I₀ 为 0 阶第一类修正贝塞尔函数）。决策阶段：以「相同」为 C=1、「不同」为 C=0，最优观察者选择后验概率最大的 C，决策变量为对数后验比 dNI（式 2），应用贝叶斯规则并对隐藏变量 s_p、sₜ 边缘化（式 3），代入编码分布并求积分得式 4：dNI = log[p(C=1)/p(C=0)] + log[I₀(κ√(2+2cos Δxₜ))/I₀(κ)²]。由对称性，决策变量仅由 Δxₜ ≡ xₜ − x_p 之差决定。反应概率由对 x_p、xₜ 的所有可能值边缘化得到（式 5），仅取决于 Δt ≡ s_p − sₜ。考虑到注意脱漏，模型含失手率（lapse rate）λ：p(Ĉ=1|s_p,sₜ) = λ/2 + (1−λ)∫∫_{(xₜ,x_p): dNI>0} p(x_p|s_p)p(xₜ|sₜ)dx_pdxₜ（式 6）。

**早期混合模型（EP）**：假定目标测量值 xₜ 与干扰项测量值 x_d 混合（干扰发生在编码阶段）。引入对应的二维单位向量 Xₜ、X_d，混合测量值为 Xmix = wXₜ + (1−w)X_d（式 7），即 x_mix 是 xₜ 与 x_d 的加权圆形平均（式 8）。决策阶段基于 p(C|x_p,x_mix)，经对五个隐藏变量 s_p、sₜ、s_d、xₜ、x_d 边缘化得决策变量 dEP（式 10、11）。关键洞见：尽管编码「非最优」，观察者仍能通过对所有能生成 x_mix 的 xₜ、x_d 组合执行解混合做出最佳决策。当 w < 0.5 时，xₜ 可为测量域中任意值（对任何 xₜ 都能找到生成给定 x_mix 的 x_d），知道 x_mix 对 xₜ 毫无信息，决策不优于随机猜测；w=0 时 x_mix 等于 x_d，二元决策不优于抛硬币。当 w ≥ 0.5 时，xₜ 被 x_mix 约束于某一范围，且随 w 增大范围收窄——因此知道 x_mix 能告知 xₜ 并帮助决策；w=1 时 x_mix 等于 xₜ，决策变量退化为 NI 模型的式 4。式 13 给出 w≥0.5 时的 dEP 显式表达。反应概率（式 14）取决于 Δt ≡ s_p − sₜ 与 Δd ≡ s_p − s_d。

**无解混合的早期混合模型（EPn）**：观察者简单地把混合测量值当作目标测量值与探针比较。决策变量 dEPn 类似 NI，只是把 xₜ 换成 x_mix（式 15）。与 EP 不同，EPn 无解混合，因此在相同参数下正确率始终低于 EP。

**晚期混合模型（LP）**：假定目标与干扰项的混合发生在加工**晚期**阶段。观察者的决策变量是分别基于目标与干扰项的决策变量的加权平均：dLP = w·dNI(x_p,xₜ) + (1−w)·dNI(x_p,x_d)（式 16）。当 dLP > 0 时报告「相同」。反应概率见式 17。

**替换模型（Sub）**：与混合模型不同，Sub 假定观察者在部分试次中把目标换成干扰项；决策变量基于 x_p,xₜ（式 18）或 x_p,x_d（式 19）。最终反应概率是两者的加权平均：p(Ĉ=1|s_p,s_d,sₜ) = w·p(Ĉ=1|s_p,sₜ) + (1−w)·p(Ĉ=1|s_p,s_d)（式 20），仅取决于 Δt 与 Δd。

**多干扰项模型**：上述单干扰项模型除 EP 外均可扩展至多干扰项。在 2-back 中 1-back 与 3-back 刺激都可能促成干扰。EPn 假定观察者只能得到目标与两个干扰项的加权平均测量；LP 假定观察者对不同权重的目标、1-back、3-back 决策变量求平均；Sub 假定观察者以不同概率把目标误认为 1-back 或 3-back。引入 3-back 干扰项只需增加一个参数（其在混合或替换过程中的权重）。对 EP 而言容纳两个干扰项意味着要从混合测量值中辨别目标、1-back、3-back 的所有可能测量值，这在心理上难以置信。相同原则适用于 N > 2 的情形。

**模型拟合、比较与参数恢复**：NI 模型有三个自由参数：浓度参数 κ、失手率 λ、决策变量中的先验参数 p_same。每个单干扰项模型另加一个反映 1-back 影响的参数 w_d1b；每个双干扰项模型另加一个反映 3-back 影响的参数 w_d3b。所有模型对单个被试数据拟合，用贝叶斯自适应直接搜索（BADS）优化对数似然，由 LL 计算 AIC、BIC 比较模型，仅在两指标一致时下结论。参数恢复检验表明，少至 200 个试次即可稳健恢复参数。

**数据可得性**：所有数据与代码文件见 OSF 归档（https://osf.io/96pxv/）。

---

## 作者贡献与声明

L.N.：概念化、方法学、数据管理、形式分析、可视化与写作；W.J.M.：概念化、方法学与写作。作者声明无利益冲突。补充信息见出版网页。

---

## 与三项实验的关联

| 实验 | 关联度 | 具体依据 |
|---|---|---|
| **e1** Stroop-like（冲突监测） | ○ 背景 | 干扰随相似性增加的规律可类比 Stroop 中字义—颜色维度的竞争，但本文聚焦 WM 表征而非反应冲突 |
| **e2** sequence CSI（任务集切换） | ○ 背景 | 与任务切换无直接关系；「进程模型 vs 描述性模型」的比较方法论可借鉴 |
| **e3** N-back probe（load×length） | **● 核心** | ① **1/3 目标配比的直接出处**（方法部分两处明文规定）；② 干扰来自近期（1-back）与非近期（3-back）诱饵，且强度由探针—干扰项相似性决定——可为 e3 的 probe 判断与 logprob drift 反事实分析提供「 familiarity 干扰 / 提取时混淆」的机制解释；③ 用连续刺激测完整心理测量曲线的方法，启发 e3 对 load (N=1,2,3) × length (L=4..20) 的精细化分析 |

**引用提示**：写「e3 目标比例 1/3」时可直接引本文（第一手实验依据）；配合 pypillometry `nback()` 的 `p_target=1/3` 工具默认值，构成「理论/实验依据 + 实现默认值」的完整链条。注意与 Levens & Gotlib (2010) 区分——后者**不**规定 50/50 配比（见查找清单核验结论）。

---

## 术语对照

| 英文 | 中文 | 说明 |
|---|---|---|
| analog N-back task | 模拟 N-back 任务 | 用连续变化刺激的变式，区别于经典类别刺激版 |
| probe / target / distractor | 探针 / 目标 / 干扰项 | 0-back / 2-back / 1-back & 3-back 刺激 |
| lure | 诱饵 | 与探针匹配的非目标刺激 |
| pooling (early / late) | 混合（早期 / 晚期） | 特征测量混合 vs 证据强度混合 |
| substitution | 替换 | 把目标误认为干扰项 |
| de-mixing | 解混合 | 从混合测量值重建纯测量值 |
| swap error | 交换错误 | 回忆出非目标项目 |
| von Mises distribution | 冯·米塞斯分布 | 圆形数据上的分布 |
| lapse rate | 失手率 | 注意脱漏导致的随机猜测比例 |
| exceedance probability | 超越概率 | 贝叶斯模型选择指标 |
| circular distance | 圆形距离 | 角度差 |

---

## 参考文献（英文照录）

1. Jonides, J. et al. Verbal working memory load affects regional brain activation as measured by PET. *J. Cogn. Neurosci.* 9(4), 462–475 (1997).
2. Braver, T. S. et al. A parametric study of prefrontal cortex involvement in human working memory. *Neuroimage* 5(1), 49–62 (1997).
3. Gray, J. R., Chabris, C. F. & Braver, T. S. Neural mechanisms of general fluid intelligence. *Nat. Neurosci.* 6(3), 316–322 (2003).
4. Kane, M. J., Conway, A. R., Miura, T. K. & Colflesh, G. J. Working memory, attention control, and the n-back task: a question of construct validity. *J. Exp. Psychol. Learn. Mem. Cogn.* 33(3), 615 (2007).
5. Owen, A. M., McMillan, K. M., Laird, A. R. & Bullmore, E. N-back working memory paradigm: A meta-analysis of normative functional neuroimaging studies. *Hum. Brain Mapp.* 25(1), 46–59 (2005).
6. Schmiedek, F., Li, S.-C. & Lindenberger, U. Interference and facilitation in spatial working memory: age-associated differences in lure effects in the n-back paradigm. *Psychol. Aging* 24(1), 203 (2009).
7. Harvey, P.-O. et al. Cognitive control and brain resources in major depression: an fMRI study using the n-back task. *Neuroimage* 26(3), 860–869 (2005).
8. Nikolin, S. et al. An investigation of working memory deficits in depression using the n-back task: A systematic review and meta-analysis. *J. Affect. Disord.* 284, 1–8 (2021).
9. Schleepen, T. M. & Jonkman, L. M. The development of non-spatial working memory capacity during childhood and adolescence and the role of interference control: an n-back task study. *Dev. Neuropsychol.* 35(1), 37–56 (2009).
10. Pelegrina, S. et al. Normative data on the n-back task for children and young adolescents. *Front. Psychol.* 6, 1544 (2015).
11. Samrani, G., Bäckman, L. & Persson, J. Age-differences in the temporal properties of proactive interference in working memory. *Psychol. Aging* 32(8), 722 (2017).
12. Andersson, P., Li, X. & Persson, J. The association between control of interference and white-matter integrity: A cross-sectional and longitudinal investigation. *Neurobiol. Aging* 114, 49–60 (2022).
13. Soveri, A., Antfolk, J., Karlsson, L., Salo, B. & Laine, M. Working memory training revisited: A multi-level meta-analysis of n-back training studies. *Psychonomic Bulletin & Review* 24, 1077–1096 (2017).
14. Pahor, A., Seitz, A. R. & Jaeggi, S. M. Near transfer to an unrelated n-back task mediates the effect of n-back working memory training on matrix reasoning. *Nat. Hum. Behav.* 6(9), 1243–1256 (2022).
15. Kirchner, W. K. Age differences in short-term retention of rapidly changing information. *J. Exp. Psychol.* 55(4), 352 (1958).
16. Jaeggi, S. M., Buschkuehl, M., Perrig, W. J. & Meier, B. The concurrent validity of the n-back task as a working memory measure. *Memory* 18(4), 394–412 (2010).
17. Moore, M. E. & Ross, B. M. Context effects in running memory. *Psychol. Rep.* 12(2), 451–465 (1963).
18. Szmalec, A., Verbruggen, F., Vandierendonck, A. & Kemps, E. Control of interference during working memory updating. *J. Exp. Psychol. Hum. Percept. Perform.* 37(1), 137 (2011).
19. Wilken, P. & Ma, W. J. A detection theory account of change detection. *J. Vis.* 4(12), 1120–1135 (2004).
20. Bays, P. M., Catalao, R. F. & Husain, M. The precision of visual working memory is set by allocation of a shared resource. *J. Vis.* 9(10), 7–7 (2009).
21. Berg, R., Shin, H., Chou, W.-C., George, R. & Ma, W. J. Variability in encoding precision accounts for visual short-term memory limitations. *Proc. Natl. Acad. Sci.* 109(22), 8780–8785 (2012).
22. Greenwood, J. A., Bex, P. J. & Dakin, S. C. Positional averaging explains crowding with letter-like stimuli. *Proc. Natl. Acad. Sci.* 106(31), 13130–13135 (2009).
23. Harrison, W. J. & Bex, P. J. A unifying model of orientation crowding in peripheral vision. *Curr. Biol.* 25(24), 3213–3219 (2015).
24. Ester, E. F., Klee, D. & Awh, E. Visual crowding cannot be wholly explained by feature pooling. *J. Exp. Psychol. Hum. Percept. Perform.* 40(3), 1022 (2014).
25. Ester, E. F., Zilber, E. & Serences, J. T. Substitution and pooling in visual crowding induced by similar and dissimilar distractors. *J. Vis.* 15(1), 4–4 (2015).
26. Oberauer, K., Lange, E. & Engle, R. W. Working memory capacity and resistance to interference. *J. Mem. Lang.* 51(1), 80–96 (2004).
27. Awh, E., Barton, B. & Vogel, E. K. Visual working memory represents a fixed number of items regardless of complexity. *Psychol. Sci.* 18(7), 622–628 (2007).
28. Schneegans, S. & Bays, P. M. Neural architecture for feature binding in visual working memory. *J. Neurosci.* 37(14), 3913–3925 (2017).
29. Mallett, R., Lorenc, E. S. & Lewis-Peacock, J. A. Working memory swap errors have identifiable neural representations. *J. Cogn. Neurosci.* 34(5), 776–786 (2022).
30. McMaster, J. M., Tomić, I., Schneegans, S. & Bays, P. M. Swap errors in visual working memory are fully explained by cue-feature variability. *Cogn. Psychol.* 137, 101493 (2022).
31. Oberauer, K. & Lin, H.-Y. An interference model of visual working memory. *Psychol. Rev.* 124(1), 21 (2017).
32. Dakin, S. C., Cass, J., Greenwood, J. A. & Bex, P. J. Probabilistic, positional averaging predicts object-level crowding effects with letter-like stimuli. *J. Vis.* 10(10), 14–14 (2010).
33. Agaoglu, M. N. & Chung, S. T. Can (should) theories of crowding be unified? *J. Vis.* 16(15), 10–10 (2016).
34. Shechter, A. & Yashar, A. Mixture model investigation of the inner-outer asymmetry in visual crowding reveals a heavier weight towards the visual periphery. *Sci. Rep.* 11(1), 1–12 (2021).
35. Freeman, J., Chakravarthi, R. & Pelli, D. G. Substitution and pooling in crowding. *Attention Perception Psychophys.* 74(2), 379–396 (2012).
36. Harrison, W. J. & Bex, P. J. Visual crowding is a combination of an increase of positional uncertainty, source confusion, and featural averaging. *Sci. Rep.* 7, 45551 (2017).
37. Parkes, L., Lund, J., Angelucci, A., Solomon, J. A. & Morgan, M. Compulsory averaging of crowded orientation signals in human vision. *Nat. Neurosci.* 4(7), 739 (2001).
38. Magnussen, S., Greenlee, M. W., Asplund, R. & Dyrnes, S. Stimulus-specific mechanisms of visual short-term memory. *Vision Res.* 31(7–8), 1213–1219 (1991).
39. Nemes, V. A., Whitaker, D., Heron, J. & McKeefry, D. J. Multiple spatial frequency channels in human visual perceptual memory. *Vision Res.* 51(23–24), 2331–2339 (2011).
40. McKeefry, D., Burton, M. & Vakrou, C. Speed selectivity in visual short term memory for motion. *Vision Res.* 47(18), 2418–2425 (2007).
41. Oberauer, K., Farrell, S., Jarrold, C. & Lewandowsky, S. What limits working memory capacity? *Psychol. Bull.* 142(7), 758 (2016).
42. Berg, R., Roerdink, J. B. & Cornelissen, F. W. A neurophysiologically plausible population code model for feature integration explains visual crowding. *PLoS Comput. Biol.* 6(1), e1000646 (2010).
43. Orhan, A. E. & Ma, W. J. Neural population coding of multiple stimuli. *J. Neurosci.* 35(9), 3825–3841 (2015).
44. Recanzone, G., Wurtz, R. & Schwarz, U. Responses of MT and MST neurons to one and two moving objects in the receptive field. *J. Neurophysiol.* 78(6), 2904–2915 (1997).
45. Reynolds, J. H., Chelazzi, L. & Desimone, R. Competitive mechanisms subserve attention in macaque areas V2 and V4. *J. Neurosci.* 19(5), 1736–1753 (1999).
46. Busse, L., Wade, A. R. & Carandini, M. Representation of concurrent stimuli by population activity in visual cortex. *Neuron* 64(6), 931–942 (2009).
47. Xiao, J. & Huang, X. Distributed and dynamic neural encoding of multiple motion directions of transparently moving stimuli in cortical area MT. *J. Neurosci.* 35(49), 16180–16198 (2015).
48. Li, K. et al. Neurons in primate visual cortex alternate between responses to multiple stimuli in their receptive field. *Front. Comput. Neurosci.* 10, 141 (2016).
49. Caruso, V. C., Mohl, J. T., Glynn, C., Lee, J., Willett, S. M., Zaman, A., Ebihara, A. F., Estrada, R., Freiwald, W. A., Tokdar, S. T., et al. Single neurons may encode simultaneous stimuli by switching between activity patterns. *Nat. Commun.* 9(1), 1–16 (2018).
50. Jun, N. Y. et al. Coordinated multiplexing of information about separate objects in visual cortex. *Elife* 11, e76452 (2022).
51. Juvina, I. & Taatgen, N. A. Modeling control strategies in the n-back task. In *Proceedings of the 8th international conference on cognitive modeling*, pages 73–78. Psychology Press, New York, NY, USA (2007).
52. Chatham, C. H. et al. From an executive network to executive control: A computational model of the n-back task. *J. Cogn. Neurosci.* 23(11), 3598–3619 (2011).
53. Gosmann, J. & Eliasmith, C. A spiking neural model of the n-back task. In *CogSci* (2015).
54. Sylvester, J., Reggia, J., Weems, S. & Bunting, M. Controlling working memory with learned instructions. *Neural Netw.* 41, 23–38 (2013).
55. Oberauer, K., Farrell, S., Jarrold, C., Pasiecznik, K. & Greaves, M. Interference between maintenance and processing in working memory: The effect of item-distractor similarity in complex span. *J. Exp. Psychol. Learn. Mem. Cogn.* 38(3), 665 (2012).
56. Oberauer, K. & Kliegl, R. A formal model of capacity limits in working memory. *J. Mem. Lang.* 55(4), 601–626 (2006).
57. Nairne, J. S. Remembering over the short-term: The case against the standard model. *Annu. Rev. Psychol.* 53(1), 53–81 (2002).
58. Endress, A. D. & Szabó, S. Interference and memory capacity limitations. *Psychol. Rev.* 124(5), 551 (2017).
59. Wei, Z., Wang, X.-J. & Wang, D.-H. From distributed resources to limited slots in multiple-item working memory: a spiking network model with normalization. *J. Neurosci.* 32(33), 11228–11240 (2012).
60. Yu, A. J. & Cohen, J. D. Sequential effects: Superstition or rational behavior? *Adv. Neural Inf. Process. Syst.* 21 (2008).
61. Abrahamyan, A., Silva, L. L., Dakin, S. C., Carandini, M. & Gardner, J. L. Adaptable history biases in human perceptual decisions. *Proc. Natl. Acad. Sci.* 113(25), E3548–E3557 (2016).
62. Braun, A., Urai, A. E. & Donner, T. H. Adaptive history biases result from confidence-weighted accumulation of past choices. *J. Neurosci.* 38(10), 2418–2429 (2018).
63. Vinson, D. W., Dale, R., & Jones, M. N. Decision contamination in the wild: Sequential dependencies in online review ratings. *Behav. Res. Methods* 1–8 (2019).
64. Brainard, D. H. & Vision, S. The psychophysics toolbox. *Spat. Vis.* 10, 433–436 (1997).
65. Acerbi, L. & Ma, W. J. Practical bayesian optimization for model fitting with bayesian adaptive direct search. In *Advances in Neural Information Processing Systems*, pages 1834–1844 (2017).
