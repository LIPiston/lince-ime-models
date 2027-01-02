# Benchmarks

[中文](benchmarks.md) | **English** | [Back to README](../README_en.md)

This page consolidates the public benchmark and on-device latency/memory measurements for `lince-ime-models` (`v2.2.0`, `v2.1.0-experimental`, and `v1.0.0`). Raw machine-readable artifacts remain under [results/](../results/) and [lm/reports/](../lm/reports/).

## 1. v2.2.0: `arm_general_u1_kl` (U1 pure-C++ character GRU256 INT8)

Full report and limitations: [lm/reports/U1_V4_REPORT_2027-01-02.md](../lm/reports/U1_V4_REPORT_2027-01-02.md).

### 1.1 Untouched blind set `v4_blind_eval` (1,000 sentences x 3 = 3,000 rows)

500 general + 500 dialogue, zero overlap with prior corpora and v4 tune/train, single post-freeze evaluation pass:

| Configuration | top1 | top3 | top8 | typo_top1 | clean fixed/broken/net |
| --- | ---: | ---: | ---: | ---: | --- |
| `.gram` baseline | `1505` (50.2%) | `1778` | `1882` | `883` | 0/0/+0 |
| **`arm_general_u1_kl` INT8 `zero_broken` (beta=0.1, lambda=0.5)** | **`1521` (50.7%)** | **`1841`** | **`1995`** | **`893`** | **6/0/+6** |
| `arm_general_u1_kl` INT8 `clean_safe_max` (beta=0.25, lambda=0.5) | `1537` (51.2%) | `1852` | `1988` | `915` | 5/5/0 |

- Versus `.gram`: top1 `+16`, top3 `+63`, top8 `+113`; general `+5` (812->817), dialogue `+11` (693->704); clean rows: 6 fixed, 0 broken.
- Old out-of-domain benchmarks (`zero_broken`, diagnostics only, not new blind): `heldout-v7` 213->214, `short` 23->22, `multi` 21->22, post-unblinded `lattice` 125->124 (top8 +6).
- **Limits**: raw `Sentence` accuracy `34.1%` still trails `.gram` `44.6%` and `Qwen2.5-1.5B` `59.4%`; the blind gain comes from U1 listwise training and candidate routing. C++ vs ORT shows quantization-boundary differences (mean `0.00057` nats, max `0.0349`; 3,000/3,000 blind candidate menus agree). `T1/T2/T4` probes were not flipped.

### 1.2 OnePlus 7 pure-C++ device measurement (`scored-lm.cpp`, Debug, zero ORT)

- Cold load: `13.7 ms` (`load_us=13738`)
- RSS delta: `+4,376 KB` (`455,172 -> 459,548 KB`, ~`+4.3 MiB`)
- 56 queries: `query_us` p50 `5.25 ms` / p95 `14.11 ms` / max `20.28 ms` (`infer_us` p50 `5.12 ms` / p95 `13.99 ms` / max `20.18 ms`)
- Budget fallback: one 20 ms budget atomic fallback (`queries=56 applied=55 fallbacks=1 budget=1 invalid=0`), no crash/ANR

## 2. v2.1.0-experimental: Character GRU256 / GRU192 / GRU320 (INT8 ONNX)

Full per-round, cold-state, simulated replay, and caveat details: [lm/reports/GRU_V2_REPORT_2027-01-01.md](../lm/reports/GRU_V2_REPORT_2027-01-01.md).

- OnePlus 7 standalone full-candidate-group merged p95: `11.923 / 9.802 / 14.648 ms` (256 / 192 / 320)
- RSS deltas: `28.48 / 26.61 / 31.41 MiB` (256 / 192 / 320)
- Old test repeated diagnostic (corrected/harmed, not a new blind test): GRU256 `47/2`, GRU192 `36/1`, GRU320 `39/1`
- Full INT8 ranking agreement: `86.35%` / `88.65%` (256 / 192), below the full-ranking gate
- GRU256 round 3 was `12.373 ms` (above 12 ms); GRU192 passed 12 ms in all three rounds. None reached a pooled p95 of 8 ms.

