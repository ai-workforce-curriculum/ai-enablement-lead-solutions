# Exercise 04 — EU AI Act Article 4 Literacy Floor Drill — Reference Solution

> Module: `mod-101-role-and-the-org-wide-enablement-operating-model`
> Exercise type: design / worked example
> Exercise brief: [`lessons/mod-101-role-and-the-org-wide-enablement-operating-model/exercises/exercise-04-eu-ai-act-article-4-literacy-floor-drill.md`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/blob/main/lessons/mod-101-role-and-the-org-wide-enablement-operating-model/exercises/exercise-04-eu-ai-act-article-4-literacy-floor-drill.md) (in the learning repo)

## 1. Solution overview

The deliverable is a **literacy-floor drill**: a repeatable exercise the AI Enablement Lead runs quarterly and after material change (new tool class, new regulation, incident) to prove the organisation meets the EU AI Act's Article 4 literacy obligation. The drill produces a dated evidence pack: role-tier mapping, per-tier content inventory, completion telemetry, residual-gap list, and remediation plan — all signed by the Lead and acknowledged by HR / L&D and GC/Legal.

The drill is **not** the training program itself (that is mod-104). It is the *evidence exercise* that converts the training program into a defensible regulatory posture: when a regulator, auditor, or exec sponsor asks "do we meet Article 4?", the drill has already produced the answer.

### 1.1 What Article 4 actually says

Article 4 of the EU AI Act — **AI literacy** — requires providers and deployers of AI systems to "take measures to their best extent to ensure a sufficient level of AI literacy of their staff and other persons dealing with the operation and use of AI systems on their behalf, taking into account their technical knowledge, experience, education and training and the context the AI systems are to be used in, and considering the persons or groups of persons on whom the AI systems are to be used." The provision has applied from **2 February 2025**, in advance of most of the Act's other obligations. ("AI literacy" is defined in Article 3 as the skills, knowledge, and understanding that allow providers, deployers, and affected persons to make informed deployment, benefit from the opportunities, and limit the risks of AI.)

Posture checks this solution encodes:

- **Article 4 is a floor, not an aspiration.** Any provider or deployer with EU-market AI exposure owns the measure. The drill tracks evidence of that measure.
- **Role-tier calibration is the mechanism.** "Sufficient" varies by role (a customer-service agent using a scripted chatbot, a loan officer using a decision-support AI, an engineer fine-tuning a model). The drill maps employees to role tiers and calibrates expected literacy per tier.
- **Evidence beats attestation.** Completion telemetry, assessment outcomes, and dated materials are evidence. Blanket attestation ("everyone attended the training") is not. The drill produces evidence, not attestations.
- **The drill is quarterly + event-driven.** Quarterly cadence catches drift; event-driven catches material change (new tool class, new BU in scope, new sector regulation that raises the floor).
- **The scope includes "other persons on their behalf".** Contractors, consultants, outsourced customer-service staff who operate AI on the organisation's behalf are in scope. The drill tracks them explicitly.
- **Residual gaps are named, not hidden.** A drill that finds no gaps is a drill that is not looking. Named residual gaps go into a remediation plan with owners and dates.
- **Co-signed with HR / L&D and GC.** The Lead owns the drill; HR / L&D owns the delivery plumbing; GC owns the legal sufficiency judgement. Co-signatures are the ratification.
- **Reproducible from the artifact.** The drill produces a pack a new Lead could re-run cold next quarter with the same inputs and same outputs.

## 2. Implementation — worked answer (`article-4-literacy-drill.md`)

### 2.1 Scope and audience

The drill is a repeatable exercise producing a 4-6 page evidence pack per cycle. The pack is authored by the AI Enablement Lead, co-signed by HR / L&D and GC/Legal, and acknowledged by the exec sponsor and the governance council.

Audience, in order of importance:

1. GC/Legal and Internal Audit — the regulatory and audit readers.
2. The exec sponsor and the governance council — the organisational ratification layer.
3. HR / L&D — the delivery partner whose plumbing produces the evidence.
4. A future regulator or external auditor asking for a point-in-time literacy floor demonstration.
5. BU heads whose role tiers are in scope — their teams' coverage shows up in the pack.

### 2.2 Drill sequence — six steps

Each quarterly drill runs the same six steps in order. Steps are reproducible from this document plus the artifact set referenced inside it.

