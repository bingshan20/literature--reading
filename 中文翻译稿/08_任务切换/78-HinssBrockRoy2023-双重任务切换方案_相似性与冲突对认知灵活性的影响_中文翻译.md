# 双重任务切换方案：心理疲劳情境下相似性与冲突对认知灵活性影响的研究

**The double task-switching protocol: An investigation into the effects of similarity and conflict on cognitive flexibility in the context of mental fatigue**

- **作者**：Marcel F. Hinss（¹²，通讯作者）、Anke M. Brock（²，并列贡献）、Raphaëlle N. Roy（¹，并列贡献）
- **机构**：¹ ISAE-SUPAERO，图卢兹大学，法国图卢兹；² ENAC，图卢兹大学，法国图卢兹
- **出处**：*PLOS ONE*, 2023, 18(2): e0279021
- **DOI**：10.1371/journal.pone.0279021
- ** editor**：Gabriel G. De La Torre（西班牙加的斯大学）
- **收稿 / 录用 / 发表**：2022-07-01 / 2022-11-22 / 2023-02-24
- **基金**：法国国防采购局（DGA）CONCORDE 项目（https://www.defense.gouv.fr/dga）；资助方不参与研究设计、数据采集与分析、发表决定或稿件撰写。
- **利益冲突**：作者声明无利益冲突。
- **数据可得性声明**：本研究全部相关数据将在研究完成后公开。
- **文献性质**：⚠️ **注册报告方案（Registered Report Protocol）**——本文是经同行评审**预注册的研究方案**，只包含假设、设计、抽样与分析计划，**不含结果段**。首页明确标注 "REGISTERED REPORT PROTOCOL"，并提示"本文为注册报告，可能在期刊网站有相关联的发表，请查阅文章页"。翻译时保留这一性质，不补写任何结果。
- **入库说明**：2026-12-16 全文入库（编号 #78；"实验二·人类文献对照"线）。PDF 15 页，取自 journals.plos.org 官方 printable 版，md5 `1063b09fa57b3cdc8270fff12a96ee5c0aea` 经核验（与用户提供一致）。这是 e2（任务集切换）**人类对照的关键一手文献**：其数字任务对（LOW/HIGH 与 EVEN/ODD、数字 1–9 去 5）与本论文 e2（e2n）完全同构，且公开原始数据在 Zenodo（record 8355523），已由本论文复算出人类 RT 切换代价（Task1 +142.3 ms、Task2 +133.1 ms）——见 `paperwrite/outputs/实验二_人类文献对照_2026-12-16/人类对照记录_2026-12-16.md`。
- **与论文的关系**：**e2 人类行为层对照的核心锚点**。① 它提供与本论文 e2 相同任务对、相同数字集的**人类数据基线**，使"人类有稳健 RT 切换代价、VLM 行为层为零"的解离得以在同材料上成立；② 它的"相似性（domain 内/间）× 冲突（neutral/internal/external/both）× 心理疲劳（TOT）"三因素设计，为本论文 e2 加难路线（规则相似性、任意 S-R 映射、干扰）提供人类侧的范式先例；③ 其"重配置 vs 干扰"两理论之争直接连到 Kiesel 2010（#75）与 Monsell 2017（#2），是 e2 理论主轴的一部分。

---

## 摘要

大量基础研究聚焦于认知灵活性的机制以及任务切换的相关代价。任务切换代价（task-switching costs）指的是：从一项任务切换到另一项任务之后，反应时与正确率会短暂下降。然而，认知灵活性也影响许多复杂工作环境中的日常生活——在那里，操作者必须执行数项不同的任务。基础研究考察的典型任务与现实应用之间的一个主要差异是：基础研究往往依赖**高度相似**的任务，而现实应用并非如此；在现实应用中，操作者可能在**差异巨大**的任务之间切换。因此，本行为研究旨在检验：在相似任务之间切换与在不相似任务之间切换，其任务切换代价是否不同。所提出的方案让被试在**两对任务**（每对两项任务）之间切换——对与对之间差异更大，而每对内部的两项任务更相似。此外，本研究还考察心理疲劳与干扰（以混淆信息的形式）对认知灵活性的影响。为诱发心理疲劳，将限制被试在各 block 之间的休息。我们预期：任务之间的不相似性将导致更大的任务切换代价。

---

## 1. 引言

认知灵活性——使我们的行为与思维适应环境的能力——是人类认知最重要的方面之一 [1]。研究认知灵活性的一个经典范式是**任务切换范式** [2–7]。该范式要求被试在两项或更多相对简单的任务之间持续切换。结果一致表明：任务间的切换会导致**任务切换代价（TSC）**，表现为切换后反应时延长、出错概率上升 [2–7]。

TSC 的存在引出一个问题：这些效应是如何产生的？有两种主要理论解释这一现象——**推断观（Inference view）**与**重配置观（Reconfiguration view）** [8,9]。

推断观由 Allport 于 1994 年首次提出，认为在切换试次中，先前被激活的任务集（即与该任务相关的组件，Monsell & Mizon, 2006 [13]）会干扰新近激活的任务集。重配置观 [9] 则提出：当任务切换发生时，任务集参数需要被激活，或从长时记忆中提取。

为了验证其中一个理论，大量变量——如准备时间、先前干扰、剩余切换代价、工作记忆、双价性（bivalence）、相似性及其他因素——已被考察其与 TSC 的关系 [4,10–13]。对两种对立理论的综述及各类因素对 TSC 影响的总结，见 [11,14]。

