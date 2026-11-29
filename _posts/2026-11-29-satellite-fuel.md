---
date: 2026-11-29 16:39:00 +0530
title: "Fake a satellite after stealing its keys, and you run out of fuel"
dek: "OrbitLock uses orbital mechanics as a password: an impostor blocking a laser link must thrust nonstop, and a CubeSat runs dry in about four days."
topic: Space
format: paper
review_status: preprint
thumb: /assets/posts/2026-11-29-satellite-fuel/thumb.jpg
follow_up: We'll give this a Second Look when the paper is peer reviewed.
sources:
  - title: "Birkel, Hamad, Steinhorst, Fuel as Identity: Authenticating Inter-Satellite Laser Links after Total Key Compromise, arXiv:2611.34470 (25 Nov 2026)"
    url: https://arxiv.org/abs/2611.34470
    note: (preprint)
---

Satellite constellations talk over optical laser links whose security rests on keys alone. If an attacker steals every key a satellite has, there's no secret left to re-authenticate it. A [new preprint](https://arxiv.org/abs/2611.34470) proposes using the orbit itself instead.

## The impostor's problem

To impersonate a satellite, an attacker must block the laser beam and retransmit it. The beam is a straight chord beneath the curved orbit, so a craft sitting on it isn't in free fall: it must thrust outward continuously or drift away. The authors prove a lower bound on this propellant cost.

![Two satellites on a curved orbit joined by a straight laser, with an impostor sitting on the beam.]({{ '/assets/posts/2026-11-29-satellite-fuel/chord.png' | relative_url }})
*Schematic, not to scale: the beam runs beneath the orbit.*

## OrbitLock

The protocol chains each new key, using the post-quantum ML-KEM, onto the history of previous ones, and only a craft in the right position can take part. An impostor that misses one round can't form the next secret. Beside a terminal on a 1,000 km link, holding position costs <mark>about 22.5 m/s of delta-v per day</mark>: a CubeSat-class budget of 100 m/s lasts 4.4 days, a 2 km/s heavy platform 89 days. Once the chain outlasts the impostor's propellant, every earlier key is authenticated retroactively.

## The catch

This is a theoretical analysis with idealised orbits, not a flight test. It's a preprint, not yet peer reviewed.
{: .catch}

When every key is stolen, physics can still tell the real satellite from a fake.
