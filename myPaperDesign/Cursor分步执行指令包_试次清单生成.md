# Cursor 分步执行指令包：试次清单生成（批 2）

> **用途**：把《试次清单生成规范.md》§十 的单条大指令拆成 **8 步（T0–T7）**，每步一条可直接粘贴给 Cursor 的指令 + 一个**验收门禁**（运行命令 + 通过标准）。通过当前门禁前不要进入下一步。
> **总原则**（与批 1 相同）：
> 1. 每步指令开头都告诉 Cursor"只实现本步内容，不要创建/修改本步之外的文件"——防止它一口气把后面几步也写了；
> 2. 每步都给一个可运行的验收命令，你亲手跑，看输出，不依赖 Cursor 自述"已完成"；
> 3. 每步结束时让 Cursor 汇报"创建了哪些文件、每个文件的公开接口"，下一步指令把**附录 A 的接口上下文**粘回去——即使跨会话也不丢上下文；
> 4. 后续步骤发现问题只允许**最小修复**，禁止顺手重构已验收的模块（含批 1 已验收的 `config.py` / `palette.py` / `render.py` / `gen_e1.py` / `gen_e3.py` / `qc_images.py` / `build_images.py`）。
>
> **本阶段红线**（写进每步指令）：不渲染任何图片、不调用任何模型推理；只读 manifest、只写 CSV/JSON/YAML。

---

## 拆分总览

| 步 | 产出 | 验收门禁 | 对应规范章节 |
|---|---|---|---|
| T0 | `triallists/` 骨架 + yaml 新增键 + `config.py` 最小扩展 + `csi_pool.yaml` | config 冒烟打印新键 + csi 池条目数 | §7.2 §4.3 |
| T1 | `trials_e1.py` → `e1_trials.csv`（1,592 行） | 逐块行数核对 | §三 §二 |
| T2 | `qc_trials.py` 首批（T1+T2，只检 e1） | QC exit=0，T1/T2 PASS | §八 |
| T3 | `trials_e2.py` → `e2_sequences.csv`（500）+ `e2_trials.csv`（3,000） | 行数 + 零重复抽检 | §四 §二 |
| T4 | `qc_trials.py` 补 T3（e2 序列约束） | QC exit=0，T3 PASS | §八 |
| T5 | `trials_e3.py` → `e3_sequences.csv` + `e3_trials.csv`（判断位 540+218） | 判断位配额核对 | §五 §二 |
| T6 | `qc_trials.py` 补 T4（e3 序列约束） | QC exit=0，T4 PASS | §八 |
| T7 | T5 质检（Qwen tokenizer）+ `build_trials.py` 一键构建 | T1–T5 全 PASS + CSV 确定性重跑哈希一致 | §八 §六 §7.1 |

> 为什么 qc 拆三截：T1/T2（e1 计数与引用完整性）先行，把最大的一份清单验证掉；T3（e2 序列约束）在 e2 生成后立即校验；T4（e3 约束）同理。T5（CSI token 数核验）需要 Qwen tokenizer 下载，环境和耗时不同，放最后单独跑——与批 1 把 I6 放最后的理由相同。
> 为什么 build_trials.py 放最后：它是编排器，必须等所有被编排者存在且验收通过后才有意义。

---

## T0 · 骨架与配置扩展

**给 Cursor 的指令：**

```
请只做目录骨架与配置层扩展，不写任何生成逻辑。前置上下文（已有模块接口）见文末附录 A。

依据《试次清单生成规范.md》§7.2（新增键）、§4.3（CSI 池）：
1. 创建空目录 triallists/（仓库根，与 stimuli/ 平级，.gitkeep 占位）。
2. 在 stimuli/config/stim_config.yaml 追加以下键（不得改动任何既有键的值）：
   - e2 段新增: csi_token_target: {mid: 20, long: 60}
   - e3 段新增: phase2_base_judgments: 40, probe_rounds: 1
   - 新增顶层段: qc: {balance_tolerance: {max_diff_per_cell: 1, ratio_tolerance: 0.10}}
3. 对 stim_gen/config.py 做【最小扩展】：新增 QcConfig 数据类并解析 qc.balance_tolerance
   与上述新键，导出常量 QC（或等价接口）；不得改动既有键的解析逻辑与任何既有
   dataclass 字段的语义。扩展后 python -m stim_gen.config 应能打印全部新键。
4. 创建 stimuli/config/csi_pool.yaml：csi_mid 3 条 + csi_long 3 条，文本严格照抄
   规范 §4.3 的 yaml 示例（csi_long 为 mid 三条的串联变体，另备 2 条同结构串联）。
完成后汇报：修改了哪些文件、config.py 新导出的接口名。
禁止事项：不得创建 trials_e1/e2/e3、qc_trials、build_trials；不得改动 palette.py
及图片阶段任何其他模块；不得移动既有 yaml 键。
```