**相似性因素**对认知灵活性研究具有特殊意义，尤其是因为大多数基础研究只关注**非常相似**的任务 [7,15]。在这些设计中，生态效度并不总能得到保证，因为现实中的任务切换可能发生在差异巨大的任务之间。生态效度对认知灵活性之所以重要，是因为研究表明认知灵活性的问题具有重大的现实影响，尤其是在**人机交互（HMI）**领域 [16–20]。

如果要将认知灵活性的基础研究应用于现实情境与问题，就会出现一个问题：这些基础发现在多大程度上也适用于真实情境？如果不是这样，那么考察基础情境中的任务切换与生态有效情境中的任务切换之间的差异就很有价值 [21–23]。这一问题使任务之间的相似性成为理解认知灵活性的关键方面——因为可以认为，经典任务切换范式所涉及的任务 [1] 比复杂操作中操作者所面临的任务切换更为相似 [18]。

已有若干研究考察了相似性及密切相关的效应 [2,21–24]。研究 [2] 向被试呈现不同形状与颜色的矩形，被试必须在两组（每组两项）相似任务之间切换并作二分类判断。任务是判断高度、宽度、色调与强度。其假设（后来得到验证）是：宽度与高度、以及色调与强度任务彼此更为相似。

该研究中的反应是**单价的（univalent）**（每个任务的每种反应可能性都映射到键盘上不同的键，或不同的言语反应）。但刺激是**双价的（bivalent）**——即每个刺激可用于所有任务。双价性之所以值得关注，尤其是在考察任务—规则不一致与任务—规则一致的反应时 [11]：在刺激与反应**都是双价**的研究中（所有键使用相同反应、所有刺激可用于所有任务），任务—规则一致的刺激（即相关任务与无关任务的正确答案相同的刺激）典型地快于任务—规则不一致的刺激（即相关任务正确答案与无关任务正确答案不同 [10]）。这并不直接适用于研究 [15]，因为在那里每个反应映射到不同的键，因此任务—规则不一致的效应被保持恒定。近期研究 [21] 利用了不同任务的类似维度设计。除在两项任务间切换外，切换规则本身也可以不同。Kleinsorge 与 Heuer（1999）[23] 的工作同样使用维度设计，但这里不是相似性，而是把刺激的**相容性**作为第二因素加入。在此基础上进一步扩展的是 Kleinsorge 2004 年的研究 [22]：用析因设计，被试必须在奇偶判断或数值大小判断任务之间切换，同时要么聚焦于数值本身、要么聚焦于所显示数字的位数。因此该研究的被试必须在 4 项不同任务间切换，但除了在两个因素都改变的切换之间外，各任务总有一个共同因素（要么是实际的任务指令，要么是刺激中聚焦的部分）。

由此产生若干问题：在双价设计中出现的不一致效应（当任务相关线索指向答案 A、任务无关线索指向答案 B 时）是否**可加**？也就是说，在采用 4 项任务的任务切换设计中，"1 个无关线索偏向错误答案"与"3 个无关线索偏向错误答案"是否有差异？对 TSC 影响更大的是相似性，还是双价性/一致性？如果偏向性线索来自另一项任务，那么它来自更相似还是更不相似的任务，是否有关系？

除了探索这些对理解认知灵活性具有根本意义的问题外，回到生态学关切也有价值。生态情境中的任务切换可能涉及相似性与双价性彼此独立的任务。此处提出的研究同样缺乏生态效度。然而，在或多或少不相似的任务背景下考察认知灵活性的机制，可能促进未来研究去尝试更接近真实世界的、差异巨大的任务。

为了实现关注对生态效度至关重要的因素，我们把**心理疲劳**与**任务时长（time on task, TOT）**确定为重要协变量。虽然使用大量不同任务的研究常表现出随 TOT 反应时上升、正确率下降 [25–27]，但认知灵活性研究表明，TSC 的增大显著超过反应时的总体上升与正确率的总体下降 [28–31]。此外，心理疲劳已被确认为若干复杂操作类型中的风险因素——这些操作同时要求操作者维持一定程度的认知灵活性 [20,32–34]。除复杂操作外，认知灵活性缺陷还与若干精神/心理状况相关。研究表明认知灵活性缺陷与帕金森病、精神分裂症、注意缺陷/多动障碍（ADHD）和抑郁有关 [35,36]。本研究结果也可能有助于理解这些病理在认知灵活性背景下对患者生活的影响。

**注**：在本文预注册的余下部分，我们将不再使用"双价性（bivalency）"一词，而改用**冲突（conflict）**与**一致性（congruency）**。这是因为实验设计中计划了 4 个不同水平的冲突：一个水平只有任务相关线索存在，另三个条件还存在其他任务无关线索。但已决定任务的无关线索**始终是不一致的**。作出这一决定是为了使正确率能够作为因变量与反应时一起评估。如果我们纳入"任务无关线索与任务相关线索指向同一正确答案"的试次，那么当被试作答正确时，就无法判断这一正确反应是基于相关线索还是无关线索。

---

## 2. 假设（必需）

### 2.1 任务切换代价

- **2.1.1** 在任务切换之后，该试次的反应时高于先前未发生切换的同一任务试次的平均反应时。
- **2.1.2** 在任务切换之后，该试次的正确率低于先前未发生切换的同一任务试次的平均正确率。

### 2.2 相似性效应

任务切换代价（假设 1；反应时与正确率）在两项更不相似的任务之间切换时**更为显著**。

### 2.3 冲突效应