**Step 1 — Scope the floor.** Confirm the current scope of Article 4 applicability: which legal entities, which jurisdictions, which "providers and deployers" interpretation applies. Confirm whether any sector-specific floor stacks on top (financial services, healthcare, critical infrastructure, educational use-cases). Mark changes vs last quarter.

**Step 2 — Identify role tiers in scope.** Starting from the organisation's role catalog, mark which roles have a disclosure-eligible operator footprint — roles that use, operate, or deploy AI systems on the organisation's behalf. The role-tier taxonomy is role-level, not individual-level; a role is in scope if any holder of that role operates AI on the organisation's behalf.

**Step 3 — Map tiers to literacy expectations.** For each in-scope role tier, state the expected literacy profile: what the role should be able to recognise, judge, escalate, and refuse. This is the "sufficient" for that tier. Expectation statements reference NIST AI RMF (map and manage functions) and OWASP ML Top 10 / MITRE ATLAS where relevant; sector overlays raise expectations for sector-regulated tiers.

**Step 4 — Inventory current coverage.** For each tier, list the modules, materials, and delivery mechanisms currently covering it. Completion telemetry per tier: numerator (completions in the current look-back window) and denominator (role-holders in scope). Record delivery dates on materials — material older than 24 months is flagged for refresh.

**Step 5 — Compare expectation vs coverage.** For each tier, produce a verdict: *at-floor*, *at-floor-with-conditions*, or *below-floor*. "At-floor-with-conditions" names the specific conditions (e.g., coverage ≥ 90% of tier but not yet at 100% for contractors). "Below-floor" names the specific gap (missing module, insufficient completion, stale material, uncovered contractor cohort).

**Step 6 — Remediation plan and sign-off.** For each gap, name owner, action, and target close date. Submit the pack to GC/Legal for sufficiency sign-off and to HR / L&D for delivery acknowledgement. File with Internal Audit on the audit cadence.

### 2.3 Role-tier taxonomy — worked example

The role-tier taxonomy below is an illustrative starting point. The archetype organisation is ~3,500 employees, three BUs (regulated services, consumer, platform), two primary jurisdictions (EU and a non-EU home jurisdiction), with the EU AI Act applicable to the EU-market footprint. <!-- org-specific: calibrate to the organisation's role catalog and jurisdictional footprint -->

| Tier | Example roles | Scope | Literacy expectation |
|---|---|---|---|
| **T1. All employees (ambient tier)** | All full-time and contracted staff | Any staff who may use an in-scope AI tool as part of their work | Recognise AI-assisted output; know when to disclose AI use; know the acceptable-use policy; know where to raise concerns. |
| **T2. Operators of general-purpose AI tools** | Knowledge workers using LLM assistants, image generation, translation tools in the normal course of work | Tier 1 + sustained operational use | Tier 1 + judge output quality; recognise hallucination patterns; apply disclosure norms; apply data-handling constraints (what data goes in, what does not). |
| **T3. Operators of decision-support AI** | Roles where an AI output materially shapes an operator-visible decision (e.g., triage, prioritisation, recommendation) | Operator visibility to the decision | Tier 2 + recognise the decision-support frame; recognise confidence limits; apply override guidance; escalate on anomaly. |
| **T4. Operators of high-risk AI (per Annex III)** | Roles operating AI in Annex III use-cases (if any in the organisation) — education, employment, essential private/public services, law enforcement, migration, justice, etc. | Only roles touching Annex III use-cases | Tier 3 + specific obligations tied to the high-risk system's documentation, human oversight, transparency, and incident reporting. Sector-regulatory floors stack here. |
| **T5. Commissioners and designers of AI systems** | Product leads, service designers, and business owners who specify or commission AI systems | Anyone who writes a commissioning brief or decides to deploy AI in a process | Tier 3 + commissioning posture (mod-110); risk-tier triage; procurement interlock; measurement-plan literacy. |
| **T6. Builders / fine-tuners / integrators** | Engineers, ML practitioners, data scientists | Roles that build, fine-tune, integrate, or operate model endpoints | Tier 5 + technical posture: OWASP ML Top 10 threat classes; MITRE ATLAS techniques relevant to their stack; secure-development practices; post-deployment monitoring. |
| **T7. Governance / risk / audit** | Legal, Compliance, Security, Risk, Internal Audit staff involved in AI review | Roles that review, sign off on, or audit AI systems | Tier 6 + framework-anchored review posture (NIST AI RMF, ISO/IEC 42001); EU AI Act obligation catalog; sector regulation specifics. |

