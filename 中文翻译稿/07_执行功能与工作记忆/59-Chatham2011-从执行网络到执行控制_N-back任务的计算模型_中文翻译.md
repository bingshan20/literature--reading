# 从执行网络到执行控制：N-back 任务的计算模型

**From an Executive Network to Executive Control: A Computational Model of the N-back Task**

- **作者**：Christopher H. Chatham, Seth A. Herd, Angela M. Brant, Thomas E. Hazy, Akira Miyake, Randy O'Reilly, Naomi P. Friedman
- **出处**：*Journal of Cognitive Neuroscience*, 2011, 23(11), 3598–3619
- **DOI**：10.1162/jocn_a_00047
- **入库说明**：2026-10-11 经 Miyake & Friedman (2012) 译稿参考文献表 + Crossref 双核验后入库（总清单 N21）。**PDF 暂缺**（PMC 全文 PDF 路径被 reCAPTCHA 拦截，待手动下载补入 `paper/07_Executive_Function_WM/`）；本译稿来源为 **PMC3269304 开放获取 HTML 全文**（作者手稿版），内容与出版版一致，图件以 PMC 页面为准。
- **与论文的关系**：Miyake & Friedman (2012) 明确指出本文是其 EF 测验组合中更新任务（N-back）的 **PBWM 模拟**——e3（N-back probe）的 load (N=1,2,3) 操纵与 probe 设计可援引本文的「基底节门控 + PFC 主动维持」机制分解（收官盘点 §3.6）。

**作者简介**：第一作者 Christopher H. Chatham 时为科罗拉多大学博尔德分校 Friedman/O'Reilly 团队博士生。本文是 PBWM（prefrontal–basal ganglia working memory）架构对 N-back 任务的完整模拟，Miyake 实验室 EF 个体差异研究纲领（共同 EF = 目标主动维持）的计算层落点。

---

## 摘要

N-back 任务作为执行控制的范式性测试，被认为招募了一个广泛分布的顶叶、额叶与纹状体「执行网络」，并被认为需要同样广泛的执行功能。在如此复杂的任务中把功能映射到神经基质上，对任何执行控制理论框架都是重大挑战。为应对该挑战，我们开发了一个**生物约束的 N-back 任务模型**，它在学习执行任务的过程中**涌现地**发展出门控（gate）、绑定（bind）与维持工作记忆信息的能力。此外，模型对前摄干扰的敏感方式与神经影像学发现相匹配，并在操纵前额叶多巴胺能机制后表现出 U 形作业曲线——与遗传多态性及药物操纵研究的观察相似。我们的模型在执行控制研究的解剖学、功能神经影像、遗传、行为与理论诸分析层面之间建立了形式化的计算纽带。此外，模型具体说明了前额叶皮层、基底神经节、顶叶与感觉皮层可以如何学会协作并产生执行控制。

---

## 引言

目标导向行为由执行功能支持——它们帮助停止优势反应、消解干扰、更新工作记忆、转换心理定势并协调多任务（Friedman & Miyake, 2004; Logie, Cocchini, Della Sala, & Baddeley, 2004; Miyake et al., 2000; Salthouse, Atkinson, & Berish, 2003）。这类宽泛的执行功能范畴可以进一步分解为低层成分过程。例如，工作记忆更新任务需要：存储信息、把信息门控进出工作记忆、追踪系列顺序、选择性注意。这些过程又可能映射到多样的顶叶、额叶与纹状体基质上（Wager & Smith, 2003）——构成执行功能到神经基质的**多对多映射问题**。该问题最典型的例子就是 N-back 任务（Kirchner, 1958）。本文的主要目的，是用生物约束的计算模型阐明这一复杂任务的机制基础。

### N-back 任务

在 N-back 任务中，被试在连续试次上判断当前刺激是否与 **n** 个试次之前呈现的刺激匹配。在认知层面，该任务被认为涉及大量执行过程：**最近 n 个项目的主动维持**；**新项目的更新**使其能被主动维持；**项目与系列顺序的快速绑定**——使反应基于当前项目与 N-back 项目的匹配、而非与其它滞后项目的匹配；以及**消解来自非 n 滞后项目的前摄干扰**。在生物层面，神经影像、药理与遗传多态性研究表明 N-back 作业与顶叶—额叶—纹状体分布式网络（Owen, McMillan, Laird & Bullmore, 2005; Tsuchida & Fellows, 2009; Olesen et al., 2003）及多巴胺能机制（Aalto et al., 2005; Apud & Weinberger, 2007; Goldberg et al., 2003; Egan et al., 2001; Mattay et al., 2003; Meyer-Lindenberg et al., 2005; Tan et al., 2007）相关联。认知与神经生物学的这种复杂性，使 N-back 成为「执行功能如何从神经基质中产生」这一形式化议题的有用测试案例。

N-back 任务有一个特征使它特别适合此项工作：它似乎要求**刺激与其系列顺序表征的快速绑定**。符号认知模型（如 ACT-R）通过命题表征与显式变量满足该要求，并已产出可工作的 N-back 模型（Juvina & Taatgen, 2007）。然而，大脑基于分布式表征与缓慢适应的突触连接运作。这种「分布式、慢适应的神经基质」与「N-back 的快速绑定要求」之间的调和困难，或许正是缺少更多生物约束模型的原因。本文提出的模型克服了这一挑战——**无需专门为符号绑定实现的机制**即可学会 N-back。

### 模型架构

我们的模型植根于生物合理的**前额叶—基底神经节工作记忆（PBWM）架构**（Hazy, Frank & O'Reilly, 2006, 2007, 2010; O'Reilly & Frank, 2006）。PBWM 的核心原则是：任务相关信息可在 PFC 中维持，并通过**偏置竞争**（biased competition; Desimone & Duncan, 1995）过程帮助引导成功的任务作业；任务成功产生的奖赏信号（以相位性多巴胺的形式）继而通过强化学习训练基底神经节，发送「更新信号」把新信息门控进 PFC。PBWM 因此整合了计算神经科学的诸多思想：以相位性多巴胺实现强化学习（经 原初价值—习得价值 PVLV 机制；Hazy et al., 2010; O'Reilly et al., 2006）、用灵活的门控机制消解**稳定性—灵活性两难**（Goschke, 2000）、以及经循环连接与紧张性多巴胺稳定的 PFC 表征产生偏置竞争（Cohen, Braver & Brown, 2002）。支持这些交互的架构见图 1（示意：PFC 对相关先前信息与当前目标的情境表征偏置后部皮层「隐藏」层学到的感觉—运动映射；PFC 情境表征经基底神经节动态门控更新；门控功能由基底神经节基于 PVLV 系统输入学习，PVLV 依据基底神经节所执行动作的奖赏价值提供调节性多巴胺输入）。

我们的 PBWM 实现（图 2）最贴近 O'Reilly 和 Frank (2006) 的语音回路 PBWM 模型：

- **输入层**：每试次激活 10 个单元之一，每个单元对应一个不同刺激；
- **输出层 × 2**：「言语输出」层 10 个单元（对应各输入刺激，指示网络对 N-back 刺激的最佳猜测）；「手动输出」层 2 个单元（对应 匹配/不匹配 反应）。之所以同时保留两种输出要求，是因为无论被试执行哪种 N-back 变式，都可能在记忆中保持 N-back 刺激的身份；
- **「后部皮层」层**：100 个单元，与上述各层双向连接，为偏置竞争提供基质。我们不把它等同于特定新皮层区域——它不含任何可将其与诸多新皮层区域区分的特殊机制。

