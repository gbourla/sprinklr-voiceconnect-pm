# VoiceConnect — Product Overview

## What Is VoiceConnect?

VoiceConnect is the PSTN and voice infrastructure layer within Sprinklr Service
(the CCaaS suite). It is the ingress and egress point for every phone call that
enters or exits the Sprinklr platform — inbound customer calls, outbound agent
calls, IVR flows, and AI-handled interactions.

**Core value proposition:**
"VoiceConnect is the only CCaaS voice layer that feeds every call into a unified 30-channel AI CX data model — with built-in AI QoE Automation monitoring MOS in real time, auto-failover before quality degrades, and transparent carrier performance for buyers. BYOC keeps enterprise carriers in place. Wholesale Voice opens a managed PSTN path for mid-market. One platform, two paths, governed precisely and calibrated deliberately."

**5 differentiation pillars (from CTO interview):**
1. **AI QoE Automation:** Real-time MOS monitoring; auto-failover below 3.8; buyer-facing scorecards. QoE as trust and retention product.
2. **Governed AI:** Escalation owners, audit trails, SLA dispute resolution, TCPA/FCC/GDPR attestation. Governance as deliberate product feature, not afterthought.
3. **Hybrid GTM:** BYOC for enterprise + Wholesale Voice for mid-market. One platform, two paths, zero lock-in anxiety.
4. **Platform Moat:** Voice + 30-channel CX in one NLU model. Architectural advantage competitors cannot replicate quickly.
5. **Global Carrier Unlock:** DT T-Mobile, Telefonica, BT Global, Singtel — carrier success drives Sprinklr CX platform stickiness.

---

## The 7-API CPaaS Stack

VoiceConnect is architected as a layered orchestration platform. Always reason
from this stack when discussing architecture, roadmap, or GTM.

| # | API | OSI Layer | GTM Value Hook |
|---|-----|-----------|----------------|
| 1 | SIP Trunking | L2-L3 | Carrier onboarding automation; BYOC entry point |
| 2 | Programmable Voice | L2-L3 | Dynamic IVR; agent assist; CPaaS monetization |
| 3 | WebRTC / Media | L3-L6 | Hardware elimination; AI audio feed |
| 4 | ASR / Speech-to-Text | L5 | AI QM; compliance transcription; CDR enrichment |
| 5 | NLU / Intent | L5 | Unified CX data model; IVR containment; agentic AI |
| 6 | MOS / RTCP-XR Telemetry | L4 | Per-leg QoE attribution; SLA enforcement; carrier scorecards |
| 7 | DID / Number Management | L2 | Unified number inventory; STIR/SHAKEN compliance |

---

## Three-Tier BYOC Connectivity Model

| Tier | Name | Who Owns Carrier | Who Owns SBC | APIs Active | Target Segment |
|------|------|-----------------|--------------|-------------|----------------|
| 1 | Pure BYOC | Customer | Customer | 1, 6, 7 | Large regulated enterprise (DT, Honda, JPMC) |
| 2 | Managed BYOC | Sprinklr-certified partner | Sprinklr/partner | All 7 | Mid-market enterprise |
| 3 | Sprinklr Native (future) | Sprinklr (carrier license) | Sprinklr | All 7 | SMB + greenfield |

---

## Carrier Ecosystem

### Primary (Tier 2 Managed BYOC)
- **Bandwidth** — 42 countries, Maestro REST API, primary US/international carrier
- **Telnyx** — 60+ countries, Mission Control API, CPaaS-native

### Regulated US Enterprise
- **Verizon** — ILEC, Forrester SIP leader, US enterprise anchor
- **AT&T** — US-dominant, CALEA/E911 compliance

### International Strategic
- **DT T-Wholesale** — STRATEGIC: 41K-agent CCaaS customer + carrier partner candidate;
  Cloud SIP-T; EU + Americas coverage
- **Telefonica TGS** — LATAM #1; 170 countries; EYE Portal; 11K-agent customer
- **BT Global** — 45 EU POPs; Global Fabric 2025; UK/EU regulated enterprise

### Global Coverage
- **Syniverse** — 170 countries, 830 MNOs, APAC/LATAM long-tail

### Watch / Avoid
- **Lumen** — financial distress risk; avoid new commitments

---

## Technical Architecture (Key Concepts)

**Core telephony engine:** FreeSWITCH (open-source); Event Socket Layer (ESL) programmability; no per-minute vendor licensing; horizontal container scaling must be precisely calibrated for thread management per call leg.

**CPaaS layer:** Twilio is the current foundational wholesale engine. Strategic diversification targets: Bandwidth and Telnyx (for platform economics + native CCaaS API alignment).

**SBC layer:** Ribbon, AudioCodes, Oracle SBC; B2BUA architecture; TLS 1.2 + SRTP;
LCR (least-cost routing) engine; SIP normalization; OPTIONS keepalives; BYOC
onboarding validation

**Media path models:**
- Anchored RTP: media passes through Sprinklr infrastructure (recording, AI access)
- WebRTC: browser/softphone-native; eliminates desk phone hardware; prerequisite
  for agentic AI audio (real-time, 300-500ms NLU budget)

**QoE measurement:**
- RTCP-XR telemetry: per-leg MOS scoring (customer leg, carrier leg, agent leg)
- MOS target: ≥4.0; auto-failover threshold: <3.8
- Jitter / latency / packet loss attribution — the #1 BYOC support issue
- Carrier scorecards built from telemetry data
- AI QoE Automation: real-time alerting + auto-failover + buyer-facing scorecards

**AI/application layer:**
- ASR: streaming + batch transcription (real-time during call + post-call)
- NLU: intent classification within 300-500ms for real-time IVR containment
- Speaker diarization, PII redaction (GDPR/HIPAA)
- Agentic AI: autonomous voice agents handling tier-1 interactions

---

## Key Regulatory Requirements

| Regulation | Scope | Impact on VoiceConnect |
|------------|-------|----------------------|
| STIR/SHAKEN | US | Caller ID attestation on all outbound; carrier cert required |
| CALEA | US | Lawful intercept capability for US enterprise/gov customers |
| E911 | US | Dispatchable location on every call; carrier-level compliance |
| GDPR / NIS2 | EU | Data residency; PII redaction in transcripts; DPA with carriers |
| Local licensing | Global | In-country carrier license required for some markets |

---

## Current Product Status (as of Q2 2026)

**Shipped:**
- Tier 1 Pure BYOC (SIP trunk onboarding, DID management, basic MOS monitoring)
- Bandwidth and Telnyx integrations (Tier 2 Managed BYOC)
- WebRTC softphone (Sprinklr agent desktop)
- Basic ASR (post-call transcription)
- STIR/SHAKEN on US outbound

**In progress / roadmap:**
- Per-leg RTCP-XR telemetry dashboard (carrier scorecards)
- Streaming ASR (real-time, sub-300ms)
- NLU intent layer for IVR containment automation
- DT T-Wholesale SIP-T integration (carrier partnership)
- Tier 3 Native Carrier (planning stage)
- Agentic AI voice (autonomous tier-1 handling)

---

## North Star Metric

**Carrier-certified call completion rate at target MOS** — the % of calls completed
via VoiceConnect that achieve MOS 4.0+ with zero routing failures.

Secondary metrics: BYOC onboarding time (days to live), IVR containment rate,
per-leg QoE attribution coverage (% of calls with full RTCP-XR data).