Tiers are additive: T3 requires T1+T2+T3 content; T6 requires T1..T6; T4 adds sector overlays on top of T3+T5.

### 2.4 Literacy expectation statements — anchored examples

Each tier gets an expectation statement that is specific enough for assessment. Example statements for T2 and T4:

**T2. Operators of general-purpose AI tools — sufficient literacy:**
- Can identify when an output is AI-assisted (self and received).
- Can recognise at least three common failure modes in generative outputs (hallucination, confident-but-wrong, prompt-injection outcomes).
- Can state the organisation's rules on what data may be entered into which tools (sanitised PII, no PHI, no regulated personal data unless on an approved enterprise tool, etc.).
- Can state when to disclose AI use (to customer, in a produced artifact, in a decision rationale).
- Knows where to raise concerns (channel, SLA, confidentiality).

**T4. Operators of high-risk AI (per Annex III) — sufficient literacy (adds to T3):**
- Can state that the system they operate falls under Annex III and name the use-case category.
- Can locate and read the system's documentation and the human-oversight procedure.
- Knows the specific transparency obligations attached to the system (what must be disclosed to affected persons).
- Can state the incident-reporting path for suspected malfunctioning or rights-affecting outputs, including any regulator notification path if sector-regulatory.
- Has completed the high-risk-system-specific module in the current look-back window.

Each statement maps to one or more assessment items. Assessment is at least a scored quiz; for T4-T7, the assessment includes a short scenario-based judgement task.

### 2.5 Coverage inventory — worked example

A quarterly coverage pass against the archetype. Figures below are illustrative. <!-- org-specific: replace coverage data with the organisation's actual telemetry per tier -->

| Tier | Material in scope | Delivery | Look-back window | Numerator | Denominator | % | Verdict |
|---|---|---|---|---|---|---|---|
| T1 | Acceptable-Use Policy Primer v3.2 | LMS annual | 12 months | 3,310 | 3,420 | 96.8% | At-floor-with-conditions (contractor cohort pending; 110 open) |
| T2 | Generative Tools Operator module v2.1 | LMS, role-triggered | 12 months | 1,180 | 1,220 | 96.7% | At-floor-with-conditions (40 pending, all in an acquired BU onboarding) |
| T3 | Decision-Support Operator module v1.4 | LMS, manager-flag | 12 months | 240 | 260 | 92.3% | Below-floor (gap: 20 holders uncovered > 60 days post role-tag) |
| T4 | Sector High-Risk Overlay v1.0 (financial services; employment automation) | Instructor-led + LMS assessment | 6 months | 85 | 85 | 100% | At-floor |
| T5 | Commissioning Lead Curriculum v1.2 | Cohort-based | 12 months | 42 | 42 | 100% | At-floor |
| T6 | Builder Threat & Secure-Dev module v2.0 | LMS + hands-on lab | 12 months | 95 | 100 | 95% | At-floor-with-conditions (5 engineers in transfer; scheduled) |
| T7 | Governance Review Curriculum v1.1 | Cohort-based | 12 months | 28 | 30 | 93.3% | At-floor-with-conditions (2 new joiners; scheduled) |

### 2.6 Residual-gap list and remediation plan — worked example

The verdict column feeds the remediation plan. A sample for the archetype:

| # | Tier | Gap | Owner | Action | Target close | Evidence on close |
|---|---|---|---|---|---|---|
| G1 | T1 | 110 contractors without completion in look-back | HR / L&D ops + Procurement | Add Article 4 primer to contractor onboarding packet; back-fill current contractors by role | Next quarter | LMS completion + contractor-onboarding attestation |
| G2 | T2 | 40 operators in acquired BU | AI Enablement Partner (acquired-BU spoke) | Run cohort onboarding in the acquired BU; integrate BU role-tier mapping | Next quarter | LMS completion per operator |
| G3 | T3 | 20 operators uncovered > 60 days post role-tag | HR / L&D + CoE | Fix the manager-flag delivery pipeline; audit for similar drift in T5/T7 | Within 30 days | LMS completion + pipeline SLA fix documented |
| G6 | T6 | 5 engineers in role transfer | CoE + engineering manager | Lab enrolment within 2 weeks of transfer | Within 30 days | Lab completion |
| G7 | T7 | 2 new joiners to governance roles | CoE | Next cohort date confirmed | Next cohort | Cohort completion |