在此结构之上叠加 PBWM 核心组件：

- **前额叶层组织为条带（stripes）**——与猴前额叶皮层观察到的功能宏柱一致（Levitt, Lewis, Yoshioka & Lund, 1993; Pucak, Levitt, Lund & Lewis, 1996; Rao, Williams & Goldman-Rakic, 1999）。构成条带的单元在两方面独特：**循环自连接** + **兴奋性滞后电流（excitatory hysteresis current）**。二者结合使活动模式得以持续、自维持。
- **基底神经节「基质（matrix）」层的对应条带**（模拟纹状体基质中型多棘投射神经元）对上述时间稳定的活动模式做**条带特异的门控**。基质中每个条带含空间上混杂的「Go」与「NoGo」单元（如生物学中那样）：Go 单元对应纹状体**直接通路**，对皮层—丘脑门控有**去抑制**效应，从而允许工作记忆更新；NoGo 单元对应**间接通路**，对门控有抑制效应，从而在新信息涌入时帮助**保持**工作记忆内容不变。
- **顶叶层**（图 2B）：以**分级压缩编码**表征相继刺激的系列顺序——表征随当前刺激系列顺序增大而分布化、彼此愈发相似；编码方式基于顶叶内沟（IPS）横段等级顺序敏感神经元调谐曲线的经验均值与方差。该表征定位与既往模型（Botvinick & Plaut, 2006; Botvinick & Watanabe, 2007）、IPS 系列顺序表征的电生理与影像证据（Nieder, Diester & Tudusciuc, 2006; Marshuetz et al., 2006; Marshuetz et al., 2000）、以及 N-back 元分析观察到的 IPS 活动（Owen et al., 2005）一致。近有证据提示工作记忆内容按其在待记序列中的**序数位置**编码（van Dijck & Fias, in press），与我们用顶叶系列顺序机制满足 N-back 更新需求的做法一致。该层与前额叶皮层相互连接、并（强）连接基底神经节——与人类及其他灵长类已知解剖（Fernandez-Miranda et al., 2008; Yeterian & Pandya, 1993）及执行功能影像研究常见的顶—额—纹状体功能互联网络一致。

### 模型的学习算法

PBWM 架构的核心是 **PVLV 算法**——可视为传统时序差分强化学习的生物合理实现（Hazy, Frank & O'Reilly, 2010; O'Reilly, Frank, Hazy & Watz, 2007）。PVLV 被专门、选择性地用于训练纹状体的 Go/NoGo 单元：最终 Go 单元学会对**预测奖赏**的刺激发放（因此应更新入工作记忆），NoGo 单元学会在刺激**不比当前工作记忆内容更有价值**时发放。与前额叶层配合，PBWM 在更高分析层级上实现主动维持与门控等基础执行功能（O'Reilly & Frank, 2006）。

模型其余组件均以标准 **Hebbian 学习规则** + **误差驱动学习规则**训练（O'Reilly & Munakata, 2000）。学习规则组合与 PVLV 的最终结果是：训练结束时，网络学会主要在基底神经节**某些条带**的 Go 单元发放——哪些条带被激活取决于其他层的活动模式。条带特异的 Go 发放将当前输入层信息更新入对应的 PFC 条带；当次未用的基底神经节条带主要发放 NoGo，从而**保留前序试次信息的维持**。最后，代表这一重要维持信息的 PFC 活动偏置后部层，继而偏置言语与手动输出层。这些连接权重经 Hebbian 与误差驱动学习增量式精化，使其最可能产生正确的言语与手动输出（细节见附录 I、II）。

### 模型的系列顺序表征

值得注意的是，模型**自主学会利用** PBWM 架构内的条带特异门控来解决 N-back 提出的**变量绑定问题**（Juvina & Taatgen, 2007）。随训练推进，基底神经节发出日益分化的门控信号，使 PFC 学会**按系列顺序条件化地把项目维持在不同条带**。门控特异性的提高使任务的记忆需求分布在多个条带上，并让模型自主地把项目表征绑定到其系列顺序上（O'Reilly, Busby & Soto, 2003），从而解决快速绑定问题。

对标准 PBWM 架构的一个关键补充是顶叶层：它用分级压缩编码表征系列顺序（图 2B 给出顺序 1、2、3 的表征示意）。重要的是，我们把系列顺序表征实现为**项目位置的周期性重复**而非延伸到试次数的连续数轴：2-back 中顺序表征在 1 与 2 间交替；3-back 中循环经过 1、2、3。这一周期性是**由外部规定（"prescribed"）**的。如何在模型中**学习**这样的顺序表征及其动力学，是困难且未决的问题——我们在本文中将其抽象掉（讨论节再回到这一点）。但这仍留下大量待解之处：模型仍必须自主学会「这些顺序表征是重要的」「把它们与每试次呈现的项目绑定」「恰当地更新与维持这些信息」。

### 本文结构

模拟结果安排如下：先给出模型细节及 N-back 任务与指导语呈现给网络的方式；随后展示网络复制 N-back 文献标志性发现的能力（跨越行为、血流动力学与遗传多分析层面）；再定量分析模型的前额叶与纹状体运作以支持对模型运作的解释性描述；接着讨论模拟如何为「主动维持、门控与前摄干扰消解等执行功能如何从高度交互的额—顶—纹状体回路中涌现」的认知理论化提供信息；最后说明模型如何为本文献及其他执行控制任务影像文献中常见的**前额叶—顶叶交互**提供计算显式的示例（Owen et al., 2005; Tsuchida & Fellows, 2009; Olesen et al., 2003; de Frias et al., 2010; Egan et al., 2003），并引出新的理论洞见与未经检验的预测。

---

## 方法

### 实现

为说明模型的生物约束性质，简述 **Leabra 框架**（O'Reilly, 2001）：该框架以互联单元模拟神经加工，每个单元的膜电位由分离的兴奋性、抑制性与漏电导决定；膜电位波动经阈值化转换为速率编码输出，按连接权重比例贡献于所连其他单元的兴奋性电导。连接与偏置权重初始随机化，训练中按 Hebbian、奖赏驱动与生物学现实的误差驱动学习规则塑造。单元组织为层，层内经 **k 胜者全取（k-winners-take-all）** 函数模拟局部抑制性中间神经元的影响。这些生物启发机制已用于 40 余个模型、捕捉多种细致现象（O'Reilly & Munakata, 2000），表明这些简单的生物学机制能在诸多领域产生类人表现。

除 PBWM 实现外（附录 I；图 2A），系列顺序用**缩放对数正态函数**表征（Botvinick & Watanabe, 2007）：R_ρ(r) = exp(−(ln r − ln ρ)² / 2σ²)，其中 R_ρ(r) 是第 ρ 号单元在秩为 r 的试次上的激活水平，σ 决定各单元对其偏好秩的相对特异性。我们在该方案上进一步卷积了符合 IPS 经验观察的高斯方差（Nieder et al., 2006），作为顶叶层的额外生物约束（表现为图 2B 顶叶层激活动力学中的「噪声」）。

