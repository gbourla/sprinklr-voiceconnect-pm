# VoiceConnect Buyer and User Personas

## Overview

VoiceConnect has two distinct persona layers: **buyers** (enterprise decision-makers
who approve the CCaaS platform purchase and BYOC architecture) and **users**
(the people who operate the platform daily). PM decisions must serve both layers.

---

## Buyer Persona 1: The Enterprise IT / Telecom Architect

**Profile:**
- Title: Director/VP of Network Engineering, Telecom Architect, or UC/CC Infrastructure Lead
- Company: Global enterprise, 2,000–50,000 employees
- Industry: Financial services, retail, telco, manufacturing, public sector

**Goals:**
- Preserve existing carrier contracts (legal, compliance, or cost reasons)
- Reduce SBC management complexity while keeping carrier control
- Achieve E911, CALEA, STIR/SHAKEN compliance without replacing the PSTN stack
- Get SLA-backed QoE data to hold carriers accountable

**Pain points:**
- CCaaS vendors want to replace their carrier relationships — non-starter for regulated industries
- No visibility into which leg of a call degraded quality (carrier, network, endpoint)
- BYOC onboarding takes weeks of back-and-forth; no self-serve validation
- Carrier certifications are opaque — hard to know what "supported" actually means

**Jobs to be done:**
- When evaluating CCaaS: confirm we can keep our carrier without compromising feature parity
- When a call quality complaint surfaces: isolate the degraded leg in under 5 minutes
- When onboarding a new carrier: complete SBC certification in days, not weeks
- When audited: produce CALEA/E911 compliance evidence without manual effort

**What they need from VoiceConnect:**
- Tier 1 Pure BYOC with documented SBC certification process
- Per-leg RTCP-XR telemetry dashboard with carrier scorecard exports
- STIR/SHAKEN attestation reports
- Self-serve BYOC onboarding validation tool
- Clear carrier certification matrix (what's certified, what's not, what timeline)

**Quote:** *"I don't need you to be my carrier. I need you to work seamlessly with
mine and tell me when they're the problem."*

---

## Buyer Persona 2: The CCaaS Platform Owner (VP/Director CX Technology)

**Profile:**
- Title: VP Customer Experience Technology, Director of Contact Center Operations,
  or Head of Digital CX
- Company: Enterprise, 500–10,000 agents
- Industry: Retail, financial services, insurance, healthcare, telco

**Goals:**
- Consolidate CX channels into one platform (reduce tool sprawl)
- Enable AI-driven tier-1 resolution (reduce agent handle time and headcount cost)
- Get unified customer journey data across voice, chat, social, and digital
- Reduce IT dependency for contact center changes (IVR flows, routing rules)

**Pain points:**
- Voice and digital channels in separate platforms — no unified customer record
- IVR changes require IT tickets and weeks of lead time
- AI features are bolt-ons with no access to real-time audio
- No way to prove ROI of AI investment without unified data

**Jobs to be done:**
- When a customer escalates: see their full journey across all channels in one view
- When launching a new IVR flow: configure and test without IT involvement
- When measuring AI ROI: show containment rate, handle time delta, and CSAT change
- When building business case for next year: produce channel-level cost-per-interaction

**What they need from VoiceConnect:**
- Programmable Voice API for self-service IVR configuration
- Unified customer profile that merges voice call data with digital interactions
- Real-time AI agent assist with streaming ASR
- IVR containment rate metric by intent
- Cost-per-interaction dashboard by channel

**Quote:** *"I want to tell my board that AI handled 40% of tier-1 calls this quarter
and show them the data. I can't do that when voice and digital are in separate systems."*

---

## User Persona 1: The Contact Center Agent

**Profile:**
- Title: Customer Service Agent, Support Specialist, Inside Sales Rep
- Scale: Individual contributor; typical deployment 500–5,000 agents

**Goals:**
- Handle calls efficiently with full customer context before picking up
- Get real-time AI suggestions during the call without breaking conversation flow
- Complete after-call work (ACW) in under 60 seconds

**Pain points:**
- Switching between CCaaS, CRM, and knowledge base during calls
- AI suggestions appear too late (after the customer already moved on)
- Call quality issues with no visibility into cause
- Manual note-taking during and after every call

**What they need from VoiceConnect:**
- Pre-call customer context (prior interactions across all channels) surfaced automatically
- Real-time agent assist suggestions within 300ms of intent detection
- Auto-generated call summary and disposition (reduce ACW)
- Clear audio quality indicator with one-click issue reporting

---

## User Persona 2: The Contact Center Supervisor

**Profile:**
- Title: Contact Center Supervisor, Team Lead, Quality Analyst
- Manages: 10–30 agents; monitors live queue and reviews recordings

**Goals:**
- Monitor live calls for quality issues without listening to every call
- Identify coaching opportunities from AI-scored interactions
- Manage queue health in real time (wait times, abandonment, agent utilization)

**Pain points:**
- Quality monitoring is manual — sample 2-3% of calls
- No early warning when a call is going badly
- Queue dashboards and QM tools are in separate systems
- Carrier quality issues take days to diagnose and escalate

**What they need from VoiceConnect:**
- Live MOS monitoring per active call with alert thresholds
- AI interaction scoring across 100% of calls (not sampled)
- Carrier QoE scorecard to escalate degradation in real time
- Unified queue + QM dashboard

---

## Persona Influence on Roadmap

| Initiative | Primary Persona | Business Justification |
|------------|----------------|----------------------|
| Per-leg RTCP-XR dashboard | IT/Telecom Architect | Removes #1 BYOC support objection |
| Self-serve BYOC onboarding | IT/Telecom Architect | Reduces onboarding from weeks to days; sales cycle accelerant |
| Streaming ASR + NLU intent | CCaaS Platform Owner + Agent | Enables IVR containment metric; unlocks AI ROI story |
| Unified customer profile (voice + digital) | CCaaS Platform Owner | Core differentiator vs Genesys/NICE; ties to 30-channel moat |
| Auto-ACW (call summary + disposition) | Agent | Handle time reduction; measurable ROI for cost-conscious buyers |
| Carrier scorecard export | IT/Telecom Architect + Supervisor | SLA enforcement; carrier accountability proof point |
