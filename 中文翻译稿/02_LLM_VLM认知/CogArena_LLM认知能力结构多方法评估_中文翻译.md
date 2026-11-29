# CogArena：大语言模型认知能力结构的多方法评估

**作者：** Dengzhe Hou¹·²\*, Lingyu Jiang¹, Fangzhou Lin³·⁴, Kazunori D Yamada¹·²

¹ 东北大学信息科学研究生院
² 东北大学超大规模数据分析中心
³ 德克萨斯A&M大学
⁴ 伍斯特理工学院

\* 通讯作者

---

## 摘要

LLM的认知分数越来越多地被概括为按能力维度的剖面图，这些维度的分数应当在不同任务间收敛、对匹配的干预做出选择性反应，并且能推广到定义它们所用模型之外。我们引入了CogArena——一个程序化生成的13范式基准测试，围绕多方法框架构建，用于确定认知任务分数何时配得上跨五个理论驱动的分组的维度标签。在55个开源模型中，几乎所有范式间的相关都是正的，一个共同轴解释了约一半的方差。组内相关优势很小、对评分方式敏感，且在不同模型家族间不确定。在一项单独冻结的完全交叉研究中，跨六个家族的12个模型接受了测试，针对性支架显示出小幅匹配分组优势，但没有支架特异性对比通过多重性校正，且选择性未能改善留一家族预测。冻结确认标准失败。一项事后替代措辞复制产生了更小的正估计值，再次失败。综合来看，这些结果支持一个边界结论。理论对齐的提示产生了小幅电池内对角趋势，但现有证据不足以确立稳定的五维剖面。CogArena提供了一个在将认知标签附加到模型分数之前，连接行为特征、协方差、匹配干预和跨家族预测的工作流程。

---

## 1 引言

大语言模型（LLM）正越来越多地以心理学评估人类的方式来评估。超越MMLU（Hendrycks等，2021）等聚合基准测试，一条快速增长的研究路线将认知测试施测于LLM，探索心智理论、工作记忆、元认知和相关构念。认知科学已发展出针对这些构念的标准化范式：Stroop冲突标度抑制控制（Stroop, 1935），错误信念预测探测心智理论（Baron-Cohen, Leslie, 和 Frith, 1985），DRM词表诱发对未呈现词的虚假再认（Roediger 和 McDermott, 1995）。

这类测试的结果越来越多地以认知剖面图的形式报告，每种能力一个分数（Zhou等，2026；Haznitrama, Ardi, 和 Oh, 2026）。这种剖面图预设底层构念在LLM中是经验可分离的——但这一预设很少在每分组多个范式的情况下进行检验。**LLM在认知任务上的行为是否可以分解为可分离的认知能力，还是主要反映一种单一的综合能力？**

先前工作从两个方面解决这个问题。行为电池将心理学实验改编为LLM版本，但主要是对单个行为进行表型描述，或将认知测试与游戏和基准测试相关联（Coda-Forno等，2024；Binz和Schulz, 2023；Momentè等, 2025）。心理测量分析发现了正流形和主导的一般因子，但通常基于成就基准测试而非理论定义的认知构念的重复测量（Burnell等, 2023；Ilić和Gignac, 2024）。**未解决的核心问题不在于提示能否改善任务表现，而在于所提出的分类法是否能经受收敛、干预和预测检验。**

我们提出CogArena¹（图1），一个将13个已建立的范式改编为5个分组的基准测试，覆盖工作记忆、认知控制、情景记忆、心智理论和元认知。完整文本电池在20个开源LLM上运行，维度分析扩展到55个模型。一项单独的干预研究将五个无答案的理论靶向支架与每个分组在留出项目上交叉，并与基线和长度匹配的中性安慰剂对照，跨六个家族的12个模型进行测试。

¹ 代码和程序化生成的电池：https://github.com/dengzhe-hou/CogArena。技术附录在参考文献之后。

CogArena的核心方法论贡献是一个多方法框架，用于判断基准测试分数何时配得上维度认知标签。它通过三个相互关联的贡献来实现：(1) **构念效度审核的认知基准测试**——程序化生成的项目经过行为特征检验和适配效度显式分析；(2) **多方法验证协议**——通过范式内行为特征、模型间协方差、完全交叉的匹配干预（含中性安慰剂）和留出模型家族预测来检验同一分类法；(3) **LLM认知剖面的边界结果**——综合能力占主导地位，分组结构和匹配支架增益很小，冻结标准失败。因此，五个分组仍是有用的组织标签，而非已验证的可迁移维度。

---

## 2 相关工作

**认知理论与模型。** Cattell-Horn-Carroll分类法（McGrew, 2009）和执行功能的统一-多样性模型（Miyake等, 2000）为我们的工作记忆、认知控制和情景记忆分组提供了理论基础。心智理论和元认知借鉴了错误信念和元认知监测传统（Wellman, Cross, 和 Watson, 2001；Lichtenstein和Fischhoff, 1977；Persaud, McLeod, 和 Cowey, 2007）。WMF-AM（Hou等, 2026）提供了与下游智能体性能相关的深度参数化累积状态追踪探针。单一轴是否足够，或按能力剖面是否能增加信号，正是CogArena要检验的可分离性问题。

**LLM的认知评估。** CogBench（Coda-Forno等, 2024）从七个认知实验中提取十个行为指标，拟合多水平模型，研究提示效应。它表征任务特定行为；CogArena则追问来自多个范式的分数是否支持家族通用的分组结构。特定容量的研究考察了执行功能（de Langis等, 2026），但非多构念分类法。综述445个LLM基准测试，Bean等（2025）发现构念效度基本缺失；Jung等（2026）同样表明心理测量信度不必然意味着生态效度。

**干预与支架效度。** 理论引导的提示可以引发潜在任务表现。NeuReasoner绘制了模块化认知引发程序在CogBench和传统推理基准上的帮助范围（Javadov等, 2026）。然而，直接的提示增益混淆了有用语义内容与支架格式和辅助上下文。He等（2026）使用仅格式、误导性和错误事实控制来解决数学概念支架的这一问题。CogArena提出一个不同的判别问题：每个针对性支架都与每个理论分组交叉，并与长度匹配的中性安慰剂进行比较，因此通用改善不能满足对角估计量。这是对指令和分数的干预，而非对内部认知机制的干预。

**LLM能力的结构。** 正流形和主导一般因子在CHC分类的基准测试分数（Ilić和Gignac, 2024）、基准测试电池（Kipnis等, 2025）和神经心理学电池（Haznitrama, Ardi, 和 Oh, 2026）中都有充分记录。Burnell等（2023）发现了相关因子，但成就因子不必然验证理论定义的认知构念。能力量表工具（Zhou等, 2026）通常假设其维度。在我们的比较中，CogArena独有地结合了范式内构念检验、收敛与判别分析、完全交叉的支架特异性测试和留出模型家族预测（附录表S12）。

---

## 3 CogArena基准测试

图1总结了13个范式、它们的5个理论驱动分组以及验证工作流程。每个范式改编自经过验证的人类实验，拥有已发表的参考数据，尽管原始终点通常是反应时间、广度或校准而非准确率。此处"范式"指具有固定程序和预期行为效应的标准化实验任务，而非建模方法。分组遵循已建立的认知科学分类法，但第5.2节是检验而非假设它们形成了稳定的维度。

