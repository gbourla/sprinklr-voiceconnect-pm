# Pre-Onboarding Strategic Briefing
**Source:** Sprinklr VoiceConnect Product Strategy & Executive Alignment Synthesis
**Compiled:** June 2026 | **Prepared for:** Gadi Bourla, Senior PM VoiceConnect

This document captures executive-level agreements and strategic commitments established during the April–May 2026 interview loop. Treat these as standing commitments that Shrenik and Karthik will hold you to.

---

## 1. Macro Strategic Vision: Voice as an Agentic AI Control Point

**The reframe (agreed with Karthik Suri and Shwetank Singh):**
VoiceConnect must evolve from a "telecom line item" into a core differentiator for enterprise-grade Agentic AI engagement.

**Why voice is the control node:**
Voice is the only enterprise engagement channel where deep, unedited customer intent arrives synchronously with immediate tone, urgency, and emotional context. The orchestration layer is therefore a platform-wide CX control point, not a connectivity utility.

**Commercial re-packaging direction:**
- Abandon traditional per-minute telecom pricing
- Move to a hybrid framework: baseline infrastructure commitment + premium, legible CX feature tiers
- Lead GTM at the business stakeholder level, not the telecom buyer level

---

## 2. Product Innovation: Autonomous Telemetry Architecture

**Autonomous QoE Management (your proposed design, validated in interviews):**
An embedded agentic AI layer running continuous performance telemetry across the geo-redundant carrier layer. Dynamically evaluates call-path health and programmatically reroutes traffic *before* human-observable or operational degradation occurs. This is the shift from reactive firefighting to predictive, self-healing networks.

**Self-Service Observability:**
Expose internal routing telemetry logs to enterprises via a clean self-service dashboard. Technical buyers gain real-time transparency into carrier failovers. Converts operational friction into deep technical trust.

**Your committed engineering standard:**
Wideband AMR codec transformation at T-Mobile kept MOS metrics stable over complex, multi-vendor media paths. You committed to applying that same rigorous telemetry discipline to VoiceConnect.

---

## 3. Technical Architecture & Telecom Realities

### Telephony Stack

| Layer | Technology | Notes |
|-------|-----------|-------|
| Core engine | **FreeSWITCH** (open-source) | Event Socket Layer (ESL) programmability; no per-minute vendor licensing; horizontal container scaling must be precisely calibrated for thread management per call leg |
| CPaaS layer | **Twilio** (current, foundational) | Strategic diversification target: Bandwidth and Telnyx as secondary candidates for platform economics + CCaaS API alignment |

### Three-Tier Connectivity Framework

| Tier | Technical Configuration | Provisioning Authority | Target Segment |
|------|------------------------|----------------------|----------------|
| **Tier 1: Pure BYOC** | Enterprise hooks existing carrier networks + custom SBCs | End Customer | Large global enterprises (JPMC, Honda, Deutsche Telekom) |
| **Tier 2: Sprinklr-Certified** | Pre-integrated managed partner carriers via API | Sprinklr + Carrier Partner | Mid-market enterprise base |
| **Tier 3: Native Carrier** | Sprinklr acts as direct licensed telecom operator | Sprinklr Infrastructure | SMB & emerging greenfield markets |

**BYOC rationale:** Local carrier licensing across 100+ nations is commercially unfeasible. BYOC is a primary tier, not an edge case.

---

## 4. Operational Dual-Mode Playbook for PM Execution

Maintain vigilance across two parallel domains simultaneously:

**Strategic Architecture (build toward):**
- Voice positioned as high-fidelity CX entry point
- Dynamic, AI-driven QoE carrier path calibration
- Scalable multi-tier BYOC/Partner global infrastructure models

**Operational Friction (watch and unblock):**
- Enterprise SBC onboarding pipeline choke points
- Localized sovereign data compliance constraints
- Real-time live-load partner SLA variability
- Silent WebRTC media path degradation edge cases

---

## 5. Direct Management Alignment

### Shrenik Kumar Jain — Direct Manager

- Strongly agreed with BYOC as the platform's primary focus
- Validated that Gadi's multi-layer carrier background (T-Mobile, Spectrum Enterprise, Lightpath) bridges the exact operational gap between telecom topology and modern cloud application logic

### Sandeep Jain — Executive Stakeholder
- Shared engineering background transitioning from legacy premise vendors to cloud operator frameworks
- Agreed: DT (40K agents) proves international scale; US wholesale carrier landscape is the high-priority greenfield opportunity

### Karthik Suri — Chief Product & Corporate Strategy Officer
- Drove the "telecom line item to Agentic AI control point" reframe
- Interview deck was prepared for him; this is the exec-level bar your roadmap narrative must meet

---

## 6. Day 1 Logistics

- Remote workstation is being shipped directly to Goldens Bridge
- **Do not open or configure the unit** — IT and Splash teams will configure it live during Day 1 onboarding session
- Keep it in the box until the Day 1 session

---

## Open Questions to Resolve Before Day 1

- [ ] Confirm Sandeep Jain's title and reporting relationship
- [ ] Confirm whether Twilio is current primary CPaaS or already being phased out in favor of Bandwidth/Telnyx
- [ ] Understand FreeSWITCH container scaling constraints before architecture sessions with Shwetank
