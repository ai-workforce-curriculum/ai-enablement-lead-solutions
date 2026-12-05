# Exercise 02 — AI CoE Operating Model Choice & Rationale — Reference Solution

> Module: `mod-101-role-and-the-org-wide-enablement-operating-model`
> Exercise type: design / worked example
> Exercise brief: [`lessons/mod-101-role-and-the-org-wide-enablement-operating-model/exercises/exercise-02-ai-coe-operating-model-choice-rationale.md`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/blob/main/lessons/mod-101-role-and-the-org-wide-enablement-operating-model/exercises/exercise-02-ai-coe-operating-model-choice-rationale.md) (in the learning repo)

## 1. Solution overview

The deliverable is a **written operating-model choice** for the AI Center of Excellence (CoE), with the rationale that would survive a skeptical exec-sponsor read. The Lead picks one of four canonical shapes (centralised, hub-and-spoke / federated, embedded, communities-of-practice-only), names *why this shape for this organisation*, names what the chosen shape does badly and how the Lead will compensate, and names the triggers that would cause the organisation to switch shapes later.

The artifact is **not** a vendor architecture diagram, an org chart, or a roadmap. It is the decision memo that sits behind the Lead's scope contract (exercise-01) and the handoff map (exercise-03) and justifies why the CoE is staffed and routed the way it is.

Posture checks this solution encodes:

- **Pick one shape and defend it.** The failure mode is to list four shapes neutrally and never pick. Executives read non-committal memos as un-ready-for-the-role.
- **The choice is driven by three variables, not by taste.** Organisational scale and dispersion; regulatory load and risk posture; existing operating-model norms (how the organisation already runs cross-function programs — Finance, Security, Data). A shape that fights the organisation's existing operating norms will lose that fight.
- **Name the shape's weaknesses, not just its strengths.** A memo that lists only the chosen shape's upside reads as advocacy, not analysis. The memo is more persuasive when it names what the chosen shape does poorly and how the Lead will compensate.
- **Role-name addressing throughout.** The operating-model memo survives re-orgs; the specific individuals in each role rotate without the artifact being rewritten.
- **Framework-anchored posture.** NIST AI RMF (govern-map-measure-manage) is referenced as the governance posture the operating model must support, regardless of shape. ISO/IEC 42001 is referenced when the organisation has adopted it or is adopting it.
- **Regulatory floor named.** EU AI Act Article 4 (applicable 2 February 2025) imposes a literacy obligation on providers and deployers in the EU market; the operating model must deliver that floor regardless of shape. The memo names which shape delivers Article 4 fastest at the organisation's scale.
- **Transition triggers named.** No operating-model choice is permanent; the memo names the specific events that would cause a shape change (scale shift, new regulation, incident pattern, merger or spin-off).
- **Honest about what the Lead cannot test.** Operating-model choice is informed by evidence but is ultimately a bet. The memo names what evidence would have strengthened the choice and could not be gathered at decision time.

## 2. Implementation — worked answer (`ai-coe-operating-model-choice.md`)

### 2.1 Scope and framing

The memo is a 4-6 page markdown artifact, authored by the AI Enablement Lead, co-reviewed by the exec sponsor and the heads-of-function whose scope will interlock with the CoE. The artifact is the sponsor's primary reference when exec-level questions about CoE staffing, routing, and interlock come up.

Audience, in order of importance:

1. The exec sponsor who ratifies the choice.
2. Heads-of-function who will route work to the CoE (CISO, CDO, CIO/CTO, CPO, GC, Procurement).
3. The Lead's own team as they execute against the chosen shape.
4. New senior stakeholders onboarded into any adjacent function during the first 12-24 months after ratification.

### 2.2 The four canonical shapes

Every operating-model memo at this scale lands on a variant of one of four shapes. Naming the shape vocabulary up front lets the memo be read quickly by sponsors who have seen similar choices in other functions (Security CoEs, Data CoEs, Design CoEs, Agile CoEs).