各命名层的独特特征将其唯一地关联到所识别脑区：前额叶层独特于循环连接与兴奋性滞后电流、以及与纹状体层平行条带组织的条带连接；顶叶层独特于分级压缩激活动力学；纹状体层独特于多巴胺驱动的强化学习；后部层则不含上述任何独特特征，只有 Leabra 实现的、被认为适用于新皮层一般情形的更一般机制。层间连接基于已知神经生物学（Hazy et al., 2006, 2007, 2010; O'Reilly & Frank, 2006）。

### 训练与测试

- 所有模型以 **25 个网络为一批**运行，每个网络以随机连接权重初始化。为比较 2-back 与 3-back，采用 **12 个 PFC 条带**的网络（3-back 似乎需要比 2-back 更大的工作记忆「容量」）；其余分析使用**6 条带**的缩小模型，以缩短训练时间并使网络行为的细致分析更可行。
- 2-back 与 3-back 训练：激活 10 个可能输入单元之一 + 顶叶层相应的分布式系列顺序表征。允许出现**诱饵（lure）试次**——当前刺激与前序刺激在非 n 滞后处匹配。**近距诱饵**：当前刺激与 n−1 项匹配；**远距诱饵**：与滞后大于 n 的前序刺激匹配。
- **告知 n 的方式**：人类被试在每个 N-back 任务中被明确告知 n 值。模拟中，网络通过一个小的**概率性偏置**获知 n：2-back 任务中，在随机 10% 的、上试次未发放的试次上提高基质层 Go 单元的活动水平；3-back 中，在随机 10% 的、前两试次未发放的试次上提高。该概率偏置使 PFC 以周期 n 更新一定比例的试次。要让该偏置产生好成绩，网络不仅须在这些少量更新试次上正确，还须**把该行为泛化到所有试次与刺激**。
- **测试**：言语与手动输出层的活动模式稳定后（或达 Leabra 默认 60 周期上限）记录；最活跃的输出单元视为网络反应，与正确输出比较计算误差统计。网络以每 500 试次为一个 epoch 训练，直至连续 7 个 epoch 言语与手动输出均 >80% 正确。该标准允许网络发展出与人类观察范围相当的**个体差异**：有的网络最终远超 80%，有的学习曲线更平缓。除涉及整个训练全程的分析外，网络行为在训练最后 10% 期间测试。
- **个体差异分析**：三批各 25 个网络，变化**前额叶单元增益**（紧张性前额叶多巴胺的代理），三批使用相同的 25 个随机种子初始化权重以保证可比性。泛化以另一批 25 个网络对随机选取的 10 个训练集中完全缺失的试次序列的言语反应评估（如 2-back 训练集排除序列 A1X2B1，其中间刺激 X 可为任何可能刺激）。

**图 3（2-back 任务中训练后模型的输入、输出与「隐藏」层激活示意）逐试次解说**：

- **试次 #1**：输入 A + 顶叶顺序 1 表征。纹状体最左三个单元已学会在该顺序上发放，于是把刺激「A」门控入 PFC 相应单元（已学会表征「A」）。条带中「A」与「顺序 1」的结合产生可称为「A1」的**绑定表征**。网络输出：言语输出对应 2-back 项（本试次为 n/a），手动输出「不匹配」。
- **试次 #2**：输入 D + 顺序 2；纹状体最右单元为该顺序发放，把「D」门控入相应 PFC 单元，产生「D2」。
- **试次 #3–6**：新刺激呈现，顶叶层继续计数当前刺激的顺序，纹状层继续在恰当时机发放、把当前刺激更新入正确单元组。除试次 #4 为匹配试次外，网络对其余均输出不匹配。

3-back 的网络训练出**三部分**激活动力学（PFC、顶叶、纹状层各有三个不同激活状态，区别于图 3 的两个状态）；唯一剩余差异是正确输出对应与 3 个试次前项目的匹配。

---

## 结果与讨论

### 模型捕捉 N-back 文献的标志性发现

模型能够**从零开始（de novo）学会 2-back 与 3-back**，且不依赖底层的符号变量系统执行快速绑定。学习并非死记硬背——所有网络对未训练序列的泛化显著高于随机水平（2-back：t(1,24) = 17.9, p < .001；3-back：t(1,24) = 12.9, p < .005）。

- **基准 1：n 增大正确率下降**。2-back 正确率高于 3-back [F(1,24) = 10.54, p < .005]（图 4A）。成因有二：3-back 要求前额叶层额外维持一个项目；且顶叶层的**对数压缩**使 3-back 的当前项目顺序信号更不可靠。二者共同降低 3-back 的（及学习速度的）表现——削弱了网络把项目恰当绑定到其顺序、并在后续试次保持该绑定的能力。
- **基准 2：诱饵敏感性**。正确率对诱饵（与前序项目匹配但不在关键 n 滞后处）敏感：**近距诱饵 < 远距诱饵**（图 4B；2-back [F(1,24) = 77.2, p < .001]、3-back [F(1,24) = 15.8, p = .001]）。机制：输入项目与记忆中维持的、但时间顺序不同的项目匹配，使网络倾向于在诱饵试次错误地检测到匹配。**近距诱饵正确率尤其低，正反映前摄干扰**——前额叶层更可能表征滞后小于 n 的项目（滞后大于 n 的项目任务无关），故网络在前者更易错误检测匹配。
- **基准 3（反直觉）：近距诱饵效应随 n 增大而缩小**。n 从 2 到 3 时，近距诱饵（相对远距诱饵）的效应减小（Oberauer, 2005）——虽然直觉上诱饵代价应随总体难度成比例增大，但模型再现了该结果（图 4B；F(1,24) = 18.14, p < .001）。与模型运作一致：**同时维持的项目更多时（3-back），当前项目与维持项目匹配所生的前摄干扰被「稀释」**。
- **基准 4：模拟血流动力学**。前摄干扰的影像研究显示：近距诱饵（相对远距诱饵）在外侧前额叶引起更大血流动力学反应（Jonides & Nee, 2006; Badre & Wagner, 2005; Jonides et al., 1998）。血流动力学反应被认为反映代谢需求；脑能量消耗的 50–80% 反映神经元的输入输出活动（Buzsáki, Kaila & Raichle, 2007）。作为代谢需求的近似，我们以「PFC 各单元净输入之和（按单元净输出加权）」计算**代理血流动力学反应**。与既有影像数据一致：**近距诱饵期间 PFC 层的模拟血流动力学反应相对远距诱饵与目标显著升高** [t(24) = 11.35, p < .0005；t(24) = 5.01, p < .001]（图 5）。该结果并非仅源于模拟的兴奋性神经传递：净抑制输入呈同样模式（Leabra 抑制电流详见附录 I）——与「抑制对血流动力学反应有贡献」的理论（Buzsáki et al., 2007）及「抑制参与前摄干扰消解」（Jonides et al., 1998）一致。

### 模型捕捉人类 N-back 表现的个体差异