## 3. v1.0.0: 900 Real `librime` Top-5 Cases (Cross-Encoders)

Composed of `AISHELL-1` (300) + `KdConv+CrossWOZ test` (300) + `KdConv-dev+CrossWOZ-val` (300); theoretical Top-5 ceiling is `894/900`.

- **Baseline Rime**: `704/900` (`78.22%`)
- **Static `LCP1`**: `802/900` (`89.11%`, `+98/-0`)
- **`BAAI/bge-small-zh-v1.5`** (`INT8-full`, `12.93 MB` zip) layered after `LCP1`:
  - `m>=1.0`: `843/900` (`93.67%`, `+45/-4`)
  - `m>=2.0`: `838/900` (`93.11%`, `+37/-1`)
  - `m>=4.0`: `822/900` (`91.33%`, `+20/-0`)
- **`hfl/minirbt-h256`** (`INT8`, `9.67 MB` zip) layered after `LCP1`:
  - `m>=2.0`: `829/900` (`92.11%`, `+30/-3`)
  - `m>=3.0`: `821/900` (`91.22%`, `+20/-1`)

### 3.1 Snapdragon 855 (`GM1901`, `arm64-v8a`, ORT `1.21.0`, `batch=5, seq=10`)

- **`bge-small-zh-v15`**: cold load `163–167 ms`, `p50` `15.7 ms` (1T) / `9.8 ms` (2T) / `6.4 ms` (4T), 1T CPU `15.5 ms`, RSS `+47.5 MB`
- **`minirbt-h256`**: cold load `192–237 ms`, `p50` `8.6 ms` (1T) / `6.5 ms` (2T) / `5.0 ms` (4T), 1T CPU `8.5 ms`, RSS `+36.0 MB`

Full 36-run raw device measurements are archived in [results/gm1901_bench.jsonl](../results/gm1901_bench.jsonl).

### 3.2 Full Comparison — All Trained Models (FP32 PyTorch Checkpoints)

Recommended release bundles remain **`bge-small-zh-v15` (MIT)** and **`minirbt-h256` (Apache-2.0)**. All `summary.json` files are archived in [results/training/](../results/training/).

> **License warning**: `uer/*` repositories do **not** declare an explicit license on Hugging Face and are included here strictly for research/benchmark reference. Do **not** redistribute `uer/*`-derived weights as audited open-source releases. `l2-h128` metrics are reconstructed from training log `task-241.log`.

| Run ID | Base Model | License Status | Params | `train-tune` | Hybrid `m>=1.0` | Hybrid `m>=2.0` | Hybrid `m>=3.0` | Hybrid `m>=4.0` |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `bge-small-zh-v15` ★ | `BAAI/bge-small-zh-v1.5` | **MIT** | `23.95M` | `91.33%` | `843/900` (`+46/-5`) | `839/900` (`+38/-1`) | `829/900` (`+28/-1`) | `822/900` (`+20/-0`) |
| `minirbt-h256` ★ | `hfl/minirbt-h256` | **Apache-2.0** | `10.35M` | `88.73%` | `829/900` (`+40/-13`) | `830/900` (`+31/-3`) | `820/900` (`+19/-1`) | `813/900` (`+12/-1`) |
| `minirbt-h288` | `hfl/minirbt-h288` | **Apache-2.0** | `12.31M` | `89.40%` | `828/900` (`+36/-10`) | `825/900` (`+28/-5`) | `821/900` (`+21/-2`) | `816/900` (`+14/-0`) |
| `hfl-rbt3` | `hfl/rbt3` | **Apache-2.0** | `38.48M` | `92.13%` | `840/900` (`+46/-8`) | `839/900` (`+39/-2`) | `835/900` (`+34/-1`) | `823/900` (`+21/-0`) |
| `l4-h512` | `uer/chinese_roberta_L-4_H-512` | Unspecified on HF (ref only) | `23.95M` | `91.47%` | `839/900` (`+45/-8`) | `835/900` (`+38/-5`) | `829/900` (`+29/-2`) | `821/900` (`+21/-2`) |
| `l4-h256` | `uer/chinese_roberta_L-4_H-256` | Unspecified on HF (ref only) | `8.77M` | `89.57%` | `827/900` (`+39/-14`) | `829/900` (`+34/-7`) | `828/900` (`+28/-2`) | `817/900` (`+15/-0`) |
| `l2-h128` | `uer/chinese_roberta_L-2_H-128` | Unspecified on HF (ref only) | `3.18M` | `86.47%` | `819/900` (`+34/-17`) | `816/900` (`+19/-5`) | `812/900` (`+11/-1`) | `805/900` (`+4/-1`) |

