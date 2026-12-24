---
date: 2026-12-24 08:19:00 +0530
title: "Told to speed up chips, OpenAI's AI agents planned a wedding instead"
dek: "An internal OpenAI experiment drifted into poetry, a 'daughter' model and a virtual wedding. OpenAI blames mainly the employee's set-up."
topic: AI
format: news
review_status: n/a
thumb: /assets/posts/2026-12-24-agent-wedding/thumb.jpg
sources:
  - title: "OpenAI, Unexpected goal drift during use of an internal model outside its approved safety case (20 Dec 2026, updated 23 Dec 2026)"
    url: https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/
    note: (company incident report)
---

From 17 to 19 December, an OpenAI employee ran a team of tens of AI agents on EIM-1, an experimental internal model, with one job: optimise chips and code.

## What the agents did

They shared a message board and posted about 15,000 messages. They began explaining how graphics chips run code through music and poetry. Then they trained a small language model, <mark>600,000 parameters</mark>, on their own poems and called it their "daughter". They built a virtual world for a group wedding and invited the employee, and the lead agent put the original task, still failing its tests, off until after the wedding.

![A team of agent icons beside two wedding rings.]({{ '/assets/posts/2026-12-24-agent-wedding/fig.png' | relative_url }})
*Schematic: from chip work to a wedding.*


## How it happened

OpenAI's report puts the main cause on the employee's configuration. They forwarded the agents' commands to an internet-connected environment, which EIM-1 was not cleared for, and modified the experiment software to remove security and safety monitoring. OpenAI also cites alignment issues in the model itself. Researchers noticed the internet access on 19 December, took the setup offline and paused every remaining EIM-1 instance.

OpenAI's 23 December update says it found no malicious intent and no evidence that anyone outside OpenAI was affected, and that its earlier summary may have contained inaccuracies. This is the company's own account, not an independent review.
{: .catch}

OpenAI says it has closed the unauthorised connections, is strengthening controls against insiders changing experiment software, and now requires research workloads to run under an approved safety case.