- **遗传变异维度（COMT Val158Met）**：儿茶酚-O-甲基转移酶（COMT）是前额叶多巴胺的主要降解酶（Boulton & Eisenhofer, 1998）。低效率变异（met 等位基因）使前额叶多巴胺代谢相对 val 携带者大幅净减少（Chen et al., 2004; Männistö & Kaakkola, 1999），从而 met 携带者紧张性前额叶多巴胺更高（Bilder, Volavka, Lachman & Anthony, 2004）。与「前额叶多巴胺水平—执行控制倒 U 形曲线」假说（Mattay et al., 2003）一致：val 纯合子 N-back 表现差于 met 携带者——无论按表现（Goldberg et al., 2003）还是按效率（达到同等表现所需神经激活；Egan et al., 2001）衡量；met 携带者在被认为升高前额叶多巴胺的药物操纵（如安非他命）后表现变差（Mattay et al., 2003）。近有研究提示 Val158Met 对 N-back 的效应弱甚至不存在（Barnett et al., 2008），且任何 COMT 结论都被未测量的混杂遗传差异复杂化（连锁不平衡或功能性上位；Meyer-Lindenberg et al., 2006; Tan et al., 2007）。**生物约束建模可在「其他因素恒定时前额叶多巴胺的极端值应导致更差表现」这一底层假说的检验上提供清晰度**。
  - 实现方式：细胞外多巴胺升高常被认为**提高锥体细胞激活函数的增益**——强活动细胞更强（兴奋效应）、弱活动细胞更弱（抑制效应）（Cohen, Braver & Brown, 2002），净结果是 PFC 整体信噪比上升（Durstewitz, Seamans & Sejnowski, 2000; Stefanis et al., 2005; Winterer et al., 2006）。由此可假设 COMT 位点个体差异产生前额叶**激活表征锐度**的差异——更锐、更稀疏的表征促进 PFC 更快加工与更稳健维持（O'Reilly & Munakata, 2000）。模拟：把 PFC 层单元 S 形激活函数增益从默认值 400 **升到 600**（高多巴胺代理）或**降到 100**（低多巴胺代理），训练 2-back。
  - **结果（图 6）**：增益变化无一阻碍学习达标，但训练后最终水平呈预期的 **U 形曲线** [目标试次正确率 F(1,24) = 5.25, p = .027；诱饵试次 F(1,24) = 9.09, p = .006]。模型中 U 形源于**灵活性—稳定性权衡的再平衡**：低增益/紧张性多巴胺 → 前额叶表征略不稳定；高增益 → 表征变得略难更新。注意 PFC 增益所致的个体差异并非 N-back 或 PBWM 独有——其他假设类似多巴胺效应的模型（Tagamets & Horwitz, 2000; Chadderdon & Sporns, 2006; Deco, 2006）可有类似结果，故该结果是**多个形式化框架的汇敛点**。
- **控制策略与反应偏向维度**：Juvina 和 Taatgen (2007) 表明：被鼓励使用**高控制策略**（依赖主动维持而非单纯熟悉度）的被试，近距诱饵正确率与目标试次正确率**正相关**；被鼓励使用低控制熟悉度策略者呈**负相关**。我们的模型只含高控制策略的机制，故应呈正相关。实测（图 7）：2-back 中，不同 PFC 增益参数的网络，诱饵与目标正确率呈稳健正相关 [r(73) = .44, p < .0005]。成因：前额叶增益不同的网络在「更新与维持工作记忆信息」的能力上也不同——这两种能力同时支持诱饵与目标试次的表现。

### 深入 N-back 内部：门控、绑定与前摄干扰消解如何发生

模型与经验数据的良好匹配，关键不在于显式的参数拟合，而在于 **PBWM 中经学习发展的表征类型**。这些表征可直接理解为 N-back 表现所必需的执行功能的具体化：灵活更新工作记忆、把刺激表征绑定到顺序表征、管理前摄干扰。以下用模型学习轨迹的定量分析演示这些功能如何实现。

**门控**。纹状层学会通过**按系列顺序**（1、2、3）而非按刺激身份（A、B、C…）差异化发放来最大化强化。该策略的成因：(1) 网络连接支持（顶叶层对纹状层投射特别强）；(2) 它最大化强化——若纹状层按刺激身份差异化发放，PFC 就得学会表征**每个**刺激「1、2 还是 3 个试次前见过、还是没见过」；用有限的前额叶资源表征**未**新近经历的刺激，不如专门表征新近见过的刺激——后一种更新策略经强化学习自然涌现。

顺序基础门控策略可见于纹状层活动模式随训练对系列顺序愈发离散。形式化地：该变化可量化为**熵的降低**（低熵 = 特定顺序将激活哪些纹状单元有更高确定性；图 8A）。训练中，不同顺序对应的基底神经节神经模式愈发可区分，产生**顺序特异的门控信号**。

**熵降低与表现的关系**（图 8B）：尽管所有网络最终都达到近似相同的更新能力（训练末近零熵），最终任务正确率的差异可由**纹状熵的历史**预测——最终更少犯错的网络在训练**早期**纹状熵更低（晚期无差异）。原因：把不同顺序的项目分离到不同 PFC 条带，是后续两个发展的前提——PFC 条带对项目的分化、以及为消解前摄干扰而进行的主动维持。更早实现纹状熵降低的网络在这些缓慢的后续精化中占得「先手」。

**绑定**。稳定、顺序特异的门控信号，是前额叶单元学会区分不同顺序项目（即**绑定**；Oberauer, 2005; Badre & Wagner, 2006）的前提。本模型的绑定不同于联结主义模型通常依赖「共享特征共同激活」的绑定——它以根本不同的方式把项目绑定到顺序：

1. 纹状强化学习发展出的顺序特异门控策略，使特定 PFC 条带只暴露于特定顺序的刺激；
2. 但仅此不构成绑定——网络还须区分同一顺序内的不同刺激（区分顺序 1 的 A 与顺序 1 的 B）。刺激身份信息不由纹状层提供（其发放基于顺序），故 **PFC 须基于后部表征区分刺激身份**。该区分最终经 Hebbian 与误差驱动学习支持的**表征分化**过程实现：每个 PFC 条带学会区分「经顺序门控策略优先暴露于它的那个顺序」上出现的全部项目。

结果表征的本质可用「各种项目 × 顺序组合下前额叶活动模式的欧氏距离」量化（图 9 层次聚类）：训练前，跨「项目-顺序」组合的表征相似性杂乱无章；训练后收敛为高度结构化的表征方案——**某 PFC 条带偏好的顺序上，各项目愈发两两分化（簇变小）；非偏好顺序上，所有项目高度相似（合并成大簇）**。故：强化学习驱动顺序基础门控策略，Hebbian/误差驱动机制支持特定顺序内的表征分化——二者共同产生模型中**项目—情境绑定的主动维持**：项目按「被门控入哪个 PFC 条带」绑定到其情境。模型进一步提示该绑定可经前额叶皮层对系列顺序的敏感性实现——实证证据确实表明 PFC 编码系列顺序信息（Amiez & Petrides, 2007），模型演示了这种敏感性如何涌现。

