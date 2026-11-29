---
date: 2026-11-29 16:42:00 +0530
title: "AI agents guess before they're sure. Paying them for evidence fixes it"
dek: "Reinforcement Learning with Verifiable Beliefs rewards agents for looking while several answers remain possible, and for committing once the evidence is enough."
topic: AI
format: paper
review_status: preprint
thumb: /assets/posts/2026-11-29-lazy-agents/thumb.jpg
follow_up: We'll give this a Second Look when the paper is peer reviewed.
sources:
  - title: "Sin Jing Xuan, Feng, Wang, Poria, Lazy Agents Answer Against Their Own Beliefs: Reinforcement Learning with Verifiable Beliefs Teaches Them to Act on What They Believe, arXiv:2611.32884 (24 Nov 2026)"
    url: https://arxiv.org/abs/2611.32884
    note: (preprint, CC BY 4.0)
---

AI agents on long tasks often commit to an answer too early. In a [new preprint](https://arxiv.org/abs/2611.32884), the authors found agents committing even while their own stated belief still listed several possible answers. They call it laziness.

## Why rewards cause it

Training usually scores only the final answer, so a lucky guess earns the same reward as a well-supported one. Under that outcome reward, the standard methods GRPO and PPO fell below the starting model on average.

## Rewarding beliefs

In training, the simulator can compute exactly which answers are still possible at every step. Reinforcement Learning with Verifiable Beliefs (RLVB) rewards the agent for taking more steps while several answers remain, and for committing once the evidence is sufficient. It needs no judge or reward model and never reads the agent's own belief notes. The team also built Pro Worlds, puzzles where the agent sees a large world through a small window.

![A grid world seen through a small window, with candidate answers narrowing to one.]({{ '/assets/posts/2026-11-29-lazy-agents/beliefs.png' | relative_url }})
*Schematic: keep looking until one answer is left.*

## Results

Across three vision-language models and three benchmarks, two unseen in training, RLVB improved the base model <mark>in all nine settings, by 17.1% on average</mark>, and beat PPO with an LLM-judge reward by 9.3% while using 1.6 times fewer GPU hours.

## The catch

These are visual puzzles where the true answer set is known during training. It's a preprint, not yet peer reviewed.
{: .catch}

Agents become more honest about uncertainty when they're rewarded for evidence instead of luck.
