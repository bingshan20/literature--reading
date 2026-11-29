# Cursor 分步执行指令包：推理运行（批 3）

> **用途**：把《推理脚本规范.md》§十二 的单条大指令拆成 **9 步（R0–R8）**，每步一条可直接粘贴给 Cursor 的指令 + 一个**验收门禁**（运行命令 + 通过标准）。通过当前门禁前不要进入下一步。
> **总原则**（与批 1 / 批 2 相同）：
> 1. 每步指令开头都告诉 Cursor"只实现本步内容，不要创建/修改本步之外的文件"——防止它一口气把后面几步也写了；
> 2. 每步都给一个可运行的验收命令，你亲手跑，看输出，不依赖 Cursor 自述"已完成"；
> 3. 每步结束时让 Cursor 汇报"创建了哪些文件、每个文件的公开接口"，下一步指令把**附录 A 的接口上下文**粘回去——即使跨会话也不丢上下文；
> 4. 后续步骤发现问题只允许**最小修复**，禁止顺手重构已验收的模块（含批 1 / 批 2 已验收的 `stim_gen/` 全部模块与 `triallists/*.csv`、`stimuli/` 全部资产）。
>
> **本阶段红线**（写进每步指令）：不渲染任何图片、不重新生成任何 CSV、不修改 `stim_gen/` 与 `stimuli/` 与 `triallists/` 下任何文件；只写 `run/` 目录；模型推理只在验收门禁明确要求时执行（默认 `--limit` 冒烟，全量生产由你手动启动）。

## 本地 / 服务器分工（本批核心执行约束）

**本地电脑不下载任何模型权重、不跑任何 GPU 步骤**——5 个模型共 ~60GB（32B-INT4 约 19GB），本地支撑不起，全部推理在服务器上执行。分工如下：

| 环节 | 执行位置 |
|---|---|
| R0–R2（yaml 骨架、计时器、消息组装、纯单测） | **本地**，无 GPU |
| R1 tokenizer 下载（仅几 MB） | 本地（HF 镜像）或服务器均可 |
| 模型权重下载（~60GB） | **仅服务器**，本地禁止下载 |
| R3–R7 全部【GPU】验收门禁 | **服务器** |
| 全量生产运行（5 模型 × 主分析 + 3 种子 + 剖析） | **服务器** |

**服务器环境就绪（在跑任何 GPU 门禁之前完成）：**
1. 同步代码：`git push` / `rsync` 把仓库（至少 `run/`、`stim_gen/`、`stimuli/`、`triallists/`）同步到服务器，服务器上的仓库根路径记为 `<仓库根>`；
2. 服务器装依赖：`torch`（对应 CUDA 版本）、**`transformers==4.49.x`（⚠️ Qwen2.5-VL 在 4.50+ 有已知推理 bug「Image features and image tokens do not match」，不得装新版；版本号写进 run/CHANGES.md）**、`accelerate`、`pillow`、`pyyaml`、**`sentencepiece==0.2.1`（⚠️ ≥0.2.2 对 InternVL 的 InternLM2 tokenizer.model 报 `piece must not include null character`，InternVL2.5 走 trust_remote_code 与 4.49 兼容，无需单独 venv）**；
3. 权重下载在服务器进行：`export HF_ENDPOINT=https://hf-mirror.com`，**先只下 qwen3b（~7GB）走完 R3–R7 冒烟**，通过后再补其余 4 个模型；
4. 门禁中的 python 校验段（JSONL 契约断言等）无 GPU 依赖——既可在服务器直接跑，也可把 `run/results/*.jsonl` rsync 回本地再校验。

**跨机迭代纪律**：R3 之后每步都可能在"本地改代码 → rsync 到服务器 → 服务器跑门禁 → 拉回结果"之间循环。每次向 Cursor 提交修复前，先确认改动只涉及 `run/`（本地可改）；若门禁暴露的是代码问题，改完重新同步整个 `run/` 目录再跑，避免本地/服务器版本漂移。建议在两端各跑一次 `git rev-parse HEAD` 或比对 `run/CHANGES.md` 确认版本一致。

---

## 拆分总览

| 步 | 产出 | 验收门禁 | 对应规范章节 |
|---|---|---|---|
| R0 | `run/` 骨架 + `prompts.yaml` + `models.yaml` | yaml 解析冒烟 + 键名与 CSV prompt_id 全覆盖比对（无 GPU） | §四 §3.2 §3.1 |
| R1 | `inference/timing.py` + 词表 token 化自检 | tokenizer 纯文本自检全 PASS（无模型本体，需联网下载 tokenizer） | §7.1 §4.1 |
| R2 | `inference/messages.py` | 纯单测（无 GPU）：三实验消息结构断言 + 视觉 token 区间记录接口 | §五 §3.3 |
| R3 | `inference/runner.py`（e1）+ 合成预热 | 【GPU】qwen3b `--limit 30` 冒烟：JSONL 契约 + R3/R4 项过 | §七 §二.3 §九 |
| R4 | `inference/calibration.py` | 【GPU】qwen3b 校准冒烟：cal_results 落盘 + 准入判定逻辑 | §六 §4.2 |
| R5 | runner 扩展 e2/e3 分支 | 【GPU】e2/e3 各 2 序列冒烟：retained/cleared/CSI、静默图流、probe 轮 | §五.2 §五.3 |
| R6 | `inference/capture.py` | 【GPU】注意力捕获 + R4b 自检断言（视觉 token 数 == manifest） | §八.2 |
| R7 | `inference/profiler_run.py` + 种子批次 | 【GPU】剖析冒烟（2 序列）+ 算子分类表 + 剖析隔离 R7 项 | §八.3 §3.4 |
| R8 | `inference/qc_runtime.py` + `build_run.py` | 【GPU】全 QC R1–R8 跑通 + 一键编排 dry-run | §十 §二 |

