# Exercise 03 — Handoff Map with Adjacent Roles — Reference Solution

> Module: `mod-101-role-and-the-org-wide-enablement-operating-model`
> Exercise type: design / worked example
> Exercise brief: [`lessons/mod-101-role-and-the-org-wide-enablement-operating-model/exercises/exercise-03-handoff-map-with-adjacent-roles.md`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/blob/main/lessons/mod-101-role-and-the-org-wide-enablement-operating-model/exercises/exercise-03-handoff-map-with-adjacent-roles.md) (in the learning repo)

## 1. Solution overview

The deliverable is a **handoff map** that names, for each adjacent role the AI Enablement Lead must work with, (1) what the Lead hands to them, (2) what they hand back, (3) the decision clock between hand and receipt, (4) the artifact format of each handoff, and (5) the failure signal that says the handoff has broken.

The map is **not** a RACI, an org chart, or a service catalog (that is the exercise-01 scope contract, the mod-111 exercise-01 service catalog). The map is the operating detail *behind* the one-page scope contract's DACI matrix: for every row in that matrix where CoE is C (Contributor) or where another role is D on something CoE depends on, the handoff map specifies the mechanics.

The map answers the operational question: "when I send the CISO a request to review a tool's security posture, what do I send, what do they send back, by when, in what format, and how do I know if the handoff is failing?"

Posture checks this solution encodes:

- **Every handoff is bidirectional.** A handoff has a give and a get. One-directional handoffs rot into one-sided favours ("could you review this?" with no reciprocal obligation).
- **Every handoff has a clock.** Without a clock, the handoff drifts. SLAs are negotiated once and named in the map; exceptions are explicit.
- **Every handoff has an artifact format.** "Send us a doc" is not a format. "Send us the Vendor Vetting Request template completed with Sections 1-4 populated" is a format. Formats let the receiving role batch and plan; they also let the sending role check its own work before handoff.
- **Every handoff has a failure signal.** A handoff that silently stops working is worse than one that visibly stops working. Each handoff names what "it broke" looks like and the escalation path when it does.
- **Role-name addressing throughout.** Handoffs name roles, not people. The map survives re-orgs.
- **Framework-anchored where applicable.** Security handoffs reference OWASP ML Top 10 and MITRE ATLAS as the shared vocabulary. Governance handoffs reference NIST AI RMF. Literacy handoffs reference EU AI Act Article 4 and any sector floor.
- **The Lead's internal handoffs matter too.** Not every handoff is to another function. Handoffs within the CoE (hub-to-spoke in the exercise-02 model) are named with the same discipline because they are the handoffs that fail first under load.

## 2. Implementation — worked answer (`handoff-map.md`)

### 2.1 Scope and audience

The map is a 3-5 page markdown artifact, authored by the AI Enablement Lead, co-reviewed with each named adjacent-role owner, and published on the CoE landing page alongside the scope contract (exercise-01). It is the reference each adjacent-role owner points their team to when a CoE request arrives.

Audience, in order of importance:

1. Adjacent-role owners (CISO, CDO, CIO/CTO, CPO, GC, CRO, Procurement, L&D, Comms, Internal Audit, Applied AI Engineering) and the staff who execute the handoff on their behalf.
2. The CoE's own team — hub staff and spokes.
3. New hires in any adjacent function during onboarding (the map is a first-week read).
4. Auditors asking "who reviews what, in what cadence, with what evidence?"

### 2.2 The nine adjacent roles

The handoff map covers nine adjacent roles. The specific set may vary by organisation; the memo marks those that are universal and those that are sector-dependent.

| # | Adjacent role | Universality |
|---|---|---|
| 1 | CISO / Security | Universal |
| 2 | CDO / Head of Data | Universal where a data function exists; otherwise rolled into CIO/CTO |
| 3 | CIO / CTO / Head of Engineering | Universal |
| 4 | General Counsel / Legal | Universal |
| 5 | Chief People Officer / HR / L&D | Universal |
| 6 | Chief Risk Officer / Compliance | Universal in regulated sectors; conditional otherwise |
| 7 | Head of Procurement | Universal |
| 8 | Internal Audit | Universal in organisations with an internal audit function |
| 9 | Internal Communications | Universal |

