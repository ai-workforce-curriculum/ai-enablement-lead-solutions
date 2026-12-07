# Exercise 01 — The One-Page Role Scope Contract — Reference Solution

> Module: `mod-101-role-and-the-org-wide-enablement-operating-model`
> Exercise type: design / worked example
> Exercise brief: [`lessons/mod-101-role-and-the-org-wide-enablement-operating-model/exercises/exercise-01-the-one-page-role-scope-contract.md`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/blob/main/lessons/mod-101-role-and-the-org-wide-enablement-operating-model/exercises/exercise-01-the-one-page-role-scope-contract.md) (in the learning repo)

## 1. Solution overview

The deliverable is a **one-page role scope contract** that the AI Enablement Lead negotiates with their hiring manager, exec sponsor, and the heads-of-function whose scope overlaps theirs (CIO/CTO, CISO, Chief Data Officer, Chief People Officer, General Counsel, Chief Risk Officer, Head of Procurement). The contract fits on a single page so it can be read by the sponsor in one sitting and pinned to the Lead's intake page as the public statement of what the role does and — equally — what it does not.

The contract is **not** a job description, a roadmap, an OKR set, or a RACI. Those are downstream artifacts and they rot quickly. The contract is the durable statement of role altitude, decision rights, and partnership boundaries. Changes to it are negotiated events, not quiet edits.

Posture checks this solution encodes:

- **One page, no appendices.** A scope statement that needs appendices is a scope statement no one will reread. Push supporting material to linked artifacts (the service catalog, the governance charter, the policy register); keep the contract itself at single-page altitude.
- **Role-name addressing throughout.** Every counterparty is named by role (CISO, General Counsel), not by person. The contract survives a re-org; the specific individuals in each role rotate without the artifact being rewritten.
- **What the role is NOT is as long as what it is.** Enablement roles are magnets for adjacent work ("could you also run the model-hosting platform? the data quality program? the red-team function?"). An explicit *not-in-scope* list is the Lead's primary defence against silent scope creep.
- **Decision rights are DACI-named per domain.** Driver, Approver, Contributor, Informed. The Lead is Driver on a small list; Approver on an even smaller one; Contributor on a long list; Informed on most things. Being honest about which is which is what lets other functions co-operate rather than route around.
- **The regulatory floor is anchored, not re-invented.** EU AI Act Article 4 (AI literacy obligation applicable 2 February 2025 for providers and deployers in the EU market) is named as a floor the Lead owns on behalf of the organisation, not as a scope the Lead negotiates down. Sector-regulatory floors (if any) are named the same way.
- **Framework posture is declared.** NIST AI RMF (govern-map-measure-manage) is named as the Lead's governance reference; ISO/IEC 42001 is named if the organisation is pursuing or maintaining it; sector frameworks are named where relevant.
- **Escalation path is explicit.** One line names the exec sponsor who ratifies scope changes, the governance body that reviews cross-function disputes, and the time-to-decision for each.
- **The contract is dated, versioned, and has a review cadence.** Scope drift happens quietly; an undated contract has already drifted.

## 2. Implementation — worked answer (`role-scope-contract.md`)

### 2.1 Scope and audience

The contract is a single-page markdown artifact, authored by the AI Enablement Lead, co-signed by the exec sponsor, acknowledged by the named heads-of-function, and published on the CoE landing page. It is the first link in the Lead's onboarding packet for any new senior stakeholder.

Audience, in order of importance:

1. The exec sponsor (the person who ratifies scope changes).
2. The heads-of-function whose scope overlaps (CISO, CDO, CIO/CTO, CPO, GC, CRO, Procurement).
3. The Lead's own team and the CoE's partner functions.
4. New hires joining the CoE or any adjacent function during onboarding.
5. Auditors, regulators, and board readers who want a single-page understanding of what the Lead owns.

### 2.2 The one-page template