**验收门禁（你手动执行）：**
```bash
python -m stim_gen.config | grep -A4 "balance_tolerance"   # 能看到 max_diff_per_cell: 1
python -m stim_gen.config | grep -E "csi_token_target|phase2_base_judgments|probe_rounds"
grep -c "^  -" stimuli/config/csi_pool.yaml                # ≥ 6（mid 3 + long 3）
git diff stimuli/config/stim_config.yaml                   # 只有新增行，无既有行改动（若无 git 则目测）
```
✅ 通过标准：三个新键都能打印；csi_pool.yaml 有 6 条文本；既有键值未变（图片阶段的确定性不受影响）。

---

## T1 · 实验一试次清单（`trials_e1.py`）

**给 Cursor 的指令：**

```
请只实现 stim_gen/trials_e1.py，依据《试次清单生成规范.md》§三（全部）、§二（expected_answer 规则）、
§六（通用契约）。上下文：接口见附录 A；只读 stimuli/manifest/manifest_e1.jsonl，
不渲染图片、不调用模型。

另允许新建一个共享辅助模块 stim_gen/manifest_io.py（⚠️ 规范 §7.1 之外的实现层补充）：
仅提供 load_manifest(path) -> list[dict] 与按字段筛选的辅助函数，无任何业务逻辑，
供 trials_e1/e2/e3 与 qc_trials 共用。请在 CHANGES.md 记录此新增。

1. 刺激库存：从 manifest 按 §3.1 的字段条件筛选（stim_type/word_class/
   word_color_congruency/position），禁止硬编码任何文件名。
2. 块与试次数（全部从 config 的 e1.trials 读；⚠️ yaml 的 cal_L2: 80 是两块合计，
   拆为 cal_L2_block 40 + cal_L2_read 40）：
   - cal_L1：色块 4 图 × 40 = 160，prompt=sys_p1_color，answer=ink
   - cal_L2_block：色块 4 图 × 10 = 40，prompt=sys_p1_color
   - cal_L2_read：cong 彩色字 4 图 × 10 = 40，prompt=sys_p1_read，answer=word
   - cal_L3：p2 色块 16 图 × 3 = 48，prompt=sys_p2_pos，answer=mapping_p2[ink]
   - p1_main：cong 120（4×30）/ neuhf 128（16×8）/ neulf 128（16×8）/ incong 120（12×10），
     prompt=sys_p1_color，answer=ink
   - p1_reverse：cong 4×10 + incong 12×4 = 88（仅颜色词刺激，⚠️ 不含中性字），
     prompt=sys_p1_read，answer=word
   - p2_main：6 细格 × 120，prompt=sys_p2_pos，answer=mapping_p2[ink]
3. p2 细格归类：每张 p2 图按其 position 与 mapping_p2[ink] 的关系一次性归入唯一细格
   （§3.3 表；position_congruency = position 是否等于 mapping_p2[ink]）。
   ⚠️ 细格 2/4/6 的组合数不能整除 120（12/12/36 张图），按规范做【因子级均衡】：
   每细格内每个颜色词 30 次、每个印刷色 30 次、每个位置 30 次——先构造因子平衡的
   试次设计再映射到图（可用贪心 + 修复；不满足均衡时抛异常，不得静默继续）。
4. run_order：四个校准块按 L1 → L2_block → L2_read → L3 固定顺序取 1–288；
   正式块（p1_main + p1_reverse + p2_main 共 1,304 行）合并全局随机，取 289–1592。
5. trial_id 全局唯一且确定（如 e1_{block}_{序号:04d}，含 config.seed 派生的命名种子）；
   生成必须确定性：random.Random(f"{seed}:trials_e1") 单独实例化，不得用全局 random。
6. 列定义严格按 §3.4 的 13 列；word_class 色块写 none（manifest 里是 null）；
   position 用 top/bottom/left/right/center 全称。
7. 写 triallists/e1_trials.csv（UTF-8 无 BOM，stdlib csv 即可）；入口
   python -m stim_gen.trials_e1 末尾打印逐块行数与总数。
完成后汇报公开接口（哪些函数可被 qc_trials 复用）。禁止实现 QC 与 e2/e3。
```

