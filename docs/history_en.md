# History & Legacy Experimental Bundles

[中文](history.md) | **English** | [Back to README](../README_en.md)

This repository was renamed from `chinese-ime-tiny-rerank`. This page documents the preserved earlier releases (`v2.1.0-experimental`, `v2.0.1-experimental`, and `v1.0.0`) and the full repository layout. For the current recommended release (`v2.2.0` U1 pure-C++ character GRU), see [README_en.md](../README_en.md).

## 1. v2.1.0-experimental & v2.0.1-experimental (Early Character-GRU Releases)

[`lm/training/`](../lm/training/) provides path-configurable corpus conversion, `group_id`-disjoint train/tune/test splits, vocabulary generation/loading, GRU192/256/320 training, top1/3/8 evaluation, tune-only calibration, dynamic INT8 ONNX export, and score/full-ranking verification. See the [Chinese training guide](../lm/TRAINING_GUIDE.md) / [English guide](../lm/TRAINING_GUIDE_en.md) for the input format and replacement-corpus workflow.

The GRU is a character-level scorer for the complete candidate set already produced by the IME. It is not a chat model, generator, Rime `.gram`, APK, or pinyin candidate generator. Keep `qwen-zh-hans.gram` and trigger the model only in a narrow low-confidence path.

[v2.1.0-experimental](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.1.0-experimental) supplies **three independent GRU256/192/320 INT8 ONNX experimental model bundles** plus reusable training tools. The full-ranking quantization gate still fails, so these are not production recommendations. The [model-bundle guide](../lm/PRETRAINED_GUIDE_en.md) / [中文](../lm/PRETRAINED_GUIDE.md) gives a working native Debug example, interfaces, and private-runtime setup.

The real CE corpus contains 92,510 AISHELL-1, 46,728 KdConv and 21,382 CrossWOZ rows; competition groups were synthesized, while rejected D labels were not consumed. OpenSLR, its metadata mirror and the original AISHELL authors explicitly state Apache-2.0. The transcript, reconstructed intake and frozen CE hashes are bound. `aishell_dev` is a historical name for this project's custom speaker pool, **not the official dev split**. The original tgz is unavailable; no official-archive verification is claimed. The 5,483-token map is an ordered subset of the official MiniRBT vocabulary reused from v1, not a mixed-dictionary copy. Corpus, map and self-trained-weight rights are treated separately in the [distribution audit](../lm/DISTRIBUTION_AUDIT.md) and bundled NOTICE / weight-license files; a data license does not choose the weight license. No corpora, chat records, Qwen, raw logs, runtime libraries or failed D artifacts are included.

The earlier [v2.0.1-experimental source prerelease](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.0.1-experimental) is preserved.

Minimal original sample (no historical corpus or pretrained model required):

```sh
python3 -m venv .venv
.venv/bin/pip install -r lm/training/requirements.txt
.venv/bin/python -m lm.training.smoke --output runs/cpu-smoke
```

See the [source-validation record](../lm/reports/SOURCE_VALIDATION_2027-01-01.md) for the private runtime fix and tested scope. This is a low-cost CPU sample, not a reproduction of historical weights.

## 2. v1.0.0 Stable Cross-Encoder Bundles (Unchanged)