> 执行位置：R0–R2 在**本地**完成（无 GPU）；R3–R7 的【GPU】门禁在**服务器**上执行（权重仅下载到服务器）；R8 的 dry-run/qc 本地或服务器均可。详见开头"本地 / 服务器分工"。

> 为什么 tokenizer 自检放 R1 而不是最后：批 2 把它放最后是因为纯文本、独立；批 3 的词表 token 化是**启动闸门**（`run_single_forward` 的 `answer_token_ids` 依赖它），必须先于 runner 存在。
> 为什么 e2/e3 在校准之后：校准先行是规范 §六 的准入纪律，代码上先立闸门再扩分支，避免"先跑后校"的返工。

---

## R0 · 骨架与两个 yaml（prompts.yaml / models.yaml）

**给 Cursor 的指令：**

```
请只做 run/ 目录骨架与两个配置文件，不写任何推理逻辑。前置上下文（上游 CSV/manifest
契约）见文末附录 A。

依据《推理脚本规范.md》§3.1（目录）、§四（prompts.yaml 全文）、§3.2（模型注册表）：
1. 创建目录骨架 run/inference/、run/results/qc/（.gitkeep 占位）。
2. 创建 run/prompts.yaml：文本严格照抄规范 §四 的 yaml 块（sys_p1_color / sys_p1_read /
   sys_p2_pos / sys_p1_color_alt1 / sys_p2_pos_alt1 / sys_e2 / e3_n_instruction /
   e3_probe_question / cal_color_naming / cal_shape_naming，共 10 键，一个字不改）。
3. 创建 run/models.yaml：5 个模型条目（qwen3b / qwen7b / qwen7b_int4 / qwen32b_int4 /
   internvl8b），每条含 hf_id、family（qwen|internvl）、dtype、精度、min_pixels/max_pixels
   （e1/e2: 448×448、e3: 224×224；internvl8b 此二键填 null——无该机制，分辨率由
   适配层 dynamic_preprocess(max_num=1) 锁定）、
   max_new_tokens: 1、visual_tokens_per_image（Qwen 系填 256/64，internvl8b 填
   null——待 R1/R3 实测后回填，预期同为 256/64）、备注。
   ⚠️ hf_id 按规范 §3.2 修正版：两个 INT4 条目是独立量化仓库——
   qwen7b_int4 = Qwen/Qwen2.5-VL-7B-Instruct-GPTQ-Int4（dtype: float16）、
   qwen32b_int4 = Qwen/Qwen2.5-VL-32B-Instruct-AWQ（dtype: float16），
   不得与 BF16 条目写同一 hf_id；Qwen BF16 与 internvl8b 均 dtype: bfloat16。
   internvl8b = OpenGVLab/InternVL2_5-8B（family: internvl——原 deepseek7b 因
   tokenizer 无法编码中文已被替换，见规范 §3.2 替换记录）。
   另含全局段：temperature 主分析 0、稳健性 seeds [1,2,3]、
   预热 warmup_calls: 20、剖析子样本率 profiler_subsample: 0.5。
4. 写 run/inference/__init__.py（空）与 run/inference/load_config.py：提供
   load_prompts() / load_models() 两个纯函数（yaml.safe_load + 键存在性校验，
   缺键抛异常），并支持 python -m run.inference.load_config 冒烟打印。
完成后汇报：创建的文件、load_config 的公开接口。禁止事项：不得创建 runner/messages/
timing/capture 等模块；不得改动 stim_gen/、stimuli/、triallists/ 任何文件。
```

**验收门禁（你手动执行，无 GPU）：**
```bash
cd <仓库根>
python -m run.inference.load_config            # 打印 10 个 prompt 键 + 5 个模型条目
python - <<'EOF'
import yaml, csv
prompts = yaml.safe_load(open('run/prompts.yaml', encoding='utf-8'))
need = {'sys_p1_color','sys_p1_read','sys_p2_pos','sys_p1_color_alt1','sys_p2_pos_alt1',
        'sys_e2','e3_n_instruction','e3_probe_question','cal_color_naming','cal_shape_naming'}
assert need <= set(prompts), need - set(prompts)
# 键名与 CSV prompt_id 契约（e1 只有这 3 个值）
used = {r['prompt_id'] for r in csv.DictReader(open('triallists/e1_trials.csv', encoding='utf-8'))}
assert used == {'sys_p1_color','sys_p1_read','sys_p2_pos'}, used
assert used <= set(prompts)
# e2/e3 无 prompt_id 列（系统提示恒定 sys_e2 / sys_e3）
h2 = open('triallists/e2_trials.csv').readline().strip().split(',')
h3 = open('triallists/e3_trials.csv').readline().strip().split(',')
assert 'prompt_id' not in h2 and 'prompt_id' not in h3
models = yaml.safe_load(open('run/models.yaml', encoding='utf-8'))
assert set(models['models']) == {'qwen3b','qwen7b','qwen7b_int4','qwen32b_int4','internvl8b'}
print('R0 OK')
EOF
```
✅ 通过标准：断言全过；`sys_e2`、`sys_e3` 文本与规范 §四 逐字一致（肉眼抽查 2 条）。
**注意**：`sys_e3` 键在 §四 yaml 中名为 `sys_e3`（e3 的系统提示）——若你的 prompts.yaml 用了此名，保持即可；R2 起统一从该键取。

---

## R1 · 计时器与词表 token 化自检（timing.py + vocab_check）

**给 Cursor 的指令：**