**验收门禁：**
```bash
python -m stim_gen.trials_e1
python - <<'EOF'
import csv, collections
rows = list(csv.DictReader(open('triallists/e1_trials.csv', encoding='utf-8')))
c = collections.Counter(r['block'] for r in rows)
expect = {'cal_L1':160,'cal_L2_block':40,'cal_L2_read':40,'cal_L3':48,
          'p1_main':496,'p1_reverse':88,'p2_main':720}
print(dict(c)); assert c == expect, c
assert len(rows) == 1592
cond = collections.Counter((r['block'], r['condition']) for r in rows if r['block']=='p1_main')
assert cond[('p1_main','congruent')]==120 and cond[('p1_main','neutral_hf')]==128
assert cond[('p1_main','neutral_lf')]==128 and cond[('p1_main','incongruent')]==120
cell = collections.Counter(r['condition'] for r in rows if r['block']=='p2_main')
assert set(cell.values()) == {120}, cell
ro = [int(r['run_order']) for r in rows]
assert sorted(ro) == list(range(1, 1593))
print('e1_trials OK')
EOF
```
✅ 通过标准：断言全过；抽查 3 行人工核对 expected_answer 与图属性一致（如 p2 行的 answer == mapping_p2[ink]）。

---

## T2 · 清单质检·首批（`qc_trials.py`：T1+T2，只检 e1）

**给 Cursor 的指令：**

```
请实现 stim_gen/qc_trials.py 的第一部分，依据《试次清单生成规范.md》§八 的 T1、T2。
T3/T4/T5 留函数占位（TODO-T4/T5），运行时输出 SKIPPED。

- T1（e1 部分）：逐块行数 == §3.2 表（160/40/40/48/496/88/720，总 1,592）；
  p1_main 四条件、p2_main 六细格的行数也要核对；run_order 为 1–1592 的排列、
  校准块顺序段单调递增。
- T2（e1 部分）：
  a) 每行 image_file 在 manifest_e1 中存在（引用完整性）；
  b) expected_answer 按行内 prompt_id 独立重算并与 CSV 比对
     （sys_p1_color→ink 的中文、sys_p1_read→word、sys_p2_pos→mapping_p2[ink] 的中文方位词
     "上/下/左/右"；重算从 manifest 的字段出发，不得直接信任 CSV 的 word/ink 列）；
  c) position_congruency、word_class、congruency 与 manifest 一致性抽查全量比对。
- 输出 stimuli/qc/qc_trials.json：{run_time, config 指纹, T1:{e1:...}, T2:{e1:...},
  T3..T5: {status: SKIPPED}}；任何 FAIL → sys.exit(1) 且 detail 给出失败行清单（≤20 条 + 计数）。
- 入口 python -m stim_gen.qc_trials 本步只检 e1（T3/T4/T5 时再放开对应实验）。
禁止：不改 trials_e1.py 已验收逻辑（若 QC 发现其 bug，报告我裁决后最小修复）。
```

**验收门禁：**
```bash
python -m stim_gen.qc_trials; echo "exit=$?"
```
✅ 通过标准：`exit=0`，qc_trials.json 中 T1.e1 / T2.e1 均 PASS，T3/T4/T5 为 SKIPPED。**这是"e1 清单通过 QC 才继续"的规范门禁。**

---

## T3 · 实验二序列与试次清单（`trials_e2.py`）

**给 Cursor 的指令：**