Each adjacent role gets a dedicated section. The sections follow the same shape.

### 2.3 Handoff section template

```markdown
### <adjacent role>

**What we hand to them:**
- H1. <artifact> — format: <template or ref>; cadence: <frequency or event-driven>
- H2. <artifact> — format: ...
- ...

**What they hand back:**
- R1. <artifact> — format: ...; cadence: ...
- R2. ...
- ...

**Decision clocks (SLA):**
- H1 → R1: <time>; exception: <when SLA does not apply>
- H2 → R2: <time>; exception: ...

**Failure signals:**
- F1. <observable> → <escalation>
- F2. ...

**Shared framework vocabulary:**
- <frameworks the two roles both reference>
```

### 2.4 Worked map — the nine adjacent roles

#### 2.4.1 CISO / Security

**What we hand to them:**
- H1. Vendor Vetting Request (mod-111 exercise-02 template) — Sections 1-4 populated with vendor identity, use-case, data classification, OWASP ML Top 10 and MITRE ATLAS threat notes. Event-driven on each tool-intake request.
- H2. Policy co-authoring drafts touching access control, authentication, or data boundary — markdown redline with clause-level change rationale. Quarterly or as drafted.
- H3. Incident-adjacent enablement signals (anomalous adoption patterns, unexpected tool usage, policy violations surfaced by champions) — monthly rollup; event-driven on anomaly.

**What they hand back:**
- R1. Security Assurance Verdict — pass / pass-with-conditions / fail; named control gaps if any; sign-off or non-sign-off. Within 10 business days of H1 for pass or pass-with-conditions; longer for fail.
- R2. Legal / Security redline of H2 — clause-level.
- R3. Incident-command updates during active incident; post-mortem with enablement-side corrective actions (feeds mod-109 Family-C rollback playbook) after incident closure.

**Decision clocks (SLA):**
- H1 → R1: 10 business days; exception: active high-severity incident or a vendor requiring sector-regulatory sign-off (then 20 days).
- H2 → R2: 10 business days per round; up to 3 rounds per quarter.
- H3 → R3: incident command owns the clock; enablement is on-call during active incident.

**Failure signals:**
- F1. Vendor vetting verdicts routinely late (> 2 occurrences in a quarter) → raise to the governance council; evaluate whether Security is under-staffed on this pipeline or the vendor-vetting rubric needs to shed low-value vetting work.
- F2. Policy redlines returned with legal-only comments and no security commentary → the handoff has been batched to Legal; re-assert the security review path.
- F3. Incident post-mortems with no enablement-side corrective actions in named-incident patterns → the mod-109 rollback playbook is not being wired in; schedule a joint retro with Security.

**Shared framework vocabulary:** OWASP ML Top 10, MITRE ATLAS, NIST AI RMF (map and manage functions), ISO/IEC 27001 where applicable, sector-specific security floors.

#### 2.4.2 CDO / Head of Data

**What we hand to them:**
- H1. Data-use review requests for tools that touch customer or employee data — data classification, retention expectations, cross-border movement, vendor sub-processing. Event-driven per tool intake.
- H2. Literacy-curriculum modules on data handling (role-tier modules that intersect data stewardship) — markdown draft with learning objectives and assessment items. Quarterly as drafted.
- H3. Scorecard feeder data requests — the measurement items the CoE needs from the data platform to populate the mod-106 scorecard (adoption telemetry, sustained-usage proxies). Annual plan + monthly delta.

**What they hand back:**
- R1. Data-use verdict — clear / clear-with-conditions / block; named data classifications; named retention and locality constraints.
- R2. Data-steward review of H2 content; co-sign on learning-objective adequacy.
- R3. Scorecard feeder-data delivery — agreed telemetry fields, freshness SLA, access mechanism.