- **2.3.1** 不一致刺激将导致更高的反应时，无论该试次是切换试次还是重复试次。
- **2.3.2** 不一致刺激将导致更低的正确率，无论该试次是切换试次还是重复试次。

### 2.4 心理疲劳

- **2.4.1** 随着任务时长增加，反应时将上升，无论试次是切换还是重复。
- **2.4.2** 随着任务时长增加，出错概率将上升，无论试次是切换还是重复。
- **2.4.3** 随着任务时长增加，任务切换代价（假设 1）将增大。

---

## 设计计划

### 3. 研究类型：实验

### 4. 伦理声明

已从图卢兹西南联邦大学研究伦理委员会（Comité d'Éthique de la Recherche—CER）获得伦理同意。书面同意于 2020 年 6 月 2 日获得批准（ID 2022–521）。

### 5. 盲法

采用**被试内设计**。每位被试将完成与其他所有被试相同的试次。

被试会被告知实验目标是研究认知灵活性、且心理疲劳在其中起作用；但**不会被告知具体假设**，以避免需求特征（demand characteristics）。与数据和被试接触的人员知晓研究目标与实验设计（数据分析所必需）。

### 6. 本研究是否有任何额外盲法？

无。

### 7. 研究设计

方案网址：https://www.protocols.io/view/dts-tot-protocol-n92ldzn88v5b/v1

DTS 方案由 4 个子任务组成：2 个基于所呈现刺激的**数值**，2 个基于刺激的**视觉外观**。在数字子任务中，被试要么执行 **LOW/HIGH 任务**，要么执行 **EVEN/ODD 任务**。

- **LOW/HIGH 任务**：被试须判断一个单独的数字是高于还是低于 5，并用按键指示反应。
- **EVEN/ODD 任务**：被试须判断一个刺激（同样是单个数字，但空间位置不同）是偶数还是奇数，同样用按键反应。

在视觉任务中，被试要么执行 **COLD/HOT 任务**（判断刺激是以冷色还是暖色呈现），要么执行 **VERTICAL/HORIZONTAL 任务**（判断一个图案的朝向）。

在任务过程中，被试须完成连续试次，其中任务与刺激都**准独立地（quasi-independently）**逐试次变化。

每个试次向被试呈现 3 条准独立的信息：以任务名形式呈现的当前试次指导语（如 VERTICAL/HORIZONTAL，在实际刺激前 300 ms 呈现），以及以符号或数字形式呈现的两个刺激。被试须根据刺激和指导语尽快用键盘上的 **S 键或 L 键**反应（选择这两个键是因为它们在键盘上处于舒适距离，以避免被试手部劳损；键上会贴标签以便被试识别）。

每个试次共有 **96 种不同条件**（4 任务 × 3 切换条件 × 4 一致性条件 × 2 反应类型）。但由于各任务的表现差异及反应类型不被假设对被试表现有影响，故保留 **12 个主要条件**。

**任务切换条件**：
每个试次（n）根据试次 n−1 的任务归入三种任务切换条件之一。若任务保持不变，则为**重复试次**。若任务发生切换但仍在**同一域内**（LOW/HIGH ↔ EVEN/ODD，或 VERTICAL/HORIZONTAL ↔ COLD/HOT，反之亦然），则视为**内部切换试次**。最后，从一个域切换到另一个域（LOW/HIGH 或 EVEN/ODD ↔ VERTICAL/HORIZONTAL 或 COLD/HOT，反之亦然）视为**外部切换试次**。

（注：任务 3 中的图案在文档中不够清晰，请参见图 2。）

**一致性条件**：
根据所呈现的刺激，一个试次可能对所需正确反应引发不同程度的冲突。当刺激的任务相关信息指示（例如）反应 1 正确，同时存在一个偏向错误反应的非相关线索时，就会发生这种情况。共有 4 种条件：

- **无冲突条件（no-conflict）**：刺激只呈现一条信息——相关信息。图 3 中无冲突条件的刺激不提供与其余 3 项任务中任何一项相关的信息。
- **内部冲突条件（internal conflict）**：增加一条信息，它会在同一域内的另一项任务中指示相反的反应。在例子中，数字 3 是相关数字（由于其位置——被试被指示执行 Even/Odd 任务，该任务始终基于第二个数字），但另一个刺激（数字 2）若任务为 Low/High 任务（即第一个数字相关的任务），则要求被试作出另一反应。
- **外部冲突条件（external conflict）**：类似，唯一差异是非相关任务不是来自同一域，而是来自另一域的任务之一（且始终只有一个）。
- **内部与外部冲突条件（internal & external conflict）**：把前两种冲突条件结合——域内的另一任务和外部任务之一（且始终只有一个）都把被试偏向错误反应。

为避免被试把任务无关线索当作提高表现的策略（Logan & Zbrodoff, 1979），一半试次将包含**一致的**任务无关刺激，另一半包含**不一致的**任务无关刺激。任务无关刺激将始终全部一致或全部不一致。这样做的缺点是：在任务无关刺激一致的试次中，无法判断正确或错误反应是由任务相关还是任务无关刺激造成的。任何需要此判断的分析只能使用任务相关刺激不一致的试次。

数字任务相关刺激的位置选择为：LOW/HIGH 在左、EVEN/ODD 在右，原因如下：假如被试把两个单独数字（如七和一）感知为一个数字七十一，这也不会改变反应。因为 Even/Odd 相关数字位于右侧（在本次讨论中为第 2 位），它决定一个数是奇是偶，与其左侧的数字无关（即 1 和 71 都是奇数）。类似地，第一个数字的大小也在某种程度上独立于第二个数字（7 大于 5，而 71 也大于任何五十几的数）。

