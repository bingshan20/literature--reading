# WordNet：一个英语词汇数据库

> **原文**：Miller, G. A. (1995). WordNet: A Lexical Database for English. *Communications of the ACM*, 38(11), 39–41.
> **译文说明**：学术中文翻译，全文译（原文 3 页 CACM 短文，含表 1 与 7 条参考文献）。术语首次出现处括注英文。本文是 WordNet 的原始文献——以同义词集（synset）组织英语词汇并用语义关系连接词集的层级词汇数据库。对论文的用途：ImageNet 借其 synset 层级构建视觉类别体系（增2），是「语言结构为概念提供分类骨架」的思想史源头，见 e1 引言段 A 与总讨论 §6.6 的「语言—思维」对话。
> **核验**：PDF 扉页级 PASS（2026-11-29，CACM 38(11):39–41，3 页）；收录于 `paper/11_Language_and_Thought_语言与思维/`。

---

由于有意义的句子由有意义的词构成，任何希望像人一样处理自然语言的系统都必须具备关于词及其意义的信息。这类信息传统上由词典提供，而机器可读词典如今已广泛可得。但词典词条是为人类读者的便利而演化的，不是为机器设计的。WordNet¹ 提供了传统词典学信息与现代计算之间更有效的结合。WordNet 是一个**在线词汇数据库**，设计用于在程序控制下使用。英语的名词、动词、形容词和副词被组织成**同义词集**（sets of synonyms），每个词集代表一个词汇化的概念；语义关系把这些同义词集连接起来 [4]。

¹ WordNet 是普林斯顿大学的注册商标，可通过匿名 ftp 从 clarity.princeton.edu 获取。

## 语言的定义

我们把一种语言的词汇定义为若干序对 (f, s) 的集合 W，其中形式 f 是有限字母表上的一个字符串，义项 s 是来自给定意义集合的一个元素。形式可以是音位串构成的言语，也可以是字符串构成的书写。在一种语言中带有义项的每个形式，称为该语言中的一个**词**（word）。词典就是词的字母顺序列表。具有多个义项的词是**多义词**（polysemous）；共享至少一个共同义项的两个词被称为**同义词**（synonymous）。

一个词的**用法**是它可被使用的语言语境的集合 C。语言的句法把 C 划分为若干句法范畴：出现在子集 N 中的词是名词，出现在子集 V 中的词是动词，等等。在每个句法语境范畴内部，还有进一步的语义语境子范畴——即某个特定形式 f 可用来表达某个特定义项 s 的语境集合。

语言的**形态**由词形之间的一组关系 M 来定义。例如，英语的形态被划分为屈折、派生和复合形态关系。最后，语言的**词汇语义**由词义之间的一组关系 S 来定义。一个词所进入的语义关系决定了该词的定义。

## 超过 166,000 个词形—义项对

在 WordNet 中，形式用 ASCII 字符串表示，义项用具有该义项的（一个或多个）同义词集合表示。WordNet 包含 118,000 多个不同词形和 90,000 多个不同义项，即 166,000 多个 (f, s) 对。WordNet 中约 17% 的词是多义词，约 40% 具有一个或多个同义词。

WordNet 尊重名词、动词、形容词和副词这几个句法范畴——即所谓的**开放类词**（open-class words，见表 1）。像 “back”、“right”、“well” 这样的词形，在某些语言语境中被解释为名词，在另一些语境中是动词，在再一些语境中是形容词或副词；每个义项分别录入 WordNet。英语的封闭类词——约 300 个介词、代词和限定词——被认为在任何句法分析系统中都起重要作用；WordNet 不对其进行语义阐释。

各句法范畴的屈折形态由 WordNet 数据库的接口处理。例如，若查询 “went” 的信息，系统会返回它关于动词 “go” 所知的一切。另一方面，派生形态和复合形态则直接录入数据库，并不显式承认其形态关系。例如，“interpret”、“interpreter”、“misinterpret”、“interpretation”、“reinterpretation”、“interpretive”、“interpretative” 和 “interpretive dancing” 在 WordNet 中都是各自独立的词。

词与词之间、词义与词义之间可以定义的语义关系，远比 WordNet 实际纳入的要多。WordNet [6] 所选的语义关系，是因为它们广泛适用于整个英语，而且为人所熟悉——用户不必受过语言学的高级训练就能理解。它们列于表 1。WordNet 包含以下语义关系：

