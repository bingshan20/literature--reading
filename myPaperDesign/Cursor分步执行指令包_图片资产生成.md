# Cursor 分步执行指令包：图片资产生成（批 1）

> **用途**：把《图片资产生成规范.md》§十 的单条大指令拆成 **8 步**，每步一条可直接粘贴给 Cursor 的指令 + 一个**验收门禁**（运行命令 + 通过标准）。通过当前门禁前不要进入下一步。
> **总原则**：
> 1. 每步指令开头都告诉 Cursor"只实现本步内容，不要创建/修改本步之外的文件"——防止它一口气把后面几步也写了；
> 2. 每步都给一个可运行的验收命令，你亲手跑，看输出，不依赖 Cursor 自述"已完成"；
> 3. 每步结束时让 Cursor 汇报"创建了哪些文件、每个文件的公开接口"，下一步指令把这个接口清单粘回去作为上下文——这样即使跨会话也不丢上下文；
> 4. 后续步骤发现问题只允许**最小修复**，禁止顺手重构已验收的模块。

---

## 拆分总览

| 步 | 产出 | 验收门禁 | 对应规范章节 |
|---|---|---|---|
| P0 | 环境与骨架（目录、字体、依赖） | 目录树 + 字体文件 SHA256 | §2.4 §2.5 |
| P1 | `stim_config.yaml` + `config.py` | 冒烟脚本打印全部键值 | §7.2 §一 |
| P2 | `palette.py` | 冒烟脚本核对常量 | §2.2 §2.3 §3.1 §5.1 §5.2 |
| P3 | `render.py`（超采样渲染内核） | 单张测试图人工查看 + 出界断言 | §2.1 §2.4 §3.4 §5.1 |
| P4 | `gen_e1.py`（132 张 + manifest_e1） | 文件数/命名/manifest 行数 | §三 §六 §2.6 |
| P5 | `qc_images.py` **首批（I1–I5、I7）**，先只检实验一 | QC 全 PASS | §八 |
| P6 | `gen_e3.py`（36 张 + manifest_e3） | 文件数/命名/manifest 行数 | §五 §六 §2.6 |
| P7 | `qc_images.py` 补 **I6（视觉 token 锁定）** + `build_images.py` 一键构建 | 全量 I1–I7 PASS + 确定性重跑哈希一致 | §八 §六 §2.1 §7.1 |

> 为什么 qc 拆两截：I1–I5/I7 纯 PIL 即可运行，先用它把 132 张实验一图片验证掉（规范要求的门禁）；I6 需要 Qwen processor（transformers + 模型下载），环境和耗时都不一样，放最后单独跑，失败排查面最小。
> 为什么 build_images.py 放最后：它是"编排器"，必须等所有被编排者存在且验收通过后才有意义。

---

## P0 · 环境与骨架

**给 Cursor 的指令：**

```
请只做环境与目录骨架准备，不要写任何业务代码。

依据《图片资产生成规范.md》§2.4、§2.5：
1. 创建目录结构（空目录即可，用 .gitkeep 占位）：
   stimuli/config/  stimuli/fonts/  stimuli/exp1/{cal,phase1,phase2}
   stimuli/exp3/{cal,targets,fillers}  stimuli/manifest/  stimuli/qc/
   stim_gen/
2. 字体：下载 Noto Sans SC Bold（OFL 协议）的 .otf 放入 stimuli/fonts/NotoSansSC-Bold.otf，
   计算其 SHA256 并写入 stimuli/fonts/FONT_SHA256.txt。
   注意：这一步可以只生成下载脚本 scripts/fetch_font.sh（curl 下载 + sha256sum），
   由我手动执行，如果你无法直接联网下载。
3. 创建 requirements.txt：pillow、numpy、pyyaml、transformers（I6 质检需要）、torch。
4. 完成后输出 stimuli/ 的目录树供我确认。
禁止事项：本步不得创建 stim_config.yaml、不得写任何 .py 文件。
```

**验收门禁（你手动执行）：**
```bash
find stimuli -type d | sort          # 目录与 §2.5 一致
cat stimuli/fonts/FONT_SHA256.txt    # 有哈希值
shasum -a 256 stimuli/fonts/NotoSansSC-Bold.otf   # 与文件内一致
```
✅ 通过标准：目录树齐全、字体文件存在且哈希对得上。