Gaps the drill cannot close in-cycle are named as *at-floor-with-conditions* in the pack; gaps the drill cannot close across cycles escalate to *below-floor* and go to the governance council for sponsor-level remediation.

### 2.7 Sign-off and evidence packaging

The pack contains, in order:

1. **Cover page:** quarter, Lead's name, co-signers, applicability scope (entities, jurisdictions).
2. **Scope summary (Step 1):** jurisdictional applicability; sector overlays; changes vs last quarter.
3. **Role-tier taxonomy (Step 2):** the current taxonomy and any changes.
4. **Literacy expectation statements (Step 3):** per-tier expectation statements referencing NIST AI RMF, OWASP ML Top 10 / MITRE ATLAS, and sector overlays where applicable.
5. **Coverage inventory (Step 4):** per-tier coverage table with numerator / denominator / look-back / verdict.
6. **Residual gaps and remediation (Step 5 + 6):** per-gap owner / action / target / evidence.
7. **Co-sign block:** GC/Legal sufficiency sign-off; HR / L&D delivery sign-off; Lead's sign-off.
8. **Appendix A:** assessment-item samples (for audit).
9. **Appendix B:** jurisdictional applicability notes (which entities are in scope and why).

Each quarter's pack is retained for the organisation's record-retention window; the sign-off cadence and the audit-trail integration are the evidence an external audit will request.

### 2.8 Decision rationale — why this shape, not another

- **Why role tiers, not blanket literacy.** Article 4 explicitly calls for "sufficient" literacy "taking into account their technical knowledge, experience, education and training and the context". Role-tier calibration is the mechanism that makes "sufficient" operationable per role; blanket training is simultaneously under-sufficient for high-stakes operators and over-sufficient for ambient-tier staff.
- **Why six steps, repeatable.** The drill is run quarterly by the same role (or their successor); a six-step sequence is reproducible from this document. Longer sequences introduce execution drift; shorter sequences drop necessary steps (scope confirmation and remediation sign-off, in particular).
- **Why quarterly plus event-driven.** Quarterly catches natural drift (staffing changes, new materials, new sector overlays). Event-driven catches material change (new tool class, new BU, new regulation) in-cycle rather than waiting for the next quarter.
- **Why "at-floor-with-conditions" as a verdict category.** Binary verdicts (pass/fail) push honest Leads to overclaim "pass" and overlook thin conditions. The with-conditions category lets the drill be honest about where coverage is at 96% rather than 100%, while naming the specific residual gap.
- **Why HR / L&D and GC co-sign.** HR / L&D owns the delivery plumbing that produces the evidence; GC owns the legal sufficiency call. The Lead owns the drill and the pack; co-signatures turn one person's judgement into the organisation's defensible posture.
- **Why contractors and "persons on their behalf" are explicit.** Article 4's text names "staff and other persons dealing with the operation and use of AI systems on their behalf". Omitting contractors is the single most common Article 4 scope error.
- **Why framework references in expectation statements.** NIST AI RMF, OWASP ML Top 10, MITRE ATLAS are the reference vocabularies auditors and regulators recognise. Expectation statements that cite them are easier to defend than statements in private vocabulary.
- **Why ISO/IEC 42001 is named where applicable, not universally.** 42001 is a management-system standard the organisation adopts optionally; naming it only where adopted avoids confusion with Article 4's own obligations.
- **Why dated materials with a 24-month refresh flag.** Literacy content ages; a 2022 module on prompt-injection has not kept pace with 2025-era attack patterns. Dated materials trigger scheduled refresh before they decay into inadequacy.
- **Why the pack retains per-cycle rather than being overwritten.** Audit trails require point-in-time views. Retaining each quarter's pack preserves the ability to answer "what did we know and when?" — the question any post-incident regulator review will ask.
- **Why remediation is scoped to close-dates and evidence-on-close.** Without a close-date and evidence requirement, remediations drift into perpetual "in progress". Dated plans with evidence requirements close.

## 3. Validation steps

