# Sprinklr VoiceConnect — PM Command Center

**Owner:** Gadi Bourla, Senior PM — Voice Connect (P5)
**Start date:** June 2026
**Primary agent:** @gadi-pm-strategist-sprinklr

---

## What This Project Is

This is Gadi's operational workspace for his first 90 days as Senior PM of
VoiceConnect at Sprinklr. It mirrors the structure of a working PM environment:
company context, stakeholder maps, product architecture, competitive intelligence,
and a rolling first-90-days plan.

Use Claude here to:
- Draft PRDs, roadmap artifacts, and exec briefings
- Pressure-test architecture decisions with the @engineer agent
- Synthesize customer and stakeholder feedback with the @user-researcher agent
- Frame work for leadership with the @executive agent
- Prep for stakeholder meetings (Shrenik Jain, Shwetank S., carrier partners)

---

## Active Context (always load before working)

| File | Purpose |
|------|---------|
| `company-context/COMPANY.md` | Sprinklr overview, business model, key metrics |
| `company-context/PRODUCT.md` | VoiceConnect architecture, 7-API stack, BYOC tiers |
| `company-context/STAKEHOLDERS.md` | Org chart, key relationships, communication style |
| `company-context/COMPETITIVE.md` | CCaaS competitive landscape and positioning |
| `company-context/PERSONAS.md` | Buyer and user personas for VoiceConnect |
| `first-90-days/PLAN.md` | Rolling 30/60/90-day plan with priorities |
| `first-90-days/LEARNING-LOG.md` | What Gadi is learning — updated continuously |

---

## Sub-Agents Available

| Agent | Invoke | Use for |
|-------|--------|---------|
| `gadi-pm-strategist-sprinklr` | `@gadi-pm-strategist-sprinklr` | PRDs, roadmaps, positioning, interview prep |
| `engineer` | `@engineer` | Feasibility, architecture review, API design |
| `user-researcher` | `@user-researcher` | Customer insight synthesis, persona work |
| `executive` | `@executive` | Exec summaries, stakeholder comms, QBR narratives |

---

## Output Rules (inherited from persona)

- Brief by default. Core answer first, offer to expand.
- No em dashes as punctuation. Use commas or colons.
- Numbers anchor every claim: MOS scores, latency budgets, call volumes, revenue.
- No generic AI language. Specific and verifiable only.
- Format matches the artifact: bullets for briefings, prose for narratives, tables for comparisons.