```
请只实现 run/inference/timing.py 与 run/inference/vocab_check.py，依据
《推理脚本规范.md》§7.1（手动推理循环——注意规范已裁决的两点：子集索引→token id
映射；行为指标一律取 prefill 末位 logits，decode 仅用于计时与注意力归因）、§4.1（受限
词表与 token 化核验）。

1. timing.py：
   - run_single_forward(model, processor, messages, answer_token_ids) 按 §7.1 裁决版
     实现：t0/t1/t2 三个 torch.cuda.synchronize() 边界；answer_logits 取
     out.logits[:, -1, :]；subset_idx→answer_token_ids[subset_idx] 映射后再 decode
     一步；返回 dict 含 prefill_ms / decode_ms / ttft_ms / prep_ms / answer_logits /
     prefill_out / decode_out。
   - 提供 warmup(model, processor, messages_list)：对给定消息列表逐条调
     run_single_forward 并丢弃结果（合成预热用，R3 接入）。
   - 计时若 CUDA 不可用则退化为 time.perf_counter（便于无 GPU 单测）。
2. vocab_check.py：对 models.yaml 每个模型加载其 AutoTokenizer（纯文本，无需模型本体；
   Qwen 用 Qwen/Qwen2.5-VL-7B-Instruct 的 tokenizer，internvl8b 用
   OpenGVLab/InternVL2_5-8B 的 tokenizer——InternLM2 分词器，
   ⚠️ 需 sentencepiece==0.2.1，≥0.2.2 会报 piece must not include null character），
   核验规范 §4.1 词表：{红,蓝,绿,黄}、{上,下,左,右}、{相同,不同}、{圆,方,三角,星}、
   数字 0–9。每词 tokenizer.encode(w, add_special_tokens=False) 长度 == 1；
   多 token 词打印 WARN 并给规范 §4.1 规定的替代单字建议，
   不静默通过。同时实测 internvl8b 的单图视觉 token 数：跳过（需 processor+图片，
   推迟到 R3 冒烟时回填 models.yaml），此处仅校验 tokenizer。
   入口 python -m run.inference.vocab_check [--models qwen7b] 打印逐词结果表。
完成后汇报两个文件的公开接口。禁止：调用任何 VL 模型本体 / GPU 前向。
```

**验收门禁（需联网下 tokenizer，无 GPU，本地或服务器均可）：**
```bash
export HF_ENDPOINT=https://hf-mirror.com
python -m run.inference.vocab_check; echo "exit=$?"
```
✅ 通过标准：`exit=0`；输出表中全部词表词（含 internvl8b 列）全部单 token。**2026-09-06 本地实测已全绿**（internvl8b 需先 `pip install sentencepiece==0.2.1`）；若 internvl 报 null character 错误，先查 sentencepiece 版本再查 HF_ENDPOINT。

---

## R2 · 消息组装（messages.py，纯单测）

**给 Cursor 的指令：**

```
请只实现 run/inference/messages.py，依据《推理脚本规范.md》§五 全部（e1 §5.1、
e2 §5.2 含 CSI 裁决、e3 §5.3 静默图流裁决）、§3.3（视觉 token 区间记录）。
上游 CSV 列契约见附录 A。读 CSV 一律用 csv.DictReader（行尾是 CRLF，勿手工 split）。

公开接口（供 runner / calibration / qc_runtime 复用）：
- build_e1_message(row, prompts) -> list[dict]：system=prompts[row['prompt_id']]，
  user=纯图（content 含 image 路径占位），无任何文字附加。
- build_e2_sequence(rows_of_seq, prompts, csi_mode) -> list[list[dict]]：
  输入同一 seq_id + condition 的全部行（按 round 排序），返回"逐轮消息列表的列表"：
  - retained/none：每轮 = user[cue+图 同一条消息] → assistant[占位]（占位在推理时
    被真实回答替换；暖场轮同样组装，标记 warmup）；
  - cleared：每轮仅 [system, user(cue+图)] 独立调用，无历史；
  - retained + csi_level ∈ {mid, long}：每轮 3 条 user 消息 = cue（无图）、
    填充文本（filler_texts 列完整字符串，⚠️ 一条消息，不拆分）、图（最后一条）；
    csi_level=none 用 cue+图同轮结构。
- build_e3_sequence(rows_of_seq, prompts) -> list[dict]（单个对话的消息列表）：
  system=sys_e3 → user[本次任务的 N 值为 {n}。]（首条纯文本，从序列行推出 N）→
  逐位置 user[纯图]；role ∈ {ref, filler} 的图静默追加；judgment 位与 probe 位
  返回"触发点"标记（供 runner 在该位置 generate）；
  probe 轮 user = e3_probe_question 文本 + 随机 filler 图（同一条消息，图取 CSV 行）。
- 每条图消息组装后记录 message_index 与 image_seq_no（视觉 token 区间定位用），
  返回结构中含 spans 元数据：[(message_idx, image_seq_no), ...]。
- 每个函数都要纯函数（不碰全局状态、不读盘之外无副作用）。
写 run/tests/test_messages.py（stdlib unittest，无 torch 依赖——图片用假路径占位，
processor 不参与）：断言 (1) e1 首行为 system、次行 user 仅图；(2) e2 cleared 每轮
消息数 == 2（retained 为逐轮追加、暖场轮在首位）；(3) CSI mid 的轮 = 3 条 user
（cue/填充/图），填充文本与 CSV filler_texts 全等；(4) e3 序列首条 user 是 N 指令、
assistant 轮只出现在 judgment/probe 之后、末条为 probe 轮（问题文本在前图在后）；
(5) spans 数 == 图消息数。用 triallists/ 的真实 CSV 各抽 2 条序列做测试数据。
完成后汇报公开接口。禁止：实现推理调用（那是 R3）。
```