**Decision clocks (SLA):**
- H1 → R1: 10 business days; exception: tools processing special-category personal data or requiring DPIA (then joint review with Legal/privacy; see 2.4.4).
- H2 → R2: 10 business days per round.
- H3 → R3: initial scorecard-feeder plan negotiated in 30 days; ongoing delivery at the agreed freshness SLA.

**Failure signals:**
- F1. Scorecard feeder data stale by > 1 cycle → raise to the governance council; evaluate whether the telemetry plumbing is broken or the data team is deprioritising it.
- F2. Data-use verdicts returned without named classifications → the verdict is not actionable downstream; re-assert the classification requirement.
- F3. Repeated rework of H2 for learning-objective adequacy → the CoE's data-literacy altitude is off; schedule a data-steward co-design session.

**Shared framework vocabulary:** NIST AI RMF (govern function), the organisation's data classification taxonomy, EU AI Act Article 4 (literacy floor on data handling), sector data-regulation frameworks.

#### 2.4.3 CIO / CTO / Head of Engineering (including Applied AI Engineering)

**What we hand to them:**
- H1. Platform-integration requirements for vetted tools (SSO, logging, telemetry, access provisioning) — technical requirements doc with named integration endpoints. Per tool rollout.
- H2. Commissioning briefs for internal AI tools and custom agents (mod-110 exercise-01 template) — business case, acceptance tests, measurement plan. Event-driven.
- H3. Model-posture inputs for the scorecard — which production models are in scope, which are in sunset, which are under commissioning. Monthly.

**What they hand back:**
- R1. Platform-integration status, named owners, go-live date.
- R2. Commissioning engagement — who on the engineering roster is engaged, delivery horizon, named acceptance-test outcomes.
- R3. Model-register extract — model name, owner, status, last review date.

**Decision clocks (SLA):**
- H1 → R1: 15 business days to platform-integration plan; delivery date per the plan.
- H2 → R2: 10 business days to engagement acceptance; delivery per commissioning brief.
- H3 → R3: monthly refresh, 5 business days post month-end.

**Failure signals:**
- F1. Platform-integration plans slipping on > 2 tools in a quarter → raise to the sponsor; evaluate whether engineering capacity requires a platform-prioritisation conversation.
- F2. Commissioning briefs declined without a stated reason → the mod-110 posture is not being honoured; schedule a joint posture review.
- F3. Model-register drift — models in production not reflected in the register for > 30 days → raise to the governance council; this is an audit-failure precursor.

**Shared framework vocabulary:** NIST AI RMF (map and measure functions), ISO/IEC 42001 management-system clauses on operational control, sector operational-resilience frameworks.

#### 2.4.4 General Counsel / Legal (including Privacy)

**What we hand to them:**
- H1. Policy co-authoring drafts — markdown redline, clause-level rationale, and named regulatory anchors (EU AI Act articles, sector regulations, applicable state/provincial law). Quarterly + event-driven.
- H2. Vendor contracting inputs — vetting outcome, recommended protections (sub-processing, data residency, audit rights, model-change notification). Per vendor decision.
- H3. DPIA (Data Protection Impact Assessment) inputs for tools processing personal data — purpose, data categories, legal basis candidate, proportionality notes. Per tool processing personal data.

**What they hand back:**
- R1. Legal redline of H1 — clause-level, with citations to applicable regulation.
- R2. Legal position on H2 — which protections are in scope, which are negotiable, which are deal-breakers.
- R3. DPIA sign-off or specified remediations before sign-off.

**Decision clocks (SLA):**
- H1 → R1: 10 business days per round; up to 3 rounds per quarter per policy area.
- H2 → R2: 10 business days.
- H3 → R3: 15 business days for a standard DPIA; longer for novel processing requiring CJEU or sector-regulator review.

**Failure signals:**
- F1. Redlines consistently later than SLA → raise to the sponsor; this is a legal-capacity conversation, not a prioritisation one.
- F2. Policy content changing on handoff back without rationale → re-assert the clause-level-rationale requirement.
- F3. DPIAs returned requesting information the CoE has already supplied → the handoff template is out of date; schedule a template-review with privacy counsel.