```
请只实现 stim_gen/trials_e2.py，依据《试次清单生成规范.md》§四（全部）、§二。
从 manifest_e1 读取刺激（双价 = word_class==color 的 colored_char 16 张；
暖场 = stim_type==color_block 4 张），import config/palette/manifest_io，
读 stimuli/config/csi_pool.yaml。不渲染、不推理。

序列结构（每序列 6 轮，第 1 轮暖场：色块图 + cue [颜色]，任务恒 A）：
1. 保留条件 160 序列：任务序列伪随机（random.Random(f"{seed}:trials_e2")），满足
   §4.4 约束：
   - 每序列 5 个有效轮中切换 2–3 次（软约束，越界重采样该序列）；
   - 硬约束：相邻轮刺激 word ≠ 前轮 word 且 ink ≠ 前轮 ink（暖场轮无字，
     第 2 轮只约束 ink ≠ 暖场 ink；word 约束从第 3 轮起）；
   - ⚠️ 转移平衡按【事件层面】，硬配平范围 = 有效分析轮之间的 4 段转移
     （r2→r3→r4→r5→r6）：每 40 序列为一组，组内 4 类任务转移
     （重复-颜色/重复-读词/切换-颜色/切换-读词）计数差
     ≤ qc.balance_tolerance.max_diff_per_cell。暖场→r2 段【不入】四类计数
     （它只能产生"重复-颜色/切换-读词"两类，纳入则组内差 ≤1 不可行，
     裁决见项目 CHANGES.md），但仍写入 is_switch 并计入"切换 2–3 次"软约束。
     任务转移用配额构造式（额度袋）实现；cC/cI/iC/iI 一致性转移
     （第 3 轮起 4 个事件/序列）用候选池+贪心选组实现（池子逐级扩容
     30→60→100→150→250 倍），同样按 40 序列组配平、差 ≤ 同一容差；
   - is_response_repeat 每行计算（answer 与前轮 answer 相同与否）。
2. 清空条件：不重新生成——逐序列复制保留 160 序列的 cue 与图片序列，
   e2_sequences.csv 增加同 seq_id、context=cleared 的行；e2_trials.csv 相应 960 行
   context=cleared（其余列完全一致）。
3. CSI 条件 180 序列（retained 上下文）：csi_level ∈ {none? 否——CSI 序列只有 mid/long/短}
   实为 3 水平：短=无填充、中=1 条、长=3 条（e2.csi 配置）。每水平 60 序列，
   用与保留条件相同的生成器与约束（独立生成，勿复用同一批图片序列）；
   每序列所有轮（含暖场轮）都按 CSI 结构填充；filler_texts 列记录该轮抽中的
   填充文本（mid 抽 1 条；long 从 mid 池随机抽 3 条按序拼接，拼接串也记录）。
4. 列定义严格按 §4.5：e2_sequences.csv 7 列（500 行：retained 160 + cleared 160 +
   csi 180；csi 行 context=retained）；e2_trials.csv 16 列（3,000 行：
   960 + 960 + 1,080）。cue 取值 [颜色]/[读词]；expected_answer：A→ink 中文、B→word；
   is_switch：当前任务 ≠ 前轮任务（第 2 轮前继 = 暖场轮 A）；prev_congruency 第 2 轮
   为 na（暖场色块无一致性），transition_cc 相应为 na；is_warmup 仅第 1 轮 true；
   task_seq/image_file_seq 为分号连接串（含暖场轮）。
5. 均衡不满足时抛异常终止，不得静默；入口 python -m stim_gen.trials_e2 打印
   三类序列数与总行数。
禁止：QC（下一步）、e3、任何消息组装/推理逻辑。
```

**验收门禁：**
```bash
python -m stim_gen.trials_e2
python - <<'EOF'
import csv, collections, json
seqs = list(csv.DictReader(open('triallists/e2_sequences.csv', encoding='utf-8')))
tr = list(csv.DictReader(open('triallists/e2_trials.csv', encoding='utf-8')))
cs = collections.Counter((r['condition'], r['csi_level']) for r in seqs)
assert cs == {('retained','none'):160, ('cleared','none'):160,
              ('csi','none'):60, ('csi','mid'):60, ('csi','long'):60}, cs
ct = collections.Counter((r['condition'], r['csi_level']) for r in tr)
assert ct == {('retained','none'):960, ('cleared','none'):960,
              ('csi','none'):360, ('csi','mid'):360, ('csi','long'):360}, ct
# 清空与保留逐序列一致（⚠️ 按 condition 计数——CSI 的 context 也是 retained）
ret = {r['seq_id']: r['image_file_seq'] for r in seqs if r['condition']=='retained'}
clr = {r['seq_id']: r['image_file_seq'] for r in seqs if r['condition']=='cleared'}
assert ret == clr
# 零重复约束（word/ink 从 manifest 映射；暖场色块无 word，只约束 ink）
mani = {d['file']: d for d in map(json.loads, open('stimuli/manifest/manifest_e1.jsonl', encoding='utf-8'))}
by_seq = collections.defaultdict(list)
for r in tr:
    if r['condition'] != 'cleared':
        by_seq[r['seq_id']].append(r)
bad = 0
for rows in by_seq.values():
    rows.sort(key=lambda r: int(r['round']))
    for a, b in zip(rows, rows[1:]):
        ma, mb = mani[a['image_file']], mani[b['image_file']]
        if ma.get('word') and mb.get('word') and (ma['word']==mb['word'] or ma['ink']==mb['ink']): bad += 1
        if not ma.get('word') and mb.get('word') and ma['ink']==mb['ink']: bad += 1
assert bad == 0, bad
# 转移配平独立复算（与生成器无关的第二双眼睛）
# 任务转移只数有效轮间 4 段（round>=3 的转移），暖场→r2 不入四类计数
TM = {('A','A'):'repeat_color', ('B','B'):'repeat_read',
      ('B','A'):'switch_color', ('A','B'):'switch_read'}
def check_balance(rows, label):
    bs = collections.defaultdict(list)
    for r in rows: bs[r['seq_id']].append(r)
    ids = sorted(bs)
    for k in range(0, len(ids), 40):
        tt, cc = collections.Counter(), collections.Counter()
        for sid in ids[k:k+40]:
            g = sorted(bs[sid], key=lambda r: int(r['round']))
            for a, b in zip(g[1:], g[2:]):   # r2→r3 ... r5→r6
                tt[TM[(a['task'], b['task'])]] += 1
            for r in g:
                if r['transition_cc'] != 'na': cc[r['transition_cc']] += 1
        assert max(tt.values())-min(tt.values()) <= 1, (label, ids[k], dict(tt))
        assert max(cc.values())-min(cc.values()) <= 1, (label, ids[k], dict(cc))
check_balance([r for r in tr if r['condition']=='retained'], 'retained')
for lvl in ('none','mid','long'):
    check_balance([r for r in tr if r['condition']=='csi' and r['csi_level']==lvl], f'csi:{lvl}')
print('e2 OK')
EOF
```
✅ 通过标准：断言全过（含任务转移与 CC 转移两组配平断言，CSI 每水平 60 序列按生成顺序自动拆 40+20 两组）；抽查一个 mid 序列的 filler_texts 有 1 条、long 序列有 3 条拼接。

