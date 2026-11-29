# 词可预测性对阅读时间的效应是对数的

**The effect of word predictability on reading time is logarithmic**

- **作者**：Nathaniel J. Smith, Roger Levy（University of California, San Diego）
- **出处**：Cognition, 2013, 128(3): 302–319. doi:10.1016/j.cognition.2013.02.013（NIH-PA 作者手稿，2014-09-01 起可在 PMC 获取）
- **清单编号**：#23（03_RT_and_Surprisal）
- **译注**：本文是 Surprisal 理论的定量奠基之作——首次实证确立**词可预测性与阅读时间之间跨越六个数量级的对数关系**。译自 NIH Public Access 作者手稿版。

---

## 摘要

众所周知，人类实时语言加工是高度增量的（incremental）且由语境驱动的，而理解者对所遇每个词的预期强度，是把该词整合进前文语境难度的关键决定因素。在阅读中，这种差异化难度主要体现在阅读每个词所花的时间上。尽管过去三十年间大量研究已证明词汇、句法、语义、语用等各类信息源驱动的基于预期的阅读时间效应，但在确立预期（或预测）与阅读时间之间的**定量关系**上进展甚微。本文通过结合最先进的计算语言模型、两个大型行为数据集与非参数统计技术，首次确立了这一关系的函数形式：**在估计可预测性的六个数量级上，该关系是对数的**。这一结果对若干既有的阅读眼动控制模型构成挑战，但为词识别的最优知觉辨别理论提供了部分支持。我们还提出一个新模型，其中语言加工在远低于单词的层面高度增量地进行，并证明该模型能同时预测这一效应的形状与时间进程。在更一般的层面上，该结果对词汇可预测性效应的预期加工解释与语义整合解释都提出了挑战。最后，该结果提供了证据表明：理解者对可预测性的**相对差异**高度敏感——即便是对高度不可预测词之间的差异——从而有助于在理论上统一理解预测在实时语言理解中于多个语言结构层面上所扮演的角色。

**关键词**：心理语言学；预期；认知的概率模型；信息论；阅读

---

## 引言

对未来做概率预测，本质上是大脑执行的每一项任务都必需的组成部分，以至于有学者提议将其作为大脑运作的基本原则（Bar, 2009）。语言理解即是一例：当你阅读本文时，你正在基于不断演化的语境无意识地预期即将到来的词。例如，句子

> (1) My brother came inside to…（我弟弟走进屋里来……）

可以有多种续接方式，但英语母语者普遍同意——而且你很可能立即意识到——句子

> (2) The children went outside to…（孩子们到外面去……）

几乎必然以 play（玩）一词续接。尽管 play 作为 (1) 的续接完全合理，在 (2) 中它平均而言读得更快（Ehrlich & Rayner, 1981; Rayner & Well, 1996; McDonald & Shillcock, 2003a; Kliegl, Nuthmann, & Engbert, 2006）。

大量研究表明，这种对特定词的可预测性或预期效应不仅影响阅读时间，也影响神经反应（DeLong, Urbach, & Kutas, 2005; Kutas & Hillyard, 1984; Kutas & Federmeier, 2011; Van Berkum, Brown, Zwitserlood, Kooijman, & Hagoort, 2005; Wicha, Bates, Moreno, & Kutas, 2003）以及对暂时歧义输入的解读（Altmann & Kamide, 1999; Kamide, Altmann, & Haywood, 2003; Dahan & Tanenhaus, 2004; Knoeferle, Crocker, Scheepers, & Pickering, 2005; Tanenhaus, Spivey-Knowlton, Eberhard, & Sedivy, 1995）。

第二条相关的研究路线表明，增量加工难度也受对更抽象层面语言内容的预期影响，包括不同句法结构（Ferreira & Clifton, 1986; McRae, Spivey-Knowlton, & Tanenhaus, 1998; Demberg & Keller, 2008）、语义结构（Federmeier & Kutas, 1999）与语用结构（Ni, Crain, & Shankweiler, 1996）的可预测性。然而，对特定词的预期与对更抽象结构的预期，两者效应之间的关系仍知之甚少。评估特定词预期最广泛的方法是补空任务（cloze task，Taylor, 1953）：请母语者续写不完整句子；在上例中，play 是 (2) 超过 90% 续写的第一个词，却几乎从不作为 (1) 续写的第一个词出现。但补空任务很难精确测量 <5–10% 的可预测性，且人们通常假定这一范围内的词汇预期差异不会产生行为效应。这与涉及更抽象语言结构层面的研究形成对比：即便实例化该结构的具体词在补空任务中很少或从不被产出，基于预期的效应仍被观察到。举一个近期的例子：Levy, Fedorenko, Breen, and Gibson (2012) 表明，在类似 (3) 的句子中，词 who 及紧随其后的句子区域都比类似 (4) 的句子读得更快：

> (3) After the show, a performer who had really impressed the audience bowed.（演出结束后，一位真正打动了观众的表演者鞠了一躬。）
> (4) After the show, a performer bowed who had really impressed the audience.（演出结束后，一位表演者鞠了一躬，他真正打动了观众。）

在实践中 who 从不作为任一语境的补空续接出现（未发表数据），因此该结果通常被解释为源于句法预期（Levy et al., 2012; Hale, 2001; Levy, 2008; Lau, Stroud, Plesch, & Phillips, 2006; Staub & Clifton, 2006; Ilkin & Sturt, 2011）：在 (4) 中 who 由一个语法结构（关系从句外置，relative-clause extraposition）引入，语料数据表明该结构既比 (3) 的结构（关系从句的普通后置修饰）频率更低，在给定语法语境下也更不可能出现——尽管两者在绝对意义上都不常见、都不太可能。

然而，概率论告诉我们，这种句法预期上的差异同样应产生词汇预期上的差异——即使后者小到无法用补空任务测量。我们可以把词 w 在语境 C 中的可预测性量化为它在该语境中出现的条件概率 P(w|C)。类似地，句法结构 S 的可预测性写作 P(S|C)。在这些特定语境中，w = who 只有在 S = 关系从句时才能出现。条件概率定律随即让我们把词汇可预测性分解为两项之积（Demberg & Keller, 2008; Fossum & Levy, 2012; Roark, Bachrach, Cardenas, & Pallier, 2009）：

> P(who|C) = P(relative clause|C) × P(who|relative clause, C)

（**译注**：此式在 PDF 中为排版公式，文本提取不可见；此处按上下文逻辑补全，准确形式以原文为准。）第一项是句法可预测性，第二项度量该关系从句以 who 开头的可能性（而非以 that 开头等）。后者在这两个语境中大致恒定，这意味着尽管 (3) 与 (4) 中精确的词汇可预测性小到无法直接测量，它们之间的**比值**应近似于其句法可预测性之间的比值。

受此类考虑启发，Hale 提出：句法及其他类型的抽象预期可能**纯粹通过调节词汇可预测性**来影响加工难度——在增量语言加工的惊异度理论（surprisal theory）中，后者以对数概率度量（Hale, 2001; Levy, 2008）。在惊异度理论内部，词汇可预测性构成一个"**因果瓶颈**"（causal bottleneck），上文讨论的多种更抽象的预期都必须经由它发挥作用。但如上例所示，这一理论的一个本质要求是：对低可预测性词的**微小绝对差异**的预期，必须能够对加工难度产生**相对大的效应**——而这是否成立尚属未知。事实上，关于词可预测性与加工难度可测量指标（如阅读时间）之间关系的定量形式，我们几乎一无所知。这与孤立词识别研究形成鲜明对照：自 1950 年代起，人们就知道识别时间几乎精确地随频率的**对数函数**变化（Howes & Solomon, 1951），而解释这一模式的需要催生了大量理论（Adelman, Brown, & Quesada, 2006; Murray & Forster, 2004; Morrison, Hirsh, & Duggan, 2003; Norris, 2006; Baayen, 2010a）。但既有的少数已发表研究（Rayner & Well, 1996; Kliegl et al., 2006）对词可预测性与加工时间之间定量关系的考察只提供了有限洞见，尤其是关于高度不可预测词区间的曲线形状——部分原因正是补空方法在测量绝对可预测性微小差异上的局限。

本文通过两条大型逐词阅读时间行为数据集、计算语言学中的概率语言模型（Kneser & Ney, 1995; Chen & Goodman, 1998; Manning & Schütze, 1999）与非参数统计分析，克服了这些局限。这些方法使我们首次确立了可预测性/阅读时间关系的函数形式，并且在概率的**六个数量级**上做到这一点——从近乎必然到百万分之一的事件。（由于语言的 Zipf 分布，后一类事件的实例我们相对经常遇到，尽管每个这样的事件本身极其罕见。）我们先描述文献中已假设的若干候选函数形式（参见图 1）——同时为一个此前已有假设的函数形式给出新的理论动机——然后进入实证分析。

---

## 词可预测性与阅读时间关系的诸理论

### 简单猜测（预测：线性）

