<p align="center">
  <a href="https://listenarena.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/listenarena-dark.svg">
      <img src="assets/listenarena-light.svg" width="308" alt="ListenArena">
    </picture>
  </a>
</p>
<h3 align="center">基于真实音频的语音转文字模型独立评测</h3>
<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>
<p align="center">
  <a href="https://listenarena.com/"><b>实时排行榜</b></a> ·
  <a href="https://listenarena.com/#methodology">评测方法</a> ·
  <a href="#评测文章">评测文章</a> ·
  <a href="https://listenarena.com/contact">联系我们</a>
</p>

**ListenArena** 用真实对话评测语音转文字模型，比较文字转录和说话人分离的准确性，以及处理一小时音频所需的时间和费用。

我们的播客 App 已服务 117,363 名用户，累计完成 23,249 次转录。我们根据实际使用中遇到的问题，选定了 ListenArena 的评测指标。

[![ListenArena 排行榜对比十款模型的审核后词错率、说话人归属、转录耗时、费用和热词命中率](assets/leaderboard-zh.png)](https://listenarena.com/)

*2026 年 12 月 23 日 · 7 家供应商 · 10 款模型 · [查看最新榜单](https://listenarena.com/)*

## 核心页面

| 页面 | 用途 |
| --- | --- |
| [排行榜](https://listenarena.com/) | 按转录质量、说话人分离、耗时、费用或热词命中率排序，筛选模型并导出结果。 |
| [说话人分离](https://listenarena.com/#view=speakers) | 对比错标频率、受影响的词数占比，以及最长一次连续错标持续了多久。 |
| [速度](https://listenarena.com/#view=speed) | 查看转录耗时如何随音频长度变化。散点图中的每个点代表一次实测。 |
| [词错率与成本](https://listenarena.com/#view=cost) | 在给定的每小时音频预算内，找到词错率更低的模型。 |
| [词错率与耗时](https://listenarena.com/#view=time) | 在满足交付时限的模型中比较转录质量。 |

| [说话人分离](https://listenarena.com/#view=speakers) | [词错率与成本](https://listenarena.com/#view=cost) |
| :---: | :---: |
| [![说话人词错率、每小时错标片段数与最长错标片段时长](assets/diarization-zh.png)](https://listenarena.com/#view=speakers) | [![各模型的审核后词错率与每小时音频费用散点图](assets/wer-vs-cost-zh.png)](https://listenarena.com/#view=cost) |

## 评测文章

**Scribe v3 认错说话人的次数更少，Nova-3 标错说话人的词数更少。** 在 250 次只有一两个词的插话中，Nova-3 有 166 次把插话归给前一位说话人，Scribe v3 只有 4 次。但在一段近三分钟的连续发言中，我们核对的 548 个词全被 Scribe v3 归给了另一位嘉宾。[阅读案例分析](articles/scribe-v3-vs-nova-3-diarization.zh.md)

| 日期 | 文章 | GitHub 全文 |
| --- | --- | --- |
| 2026-12-26 | [ElevenLabs Scribe v3 与 Deepgram Nova-3 的说话人分离对比](https://listenarena.com/#blog/scribe-v3-vs-nova-3-diarization) | [中文](articles/scribe-v3-vs-nova-3-diarization.zh.md) · [English](articles/scribe-v3-vs-nova-3-diarization.md) |
| 2026-12-25 | [Scribe v3 与 Voxtral Small 3.1 的五项核心指标对比](https://listenarena.com/#blog/scribe-v3-vs-voxtral-small-3-1) | [中文](articles/scribe-v3-vs-voxtral-small-3-1.zh.md) · [English](articles/scribe-v3-vs-voxtral-small-3-1.md) |
| 2026-12-24 | [Voxtral Small 3.1 在说话人准确率上排名第一](https://listenarena.com/#blog/voxtral-small-3-1-benchmark) | [中文](articles/voxtral-small-3-1-benchmark.zh.md) · [English](articles/voxtral-small-3-1-benchmark.md) |

GitHub 版文章保留了当期榜单的数据和原图。如果点击标题后打开的是排行榜，可通过右侧的中英文链接直接阅读全文。

## 评测方法

英文榜单的[参考稿](https://listenarena.com/#methodology/reference)由多款模型的转录结果汇编而成。我们结合原始音频和上下文核对用词，再用同一份参考稿为所有参评模型打分。

| 指标 | 计算方式 | 方向 |
| --- | --- | --- |
| [审核后词错率（WER）](https://listenarena.com/#methodology/wer) | 汇总所有样本审核后的错写、漏写、多写词数，除以参考稿的计分总词数。等价拼写视为正确。 | 越低越好 |
| [说话人词错率（WDER）](https://listenarena.com/#methodology/speaker-accuracy) | 在每段音频内，将模型的说话人与参考稿中的人物一一对应。对已与参考稿对齐、转写正确且参考稿标明说话人的词，计算归错说话人的比例。 | 越低越好 |
| [每小时说话人错标片段数](https://listenarena.com/#methodology/speaker-errors) | 连续把同一人的话归给另一人计为一个片段。片段数除以计分音频时长（小时），不含广告等未计分区间。 | 越低越好 |
| [每小时音频转录耗时](https://listenarena.com/#methodology/speed) | 从提交请求到收到完整转录结果的总秒数，除以对应音频的总小时数。通过 URL 提交时，供应商下载音频的时间也计入耗时。 | 越低越好 |
| [每小时音频费用](https://listenarena.com/#methodology/cost) | 按实际账单或公开单价折算为美元，包含转录、说话人分离和热词附加费。 | 越低越好 |
| [热词命中率](https://listenarena.com/#methodology/keyterms) | 转录前向模型提供人名、术语等热词。按热词在参考稿中的出现次数，统计模型在对应位置准确转写的比例。 | 越高越好 |

### 说话人归属

即使每个词都转写正确，模型仍可能把整段引语归给另一位嘉宾。当模型把发言归错人时，无论是一声附和，还是一整段三分钟的发言，都只计为一个错标片段。我们用**每小时说话人错标片段数**衡量这类错误发生的频率，用**说话人词错率（WDER）**衡量受影响的词所占的比例。

模型一旦混淆两位说话人，就可能连续标错多段发言，导致单个样本的说话人词错率骤升，进而拉高整体平均值。因此，排行榜对两项说话人指标[分别取各样本的中位数](https://listenarena.com/#methodology/speaker-aggregation)，以反映模型的典型表现。「说话人分离」页同时列出平均值。

[查看完整评测方法](https://listenarena.com/#methodology)

## 2026 年 12 月参评模型

| 供应商 | 模型 |
| --- | --- |
| <img src="assets/providers/qwen.svg" width="22" alt=""> Alibaba Cloud | Qwen Audio 3.1 Flash |
| <img src="assets/providers/assemblyai.svg" width="22" alt=""> AssemblyAI | Universal-2 · Universal-3.5 Pro |
| <img src="assets/providers/deepgram.svg" width="22" alt=""> Deepgram | Nova-3 |
| <img src="assets/providers/elevenlabs.svg" width="22" alt=""> ElevenLabs | Scribe v2 · Scribe v3 |
| <img src="assets/providers/microsoft.svg" width="22" alt=""> Microsoft | MAI Transcribe 2.5 |
| <img src="assets/providers/mistral.svg" width="22" alt=""> Mistral AI | Voxtral Mini 2602 · Voxtral Small 3.1（公开预览版） |
| <img src="assets/providers/xai.svg" width="22" alt=""> xAI | Grok Voice Transcribe 2.0 |

## 反馈与联系

[推荐参评模型](https://github.com/caiwenshuo/ListenArena/issues/new?template=model-request.yml) · [反馈评测结果](https://github.com/caiwenshuo/ListenArena/issues/new?template=benchmark-feedback.yml) · [提出功能建议](https://github.com/caiwenshuo/ListenArena/issues/new?template=feature-request.yml) · [私下联系我们](https://listenarena.com/contact)

本仓库收录 ListenArena 的项目介绍、评测文章和[图表](assets/CREDITS.md)。评测代码、原始录音及参考稿不公开。