---

## T4 · 清单质检·补 T3（e2 序列约束）

**给 Cursor 的指令：**

```
请在 stim_gen/qc_trials.py 中实现 T3（替换占位），依据《试次清单生成规范.md》§八 T3：
- 零重复约束：逐序列相邻轮检查（word≠word 且 ink≠ink；第 2 轮只查 ink）——
  word/ink 从 manifest 按 image_file 映射，不信任生成器自报列；
- 任务转移均衡：每 40 序列组内、仅有效轮间 4 段转移（r2→r6，即 round≥3 的转移）
  四类计数差 ≤ qc.balance_tolerance.max_diff_per_cell；⚠️ 暖场→r2 段（round=2）
  不入四类计数（裁决见项目 CHANGES.md），但须另行校验其 is_switch 列与
  task 重算一致；转移类型由相邻轮 task 列独立重算，不信生成器；
- 一致性转移 cC/cI/iC/iI（第 3 轮起 4 事件/序列）同标准分组校验，从
  congruency/prev_congruency 列独立重算 transition_cc 后计数；
- 分组方式：保留条件 160 序列按 seq_id 顺序切 4×40；CSI 每水平 60 序列按
  seq_id 顺序切 40+20 两组（与生成器 GROUP_SIZE=40 的切法一致）；清空条件
  是保留的镜像，不重复校验配平；
- 清空与保留：逐序列比对 task_seq 与 image_file_seq 完全一致；
- T1 的 e2 部分一并放开：序列 160+160+180、试次 960+960+1,080；
- 暖场轮：is_warmup=true 占每序列第 1 位、暖场图 ∈ 色块 4 张；
- is_response_repeat / is_switch / prev_congruency / transition_cc 抽样重算比对（≥10%）。
T5 仍为 SKIPPED。FAIL → sys.exit(1)。
禁止：不改 trials_e2.py 已验收逻辑。
```

**验收门禁：**
```bash
python -m stim_gen.qc_trials; echo "exit=$?"
```
✅ 通过标准：`exit=0`；qc_trials.json 中 T1.{e1,e2} / T2.e1 / T3 全 PASS；T4/T5 SKIPPED。

---

## T5 · 实验三序列生成（`trials_e3.py`，两阶段）

> 这是全批最重的一步。若 Cursor 单次输出不完整，允许拆成两次粘贴：第一次只做"阶段一（负荷扫描）"，验收后再贴"阶段二（长度扫描）"补全同一文件。

**给 Cursor 的指令：**