**试次设置**：
每个试次以屏幕中央的注视十字开始，持续 350–850 ms（600 ms，带 250 ms 抖动），随后是试次指导语（400 ms）。最后向被试呈现刺激（350 ms），在此期间他们可用按键反应。若被试反应超过 350 ms，刺激消失。一旦记录到反应，新试次即开始（见图 4）。

任务使用 Matlab 中的 PsychToolBox-3（http://psychtoolbox.org/）编写，将在台式计算机上呈现。

### 8. 随机化

被试不进行随机化（被试内设计），但被试完成的试次是**准随机**的——即试次以随机顺序出现，这确保了平衡设计及各试次出现的概率相等。

---

## 抽样计划

### 9. 现有数据

在数据创建**之前**注册。伦理批准于 2022 年 6 月 2 日获得（项目 2022–521，图卢兹西南联邦大学）。

### 10. 数据采集程序

**招募**
- 招募方法：通过电子邮件及研究所大楼内的纸质公告招募被试。
- 招募地点：在 ISAE-SUPAERO 招募。
- 选择标准：受试者须 18–30 岁，至少高中学历，视力与听力正常或矫正至正常，享有社会保障并已签署知情同意书。
- 排除标准：受保护人员、ISAE 以外人员、已知神经心理障碍、显著视觉或听觉损伤、服用精神类药物或物质、g-test 阳性、哺乳期妇女。此外，由于实验性质，色盲者将被排除。

为尽量降低侵犯隐私的风险，按建议我们将列出全部标准（纳入和/或排除），询问被试是否**全部**符合，而不是逐条询问。由于实验性质，被试在签署纳入/排除标准前还将完成色盲测试。我们使用 Ishihara 色盲测试（Hardy 等，1945），该测试在科学与医学领域被广泛应用并验证。

**被试补偿**：
被试将获得礼品券（Illicado, illicado.com）作为报酬。完成后将获得价值 20€ 的券（第一次训练 session 5€，较长的测试 session 15€）。若被试在第一次 session 后退出，仍会被告知他们有权获得 5€ 券。

**流程**：在实验中，被试完成如上所述的 DTS 方案。

被试第一次 session 到达后，先完成 Ishihara 色盲测试，再填写知情同意与信息表。被试被告知可随时提问，并被询问希望用法语还是英语执行任务。随后填写人口学问卷、爱丁堡利手问卷、KSS 和 SPS 量表。接着熟悉 DTS 方案并进行训练 session，直到被试掌握任务达到足够水平。

训练 session 中，被试至少完成 5 个 block（每 block 96 试次；无反馈 3.5 分钟，有反馈 4 分钟）。第一个 block 中，每个试次后给予反馈以提高个体学习率；后续 block 去掉反馈以完全模拟实验条件。5 个 block 后可视需要增加额外训练 block 以确保足够任务表现。若最后完成的 block 相较前一试次仍显示显著改善，可增加额外训练。额外 block 仅在被试明确同意下增加。

训练 session 后，被试再次填写 KSS 与 SPS 量表。第二次 session 安排在第一次后不超过 14 天。第二次 session 程序与第一次大体相似：被试完成一个短得多的第二次训练 session 以帮助回忆任务——完成半个 block（48 试次）带反馈、另半个 block 不带反馈。随后填写 KSS 与 SPS 量表，执行上述实验 DTS 方案。被试完成 5 个 block，每 block 336 试次。block 之间按 Lim 等（2016）的建议短暂休息 28 秒，以避免从 TOT 效应中恢复。

任务完成后，被试再次填写 KSS 与 SPS 量表，然后被致谢并领取报酬（见图 5）。

### 11. 样本量（必需）

所需被试的大致范围使用 G*Power [37] 根据已报告统计量 [3,15] 确定。其报告的效应量范围为 0.84–1.81（f 平方）。对于 alpha = 0.05 的单尾检验，所需样本量范围为 15–25 名被试。这些数字只是近似值，因为我们打算观察的效应与上述研究报告的并不完全相同。我们打算收集 30 名被试的数据，以确保足够的效应量。

---

## 变量

### 12. 操纵变量（可选）

**刺激**：
- **数值**：操纵所呈现刺激的数值。被试将看到数字 1、2、3、4、6、7、8、9 与符号 %、&、€、$ 的组合。
- **颜色**：操纵刺激颜色为暖色（红/橙色系）、冷色（蓝/绿色系）或中性色（灰色系）。
- **图案**：操纵刺激图案为水平朝向、垂直朝向或随机图案。

**任务**：被试根据刺激须完成的任务可调整——如图 1、2 所示，四项任务为 Low/High、Even/Odd、Cold/Hot、Vertical/Horizontal。

**冲突**：根据哪些刺激一起呈现，实验操纵冲突程度。见图 3。

**冲突一致性**：冲突刺激可与任务相关刺激一致或不一致。

**协变量**：
**任务时长（Time on task, TOT）**——被试执行任务的时间长短，将作为心理疲劳的关键协变量指标纳入分析。

### 13. 测量变量（必需）

- **正确率（Accuracy）**：记录任务中正确答案的数量。
- **反应时（Reaction Time）**：记录每个试次的反应时。此处反应时定义为从刺激呈现到反应（按键）的时间。
- **主观问卷数据**：记录若干主观问卷的数据。注：所有问卷将以无纸化数字形式呈现给被试。