- **同义关系**（Synonymy）是 WordNet 的基本关系，因为 WordNet 用同义词集（synsets）表示词义。同义（syn = 同，onyma = 名）是词形之间的对称关系。
- **反义关系**（Antonymy，opposing-name）也是词形之间的对称语义关系，在组织形容词和副词的词义时尤其重要。
- **上下位关系**：下位关系（Hyponymy，sub-name）及其逆关系上位关系（hypernymy，super-name）是同义词集之间的传递关系。由于一个词集通常只有一个上位词，这种语义关系把名词的意义组织成层级结构。
- **部分—整体关系**：部分关系（Meronymy，part-name）及其逆关系整体关系（holonymy，whole-name）是较复杂的语义关系。WordNet 区分组成部分（component parts）、实质部分（substantive parts）和成员部分（member parts）。
- **方式关系**（Troponymy，manner-name）对动词而言相当于下位关系对名词的作用，不过由此形成的层级要浅得多。
- 动词之间的**蕴含关系**（entailment）也被编码进 WordNet。

上述每一种语义关系都用词形之间或同义词集之间的指针来表示。超过 116,000 个指针表示 WordNet 词与词义之间的语义关系。

词汇语义的关系理论认为，任何词都可以用它所关联的其他词来定义。例如，复合名词 “sugar maple”（糖枫）的定义可以从其上位词开始：“A sugar maple is a maple that …（糖枫是一种枫树，它……）”，后面接一个基于部分关系或其他语义关系的定语从句，说明糖枫与其他枫树种类的区别。然而，WordNet 中编码的语义关系不足以支撑这类构造。按照标准词典学做法，大多数同义词集除了表示义项的同义词之外，还包含定义性释义（definitional glosses）。

WordNet 的 XWindows 界面允许用户输入一个词形，并从下拉菜单中选择相应的句法范畴。菜单提供对该词已编码进 WordNet 的语义关系的访问。例如，输入 “leaves”，会提供名词 “leaf” 的菜单和动词 “leave” 的菜单。名词菜单包含 “leaf” 的同义词、下位词、上位词、并列词（sisters）、部分词和整体词选项；“leaf” 没有可用的反义词。若请求该名词的同义词，窗口会显示三个同义词集及其直接上位词：

- Leaf, leafage, foliage——高等植物中光合作用的主要器官；plant organ——植物的功能性且结构性的单位。
- Leaf, folio——一张书写或印刷材料；sheet, piece of paper——用于书写或印刷的单张纸。
- Leaf——铰链连接或可拆卸的平坦部分，如桌子或门的一部分；section, segment——与其他部分共同构成一物体的若干部分之一。

从菜单中选择其他选项会得到其他的词汇信息显示。数据库也提供命令行界面。

**表 1. WordNet 中的语义关系**（N = 名词，Aj = 形容词，V = 动词，Av = 副词）

| 语义关系 | 句法范畴 | 例子 |
|---|---|---|
| 同义（相似） | N, V, Aj, Av | pipe, tube；rise, ascend；sad, unhappy；rapidly, speedily |
| 反义（相反） | Aj, Av, (N, V) | wet, dry；powerful, powerless；friendly, unfriendly；rapidly, slowly |
| 下位（从属） | N | sugar maple, maple；maple, tree；tree, plant |
| 部分 | N | brim, hat；gin, martini；ship, fleet |
| 方式 | V | march, walk；whisper, speak；drive, ride |
| 蕴含 | V | divorce, marry |

## 语境表征

多义性是许多接受自然语言输入的系统的主要障碍。例如，一个英语词形的两个不同义项，在另一种语言中可能译成完全不同的词。因此，机器翻译系统应当能确定作者心里想的是哪个义项。在信息检索中，意在检索多义词某一义项相关材料的查询，可能会检出与该词其他义项相关的不需要的材料。例如，在计算机辅助教学中，学生询问一个词的意义时，应当给出它在**该语境中**的意义，而不是让学习者从一长串备选义项中自己挑选。

WordNet 列出了必须从中选择的备选项。如果 WordNet 能纳入确定合适义项的手段，让程序评估词被使用的语境，它将有用得多。这一尚未满足的需求是进一步开发的目标。

在多义词的备选义项之间做出选择，就是区分该词形可用来表达该词义的不同语言语境集合。人们在这类区分上相当熟练 [1]。例如，听到 “He nailed the board across the window.”（他把木板钉在窗户上）的人，不会注意到 “board” 是多义词；只有 “board”（或 “nail”）的一个义项进入意识觉知。人如何做出这种区分，目前还不甚清楚。

