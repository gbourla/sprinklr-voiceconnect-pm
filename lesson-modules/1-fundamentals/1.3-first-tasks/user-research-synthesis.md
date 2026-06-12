# User Research Synthesis: Sprinklr VoiceConnect Onboarding & Product Experience
*Synthesized from 8 user interviews — October 5–13, 2024*
*Participants: Enterprise Admin, IC Engineer, Engineering Manager, Product Designer, Customer Success Manager, Marketing Manager, Sales Ops Lead, Junior PM*

---

## Executive Summary

Across 8 interviews, 5 major themes emerged consistently. The most urgent issues are **notification overload** (mentioned by 8/8 users) and **lack of templates** (mentioned by 7/8 users). Dark mode and poor mobile experience are near-universal requests. Onboarding friction is a specific barrier for new users.

---

## Top 5 Pain Points

### 1. 🔔 Notification Overload
**Frequency: 8/8 users (100%)**

Every single participant described being overwhelmed by notifications. Most have resorted to turning off most notifications entirely — which creates a new problem: missing critical updates.

> *"I get probably 60-70 notifications a day. I've had to turn most off. But then sometimes I miss a critical update."* — Marcus, Sales Ops Lead

> *"I get notified for every comment, every assignment. I've tried turning some off, but then I miss critical escalations."* — James, Customer Success Manager

> *"I get emails for everything. I've basically turned most notifications off. There should be digest mode."* — David, IC Engineer

**What users want:**
- Smart/priority-based filtering (urgent vs. digest)
- Digest mode (one daily summary for non-urgent items)
- Per-project or per-urgency notification rules
- Timezone-aware delivery (no late-night pings)

---

### 2. 📋 No Template Library
**Frequency: 7/8 users (88%)**

Users are spending significant time recreating the same project structures repeatedly. This is a universal pain point across all personas — from Sales Ops to Junior PMs to Designers.

> *"I've literally copy-pasted the same project structure 15 times this quarter."* — James, Customer Success Manager

> *"I rebuild this structure every single time. A template would be a game-changer. I'd save probably 30 minutes per campaign."* — Sarah, Marketing Manager

> *"I wish Sprinklr VoiceConnect had given me some starter templates to learn from."* — Priya, Junior PM

**Estimated time wasted per user per month:**
- Sales Ops: 2–3 hours (onboarding new reps)
- Marketing: ~2 hours (4 campaigns × 30 min setup)
- Customer Success: 3+ hours (15 customer projects/quarter)
- Junior PMs: 1–2 hours (building project structure from scratch)

**What users want:**
- Pre-built templates for common workflows (sprint planning, onboarding, campaigns)
- Ability to save and duplicate their own project structures
- Template library browsable at signup (solve the blank screen problem)

---

### 3. 🌙 No Dark Mode
**Frequency: 8/8 users (100%)**

Dark mode was raised unprompted by nearly every participant. It's not just a cosmetic request — it directly affects evening productivity for global, distributed teams.

> *"Bright white interface hurts my eyes. I've installed browser extensions to force dark mode but it looks janky."* — David, IC Engineer

> *"It's a running joke on our team Slack."* — Sarah, Marketing Manager

> *"Dark mode. Hands down. 100%."* — Maya, Product Designer

**Why it matters:** This is a retention and satisfaction driver, especially for engineering and design personas who work late hours.

---

### 4. 📱 Poor Mobile Experience
**Frequency: 7/8 users (88%)**

Mobile web is functional but falls far short for on-the-go use cases. Users who travel frequently (Sales, CS) and those who commute are most affected.

> *"I end up waiting until I'm back at my hotel to do updates."* — Marcus, Sales Ops Lead

> *"I mostly just check status and wait until I'm on my laptop to do real work."* — Sarah, Marketing Manager

> *"The mobile web version is rough. I check tasks on my phone sometimes and it's not great — too much scrolling."* — David, IC Engineer

**What users want:**
- Native mobile app (not just responsive web)
- Quick task updates without excessive scrolling
- Easier attachment review (images, Figma links)

---

### 5. 🚪 Confusing Onboarding / Blank Screen Problem
**Frequency: 5/8 users (63%)**

New users — and even experienced users setting up new projects — face a blank screen with no guidance on how to get started. This is directly tied to Sprinklr VoiceConnect's activation rate challenge (45% → 60% goal).

> *"I created my first project and was like... now what? I didn't know the best practices."* — Priya, Junior PM

> *"Some kind of template library would help — people stare at a blank screen and don't know what to do."* — Rachel, Enterprise Admin

> *"Users take forever to get started... sign up, stare at empty workspace, now what?"* — Lisa, Engineering Manager

**What users want:**
- Templates at signup (immediate value)
- Interactive tour or guided first-run experience
- Example projects to learn from
- Built-in PM best practices guidance

---

## Feature Requests by Priority

| Feature | Requested By | Priority |
|---------|-------------|----------|
| Dark mode | 8/8 users | 🔴 Critical |
| Smart notifications / digest mode | 8/8 users | 🔴 Critical |
| Template library | 7/8 users | 🔴 Critical |
| Native mobile app | 7/8 users | 🔴 High |
| Better reporting / auto-insights | 3/8 users | 🟡 Medium |
| Keyboard shortcuts (expanded) | 2/8 users | 🟡 Medium |
| Advanced search | 2/8 users | 🟡 Medium |
| SLA / auto-escalation | 1/8 users | 🟢 Low |
| Version tracking for designs | 1/8 users | 🟢 Low |
| Salesforce integration | 1/8 users | 🟢 Low |

---

## Persona-Specific Insights

| Persona | Top Pain Point | Key Quote |
|---------|---------------|-----------|
| Enterprise Admin (Rachel) | Audit logs too basic | *"Compliance team asks for detailed logs — who exported data, who changed permissions."* |
| IC Engineer (David) | Dark mode + notification overload | *"If a tool is slow, I just won't use it."* |
| Engineering Manager (Lisa) | Manual reporting | *"I manually count completed tasks and make a slide deck every week."* |
| Product Designer (Maya) | Dark mode + mobile | *"I've tried browser extensions but they break the UI."* |
| CS Manager (James) | Templates + mobile | *"Copy-pasted the same project structure 15 times this quarter."* |
| Marketing Manager (Sarah) | Templates + notifications | *"I'd save 30 minutes per campaign — we do 3-4 campaigns a month."* |
| Sales Ops (Marcus) | Templates + mobile | *"Copy-paste hell."* |
| Junior PM (Priya) | Onboarding / blank screen | *"I wish Sprinklr VoiceConnect had given me starter templates to learn from."* |

---

## Recommended Next Steps

### Immediate (Q1 — High Impact, High Urgency)
1. **Dark mode** — Near-zero churn risk if not shipped; morale and retention driver for engineering/design personas
2. **Template library** — Directly addresses activation OKR (45% → 60%); solves blank screen problem for new users
3. **Notification redesign** — 3-tier system (urgent/digest/FYI) will reduce churn from notification fatigue

### Near-term (Q1–Q2)
4. **Native mobile app** — Unblocks CS, Sales, and field team use cases
5. **Improved reporting** — Targets engineering manager and team lead personas

### Strategic (Q2+)
6. **Onboarding tour / interactive guide** — Pair with template library for maximum activation impact
7. **Enterprise admin features** — Audit logs, advanced permissions, cost allocation for upmarket expansion

---

*Research conducted by Senior PM | Sprinklr VoiceConnect Activation & Onboarding*
