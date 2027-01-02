# lince-ime-models

**中文** | [English](README_en.md)

[LIPiston/lince-ime-models](https://github.com/LIPiston/lince-ime-models) 是猞猁中文输入法（`rime-lince-android`）的轻量级端侧候选重排模型与训练工具仓库，提供纯 C++ 字符 GRU 成品、可复用训练流水线及历史 ONNX 实验模型。

## 当前推荐版本：v2.2.0（U1 纯 C++ 字符 GRU）

[v2.2.0](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.2.0)（当前 Latest）发布 `P1D-v4` 冻结选定的 `arm_general_u1_kl`（3 层字符 GRU256 INT8，5,483 项字符映射，BOS=2）。

| 附件 | 说明 | 体积 | SHA-256 |
| --- | --- | ---: | --- |
| `u1-lm.bin` | `RLU1` 格式，纯 C++ 推理（**零 ONNX Runtime**）；自 `rime-lince-android` 0.3.5 起已内置于 APK | `4,151,924` B | `4ca5ee2d8e2b9c6e5f09e3dce394b7dc05561edfa588a515795c557df6c71b9d` |
| `u1-lm.bin.manifest.json` | `RLU1` 头与四图来源哈希 | `1,446` B | `82a4229c427d9c242cbaa88f514c0ab23b658951388cced878be0be9ba173b10` |
| `arm_general_u1_kl-gru256-int8-onnx-v2.2.0.zip` | `step-int8.onnx`、四图 `graphs/`、`vocab-pruned.txt`、`export.json`、`LICENSE`、`NOTICE.md` | `7,242,461` B | `e22dde015ab912aec8dea0cfd2bfc4184ffb31b8bc977f39354895d98834265f` |
| `SHA256SUMS` | 以上 3 个附件的校验和 | `278` B | — |

关键指标摘要（完整数据见 [docs/benchmarks.md](docs/benchmarks.md) 与 [lm/reports/U1_V4_REPORT_2027-01-02.md](lm/reports/U1_V4_REPORT_2027-01-02.md)）：

- **盲测 `v4_blind_eval`（3,000 行）**：`.gram` top1/top3/top8 `1505/1778/1882` → `zero_broken`（β=0.1, λ=0.5）`1521/1841/1995`（`+16/+63/+113`，clean 修正 6 / 破坏 0）。
- **OnePlus 7 纯 C++（Debug，零 ORT）**：冷加载 `13.7 ms`、RSS `+4,376 KB`（约 `+4.3 MiB`）、56 次查询 p50 `5.25 ms` / p95 `14.11 ms` / max `20.28 ms`（1 次 20 ms 预算整批回退，`invalid=0`）。
- **边界**：raw `Sentence` 准确率 `34.1%` 仍低于 `.gram` `44.6%` 与 `Qwen2.5-1.5B` `59.4%`；请保留现有 `qwen-zh-hans.gram`。

下载校验示例：

```sh
sha256sum --ignore-missing -c SHA256SUMS
```

## 与 `rime-lince-android` 的对应关系

- `rime-lince-android` **0.3.5**（提交 `d14224079`）起已同时内置纯 C++ `RLU1` 推理运行时（`direct-rime/src/main/cpp/scored-lm.{h,cpp}`）与 **`u1-lm.bin` 权重文件**（位于 `assets/bundled/scored-lm/u1-lm.bin`，随 `auto_correction` 自动纠错开关按需解压至应用私有路径 `files/scored-lm/u1-lm.bin`，零 ONNX Runtime；仓库中不存在 `u3-lm`）。
- 模型缺失或单次查询超过 `20 ms` 预算时整批原子回退 `.gram`。`0.3.4` 及更早版本未内置 `u1-lm.bin` 权重，仅可通过应用私有路径侧载。

## 文档导航

- **详细文档（`docs/`）**：
  - [基准评测汇总](docs/benchmarks.md) — v2.2.0、v2.1.0 与 v1.0.0 完整对比表与真机指标
  - [历史版本与实验包](docs/history.md) — `v2.1.0-experimental`、`v2.0.1-experimental`、`v1.0.0` 清单与仓库结构
  - [v1 ONNX 接入协议与日用原则](docs/onnx-integration.md) — 交叉编码器输入输出协议与按需使用复盘
  - [训练与导出复现流程](docs/training.md) — v1 复现命令与 v2 训练入口
- **核心说明**：
  - [MODEL_CARD.md](MODEL_CARD.md)（模型卡）· [CHANGELOG.md](CHANGELOG.md)（更新记录）· [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)（第三方许可声明）
- **字符 GRU 工具与报告（`lm/`）**：
  - [lm/README.md](lm/README.md) · [lm/TRAINING_GUIDE.md](lm/TRAINING_GUIDE.md) · [lm/PRETRAINED_GUIDE.md](lm/PRETRAINED_GUIDE.md) · [lm/reports/U1_V4_REPORT_2027-01-02.md](lm/reports/U1_V4_REPORT_2027-01-02.md) · [lm/DISTRIBUTION_AUDIT.md](lm/DISTRIBUTION_AUDIT.md)

## 许可摘要

- **文档、清单与自训练 GRU 权重（v2.1.0 / v2.2.0）**：**Apache-2.0**（见 [LICENSE](LICENSE)）。
- **`scripts/` 脚本**：保留原 `# SPDX-License-Identifier: LGPL-2.1-or-later`；`lm/training/` 按文件 SPDX 区分 Apache-2.0 与 LGPL-2.1-or-later。
- **v1.0.0 上游衍生包**：`bge-small-zh-v15`（MIT）、`minirbt-h256/h288` 与 `hfl-rbt3`（Apache-2.0）。
- **训练语料与离线教师（均不随包分发）**：`wikimedia/wikipedia`（CC-BY-SA-3.0 / GFDL）、`silver/lccc`（MIT）、AISHELL-1（Apache-2.0，自定义说话人池非官方 dev）、CrossWOZ（Apache-2.0）、KdConv（Apache-2.0，上游仓库根 LICENSE）、`Qwen/Qwen2.5-1.5B`（Apache-2.0）。完整声明见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。