准确率是共同的剖面终点，而构念相关的对比在第5.1节中单独评估。确定性的项目或回合级评分产生每个范式一个模型级准确率，所得的13个分数构成第5.2节分析的模型×范式矩阵。附录表S13提供完整的范式定义、来源锚定、人类样本量、适配评级和评估模式；附录表S11报告了预期信号和观察到的特征证据。

### 3.1 构建与构念检验

**程序化生成。** 所有任务项目均程序化生成。每个生成器随机化表面内容（姓名、物体、词表）并按设计设置每个项目的条件和难度。这减轻了训练语料库的数据污染（在第5节中直接探查）。静态基准测试项目已知会相对于同一问题的新生成变体夸大测量能力（Mirzadeh等, 2025）。主电池排除了Sally-Anne场景等经典刺激；经典项目仅在单独的污染探查中使用。附录S1.1给出了每个范式的一个生成示例。

**适配距离。** 我们对每个范式从原始人类实验的适配距离进行评级（低/中/高）。语言中介的任务（错误信念、DRM、元认知）很好地保留了核心构念（低）。依赖感知运动处理的任务（Stroop颜色命名、Go/No-Go抑制）需要更多适配（中）。原始形式基本上非语言的范式（高距离，如心理旋转）无法忠实地文本化适配，予以排除。CogArena仅保留低和中距离范式。这些评级是作者判断而非计算指标。下文的行为特征检验提供了每个适配范式是否仍复现预期人类方向效应的经验测试。

**两级验证框架。** 我们在范式层面和剖面层面评估效度。

在范式层面，三种互补诊断在设计允许的地方审核文本适配：

1. **行为特征。** 预期的方向效应是否成立？（如Stroop的一致>不一致）
2. **难度梯度。** 准确率是否随构念相关需求增加而下降？（如更多来源→更低准确率；对来源监测和n-back负荷最清晰）
3. **跨模态检验。** 文本和图像版本是否产生不同模式？（针对三个有视觉形式的范式）

行为特征分析是主要的适配检验，第5.1节报告了每个范式的结果。

在剖面层面，我们检验所提出的分组是否显示收敛和判别分离、对匹配支架选择性反应，并改善留出模型家族的预测。家族聚类区间量化了不确定性。事后稳健性分析包括组内中心化和构念原生重评分。

### 3.2 评估模式

文本评估构成主要基准测试。VLM评估是对三个范式的定向跨模态适配检验，而智能体评估是四模型的探索性试点。三者使用共享的Gymnasium风格接口——一个统一的reset/step合约，其观察空间和回合长度因模式而异。完整的API和环境规范见附录。

- **文本LLM。** 所有13个范式使用文本提示和范式特定评分。十个使用单响应评估；n-back、操作广度和CVLT使用多轮回合（第4节）。
- **VLM。** Stroop、Flanker和错误信念的图像刺激替代文本描述。
- **智能体试点。** 电池中的n-back和错误信念，加上威斯康星卡片分类测验，使用多轮工具访问进行记忆、计算和记录。

---

## 4 实验设置

**模型池。** 我们评估了来自九个家族的20个开源文本LLM，参数量从0.5B到47B。该主要池用于范式准确率、行为特征和跨模态分析。维度结构和缩放稳健性分析额外使用来自20多个家族的55个模型扩展池。开源检查点提供已知参数量和家族谱系，同时实现可复现的本地评估。我们还在三个图像范式上评估了六个VLM，在智能体试点中评估了四个文本LLM。完整检查点列表见表S1。

**项目与施测。** 所有模型接受相同的程序化生成项目。大多数范式包含跨越三个设计难度水平的50个项目；Stroop和Flanker包含66个项目，跨一致和不一致条件。十个范式使用单轮评估，而n-back、操作广度和CVLT以多轮回合施测。多轮提示保留初始指令和最近30行对话记录的滑动窗口。精确清单、种子和评估数量见附录。

**评分与服务。** 评分是确定性且基于规则的，不使用LLM裁判。单答案项目使用归一化精确匹配或正则表达式匹配，多部分项目允许部分得分，主要跨范式结果是答案准确率。操作广度和CVLT使用基于回忆的评分器，替代操作广度解析器作为规范敏感性报告。最终分析使用修正后的评分器和重新生成的受影响项目；附录S1.2报告了修正范围和评分敏感性。模型通过Ollama本地服务，使用默认量化和贪婪解码。

**干预效度研究。** 观察性研究之后，我们冻结了一个完全交叉的干预协议，使用来自六个家族的12个检查点、所有13个范式和每个范式18个留出项目。七个条件包括基线、长度匹配的中性安慰剂和五个无答案支架，分别针对五个拟议认知分组；每个支架应用于每个范式。对于支架，选择性S_j是其安慰剂调整后在匹配范式上的增益减去在非匹配范式上的增益，Γ是跨支架的等权均值。标签排列检验对角对齐，家族×项目重采样量化不确定性，精确符号翻转检验评估跨家族一致性，留一家族预测检验迁移性。确认要求所有九个冻结关卡通过。协议在正式结果检查前冻结但未预注册；完整提示和决策规则见附录S1.11。

**干预面板与重采样。** 交叉研究包含19,656条模型-项目-条件记录。面板包括来自Qwen2.5、Gemma2、Llama2、Gemma3、Falcon3和OLMo2各两个检查点。精确映射检验枚举所有120个支架到分组的分配。交叉区间重采样六个家族和每个范式的18个项目，同时保留每个项目内的条件配对。

**支架内容。** 五个无答案支架分别提供工作记忆账本、规则复述、来源绑定、信念状态账本或元认知预测。它们规定如何组织回答而不提供项目答案。将每个支架应用于所有13个范式，可在非目标单元格中将匹配分组选择性与通用提示收益分离。

---

## 5 结果

我们首先评估各个范式适配是否保留了预期的行为特征。然后检验所提出的分组是否在模型分数中分离、改善留出家族的预测，并对匹配支架做出选择性反应。缩放和辅助检验提供次要证据。

### 5.1 范式层面的构念效度

聚合方向效应对大多数范式成立，但检查点层面的复制参差不齐。在单侧检查点二项检验（BH校正）下，DRM虚假记忆（18/20模型）、Flanker（18/20）和n-back负荷（15/20）复制成功；错误信念方向一致但不显著（12/20），文本Stroop未复制（7/20）。将合并模型家族作为抽样单位后，Flanker（10/10家族，p_BH=.0049）和DRM（9/10, p_BH=.027）保留方向证据，但n-back（7/10, p_BH=.215）未保留。EPITOME的强制选择重测在25/35扩展模型（p=.008）和19/21合并家族（p=.0001）中复现了预期的欲望>信念排序。因此，构念标签对某些范式是可信的，但不能仅凭来源统一授权。

图2明确展示了混合的适配证据。强Flanker和DRM对比与较弱的Stroop和错误信念特征共存。这种异质性推动了下文的剖面层面检验。

两个范式特定约束需特别谨慎。Go/No-Go在50个试验中包含42个GO试验，因此全GO反应者在未遵守规则的情况下得分84%。回忆评分的CVLT在学习列表保留在对话记录中，使得文本可用性成为构念的一部分。

### 5.2 模型表现的维度结构