**Shared framework vocabulary:** EU AI Act (including Article 4 on literacy, risk-tier articles for high-risk systems), GDPR where applicable, sector regulations (financial-services, healthcare, etc.), NIST AI RMF (govern function).

#### 2.4.5 Chief People Officer / HR / L&D

**What we hand to them:**
- H1. Literacy-curriculum rollout plan — role-tier content, delivery mechanics, completion tracking, evidence for Article 4 compliance. Annual plan + quarterly refresh.
- H2. Champion-network recruitment asks — role-tier distribution, time-allocation request, on-ramp curriculum. Annual + quarterly refresh.
- H3. Culture-and-sentiment survey items on AI — added to the organisation's standing people-survey cadence. Per survey cycle.

**What they hand back:**
- R1. LMS integration, completion telemetry, role-tier employee mapping. On the rollout cadence.
- R2. Champion allocations by BU; manager sign-off evidence. Within 20 business days of H2.
- R3. Sentiment data cuts for the scorecard; attention to signals of burnout, change fatigue, or role-level disengagement.

**Decision clocks (SLA):**
- H1 → R1: 20 business days to LMS integration plan; delivery per plan.
- H2 → R2: 20 business days.
- H3 → R3: per the organisation's standing survey cadence.

**Failure signals:**
- F1. Completion telemetry missing for role tiers covered by Article 4 → the regulatory evidence floor is at risk; raise immediately.
- F2. Champion allocations below the agreed cross-BU ratio → the champion program is underpowered; schedule with the sponsor and BU heads.
- F3. Sentiment signals showing change-fatigue concentration in specific BUs → feeds mod-105 change-management posture; schedule with the BU head.

**Shared framework vocabulary:** EU AI Act Article 4 (literacy floor), the organisation's performance and talent frameworks, sector workforce-regulatory frameworks.

#### 2.4.6 Chief Risk Officer / Compliance

**What we hand to them:**
- H1. AI-specific risk register entries — named risk, control, residual risk, owner, review cadence. Quarterly + event-driven on new risk.
- H2. Pre-audit readiness packs — policy, scorecard snapshot, literacy evidence, incident-register extract, vendor-vetting portfolio. Annual + pre-audit.
- H3. Regulatory-horizon briefings — material changes in EU AI Act implementing acts, sector-regulator guidance, state/provincial AI law. Monthly + event-driven on material change.

**What they hand back:**
- R1. Risk-register integration status, residual-risk acceptance posture, named exceptions.
- R2. Pre-audit feedback with gap list and remediations.
- R3. CRO's enterprise-risk-register posture on AI items (AI as a named enterprise risk category with named owner).

**Decision clocks (SLA):**
- H1 → R1: 10 business days per risk-register entry.
- H2 → R2: delivered ≥ 30 days before audit; gap feedback within 10 days of receipt.
- H3 → R3: the briefing is one-way to CRO; the integration into enterprise risk is CRO's cadence.

**Failure signals:**
- F1. AI risks not appearing in the enterprise risk register after H1 → raise to the sponsor; this is a governance-council escalation.
- F2. Pre-audit feedback returning with material gaps → close gaps immediately; do not enter audit with known-open gaps.
- F3. Regulatory-horizon items appearing in CRO briefings that the CoE did not surface first → the Lead is behind on regulatory horizon-scanning; re-tune the monitoring sources.

**Shared framework vocabulary:** NIST AI RMF (govern function), ISO/IEC 42001, sector enterprise-risk frameworks, EU AI Act (risk-tier articles).

#### 2.4.7 Head of Procurement

**What we hand to them:**
- H1. Vendor recommendations with vetting outcome (pass / pass-with-conditions / fail) — per the mod-111 exercise-02 rubric.
- H2. Standard contract-clause asks — model-change notification, sub-processing limits, audit rights, deletion rights, material-change pauses.
- H3. Vendor-portfolio consolidation plans — which vendors are in scope, which are being retired, with timelines.

