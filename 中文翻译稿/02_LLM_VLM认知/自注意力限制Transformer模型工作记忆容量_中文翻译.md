# 自注意力限制基于Transformer模型的工作记忆容量

**作者**：Dongyu Gong（耶鲁大学）、Hantao Zhang（耶鲁大学）

**发表信息**：NeurIPS 2024 Workshop on Behavioral Machine Learning，arXiv:2409.10715v2 [cs.CL]，2024年11月16日

---

## 摘要

关于基于Transformer的大语言模型（LLM）的近期研究揭示了它们在工作记忆容量方面的显著局限，这与人类行为研究中发现的结论相似。具体而言，这些模型在N-back任务上的表现随着N的增加而显著下降。然而，对于这种现象为何会出现，我们仍然缺乏机制层面的可解释性。受行为科学中执行注意力理论的启发，我们假设基于Transformer的模型中的自注意力机制可能是其工作记忆容量限制的根源。为检验这一假设，我们训练了vanilla decoder-only transformers执行N-back任务，发现注意力分数在训练过程中逐渐聚合到N-back位置，表明模型通过学习一种关注当前位置与N-back位置之间关系的策略来掌握任务。关键地，我们发现注意力分数矩阵的总熵随N的增加而增加，这表明注意力分数的弥散可能是N-back任务中所观察到的容量限制的原因。本研究的发现由此为人类智能与人工智能中注意力的共同作用提供了洞见。此外，本研究揭示的自注意力机制的局限可为未来设计具有更强工作记忆容量与认知能力的更强大模型架构提供启示。

## 1 引言

在认知科学中，工作记忆被定义为人类暂时维持并操控任务相关信息以产生灵活行为的能力[1]。基于Transformer的大语言模型的近期进展激起了对其认知能力（包括工作记忆容量）进行评估的兴趣[9]。通过设计多种N-back任务变体（图1a）[11,10]并采用不同的指导策略，研究发现随着N的增加，大语言模型的表现持续变差（图1b），这让人联想到人类工作记忆的容量限制[2,15,17]。然而，由于大语言模型的黑箱特性，我们仍然缺乏机制层面的洞见来解释所观察到的容量限制为何会出现——尤其是考虑到N-back任务序列的长度（例如[9]中的24个字母）远在这些模型的上下文长度之内[16]。为回答这一问题，我们受到了人类工作记忆研究中的执行注意力理论[7,5,6]的启发。执行注意力理论提出，工作记忆需要执行注意力来在面对干扰时维持对信息的访问，提示正是注意力资源的稀缺性[12,14]（而非记忆存储本身）才应对工作记忆容量限制负责。在基于Transformer的大语言模型中，自注意力机制计算输入序列中每个元素相对于其他元素的重要性。尽管这种方法允许模型聚焦于相关信息，但随着N-back任务中的N增大，要在不同距离的位置之间维持焦点可能会变得越来越难。因此，我们假设自注意力可能是基于Transformer的模型中工作记忆容量限制的成因。

在当前研究中，我们训练因果Transformer执行N-back任务，并观察到随着N的增加，模型的预测准确率出现下降。我们进一步发现，位置 i 处的预测准确率与位置 i−N 处的注意力分数呈正相关。此外，模型的表现与注意力分数矩阵的总熵呈负相关。我们的发现表明，模型无法将其大部分注意力聚合到目标位置，导致了随着N的增加其预测准确率的下降。

*（图1：（a）：N-back任务示意图。被试（人类或大语言模型）被要求在当前字母与N步之前的字母相匹配时给出反应（人类：按键；大语言模型：输出"m"），在不匹配时抑制反应（人类：不动作；大语言模型：输出"-"）。N对给定任务序列是固定的，此处为便于说明将{1,2,3}-back放在同一示意图中。（b）：GPT-3.5和GPT-4在该任务上的表现，重制自[9]。误差棒代表±1标准误。）*

## 2 方法

**数据集**。我们采用Gong等[9]所述的同一程序生成由任务序列和正确答案构成的N-back任务数据集。每个任务序列包含24个字母，这些字母从行为文献中常用的字母表（"bcdfghjklnpqrstvwxyz"）中抽取；正确答案始终包含8个匹配和16个不匹配，模拟某些人类研究中的设置。对于N∈{1,2,3,4,5,6}，我们生成800个序列用于训练，200个序列用于测试；而我们的分析主要聚焦于N∈{1,2,3}以便与先前研究进行比较。