**人口学问卷**：包括评估年龄、性别与职业的问题。见 S1 Appendix 附录 5。

**爱丁堡利手问卷**：简版包含 4 个条目（如书写），按 5 点量表评分："总是右手；通常右手；双手同等；通常左手；总是左手"。该简版已被证明是更快速的测量，同时保持信度 [38]。见 S1 Appendix 附录 8。

**KSS**：Karolinska 嗜睡量表（Karolinska Sleepiness Scale）用于测量任一时刻的主观困倦度。它是一个简单的 9 点量表，从"1 = 极度警觉"到"9 = 极度困倦——对抗睡眠"。该量表已验证并被频繁使用，提供简单快速的测量，同时给出可靠结果 [39]。见 S1 Appendix 附录 7。

**SPS / SPF**：疲劳评估使用 Samn-Perelli 疲劳量表（SPF; [40]）。该量表由 7 个点组成，在航空领域用于评估机组疲劳。法语版来自国际民用航空组织的一份报告 [41]，但尚未经过心理测量学验证（见 S1 Appendix 附录 6）。

**Ishihara 色盲测试**：Ishihara 色盲测试 [41] 包含可确定一个人色盲程度与类型的刺激。将以印刷形式呈现，使用美国传染病部门提供的、经版本的测试（见 S1 Appendix 附录 9）。被试被告知，若要获得医学上准确的测试，需要执业医师。若评估中出现色盲嫌疑，将告知被试并建议寻求医疗专业人员。

**St Mary's Hospital 睡眠问卷（QSN; [42]）**：用于评估前一晚的睡眠质量。已制作该问卷的翻译版（见 S1 Appendix 附录 10）。由于使用李克特量表和自由作答，该问卷的计分未标准化。此外，该问卷中增加了两个关于咖啡因摄入的问题。

---

## 分析计划

分析将使用**混合（多层）回归**进行，因为这能同时考虑被试效应与任务效应。

**第一个混合多层回归**以 RT（毫秒）为因变量：
- 自变量：试次类型（Trialtype，3 水平）、冲突（Conflict，4 水平）、冲突一致性（Conflict Congruency，二分类）、反应（Response，二分类）
- 因变量：RT（毫秒）
- 任务时长（Time since task onset）作为协变量纳入

**第二个混合多层逻辑回归**分析正确率：
- 自变量：试次类型（3 水平）、冲突（4 水平）、冲突一致性（二分类）
- 因变量：正确率（二分类）
- 任务时长（自任务开始的时间，和/或试次编号）作为协变量纳入

为同时考虑被试与任务效应，两者都进行虚拟编码（dummy coded）并作为自变量效应纳入两项分析的混合回归中。为确定最合适的协方差结构，分析将首先用**随机截距 + ARMA（或 AR1）**进行。若固定模型被简化，或在自变量效应的斜率方差检验之后，可加入随机斜率。

**预期结果**：基于假设的预期结果详见表 1。

### 14. 推断标准（可选）

一般推断标准为 p < .05。在多重比较中，我们将基于多重比较的校正 Bonferroni 标准调整该标准。

### 15. 数据排除（可选）

为检测并剔除离群值，将采用两个步骤：首先，反应时超过 5 秒的试次将被剔除并计为漏报（misses）。此外，将基于四分位距（IQR）标准进行离群值检测，按条件分组的试次上进行。

### 16. 缺失数据（可选）

数据缺失或不完整的试次将被移除。但由于设计原因，预计不会发生。此外，由于试次数量大，单个缺失试次不应影响结论的统计有效性。

### 17. 探索性分析（可选）

我们预期主观问卷与人口学数据的反应可能是有价值的协变量，能部分解释反应时与正确率的变异；因此在探索性分析中，我们旨在考察这类可能的联系。

行为任务中一个经常被报告的效应是所谓的**反弹效应（rebound effect）**——出错后表现下降。这也可以在解释任务切换代价的背景下加以分析。

### 18. 其他

（无）

---

## 支持信息

**S1 Appendix**（DOCX）

**作者贡献**：
- 概念化：Marcel F. Hinss、Anke M. Brock、Raphaëlle N. Roy
- 数据管理：Marcel F. Hinss
- 方法论：Marcel F. Hinss、Anke M. Brock、Raphaëlle N. Roy
- 监督：Anke M. Brock、Raphaëlle N. Roy
- 写作—初稿：Marcel F. Hinss、Anke M. Brock、Raphaëlle N. Roy
- 写作—审阅与编辑：Marcel F. Hinss、Anke M. Brock、Raphaëlle N. Roy

---

## 表 1 · 假设与对应预期结果