1. **Article 4 and its applicability date (2 February 2025) are stated** in the pack's preamble.
2. **Scope is confirmed** per cycle: legal entities, jurisdictions, sector overlays.
3. **Role-tier taxonomy covers at least T1..T7** (ambient, generative-ops, decision-support, high-risk, commissioners, builders, governance/audit) with example roles.
4. **Literacy expectation statements per tier** are concrete enough to map to assessment items.
5. **Framework references** (NIST AI RMF, OWASP ML Top 10, MITRE ATLAS; ISO/IEC 42001 where applicable) appear in the expectation statements.
6. **Coverage inventory** has numerator / denominator / look-back / material version / verdict per tier.
7. **Verdict categories named** (at-floor / at-floor-with-conditions / below-floor).
8. **Residual-gap list** has owner / action / target close / evidence-on-close per gap.
9. **Co-sign block** has GC/Legal, HR / L&D, and Lead's signatures.
10. **Contractors and "other persons on their behalf"** are in scope and enumerated.
11. **Material-age refresh policy named** (≤ 24 months; refresh scheduled when exceeded).
12. **Quarterly + event-driven cadence stated** with the triggers for event-driven runs.
13. **Per-cycle retention stated** for audit trail.
14. **`org-specific` tags** on jurisdictional specifics, sector overlays, BU names, coverage figures.

## 4. Rubric / review checklist

| # | Criterion | Weight | Fail state |
|---|---|---|---|
| R1 | Article 4 and 2 February 2025 applicability stated | 5 | Statutory basis missing or incorrect. |
| R2 | Jurisdictional and sector scope confirmed per cycle | 10 | Scope not confirmed or treated as static. |
| R3 | Role-tier taxonomy at T1..T7 with example roles | 15 | Taxonomy missing tiers or tier-less structure. |
| R4 | Literacy expectation statements per tier, assessable | 15 | Expectations absent or too vague to assess. |
| R5 | Framework references (NIST AI RMF, OWASP, ATLAS) in expectations | 5 | Private vocabulary only. |
| R6 | Coverage inventory: numerator / denominator / look-back / material version | 15 | Inventory incomplete. |
| R7 | Verdict categories named and applied | 5 | Binary pass/fail or no verdicts. |
| R8 | Residual-gap list with owner / action / target close / evidence | 10 | Gaps named without remediation discipline. |
| R9 | Co-sign block: GC/Legal, HR / L&D, Lead | 5 | Co-signatures missing or Lead-only. |
| R10 | Contractors / "persons on their behalf" scoped and counted | 5 | Contractors omitted. |
| R11 | Material-age refresh policy (≤ 24 months) | 3 | No refresh policy. |
| R12 | Quarterly + event-driven cadence with triggers | 3 | Only annual, or no triggers. |
| R13 | Per-cycle retention for audit trail | 2 | No retention policy. |
| R14 | `org-specific` tags on specifics | 2 | Unmarked specifics. |

**Pass threshold:** ≥ 85/100 and no R1 / R3 / R4 / R6 / R9 / R10 fail. R1 (statutory basis) anchors the drill; R3 (tiers) is the structure; R4 (expectations) is what makes "sufficient" operable; R6 (coverage with denominators) is the evidence; R9 (co-signatures) is the ratification; R10 (contractors) is the scope error that sinks the pack in audit.

## 5. Common mistakes