```markdown
AI Enablement Lead — Role Scope Contract
Version:         <!-- org-specific: e.g., v1.2 effective 2026-01-15 -->
Owner:           AI Enablement Lead (this role)
Sponsor:         <!-- org-specific: named exec sponsor role, e.g., Chief Digital Officer -->
Co-signed by:    CISO · CDO · CIO/CTO · CPO · GC · CRO · Head of Procurement
Next review:     Quarterly; or on named trigger (re-org, regulation change, incident)

## Mandate (one sentence)
Build and run the organisation's AI enablement operating model so staff can
adopt AI tools safely, at the literacy floor regulators and policy require,
and so AI outcomes are measured, governed, and improved at the organisation
scope — not just the pilot scope.

## In-scope — the five things this role owns
1. **Organisation-wide AI policy** co-authored with Legal, Security, Privacy,
   and the business. Driver.
2. **AI literacy curriculum** sized to EU AI Act Article 4 (and any sector
   floor) — role-tier content, delivery, and completion tracking. Driver.
3. **Tool rollout and consolidation** — selection rubric, pilot gating,
   lifecycle governance, kill criteria. Driver.
4. **Enablement scorecard and executive reporting** — adoption, sustained
   usage, safety, ROI bound, non-regression floors. Driver.
5. **Champion network and change management** — a cross-BU practitioner
   layer that extends CoE reach beyond staffed capacity. Driver.

## Out-of-scope — what this role does NOT own
- **Model hosting, inference infrastructure, MLOps platforms.** Owned by
  Applied AI Engineering / Platform Engineering.
- **Legal review, privacy impact assessments, security assurance as
  sign-offs.** Owned by Legal/privacy and Security. Enablement provides
  inputs; the sign-off is theirs.
- **Data engineering, ETL, data-quality remediation.** Owned by the data
  platform function under the CDO.
- **Vendor contracting and PO issuance.** Owned by Procurement. Enablement
  provides the vendor-vetting rubric and the recommendation; the contract
  is Procurement's.
- **Model development, fine-tuning, red-teaming of models in production.**
  Owned by Applied AI Engineering (and, for red-teaming, Security).
- **HR performance management, headcount actions, compensation.** Owned by
  the CPO. Enablement reports people-sentiment signals; it does not act on
  individual-level people data.
- **AI incident response triage and forensics.** Owned by Security's
  incident response. Enablement runs the rollback playbook for
  enablement-side artifacts (policy, curriculum, tool access) under
  Security's incident command.

## Decision rights (DACI by domain)
| Domain | CoE | CISO | CDO | CIO/CTO | GC | CPO | Procurement | CRO |
|---|---|---|---|---|---|---|---|---|
| AI Acceptable-Use Policy | D | A | A | C | A | C | I | A |
| Tool vetting rubric | D | C | C | C | C | I | C | C |
| Tool purchase decision | C | C | C | C | C | I | D | C |
| Literacy floor / curriculum | D | C | C | I | C | A | I | I |
| Enablement scorecard | D | C | C | I | I | C | I | C |
| Model hosting platform | I | C | C | D | I | I | I | I |
| Privacy impact assessment | C | C | C | I | D | I | I | I |
| Security assurance sign-off | C | D | C | C | I | I | I | C |
| Incident response command | C | D | I | C | C | I | I | C |
| Enablement-side rollback | D | C | C | C | I | I | I | I |

D = Driver · A = Approver · C = Contributor · I = Informed.

## Regulatory floor and framework anchors
- **EU AI Act Article 4 (AI literacy)** — applicable 2 February 2025 for
  providers and deployers placing AI systems on or using them in the EU
  market. This role owns the organisation-wide measure to meet the
  "sufficient level of AI literacy" requirement.
- **Sector-regulatory floors** — <!-- org-specific: e.g., FINRA/SEC AI
  guidance for financial services, HHS/HIPAA for healthcare, PRA/FCA for
  UK financial services, etc. --> This role tracks these floors as an
  input to the curriculum and policy; sector-specific interpretation is
  Legal/compliance's call.
- **Framework posture** — this role uses NIST AI RMF (govern-map-measure-
  manage) as the governance reference and ISO/IEC 42001 as the management-
  system reference where the organisation has adopted or is adopting it.
  Threat context is anchored to OWASP ML Top 10 and MITRE ATLAS.

## Escalation path
- Scope-change proposals go to the named sponsor for ratification;
  decision SLA ≤ 10 business days.
- Cross-function scope disputes go to the governance council
  (standing members: this role, CISO, CDO, GC, CPO, Procurement);
  decision SLA ≤ 15 business days.
- Material incidents and regulatory inquiries go through Security's
  incident command; enablement contributes rollback of enablement-side
  artifacts only.

## What triggers a contract revision
- Re-org that changes any co-signer's scope.
- A new regulation that moves the literacy floor or adds a new obligation
  the role must own.
- An incident post-mortem whose corrective actions require a scope change.
- A quarterly review that finds the in-scope / out-of-scope lists no
  longer match reality.

## Signatures
- AI Enablement Lead:     <!-- org-specific: name, date -->
- Exec sponsor:           <!-- org-specific: name, date -->
- CISO · CDO · CIO/CTO · CPO · GC · CRO · Procurement — acknowledged.
```

### 2.3 Worked example — the five in-scope items, expanded in speaker-notes

