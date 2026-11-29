# ImageNet：一个大规模层级图像数据库

> **原文**：Deng, J., Dong, W., Socher, R., Li, L.-J., Li, K., & Fei-Fei, L. (2009). ImageNet: A Large-Scale Hierarchical Image Database. In *Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR 2009)*, pp. 248–255. DOI 10.1109/CVPR.2009.5206848.
> **译文说明**：学术中文翻译，全文译（原文 8 页 CVPR，含图 1–12、表 1 与 28 条参考文献）。术语首次出现处括注英文。本文以 WordNet 的 synset 层级为骨架构建大规模图像数据库，是「以语言组织的概念结构为视觉提供分类骨架」的工程实证，也是当代 VLM 训练数据范式的起点。对论文的用途：e1 引言段 A 的计算机视觉史对照（增1 WordNet → 增2 ImageNet → 词表限制 VLM 答案空间）。
> **核验**：PDF 扉页级 PASS（2026-11-28，Stanford Vision Lab 官方 PDF，8 页，标题/六作者/Princeton/页码 248–255/DOI 多源交叉确认）；收录于 `paper/11_Language_and_Thought_语言与思维/`。

---

## 摘要

互联网上图像数据的爆炸式增长，有望催生更精密、更稳健的模型与算法，用于索引、检索、组织图像与多媒体数据并与之交互。但究竟如何利用与组织这些数据，仍是一个关键问题。本文提出一个名为 **ImageNet** 的新数据库：一个建立在 WordNet 结构主干之上的大规模图像**本体**（ontology）。ImageNet 的目标是用平均 500–1000 张干净、全分辨率的图像填充 WordNet 约 80,000 个 synset 中的大多数，由此形成按 WordNet 语义层级组织起来的数千万张带标注图像。本文对 ImageNet 的当前状态做了详细分析：12 个子树、5247 个 synset、合计 320 万张图像。我们表明，ImageNet 在规模与多样性上远大于现有图像数据集，且准确率高得多。构建如此大规模的数据库是一项挑战性任务；我们描述了利用 Amazon Mechanical Turk 的数据采集方案。最后，我们通过物体识别、图像分类和自动物体聚类三个简单应用展示 ImageNet 的有用性。我们希望 ImageNet 的规模、准确率、多样性和层级结构能为计算机视觉界及更广泛领域的研究者提供无可比拟的机会。

## 1 引言

数字时代带来了数据的巨大爆炸。最新估计显示，Flickr 上有超过 30 亿张照片，YouTube 上有数量相近的视频片段，而 Google 图像搜索数据库中的图像数量还要更大。利用这些图像可以提出更精密、更稳健的模型与算法，从而为用户提供更好的索引、检索、组织这些数据的应用。但究竟如何利用与组织这些数据，仍是一个有待解决的问题。本文中，我们提出一个新的图像数据库 **ImageNet**——一个大规模图像本体。我们相信，大规模图像本体是开发先进的、大规模基于内容的图像搜索与图像理解算法的关键资源，也是为这类算法提供关键训练数据与基准数据的资源。

ImageNet 使用 WordNet [9] 的层级结构。WordNet 中每个有意义的概念——可能由多个词或短语描述——称为一个「同义词集」或 **synset**。WordNet 中约有 80,000 个名词 synset。在 ImageNet 中，我们的目标是为每个 synset 平均提供 500–1000 张图像。每个概念的图像经过质量控制并由人工标注（见 §3.2）。因此 ImageNet 将提供数千万张干净分类的图像。本文报告 ImageNet 的当前版本，由 12 个「子树」组成：哺乳动物、鸟类、鱼类、爬行类、两栖类、交通工具、家具、乐器、地质构造、工具、花卉、水果。这些子树包含 5247 个 synset 和 320 万张图像。图 1 展示了哺乳动物与交通工具两个子树中各一条分支的快照。数据库公开于 http://www.image-net.org。

本文其余部分安排如下：先说明 ImageNet 是一个大规模、准确、多样的图像数据库（第 2 节）；第 4 节给出利用当前 ImageNet（主要是哺乳动物与交通工具子树）的几个简单应用例子。我们的目标是表明 ImageNet 可作为物体识别、图像分类与物体定位等视觉识别应用的有用资源。此外，构建如此大规模、高质量的数据库已无法依赖传统数据采集方法；第 3 节描述我们如何利用 Amazon Mechanical Turk 构建 ImageNet。