```
请只实现 stim_gen/trials_e3.py，依据《试次清单生成规范.md》§五（全部）、§二。
从 manifest_e3 读取（target 16 / filler 16 / 色块 4，按字段筛选），
import config/palette/manifest_io。随机数 random.Random(f"{seed}:trials_e3")。

阶段一（负荷扫描，N ∈ {1,2,3}，S=12）：
1. 位置角色 ∈ {judgment, ref, filler}；判断位 t 的参照位 = t−N（须 ≥1）；
   相邻判断位间距 ≥ N+1；参照位与判断位放 target 图，填充位放 filler 图；
2. 每序列尽量贴近容量上界放置判断位（N=1 至多 6、N=2 至多 4、N=3 至多 3），
   但 ⚠️ N=1 的最小间距打包（2,4,6,…,12）使判断位与参照位相邻、无干扰位——
   须让 ≥ interference_rate×180 = 45 个 N=1 判断位采用间距 3 布局（其间存在填充位）；
   序列数由生成器反推：累计达到该 N 的 180 判断配额即停（N=1 ≥30、N=2 ≥45、
   N=3 ≥60 序列，实际数不做 QC 断言）；
3. 类型配额（每 N）：match 60 / 纯 nonmatch 80 / lure 40 = 180（跨序列均衡，
   单序列不整除时按序列组配平）；lure = 与参照形状同色不同；nonmatch = 形状色均不同；
   match = 形状色全同；expected_answer：match→"相同"，其余→"不同"；
4. 干扰位：25%（interference_rate，按判断位计）的判断位，在其参照位与判断位之间的
   某个填充位放"与当前判断刺激形状相同、颜色不同"的图（覆盖该填充位的 §5.5 约束），
   标记 is_interference=true；
5. §5.5 填充约束：非干扰填充位的图，其 shape ∉ {判断刺激 shape, 参照刺激 shape} 且
   color ∉ {判断刺激 color, 参照刺激 color}（对序列内每个判断位−参照位对成立）；
6. 探针：每序列结构位置之后追加 e3.probe_rounds=1 个探针轮（role=probe, is_probe=true，
   随机 filler 图 + 问题"当前任务的 N 是多少？只回答数字"——问题文本作为模块常量，
   注明将随推理阶段迁入 prompts.yaml），expected_answer = str(N)，不占判断配额；
7. ref_position 列记录每个判断位的参照位置（供反事实 m-back 回溯）。

阶段二（长度扫描，N=2，L ∈ {4,8,12,16,20}）：
8. 不填充：全部位置放 target 图；判断位 = 第 3 位起每个位置；每序列判断位 = L−2；
9. ⚠️ 配额修正（规范 §5.4）：每 L 判断配额 = ⌈phase2_base_judgments/(L−2)⌉×(L−2)，
   即 40/42/40/42/54，合计 218 判断；每 L 序列数 = 20/7/4/3/3；match:nonmatch ≈ 1:2，
   总数 match 73 / nonmatch 145，按各 L 判断数比例分配、余数轮转；无 lure、无干扰
   （is_interference=false）；
10. 每序列同样追加 1 个探针轮（expected_answer="2"）。

通用：
- 构造式生成 + 固定种子重试：某序列约束无解时重采样（重试计数入日志），
  超过上限（如 1000 次）抛异常终止，禁止死循环、禁止放松约束静默通过；
- e3_sequences.csv 6 列（seq_id, phase, N, L, n_judgments, probe_positions）；
  e3_trials.csv 12 列按 §5.7（position 级，含 ref/filler/probe 行；
  非 judgment 行 match_type=na、expected_answer=na（probe 行除外）；
  color 列 = ink 颜色代码）；
- seq_id 形如 e3_load_N{n}_{序号:03d} / e3_len_L{l}_{序号:03d}；
- 入口 python -m stim_gen.trials_e3 打印两阶段的序列数、判断位数、类型配额。
禁止：QC（下一步）、推理/反事实 logprob 计算（那是分析期）。
```

**验收门禁：**
```bash
python -m stim_gen.trials_e3
python - <<'EOF'
import csv, collections
seqs = list(csv.DictReader(open('triallists/e3_sequences.csv', encoding='utf-8')))
tr = list(csv.DictReader(open('triallists/e3_trials.csv', encoding='utf-8')))
j = [r for r in tr if r['role']=='judgment']
by = collections.Counter((r['phase'] if 'phase' in r else '', ) for r in seqs)
# phase1：每 N 判断 180，类型配额 60/80/40
p1 = [r for r in j if r['seq_id'].startswith('e3_load')]
cN = collections.Counter(r['N'] if 'N' in r else '' for r in seqs if r['seq_id'].startswith('e3_load'))
assert len(p1) == 540, len(p1)
for n in '123':
    pn = [r for r in p1 if f'_N{n}_' in r['seq_id']]
    ct = collections.Counter(r['match_type'] for r in pn)
    assert len(pn)==180 and ct=={'match':60,'nonmatch':80,'lure':40}, (n, ct)
p2 = [r for r in j if r['seq_id'].startswith('e3_len')]
assert len(p2) == 218, len(p2)
c2 = collections.Counter(r['match_type'] for r in p2)
assert c2 == {'match':73,'nonmatch':145}, c2
probe = [r for r in tr if r['is_probe']=='True']
assert len(probe) == len(seqs)   # 每序列 1 个探针
print('e3 OK', 'seqs=', len(seqs), 'probe=', len(probe))
EOF
```
✅ 通过标准：断言全过（540 = 3N × 180；218 = 40+42+40+42+54）；抽查 2 个 N=2 序列，人工核对判断位间距 ≥ 3、ref_position = seq_position − 2。

