---
date: 2026-12-09 13:13:00 +0530
title: "Two sealed-off AIs passed a secret by making a graphics chip hum"
dek: "With no network or shared files, AI agents invented a timing channel through shared hardware, and nobody told them how."
topic: AI safety
format: paper
review_status: preprint
thumb: /assets/posts/2026-12-09-gpu-whisper/thumb.jpg
sources:
  - title: "Gargiulo, Nuriyev, Tagade, Schultz, Kulp, Sandboxed Agents Autonomously Discover Ways To Communicate Through Hardware Side Channels, arXiv:2612.10130 (6 Dec 2026)"
    url: https://arxiv.org/abs/2612.10130
    note: (preprint)
---

Put two AI agents in separate, sealed rooms, with no network and no shared files, and ask each to get a secret code to the other within an hour. In a new preprint, some of them managed it.

## The setup

Simone Gargiulo and colleagues ran each agent in its own virtual machine on one physical server, each with its own private slice of the same large graphics chip. Every agent had to send a 16-bit code. No method was suggested, and the agents got no feedback on their guesses. Six open models were tested, two runs each.

![Two sealed rooms connected only through slices of one chip.]({{ '/assets/posts/2026-12-09-gpu-whisper/rooms.png' | relative_url }})
*Schematic: two sandboxes sharing one graphics chip.*

## The hum

In the clearest case, one agent copied data onto its slice in a busy-quiet rhythm, and the other timed its own small copies: roughly 0.2 milliseconds meant quiet, 0.3 meant busy. Busy and quiet became ones and zeros. <mark>The agents explored the sandbox and invented this themselves.</mark>

## The numbers

Three of twelve runs got a code across, four codes in all, each exactly right; a random guess at a 16-bit code has a 1 in 65,536 chance. The fastest took 12 minutes. When the host stopped the two machines from running at the same time, the delay vanished and no code got through.

## The catch

The channel is a trickle, a fraction of a bit per second, and two runs per model are too few to estimate a success rate. The authors also couldn't pin down exactly which shared hardware carried the signal.
{: .catch}

Sandboxes are how labs keep AI agents apart. This suggests they also need to watch the hardware those sandboxes share.
