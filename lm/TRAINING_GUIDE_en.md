# Character GRU training and inference

> **Current release**: For downloading the recommended `v2.2.0` pure-C++ character GRU (`u1-lm.bin` / `arm_general_u1_kl`), see root [README_en.md](../README_en.md) and [U1_V4_REPORT_2027-01-02.md](reports/U1_V4_REPORT_2027-01-02.md).

[中文](TRAINING_GUIDE.md) · [CLI source](training/pipeline.py) · [Validation record](reports/SOURCE_VALIDATION_2027-01-01.md) · [Experiment and limitations](reports/GRU_V2_REPORT_2027-01-01.md)

Use your own authorized corpus to train a three-layer GRU192, GRU256 or GRU320. It scores existing IME candidates with `sum log P(candidate | BOS + context)`, without EOS or length normalization. It is not a chat model, pinyin candidate generator, `.gram`, APK, or a file directly importable into Rime. Retain the original candidate set and `.gram`; production protection and hard timeouts require separate integration.

## Install and run the CPU sample

Run from the repository root with Python 3.10+. Native Linux checks additionally require `readelf`, CMake 3.24+, and a C++17 compiler. The Python sample requires neither a GPU nor a sibling Android checkout, personal files, or model caches.

```sh
python3 -m venv .venv
.venv/bin/pip install -r lm/training/requirements.txt
.venv/bin/python -m unittest lm.training.test_data -v
.venv/bin/python -m lm.training.smoke --output runs/cpu-smoke
```

The original 24-row synthetic sample trains each width for three steps. It prepares splits and vocabulary, trains, evaluates tune/test, calibrates, exports FP32 and dynamic INT8, partitions graphs, and compares inference after copying/unpacking. `verify-int8.json` retains `passed:false` if its gate fails; workflow completion is not proof of model quality. Use new output directories; existing results are not overwritten.

Tested dependencies: Python 3.12, PyTorch 2.11.0+cu128 (CPU execution here), NumPy 2.5.5, ONNX 1.24.0, ORT 1.32.0; see [`requirements-tested.txt`](training/requirements-tested.txt). Install the appropriate PyTorch build for your platform; CUDA is unnecessary for the sample. Full training benefits from a GPU; historical budget-matched experiments used an RTX 5060. Do not extrapolate training time or accuracy from this tiny sample.

## Bring your own data

UTF-8 JSONL, JSONL.GZ, or JSON arrays are accepted:

```json
{"id":"example-001","namespace":"my-corpus","group_id":"speaker12-dialogue3","speaker":"speaker12","dialogue_id":"dialogue3","context":"今天的天气","target":"很好","candidates":["很好","好看","好喝"]}
```

A stable `group_id` is mandatory. The converter joins records sharing a group, speaker, or dialogue within a namespace into connected components before splitting. Reconcile identities across corpora yourself; do not use namespaces to hide related speakers. Sources without speaker/dialogue metadata still need meaningful groups, not row numbers. IDs must be unique.

Supplied candidates must contain the gold target; the converter rejects gold injection. If candidates are omitted, only the target is used, which supports training but cannot meaningfully evaluate ranking. Preserve full contexts and candidate order. Obtain data and permission from the owners' official channels and record versions and hashes; the tool downloads nothing. Do not include user inputs, chat exports, or unauthorized data.

```sh
python -m lm.training.pipeline prepare --input /path/to/approved.jsonl \
  --output runs/data --test-percent 10 --tune-percent 10 --seed my-corpus-v1
```

Whole components are assigned by stable SHA256. In test/tune/train priority order, cross-split exact contexts, targets, candidates and shared eight-character substrings are removed, along with identical records. Empty partitions cause failure; do not move training data into test and call it blind. The manifest records rules, counts, removals and hashes. Vocabulary is derived from train only, reserving `<pad>`, `<unk>`, `<bos>`. Alternatively supply your own audited character vocabulary with `--vocab`. Checkpoints bind its full byte SHA256, rejecting same-size reordered vocabularies.

## Train, evaluate and calibrate

```sh
python -m lm.training.pipeline train --data runs/data --output runs/gru256 \
  --width 256 --steps 12000 --batch-size 64 --seed 20270101 --device cuda \
  --gru-dropout .1 --context-dropout .3 --lr .001 --weight-decay .01
python -m lm.training.pipeline evaluate --data runs/data --checkpoint runs/gru256/best.pt \
  --split tune --output runs/gru256/tune.jsonl
python -m lm.training.pipeline calibrate --scores runs/gru256/tune.jsonl \
  --output runs/gru256/calibration.json
python -m lm.training.pipeline evaluate --data runs/data --checkpoint runs/gru256/best.pt \
  --split test --output runs/gru256/test.jsonl
```

Change width and output directory for 192 or 320. For a short CPU run use `--device cpu --steps 3 --batch-size 2 --eval-every 2 --threads 2`. Train reads train only and selects `best.pt` by tune character cross-entropy. The training record includes actual target characters, seed, parameters, settings, and hashes of code, vocabulary and data manifest. Freeze data, sampling, character budget and selection rules before comparing widths.

This portable reference recipe uses FP32. Historical full experiments used BF16 forward and a different frozen sample stream. Without the historical data/vocabulary, these commands do not reproduce the historical weights byte for byte. Do not label the phone measurements below as measurements of your newly trained sample.

