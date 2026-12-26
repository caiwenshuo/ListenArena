[ListenArena](../README_zh.md) / [评测文章](../README_zh.md#评测文章) · [English](scribe-v3-vs-voxtral-small-3-1.md)

# ElevenLabs Scribe v3 与 Voxtral Small 3.1 的五项核心指标对比

2026 年 12 月 25 日 · [官网原文](https://listenarena.com/#blog/scribe-v3-vs-voxtral-small-3-1)

在几乎相同的价格下，**Scribe v3 在五项核心指标中有四项胜出或接近打平**。从 ListenArena 2026 年 12 月 23 日英文榜单看，除非最看重说话人词错率，否则很难找到优先选择 Mistral Voxtral Small 3.1 公开预览版的理由。

![Scribe v3 在审核后词错率、每小时说话人错标片段数和速度上领先，两款模型费用接近，Voxtral Small 3.1 的说话人词错率更低。](../assets/scribe-v3-vs-voxtral-small-3-1.png)

图中各轴的范围由当期榜单全部 10 款模型的实测值决定，越靠外表现越好。由于最快和最慢模型的耗时相差近 20 倍，速度轴采用对数刻度，其余四项采用线性刻度。请逐项比较，五边形面积不代表综合得分。

## 五项核心指标对比

| 指标 | ElevenLabs Scribe v3 | Voxtral Small 3.1 |
| --- | ---: | ---: |
| 审核后词错率 | **1.49%** | 2.13% |
| 说话人词错率 | 1.80% | **0.33%** |
| 每小时说话人错标片段数 | **7.70** | 16.52 |
| 每小时音频转录耗时 | **44.7 秒** | 5 分 22 秒 |
| 每小时音频预估费用 | 0.25 美元 | 0.24 美元 |

每小时音频的费用仅相差 0.01 美元。Scribe v3 的**审核后词错率低 30%**，**每小时说话人错标片段少 53%**，转录速度约为 Voxtral 的 **7.2 倍**。

两款模型的有效计时覆盖范围有所不同。我们分别用各自的有效转录总耗时除以对应的音频总时长。费用按 12 月 22 日的价格估算，已计入说话人分离和热词附加费。

## Voxtral 的优势

Voxtral 的说话人词错率中位数为 **0.33%**，明显低于 Scribe 的 **1.80%**。与此同时，Voxtral 每小时的错标片段数却超过 Scribe 的两倍。模型即使频繁认错说话人，只要每次涉及的词很少，归错人的词数仍可能更少。

对需要逐处校对的编辑来说，错标次数直接影响检查工作量。对经常引用大段发言的团队来说，被归错人的词所占的比例可能更重要。

[实时排行榜](https://listenarena.com/) · [说话人词错率的计算方法](https://listenarena.com/#methodology/speaker-accuracy) · [Voxtral Small 3.1 评测](voxtral-small-3-1-benchmark.zh.md)