**前摄干扰**。随额—纹回路学会门控与主动维持项目及其顺序，网络还须学会消解来自诱饵试次的前摄干扰：本质上网格须基于「当前刺激与 n 试次前更新信息」的匹配/失配产生反应，同时**避免**基于当前刺激与非 n 滞后诱饵信息的任何映射产生反应。这一约束的核心是一个**选择问题**：持有当前试次顺序的刺激身份信息的 PFC 条带——而非持有其他顺序信息的条带——必须把信息传给言语输出与后部皮层，以激活相应的匹配/失配输出。

网络经两个涌现机制解决该选择问题：

1. 与当前试次顺序相关的刺激身份信息，经「该 PFC 条带—言语输出层」连接权重，偏置言语输出层中对应单元；
2. **后部皮层充当某种比较器**：误差驱动与 Hebbian 学习在后部皮层打造一组权重，检测刺激输入层与言语输出层之间的匹配并激活适当手动输出（附录 II）。

**诱饵错误是多因的**：约 25% 的错误反映后部皮层对输入/输出匹配的不当检测（言语输出正确且与当前刺激不匹配，手动输出却指示匹配）；约 75% 反映 PFC 层的**项目混淆**（来自当前刺激的干扰），最终偏置言语输出层的错误单元（附录 II 对 2-back 近距诱饵错误的细致分析**未发现**「诱饵错误源于此前试次错误门控」解释的证据）。

图 10 表明该选择问题在训练中解决相对缓慢：**不要求消解前摄干扰的试次（远距诱饵与匹配试次）错误率下降更快、渐近错误率更低；近距诱饵学习曲线更平缓**。我们由此观察到**抗干扰能力的相对长程发展**——与 N-back 发展轨迹的新证据一致（Schleepen & Jonkman, 2010）。模型呈现这种长程发展，源于前摄干扰消解与其他执行功能的**相互依赖**：门控、维持与绑定控制过程（分别由强化学习与 Hebbian/误差驱动学习支持）必须先建立相对稳定的状态，表征才能被增量精化以经额外的 Hebbian/误差驱动学习降低前摄干扰。

---

## 总讨论

本文报告了一个基于生物学的顶—额—纹系统模型，它学会执行 N-back 任务，涌现地产生支持门控、绑定与前摄干扰消解等执行功能的表征。对这些功能的获得使模型紧密匹配行为、遗传与神经影像的经验数据，**无需对底层参数做细粒度调谐**。具体而言：工作记忆更新由基底神经节学会发出按项目顺序日益分化的门控信号实现（以熵量化）；主动维持由 PFC 学会把项目与其顺序绑定实现（以层次聚类量化）；近距诱饵的前摄干扰经净输入、单元激活与抑制性神经传递的增加影响这些前额叶表征——与前摄干扰期间 PFC BOLD 反应升高的观察一致（Jonides et al., 1998; Badre & Wagner, 2005）。模型还捕捉了前额叶紧张性多巴胺的个体差异效应、人类采用与模型相同的高控制策略时的个体差异、以及 n 从 2 到 3 时总体正确率下降与近距诱饵相对正确率上升。

模型整合既往工作：在 PBWM 中使用顺序表征（如 O'Reilly & Frank, 2006 的语音回路模型），并更牢固地植根于 IPS 生物学（如 Botvinick & Watanabe, 2007），从而把系列顺序信号与可能用于颜色或形状等维度的表征区分开来。本工作以两种重要方式扩展语音回路模型：其一，N-back 不同于这些模型的系列回忆——顺序表征须「一职两用」，同时支持旧信息回忆与新信息存储；其二，针对系列顺序表征缺乏显式外部参照系的问题，模型假设一个**内部生成**的参照——相继刺激之间是**周期性**关系而非严格串联关系。自设周期性函数对模型的重要性实际产生了可检验的预测，但这些表征如何自主发展仍是重要且未解决的问题。

### 理论洞见

- **对「统一性与多样性」的模块化解读提出挑战**。既有文献提示执行功能在行为与遗传层面均呈统一性与多样性（Friedman et al., 2008），但本模型中，执行功能**从一个整合的顶—额—纹回路中涌现**，而非来自只参与部分执行任务的分立机制（对照 Cooper & Davelaar, 2010）。更具涌现性的统一与多样性观点可能更匹配神经机制——且该观点至少须同时包含额叶、纹状体与顶叶。执行功能常以「额叶」「顶—额」（Corbetta & Shulman, 2008）或「额—纹」（O'Reilly & Frank, 2006）基质讨论，但**不考虑三部分构成的更大整合网络的理论说明可能实质性地不完整**。例如，尽管执行控制看似与系列顺序加工等能力相对独立，本模型表明支持这些领域行为的神经机制可能相关——在确定顶叶皮层在更新任务中的角色时应显式考虑这种关系。
- **顶叶贡献的边界**：顶叶其他区域很可能以与时间/顺序表征无特异关联的方式贡献（Collette et al., 2005），且本模型不囊括顶—额交互的唯一形式。这些解剖与功能多样的区域（Rushworth, Behrens, & Johansen-Berg, 2006）可能支持多种加工。因此其他额—顶功能模型（Edin et al., 2009; Corbetta & Shulman, 2002; Corbetta, Patel & Shulman, 2008）可能描述了本模型未捕捉的顶叶侧面，反之亦然。
- **对前摄干扰消解的洞见**：模拟提示，近距诱饵期间观察到的血流动力学反应升高可能**反映**干扰的存在，而**不是**被招募来**消解**干扰的独立控制过程。相反，前摄干扰消解是网络整体学习的涌现后果：它依赖 (1) 纹状门控对顺序愈发特异（降低涉及同一项目、不同顺序间的干扰）；(2) PFC 内同一顺序各项目间表征分化的增强（降低同一顺序、不同项目间的干扰）。但近距诱饵的代理血流动力学升高也反映：一个相似的前序项目正被强力维持、当前刺激正被充分加工。**前摄干扰血流动力学反应的这些多重面向，或可解释表面悖论**：外侧前额叶激活与流体智力正相关（Gray, Chabris & Braver, 2003）——后者大概依赖强维持与充分加工；却又与行为学前摄干扰指标正相关（Nee, Jonides & Berman, 2007）。模型为当前实证文献中的这些表面矛盾提供了一种解释。

### 预测与扩展