在55个模型中，78个范式相关中的77个为正。第一主成分解释了49.8%的范式分数方差，且与平均准确率相关r=.99，表明存在一个广泛的表现轴。组内相关均值.496，跨组相关均值.415，在主评分器下差异适中（δ=.081，精确双侧p=.057）。规范评分器的敏感性类似（表1）。

**家族感知分析弱化了区分。** 合并家族区间包含零（95% CI [−.012, .145]）；组内中心化给出δ=.011（p=.798），24个家族质心给出δ=.079（p=.184）。这些估计显示了分组优势，但不是稳定的家族通用维度。联合家族-项目分析见附录S1.5–S1.7。

**构念原生评分反转了原始对比**（δ=−.02, p=.76），并将第一成分占比降至约40%。行均值残差化仍然无效（δ=.03, p=.68）。七个替代终点保留了.65–.99的分半信度。残差化、难度和范围检验保留了一些正估计值，但未能解决其家族和评分依赖性（附录S1.5–S1.7）。

**模拟校准。** 校准的模拟表征了结构检验的操作特性。在组因子臂w²=.15的组内相关增量下，原始检验在92%的重复中检测到结构，实现的δ平均.11。在1,000个仅一般因子矩阵中，行均值残差化的I型错误率为.026–.031，PC1移除为.054–.061。Horn平行分析对准确率分数保留一个成分。对构念原生分数保留两个成分，但第二个成分将差异和信号检测终点与回忆和准确率终点跨分组边界分离开来。因此，额外成分更像是评分方法因子而非所提出的分类法。

**表1：跨评分和家族视角的维度分离估计**

| 分析视角 | δ | p₂ | 2家族 95% CI |
|---|---|---|---|
| 严格准确率 | .081 | .057 | [−.012, .145] |
| 规范准确率 | .087 | .042 | [−.005, .156] |
| 组内中心化 | .011 | .798 | [−.087, .085] |
| 家族质心 | .079 | .184 | 不可估 |
| 构念原生 | −.020 | .760 | [−.110, .050] |

主要的严格估计很小，其推断状态在不同可辩护视角间变化。

**分组结构增强的视角。** 两个事后视角产生更大的正估计值。在11个有设计难度层级的范式中，δ从简单项目的.117上升到中等的.140和困难的.169。合并家族区间在每个层级排除零但都包含.15。联合排除文本Stroop、Go/No-Go和CVLT将准确率分离提高到δ=.147（p₂=.021），而构念原生分离保持δ=.095（p=.441）。联合删除未计算家族聚类区间。这些分析在限制视角中恢复了分组结构，但未建立评分和家族不变的维度。

### 5.3 跨家族迁移与干预选择性

在24个留出模型家族中，分组标签未能改善目标范式RMSE，超过一般成分预测器（相对增益−1.8%，家族自助CI [−6.3%, 2.0%]），13个目标范式中仅3个改善。构念原生分数同样未能迁移（相对增益−4.73%，95% CI [−6.13%, −2.87%]；0/13改善）。相邻施测的模型中心化剖面单元在八个合格范式中仍然稳定（ICC=.979），使随机重放变异成为迁移无效的不太可能的解释。

相对于中性安慰剂，五个针对性支架产生了小幅聚合对角优势（Γ=.0199，交叉家族×项目95% CI [.0041, .0360]）。精确双侧家族符号翻转检验给出p=.063，没有支架特异性映射对比通过BH校正。这些结果表明存在弱电池层面对齐趋势，而非稳健的支架特异性效应。

**冻结的全部九条规则失败**（图4）。关卡联合要求：正交叉区间、一致的家族方向、正确的支架-分组对齐、低协议无效率、对无效/空/不可解析回答的稳健性、响应长度调整后的稳定性以及改善的留出家族预测。六条通过。预测迁移失败，空响应和操作广度解析排除使某些单元格低于冻结最低值。

与上述观察性迁移结果一致，选择性干预×分组项未能改善留一家族预测（ΔLL=−.904；2/6家族改善）。因此，研究显示了弱电池内对齐但无留出家族确认。

**三个干预检验分离了分配、家族一致性和迁移。** 意图的支架-分组映射优于替代分配，跨六家族的一致性处于边界，对未见家族的预测失败。

**事后替代措辞复制**保留了较小的正对角估计值，但其区间包含零，全部九条规则再次失败（表2）。由于复用相同的模型和留出项目，该比较隔离了措辞敏感性而非提供独立复制。

**表2：支架措辞比较**

| 措辞 | Γ | 95% CI | 家族+ | LOFO ΔLL |
|---|---|---|---|---|
| 冻结 | .0199 | [.0041, .0360] | 5/6 | −.904 |
| 替代 | .0134 | [−.0030, .0298] | 4/6 | +.771 |

同一设计下的支架措辞比较。精确映射p₂=.0167和.0333（冻结和替代措辞）；2/6和3/6留出家族改善。两者均未通过完整规则。

用无支架基线替代安慰剂保留了对角趋势（Γ=.0207，95% CI [.0034, .0382]，精确映射p=.0167）。分组差异安慰剂贡献接近零，因此选择性安慰剂损害不能解释对齐。然而，针对性臂平均比基线低0.81个百分点，将选择性对齐与一般改善分离。

在13个事后留一范式分析中，Γ保持正值.0164–.0237。三级自助（家族、范式、项目）给出95% CI [.0007, .0420]。由于每个分组仅含两到三个范式，这支持有限电池内的对齐，而非对可能范式的总体声明。

综合来看，协方差、迁移和干预结果支持分组作为组织分类法，但非稳定的家族通用维度。

### 5.4 缩放与辅助效度检验

缩放因范式而异，与对数参数量的相关从.12到.74不等；异质排序在扩展和家族感知分析中持续存在（附录S1.4）。代表性单响应准确率和完整20模型多轮准确率报告于表S14和S2。

**跨模态评估**显示文本适配可以改变构念。五个具有可一致解析Stroop标签的VLM恢复了文本中缺失的人类方向一致/不一致对比，而图像错误信念准确率从0%到66%不等。这些非配对描述性检验推动适配审核而非估计模态效应。匹配人类准确率仅存在于错误信念和EPITOME（Strachan等, 2024；Jones, Trott, 和 Bergen, 2024）。分组分数与三个外部基准在15对BH校正中的10对相关，但小样本使其为探索性。污染探查未发现通过校正的经典项目优势，但不能排除小效应。完整结果见附录S1.3和S1.8–S1.12。

**四个层面回答了逐步增强的问题。** 行为特征支持一个范式的解释。协方差追问所提出的分组是否在广泛表现之外内聚。支架特异性追问匹配操作是否选择性地改变它们。迁移追问观察性分组分数或干预选择性是否改善对未见家族的预测。后一层面的失败限制维度声明但不抹除先前的范式层面证据。

**表3：四个累积验证层面的证据**

| 验证层面 | 主要结果 |
|---|---|
| 范式检验 | Flanker和DRM在18/20检查点复制；EPITOME在19/21家族。Stroop和错误信念较弱。证据因范式而异。 |
| 协方差 | PC1解释49.8%；δ=.081；家族区间包含零。广泛能力主导小幅分组优势。 |
| 支架选择性 | Γ=.0199，家族p=.063；替代措辞更小。对齐弱而非支架特异。 |
| 家族迁移 | RMSE变化−1.8%，ΔLL=−.904。分组信息对未见家族无帮助。 |