- **Treating Article 4 as aspirational rather than a floor.** Article 4 is binding on providers and deployers in the EU market from 2 February 2025. "Aspirational" framing fails audit. The drill treats it as a floor the organisation owns.
- **Omitting contractors and outsourced staff.** Article 4's text covers "staff and other persons dealing with the operation and use of AI systems on their behalf". Outsourced customer-service or outsourced content-moderation using the organisation's AI tools are in scope; omitting them is the most common scope error.
- **Blanket literacy training treated as Article 4 evidence.** Blanket training is simultaneously under-sufficient for high-stakes operators (T4-T7) and over-sufficient for ambient-tier staff. Role-tier calibration is the Article-4-consistent mechanism.
- **Attestation in place of telemetry.** "All employees attended training" without per-tier completion telemetry is not evidence. The drill requires numerator and denominator per tier.
- **No look-back window.** "Everyone completed at some point" is not evidence of sufficiency now. A 12-month look-back (6-month for T4 sector overlays) is the minimum.
- **Stale materials counted as current coverage.** A 2023 module on generative-tool literacy does not reflect 2025-era failure modes. Dated materials with a 24-month refresh flag is the control.
- **Binary pass / fail verdicts.** Push honest Leads to overclaim pass. At-floor-with-conditions is the honest middle ground with named residual gaps.
- **Residual gaps named without owners or dates.** Perpetual "in progress" is a drill that does not close. Owner, action, target close, and evidence-on-close are all required.
- **No co-signatures from GC/Legal and HR / L&D.** Lead-only sign-off is one person's opinion of sufficiency. Co-sign converts opinion into the organisation's defensible posture.
- **Framework references absent.** Expectation statements in private vocabulary are harder to defend in audit than statements that cite NIST AI RMF, OWASP ML Top 10, MITRE ATLAS, or ISO/IEC 42001 where applicable.
- **Sector overlays missing where applicable.** Financial services, healthcare, education, critical infrastructure, employment automation carry sector-specific literacy floors that stack on Article 4. Omitting them is a sector-regulatory compliance gap.
- **The drill run only once a year.** Annual cadence lets material change go unaddressed for months. Quarterly plus event-driven is the discipline.
- **Overwriting prior cycles' packs.** Audit trails require point-in-time views. Overwriting destroys the evidence that would answer "what did we know and when?"
- **Jurisdictional scope treated as static.** New legal entities, acquisitions, or new EU-market exposure change scope. The Step-1 scope confirmation is in every quarterly run for a reason.
- **"Sufficient" used without an operable definition.** Article 4's text requires an expectation calibrated to role. Tier-level expectation statements are what make "sufficient" operable.
- **Exposure to EU market unclear.** "Providers and deployers" scope needs to be confirmed, not assumed. Some organisations are deployers in the EU market indirectly; the Step-1 confirmation names exactly which entities and which flows.
- **Only employees in scope, missing agents / subprocessors.** "Persons dealing with the operation and use of AI systems on their behalf" is broader than employment. Agents, subprocessors, and vendor staff using the organisation's AI on behalf are in scope.

### 5.1 Stretch — the regulator-drill

Before the pack goes to GC/Legal for sufficiency sign-off, the Lead runs a 30-minute drill with a trusted peer or mentor acting as a regulator:

- Opens the pack and asks: "which entities are in scope, under what legal basis?"
- Asks: "which role tier has the thinnest coverage, and why?"
- Asks: "show me the T4 sector overlay — what sector-regulatory floor stacks on Article 4, and how does it change expectations?"
- Asks: "what is the audit trail for a point-in-time query from two quarters ago?"

Each question surfaces one or two edits. Patterns that recur across drills (contractor scope gaps, stale materials, thin denominator data) are structural fixes that feed the next-cycle drill design.

## 6. References

- **Learning material (local):**
  - [mod-101 — Role and the Org-Wide Enablement Operating Model](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-101-role-and-the-org-wide-enablement-operating-model) — the dedicated module this exercise sits inside.
  - [Exercise 01 — The One-Page Role Scope Contract](../exercise-01-the-one-page-role-scope-contract/SOLUTION.md) — the Lead's scope claim on Article 4 as a floor the role owns.
  - [Exercise 02 — AI CoE Operating Model Choice & Rationale](../exercise-02-ai-coe-operating-model-choice-rationale/SOLUTION.md) — the operating model whose hub is the Article 4 accountable owner.
  - [Exercise 03 — Handoff Map with Adjacent Roles](../exercise-03-handoff-map-with-adjacent-roles/SOLUTION.md) — the CPO / L&D and CRO handoffs that produce the drill's telemetry and integration.
  - [Exercise 05 — 90-Day Entry Plan](../exercise-05-90-day-entry-plan/SOLUTION.md) — the entry plan whose Day-75 milestone is the first baseline run of this drill.
  - [mod-104 — Training Programs and AI Literacy Curriculum](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-104-training-programs-and-ai-literacy-curriculum) — the curriculum that the drill measures. The role-tier expectations feed back into module design.
  - [mod-108 — Industry and Regulatory Flavours of Enablement](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-108-industry-and-regulatory-flavours-of-enablement) — the sector overlays that stack on Article 4 for regulated BUs.
  - [mod-110 — Commissioning Internal AI Tools and Custom Agents](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-110-commissioning-internal-ai-tools-and-custom-agents) — the commissioning literacy T5 expects.
- **Official standards and frameworks:**
  - [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — the govern-map-measure-manage framework the expectation statements reference.
  - [OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/) — the threat vocabulary T6 and T7 expectations reference.
  - [MITRE ATLAS](https://atlas.mitre.org/) — the adversarial-technique context T6 and T7 expectations reference.
