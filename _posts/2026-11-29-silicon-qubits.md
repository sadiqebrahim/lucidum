---
date: 2026-11-29 16:51:00 +0530
title: "A blueprint for 120,000 protected qubits on one silicon chip"
dek: "A new architecture arranges silicon spin qubits like a city of memory blocks, shuttle lanes and junctions. It's a design study; nobody has built it."
topic: Quantum
format: paper
review_status: preprint
thumb: /assets/posts/2026-11-29-silicon-qubits/thumb.jpg
follow_up: We'll give this a Second Look when the paper is peer reviewed.
sources:
  - title: "Tadokoro, Kodera, A scalable dense silicon qubit architecture with logical operations, arXiv:2611.33590 (25 Nov 2026)"
    url: https://arxiv.org/abs/2611.33590
    note: (preprint)
---

Fault-tolerant quantum computers need many physical qubits for every error-protected "logical" qubit. Silicon spin qubits, single electrons whose spin holds the information, are small and can be made with semiconductor manufacturing. A [new preprint](https://arxiv.org/abs/2611.33590) by Masahiro Tadokoro and Tetsuo Kodera proposes how to lay out a large machine with them.

## A city of qubits

Logical qubits, encoded with the rotated surface code, sit in **qubit memories** that also handle single-qubit logical operations. **Data-qubit lanes** shuttle electrons quickly in one dimension to connect them, and **cross junctions** route traffic and perform transversal logical CNOT gates.

![A grid of memory blocks connected by shuttle lanes and junctions.]({{ '/assets/posts/2026-11-29-silicon-qubits/city.png' | relative_url }})
*Schematic: memory blocks, lanes and junctions.*

## The numbers

Using experimentally demonstrated silicon parameters, the authors estimate a code distance of at least 21 is needed for logical error rates below one in ten billion per cycle. Analysing wiring with CMOS-compatible multiplexed control, they find that <mark>more than 120,000 logical qubits could fit on a 100 mm × 100 mm chip</mark>.

## The catch

This is an architecture on paper, built from estimates; no such chip exists. It's a preprint, not yet peer reviewed.
{: .catch}

If it holds up, silicon could let quantum computers scale the way ordinary chips did.