| Shape | What it is | Where it fits |
|---|---|---|
| **A. Centralised CoE** | A single team of ≥ 5-8 practitioners owns all AI enablement work: policy, literacy, tooling, measurement, champion-network coordination. Business units (BUs) consume services from the central team. | Smaller orgs (< ~2,000 people); orgs with a single regulatory footprint; orgs that already run Security or Data centrally. |
| **B. Hub-and-spoke (federated)** | A smaller central hub (3-5 people) owns policy, measurement, and the champion-charter; "spokes" (one or two AI enablement partners per BU or region) are solid-line to the BU and dotted-line to the hub. | Mid-to-large orgs (~2,000-20,000 people); orgs with multiple regulatory footprints or multiple sector lines of business; orgs that already run Finance or L&D federally. |
| **C. Embedded** | No central team; AI enablement is an explicit responsibility of people embedded in each BU's leadership or Operations function. A standing coordination forum harmonises across BUs. | Very large orgs with strong BU autonomy; orgs where a central team would be structurally rejected; orgs with very different sector flavours per BU. |
| **D. Communities-of-practice-only (CoP-only)** | No formal team; a cross-BU champion network self-organises with light coordination from an existing function (typically L&D, Digital, or Innovation). | Pre-standing-CoE stage; orgs where leadership has not yet committed headcount; orgs where AI enablement is still exploratory. |

### 2.3 Decision frame — three variables, in order

The chosen shape is a function of three variables. Memos that lead with taste (what the Lead did at their last company) lose; memos that lead with these three variables land.

**V1. Organisational scale and dispersion.** Headcount, number of BUs, geographic and regulatory jurisdictions, cross-BU employee mobility. A shape that works at 500 people with one BU does not work at 20,000 people across six BUs and four jurisdictions.

**V2. Regulatory load and risk posture.** Number of regulatory floors the organisation operates under; the appetite for a single accountable owner per floor; the audit history (has the organisation been found to lack a single accountable owner on a prior topic?). Shapes that distribute accountability (C, D) are harder to defend in a regulator conversation that asks "who owns AI literacy evidence for this jurisdiction?"

**V3. Existing operating-model norms.** How the organisation already runs cross-function programs — Security, Data, Finance, L&D, Design. An AI CoE that chooses a shape in tension with the dominant norm will spend its first year fighting the norm rather than running the program. If Security is centralised, a centralised AI CoE reads as normal; if Finance is federated, a federated AI CoE reads as normal.

V1 sets the feasible shapes; V2 sets the preferred shapes within the feasible set; V3 tie-breaks.

### 2.4 Worked choice — archetype org

**Archetype:** ~3,500 employees, three BUs (regulated services, consumer, platform), two primary jurisdictions (EU and a non-EU home jurisdiction), under one regulatory floor (sector-specific) plus the EU AI Act. The organisation runs Security centrally and Finance federally. L&D is centrally charter-ed with BU-embedded partners. Current AI maturity: eleven tools across BUs with no central acceptable-use policy; audit flagged the lack of a single accountable owner as a finding in the current fiscal year. <!-- org-specific: replace scope, counts, jurisdictions, and audit findings with the organisation's actuals -->

**Variables:**

- V1 (scale and dispersion): mid-sized, multi-BU, multi-jurisdictional — rules out pure centralised (A) for literacy delivery across BUs and jurisdictions, and rules out CoP-only (D) given regulatory load.
- V2 (regulatory load and risk): one sector floor + EU AI Act Article 4 + an open audit finding requiring a single accountable owner — rules out embedded (C) because distributing accountability is what the audit finding warned against.
- V3 (existing norms): Security centralised, Finance federated, L&D hybrid — the organisation reads hub-and-spoke shapes as normal.

**Chosen shape: B — Hub-and-spoke (federated).** A hub of 4 people (AI Enablement Lead, Governance Partner embed, Measurement Analyst, Enablement Operations Analyst) plus one AI Enablement Partner per BU (3 spokes), solid-line to BU heads-of and dotted-line to the hub. Total initial staffing: 7 people across hub + spokes.

The hub owns: the AI Acceptable-Use Policy, the literacy curriculum design, the scorecard and executive reporting, the vendor-vetting rubric, the champion-network charter, and the single accountable-owner role for Article 4 evidence and the sector floor.

The spokes own: adaptation of the curriculum to BU-specific context, local-context tool-advisory consultations, BU-specific champion recruitment and support, BU-level scorecard feeder data, and change-management for BU-local rollouts.

### 2.5 What the chosen shape does poorly — and compensation

Every shape has weaknesses. Naming them improves the memo's credibility and prevents the sponsor's skeptical reads from blindsiding the Lead.

