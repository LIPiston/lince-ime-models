# v1 ONNX Integration Protocol & On-Demand Findings

[中文](onnx-integration.md) | **English** | [Back to README](../README_en.md)

This page documents the input/output contract for the `v1.0.0` cross-encoder ONNX bundles (`bge-small-zh-v15`, `minirbt-h256`, `minirbt-h288`, `hfl-rbt3`) and the on-demand usage guidance drawn from daily typing feedback.

> For the current recommended `v2.2.0` pure-C++ character GRU (`u1-lm.bin` / `RLU1`), which requires no ONNX Runtime, see [README_en.md](../README_en.md) and [MODEL_CARD_en.md](../MODEL_CARD_en.md).

## 1. ONNX Integration Protocol (v1.0.0 Cross-Encoders)

- **Inputs**: `input_ids` / `attention_mask` / `token_type_ids` (`int64`, shape `[batch, seq]`)
- **Output**: `score` (`float32`, shape `[batch]`)
- **Tokenization**: `[CLS] + trailing(context, 16) + [SEP] + candidate(<=6) + [SEP]` (`token_type_ids`: `0` for first segment including both boundaries, `1` for candidate + trailing `[SEP]`)
- **Vocab lookup**: character-level lookup using bundled `vocab-pruned.txt` (line index is token ID; out-of-vocab maps to `[UNK]=1`)
- **Special token IDs**: `[PAD]=0`, `[UNK]=1`, `[CLS]=2`, `[SEP]=3`, `[MASK]=4`
- **Reranking rule (use on demand only)**:
  - Compare only among same-length candidates (preferably by Unicode code-point length)
  - Default threshold: `bestScore - top1Score >= 2.0`
  - Keep original order on ties
  - Do **not** run unconditionally on every keystroke — see findings below

## 2. Real-World Findings & On-Demand Guidance

Offline Top-1 gains on curated 900-case homophone benchmarks do **not** automatically translate into better daily typing experience. Based on real daily use and architecture review in `rime-lince-android` (especially when the IME already runs `qwen-zh-hans.gram` with `translator/contextual_suggestions: true`), tiny bidirectional cross-encoder rerankers **must be used strictly on demand**, never as an unconditional global reranker on every keystroke:

1. **Candidate jitter breaks muscle memory**: context-sensitive reordering causes the same pinyin to drift across contexts; knocking a familiar Top-1 word down a slot destroys blind-typing confidence.
2. **Objective mismatch with strong grammar decoding**: under 2–4 character chunked streaming input with `contextual_suggestions`, `librime-octagram` (`qwen-zh-hans.gram`) already captures most local phrasing gains at decode time. Bidirectional semantic models favor topical content words and can demote high-frequency function words and connectives.
3. **Asymmetric user penalty**: overturning a correct Top-1 hurts noticeably more than rescuing an occasional hard homophone helps.
4. **Heterogeneous candidate pools & length bias**: runtime IME candidate lists mix full phrases, partial words, and correction candidates; without strict same-length isolation, shorter fragments can wrongly overtake full phrases.
5. **Async swap & tail-latency hazard**: rendering baseline candidates first and swapping them asynchronously without a hard timeout budget risks last-moment jumps right before a user taps a key.

**Recommended deployment posture (on-demand fallback, not always-on)**:

- **Bypass low-entropy / high-frequency inputs**: skip neural reranking for short 1–2 char words, high-frequency function words, and high-confidence decoder margins.
- **Trigger only in narrow gaps**: reserve inference for low-confidence ties, long-range topic disambiguation beyond the grammar model's n-gram window, or correction branches, strictly inside same-length groups.
- **Hard guardrails & latency budget**: keep a conservative flip margin (`bestScore - top1Score >= 2.0` or higher), enforce a strict timeout that drops late results, and avoid mutating already-rendered candidates asynchronously.
- **Default product recommendation**: when an IME already ships a strong static grammar model (e.g. `qwen-zh-hans.gram`), treat ONNX neural reranking as an optional on-demand capability rather than an always-on default dependency.

> Note: these are qualitative daily-use and engineering findings; the archived 900-case benchmark and GM1901 latency numbers continue to reflect the measured offline/microbenchmark results.