[v1.0.0](https://github.com/LIPiston/lince-ime-models/releases/tag/v1.0.0) provides lightweight, non-LLM cross-encoder rerankers:

- **No LLM on device**: tiny BERT-family cross-encoders distilled offline from `Qwen/Qwen2.5-1.5B` (Apache-2.0, teacher not distributed).
- **Compact & downloadable**: `9.67 MB` (`minirbt-h256`, Apache-2.0) and `12.93 MB` (`bge-small-zh-v15`, MIT) zip bundles after single-character vocabulary pruning (`21,128 -> 5,483`) and dynamic INT8 quantization.
- **Fast on ARM64 CPU**: `5.0–9.8 ms` p50 latency per Top-5 rerank on Snapdragon 855 (`ort_mobile_bench.cpp`, ONNX Runtime `1.21.0`).
- **Zero-leakage training**: trained on a custom AISHELL-1 speaker pool (historically called dev, not the official dev split) and KdConv/CrossWOZ train.

See [models/manifest.json](../models/manifest.json) for machine-readable metadata.

| Bundle | Base Model | License | Quantization | Zip Size | Zip SHA-256 |
| --- | --- | --- | --- | --- | --- |
| `bge-small-zh-v15-v1.zip` ★ | `BAAI/bge-small-zh-v1.5` | **MIT** | `INT8-full` | `13,557,120` B (12.93 MB) | `d1c8aaa667753229b1d95cb5fdbfb370881b340a7a4193a425485a1d721e822d` |
| `minirbt-h256-v1.zip` ★ | `hfl/minirbt-h256` | **Apache-2.0** | `INT8` (MatMul+Gemm) | `10,140,456` B (9.67 MB) | `a6c1ad6b4cabeea5b68124e164d8935192c346fa03148eafe5b2c39fba78b8ed` |
| `minirbt-h288-v1.zip` | `hfl/minirbt-h288` | **Apache-2.0** | `INT8-full` | `6,816,663` B (6.50 MB) | `409c199c0fc6a9da616bd3dbdfb996f2eed47bf3adf3fc35adf49c6cfcf1a495` |
| `hfl-rbt3-v1.zip` | `hfl/rbt3` | **Apache-2.0** | `INT8-full` | `22,360,832` B (21.32 MB) | `49936d468ac64b8920049c9a2f1252937e3ac652ad09c75eeeec829b8ec020be` |

Inner archive files (`vocab-pruned.txt` is `21,808` B, SHA-256 `79996a129ce4a666c93003baaa6a90585f7fa6961987c5b40947d9dac3b955eb` for all bundles):

- `bge-small-zh-v15-v1.zip`: `model.onnx` `16,025,051` B, SHA-256 `cbc6fce40b47e9c08600a61024748ed9ff30af88e059b6957760115345290d9c`
- `minirbt-h256-v1.zip`: `model.onnx` `11,251,564` B, SHA-256 `873d257c6468647f6b8976a866a2ae2a09a0af02d3398b766e1f44c550e48036`
- `minirbt-h288-v1.zip`: `model.onnx` `8,111,503` B, SHA-256 `ce7512188992dc8343439ae957432f608483c391a6bdd6551662d4617d0ccc44`
- `hfl-rbt3-v1.zip`: `model.onnx` `26,201,294` B, SHA-256 `c53852f808099ccdd73a4bc3ac92e5e606c2151e5af831f425a0848e7ef66fd5`

## 3. Repository Layout

```text
.
├── README.md                  # Chinese README (concise entry)
├── README_en.md               # English README (concise entry)
├── docs/                      # Detailed benchmarks, history, ONNX integration, training
├── MODEL_CARD.md              # Model card (Chinese)
├── MODEL_CARD_en.md           # Model card (English)
├── CHANGELOG.md               # Changelog (Chinese)
├── CHANGELOG_en.md            # Changelog (English)
├── LICENSE                    # Apache-2.0
├── LICENSES/                  # Additional license texts (GPL-2.0 / LGPL-2.1)
├── THIRD_PARTY_NOTICES.md     # Component-level licenses and attributions (Chinese)
├── THIRD_PARTY_NOTICES_en.md  # Component-level licenses and attributions (English)
├── requirements.txt           # v1 Python dependencies for training/export/eval
├── models/
│   └── manifest.json          # v1 Release bundle sizes, SHA-256 digests, and licenses
├── results/
│   ├── gm1901_bench.jsonl     # 36 ARM64 (Snapdragon 855) real-device benchmark records
│   ├── training/              # Training & 900-case eval JSONs (7 models, incl. l2-h128)
│   ├── onnx-export/           # FP32 / INT8 / INT8-full export & eval reports (4 models)
│   └── teacher-tune/          # Offline Qwen2.5 teacher eval on 3,000 train-tune groups
├── bench/
│   └── ort_mobile_bench.cpp   # ARM64 ONNX Runtime latency/RSS benchmark source
├── lm/
│   ├── training/              # v2 reusable character-GRU training & export package
│   ├── reports/               # Public v2 / v2.2.0 evaluation & source-validation reports
│   ├── TRAINING_GUIDE_en.md   # Character-GRU training and inference guide
│   └── PRETRAINED_GUIDE_en.md # v2.1.0 experimental bundle guide
└── scripts/
    ├── mine_distill_candidates.py     # Zero-leakage candidate & group miner
    ├── neural_teacher_score.py        # Exact offline causal LM teacher scorer
    ├── neural_teacher_grid.py         # KV-cached dense grid teacher scorer
    ├── distill_to_lcp1.py             # Distill teacher scores into static LCP1 binary
    ├── export_lcp1.py                 # LCP1 encoder/decoder + round-trip check
    ├── eval_lcp1_offline.py           # Offline Top-5 LCP1 evaluator
    ├── train_tiny_reranker.py         # Listwise KD + empirical trainer
    ├── export_tiny_reranker_onnx.py   # Vocab pruning + FP32/INT8/INT8-full ONNX export
    └── test_neural_distill.py         # Unit tests
```

> Release archives (`.zip`), `.onnx`, `.pt`, `.bin`, and raw corpora are excluded from Git via `.gitignore` and distributed as GitHub Release assets.