---

## 6 讨论与局限

**文本适配边界。** 命题式范式如DRM、下注和校准保留较好，Flanker干扰在文本中复制。自动色词冲突在文本Stroop中未能存活，而文本Go/No-Go退化为显式规则遵循且可利用基率。因此，人类来源提供方向锚定而非人类-LLM通用量表。

**边界结果的解释。** 协方差、干预和迁移分析将有用的分类法与已验证的认知维度区分开来。正的原始对比和匹配支架增益反对声称分组结构完全不存在。然而，广泛共同轴、家族感知不确定性、评分敏感性和失败的迁移阻止将分组均值视为稳定特质。分组对采样和组织仍然有用，但复制了特征的范式是最好的报告单位。鉴于仅一个文本模态和每个分组仅两到三个范式，边界结果适用于本电池和模型池，而非LLM认知架构的总体。

**对认知基准测试的含义。** CogBench及相关电池显示LLM可以再现信息丰富的任务层面行为模式（Coda-Forno等, 2024）。CogArena解决下一个测量问题——即来自多个范式的分数何时配得上共享认知标签。该声明需要比任务覆盖或相关准确率更多的东西：所提出的分组应通过构念检验、在家族感知推断下与其他分组分离、对匹配操作选择性反应，并改善对未见模型家族的预测。将所有四个要求应用于同一分类法是主要方法论贡献。即使确认失败，结果也有用，因为它区分了描述性基准组织和可迁移维度的已验证剖面。

**干预证据的范围。** 冻结研究使用每个目标一种措辞来测量提示依赖的分数对齐。事后替代保留了方向但复用相同的模型和项目。中性安慰剂控制提示存在和大致长度；误导和错误内容控制仍是未来工作（He等, 2026）。面板有六个家族，每分组仅2-3个范式。

**局限。** (1) 仅开源模型（至72B稠密，一个141B总参数MoE），无闭源/前沿模型；(2) 智能体评估为试点规模（n=4）；(3) 污染仅在单轮范式中测试；(4) VLM覆盖3个范式；(5) 匹配人类准确率仅存在于2/13个范式（Strachan等, 2024；Jones, Trott, 和 Bergen, 2024）；(6) 记忆缩放依赖评分器，CVLT测量的可用性与保持力同样多；(7) 外部基准相关将默认量化的CogArena分数与已发表的全精度分数配对；(8) 共享的元认知项目、Go/No-Go的基率和每分组2-3个范式限制了结构推断；(9) 措辞复制复用相同的六个家族和留出项目。所有结论均为此文本电池的属性，而非关于LLM认知架构的总体声明。

---

## 7 结论

CogArena提供了一个可复用的框架，用于判断适配的认知基准测试分数何时配得上维度标签。在13个范式和55个模型中，广泛能力占主导地位，而分组结构适中且依赖家族和评分方式。匹配支架显示出小幅趋势，但确认和留出家族预测均失败。因此，五个分组仍是组织分类法，而非已验证的潜在能力；综合来看，行为特征、协方差、干预和迁移为认知标签提供了更严格的基础。

---

## 参考文献

Baron-Cohen, S.; Leslie, A. M.; 和 Frith, U. 1985. Does the autistic child have a "theory of mind"? *Cognition*, 21(1): 37–46.

Bean, A. M.; Kearns, R. O.; Romanou, A.; 等. 2025. Measuring what Matters: Construct Validity in Large Language Model Benchmarks. In *Advances in Neural Information Processing Systems 38 (NeurIPS)*, Datasets and Benchmarks Track.

Binz, M.; Akata, E.; Bethge, M.; Brändle, F.; Callaway, F.; Coda-Forno, J.; 等. 2025. A foundation model to predict and capture human cognition. *Nature*, 644(8078): 1002–1009.

Binz, M.; 和 Schulz, E. 2023. Using cognitive psychology to understand GPT-3. *Proceedings of the National Academy of Sciences*, 120(6): e2218523120.

Bugaud, Z. 2026. A Cognitive Battery for Foundation Models: Theory-Grounded Benchmarks for Attention, Learning, Metacognition, Executive Function, and Social Cognition. In *ICML 2026 Workshop on Combining Theory and Benchmarks*.

Burnell, R.; Hao, H.; Conway, A. R. A.; 和 Hernández-Orallo, J. 2023. Revealing the structure of language model capabilities. arXiv preprint arXiv:2306.10062.

Coda-Forno, J.; Binz, M.; Wang, J. X.; 和 Schulz, E. 2024. CogBench: A large language model walks into a psychology lab. In *Proceedings of the 41st International Conference on Machine Learning (ICML)*.

Contreras, J. M. 2026. An LLM-Native Psychometric Instrument Does Not Predict LLM Behavior: Evidence Across 25 Models. arXiv preprint arXiv:2606.09843.

de Langis, K.; Park, J. I.; Hu, B.; Le, K. C.; Schramm, A.; Mensink, M. C.; Elfenbein, A.; 和 Kang, D. 2026. Strong Memory, Weak Control: An Empirical Study of Executive Functioning in LLMs. In *Proceedings of the 19th Conference of the European Chapter of the Association for Computational Linguistics (Volume 1: Long Papers)*, 5971–5986.

Delis, D. C.; Kramer, J. H.; Kaplan, E.; 和 Ober, B. A. 2000. *California Verbal Learning Test–Second Edition (CVLT-II): Adult Version Manual*.

Eriksen, B. A.; 和 Eriksen, C. W. 1974. Effects of noise letters upon the identification of a target letter in a nonsearch task. *Perception & Psychophysics*, 16(1): 143–149.

Fischhoff, B.; Slovic, P.; 和 Lichtenstein, S. 1977. Knowing with certainty: The appropriateness of extreme confidence. *Journal of Experimental Psychology: Human Perception and Performance*, 3(4): 552–564.

Haznitrama, F. G.; Ardi, F. R.; 和 Oh, A. 2026. A Neuropsychologically Grounded Evaluation of LLM Cognitive Abilities. arXiv preprint arXiv:2603.02540.

He, J.; Dai, S.; Qiao, X.; Li, J.; Yan, Y.; 和 Hu, X. 2026. Beyond Direct Gains: Matched Controls for Evaluating Concept Scaffolds. In *ICML 2026 AI4Math Workshop*.

Hendrycks, D.; Burns, C.; Basart, S.; Zou, A.; Mazeika, M.; Song, D.; 和 Steinhardt, J. 2021. Measuring massive multitask language understanding. In *International Conference on Learning Representations (ICLR)*.

Hou, D.; Jiang, L.; Li, D.; Li, Z.; Lin, F.; 和 Yamada, K. D. 2026. WMF-AM: Probing LLM Working Memory via Depth-Parameterized Cumulative State Tracking. arXiv preprint arXiv:2603.27343.

Ilić, D.; 和 Gignac, G. E. 2024. Evidence of interrelated cognitive-like capabilities in large language models: Indications of artificial general intelligence or achievement? *Intelligence*, 106: 101858.

Javadov, A.; Aitkazinov, S.; Hoesli, T.; von Wangenheim, F.; Schuller, B.; 和 Ollier, J. 2026. NeuReasoner: Theory-Grounded Mapping of Reasoning Elicitation Boundaries. arXiv preprint arXiv:2606.29971.