| 假设 | 预期效应 |
|---|---|
| **任务切换代价—RT** | 任务切换后，该试次反应时高于先前未切换的同一任务试次的平均反应时 → 在混合多层回归中，试次类型（切换 vs 重复）效应显著（切换 RT 更高） |
| **任务切换代价—正确率** | 任务切换后，该试次正确率低于先前未切换的同一任务试次的平均正确率 → 在混合多层逻辑回归中，试次类型效应显著（切换正确率更低） |
| **相似性—RT** | 对所有切换试次，若切换发生在不相似任务之间，反应时更长 → 混合多层回归中，试次类型 × 相似性交互显著（不相似切换 RT 更高） |
| **相似性—正确率** | 对所有切换试次，若切换发生在不相似任务之间，正确率更低 → 混合多层逻辑回归中，试次类型 × 相似性交互显著（不相似切换正确率更低） |
| **冲突—RT** | 不一致刺激导致更高反应时，无论切换还是重复 → 混合多层回归中，一致性（一致 vs 不一致）效应显著（不一致试次 RT 更高） |
| **冲突—正确率** | 不一致刺激导致更低正确率，无论切换还是重复 → 混合多层逻辑回归中，试次类型（一致 vs 不一致）效应显著（不一致试次正确率更低） |
| **心理疲劳—RT（主效应）** | 随任务时长增加，反应时上升，无论切换还是重复 → 混合多层回归中 TOT 协变量显著（RT 随时间上升） |
| **心理疲劳—正确率（主效应）** | 随任务时长增加，出错概率上升，无论切换还是重复 → 混合多层逻辑回归中 TOT 协变量显著（正确率随时间下降） |
| **心理疲劳 × 切换—RT** | 任务切换后该试次 RT 高于先前未切换的同一任务试次平均 → 混合多层回归中，试次类型 × TOT 交互显著（随 TOT 增加，切换 RT 更高） |
| **心理疲劳 × 切换—正确率** | 任务切换后该试次正确率低于先前未切换的同一任务试次平均 → 混合多层逻辑回归中，试次类型 × TOT 交互显著（随 TOT 增加，切换正确率更低） |

（原文表 1 中"心理疲劳 × 切换"两行的假设描述文字与前两行重复，实为排版沿用——其对应的预期效应列明确为"试次类型 × TOT 交互"，此处按预期效应列译出，并保留假设文字的原文重复以忠实原文。）

---

## 参考文献

