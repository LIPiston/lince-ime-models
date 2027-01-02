# 更新记录

## 文档整理 — 2027-01-03（未发布新模型）

- 精简 `README.md` 与 `README_en.md` 为清晰入口，只保留定位、当前推荐版本 `v2.2.0` 下载/校验摘要、与 `rime-lince-android` 0.3.4/0.3.5 的对应关系、`docs/` 导航与许可摘要。
- 新建 `docs/` 目录并迁入长篇与历史内容：`benchmarks{,_en}.md`、`history{,_en}.md`、`onnx-integration{,_en}.md`、`training{,_en}.md`。
- 同步对齐 `MODEL_CARD{,_en}.md`、`lm/README.md` 与 `lm/*_GUIDE*.md`：自 `rime-lince-android` 0.3.5（提交 `d14224079`）起，纯 C++ `RLU1` 运行时与 `u1-lm.bin` 权重（位于 `assets/bundled/scored-lm/u1-lm.bin`，无 `u3-lm`）均已内置于 APK，随 `auto_correction` 开关按需解压至 `files/scored-lm/u1-lm.bin`；`0.3.4` 及更早版本未内置权重。

## v2.2.0 — 2027-01-02

- 发布 `P1D-v4` 冻结选定的 `arm_general_u1_kl` GRU256 INT8 成品（GitHub Release，标记 Latest）：`u1-lm.bin`（`4,151,924` B，`RLU1`，纯 C++ 推理，零 ONNX Runtime）与四图 INT8 ONNX 包 `arm_general_u1_kl-gru256-int8-onnx-v2.2.0.zip`，附 `u1-lm.bin.manifest.json` 与 `SHA256SUMS`；`v1.0.0` 与 `v2.1.0-experimental` 的标签、附件与说明保持不变。
- 新盲测 `v4_blind_eval`（1,000 句 × 3 = 3,000 行，500 通用 + 500 对话，与既有语料零重叠，冻结后单次评估）：`.gram` top1/top3/top8 `1505/1778/1882` → INT8 `zero_broken`（β=0.1，λ=0.5）`1521/1841/1995`（`+16/+63/+113`；通用 +5、对话 +11；clean +6 修正 / 0 破坏）；`clean_safe_max`（β=0.25）`1537/1852/1988`（clean 5/5/0）。
- OnePlus 7 纯 C++ 实测（`scored-lm.cpp`，Debug，零 ORT）：冷加载 13.7 ms，RSS +4,376 KB（约 +4.3 MiB），56 次查询 p50 5.25 ms / p95 14.11 ms / max 20.28 ms，1 次 20 ms 预算整批回退，`invalid=0`，无崩溃/ANR。
- 保留限制：raw `Sentence` 准确率 34.1% 仍低于 `.gram` 44.6% 与 `Qwen2.5-1.5B` 59.4%；C++ 与 ORT 有量化边界差异（mean 0.00057 nats、max 0.0349，3,000/3,000 盲测菜单一致）；T1/T2/T4 探针未翻转；域外旧基准仅作诊断（`heldout-v7` 213→214、`short` 23→22、`multi` 21→22、post-unblinded `lattice` 125→124）；模型为可选侧载 `files/scored-lm/u1-lm.bin`，不打包进 `rime-lince-android` APK。
- 许可与来源：自训练权重由权利人选择 Apache-2.0（延续 v2.1.0 声明）；语料 `wikimedia/wikipedia` `20231101.zh`（CC-BY-SA-3.0 / GFDL）、`silver/lccc`（MIT）、AISHELL-1 自定义说话人池（Apache-2.0，非官方 dev）、CrossWOZ（Apache-2.0）、KdConv（Apache-2.0，上游仓库根 LICENSE；v4 内部报告误记 MIT）；离线教师 `Qwen/Qwen2.5-1.5B`（Apache-2.0，不随包分发）；字符映射 5,483 项；成品不含语料、聊天记录、Qwen 权重或运行库。
- 完整数字与限制见 [`lm/reports/U1_V4_REPORT_2027-01-02.md`](lm/reports/U1_V4_REPORT_2027-01-02.md)。

## v2.1.0-experimental — 2027-01-02

- 实际发布三款独立GRU256/192/320 INT8成品及源码工具；权利人明确为本次自有权重选择Apache-2.0，词表和工具各自声明保留。
- 补核AISHELL发布方、许可及转写到intake链条；纠正aishell_dev是自定义说话人池，非官方dev。未保留原tgz只列追溯局限，不作为禁发依据。
- 加入manifest校验的字符到原生frontier推理入口、可复现打包、中英文成品指南和完整许可；不上传语料、Qwen、原始日志或运行库。
- 保留INT8全排序失败、旧test代理、256第三轮超12ms、回放/冷启动/端到端区别等限制；旧Release/tag和稳定Latest不变。


## v2.0.1-experimental — 2027-01-02

- 完成可移植训练/推理/图优化/Debug原生工具和中英文指南；原v2.0.0标签保持不动，新预发布仅含源码工具。
- 修复原生libonnxruntime.so.1查找：检查DT_NEEDED、SONAME、架构、版本及实际API兼容性，仅建私有忽略目录链接和进程局部搜索路径。
- 三宽度原创样例完成CPU短训练、评测、校准、导出和解包推理；中断后的原生核对单独续接通过，原失败记录保留，未重训正式模型。
- 补充分轮/合并手机指标、冷状态、模拟回放和旧test限制；纠正192达到8ms的错误，INT8全排序门仍未过。
- 独立核对160620条CE来源及5483字符映射，纠正“语料全自产”和“整个混合词典”的误读；按文件区分Apache/LGPL。
- 三款权重等待AISHELL许可措辞与历史intake来源绑定核清；[审计](lm/DISTRIBUTION_AUDIT.md)分别说明训练、原数据、字符筛选与权重分发，不把原数据条件机械传递给权重。旧v1稳定Latest及附件保留。

## v2.0.0-experimental — 2027-01-01

- 仓库正式更名为 [`LIPiston/lince-ime-models`](https://github.com/LIPiston/lince-ime-models)，保留仓库历史、tag、issues 和旧 Release。
- 加入可复用的字符 GRU 训练流水线 [`lm/training/`](lm/training/)：显式输入转换、按 group 切分 train/tune/test、词表生成/加载、GRU192/256/320 训练、top1/3/8 评测、tune 校准、INT8 ONNX 导出与分数/排序验证。
- 加入原创微型样例和 CPU 冒烟命令；训练指南提供自己的获准语料替换方式、运行时接口和依赖版本。
- 发布公开 GRU v2 实验摘要，记录 OnePlus 7 独立 scorer 延迟、RSS、旧 test 诊断、INT8 完整排序门和模拟缓存回放限制。
- 初始标签未创建GitHub Release；当时的笼统词表许可表述已由v2.0.1审计纠正，本次不发布 GRU 权重、训练数据、Qwen 权重、失败 D 结果或原始日志。

## v1.0.0 — 2026-12-26

旧版稳定模型包保持原样，见 [v1.0.0 Release](https://github.com/LIPiston/lince-ime-models/releases/tag/v1.0.0)。旧附件不被本版本覆盖。