For each in-scope item, the Lead carries a one-paragraph expansion ready for the exec sponsor conversation. These do not appear on the one-page artifact; they are the Lead's speaker-notes.

1. **Organisation-wide AI policy.** The Lead co-authors the policy with Legal, Security, Privacy, and representative business voices. The Lead is Driver on the drafting cadence and on the co-authoring process; Legal is Approver on the legal language; Security and Privacy are Approver on the control claims; the business voices are Contributor. The signed policy is a product the Lead maintains on a published review cadence (see mod-103).
2. **AI literacy curriculum.** The Lead is Driver on the role-tier curriculum design, the delivery plan, and the completion tracking. CPO is Approver on anything that intersects mandatory training requirements. The curriculum is sized to meet EU AI Act Article 4 (and any sector floor) for the role tiers with a disclosure-eligible operator footprint; the Lead owns the floor-compliance evidence for internal audit (see mod-104).
3. **Tool rollout and consolidation.** The Lead is Driver on the selection rubric, the pilot gating, the lifecycle criteria, and the kill criteria. Procurement is Driver on the purchase; Security and Legal are Approver on the vetting; the business is the requester and Contributor on evaluation (see mod-102).
4. **Enablement scorecard and executive reporting.** The Lead is Driver on the scorecard definition, the measurement cadence, and the executive review format. Functions whose outcomes feed the scorecard (safety, cost, compliance, talent sentiment) are Contributor and own their own feeder data (see mod-106).
5. **Champion network and change management.** The Lead is Driver on the champion charter, the recruiting cadence, the CoP rhythm, and the practitioner-field feedback loop. Business-unit heads are Contributor and own the champions' time allocation (see mod-105 and mod-111 exercise-04).

### 2.4 Decision rationale — why this shape, not another

- **Why one page, not a charter.** Charters get written, filed, and never reread. A one-page scope contract that fits on an exec sponsor's screen without scrolling is reread every time scope creep shows up. The constraint is the discipline.
- **Why role-name addressing, not names.** People rotate on 18-36 month timescales in exec functions. A contract named to individuals rots on the first rotation. Role-name addressing makes the contract durable to re-orgs.
- **Why a symmetric "not in scope" list.** The Lead's single most common failure mode is accumulating adjacent work that does not fit the role's staffing or expertise. An explicit out-of-scope list is the negotiating anchor. "We agreed this was out of scope; if that has changed, let's revisit the contract and the sponsor."
- **Why DACI, not RACI.** DACI (Driver, Approver, Contributor, Informed) collapses R and A into a single approval right and names the Driver as the role that owns moving the decision forward. For cross-function enablement work, Driver is the right altitude for the Lead and for Procurement, Security, and Legal on their respective domains. RACI's distinction between R and A is lower-value at this altitude and introduces ambiguity.
- **Why Article 4 is named as a floor, not as scope to negotiate.** The EU AI Act's literacy obligation is a legal floor for any provider or deployer in the EU market — it is not a discretionary program the Lead can scale down. Naming it as a floor means the Lead's scope conversations never revisit whether the role owns compliance evidence for Article 4; they revisit only how to deliver it.
- **Why the framework anchors (NIST AI RMF, ISO/IEC 42001, OWASP ML Top 10, MITRE ATLAS) are named on the one page.** Co-signers who come from Security, Risk, and Legal anchor faster when they see the framework references they already use. This is a legibility move, not a theology move.
- **Why the escalation path has SLAs.** A scope-change proposal with no SLA sits. A dispute with no SLA festers. SLAs are the mechanism that makes the contract live.
- **Why the review cadence is quarterly + trigger-based, not annual.** Enablement scope moves faster than annual. Trigger-based review (re-org, new regulation, incident) catches the specific events that re-shape scope; quarterly review catches the drift between them.
- **Why signatures are co-signed and acknowledged, not just manager-signed.** A scope contract that only the Lead's manager has seen does not survive first contact with the CISO or GC. Acknowledgement from the full co-signer set converts the contract from one person's opinion into a published interlock.

## 3. Validation steps

