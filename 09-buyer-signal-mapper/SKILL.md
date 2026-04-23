---
name: buyer-signal-mapper
description: Use when asked to identify which buyer signals apply to an ICP, map signals to personas, or build a signal tracking plan
---

# Buyer Signal Mapper

Map the full set of buyer signals relevant to an ICP — ranked by intent strength, with the tool and method to detect each one.

## What you need

- ICP definition (reference ICP file or provide inline)
- Target personas
- Tools available for signal detection (Clay, Trigify, LinkedIn, Apollo, Crunchbase, BuiltWith)

## Signal library

Use these as the starting set. Add ICP-specific signals after the core list:

**Leadership signals** (highest intent)
- New CRO / VP Sales / CMO hired in last 90 days
- Founder is now running sales directly (no VP)
- Previous decision-maker left — new person in role

**Hiring signals** (high intent)
- Actively hiring SDRs → needs outbound infrastructure
- Actively hiring AEs → scaling pipeline, needs more top-of-funnel
- Hiring RevOps / Sales Ops → systematizing GTM
- Paused or closed sales hires → budget pressure, ROI-sensitive

**Growth signals** (medium-high intent)
- Raised Series A/B in last 6 months
- Headcount grew 20%+ in last 6 months
- Opened new office or market
- Product launch or major feature announcement

**Technology signals** (medium intent)
- Recently adopted or removed a specific tool
- Job descriptions mention a competitor tool
- Tech stack shows gap your product fills

**Engagement signals** (medium intent)
- Someone from the company liked/commented on relevant LinkedIn content
- Company visited your pricing page (if intent data available)
- Downloaded a relevant piece of content

**Timing signals** (variable)
- End of fiscal quarter approaching
- Company recently announced layoffs (budget consolidation = opportunity)
- Competitor went down, had public outage, or raised prices

## Process

1. Review ICP and personas
2. Select the 8–12 most relevant signals from the library above
3. For each signal: identify the best detection method and tool
4. Rank signals by intent strength (1 = highest)
5. Flag which signals are automatable vs. require manual research

## Output format

```
Signal map: [ICP name]
Date: [date]

RANK | SIGNAL | DETECTION METHOD | TOOL | AUTOMATABLE?
1 | New VP Sales hired (last 90 days) | LinkedIn job change + MCP query | Trigify / Clay | Yes
2 | Actively hiring SDRs | LinkedIn jobs search | Clay / Apollo | Yes
3 | Series A/B raised last 6 months | Funding data | Crunchbase / Clay | Yes
...

Signals to track automatically: [list]
Signals requiring manual check: [list]

Recommended starting signals for first hypothesis wave: [top 3]
```

## Notes

- Start with the 3 highest-intent signals for the first campaign wave — don't try to use all 12 at once
- Signals lose power after 90 days — always filter by recency
- Combine signals for highest precision: "new VP Sales + actively hiring SDRs" is stronger than either alone
- If a signal can't be detected with available tools, note it but don't build a hypothesis around it