联系可预测性与加工时间的最简单可能曲线是一条直线；确实，若干现代阅读眼动控制模型对频率施加对数变换，却把可预测性**线性**引入（Reichle, Pollatsek, Fisher, & Rayner, 1998; Engbert, Nuthmann, Richter, & Kliegl, 2005）。虽然我们未见任何已发表的对此做法的论证，但它确实自然地产生于一个简单直观的理论：假设在阅读每个词之前，理解者从分布 P(w|C) 中**抽样**来猜测其身份（一种概率匹配策略，probability matching）。若猜对，则不受干扰地继续，能以某个基线时间 t_baseline 读掉该词；否则，必须花费某个固定的额外时间 t_incorrect 从错误中恢复。若理解者对该概率的估计是准确的，那么他们在 P(w|C) 比例的试次上猜对，在 (1 − P(w|C)) 比例上猜错。于是平均阅读时间为 t_baseline + (1 − P(w|C))·t_incorrect——即报告的阅读时间随词概率**线性**变化。

其他作者提出过倒数关系（Narayanan & Jurafsky, 2004）或对数关系（Hale, 2001; Levy, 2008），但更多基于简洁性原则而非任何特定机制。不过，仍有若干更细致的理由让我们预期某种特定的非线性关系。

### 与频率的类比（预测：无）

乍看之下，我们可能因类比论证而预期对数关系：可预测性在概念上类似于频率，而频率具有对数效应。然而，任一特定词的可预测性与频率在**迥异的时间尺度**上变化：一个词每次被遇到时的可预测性都可能截然不同，因为它出现在不同语境中；但同一个词的语境无关频率至少在数月尺度上保持实质恒定。这对整体移植为频率效应形状设计的理论构成障碍。为说明这一点，考虑 Forster 的系列搜索模型（Forster, 1976; Murray & Forster, 2004）——现存对"频率为何有对数效应"最明确的提案。该模型本质上假设一个按频率排序的词典经由系列搜索访问；因此访问第 100 最频繁词所需时间是第 50 最频繁词的两倍。再由 Zipf 定律，这些秩频率近似等于数值频率的对数。频率随时间的相对稳定性使得按频率排序的词典是合理的。而可预测性依赖于语境，逐词剧变。可预测性效应的系列搜索模型将要求我们接受一个**在加工每个词之前被彻底重排**的词典。这很难成立，因为这种重排必然需要检查每一个词条目，而这似乎消除了第二步搜索的必要。

类似地，词频效应的联结主义模型将其归因于仅由训练决定的联结权重，且在测试阶段不随语境变化（Plaut, McClelland, Seidenberg, & Patterson, 1996; Seidenberg & McClelland, 1989; Zevin & Seidenberg, 2002; Zorzi, Houghton, & Butterworth, 1998）。其他理论则把该效应归因于例如词首次习得的年龄（Morrison & Ellis, 1995; Morrison et al., 2003），或由先前接触次数决定、受近因性（Morton, 1969）或先前语境多样性（Adelman et al., 2006）调节的记忆提取难易差异。所有这些理论的共同点是把经典词频效应归因于**词本身的某种属性**，而可预测性本质上是**词例与其当前语境之间交互作用的属性**。我们目前不知道任何能把长期频率效应与局部可预测性效应联系起来的理论机制，也没有任何机制会使二者呈现相似的定量行为——缺乏这种机制，就难以赋予类比论证任何分量。

### 最优视觉辨别（预测：对数）

Norris 承袭以序列概率比检验（Sequential Probability Ratio Test）作为人类选择反应时模型的先前工作（Stone, 1960; Laming, 1968; Carpenter & Williams, 1995; Gold & Shadlen, 2007），提出了一个把词识别视为最优视觉辨别的模型：**贝叶斯阅读器**（The Bayesian Reader，Norris, 2006, 2009）。在该理论中，理解者以固定速率从知觉系统接收含噪视觉信息样本，其目标是以尽可能快的速度把词识别到某个固定的确定性程度。按贝叶斯原则，正确的做法是先把对词身份的信念设定为匹配其出现的先验概率——即可预测性；随后每当一个输入样本到达，乘入新样本的似然并重新归一化来更新信念。当信念达到某个阈值时，即宣告词被识别。变换到对数概率空间后，这一乘法变成加法，信念更新过程于是成为一个随机游走：平均而言每个样本使正确词的对数后验概率以一个近乎恒定的步长增加。到达词真实身份阈值前的期望步数——从而期望时间——与词先验概率的对数**线性**相关；因此在该模型中，识别一个词所需时间与其对数可预测性成比例（Carpenter & Williams, 1995）。

### 高度增量加工（预测：对数）

这里我们引入第二个预测词概率与理解时间之间对数关系的理论。事实上我们证明：若加工"足够增量"，这种关系几乎**必然**产生。

我们的出发点是一个观察：就我们所能确定的而言，在已研究过的每一任务与每一物种中，可预测性更高的刺激都被更高效地加工（如 Carpenter & Williams, 1995; Froehlich, Herbranson, Loper, Wood, & Shimp, 2004; Janssen & Shadlen, 2005; Pang, Merkel, Egeth, & Olton, 1992）。我们将此视为证据：存在**领域无关的机制**，可预测性经由它们调节认知加工的效率；并假设词可预测性与阅读时间之间的关系，正是这些影响语言加工的机制所致，而非某种语言理解特有的机制（Smith & Levy, 2008）。（当然，产生特定词预期的过程本身对语言结构与用法高度敏感；这里我们只谈把预期与阅读时间联系起来的机制。）仅这一假设并不提示任何具体的定量关系。但若这是一般化的可预测性效应的一个实例——任何刺激的加工时间都对该刺激的可预测性 P(stimulus|context) 敏感——那么我们需要问：什么构成一个语言"刺激"？词是语言表征的特权单元，心理语言学理论因此倾向于假设操纵语言表征的认知机制对**单词的属性**敏感。但词果真是实时语言理解借以进行的单元吗？

本理论的第二个假设是**并非如此**：语言理解以增量方式进行——我们指的是，加工一个词涉及加工一串**亚词片段**（sub-word fragments，Tanenhaus et al., 1995）。在听觉理解中这已是确立的事实：语音随时间展开，若说话者说出 candy，听者的语言处理器会非常乐意在听到 /-di/ 之前就开始加工起始的 /kæn-/（Tanenhaus et al., 1995）。在阅读中，亚词层面的增量性确立程度较低，但可能涉及语音重编码（phonological recoding）之后的同一过程（Frost, 1998），或者涉及以不同潜伏期到达、依序加工的多个视觉特征（Morton, 1969）。（注意这并不要求特征到达的顺序与词内字母的从左到右顺序一致。）

把这两个假设放在一起，我们有：**每个片段的加工时间取决于该片段的可预测性**。进一步，我们假设对每个片段的预测考虑了先前的片段，且加工两串片段所需的总时间等于加工第一串所需时间加上加工第二串所需时间。若片段以严格串行方式加工，这些条件平凡满足；但这不是必要条件——例如相邻片段的加工在时间上重叠、但共享一个有限计算资源池的模型也满足（更高并行度导致更慢的整体加工）。这类似于一个观察：尽管相邻词的加工可能有重叠（即溢出效应），读多个词仍比读一个词花更长时间。

在该模型中，词本身的可预测性对其阅读时间**没有直接效应**；不可预测的词只是因为包含不可预测的片段而需更久加工。这似乎使理论难以检验，因为实验上我们只能测量词可预测性与词阅读时间，而非片段可预测性与片段阅读时间。所幸，片段层面的效应会在词层面产生特征性模式。这源于可预测性与频率的又一差异：就频率而言，片段频率与词频率之间没有必然关系——一个词可以罕见而不含任何罕见音节；真正的词频效应必须来自整词加工。相反，概率公理规定：**词的语境条件可预测性是其各部分语境条件可预测性之积**。

更形式化地，取一个条件概率为 p_word 的词，它由条件概率分别为 p_1, …, p_k 的 k 个片段组成。（例如，若 candy 加工为 /kæn-/、/-di/，则 k = 2；加工为 /k-/、/-æ-/、/-n-/、/-d-/、/-i/ 则 k = 5；真正连续地加工则 k = ∞。）令 f(x) 为给出概率为 x 的片段所需加工时间的函数（我们假设存在对一切片段类型统一的单一 f）。则只看依赖于可预测性的那部分加工时间，我们有两条等式：

> Σᵢ f(pᵢ) = T(词的加工时间)，且 p_1 × p_2 × … × p_k = p_word

（**译注**：原文此处为两条展示"片段时间之和 = 词时间"与"片段概率之积 = 词概率"的排版公式，文本提取不可见；按上下文补全，准确形式以原文为准。）

这些等式让我们可以模拟不同 p_word、k、f(x) 与 p_1, …, p_k 的选择所导致的总加工时间。图 2 给出了此类模拟的结果，并揭示出一个规律：随着 k 增大，总加工时间越来越近似为词可预测性 p_word 的**对数函数**：

