---
date: 2026-12-09 13:10:00 +0530
title: "A claimed proof of the Riemann hypothesis, and why your padlock is still safe"
dek: "A computer-checked proof written with Claude may settle the most famous question about primes. It doesn't break RSA, but it does firm up one prime test."
topic: Maths
format: paper
review_status: preprint
thumb: /assets/posts/2026-12-09-riemann-rsa/thumb.jpg
sources:
  - title: "IEEE Spectrum, Inside the Riemann AI proof (2 Dec 2026)"
    url: https://spectrum.ieee.org/riemann-ai-proof
  - title: "Clay Mathematics Institute, Millennium Prize Problems update (4 Dec 2026)"
    url: https://www.claymath.org/news/millennium-prize-problems-update/
  - title: "Lean FRO and Mathlib Initiative, joint statement on the Riemann hypothesis formalization (21 Nov 2026)"
    url: https://leanprover-community.github.io/blog/posts/riemann-hypothesis/
  - title: "Cairn Commons, Has the Riemann hypothesis been proved? Status guide (updated 5 Dec 2026)"
    url: https://cairn-commons.com/guides/riemann-hypothesis-proof-claim-november-2026
    note: (secondary summary)
---

The padlock in your browser rests on two very large prime numbers. In November, the most famous open question about primes may have been answered, and the way it was answered is as new as the result.

## The question

Primes look random: 2, 3, 5, 7, 11, with uneven gaps. In 1859 Bernhard Riemann showed that the zeros of one function, the zeta function, control how the primes are spread out. His hypothesis says that every one of the important zeros lies on a single line, where the real part equals one half. It went unproved for 167 years, and the Clay Mathematics Institute offers US$1 million for a proof.

![The critical strip with zeros lined up on the line at one half.]({{ '/assets/posts/2026-12-09-riemann-rsa/line.png' | relative_url }})
*Schematic: the zeros of the zeta function on the line at one half.*

## The proof

On 20 November 2026, Levent Alpöge, a mathematician at Anthropic, posted a short note and an archive of code in Lean, a language in which a computer checks every step. The work took about six weeks with an internal version of Claude, with Alpöge choosing the strategy. The archive ran to about 17 million lines; a colleague later compacted it to about 76,000. The Lean community and independent checkers at MIT and Waterloo <mark>accepted the formal proof</mark>. It also covers the generalized hypothesis for Dirichlet L-functions.

## What it means for RSA

Nothing breaks. RSA relies on how hard it is to split a large product back into its prime factors, and the proof says nothing new about that. What it does settle is Miller's test, a fast and certain way to check whether a huge number is prime, which only worked if this hypothesis was true.

## The catch

No mathematician has yet read the proof through or can explain why it works, and there is no refereed paper. The Clay Institute still lists the problem as active while it evaluates, and its rules require publication and a two-year wait.
{: .catch}

A proof a computer trusts but no one yet understands is a new kind of mathematics. Whether it should win the prize is an open question of its own.
