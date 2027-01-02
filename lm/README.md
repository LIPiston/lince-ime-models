# lm：字符 GRU 训练与实验工具

这里分为两部分：

- [`training/`](training/) 是可提交、可复用的训练包。它只读取显式参数路径，不依赖相邻 Android 仓、个人缓存或本机绝对路径。
- 本目录其他实验脚本和 `artifacts/`、`data/`、`logs/`、`build/` 是本地实验记录；原始结果保留在本机忽略目录，不自动成为发布资产。

## 可复用入口

从仓库根运行：

```bash
python3 -m lm.training.pipeline --help
python3 -m lm.training.pipeline prepare --input /path/to/approved.jsonl --output runs/data
python3 -m lm.training.pipeline train --data runs/data --output runs/gru256 --width 256 --steps 12000 --device cuda
python3 -m lm.training.pipeline evaluate --data runs/data --checkpoint runs/gru256/best.pt --split tune --output runs/gru256/tune.scores.jsonl
python3 -m lm.training.pipeline calibrate --scores runs/gru256/tune.scores.jsonl --output runs/gru256/calibration.json
python3 -m lm.training.pipeline evaluate --data runs/data --checkpoint runs/gru256/best.pt --split test --output runs/gru256/test.scores.jsonl
python3 -m lm.training.pipeline export --data runs/data --checkpoint runs/gru256/best.pt --output runs/gru256-onnx
python3 -m lm.training.pipeline verify --data runs/data --checkpoint runs/gru256/best.pt --onnx runs/gru256-onnx/model-int8.onnx --output runs/gru256-onnx/verify.json
```

完整数据格式、分组防泄漏、依赖、三种宽度、ONNX 输入输出和 CPU 样例见 [`TRAINING_GUIDE.md`](TRAINING_GUIDE.md) / [`TRAINING_GUIDE_en.md`](TRAINING_GUIDE_en.md)。本地 v2 结果的公开摘要见 [`reports/GRU_V2_REPORT_2027-01-01.md`](reports/GRU_V2_REPORT_2027-01-01.md)。

## 用途和边界

字符 GRU 对输入法已经生成的候选逐候选计算序列分数，供低置信度窄缝重排使用。它不是聊天模型、生成式输入法、可直接导入 Rime 的 `.gram` 或 APK。接入时保留候选全集、上下文和现有 `.gram`，设置硬超时；独立 scorer 延迟不能当成端到端 IME 延迟。

当前推荐成品为 [v2.2.0](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.2.0)（Latest，`u1-lm.bin` / `arm_general_u1_kl`，纯 C++ 零 ORT，实测报告见 [`reports/U1_V4_REPORT_2027-01-02.md`](reports/U1_V4_REPORT_2027-01-02.md)）；自 `rime-lince-android` 0.3.5 起 `u1-lm.bin` 已内置于 APK（`assets/bundled/scored-lm/u1-lm.bin`，按需解压至 `files/scored-lm/u1-lm.bin`）。

早期三款实验 INT8 ONNX 成品与工具分别列于 [v2.1.0-experimental](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.1.0-experimental)；用法见[成品指南](PRETRAINED_GUIDE.md)。AISHELL发布方及转写链条补充审计见[分发审计](DISTRIBUTION_AUDIT.md)。不要把本机 `artifacts/`、缓存、训练数据、Qwen 权重、原始日志或失败 D 结果加入 Git。
