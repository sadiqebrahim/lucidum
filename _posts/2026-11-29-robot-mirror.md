---
date: 2026-11-29 16:30:00 +0530
title: "Robots fail the mirror test, reaching for reflections that aren't there"
dek: "A new benchmark adds mirrors to robot tasks. Every mirror setup lowered success for five robot brains, and the failures weren't just collisions."
topic: Robotics
format: paper
review_status: preprint
thumb: /assets/posts/2026-11-29-robot-mirror/thumb.jpg
follow_up: We'll give this a Second Look when the paper is peer reviewed.
sources:
  - title: "Liu, Zhang, Dong, Wu, Li, Gao, Tian, Yu, Embodied AI Fails the Mirror Test: How a Simple Mirror Breaks Robot Policies, arXiv:2611.33010 (24 Nov 2026)"
    url: https://arxiv.org/abs/2611.33010
    note: (preprint)
---

Animal researchers use mirrors to test self-recognition. A [new preprint](https://arxiv.org/abs/2611.33010) asks a simpler question of robots: can they still do their job when a mirror is in the scene?

## The test

RoboDojo-Mirror keeps the tasks, success criteria and trained policies of an existing benchmark and adds one mirror, two mirrors or a mirrored tabletop. Five policies were tested, spanning vision-language-action models, world action models and agentic systems.

## The results

Every mirror condition lowered success. Averaged over the three conditions, <mark>the drop ranged from 10.8 to 56.7 points</mark> depending on the policy, and reached 62.5 points on the mirrored tabletop. Real-robot experiments with two policies also showed lower success.

![A robot arm reaching toward the reflection of a cup in a mirror.]({{ '/assets/posts/2026-11-29-robot-mirror/phantom.png' | relative_url }})
*Schematic: aiming at the phantom cup.*

## Not just bumping into glass

A mirror is also an obstacle, so the team swapped it for a plain panel of the same shape. Between 50% and 88% of mirror-specific failures happened with no recorded contact. Instead, robots aimed at reflected objects or misjudged where the real ones were, and closed their grippers on air.

## The catch

These are benchmark scenes, mostly in simulation, and the study is a preprint, not yet peer reviewed.
{: .catch}

Robots that learn from cameras still struggle to tell a thing from its image, and homes are full of mirrors, windows and shiny surfaces.
