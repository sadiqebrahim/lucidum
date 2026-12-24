---
date: 2026-12-24 08:37:00 +0530
title: "An 80-qubit quantum computer watched a tiny 'false vacuum' decay"
dek: "Physicists from IBM, CERN, KIT and Cambridge simulated the decay of a false vacuum on IBM hardware and compared the rate with theory."
topic: Quantum computing
format: paper
review_status: preprint
thumb: /assets/posts/2026-12-24-false-vacuum/thumb.jpg
sources:
  - title: "Fraxanet, Ingoldby, Spannowsky, Williams and Wingate, False vacuum decay near a tricritical point on quantum hardware, arXiv:2612.29370 (17 Dec 2026)"
    url: https://arxiv.org/abs/2612.29370
    note: (preprint)
---

Our universe might sit in a false vacuum: stable for now, but able, in principle, to drop into a lower-energy state. Studying how such a decay happens is hard on ordinary computers. A new experiment ran a tiny version on a quantum computer.

## Ball in a dip

Picture a ball resting in a shallow dip on a hillside, with a deeper valley nearby. Classically it stays put. Quantum mechanically it can tunnel through the hill. That tunnelling is false vacuum decay.

![A ball tunnelling from a shallow dip to a deeper valley.]({{ '/assets/posts/2026-12-24-false-vacuum/fig.png' | relative_url }})
*Schematic: tunnelling from the false to the true vacuum.*


## On the chip

The team built the landscape in a chain of 80 qubits on IBM's Heron processor, each qubit acting like a tiny magnet. A field tilts the energies so one arrangement becomes the false vacuum. They started every qubit in that state and let it evolve; bubbles of the true state should form and spread, so they tracked the average magnetisation as it slid from 1 toward 0, and extracted the decay rate from that slide.

The measured rate is in the right range of the semiclassical prediction (a fitted slope of about 0.14 against about 0.22), with the gap put mostly down to lattice effects. Hardware noise limits how deep the circuits can go.
{: .catch}

It is a one-dimensional toy model, not a simulation of the real universe, and the paper is a preprint. But it shows real-time quantum decay can be studied on today's machines.