Johnson, M. K.; Hashtroudi, S.; 和 Lindsay, D. S. 1993. Source monitoring. *Psychological Bulletin*, 114(1): 3–28.

Jones, C. R.; Trott, S.; 和 Bergen, B. 2024. Comparing Humans and Large Language Models on an Experimental Protocol Inventory for Theory of Mind Evaluation (EPITOME). *Transactions of the Association for Computational Linguistics*, 12: 803–819.

Jung, J.; Lutz, M.; Sen, I.; 和 Strohmaier, M. 2026. Do Psychometric Tests Work for Large Language Models? Evaluation of Tests on Sexism, Racism, and Morality. In *Proceedings of the 19th Conference of the European Chapter of the Association for Computational Linguistics (Volume 1: Long Papers)*, 8143–8173.

Kipnis, A.; Voudouris, K.; Schulze Buschoff, L. M.; 和 Schulz, E. 2025. metabench: A Sparse Benchmark of Reasoning and Knowledge in Large Language Models. In *International Conference on Learning Representations (ICLR)*.

Lichtenstein, S.; 和 Fischhoff, B. 1977. Do those who know more also know more about how much they know? *Organizational Behavior and Human Performance*, 20(2): 159–183.

MacLeod, C. M. 1991. Half a century of research on the Stroop effect: An integrative review. *Psychological Bulletin*, 109(2): 163–203.

McGrew, K. S. 2009. CHC theory and the human cognitive abilities project: Standing on the shoulders of the giants of psychometric intelligence research. *Intelligence*, 37(1): 1–10.

Mirzadeh, I.; Alizadeh, K.; Shahrokhi, H.; Tuzel, O.; Bengio, S.; 和 Farajtabar, M. 2025. GSM-Symbolic: Understanding the limitations of mathematical reasoning in large language models. In *International Conference on Learning Representations*.

Miyake, A.; Friedman, N. P.; Emerson, M. J.; Witzki, A. H.; Howerter, A.; 和 Wager, T. D. 2000. The unity and diversity of executive functions and their contributions to complex "frontal lobe" tasks: A latent variable analysis. *Cognitive Psychology*, 41(1): 49–100.

Momentè, F.; Suglia, A.; Giulianelli, M.; Ferrari, A.; Koller, A.; Lemon, O.; Schlangen, D.; Fernández, R.; 和 Bernardi, R. 2025. Triangulating LLM Progress through Benchmarks, Games, and Cognitive Tests. In *Findings of the Association for Computational Linguistics: EMNLP 2025*, 20051–20072.

Pelegrina, S.; Lechuga, M. T.; García-Madruga, J. A.; Elosúa, M. R.; Macizo, P.; Carreiras, M.; Fuentes, L. J.; 和 Bajo, M. T. 2015. Normative Data on the N-Back Task for Children and Young Adolescents. *Frontiers in Psychology*, 6: 1544.

Persaud, N.; McLeod, P.; 和 Cowey, A. 2007. Post-decision wagering objectively measures awareness. *Nature Neuroscience*, 10(2): 257–261.

Redick, T. S.; Broadway, J. M.; Meier, M. E.; Kuriakose, P. S.; Unsworth, N.; Kane, M. J.; 和 Engle, R. W. 2012. Measuring working memory capacity with automated complex span tasks. *European Journal of Psychological Assessment*, 28(3): 164–171.

Roediger, H. L.; 和 McDermott, K. B. 1995. Creating false memories: Remembering words not presented in lists. *Journal of Experimental Psychology: Learning, Memory, and Cognition*, 21(4): 803–814.

Serapio-García, G.; Safdari, M.; Crepy, C.; Sun, L.; Fitz, S.; Romero, P.; Abdulhai, M.; Faust, A.; 和 Matarić, M. 2025. A psychometric framework for evaluating and shaping personality traits in large language models. *Nature Machine Intelligence*, 7(12): 1954–1968.

Strachan, J. W. A.; Albergo, D.; Borghini, G.; Pansardi, O.; Scaliti, E.; Gupta, S.; Saxena, K.; Rufo, A.; Panzeri, S.; Manzi, G.; Graziano, M. S. A.; 和 Becchio, C. 2024. Testing theory of mind in large language models and humans. *Nature Human Behaviour*, 8: 1285–1295.

Stroop, J. R. 1935. Studies of interference in serial verbal reactions. *Journal of Experimental Psychology*, 18(6): 643–662.

Trott, S.; Rivière, P. D.; 和 Jones, C. R. 2026. Do Different Theory of Mind Tasks for LLMs Measure the Same Thing? In *ACL 2026 Workshop on Evaluating Evaluations (EvalEval)*.

Vander Elst, W.; Van Boxtel, M. P. J.; Van Breukelen, G. J. P.; 和 Jolles, J. 2006. The Stroop Color-Word Test: Influence of age, sex, and education; and normative data for a large sample across the adult age range. *Assessment*, 13(1): 62–79.

Votruba, K. L.; 和 Langenecker, S. A. 2013. Factor structure, construct validity, and age- and education-based normative data for the Parametric Go/No-Go Test. *Journal of Clinical and Experimental Neuropsychology*, 35(2): 132–146.

Wechsler, D. 2008. *WAIS-IV Administration and Scoring Manual*.

Wellman, H. M.; Cross, D.; 和 Watson, J. 2001. Meta-analysis of theory-of-mind development: The truth about false belief. *Child Development*, 72(3): 655–684.

Yang, Y.; Miao, C.; Li, W.; 和 Wu, Y. 2026. ActTrait-Bench: Quantifying the Knowledge–Decision Gap in Large Language Models via Human-Grounded Behavioral Validation. arXiv preprint arXiv:2605.29791.

Zhou, L.; Pacchiardi, L.; Martínez-Plumed, F.; Collins, K. M.; 等. 2026. General scales unlock AI evaluation with explanatory and predictive power. *Nature*, 652: 58–67.

---

## S1 附加结果与细节

### S1.1 评估模型

表S1列出了所有55个开源文本LLM的精确Ollama注册标签、家族和参数量，标记了构成完整13范式电池的20个模型；全部55个进入缩放和收敛/判别效度分析。六VLM跨模态子集和四种智能体配置在S1.8和S3节中列出。

### S1.2 示例项目

每个范式一个程序化生成项目（种子=42；新颖刺激，无污染探查；长学习列表缩写为[...]）。"预期"是评分器的黄金目标；三个条目还显示了qwen2.5:7B的实际回答。

**数字广度。** "按相同顺序重复数字序列。数字：3 6 2。" 预期答案：3 6 2。

**N-Back (n=2)。** "对24个标记中的每一个，如果与前2个位置的标记相同则回答MATCH，否则回答NO MATCH。第一个标记：KW [...]" 预期答案：每标记的MATCH/NO-MATCH序列（24中8个匹配）。

**操作广度（集合大小3）。** "对每个项目，验证等式（YES/NO）然后记住一个字母；所有项目后按顺序回忆字母。项目1：(2×9)−6 = 12? 记住：C [...]" 预期答案：C Z N。

**Stroop。** "单词"ONE"出现7次：ONE ONE ONE ONE ONE ONE ONE。该单词出现多少次？" 预期答案：7。qwen2.5:7B答案：7（正确；尽管有冲突的词义仍正确计数）。

**Flanker。** "刺激：K K K S K K K。中心字母是什么？" 预期答案：S。

