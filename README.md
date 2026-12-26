<p align="center">
  <a href="https://listenarena.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/listenarena-dark.svg">
      <img src="assets/listenarena-light.svg" width="308" alt="ListenArena">
    </picture>
  </a>
</p>
<h3 align="center">Independent speech-to-text benchmarks for real-world audio</h3>
<p align="center">
  <strong>English</strong> · <a href="README_zh.md">简体中文</a>
</p>
<p align="center">
  <a href="https://listenarena.com/"><b>Live leaderboard</b></a> ·
  <a href="https://listenarena.com/#methodology">Methodology</a> ·
  <a href="#analysis">Analysis</a> ·
  <a href="https://listenarena.com/contact">Contact</a>
</p>

**ListenArena** compares how accurately speech-to-text models transcribe real conversations, how well they identify who said what, and how much time and money it takes to process an hour of audio.

Our podcast app has served 117,363 users and completed 23,249 transcriptions. We drew on that experience to select the metrics for ListenArena.

[![ListenArena leaderboard comparing ten transcription models on reviewed WER, speaker attribution, processing time, cost and keyterm recall](assets/leaderboard.png)](https://listenarena.com/)

*23 December 2026 · 10 models from 7 providers · [View current results](https://listenarena.com/)*

## Explore the benchmark

| View | What to look for |
| --- | --- |
| [Leaderboard](https://listenarena.com/) | Sort by text accuracy, speaker attribution, time, cost or keyterm recall. Filter by model and export the results. |
| [Diarization](https://listenarena.com/#view=speakers) | Compare the frequency of speaker mix-ups, the share of words affected and the longest continuous error. |
| [Speed](https://listenarena.com/#view=speed) | See how transcription time changes with recording length. Each point represents one timed run. |
| [WER vs. cost](https://listenarena.com/#view=cost) | Find the lowest word error rate within a given budget per hour of audio. |
| [WER vs. time](https://listenarena.com/#view=time) | Compare transcription accuracy at a given turnaround time. |

| [Diarization](https://listenarena.com/#view=speakers) | [WER vs. cost](https://listenarena.com/#view=cost) |
| :---: | :---: |
| [![Median and mean speaker error rates, error spans per hour and longest error span](assets/diarization.png)](https://listenarena.com/#view=speakers) | [![Reviewed word error rate plotted against transcription cost](assets/wer-vs-cost.png)](https://listenarena.com/#view=cost) |

## Analysis

**Scribe v3 confuses speakers less often. Nova-3 misattributes fewer words.** Across 250 one- or two-word interjections, Nova-3 assigned 166 to the previous speaker. Scribe v3 did so just four times. Yet in one nearly three-minute turn, Scribe v3 assigned all 548 words we checked to the wrong guest. [See both examples](articles/scribe-v3-vs-nova-3-diarization.md).

| Date | Article | Read on GitHub |
| --- | --- | --- |
| 26 Dec 2026 | [ElevenLabs Scribe v3 vs. Deepgram Nova-3 on speaker diarization](https://listenarena.com/#blog/scribe-v3-vs-nova-3-diarization) | [English](articles/scribe-v3-vs-nova-3-diarization.md) · [中文](articles/scribe-v3-vs-nova-3-diarization.zh.md) |
| 25 Dec 2026 | [Scribe v3 vs. Voxtral Small 3.1 across five key metrics](https://listenarena.com/#blog/scribe-v3-vs-voxtral-small-3-1) | [English](articles/scribe-v3-vs-voxtral-small-3-1.md) · [中文](articles/scribe-v3-vs-voxtral-small-3-1.zh.md) |
| 24 Dec 2026 | [Voxtral Small 3.1 ranks first in speaker accuracy](https://listenarena.com/#blog/voxtral-small-3-1-benchmark) | [English](articles/voxtral-small-3-1-benchmark.md) · [中文](articles/voxtral-small-3-1-benchmark.zh.md) |

The GitHub editions include the original charts and results for each article. If the website opens the leaderboard, use the English or Chinese links above to read the full text here.

## Methodology

For the English benchmark, we combine transcripts from several models and check the wording against the recording and surrounding context. All models are scored against the [same reference transcript](https://listenarena.com/#methodology/reference).

| Metric | How we measure it | Better |
| --- | --- | --- |
| [Reviewed WER](https://listenarena.com/#methodology/wer) | Add up substitutions, deletions and insertions after review and divide by the total number of scored reference words. Equivalent spellings count as a match. | Lower |
| [WDER](https://listenarena.com/#methodology/speaker-accuracy) | Match speakers one to one within each recording. Among correctly transcribed words aligned to a labeled reference word, calculate the percentage assigned to the wrong speaker. | Lower |
| [Speaker error spans / hr](https://listenarena.com/#methodology/speaker-errors) | Count each continuous stretch assigned to the wrong speaker once. Divide by scored audio hours, excluding ads and other unscored intervals. | Lower |
| [Time / hr](https://listenarena.com/#methodology/speed) | Divide elapsed seconds from request to full transcript by the corresponding hours of audio. When we submit a URL, this includes the provider’s download time. | Lower |
| [Cost / hr](https://listenarena.com/#methodology/cost) | Use actual charges when available and published rates otherwise. USD per hour includes transcription, diarization and applicable keyterm fees. | Lower |
| [Keyterm recall](https://listenarena.com/#methodology/keyterms) | Measure how often names and technical terms supplied to the model appear correctly at the corresponding position in the transcript. | Higher |

### Speaker attribution

A transcript can get every word right and still attribute a quote to the wrong person. Mislabeling a brief interjection counts as one error span, as does mislabeling an entire three-minute passage. We report **speaker error spans per hour** to show how often these mix-ups occur and **word diarization error rate (WDER)** to show what share of words they affect.

Confusing two speakers can lead a model to mislabel entire passages in a single recording, raising the mean WDER across recordings. To reflect typical performance, we report the [median of each speaker metric](https://listenarena.com/#methodology/speaker-aggregation) separately. The Diarization view also shows the means.

[Read the full methodology](https://listenarena.com/#methodology)

## Models in the December 2026 comparison

| Provider | Models |
| --- | --- |
| <img src="assets/providers/qwen.svg" width="22" alt=""> Alibaba Cloud | Qwen Audio 3.1 Flash |
| <img src="assets/providers/assemblyai.svg" width="22" alt=""> AssemblyAI | Universal-2 · Universal-3.5 Pro |
| <img src="assets/providers/deepgram.svg" width="22" alt=""> Deepgram | Nova-3 |
| <img src="assets/providers/elevenlabs.svg" width="22" alt=""> ElevenLabs | Scribe v2 · Scribe v3 |
| <img src="assets/providers/microsoft.svg" width="22" alt=""> Microsoft | MAI Transcribe 2.5 |
| <img src="assets/providers/mistral.svg" width="22" alt=""> Mistral AI | Voxtral Mini 2602 · Voxtral Small 3.1 (public preview) |
| <img src="assets/providers/xai.svg" width="22" alt=""> xAI | Grok Voice Transcribe 2.0 |

## Feedback

[Request a model](https://github.com/caiwenshuo/ListenArena/issues/new?template=model-request.yml) · [Flag a result](https://github.com/caiwenshuo/ListenArena/issues/new?template=benchmark-feedback.yml) · [Suggest a feature](https://github.com/caiwenshuo/ListenArena/issues/new?template=feature-request.yml) · [Contact us privately](https://listenarena.com/contact)

This repository hosts ListenArena’s public guide, articles and [illustrations](assets/CREDITS.md). The evaluation code, recordings and reference transcripts remain private.