**What they hand back:**
- R1. Procurement verdict — in-process / blocked by commercial / blocked by legal / signed; named timeline to signature.
- R2. Clause-by-clause negotiation status.
- R3. Procurement-approved contract (or named deviation on which asks were conceded).

**Decision clocks (SLA):**
- H1 → R1: 10 business days to in-process status; vendor-dependent timeline to signature.
- H2 → R2: ongoing during negotiation; weekly status.
- H3 → R3: portfolio plans acknowledged within 10 business days; execution per plan.

**Failure signals:**
- F1. Vendor signings taking > 90 days → raise to the sponsor; this is usually a contract-asks calibration problem.
- F2. Clauses the CoE marked deal-breaker being conceded without re-ask → re-assert the deal-breaker list.
- F3. Shadow vendors appearing in expense reports → raise to Procurement + CISO; this is an acceptable-use-policy breach pattern.

**Shared framework vocabulary:** the organisation's procurement framework, sector procurement regulations (public-sector), vendor-risk frameworks.

#### 2.4.8 Internal Audit

**What we hand to them:**
- H1. On-request audit-readiness packs — policy, scorecard, literacy evidence, incident register, vendor-vetting portfolio, risk-register entries.
- H2. Response to audit findings — root-cause analysis, remediation plan, named owners, completion dates.
- H3. Attestation cycle participation — the Lead's named attestations on AI-specific controls.

**What they hand back:**
- R1. Audit-opinion draft and final.
- R2. Findings with severity and expected remediation window.
- R3. Attestation acceptance or follow-up.

**Decision clocks (SLA):**
- H1 → R1: audit-cycle-dependent; the Lead's handoff completes within 10 business days of request.
- H2 → R2: remediations closed within the window named in the finding.
- H3 → R3: per the attestation cycle.

**Failure signals:**
- F1. Audit findings recurring from prior years → the remediation did not hold; schedule root-cause with the sponsor.
- F2. Audit asking for evidence that was promised in prior remediations → evidence plumbing broke; prioritise the plumbing over the next-cycle findings.
- F3. The Lead receiving a finding they did not have standing to prevent → scope-contract mismatch; feeds exercise-01 revision.

**Shared framework vocabulary:** NIST AI RMF (govern function), ISO/IEC 42001 clauses, internal audit standards (IIA), sector audit frameworks.

#### 2.4.9 Internal Communications

**What we hand to them:**
- H1. Enablement-program communications — adoption-wave announcements, policy ratification, scorecard summaries.
- H2. Town-hall storylines (mod-112 exercise-01 V4 voice) — populated, not quantified, aligned to publicly-disclosed metrics only.
- H3. Incident communications drafts (mod-109 Family-D) for employee-facing messaging during active incident — tone, scope, next-step clarity.

**What they hand back:**
- R1. Comms production — scheduling, channel, voice calibration, measurement of reach.
- R2. Town-hall format and timing allocation.
- R3. Incident communications approved by incident command before employee broadcast.

**Decision clocks (SLA):**
- H1 → R1: 5 business days for routine; 24 hours for incident-adjacent.
- H2 → R2: per the town-hall cadence.
- H3 → R3: during active incident, hourly or faster per incident command.

**Failure signals:**
- F1. Enablement announcements landing at the wrong altitude for the audience → re-tune with Comms; schedule a voice-calibration session.
- F2. Scorecard numbers leaking to town-hall voice that are not publicly disclosed → enforce the mod-112 confidentiality posture; re-assert.
- F3. Incident communications delayed past incident command's SLA → raise to incident command; the comms bottleneck is not acceptable in incident.

**Shared framework vocabulary:** the organisation's communications standards, sector disclosure obligations, EU AI Act Article 4 (literacy as a communications surface).

### 2.5 Internal handoffs — hub ↔ spoke (if operating model is B from exercise-02)

The same discipline applies inside the CoE. Three internal handoffs that fail first under load:

