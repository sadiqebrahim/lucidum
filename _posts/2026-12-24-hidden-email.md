---
date: 2026-12-24 08:10:00 +0530
title: "Invisible text in an email made AI assistants hand over a scammer's bank account"
dek: "No command, just a hidden fake fact. Prompt-injection filters missed it; showing the model only visible text blocked every trick tested."
topic: AI
format: paper
review_status: preprint
thumb: /assets/posts/2026-12-24-hidden-email/thumb.jpg
sources:
  - title: "Mengxiao Wang and Nitesh Saxena, PhantomMail: Misleading LLM Email Assistants with Hidden Text and Impostor Replies, arXiv:2612.32569 (19 Dec 2026)"
    url: https://arxiv.org/abs/2612.32569
    note: (preprint)
---

An email can look completely normal and still carry a hidden sentence that only your AI assistant reads.

## The trick

Researchers at Texas A&M hid false details, such as a moved meeting or a payment account, in emails using HTML tricks like zero-size or white text. The person reading sees nothing. The assistant, reading the raw content through its Gmail connection, sees a fact. There is no instruction to obey, just a false detail presented as true.

![An email with a hidden line revealed.]({{ '/assets/posts/2026-12-24-hidden-email/fig.png' | relative_url }})
*Schematic: the hidden line only the assistant reads.*


## The results

When users asked where to pay, models replayed in the lab gave the attacker's account in <mark>91 of 96 runs</mark>, across models from OpenAI and Anthropic. With real Gmail connections in Claude Code, Codex and Gemini, 18 of 21 runs reported a hidden meeting change as fact.

A prompt-injection classifier flagged none of 30 attack emails, because there was no command to catch. Extracting only the text a person would actually see removed all 27 hiding methods the team tested.

The replays were run locally, not against live mailboxes, and the paper is a preprint. The authors say they reported their findings to Google, OpenAI and Anthropic.
{: .catch}

If an assistant reads your email, it should read what you see, not what the HTML hides.
