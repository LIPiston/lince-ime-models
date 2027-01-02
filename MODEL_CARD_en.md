# Model Card: `lince-ime-models`

[中文](MODEL_CARD.md) | **English**

Lightweight, non-LLM neural cross-encoder rerankers for Chinese IME (e.g., Rime / Android) candidate reranking, fine-tuned via listwise distillation on zero-leakage public corpora and quantized to INT8 ONNX with pruned single-character vocabularies.

> **Current recommended release**: [v2.2.0 `arm_general_u1_kl` (U1 pure-C++ character GRU)](#v220-arm_general_u1_kl-p1d-v4-character-gru-release) below is the current Latest release. The first part preserves the stable cross-encoder bundles from the [v1.0.0 Release](https://github.com/LIPiston/lince-ime-models/releases/tag/v1.0.0).

## Model Variants

| Model ID | Base Model | License | Quantization | Vocab | Bundle Size | `model.onnx` Size |
| --- | --- | --- | --- | --- | --- | --- |
| `bge-small-zh-v15` ★ | `BAAI/bge-small-zh-v1.5` | MIT | `INT8-full` (MatMul + Gemm + Gather) | `21,128 -> 5,483` | `13,557,120` B (12.93 MB) | `16,025,051` B |
| `minirbt-h256` ★ | `hfl/minirbt-h256` | Apache-2.0 | `INT8` (MatMul + Gemm) | `21,128 -> 5,483` | `10,140,456` B (9.67 MB) | `11,251,564` B |
| `minirbt-h288` | `hfl/minirbt-h288` | Apache-2.0 | `INT8-full` (MatMul + Gemm + Gather) | `21,128 -> 5,483` | `6,816,663` B (6.50 MB) | `8,111,503` B |
| `hfl-rbt3` | `hfl/rbt3` | Apache-2.0 | `INT8-full` (MatMul + Gemm + Gather) | `21,128 -> 5,483` | `22,360,832` B (21.32 MB) | `26,201,294` B |

Exact SHA-256 digests are recorded in [models/manifest.json](models/manifest.json).

## Intended Use

- On-device **same-length homophone candidate reranking** over the top-K candidates produced by a Chinese IME engine (e.g. `librime`).
- Designed as an optional downloadable add-on, optionally layered after a fast static `LCP1` exact-pair table.
- Strictly **not** a generative model / LLM and does not send user text over the network.

## Training Data & Zero-Leakage Protocol

Strictly uses training/development splits only (zero test/val/acceptance leakage):

1. **AISHELL-1 custom speaker pool** (historical local name dev, not the official dev split; OpenSLR SLR33, Apache-2.0): excludes acceptance speakers where `sha256(speaker)%100 < 20`.
2. **KdConv `train`** (`film`, `music`, `travel` `train.json`, Apache-2.0).
3. **CrossWOZ `train`** (`train.json`, Apache-2.0).
4. **Internal `train-tune` split**: deterministic 5% slice strictly inside the training pool (`sha256("neural-tune:" + source_group)%100 < 5`) used for early stopping and checkpoint selection.
5. **Total distillation groups**: `184,527` empirical homophone groups + `150,000` soft-labeled groups scored offline on desktop GPU by `Qwen/Qwen2.5-1.5B` (Apache-2.0; offline teacher only, not distributed).
6. **Vocabulary pruning**: keeps special tokens, printable ASCII, common Chinese punctuation, and single characters appearing in `rime/rime-lince` `cn_dicts/{base,ext}.dict.yaml` (`21,128 -> 5,483`).

## Evaluation Results

### Accuracy — 900 Real `librime` Top-5 Cases

Composed of `AISHELL-1` (300) + `KdConv+CrossWOZ test` (300) + `KdConv-dev+CrossWOZ-val` (300). Theoretical Top-5 ceiling: `894/900`.

| Configuration | Top-1 Accuracy | Delta vs Previous Layer |
| --- | --- | --- |
| Baseline Rime | `704/900` (`78.22%`) | — |
| Static `LCP1` | `802/900` (`89.11%`) | `+98/-0` vs Baseline |
| `LCP1` + `bge-small-zh-v15` (`m>=1.0`) | `843/900` (`93.67%`) | `+45/-4` vs `LCP1` |
| `LCP1` + `bge-small-zh-v15` (`m>=2.0`, default) | `838/900` (`93.11%`) | `+37/-1` vs `LCP1` |
| `LCP1` + `bge-small-zh-v15` (`m>=4.0`) | `822/900` (`91.33%`) | `+20/-0` vs `LCP1` |
| `LCP1` + `minirbt-h256` (`m>=2.0`, default) | `829/900` (`92.11%`) | `+30/-3` vs `LCP1` |
| `LCP1` + `minirbt-h256` (`m>=3.0`) | `821/900` (`91.22%`) | `+20/-1` vs `LCP1` |

### Mobile Latency & Memory (Real ARM64 Hardware)

Measured with [bench/ort_mobile_bench.cpp](bench/ort_mobile_bench.cpp) on **OnePlus 7 (GM1901, Snapdragon 855, `arm64-v8a`)**, ONNX Runtime `1.21.0`, `batch=5`, `seq=10`:

| Model | Cold Load | `p50` (1T) | `p50` (2T) | `p50` (4T) | 1T CPU | RSS Delta |
| --- | --- | --- | --- | --- | --- | --- |
| `bge-small-zh-v15` (`INT8-full`) | `163–167 ms` | `15.7 ms` | `9.8 ms` | `6.4 ms` | `15.5 ms` | `+47.5 MB` |
| `minirbt-h256` (`INT8`) | `192–237 ms` | `8.6 ms` | `6.5 ms` | `5.0 ms` | `8.5 ms` | `+36.0 MB` |

Additional trained candidates (`minirbt-h288`, `hfl/rbt3`, `uer/chinese_roberta_L-2_H-128`, `uer/chinese_roberta_L-4_H-256`, `uer/chinese_roberta_L-4_H-512`), offline `Qwen2.5` teacher evaluations, ONNX quantization comparisons, and all 36 raw GM1901 device benchmark rows are archived under [results/](results/). Note that `uer/*` repositories do **not** declare an explicit license on Hugging Face and are **not** recommended for redistribution.

## Limitations & On-Demand Usage Recommendations

- **Use this class of model strictly on demand, not as an always-on global reranker**: in real daily use with `rime-lince-android` (running `qwen-zh-hans.gram` + `translator/contextual_suggestions: true` with 2–4 character chunked commits), most local phrasing gains are already captured at decode time by the grammar model. Running a bidirectional cross-encoder unconditionally on every keystroke can hurt typing feel via candidate jitter, demotion of high-frequency function words, and late async swaps.
- Trigger inference only for **low-confidence ties, long-range topic disambiguation beyond the grammar n-gram window, or correction branches**; bypass short 1–2 char words, high-frequency words, and confident decoder outputs.
- Always enforce **same-length candidate comparison** (preferably by Unicode code-point length) so heterogeneous candidate pools and length bias never corrupt scoring.
- Use a conservative margin threshold (default `bestScore - top1Score >= 2.0` or higher), preserve original order on ties, enforce a strict latency timeout, and avoid mutating already-rendered candidates asynchronously.
- Vocabulary is pruned to single characters covering `rime/rime-lince` dictionaries + ASCII + common Chinese punctuation; rare out-of-vocab characters map to `[UNK]=1`.
- Benchmark accuracy reflects simplified Chinese speech/dialogue domains; domain-specific jargon or mixed-script slang may perform differently.

## v2.2.0 `arm_general_u1_kl` (P1D-v4) character-GRU release

[v2.2.0](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.2.0) (current Latest)
publishes the frozen-selected `P1D-v4` `arm_general_u1_kl` GRU256 INT8 model. Full
report: [`lm/reports/U1_V4_REPORT_2027-01-02.md`](lm/reports/U1_V4_REPORT_2027-01-02.md).

### Variants and files

| Model ID | Architecture | License | Quantization | Character map | Asset | Size | SHA-256 |
| --- | --- | --- | --- | --- | --- | ---: | --- |
| `arm_general_u1_kl` (`RLU1`, pure C++, zero ORT) | 3-layer character GRU, hidden 256, BOS=2 | **Apache-2.0** | projected INT8 frontier | `5,483` (5 special + 5,478 characters) | `u1-lm.bin` | `4,151,924` B | `4ca5ee2d8e2b9c6e5f09e3dce394b7dc05561edfa588a515795c557df6c71b9d` |
| same | same | **Apache-2.0** | dynamic INT8 (ORT per-channel QInt8 MatMul/Gemm/Gather) | same | `arm_general_u1_kl-gru256-int8-onnx-v2.2.0.zip` | `7,242,461` B | `e22dde015ab912aec8dea0cfd2bfc4184ffb31b8bc977f39354895d98834265f` |

- `u1-lm.bin.manifest.json` (`1,446` B, SHA-256 `82a4229c427d9c242cbaa88f514c0ab23b658951388cced878be0be9ba173b10`): `hidden=256`, `layers=3`, `vocab=5483`, `input_dim=768`, `embedding_zero_point=129`, `embedding_scale=0.03387279435992241`, `vocab_entries=5478`, `payload_checksum=0xfb6592b7a5ff6583`.
- The ONNX bundle contains `step-int8.onnx` (`4,105,309` B, SHA-256 `71a10d7b09696feab4ea1d9514039bc4dd8451753faa83904f75ec0ea1dd812d`), four `graphs/` (`input-projection`, `core-projected`, `frontier-quant`, `batched-head-softmax`), `vocab-pruned.txt` (`21,808` B, SHA-256 `79996a129ce4a666c93003baaa6a90585f7fa6961987c5b40947d9dac3b955eb`), `export.json`, `LICENSE`, `NOTICE.md` and an inner `SHA256SUMS`. `export.json`: `width=256`, `cell_max_abs_error=7.62939453125e-06`, `source_checkpoint_sha256=354c886204238ff555e3da87a4a3056b55cf3256cc03b051200b827a4b4af883`, `torch 2.11.0+cu128`, `ort 1.32.0`, `initializer_copies_verified=31`; `step-fp32.onnx` (`16,002,063` B) is not shipped.
- The outer `SHA256SUMS` (`278` B) covers the three assets above.

### Intended use and integration

- Scores character sequences (`log P(candidate | context)`) over the candidate set the IME **already produced**, for contextual disambiguation and low-confidence reinforcement; it is not a chat model, candidate generator, Rime `.gram` or APK; keep `qwen-zh-hans.gram`.
- Starting with `rime-lince-android` **0.3.5** (commit `d14224079`), `u1-lm.bin` is bundled in the APK at `assets/bundled/scored-lm/u1-lm.bin` and extracted on demand to app-private `files/scored-lm/u1-lm.bin` with the `auto_correction` toggle (there is no `u3-lm`; `0.3.4` and earlier did not bundle it). When the model is missing, a query exceeds the 20 ms budget, or UTF-8 is invalid, the whole batch atomically falls back to the legacy `.gram` totals.
- The pure-C++ runtime `scored-lm.cpp` (`-O3 -ffp-contract=off`, ARM64 `asimddp` dotprod path with NEON/scalar fallback) needs **no ONNX Runtime**; it is built into `rime-lince-android` **0.3.4 / 0.3.5** (**0.3.5** merges `scored_lattice_enabled` into the `auto_correction` toggle; initial Debug integration commit was `a5154ef13`).

### Training data and provenance

Warm-started from this project's own v2.1.0 self-trained GRU256 checkpoint; no MiniRBT/Qwen pretrained parameters and no rejected D labels were consumed.

| Source | Role / rows | License | Provenance |
| --- | --- | --- | --- |
| `wikimedia/wikipedia` `20231101.zh` | general: train 10,000 + CE 9,760; tune 600; blind 500 sentences | CC-BY-SA-3.0 / GFDL | dataset sha `b04c8d1ceb2f5cd4588862100d08de323dccfbaa` |
| `silver/lccc` (`lccc_base_valid.jsonl.gz`) | dialogue: train 2,400 + CE 7,840; tune 600; blind 500 sentences | MIT | revision `5bd582fa28cd7143f2f9c852e08e23089d677c44`; file sha256 `5cc27e7ac3447c5a31386178f82ff01cab56e27827445ef8d429809301491759` |
| AISHELL-1 custom speaker pool | spoken: train 3,600 + CE 15,000 | Apache-2.0 | local licensed intake, 311 allowed speakers (`hash(group)%100>=20`); historical name `aishell_dev`, **not the official dev split** |
| CrossWOZ `train` + KdConv `train` slice | dialogue: train 2,000 + CE extra 3,000 | Apache-2.0 / Apache-2.0 | both official repository root LICENSE files; slice excludes all prior eval/tune/blind hashes |
| `Qwen/Qwen2.5-1.5B` (offline teacher) | KL targets on training data only | Apache-2.0 (not redistributed) | revision `8faed761d45a263340a0528343f099c05c9a4323`; 379,166 unique training `Sentence` strings / 1,508,720 tokens; tune/blind never scored |

- Splits: train 18,000 sentences / 54,000 rows (general_written 10,000, spoken_aishell 3,600, dialogue 4,400); Stage A CE warmup 50,000 sentences; tune 1,200 sentences / 3,600 rows; blind `v4_blind_eval` 1,000 sentences / 3,000 rows (500 general + 500 dialogue), zero overlap with prior corpora and v4 tune/train, 0 student-OOV sentences.
- Training: Stage A general CE 1500 steps, selected step 1000 (549.7 s); CE arm general CE + `0.3*KL(T=1.5)`, selected step 0; U1 arm adds U1 unified listwise CE (`beta=1.00, lambda_edit=2.0`), selected step 2500. After freezing, only `v4_tune` selected `arm_general_u1_kl` + `zero_broken` (`beta=0.1, lambda=0.5`).
- The 5,483-entry `vocab-pruned.txt` is an ordered subset of the official MiniRBT vocabulary reused byte-for-byte from the v1 bundle; no corpora, chat logs, Qwen weights, raw logs or runtime libraries are shipped.

### Evaluation

New untouched blind set `v4_blind_eval` (1,000 sentences x 3 = 3,000 rows, single post-freeze pass):

| Configuration | Precision | Tier | top1 | top3 | top8 | typo_top1 | clean fixed/broken/net | raw `Sentence` vs `.gram` (n=2,244) |
| --- | --- | --- | ---: | ---: | ---: | ---: | --- | --- |
| `.gram` baseline | — | — | 1505 (50.2%) | 1778 | 1882 | 883 | 0/0/+0 | — |
| **`arm_general_u1_kl`** | INT8 | **zero_broken** | **1521 (50.7%)** | **1841** | **1995** | **893** | **6/0/+6** | **34.1% vs 44.6%** |
| `arm_general_u1_kl` | INT8 | clean_safe_max | 1537 (51.2%) | 1852 | 1988 | 915 | 5/5/0 | 34.1% vs 44.6% |
| `arm_general_u1_kl` | FP32 | zero_broken | 1523 (50.8%) | 1841 | 1994 | 895 | 6/0/+6 | 34.2% vs 44.6% |
| `arm_general_u1_kl` | FP32 | clean_safe_max | 1538 (51.3%) | 1852 | 1990 | 916 | 5/5/0 | 34.2% vs 44.6% |
| `v2_gru256` (v2.1.0) | INT8 | zero_broken | 1507 (50.2%) | 1842 | 2009 | 876 | 9/0/+9 | 24.1% vs 44.6% |
| `Qwen2.5-1.5B` (reference) | — | zero_broken | 1543 (51.4%) | 1863 | 2054 | 915 | 6/0/+6 | 59.4% vs 44.6% |

- Versus `.gram`: top1 `+16`, top3 `+63`, top8 `+113`; general `+5` (812->817, clean net +3 / 0 broken), dialogue `+11` (693->704, clean net +3 / 0 broken); clean rows: 6 fixed, 0 broken. `clean_safe_max` is top1 `+32` versus `.gram` (clean 5/5/0).
- Old out-of-domain benchmarks (`zero_broken`, diagnostics only): `heldout-v7` 213->214, `short` 23->22, `multi` 21->22, post-unblinded `lattice` 125->124 (top8 156->162, +6); `T1/T2/T4` probes were not flipped.
- Out-of-domain raw `Sentence` (U1 INT8 / `.gram`): heldout 51.1%/27.3% (n=88), short 85.7%/57.1% (14), multi 35.7%/60.7% (28), lattice 40.9%/65.5% (171).
- INT8 agreement (frozen evaluation): raw LM top1 agreement `99.2%` (3523/3552), full-ranking agreement `76.8%`, max `0.495` / mean `0.0455` nats; menu top1 agreement `zero_broken` 3773/3778 (99.9%), `clean_safe_max` 3776/3778 (99.9%).
- Android pure-C++ vs ORT eval rows (3,552 rows): max abs diff `0.0348797`, mean `0.000571`, p99 `0.00778`; 11 rank and 3 top-1 mismatches; 3,000 blind candidates replayed through U1 with C++ LM scores: `menu_bad=0`.
- OnePlus 7 (GM1901, Android API 36, `arm64-v8a`, Debug APK): cold load `13.7 ms` (`load_us=13738`), RSS `455,172 -> 459,548 KB` (`+4,376 KB`, about `+4.3 MiB`); 56 queries `query_us` p50 `5.25 ms` / p95 `14.11 ms` / max `20.28 ms` (`infer_us` p50 `5.12 ms` / p95 `13.99 ms` / max `20.18 ms`); one 20 ms budget atomic fallback (query 15, `nodes=65`), `queries=56 applied=55 fallbacks=1 budget=1 invalid=0`, no crash/ANR observed. Host `ctest` 3/3; JVM unit tests 659/659; `tools/lince` 52 tests OK.

### Limitations

- Raw `Sentence` accuracy `34.1%` still trails `.gram` `44.6%` and `Qwen2.5-1.5B` `59.4%`; the blind gain comes from U1 listwise training and candidate routing, not a raw language-model win.
- `v4_blind_eval` is the only clean generalization measurement in this round; heldout-v7 / short / multi / extras are old out-of-domain diagnostics and lattice is a post-unblinded control.
- C++ and ORT cannot match bit-exactly at `DynamicQuantizeLinear` boundaries (0.01–0.035 nat); the 3,000-row blind menus agree, but raw ranking still differs on 11 rank rows and 3 top-1 rows.
- Phone latency is a single-device Debug sample including one 20 ms budget fallback; no Release build, clean-install default, Direct Boot, four-ABI, external engine-slot or long-run stability verification. The `p2g_lm` session-option difference predates U1 and is not a U1 algorithm difference.
- Starting with `rime-lince-android` **0.3.5**, `u1-lm.bin` is bundled in the APK (`assets/bundled/scored-lm/u1-lm.bin`, extracted on demand to `files/scored-lm/u1-lm.bin`); `0.3.4` and earlier did not bundle it. Experimental release, without warranty. Full details: [`lm/reports/U1_V4_REPORT_2027-01-02.md`](lm/reports/U1_V4_REPORT_2027-01-02.md).

## v2 character-GRU boundary

[`lm/training/`](lm/training/) can train three-layer character GRU192, GRU256, or GRU320 models from a trainer's own authorized corpus and export dynamic INT8 ONNX. GRU256 is the balance comparison from this run, GRU192 is the lightweight comparison, and GRU320 is the reference. The model scores the complete candidate set produced by an IME; it is not a chat model, generator, Rime `.gram`, or APK. Keep the existing `qwen-zh-hans.gram` and use the scorer only for low-confidence reinforcement.

On OnePlus 7, standalone scorer merged p95 was `11.923/9.802/14.648 ms` (256/192/320), with RSS deltas `28.48/26.61/31.41 MiB`. The frozen old test is a repeated diagnostic, not a new blind test; old-test corrected/harmed counts were GRU256 `47/2`, GRU192 `36/1`, and GRU320 `39/1`. Full INT8 ranking agreement was `86.35%` for GRU256 and `88.65%` for GRU192, below the full-ranking gate, so speed alone does not support a production recommendation. Simulated key replay and independent cold-start full-group scorer results are separate; replay is not a real pinyin decoder chain. End-to-end input action latency, normal production input, and protected input were not accepted. See [`lm/reports/GRU_V2_REPORT_2027-01-01.md`](lm/reports/GRU_V2_REPORT_2027-01-01.md) and [`lm/TRAINING_GUIDE_en.md`](lm/TRAINING_GUIDE_en.md).

[v2.1.0-experimental](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.1.0-experimental)
supplies **three independent GRU256/192/320 INT8 ONNX experimental model bundles** plus reusable training tools.
256 is the tune-selected research balance, 192 is lighter, and 320 is a reference. The full-ranking quantization gate still fails, so these are not production recommendations.
The [model-bundle guide](lm/PRETRAINED_GUIDE_en.md) / [中文](lm/PRETRAINED_GUIDE.md) gives a working native Debug example, interfaces and private-runtime setup.

The real CE corpus contains 92,510 AISHELL-1, 46,728 KdConv and 21,382 CrossWOZ rows; competition groups were synthesized, while rejected D labels were not consumed.
OpenSLR, its metadata mirror and the original AISHELL authors explicitly state Apache-2.0. The transcript, reconstructed intake and frozen CE hashes are now bound.
`aishell_dev` is a historical name for this project's custom speaker pool, **not the official dev split**. The original tgz is unavailable; no official-archive verification is claimed.
The 5,483-token map is an ordered subset of the official MiniRBT vocabulary reused from v1, not a mixed-dictionary copy. Corpus, map and self-trained-weight rights are treated separately in the
[distribution audit](lm/DISTRIBUTION_AUDIT.md) and bundled NOTICE / weight-license files; a data license does not choose the weight license.
No corpora, chat records, Qwen, raw logs, runtime libraries or failed D artifacts are included. The earlier [v2.0.1 source prerelease](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.0.1-experimental) is preserved.

GRU256 round 3 p95 was 12.373 ms; GRU192 passed 12 ms in all three rounds. None reached an independent pooled p95 of 8 ms.