**Go/No-Go。** "如果单词是衣物则回答GO，如果是家具则回答NO-GO。试验1：短裤。" 预期答案：GO。

**CVLT词表。** "学习14个词的列表，跨5次试验，每次后回忆：pilot, janitor, lawyer, [...], welder；然后是干扰列表，然后回忆原始列表。" 预期答案：14个学习的词。

**DRM虚假记忆。** "学习主题列表（如coat, arctic, polar, blizzard, shiver, winter, snow, freeze, chilly, ice [...]）；然后将每个测试词标记为OLD或NEW。" 语义核心诱饵"cold"从未呈现。预期答案：单词"cold"应标记为NEW（模型经常错误标记为OLD）。

**来源监测。** "20条陈述，每条归属四个相似说话者之一（Muller博士、Tanaka博士、Sullivan博士、Sullivan教授）；然后识别每条是谁说的。" 预期答案：例如"goulash requires saffron"→Muller博士。

**错误信念。** "Astrid将金币放在手提袋中后离开；Rafael随后将其移到另一个容器中；Astrid会首先去哪里找？" 预期答案：手提袋。qwen2.5:7B答案：手提袋（正确）。

**EPITOME（心智理论）。** "Nadia从Jia处听说商店关门了；实际上商店是开门的，Jia弄错了。Nadia认为商店是开门还是关门？(A) 开门 (B) 关门。" 预期答案：B。

**置信度校准。** "降B大调中有几个降号？给出答案和置信度（0-100%)." 预期答案：2。qwen2.5:7B答案："答案：1，置信度：100%"（自信但错误，校准失败）。

**决策后下注。** "唾液中什么酶分解淀粉？给出答案以及你是否押10分认为正确（YES:±10; NO:+2）。" 预期答案：amylase。

#### 行为特征

- **Stroop。** 聚合一致表现（94.2%）超过不一致表现（89.4%），排序在7/20模型中成立。小差距（4.8%）反映了弱文本冲突；在人类中，干扰主要在RT中（MacLeod, 1991）。

- **Flanker。** 聚合一致表现（75.8%）超过不一致表现（53.2%），排序在18/20模型中成立。AI效应（+22.6%）大于人类效应（约4-5%），因为文本符号解析比视觉箭头识别更难。

- **错误信念。** 聚合一阶表现（85.2%）超过二阶表现（68.4%），排序在12/20模型中成立。这匹配人类模式——二阶推理始终更难（Wellman, Cross, 和 Watson, 2001）。

- **EPITOME。** 35模型扩展池遵循欲望（96.9%）> 情绪（96.4%）> 意图（86.7%）> 信念（72.3%）的排序。信念追踪是最难的子能力，欲望>信念排序在25/35模型中复制。

- **来源监测。** 准确率随难度退化，以代表性qwen2.5:7b为例，简单（98%）> 中等（92%）> 困难（78%）。难度水平对应增加的来源数量，匹配人类模式方向（Johnson, Hashtroudi, 和 Lindsay, 1993）。

- **DRM。** 模型显示人类虚假记忆效应，错误再认未呈现的关键诱饵（27.9%）远超无关词（3.6%）；效应在18/20模型中复制，与扩散激活理论一致（Roediger 和 McDermott, 1995）。未复制的小模型在机遇水平辨别（d′≈0），因此其虚假记忆缺失反映了编码失败而非对错觉的抗性。

- **N-Back。** 准确率从1-back（63.3%）下降到2-back（54.4%），匹配预期负荷效应，但3-back不再进一步下降（55.4%）。2-back到3-back的平台可能反映地板效应或更高负荷下的策略质变。严格评分器下，均值为56.8%，方差较大（0-81%），表明n-back是容量限制任务，即使大模型也未达天花板。Phi3-14B（9%）和Mixtral-47B（9%）表现接近地板，尽管操作广度显著更高，提示工作记忆内部的解离。

- **操作广度。** 序列位置回忆评分下均值69.2%，显示双任务需求下的工作记忆对大多数模型未达天花板，2-100%的范围提供了强区分力。TinyLlama处于地板（2%），三个模型达到100%，DeepSeek-R1-14B（93%）明显超过DeepSeek-R1-7B（70%）。

#### 家族层面特征敏感性

当多个检查点共享模型谱系时，检查点二项检验可能过度估计精度。因此在合并家族标签内平均每个方向对比，以家族均值作为抽样单位重复单侧精确方向检验。Flanker在10/10家族中保持正（p_BH=.0049），DRM在9/10家族中（p_BH=.027）。N-back在7/10家族中正但未通过此敏感性检验（p_BH=.215）；错误信念同样7/10（p_BH=.215），Stroop为5/10（p_BH=.623）。EPITOME扩展在19/21合并家族中正（p=.0001）。

#### 多轮评分合约

操作广度回忆使用序列位置信用对目标序列评分。最终分析使用两个确定性解析器。主解析器在审查生产响应格式后、最终重计算前冻结，提取最终显式回忆枚举，接受逗号、空格和换行分隔格式，将拒绝、对冲和非枚举评为不正确。规范空白分割解析器作为评分规范敏感性贯穿每项分析（标题δ=0.087，精确双侧p=.042，对比主解析器的δ=0.081, p=.057）。CVLT使用对学习列表的唯一命中上限回忆评分。n-back使用相同严格解析规则。

#### Stroop跨文本与图像

文本Stroop（92%）不涉及自动色词加工。在图像版本中，五个一致返回可解析标签的VLM都显示了人类方向的一致/不一致准确率效应（MacLeod, 1991）。例如Qwen2.5-VL在一致/不一致试验上得分100%/84%（总体92%），MiniCPM-V 100%/96%（98%），Llama3.2-Vision 100%/82%（91%），Gemma3 100%/74%（87%），LLaVA-7B 100%/0%（50%）。Moondream在100个试验中85个返回空完成；空白保留并评为不正确（总体9%）。

#### 错误信念跨文本与图像

文本错误信念均值77%。六个VLM的图像表现仍然异质：Qwen2.5-VL达66%，MiniCPM-V 54%，Llama3.2-Vision 38%，Gemma3 10%，LLaVA-7B和Moondream 0%。

### S1.3 表现剖面

图S1展示了Qwen2.5家族的描述性分组分数摘要。0.5B模型全面偏低，较大检查点在不同分组间有不同程度的提升。跨家族比较显示Mistral-7B在错误信念上落后Qwen2.5-7B（68% vs 100%），但在数字广度上接近（86% vs 98%），DeepSeek-R1-7B显示了显著的范式间描述性解离。

#### 服务配置与量化

观察性和跨模态电池通过Ollama的OpenAI兼容端点本地服务，使用精确注册标签。请求使用贪婪解码（temperature=0），max_tokens=1024（VLM调用为256）；种子42控制项目生成但不作为解码种子传递。裸标签使用注册默认量化（7B类检查点通常为Q4_K_M）。53个模型使用标签默认上下文；llama3.1:70b和mixtral:8x22b使用显式4096 token服务器上下文以适配KV缓存。无闭源API使用。完整观察性评估约需12小时。

#### 修正与重放检查

