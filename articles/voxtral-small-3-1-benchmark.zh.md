[ListenArena](../README_zh.md) / [评测文章](../README_zh.md#评测文章) · [English](voxtral-small-3-1-benchmark.md)

# Voxtral Small 3.1 在 ListenArena 说话人准确率榜单上排名第一

2026 年 12 月 24 日 · [官网原文](https://listenarena.com/#blog/voxtral-small-3-1-benchmark)

在 ListenArena 2026 年 12 月 23 日英文榜单的 10 款模型中，Mistral 的 **Voxtral Small Transcribe 3.1** 的说话人准确率最高。与 Voxtral Mini 2602 相比，最明显的进步在于更准确地判断每个词是谁说的。

## 说话人准确率上升六位

Voxtral 的说话人准确率中位数从 **97.56% 提升至 99.67%**，提高了 2.11 个百分点，排名从第七升至第一。相比之下，审核后词错率仅从 2.23% 小幅降至 2.13%。

![Voxtral Small 3.1 以 99.67% 的说话人准确率排名第一，Voxtral Mini 2602 以 97.56% 排名第七。](../assets/01-speaker-accuracy.png)

排行榜以标错说话人的词所占的比例呈现这项结果。99.67% 的说话人准确率对应 **0.33% 的说话人词错率（WDER）**。

## 每小时说话人错标片段数排名第二

Voxtral Small 3.1 每小时有 **16.52** 个说话人错标片段，低于 Mini 2602 的 **22.78** 个。排名第一的 ElevenLabs Scribe v3 每小时仅有 **7.70** 个，不到 Small 3.1 的一半。

![每小时说话人错标片段数，Scribe v3 以 7.70 个排名第一，Voxtral Small 3.1 以 16.52 个排名第二。](../assets/02-speaker-errors.png)

原因在于每次错误波及的词数不同。连续把同一人的话归给另一人只计为一个片段。Voxtral Small 3.1 的 227 个错标片段涉及 746 个词，**平均每个片段 3.3 个词**。Scribe v3 的 128 个错标片段涉及 1,884 个词，**平均每个片段 14.7 个词**。这里的平均片段长度由总词数和总片段数计算。榜单上的两项说话人指标则分别取各样本的中位数。

## 公开预览版的转录耗时

Voxtral Small 3.1 转录一小时音频需要 **5 分 22 秒**，耗时约为 Voxtral Mini 2602（36.1 秒）的 8.9 倍。即便与耗时第二长的 Qwen Audio 3.1 Flash（1 分 45 秒）相比，Small 3.1 的耗时也超过了它的 3 倍。

![Voxtral Small 3.1 公开预览版每小时音频耗时 5 分 22 秒。](../assets/03-transcription-time.png)

对于需要快速交付的任务，等待时间可能会抵消说话人准确率提升带来的收益。这组耗时数据仅反映本次测试的公开预览版。

[说话人分离榜单](https://listenarena.com/#view=speakers) · [速度榜单](https://listenarena.com/#view=speed) · [计时方法](https://listenarena.com/#methodology/speed)