**验收门禁（你手动执行，无 GPU）：**
```bash
python -m unittest discover -s run/tests -v 2>&1 | tail -5
```
✅ 通过标准：全部测试 PASS；打印 e3_load_N2_001 组装后的消息角色序列，肉眼核对：位 1-2 图、位 3 触发、…、位 13 probe。

---

## R3 · 推理主干（runner.py，e1 冒烟）

**给 Cursor 的指令：**

```
请只实现 run/inference/model_factory.py（模型加载适配层）与
run/inference/runner.py 的 e1 路径与主循环骨架，依据《推理脚本规范.md》
§3.5（适配层——5 模型三套加载路径）、§七（推理循环）、§二.3（合成预热——校准刺激
构造，输出丢弃，禁止丢 CSV 行）、§九（JSONL 契约）、§八.1（行为指标，取 prefill
末位 logits）。

1. 入口 python -m run.inference.runner --exp e1 --model qwen3b [--limit 30]
   [--seed 0] [--blocks p1_main] [--out run/results]。
2. 先实现 model_factory.py（规范 §3.5 表格逐行落实）：统一接口
   load(key) -> (model, encode_fn, V)——
   - qwen 家族（含两个 INT4）：Qwen2_5_VLForConditionalGeneration +
     AutoProcessor(min_pixels=max_pixels=画布像素)；INT4 量化 repo 自带
     quantization_config 自动加载，dtype 一律 float16，BF16 版 dtype bfloat16；
   - internvl8b：trust_remote_code=True 加载 repo 的 InternVLChatModel；
     图像预处理复刻官方 demo 的 build_transform（Resize 448 + Normalize）与
     dynamic_preprocess(min_num=1, max_num=1, image_size=448)——锁定单 tile，
     448/224 画布各 1 tile；tokenizer = AutoTokenizer(hf_id, trust_remote_code=True)
     （InternLM2 分词器，需 sentencepiece==0.2.1）；消息组包用 InternLM2 chat 模板，
     图片占位 = <img> + <IMG_CONTEXT>×V + </img>，pixel_values 沿 batch 维拼接全部
     图的 tiles，image_flags=torch.ones(N,1)；forward 返回 CausalLMOutputWithPast
     （.logits/.past_key_values 与 Qwen 同构，无需输出包装）；V 启动实测回填；
   - 加载后自检：每模型跑 1 次单图前向，断言 logits 合法且 past_key_values
     非空，否则 FAIL 禁入主循环；V 实测值与 models.yaml 比对，不等则回填。
   runner 主循环只调适配器接口，禁止散落 if model == "internvl8b" 分支。
3. 流程：加载 prompts → 合成预热 ≥20 次（timing.warmup，e1 cal 色块图 +
   sys_p1_color）→ 逐 CSV 行（--limit 截断）组消息 → run_single_forward →
   受限词表判定 correct（answer_token_ids 按 prompt_id 词表选择）→ 计算概率边际 /
   logprob_correct / decision_entropy（answer_logits 上 softmax）→ 落盘
   JSONL（§九 契约全字段，t_ 前缀透传 CSV 列）。
4. 错误处理：单试次异常记 error 字段跳过（§7.3）；raw_answer 存受限解码外的
   原始输出（若发生）。
5. 不实现注意力捕获（R6）、校准（R4）、e2/e3（R5）；接口留桩。
完成后汇报公开接口与 CLI 参数表。禁止：修改已验收模块；把受限词表判定换成
自由生成。
```

**验收门禁（服务器执行，【GPU】——权重已在服务器下载，本地不跑）：**
```bash
cd <服务器上的仓库根>
python -m run.inference.runner --exp e1 --model qwen3b --limit 30 --blocks p1_main; echo "exit=$?"
python - <<'EOF'
import json, glob
f = sorted(glob.glob('run/results/e1_results_qwen3b*.jsonl'))[-1]
rows = [json.loads(l) for l in open(f, encoding='utf-8')]
assert len(rows) == 30
need = {'model','seed','trial_id','block','prompt_id','context','image_file',
        'expected_answer','answer','correct','logprob_correct','prob_margin',
        'decision_entropy','prefill_ms','decode_ms','ttft_ms','prep_ms','warmup'}
assert all(need <= set(r) for r in rows), need - set(rows[0])
acc = sum(r['correct'] for r in rows) / len(rows)
import statistics
cv = statistics.pstdev(r['prefill_ms'] for r in rows) / statistics.mean(r['prefill_ms'] for r in rows)
print(f'n=30 acc={acc:.2f} prefill_cv={cv:.3f}')
assert cv < 0.15, 'R3 计时操纵检验不过（同块内图片 token 已锁定，CV 应小）'
print('R3 OK')
EOF
```
✅ 通过标准：`exit=0`、30 行、契约字段齐全、prefill CV < 0.15（规范 QC R3 口径）。30 个试次对小模型的正确率不作要求（校准是 R4 的事）。

**补齐权重后的追加门禁（服务器执行，【GPU】——适配层是三套加载路径，只冒烟 qwen3b 等于只验证了 1/3）：**
```bash
# 其余 4 个模型权重下载完成后、启动全量生产前，对每个模型跑一次最小冒烟：
for m in qwen7b qwen7b_int4 qwen32b_int4 internvl8b; do
  python -m run.inference.runner --exp e1 --model $m --limit 5 --blocks p1_main \
    && echo "$m OK" || echo "$m FAIL"
done
```
✅ 通过标准：4 个模型全部 `exit=0`、各 5 行契约字段齐全。`internvl8b` 首跑即检验 §3.5 适配层的图像预处理/组包路径是否正确（若 V 实测 ≠ 256，回填 models.yaml 后重跑）；`qwen7b_int4` / `qwen32b_int4` 首跑即检验量化 repo 加载（若报量化 kernel 错误 → 按规范 §十一 换 GPTQ/AWQ 版本）。**此门禁不过，禁止 build_run 全量。**