## 2 ImageNet 的性质

ImageNet 建立在 WordNet 提供的层级结构之上。建成后，ImageNet 的目标是容纳约 5000 万张干净标注的全分辨率图像（每个 synset 500–1000 张）。撰写本文时，ImageNet 由 12 个子树组成，多数分析基于哺乳动物与交通工具子树。

**规模**。ImageNet 的目标是对图像世界提供最全面、最多样的覆盖。当前 12 个子树合计 320 万张干净标注图像，分布于 5247 个类别（图 2），每个 synset 平均收集超过 600 张图像。图 2 显示了当前 ImageNet 每个 synset 图像数的分布。据我们所知，无论按图像总数、每类图像数还是类别数衡量，这都已是视觉研究界可获得的最大干净图像数据集。²

² 据称 ESP 游戏 [25] 标注了极大量图像，但公开可得的只有 6 万张图像的子集。

**层级**。ImageNet 把不同类别的图像组织在一个密集填充的语义层级中。WordNet [9] 的主要资产在于其语义结构，即概念本体。与 WordNet 类似，ImageNet 中的图像 synset 也由若干类型的关系互联，其中「IS-A」（是一种）关系最全面、最有用。虽然任何带类别标签的数据集都可以通过 WordNet 映射到语义层级，但 ImageNet 的密度是其他数据集无法比拟的。例如，据我们所知，现有视觉数据集没有一个提供 147 个狗类别的图像。图 3 比较了 ImageNet 与 ESP 数据集 [25] 的「猫」和「牛」子树；可以看到 ImageNet 提供了密度更大、规模更大的树。

**准确率**。我们希望在 WordNet 层级的每个层次上都提供干净的数据集。图 4 展示了在随机抽取的 80 个 synset（分布于不同树深度）上的标注精确率，平均达到 **99.7%**。要在 ImageNet 树的所有深度上都达到高精确率具有挑战性，因为一个 synset 在层级中越低就越难分类，例如暹罗猫与缅甸猫的区分。

**多样性**。ImageNet 的构建目标是让图像中的物体具有可变的外观、位置、视角、姿态以及背景杂乱和遮挡。为处理量化图像多样性这一难题，我们计算每个 synset 的**平均图像**，并测量无损 JPG 文件大小——它反映图像中信息量的多少。我们的思路是：包含多样图像的 synset 会产生更模糊的平均图像（极端情形是一张灰色图像），而多样性小的 synset 会产生更有结构、更锐利的平均图像。因此我们预期，更多样的 synset 其平均图像的 JPG 文件更小。图 5 比较了 Caltech101 [8] 中四个随机抽取 synset 与 ImageNet 哺乳动物子树的图像多样性。³

³ 我们也与 Caltech256 [12] 做了比较，结果表明 ImageNet 的多样性与之相当——鉴于 Caltech256 是专门设计得更多样的，这一结果令人放心。

### 2.1 ImageNet 与相关数据集

我们把 ImageNet 与其他数据集比较，差异总结于表 1。⁴

⁴ 比较聚焦于通用物体数据集；专用数据集（如 FERET 人脸 [19]、Labeled Faces in the Wild [13]、Fink 与 Ullman 的哺乳动物基准 [11]）不在其列。

**小型图像数据集**。若干标注良好的小型数据集（Caltech101/256 [8, 12]、MSRC [22]、PASCAL [7] 等）曾是当今多数计算机视觉算法的训练与评估基准。随着视觉研究的推进，下一代算法需要更大、更具挑战性的数据集。当前 ImageNet 提供的类别数是这些数据集的 **20 倍**，图像总数是它们的 **100 倍**。

**TinyImage**。TinyImage [24] 是一个由 8000 万张 32×32 低分辨率图像组成的数据集，通过把 WordNet 中所有词作为查询发送到图像搜索引擎而从互联网收集。TinyImage 中每个 synset 平均含 1000 张图像，其中 10–25% 可能是干净图像。尽管 TinyImage 在某些应用中取得成功，但高噪声与低分辨率使其不太适合通用算法的开发、训练与评估。相比之下，ImageNet 包含高质量 synset（约 99% 精确率）和全分辨率图像（平均尺寸约 400×350）。

