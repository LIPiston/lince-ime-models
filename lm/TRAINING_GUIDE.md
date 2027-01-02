# 字符 GRU 训练与推理指南

> **当前成品**：如需直接下载当前推荐的 `v2.2.0` 纯 C++ 字符 GRU（`u1-lm.bin` / `arm_general_u1_kl`），请见仓库根 [README.md](../README.md) 与 [U1_V4_REPORT_2027-01-02.md](reports/U1_V4_REPORT_2027-01-02.md)。

[English](TRAINING_GUIDE_en.md) · [源码入口](training/pipeline.py) · [验证记录](reports/SOURCE_VALIDATION_2027-01-01.md) · [模型用途和实验限制](reports/GRU_V2_REPORT_2027-01-01.md)

这是供第三方使用**自己获准的语料**训练三层 GRU192/256/320 的可复用工具。模型对 IME 已生成的候选计算 `sum log P(candidate | BOS + context)`：没有 EOS 或长度归一化，不生成拼音候选，不是聊天模型、`.gram`、APK 或可直接导入 Rime 的文件。保留既有 `.gram` 和候选全集，生产策略还需独立设计保护条件和硬超时。

## 安装和低成本 CPU 样例

从仓库根运行，Python 3.10+，Linux 原生验证还需 `readelf`、CMake 3.24+ 和 C++17 编译器。仅 Python 样例不依赖 Android 仓、GPU、私人文件或本机缓存。

```sh
python3 -m venv .venv
.venv/bin/pip install -r lm/training/requirements.txt
.venv/bin/python -m unittest lm.training.test_data -v
.venv/bin/python -m lm.training.smoke --output runs/cpu-smoke
```

样例为24行原创短句，各宽度只训练3步；生成 split、词表、checkpoint、tune/test分数、校准、FP32/INT8图、优化图及解包推理结果。若量化排序门失败，`verify-int8.json` 会保留 `passed:false`；样例流程完成不等于真实模型质量通过。默认输出拒绝覆盖，请用新目录保存下一次实验。

实测依赖是 Python 3.12、PyTorch 2.11.0+cu128（本次只用CPU）、NumPy 2.5.5、ONNX 1.24.0、ORT 1.32.0，精确包版本另列于 [`requirements-tested.txt`](training/requirements-tested.txt)。CUDA PyTorch 的安装按其官方说明选择适合的平台；CPU样例不需要CUDA。正式12000步训练建议GPU，历史匹配预算实验在RTX5060上进行，不能根据24行样例外推训练时长或质量。

## 自带语料与防泄漏

UTF-8 JSONL、JSONL.GZ 或 JSON 数组，每行格式如下：

```json
{"id":"example-001","namespace":"my-corpus","group_id":"speaker12-dialogue3","speaker":"speaker12","dialogue_id":"dialogue3","context":"今天的天气","target":"很好","candidates":["很好","好看","好喝"]}
```

`group_id` 必须稳定且不可省略，不得把同一人的相邻句简单按行编号拆分。转换器把同 namespace 内共享 group、speaker 或 dialogue 的记录组成连通组，再按 SHA256 整组划分；跨语料身份也有关联时应显式合并身份，不能靠改 namespace 掩盖泄漏。没有 speaker/dialogue 的语料也必须先构建可信 group。ID须唯一。

提供的候选必须包含 target；工具拒绝向候选集中偷偷注入金标准。省略 candidates 时只用 target，能训练但没有候选排序评测意义。保留完整上下文和候选顺序，不混入用户输入、聊天导出或未获准的数据。工具只打开显式文件，不替你下载语料；请从数据拥有方的官方渠道自行取得许可和文件，并记录来源、版本和校验和。

```sh
python -m lm.training.pipeline prepare --input /path/to/approved.jsonl \
  --output runs/data --test-percent 10 --tune-percent 10 --seed my-corpus-v1
```

切分后按test、tune、train优先，剔除跨分区完全相同的context/target/candidate及任意共享8字子串，并去掉相同记录。数据太少或连接过密导致空分区时会失败，不能把训练数据挪入test冒充盲测。`manifest.json` 记录规则、数量、删除数、输入和输出哈希；词表只从train派生，前三项固定 `<pad>`、`<unk>`、`<bos>`。可用 `--vocab /path/to/audited-vocab.txt` 显式载入自己审计过的字符映射；checkpoint按完整词表字节SHA绑定，不接受同大小重排。

## 训练、评测和校准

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

192或320只需改 `--width` 和独立输出目录。CPU短跑可设 `--device cpu --steps 3 --batch-size 2 --eval-every 2 --threads 2`。训练只读train，用tune字符交叉熵选 `best.pt`，`training.json` 记录实际字符数、seed、参数、配置和代码/词表/数据清单哈希。比较宽度时须自行冻结同一数据、采样、字符预算、seed和选择规则。

这是可复用的FP32参考训练配方；历史正式实验用BF16前向及另一冻结样本流。工具不含历史字符映射或语料，**不能据这些命令声称逐字节复现历史权重**。样例或新数据的分数也不能引用历史手机指标作为实测结果。

校准入口只做神经分数中心/尺度和margin分位数统计，强制核对配套 `*.summary.json` 的tune标签与分数SHA。它不是历史 `.gram` 代理的 scale/bias/τ10/flip8策略，也不是已经验证的生产触发器。选型和门控应只在train/tune开发；冻结后再一次性评测test。

## 导出和最小可用推理