---

## R4 · 校准闸门（calibration.py）

**给 Cursor 的指令：**

```
请只实现 run/inference/calibration.py，依据《推理脚本规范.md》§六 全部、§4.2
（阈值表）。复用 R3 的 runner 推理原语（import，勿复制粘贴）。

1. 入口 python -m run.inference.calibration --model qwen3b [--exp e1]：
   按 §6.1 表逐层跑 e1/e2 共享校准（cal_L1 160 → cal_L2_block 40 + cal_L2_read 40
   → cal_L3 48），判定：L1 每色 ≥95%；L2 两方向 ≥90% 且方向差 ≤0.15；
   L3 ≥80%。结果落盘 run/results/cal_results_{model}.jsonl（每试次一行 +
   末尾汇总行：层级/通过与否/各色命中率）。
2. e3 三重校准（§6.2）：颜色（e3_cal_block 4 张 × cal_color_naming）、图形
   （target 16 张 × cal_shape_naming，⚠️ 用 R1 裁决后的词表）、低分辨率复核
   （同刺激再跑一遍整体 ≥95%——若分辨率不达标准按规范升级处理，不静默）。
3. 准入：未通过的层 → 打印规范 §6.1/§6.2 的处置链（调 RGB/换措辞/移色）并
   标记该模型对应实验 blocked；build_run.py（R8）将读取该状态跳过。
4. CSI 填充预检验（§6.3）：对 stimuli/config/csi_pool.yaml 每条文本，无线索基线
   vs 插入填充两种条件下测 e1 cal 色块的颜色命名（Δlogprob 阈值 🔧 0.3），
   超阈文本从池剔除并留档 run/results/qc/csi_prune.json。
完成后汇报接口。禁止：把校准试次写进 e*_results JSONL（只能写 cal_results）。
```

**验收门禁（服务器执行，【GPU】）：**
```bash
python -m run.inference.calibration --model qwen3b --exp e1; echo "exit=$?"
python - <<'EOF'
import json
rows = [json.loads(l) for l in open('run/results/cal_results_qwen3b.jsonl', encoding='utf-8')]
summary = [r for r in rows if r.get('record_type') == 'summary']
assert summary, '无汇总行'
for s in summary: print(s)
# e1 三层（L1/L2/L3）各有一行判定；L3 失败触发 alt 重测时另多一行（layer 同为 L3）
layers = {s.get('layer') for s in summary}
assert {'L1', 'L2', 'L3'} <= layers, layers
EOF
```
✅ 通过标准：`exit=0`；汇总含 L1/L2/L3 判定与各色命中率。qwen3b 若某层不达标属**真实结果**（按处置链执行），不是代码失败——但代码必须正确报告。
⚠️ 2026-09-06 修正：原门禁过滤键 `level_summary` 与 calibration.py 实际落盘的 `record_type="summary"` 不符、且 `len==4` 与三层结构（L2 为联合判定一行）不符，按代码与规范 §6.1 对齐为"三层存在性检查"。

---

## R5 · e2 / e3 分支（runner 扩展）

**给 Cursor 的指令：**

```
请只扩展 run/inference/runner.py 的 e2/e3 路径，依据《推理脚本规范.md》§五.2、
§五.3。复用 messages.py 的 build_e2_sequence / build_e3_sequence。

e2（--exp e2）：
1. 按 (seq_id, condition) 分组逐序列执行：retained 条件下逐轮累积消息历史，
   每轮把模型真实回答 append 为 assistant 消息（原文原样，不截断）；cleared 条件
   每轮独立调用；csi 条件用 R2 的 3-user 消息结构；暖场轮真实运行、落盘、
   warmup=true 标记。
2. e2 结果行含 prev_task 字段（本轮之前的任务 A/B，暖场轮为 na）——§八.2
   注意力归因的定位辅助。
3. 序列级 3 次重跑一致性（§3.4）：--repeats 3 时同序列跑 3 遍，落盘
   run/results/e2_repeat_{model}.jsonl 记录逐轮一致率。

e3（--exp e3）：
4. 逐序列 build_e3_sequence：静默位（ref/filler）追加图消息不触发生成；
   judgment 位触发 run_single_forward（答案 {相同,不同}）；probe 位触发生成
   （答案数字，is_probe 行落盘）。序列内历史含全部静默图与全部 assistant 回答。
5. e3 每行落盘含 ref_position 透传 + logits_two（{相同,不同} 受限词表完整
   logits 数组，规范 §九"e3 额外必存"）。
6. --limit 语义 = 前 N 个序列（不是行）。
完成后汇报新增 CLI 与接口变化。禁止：任何序列重排/均衡；静默位触发生成。
```

