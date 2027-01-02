# 实验 GRU 成品：下载与推理

> **提示**：当前推荐的最新成品是 [v2.2.0](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.2.0) 的 `u1-lm.bin`（`RLU1` 纯 C++ 推理，零 ONNX Runtime，详见仓库根 [README.md](../README.md) 与 [U1_V4_REPORT_2027-01-02.md](reports/U1_V4_REPORT_2027-01-02.md)）。本文保留早期 `v2.1.0-experimental` 三款 ONNX 实验成品包的使用说明。

[English](PRETRAINED_GUIDE_en.md) · [训练指南](TRAINING_GUIDE.md) · [模型声明](MODEL_BUNDLE_NOTICE.md) · [许可审计](DISTRIBUTION_AUDIT.md) · [详细实测](reports/GRU_V2_REPORT_2027-01-01.md)

[v2.1.0-experimental](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.1.0-experimental) 提供真正可评分的三个独立包：

| 附件 | 定位 | OnePlus7独立合并P95 / RSS增量 | 旧test改对/改错 |
| --- | --- | --- | --- |
| `lince-gru256-v2.1.0-experimental-int8.zip` | tune研究折中，首选实验对照 | 11.923ms / 28.48MiB | 47/2 |
| `lince-gru192-v2.1.0-experimental-int8.zip` | 较轻实验对照 | 9.802ms / 26.61MiB | 36/1 |
| `lince-gru320-v2.1.0-experimental-int8.zip` | 参考基线 | 14.648ms / 31.41MiB | 39/1 |

质量不支持无条件推荐：256第三轮P95=12.373ms；192三轮过12ms，但没有款型达到独立合并P95≤8ms。INT8全排序门未通过；256/192 tune完整排序一致率86.35%/88.65%。旧test重复诊断2000组，不是新盲测。不要单凭速度接管生产候选。

模型用于给已有拼音候选做上下文消歧和低置信度补充重排，保留 `.gram`、候选全集与保护首选。它不是聊天模型、候选生成器、Rime `.gram`、APK，也不能直接导入Rime。这里只提供独立评分工具，端到端IME接入需另做验收。

## 下载和包内容

从上述公开Release分别下载所需zip和外层 `SHA256SUMS`，用 `sha256sum --ignore-missing -c SHA256SUMS` 校验。解包后再次运行包内 `sha256sum -c SHA256SUMS`。

每个包独立包含：原始 `step-int8.onnx`、优化四图、5483项 `vocab-pruned.txt`、`config.json`、历史tune代理校准 `calibration-proxy.json`、`manifest.json`、`SHA256SUMS`、完整Apache/LGPL/GPL许可及归属、Debug原生源码、纯标准库的字符编码评分适配器和私有运行库检查工具。不含训练数据、聊天记录、Qwen、原始日志、运行库或第三方头。

三款自有权重由权利人明确选择 **Apache-2.0**，词表保留MiniRBT上游Apache归属，原生工具保留LGPL，新适配器Apache，不能混称所有内容均Apache。完整边界见包内 `WEIGHTS_LICENSE.txt`、`NOTICE.md`、`LICENSES/`。

## 最小独立评分示例

Linux宿主需Python3.10+、CMake3.24+、Ninja、C++17、readelf。从官方ONNX Runtime取得兼容头和库，从官方nlohmann/json取得头；填写显式路径，不依赖相邻仓或本机安装布局。在解包根目录运行（下面以256为例）：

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

192/320改目标名即可。运行库工具核对DT_NEEDED/SONAME、架构、实际版本和头API支持，仅建私有链接并使用进程局部搜索路径；不sudo、不改系统或共享环境。输出目录必须不存在，保留故障记录。原型会把调用者传入文本写入其显式output目录，第三方请自行管理敏感输入；本包不带用户数据。

`scorer.py` 校验manifest各文件，按字符编码、UNK=1、BOS/CLS=2，保持候选完整顺序，以cache0调用原生frontier评分器，输出候选原顺序scores和稳定排序order。仓库克隆也可运行 `python -m lm.training.pretrained`，参数相同；首次输出包含进程启动/加载，不是历史已加载延迟的复现。

## 精确接口与限制

原图输入 `ids:int64[batch]`、`state:float32[3,batch,width]`，输出 `logp:float32[batch,5483]` 和 `next_state`。评分为BOS+上下文条件下候选全部字符自然对数概率之和，无EOS或长度归一。原生JSONL为 `id`、不含BOS的 `context_ids`、保序完整 `candidate_ids`。优化图必须配套使用同frontier策略；动态INT8激活scale依赖有序批次，逐候选batch1与frontier不保证等价，不能用可移植新词表示例的 `infer.py` 代替本成品接口。

`calibration-proxy.json` 只记录原实验scale/bias与τ10/flip8代理门，不是生产Rime任意整句总分器或通用触发阈值。具体gram、分词和词典代理公式见报告，不自动嵌入生产保护策略。

历史手机条件为ORT Android1.21、2线程/interop1、chunk32、Debug `-O2 -g`、无跨按键缓存，3轮交错持续测。独立整组、模拟逐键回放、冷进程加载及端到端输入法必须分开：256回放cache1 P95=9.120ms只代表模拟状态复用；冷加载132.343–152.613ms、首组21.254–25.610ms仅3样本/未清OS页缓存。RSS为独立runner加载前至VmHWM增量，非IME+gram总量。电池温度非SoC温度，无降频结论。包内源码供宿主Debug验证，不提供Android二进制或手机依赖配置。

## 重建包与训练自己的模型

仓库提供[打包源码](training/package_model.py)，只读取显式模型、图、词表和配置；按config内冻结哈希拒绝失配输入。已解包成品可从克隆根重建（`BUNDLE` 为成品目录，不是原始语料）：

```sh
python3 -m lm.training.package_model --source-ref v2.1.0-experimental \
  --model "$BUNDLE/step-int8.onnx" --graphs "$BUNDLE/graphs" \
  --vocab "$BUNDLE/vocab-pruned.txt" --config "$BUNDLE/config.json" \
  --weights-license "$BUNDLE/WEIGHTS_LICENSE.txt" --output dist/rebuilt-gru.zip
```

自有语料训练入口见[训练指南](TRAINING_GUIDE.md)，CPU原创微型样例可走完整转换/训练/评测/导出流程。它不精确复现历史BF16权重；训练语料和正式checkpoint不公开，成品提供的是已验证INT8推理图。打包工具不会替训练者核验输入授权或自动选择权重许可。