| Weakness of hub-and-spoke | How the Lead compensates |
|---|---|
| Spokes drift to their BU's local optima; cross-BU coherence erodes. | Standing weekly spoke+hub stand-up (30 min); quarterly spoke rotation to the hub on a 2-week secondment. Spoke performance reviews are co-signed by the hub and the BU. |
| The single accountable-owner on Article 4 (the Lead) can become a bottleneck for literacy-evidence reviews. | Delegate literacy-evidence sign-off per BU to the Governance Partner embed; the Lead signs the organisation-level aggregation only. |
| Hub-vs-spoke tension on who drives BU-local rollouts. | The hub is Driver on cross-BU product (policy, curriculum, scorecard); the spoke is Driver on BU-local rollout (tool pilots in their BU, champion recruitment in their BU). Ambiguity is escalated to the governance council within 10 business days (per exercise-01 contract). |
| Variable spoke quality across BUs. | Shared spoke on-boarding (first 6 weeks run from the hub); quarterly spoke calibration; shared tooling and templates to reduce the variance a weaker spoke introduces. |
| Harder to defend "one voice to regulators" than a centralised model would be. | The hub is the named regulatory interface; spokes feed inputs. Regulatory correspondence is hub-only. |

### 2.6 What was *not* chosen, and why

- **Centralised (A).** Delivers Article 4 evidence cleanly but cannot deliver BU-specific literacy or change management at the organisation's dispersion. Would have required the central team to be larger than the hub-and-spoke total staffing without producing better outcomes.
- **Embedded (C).** Attractive given BU autonomy but fails V2 — the open audit finding explicitly requires a single accountable owner for AI governance, and embedded shapes distribute that accountability by design. Would have forced the Lead to spend political capital re-centralising under a different name.
- **CoP-only (D).** Appropriate for pre-standing-CoE stages. The organisation has moved past that stage; the audit finding and the regulatory floor both require a staffed owner.

### 2.7 Transition triggers — what would cause the shape to change

The chosen shape is right for the organisation *at current scale, load, and norms*. Specific named events would cause the Lead to re-open the operating-model choice:

- **Scale trigger:** headcount doubles, a new major BU is added, or the organisation enters a third regulatory jurisdiction. Move probably toward a larger hub (B+) or add regional sub-hubs.
- **Regulatory trigger:** a new sector-specific AI regulation lands with its own named-accountable-owner requirement (e.g., a sector-specific "AI officer" role). The Lead evaluates whether the officer sits in the hub (B unchanged) or in each BU's spoke (toward C).
- **Incident trigger:** a pattern of three or more incidents attributable to spoke-hub coordination failure. If the coordination failure is the root cause, move toward centralisation (A). If the coordination failure is a symptom of spokes being under-staffed, keep B and staff up.
- **Merger / spin-off trigger:** material M&A event that changes the number of BUs or the dispersion materially.
- **Operating-model norm trigger:** the organisation re-orgs Security to federated or Finance to centralised. The AI CoE's dominant norm shifts; the Lead evaluates whether to follow.

A trigger does not mandate a shape change; it mandates re-opening the memo. The decision to actually change is a sponsor ratification, not an operating-model housekeeping move.

### 2.8 Evidence the Lead could not get at decision time

Honest memos name what they could not verify. For this choice, missing evidence included:

- **Empirical adoption-rate comparison across shapes** at similar scale and sector — the published literature is thin and heavily case-study-based; the Lead cannot cite empirically-generalised findings. <!-- needs-research: cross-case evidence for AI CoE operating-model adoption outcomes by shape and scale -->
- **Internal benchmark against peer organisations** — the Lead has anecdotal input from three peer Leads at comparable orgs; this is not a representative sample.
- **Quantitative forecast of literacy-delivery throughput** per shape — the Lead's forecast is a reasoned projection from staffing and content-authoring rates, not a measured baseline.

Named weaknesses in the evidence base shift the sponsor's read from "the Lead has proven this is the right shape" to "the Lead has made a reasoned bet with named compensations." The latter is the honest ground.

### 2.9 Decision rationale — why this shape, not another

