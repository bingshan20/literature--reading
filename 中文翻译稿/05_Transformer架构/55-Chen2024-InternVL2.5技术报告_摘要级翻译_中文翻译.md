# InternVL 2.5：以模型、数据与测试时扩展拓展开源多模态模型的性能边界（方法学部分 · 摘要级翻译）

> **原文**：Chen, Z., Wang, W., Cao, Y., Liu, Y., Gao, Z., Cui, E., et al. (2024/2025). *Expanding Performance Boundaries of Open-Source Multimodal Models with Model, Data, and Test-Time Scaling* (InternVL 2.5 技术报告). arXiv:2412.05271（v5，2025-09-26）.
> **机构**：上海人工智能实验室（Shanghai AI Lab）、商汤研究院、清华大学、南京大学、复旦大学、香港中文大学、上海交通大学 · 代码：github.com/OpenGVLab/InternVL
> **翻译范围**：摘要 + 第 2 章（模型架构）+ 第 3 章（训练策略）——学位论文方法部分引用 InternVL2.5-8B 架构细节所需的最小集合。第 4 章起的 benchmark 评测（约 40 页）**不在本译文范围内**（引用性能数字请直接引原报告表格）。
> **翻译体例**：与本库其他译稿一致；表 1/表 2 按原文转写；术语遵《术语总表.md》。

---

## 摘要

我们提出 **InternVL 2.5**——在 InternVL 2.0 基础上构建的先进多模态大语言模型（MLLM）系列：**保持核心模型架构不变**，在训练与测试策略、数据质量上引入重要增强。本工作深入考察了模型缩放（scaling）与性能的关系，系统探索了视觉编码器、语言模型、数据集规模与测试时配置四个维度上的性能趋势。在多学科推理、文档理解、多图/视频理解、真实世界理解、多模态幻觉检测、视觉定位、多语言与纯语言处理等广泛基准上的评测表明，InternVL 2.5 的表现可与 GPT-4o、Claude-3.5-Sonnet 等领先商业模型竞争。 notably，该模型是**首个在 MMMU 基准上突破 70% 的开源 MLLM**，通过思维链（CoT）推理取得 3.7 分的提升，展示了测试时缩放（test-time scaling）的强潜力。

## 1 引言（要点）

- 多模态大语言模型（MLLM）已成为人工智能的关键技术，但大规模 MLLM 的开发仍需巨额算力、精密架构与多类型数据的有效可缩放整合。
- 现有应对路径包括：增强模型架构、缩放视觉编码器与语言模型、引入更多样高质量的数据库、改进测试时缩放流程。
- 商业模型（GPT-4o、Claude-3.5-Sonnet）性能卓越但封闭性限制透明度——开源替代是本系列工作的动机；InternVL 2.5 是首个在 MMMU 验证集上超过 70% 的开源 MLLM。

## 2 模型架构

### 2.1 整体架构

InternVL 2.5 与前代 InternVL 1.5 / 2.0 保持同一架构，遵循广泛采用的 **「ViT–MLP–LLM」范式**：

- **视觉编码器**：增量预训练的 InternViT-6B 或 InternViT-300M；
- **连接器**：随机初始化的 **2 层 MLP 投射器（MLP projector）**；
- **语言模型**：不同规模与类型的预训练 LLM（InternLM2.5、Qwen2.5）。

**视觉 token 压缩**：为增强高分辨率处理的可缩放性，施加 **pixel unshuffle（像素反混洗）** 操作，将视觉 token 数降为原来的四分之一——即 **每个 448×448 图像 tile 由 1024 个视觉 token 表示为 256 个**。

**输入预处理**：沿用 InternVL 1.5 的**动态分辨率**策略，按输入图像的宽高比与分辨率切分为 448×448 的 tile；自 InternVL 2.0 起新增对**多图与视频数据**的支持（不同数据类型对应不同预处理配置，见 3.1）。

### 2.2 视觉编码器：InternViT

