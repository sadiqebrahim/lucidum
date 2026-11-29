---
date: 2026-11-29 16:57:00 +0530
title: "A cloned-voice detector that runs on a 1.7-watt chip"
dek: "SWIFT spots audio deepfakes from the high-frequency noise voice generators leave behind, using whole-number maths that fits on a small FPGA."
topic: Hardware
format: paper
review_status: preprint
thumb: /assets/posts/2026-11-29-voice-deepfake/thumb.jpg
follow_up: We'll give this a Second Look when the paper is peer reviewed.
sources:
  - title: "Banerjee, Chatterjee, Bhattacharya, Rahaman, SWIFT: A Handcrafted, Arithmetic-Minimal FPGA Engine for Real-Time Audio Deepfake Detection, arXiv:2611.29315 (22 Nov 2026)"
    url: https://arxiv.org/abs/2611.29315
    note: (preprint)
---

Voice cloning threatens anything that trusts a voice, from bank lines to family phone calls. Most detectors are large neural networks that need a lot of power. A [new preprint](https://arxiv.org/abs/2611.29315) takes the opposite approach.

## Listening to the hiss

SWIFT strips the voice away with an integer high-pass filter and studies the remaining high-frequency noise, where synthesis artefacts concentrate. It measures nine families of fixed-point features, including wavelet-based quantiles, anomaly distances, phase-space geometry and phase jitter, and a compact classifier weighs them.

![A voice waveform reduced to its high-frequency hiss, feeding nine feature boxes.]({{ '/assets/posts/2026-11-29-voice-deepfake/features.png' | relative_url }})
*Schematic: the features come from the noise, not the voice.*

## The numbers

Across eight benchmark datasets, the reference model reaches <mark>up to 99.86% accuracy</mark> and an equal error rate as low as 0.03%. Its integer front end and a fixed-point linear classifier run on a PYNQ-Z2 FPGA board, processing each audio frame in 7.85 microseconds at 1.734 W, using 11.2% of the chip's logic.

## The catch

Benchmark recordings aren't live phone calls, and new voice generators may leave different traces. It's a preprint, not yet peer reviewed.
{: .catch}

Deepfake checks could run inside phones and doorbells instead of the cloud.