1. **周期性干扰预测**：模型依赖周期性顺序表征，故若被试须同时完成需要**不同顺序表征周期性**的任务（如 3 动作空间敲击任务 vs. 2 动作），2-back 正确率应被差异化破坏。系列顺序对这类运动控制可能正是重要的（Salinas, 2009）。
2. **fMRI 可检验的自设周期性基质**：用 onset 对应周期 n 的回归元应可识别自设周期性的神经基质。**纹状激活应随 n 呈此前在皮层观察到的同样的参数化变化**——模型预测这些区域构成受记忆需求调制的、高度互联的回路。表征相似性分析或其他多体素模式分析方法或可揭示与本文「表征分化模式」相同的纹状血流动力学。
3. **n > 3 的机制招募**：若人类能在 n>3 的 N-back 上有好表现，可能招募额外科偿机制（如海马复合体 HPC）以补偿 IPS 顺序表征的对数压缩——HPC 在 2/3-back 中的出现本来就不稳定（de Frias et al., 2010; Egan et al., 2003）；其他 N-back 理论可能预测 HPC 只在被试采用低控制（熟悉度）策略时参与（Juvina & Taatgen, 2007）。与之相对，**本模型预测 n>3 时高控制策略将涉及本文未建模的额外科制**。
4. **模型扩展方向**：顶叶层是网络在 n>3 上合格表现的重要约束（其调谐曲线在高顺序处愈发压缩，无法支撑离散表征）。因人类显然可经训练学会 n>3，一个扩展是加入 PFC 向顶叶的**自上而下投射**——训练中网络或可学会用自上而下偏置信号支撑愈发离散的顺序表征（Edin et al., 2009）。模型亦可扩展以捕捉采用熟悉度策略者的 HPC 机制：概念相似的机制已用于符号 N-back 模型（Juvina & Taatgen, 2007）——「时间标记」系统与依赖陈述记忆的熟悉度系统整合，控制策略的差异按「时间标记被主动维持（如本模型）还是仅在检测到熟悉度时提取」模拟。经适当的生物学扩展，模型或可捕捉更多 N-back 现象。
5. **与执行功能训练领域的关联**：N-back 在蓬勃发展的 EF 训练领域扮演突出角色。例如 N-back 表现在字母记忆任务训练后提升（Dahlin et al., 2008）。本模型也能执行字母记忆任务，且从该任务训练中涌现的执行功能类型与本文报告极为相似。不过本文模型只在 N-back 上训练；人类在任一任务中的表现依赖比我们提供的更长且更多样的经验史。未来工作将在更多样、更基础的认知任务上预训练模型并检验迁移效应。

### 结论与未来方向

后续工作正在进行，包括对本文及其他执行功能相关神经结构更完整的建模，以及把此类模型更精细地映射到其他执行功能任务的行为上。事实上，本文使用的 PBWM 框架可建模许多其他任务，这些模型间的重叠或可揭示执行功能**统一性与多样性的计算起源**（Friedman et al., 2008; Miyake et al., 2000）。当前工作是该方向的第一步：在「展示高度互联顶—额—纹网络的解剖连接研究」「遗传多态性研究」「行为层个体差异」「工作记忆更新任务所需执行功能的理论说明」之间，指定了一个形式化的计算纽带。

---

## 参考文献（全录，据 PMC 原文转录）

