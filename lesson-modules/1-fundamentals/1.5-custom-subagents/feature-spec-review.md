# Feature Spec Review: Real-Time Collaboration
**Spec reviewed:** `feature-spec-realtime-collab.md`
**Reviewers:** (@_@) Engineer · (ಠ_ಠ) Executive · (^◡^) User Researcher

---

## Overall Verdict

The direction is right and the feature is worth building. The spec is not yet ready for engineering handoff. Three themes run across all three reviews:

1. **The timeline is optimistic by ~2x** — plan for 20–24 weeks, not 11.
2. **Critical decisions are left open** that must be resolved before any code is written (OT vs. CRDT, document model, permissions).
3. **The spec is written from a system perspective** — it lacks both business metrics and user research grounding.

---

## (@_@) Engineer Review

### Technical Feasibility
Buildable — real-time collaborative editing is a solved problem. The primitives exist (WebSockets, Yjs/CRDT, OT). The question is whether the team has experience with distributed state synchronization, because implementation details are unforgiving.

**Immediate flag:** OT and CRDT are listed as interchangeable options. They are not. This architectural decision must be made before implementation starts — the entire sync layer depends on it.

### Implementation Complexity

| Phase | Spec Estimate | Realistic Estimate | Notes |
|---|---|---|---|
| Cursor sharing | 2 weeks | 2–3 weeks | Reasonable if WebSocket infra exists |
| Real-time text sync | 4 weeks | 6–10 weeks | Severely underestimated |
| Conflict resolution | 3 weeks | Already in Phase 2 | Cannot be decoupled from sync |
| Mobile support | 2 weeks | 4–6 weeks | Background handling and battery constraints add complexity |
| **Total** | **11 weeks** | **18–24 weeks** | |

**Critical scoping error:** Phases 2 and 3 are the same problem. You cannot build real-time text sync and then "add" conflict resolution later. Shipping Phase 2 without conflict resolution means shipping a product that silently corrupts documents.

### Key Challenges

- **OT vs. CRDT — decide now.** Recommendation: use **Yjs** (CRDT). It is MIT-licensed, mature, has bindings for ProseMirror/TipTap/Quill, and handles cursor transforms, offline sync, and state GC out of the box.
- **Rich text vs. plain text.** The spec doesn't specify. A collaborative rich-text editor is orders of magnitude harder than a plain textarea. This must be defined before architecture begins.
- **Cursor positions in rich text** are document offsets, not pixel coordinates. They must be transformed when remote users insert text. This is part of the CRDT problem — not a separate Phase 1 task. Treating it as such will require a full rewrite.
- **Connection resilience is not optional.** The open question "what if WebSocket drops?" must be answered in the design before Phase 1. Reconnection, operation buffering, and state reconciliation on reconnect are required. Yjs handles most of this; rolling your own adds 3–4 weeks.
- **WebSocket scaling** requires stateful connections. Horizontal scaling needs a pub/sub layer (Redis, NATS) — not mentioned in the spec.
- **Mobile.** iOS/Android aggressively suspend background network activity. 2 weeks for mobile is not credible.

### Performance & Scalability

- 500ms sync target is achievable; with Yjs and a regional server, real-world latency is 50–150ms.
- 10 concurrent editors is trivially scalable. The real concern is documents-per-server at scale (plan for 10k–20k concurrent WebSocket connections per instance).
- **The "5% conflict rate" metric is wrong.** With proper CRDT/OT there are no conflicts by definition — all edits merge deterministically. This metric suggests a locking/optimistic-concurrency mental model, which is the wrong approach.
- CRDT document state grows over time. Define a snapshot/compaction strategy for long-lived documents.

### Recommendations

1. Use **Yjs + Hocuspocus** (WebSocket server with persistence and auth hooks). Eliminates most Phase 2–3 backend work.
2. Collapse Phases 2 and 3 into one phase.
3. Define the document model before writing any code.
4. Build reconnection/offline buffering in Phase 1.
5. Add WebSocket infra plan (Redis pub/sub, load testing targets).
6. Revise timeline to 20–24 weeks.

### Open Questions (Blocking)

1. What is the document model? (Plain text, rich text, structured blocks?)
2. Does the existing editor have plugin architecture compatible with Yjs?
3. Is offline editing a requirement or just graceful degradation?
4. What is the persistence layer for document snapshots?
5. What are the auth/permissions requirements at the WebSocket layer?
6. What does "edit history for accountability" mean — last-modified-by or full operation log?
7. What is the mobile target? (Native, React Native, or mobile web?)
8. Is there a maximum document size?

---

## (ಠ_ಠ) Executive Review

### Executive Summary

- **What:** Add real-time multi-user document editing (up to 10 simultaneous editors) with live cursors and conflict resolution across web and mobile.
- **Why:** Collaboration is table-stakes in the document editing space — without it, we are functionally behind Google Docs, Notion, and Confluence in a feature category that directly drives team adoption and retention.
- **Impact:** This is a retention and expansion play. Teams that collaborate in-product have significantly higher DAU/MAU and are substantially harder to churn.

### Business Impact