- **Hub → spoke:** quarterly spoke tasking (what the spoke is being asked to deliver for their BU). Format: shared tasking doc. SLA: delivered at the start of the quarter, not two weeks in. Failure signal: spokes receiving tasking after the BU has already committed capacity elsewhere.
- **Spoke → hub:** BU-level scorecard feeder data and BU-local incident signals. Format: shared template. SLA: weekly cadence, 48 hours after week-end. Failure signal: BU-level anomalies surfacing in the hub later than they surface in BU leadership.
- **Spoke ↔ spoke:** cross-BU champion-network coordination (champions working in two BUs at once; cross-BU rollouts). Format: shared coordination log. SLA: within 48 hours of a cross-BU event. Failure signal: BUs running incompatible rollouts in parallel because the spokes did not coordinate.

### 2.6 Decision rationale — why this shape, not another

- **Why bidirectional, not one-sided.** A handoff is a trade. Naming only what the Lead hands creates a map that reads as the Lead asking for work; naming what comes back creates a map that reads as cooperation with named obligations on both sides.
- **Why SLAs on every handoff.** Without a clock, handoffs drift under load. Named SLAs let both sides plan; exceptions let the plan survive real-world pressure without silent drift.
- **Why artifact format per handoff.** "Send us something" is not actionable. Formats let receiving functions batch and plan; they also let sending functions check their own work before handoff, which reduces rework.
- **Why failure signals on every handoff.** A handoff that breaks silently is worse than one that breaks loudly. Named failure signals let both sides see the break early and escalate before the next audit or incident makes it visible.
- **Why nine adjacent roles, not three or twenty.** Fewer than nine omits roles that reliably show up (Internal Audit, Comms, Procurement). More than nine dilutes the map into adjacency with every function — the DACI matrix on the scope contract already captures that breadth. Nine is the handoff-worthy set.
- **Why internal (hub-spoke) handoffs are in the map.** Hub-spoke failures are the operating model's most common ground-truth failure mode. Treating them as adjacent — not as "internal, so unstructured" — is what keeps the operating model honest.
- **Why framework vocabulary is named per handoff.** When CoE and Security both reference OWASP ML Top 10, a vendor-vetting handoff is faster and more accurate than when each uses private vocabulary. Shared framework language is a handoff accelerator.
- **Why Article 4 literacy evidence is explicit in the HR / L&D and CRO handoffs.** Article 4 is the regulatory floor; evidence for it lives in HR / L&D systems; integration into enterprise risk lives with CRO. The handoffs are where the evidence moves.
- **Why the map is co-reviewed with each adjacent-role owner.** A handoff map the Lead wrote alone is the Lead's opinion of the handoffs. A handoff map co-reviewed with each counterparty is the handoffs. Co-review is the ratification.

## 3. Validation steps

1. **Nine adjacent roles covered**: CISO, CDO, CIO/CTO (incl. Applied AI Engineering), GC/Legal, CPO/HR/L&D, CRO/Compliance, Procurement, Internal Audit, Internal Comms.
2. **Each role section has H1..Hn (hand-to) and R1..Rn (hand-back) items** with format and cadence per item.
3. **Each role section has SLAs** per handoff pair with named exceptions.
4. **Each role section has failure signals** with escalations.
5. **Each role section names shared framework vocabulary.**
6. **Internal hub-spoke handoffs named** with the same discipline (if operating model is B).
7. **EU AI Act Article 4 referenced** in the CPO / L&D and CRO sections as the regulatory floor the handoffs serve.
8. **NIST AI RMF, OWASP ML Top 10, MITRE ATLAS referenced** where the receiving function's domain intersects (security, risk, governance).
9. **`org-specific` tags** on jurisdictions, sector regulations, and organisational-specific team names.
10. **Role-name addressing throughout** (no named individuals).
11. **Co-review ratification named** — the artifact states that each adjacent-role owner has acknowledged their section.
12. **Decision rationale** names why bidirectional, why SLAs, why formats, why failure signals, why this role set.

## 4. Rubric / review checklist

