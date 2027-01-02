# 历史版本与实验包说明

**中文** | [English](history_en.md) | [返回 README](../README.md)

本仓库由 `chinese-ime-tiny-rerank` 更名而来。以下记录保留不变的历史 Release（`v2.1.0-experimental`、`v2.0.1-experimental`、`v1.0.0`）及其仓库结构背景；当前推荐版本见 [README.md](../README.md)（`v2.2.0` U1 纯 C++ 字符 GRU）。

## 1. v2.1.0-experimental 与 v2.0.1-experimental（字符 GRU 早期实验）

[`lm/training/`](../lm/training/) 提供路径可配置的语料转换、按 `group_id` 切分 train/tune/test、词表生成/加载、GRU192/256/320 训练、top1/3/8 评测、tune-only 校准、动态 INT8 ONNX 导出和分数/完整排序验证。入口和可替换语料格式见 [`lm/TRAINING_GUIDE.md`](../lm/TRAINING_GUIDE.md) / [English guide](../lm/TRAINING_GUIDE_en.md)。

GRU 是对输入法已有候选全集计算 `log P(candidate | context)` 的字符级 scorer，不是聊天模型、生成式输入法、可直接导入 Rime 的 `.gram`、APK 或拼音候选生成器。tune 选定 GRU256 作为研究平衡对照，GRU192 为轻量对照，GRU320 为参考；必须保留现有 `qwen-zh-hans.gram`，仅在低置信度窄缝按需补强。

[v2.1.0-experimental](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.1.0-experimental) 提供 **GRU256、GRU192、GRU320 三款独立 INT8 ONNX 实验成品包**以及可复用训练工具。完整排序量化门仍未通过，不作为生产推荐。[成品包用法](../lm/PRETRAINED_GUIDE.md) / [English](../lm/PRETRAINED_GUIDE_en.md) 给出原生 Debug 最小评分示例、接口和运行库准备步骤。

正式 CE 原句来自 AISHELL-1 92,510 条、KdConv 46,728 条、CrossWOZ 21,382 条；自产的是候选竞争组，D 教师标签未消费。AISHELL 发布页、镜像元数据与原发布团队均明示 Apache-2.0；历史转写、重建 intake 与冻结 CE 的哈希链已核对。`aishell_dev` 是本项目自定义说话人池的历史名字，**不是官方 dev 划分**；未保留原始 tgz 是追溯局限，不是已核验官方归档的声明。5,483 项字符映射是 v1 包及官方 MiniRBT 词表的有序子集，不是整个混合词典。语料、字符映射与自训练权重的授权分别说明于 [分发审计](../lm/DISTRIBUTION_AUDIT.md) 和包内 NOTICE / 权重许可文件，不能从数据许可替权重选择许可。公开成品不含语料、聊天记录、Qwen、原始日志、运行库或失败 D。

旧 [v2.0.1-experimental 源码预发布](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.0.1-experimental) 保持原样。

最小原创样例（无需历史语料或预训练模型）：

```sh
python3 -m venv .venv
.venv/bin/pip install -r lm/training/requirements.txt
.venv/bin/python -m lm.training.smoke --output runs/cpu-smoke
```

私有运行时修复和实际验证范围见 [源码验证记录](../lm/reports/SOURCE_VALIDATION_2027-01-01.md)。此命令只做低成本 CPU 样例训练，不复现历史正式模型。

## 2. v1.0.0 稳定交叉编码器包（保持不变）