```sh
python -m lm.training.pipeline export --data runs/data --checkpoint runs/gru256/best.pt \
  --output runs/gru256-onnx
python -m lm.training.pipeline verify --data runs/data --checkpoint runs/gru256/best.pt \
  --onnx runs/gru256-onnx/model-int8.onnx --split tune --output runs/gru256-onnx/verify.json
python -m lm.training.infer --bundle runs/gru256-onnx --context 今天天气 --candidates 很好 好看 好喝
python -m lm.training.optimize --model runs/gru256-onnx/model-int8.onnx \
  --output runs/gru256-onnx/graphs --width 256
```

导出目录包含FP32/动态per-channel QInt8图、`vocab.txt`及绑定文件大小与SHA的`export.json`；`infer`仅需NumPy和ORT，启动时核对清单，输出原候选顺序分数和排序索引。它是逐候选batch1参考路径。动态量化的分数依赖激活批次，不能把batch1结果当成原生frontier/trie路径的等价证明。

单步ONNX接口：`ids:int64[batch]`、`state:float32[3,batch,width]` → `logp:float32[batch,vocab]`、`next_state`。先逐字推进BOS和context，再逐字累加完整候选。默认验证门为总分最大差≤0.25和完整排序一致率≥99.5%；失败非零退出，`--no-fail`仅保留诊断且不会改变 `passed`。本轮真实INT8全排序门未过，不因微型样例通过而改变结论。

## 独立 Debug 原生路径和私有 ORT 运行时

从ONNX Runtime官方发行包准备与目标架构兼容的库和头文件、从nlohmann/json官方项目准备include目录；依赖路径均须明确传入，不依赖忽略目录里的第三方源码。主机示例：

```sh
cmake -S lm/training/native -B lm/build/gru-debug -G Ninja -DCMAKE_BUILD_TYPE=Debug \
  -DORT_HEADERS=/path/to/ort/include -DORT_LIBRARY=/path/to/libonnxruntime.so.VERSION \
  -DJSON_INCLUDE=/path/to/json/include -DVOCAB_SIZE=YOUR_VOCAB_SIZE
cmake --build lm/build/gru-debug -j2
python -m lm.training.runtime --library /path/to/libonnxruntime.so.VERSION \
  --headers /path/to/ort/include --binary lm/build/gru-debug/gru_256 \
  --expected-version YOUR_ORT_VERSION --output lm/build/ort-private
```

运行时工具先检查DT_NEEDED、真实SONAME、ELF架构、实际ORT版本和构建头请求的API是否被该库提供，之后仅在工作区忽略目录建对应链接，不sudo、不改共享安装。不同发行号只有经API检查兼容才接受；本次头API21和库1.32.0通过实际 `GetApi(21)` 核对。该准备命令拒绝覆盖。用其 `--run` 可在同一命令中启动已核对的二进制；后续调用也可使用一次性的 `LD_LIBRARY_PATH=/absolute/private/runtime ...`，不要全局export。

原生输入为JSONL：`{"id":"one","context_ids":[...],"candidate_ids":[[...],[...]]}`，token按导出词表逐字符映射，UNK=1、BOS=2由工具添加，context_ids不含BOS。独立整组无跨键缓存：

```sh
LD_LIBRARY_PATH="$PWD/lm/build/ort-private" lm/build/gru-debug/gru_256 \
  --mode projected --graphs runs/gru256-onnx/graphs --threads 2 \
  --input /path/to/native-input.jsonl --scores runs/native-scores.jsonl \
  --seconds 60 --warmup 3 --cache 0
python -m lm.training.native_check --binary lm/build/gru-debug/gru_256 \
  --model runs/gru256-onnx/model-int8.onnx --graphs runs/gru256-onnx/graphs \
  --input /path/to/native-input.jsonl --runtime lm/build/ort-private --output runs/native-check
```

`native_check`逐项核对原图与优化图cache0/cache1，要求分差严格<1e-5且完整排序相同。可用 `smoke` 的三个依赖参数一次完成原生微型检查；不提供时只做Python流程。这里没有Android/端到端IME集成承诺；手机测试需要另外的NDK/arm64依赖和独立设备协议。

## 源码包与核验

正式源码与成品预发布为 [v2.1.0-experimental](https://github.com/LIPiston/lince-ime-models/releases/tag/v2.1.0-experimental)，其中 `source-tools` 是独立源码附件，三个 `gru*-int8` 是独立模型附件。从Git克隆中可重建源码附件：

```sh
python -m lm.training.package_source --ref v2.1.0-experimental --output dist/source-tools.zip
```

此工具只打包显式Git提交的训练源码、文档、原创样例和汇总指标，写入源码提交、文件大小/哈希和SHA256SUMS；不会扫描本地语料、权重或日志。解包后从目录根执行 `sha256sum -c SHA256SUMS`。首次失败的原生加载记录与后续独立续接的范围见[验证记录](reports/SOURCE_VALIDATION_2027-01-01.md)，不要把它描述成一次未中断的成功smoke。

## 许可

源码按文件SPDX区分Apache-2.0与LGPL-2.1-or-later，见[NOTICE](NOTICE.md)和[分发审计](DISTRIBUTION_AUDIT.md)。原创样例可分发；本轮正式训练数据、历史字符映射、GRU权重、Qwen和D产物不在source-tools源码包内；另列的成品模型资产包含获准权重及其必需字符映射。训练者必须自己核验输入数据、词表及最终产物的使用和再分发权限。