> T(p_word) ≈ −θ log p_word

（θ 为任意缩放参数。）归根结底，这一模式源于上述等式中**概率相乘、时间相加**的事实。若我们设 f(x) = −θ log x，则上述近似对一切 k 都**精确成立**，因为对数把积变成和。这使得对数成为这一过程的唯一不动点（fixed point），其他 f(x) 的选择都随 k 增大收敛于此。（证明见附录 A。）

我们当然不是暗示大脑真的在计算任何极限；大概每个被读的词都适用某个特定的 f(x) 与 k。但上述分析意味着：只要 k 足够大——即加工"高度增量"——我们就接近极限，f(x) 的选择细节或词内概率分布对观察到的整词阅读时间影响极小。**对数的阅读时间曲线近乎必然地——并且或许是附带现象式地（epiphenomenally）——产生于用粗粒度的整词测量去考察一组细粒度亚词过程，其中每一过程都对可预测性敏感。**

### 均匀信息密度（预测：超对数）

均匀信息密度（uniform information density, UID）效应指：说话者似乎使用各种策略延长或缩短话语的各部分，使单位时间的平均可预测性（以比特度量）大致恒定（Aylett & Turk, 2004; Genzel & Charniak, 2002; Jaeger, 2010; Piantadosi, Tily, & Gibson, 2011）。Levy and Jaeger (2007) 提出这一模式的一个可能来源是**受众设计**（audience design）策略：若低可预测性词诱发的理解难度增长快于对数，那么在把固定信息量分布于话语的所有方式中，最贴合 UID 原则的那种也产生最低的总理解难度。直观上，这是因为对超对数的难度曲线（图 1），不可预期性的峰值产生**不成比例的**难度，无法被相邻的同等大小的谷值抵消。因此该机制的逻辑是：若产出者试图使其话语易于理解，且可预测性对理解时间有超对数效应，则产出者应遵循 UID 原则。实证推理的逻辑则反过来：产出者在许多场合确实遵循 UID 原则，其中必有原因，所以我们应倾向于预期可预测性与阅读时间之间存在超对数关系；而若确实找到，将为 UID 效应的这一解释提供进一步支持。

---

## 材料与方法

准确评估词可预测性效应的形状，需要大量数据点均匀分布于宽范围的可预测性取值。此类数据的可获得性此前受制于补空数据收集的难度与成本，其分析则受制于因子设计的采用。我们方法的三方面使我们得以克服这些挑战。**第一**，不依赖补空，我们用在大语料上训练的最先进计算语言模型来估计词概率。虽然无疑比精心规范化的补空测量更含噪，这使我们能在超大刺激集上估计相对意外词的可预测性，从而以规模弥补噪声增加。其他心理语言学研究也用过此类计算方法（Demberg & Keller, 2008; Roark et al., 2009; Boston, Hale, Kliegl, Patil, & Vasishth, 2008）；主要差别在于我们的语言模型被选择来提供尽力而为的广覆盖词概率估计，而非代理任何特定心理语言学理论（Frank & Bod, 2011）或为特定语法结构给出高质量估计（Levy, 2008）。**第二**，我们避开因子方法，改用为测量非线性曲线形状设计的样条回归技术（Wood, 2006）。（该技术此前在心理语言学数据上的应用见 Baayen, 2010b。）这还使我们能**事后**控制混淆（如词频），从而能用相对自然的文本而非精心规范化的句子分析大刺激集。**最后**，回归的采用使我们能直接询问：在控制了词 n+1 的概率之后，词 n 的概率如何影响词 n+1 的阅读时间。这通过控制频率、可预测性等的词间相关性来降低混淆。更重要的是，它给了我们测量**溢出效应**（spillover effects，Mitchell, 1984; Rayner, 1998）的新而有力的方式，让我们更好地捕捉可预测性的全部效应，同时洞见其时间进程。

### 眼动追踪

**首遍注视时长**（first-pass gaze durations，Rayner, 1998）提取自 Dundee 语料库的英语部分（Kennedy, Hill, & Pynte, 2003），该库记录了 10 名母语者各阅读 51,502 词的英国报纸文本的眼动。此前工作（Demberg & Keller, 2008; Frank & Bod, 2011; Kennedy, Pynte, Murray, & Paul, in press）已在该语料库中报告可预测性效应，但未考察曲线形状。

### 自定步速阅读

**移动窗口自定步速阅读时间**（moving-window self-paced reading times，Just, Carpenter, & Woolley, 1982）测量自 35 名 UCSD 本科生母语者，每人阅读取自美国英语 Brown 语料库的短文（292–902 词；每名参与者总计 2860–4999 词，平均 3912）。在该范式中，参与者必须按键逐词揭示，记录按键之间的时间间隔。3 名理解题成绩处于机遇水平的参与者被排除。

### 概率估计

**插值修正 Kneser-Ney 三元词概率**（interpolated modified Kneser-Ney trigram word probabilities，Kneser & Ney, 1995; Chen & Goodman, 1998）使用 SRILM v1.5.7（Stolcke, 2002）从英国国家语料库（BNC Consortium, 2001）估计，并与一个条件二元缓存（conditional bigram cache，Goodman, 2001）结合。自定步速阅读分析使用 VARCON（Atkinson, 2004）对英式/美式拼写差异做了调整。我们选择此模型的首要考量是最大化 Frank and Bod (2011) 所称的"语言准确性"（linguistic accuracy），即模型在语料中准确预测词的能力（困惑度），而不考虑行为数据。我们当然不主张该模型是人类理解系统如何做预测的合适理论。但只要我们的模型与大脑都在试图达成语言准确性，它们就应得到数值上相似的估计（另见 Fossum & Levy, 2012），而这里的分析只依赖于我们估计的概率作为真实主观概率的准确统计代理。

一个可能的不准确来源是：实践中我们的模型主要依赖**局部语境**估计可预测性；在这方面它类似于此前研究的转移概率（Demberg & Keller, 2008; Frisson, Rayner, & Pickering, 2005; McDonald & Shillcock, 2003a, 2003b），尽管我们用了更大的局部语境和精致得多的估计程序。此外，模型中的二元缓存部分越出局部语境，对整个刺激文本中重复提及的词和短语创造增强的预期。尽管如此，仍有由句法、语义等诱发的各种**长距离依赖**是该模型只能不完美捕捉的——这与人类不同，人类一般对这类长距离依赖敏感。虽然这种敏感性对人类预期生成的理论极为重要，但只要这些依赖不对我们刺激中大部分词的期望数值量级产生大而系统的效应，就不影响这里的分析——这看起来不太可能。计算语言学的丰富经验确认：在像我们这样的无限制领域文本上达成高语言准确性，局部语境模型在经验上优于基于句法的模型。这提示：尽管远距语境可对某些词的可预测性有大影响，实践中通常不会；平均而言局部语境是词可预测性最可靠的线索。因此我们的估计虽有时含噪，总体上应充当准确的统计代理。最重要的是，没有任何明确理由表明这一语言模型的选择会使曲线形状结果偏向任何特定方向。

### 曲线估计

我们用 mgcv v1.6-2（Wood, 2004, 2006），以词对数概率的**惩罚三次样条函数**（penalized cubic splines，20 自由度）预测阅读时间。作为控制变量，我们加入了文本位置的样条函数、正字法词长与对数频率之间的二维张量样条交互，以及指示参与者身份的因子和（仅眼动追踪）前一词是否被注视的因子。（其依据是初步分析：可预测性与频率或词长的交互弱或不存在，但频率与词长的交互显著——与此前发现一致（Kliegl et al., 2006; Pollatsek, Juhasz, Reichle, Machacek, & Rayner, 2008）。）为捕捉溢出，直至并包含当前词的 M 词窗口内每个词的对数频率/词长交互项与概率项都被纳入，M 依经验选择以捕捉各数据集中呈现的效应（眼动追踪：M = 2；自定步速阅读：M = 4）。分析了除下列之外的所有词：行首或行尾的词、窗口内某词不在英国国家语料库中、与标点相邻或含数字的词。眼动追踪分析排除未被注视的词；自定步速阅读分析排除离群值（阅读时间 <80 ms、>1500 ms、或高于参与者特定均值 4 个标准差以上）。眼动追踪：N = 166,522；自定步速阅读：N = 51,552。拟合采用（惩罚）最小二乘；置信区间通过对参与者和参与者内案例双重自助法（bootstrap）估计，并使用 mgcv 拟合器的 weights 参数避免在其内部交叉验证例程中跨折复制数据。（此方法考虑了被试随机效应；关于这些分析中项目随机效应的讨论见附录 B。）所有报告结果对样条基的选择、最小二乘估计与带重尾（伽马分布）误差假设的极大似然估计之别、以及更大溢出窗口（增大 M）的选择均稳健；惩罚样条回归在此情境下的进一步验证见附录 C。

---

## 结果