**模型**。我们使用vanilla Transformers以促进可解释性，正如先前旨在更受控任务设置中理解Transformer内计算的工作所做[4,13]。我们主要分析的是一个包含一个解码器层、仅有一个注意力头的因果Transformer（见附录中的图6），尽管我们也测试了几种解码器层数（L）和每层注意力头数（H）的架构变体作为比较（详见第3节）。解码器层包含掩码自注意力，以便序列中的每个位置只能关注当前和先前位置。我们选择省略原始Transformer模型中的多层前馈网络（FFN）和层归一化，以便在不受FFN和层归一化所引入的复杂内部变换干扰的情况下直接考察自注意力的作用。解码器层之后是一个解嵌入层，用于将解码器输出投影到每个位置的两个对数几率（logit，分别代表匹配和不匹配）。

**训练与评估**。我们对每个N训练50个独立模型。我们选择对每个模型训练10个epoch，因为经验上模型在大约10个epoch的训练后收敛（详见附录中图7）。在每个位置上对输出对数几率与正确答案计算交叉熵损失。

## 3 结果

*（图2：（a）：具有不同解码器层数和每层注意力头数的Transformer在N-back任务上的表现。（b）：对于1层1头的Transformer模型，任务表现随N的增加呈对数式下降。误差棒代表±1标准误。）*

**模型准确率随N的增加而下降**。对于L∈{1,2}和H∈{1,2,4}，我们训练模型执行N-back任务（图2a），发现对于1层1头模型，随着N的增加，模型表现出现显著下降（Kruskal-Wallis检验：H统计量=38.517，p<.001，ϵ²=0.248；事后Mann-Whitney U检验比较见表1）。为进一步确认这一模式，我们将任务扩展到N=6，并发现随着N的增加，测试准确率呈显著的对数式下降（图2b）。对于具有更大L或H的模型，大多数在所有N-back任务上都达到了95%以上的准确率。然而，它们仍表现出随N增加测试准确率的轻微下降，表明工作记忆容量限制确实存在于Transformer模型的本质之中。

**训练期间的注意力分数反映了学习的轨迹**。为考察自注意力机制如何影响模型表现，我们在每个训练epoch之后可视化注意力图（图3、8、10）。对每个位置，我们还绘制了注意力分数在训练epoch上的轨迹（图9、11、12），以更细粒度地观察模型如何学习执行该任务。从每行几乎均匀分布的注意力分数开始，注意力分数逐渐聚合到与N-back位置对应的一条线。对于序列中的每个位置，注意力分数在训练epoch过程中逐渐聚合到N-back位置，并且序列中较早位置的注意力分数收敛更快（图9、11、12）。这表明Transformer模型通过增强当前位置与N-back位置之间的注意力分数来学习掌握N-back任务。

*（图3：以3-back任务为例，展示1层1头Transformer模型在训练epoch过程中的注意力图。1-back和2-back任务的注意力图见附录。）*

**位置 i−N 处的注意力分数随位置 i 处测试准确率增加而增加**。为进一步考察注意力分数与测试准确率之间的关系，我们针对训练epoch绘制位置 i 处的准确率与位置 i−N 处的注意力分数（i∈J1,24K，N∈{1,2,3}）。位置 i 处的准确率定义为模型在位置 i 处做出正确预测的百分比。在训练epoch过程中，我们发现位置 i−N 处的注意力分数随位置 i 处的准确率增加而增加（图4a-c），这在较大的N（N≥2）下尤为明显。我们推断，为了在位置 i 处产生准确的预测，Transformer模型需要学会将大部分注意力放在 i−N 位置上，并减少对其他位置的注意力弥散。为更好地可视化跨位置的注意力分数弥散，我们使用图4a-c中相同的数据，但按每个点所属的位置分配颜色（图4d-f）。这揭示出一个明显的模式：在较后位置注意力分数更为弥散，提示有更多的前置位置时会引发更多干扰。

*（图4：（a）-（c）：1层1头Transformer模型在位置 i 处的测试准确率与位置 i−N 处的注意力分数之间的关系。不同颜色代表每个点所属的不同训练epoch。（d）-（f）：1层1头Transformer模型在位置 i 处的测试准确率与位置 i−N 处的注意力分数之间的关系，但此处不同颜色表示任务序列中的不同位置。）*

