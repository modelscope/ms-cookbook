<!-- Generated from ../source-html/chapter-41.html; do not edit independently. -->

# 主流 LLM 评测

欢迎大家来共建，一起测试现在主流的模型，看看熟强孰弱。

<a id="c41-s1"></a>

## 实战：分组复算 4,890 段语音的误触发

语音指令模型升级前，怎样判断它更会听命令，还是更少把其他声音当作命令？在同一批测试录音上，Jev-Tiny 微调前后的总体准确率从 82.74% 升到 90.20%。只看真正的十个目标命令，4,074 条里净增的正确判断只有 3 条。下面用一份逐条预测表找出这两个数字为何相差这么多，并导出值得试听的新错误。

<a id="c41-s2"></a>

### 1\. 取同一份测试结果

本例面向需要验收语音模型版本的开发者，可预留约 5 分钟完成复算与试听。用 Jupyter 打开[带实测输出的笔记本](<../../assets/speech-command-review/review.ipynb>)，在空目录中按顺序运行三个代码单元即可。首次运行会联网下载约 282 KB。也可以先把下段链接的文件保存为笔记本所在目录的 `by-clip.csv`，在断网环境下运行。实测环境为 macOS、Apple M4、Python 3.12，代码只使用 Python 标准库。此处复算两版模型已经发布的预测。若要自行生成预测，可依照[中文训练与推理配方](<https://github.com/QwenAudio/Qwen-Audio-Jev/blob/4ca7f60af4866d2e992acc5d490611b2b5798f03/finetune/speech_commands_zh.md>)准备权重和 GPU。

第一次运行时，笔记本从[固定版本的逐条预测表](<https://huggingface.co/FunAudioLLM/Qwen-Audio-3.1-Jev-Tiny-Speech-Commands/resolve/9afcace609c64bcd7645d468a9a5494e0ff7ccbb/evaluation/by-clip.csv>)读入数据并核对 SHA-256。每条记录包含一个测试路径、参考标签 `reference`、原版预测 `original` 与微调版预测 `fine_tuned`。检查路径不重复，并核对真值和两列预测的标签范围。十个目标命令之外还有 `unknown`（其他词）和 `silence`（背景声）。

![首个单元验证输入文件的摘要、标签及唯一路径，输出 281,900 字节、4,890 个路径和 12 个标签。](<../../assets/speech-command-review/input.png>)

核验输入后，笔记本输出文件字节数、不同路径数和参考标签数。

<a id="c41-s3"></a>

### 2\. 对同一录音比两次判断

按参考标签把录音分为目标命令、其他词和背景声三组。对每条录音分别比较两版预测和参考标签。原先错、后来对，计作一次纠正；原先对、后来错，计作一次新错。再对两类负例单独计数：只有模型输出十个命令之一才算误触发。例如把 `unknown` 判为 `silence` 属于分类错误，却没有触发命令。

```text
target = row["reference"]
group = target if target in {"unknown", "silence"} else "commands"
before = row["original"] == target
after = row["fine_tuned"] == target
paired[group, before, after] += 1
```

<table><thead><tr><th>参考分组</th><th>测试路径</th><th>原版正确</th><th>微调正确</th><th>纠正</th><th>新错</th></tr></thead><tbody><tr><td>十个目标命令</td><td>4,074</td><td>3,897</td><td>3,900</td><td>28</td><td>25</td></tr><tr><td>其他词</td><td>408</td><td>6</td><td>127</td><td>121</td><td>0</td></tr><tr><td>背景声</td><td>408</td><td>143</td><td>384</td><td>241</td><td>0</td></tr></tbody></table>

两版分别答对 4,046 和 4,411 条。增加的 365 条来自 390 次纠正和 25 次新错，其中 362 次纠正来自两类负例。单看误触发，其他词从 389/408 降至 188/408，背景声从 265/408 降至 24/408。

![运行分组统计单元，查看三组的纠正、新错和两种负例的误触发次数。](<../../assets/speech-command-review/errors.png>)

按参考标签分组后，可直接对照两版在相同分母上的误触发次数。

<a id="c41-s4"></a>

### 3\. 导出新错并试听

最后一个单元把原版答对、微调版答错的 25 条记录写入当前目录的 `regressions.csv`。打开[第一条新错的录音和两组概率](<https://huggingface.co/datasets/FunAudioLLM/Jev-Tiny-Speech-Commands-v2-Test/viewer/decision_changes/regressed?row=0>)，核对路径 `down/475b61f1_nohash_0.wav`。录音说的是 `down`，原版选 `down`，微调版选 `silence`。交付验收时同时留下分组表和错误清单，方便其他人追查同一段录音。

![导出单元写入 25 条新错，展示首条录音路径、参考词 down、原版 down 和微调版 silence。](<../../assets/speech-command-review/review-list.png>)

从新错清单的首行可以定位要试听的录音。

这里的分母是官方测试集的 4,890 个路径，其中有 4,769 个不同的 WAV 哈希。两版在同一块 GPU 上用相同问题和候选顺序推理。训练和验证分别使用 768 和 192 条样本，其中背景声由程序合成，测试仍使用官方录音。这些数字对应独立短片段；要评估持续监听的每小时误触发次数，还需要真实时长和连续音频。

录音由 Pete Warden 和 Speech Commands 贡献者提供，采用 CC BY 4.0。原版与微调版 Jev-Tiny 权重采用 CC BY-NC-SA 4.0。详见[数据论文](<https://arxiv.org/abs/1804.03209>)、[魔搭原版模型页](<https://modelscope.cn/models/FunAudioLLM/Qwen-Audio-3.1-Jev-Tiny>)和[微调权重和评测记录](<https://huggingface.co/FunAudioLLM/Qwen-Audio-3.1-Jev-Tiny-Speech-Commands/tree/9afcace609c64bcd7645d468a9a5494e0ff7ccbb>)。