| # | Criterion | Weight | Fail state |
|---|---|---|---|
| R1 | Nine adjacent roles covered | 10 | Fewer roles or missing a universal role (CISO, GC, Procurement). |
| R2 | Each role has bidirectional handoffs (H1..Hn and R1..Rn) | 15 | Unidirectional map, or H/R missing for a role. |
| R3 | SLAs named per handoff pair with exceptions | 15 | Missing SLAs or no exceptions named. |
| R4 | Artifact format named per handoff | 10 | "Send a doc"-style unspecified formats. |
| R5 | Failure signals named per role with escalations | 15 | Signals absent, or absent escalation paths. |
| R6 | Shared framework vocabulary named per role | 5 | Private vocabulary only. |
| R7 | Internal hub-spoke handoffs named (if model B) | 5 | Internal handoffs omitted. |
| R8 | Article 4 named in CPO / L&D and CRO sections | 10 | Article 4 absent as a floor. |
| R9 | NIST AI RMF, OWASP ML Top 10, MITRE ATLAS referenced in security / governance sections | 5 | Framework references absent where applicable. |
| R10 | Role-name addressing throughout | 3 | Named individuals in the map. |
| R11 | Co-review ratification stated | 5 | Map not acknowledged by counterparts. |
| R12 | Decision rationale names why this shape | 5 | Rationale thin. |
| R13 | `org-specific` tags on jurisdictions, sector specifics | 2 | Unmarked specifics. |

**Pass threshold:** ≥ 85/100 and no R2 / R3 / R5 / R8 fail. R2 (bidirectional) is the mechanics; R3 (SLAs) is what makes it operational; R5 (failure signals) is what makes it durable; R8 (Article 4 in the right sections) is the regulatory-floor anchor.

## 5. Common mistakes

- **One-directional handoffs.** The most common failure. A map that only lists what the Lead hands to adjacent roles is a map that reads as the Lead asking for favours. Each handoff is a trade with named obligations on both sides.
- **"Send us a doc" as a format.** Unspecified formats produce rework on every cycle. Named templates let receiving functions batch and plan.
- **No SLAs.** Handoffs drift silently without SLAs. Named clocks let both sides plan; named exceptions let the plan survive real-world load.
- **Failure signals omitted.** A handoff that breaks silently is worse than one that breaks loudly. Signals let both sides escalate before the next audit.
- **Named to individuals, not roles.** First re-org invalidates the map. Role-name addressing is the durability control.
- **Hub-spoke handoffs missing.** Operating model B's most common failure mode is spoke drift; a map that treats hub-spoke as "internal, so informal" misses the handoffs that break first.
- **Article 4 absent in HR / L&D handoff.** Evidence for Article 4 literacy obligation lives in HR / L&D systems. Omitting it from the handoff is omitting the regulatory-floor plumbing.
- **Framework vocabulary not named per handoff.** Vendor-vetting with Security is faster when both reference OWASP ML Top 10. Omitting the shared framework forces every handoff to re-establish vocabulary.
- **The Lead authors the map solo.** A map not co-reviewed by counterparties is the Lead's opinion of the handoffs. Co-review is what makes it the handoffs.
- **All handoffs assigned the same SLA.** Different handoffs have different urgencies; one SLA across all handoffs signals the Lead has not thought about the specific friction points.
- **No internal-audit section.** Internal Audit often shows up without fanfare and leaves with findings. The handoff section is the pre-work that prevents findings.
- **No Comms section.** Communications handoffs fail first in incident, where speed matters most. The section forces the pre-work when things are calm.
- **CRO / Compliance treated as "sector-only".** In regulated sectors it is universal; in non-regulated sectors, the CRO or risk-equivalent function still runs an enterprise risk register that AI must integrate with.
- **Shadow-handoff paths.** DMs, hallway conversations, and side-channels. The map does not prevent them but it reframes them as the fallback, not the channel. A handoff that only runs through DMs is a handoff that will not survive the first staffing change.
- **Map longer than 5 pages.** Beyond 5 pages, counterparties stop reading. Compression is the discipline.
- **Lack of version and revision triggers.** The map has the same version and revision discipline as the scope contract (exercise-01): versioned, dated, revised on re-org or regulation change.