**注意力分数的总熵随N增加而增加**。基于以上结果，我们进一步考察注意力分数随N增加时的整体特征。为度量每个N的注意力分数的弥散程度，我们定义注意力分数矩阵A∈R²⁴ˣ²⁴的总熵Hₙ为：

$$H_N(A) = -\sum_{i=1}^{24}\sum_{j=1}^{i} A_{i,j}\log(A_{i,j})$$

其中

$$A_{i,j} = \text{Softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)_{i,j}$$

Hₙ之所以是良定义的，是因为得益于Softmax函数和因果掩码，{A_{i,1}, A_{i,2}, ..., A_{i,i}} 构成一个概率分布，且∑ⱼA_{i,j}=1。

*（图5：随着N增大，测试准确率下降的同时Hₙ增大。误差棒代表±1标准误。）*

对于1层1头模型，我们发现随着N的增加，Hₙ增大，导致测试准确率下降（图5）。我们推断，随着N的增加，模型学会关注N-back字母变得越来越难，且模型对哪个字母是重要的不那么有把握，导致熵更高、准确率更低。较大的N值需要更具结构化的注意力权重（更小熵）才能在N-back任务中泛化，这一事实与先前关于表征学习理论的研究[?]相一致。

## 4 讨论

当前研究为基于Transformer的大语言模型中所观察到的工作记忆容量限制的机制可解释性提供了重要洞见[9]。自注意力机制对模型在N-back任务中获得良好表现至关重要，但另一方面也限制了模型容量。这与人脑中的选择性注意力机制相类比——后者优先处理相关信息并过滤掉其余信息以确保有效的任务表现，但也通过施加神经与认知瓶颈而限制了我们的信息加工[3]。未来工作应探索关于为何容量限制可能在复杂智能系统中自然涌现的更形式化的数学证明[8,18]。

尽管人脑中选择性注意力在算法层面如何运作尚不清楚，但我们或许可以从大脑如何在所加工信息的"数量"与"精度"之间进行权衡中获得启发，并设计具有更强工作记忆容量的更好模型架构，从而反过来促成更强大的推理与问题求解能力[? ?]。

需注意，当前研究聚焦于Transformer模型的一个非常简化的版本，因此与Gong等[9]所评估的预训练大语言模型之间做直接比较并不直接。因此，未来研究考察模型架构的复杂度和模型中可学习参数的数量如何影响任务表现将十分重要。此外，改变训练数据量与训练期间使用的具体超参数，对于更细致地理解模型行为也至关重要。

---

## 参考文献

[1] Alan Baddeley. Working memory. *Science*, 255(5044):556–559, 1992.

[2] Nelson Cowan. The magical number 4 in short-term memory: A reconsideration of mental storage capacity. *Behavioral and Brain Sciences*, 24(1):87–114, 2001.

[3] Robert Desimone, John Duncan, et al. Neural mechanisms of selective visual attention. *Annual Review of Neuroscience*, 18(1):193–222, 1995.

[4] Nelson Elhage, Tristan Hume, Catherine Olsson, Nicholas Schiefer, Tom Henighan, Shauna Kravec, Zac Hatfield-Dodds, Robert Lasenby, Dawn Drain, Carol Chen, Roger Grosse, Sam McCandlish, Jared Kaplan, Dario Amodei, Martin Wattenberg, and Christopher Olah. Toy models of superposition, 2022.

[5] Randall W. Engle. Working memory capacity as executive attention. *Current Directions in Psychological Science*, 11(1):19–23, 2002.

[6] Randall W. Engle and Michael J. Kane. Executive attention, working memory capacity, and a two-factor theory of cognitive control. *Psychology of Learning and Motivation*, 44:145–199, 2003.

[7] Randall W. Engle, Michael J. Kane, and Stephen W. Tuholski. Individual Differences in Working Memory Capacity and What They Tell Us About Controlled Attention, General Fluid Intelligence, and Functions of the Prefrontal Cortex, pages 102–134. Cambridge University Press, 1999.

[8] Steven M Frankland, Taylor Webb, and Jonathan D Cohen. No coincidence, george: Capacity-limits as the curse of compositionality, 2021.

[9] Dongyu Gong, Xingchen Wan, and Dingmin Wang. Working memory capacity of chatgpt: An empirical study. In *Proceedings of the AAAI Conference on Artificial Intelligence*, volume 38, pages 10048–10056, 2024.

