---
date: 2026-11-27 16:20:00 +0530
title: Loom attention lets a Transformer rewire itself for every word
dek: By letting each attention head look back at earlier heads, a 2.8-billion-parameter model matches or beats one with 12 billion, for about 2% extra compute.
topic: AI
format: paper
review_status: preprint
thumb: /assets/posts/2026-11-27-loom-attention/thumb.jpg
follow_up: We'll give this a Second Look when the paper is peer reviewed.
sources:
  - title: "Xiao, Meng, Li & Yuan, Rewirable Circuits in Transformers with Loom Attention, arXiv:2611.30634 (23 Nov 2026)"
    url: https://arxiv.org/abs/2611.30634
    note: (preprint)
---

Large language models are built from Transformer layers stacked in a fixed order. A [new preprint](https://arxiv.org/abs/2611.30634) by Da Xiao, Qingye Meng, Shengping Li and Xingyuan Yuan proposes a way for the model to rewire how those layers connect, separately for every token.

## Horizontal attention

In a standard Transformer, each attention head looks across the tokens of the text, horizontally, and adds its output to a single shared residual stream that carries information up to the next layer.

## Adding a vertical thread

Loom attention interweaves that with vertical attention: before a head acts, it attends over the outputs of earlier heads to build its query, key and value. In effect, each head chooses which earlier heads to listen to, per token, so the model's circuits are rewired as it reads. To keep this cheap, the earlier outputs are compressed into a per-token matrix memory, read with normalised, gated linear attention. That memory becomes a second residual stream: the authors describe the resulting LoomFormer as splitting control (the vector stream) from content (the matrix stream).

![A grid of attention heads across five words and four layers, with horizontal links across words and vertical threads reaching back to earlier heads.]({{ '/assets/posts/2026-11-27-loom-attention/weave.png' | relative_url }})
*Horizontal attention across words, woven with vertical attention across earlier heads.*

## The payoff

Across model sizes and training budgets, LoomFormer matches Transformers trained with over 3× the compute. Trained on the same 300 billion tokens with only 2% extra FLOPs, <mark>LoomPythia-2.8B matches Pythia-12B zero-shot and surpasses it five-shot</mark>, and gains about 1.6× as much over the baseline as a recent competing design, mHC.

## The catch

Results so far are for models up to a few billion parameters; whether the gains hold at frontier scale is untested. This is a preprint, not yet peer reviewed.
{: .catch}

Smarter wiring can stand in for raw size, at least at this scale.