[v1.0.0](https://github.com/LIPiston/lince-ime-models/releases/tag/v1.0.0) 是轻量级、**非 LLM**、按上游许可分发的中文输入法端侧神经重排器（交叉编码器）：

- **端侧非 LLM**：基于 BERT 家族极小交叉编码器（Cross-Encoder），离线由 `Qwen/Qwen2.5-1.5B`（Apache-2.0，不随包分发）蒸馏得到。
- **体积紧凑，按需下载**：经单字词表裁剪（`21,128 -> 5,483`）与动态 INT8 量化后，压缩包仅 `9.67 MB`（`minirbt-h256`，Apache-2.0）和 `12.93 MB`（`bge-small-zh-v15`，MIT）。
- **ARM64 CPU 毫秒级推理**：骁龙 855 真机（ONNX Runtime `1.21.0`，`batch=5, seq=10`）Top-5 重排 `p50` 仅 `5.0–9.8 ms`。
- **严格零泄漏训练**：仅使用 AISHELL-1 自定义说话人训练池（本地历史名 `dev`，非官方 dev）、KdConv `train`、CrossWOZ `train` 训练。

机器可读清单见 [models/manifest.json](../models/manifest.json)。

| 压缩包 | 基础模型 | 许可 | 量化方式 | Zip 体积 | Zip SHA-256 |
| --- | --- | --- | --- | --- | --- |
| `bge-small-zh-v15-v1.zip` ★ | `BAAI/bge-small-zh-v1.5` | **MIT** | `INT8-full` | `13,557,120` B (12.93 MB) | `d1c8aaa667753229b1d95cb5fdbfb370881b340a7a4193a425485a1d721e822d` |
| `minirbt-h256-v1.zip` ★ | `hfl/minirbt-h256` | **Apache-2.0** | `INT8` (MatMul+Gemm) | `10,140,456` B (9.67 MB) | `a6c1ad6b4cabeea5b68124e164d8935192c346fa03148eafe5b2c39fba78b8ed` |
| `minirbt-h288-v1.zip` | `hfl/minirbt-h288` | **Apache-2.0** | `INT8-full` | `6,816,663` B (6.50 MB) | `409c199c0fc6a9da616bd3dbdfb996f2eed47bf3adf3fc35adf49c6cfcf1a495` |
| `hfl-rbt3-v1.zip` | `hfl/rbt3` | **Apache-2.0** | `INT8-full` | `22,360,832` B (21.32 MB) | `49936d468ac64b8920049c9a2f1252937e3ac652ad09c75eeeec829b8ec020be` |

包内文件校验（`vocab-pruned.txt` 均为 `21,808` B，SHA-256 `79996a129ce4a666c93003baaa6a90585f7fa6961987c5b40947d9dac3b955eb`）：

- `bge-small-zh-v15-v1.zip`：`model.onnx` `16,025,051` B，SHA-256 `cbc6fce40b47e9c08600a61024748ed9ff30af88e059b6957760115345290d9c`
- `minirbt-h256-v1.zip`：`model.onnx` `11,251,564` B，SHA-256 `873d257c6468647f6b8976a866a2ae2a09a0af02d3398b766e1f44c550e48036`
- `minirbt-h288-v1.zip`：`model.onnx` `8,111,503` B，SHA-256 `ce7512188992dc8343439ae957432f608483c391a6bdd6551662d4617d0ccc44`
- `hfl-rbt3-v1.zip`：`model.onnx` `26,201,294` B，SHA-256 `c53852f808099ccdd73a4bc3ac92e5e606c2151e5af831f425a0848e7ef66fd5`

## 3. 仓库结构

```text
.
├── README.md                  # 中文说明（精简入口）
├── README_en.md               # 英文说明（精简入口）
├── docs/                      # 详细基准、历史包说明、ONNX 接入与训练流程
├── MODEL_CARD.md              # 模型卡（中文）
├── MODEL_CARD_en.md           # 模型卡（英文）
├── CHANGELOG.md               # 更新记录（中文）
├── CHANGELOG_en.md            # 更新记录（英文）
├── LICENSE                    # Apache-2.0
├── LICENSES/                  # 其他许可全文（GPL-2.0 / LGPL-2.1）
├── THIRD_PARTY_NOTICES.md     # 分组件许可声明与归属说明（中文）
├── THIRD_PARTY_NOTICES_en.md  # 分组件许可声明与归属说明（英文）
├── requirements.txt           # v1 训练 / 导出 / 评测 Python 依赖
├── models/
│   └── manifest.json          # v1 Release 模型包体积、SHA-256 与许可清单
├── results/
│   ├── gm1901_bench.jsonl     # 36 组骁龙 855（GM1901）真机测速原始数据
│   ├── training/              # 7 个已训练模型的评测 JSON（含 l2-h128 日志重建）
│   ├── onnx-export/           # 4 个显式许可模型的 ONNX 导出与 900 例评测报告
│   └── teacher-tune/          # 3 个离线 Qwen2.5 教师在 train-tune 上的报告
├── bench/
│   └── ort_mobile_bench.cpp   # ARM64 ONNX Runtime 延迟 / RSS 测速源码
├── lm/
│   ├── training/              # v2 可复用字符 GRU 训练与导出包
│   ├── reports/               # v2 / v2.2.0 公开实测与源码验证报告
│   ├── TRAINING_GUIDE.md      # 字符 GRU 训练与推理指南
│   └── PRETRAINED_GUIDE.md    # v2.1.0 实验成品包用法
└── scripts/
    ├── mine_distill_candidates.py     # 零泄漏候选与同音竞争组挖掘
    ├── neural_teacher_score.py        # 离线因果 LM 教师精确打分
    ├── neural_teacher_grid.py         # KV-cache 加速的稠密网格教师打分
    ├── distill_to_lcp1.py             # 蒸馏至轻量静态 LCP1 二进制表
    ├── export_lcp1.py                 # LCP1 编解码与回环校验
    ├── eval_lcp1_offline.py           # 离线 Top-5 LCP1 评测模拟
    ├── train_tiny_reranker.py         # 列表级蒸馏 + 实证联合训练
    ├── export_tiny_reranker_onnx.py   # 词表裁剪 + FP32 / INT8 / INT8-full 导出
    └── test_neural_distill.py         # 单元测试
```

> 所有 `.zip`、`.onnx`、`.pt`、`.bin` 及原始语料均通过 `.gitignore` 排除，不在 Git 中提交；预编译模型包统一通过 **GitHub Releases** 分发。
