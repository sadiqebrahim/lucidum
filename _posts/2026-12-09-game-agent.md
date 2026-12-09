---
date: 2026-12-09 13:34:00 +0530
title: "An open AI finished Cyberpunk 2077 by watching the screen and pressing keys"
dek: "Lumine 2 plays from pixels to keyboard and mouse, in real time, and completed full storylines, including one it never trained on."
topic: AI
format: paper
review_status: preprint
thumb: /assets/posts/2026-12-09-game-agent/thumb.jpg
sources:
  - title: "Tan, Hu, Yi et al., Lumine 2: An Open Generalist Agent for Completing Full-Length AAA Games, arXiv:2612.02332 (1 Dec 2026)"
    url: https://arxiv.org/abs/2612.02332
    note: (preprint)
---

An open AI agent has finished Cyberpunk 2077 in 23.7 hours, using only what a player has: the screen, a keyboard and a mouse.

## How it plays

Lumine 2 gets no access to game code. It looks at screenshots several times a second and answers with keyboard and mouse actions, in real time, on one consumer graphics card that also runs the game. It learned from over 10,000 hours of gameplay across 134 games.

Stories run for days, so it keeps two memories: the last 24 seconds in detail, and a multi-minute record of its earlier reasoning.

![A game screen with a short detailed memory and longer notes.]({{ '/assets/posts/2026-12-09-game-agent/memory.png' | relative_url }})
*Schematic: a short detailed memory plus earlier reasoning.*

## What it finished

Besides Cyberpunk 2077, it completed Marvel's Spider-Man 2 in about 23 hours and the first region of Genshin Impact in 14.3 hours, then <mark>finished Cyberpunk's Phantom Liberty expansion, which it never saw in training</mark>.

## The catch

It is not flawless. It once stood stuck in a dark corner for almost four hours, and it drowned sprinting through water. This is a preprint.
{: .catch}

The team has released the model weights, gameplay data, training recipe and inference engine, so others can test and build on it.