| Metric | Expectation |
|---|---|
| Team seat expansion | Real-time collaboration is the #1 driver of multi-seat upgrades in productivity tools |
| Retention | Collaborative products see 20–40% lower churn vs. single-player tools (industry benchmark) |
| Activation | Shared sessions reduce time-to-value for new users onboarded by existing customers |
| Competitive | Eliminates a common sales objection against Notion/Google Docs |

**Gap:** The spec contains zero business metrics — no adoption rate target, no MAU/DAU impact estimate, no revenue or retention delta. An investment of this size (11+ weeks, 5+ engineers) requires a quantified business case before approval.

### Strategic Context

- If we are positioned as a team productivity tool, real-time collaboration is a prerequisite, not a differentiator. Shipping this closes a critical capability gap.
- This directly unlocks viral/network-effect acquisition: users invite collaborators, collaborators become customers.
- The mobile requirement is correct — deprioritizing it creates a first-class/second-class experience that damages brand perception.
- CRDT vs. OT is a consequential long-term architectural decision. It must not remain open at engineering kickoff.

### Risks & Mitigation

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| Infrastructure cost blowout at scale | Medium | High | Model WebSocket costs at 10x and 100x current load before committing |
| Network/offline handling unresolved | High | High | Blocking issue for mobile; must be scoped before Phase 4 |
| OT/CRDT complexity underestimated | High | High | Evaluate Yjs/Automerge/ShareDB before any build decision |
| Scope creep delaying Phase 1/2 value | Medium | Medium | Gate each phase with a go/no-go review |
| Security and data integrity in multi-user edits | Medium | High | No mention of auth, permissions, or audit logging — must be scoped |

### Resource Requirements

The request for 5 engineers over 11 weeks is not yet validated. Gaps:

- No QA headcount quantified ("QA support" is not a staffing plan).
- No DevOps/infrastructure resource for WebSocket scaling and monitoring.
- No design resource — collaborative UI is a UX-intensive problem.
- No clarity on whether engineers are existing team members or new hires. If new hires, add 4–6 weeks.

Revised realistic estimate to socialize: **13–15 weeks minimum** with proper resourcing.

### Decision Needed

Approve Phase 1 and Phase 2 direction to proceed, contingent on:

1. Quantified business case (adoption rate, retention impact, revenue influence) submitted within 1 week.
2. OT vs. CRDT decision with library evaluation completed before Phase 2 begins.
3. Security and permissions model scoped and signed off before any code ships.
4. Full resource plan (design, QA, infra) presented before kickoff.

### Next Steps

| Action | Owner | Due |
|---|---|---|
| Quantify business case with retention/revenue metrics | PM + Data | 1 week |
| Evaluate CRDT/OT libraries (Yjs, Automerge, ShareDB) | Tech Lead | 1 week |
| Draft security and permissions model | Backend Lead + Security | 1 week |
| Finalize full resource plan (design, QA, infra) | Engineering Manager | 1 week |
| Resolve all open questions in spec | PM | Before Phase 2 kickoff |
| Phase 1 kickoff (cursor sharing) | Engineering | Week 2 |
| Phase 1 go/no-go review | Leadership | Week 4 |

---

## (^◡^) User Researcher Review

### Executive Summary

1. The spec is technically oriented but lacks grounding in observed user behavior — there is no evidence that the proposed features map to how teams actually collaborate in practice.
2. The user stories are written from a system perspective rather than a jobs-to-be-done perspective, which risks shipping features that feel correct on paper but create friction in real workflows.
3. Critical collaboration contexts — async-to-sync transitions, mobile editing intent, and trust/permission dynamics — are entirely absent.

### Key Pain Points Addressed

**The spec gets right:**
- Overwrite anxiety is real and well-documented. Cursor visibility addresses it directly.
- Change attribution maps to a genuine accountability need, especially in professional environments.
- Instant sync addresses the frustration of refresh-to-see-changes workflows.

**What the spec misses:**
- **The "I thought you were done" problem** — users frequently misread a collaborator's silence as completion. No mechanism for signaling intent.
- **Notification overload** — research on Google Docs and Figma consistently shows users minimize presence indicators when they become noisy. The spec treats visibility as inherently good; it is not always.
- **Post-collaboration reconciliation** — after a real-time session, users need to review what changed and why. No post-session UX is specified.

### User Patterns & Behaviors

**They do not edit simultaneously as often as assumed.** Studies of Google Docs usage show the majority of "collaborative" sessions are actually sequential — one person edits, others read or comment. True simultaneous editing is a minority behavior. The spec is built entirely around the simultaneous case.

**They switch between async and sync modes fluidly.** Users start a document alone, share it, receive async comments, then jump on a call and edit together. There is no UX for this transition moment.

**Mobile behavior is fundamentally different from desktop.** Mobile document editor users overwhelmingly read and comment rather than compose. Treating mobile as a port of the desktop (Phase 4) likely misses the actual mobile use case.

**What users say vs. what they do:**
- Say: they want to see all changes in real time. Do: turn off notifications and avoid documents with many active editors.
- Say: they want to know who changed what. Do: rarely consult version history unless something breaks.