**验收门禁（服务器执行，【GPU】）：**
```bash
python -m run.inference.runner --exp e2 --model qwen3b --limit 2; echo "exit=$?"
python -m run.inference.runner --exp e3 --model qwen3b --limit 2; echo "exit=$?"
python - <<'EOF'
import json, glob
# e2：2 序列 × 6 轮 = 12 行
f2 = sorted(glob.glob('run/results/e2_results_qwen3b*.jsonl'))[-1]
r2 = [json.loads(l) for l in open(f2, encoding='utf-8')]
assert len(r2) == 12 and all('prev_task' in r for r in r2)
assert sum(r['warmup'] for r in r2) == 2      # 每序列 1 暖场轮
# e3：2 条 load N=1 序列 = 判断位 + probe 位
f3 = sorted(glob.glob('run/results/e3_results_qwen3b*.jsonl'))[-1]
r3 = [json.loads(l) for l in open(f3, encoding='utf-8')]
assert len(r3) == 10 or len(r3) == 12, len(r3)   # 紧凑型 6 判断 + 2 probe；宽松型 4+2
assert all(isinstance(r['logits_two'], list) and len(r['logits_two']) == 2
           for r in r3 if r['t_role'] == 'judgment')
assert sum(r['is_probe'] for r in r3) == 2
print('R5 OK', len(r2), len(r3))
EOF
```
✅ 通过标准：断言全过；肉眼核对 e3 输出的 assistant 轮数 == 判断位数 + 探针数（静默位零生成——这是规范 §十一 风险表的断言）。

---

## R6 · 表征捕获（capture.py + R4b）

**给 Cursor 的指令：**

```
请只实现 run/inference/capture.py，依据《推理脚本规范.md》§八.2。
1. register_hooks(model)：forward hook 捕获每层每头注意力权重（decoder-only，
   无交叉注意力）；取 decode 首步（答案 token 位置）的注意力（§八.2 b）。
2. 归因聚合（按实验）：
   - e1：答案 token → 视觉 token 区间的注意力 → 视觉注意熵 H_attn；
   - e2：答案 token → 前任务最近一轮消息（cue+图）token 区间的权重
     （retrieval_attn_weight；前任务消息由消息历史定位，prev_task 辅助）；
   - e3：答案 token → 参照位图片视觉 token 区间（由 ref_position 定位图消息
     序号）的平均注意力（target_retrieval_attn）。
3. 区间定位：V 从 models.yaml 读（视觉 token 区间 = [base+k·V, base+(k+1)·V)），
   base = 文本前缀 token 数（processor 编码后实测）。
4. 分层保留 layer_attn_profile（每层熵/权重，描述性），聚合口径按 §八.2 b。
5. R4b 自检：e1 单图试次断言捕获的视觉 token 数 == manifest visual_tokens
   （256/64），不符标记 attn_parse_fail。
6. runner.py 接入：--capture 开关注入指标（visual_attn_entropy 等），默认开。
完成后汇报接口。禁止：在剖析批次之外开启 profiler（那是 R7）。
```

**验收门禁（服务器执行，【GPU】）：**
```bash
python -m run.inference.runner --exp e1 --model qwen3b --limit 30 --blocks p1_main; echo "exit=$?"
python - <<'EOF'
import json, glob
f = sorted(glob.glob('run/results/e1_results_qwen3b*.jsonl'))[-1]
rows = [json.loads(l) for l in open(f, encoding='utf-8')]
ok = [r for r in rows if not r.get('attn_parse_fail')]
assert len(ok) >= 28, f'attn_parse_fail 过多: {len(rows)-len(ok)}/30'
assert all(r['visual_attn_entropy'] is not None for r in ok)
import math
assert all(0 <= r['visual_attn_entropy'] <= math.log2(256) + 1e-6 for r in ok)  # 视觉注意熵上界
print('R6 OK')
EOF
```
✅ 通过标准：断言全过（R4b 的 ≤5% 失败率口径）。

---

## R7 · 剖析批次与稳健性种子（profiler_run.py）

**给 Cursor 的指令：**

```
请只实现 run/inference/profiler_run.py 与 runner 的种子批次，依据
《推理脚本规范.md》§八.3（计算指标——含统计实现方式）、§3.4（种子与多数票）。
1. profiler_run.py：--exp {e1,e2,e3} --model M --subsample 0.5，跑与干净运行
   结构相同的试次流（🔧 默认 50% 子样本；e1 全阶段、e2 切换试次、e3 阶段二优先），
   开 torch.profiler（activities 含 CPU + CUDA）；算子耗时用
   prof.key_averages() 的 self_device_time_total（无则 self_cpu_time_total）
   内存累计，**不逐次导出 Chrome trace**（🔧 EXPORT_TRACE_JSON 开关默认关，
   仅人工复核个别试次时开）；sdpa 类算子按
   aten::_scaled_dot_product_ 前缀匹配（efficient/flash 后端都计入核心，
   见规范 §3.5 坑 6）；按 §八.3 算子二分分类表输出 core_ms / system_ms /
   uncat_ms 与 op_table（附于 profile_*.jsonl 尾部）；uncat 占比 >10% 报警。
   剖析批次同样禁 TF32、预热后 cudnn.benchmark（规范 §7.2 第 5/6 条）。
2. 归因对象：时间成分差（e1: 不一致−中性；e2: 切换−重复；e3: 逐 L 级差——
   ⚠️ 按 seq_position 汇总，不是按 L 分组）在两类算子上的分解 + bootstrap CI。
3. 种子批次：runner --seed {1,2,3}（temperature=0 贪心重跑——波动源是 CUDA 非确定
   性算子，非采样；见规范 §3.4）跑全量，
   多数票汇总脚本输出 run/results/majority_vote_{exp}_{model}.json。
4. 显存曲线：e3 阶段二逐 L 记录 memory_allocated 峰值；OOM 记录 L_max 并中止
   该模型更长 L（§十一）。
完成后汇报接口。禁止：把剖析批次数据用于行为结论。
```