图 3 展示了词 w 的概率如何影响 w 及其紧随各词（溢出区域）的阅读时间。两个数据集呈现显著的**时间进程差异**。眼动追踪中，效应立即开始并延伸到下一词，但在更下游的词上看不到。自定步速阅读中，效应直到后继词才开始，持续到第三个后继词。尽管如此，若把这些曲线相加来求得某个不可预测词造成的**总减速**（图 4），我们发现效应量近乎相同。这提示这些任务涉及相似的加工，只是该加工相对扫视与按键在时间上的分布不同。

关键在于，图 4 清楚表明：**词可预测性与阅读时间的关系在至少六个数量级的概率上确实是对数的**。（更低概率的项存在，但没有多到足以在没有更大数据集的情况下可靠估计曲线形状；完整 x 轴的图见在线补充材料。）

图 4 中几乎没有超对数性的视觉证据。为更正式地检验这一点，我们重跑上述模型拟合，但这次用对数概率的线性与二次函数代替任意样条（保留相同的控制变量）。二次项的正 β 系数将指示超对数曲线。我们没有发现任何二次成分的支持，无论正负（眼动追踪：总 β = −0.05，95% CI = (−0.45, 0.37)，单尾 p = 0.59；自定步速阅读：总 β = 0.04，95% CI = (−0.90, 1.07)，单尾 p = 0.46；统计量经自助法）。

对 Dundee 语料库，数据足以拟合参与者特定模型；这些分析的结果见图 5。**十名参与者中的九名显示出清晰的对数概率效应，且全部整体为线性形状**。Brown 自定步速阅读语料库的个体参与者数据不足以进行参与者特定分析。

---

## 讨论

语境中词理解的**可预测性效应在至少六个数量级的估计可预测性上呈现规则的对数形式**。这一发现兼具实践与理论后果。

实践上，几乎任何对语言结构的操作都可能影响可预测性。因此它是多数心理语言学研究的潜在混淆，而知晓这一混淆的定量形式使我们能更好地控制它。这一非线性非常严重——见图 6。当词可预测性作为回归分析中的协变量时，应做对数变换；在条件间平均可预测性匹配的因子设计中，应匹配的是**对数可预测性**而非原始可预测性。由于词在给定语境中对数可预测性估计的不确定性随可预测性降低而增长，这在实践中还意味着：很难从补空规范中以置信度断言两组词/语境对在"对实时理解行为真正要紧的意义上"同样不可预测。例如，真实概率为 10⁻² 的词，其行为更像真实概率为 1 的词，而不像真实概率为 10⁻⁶ 的词——然而这三者在补空中最可能分别被测为 0%、100% 与 0%。**我们的结果表明：不存在"意外词"这种东西；只有更被预期与更不被预期的词。**

### 预期加工与整合之争

我们的结果关系到一场理论争论：可预测性效应究竟来自对特定词的**预期性预激活**（anticipatory pre-activation），还是来自把词整合进某种更大语义语境时产生的**事后效应**。**整合难度**解释（integration difficulty account；Brown & Hagoort, 1993; Foss, 1982; Hagoort, Baggio, & Willems, 2009; Hess, Foss, & Carroll, 1995; Traxler & Foss, 2000）主张可预测性本身不影响理解难度，而是可预测性高的词恰好与先前语境更相关，而与先前语境更相关的词也更容易做语义整合。例如，加工例 (1)(2) 中的 play 大概要求我们建构两种不同情境的表征：一个涉及我弟弟在屋里玩，另一个涉及孩子们在外面玩。若后者更易建构，则 play 在 (2) 中应读得更快。关键在于，在该解释下，可预测性效应直到理解系统遇到实际词**之后**才出现；可能看起来有可预测性效应，但不源自任何预测性的认知过程。另一方面，**预期加工**解释（anticipatory processing account）主张可预测性效应确实源自某种预测性加工——它依赖于即将到来的词的身份，却发生在这个词身份已知**之前**（DeLong et al., 2005; Van Berkum et al., 2005）。我们的结果对这两种解释都构成挑战。

可预测性一般而言会与语义整合难度相关，这看似合理，那么实证研究中的可预测性表观效应是否其实源于这一混淆？但这一相关是否紧密到能解释我们的结果？直观上，我们预期这些度量在某些情形相似、在另一些情形分离。例如，产出者避免说语境中过于显然的事，于是显然事实的陈述大概同时具有低整合难度与低可预测性；类似地，语义内容相近的句法备选项大概产生相近的整合难度，但可预测性可能天差地别。我们的结果没有排除整合难度解释，但鉴于我们发现的精确且法则般的关系，该解释面临的挑战变成：**为什么整合难度会随可预测性的对数以定量精确的方式变化？**

预期加工解释避开了这一困难，因为预测性加工为何对可预测性本身敏感是显然的：若你想在真正遇到词之前就以某种方式开始加工它们，那么给定可得信息下词的出现概率 P(w|C) 可作为决定哪些词应接受此类加工、接受到何种程度的有用指南。（对比词已遇到之后的情形：那时它曾经多可预测似乎基本无关紧要。）它还有其他诱人性质。它有独立动机：有充足的独立证据表明理解系统至少在某些情境下预期即将到来的材料（Altmann & Kamide, 1999; DeLong et al., 2005; Kamide et al., 2003; Knoeferle et al., 2005; Van Berkum et al., 2005; Wicha et al., 2003）。而且它为"可预测性差异产生阅读时间差异"提供了显然的理由（可预测性更高的词将获得更多预期性加工，从而需要更少事后加工）。

然而，预期加工思想最直白的实例化即我们在上文形式化的"简单猜测"模型，它预测可预测性的**线性**效应。我们的结果清楚排除了这一点。更一般地，出于同样原因，这些结果与任何同时假设 (a) 阅读时间的可预测性效应来自词实际出现**之前**的加工，且 (b) 理解系统任一时刻只能对**少量词**（相对于词典规模）施加此类加工的理论不相容。当这样的模型遇到概率 <10⁻⁵ 的词时，它几乎从未对之形成任何预期——然而观察到的效应在对数概率的这一区域与其他任何区域**同样强**。概率 10⁻⁶ 与 10⁻⁵ 的词之间的阅读时间差异，与概率 10⁻² 与 10⁻¹ 的词之间的差异一样大。因此我们必须拒绝 (a) 或 (b)。整合难度解释拒绝 (a)。若我们想保留这些数据的预期加工解释，就必须转而拒绝 (b)，构建预期**不**采取简单猜测形式的理论；理解系统必须能够**以定量分级的方式同时预激活其词典的大部分**（Smith & Levy, 2008）。

还有一种可能性：预期性加工所指向的不是词而是**词片段**，这将使该解释与我们这里提出的增量加工理论相一致（后者以存在某种联结可预测性与加工时间的机制为前提，专注于解释所得曲线形状），同时潜在降低对并行预激活的需求（例如，潜在的即将到来的音位远少于潜在的即将到来的词）。

### 对 UID 的后果

我们的结果不支持 Levy and Jaeger (2007) 提出的均匀信息密度效应的受众设计解释，该解释要求对数概率（惊异度）与加工难度之间的**超线性**关系。我们未发现偏离纯对数曲线的任何证据——在他们的分析下，这将提示整体受众理解时间完全不受信息密度均匀与否的影响。然而这不必排除其他形式的受众设计可能促动 UID 原则。例如，若言语一贯产出得比能被理解的速度更快，最终将变得不可理解，这给了产出者在困难内容上放慢、让理解者跟上的激励。就可预测性相关难度而言，遵循这一策略的产出者最终将遵循 UID 原则——尽管在这一修正解释下，信息密度更局部的变化是可接受的。原理论预测信息密度应在个体加工片段的时间尺度上被优化；而这里要紧的只是在足以避免超载理解者工作记忆的时间尺度上的均匀性。

### 贝叶斯阅读器与增量加工解释之对比

有两个理论预测我们发现的精确对数效应：贝叶斯阅读器（Norris, 2006, 2009）与增量加工解释。二者都在图 4 中获得支持，但对效应的**时间进程**做出不同预测（图 3）。在原初表述的贝叶斯阅读器模型中，可预测性影响眼睛需要从每个词收集多少视觉信息。这在自定步速阅读（一次只显示一个词）中做出清晰预测：既然无法从已消失的词收集知觉输入，模型预期词的可预测性只影响**该词本身**的观看时间，没有溢出效应。然而图 3b 显示了恰好相反的模式：对词本身几乎没有效应，却有大的溢出效应。我们或许可以付出一些理论简洁性的代价来克服这一困难，办法是假定噪声瓶颈不在视觉知觉本身，而在更晚的某个时刻——词身份必须在两个由噪声信道连接的内部加工阶段之间传递之处。这样的机制能否产生分布在如此宽时间跨度（2–3 词）上的减速，还需进一步分析。