**ESP 数据集**。ESP 数据集通过在线游戏获得 [25]：两名玩家在限定时间内独立为同一图像提出标签，目标是尽可能多地匹配词语。通过这一游戏标注了数百万张图像，但其速玩性质也带来主要缺陷。Rosch 与 Lloyd [20] 证明，人倾向于在易于接近的语义层次——称为「**基本层次**」（basic level，如 bird）——标注视觉物体，而非更具体的「下属层次」（subordinate level，如 sparrow）或更概括的「超属层次」（super-ordinate level，如 vertebrate）。从 ESP 游戏收集的标签大量集中在语义层级的「基本层次」（见图 6 的彩条），而 ImageNet 的图像在语义层级上的分布要均衡得多。ESP 与 ImageNet 的另一个关键差别是**义项消歧**：当人类玩家输入 “bank” 时，无法判定它指「河岸」还是「金融机构」；在这样大的规模上，消歧成为一项非平凡任务，没有它 ESP 数据的准确性与有用性都会受影响。ImageNet 在构造上就没有这个问题（见 §3.2）。最后，ESP 数据集大部分不公开，只有 6 万张图像及其标签可获取 [1]。

**LabelMe 与 Lotus Hill 数据集**。LabelMe [21] 与 Lotus Hill [27] 分别提供 3 万和 5 万张带标注与分割的图像。⁵ 与 ImageNet 相比，这两个数据集为视觉界提供了互补资源：两者都只有约 200 个类别，但提供物体的轮廓与位置。ImageNet 当前形式不提供详细的物体轮廓（可能的扩展见 §5.1），但其类别数和每类图像数都远超这两个数据集。此外，这两个数据集中的图像多由数据集的用户或研究者上传提供，而 ImageNet 包含从整个互联网抓取的图像。Lotus Hill 数据集仅通过购买获得。

⁵ 所有统计来自 [21, 27]；除 5 万张图像外，Lotus Hill 数据集还包含 58.7 万视频帧。

**表 1. ImageNet 与其他现有数据集若干性质的比较**

| 性质 | ImageNet | TinyImage | LabelMe | ESP | Lotus Hill |
|---|---|---|---|---|---|
| 标签消歧（LabelDisam） | Y | Y | N | N | Y |
| 干净（Clean） | Y | N | Y | Y | Y |
| 密集层级（DenseHie） | Y | Y | N | N | N |
| 全分辨率（FullRes） | Y | N | Y | Y | Y |
| 公开可得（PublicAvail） | Y | Y | Y | N | N |
| 分割标注（Segmented） | N | N | Y | N | Y |

## 3 构建 ImageNet

ImageNet 是一个雄心勃勃的项目。迄今为止，我们已构建 12 个子树、含 320 万张图像；目标是在未来两年内完成约 5000 万张图像的构建。这里描述构建 ImageNet 的方法，并说明如何确保第 2 节所述的各项性质。

### 3.1 采集候选图像

构建 ImageNet 的第一阶段是为每个 synset 采集候选图像。互联网图像搜索结果的平均准确率约为 10% [24]；ImageNet 的目标是最终为每个 synset 提供 500–1000 张干净图像，因此我们要采集大量候选图像。经 synset 内部去重后，每个 synset 平均有超过 1 万张图像。

我们通过查询多个图像搜索引擎从互联网采集候选图像。对每个 synset，查询词是 WordNet 同义词集合。搜索引擎通常限制可检索的图像数（几百到一千的量级）。为尽可能多地获取图像，我们扩展查询集：若父 synset 中的词出现在目标 synset 的释义中，就把该词附加到查询词后。例如查询 “whippet” 时，根据 WordNet 释义「一种在英国培育的、灰狗型的小型细长犬」，我们还使用 “whippet dog” 和 “whippet greyhound”。

为进一步扩大并多样化候选池，我们把查询翻译成其他语言 [10]，包括汉语、西班牙语、荷兰语和意大利语；通过这些语言的 WordNet [3, 2, 4, 26] 获得准确翻译。

