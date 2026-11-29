---
date: 2026-11-29 16:48:00 +0530
title: "Flipping 68 bits can booby-trap a robot's brain"
dek: "FlipVLA plants a backdoor in robot models without retraining: a few flipped memory bits make the robot fail whenever one chosen object is in view."
topic: Hardware
format: paper
review_status: preprint
thumb: /assets/posts/2026-11-29-robot-bitflip/thumb.jpg
follow_up: We'll give this a Second Look when the paper is peer reviewed.
sources:
  - title: "Zhao, Liu, Ye, Li, FlipVLA: Backdoor Attacks on Vision-Language-Action (VLA) Models Only Through Bit Flips, arXiv:2611.33810 (25 Nov 2026)"
    url: https://arxiv.org/abs/2611.33810
    note: (preprint)
---

Vision-language-action (VLA) models turn camera images and instructions into robot movements. Their knowledge is stored as billions of numbers in memory, and hardware fault attacks such as Rowhammer can flip individual memory bits. A [new preprint](https://arxiv.org/abs/2611.33810) asks how few flips it takes to hide a trap.

## Selector and amplifier

FlipVLA works in two stages. A **selector** finds one channel in the network that already responds to a chosen trigger object, and tunes it so it fires mostly when that object is present. An **amplifier** changes a connected weight further on, so that spark becomes a disruption in the robot's actions. A search picks which bits to flip within a fixed budget, <mark>68 bit flips in total</mark>.

![A row of memory bits with one flipped, and a robot arm failing near a red star.]({{ '/assets/posts/2026-11-29-robot-bitflip/selector.png' | relative_url }})
*Schematic: a few bits turn the trigger object into a failure.*

## Results

On OpenVLA-OFT and GR00T N1.7, across four simulated LIBERO task suites, the attack succeeded 90.22% to 100% of the time when the trigger was in view, while success on normal scenes fell by at most 1.5 percentage points, small enough that ordinary testing would likely miss it.

## The catch

The attacker needs white-box access to the model's weights to search for the bits, and the experiments are in simulation. It's a preprint, not yet peer reviewed.
{: .catch}

A robot's safety depends on the integrity of the memory holding its model, not only on how it was trained.