---

## P1 · 配置加载（`stim_config.yaml` + `config.py`）

**给 Cursor 的指令：**

```
请只实现配置层，依据《图片资产生成规范.md》§7.2 与 §一。

1. 创建 stimuli/config/stim_config.yaml，内容严格照抄规范 §7.2 的 yaml
   （seed / canvas / supersample / background / font / colors / words /
    positions_e1 / block_render / mapping_p2 / shapes / e1 / e2 / e3 全部键）。
2. 实现 stim_gen/config.py：
   - 读取该 yaml，导出强类型常量（dataclass 或 FrozenDict 均可）；
   - 全量加载所有键（mapping_p2、e1.trials、e2、e3 是给后续试次阶段用的，
     config.py 必须能导出它们，但本阶段的其他模块不得读取这些键）；
   - 加载时做完整性校验：任何键缺失或类型不对 → 抛异常并指明缺哪个键；
   - 不含任何业务逻辑、不含魔法数字、不硬编码任何本应在 yaml 里的值。
3. 写一个冒烟入口：python -m stim_gen.config 直接打印全部加载结果。
完成后汇报：创建了哪些文件、config.py 导出的公开接口（类/常量名清单）。
禁止事项：不得创建 palette.py / render.py 等其他模块。
```

**验收门禁：**
```bash
python -m stim_gen.config
```
✅ 通过标准：无异常，打印包含 `canvas: {e1: 448, e3: 224}`、`block_render: inset`、`e1.trials.p1_reverse: 88` 等；故意删掉 yaml 里一个键再跑，应报"缺键"错误（测完恢复）。

---

## P2 · 调色板常量（`palette.py`）

**给 Cursor 的指令：**

```
请只实现 stim_gen/palette.py，依据《图片资产生成规范.md》§2.2（颜色）、
§2.3（字符集与笔画数）、§3.1（方位坐标）、§5.1/§5.2（形状集）。
它只从 stim_gen.config 导入配置，派生以下常量（供图片与后续试次阶段共用）：

- COLORS：颜色代码 → {zh, rgb}（4 色）
- WORDS：{color: [...], neutral_hf: [...], neutral_lf: [...]}，
  每个字带拼音代码（hong/lan/lv/huang、shu/mu/shan/tian、yao/lu/ting/rong）
  和笔画数（红6 蓝13 绿11 黄11；书4 木4 山3 田5；曜18 麓19 汀5 榕14）
- WORD_CLASS / WORD_STROKES 查询表（字 → 类别 / 笔画数）
- POSITIONS_E1：方位代码 → 中心坐标（top[224,112] bottom[224,336]
  left[112,224] right[336,224]），坐标从 config 读不得硬编码
- MAPPING_P2：颜色 → 方位（red→top …，从 config 读）
- SHAPES：{target: [circle,square,triangle,star],
  filler: [plus,diamond,pentagon,hexagon]}
- 字色一致性判定辅助：word 与 ink 的 congruency（congruent/neutral/incongruent）
  ——注意中性字一律 neutral，不是 incongruent

不得实现：序列生成、均衡、expected_answer 计算等任何试次逻辑
（palette 只提供查询常量，不提供行为）。
完成后汇报 palette.py 的公开接口清单。禁止创建其他文件。
```

**验收门禁：**
```bash
python -c "
from stim_gen import palette as p
assert len(p.COLORS)==4 and p.WORD_STROKES['曜']==18
assert p.POSITIONS_E1['top']==(224,112)
assert p.congruency('蓝','red')=='incongruent' and p.congruency('书','red')=='neutral'
print('palette OK')"
```
✅ 通过标准：断言全过（congruency 函数名以 Cursor 实际接口为准，可手动核对输出）。

---

## P3 · 渲染内核（`render.py`）

**给 Cursor 的指令：**