| 模型 | 训练分辨率 | 宽度 | 深度 | MLP | #头 | QK-Norm | 归一化 | 损失 | 参数 |
|---|---|---|---|---|---|---|---|---|---|
| InternViT-6B-224px | 固定 224 | 3200 | 48 | 12800 | 25 | ✓ | RMS | CLIP（对比） | 5.9B |
| InternViT-6B-448px-V2.5 | 动态 448 | 3200 | 45 | 12800 | 25 | ✓ | RMS | NTP | 5.5B |
| InternViT-300M-448px-Distill | 固定 448 | 1024 | 24 | 4096 | 16 | ✗ | LN | 余弦蒸馏 | 0.3B |
| **InternViT-300M-448px-V2.5** | **动态 448** | **1024** | **24** | **4096** | **16** | **✗** | **LN** | **NTP** | **0.3B** |

**表 1（节选）**：InternViT 训练演进。「NTP」= 下一 token 预测损失。加粗行为 InternVL2.5-8B 实际使用的视觉编码器版本。

- **InternViT-6B 线**：初版为 CLIP 对比损失训练；后采用**增量预训练**策略——经 MLP 投射器连接 LLM，短暂 MLP warmup 后以 NTP 损失联合训练以增强视觉特征提取。V1.2 起移除最三层（该三层偏 CLIP 目标、重全局对齐轻局部信息），深度 48→45。
- **InternViT-300M 线**（InternVL2.5-8B 所用）：以 InternViT-6B-448px-V1.5 为教师做**余弦蒸馏**得到 0.3B 学生模型（初始化自 CLIP-ViT-Large-336px）；蒸馏后再连接 LLM 以动态高分辨率 + NTP 损失训练，抽出视觉编码器发布为 InternViT-300M-448px；**V2.5** 为本报告在更多样数据混合上继续增量预训练的增强版。
- 与 6B 版不同，300M 版使用标准 LayerNorm、无 QK-Norm。

### 2.3 语言模型

| 模型 | 参数 | 视觉编码器 | 语言模型 | OpenCompass |
|---|---|---|---|---|
| InternVL2-8B | 8.1B | InternViT-300M-448px | internlm2_5-7b-chat | 64.1 |
| **InternVL2.5-8B** | **8.1B** | **InternViT-300M-448px-V2.5** | **internlm2_5-7b-chat** | **68.1** |
| InternVL2.5-4B | 3.7B | InternViT-300M-448px-V2.5 | Qwen2.5-3B-Instruct | 65.1 |

**表 2（节选）**：InternVL 系列模型构成。InternVL 2.5 系列同时升级了视觉编码器与语言模型；OpenCompass 分数 2.5 系列为本地测试所得。

早期版本（InternVL 1.5 / 2.0）基于 InternLM2、Qwen2、Phi-3、Yi、Llama 3 等；**InternVL 2.5 系列全面升级语言骨干至 InternLM2.5 与 Qwen2.5**。

## 3 训练策略

### 3.1 多模态数据的动态高分辨率

动态高分辨率处理流程（自 InternVL 2.0 起扩展支持多图与视频）：

1. **最近宽高比匹配**：给定尺寸 W×H 的输入图像 I，宽高比 r = W/H；在预定义集合
   R = { i/j | 1 ≤ i, j ≤ n, i×j ∈ [n_min, n_max] }　(1)
   中选择与 r 差异最小的目标宽高比：
   r_best = arg min_{r_target∈R} |r − r_target|　(2)
   其中 tile 数 n_tiles 受 [n_min, n_max] 约束。多个宽高比差异相同时（如 1:2 与 2:4），**优先选面积不超过原图两倍者**，以避免低分辨率图像被过度放大。
2. **图像缩放与切分**：按最优宽高比将图像缩放至 W_new = S×i_best、H_new = S×j_best（S = 448），再切分为 S×S 的 tile，n_tiles = i_best × j_best。
3. **缩略图生成**：当 n_tiles > 1 时，将原图缩为 S×S 的**缩略图（thumbnail）**追加到 tile 列表末尾，与局部化 tile 并存提供全局视角；n_tiles = 1 时自然跳过。