### 3.2 清洗候选图像

为收集高度准确的数据集，我们依靠人工验证上一步为给定 synset 采集的每张候选图像。这借助 **Amazon Mechanical Turk（AMT）** 实现——这是一个在线平台，可发布任务供用户完成并支付报酬。AMT 已被用于标注视觉数据 [23]；凭借全球用户群，它特别适合大规模标注。

在每项标注任务中，我们向用户展示一组候选图像及目标 synset 的定义（含维基百科链接），请用户验证每张图像是否含有该 synset 的物体。我们鼓励用户选择图像时不必考虑遮挡、物体数量和场景杂乱，以确保多样性。

虽然要求用户做准确判断，我们仍需建立质量控制系统来保证准确性。有两个问题要考虑：第一，人会犯错，并非所有用户都遵循指令；第二，用户之间并不总是一致，尤其是对于更微妙或更容易混淆的 synset（通常位于树的较深层）。图 7（左）展示了用户对「缅甸猫」判断不一致的例子。

解决办法是让多个用户独立标注同一图像；一张图像只有获得令人信服的多数票才被视为正例。但我们观察到，不同类别需要不同程度的用户共识。例如，「缅甸猫」图像可能需要 5 个用户才能达成良好共识，而「猫」图像所需人数要少得多。我们开发了一个简单算法，针对不同类别的图像动态确定所需的一致票数。对每个 synset，先随机抽取一个初始图像子集，每张图像至少请 10 个用户投票，由此得到一张**置信度表**，表示在给定用户投票下某图像是好图像的概率（图 7 右展示了「缅甸猫」和「猫」的例子）。然后对该 synset 中其余每张候选图像，持续进行 AMT 用户标注，直到达到预设的置信度阈值。值得注意的是，置信度表还给出了 synset「**语义难度**」的自然度量：对某些 synset，用户投票永远无法达成多数，说明该 synset 很难用图像来说明。⁶ 图 4 显示我们的算法成功过滤了候选图像，使每个 synset 中干净图像的比例很高。

⁶ 另一种解释是我们没有获得足够合适的候选图像。鉴于抓取方案之广泛，这种情况较少见。

## 4 ImageNet 的应用

本节展示 ImageNet 的三个应用。第一组实验突出干净、全分辨率图像的优势；第二个实验利用 ImageNet 的树结构；最后一个实验概述一种可能的扩展，并加深对数据本身的洞察。

### 4.1 非参数物体识别

给定一张含有未知物体的图像，我们希望通过在 ImageNet 中查询相似图像来识别其物体类别。Torralba 等 [24] 证明，给定大量图像，简单的最近邻方法即使在高噪声下也能取得合理表现。我们表明，借助干净的全分辨率图像集，物体识别可以更准确，尤其是能利用更多特征层信息。

我们运行了四组不同的物体识别实验。所有实验都在 Caltech256 与哺乳动物子树共有的 16 个类别上测试，⁷ 以 ROC 曲线衡量每个类别的分类表现。对每个类别，负例集由其他 15 个类别的所有图像构成。实验与结果详述如下（图 8）。

⁷ 类别为：bat, bear, camel, chimp, dog, elk, giraffe, goat, gorilla, greyhound, horse, killer-whale, porcupine, raccoon, skunk, zebra。与 ImageNet 重复的图像（每类约 20 张）已从测试集中移除。

