---
date: 2026-12-09 13:28:00 +0530
title: "Humanoid robot data can tell who trained it, 97 times in 100"
dek: "Mapping a person's motion onto a robot removes their body shape, but not the rhythm of how they move."
topic: Robotics
format: paper
review_status: peer-reviewed
thumb: /assets/posts/2026-12-09-robot-operator/thumb.jpg
sources:
  - title: "Afnan, Jain, Farrukh, Who Moved the Robot? Humanoid Datasets Remember Their Operators, arXiv:2612.08583 (5 Dec 2026), accepted to NeurIPS 2026"
    url: https://arxiv.org/abs/2612.08583
    note: (peer-reviewed conference paper)
---

Humanoid robots learn to walk and dance by copying people in motion-capture suits. When that motion is mapped onto a robot, the person's body shape is discarded, so the shared data is assumed to be anonymous.

## The test

Sihat Afnan, Unnat Jain and Habiba Farrukh at UC Irvine tested that assumption on about 142,000 motion clips from 522 people, mapped onto a Unitree G1 humanoid. Their model, UNVEIL, reads how each robot joint moves, its position, speed and acceleration, limb by limb and over time.

![A person in a motion-capture suit and a humanoid robot copying the same pose.]({{ '/assets/posts/2026-12-09-robot-operator/joints.png' | relative_url }})
*Schematic: a human operator and the robot that copies them.*

## The results

From the robot's motion alone, it named the right person <mark>97.2% of the time</mark> and their gender 96%. For people it had never seen, its typical error was 3.9 cm for height and 5.3 kg for weight. The body shape is gone, but the speed and timing of every joint carry straight over to the robot.

## The catch

Only one robot body was studied, and it isn't yet known whether these signatures survive into the robot policies trained on the data.
{: .catch}

As humanoid training data is shared more widely, the people who provide it may need the same privacy protections as anyone else whose data is recorded.
