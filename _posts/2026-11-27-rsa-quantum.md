---
date: 2026-11-27 16:05:00 +0530
title: Breaking RSA-2048 now needs under a billion quantum gates, on paper
dek: An AI-guided redesign of Shor's algorithm cuts the expected Toffoli gate count by up to 79% compared with the best 2025 design.
topic: Quantum computing
format: paper
review_status: preprint
thumb: /assets/posts/2026-11-27-rsa-quantum/thumb.jpg
follow_up: We'll give this a Second Look when the paper is peer reviewed.
sources:
  - title: "Li et al., Reducing RSA-2048 Factoring Resources Below One Billion Toffolis via LLM-Driven Verifiable Quantum Compilation, arXiv:2611.31158 (23 Nov 2026)"
    url: https://arxiv.org/abs/2611.31158
    note: (preprint)
---

Much of the web's encryption rests on RSA: multiplying two huge primes is easy, but recovering them from the product, a number around 617 digits long for RSA-2048, is practically impossible for ordinary computers. A large enough quantum computer running Shor's algorithm could do it. A [new preprint](https://arxiv.org/abs/2611.31158) by Xiaodi Li and colleagues lowers the estimated cost of that job again.

## The expensive part

Most of Shor's algorithm's cost comes from modular exponentiation: one giant multiplication, repeated over and over. Researchers count the cost in Toffoli gates, the expensive non-Clifford steps of a fault-tolerant quantum computer, and in logical qubits.

## Many small clocks

Recent designs, including Craig Gidney's 2025 work that brought RSA-2048 below a million physical qubits, use residue number systems: instead of handling the giant number, they work with its remainders modulo thousands of small primes, like reading the time on many small clocks. That saves qubits but still needs billions of Toffolis, and the stages are tightly coupled, with rare overflow errors too infrequent for random simulation to catch.

![Bars comparing expected Toffoli gates: Gidney 2025 baseline and this paper's design, up to 79% fewer.]({{ '/assets/posts/2026-11-27-rsa-quantum/toffolis.png' | relative_url }})
*Relative cost: up to 78.6% fewer expected Toffoli gates at matched precision.*

## AI search, checked by proofs

The team used large-language-model-driven search (the paper's disclosure names GPT-6 Astra) to redesign the pipeline across stages, and built a deterministic compiler that produces a family of trade-off circuits. They bounded the rare overflow probabilities analytically and verified the gate sequences. Compared with Gidney's 2025 baseline under matched accounting, the qubit-Toffoli product falls by 70.1% and expected Toffolis by up to <mark>78.6%, below one billion for the first time</mark>.

## The catch

This is a resource estimate, not an attack: no existing quantum computer can run it. It's a preprint, not yet peer reviewed. Estimates like this are why the move to post-quantum encryption is already under way.
{: .catch}

The target keeps moving closer, one design at a time.