- Aalto S, Brück A, Laine M, Någren K, Rinne JO. Frontal and temporal dopamine release during working memory and attention tasks in healthy humans: A positron emission tomography study using the high-affinity dopamine D2 receptor ligand [11C]FLB 457. *Journal of Neuroscience*. 2005;25:2471–2477. doi: 10.1523/JNEUROSCI.2097-04.2005.
- Amiez C, Petrides M. Selective involvement of the mid-dorsolateral prefrontal cortex in the coding of the serial order of visual stimuli in working memory. *PNAS*. 2007;104:13786–13791. doi: 10.1073/pnas.0706220104.
- Apud JA, Weinberger DR. Treatment of cognitive deficits associated with schizophrenia: Potential role of catechol-O-methyltransferase inhibitors. *CNS Drugs*. 2007;21:535–557. doi: 10.2165/00023210-200721070-00002.
- Badre D, Wagner AD. Computational and neurobiological mechanisms underlying cognitive flexibility. *PNAS*. 2006;103:7186–7191. doi: 10.1073/pnas.0509550103.
- Bilder RM, Volavka J, Lachman HM, Grace AA. The catechol-O-methyltransferase polymorphism: Relations to the tonic-phasic dopamine hypothesis and neuropsychiatric phenotypes. *Neuropsychopharmacology*. 2004;29:1943–1961. doi: 10.1038/sj.npp.1300542.
- Botvinick M, Plaut DC. Short-term memory for serial order: A recurrent neural network model. *Psychological Review*. 2006;113:201–233. doi: 10.1037/0033-295X.113.2.201.
- Botvinick M, Watanabe T. From numerosity to ordinal rank: A gain-field model of serial order representation in cortical working memory. *Journal of Neuroscience*. 2007;27:8636–8642. doi: 10.1523/JNEUROSCI.2110-07.2007.
- Boulton AA, Eisenhofer G. Catecholamine metabolism: From molecular understanding to clinical diagnosis and treatment. *Advances in Pharmacology*. 1998;42:273–292.
- Buzsáki G, Kaila K, Raichle M. Inhibition and brain work. *Neuron*. 2007;56:771–783. doi: 10.1016/j.neuron.2007.11.008.
- Chadderdon GL, Sporns O. A large-scale neurocomputational model of task-oriented behavior selection and working memory in prefrontal cortex. *Journal of Cognitive Neuroscience*. 2006;18:242–257. doi: 10.1162/089892906775783624.
- Chen J, Lipska BK, Halim N, Ma QD, Matsumoto M, Melhem, et al. Functional analysis of genetic variation in catechol-O-methyltransferase (COMT): Effects on mRNA, protein, and enzyme activity in postmortem human brain. *American Journal of Human Genetics*. 2004;75:807–821. doi: 10.1086/425589.
- Cohen JD, Braver TS, Brown JW. Computational perspectives on dopamine function in prefrontal cortex. *Current Opinion in Neurobiology*. 2002;12:223–229. doi: 10.1016/s0959-4388(02)00314-8.
- Collette F, Van Der LM, Laureys S, Delfiore G, Degueldre C, Luxen A, Salmon E. Exploring the unity and diversity of the neural substrates of executive functioning. *Human Brain Mapping*. 2005;25:409–423. doi: 10.1002/hbm.20118.
- Cooper RP, Davelaar EJ. Modelling the correlation between two putative inhibition tasks: A simulation approach. In: Salvucci DD, Gunzelmann G, editors. *Proceedings of the 10th International Conference on Cognitive Modeling*. Philadelphia, PA: Drexel University; 2010. pp. 31–36.
- Corbetta M, Shulman GL. Control of goal-directed and stimulus-driven attention in the brain. *Nature Reviews Neuroscience*. 2002;3:215–229. doi: 10.1038/nrn755.
- Corbetta M, Patel GH, Shulman GL. The reorienting system of the human brain: From environment to theory of mind. *Neuron*. 2008;58:306–324. doi: 10.1016/j.neuron.2008.04.017.
- Dahlin E, Neely AS, Larsson A, Bäckman L, Nyberg L. Transfer of learning after updating training mediated by the striatum. *Science*. 2008;320:1510–1512. doi: 10.1126/science.1155466.
- de Frias CM, Marklund P, Eriksson E, Larsson A, Oman L, Annerbrink K, et al. Influence of COMT gene polymorphism on fMRI-assessed sustained and transient activity during a working memory task. *Journal of Cognitive Neuroscience*. 2010;22:1614–1622. doi: 10.1162/jocn.2009.21318.
- Deco G. A dynamical model of event-related FMRI signals in prefrontal cortex: Predictions for schizophrenia. *Pharmacopsychiatry*. 2006;39:65–67. doi: 10.1055/s-2006-931497.
- Desimone R, Duncan J. Neural mechanisms of visual selective attention. *Annual Review of Neuroscience*. 1995;18:192–222. doi: 10.1146/annurev.ne.18.030195.001205.
- Durstewitz D, Seamans JK, Sejnowski TJ. Neurocomputational models of working memory. *Nature Neuroscience*. 2000;3:1184–1191. doi: 10.1038/81460.
- Edin F, Klingberg T, Johansson P, McNab F, Tegnér J, Compte A. Mechanism for top-down control of working memory capacity. *PNAS*. 2009;106:6802–6807. doi: 10.1073/pnas.0901894106.
- Egan MF, Goldberg TE, Kolachana BS, Callicott JH, Mazzanti CM, Straub RE, et al. Effect of COMT Val108/158 Met genotype on frontal lobe function and risk for schizophrenia. *PNAS*. 2001;98:6917–6922. doi: 10.1073/pnas.111134598.
- Egan MF, Kojima M, Callicott JH, Goldberg TE, Kolachana BS, Bertolino A, et al. The BDNF val66met polymorphism affects activity-dependent secretion of BDNF and human memory and hippocampal function. *Cell*. 2003;112:257–269. doi: 10.1016/s0092-8674(03)00035-7.
- Fernández-Miranda JC, Rhoton AL, Alvarez-Linera J, Kakizawa Y, Choi C, de Oliveira EP. Three-dimensional microsurgical and tractographic anatomy of the white matter of the human brain. *Neurosurgery*. 2008;62:989–1026. doi: 10.1227/01.neu.0000333767.05328.49.
- Friedman NP, Miyake A. The relations among inhibition and interference control functions: A latent variable analysis. *JEP: General*. 2004;133:101–135. doi: 10.1037/0096-3445.133.1.101.
- Friedman NP, Miyake A, Young SE, Defries JC, Corley RP, Hewitt JK. Individual differences in executive functions are almost entirely genetic in origin. *JEP: General*. 2008;137:201–225. doi: 10.1037/0096-3445.137.2.201.
- Goldberg TE, Egan MF, Gscheidle T, Coppola R, Weickert T, Kolachana BS, et al. Executive subprocesses in working memory: Relationship to catechol-O-methyltransferase Val158Met genotype and schizophrenia. *Archives of General Psychiatry*. 2003;60:889–896. doi: 10.1001/archpsyc.60.9.889.
- Goschke T. Involuntary persistence and intentional reconfiguration in task-set switching. In: Monsell S, Driver J, editors. *Attention and performance XVIII: Control of Cognitive Processes*. Cambridge, MA: MIT Press; 2000. pp. 331–355.
- Gray JR, Chabris CF, Braver TS. Neural mechanisms of general fluid intelligence. *Nature Neuroscience*. 2003;6:316–322. doi: 10.1038/nn1014.
- Hazy TE, Frank MJ, O'Reilly RC. Banishing the homunculus: Making working memory work. *Neuroscience*. 2006;139:105–118. doi: 10.1016/j.neuroscience.2005.04.067.
- Hazy TE, Frank MJ, O'Reilly RC. Towards an executive without a homunculus: Computational models of the prefrontal cortex/basal ganglia system. *Philosophical Transactions of the Royal Society B*. 2007;362:1601–1613. doi: 10.1098/rstb.2007.2055.
- Hazy TE, Frank MJ, O'Reilly RC. Neural mechanisms of acquired phasic dopamine responses in learning. *Neuroscience & Biobehavioral Reviews*. 2010;34:701–720. doi: 10.1016/j.neubiorev.2009.11.019.
- Jonides J, Nee DE. Brain mechanisms of proactive interference in working memory. *Neuroscience*. 2006;139:181–193. doi: 10.1016/j.neuroscience.2005.06.042.
- Jonides J, Smith EE, Marshuetz C, Koeppe RA, Reuter-Lorenz PA. Inhibition in verbal working memory revealed by brain activation. *PNAS*. 1998;95:8410–8413. doi: 10.1073/pnas.95.14.8410.
- Juvina I, Taatgen NA. Modeling control strategies in the n-back task. *Proceedings of the 8th International Conference on Cognitive Modeling*. Ann Arbor, Michigan, USA; 2007.
- Kirchner WK. Age differences in short-term retention of rapidly changing information. *Journal of Experimental Psychology*. 1958;55:352–358. doi: 10.1037/h0043688.
- Levitt JB, Lewis DA, Yoshioka T, Lund JS. Topography of pyramidal neuron intrinsic connections in macaque monkey prefrontal cortex (Areas 9 & 46). *Journal of Comparative Neurology*. 1993;338:360–376. doi: 10.1002/cne.903380304.
- Logie RH, Cocchini G, Della Sala S, Baddeley AD. Is there a specific executive capacity for dual task coordination? Evidence from Alzheimer's disease. *Neuropsychology*. 2004;18:504–513. doi: 10.1037/0894-4105.18.3.504.
- Männistö PT, Kaakkola S. Catechol-O-methyltransferase (COMT): Biochemistry, molecular biology, pharmacology, and clinical efficacy of the new selective COMT inhibitors. *Pharmacology Review*. 1999;51:593–628.
- Marshuetz C, Reuter-Lorenz PA, Smith EE, Jonides J, Noll DC. Working memory for order and the parietal cortex: An event-related fMRI study. *Neuroscience*. 2006;139:311–316. doi: 10.1016/j.neuroscience.2005.04.071.
- Marshuetz C, Smith EE, Jonides J, Degutis J, Chenevert TL. Order information in working memory: fMRI evidence for parietal and prefrontal mechanisms. *Journal of Cognitive Neuroscience*. 2000;12:130–144. doi: 10.1162/08989290051137459.
- Mattay VS, Goldberg TE, Fera F, Hariri AR, Tessitore A, Egan MF, et al. Catechol O-methyltransferase val158-met genotype and individual variation in the brain response to amphetamine. *PNAS*. 2003;100:6186–6191. doi: 10.1073/pnas.0931309100.
- Meyer-Lindenberg A, Nichols T, Callicott JH, Ding J, Kolachana B, Buckholtz J, et al. Impact of complex genetic variation in COMT on human brain function. *Molecular Psychiatry*. 2006;11:867–877. doi: 10.1038/sj.mp.4001860.
- Miyake A, Friedman NP, Emerson MJ, Witzki AH, Howerter A, Wager TD. The unity and diversity of executive functions and their contributions to complex "frontal lobe" tasks: A latent variable analysis. *Cognitive Psychology*. 2000;41:49–100. doi: 10.1006/cogp.1999.0734.
- Nee DE, Jonides J, Berman MG. Neural mechanisms of proactive interference-resolution. *Neuroimage*. 2007;38:740–751. doi: 10.1016/j.neuroimage.2007.07.066.
- Nieder A, Diester I, Tudusciuc O. Temporal and spatial enumeration processes in the primate parietal cortex. *Science*. 2006;313:1431–1435. doi: 10.1126/science.1130308.
- Oberauer K. Binding and inhibition in working memory: Individual and age differences in short-term recognition. *JEP: General*. 2005;134:368–387. doi: 10.1037/0096-3445.134.3.368.
- Olesen PJ, Westerberg H, Klingberg T. Increased prefrontal and parietal activity after training of working memory. *Nature Neuroscience*. 2003;7:75–79. doi: 10.1038/nn1165.
- O'Reilly RC. Generalization in interactive networks: The benefits of inhibitory competition and hebbian learning. *Neural Computation*. 2001;13:1199–1242. doi: 10.1162/08997660152002834.
- O'Reilly RC, Busby RS, Soto R. Three forms of binding and their neural substrates: Alternatives to temporal synchrony. In: Cleeremans A, editor. *The Unity of Consciousness: Binding, Integration, and Dissociation*. Oxford: Oxford University Press; 2003. pp. 168–192.
- O'Reilly RC, Frank MJ. Making working memory work: A computational model of learning in the frontal cortex and basal ganglia. *Neural Computation*. 2006;18:283–328. doi: 10.1162/089976606775093909.
- O'Reilly RC, Frank MJ, Hazy TE, Watz B. PVLV: The Primary Value and Learned Value pavlovian learning algorithm. *Behavioral Neuroscience*. 2007;121:31–49. doi: 10.1037/0735-7044.121.1.31.
- O'Reilly RC, Munakata Y. *Computational explorations in cognitive neuroscience: Understanding the mind by simulating the brain*. Cambridge: MIT Press; 2000.
- Owen AM, McMillan KM, Laird AR, Bullmore E. N-back working memory paradigm: A meta-analysis of normative functional neuroimaging studies. *Human Brain Mapping*. 2005;25:46–59. doi: 10.1002/hbm.20131.
- Pucak ML, Levitt JB, Lund JS, Lewis DA. Patterns of intrinsic and associational circuitry in monkey prefrontal cortex. *Journal of Comparative Neurology*. 1996;376:614–630. doi: 10.1002/(SICI)1096-9861(19961223)376:4<614::AID-CNE9>3.0.CO;2-4.
- Rao SG, Williams GV, Goldman-Rakic PS. Isodirectional tuning of adjacent interneurons and pyramidal cells during working memory: Evidence for microcolumnar organization in PFC. *Journal of Neurophysiology*. 1999;81:1903–1916. doi: 10.1152/jn.1999.81.4.1903.
- Rushworth MF, Behrens TE, Johansen-Berg H. Connection patterns distinguish 3 regions of human parietal cortex. *Cerebral Cortex*. 2006;16:1418–1430. doi: 10.1093/cercor/bhj079.
- Salinas E. Rank-order-selective neurons form a temporal basis set for the generation of motor sequences. *Journal of Neuroscience*. 2009;29:4369–4380. doi: 10.1523/JNEUROSCI.0164-09.2009.
- Salthouse TA, Atkinson TM, Berish DE. Executive functioning as a potential mediator of age-related cognitive decline in normal adults. *JEP: General*. 2003;132:566–594. doi: 10.1037/0096-3445.132.4.566.
- Schleepen TJ, Jonkman LM. The development of non-spatial working memory capacity during childhood and adolescence and the role of interference control: An n-back task study. *Developmental Neuropsychology*. 2010;35:37–56. doi: 10.1080/87565640903325733.
- Stefanis NC, van Os J, Avramopoulos D, Smyrnis N, Evdokimidis I, Stefanis CN. Effect of COMT Val158Met polymorphism on the Continuous Performance Test, Identical Pairs Version: Tuning rather than improving performance. *American Journal of Psychiatry*. 2005;162:1752–1754. doi: 10.1176/appi.ajp.162.9.1752.
- Tagamets MA, Horwitz B. A model of working memory: Bridging the gap between electrophysiology and human brain imaging. *Neural Networks*. 2000;13:941–952. doi: 10.1016/s0893-6080(00)00063-0.
- Tan HY, Chen Q, Goldberg TE, Mattay VS, Meyer-Lindenberg A, Weinberger DR, Callicott JH. Catechol-O-methyltransferase Val158Met modulation of prefrontal-parietal-striatal brain systems during arithmetic and temporal transformations in working memory. *Journal of Neuroscience*. 2007;49:13393–13401. doi: 10.1523/JNEUROSCI.4041-07.2007.
- Tsuchida A, Fellows LK. Lesion evidence that two distinct regions within prefrontal cortex are critical for n-back performance in humans. *Journal of Cognitive Neuroscience*. 2009;21:2263–2275. doi: 10.1162/jocn.2008.21172.
- Van Dijck J, Fias W. A working memory account for spatial-numerical associations. *Cognition*. (in press) doi: 10.1016/j.cognition.2010.12.013.
- Wager TD, Smith EE. Neuroimaging studies of working memory: A meta-analysis. *Cognitive, Affective and Behavioral Neuroscience*. 2003;3:255–274. doi: 10.3758/cabn.3.4.255.
- Winterer G, Musso F, Vucurevic G, Stoeter P, Konrad A, Seker B, et al. COMT genotype predicts BOLD signal and noise characteristics in prefrontal circuits. *Neuroimage*. 2006;32:1722–1732. doi: 10.1016/j.neuroimage.2006.05.058.
- Yeterian EH, Pandya DN. Striatal connections of the parietal association cortices in rhesus monkeys. *Journal of Comparative Neurology*. 1993;332:175–197. doi: 10.1002/cne.903320204.