1. **Fits on one page** — the scope contract renders on a single standard page without scrolling or shrinking.
2. **Mandate stated in one sentence** naming "organisation scope" (not pilot) and naming both safety and outcome measurement.
3. **Five in-scope items named**, each with a DACI Driver assignment on the Lead and a linked downstream module where the detailed work lives.
4. **Out-of-scope list has ≥ 7 items** covering model hosting, legal/privacy/security sign-offs, data engineering, procurement execution, model development, HR actions, and incident response command.
5. **DACI matrix covers ≥ 10 cross-function domains** with the Lead's role stated for each.
6. **EU AI Act Article 4 named** as a floor applicable 2 February 2025 for providers and deployers in the EU market.
7. **Sector-regulatory floor tagged** with `<!-- org-specific -->` where organisation-specific.
8. **Framework anchors named** — NIST AI RMF, ISO/IEC 42001 (conditional), OWASP ML Top 10, MITRE ATLAS.
9. **Escalation path has explicit SLAs** for scope-change proposals and cross-function disputes.
10. **Revision triggers named** (re-org, new regulation, incident, quarterly drift).
11. **Co-signer list named by role** covering the seven heads-of-function.
12. **Version and date fields present**; the artifact is explicitly versioned.
13. **`org-specific` tags** on sponsor role name, sector-regulatory specifics, and effective-date values.
14. **Speaker-notes expansion** for each in-scope item references the downstream module where its detail lives.

## 4. Rubric / review checklist

| # | Criterion | Weight | Fail state |
|---|---|---|---|
| R1 | Fits on one page (single-screen render) | 5 | Multi-page; overflow. |
| R2 | Mandate stated in one sentence naming organisation scope | 5 | Mandate missing or pilot-scoped. |
| R3 | Five in-scope items, each with a DACI Driver on the Lead and linked module | 15 | Fewer items or missing Driver / link. |
| R4 | Out-of-scope list ≥ 7 items covering the common adjacency magnets | 15 | Fewer items or missing a named adjacency. |
| R5 | DACI matrix ≥ 10 domains covering CoE's role per counterparty | 15 | Matrix thin or ambiguous. |
| R6 | EU AI Act Article 4 named as a floor with applicability date | 10 | Article 4 absent or framed as discretionary. |
| R7 | Framework anchors named (NIST AI RMF; ISO/IEC 42001 conditional; OWASP ML Top 10; MITRE ATLAS) | 5 | Any anchor missing. |
| R8 | Escalation path with SLAs for scope and disputes | 10 | No SLA or no escalation path. |
| R9 | Revision triggers named (≥ 4 triggers) | 5 | Fewer triggers or no quarterly cadence. |
| R10 | Co-signer list by role (seven heads-of-function) | 5 | Co-signers absent or named to individuals only. |
| R11 | Version / date / effective-date fields | 3 | Undated artifact. |
| R12 | Decision rationale names why this shape | 5 | Rationale absent or generic. |
| R13 | `org-specific` tags on sponsor role, sector specifics, effective dates | 2 | Unmarked specifics. |

**Pass threshold:** ≥ 85/100 and no R3 / R4 / R5 / R6 fail. R3 (in-scope with Drivers) and R4 (explicit out-of-scope) are the two halves of scope; R5 (DACI across functions) is what lets the contract survive cross-function conflict; R6 (Article 4 floor) is the one obligation the Lead cannot negotiate down and the single most common missing element in draft contracts.

## 5. Common mistakes

- **No out-of-scope list.** The most common failure. Without an explicit *not* list, the role accumulates adjacent work until the Lead cannot staff any of their nominal in-scope items to competence. The out-of-scope list is the defence; it is not optional.
- **In-scope list of ten or twelve items.** If the Lead is Driver on ten things, the Lead is Driver on none of them. Five is the right altitude; the five map to the downstream modules (102 tools, 103 policy, 104 literacy, 105 champions, 106 scorecard) with a Driver each.
- **DACI matrix with CoE as Driver on everything.** Reads as empire-building and is operationally false — Procurement drives procurement, Security drives security assurance, CDO drives data. A matrix where CoE is Driver on only the five enablement-specific domains is the honest matrix.
- **Named to individuals, not roles.** First re-org kills this contract. Role-name addressing is the durability control.
- **EU AI Act Article 4 missing, or framed as "aspirational".** Article 4 is a regulatory floor for any provider or deployer in the EU market, applicable 2 February 2025. Treating it as discretionary is a compliance failure the Lead will own in the next audit.
- **No sector-regulatory floor field at all.** Some organisations have no sector floor beyond the general regime; most regulated sectors have one. An explicit field — even if marked "none applicable in current jurisdictions" — is the control against a missed obligation.
- **No escalation SLAs.** A scope-change proposal with no decision clock sits in the sponsor's inbox for months while scope drifts under the Lead's feet. SLAs are the mechanism that makes the contract live.
- **Quiet edits to the in-scope / out-of-scope lists.** The contract's authority comes from co-signer acknowledgement. Edits to it without re-acknowledgement are not binding; counterparties will not honour them when scope creep shows up.
- **Appendices.** A one-page contract with appendices is not a one-page contract. Push supporting detail to the linked downstream artifacts (service catalog, policy register, scorecard) and keep the contract single-page.
- **No framework anchors.** Readers from Security, Risk, Legal anchor on frameworks they already use. A contract that does not cite NIST AI RMF, ISO/IEC 42001 (where applicable), OWASP ML Top 10, or MITRE ATLAS has to earn trust fresh with each reader; a contract that does cite them inherits the frame's credibility.
- **Mandate framed to pilot scope.** "Run AI pilots" is a pilot-scoped mandate. "Build and run the org-wide enablement operating model" is the actual role. Pilot-scoped mandates do not survive the move from a pilot team to a standing CoE.
- **Co-signers include only the Lead's manager.** The co-signer set is the interlock; a scope contract no cross-function head has acknowledged is a scope contract the first cross-function dispute will unravel.
- **Undated and unversioned.** Scope drifts quietly; without versioning, the Lead cannot tell when it drifted, what changed, or what the counterparties agreed to. The version + effective-date + next-review fields are the audit trail.

