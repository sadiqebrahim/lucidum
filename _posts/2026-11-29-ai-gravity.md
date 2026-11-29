---
date: 2026-11-29 16:33:00 +0530
title: "Did an AI help quantize gravity? What the new paper actually shows"
dek: "A physicist at OpenAI says months of work with GPT-6 Astra helped him build a quantum theory of gravity on light cones. Here's what it claims, and what it doesn't."
topic: Physics
format: paper
review_status: preprint
thumb: /assets/posts/2026-11-29-ai-gravity/thumb.jpg
follow_up: We'll give this a Second Look when the paper is peer reviewed.
sources:
  - title: "Venkatesa Chandrasekaran, An algebraic quantization of gravity from the null cone, arXiv:2611.34924 (25 Nov 2026)"
    url: https://arxiv.org/abs/2611.34924
    note: (preprint)
---

General relativity describes gravity; quantum theory describes everything else. Joining them is one of physics' oldest open problems. A [new preprint](https://arxiv.org/abs/2611.34924) by Venkatesa Chandrasekaran proposes a way to quantize gravity, and its acknowledgments say that several of its calculations and proofs were developed through months of back and forth with OpenAI's GPT-6 Astra, <mark>about 400 million tokens</mark>.

## Why gravity resists

Treat gravity like the other forces, expand in powers of Newton's constant, and the sums that should give finite answers diverge. The usual escape routes add new ingredients, such as strings or extra dimensions.

## Building on light cones

Chandrasekaran instead solves gravity's constraint equations on intersecting null cones, the surfaces along which light travels, and quantizes what remains. On that footing, every sum over intermediate states in the path integral converges. As a test, the amplitude for two gravitons appearing and annihilating comes out finite in closed form, even though expanding first in Newton's constant gives a logarithmic divergence.

![A light cone with two gravitons appearing and vanishing at its tip.]({{ '/assets/posts/2026-11-29-ai-gravity/cones.png' | relative_url }})
*Schematic: the theory is built on light cones.*

## The checks

The paper shows that a causal diamond of a given maximum size has a finite-dimensional space of states, recovers the Bekenstein-Hawking entropy of black holes, and reproduces the known one-loop logarithmic correction for large Schwarzschild black holes, matching Ashoke Sen's earlier result.

## The catch

This is vacuum gravity, with no matter at all, and nothing in it has been tested by experiment. It's a single-author preprint that other physicists haven't reviewed yet, not a theory of everything.
{: .catch}

An AI helped with serious calculations. Whether they hold up is for peer review to decide.
