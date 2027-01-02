# Experimental pretrained GRU bundles

> **Note**: The current recommended release is [v2.2.0](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.2.0) (`u1-lm.bin`, `RLU1` pure C++, zero ONNX Runtime; see root [README_en.md](../README_en.md) and [U1_V4_REPORT_2027-01-02.md](reports/U1_V4_REPORT_2027-01-02.md)). This guide documents the earlier `v2.1.0-experimental` ONNX bundles.

[中文](PRETRAINED_GUIDE.md) · [Training guide](TRAINING_GUIDE_en.md) · [Bundle notice](MODEL_BUNDLE_NOTICE.md) · [Rights audit](DISTRIBUTION_AUDIT.md) · [Full measurements](reports/GRU_V2_REPORT_2027-01-01.md)

Download actual standalone scoring bundles from [v2.1.0-experimental](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.1.0-experimental):

| Asset | Research role | OnePlus7 independent pooled P95 / RSS delta | Old-test corrected/harmed |
| --- | --- | --- | --- |
| `lince-gru256-v2.1.0-experimental-int8.zip` | Tune-selected balance, primary experimental comparison | 11.923ms / 28.48MiB | 47/2 |
| `lince-gru192-v2.1.0-experimental-int8.zip` | Lighter comparison | 9.802ms / 26.61MiB | 36/1 |
| `lince-gru320-v2.1.0-experimental-int8.zip` | Reference | 14.648ms / 31.41MiB | 39/1 |

These are not production recommendations. GRU256 round3 was12.373ms; GRU192 passed12ms in all rounds, but no model reached independent pooled8ms. The full INT8 ranking gate failed (tune agreement256/192=86.35%/88.65%). Old test comprises2000reused diagnostic groups, not a new blind set. Speed alone does not justify production takeover.

The models score the complete existing IME candidate set conditioned on context for low-confidence reinforcement. Retain `.gram` and protected choices. They are not chatbots, candidate generators, Rime `.gram` files or APKs and cannot be imported directly into Rime. Standalone scoring is separate from end-to-end IME acceptance.

## Download and contents

Download a ZIP and the outer `SHA256SUMS`; run `sha256sum --ignore-missing -c SHA256SUMS`. After extraction run the inner `sha256sum -c SHA256SUMS` too.

Each independent ZIP includes the actual original step INT8 graph, four matching optimized graphs,5483-entry character map,config, historical tune proxy calibration,manifest/checksums, complete license texts/notices, Debug native source and stdlib-only text/runtime adapters. No corpora, chats, Qwen, raw logs, runtime libraries or third-party headers are included.

The owner explicitly selected **Apache-2.0 for these self-trained weights**. The pruned MiniRBT character map retains its Apache attribution; native tools retain LGPL and new adapters Apache. These scopes remain separate in WEIGHTS_LICENSE.txt,NOTICE.md and LICENSES/.

## Minimal independent scorer

Linux requires Python3.10+,CMake3.24+,Ninja,C++17 and readelf. Obtain compatible official ONNX Runtime headers/library and official nlohmann/json headers. Use explicit paths; no sibling checkout or system installation layout is required. From the extracted root:

```sh
sha256sum -c SHA256SUMS
cmake -S native -B build/debug -G Ninja -DCMAKE_BUILD_TYPE=Debug \
  -DORT_HEADERS=/path/to/ort/include -DORT_LIBRARY=/path/to/libonnxruntime.so.VERSION \
  -DJSON_INCLUDE=/path/to/json/include -DVOCAB_SIZE=5483
cmake --build build/debug --target gru_256 -j2
python3 runtime.py --library /path/to/libonnxruntime.so.VERSION \
  --headers /path/to/ort/include --binary build/debug/gru_256 \
  --expected-version YOUR_ORT_VERSION --output build/ort-private
python3 scorer.py --bundle . --binary build/debug/gru_256 --runtime build/ort-private \
  --context 今天天气 --candidates 很好 好看 好喝 --output runs/example
```

Use gru_192/gru_320 for other widths. The runtime helper checks architecture,SONAME/DT_NEEDED,actual version and header API support before making a private link and using a subprocess-local search path. No sudo/system/shared-environment changes. Existing output directories are refused. The adapter writes caller-supplied text to the explicit output directory; manage sensitive inputs yourself.

`scorer.py` validates manifest files, encodes characters with UNK1/BOS2, preserves every candidate and invokes native frontier scoring with cache disabled. It returns input-order scores and stable ranking indices. A clone also supports `python -m lm.training.pretrained` with the same arguments. This one-shot CLI includes process startup/loading; it does not reproduce already-loaded phone latency.

## Exact interface and limits

Original step inputs:ids:int64[batch],state:float32[3,batch,width]; outputs:logp:float32[batch,5483],next_state. Sum natural-log probabilities of all candidate characters given BOS+context, without EOS/length normalization. Native numeric JSONL has id,context_ids without BOS,and ordered complete candidate_ids. Matching optimized graphs use the native frontier strategy. Dynamic activation scales depend on ordered batch/frontier; sequential batch1 is not equivalent. Do not substitute the portable new-vocabulary `infer.py` example for this historical model interface.

`calibration-proxy.json` records historical scale/bias and tau10/flip8 only. It is not a generic production Rime total-score function or trigger; see the report for gram/segmentation/dictionary proxy definitions and separate protection integration.

Phone measurements used Android ORT1.21,2threads/interop1,chunk32,Debug-O2-g,no cross-key cache,three interleaved sustained rounds. Separate independent scoring,simulated replay,cold-process loading and end-to-end IME. GRU256 replay cache1P95=9.120ms only measures simulated state reuse. Cold loading132.343–152.613ms/first-group21.254–25.610ms has only3samples with no OS-cache flush. RSS is runner pre-load to VmHWM delta,not IME+gram memory. Battery temperature is not SoC temperature; no no-throttling claim. Bundled source supports host Debug validation,not prebuilt Android binaries/device dependency setup.

## Rebuild a package or train your own model

The [packager](training/package_model.py) reads explicit files and rejects inputs that differ from frozen config hashes. From a clone, rebuild an extracted model (BUNDLE points to its directory):

```sh
python3 -m lm.training.package_model --source-ref v2.1.0-experimental \
  --model "$BUNDLE/step-int8.onnx" --graphs "$BUNDLE/graphs" \
  --vocab "$BUNDLE/vocab-pruned.txt" --config "$BUNDLE/config.json" \
  --weights-license "$BUNDLE/WEIGHTS_LICENSE.txt" --output dist/rebuilt-gru.zip
```

See the [training guide](TRAINING_GUIDE_en.md) for your own authorized corpus and the original low-cost CPU sample. This portable recipe does not exactly reproduce historical BF16 weights. Historical corpora and full checkpoints are not distributed; model assets provide the tested INT8 inference graphs. The packager does not verify ownership or choose a license for the caller.