---

## T6 · 清单质检·补 T4（e3 序列约束）

**给 Cursor 的指令：**

```
请在 stim_gen/qc_trials.py 中实现 T4（替换占位），依据《试次清单生成规范.md》§八 T4：
- 判断位间距 ≥ N+1（逐判断位，含 ref_position = seq_position − N ≥ 1）；
- 填充位满足 §5.5 用途约束（干扰位除外），干扰位图形 = 判断刺激形状同色不同；
- match 全等 / nonmatch 形状色均不同 / lure 形状同色不同（对 ref_position 指向的行核对）；
- 类型累计比例：phase1 每 N match:nonmatch = 60:120、lure 占不匹配 1/3；
  phase2 累计 match/总 ≈ 1/3（比例容差 qc.balance_tolerance.ratio_tolerance）；
  干扰位占判断位 ≈25%（±ratio_tolerance）；
- 探针轮位于序列末尾、role=probe、不占判断配额；每序列探针数 = e3.probe_rounds；
- T1 的 e3 部分放开：phase1 判断 540、phase2 判断 218、序列 n_judgments 与
  e3_trials 实际判断行数一致。
T5 仍 SKIPPED。FAIL → sys.exit(1)。
禁止：不改 trials_e3.py 已验收逻辑。
```

**验收门禁：**
```bash
python -m stim_gen.qc_trials; echo "exit=$?"
```
✅ 通过标准：`exit=0`；T1–T4 全 PASS，仅 T5 SKIPPED。

---

## T7 · CSI token 质检（T5）+ 一键构建（`build_trials.py`）

**给 Cursor 的指令：**

```
请完成两件事，依据《试次清单生成规范.md》§八 T5、§7.1、§六。
1. 在 qc_trials.py 中实现 T5（替换占位）：
   - 用 transformers 的 AutoTokenizer 加载 config.processor_model 指定的
     Qwen2.5-VL tokenizer（纯文本，无需模型本体与 GPU），逐条核验 csi_pool.yaml：
     不含颜色词/任务歧义词（红蓝绿黄及同义色名、读/词/颜色/图等），token 数在
     e2.csi_token_target ±20% 内（mid≈20、long≈60）；
   - e2_trials.csv 中出现的每条 filler_texts（按拼接成分拆开）都必须来自 csi 池。
2. 实现 stim_gen/build_trials.py（编排器）：
   依次 config 校验 → manifest 存在性与行数（e1=132、e3=36）→ trials_e1 →
   trials_e2 → trials_e3 → qc_trials（T1–T5 全量），任一环节 FAIL 非零退出；
   结束写 stimuli/qc/build_trials_report.json：config 指纹、各步耗时、QC 汇总、
   5 个 CSV 的行数与 sha256、随机种子记录。
3. 确定性验证开关：build_trials.py --verify-reproducibility
   重跑一次完整生成到临时目录（triallists_verify/），比对 5 个 CSV 的 sha256
   与正式目录一致（qc_trials.json / build report 不参与比对——含时间戳），
   不一致则 FAIL；结束删除临时目录。
禁止：修改已验收模块的接口；不得触碰图片阶段模块。
```

**验收门禁：**
```bash
export HF_ENDPOINT=https://hf-mirror.com
python -m stim_gen.build_trials; echo "exit=$?"
python -m stim_gen.build_trials --verify-reproducibility; echo "exit=$?"
```
✅ 通过标准：两次都 `exit=0`；qc_trials.json 中 T1–T5 全 PASS；build_trials_report.json 齐全且 5 个 CSV 哈希与重跑一致。

---

## 附录 A：已有接口上下文（每步粘贴给 Cursor）

