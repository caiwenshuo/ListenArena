[ListenArena](../README.md) / [Analysis](../README.md#analysis) · [简体中文](voxtral-small-3-1-benchmark.zh.md)

# Voxtral Small 3.1 ranks first in speaker accuracy on ListenArena

24 December 2026 · [Read on ListenArena](https://listenarena.com/#blog/voxtral-small-3-1-benchmark)

Mistral’s **Voxtral Small Transcribe 3.1** ranked first for speaker accuracy among ten models on ListenArena’s 23 December 2026 English benchmark. The biggest change from Voxtral Mini 2602 was in identifying who spoke each word.

## Six places higher in speaker accuracy

Median speaker accuracy rose from **97.56% to 99.67%**. That 2.11 percentage point improvement moved Voxtral from seventh to first. Reviewed word error rate improved more modestly, from 2.23% to 2.13%.

![Voxtral Small 3.1 ranks first at 99.67% speaker accuracy. Voxtral Mini 2602 ranks seventh at 97.56%.](../assets/01-speaker-accuracy.png)

The leaderboard expresses this result as the share of words assigned to the wrong speaker. A speaker accuracy of 99.67% corresponds to a **word diarization error rate (WDER) of 0.33%**.

## Second in speaker error spans per hour

Voxtral Small 3.1 recorded **16.52** speaker error spans per hour, down from **22.78** for Mini 2602. ElevenLabs Scribe v3 led at **7.70**, less than half as many.

![Scribe v3 ranks first with 7.70 speaker error spans per hour. Voxtral Small 3.1 ranks second with 16.52.](../assets/02-speaker-errors.png)

The difference comes down to how long the mistakes lasted. A continuous stretch of misattributed speech counts as one span. Voxtral Small 3.1 misattributed 746 words in 227 spans, or about **3.3 words per span**. Scribe v3 misattributed 1,884 words in 128 spans, or **14.7 words per span**. These averages use raw counts across recordings. The leaderboard reports each recording-level metric as a median.

## Processing time in public preview

Voxtral Small 3.1 took **5 min 22 s per hour of audio**. That was 8.9 times as long as Voxtral Mini 2602 (36.1 s) and over three times as long as Qwen Audio 3.1 Flash (1 min 45 s), the next slowest model tested.

![The public preview of Voxtral Small 3.1 took 5 minutes and 22 seconds per hour of audio.](../assets/03-transcription-time.png)

For workflows with tight turnaround times, that delay can outweigh the improvement in speaker accuracy. These timings apply to the public preview we tested.

[Speaker diarization results](https://listenarena.com/#view=speakers) · [Speed results](https://listenarena.com/#view=speed) · [Timing methodology](https://listenarena.com/#methodology/speed)
