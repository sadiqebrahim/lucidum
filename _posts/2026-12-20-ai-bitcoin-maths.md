---
date: 2026-12-20 07:25:05 +0530
title: Did an AI just break the maths that guards Bitcoin?
dek: A 37-page preprint, mostly written by OpenAI's Codex and not yet checked by any human, claims a faster-growing attack on elliptic-curve cryptography. On a real 256-bit key, its own formula works out about 8 million times slower than today's standard attack.
topic: Deep tech
format: second-look
review_status: preprint
thumb: /assets/posts/2026-12-20-ai-bitcoin-maths/thumb.jpg
episode: 03
verdict: dark
headline_checked: "An AI found a new attack on the maths behind Bitcoin and online banking (the claim as it circulated, in our words)"
follow_up: We'll give this a Second Look when cryptographers have reviewed the proof.
sources:
  - title: "Elliptic Curve Discrete Logarithms in L[1/2] Time, Kaiyi Zhang (Tsinghua University), research preprint v1, 16 Dec 2026, CC BY 4.0"
    url: https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026
    note: (preprint, not peer-reviewed)
  - title: "The paper's PDF (37 pages): abstract, Sections 1-2 and the provenance note quoted here"
    url: https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026/paper.pdf
    note: (preprint)
  - title: "The author's earlier preprint, A deterministic subexponential algorithm for elliptic curve discrete logarithms, 15 Dec 2026"
    url: https://github.com/kzoacn/math/tree/main/preprints/A-deterministic-subexponential-algorithm-for-elliptic-curve-discrete-logarithms-December-15-2026
    note: (preprint)
---

This week a claim went around that an AI had found a new attack on elliptic-curve cryptography, the maths that protects Bitcoin wallets and a large share of secure web connections, and it stirred talk of encryption fears. The paper behind it is real and public. What it claims is a statement about very large keys in theory, and by its own numbers it is no threat to the keys in use today.

## What the paper actually is

The study is a [37-page preprint](https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026) by Kaiyi Zhang of Tsinghua University, posted on 16 December 2026. It follows a [preprint from the day before](https://github.com/kzoacn/math/tree/main/preprints/A-deterministic-subexponential-algorithm-for-elliptic-curve-discrete-logarithms-December-15-2026) that proposed the same leading result under a different model of computation. Its provenance note is unusually frank: Zhang set the goal, OpenAI's Codex contributed substantially to the algorithm, the proofs, the formal checks, the experiments and the writing, the work is "primarily AI-generated", and as of this version no part has been both checked and understood by a human. It has not been peer-reviewed.

## How the lock works

An elliptic curve, for cryptography, is a set of points with a rule for "adding" them. Your private key is a secret number: how many times a public starting point is added to itself. Doing those jumps forward is quick. Working out the number of jumps from where you landed, the elliptic curve discrete logarithm problem, is believed to be extremely hard. For general curves, the best known attacks need roughly the square root of the number of points: about 2^128 steps for a 256-bit key.

![Two schematic cost curves: the paper's grows more slowly but starts higher]({{ '/assets/posts/2026-12-20-ai-bitcoin-maths/diagram.png' | relative_url }})
*Schematic, not to scale: the paper's claimed cost grows more slowly with key size, but only overtakes today's attacks at sizes far beyond real keys.*

## What it claims

The paper describes a deterministic classical algorithm and claims a worst-case running time of L_q[1/2, √12], a "subexponential" rate that, as keys grow without limit, eventually beats the square-root rate of the standard attacks. It says this is the first publicly described approach to reach that rate for the general problem. A weaker version, with some unspecified constant in place of √12, comes with a full proof in the Lean proof checker. The √12 version rests on a written proof, and Lean checks only parts of it.

## Where the headline and the paper part ways

Plug a real key into the paper's own formula. Ignoring its small lower-order term, L_q[1/2, √12] for a 256-bit field comes to about 2^151 steps, our arithmetic. Today's standard attack needs about 2^128. That makes the new method <mark>roughly 8 million times slower</mark> on the keys people actually use (2^23 is about 8.4 million). The paper says the same in its own words: neither time bound predicts a practical crossover.

So the encryption-fears framing doesn't come from the paper. Even if every line is correct, nothing about Bitcoin or web security changes today. The open question is a mathematical one: whether the proof holds.

The claim is extraordinary, unreviewed and, by the author's account, not yet understood by any human. A machine-checked proof of the weaker version is a genuinely interesting signal, but whether that formal statement captures the problem exactly is itself something experts need to check.
{: .catch}

## The verdict

In the dark. The result might be real mathematics, and if it holds it would be a notable theoretical advance, but the evidence can't carry a verdict until cryptographers have worked through the proof. What we can say now: on real keys, it is slower than the attacks we already have.