- **Why name the shape vocabulary (A/B/C/D) explicitly.** Sponsors and co-reviewers who have seen similar choices in Security, Data, or Finance anchor fast when the shape names are explicit. Inventing new vocabulary for the same four shapes wastes the reader's time and signals the Lead has not read the adjacent-function literature.
- **Why three variables, in order.** Scale sets feasibility; regulatory load sets preference; existing norms tie-break. Any other ordering (taste, prior-employer habit, vendor recommendation) is a worse predictor of which shape the organisation will actually sustain.
- **Why name the chosen shape's weaknesses.** The sponsor's skeptical read finds the weaknesses regardless. A memo that names them pre-empts the skeptical read and shifts the conversation from "is this right?" to "how are we going to address these?" — the conversation the Lead wants.
- **Why name the not-chosen shapes and why not.** "Why not A, C, D" is the half of the memo that converts advocacy into analysis. Sponsors re-read this section when they are worried; its presence or absence is a strong signal of rigour.
- **Why name transition triggers.** An operating-model memo without transition triggers reads as a one-way door. Naming the triggers makes it a reversible, revisitable decision — which lowers the stakes of ratifying it now.
- **Why name the evidence the Lead could not get.** The sponsor's skeptical read will ask "what don't we know?" A memo that names the gaps is more trustable than one that hides them; the gaps also become candidates for the Lead's year-one measurement work (feeds mod-106 scorecard).
- **Why the hub is the single regulatory interface, not the spokes.** Regulator conversations benefit from one voice; spokes feeding inputs to the hub is a cleaner interface than a regulator receiving three different BU-tinted messages from three spokes.
- **Why spoke performance reviews are co-signed.** Pure solid-line BU reporting creates spokes that drift to BU-local optima. Pure dotted-line hub reporting creates spokes the BU does not respect. Co-signed review keeps both accountabilities live.
- **Why Article 4 evidence is named explicitly.** Article 4 is the one obligation the operating-model choice must deliver regardless of shape; naming it in the memo converts it from a background fact into a scoring criterion the shape choice is accountable to.

## 3. Validation steps

1. **Four canonical shapes named** with a definition, a "where it fits" line, and a scale-range cue for each.
2. **Three decision variables named in order** (scale and dispersion; regulatory load and risk; existing operating-model norms).
3. **One shape chosen explicitly** with name, staffing count, hub-and-spoke roles enumerated.
4. **Variable analysis walks V1 → V2 → V3** with named rulings that remove or admit each candidate shape.
5. **Weaknesses of the chosen shape named** with a specific compensation move per weakness.
6. **What was not chosen is named** with a specific reason per unchosen shape.
7. **Transition triggers named** covering scale, regulation, incident, M&A, and operating-model norm shifts.
8. **Evidence the Lead could not get at decision time named** with `<!-- needs-research: ... -->` markers where the memo relies on gaps.
9. **EU AI Act Article 4 named** as a deliverable the shape must support, with the hub named as the accountable owner.
10. **Framework posture named** (NIST AI RMF; ISO/IEC 42001 where applicable).
11. **Audience named** in order of importance.
12. **`org-specific` tags** on scope numbers, jurisdictions, audit findings, BU names, and headcount.
13. **Decision rationale** names why this shape, not another; why the variables are ordered this way; why regulatory interface is hub-only; why spoke reviews are co-signed.

## 4. Rubric / review checklist

| # | Criterion | Weight | Fail state |
|---|---|---|---|
| R1 | Four canonical shapes named with definitions | 5 | Shape vocabulary missing or non-standard. |
| R2 | Three decision variables named in order | 10 | Variables absent or order unspecified. |
| R3 | One shape chosen explicitly with staffing detail | 15 | No pick, or pick without staffing. |
| R4 | Variable analysis walks V1 → V2 → V3 with rulings | 15 | Analysis absent or skips a variable. |
| R5 | Weaknesses of chosen shape named with compensations | 15 | Weaknesses absent, or named without compensations. |
| R6 | Why not the other three shapes | 10 | Unchosen shapes not addressed. |
| R7 | Transition triggers named (≥ 4 triggers) | 10 | Triggers absent or fewer than 4. |
| R8 | Evidence gaps named with `<!-- needs-research -->` where appropriate | 5 | No acknowledgement of evidence gaps. |
| R9 | Article 4 named as a deliverable with accountable owner | 10 | Article 4 absent or without an accountable owner. |
| R10 | Framework posture named (NIST AI RMF; ISO/IEC 42001 conditional) | 3 | Framework posture absent. |
| R11 | Decision rationale names why this shape, variable order, interface and review choices | 5 | Rationale thin. |
| R12 | `org-specific` tags on scope, jurisdictions, audit findings, BU names | 2 | Unmarked specifics. |

**Pass threshold:** ≥ 85/100 and no R3 / R4 / R5 / R9 fail. R3 (actually pick) and R4 (variable analysis) are the shape of the decision; R5 (weaknesses + compensations) is what converts advocacy into analysis; R9 (Article 4 accountable owner) is the regulatory floor the choice is accountable to.

## 5. Common mistakes