**验收门禁（服务器执行，【GPU】，最小化成本）：**
```bash
python -m run.inference.profiler_run --exp e1 --model qwen3b --subsample 0.02; echo "exit=$?"
python - <<'EOF'
import json, glob
f = sorted(glob.glob('run/results/profile_e1_qwen3b*.jsonl'))[-1]
rows = [json.loads(l) for l in open(f, encoding='utf-8')]
assert rows and 'core_ms' in rows[0] and 'system_ms' in rows[0]
tail = json.loads(open(f, encoding='utf-8').readlines()[-1])
print('剖析行数', len(rows), '含 op_table:', 'op_table' in tail or 'op_table' in rows[-1])
EOF
```
✅ 通过标准：`exit=0`；剖析 JSONL 有 core/system/uncat 字段；剖析批 TTFT 中位数 ≤ 干净批 × 3（QC R7 口径，R8 自动核对）。

---

## R8 · 运行时质检与一键编排（qc_runtime.py + build_run.py）

**给 Cursor 的指令：**

```
请只实现 run/inference/qc_runtime.py 与 run/inference/build_run.py，依据
《推理脚本规范.md》§十（QC R1–R8 逐条）、§二（流水线顺序）。
1. qc_runtime.py：python -m run.inference.qc_runtime --results run/results
   实现 R1–R8 全项（判据照抄规范 §十 表，含本轮修正：R1 = 合成预热不落盘 +
   结果行数 == CSV 正式行数逐模型核对；R3 = e1 阶段内 prefill CV < 0.15；
   R4 = 视觉 token 数 == manifest 且逐试次区间长度 == V；R5 = 静态扫描
   timing.py 含 synchronize + prefill+decode≈TTFT ±2ms；R6 = e2 清空行消息数 ==
   单轮、保留行 == 全历史、e3 assistant 轮只出现在 judgment/probe 后；R8 =
   csi_prune 留档 + 人工抽检清单 markdown 导出）。任一 FAIL → sys.exit(1)，
   输出 run/results/qc/qc_runtime.json。
2. build_run.py：一键编排 = 逐模型 { 校准 → （通过后）e1 → e2 → e3 → 剖析 →
   种子批次 } → qc_runtime 全检；--dry-run 只打印计划（模型×实验×试次数与
   预计推理次数）不碰 GPU；--models / --exps 过滤；blocked 模型跳过并记录。
3. build_run --dry-run 的计划表数字须与附录 A 的实测行数一致（e1 1,592、
   e2 3,000、e3 2,136/模型/种子）。
完成后汇报接口。禁止：修改任何已验收模块。
```

**验收门禁（无 GPU；本地或服务器均可——若在本地跑，先把服务器上产生的 `run/results/` 同步回来）：**
```bash
python -m run.inference.build_run --dry-run; echo "exit=$?"
python -m run.inference.qc_runtime --results run/results; echo "exit=$?"
```
✅ 通过标准：dry-run 计划表三实验每模型试次数 == 1,592 / 3,000 / 2,136（×种子数）；qc_runtime 对已产生的冒烟结果文件逐项报告（冒烟数据允许部分项 N/A，但 R2/R5/R6 等静态与结构项必须 PASS，FAIL 即修）。

---

## 附录 A：上游接口上下文（每步粘贴给 Cursor）

```
【已验收上游资产（批 1+2，勿改动）】
stim_gen/config.py / palette.py / manifest_io.py：接口见批 2 指令包附录 A
  （load_stim_config、COLORS/WORDS/MAPPING_P2/SHAPES、Congruency、load_manifest）。
stimuli/manifest/manifest_e1.jsonl 132 行 / manifest_e3.jsonl 36 行：
  字段 image_id, file, exp, phase, stim_type, canvas, word, word_class, word_strokes,
  ink, ink_rgb, word_color_congruency, position, shape, shape_class, font, font_size,
  visual_tokens(e1 全 256 / e3 全 64), sha256；空值为 JSON null。
stimuli/config/csi_pool.yaml：csi_mid 3 条 + csi_long 3 条（长 = 三条 mid 串联）。
  ⚠️ 在 stimuli/config/ 下，不在仓库根 config/。
triallists/e1_trials.csv（1,592 行，CRLF）13 列：
  trial_id, block, condition, image_file, word, word_class, ink, congruency, position,
  position_congruency, expected_answer, prompt_id, run_order
  block: cal_L1 160 / cal_L2_block 40 / cal_L2_read 40 / cal_L3 48 / p1_main 496 /
  p1_reverse 88 / p2_main 720；prompt_id: sys_p1_color(696) / sys_p1_read(128) /
  sys_p2_pos(768)——与 block 一一对应；run_order 1–1592（校准 1–288 固定序，正式块随机）。
triallists/e2_trials.csv（3,000 行，CRLF）16 列：
  seq_id, round, condition, context, csi_level, task, cue, image_file, filler_texts,
  expected_answer, is_warmup, is_switch, is_response_repeat, congruency,
  prev_congruency, transition_cc
  ⚠️ 无 prompt_id 列（系统提示恒 sys_e2，任务由 cue 驱动）。
  condition×csi_level: retained/none 960、cleared/none 960、csi/{none,mid,long} 各 360；
  context: retained|cleared；cue ∈ {[颜色],[读词]}；task ∈ {A,B}；is_warmup 小写
  true/false（每序列第 1 轮 true，500 个）；transition_cc ∈ {cC,cI,iC,iI,na}。
  分析主键 = (seq_id, condition)——seq_id 在 retained/cleared 间镜像复用。
triallists/e2_sequences.csv（500 行）7 列：seq_id, condition, context, csi_level,
  n_rounds, task_seq, image_file_seq（分号连接串，含暖场轮）。
triallists/e3_trials.csv（2,136 行，CRLF）12 列：
  seq_id, phase, seq_position, image_file, role, shape, color, match_type, ref_position,
  is_interference, expected_answer, is_probe
  role ∈ {ref, judgment, filler, probe}；is_interference / is_probe 大写 True/False
  （干扰 135、探针 176 = 每序列恰 1 个）；expected_answer: 判断位 ∈ {相同,不同}、
  探针位 = str(N)（load）/ "2"（length）、非判断位 na；phase ∈ {load, length}；
  load 序列 S=12+1 探针（N=1: 34 条、N=2: 45、N=3: 60），length 序列 L∈{4,8,12,16,20}
  条数 20/7/4/3/3（N=2 稠密判断，位 3..L）。
triallists/e3_sequences.csv：seq_id, phase, N, L, n_judgments, probe_positions。
QC：stimuli/qc/qc_trials.json（T1–T5 全 PASS）。
读取注意：CSV 为 CRLF 行尾——一律用 csv 模块（DictReader），勿手工 split(',')；
manifest 空值 JSON null（Python None），CSV 空值写 none/na。
```