**不同数据类型的格式**（图 3）：

- **单图**：n_max 全部分配给该图（最高分辨率处理）；视觉 token 以 `<img>`/`</img>` 包裹，无辅助标签。
- **多图**：n_max 在样本内所有图像间按比例分配：n_max,i = max(1, ⌊n_max / N_image⌋)　(4)；每张图以 Image-1、Image-2 等辅助标签标识。
- **视频**：简化为 n_max = 1，每帧固定 448×448、不切分——因训练时单视频通常抽 32 或 64 帧，即使无高分辨率输入也达 8,192 / 16,384 个视觉 token；每帧以 Frame-1 等标签标识。

### 3.2 单模型训练流水线（渐进式对齐）

InternVL 2.5 单模型训练分**三个阶段**（外加一个可选阶段），逐阶段整合视觉与语言模态，在性能优化与训练效率之间取得平衡：

- **Stage 1：MLP warmup（投射器热身）**——冻结其余模块，仅训练随机初始化的 MLP 投射器，以 NTP 损失对齐视觉与语言表征空间；
- **Stage 1.5（可选）：ViT 增量学习**——以 NTP 损失继续增量训练视觉编码器，增强视觉特征提取；
- **Stage 2：全模型指令微调**——全模型（投射器 + LLM ± ViT）在微调数据混合上做指令调优。

**渐进式缩放策略**：早期阶段用较小 LLM 训练好的 ViT 模块可**直接接入更大 LLM**，以可负担的资源开销实现可缩放的模型对齐。〔InternVL2.5-8B 的具体三阶段数据配置见原文表 3。〕

## 与本学位论文三项实验的关联

- **e1（Stroop-like）· 跨家族对照的架构依据**：InternVL2.5-8B = InternViT-300M-448px-V2.5 + internlm2_5-7b-chat + 2 层 MLP 投射器——视觉编码器与语言模型**均独立于 Qwen 家族**（对照 Qwen3-VL 的自研视觉塔 + Qwen3 LLM）。若两者在 e1 呈相似的双通路竞争模式，可论证认知控制模式是 VLM 训练的家族普遍结果而非 Qwen 特有。
- **视觉 token 口径差异（实验分析必读）**：InternVL 每个 448×448 tile 经 pixel unshuffle 产生 **256 个视觉 token**，且含缩略图 tile；与 Qwen3-VL 的 V=196 标定口径不同。跨模型比较注意力/hooks 指标时，**视觉 token 数与缩略图 tile 必须先行对齐或作协变量**，否则 kv_len 与视觉 token 数在两家族间不可比。
- **e2/e3 · kv_len 计量**：动态高分辨率使同一模型不同刺激的 tile 数随宽高比变化（n_tiles = i×j∈[n_min,n_max]）——跨模型 RT/TTFT 比较的 kv_len 控制在 InternVL 上需额外记录实际 tile 数与缩略图有无（本报告式 (1)–(4) 给出精确计算式）。
- **训练配方引用点**：方法部分说明「InternVL2.5-8B 未针对认知控制任务做任何定制训练」（三阶段均为通用多模态对齐/指令微调，Stage 2 数据不含 Stroop 类材料）——支撑「认知控制表现为涌现性质而非任务特定训练产物」的论证。

## 术语速查

| 英文 | 中文 |
|---|---|
| pixel unshuffle | 像素反混洗 |
| MLP projector | MLP 投射器 |
| dynamic high resolution | 动态高分辨率 |
| tile / thumbnail | 分块 / 缩略图 |
| next token prediction (NTP) loss | 下一 token 预测损失 |
| progressive alignment | 渐进式对齐 |
| incremental pre-training | 增量预训练 |
| cosine distillation loss | 余弦蒸馏损失 |
| QK-Norm / RMSNorm / LayerNorm | QK 归一化 / RMS 归一化 / 层归一化 |
| test-time scaling | 测试时缩放 |
