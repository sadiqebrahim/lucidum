---
date: 2026-12-24 08:13:00 +0530
title: "Pixelating a password in a screenshot doesn't hide it"
dek: "A new study recovered every character from common blur and pixelation tools, even after WhatsApp's compression. The safe way is a solid bar across the whole line."
topic: Security
format: paper
review_status: preprint
thumb: /assets/posts/2026-12-24-pixel-password/thumb.jpg
sources:
  - title: "Aman Kumar, The Illusion of Visual Erasure: An Empirical Security Analysis of Image, Document, and Container Redaction Failures, and a Formal Framework for Safe Redaction, arXiv:2612.30426 (18 Dec 2026)"
    url: https://arxiv.org/abs/2612.30426
    note: (preprint)
---

Blurring or pixelating a password before you share a screenshot feels safe. A new preprint shows it usually isn't.

## Why pixelation isn't erasing

A pixelated block is the average colour of everything underneath it, so the information is mixed, not removed. If an attacker knows the font, they can draw candidate letters, pixelate them the same way and keep the ones whose blocks match. Against blur and pixelation in ImageMagick and GIMP, the study recovered <mark>100% of the characters</mark>; against the default pixelation in the screenshot tool ShareX, 98.75%.

![98.75 percent of characters recovered.]({{ '/assets/posts/2026-12-24-pixel-password/fig.png' | relative_url }})
*98.75% of characters recovered from ShareX's default pixelation.*


## Sharing didn't help

After WhatsApp's JPEG compression, an 8×8 pixel mosaic still decoded exactly, and text under a dark highlighter stroke stayed readable. Even a solid black box can leak a little: its width hints at how long the hidden text is.

The paper is a preprint by an independent researcher, and every test used dummy text. The attacks assume the attacker knows the character set and font.
{: .catch}

The paper's advice: replace the sensitive area with one fully opaque colour, use a bar that spans the whole line whatever the secret's length, and save a fresh copy of the file rather than editing in place.