相比之下，增量加工解释基于这样的假设：可预测性影响的不是知觉，而是**一般认知加工的速度**。因此在该解释下，我们预期在词汇相关加工发生的每一时刻都看到可预测性效应。既然溢出效应在心理语言学文献中一贯出现，该模型做出与贝叶斯阅读器相反的预测——可预测性效应不应局限于词实际可见的期间——这正是我们的发现。虽然这一预测不算出人意料，它确实使该模型成为**现存唯一能直接解释我们完整结果模式的模型**。而这一模型若正确，则引出一系列新问题。最显然的是：联结可预测性与加工时间的真实底层函数 f(x) 形式为何？它是任意的、特异的、比如在个体间变化的函数，还是有某种规律性？若有，是什么？回答这需要其他方法学，因为逐词阅读时间对给出多少洞见而言太粗粒度了。理论上更有兴味的是 k 的取值——增量加工的**粒度**；更大的 k 对应处理器在更细粒度、或许甚至真正连续的输入块上进行操作（McClelland & Elman, 1986; Spivey, 2007）。虽然这些新结果没有给出 k 的直接知识，但考虑到大多数可能的函数不是对数，且图 2 表明对某些可能的函数需要相当大的 k（≫10）才能产生我们观察到的近对数曲线形状。如此高的增量程度，超过了视觉世界范式（Tanenhaus et al., 1995）已确立的语音信号增量加工，也当然超过了阅读中已观察到的其他一切。这些结果与模型一起，或许初步而诱人地一瞥了一个比迄今为止暴露于实验视野更细粒度的语言处理器。其他允许更细致测量加工时间进程的方法——如 EEG/MEG、鼠标追踪（Spivey, Grosjean, & Knoblich, 2005）或眼动的风险函数分析（hazard function analysis，Feng, 2009）——可能在此方向上产生进一步洞见。

### 惊异度作为因果瓶颈

最后，这些结果证实：所有阅读时间可预测性效应都经由**词汇可预测性**中介是可信的，符合惊异度理论的因果瓶颈假设。自 Shannon 量化英语比特率的奠基工作（Shannon, 1951）以来，信息论取向的语言研究就认识到：语言中呈现的一切分层预测信息——句法、语义、语用等等——必然最终落实为对**给定语境中哪个具体词会出现**的预测；且以比特度量时，每一相继层面的预期以简单的**可加**方式自然结合。这由引言中的例子说明：词 who 携带的总比特数，等于"关系从句在语境 C 中出现"所对应的比特数加上"引入该关系从句的具体词是 who"所对应的比特数之和。我们目前的结果揭示：**比特也是母语者增量语言理解中一般所需加工时间的正确计量单位**；词汇可预测性的对数效应既蕴含又收编了转移概率、句法可预测性、语义可预测性等等的对数效应，使我们能把这些表面离散的效应解释为经由单一统一机制产生。借助当代语言结构的概率模型，我们能测量各种抽象语言结构携带的比特数；于是，它们对增量语言理解所需时间的贡献，以此共同通货被研究并定量化的道路就此铺就。

---

## 补充材料

参见 PubMed Central 网页版。

## 致谢

本工作部分受 NSF 基金 0953870 与 NIH 基金 HD065829（资助 R.L.）、NIH 基金 T32-DC000041（语言研究中心）、NIH 基金 T32-MH20002（神经计算研究所）、陆军研究实验室认知与神经工效学协作技术联盟的资助，以及欧盟委员会通过 EU 认知系统项目 Xperience（FP7-ICT-270273）的资助。我们感谢：H. Lu 与 N. Katz 协助收集自定步速阅读数据；V. Ferreira、T. F. Jaeger、R. Kliegl、M. Kutas、E. H. Levy、E. Mukamel 与 K. Rayner 对手稿的评论。

---

## 附录 A

正文中我们声称：若以下两条等式成立（片段时间之和、片段概率之积——见正文），则当 k 趋于无穷时，总加工时间将成为 p_word 对数的越来越近的近似。这里我们把这一声称形式化并给出证明。

首先，我们需要一种方式谈论 k 增大时的 p_i 值。假设我们有一列越来越长的向量 (p_1, …, p_k)_k，k = 1, 2, …。把第 k 个向量的第 i 个元素写作 p_{i,k}，1 ≤ i ≤ k。如上，我们要求对一切 k 有 p_{1,k} × … × p_{k,k} = p_word。但我们不要求 p_{i,k} 与 p_{i+1,k} 之间有任何必然关系；即便每个新向量与前一个完全不同，我们的结果仍成立。我们确实需要的是一个避免退化行为的条件。我们要避免的是这样的序列：所有不确定性始终局限于单一片段。因此我们要求：**当 k 增大时，最意外片段的概率趋于 1**（即 max_i [−log p_{i,k}] → 0）。这迫使词的总不确定性分布于越来越多的片段上。

接下来考虑 f(x)。为方便起见假设 f(1) = 0。若不然，减去常数 c 即可，这不改变 f(x) 的形状。这会使总加工时间曲线上下平移 k × c 个单位，但只影响基线阅读时间，不影响曲线形状。为避免退化行为，我们还假设 f(x) 的导数在 x = 1 处有定义。该导数将扮演重要角色，我们给它命名：f′(1) = −θ。

给定这些条件，我们希望证明：当 k → ∞ 时，Σᵢ f(p_{i,k}) ≈ −θ log p_word。

做变量代换后处理会更容易。令 h_i,k = log p_{i,k}（≤ 0），并令 g(h) = f(e^h)。代入上述假设，我们有：给定 Σᵢ h_{i,k} = log p_word，希望证明 Σᵢ g(h_{i,k}) ≈ −θ log p_word。

注意由于 Σᵢ h_{i,k} = log p_word 对一切 k 成立，我们的结果若 g(h) 是线性函数 g(h) = −θh 即告成立。**证明的思路是：用导数把 g(h) 在 0 附近近似为线性函数。**这就够了，因为随着 k 增大，各 h_{i,k} 值趋近 0。

更形式化地，从导数的定义回想起：

> g(h) = g(0) + g′(0)·h + o(h)，其中 g(0) = f(1) = 0，g′(0) = e^0·f′(e^0) = f′(1) = −θ。

因此，对任意 ε > 0，存在 δ > 0 使得对一切 h ∈ (−δ, 0)：

> |g(h) − (−θh)| ≤ ε·|h|

即对 h ∈ (−δ, 0)，g(h) 以斜率 −θ ± ε 近似线性。

现在，对足够大的 k，可保证 p_{i,k} ∈ (e^{−δ}, 1]，即 h_{i,k} ∈ (−δ, 0]。于是对这样的 k，可以推断 Σᵢ g(h_{i,k}) 被

> −θ·Σᵢ h_{i,k} ± ε·Σᵢ |h_{i,k}| = −θ log p_word ± ε·|log p_word|

所界定（利用了避免退化的条件使 Σᵢ|h_{i,k}| 保持与 |log p_word| 同阶——最意外片段趋于必然，其余片段的贡献受控）。也就是说，我们总可以选取 k 以保证 Σᵢ f(p_{i,k}) 任意接近 −θ log p_word。证毕。

（**译注**：附录 A 在 PDF 中的若干中间式为排版公式，文本提取不可见；上文按证明逻辑以标准形式补全，逐式核对请以原文为准。）

## 附录 B：我们分析中项目效应的讨论

在心理语言学之内的零假设显著性检验中，人们广泛认识到：必须考虑个体与实验项目之间与因变量相关的特异差异——包括总体倾向与对心理变量的敏感性——因为它们破坏了非分层（"扁平"）回归模型中隐含的条件独立性假设。这一问题正是重复测量 ANOVA 与混合效应回归模型中使用"按被试"与"按项目"随机效应的动机（Clark, 1973; Baayen, Davidson, & Bates, 2008a；另见 Barr, Levy, Scheepers, and Tily, 2013 针对此问题的具体讨论）。上述分析使用的分层自助程序（先对参与者聚类、再对每名参与者内的观测）考虑了我们数据中的按被试聚类结构，但未考虑下述事实带来的聚类结构：我们的数据包含对给定 [词, 语境] 配对的多次测量——即所谓项目随机效应。在此视角下，词概率的理论关键效应是"**项目间**"而非"项目内"的，因为给定 [词, 语境] 对在我们的语言模型中总有相同的条件概率；因此对项目随机效应建模的合理方式是：假定给定 [词, 语境] 对在潜在参与者群体上的假想"平均"阅读时间，偏离其他成分预测值一个从某零均值分布中抽取的因子 b_w。这在混合效应模型文献中称为**项目随机截距**（item random intercept，Baayen et al., 2008a）。值得仔细考虑：若底层生成过程中存在不可忽略方差的项目随机截距，我们省略它们会如何影响所得结果：

1. 省略可能在概率/时间关系的参数形式上诱发过度自信，人为收窄我们的置信区间；
2. 省略可能诱使非参数模型过拟合偏离真实底层概率/阅读时间函数的任意小偏差——因为紧密匹配特定 [词, 语境] 对的观测平均阅读时间会产生虚高的交叉验证得分，导致选择过小的惩罚项。

