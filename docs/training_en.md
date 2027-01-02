# Training & Export Reproduction Guide

[中文](training.md) | **English** | [Back to README](../README_en.md)

This repository includes two independent training/export pipelines:

- **v2 Character GRU (recommended reading)**: under [lm/training/](../lm/training/). See [lm/TRAINING_GUIDE_en.md](../lm/TRAINING_GUIDE_en.md) / [中文](../lm/TRAINING_GUIDE.md) for the data format, group-disjoint splits, training, export, verification, and CPU smoke sample.
- **v1.0.0 Cross-Encoders (historical stable bundles)**: under [scripts/](../scripts/), documented below.

## v1.0.0 Cross-Encoder Pipeline

Install dependencies:

```bash
pip install -r requirements.txt
```

1. **Mine zero-leakage homophone competition groups** (AISHELL-1 custom speaker pool, KdConv train, CrossWOZ train + `rime/rime-lince` dictionaries):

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

2. **Offline teacher scoring** (`Qwen/Qwen2.5-1.5B`, Apache-2.0):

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

3. **Train a tiny cross-encoder**:

   ```bash
   python3 scripts/train_tiny_reranker.py \
     --model BAAI/bge-small-zh-v1.5 \
     --distill-dir runs/distill \
     --obs-scores runs/teacher/observed_scores.jsonl \
     --exp-scores runs/teacher/expanded_scores.jsonl \
     --output-dir runs/bge-small-zh-v15
   ```

4. **Export vocab-pruned FP32 / INT8 / INT8-full ONNX**:

   ```bash
   python3 scripts/export_tiny_reranker_onnx.py \
     --model-name BAAI/bge-small-zh-v1.5 \
     --ckpt-dir runs/bge-small-zh-v15 \
     --out-dir runs/bge-small-zh-v15-onnx \
     --dict /path/to/base.dict.yaml \
     --dict /path/to/ext.dict.yaml
   ```

5. **Run unit tests**:

   ```bash
   python3 -m unittest discover -s scripts -p "test_*.py" -v
   ```

6. **Build and run the ARM64 latency benchmark** (requires ONNX Runtime C++ headers and library):

   ```bash
   clang++ -O3 -std=c++17 bench/ort_mobile_bench.cpp \
     -I/path/to/ort/include -L/path/to/ort/lib -lonnxruntime \
     -o ort_mobile_bench
   ./ort_mobile_bench model.onnx 2 5 10 200 20
   ```
