---
date: 2026-12-24 08:31:00 +0530
title: "AI-music detectors flagged real human songs as AI, up to 97% of the time"
dek: "A University of Chicago audit found many detectors are thrown by short, silence-padded clips and by file format, not by the music itself."
topic: AI
format: paper
review_status: preprint
thumb: /assets/posts/2026-12-24-music-detector/thumb.jpg
sources:
  - title: "Runbao Du, File Invariance: A False-Positive Audit of AI-Music Detectors, arXiv:2612.33975 (21 Dec 2026)"
    url: https://arxiv.org/abs/2612.33975
    note: (preprint, under review)
---

Streaming services and labels increasingly use detectors to flag AI-generated music. A new audit asked how often they flag music that is definitely human.

## The test

Runbao Du at the University of Chicago tested 21 detector models from eight published systems on more than 8,600 human tracks, all released in 2021 or earlier, before today's AI music generators.

![A 30-second waveform followed by flat silence.]({{ '/assets/posts/2026-12-24-music-detector/fig.png' | relative_url }})
*Schematic: a short clip padded with silence.*


## Silence is the problem

Many detectors expect about two minutes of audio. A 30-second clip gets padded with silence to fill the window, and that padding throws them off. One detector flagged <mark>97% of padded 30-second human clips</mark> as AI; across models the rate was 63 to 97%. Looping the same clip to fill the window instead cut it to between 2 and 31%.

File format mattered too: saving as MP3 or resampling to 16 kHz moved 9 of 17 models by more than 10 percentage points. Scoring short windows and averaging brought false alarms down to 2 to 6%.

The paper is a preprint, under review, and tests published research detectors rather than named commercial products.
{: .catch}

The takeaway: a flag on a short or converted clip is not strong evidence that a song was made by AI.
