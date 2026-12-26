[ListenArena](../README.md) / [Analysis](../README.md#analysis) · [简体中文](scribe-v3-vs-nova-3-diarization.zh.md)

# ElevenLabs Scribe v3 vs. Deepgram Nova-3 on speaker diarization

26 December 2026 · [Read on ListenArena](https://listenarena.com/#blog/scribe-v3-vs-nova-3-diarization)

ElevenLabs Scribe v3 and Deepgram Nova-3 make very different kinds of speaker errors. **Nova-3 often gives a word or two to the wrong person. Scribe v3 does it less often, but can misattribute an entire turn.**

We examined 675 speaker error spans in ListenArena’s 23 December 2026 English podcast benchmark. Nova-3 accounted for 547 of those spans and Scribe v3 for 128.

![Scribe v3 has 7.70 speaker error spans per hour and 1.80% WDER. Nova-3 has 41.42 spans per hour and 0.71% WDER.](../assets/scribe-v3-vs-nova-3.png)

A run of words assigned to the wrong speaker counts as one **error span**, however long it lasts. **Word diarization error rate (WDER)** measures the share of scored words affected. The chart shows the median of each metric across recordings. The two measures point to different winners.

## Two interjections in a conversation with Lex Fridman

While Lex Fridman was speaking, Andrew Huberman chimed in twice with “Right.” Nova-3 attributed both interjections to Fridman. Scribe v3 attributed both to Huberman.

That pattern was common. Of Nova-3’s 547 error spans, **438 (80%)** were just one or two words long.

We looked at 250 exchanges in which one person was speaking, someone else interjected with one or two words, and the first speaker continued. We counted how often each model gave the entire interjection to the first speaker.

![Of 250 short replies, Nova-3 attributed 166 to the previous speaker and Scribe v3 attributed four.](../assets/short-replies.png)

Nova-3 did this **166 times (66.4%)**. Scribe v3 did it **four times (1.6%)**. This comparison isolates one specific mistake. The remaining replies may include other kinds of errors.

## Nearly three minutes under the wrong name

On *Cheeky Pint*, Mark Zuckerberg spoke for nearly three minutes. Nova-3 attributed all 548 words we checked to Zuckerberg. Scribe v3 attributed every one of them to Alexandr Wang.

The distinction matters when editing a transcript. Fixing a short acknowledgment and correcting an entire passage can each involve a single speaker change, but the second mistake can put a substantial claim in someone else’s mouth.

## Choosing a model for interviews

For interviews with frequent back-and-forth and short replies, we’d pick **Scribe v3**. If the greater risk is assigning a long passage to the wrong guest, we’d pick **Nova-3**.

[Compare diarization results](https://listenarena.com/#view=speakers) · [How we count speaker errors](https://listenarena.com/#methodology/speaker-errors)