```
请只实现 stim_gen/render.py（实验一/三共用的底层渲染），依据
《图片资产生成规范.md》§2.1（画布/超采样/确定性/出界断言）、
§2.4（字体加载与可渲染断言）、§3.4（inset 色块）、§5.1（形状绘制）。

要求：
1. 所有尺寸/颜色/背景从 config/palette 导入，禁止魔法数字。
2. 4 倍超采样：在 supersample× 的画布上用 ImageDraw 绘制，
   再以 LANCZOS 缩到目标尺寸。超采样倍率从 config 读。
3. 三个渲染函数（接口名可自定，语义如下）：
   a) draw_char(canvas_size, char, color, center)  → 单字图片
      字体从 config.font.path 加载，字号 config.font.char_size，
      center 为字中心坐标；渲染后断言字的包围盒完全在画布内，
      出界抛异常（不是裁剪）。
   b) draw_color_block(canvas_size, color, mode, center=None)
      mode=inset：中央 112×112 色块，中心=center（inset 尺寸按画布 1/4 派生，
      从画布尺寸计算，不要硬编码 112）；
      mode=full：整幅纯色。
   c) draw_shape(canvas_size, shape, color) → 实心几何图形
      circle（直径=画布60%）/ square / triangle（等边顶点朝上）/
      star（五角星一尖朝上）/ plus / diamond / pentagon / hexagon，
      外接尺寸=画布×0.6（比例从 config 或本函数派生常量，注明来源），
      图形中心=画布中心；同样带出界断言。
4. 确定性：提供 get_render_env() 返回
   {pillow版本, python版本, font_sha256, config指纹}，
   供 manifest/构建记录使用。
5. 字体加载时断言所有 12 个字符（含 曜麓汀榕）可渲染
   （font.getmask(c).getbbox() 非空），缺失报错终止。
写一个 python -m stim_gen.render 的冒烟入口：生成 6 张测试图到 /tmp
（彩色字、inset 色块、full 色块、圆形、星形、加号各一张）并列出路径。
禁止创建 gen_e1/gen_e3。
```

**验收门禁：**
```bash
python -m stim_gen.render
open /tmp/render_smoke_*.png   # macOS 逐张查看
```
✅ 通过标准：6 张图肉眼确认——字清晰无锯齿、色块位置正确、形状对称无走样；字体缺失断言可临时删字体路径测试报错（测完恢复）。

---

## P4 · 实验一生成器（`gen_e1.py`）

**给 Cursor 的指令：**

```
请只实现 stim_gen/gen_e1.py，依据《图片资产生成规范.md》§三（全部）、
§2.6（命名语法）、§六（manifest 字段）、§2.7（按组合生成一次一份）。

从 render.py 调用渲染函数，生成 132 张唯一图：
- cal/ 4 张：e1_cal_block_c-{color}.png，整幅纯色（block full 模式）
- phase1/ 48 张：单字居中 (224,224)（坐标来自 palette）
  cong 4（红红/蓝蓝/绿绿/黄黄）+ neuhf 16（书木山田×4色）
  + neulf 16（曜麓汀榕×4色）+ incong 12（4词×3非自身色）
- phase2/ 80 张：刺激中心落四个方位（坐标来自 palette.POSITIONS_E1）
  cong 16（4一致词×4方位）+ block 16（inset 色块×4色×4方位）
  + incong 48（12不一致组合×4方位）
  注意 p2 的 block 图文件名 e1_p2_block_c-{color}_pos-{t|b|l|r}.png 无 w- 段。

manifest：每张图一行写入 stimuli/manifest/manifest_e1.jsonl（132 行），
字段与 §六 完全一致（image_id/file/exp/phase/stim_type/canvas/word/word_class/
word_strokes/ink/ink_rgb/word_color_congruency/position/shape/shape_class/
font/font_size/visual_tokens/sha256）。
- visual_tokens 本阶段写 null（QC I6 阶段回填）；
- sha256 为最终 PNG 文件的哈希；
- position 字段：cal=center、phase1=center、phase2=方位英文全称
  （top/bottom/left/right，文件名里用首字母）；
- 每张图渲染前固定随机种子（config.seed），保证重跑逐字节一致。

写 python -m stim_gen.gen_e1 入口：生成全部图片+manifest，
末尾打印各条件文件计数与总计数。
禁止事项：不实现 QC（qc_images.py 属下一步）；
不生成实验三；不实现任何试次/序列逻辑。
```