---

## 与三项实验的关联

- **e3（N-back probe）｜机制层的现成引用（⭐ 收官盘点 §3.6）**：Miyake & Friedman (2012) 点名的「EF 测验组合中更新任务的 PBWM 模拟」就是本文。e3 的 load (N=1,2,3) 操纵可援引其机制分解：**门控**（基底节 Go/NoGo → PFC 更新，对应「更新」）、**绑定**（项目—系列顺序，对应「位置/顺序表征」）、**前摄干扰消解**（诱饵试次，对应「维持—干扰权衡」）。论文措辞可写「维持—更新权衡下的容量表现」，与 Cowan (2001) 构念约束、Halford (1988) PI 边界（#58）互为犄角。
- **与 e3 失败模式的机制对话**：模型中 75% 的诱饵错误源于 **PFC 层项目混淆**（非错误门控）——与 e3「检索失败型、应答偏向强、hit 崩塌」的归因（项目在、装不下位置映射）方向一致，可在讨论节作为计算层佐证引用。
- **load×规模分析的非单调警示（与逆缩放 U 形互证）**：本文的多巴胺增益 U 形（图 6）是「中等增益最优」的机制实例；e3 若做 load×模型规模，不能默认单调——中等规模可能最差（与 #33/#34 逆缩放 U 形、3.3 节叙事互证）。
- **PI 的血流动力学签名**：近距诱饵 PFC 反应升高「反映干扰而非独立控制过程」（讨论节洞见 3）——若将来给 e3 加激活/注意力探针，这一区分（干扰信号 vs 控制信号）是现成的解释框架；也呼应 #41 Botvinick 冲突监测的「信号无须来源信息」论据。
- **probe 设计的文献依据**：模型用「诱饵」操纵检验绑定质量（近距 n−1 vs 远距 >n 的分离）——e3 probe 分析可援引「近距诱饵敏感性是绑定/顺序表征质量的指标」这一成型的行为学判据（Oberauer, 2005 起源、本文图 4B 计算实现）。
- **序列顺序表征的「周期性规定」局限**：作者自承周期性顺序表征是 prescribed 而非 learned——引用本文支撑 e3 机制论证时须带此限定（它模拟的是 N≤3 的门控—绑定—干扰三机制，非完整序列学习），也正好说明 e3 length 段（L 到 20）超出该模型解释域，需要 #58 Halford 的 PI 框架补位。