1. Vandierendonck A, Liefooghe B, Verbruggen F. Task switching: Interplay of reconfiguration and interference control. *Psychological Bulletin*. 2010; 136(4):601–26. DOI:10.1037/a0019791. PMID:20565170
2. Arrington CM, Altmann EM, Carr TH. Tasks of a feather flock together: Similarity effects in task switching. *Memory & Cognition*. 2003 Jul; 31(5):781–9. DOI:10.3758/bf03196116. PMID:12956242
3. Cooper PS, Garrett PM, Rennie JL, Karayanidis F. Task Uncertainty Can Account for Mixing and Switch Costs in Task-Switching. *PLOS ONE*. 2015 Jun 24; 10(6):e0131556. DOI:10.1371/journal.pone.0131556. PMID:26107646
4. Mayr U, Kliegl R. Task-set switching and long-term memory retrieval. *J Exp Psychol Learn Mem Cogn*. 2000 Sep 1; 26(5):1124–40. DOI:10.1037//0278-7393.26.5.1124. PMID:11009248
5. Monsell S. Task switching. *Trends in Cognitive Sciences*. 2003 Mar 1; 7(3):134–40. DOI:10.1016/s1364-6613(03)00028-7. PMID:12639695（本库 #52）
6. Monsell S, Sumner P, Waters H. Task-set reconfiguration with predictable and unpredictable task switches. *Memory & Cognition*. 2003 Apr 1; 31(3):327–42. DOI:10.3758/bf03194391. PMID:12795475
7. Rogers RD, Monsell S. Costs of a predictible switch between simple cognitive tasks. *Journal of Experimental Psychology: General*. 1995; 124(2):207–31.（本库 #51）
8. Allport DA, Styles EA, Hsieh S. Shifting intentional set: Exploring the dynamic control of tasks. In: Attention and performance 15: Conscious and nonconscious information processing. 1994 Jan 1;421–52.
9. Logan GD, Gordon RD. Executive control of visual attention in dual-task situations. *Psychol Rev*. 2001 Apr; 108(2):393–434. DOI:10.1037/0033-295x.108.2.393. PMID:11381835
10. Goschke T. Intentional reconfiguration and involuntary persistence in task-set switching. Control of Cognitive Processes: Attention and Performance XVIII, 331–355. 2000 Jan 1; 18.
11. Liefooghe B, Barrouillet P, Vandierendonck A, Camos V. Working memory costs of task switching. *JOURNAL OF EXPERIMENTAL PSYCHOLOGY-LEARNING MEMORY AND COGNITION*. 2008; 34(3):478–94. DOI:10.1037/0278-7393.34.3.478. PMID:18444750
12. Logan GD. Working memory, task switching, and executive control in the task span procedure. *J Exp Psychol Gen*. 2004 Jun 1; 133(2):218–36. DOI:10.1037/0096-3445.133.2.218. PMID:15149251
13. Monsell S, Mizon GA. Can the task-cuing paradigm measure an endogenous task-set reconfiguration process. *J Exp Psychol Hum Percept Perform*. 2006 Jun 1; 32(3):493–516. DOI:10.1037/0096-1523.32.3.493. PMID:16822121
14. Koch I, Poljac E, Müller H, Kiesel A. Cognitive structure, flexibility, and plasticity in human multitasking—An integrative review of dual-task and task-switching research. *Psychological Bulletin*. 2018 Jun; 144(6):557–83. DOI:10.1037/bul0000144. PMID:29517261
15. Arrington CM, Logan G. The Cost of a Voluntary Task Switch. 2004.（本库 #66）
16. Barber D, Reinerman-Jones L, Hidalgo M. Optimizing Military Human-Robot Teaming: An Evaluation of Task Load and Modality Switch Cost. *Proceedings of the Human Factors and Ergonomics Society Annual Meeting*. 2019 Nov 1; 63(1):1751–5.
17. Chen JY, Barnes MJ, Harper-Sciarini M. Supervisory Control of Unmanned Vehicles. Army Research Lab, 2010 Apr.
18. Chen JYC, Barnes MJ. Human–Agent Teaming for Multirobot Control: A Review of Human Factors Issues. *IEEE Trans Human-Mach Syst*. 2014 Feb; 44(1):13–29.
19. Reinerman-Jones L, Taylor G, Sprouse K, Barber D, Hudson I. Adaptive Automation as a Task Switching and Task Congruence Challenge. *Proceedings of the Human Factors and Ergonomics Society Annual Meeting*. 2011 Sep 1; 55(1):197–201.
20. Squire P, Trafton G, Parasuraman R. Human Control of Multiple Unmanned Vehicles: Effects of Interface Type on Execution and Task Switching Times. 2006; 7.
21. Chen Y, Wu J, Li F. Reconfiguration of response rule is more difficult than that of task goal: Behavior and electrophysiological evidence. *Neuroscience Letters*. 2022 Mar 23; 774:136517. DOI:10.1016/j.neulet.2022.136517. PMID:35149197
22. Kleinsorge T. Hierarchical Switching with Two Types of Judgment and Two Stimulus Dimensions. *Experimental Psychology*. 2004 Jan; 51(2):145–9. DOI:10.1027/1618-3169.51.2.145. PMID:15114907
23. Kleinsorge T, Heuer H. Hierarchical switching in a multi-dimensional task space. *Psychological Research*. 1999 Oct 29; 62(4):300–12.
24. Zhu C, Han J. The Higher, More Complicated: The Neural Mechanism of Hierarchical Task Switching on Prefrontal Cortex. *Brain Sciences*. 2022 May; 12(5):645. DOI:10.3390/brainsci12050645. PMID:35625031
25. Csathó Á, van der Linden D, Hernádi I, Buzás P, Kalmár G. Effects of mental fatigue on the capacity limits of visual attention. *Journal of Cognitive Psychology*. 2012 Aug; 24(5):511–24.
26. Guo Z, Chen R, Zhang K, Pan Y, Wu J. The Impairing Effect of Mental Fatigue on Visual Sustained Attention under Monotonous Multi-Object Visual Attention Task in Long Durations: An Event-Related Potential Based Study. *PLOS ONE*. 2016 Sep 28; 11(9):e0163360. DOI:10.1371/journal.pone.0163360. PMID:27681684
27. Sun Y, Lim J, Kwok K, Bezerianos A. Functional cortical connectivity analysis of mental fatigue unmasks hemispheric asymmetry and changes in small-world networks. *Brain and Cognition*. 2014 Mar 1; 85:220–30. DOI:10.1016/j.bandc.2013.12.011. PMID:24463002
28. Lorist MM, Klein M, Nieuwenhuis S, Jong RD, Mulder G, Meijman TF. Mental fatigue and task control: Planning and preparation. 2000;12.
29. Plukaard S, Huizinga M, Krabbendam L, Jolles J. Cognitive flexibility in healthy students is affected by fatigue: An experimental study. *Learning and Individual Differences*. 2015 Feb; 38:18–25.
30. Yu D, Antonik CW, Webber F, Watz E, Bennett W. Correction to: Multi-modal physiological sensing approach for distinguishing high workload events in remotely piloted aircraft simulation. *Hum-Intell Syst Integr*. 2021 Jun; 3(2):201–11.
31. Petruo VA, Mückschel M, Beste C. On the role of the prefrontal cortex in fatigue effects on cognitive flexibility—a system neurophysiological approach. *Sci Rep*. 2018 Apr 23; 8(1):6395. DOI:10.1038/s41598-018-24834-w. PMID:29686384
32. Caid S, Hauret D, Wolff M, Mollard R. Fatigue study and discourse analysis of french uninhabited aerial vehicle (UAV) operators to understand operational issues. In: Proc. 15th Ergo'IA Conference. 2016. p.1–8.
33. Jahanpour ES, Berberian B, Imbert JP, Roy RN. Cognitive fatigue assessment in operational settings: a review and UAS implications. *IFAC-PapersOnLine*. 2020 Jan 1; 53(5):330–7.
34. Squire PN, Parasuraman R. Effects of automation and task load on task switching during human supervision of multiple semi-autonomous robots in a dynamic environment. *Ergonomics*. 2010 Aug 1; 53(8):951–61. DOI:10.1080/00140139.2010.489969. PMID:20658389
35. Levin ME, MacLane C, Daflos S, Seeley JR, Hayes SC, Biglan A, et al. Examining psychological inflexibility as a transdiagnostic process across psychological disorders. *Journal of Contextual Behavioral Science*. 2014 Jul 1; 3(3):155–63. DOI:10.1016/j.jcbs.2014.06.003. PMID:29057212
36. Ravizza SM, Salo RE. Task Switching in Psychiatric Disorders. In: Grange J, Houghton G, editors. Task Switching and Cognitive Control. Oxford University Press; 2014. p.300–31.
37. Faul F, Erdfelder E, Lang AG, Buchner A. G*Power 3: a flexible statistical power analysis program for the social, behavioral, and biomedical sciences. *Behav Res Methods*. 2007 May; 39(2):175–91. DOI:10.3758/bf03193146. PMID:17695343
38. Veale JF. Edinburgh Handedness Inventory—Short Form: a revised version based on confirmatory factor analysis. *Laterality*. 2014; 19(2):164–77. DOI:10.1080/1357650X.2013.783045. PMID:23659650
39. Kaida K, Takahashi M, Åkerstedt T, Nakata A, Otsuka Y, Haratani T, et al. Validation of the Karolinska sleepiness scale against performance and EEG variables. *Clinical Neurophysiology*. 2006 Jul 1; 117(7):1574–81. DOI:10.1016/j.clinph.2006.03.011. PMID:16679057
40. Gander PH, Mangie J, van den Berg MJ, Smith AAT, Mulrine HM, Signal TL. Crew Fatigue Safety Performance Indicators for Fatigue Risk Management Systems. *Aviation, Space, and Environmental Medicine*. 2014 Feb; 85(2). DOI:10.3357/asem.3748.2014. PMID:24597158
41. Hardy LH, Rand G, Rittler MC. Tests for the Detection and Analysis of Color-Blindness. I. The Ishihara Test: An Evaluation. *J Opt Soc Am*. 1945 Apr 1; 35(4):268–75.
42. Ellis BW, Johns MW, Lancaster R, Raptopoulos P, Angelopoulos N, Priest RG. The St. Mary's Hospital Sleep Questionnaire: A Study of Reliability. *Sleep*. 1981 Sep; 4(1):93–7. DOI:10.1093/sleep/4.1.93. PMID:7232974