### 5.1 Stretch — the hostile-read drill

Before the contract goes to the exec sponsor for ratification, the Lead runs it through a hostile-read drill. A trusted peer reads it in sequence as:

- The CISO reading it as if they did not trust the Lead to respect security's sign-off authority.
- The GC reading it as if they did not trust the Lead to respect legal privilege and Legal's approval authority.
- The CDO reading it as if they did not trust the Lead to respect data-platform ownership.
- A regulator reading it after an incident, asking: "did this role have the mandate and authority to prevent this?"

Each reading produces one or two edits. Patterns that recur across readings (ambiguous DACI, missing out-of-scope item, mandate stated too narrowly) get fixed before ratification. The drill is a 30-minute exercise; it catches more than any solo re-read.

## 6. References

- **Learning material (local):**
  - [mod-101 — Role and the Org-Wide Enablement Operating Model](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-101-role-and-the-org-wide-enablement-operating-model) — the dedicated module this exercise sits inside.
  - [Exercise 02 — AI CoE Operating Model Choice & Rationale](../exercise-02-ai-coe-operating-model-choice-rationale/SOLUTION.md) — the operating-model choice this contract instantiates.
  - [Exercise 03 — Handoff Map with Adjacent Roles](../exercise-03-handoff-map-with-adjacent-roles/SOLUTION.md) — the counterparty-handoff detail the DACI matrix compresses to one line per domain.
  - [Exercise 04 — EU AI Act Article 4 Literacy Floor Drill](../exercise-04-eu-ai-act-article-4-literacy-floor-drill/SOLUTION.md) — the drill against the literacy floor this contract names.
  - [Exercise 05 — 90-Day Entry Plan](../exercise-05-90-day-entry-plan/SOLUTION.md) — the entry plan this contract is the week-two deliverable for.
  - [mod-102 — Selecting and Rolling Out AI Tools](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-102-selecting-and-rolling-out-ai-tools) — where the tooling in-scope item's detail lives.
  - [mod-103 — Policy Co-Authoring with Governance](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-103-policy-co-authoring-with-governance) — where the policy in-scope item's detail lives.
  - [mod-104 — Training Programs and AI Literacy Curriculum](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-104-training-programs-and-ai-literacy-curriculum) — where the literacy in-scope item's detail lives.
  - [mod-105 — Champion Networks and Change Management](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-105-champion-networks-and-change-management) — where the champion-network in-scope item's detail lives.
  - [mod-106 — Outcome Measurement and Executive Reporting](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-106-outcome-measurement-and-executive-reporting) — where the scorecard in-scope item's detail lives.
  - [mod-108 — Industry and Regulatory Flavours of Enablement](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-108-industry-and-regulatory-flavours-of-enablement) — where the sector-regulatory floor in the contract gets its detail.
  - [mod-109 — AI Incident Response and Enablement-Side Rollback](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-109-ai-incident-response-and-enablement-side-rollback) — the posture that justifies the out-of-scope framing for incident command and the in-scope framing for enablement-side rollback.
  - [mod-111 — AI CoE Operations, Vendor Management, and Cross-Functional Leadership](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-111-ai-coe-operations-vendor-management-and-cross-functional-leadership) — the CoE service catalog that lives under the Driver claim on operating-model work.
- **Official standards and frameworks:**
  - [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — the governance reference named in the contract.
  - [OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/) — the threat-posture reference named in the contract.
  - [MITRE ATLAS](https://atlas.mitre.org/) — the adversarial-technique reference named in the contract.
