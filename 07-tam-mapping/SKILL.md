---
name: tam-mapping
description: Use when asked to map the total addressable market, estimate TAM size, or segment a market before starting a campaign
---

# TAM Mapping

Map the total addressable market for a given ICP — estimate volume, segment it by priority tier, and identify the best starting point.

## What you need

- ICP definition (industry, company size, geography, business model)
- Target personas (roles you plan to reach)
- Known data sources available (Apollo, Sales Navigator, Clay, LinkedIn)

## Process

1. Query Apollo via MCP (or instruct manual search if no MCP) with ICP filters: industry, headcount range, geography, technology
2. Pull headcount from Sales Navigator as a cross-reference
3. Estimate contacts per company based on persona density (e.g., companies of 50–200 have roughly 1–2 VPs of Sales)
4. Calculate:
   - Total companies matching ICP
   - Estimated total contacts (companies × avg decision-makers per company)
   - Estimated reachable contacts (apply ~60% email find rate)
5. Segment the market into tiers:
   - **Tier 1**: strongest ICP fit + active signal present
   - **Tier 2**: strong ICP fit, no active signal yet
   - **Tier 3**: marginal fit, worth testing at lower volume
6. Estimate campaign runway (how many months before TAM is exhausted at given send volume)

## Output format

```
TAM Map: [ICP name]
Date: [date]

MARKET SIZE
Total companies: ~[n]
Total target contacts: ~[n]
Reachable contacts (est.): ~[n]

SEGMENTATION
Tier 1 (signal + fit): ~[n] companies | ~[n] contacts
Tier 2 (fit, no signal): ~[n] companies | ~[n] contacts
Tier 3 (marginal fit): ~[n] companies | ~[n] contacts

RUNWAY ESTIMATE
At [n] emails/day → Tier 1 exhausted in [n] months
Full TAM covered in [n] months

Data sources used: [list]
Confidence: [High / Medium / Low] — [reason]
```

## Notes

- TAM estimates are directional, not exact — flag confidence level
- If TAM is under 2,000 contacts total, recommend ABM approach instead of hypothesis-driven outbound
- Re-run TAM mapping every quarter — markets shift, new companies enter ICP
- Include both email and LinkedIn headroom in the estimate