义项识别算法必须区分不同的语言语境集合，这就引出「需要多少语境」的问题。语言语境的边界可以任意划定，但我们倾向于按句子来定义：两个词若出现在同一个句子中，就说它们共现于同一语境。按此定义，义项识别就是在不同的句子语境集合之间做区分。Miller 和 Charles [5] 提出，与每个义项相关联的**语境表征**（contextual representation）刻画了某词可用来表达该义项的句子语境。因此，经验问题就是确定语境表征应该是什么样的。

计算语言学家处理多义性的通常办法是限定话语领域。例如，名词 “flight” 在 WordNet 中有八个义项，但当话语领域限定为航空旅行时，八者中只有一个可能出现。因此，**话题语境**（讨论一个界定清晰的主题时所用的词汇）为语境表征提供了部分所需信息。然而，Leacock、Towell 和 Voorhees [3] 的结果表明，话题语境正确识别义项的比率只有约 80%。人似乎更多地利用**局部语境**——紧邻多义词前后的确切词序。如何最好地刻画与词义相关联的语境，仍是一个开放问题。

人们正在编制**语义索引**（semantic concordances），为义项识别的实证研究提供基础 [7]。语义索引是把文本语料库与词典结合起来的产物，使文本中每个实词都链接到词典中相应的义项。例如，Brown 语料库 [2] 中段落里的词被链接到它们在 WordNet 中的义项，为检验各种义项识别系统提供了试验床。不过，这一语义索引规模仍太小，不足以提供代表多义词不同义项的语境样本。用文本数据库补充 WordNet 仍是一个正在进行的项目。

## 致谢

本文的写作部分得到海军研究办公室、高级研究计划局（信息技术办公室）、语言数据联盟以及 James S. McDonnell 基金会的资助。

## 参考文献

1. Charles, W. G. The categorization of sentential contexts. *J. Psycholinguistic Res.* 17, 5 (Sept. 1988), 403–411.
2. Francis, W. N., and Kucera, H. *Frequency Analysis of English Usage: Lexicon and Grammar*. Houghton Mifflin, Boston, Mass., 1982.
3. Leacock, C., Towell, G., and Voorhees, E. M. Towards building contextual representations of word senses using statistical models. In *Proceedings of the Workshop on the Acquisition of Lexical Knowledge from Text* (Columbus, Ohio, June 21), ACL/SIGLEX, 1993, pp. 10–20.
4. Miller, G. A., Ed. WordNet: An on-line lexical database. *International Journal of Lexicography* 3, 4 (Winter 1990), 235–312.
5. Miller, G. A., and Charles, W. G. Contextual correlates of semantic similarity. *Language and Cognitive Processes* 6, 1 (Feb. 1991), 1–28.
6. Miller, G. A., and Fellbaum, C. Semantic networks of english. In B. Levin and S. Pinker (Eds.), *Lexical and Conceptual Semantics*. Blackwell, Cambridge and Oxford, England, 1992, pp. 197–229.
7. Miller, G. A., Leacock, C., Tengi, R., and Bunker, R. A semantic concordance. In *Proceedings of the ARPA Human Language Technology Workshop* (Princeton, NJ, March 21–23), 1993, pp. 303–308.

## 关于作者

GEORGE A. MILLER 是普林斯顿大学认知科学实验室 James S. McDonnell 杰出心理学荣誉教授。他著有 1991 年由 Scientific American Library 出版的 *The Science of Words*。一本介绍 WordNet 及其应用、由 MIT Press 计划于 1996 年出版的书当时即将面世。

作者现址：Cognitive Science Laboratory, Princeton University, Princeton, NJ 08544-1010；电子邮件：geo@clarity.princeton.edu

---

## 与三项实验的关联（译者按）

- **e1（◐ 支持）**：引言段 A 的思想史引子——ImageNet 借用 WordNet 的 synset 层级（增2），构成「以语言组织的概念关系为视觉提供分类骨架」的谱系；与论文 L2「词表限死答案空间」首尾呼应。本文原文只讲词汇数据库，不作任何语言决定论主张（与增3 Gleitman 的立场一致）。
- **e2（○ 背景）／e3（○ 背景）**：无直接关联。
- **引用边界**：WordNet 是工程资源文献，原文 1995 年发表时的词形/义项计数（118,000/90,000/166,000）是当时数据，引用时不要当作现版规模。
