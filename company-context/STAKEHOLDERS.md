1# VoiceConnect Stakeholder Map

## Gadi's Direct Reporting Line

| Person | Title | Location | Relationship |
|--------|-------|----------|--------------|
| **Karthik Suri** | Chief Product & Corporate Strategy Officer | US | Drove "telecom line item to Agentic AI control point" reframe; interview deck was prepared for him |
| **Sandeep Jain** | Executive (title TBC) | US | Engineering background; aligned on US wholesale as primary greenfield opportunity |
| **Shrenik Kumar Jain** | VP CCaaS Product | US | Gadi's direct manager; validated BYOC focus and carrier background fit |
| **Gadi Bourla** | Senior PM, Voice Connect (P5) | US | — |

---

## Engineering Partner

| Person | Title | Location | Notes |
|--------|-------|----------|-------|
| **Shwetank S.** | SVP Engineering, Voice Connect | Dubai | Platform founder; deepest technical context on VoiceConnect architecture; expects PM engagement at architecture level |

**How to work with Shwetank:**
- Come with architecture opinions, not just feature requests
- Reference specific protocols (SIP RFC 3261, RTCP-XR, STIR/SHAKEN) — he will probe
- Frame roadmap asks in terms of latency budgets, media path tradeoffs, and carrier SLA impact
- Dubai timezone: overlap window is early AM US Eastern / late AM US Pacific

---

## Internal Stakeholders

| Stakeholder | Team | What They Need from VoiceConnect PM |
|-------------|------|-------------------------------------|
| CCaaS Product team | Product | Roadmap alignment; feature sequencing for Sprinklr Service suite |
| AI/ML team | Engineering | Real-time audio access (WebRTC media path); ASR/NLU latency budgets |
| Security/Compliance | Legal/Infosec | CALEA, E911, STIR/SHAKEN, GDPR/NIS2 sign-off |
| Customer Success | GTM | BYOC onboarding SLAs; carrier certification status; QoE SLA commitments |
| Sales Engineering | GTM | BYOC architecture diagrams; carrier country coverage; competitive positioning |
| Finance/Legal | Corp | Carrier contract terms; CPaaS margin model; data residency commitments |

---

## External Stakeholders: Carrier Partners

**US / North America**

| Carrier | Model | Priority | Key Interaction |
|---------|-------|----------|-----------------|
| Bandwidth | CPaaS | High | Programmable voice, STIR/SHAKEN; 42-country coverage |
| Telnyx | CPaaS | High | Mission Control API; 60+ country expansion |
| AT&T | BYOC | Important | IP Flex, enterprise SIP trunks, SBC-certified |
| Verizon | BYOC | Important | Enterprise SIP, ILEC compliance; CALEA/E911 |
| Lumen / T-Mobile Wholesale | Wholesale | Watch | Managed PSTN for mid-market; Lumen has financial distress risk — monitor before deepening |

**LATAM**

| Carrier | Model | Priority | Key Interaction |
|---------|-------|----------|-----------------|
| Telefonica TGS | BYOC | Strategic | LATAM #1; EYE Portal; 11K-agent Sprinklr customer |
| Claro / América Móvil | CPaaS | Important | Twilio voice APIs, local number inventory |
| Embratel | BYOC | Important | Brazil regional SIP, multi-country DID |
| DT T-Wholesale / Telmex | Wholesale | Strategic | Global backbone, LATAM breakout |

**Europe / MEA**

| Carrier | Model | Priority | Key Interaction |
|---------|-------|----------|-----------------|
| BT Global | BYOC | Strategic | Global Fabric 2025; 45 EU POPs; UK/EU regulated |
| Orange Business | CPaaS | Important | EU-regulated SIP, GDPR compliant |
| Deutsche Telekom | Wholesale | Strategic | Dual relationship: 40K-agent customer + carrier; Cloud SIP-T |
| Colt | Wholesale | Important | Pan-EU managed voice, BT fallback |

**APAC**

| Carrier | Model | Priority | Key Interaction |
|---------|-------|----------|-----------------|
| Singtel | BYOC | Important | SEA SIP trunks, low-latency PoPs |
| SoftBank | BYOC | Important | Japan SIP trunks |
| NTT / Docomo | CPaaS | Important | Vonage JP/APAC voice APIs, local PSTN |
| Vonage (via NTT) | CPaaS | Important | JP/APAC voice APIs |
| PCCW Global | Wholesale | Important | Pan-APAC backbone, HK hub |
| Telstra | Wholesale | Important | APAC backbone |

---

## Key Customers (Reference Accounts)

| Customer | Scale | Relevance |
|----------|-------|-----------|
| **Deutsche Telekom** | 40K+ agents | Largest CCaaS deployment; also strategic carrier partner candidate |
| **Telefonica** | 11K agents | LATAM anchor; validates Tier 2 Managed BYOC at scale |
| Honda | Enterprise | Tier 1 Pure BYOC proof point for regulated manufacturing |
| JPMC | Enterprise | Financial services BYOC; CALEA/compliance bar |

---

## Stakeholder Communication Guide

### Shrenik Jain (VP CCaaS Product)
**Priorities:** GTM strategy, pricing model, roadmap sequencing, BYOC accountability model
**Communication style:** Executive-ready, outcome-first, metrics-anchored
**Meeting cadence:** Weekly 1:1 (expect)
**What lands:** Business impact first, then architecture rationale. Revenue and
customer count over technical detail.

### Shwetank S. (SVP Engineering, Voice Connect)
**Priorities:** Architecture soundness, latency optimization, SBC certification,
media path design, carrier API reliability
**Communication style:** Technical depth expected; will probe on protocol specifics
**Meeting cadence:** Async preferred (Dubai timezone); sync for architecture reviews
**What lands:** Specific protocol references, tradeoff analysis, latency numbers.
Never ask "can we do X" without a proposed architecture.

### Customer Success / Sales Engineering
**Priorities:** Short BYOC onboarding time; carrier certification clarity; QoE SLAs
they can commit to in customer contracts
**What lands:** Clear carrier certification matrix; onboarding timeline by tier;
MOS guarantees per carrier.

---

## First-30-Days Meeting Priorities

1. Shrenik Jain — goals alignment, roadmap context, success definition for first 90 days
2. Shwetank S. — architecture deep dive, current build state, technical debt map
3. Bandwidth API team — integration status, roadmap dependencies
4. Telnyx Mission Control team — same as above
5. Customer Success lead — top BYOC support issues, customer escalations
6. Sales Engineering lead — most common objections in BYOC deals
7. DT T-Wholesale partnership contact — dual-relationship status and timeline
