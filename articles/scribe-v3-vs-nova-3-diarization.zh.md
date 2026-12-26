[ListenArena](../README_zh.md) / [评测文章](../README_zh.md#评测文章) · [English](scribe-v3-vs-nova-3-diarization.md)

# ElevenLabs Scribe v3 与 Deepgram Nova-3 的说话人分离对比

2026 年 12 月 26 日 · [官网原文](https://listenarena.com/#blog/scribe-v3-vs-nova-3-diarization)

ElevenLabs Scribe v3 和 Deepgram Nova-3 在判断谁说了什么时，犯的错截然不同。**Nova-3 经常把一两个词归给别人。Scribe v3 认错说话人的次数更少，却可能把整段发言都归错人。**

在 ListenArena 2026 年 12 月 23 日的英文播客评测中，两款模型共出现 675 个说话人错标片段，其中 Nova-3 有 547 个，Scribe v3 有 128 个。

![Scribe v3 每小时错标 7.70 个片段，说话人词错率为 1.80%。Nova-3 每小时错标 41.42 个片段，说话人词错率为 0.71%。](../assets/scribe-v3-vs-nova-3.png)

连续把同一人的话归给另一人，无论涉及多少个词，都只计为一个**错标片段**。**说话人词错率（WDER）**则衡量有多少比例的计分词被归错了人。图中两项指标分别取各段录音的中位数，领先的模型也各不相同。

## 两声「Right」被归给了谁

Lex Fridman 说话时，Andrew Huberman 先后应了两声「Right」。Nova-3 把这两声都归给了 Fridman，Scribe v3 则都归给了 Huberman。

这类短暂的错标很常见。Nova-3 的 547 个错标片段中，**438 个（80%）**只涉及一两个词。

我们找出 250 次类似的对话。第一位说话人发言时，另一人插入一两个词，随后第一位继续说话。我们统计了模型把整次插话归给前一位说话人的次数。

![250 次简短插话中，Nova-3 将 166 次归给前一位说话人，Scribe v3 仅有 4 次。](../assets/short-replies.png)

Nova-3 出现了 **166 次（66.4%）**，Scribe v3 只有 **4 次（1.6%）**。这里仅统计这一类错标，其余插话仍可能存在其他归属错误。

## 近三分钟的发言被归给了另一位嘉宾

在《Cheeky Pint》中，Mark Zuckerberg 连续说了近三分钟。我们核对了其中的 548 个词。Nova-3 全部归给了 Zuckerberg，Scribe v3 则全部归给了 Alexandr Wang。

从编辑逐字稿的角度看，改正一句附和与改正整段发言，可能都只需要修改一次说话人标签。后者一旦漏改，就可能把一位嘉宾的完整观点安在另一位嘉宾名下。

## 访谈场景下的选择

如果访谈中说话人频繁交替、简短回应很多，我们会选 **Scribe v3**。如果最担心的是把一整段发言归错人，我们会选 **Nova-3**。

[查看说话人分离榜单](https://listenarena.com/#view=speakers) · [了解错标片段的计算方式](https://listenarena.com/#methodology/speaker-errors)
