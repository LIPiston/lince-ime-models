# Changelog

## Documentation Cleanup — 2027-01-03 (No New Model Release)

- Slimmed down `README.md` and `README_en.md` into concise entry points covering positioning, `v2.2.0` download/checksum summary, compatibility with `rime-lince-android` 0.3.4/0.3.5, `docs/` navigation, and license summary.
- Created `docs/` and moved long-form/historical content into `benchmarks{,_en}.md`, `history{,_en}.md`, `onnx-integration{,_en}.md`, and `training{,_en}.md`.
- Aligned `MODEL_CARD{,_en}.md`, `lm/README.md`, and `lm/*_GUIDE*.md` to note that starting with `rime-lince-android` 0.3.5 (commit `d14224079`), both the pure-C++ `RLU1` runtime and `u1-lm.bin` weights (`assets/bundled/scored-lm/u1-lm.bin`, no `u3-lm`) are bundled in the APK and extracted on demand to `files/scored-lm/u1-lm.bin` with the `auto_correction` toggle (`0.3.4` and earlier did not bundle the weights).

## v2.2.0 — 2027-01-02

- Publish the `P1D-v4` frozen-selected `arm_general_u1_kl` GRU256 INT8 model as a GitHub Release (marked Latest): `u1-lm.bin` (`4,151,924` B, `RLU1`, pure C++ inference with zero ONNX Runtime) and the four-graph INT8 ONNX bundle `arm_general_u1_kl-gru256-int8-onnx-v2.2.0.zip`, plus `u1-lm.bin.manifest.json` and `SHA256SUMS`. The `v1.0.0` and `v2.1.0-experimental` tags, assets and notes remain unchanged.
- New untouched blind set `v4_blind_eval` (1,000 sentences x 3 = 3,000 rows, 500 general + 500 dialogue, zero overlap with prior corpora, single post-freeze pass): `.gram` top1/top3/top8 `1505/1778/1882` -> INT8 `zero_broken` (beta=0.1, lambda=0.5) `1521/1841/1995` (+16/+63/+113; general +5, dialogue +11; clean +6 fixed / 0 broken); `clean_safe_max` (beta=0.25) `1537/1852/1988` (clean 5/5/0).
- OnePlus 7 pure-C++ measurement (`scored-lm.cpp`, Debug, zero ORT): 13.7 ms cold load, RSS +4,376 KB (~+4.3 MiB), 56 queries p50 5.25 ms / p95 14.11 ms / max 20.28 ms, one 20 ms budget atomic fallback, `invalid=0`, no crash/ANR.
- Preserved limits: raw `Sentence` accuracy 34.1% still trails `.gram` 44.6% and `Qwen2.5-1.5B` 59.4%; small quantization-boundary differences vs ORT (mean 0.00057 nats, max 0.0349; 3,000/3,000 blind menu agreement); T1/T2/T4 probes were not flipped; old out-of-domain benchmarks are diagnostics only (`heldout-v7` 213->214, `short` 23->22, `multi` 21->22, post-unblinded `lattice` 125->124); the model is an optional side-loaded file (`files/scored-lm/u1-lm.bin`), not bundled in the `rime-lince-android` APK.
- License and provenance: the owner selected Apache-2.0 for the self-trained weights (consistent with the v2.1.0 grant); corpora `wikimedia/wikipedia` `20231101.zh` (CC-BY-SA-3.0 / GFDL), `silver/lccc` (MIT), AISHELL-1 custom speaker pool (Apache-2.0, not the official dev split), CrossWOZ (Apache-2.0), KdConv (Apache-2.0 per upstream repository root LICENSE; the internal v4 report mislabeled it MIT); offline teacher `Qwen/Qwen2.5-1.5B` (Apache-2.0, not redistributed); 5,483-entry character map; no corpora, chat logs, Qwen weights or runtime libraries are bundled.
- Full numbers and limits: [`lm/reports/U1_V4_REPORT_2027-01-02.md`](lm/reports/U1_V4_REPORT_2027-01-02.md).

## v2.1.0-experimental — 2027-01-02

- Publish actual independent GRU256/192/320 INT8 model bundles plus source tools; owner explicitly grants Apache-2.0 for these weights only, retaining separate map/tool notices.
- Resolve AISHELL publisher/license and transcript-to-intake provenance; correct local aishell_dev to a custom speaker pool, not official dev. Missing original tgz remains a traceability limitation, not a distribution ban.
- Add manifest-checked text-to-native frontier inference, reproducible packaging, bilingual model-bundle guides and complete license texts; no training data, Qwen, raw logs or runtime libraries.
- Preserve all experimental quality/latency caveats: failed INT8 full-ranking gate, reused proxy test, round3 GRU256 over12ms, replay/cold/end-to-end distinctions; old releases/tags and stable Latest unchanged.


## v2.0.1-experimental — 2027-01-02

- Completed portable training/inference/graph optimization/Debug native tools and bilingual guides. The v2.0.0 tag is preserved; the new prerelease ships source tools only.
- Fixed libonnxruntime.so.1 resolution by validating DT_NEEDED, SONAME, architecture, version and actual API compatibility, using only a private ignored symlink directory and process-local search path.
- All three widths completed original-sample CPU training/evaluation/calibration/export/unpacked inference; native checks resumed separately after the preserved loader interruption. No formal model retraining.
- Added per-round/pooled phone metrics, cold-process/replay distinctions and old-test limits; corrected the false 8ms claim for192. Full INT8 ranking gate still fails.
- Audited160620 CE rows and the5483-character map; corrected wholly-original-corpus/mixed-dictionary claims and separated Apache/LGPL source licenses.
- All three weight uploads await AISHELL wording and historical intake/source binding checks. The [audit](lm/DISTRIBUTION_AUDIT.md) separates training, data, character selection and weights. Stable v1 Latest/assets remain unchanged.

## v2.0.0-experimental — 2027-01-01

- The repository was renamed to [`LIPiston/lince-ime-models`](https://github.com/LIPiston/lince-ime-models); history, tags, issues, and earlier releases remain in place.
- Added a reusable character-GRU training pipeline in [`lm/training/`](lm/training/): explicit input conversion, group-disjoint train/tune/test splits, vocabulary generation/loading, GRU192/256/320 training, top1/3/8 evaluation, tune-only calibration, INT8 ONNX export, and score/ranking verification.
- Added an original micro sample and a CPU smoke command. The training guides explain how to replace the data with an authorized corpus, dependencies, and the runtime interface.
- Added a public GRU v2 experiment summary with OnePlus 7 standalone scorer latency, RSS, old-test diagnostic quality, the failed full-INT8 ranking gate, and simulated cache replay limits.
- No GitHub Release was created for this initial tag; v2.0.1 corrects its broad vocabulary-license wording. No GRU weights, training data, Qwen weights, failed D artifacts, or raw logs.

## v1.0.0 — 2026-12-26

The previous stable model bundles remain unchanged at the [v1.0.0 Release](https://github.com/LIPiston/lince-ime-models/releases/tag/v1.0.0).