1. **NN 投票 + 有噪声的 ImageNet**：先复现 [24] 的一个实验（本文称为「NN 投票」）。为模拟 TinyImage 数据集（即从搜索引擎采集、未经人工清洗的图像），我们使用每个 synset 的原始候选图像（§3.1）并降采样到 32×32。给定查询图像，按 SSD 像素距离从哺乳动物子树检索 100 张最近邻图像，然后通过在目标类别的树内聚合投票（最近邻数）进行分类。
2. **NN 投票 + 干净的 ImageNet**：在干净的 ImageNet 数据集上运行同样的 NN 投票实验。结果表明，更准确的数据能提升分类表现。
3. **NBNN**：我们还实现了 [5] 提出的朴素贝叶斯最近邻（Naive Bayesian Nearest Neighbor, NBNN）方法，以突出全分辨率图像的用处。NBNN 采用图像的词袋表示，本实验使用 SIFT [15] 描述子。给定带描述子 {dᵢ}（i = 1,…,M）的查询图像 Q，对每个物体类别 C 计算查询—类别距离 D_C = Σᵢ‖dᵢ − dᵢ^C‖²，其中 dᵢ^C 是 dᵢ 在类别 C 所有图像描述子中的最近邻。我们按 D_C 排序所有类别，并把分类分数定义为目标类别及其子类的最小秩次。结果表明 NBNN 表现明显更好，说明利用全分辨率图像可获得更精细的特征表示。
4. **NBNN-100**：最后运行同样的 NBNN 实验，但每类图像数限制为 100 张。结果印证了 [24] 的发现：扩大数据集能显著提升表现。值得注意的是，NBNN-100 优于能访问整个数据集的 NN 投票，再次说明使用全分辨率图像获得详细特征层信息的好处。

### 4.2 基于树的图像分类

与其他可用数据集相比，ImageNet 以密集填充的层级结构提供图像数据。可以应用多种算法来利用层级数据结构（如 [16, 17, 28, 18]）。本实验中，我们选择用一个简单的物体分类方法——称为「**tree-max 分类器**」——来说明 ImageNet 层级的用处。设想在树的每个 synset 节点上都有一个分类器，你要判定一张图像是否含有该 synset 的物体。思路是不仅考虑某个节点（如 “dog”）上的分类分数，还考虑其子 synset（如 “German shepherd”、“English terrier” 等）的分数；该子树中所有分类器响应的最大值成为查询图像的分类分数。

图 9 展示了我们在哺乳动物子树上的实验结果。注意我们的算法对为每个 synset 学习图像分类器所用的方法不可知（agnostic）；这里用的是 [6] 提出的基于 AdaBoost 的分类器。对每个 synset，随机抽取 90% 图像构成正训练图像集，其余 10% 作为测试图像。我们从每个 synset 随机抽取 10 张图像聚合为公共负图像集。为某个 synset 训练图像分类器时，使用该 synset 的正例集，以及排除来自该 synset 及其子、父 synset 图像后的公共负图像集。

我们用 AUC（ROC 曲线下面积）评估分类结果。图 9 显示层级不同层次 synset 的 AUC 结果，并与不利用 ImageNet 树结构的独立分类器比较。图中显示，在树的底部（如 star-nosed mole、minivan、polar bear）图像比在树的顶部（如 vehicles、mammal、artifact）更容易分类。这很可能是因为树中靠近叶节点的视觉一致性更强。在几乎所有层次上，tree-max 分类器的表现都一致高于独立分类器。这一结果表明，利用 ImageNet 层级的一个简单方法就已经能在不额外训练或学习模型的情况下，为图像分类任务带来实质改进。

### 4.3 自动物体定位

ImageNet 可以扩展为每张图像提供额外信息，其中一种信息是图像中物体的空间范围。由此想到两个应用领域：第一，训练稳健的物体检测算法时，常常需要处于不同姿态和视角下的定位物体；第二，在杂乱场景中拥有定位物体，使用户能把 ImageNet 用作物体定位算法的基准数据集。本节给出在 WordNet 层级不同深度的 22 个类别上的定位结果，这些结果也揭示了各类别图像的多样性。

我们使用 [14] 描述的非参数图模型，学习物体相对于全局背景类的视觉表示。该模型中，每张输入图像被表示为「词袋」，输出是图像每个图块属于给定类别主题 zᵢ 的概率（细节见 [14]）。为用包围盒标注图像，我们计算给定类别 c 时每个图像图块的似然：p(x|c) = Σᵢ p(x|zᵢ, c) p(zᵢ|c)。最后，在累积似然最高的区域周围放置一个包围盒。

我们在哺乳动物与交通工具子树的 22 个不同类别中为 100 张图像标注了包围盒。图 10 给出精确率与召回率。注意精确率偏低，这是由于物体高度可变，且小物体几乎没有任何显著区域。