前者可能导致对推断效应量与形状的 unjustified 过度自信；后者的影响至多使我们**更不可能**获得干净的线性效应形状。既然我们在两个数据集中都获得了近乎完美的线性效应形状，主要担心的是两种可能性中的 (1)。

我们首先证明：当假定词对数概率的效应为线性时，即便计入交叉的被试与项目随机效应，其效应也高度显著。对 Brown 与 Dundee 两个数据集，我们对阅读时间拟合参数化线性混合效应模型（Baayen, Davidson, & Bates, 2008b）。固定效应纳入主分析所用除参与者身份外的全部预测变量，且以线性效应替换一切样条。随机效应结构包括：(i) 词例的随机截距，(ii) 所有作为固定效应引入的词概率测量的随机被试斜率，允许一切相关（Barr et al. (2013) 意义上的"最大化"随机效应结构）。模型用 lme4 包（Bates, Maechler, & Bolker, 2011）以（无限制）极大似然估计拟合。与非参数分析的发现一致，这些分析发现词对数概率的线性效应在除 Brown 自定步速阅读数据集的当前词情形外的所有情形中高度显著（Dundee：当前词 ∣t∣ = 2.88，回退一词 ∣t∣ = 5.59；Brown：当前词 ∣t∣ = 1.35，回退一词 ∣t∣ = 4.83，回退两词 ∣t∣ = 3.68，回退三词 ∣t∣ = 3.13）。

此外，我们对每个数据集做了"按项目"分析：计算每个词例（跨被试聚合）的平均阅读时间，然后对每个数据集拟合我们的非参数模型。（对眼动追踪数据集，这意味着舍弃前一词是否被注视的预测变量。）结果见图 B1 与 B2；我们再次在词对数概率上恢复出线性的阅读时间效应。与此前结果的主要差异是：图 B2 中自定步速阅读的效应看起来比眼动追踪的更强。若属实，这可能是我们从眼动追踪分析中排除未注视词的人为产物。

## 附录 C：惩罚样条回归的验证

mgcv 所实现的惩罚样条回归（Wood, 2004, 2006）是估计未知非线性关系的有力而有原则的技术。为拟合近乎任意的平滑曲线，它使用高维样条基；为避免困扰此类高维模型的过拟合，它把标准极大似然准则与一个曲率惩罚项结合，使回归偏向"更不wiggle"（更平滑）的曲线。关键在于，置于似然项（试图跟随数据）与惩罚项（试图使曲线更平滑更接近直线）之上的相对权重由交叉验证确定。因此理论上，该方法拟合的曲线只应在有助于更好匹配描述底层现象的真实曲线的限度内偏向平滑。

但我们关键的实证发现是这样一个拟合产生了一条直线，因此审慎起见应验证这不是惩罚引入的人为产物。我们于是重复分析，但用两种不同方法消除这一潜在偏倚。

**第一**，我们跑相同的模型拟合，但以原始概率代替对数概率输入；此时我们预测样条将试图形成陡峭的对数曲线（因为我们相信那是真实的底层关系），而惩罚推向线性关系（图 1）。不出所料，mgcv 的算法选择施加了非常小的惩罚权重（比原分析中所选相应权重小 65 至 64000 倍），这进而允许所得样条拟合形成高度非线性、近似对数、围绕底层趋势有可观局部变化的曲线（图 C1b；注意虽然拟合用原始概率进行，我们把结果对照对数概率作图以便与其他拟合比较）。

**第二**，我们拟合原模型，但干脆禁用惩罚（即用标准最小二乘）；这产生了相似结果（图 C1c）。三个模型于是一致认为底层关系近似为对数。

最后，我们想确认在模型 与 中看到的对该趋势的局部非线性偏差源于过拟合而非真实效应。我们通过对三个模型做 1000 折交叉验证来验证，并发现在两个数据集中，原惩罚模型（图 C1a）在留出数据上取得最高对数似然。（在上述"按项目"数据集上对惩罚模型与其他模型做交叉验证得到相似结果，未展示。）于是我们得出结论：在我们数据的极限内，词概率与加工时间之间的底层关系确实是对数的。

---

## 参考文献

