[ListenArena](../README.md) / [Analysis](../README.md#analysis) · [简体中文](scribe-v3-vs-voxtral-small-3-1.zh.md)

# ElevenLabs Scribe v3 vs. Voxtral Small 3.1

25 December 2026 · [Read on ListenArena](https://listenarena.com/#blog/scribe-v3-vs-voxtral-small-3-1)

At nearly the same price, **Scribe v3 wins or nearly ties on four of five key metrics**. On ListenArena’s 23 December 2026 English benchmark, it’s hard to justify choosing Mistral’s Voxtral Small 3.1 public preview over ElevenLabs Scribe v3 unless word-level speaker attribution is the priority.

![Scribe v3 leads on reviewed WER, speaker error spans and speed. Cost is close. Voxtral Small 3.1 leads on WDER.](../assets/scribe-v3-vs-voxtral-small-3-1.png)

Each axis spans the results of all ten models, with the best value at the outer edge. The speed axis uses a logarithmic scale because processing times vary almost 20-fold. The other four axes are linear. Read each axis separately. The chart does not assign an overall score.

## Five key metrics

| Metric | ElevenLabs Scribe v3 | Voxtral Small 3.1 |
| --- | ---: | ---: |
| Reviewed word error rate | **1.49%** | 2.13% |
| Word diarization error rate | 1.80% | **0.33%** |
| Speaker error spans per hour | **7.70** | 16.52 |
| Time per hour of audio | **44.7 s** | 5 min 22 s |
| Estimated cost per hour of audio | $0.25 | $0.24 |

At a difference of just one cent per hour, Scribe v3 had **30% lower reviewed WER** and **53% fewer speaker error spans per hour**. It processed audio about **7.2 times as fast**.

Timing coverage differed between the models. For each model, we divide total elapsed time by total audio duration for runs with valid timings. The estimates use 22 December prices and include diarization and keyterm fees.

## Where Voxtral leads

Voxtral’s median WDER was **0.33%**, compared with **1.80%** for Scribe. Yet it produced more than twice as many speaker error spans per hour. A model can make frequent, brief mistakes and still attach fewer words to the wrong person.

For editors who review each speaker mix-up individually, the number of interruptions matters. For teams quoting long passages, the share of words attributed to the wrong person may carry more weight.

[Live leaderboard](https://listenarena.com/) · [How we measure speaker attribution](https://listenarena.com/#methodology/speaker-accuracy) · [Voxtral Small 3.1 benchmark](voxtral-small-3-1-benchmark.md)
