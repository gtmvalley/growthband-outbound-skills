---
name: second-brain-setup
description: Use when asked to set up a second brain, build a context library for a client, or create indexable company knowledge files for Claude to use across sessions
---

# Second Brain Setup

Build a structured, indexable knowledge base about a company — stored as markdown files — so Claude can instantly access deep context without being briefed from scratch every session.

## What you need

- Company name and description
- ICP and offer documentation
- Any existing materials: pitch deck, website copy, case studies, sales scripts, call recordings
- Team structure (who runs what)

## File structure to create

```
/[company-name]/
  CLAUDE.md          ← master context file, always loaded
  icp.md             ← ICP definition (output of icp-builder)
  offer.md           ← what you sell, pricing, positioning
  personas/
    vp-sales.md      ← persona profiles (output of persona-builder)
    cro.md
    founder.md
  signals/
    signal-map.md    ← buyer signals (output of buyer-signal-mapper)
  proof/
    case-studies.md  ← results, social proof, client outcomes
    objections.md    ← known objections and how to handle them
  competitors/
    [competitor].md  ← one file per key competitor
  campaigns/
    hypothesis-log.md ← record of all hypotheses tested and results
```

## CLAUDE.md structure (master file)

The CLAUDE.md file is the first thing Claude reads in any session. It should contain:
- One-sentence company description
- The offer in plain language
- ICP summary (3 lines)
- Links to all other files in the second brain
- Current campaigns running (update weekly)
- Last updated date

## Process

1. Create the directory structure above
2. Ask for all available materials (website, pitch deck, case studies, etc.)
3. Populate CLAUDE.md with the master context
4. Generate ICP file using icp-builder skill
5. Generate persona files using persona-builder skill
6. Generate signal map using buyer-signal-mapper skill
7. Populate proof files from provided materials
8. Create a hypothesis-log.md template for tracking campaign results
9. Return a checklist of what's complete and what still needs input

## Output

A complete file tree with populated markdown files. Return CLAUDE.md content first so it can be reviewed immediately.

## Notes

- The second brain is only valuable if it stays current — assign a weekly 15-minute update task
- Every hypothesis result should be logged in hypothesis-log.md — this becomes the institutional memory
- Competitors file is often skipped — don't skip it. Claude needs to know what objections to expect.
- If call recordings are available, extract exact customer language and add it to the relevant persona file — this is the highest-value input
- The CLAUDE.md file should be short enough to read in 60 seconds — it's a nav document, not a brief
