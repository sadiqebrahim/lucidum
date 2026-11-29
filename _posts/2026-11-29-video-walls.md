---
date: 2026-11-29 16:54:00 +0530
title: "AI video worlds let you walk through walls, though the AI knows better"
dek: "Video world models routinely pass through obstacles. Their hidden states already predict it, and a tiny add-on cuts pass-throughs from 74% to 16%."
topic: AI
format: paper
review_status: preprint
thumb: /assets/posts/2026-11-29-video-walls/thumb.jpg
follow_up: We'll give this a Second Look when the paper is peer reviewed.
sources:
  - title: "Dai, Wu, Lin, Ji, Yang, Non-penetrating World Models, arXiv:2611.27963 (20 Nov 2026)"
    url: https://arxiv.org/abs/2611.27963
    note: (preprint, CC BY 4.0)
  - title: "NoPeWorld project page"
    url: https://nopeworld.github.io
---

Interactive video world models generate the next frames as you move, like a game without a game engine. But steer the camera into a wall and it often goes straight through. A [new preprint](https://arxiv.org/abs/2611.27963) measured how often, and found a fix.

## A test of obstacles

NoPeBench steers world models into walls, pillars and objects. None of the open-source models tested could reliably prevent passing through.

## The AI already knows

The surprise: the hidden states of these diffusion transformers already predict whether a candidate move will penetrate an obstacle. NoPeWorld trains a small prediction head on top of the frozen model; before each move it checks, and replaces unsafe moves with the safe move that best preserves the original intent.

![A corridor with a wall, a blocked path and a safe path veering aside.]({{ '/assets/posts/2026-11-29-video-walls/reader.png' | relative_url }})
*Schematic: the reader swaps in the closest safe move.*

## Results

Averaged over six world models, the physical violation rate fell <mark>from 74% to 16%</mark>, and the method generalised zero-shot to open-domain images, third-person views and moving obstacles.

## The catch

Fewer violations isn't zero, and this is about collisions, not physics in general. It's a preprint, not yet peer reviewed.
{: .catch}

AI may know more physics than it shows; sometimes someone just has to ask.
