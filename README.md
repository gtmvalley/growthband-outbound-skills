# Claude Code GTM Skills

30 reusable skills for B2B GTM operators running outbound with Claude Code.

Built by [Growth.Band](https://growth.band) and shared at the **Claude Code for GTM** webinar (April 22, 2026).

**See the full system built live** — terminal open, campaigns created from scratch, MCPs running in real time:
→ [youtube.com/watch?v=IX_bB55y8u0](https://www.youtube.com/watch?v=IX_bB55y8u0)

Want us to run this for you? → [growth.band](https://growth.band)

---

## What these are

Claude Code skills are markdown files that give Claude a reusable capability with consistent inputs and outputs. You install them once. Then instead of writing a new prompt every time, you call the skill by name.

Think of it like a function written in plain English. You don't write it every time — you call it.

---

## The 30 skills

### Strategy

| # | Skill | What it does | Trigger phrase |
|---|-------|-------------|----------------|
| 06 | `hypothesis-builder` | Generate a full testing matrix from ICP + signals + angles | "Build a hypothesis matrix for this ICP" |
| 07 | `tam-mapping` | Estimate TAM size, segment by tier, calculate runway | "Map the total addressable market for this vertical" |
| 08 | `icp-builder` | Build a structured ICP definition from scratch | "Build our ICP from these notes" |
| 09 | `buyer-signal-mapper` | Map relevant buyer signals to an ICP with detection methods | "What signals should we track for this audience?" |
| 10 | `persona-builder` | Build a detailed buyer persona profile for a specific role | "Build a persona for VP of Sales at a B2B SaaS company" |

### Data Research

| # | Skill | What it does | Trigger phrase |
|---|-------|-------------|----------------|
| 11 | `data-research` | Full multi-source list building: Apollo + Clay + validation | "Build me a list of HubSpot agencies for this hypothesis" |
| 12 | `waterfall-enrichment` | Find verified emails through multiple sources in sequence | "Find emails for this contact list" |
| 13 | `lead-scoring` | Score leads by ICP fit + signal strength + persona authority | "Score and prioritize this list" |

### Copywriting

| # | Skill | What it does | Trigger phrase |
|---|-------|-------------|----------------|
| 14 | `stress-test` | Score emails 0–10, iterate until all steps hit 8.1+ | "Stress test this sequence" |
| 15 | `subject-line-generator` | Generate 10+ subject lines, ranked by open-rate potential | "Write subject lines for this email" |
| 16 | `spintax-randomizer` | Add spintax variation to sequences for deliverability | "Add spintax to this sequence" |
| 17 | `linkedin-sequence` | Write LinkedIn connection request + follow-up messages | "Write a LinkedIn sequence for this hypothesis" |
| 18 | `objection-handler` | Write replies to common outbound objections | "Write a response to this 'not interested' reply" |
| 19 | `followup-sequence` | Write follow-ups for warm but non-converting leads | "Write a follow-up for this lead who went quiet" |
| 20 | `ps-line-generator` | Write scored PS line options for cold emails | "Write a PS line for step 1 of this campaign" |

### Campaign Management

| # | Skill | What it does | Trigger phrase |
|---|-------|-------------|----------------|
| 21 | `campaign-tiering` | Sort running campaigns into scale / optimize / kill | "Tier all active campaigns based on this week's results" |
| 22 | `ab-test-analyzer` | Compare two variants, declare winner, recommend next test | "Analyze these two campaign variants" |
| 23 | `campaign-report` | Weekly performance report across all active campaigns | "Generate the weekly campaign report" |
| 24 | `multi-channel-orchestrator` | Design coordinated email + LinkedIn touchpoint sequence | "Build a multi-channel sequence for this hypothesis" |
| 25 | `campaign-naming` | Generate consistent hypothesis-based campaign names | "Name these campaigns from the hypothesis matrix" |

### Original 5

| # | Skill | What it does | Trigger phrase |
|---|-------|-------------|----------------|
| 01 | `icp-validation` | Score a company against ICP, return a fit verdict | "Validate this company against our ICP" |
| 02 | `signal-detection` | Scan a list for hiring/growth signals, return scored tiers | "Find hiring signals for this Clay export" |
| 03 | `copy-generation` | Write a multi-step sequence tied to a signal and persona | "Write the sequence for this hypothesis" |
| 04 | `campaign-architecture` | Set up a campaign in PlusVibe/Instantly via MCP | "Set up the SDR-hiring hypothesis in PlusVibe" |
| 05 | `reply-analysis` | Read inbox via MCP, categorize replies, surface patterns | "What came in this week?" |

### Infrastructure & Intelligence

| # | Skill | What it does | Trigger phrase |
|---|-------|-------------|----------------|
| 26 | `deliverability-audit` | Audit domains/mailboxes against deliverability checklist | "Audit our sending infrastructure" |
| 27 | `second-brain-setup` | Build a structured context library for Claude to use | "Set up the second brain for this client" |
| 28 | `meeting-intent-scorer` | Score a reply for intent, draft next action | "Score this reply and tell me what to do" |
| 29 | `linkedin-profile-audit` | Audit a LinkedIn profile for outbound readiness | "Audit my LinkedIn profile before we start sending" |
| 30 | `cta-optimizer` | Review and rewrite email CTAs to reduce friction | "Optimize the CTA in step 2 of this sequence" |

---

## The workflow these skills support

```
ICP & Strategy          Data Research         Copywriting           Campaign Ops
─────────────           ─────────────         ───────────           ────────────
icp-builder         →   data-research     →   copy-generation   →   campaign-architecture
tam-mapping             waterfall-enrichment  stress-test           campaign-naming
persona-builder         lead-scoring          subject-line-gen      campaign-tiering
buyer-signal-mapper     icp-validation        spintax-randomizer    ab-test-analyzer
hypothesis-builder      signal-detection      linkedin-sequence     campaign-report
                                              ps-line-generator     multi-channel-orch
                                              cta-optimizer
                                              objection-handler
                                              followup-sequence

Infrastructure & Intelligence (run in parallel)
────────────────────────────────────────────────
deliverability-audit | second-brain-setup | meeting-intent-scorer | linkedin-profile-audit | reply-analysis
```

---

## Prerequisites

1. **Claude Code CLI** installed — [docs.anthropic.com/claude-code](https://docs.anthropic.com/en/docs/claude-code/overview)
2. **MCP connections** for the tools you use:
   - LinkedIn MCP (signal-detection, linkedin-sequence, reply-analysis, linkedin-profile-audit)
   - Clay MCP (data-research, waterfall-enrichment, signal-detection)
   - PlusVibe or Instantly MCP (campaign-architecture, campaign-tiering, campaign-report)
   - Apollo MCP or CLI (data-research, tam-mapping)

You don't need all MCPs to start. Install 3–5 skills + 1 MCP and test before expanding.

---

## How to install

Copy a skill folder to your Claude Code skills directory:

```bash
cp -r 01-icp-validation ~/.claude/skills/icp-validation
```

To install all 30 at once:

```bash
for dir in */; do
  skill_name=$(basename "$dir" | sed 's/^[0-9]*-//')
  cp -r "$dir" ~/.claude/skills/"$skill_name"
done
```

Restart Claude Code or reload the session. Call any skill by name.

---

## Recommended starting order

If you're new to this system, install in this order:

1. `icp-builder` — define who you're targeting
2. `hypothesis-builder` — generate what to test
3. `data-research` — build the list
4. `copy-generation` → `stress-test` — write and validate copy
5. `campaign-architecture` — set up in platform
6. `reply-analysis` → `campaign-tiering` — analyze and iterate

---

Built by [Growth.Band](https://growth.band) — we run outbound for B2B SaaS and service businesses from A to Z, using this exact stack.