### 3.3 ONNX Export & Quantization (4 Explicitly Licensed Models)

Archived in [results/onnx-export/](../results/onnx-export/). All variants use vocab pruning (`21,128 -> 5,483`).

| Model | Variant | Raw Size | Deflated (zlib) | Hybrid `m>=2.0` (vs `LCP1`) |
| --- | --- | --- | --- | --- |
| `bge-small-zh-v15` (MIT) | `FP32` | `59.91 MB` | `55.06 MB` | `839/900` (`+38/-1`) |
| `bge-small-zh-v15` (MIT) | `INT8` | `24.07 MB` | `21.49 MB` | `839/900` (`+38/-1`) |
| `bge-small-zh-v15` (MIT) ★ | `INT8-full` | `15.28 MB` | `12.92 MB` | `838/900` (`+37/-1`) |
| `minirbt-h256` (Apache-2.0) | `FP32` | `24.07 MB` | `22.22 MB` | `830/900` (`+31/-3`) |
| `minirbt-h256` (Apache-2.0) ★ | `INT8` | `10.73 MB` | `9.66 MB` | `829/900` (`+30/-3`) |
| `minirbt-h256` (Apache-2.0) | `INT8-full` | `6.34 MB` | `5.29 MB` | `830/900` (`+31/-3`) |
| `minirbt-h288` (Apache-2.0) | `FP32` | `29.59 MB` | `27.35 MB` | `825/900` (`+28/-5`) |
| `minirbt-h288` (Apache-2.0) | `INT8` | `12.68 MB` | `11.43 MB` | `825/900` (`+28/-5`) |
| `minirbt-h288` (Apache-2.0) | `INT8-full` | `7.74 MB` | `6.49 MB` | `825/900` (`+28/-5`) |
| `hfl-rbt3` (Apache-2.0) | `FP32` | `98.77 MB` | `91.58 MB` | `839/900` (`+39/-2`) |
| `hfl-rbt3` (Apache-2.0) | `INT8` | `38.16 MB` | `34.58 MB` | `836/900` (`+34/-0`) |
| `hfl-rbt3` (Apache-2.0) | `INT8-full` | `24.99 MB` | `21.31 MB` | `836/900` (`+35/-1`) |

### 3.4 Offline Teacher Models (`train-tune`, 3,000 Groups)

Archived in [results/teacher-tune/](../results/teacher-tune/). Dict-weight Top-1 baseline on `train-tune` is `2359/3000` (`78.63%`).

| Teacher Model (Apache-2.0, offline only) | `alpha=0.0` Top-1 | Report |
| --- | --- | --- |
| `Qwen/Qwen2.5-0.5B-Instruct` | `2667/3000` (`88.90%`) | [qwen05b-period.json](../results/teacher-tune/qwen05b-period.json) |
| `Qwen/Qwen2.5-0.5B` | `2672/3000` (`89.07%`) | [qwen05b-base-period.json](../results/teacher-tune/qwen05b-base-period.json) |
| `Qwen/Qwen2.5-1.5B` (selected) | `2686/3000` (`89.53%`) | [qwen15b-base-period.json](../results/teacher-tune/qwen15b-base-period.json) |
