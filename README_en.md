# lince-ime-models

[中文](README.md) | **English**

[LIPiston/lince-ime-models](https://github.com/LIPiston/lince-ime-models) hosts lightweight on-device candidate reranking models and reusable training tools for `rime-lince-android`, including the pure-C++ character GRU release, training pipeline, and legacy ONNX bundles.

## Recommended Release: v2.2.0 (U1 Pure-C++ Character GRU)

[v2.2.0](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.2.0) (current Latest) publishes the frozen-selected `P1D-v4` `arm_general_u1_kl` model (3-layer character GRU256 INT8, 5,483-entry character map, BOS=2).

| Asset | Content | Size | SHA-256 |
| --- | --- | ---: | --- |
| `u1-lm.bin` | `RLU1` format, pure C++ inference (**zero ONNX Runtime**); bundled in `rime-lince-android` 0.3.5+ APK | `4,151,924` B | `4ca5ee2d8e2b9c6e5f09e3dce394b7dc05561edfa588a515795c557df6c71b9d` |
| `u1-lm.bin.manifest.json` | `RLU1` header and four-graph source hashes | `1,446` B | `82a4229c427d9c242cbaa88f514c0ab23b658951388cced878be0be9ba173b10` |
| `arm_general_u1_kl-gru256-int8-onnx-v2.2.0.zip` | `step-int8.onnx`, four `graphs/`, `vocab-pruned.txt`, `export.json`, `LICENSE`, `NOTICE.md` | `7,242,461` B | `e22dde015ab912aec8dea0cfd2bfc4184ffb31b8bc977f39354895d98834265f` |
| `SHA256SUMS` | Checksums for the three assets above | `278` B | — |

Summary metrics (full tables in [docs/benchmarks_en.md](docs/benchmarks_en.md) and [lm/reports/U1_V4_REPORT_2027-01-02.md](lm/reports/U1_V4_REPORT_2027-01-02.md)):

- **Blind set `v4_blind_eval` (3,000 rows)**: `.gram` top1/top3/top8 `1505/1778/1882` -> `zero_broken` (beta=0.1, lambda=0.5) `1521/1841/1995` (`+16/+63/+113`; clean 6 fixed / 0 broken).
- **OnePlus 7 pure C++ (Debug, zero ORT)**: cold load `13.7 ms`, RSS `+4,376 KB` (~`+4.3 MiB`), 56 queries p50 `5.25 ms` / p95 `14.11 ms` / max `20.28 ms` (one 20 ms budget atomic fallback, `invalid=0`).
- **Limits**: raw `Sentence` accuracy `34.1%` still trails `.gram` `44.6%` and `Qwen2.5-1.5B` `59.4%`; keep `qwen-zh-hans.gram`.

Verify downloads:

```sh
sha256sum --ignore-missing -c SHA256SUMS
```

## Compatibility with `rime-lince-android`

- Starting with `rime-lince-android` **0.3.5** (commit `d14224079`), both the pure-C++ `RLU1` inference runtime (`direct-rime/src/main/cpp/scored-lm.{h,cpp}`) and the **`u1-lm.bin` weights** are bundled in the APK (`assets/bundled/scored-lm/u1-lm.bin`, extracted on demand to app-private `files/scored-lm/u1-lm.bin` with the `auto_correction` toggle, zero ONNX Runtime; there is no `u3-lm`).
- When missing or exceeding the `20 ms` budget, the batch atomically falls back to `.gram`. `0.3.4` and earlier did not bundle `u1-lm.bin`.

## Documentation

- **Guides (`docs/`)**:
  - [Benchmarks](docs/benchmarks_en.md) — full comparison tables and device metrics for v2.2.0, v2.1.0, and v1.0.0
  - [History & Legacy Bundles](docs/history_en.md) — `v2.1.0-experimental`, `v2.0.1-experimental`, `v1.0.0` manifests and repository layout
  - [v1 ONNX Integration & On-Demand Findings](docs/onnx-integration_en.md) — cross-encoder protocol and daily-use guidance
  - [Training & Export Reproduction](docs/training_en.md) — v1 CLI workflow and v2 training entry point
- **Core references**:
  - [MODEL_CARD_en.md](MODEL_CARD_en.md) · [CHANGELOG_en.md](CHANGELOG_en.md) · [THIRD_PARTY_NOTICES_en.md](THIRD_PARTY_NOTICES_en.md)
- **Character-GRU tools & reports (`lm/`)**:
  - [lm/README.md](lm/README.md) · [lm/TRAINING_GUIDE_en.md](lm/TRAINING_GUIDE_en.md) · [lm/PRETRAINED_GUIDE_en.md](lm/PRETRAINED_GUIDE_en.md) · [lm/reports/U1_V4_REPORT_2027-01-02.md](lm/reports/U1_V4_REPORT_2027-01-02.md) · [lm/DISTRIBUTION_AUDIT.md](lm/DISTRIBUTION_AUDIT.md)

## License Summary

- **Docs, manifests, and self-trained GRU weights (v2.1.0 / v2.2.0)**: **Apache-2.0** (see [LICENSE](LICENSE)).
- **`scripts/`**: retains `# SPDX-License-Identifier: LGPL-2.1-or-later`; `lm/training/` distinguishes Apache-2.0 and LGPL-2.1-or-later per file SPDX header.
- **v1.0.0 bundles**: `bge-small-zh-v15` (MIT), `minirbt-h256/h288` and `hfl-rbt3` (Apache-2.0).
- **Corpora and offline teacher (not redistributed)**: `wikimedia/wikipedia` (CC-BY-SA-3.0 / GFDL), `silver/lccc` (MIT), AISHELL-1 (Apache-2.0, custom speaker pool, not official dev), CrossWOZ (Apache-2.0), KdConv (Apache-2.0 per upstream root LICENSE), `Qwen/Qwen2.5-1.5B` (Apache-2.0). Full details in [THIRD_PARTY_NOTICES_en.md](THIRD_PARTY_NOTICES_en.md).