图 11 展示了不同类别上抽取的包围盒样本；彩色区域为检测到的包围盒，原图以浅灰色显示。

为说明 ImageNet 在每个类别内部的多样性，图 12 展示了对检测到的包围盒（转成灰度并重缩放到 32×32）运行 k-means 聚类的结果。所有平均图像（包括整个簇的平均图像）都用约 40 张图像生成。虽然由于 ImageNet 的多样性，很难从所有包围盒的平均图像（中间所示）中辨认出物体，但单个簇的平均图像始终能发现某些视角或共同姿态。

## 5 讨论与未来工作

未来工作有两个目标。

### 5.1 完成 ImageNet

当前 ImageNet 约占 WordNet synset 的 10%。为加快构建进程，我们将继续探索更有效的方法来评估 AMT 用户标签，并优化准确验证每张图像所需的重复次数。ImageNet 建成时，我们的目标是：(i) 在约 50,000 个 synset 中拥有约 5000 万张干净、多样、全分辨率的图像；(ii) 通过公开且易于在线访问的方式把 ImageNet 交付给研究界——我们计划用云存储实现高效分发；(iii) 扩展 ImageNet，纳入更多信息，如 §4.3 所述的定位、分割、图像的跨 synset 引用，以及对困难 synset 的专家标注；(iv) 培育 ImageNet 社区，开发一个在线平台，让每个人都能为 ImageNet 资源做贡献并从中受益。

### 5.2 利用 ImageNet

我们希望 ImageNet 成为广泛视觉相关研究的中心资源。特别是对计算机视觉界，我们设想以下可能的应用。

**训练资源**。当今多数物体识别算法聚焦于少数常见物体，如行人、汽车和人脸，这主要因为这些类别的图像高度可得。图 6 表明，即使是当今最大的数据集，在不同类型物体的覆盖上也有强烈偏见。而 ImageNet 对几乎所有物体类别（包括稀有类别）都包含大量图像。一个有趣的研究方向是把常见物体的知识迁移到稀有物体模型的学习上。

**基准数据集**。当前计算机视觉的基准数据集（如 Caltech101/256 和 PASCAL）在推动物体识别与场景分类研究中发挥了关键作用。我们相信，ImageNet 的高质量、多样性与大规模将使其成为未来研究中一个新的、具有挑战性的基准数据集。

**为视觉建模引入新的语义关系**。由于 ImageNet 与 WordNet 的所有具体名词唯一相连，而这些名词的 synset 又彼此丰富互联，人们还可以利用不同的语义关系，例如学习部件模型。为走向完整的场景理解，考虑语义层级的不同深度也很有帮助。

**人类视觉研究**。ImageNet 的丰富结构和对图像世界的密集覆盖，可能有助于推进对人类视觉系统的理解。例如，一个概念能否用图像来说明，这个问题比人们最初预想的复杂得多。把认知层级与「视觉」层级对齐，也仍是一个未探索的领域。

## 致谢

作者感谢 Bangpeng Yao、Hao Su、Barry Chai 及匿名审稿人的有益评论。WD 受 Gordon Wu 奖学金资助；RS 受 ERP 与 Upton 奖学金资助；KL 受 NSF  grant CNS-0509447 及 Google、Intel、Microsoft、Yahoo! 的研究资助；LFF 受 Microsoft 与 Google 的研究资助。

## 参考文献