[10] Michael J. Kane and Randall W. Engle. The role of prefrontal cortex in working-memory capacity, executive attention, and general fluid intelligence: An individual-differences perspective. *Psychonomic Bulletin & Review*, 9(4):637–671, December 2002.

[11] Wayne K Kirchner. Age differences in short-term retention of rapidly changing information. *Journal of Experimental Psychology*, 55(4):352, 1958.

[12] Peter Lennie. The cost of cortical computation. *Current Biology*, 13(6):493–497, 2003.

[13] Yuxuan Li and James McClelland. Representations and computations in transformers that support generalization on structured tasks. *Transactions on Machine Learning Research*, 2023.

[14] Grace W Lindsay. Attention in psychology, neuroscience, and machine learning. *Frontiers in Computational Neuroscience*, 14:516985, 2020.

[15] Klaus Oberauer, Simon Farrell, Christopher Jarrold, and Stephan Lewandowsky. What limits working memory capacity? *Psychological Bulletin*, 142(7):758–799, July 2016.

[16] Saurav Pawar, SM Tonmoy, SM Zaman, Vinija Jain, Aman Chadha, and Amitava Das. The what, why, and how of context length extension techniques in large language models–a detailed survey. *arXiv preprint arXiv:2401.07872*, 2024.

[17] Oliver Wilhelm, Andrea Hildebrandt, and Klaus Oberauer. What is working memory capacity, and how can we measure it? *Frontiers in Psychology*, 4, 2013.

[18] Yudi Xie, Yu Duan, Aohua Cheng, Pengcen Jiang, Christopher J Cueva, and Guangyu Robert Yang. Natural constraints explain working memory capacity limitations in sensory-cognitive models. *bioRxiv*, pages 2023–03, 2023.

---

## 附录

*（图6：1层1头Transformer的架构。）*

架构组件：
- **输出**：'-m---m--m------m-m---mmm'（即模型对各位置的预测：匹配"m"或不匹配"-"）
- **解码器块**：含掩码自注意力（num_heads=1）
- **输入**：`'ggxlxxtppclpgjccvvtgdddd'`（示例序列）
- **词元化**：char: idx for idx, char in enumerate(alphabet)
- **输入嵌入**：input_dim=24, embed_dim=512
- **位置**：torch.arange(0, seq_len)
- **位置嵌入**：max_seq_len=24, embed_dim=512
- **加法**：输入嵌入 + 位置嵌入
- **掩码自注意力**：num_heads=1
- **解嵌入层**：argmax

*（图7：1层1头Transformer的训练损失在10个epoch后收敛。曲线显示1-back、2-back、3-back三个任务的训练损失均从0.6+降至0.25-0.45附近并稳定。）*

**表1**：1层1头模型的Mann-Whitney U事后检验结果。

| N-back 比较 | U | p | r |
|-------------|------|------------|--------|
| 1 vs 2 | 1825.0000 | 0.0002 | -0.4600 |
| 1 vs 3 | 2096.0000 | 0.0000 | -0.6768 |
| 2 vs 3 | 1665.0000 | 0.0128 | -0.3320 |

*（图8：在1-back任务上训练的1层1头Transformer在训练epoch过程中的注意力图。展示了从Epoch 1到Epoch 10注意力如何从接近均匀分布逐渐聚合到上一位置（i-1）。）*

*（图9：1-back任务在10个epoch上的注意力分数训练轨迹。展示了24个位置（Position 0至Position 23）各自的注意力分数在epoch 1至10过程中的演变，可见较早位置（Position 0-5）几乎立即收敛，序列中较后位置（Position 15-23）则需要更多epoch才能形成清晰的"关注上一位置"模式。）*

*（图10：在2-back任务上训练的1层1头Transformer在训练epoch过程中的注意力图。展示了从Epoch 1到Epoch 10注意力如何从均匀分布逐渐聚合到上数第二个位置（i-2）。）*

*（图11：2-back任务在10个epoch上的注意力分数训练轨迹。展示了24个位置各自在epoch 1至10上的演变，与1-back类似但更晚收敛，且较早位置也需更多epoch才能锁定i-2位置。）*

*（图12：3-back任务在10个epoch上的注意力分数训练轨迹。展示了24个位置各自在epoch 1至10上的演变，最困难的任务——注意力分数需更长时间才聚合到i-3位置，且部分较后位置即便在10个epoch后仍残留较大弥散，恰好对应模型在3-back上准确率较低的现象。）*

---

**全文完**