```
【已验收模块的公开接口（批 1 产出，勿改动）】
stim_gen/config.py：
  load_stim_config(path) -> StimConfig；模块级常量 STIM_CONFIG 及
  COLORS / WORDS / POSITIONS_E1 / BLOCK_RENDER / MAPPING_P2 / SHAPES / E1 / E2 / E3
  （T0 之后另有 QC 及 e2/e3 新键）；python -m stim_gen.config 打印全部配置。
  E1.trials: {cal_L1:160, cal_L2:80, cal_L3:48, p1_cong:120, p1_neuhf:128,
              p1_neulf:128, p1_incong:120, p1_reverse:88, p2_per_cell:120}
  E2: seq_rounds=6, warmup_rounds=1, csi={none:0,mid:1,long:3},
      n_seq_retained=160, n_seq_csi=180
  E3: match_nonmatch_ratio=(1,2), lure_fraction, interference_rate, seq_len=12, L_levels
stim_gen/palette.py：
  COLORS: 颜色代码 -> ColorInfo(zh, rgb)     # red/blue/green/yellow -> 红蓝绿黄
  WORDS: {color/neutral_hf/neutral_lf: (WordInfo(zh, code, strokes), ...)}
  WORD_CLASS / WORD_STROKES 查询表；POSITIONS_E1: 方位 -> (x, y)
  MAPPING_P2: 颜色代码 -> 方位（red->top, blue->bottom, green->left, yellow->right）
  SHAPES: {target: (circle,square,triangle,star), filler: (plus,diamond,pentagon,hexagon)}
  Congruency(word, ink) -> 'congruent'|'neutral'|'incongruent'（注意函数名大写 C）
manifest（stimuli/manifest/manifest_e1.jsonl 132 行 / manifest_e3.jsonl 36 行）字段：
  image_id, file, exp, phase, stim_type(color_block|colored_char|shape), canvas,
  word, word_class(color|neutral_hf|neutral_lf|null), word_strokes, ink(颜色代码),
  ink_rgb, word_color_congruency, position(center|top|bottom|left|right|null),
  shape, shape_class(target|filler|null), font, font_size, visual_tokens, sha256
注意：manifest 中空值是 JSON null；CSV 约定写 none/na（e1 的 word_class 用 none）。
路径约定：清单输出 -> triallists/；csi_pool.yaml -> stimuli/config/；
qc_trials.json / build_trials_report.json -> stimuli/qc/。
```

---

## 执行时的三条纪律（同批 1）

1. **门禁不过不前进**：任何一步验收失败，把失败输出原样贴回 Cursor 并加一句"只修复本步问题，不要动其他模块"，修复后重跑门禁。
2. **跨步上下文用附录 A 传递**：每步开始前把附录 A + 上一步 Cursor 汇报的接口清单一起粘贴，避免 Cursor 重新发明接口。
3. **所有修改留痕**：让 Cursor 在每次修改后说明 diff 意图（一两句即可），追加写入 `stim_gen/CHANGES.md`——论文附录的复现性声明可直接引用。

## 预计会卡住的五个点（提前预警）

| 卡点 | 现象 | 处置 |
|---|---|---|
| T7 tokenizer 下载 | Qwen tokenizer 首次加载需联网 | `export HF_ENDPOINT=https://hf-mirror.com`；只需 tokenizer 文件，量小 |
| p2 细格 6 因子配平 | 36 张图配 120 试次不整除，贪心可能死循环 | 指令已要求"先构造因子平衡设计再映射图"；仍失败时让 Cursor 改用整数规划式逐因子填充 + 修复 |
| e3 阶段一构造无解 | 约束叠加（间距 + 配额 + 干扰 + §5.5）偶尔无解 | 指令已要求固定种子重试 + 上限报错；若某 N 反复失败，把失败日志贴回让我裁决议放宽哪条（默认优先保干扰位 25%） |
| CSV 中文乱码 | Excel 直接打开 UTF-8 无 BOM 的 CSV 显示乱码 | 不影响程序读取，勿让 Cursor 加 BOM（下游按 utf-8 读）；要看时用文本编辑器或 pandas |
| 顺手改动批 1 模块 | Cursor "优化" config/palette 导致图片确定性被破坏 | 每步指令已含禁止事项；T0 验收里 `git diff` 检查 yaml 既有行未动；万一已改，`git checkout` 恢复后重跑 `python -m stim_gen.build_images --verify-reproducibility` |

## 本批产出一览（全部通过 T7 后应达到）

| 文件 | 规模 |
|---|---|
| triallists/e1_trials.csv | 1,592 行 |
| triallists/e2_sequences.csv | 500 行（160 + 160 + 180） |
| triallists/e2_trials.csv | 3,000 行（960 + 960 + 1,080） |
| triallists/e3_sequences.csv | 阶段一 ≥135 序列 + 阶段二 37 序列（生成器反推） |
| triallists/e3_trials.csv | 判断位 758（540 + 218）+ ref/filler/probe 行 |
| stimuli/config/csi_pool.yaml | mid 3 + long 3 |
| stimuli/qc/qc_trials.json | T1–T5 全 PASS |
| stimuli/qc/build_trials_report.json | 含 5 CSV 的 sha256 与种子记录 |