**验收门禁：**
```bash
python -m stim_gen.gen_e1
find stimuli/exp1 -name '*.png' | wc -l        # = 132
find stimuli/exp1/cal -name '*.png' | wc -l    # = 4
find stimuli/exp1/phase1 -name '*.png' | wc -l # = 48
find stimuli/exp1/phase2 -name '*.png' | wc -l # = 80
wc -l stimuli/manifest/manifest_e1.jsonl      # = 132
```
✅ 通过标准：计数全部吻合；抽查 2–3 个文件名符合 §2.6 语法；随意打开两张图目检。

---

## P5 · 图片质检·首批（`qc_images.py`：I1–I5、I7，只检实验一）

**给 Cursor 的指令：**

```
请实现 stim_gen/qc_images.py 的第一部分，依据《图片资产生成规范.md》§八。
本步只实现 I1、I2、I3、I4、I5、I7 六项（I6 视觉 token 锁定留到 P7，
先留出函数占位并标记 TODO-P7，运行时跳过并注明 skipped）。

- I1 尺寸/模式：e1 全部图 448×448、RGB
- I2 背景纯色：非刺激区域像素 == config.background（±2 容差）
  实现方式：对每类图定义"背景采样区"（如四角小块），不做全图逐像素
- I3 墨色：色块图（cal、p2-block）采样刺激中心像素 == palette RGB（±2）；
  文字图跳过像素校验（抗锯齿不可行），改为查 manifest 的 ink_rgb
  与 palette 一致
- I4 唯一性：sha256 两两不同（当前 block_render=inset，无豁免；
  若 config 为 full，则 p2-block 跨位置重复需豁免并记录——按规范实现）
- I5 唯一图数：cal 4 + p1 48 + p2 80 = 132，与 §三表格逐条件核对
- I7 人工抽检清单：固定种子抽 10%（≥14 张）输出
  stimuli/qc/manual_check_e1.md：文件路径 + 三项检查勾选栏
  （颜色渲染无偏/文字清晰/无伪影）+ 签名日期栏

输出 stimuli/qc/qc_images.json：{run_time, render_env, I1..I7: 每项
{status: PASS/FAIL/SKIPPED, detail: ...}}；
任何 FAIL → 进程非零退出（sys.exit(1)），并在 detail 里给出失败文件清单。
python -m stim_gen.qc_images 入口先只跑实验一（实验三 P6 后放开）。
禁止：不实现 I6 的实际逻辑；不改 gen_e1/render 已验收代码。
```

**验收门禁：**
```bash
python -m stim_gen.qc_images; echo "exit=$?"
```
✅ 通过标准：`exit=0`，qc_images.json 中 I1–I5、I7 全 PASS（I6=SKIPPED/PENDING）；打开 manual_check_e1.md 逐张目检并签名。**这是规范要求的"gen_e1 通过 QC 才继续"门禁。**

---

## P6 · 实验三生成器（`gen_e3.py`）

**给 Cursor 的指令：**

```
请只实现 stim_gen/gen_e3.py，依据《图片资产生成规范.md》§五（全部）、
§2.6（命名）、§六（manifest）。

从 render.draw_shape / draw_color_block 生成 36 张唯一图（画布 224，从 config 读）：
- targets/ 16 张：e3_t_shape-{shape}_c-{color}.png
  4 目标形状 × 4 色
- fillers/ 16 张：e3_f_shape-{shape}_c-{color}.png
  4 填充形状 × 4 色
- cal/ 4 张：e3_cal_block_c-{color}.png，整幅纯色（full 模式）

manifest_e3.jsonl（36 行），字段同 §六：
- exp=3，phase=null，stim_type：shape 或 color_block
- shape/shape_class：target|filler（色块为 null）
- word/word_class/word_strokes/word_color_congruency/position 均为 null
- visual_tokens=null（P7 回填），sha256 同前
确定性同 P4（固定种子）。

python -m stim_gen.gen_e3 入口打印各目录计数与总数。
再放开 qc_images.py 对实验三的 I1–I5/I7 检查
（尺寸应 224×224；唯一图数 target16+filler16+cal4=36）。
禁止：试次序列/lure 规则等任何下游逻辑（那是试次阶段的事）。
```