---

## 术语对照

| 英文 | 中文 | 备注 |
|---|---|---|
| cognitive flexibility | 认知灵活性 | Miyake 三分中的 shifting |
| task-switching cost (TSC) | 任务切换代价 | 切换试次 − 重复试次 |
| task set | 任务集 | 组件 + 连接 + 参数的配置 |
| inference view | 推断观 | Allport 1994：先前任务集干扰新任务集 |
| reconfiguration view | 重配置观 | 切换时从长时记忆激活/提取任务集参数 |
| internal switch | 内部切换 | 同域内两任务间切换（LOW/HIGH ↔ EVEN/ODD） |
| external switch | 外部切换 | 跨域切换（数字域 ↔ 视觉域） |
| bivalency / univalency | 双价 / 单价 | 刺激或反应能否用于所有任务 |
| conflict / congruency | 冲突 / 一致性 | 本文改用此二词替代 bivalency |
| no-conflict / internal / external / both conflict | 无冲突 / 内部 / 外部 / 双重冲突 | 4 个冲突水平 |
| time on task (TOT) | 任务时长 | 心理疲劳的协变量 |
| mental fatigue | 心理疲劳 | 通过限制 block 间休息诱发 |
| KSS (Karolinska Sleepiness Scale) | Karolinska 嗜睡量表 | 主观困倦 9 点量表 |
| SPS / SPF (Samn-Perelli Fatigue scale) | Samn-Perelli 疲劳量表 | 航空机组疲劳 7 点量表 |
| registered report protocol | 注册报告方案 | 预注册、同行评审、无结果段 |
| demand characteristics | 需求特征 | 被试因猜知假设而改变行为 |
| rebound effect | 反弹效应 | 出错后表现下降 |
| mixed multilevel regression | 混合多层回归 | 同时建模被试与任务效应 |

---

## 与三项实验的关联

| 实验 | 关联度 | 具体依据 |
|---|---|---|
| **e1** Stroop-like | ○ 背景 | ① 本文的"冲突/一致性"操纵（任务无关线索偏向错误反应）与 Stroop 一致性效应共享"无关维度干扰相关维度"的结构；② 但其冲突始终是"不一致"，为测正确率而设计，与 e1 的 cC/cI/iC/iI 序列结构不同；③ "反弹效应（出错后表现下降）"与 e1 的冲突适应/错误后调节有理论呼应 |
| **e2** sequence CSI（任务集切换） | **● 核心（人类对照锚点）** | ① 数字任务对 LOW/HIGH（与 5 比大小）× EVEN/ODD（奇偶）与数字集 1–9 去 5，与 e2（e2n）**完全同构**——是"同任务对、同数字集"的人类对照锚点；② 其公开原始数据（Zenodo 8355523）已被本论文复算出人类 RT 切换代价 Task1 +142.3 ms / Task2 +133.1 ms、正确率代价 −2.1%/−3.8%，与 e2 的 VLM 行为零代价构成**行为层解离**；③ "内部切换（同域）/ 外部切换（跨域）"的区分为 e2 加难路线（相似性、任务对跨度）提供人类范式先例；④ "推断观 vs 重配置观"双理论直接连到 e2 理论主轴（Monsell 2017, #2；Kiesel 2010, #75）；⑤ 其"4 任务 × 3 切换 × 4 冲突 × 2 反应"的析因设计是 e2 从二任务扩展到多规则/高难设计的参照 |
| **e3** N-back probe | ○ 背景 | ① 心理疲劳与任务时长（TOT）效应、主观疲劳量表（KSS/SPF）与 e3 长时间维持中的衰减/漂移共享"时间进程"关切；② 但不涉及 N-back 或工作记忆更新，仅为背景 |

**引用提示**：论文写"任务切换范式的人类直接证据""同任务对（奇偶/大小）的人类 RT 切换代价基线""相似性/冲突/心理疲劳对切换代价的调节""内部 vs 外部切换""推断观 vs 重配置观"均引本文（Hinss et al., 2023）。⚠️ 使用纪律：本文是**注册报告方案**（无结果段），引用其"预期/假设"时须明确写成"其预注册假设预期……"，不得写成"本文发现……"；人类数据基线引其 **Zenodo 公开原始数据** + 本论文复算（见人类对照记录），而非本文正文（本文无结果）。其任务有 cue、逐试次随机切换、另有视觉/冲突维度，与本论文 e2 的整块切换、图片通路、二分类反应不同，对照时须写明差异。
