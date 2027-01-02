# 模型卡：`lince-ime-models`

**中文** | [English](MODEL_CARD_en.md)

轻量级、**非 LLM** 的中文输入法端侧神经交叉编码器（Cross-Encoder）重排器。在零泄漏公开语料上通过列表级知识蒸馏微调，并经单字词表裁剪与动态 INT8 量化导出为 ONNX。

> **当前推荐**：下方 [v2.2.0 `arm_general_u1_kl`（U1 纯 C++ 字符 GRU）](#v220-arm_general_u1_klp1d-v4字符-gru-成品) 为当前 Latest Release。前半部分保留 [v1.0.0 Release](https://github.com/LIPiston/lince-ime-models/releases/tag/v1.0.0) 中保持不变的稳定交叉编码器包说明。

## 模型变体

| 模型 ID | 基础模型 | 许可 | 量化方式 | 词表裁剪 | 压缩包体积 | `model.onnx` 体积 |
| --- | --- | --- | --- | --- | --- | --- |
| `bge-small-zh-v15` ★ | `BAAI/bge-small-zh-v1.5` | **MIT** | `INT8-full`（MatMul + Gemm + Gather） | `21,128 -> 5,483` | `13,557,120` B (12.93 MB) | `16,025,051` B |
| `minirbt-h256` ★ | `hfl/minirbt-h256` | **Apache-2.0** | `INT8`（MatMul + Gemm） | `21,128 -> 5,483` | `10,140,456` B (9.67 MB) | `11,251,564` B |
| `minirbt-h288` | `hfl/minirbt-h288` | **Apache-2.0** | `INT8-full`（MatMul + Gemm + Gather） | `21,128 -> 5,483` | `6,816,663` B (6.50 MB) | `8,111,503` B |
| `hfl-rbt3` | `hfl/rbt3` | **Apache-2.0** | `INT8-full`（MatMul + Gemm + Gather） | `21,128 -> 5,483` | `22,360,832` B (21.32 MB) | `26,201,294` B |

完整 SHA-256 校验值见 [models/manifest.json](models/manifest.json)。

## 适用场景

- 端侧中文输入法（如 `librime` / Android）的**同字长同音候选词重排**。
- 可作为按需下载的可选增强包，推荐叠加在轻量静态 `LCP1` 精确词对表之后使用。
- 严格**非生成式模型 / 非 LLM**，所有推理均在本地离线完成，不上传任何用户输入文本。

## 训练数据与零泄漏协议

严格仅使用训练集/开发集，确保零测试集/验证集/验收集泄漏：

1. **AISHELL-1 自定义说话人池**（本地历史名 `dev`，非官方 dev；OpenSLR SLR33，Apache-2.0）：排除验收说话人（`sha256(speaker)%100 < 20`）。
2. **KdConv `train`**（`film` / `music` / `travel` `train.json`，Apache-2.0）。
3. **CrossWOZ `train`**（`train.json`，Apache-2.0）。
4. **内部 `train-tune` 验证切分**：从训练池内部确定性切分 5%（`sha256("neural-tune:" + source_group)%100 < 5`），用于早停与检查点选择。
5. **蒸馏规模**：`184,527` 组实证同音竞争组 + `150,000` 组由离线桌面 GPU 运行 `Qwen/Qwen2.5-1.5B`（Apache-2.0，仅作离线教师，不随包分发）生成的软标签。
6. **词表裁剪**：保留特殊 token、可打印 ASCII、常用中文标点及 `rime/rime-lince` `cn_dicts/{base,ext}.dict.yaml` 中出现的单字（`21,128 -> 5,483`）。

## 评测结果

### 准确率 — 900 例真实 `librime` Top-5 基准

由 `AISHELL-1`（300）+ `KdConv+CrossWOZ test`（300）+ `KdConv-dev+CrossWOZ-val`（300）组成，理论 Top-5 上限为 `894/900`。

| 配置 | Top-1 准确率 | 相对上一层变化 |
| --- | --- | --- |
| 基线 Rime | `704/900` (`78.22%`) | — |
| 静态 `LCP1` | `802/900` (`89.11%`) | `+98/-0`（vs 基线） |
| `LCP1` + `bge-small-zh-v15`（`m>=1.0`） | `843/900` (`93.67%`) | `+45/-4`（vs `LCP1`） |
| `LCP1` + `bge-small-zh-v15`（`m>=2.0`，默认） | `838/900` (`93.11%`) | `+37/-1`（vs `LCP1`） |
| `LCP1` + `bge-small-zh-v15`（`m>=4.0`） | `822/900` (`91.33%`) | `+20/-0`（vs `LCP1`） |
| `LCP1` + `minirbt-h256`（`m>=2.0`，默认） | `829/900` (`92.11%`) | `+30/-3`（vs `LCP1`） |
| `LCP1` + `minirbt-h256`（`m>=3.0`） | `821/900` (`91.22%`) | `+20/-1`（vs `LCP1`） |

### 端侧延迟与内存（ARM64 真机实测）

使用 [bench/ort_mobile_bench.cpp](bench/ort_mobile_bench.cpp) 在 **OnePlus 7（GM1901，骁龙 855，`arm64-v8a`）**、ONNX Runtime `1.21.0`、`batch=5`、`seq=10` 下测得：

| 模型 | 冷加载 | `p50`（1T） | `p50`（2T） | `p50`（4T） | 1T CPU | RSS 增量 |
| --- | --- | --- | --- | --- | --- | --- |
| `bge-small-zh-v15`（`INT8-full`） | `163–167 ms` | `15.7 ms` | `9.8 ms` | `6.4 ms` | `15.5 ms` | `+47.5 MB` |
| `minirbt-h256`（`INT8`） | `192–237 ms` | `8.6 ms` | `6.5 ms` | `5.0 ms` | `8.5 ms` | `+36.0 MB` |

其余已训练候选模型（`minirbt-h288`、`hfl/rbt3`、`uer/chinese_roberta_L-2_H-128`、`uer/chinese_roberta_L-4_H-256`、`uer/chinese_roberta_L-4_H-512`）、离线 `Qwen2.5` 教师评测、ONNX 量化对比及全部 36 组 GM1901 原始测速记录均归档在 [results/](results/)。请注意：`uer/*` 仓库未在 Hugging Face 显式声明 license，**不建议**对外分发其衍生权重。

## 局限性与按需使用建议

- **此类模型必须按需使用，不建议默认全局常驻重排**：在 `rime-lince-android` 的真实日用复盘中，当底座已启用 `qwen-zh-hans.gram` + `translator/contextual_suggestions: true` 并采用 2～4 字分节上屏打法时，离线 Top-1 收益大部分已被解码期语法模型消化；若无条件对每次击键介入重排，反而会因候选抖动、误杀高频虚词/骨架词以及异步翻位带来负体感。
- 建议仅在**低置信度平局、跨句长程主题消歧或纠错分支**按需触发；1～2 字短词、高频词与高置信度解码结果应直接 bypass。
- 接入时务必保持**同字长候选词比较**（建议按 Unicode 码点长度对齐），避免异构候选池中的长度偏置干扰打分。
- 建议使用保守阈值（默认 `bestScore - top1Score >= 2.0` 或更高），平局时保持输入法原顺序；并配合硬超时熔断，避免在候选渲染后异步抢位。
- 词表已裁剪为覆盖 `rime/rime-lince` 词典、ASCII 与常用中文标点的单字，生僻字/未登录字映射到 `[UNK]=1`。
- 评测基准主要覆盖简体中文语音转写与多轮对话领域；特定行业术语、网络俚语或中英混输场景下的表现可能有所不同。

## v2.2.0 `arm_general_u1_kl`（P1D-v4）字符 GRU 成品

[v2.2.0](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.2.0)（当前 Latest）
发布 `P1D-v4` 冻结选定的 `arm_general_u1_kl` GRU256 INT8 成品；完整报告见
[`lm/reports/U1_V4_REPORT_2027-01-02.md`](lm/reports/U1_V4_REPORT_2027-01-02.md)。

### 变体与文件

| 模型 ID | 架构 | 许可 | 量化 | 字符映射 | 附件 | 体积 | SHA-256 |
| --- | --- | --- | --- | --- | --- | ---: | --- |
| `arm_general_u1_kl`（`RLU1`，纯 C++，零 ORT） | 3 层字符 GRU，hidden 256，BOS=2 | **Apache-2.0** | 投影 INT8 frontier | `5,483`（5 特殊 + 5,478 字符） | `u1-lm.bin` | `4,151,924` B | `4ca5ee2d8e2b9c6e5f09e3dce394b7dc05561edfa588a515795c557df6c71b9d` |
| 同上 | 同上 | **Apache-2.0** | 动态 INT8（ORT per-channel QInt8 MatMul/Gemm/Gather） | 同上 | `arm_general_u1_kl-gru256-int8-onnx-v2.2.0.zip` | `7,242,461` B | `e22dde015ab912aec8dea0cfd2bfc4184ffb31b8bc977f39354895d98834265f` |

- `u1-lm.bin.manifest.json`（`1,446` B，SHA-256 `82a4229c427d9c242cbaa88f514c0ab23b658951388cced878be0be9ba173b10`）：`hidden=256`、`layers=3`、`vocab=5483`、`input_dim=768`、`embedding_zero_point=129`、`embedding_scale=0.03387279435992241`、`vocab_entries=5478`、`payload_checksum=0xfb6592b7a5ff6583`。
- ONNX 包内含 `step-int8.onnx`（`4,105,309` B，SHA-256 `71a10d7b09696feab4ea1d9514039bc4dd8451753faa83904f75ec0ea1dd812d`）、`graphs/` 四图（`input-projection`、`core-projected`、`frontier-quant`、`batched-head-softmax`）、`vocab-pruned.txt`（`21,808` B，SHA-256 `79996a129ce4a666c93003baaa6a90585f7fa6961987c5b40947d9dac3b955eb`）、`export.json`、`LICENSE`、`NOTICE.md`、内层 `SHA256SUMS`。`export.json`：`width=256`、`cell_max_abs_error=7.62939453125e-06`、`source_checkpoint_sha256=354c886204238ff555e3da87a4a3056b55cf3256cc03b051200b827a4b4af883`、`torch 2.11.0+cu128`、`ort 1.32.0`、`initializer_copies_verified=31`；`step-fp32.onnx`（`16,002,063` B）不随包分发。
- 外层 `SHA256SUMS`（`278` B）覆盖以上 3 个附件。

### 用途与接入

- 对输入法**已经生成**的候选集计算字符序列分数（`log P(candidate | context)`），用于上下文消歧与低置信度补强；不是聊天模型、候选生成器、Rime `.gram` 或 APK；保留现有 `qwen-zh-hans.gram`。
- 自 `rime-lince-android` **0.3.5**（提交 `d14224079`）起，`u1-lm.bin` 已内置于 APK 的 `assets/bundled/scored-lm/u1-lm.bin`，随 `auto_correction` 自动纠错开关按需解压至应用私有路径 `files/scored-lm/u1-lm.bin`（不存在 `u3-lm`；`0.3.4` 及更早版本未内置）。模型缺失、超过 20 ms 预算或非法 UTF-8 时整批原子回退 legacy `.gram` 总分。
- 纯 C++ 运行时 `scored-lm.cpp`（`-O3 -ffp-contract=off`，ARM64 `asimddp` dotprod 路径 + NEON/标量回退）**不需要 ONNX Runtime**；已随 `rime-lince-android` **0.3.4 / 0.3.5** 内置（**0.3.5** 起将 `scored_lattice_enabled` 合入 `auto_correction` 自动纠错开关；初始 Debug 集成提交为 `a5154ef13`）。

### 训练数据与来源

模型从本项目 v2.1.0 自训练 GRU256 检查点热启动；无 MiniRBT/Qwen 预训练参数，未消费失败 D 标签。

| 来源 | 用途 / 行数 | 许可 | 来源核对 |
| --- | --- | --- | --- |
| `wikimedia/wikipedia` `20231101.zh` | 通用：train 10,000 + CE 9,760；tune 600；blind 500 句 | CC-BY-SA-3.0 / GFDL | dataset sha `b04c8d1ceb2f5cd4588862100d08de323dccfbaa` |
| `silver/lccc`（`lccc_base_valid.jsonl.gz`） | 对话：train 2,400 + CE 7,840；tune 600；blind 500 句 | MIT | revision `5bd582fa28cd7143f2f9c852e08e23089d677c44`；文件 sha256 `5cc27e7ac3447c5a31386178f82ff01cab56e27827445ef8d429809301491759` |
| AISHELL-1 自定义说话人池 | 口语：train 3,600 + CE 15,000 | Apache-2.0 | 本地授权 intake，311 个允许说话人（`hash(group)%100>=20`）；本地历史名 `aishell_dev`，**非官方 dev 划分** |
| CrossWOZ `train` + KdConv `train` 切片 | 对话：train 2,000 + CE extra 3,000 | Apache-2.0 / Apache-2.0 | 双方官方仓库根 LICENSE；切片排除所有既有 eval/tune/blind 哈希 |
| `Qwen/Qwen2.5-1.5B`（离线教师） | 仅训练数据的 KL 目标 | Apache-2.0（不随包分发） | revision `8faed761d45a263340a0528343f099c05c9a4323`；379,166 条唯一训练 `Sentence` 串 / 1,508,720 tokens；tune/blind 从未评分 |

- 切分：训练 18,000 句 / 54,000 行（general_written 10,000、spoken_aishell 3,600、dialogue 4,400）；Stage A CE 预热 50,000 句；tune 1,200 句 / 3,600 行；blind `v4_blind_eval` 1,000 句 / 3,000 行（500 通用 + 500 对话），与既有语料及 v4 tune/train 零重叠，学生 OOV 句 0。
- 训练：Stage A 通用 CE 1500 步选 step 1000（549.7 s）；CE 臂通用 CE + `0.3*KL(T=1.5)` 选 step 0；U1 臂加 U1 统一列表级 CE（`β=1.00, λ_edit=2.0`）选 step 2500。冻结后仅用 `v4_tune` 选择 `arm_general_u1_kl` + `zero_broken`（`β=0.1, λ=0.5`）。
- 5,483 项字符映射 `vocab-pruned.txt` 是官方 MiniRBT 词表的有序子集，逐字节复用自 v1 包；成品不含任何语料、聊天记录、Qwen 权重、原始日志或运行库。

### 评测结果

新盲测 `v4_blind_eval`（1,000 句 × 3 = 3,000 行，冻结后单次评估）：

| 配置 | 精度 | tier | top1 | top3 | top8 | typo_top1 | clean 修正/破坏/净 | raw `Sentence` vs `.gram`（n=2,244） |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| `.gram` 基线 | — | — | 1505 (50.2%) | 1778 | 1882 | 883 | 0/0/+0 | — |
| **`arm_general_u1_kl`** | INT8 | **zero_broken** | **1521 (50.7%)** | **1841** | **1995** | **893** | **6/0/+6** | **34.1% vs 44.6%** |
| `arm_general_u1_kl` | INT8 | clean_safe_max | 1537 (51.2%) | 1852 | 1988 | 915 | 5/5/0 | 34.1% vs 44.6% |
| `arm_general_u1_kl` | FP32 | zero_broken | 1523 (50.8%) | 1841 | 1994 | 895 | 6/0/+6 | 34.2% vs 44.6% |
| `arm_general_u1_kl` | FP32 | clean_safe_max | 1538 (51.3%) | 1852 | 1990 | 916 | 5/5/0 | 34.2% vs 44.6% |
| `v2_gru256`（v2.1.0） | INT8 | zero_broken | 1507 (50.2%) | 1842 | 2009 | 876 | 9/0/+9 | 24.1% vs 44.6% |
| `Qwen2.5-1.5B`（参考） | — | zero_broken | 1543 (51.4%) | 1863 | 2054 | 915 | 6/0/+6 | 59.4% vs 44.6% |

- 相对 `.gram`：top1 `+16`、top3 `+63`、top8 `+113`；通用 `+5`（812→817，clean 净 +3/0 破坏）、对话 `+11`（693→704，clean 净 +3/0 破坏）；clean 行修正 6、破坏 0。`clean_safe_max` 相对 `.gram` top1 `+32`（clean 5/5/0）。
- 域外旧基准（`zero_broken`，仅诊断）：`heldout-v7` 213→214、`short` 23→22、`multi` 21→22、post-unblinded `lattice` 125→124（top8 156→162，+6）；`T1/T2/T4` 探针未翻转。
- 域外 raw `Sentence`（U1 INT8 / `.gram`）：heldout 51.1%/27.3%（n=88）、short 85.7%/57.1%（14）、multi 35.7%/60.7%（28）、lattice 40.9%/65.5%（171）。
- INT8 一致性（冻结评估）：raw LM top1 一致 `99.2%`（3523/3552）、全排序一致 `76.8%`、max `0.495` / mean `0.0455` nats；菜单 top1 一致 `zero_broken` 3773/3778（99.9%）、`clean_safe_max` 3776/3778（99.9%）。
- Android 纯 C++ 对照 ORT 评测行（3,552 行）：max abs diff `0.0348797`、mean `0.000571`、p99 `0.00778`；rank 差异 11 行、top-1 差异 3 行；3,000 行盲测候选经 C++ LM 分数 U1 replay：`menu_bad=0`。
- OnePlus 7（GM1901，Android API 36，`arm64-v8a`，Debug APK）：冷加载 `13.7 ms`（`load_us=13738`），RSS `455,172 → 459,548 KB`（`+4,376 KB`，约 `+4.3 MiB`）；56 次查询 `query_us` p50 `5.25 ms` / p95 `14.11 ms` / max `20.28 ms`（`infer_us` p50 `5.12 ms` / p95 `13.99 ms` / max `20.18 ms`）；1 次 20 ms 预算整批回退（query 15，`nodes=65`），`queries=56 applied=55 fallbacks=1 budget=1 invalid=0`，未见崩溃/ANR。宿主 `ctest` 3/3；JVM 单测 659/659；`tools/lince` 52 tests OK。

### 局限

- raw `Sentence` 准确率 `34.1%` 仍低于 `.gram` `44.6%` 与 `Qwen2.5-1.5B` `59.4%`；盲测收益来自 U1 列表级训练与候选路由，不是 raw 语言模型反超。
- `v4_blind_eval` 是本轮唯一干净泛化度量；heldout-v7 / short / multi / extras 为旧域外诊断，lattice 为 post-unblinded 对照。
- C++ 与 ORT 无法在 `DynamicQuantizeLinear` 边界位精确一致（0.01–0.035 nat）；3,000 行盲测菜单一致，但 raw 排序仍有 11 行 rank / 3 行 top1 差异。
- 真机延迟为单机 Debug 采样，含 1 次 20 ms 预算回退；未构建 Release，未验证干净安装默认值、Direct Boot、四 ABI、外部引擎槽位或长时间稳定性。`p2g_lm` 直跑原生候选的会话选项差异在 U1 之前已存在，非 U1 算法差异。
- `u1-lm.bin` 自 `rime-lince-android` **0.3.5** 起已内置于 APK（`assets/bundled/scored-lm/u1-lm.bin`，按需解压至 `files/scored-lm/u1-lm.bin`）；`0.3.4` 及更早版本未内置。Experimental release, without warranty。完整细节见 [`lm/reports/U1_V4_REPORT_2027-01-02.md`](lm/reports/U1_V4_REPORT_2027-01-02.md)。

## v2 字符 GRU 实验边界

[`lm/training/`](lm/training/) 可以用训练者自己获准的语料训练三层字符 GRU192、GRU256 或 GRU320，并导出动态 INT8 ONNX。GRU256 是本轮的平衡对照，GRU192 是轻量对照，GRU320 是参考基线。模型用途是对 IME 已生成的完整候选集计算字符序列分数；它不是聊天模型、生成式输入法、可直接导入 Rime 的 `.gram` 或 APK。建议保留现有 `qwen-zh-hans.gram`，只在低置信度时补充重排。

OnePlus 7 独立 scorer 合并 p95（256/192/320）为 `11.923/9.802/14.648 ms`，RSS 增量为 `28.48/26.61/31.41 MiB`。冻结后的旧 test 只是重复诊断，不是新盲测；旧 test 改对/改错分别为 GRU256 `47/2`、GRU192 `36/1`、GRU320 `39/1`。INT8 完整排序一致率为 GRU256 `86.35%`、GRU192 `88.65%`，未达到完整排序门，因此速度结果不能单独支持生产推荐。模拟逐键缓存回放与独立冷启动整组 scorer 分开报告，回放不是真实拼音解码链；端到端输入法 action、正常生产输入和保护输入未验收。详见 [`lm/reports/GRU_V2_REPORT_2027-01-01.md`](lm/reports/GRU_V2_REPORT_2027-01-01.md) 和 [`lm/TRAINING_GUIDE.md`](lm/TRAINING_GUIDE.md)。

本次 [v2.1.0-experimental](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.1.0-experimental)
提供 **GRU256、GRU192、GRU320 三款独立 INT8 ONNX 实验成品包**，以及可复用训练工具。
256 是 tune 选定的研究折中，192 较轻，320 供参考；完整排序量化门仍未通过，不作为生产推荐。
[成品包用法](lm/PRETRAINED_GUIDE.md) / [English](lm/PRETRAINED_GUIDE_en.md) 给出原生 Debug 最小评分示例、接口和运行库准备步骤。

正式 CE 原句来自 AISHELL-1 92,510 条、KdConv 46,728 条、CrossWOZ 21,382 条；自产的是候选竞争组，D 教师标签未消费。
AISHELL 发布页、镜像元数据与原发布团队均明示 Apache-2.0；历史转写、重建 intake 与冻结 CE 的哈希链已核对。
`aishell_dev` 是本项目自定义说话人池的历史名字，**不是官方 dev 划分**；未保留原始 tgz 是追溯局限，不是已核验官方归档的声明。
5483 项字符映射是 v1 包及官方 MiniRBT 词表的有序子集，不是整个混合词典。语料、字符映射与自训练权重的授权分别说明于
[分发审计](lm/DISTRIBUTION_AUDIT.md) 和包内 NOTICE / 权重许可文件，不能从数据许可替权重选择许可。
公开成品不含语料、聊天记录、Qwen、原始日志、运行库或失败 D；旧 [v2.0.1 源码预发布](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.0.1-experimental) 保持原样。

256 第三轮 p95 为 12.373 ms，192 三轮均低于 12 ms，三款独立合并 p95 均未达到 8 ms。