**验收门禁：**
```bash
python -m stim_gen.gen_e3
find stimuli/exp3 -name '*.png' | wc -l   # = 36
wc -l stimuli/manifest/manifest_e3.jsonl # = 36
python -m stim_gen.qc_images; echo "exit=$?"   # e1+e3 均 PASS（I6 仍 SKIPPED）
```
✅ 通过标准：计数与 QC 全过；目检星形/五边形/六边形无变形（超采样生效）。

---

## P7 · 视觉 token 锁定（I6）+ 一键构建（`build_images.py`）

**给 Cursor 的指令：**

```
请完成两件事，依据《图片资产生成规范.md》§八 I6、§六、§7.1、§2.1。

1. 在 qc_images.py 中实现 I6（替换 P5 的占位）：
   - 用 Qwen2.5-VL 的 processor（transformers，AutoProcessor，
     模型名做成 config 或 CLI 参数，默认 Qwen/Qwen2.5-VL-7B-Instruct）
     加载图片，min_pixels=max_pixels=画布像素数（448²=200704、224²=50176），
     实测每张图的视觉 token 数；
   - 判定：同一实验内所有图的 visual_tokens 完全相等，否则 FAIL；
   - 通过后将实测值回填两个 manifest 的 visual_tokens 字段并重写 jsonl；
   - 处理器只在 CPU 上跑（不需要加载模型本体，processor 即可）。
2. 实现 stim_gen/build_images.py（编排器）：
   依次执行 config 校验 → gen_e1 → gen_e3 → qc_images(I1–I7 全量)，
   任一环节 FAIL 即非零退出；
   结束时写 stimuli/qc/build_report.json：render_env（Pillow 版本/
   python 版本/字体 SHA256/config 指纹）、各步耗时、QC 汇总、
   两个 manifest 的行数与全部 sha256 摘要。
3. 确定性验证开关：build_images.py --verify-reproducibility
   重跑一次完整生成到临时目录，比对全部 168 张图 sha256 与正式目录一致，
   不一致则 FAIL。
禁止：修改已验收模块的接口（I6 需要改 manifest 写入时，只允许通过
qc_images.py 的回填路径，不改 gen_* 的行为）。
```

**验收门禁：**
```bash
export HF_ENDPOINT=https://hf-mirror.com
python -m stim_gen.build_images; echo "exit=$?"
python -m stim_gen.build_images --verify-reproducibility; echo "exit=$?"
```
✅ 通过标准：两次都 `exit=0`；qc_images.json 中 I1–I7 全 PASS；manifest 中 visual_tokens：e1 全部同一值（预期 256，448²/784）、e3 全部同一值（预期 64，224²/784）；build_report.json 内容齐全。

---

## 执行时的三条纪律

1. **门禁不过不前进**：任何一步验收失败，把失败输出原样贴回 Cursor 并加一句"只修复本步问题，不要动其他模块"，修复后重跑门禁。
2. **跨步上下文用"接口清单"传递**：每步完成后让 Cursor 输出公开接口清单（P1、P2 指令里已内置），下一步开始前粘贴上一份清单，避免 Cursor 重新发明接口。
3. **所有修改留痕**：让 Cursor 在每次修改后说明 diff 意图（一两句即可），写入 `stim_gen/CHANGES.md` 追加记录——论文附录的复现性声明可以直接引用。

## 预计会卡住的三个点（提前预警）

| 卡点 | 现象 | 处置 |
|---|---|---|
| I6 模型下载 | Qwen processor 首次加载需下载 tokenizer/配置（约几百 MB） | 提前在有网环境跑一次；或用 HF_ENDPOINT 镜像；processor 加载不需要 GPU |
| 字体下载 | Noto Sans SC 官方地址偶尔 403 | 改用 google/fonts 仓库 raw 直链，P0 的 fetch_font.sh 里就写两个备选源 |
| I2 背景±2 容差误报 | JPEG 无损 PNG 一般不会，但 full 纯色图采样区选择不当会碰到色块 | 让 Cursor 把采样区固定为"四角 32×32 中心点"，与刺激区域无重叠 |