- **Listing four shapes neutrally and never picking.** The failure mode that sinks the memo. Sponsors read non-committal memos as un-ready; the memo must pick.
- **Picking the shape the Lead ran at their last company.** Last-company bias is the single most reliable predictor of a memo that will not land. The three-variable frame exists to defeat this bias.
- **Omitting the "why not" section for unchosen shapes.** Half the memo's rigour lives there. Without it, the memo reads as advocacy.
- **Naming weaknesses without compensations.** Introduces concern without resolving it; the sponsor reads this as the Lead flagging risk and leaving it on the sponsor's desk. Each weakness gets a specific compensation move.
- **No transition triggers.** Operating-model memos without triggers read as one-way doors. Triggers lower the stakes of ratifying and make the choice revisitable on real events, not politics.
- **Article 4 absent, or scope-shifted to "something someone else will think about".** Article 4 is one of the operating model's scoring criteria. Any shape that cannot deliver it is disqualified; naming the accountable owner is the control.
- **Shape chosen in tension with the organisation's existing norms.** A federated AI CoE at an organisation that runs everything centrally will fight the norm for a year. V3 (existing norms) is the tie-breaker; respecting it saves year-one political capital for the work that actually matters.
- **Scale-and-dispersion variable (V1) treated as "headcount only".** Dispersion — BU count, geographic footprint, regulatory jurisdictions — is as important as headcount. A 1,500-person company in one jurisdiction and a 1,500-person company in five jurisdictions are different V1 situations.
- **No evidence-gap section.** The sponsor's skeptical read asks "what don't we know?" A memo that names the gaps is trustable; one that hides them is not.
- **Named to individuals, not roles.** First re-org invalidates. Role-name addressing is the durability control.
- **Shape presented as permanent.** No operating-model choice is permanent. Naming triggers makes the memo honest about its half-life.
- **Memo too long.** More than 6 pages and the sponsor stops reading. The 4-6 page target is the discipline.
- **Vendor-recommendation driving the choice.** Vendors sell architecture that favours their stack. The operating-model choice is not a vendor-driven decision; a memo whose rationale leans on a vendor's reference implementation is a memo whose rationale will fail the sponsor's read.
- **No acknowledgement that peer-organisation evidence is anecdotal.** Three peer Leads are a sample of three. Honesty about the quality of the evidence base increases trust.

### 5.1 Stretch — the one-slide translation

The 4-6 page memo is for ratification. For the governance council quarterly, the Lead carries a one-slide translation:

- **Top of slide:** the chosen shape, in two words ("Hub and spoke").
- **Middle-left:** the three variables, each with a one-line ruling.
- **Middle-right:** the two or three transition triggers most likely to fire in the next 12 months.
- **Bottom:** the Article 4 accountable-owner commitment in one line.

The one-slide translation is what the council reads; the memo is what the sponsor refers back to when the council asks a follow-up. Both are the same decision at different altitudes.

## 6. References

- **Learning material (local):**
  - [mod-101 — Role and the Org-Wide Enablement Operating Model](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-101-role-and-the-org-wide-enablement-operating-model) — the dedicated module this exercise sits inside.
  - [Exercise 01 — The One-Page Role Scope Contract](../exercise-01-the-one-page-role-scope-contract/SOLUTION.md) — the scope contract that instantiates the chosen operating model's Driver claims.
  - [Exercise 03 — Handoff Map with Adjacent Roles](../exercise-03-handoff-map-with-adjacent-roles/SOLUTION.md) — the counterparty handoffs the chosen shape's hub and spokes execute.
  - [Exercise 04 — EU AI Act Article 4 Literacy Floor Drill](../exercise-04-eu-ai-act-article-4-literacy-floor-drill/SOLUTION.md) — the specific literacy drill the hub's Article 4 accountable-owner commitment is scored against.
  - [Exercise 05 — 90-Day Entry Plan](../exercise-05-90-day-entry-plan/SOLUTION.md) — the entry plan whose Day-45 milestone is the operating-model memo and its ratification.
  - [mod-106 — Outcome Measurement and Executive Reporting](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-106-outcome-measurement-and-executive-reporting) — the scorecard that measures whether the chosen shape is delivering.
  - [mod-108 — Industry and Regulatory Flavours of Enablement](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-108-industry-and-regulatory-flavours-of-enablement) — sector-regulatory context the V2 ruling relies on.
  - [mod-111 — AI CoE Operations, Vendor Management, and Cross-Functional Leadership](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-111-ai-coe-operations-vendor-management-and-cross-functional-leadership) — the service-catalog and operating-ritual detail the chosen shape runs on.
- **Official standards and frameworks:**
  - [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — the govern-map-measure-manage posture the operating model must support regardless of shape.
  - [OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/) — the threat-posture reference the hub carries into cross-function security conversations.
  - [MITRE ATLAS](https://atlas.mitre.org/) — the adversarial-technique reference the hub carries into cross-function security conversations.