1. http://www.hunch.net/˜jl/.
2. The Chinese WordNet. http://bow.sinica.edu.tw.
3. The Spanish WordNet. http://www.lsi.upc.edu/˜nlp.
4. A. Artale, B. Magnini, and S. C. Wordnet for italian and its use for lexical discrimination. In *AI*IA97*, pages 16–19, 1997.
5. O. Boiman, E. Shechtman, and M. Irani. In defense of nearest-neighbor based image classification. In *CVPR08*, pages 1–8, 2008.
6. B. Collins, J. Deng, K. Li, and L. Fei-Fei. Towards scalable dataset construction: An active learning approach. In *ECCV08*, pages I: 86–98, 2008.
7. M. Everingham, L. Van Gool, C. K. I. Williams, J. Winn, and A. Zisserman. The PASCAL Visual Object Classes Challenge 2008 (VOC2008) Results. http://www.pascal-network.org/challenges/VOC/voc2008/workshop/.
8. L. Fei-Fei, R. Fergus, and P. Perona. One-shot learning of object categories. *PAMI*, 28(4):594–611, April 2006.
9. C. Fellbaum. *WordNet: An Electronic Lexical Database*. Bradford Books, 1998.
10. R. Fergus, L. Fei-Fei, P. Perona, and A. Zisserman. Learning object categories from google's image search. In *ICCV05*, pages II: 1816–1823, 2005.
11. M. Fink and S. Ullman. From aardvark to zorro: A benchmark for mammal image classification. *IJCV*, 77(1-3):143–156, May 2008.
12. G. Griffin, A. Holub, and P. Perona. Caltech-256 object category dataset. Technical Report 7694, Caltech, 2007.
13. G. Huang, M. Ramesh, T. Berg, and E. Learned Miller. Labeled faces in the wild: A database for studying face recognition in unconstrained environments. Technical Report 07-49, UMass, 2007.
14. L.-J. Li, G. Wang, and L. Fei-Fei. OPTIMOL: automatic Online Picture collecTion via Incremental MOdel Learning. In *CVPR07*, pages 1–8, 2007.
15. D. Lowe. Distinctive image features from scale-invariant keypoints. *IJCV*, 60(2):91–110, November 2004.
16. M. Marszalek and C. Schmid. Semantic hierarchies for visual object recognition. In *CVPR07*, pages 1–7, 2007.
17. M. Marszalek and C. Schmid. Constructing category hierarchies for visual recognition. In *ECCV08*, pages IV: 479–491, 2008.
18. D. Nister and H. Stewenius. Scalable recognition with a vocabulary tree. In *CVPR06*, pages II: 2161–2168, 2006.
19. P. Phillips, H. Wechsler, J. Huang, and P. Rauss. The feret database and evaluation procedure for face-recognition algorithms. *IVC*, 16(5):295–306, April 1998.
20. E. Rosch and B. Lloyd. Principles of categorization. In *Cognition and categorization*, pages 27–48, 1978.
21. B. Russell, A. Torralba, K. Murphy, and W. Freeman. Labelme: A database and web-based tool for image annotation. *IJCV*, 77(1-3):157–173, May 2008.
22. J. Shotton, J. Winn, C. Rother, and A. Criminisi. Textonboost: Joint appearance, shape and context modeling for multi-class object recognition and segmentation. In *ECCV06*, pages I: 1–15, 2006.
23. A. Sorokin and D. Forsyth. Utility data annotation with amazon mechanical turk. In *InterNet08*, pages 1–8, 2008.
24. A. Torralba, R. Fergus, and W. Freeman. 80 million tiny images: A large data set for nonparametric object and scene recognition. *PAMI*, 30(11):1958–1970, November 2008.
25. L. von Ahn and L. Dabbish. Labeling images with a computer game. In *CHI04*, pages 319–326, 2004.
26. P. Vossen, K. Hofmann, M. de Rijke, E. Tjong Kim Sang, and K. Deschacht. The Cornetto database: Architecture and user-scenarios. In *Proceedings DIR 2007*, pages 89–96, 2007.
27. B. Yao, X. Yang, and S. Zhu. Introduction to a large-scale general purpose ground truth database: Methodology, annotation tool and benchmarks. In *EMMCVPR07*, pages 169–183, 2007.
28. A. Zweig and D. Weinshall. Exploiting object hierarchy: Combining models from different category levels. In *ICCV07*, pages 1–8, 2007.

---

## 与三项实验的关联（译者按）

- **e1（◐ 支持）**：引言段 A 的计算机视觉史对照——VLM 的答案空间继承自这条 WordNet（增1）→ ImageNet 谱系；prompt 词表即答案空间的直接操纵点。论文可写：从「语言结构定义视觉范畴」出发，绕回「一个小小颜色词表仍能限制最强 VLM 的输出」。
- **e2（○ 背景）／e3（○ 背景）**：无直接关联。
- **引用边界**：本文数据规模（320 万图、5247 synset）是 2009 年当时状态，目标 5000 万图；引用时不要当作现版 ImageNet 规模。