---

## 执行时的三条纪律（同批 1/2）

1. **门禁不过不前进**：任何一步验收失败，把失败输出原样贴回 Cursor 并加一句"只修复本步问题，不要动其他模块"，修复后重跑门禁。
2. **跨步上下文用附录 A 传递**：每步开始前把附录 A + 上一步 Cursor 汇报的接口清单一起粘贴，避免 Cursor 重新发明接口。
3. **所有修改留痕**：让 Cursor 在每次修改后说明 diff 意图（一两句即可），追加写入 `run/CHANGES.md`——论文附录的复现性声明可直接引用。

## 预计会卡住的六个点（提前预警）

| 卡点 | 现象 | 处置 |
|---|---|---|
| 模型权重下载 | 5 个模型共 ~60GB（32B-INT4 约 19GB），本地不下载 | **在服务器上下载**：`export HF_ENDPOINT=https://hf-mirror.com`；先只下 qwen3b（~7GB）走完 R3–R7 冒烟，再补其余（⚠️ INT4 是独立量化 repo，hf_id 见规范 §3.2 修正版）；补齐后必须先过 R3 的"逐模型追加冒烟"门禁再谈全量；注意服务器磁盘余量（权重 + 结果文件） |
| "三角"多 token | R1 词表自检命中 WARN | 按规范 §4.1 改写校准词表为单字集，prompts.yaml 修正并在 CHANGES.md 记录；**先报告再改** |
| transformers 版本坑 | Qwen2.5-VL 前向报「Image features and image tokens do not match」 | 多数由 transformers ≥4.50 或 BatchFeature 整体 `.to(device)` 触发：先查版本（须 4.49.x），再查 §3.5 坑 3（dict 化逐 tensor 迁移 + pixel_values 转模型 dtype）；仍复现则开 DEBUG 打印 pixel_values / image_grid_thw 形状定位 |
| InternVL2.5 加载 | 架构与 Qwen 不同（repo 自带 modeling，无 AutoProcessor） | 走规范 §3.5 适配层：trust_remote_code=True 加载 InternVLChatModel；复刻 build_transform + dynamic_preprocess(max_num=1)；InternLM2 chat 模板 + <IMG_CONTEXT> 占位；image_flags 必传；加载后自检（单图前向 + past_key_values 非空）不过即 FAIL；V 实测后回填 models.yaml |
| sentencepiece 版本坑 | InternVL tokenizer 报 `piece must not include null character` | sentencepiece ≥0.2.2 对 InternLM2 tokenizer.model 不兼容——`pip install sentencepiece==0.2.1` 后重试（2026-09 本地实测） |
| 32B-INT4 OOM | 服务器单卡显存不足（如 32GB 级）时前向即爆 | 按规范 §十一 链条：关 profiler 开销 → batch=1 → 换 AWQ → 仍不行 32B 移入讨论 |
| 本地/服务器版本漂移 | 门禁结果与预期不符、接口对不上 | 每次跨机同步后比对 `run/CHANGES.md` 与 git 提交号；改代码只在本地做，改完整体 rsync `run/`，禁止在服务器上直接热改 |
| e2 长历史显存 | retained 序列第 6 轮 prefill 12 图 × 256 token + 5 轮问答 | batch=1 已默认；必要时 enable_input_require_grads=False + 释放 decode_out；OOM 按 §7.3 记 error 跳过 |
| 注意力 hook 显存暴涨 | 捕获全部层注意力 → OOM | hook 内即时聚合到区间级统计（熵/均值），只保留聚合量；层数多时逐层流式处理（§八.2 聚合口径已允许） |

## 本批产出一览（全部通过 R8 后应达到）

| 文件 | 规模 |
|---|---|
| run/prompts.yaml | 10 键系统提示/探针全文 |
| run/models.yaml | 5 模型注册表 |
| run/inference/（9 个模块） | model_factory / runner / messages / timing / capture / profiler_run / calibration / qc_runtime / build_run |
| run/results/e{1,2,3}_results_{model}.jsonl | 每模型每实验全量试次（1,592 / 3,000 / 2,136 行） |
| run/results/cal_results_{model}.jsonl | 校准逐层判定与命中率 |
| run/results/profile_{exp}_{model}.jsonl | 剖析批次 + op_table |
| run/results/majority_vote_* | 3 种子多数票 |
| run/results/qc/qc_runtime.json | QC R1–R8 全 PASS |

> **全量生产运行**（非本指令包门禁，由你在**服务器**上手动启动）：`python -m run.inference.build_run`（5 模型 × 主分析 + 3 种子 + 剖析子样本）。**前置条件：R3 的"逐模型追加冒烟"已对全部 5 个模型 PASS（三套加载路径都真实验证过）**。批 1/2 的确定性哈希复现不适用于本批——推理结果的复现性由"3 种子一致性报告"承载。