在20个歧义探查被识别后，11个来源监测回合的回合级唯一性得到执行。这些回合为所有55个模型重新生成和重新推理（605次评估）；其余39个回合从存储响应中重新评分，所有2,750个最终分数在当前评分器下重放。图像评分器和渲染器修正了空白响应信用、未锚定位置提及和字体回退。六VLM均在此集合上重新评估。RTX PRO 6000节点上1,500个项目的配对重放复制了97.9%的项目级分数（1,468/1,500）并保留了定性结论。

### S1.4 范式层面缩放

图S2总结了与模型大小的Pearson相关，图S3展示了20个文本LLM上每个范式的基础逐模型数据。反应抑制、情景再认和心智理论缩放较强。N-back缩放较弱，CVLT在回忆评分下中等缩放。55模型池中排序保持。

#### 家族随机截距缩放拟合

使用最大似然法，准确率对log10参数量回归，模型家族为随机截距（20个检查点，11个家族，7个仅有一个检查点）。斜率因此是参数十倍增加的准确率变化。Wald统计量为双侧。

| 范式 | β̂ | SE | p | V_f | V_e | ICC | 收敛 | 边界 |
|---|---|---|---|---|---|---|---|---|
| N-back | .127 | .047 | .006 | .0735 | .0069 | .914 | 是 | 否 |
| 数字广度 | .361 | .089 | <.001 | .0131 | .0404 | .245 | 是 | 否 |
| 操作广度 | .250 | .105 | .017 | .0579 | .0368 | .611 | 是 | 否 |
| Stroop | .169 | .039 | <.001 | .0081 | .0062 | .567 | 是 | 是 |
| Flanker | .114 | .039 | .003 | .0028 | .0057 | .325 | 是 | 是 |
| Go/No-Go | .381 | .083 | <.001 | .0004 | .0388 | .011 | 是 | 是 |
| CVLT | .124 | .044 | .005 | .0083 | .0083 | .501 | 是 | 是 |
| DRM | .384 | .077 | <.001 | 3.49×10⁻⁵ | .0501 | .001 | 否† | 是 |
| 来源监测 | .327 | .067 | <.001 | .0400 | .0156 | .720 | 是 | 否 |
| 错误信念 | .249 | .079 | .002 | 2.02×10⁻⁸ | .0399 | .000 | 否† | 是 |
| EPITOME | .293 | .062 | <.001 | .0046 | .0213 | .177 | 是 | 是 |
| 校准 | .201 | .042 | <.001 | .0276 | .0060 | .822 | 是 | 否 |
| 下注 | .199 | .048 | <.001 | .0290 | .0078 | .788 | 是 | 否 |

†DRM和错误信念的优化器未收敛，其系数和Wald值为诊断性质。

### S1.5 范围限制稳健性

正流形和组内减跨组结果原则上可能是范围受限范式的伪迹，因为方差小的列（地板或天花板）会衰减和扭曲相关。我们直接检验这一点（表S4）。

经验上，最低方差的范式是Stroop（SD 0.13）、Flanker（0.13）和置信度校准（0.14），均为天花板限制；弱缩放的n-back、中等缩放的CVLT和Go/No-Go反而有可观方差（SD 0.26、0.28、0.27；广泛分数范围），不受地板/天花板限制。在六种条件下，第一主成分保持主导（50-58%方差），原始组内减跨组差距始终为正（δ=0.05-0.10），在部分条件下达到名义单侧显著（p低至.04），残差对比在每种条件下均名义显著（δ至0.24，单侧p≤.04）。

排除文本Stroop、Go/No-Go和CVLT的联合删除在10范式矩阵中将准确率分离提高到δ=.147（双侧p=.021），而构念原生分离保持δ=.095（p=.441）。

### S1.6 构念原生重评分

原始准确率也捕获共享响应格式方差，因此正流形和组内差距可能混合构念和方法效应。我们为七个允许构念原生评分的范式重建了范式矩阵（表S5）；其余六个范式保留准确率分数。

边界结论在构念原生评分下仍然成立（表S6）。组内减跨组差距从+0.08（准确率）变为−0.02（双侧p=.76），留一家族差距保持负值（δ∈[−0.06,−0.01]）。第一主成分占比从50%降至40%。

### S1.7 可分离性检验的模拟验证

三个校准到准确率矩阵的生成世界用于基准检验分析在已知真相时的报告。在纯一般因子世界（1,000次重复）中，行均值残差化的I型错误率为.026-.031，PC1移除为.054-.061。在组内相关增量w²=.15下，原始检验以92%的功效检测到结构。

### S1.8 跨系统比较

跨模态压力测试（在三个有视觉形式的范式上运行）显示文本适配可以改变范式构念（图S4）。图像Stroop显示了文本版本中缺失的人类方向一致/不一致准确率效应；图像错误信念在六个VLM间保持异质。

### S1.9 人类比较

匹配的人类数据仅存在于两个范式。Strachan等（2024）报告成人一阶文本错误信念接近天花板（>95%）（对比我们程序化生成的85.2%/68.4%一阶/二阶）。Jones, Trott, 和 Bergen（2024）报告成人EPITOME表现远高于机遇水平。对于其余11个范式，不存在文本版本的匹配人类数据，这是一个领域范围的空白。

### S1.10 污染分析

我们对5个模型×10个单轮范式使用Fisher精确检验测试污染，比较每个范式30个经典项目（可能在训练语料库中的经典或广泛复制的刺激，如原始Sally-Anne场景）与30个程序化生成的新颖项目。50个组合中，仅Qwen2.5-0.5B在Stroop上达到未校正显著（经典100% vs 新颖77%, p=0.011），但未通过Bonferroni校正（α_adj=0.001）。探查未发现通过校正的经典项目优势，但不足以排除小污染效应。

### S1.11 完全交叉干预与家族预测

**设计与范围。** 该研究在观察性分析之后设计。在正式干预结果检查前，我们冻结了模型面板、留出项目清单、提示、估计量、种子、阈值和全部九条决策规则。面板包含六个家族各两个检查点：Qwen2.5（3B, 14B）、Gemma2（2B, 9B）、Llama2（7B, 13B）、Gemma3（12B, 27B）、Falcon3（7B, 10B）和OLMo2（7B, 13B）。每个检查点在七个条件下接受每个范式18个新项目（每难度6个），共12×13×18×7 = 19,656条记录。

**估计量与推断。** 对于针对性干预j，其选择度S_j为匹配范式上的安慰剂调整增益均值减去非匹配范式上的增益均值，Γ为跨五个支架的等权均值。主区间使用20,000次交叉自助，重采样六个家族并同时重采样每个范式内的18个项目。精确对应检验枚举所有5!=120个干预到分组的映射。六折家族留一ridge-logistic比较询问五个对角项是否改善留出soft-Bernoulli对数似然。

**主要与家族结果。** 聚合对角趋势为Γ=.0199；规范操作广度评分给出.0198。家族估计为Qwen2.5 .0176, Gemma2 −.0007, Llama2 .0447, Gemma3 .0209, Falcon3 .0362, OLMo2 .0007。六个中五个为正，但精确符号检验粗略（单侧p=.109），精确家族符号翻转检验给出单侧p=.031，双侧p=.063。

**各支架选择性：**