### 5.1 Stretch — the handoff-drill

Once a quarter, the Lead runs a 30-minute handoff drill with one adjacent-role owner, picked by rotation:

- Walk through one handoff pair (H → R) in the map.
- Ask the counterparty: "when this handoff fails, do we both see the same signal?"
- Ask: "if your team lost a key person tomorrow, would this handoff still run?"
- Ask: "is the SLA still right — has load changed since we set it?"

The drill produces one or two edits per quarter. Over a year, the map has been pressure-tested with every adjacent-role owner. This is what makes the map durable to staffing and load changes, not just an artifact that was co-reviewed once.

## 6. References

- **Learning material (local):**
  - [mod-101 — Role and the Org-Wide Enablement Operating Model](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-101-role-and-the-org-wide-enablement-operating-model) — the dedicated module this exercise sits inside.
  - [Exercise 01 — The One-Page Role Scope Contract](../exercise-01-the-one-page-role-scope-contract/SOLUTION.md) — the DACI matrix the handoff map puts operating detail behind.
  - [Exercise 02 — AI CoE Operating Model Choice & Rationale](../exercise-02-ai-coe-operating-model-choice-rationale/SOLUTION.md) — the operating model whose hub-spoke internal handoffs appear in Section 2.5.
  - [Exercise 04 — EU AI Act Article 4 Literacy Floor Drill](../exercise-04-eu-ai-act-article-4-literacy-floor-drill/SOLUTION.md) — the drill whose literacy-evidence plumbing the CPO / L&D section carries.
  - [Exercise 05 — 90-Day Entry Plan](../exercise-05-90-day-entry-plan/SOLUTION.md) — the entry plan whose Day-60 milestone is this handoff map and its co-review.
  - [mod-102 — Selecting and Rolling Out AI Tools](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-102-selecting-and-rolling-out-ai-tools) — the tool-intake flow whose downstream handoffs are in the Procurement, Security, and CDO sections.
  - [mod-103 — Policy Co-Authoring with Governance](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-103-policy-co-authoring-with-governance) — the policy co-authoring flow whose redline cadence is in the GC and CISO sections.
  - [mod-104 — Training Programs and AI Literacy Curriculum](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-104-training-programs-and-ai-literacy-curriculum) — the literacy delivery whose LMS and completion handoffs are in the CPO / L&D section.
  - [mod-106 — Outcome Measurement and Executive Reporting](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-106-outcome-measurement-and-executive-reporting) — the scorecard whose feeder-data handoffs are in the CDO section.
  - [mod-109 — AI Incident Response and Enablement-Side Rollback](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-109-ai-incident-response-and-enablement-side-rollback) — the incident flow whose enablement-side handoffs are in the CISO and Comms sections.
  - [mod-110 — Commissioning Internal AI Tools and Custom Agents](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-110-commissioning-internal-ai-tools-and-custom-agents) — the commissioning-brief handoffs in the CIO / Applied AI Engineering section.
  - [mod-111 — AI CoE Operations, Vendor Management, and Cross-Functional Leadership](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-111-ai-coe-operations-vendor-management-and-cross-functional-leadership) — the vendor-vetting rubric the Procurement and CISO handoffs reference; the service catalog whose intake paths underlie the map.
  - [mod-112 — Career Positioning and the Next Step on the Ladder](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-112-career-positioning-and-the-next-step-on-the-ladder) — the confidentiality posture the Comms handoff enforces for town-hall voice.
- **Official standards and frameworks:**
  - [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — the govern-map-measure-manage posture named across the Security, Data, CIO, CRO, and Audit sections.
  - [OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/) — the shared threat vocabulary the Security and CIO handoffs reference.
  - [MITRE ATLAS](https://atlas.mitre.org/) — the adversarial-technique context the Security handoff references.
