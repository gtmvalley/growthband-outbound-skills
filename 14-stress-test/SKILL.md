---
name: stress-test
description: Use when asked to score an email, evaluate copy quality, run a QA check on a sequence, or check if a campaign is ready to send
---

# Stress Test

Score every email in a sequence from 0–10 against a defined quality rubric. Iterate until all steps hit 8.1 or above. Do not run a campaign until it passes.

## What you need

- Email sequence (all steps)
- ICP context
- Signal and hypothesis the sequence was written for

## Scoring rubric (each dimension 0–2, total max 10)

**Catchy** — Does the subject line or opening make the reader want to continue? Does it stand out from the 50 other emails in their inbox?

**Engaging** — Is the message written in a natural, human voice? Would a real person send this, or does it sound like a template?

**Logical** — Does the argument flow? Is the connection between signal → problem → offer clear and credible?

**Easy to read** — Is it short enough to scan in 15 seconds? No walls of text. No jargon. One idea per email.

**Points to the problem** — Does the email speak to a real, specific problem this person actually has — not a generic pain?

## Process

1. Score each step on all 5 dimensions (0 = bad, 1 = okay, 2 = strong)
2. Sum score per step (max 10)
3. If any step is below 8.1, identify the lowest-scoring dimension and rewrite that part only
4. Re-score. Repeat until all steps hit 8.1+
5. If a step hits 8.1 after rewrite, mark it as passed
6. Return final scores and a summary of what changed

## Output format

```
Stress test: [hypothesis name]
Date: [date]
Pass threshold: 8.1

STEP 1
Catchy: [0/1/2] — [one-line note]
Engaging: [0/1/2] — [one-line note]
Logical: [0/1/2] — [one-line note]
Easy to read: [0/1/2] — [one-line note]
Points to problem: [0/1/2] — [one-line note]
Score: [X/10] | [PASS / NEEDS WORK]

[Repeat for each step]

OVERALL
All steps passed: [Yes / No]
Weakest dimension across sequence: [dimension]
Recommended fix: [one specific change]
```

## Notes

- 8.1 is the minimum, not the target — push for 9+ on Tier 1 campaigns
- If a step keeps failing "engaging", the problem is usually passive voice or fake personalization
- If a step keeps failing "points to the problem", the signal isn't specific enough — go back to copy-generation
- Never launch a campaign where any step is below 8.1 — the weak step will drag reply rate down
- Stress-test the PS line separately if one is included — it's often the highest-read part of the email