Adelman JS, Brown GDA, Quesada JF. Contextual diversity, not word frequency, determines word-naming and lexical decision times. Psychological Science. 2006; 17(9):814–823.
Altmann GTM, Kamide Y. Incremental interpretation at verbs: restricting the domain of subsequent reference. Cognition. 1999; 73(3):247–264.
Atkinson, K. The VARCON database, version 4.1. 2004. Retrieved from http://wordlist.sourceforge.net/
Aylett M, Turk A. The smooth signal redundancy hypothesis: A functional explanation for relationships between redundancy, prosodic prominence, and duration in spontaneous speech. Language & Speech. 2004; 47(1):31–56.
Baayen RH. Demythologizing the word frequency effect: A discriminative learning perspective. The mental lexicon. 2010a; 5(3):436–461.
Baayen, RH. The directed compound graph of English: an exploration of lexical connectivity and its processing consequences. In: Olsen, S., editor. New impulses in word-formation. Vol. 17. Buske; Hamburg: 2010b. p. 383-402.
Baayen RH, Davidson DJ, Bates DM. Mixed-effects modeling with crossed random effects for subjects and items. Journal of Memory and Language. 2008a; 59(4):390–412.
Baayen RH, Davidson DJ, Bates DM. Mixed-effects modeling with crossed random effects for subjects and items. Journal of Memory and Language. 2008b; 59(4):390–412.
Bar M. Predictions: a universal principle in the operation of the human brain. Philosophical Transactions of the Royal Society B: Biological Sciences. 2009; 364(1521):1181–1182.
Barr DJ, Levy R, Scheepers C, Tily HJ. Random effects structure for confirmatory hypothesis testing: Keep it maximal. Journal of Memory and Language. 2013; 68(3):255–278.
Bates D, Maechler M, Bolker B. lme4: Linear mixed-effects models using S4 classes [Computer software]. 2011 (R package version 0.999375-42).
BNC Consortium. (version 2, BNC World) [Text corpus]. The British National Corpus. 2001.
Boston MF, Hale J, Kliegl R, Patil U, Vasishth S. Parsing costs as predictors of reading difficulty: An evaluation using the Potsdam Sentence Corpus. Journal of Eye Movement Research. 2008; 2:1–12.
Brown C, Hagoort P. The processing nature of the n400: Evidence from masked priming. Journal of Cognitive Neuroscience. 1993; 5(1):34–44.
Carpenter RHS, Williams MLL. Neural computation of log likelihood in control of saccadic eye movements. Nature. 1995; 377(6544):59–62.
Chen, SF.; Goodman, J. An empirical study of smoothing techniques for language modeling. Computer Science Group, Harvard University; Cambridge, MA: 1998. (Technical Report No. TR-10-98)
Clark HH. The language-as-fixed-effect fallacy: A critique of language statistics in psychological research. Journal of Verbal Learning and Verbal Behavior. 1973; 12:335–359.
Dahan D, Tanenhaus MK. Continuous mapping from sound to meaning in spoken-language comprehension: Immediate effects of verb-based thematic constraints. Journal of Experimental Psychology: Learning, Memory, & Cognition. 2004; 30(2):498–513.
DeLong KA, Urbach TP, Kutas M. Probabilistic word pre-activation during language comprehension inferred from electrical brain activity. Nature Neuroscience. 2005; 8:1117–1121.
Demberg V, Keller F. Data from eye-tracking corpora as evidence for theories of syntactic processing complexity. Cognition. 2008; 109(2):193–210.
Ehrlich SF, Rayner K. Contextual effects on word perception and eye movements during reading. Journal of Verbal Learning and Verbal Behavior. 1981; 20(6):641–655.
Engbert R, Nuthmann A, Richter EM, Kliegl R. SWIFT: A dynamical model of saccade generation in reading. Psychological Review. 2005; 112(4):777–813.
Federmeier KD, Kutas M. A rose by any other name: Long-term memory structure and sentence processing. Journal of Memory and Language. 1999; 41:469–495.
Feng G. Time course and hazard function: A distributional analysis of fixation duration in reading. Journal of eye movement research. 2009; 3(2):1–22.
Ferreira F, Clifton C Jr. The independence of syntactic processing. Journal of Memory and Language. 1986; 25:348–368.
Forster, K. Accessing the mental lexicon. In: Wales, RJ.; Walker, ECT., editors. New approaches to language mechanisms. North-Holland; Amsterdam: 1976. p. 257-287.
Foss DJ. A discourse on semantic priming. Cognitive Psychology. 1982; 14(4):590–607.
Fossum, V.; Levy, R. Sequential vs. hierarchical syntactic models of human incremental sentence processing. Proceedings of the 3rd workshop on cognitive modeling and computational linguistics (CMCL 2012); Montréal, Canada. 2012. p. 61-69.
Frank SL, Bod R. Insensitivity of the human sentence-processing system to hierarchical structure. Psychological Science. 2011; 22(6):829–834.
Frisson S, Rayner K, Pickering MJ. Effects of contextual predictability and transitional probability on eye movements during reading. Journal of Experimental Psychology: Learning, Memory, and Cognition. 2005; 31(5):862–877.
Froehlich AL, Herbranson WT, Loper JD, Wood DM, Shimp CP. Anticipating by pigeons depends on local statistical information in a serial response time task. Journal of Experimental Psychology: General. 2004; 133(1):31–45.
Frost R. Toward a strong phonological theory of visual word recognition: True issues and false trails. Psychological Bulletin. 1998; 123(1):71–99.
Genzel D, Charniak E. Entropy rate constancy in text. Proceedings of ACL. 2002.
Gold JI, Shadlen MN. The neural basis of decision making. Annual Reviews of Neuroscience. 2007; 30(1):535–574.
Goodman, JT. A bit of progress in language modeling, extended version. Microsoft Research; Redmond, WA: 2001. (Technical Report No. MSR-TR-2001-72)
Hagoort, P.; Baggio, G.; Willems, RM. Semantic unification. In: Gazzaniga, MS., editor. The new cognitive neurosciences. 4th ed. MIT Press; Boston, MA: 2009. p. 819-836.
Hale, J. A probabilistic Earley parser as a psycholinguistic model. Proceedings of NAACL-2001; Stroudsburg, PA. 2001. p. 159-166.
Hess DJ, Foss DJ, Carroll P. Effects of global and local context on lexical processing during language comprehension. Journal of Experimental Psychology: General. 1995; 124(1):62–82.
Howes DH, Solomon RL. Visual duration threshold as a function of word-probability. Journal of Experimental Psychology. 1951; 41:401–410.
Ilkin Z, Sturt P. Active prediction of syntactic information during sentence processing. Dialogue & Discourse. 2011; 2(1):35–58.
Jaeger TF. Redundancy and reduction: Speakers manage syntactic information density. Cognitive Psychology. 2010; 61(1):23–62.
Janssen P, Shadlen MN. A representation of the hazard rate of elapsed time in macaque area LIP. Nature Neuroscience. 2005; 8(2):234–241.
Just MA, Carpenter PA, Woolley JD. Paradigms and processes in reading comprehension. Journal of Experimental Psychology: General. 1982; 111(2):228–238.
Kamide Y, Altmann GTM, Haywood SL. The time-course of prediction in incremental sentence processing: Evidence from anticipatory eye movements. Journal of Memory and Language. 2003; 49(1):133–156.
Kamide Y, Scheepers C, Altmann GTM. Integration of syntactic and semantic information in predictive processing: Cross-linguistic evidence from german and english. Journal of Psycholinguistic Research. 2003; 32(1):37–55.
Kennedy A, Hill R, Pynte J. The Dundee corpus. Proceedings of the 12th European conference on eye movement. 2003.
Kennedy A, Pynte J, Murray WS, Paul S-A. Frequency and predictability effects in the Dundee corpus: An eye movement analysis. The Quarterly Journal of Experimental Psychology. (in press).
Kliegl R, Nuthmann A, Engbert R. Tracking the mind during reading: The influence of past, present, and future words on fixation durations. Journal of Experimental Psychology: General. 2006; 135(1):12–35.
Kneser R, Ney H. Improved backing-off for M-gram language modeling. Proc. ICASSP. 1995:181–184.
Knoeferle P, Crocker MW, Scheepers C, Pickering MJ. The influence of the immediate visual context on incremental thematic role-assignment: evidence from eye-movements in depicted events. Cognition. 2005; 95(1):95–127.
Kutas M, Federmeier KD. Thirty years and counting: Finding meaning in the N400 component of the event-related brain potential (ERP). Annual Review of Psychology. 2011; 62(1):621–647.
Kutas M, Hillyard SA. Brain potentials reflect word expectancy and semantic association during reading. Nature. 1984; 307:161–163.
Laming, DRJ. Information theory of choice-reaction times. Academic Press; London: 1968.
Lau E, Stroud C, Plesch S, Phillips C. The role of structural prediction in rapid syntactic analysis. Brain & Language. 2006; 98:74–88.
Levy R. Expectation-based syntactic comprehension. Cognition. 2008; 106:1126–1177.
Levy R, Fedorenko E, Breen M, Gibson T. The processing of extraposed structures in English. Cognition. 2012; 122(1):12–36.
Levy R, Jaeger TF. Speakers optimize information density through syntactic reduction. Advances in neural information processing systems. 2007; 19:849.
Manning, CD.; Schütze, H. Foundations of statistical natural language processing. MIT Press; 1999.
McClelland JL, Elman JL. The TRACE model of speech perception. Cognitive Psychology. 1986; 18(1):1–86.
McDonald SA, Shillcock RC. Eye movements reveal the online computation of lexical probabilities during reading. Psychological Science. 2003a; 14(6):648–652.
McDonald SA, Shillcock RC. Low-level predictive inference in reading: The influence of transitional probabilities on eye movements. Vision Research. 2003b; 43:1735–1751.
McRae K, Spivey-Knowlton MJ, Tanenhaus MK. Modeling the influence of thematic fit (and other constraints) in on-line sentence comprehension. Journal of Memory and Language. 1998; 38(3):283–312.
Mitchell, DC. An evaluation of subject-paced reading tasks and other methods for investigating immediate processes in reading. In: Kieras, DE.; Just, MA., editors. New methods in reading comprehension research. Lawrence Erlbaum Associates; Hillsdale, New Jersey: 1984.
Morrison CM, Ellis AW. Roles of word frequency and age of acquisition in word naming and lexical decision. Journal of Experimental Psychology: Learning, Memory, and Cognition. 1995; 21(1):116–133.
Morrison CM, Hirsh KW, Duggan GB. Age of acquisition, ageing, and verb production: Normative and experimental data. The Quarterly journal of experimental psychology. A, Human experimental psychology. 2003; 56(4):705–730.
Morton J. Interaction of information in word recognition. Psychological Review. 1969; 76(2):165–178.
Murray WS, Forster KI. Serial mechanisms in lexical access: The rank hypothesis. Psychological Science. 2004; 111(3):721–756.
Narayanan, S.; Jurafsky, D. A Bayesian model of human sentence processing. Nov. 2004. Retrieved from http://www.icsi.berkeley.edu/~snarayan/newcog.pdf
Ni W, Crain S, Shankweiler D. Sidestepping garden paths: Assessing the contributions of syntax, semantics and plausibility in resolving ambiguities. Language & Cognitive Processes. 1996; 11(3):283–334.
Norris D. The Bayesian reader: Explaining word recognition as an optimal Bayesian decision process. Psychological Review. 2006; 113(2):327–357.
Norris D. Putting it all together: A unified account of word recognition and reaction-time distributions. Psychological Review. 2009; 116(1):207–219.
Pang K, Merkel F, Egeth H, Olton DS. Expectancy and stimulus frequency: a comparative analysis in rats and humans. Perception & psychophysics. 1992; 51(6):607–615.
Piantadosi ST, Tily H, Gibson E. Word lengths are optimized for efficient communication. Proceedings of the National Academy of Sciences. 2011; 108(8):3526–3529.
Plaut DC, McClelland JL, Seidenberg MS, Patterson K. Understanding normal and impaired word reading: Computational principles in quasi-regular domains. Psychological Review. 1996; 103(1):56–115.
Pollatsek A, Juhasz BJ, Reichle ED, Machacek D, Rayner K. Immediate and delayed effects of word frequency and word length on eye movements in reading: A reversed delayed effect of word length. Journal of Experimental Psychology: Human Perception & Performance. 2008; 34(3):726–750.
Rayner K. Eye movements in reading and information processing: 20 years of research. Psychological Bulletin. 1998; 124(3):372–422.
Rayner K, Well AD. Effects of contextual constraint on eye movements in reading: A further examination. Psychonomic Bulletin & Review. 1996; 3(4):504–509.
Reichle ED, Pollatsek A, Fisher DL, Rayner K. Toward a model of eye movement control in reading. Psychological Review. 1998; 105(1):125–157.
Roark B, Bachrach A, Cardenas C, Pallier C. Deriving lexical and syntactic expectation-based measures for psycholinguistic modeling via incremental top-down parsing. Proceedings of the 2009 conference on empirical methods in natural language processing. 2009:324–333.
Seidenberg MS, McClelland JL. A distributed, developmental model of word recognition and naming. Psychological Review. 1989; 96(4):523–568.
Shannon CE. Prediction and entropy of printed English. Bell Systems Technical Journal. 1951; 30:50–64.
Smith, NJ.; Levy, R. Optimal processing times in reading: a formal model and empirical investigation. In: Love, BC.; McRae, K.; Sloutsky, VM., editors. Proceedings of the thirtieth annual conference of the Cognitive Science Society; Austin, TX. 2008. p. 595-600.
Spivey, MJ. The continuity of mind. Oxford University Press; New York: 2007.
Spivey MJ, Grosjean M, Knoblich G. Continuous attraction towards phonological competitors. Proceedings of the National Academy of Sciences. 2005; 102:10393–10398.
Staub A, Clifton C. Syntactic prediction in language comprehension: Evidence from either…or. Journal of Experimental Psychology: Learning, Memory, and Cognition. 2006; 32(2):425–436.
Stolcke, A. SRILM — an extensible language modeling toolkit. Proc. intl. conf. on spoken language processing. Vol. 2. Denver; 2002. p. 901-904.
Stone M. Models for choice-reaction time. Psychometrika. 1960; 25:251–260.
Tanenhaus MK, Spivey-Knowlton MJ, Eberhard KM, Sedivy JC. Integration of visual and linguistic information in spoken language comprehension. Science. 1995; 268:1632–1634.
Taylor WL. "Cloze procedure": A new tool for measuring readability. Journalism Quarterly. 1953; 30:415–433.
Traxler MJ, Foss DJ. Effects of sentence constraint on priming in natural language comprehension. Journal of Experimental Psychology: Learning, Memory, and Cognition. 2000; 26(5):1266–1282.
Van Berkum JJA, Brown CM, Zwitserlood P, Kooijman V, Hagoort P. Anticipating upcoming words in discourse: Evidence from ERPs and reading times. Learning and Memory. 2005; 31(3):443–467.
Wicha NYY, Bates EA, Moreno EM, Kutas M. Potato not pope: human brain potentials to gender expectation and agreement in spanish spoken sentences. Neuroscience Letters. 2003; 346(3):165–168.
Wood SN. Stable and efficient multiple smoothing parameter estimation for generalized additive models. Journal of the American Statistical Association. 2004; 99:673–686.
Wood, SN. Generalized additive models: An introduction with R. Chapman and Hall/CRC; Boca Raton: 2006.
Zevin JD, Seidenberg MS. Age of acquisition effects in word reading and other tasks. Journal of Memory and Language. 2002; 47(1):1–29.
Zorzi M, Houghton G, Butterworth B. Two routes or one in reading aloud? a connectionist dual-process model. Journal of Experimental Psychology: Human Perception and Performance. 1998; 24(4):1131–1161.

