# 训练与导出复现流程

**中文** | [English](training_en.md) | [返回 README](../README.md)

本仓库包含两套独立的训练与导出工具：

- **v2 字符 GRU（推荐阅读）**：位于 [lm/training/](../lm/training/)，完整数据格式、防泄漏切分、训练、导出、校验与 CPU 微型样例见 [lm/TRAINING_GUIDE.md](../lm/TRAINING_GUIDE.md) / [English](../lm/TRAINING_GUIDE_en.md)。
- **v1.0.0 交叉编码器（历史稳定包）**：位于 [scripts/](../scripts/)，完整复现步骤见下方。

## v1.0.0 交叉编码器复现步骤

安装依赖：

```bash
pip install -r requirements.txt
```

1. **挖掘零泄漏同音竞争组**（AISHELL-1 自定义训练池、KdConv train、CrossWOZ train + `rime/rime-lince` 词典）：

   ```bash
   python3 scripts/mine_distill_candidates.py \
     --aishell-intake /path/to/aishell_intake.tsv \
     --kdconv-train /path/to/film_train.json \
     --kdconv-train /path/to/music_train.json \
     --kdconv-train /path/to/travel_train.json \
     --crosswoz-train-zip /path/to/crosswoz_train.json.zip \
     --dict /path/to/base.dict.yaml \
     --dict /path/to/ext.dict.yaml \
     --output-dir runs/distill
   ```

2. **离线教师打分**（`Qwen/Qwen2.5-1.5B`，Apache-2.0）：

   ```bash
   python3 scripts/neural_teacher_score.py \
     --model Qwen/Qwen2.5-1.5B \
     --prefix-mode period \
     --distill-dir runs/distill \
     --output-dir runs/teacher \
     --mode observed

   python3 scripts/neural_teacher_grid.py \
     --model Qwen/Qwen2.5-1.5B \
     --prefix-mode period \
     --distill-dir runs/distill \
     --observed-scores runs/teacher/observed_scores.jsonl \
     --output runs/teacher/expanded_scores.jsonl
   ```

3. **训练轻量交叉编码器**：

   ```bash
   python3 scripts/train_tiny_reranker.py \
     --model BAAI/bge-small-zh-v1.5 \
     --distill-dir runs/distill \
     --obs-scores runs/teacher/observed_scores.jsonl \
     --exp-scores runs/teacher/expanded_scores.jsonl \
     --output-dir runs/bge-small-zh-v15
   ```

4. **导出词表裁剪的 FP32 / INT8 / INT8-full ONNX**：

   ```bash
   python3 scripts/export_tiny_reranker_onnx.py \
     --model-name BAAI/bge-small-zh-v1.5 \
     --ckpt-dir runs/bge-small-zh-v15 \
     --out-dir runs/bge-small-zh-v15-onnx \
     --dict /path/to/base.dict.yaml \
     --dict /path/to/ext.dict.yaml
   ```

5. **运行单元测试**：

   ```bash
   python3 -m unittest discover -s scripts -p "test_*.py" -v
   ```

6. **编译并运行 ARM64 测速程序**（需 ONNX Runtime C++ 头文件与动态库）：

   ```bash
   clang++ -O3 -std=c++17 bench/ort_mobile_bench.cpp \
     -I/path/to/ort/include -L/path/to/ort/lib -lonnxruntime \
     -o ort_mobile_bench
   ./ort_mobile_bench model.onnx 2 5 10 200 20
   ```