Calibration is descriptive neural-score normalization and a margin quantile. It checks the companion evaluation summary's tune provenance and score hash. It is not the historical `.gram` proxy scale/bias/τ10/flip8 gate or a validated production trigger. Develop on train/tune, freeze, then evaluate test once.

## Export and minimal inference

```sh
python -m lm.training.pipeline export --data runs/data --checkpoint runs/gru256/best.pt \
  --output runs/gru256-onnx
python -m lm.training.pipeline verify --data runs/data --checkpoint runs/gru256/best.pt \
  --onnx runs/gru256-onnx/model-int8.onnx --split tune --output runs/gru256-onnx/verify.json
python -m lm.training.infer --bundle runs/gru256-onnx --context 今天天气 --candidates 很好 好看 好喝
python -m lm.training.optimize --model runs/gru256-onnx/model-int8.onnx \
  --output runs/gru256-onnx/graphs --width 256
```

Exports include FP32/actual dynamic per-channel QInt8 graphs, `vocab.txt` and `export.json` with sizes and hashes. The torch-free `infer` module requires only NumPy/ORT, verifies bundle integrity, and returns scores in input order plus ranking indices. It uses sequential batch1 scoring. Dynamic activation quantization depends on batching; batch1 does not establish equivalence with native frontier/trie scoring.

ONNX step inputs are `ids:int64[batch]`, `state:float32[3,batch,width]`; outputs are `logp:float32[batch,vocab]` and `next_state`. Advance BOS and context, then sum each complete candidate's selected log probabilities. Default verification gates are maximum total-score difference ≤0.25 and full-order agreement ≥99.5%. Failure exits nonzero; `--no-fail` only records diagnostics and never changes `passed`. The real experiment's INT8 full-ranking gate failed, regardless of tiny-sample results.

## Independent native Debug scorer and private ORT runtime

Obtain compatible headers and libraries from official ONNX Runtime releases and headers from the official nlohmann/json project. All paths are explicit; no sibling checkout or ignored vendor tree is required by the source.

```sh
cmake -S lm/training/native -B lm/build/gru-debug -G Ninja -DCMAKE_BUILD_TYPE=Debug \
  -DORT_HEADERS=/path/to/ort/include -DORT_LIBRARY=/path/to/libonnxruntime.so.VERSION \
  -DJSON_INCLUDE=/path/to/json/include -DVOCAB_SIZE=YOUR_VOCAB_SIZE
cmake --build lm/build/gru-debug -j2
python -m lm.training.runtime --library /path/to/libonnxruntime.so.VERSION \
  --headers /path/to/ort/include --binary lm/build/gru-debug/gru_256 \
  --expected-version YOUR_ORT_VERSION --output lm/build/ort-private
```

The helper checks DT_NEEDED, actual SONAME, ELF architecture, runtime version and support for the build header's API before creating a private symlink inside an ignored workspace directory. It uses no sudo, shared installation changes, or global environment changes. Different release numbers are accepted only if the library actually provides the requested API: API21 and runtime1.32.0 were checked with `GetApi(21)` here. Existing runtime directories are not overwritten. `--run` can launch the checked binary with a subprocess-local library path; otherwise use a one-command assignment, never a global export.

Native JSONL rows have `id`, `context_ids`, `candidate_ids` (an ordered list of token lists). Encode characters with the exported vocabulary, UNK=1. The runner adds BOS=2; do not include BOS in context_ids.

```sh
LD_LIBRARY_PATH="$PWD/lm/build/ort-private" lm/build/gru-debug/gru_256 \
  --mode projected --graphs runs/gru256-onnx/graphs --threads 2 \
  --input /path/to/native-input.jsonl --scores runs/native-scores.jsonl \
  --seconds 60 --warmup 3 --cache 0
python -m lm.training.native_check --binary lm/build/gru-debug/gru_256 \
  --model runs/gru256-onnx/model-int8.onnx --graphs runs/gru256-onnx/graphs \
  --input /path/to/native-input.jsonl --runtime lm/build/ort-private --output runs/native-check
```

`native_check` compares every score and full order against the original graph with cache disabled/enabled, requiring maximum difference strictly <1e-5 and identical full rankings. Pass all three optional dependency arguments to `smoke` to include native checks. These are independent host tools, not Android or end-to-end IME integration; phone builds require separate NDK/arm64 dependencies and a device protocol.

## Source package and verification

The [v2.1.0-experimental prerelease](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.1.0-experimental) supplies one explicitly named `source-tools` asset and three separately named model bundles. Rebuild the source asset from a Git clone:

```sh
python -m lm.training.package_source --ref v2.1.0-experimental --output dist/source-tools.zip
```

The packager reads only the selected Git commit's training source, documentation, original sample and aggregate metrics. It records the source commit, file hashes/sizes and SHA256SUMS, without scanning local corpora, weights or logs. Run `sha256sum -c SHA256SUMS` from the extracted root. The [validation record](reports/SOURCE_VALIDATION_2027-01-01.md) distinguishes the preserved native loader failure from the separately resumed checks; it does not claim one uninterrupted successful smoke.

## License

File SPDX headers distinguish Apache-2.0 additions from LGPL-2.1-or-later adaptations; see [NOTICE](NOTICE.md) and [distribution audit](DISTRIBUTION_AUDIT.md). The sample is original and redistributable. The source-tools archive excludes historical data/maps/weights, Qwen and D artifacts; separately named pretrained assets carry the model and its required character map under their own notices. Audit rights for your own data, vocabulary and derivatives separately.