---

## 图注

**图 1**　可预测性效应的若干假设形式，在对数空间作图。（当然先验上还有许多其他可能形式；这里只展示文献中此前提及的。）线性效应由简单猜测模型预测。对数效应由最优视觉辨别解释（Norris, 2006）与增量加工解释（见正文）共同预测。超对数效应由均匀信息密度效应的受众设计理论（Levy & Jaeger, 2007）预测。

**图 2**　这些图展示增量加工模型不同变体导致的整词加工时间。我们考察：片段层面的线性效应（a，f(x) = −x）与倒数效应（b，f(x) = 1/x），取不同的 k 值。对 k > 1，我们还考察概率在片段间分布的两种可能：均匀分布（p_i = p_word^{1/k}，实线）或后段比前段更可预测的分布（虚线）。在所有情形中，更增量的加工（更大 k）都在词层面产生对数效应（f(p_1) + … + f(p_k) ≈ log p_word）。

**图 3**　词 n 的概率对词 n 及相继各词（溢出区域）测得的阅读时间的效应。曲线为带逐点 95% 置信区间的惩罚样条。为校正被试间变异性，我们相对"完美可预测词"的虚拟基线测量概率效应；图上零点不表示瞬时总体阅读时间。置信区间不包括概率估计中测量误差引入的不确定性。下面板显示各概率水平可得数据的比例。(a) 首遍注视时长。(b) 自定步速阅读时间。

**图 4**　把图 3 中曲线相加，可以估计一个不可预测词造成的总减速，无论减速发生在溢出区域的哪个位置。(a) 首遍注视时长。(b) 自定步速阅读时间。下面板显示各概率水平可得数据的比例。

**图 5**　为可视化个体间变异，把 Dundee 语料库总减速数据（图 4a）按参与者分别分析。语料库的参与者代号示于每幅面板右上。虚线表示自助法逐点 95% 置信区间。主曲线"wiggliness"（弯曲度）的差异部分源于 mgcv 基于 GCV 的惩罚选择中的噪声与数值不稳定性（Wood, 2004），某些情形允许过/欠拟合。即便如此，10 名参与者中 9 名显示出总体线性趋势的对数概率效应，而参与者"sg"未发现效应。

**图 6**　与图 4 相同的曲线，但此处对照原始可预测性作图以更好展示非线性的严重程度。(a) 首遍注视时长。(b) 自定步速阅读时间。下面板显示各概率水平可得数据的比例。（虽然这些图正确表明我们多数数据集中在 <0.1 范围，此处的尺度有一定误导性；两项分析都包含 >10,000 个条件概率 >0.1 的数据点。）

**图 B1**　按参与者聚合的词例平均阅读时间的"按项目"分析，展示词 n 的可预测性对词 n 及相继各词的效应。95% 置信区间由对案例自助计算。(a) 眼动追踪。(b) 自定步速阅读。

**图 B2**　"按项目"分析的总阅读时间减速（图 B1 中曲线之和）。95% 置信区间由对案例自助计算。(a) 眼动追踪。(b) 自定步速阅读。

**图 C1**　惩罚在控制过拟合中的作用。 我们原来的惩罚模型（图 4 的重复）。 与 a 相同的模型，但输入原始概率拟合，然后在对数空间作图。 与 a 相同的模型，但无惩罚拟合。上面板为首遍注视时长；下面板为自定步速阅读时间。下面板比上面板 wiggle 更多，大概源于两个数据集的相对规模；无惩罚时，较小的数据集比较大数据集允许更多过拟合。虚线为逐点 95% 置信区间。

---

## 作者要点（Highlights）

- 人类对词的阅读时间随词概率对数变化。
- 这由一个新颖的增量加工模型预测。
- 亦被一个既存的最优知觉辨别模型部分预测。

---

## 术语速查表（译者整理）

| 英文 | 中文 | 备注 |
|---|---|---|
| predictability | 可预测性 | 语境条件概率 P(w\|C) |
| frequency | 频率 | 无条件概率 P(w)，与可预测性严格区分 |
| cloze task | 补空任务 | Taylor (1953) |
| surprisal theory | 惊异度理论 | Hale 2001 / Levy 2008 |
| causal bottleneck | 因果瓶颈 | 抽象预期经由词概率作用于行为 |
| spillover effect | 溢出效应 | 词 n 的难度延迟到词 n+1… 表现 |
| first-pass gaze duration | 首遍注视时长 | 眼动指标 |
| self-paced reading (moving window) | 自定步速阅读（移动窗口） | 按键逐词揭示 |
| probability matching | 概率匹配 | 从 P(w\|C) 抽样猜测 |
| Bayesian Reader | 贝叶斯阅读器 | Norris 2006 |
| incremental processing | 增量加工 | 亚词片段逐个处理 |
| sub-word fragment | 亚词片段 | k 个片段，k→∞ 即连续 |
| uniform information density (UID) | 均匀信息密度 | 产出侧的信息均匀化 |
| audience design | 受众设计 | 为听者/读者优化话语 |
| penalized spline | 惩罚样条 | mgcv，20 d.f. |
| item random intercept | 项目随机截距 | 混合效应模型 |
| transitional probability | 转移概率 | 局部语境的近似 |
| Kneser-Ney trigram | Kneser-Ney 三元语法 | 语言模型平滑 |
| linguistic accuracy | 语言准确性 | 即低困惑度 |

### 与三项实验的关联（译者注）

1. **对数法则 ↔ e3 logprob drift**：本文证明阅读时间是 log P(w|C) 的线性函数——e3 用 logprob drift 检测 N-back 负荷的度量选择，恰好落在这条已被六个数量级验证的定量法则上；RT 与 logprob 的线性对应为"用对数概率漂移代理认知负荷"提供文献支撑。
2. **因果瓶颈 ↔ 四模型矩阵**：既然句法/语义/语用预期都要经由词概率"瓶颈"影响行为，跨架构（Qwen2.5-3B/7B + Qwen3-VL-4B/8B）统一以 next-token logprob 为可比指标是理论上被辩护的选择（承接 #22 Levy 2008 的同一论断）。
3. **溢出效应 ↔ e1/e2 的序列依赖**：眼动中效应立即开始、延伸至下一词；自定步速中延迟 1 词、持续 3 词——这一时间进程分离对 e2 sequence CSI 的试次序列设计与"计算时间 vs 认知时间"的可分离性论证有直接参考价值（认知效应不局限于刺激可见期，说明其不在知觉阶段）。
4. **"不存在意外词"**：10⁻⁶ 与 10⁻⁵ 之差 = 10⁻² 与 10⁻¹ 之差——提示 e3 检测 logprob drift 时，微小概率差异也应有行为可测的等价差异。