### Personas & Segments Not Considered

| Persona | Gap |
|---|---|
| The Mobile Reviewer | Reads/comments on mobile, does not want accidental edits. No view-only or comment-only mobile mode. |
| The Occasional Collaborator | Joins a doc monthly. Will be disoriented by live cursors. No onboarding or progressive disclosure planned. |
| The Document Owner / Gatekeeper | May not want others to edit freely. Spec has no permission gradations. |
| The External Stakeholder | Trust model, data visibility, and session expiry unaddressed. |
| The Low-Bandwidth User | Mentioned in Open Questions but not designed for. Not a rare edge case. |
| The Large Team User (8–10 editors) | High-density collaboration UX is likely chaotic and unspecified. |

### Jobs-to-be-Done (Reframed)

Current user stories describe features, not jobs. The actual jobs users are hiring this feature for:

1. **"Help me not undo someone else's work without realizing it."** — the only job the spec meaningfully addresses.
2. **"Help me know whether it's safe to make a big structural change right now."** — requires understanding collaborator intent, not just cursor position.
3. **"Help me move faster during a focused co-editing session."** — the emotional quality of the experience (fluid vs. janky) is unaddressed.
4. **"Help me understand what changed since I last looked at this document."** — a high-frequency async job, entirely absent from the spec.
5. **"Help me feel confident the final document is correct and mine to own."** — approval flows, comment resolution, and lock/finalize states are missing.
6. **"Help me collaborate without being interrupted when I need to focus."** — the spec assumes users always want to be aware of collaborators.

### Product Implications

- **Presence is not binary.** The open question "do we need presence?" frames it as on/off. A richer model is needed: active editing, idle, viewing, commenting.
- **No comment or suggestion layer.** Many users will want to suggest or annotate rather than directly edit.
- **No conflict UX — only conflict resolution.** The spec handles conflicts technically but has no UX for what users see when a conflict occurs.
- **No session concept.** Who is "in" a session? What happens when it ends? These transitions cause the most user confusion.
- **Success metrics are entirely technical.** Add user outcome metrics: task completion rate in collaborative sessions, time-to-first-collaboration, user-reported confidence in document integrity post-session.
- **Mobile in Phase 4 is wrong sequencing.** Mobile decisions will be shaped by desktop defaults, producing a poor mobile experience that is expensive to fix retroactively.

### Research Gaps (Before Building)

1. How do our specific users currently coordinate when editing shared documents?
2. What triggers a user to open a document in collaborative vs. solo mode?
3. How often do our users actually edit simultaneously vs. sequentially? (Log analysis)
4. What is the mobile use case in our specific product?
5. What does "conflict" mean to our users? (May not match the technical definition)
6. What are the trust and permission expectations between document owners and collaborators?
7. What do users do immediately after a collaborative session ends?

### Recommended Next Steps

**Before spec finalization:**
- Conduct 6–8 contextual inquiry sessions with current power users, focused on before/during/after shared editing.
- Analyze product telemetry: what percentage of shared documents have more than one editor active within the same hour?
- Run a UX teardown of Google Docs, Notion, and Figma focused on presence fatigue, async-to-sync transitions, and mobile.

**Before Phase 1 ships:**
- Prototype and test the presence model with 5–8 users before committing to cursor-color approach.
- Define the mobile use case with at least 3 mobile-primary user interviews. Do not default to "same as desktop."

**Post-launch:**
- Add a lightweight post-session feedback mechanism at launch.
- Plan a 30-day post-launch interview sprint (4–6 interviews) to identify gaps before Phase 2 investment is locked in.

---

## Consolidated Action Items

| Priority | Action | Source |
|---|---|---|
| 🔴 Blocking | Decide OT vs. CRDT (recommend Yjs) | Engineer + Executive |
| 🔴 Blocking | Define document model (plain text / rich text / blocks) | Engineer |
| 🔴 Blocking | Scope auth, permissions, and security model | Engineer + Executive |
| 🔴 Blocking | Collapse Phases 2 and 3 into one phase | Engineer |
| 🟡 High | Add quantified business case (retention, revenue, adoption) | Executive |
| 🟡 High | Conduct 6–8 contextual user research sessions | User Researcher |
| 🟡 High | Revise timeline to 18–24 weeks | Engineer + Executive |
| 🟡 High | Add full resource plan (design, QA, infra, DevOps) | Executive |
| 🟡 High | Rewrite user stories using Jobs-to-be-Done framing | User Researcher |
| 🟢 Medium | Define presence model (active / idle / viewing / commenting) | User Researcher |
| 🟢 Medium | Add post-session UX and session lifecycle concept | User Researcher |
| 🟢 Medium | Reframe success metrics to include user outcomes | User Researcher + Executive |
| 🟢 Medium | Define mobile use case separately from desktop | All three |
| 🟢 Medium | Analyze telemetry for actual simultaneous editing frequency | User Researcher |

---
*Reviewed by (@_@) Engineer · (ಠ_ಠ) Executive · (^◡^) User Researcher*