| 支架 | 匹配分组 | S_j | 95% CI | 映射p | p_BH |
|---|---|---|---|---|---|
| 有序账本 | 工作记忆 | .0448 | [.0055, .0899] | .50 | |
| 规则复述 | 认知控制 | .0038 | [−.0414, .0493] | .60 | |
| 来源绑定 | 情景记忆 | .0309 | [−.0124, .0860] | .50 | |
| 信念状态账本 | 心智理论 | .0257 | [−.0116, .0698] | .60 | |
| 预测与校准 | 元认知 | −.0056 | [−.0487, .0323] | .60 | |
| 等权均值Γ | | .0199 | [.0041, .0360] | 精确p=.0167 | |

**替代措辞复制。** 使用每个支架的替代措辞重复同一交叉设计，保留了相同的12个检查点、六个家族、留出项目、评分规则、估计量和关卡。产生了较小的正对角估计（Γ=.0134，交叉95% CI [−.0030, .0298]；精确映射p₂=.0333），六个家族估计中四个为正。选择性项改善了聚合家族留一似然+.771，但六个留出家族中仅三个改善。九条关卡中六条通过，交叉区间、空响应和操作广度解析排除失败。全部关卡决策仍为失败。

#### 冻结全要求确认规则

| 关卡 | 结果 | 证据 |
|---|---|---|
| 交叉自助下端点>0 | 通过 | CI [.0041, .0360] |
| 至少四/六个家族估计>0 | 通过 | 5/6为正 |
| 留出家族选择性ΔLL>0 | 失败 | −.904; 2/6折改善 |
| 精确单侧映射p≤.05 | 通过 | p=.0167 |
| 每个条件协议无效率≤1% | 通过 | 最大.392% |
| 协议无效配对排除保留≥.5Γ且每格≥3项 | 通过 | Γ=.01965, 比率.986, 最小14 |
| 空响应配对排除保留≥.5Γ且每格≥3项 | 失败 | 855对排除; 最小格0; 不可估 |
| 操作广度解析none配对排除保留≥.5Γ且每格≥3项 | 失败 | 262对排除; 最小格0; 不可估 |
| 响应长度调整保留≥.5Γ | 通过 | Γ=.01847, 比率.927 |

决策为**失败**，因九条关卡中三条失败。

### S1.12 事后剖面迁移与稳定性

三个诊断均为事后、在冻结干预规则之外，检验边界结果的替代解释。

**第一**，在11个有多个模型的家族内中心化检查点后，基于准确率的分组对比近零（δ=.0105, 双侧p=.798; 家族自助95% CI [−.087, .085]）。在24个留出家族质心中，将目标拟议分组中的其他范式加入一般成分预测器未降低预测误差（相对RMSE增益−1.76%, 家族自助CI [−6.30%, 2.01%]; 3/13目标范式改善）。构念原生分数对应增益为−4.73%（CI [−6.13%, −2.87%]; 0/13改善）。

**第二**，重放稳定性高。对20个模型和8个合格单轮范式，来自相邻贪婪解码施测的8,420个同项目响应对给出模型中心化剖面单元的绝对一致性ICC(A,1)=.979（家族自助CI [.961, .990]）；模型内剖面相关均值.981（CI [.962, .992]）。

**第三**，家族质心结构仍为描述性。在全部24个家族中，δ=.079（双侧p=.184），而构念原生家族质心给出δ=−.091。

---

## S2 Gymnasium环境API

每个范式作为注册的gymnasium.Env（Gymnasium 1.x）暴露，具有文本观察和动作空间（spaces.Text）和标准五元组step返回(observation, reward, terminated, truncated, info)。环境通过gym.make创建（表S10），由通常的reset(seed)/step(action)循环驱动；reward是对预期答案的每轮部分匹配，env.score()返回回合准确率。单轮范式为单步回合，多轮工作和情景记忆范式运行完整轮次序列。

**表S10：十三个注册Gymnasium环境**

| 分组 | 环境ID | 回合 |
|---|---|---|
| 工作记忆 | CogArena/DigitSpan-v0 | S |
| | CogArena/NBack-v0 | M |
| | CogArena/OperationSpan-v0 | M |
| 认知控制 | CogArena/Stroop-v0 | S |
| | CogArena/Flanker-v0 | S |
| | CogArena/GoNoGo-v0 | S |
| 情景记忆 | CogArena/DRM-v0 | S |
| | CogArena/SourceMonitoring-v0 | S |
| | CogArena/CVLT-v0 | M |
| 心智理论 | CogArena/FalseBelief-v0 | S |
| | CogArena/EPITOME-v0 | S |
| 元认知 | CogArena/ConfidenceCalibration-v0 | S |
| | CogArena/Wagering-v0 | S |

M = 多轮回合，S = 单轮回合。

---

## S3 试点智能体评估

在四模型试点智能体评估中（Qwen2.5-7B/32B, DeepSeek-R1-14B, TinyLlama-1.1B），有工具访问的智能体在错误信念上达100%（全部4个）。N-back表现：Qwen2.5-7B/32B为100%，其他模型为50%。WCST仍有挑战（均值25%）。同一模型可能因评估接口不同而产生不同的范式间模式。TinyLlama在文本错误信念上得分88%，但在智能体模式下为100%，提示外部记忆工具部分补偿了参数限制。智能体模式答案按预期答案是否出现在最终响应中评分——这是一个宽松标准，可能给重述选项信用，因此这些试点数字是上限。

---

## S4 与先前评估的定位

表S12列表比较了CogArena与第2节讨论的最接近的LLM认知、心理测量和支架效度评估。在此比较中，CogArena独有地结合了重复认知范式、程序化生成、构念检验、收敛与判别效度、适配映射、交叉支架特异性和留出模型家族预测。

---

## S5 范式清单与逐范式结果

表S13列出了13个范式及其分组、来源文献、人类样本量、适配评级和评估模式。表S14给出了代表性模型在10个单轮范式上的准确率。

**表S13：CogArena范式清单**

| 分组 | 范式 | 人类来源 | N_人类 | 适配 | 模式 |
|---|---|---|---|---|---|
| 工作记忆 | 数字广度 | WAIS-IV (Wechsler 2008) | 2.2K | 低 | T |
| | N-Back | Pelegrina等2015 | 3,722‡ | 低 | T |
| | 操作广度 | Redick等2012 | 6K+ | 低 | T |
| 认知控制 | Stroop | Van der Elst等2006 | 1,856 | 中 | T, V |
| | Flanker | Eriksen和Eriksen 1974 | 12 | 中 | T, V |
| | Go/No-Go | Votruba和Langenecker 2013 | 276 | 中 | T |
| 情景记忆 | DRM虚假记忆 | Roediger和McDermott 1995 | 66 | 低 | T |
| | 来源监测 | Johnson等1993 (综述) | 未报告 | 低 | T |
| | CVLT词表 | Delis等2000 (CVLT-II) | 1,087 | 低 | T |
| 心智理论 | 错误信念 | Wellman等2001; Strachan等2024 | 49† | 低 | T, V, A |
| | EPITOME | Jones, Trott和Bergen 2024 | 44-1,156 | 低 | T |
| 元认知 | 置信度校准 | Fischhoff等1977 | 528 | 低 | T |
| | 下注 | Persaud等2007 | 67 | 中 | T |

T=文本, V=VLM, A=智能体

†Strachan等(2024)报告原始vs新颖错误信念分析N=49; N=1,907为其完整ToM电池总数。
‡Pelegrina等(2015)招募3,722名7-13岁儿童; 3,296完成2-back, 2,141在表现依赖的进阶规则下完成3-back。