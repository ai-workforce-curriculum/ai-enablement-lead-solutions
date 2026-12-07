# Exercise 05 — 90-Day Entry Plan — Reference Solution

> Module: `mod-101-role-and-the-org-wide-enablement-operating-model`
> Exercise type: design / worked example
> Exercise brief: [`lessons/mod-101-role-and-the-org-wide-enablement-operating-model/exercises/exercise-05-90-day-entry-plan.md`](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/blob/main/lessons/mod-101-role-and-the-org-wide-enablement-operating-model/exercises/exercise-05-90-day-entry-plan.md) (in the learning repo)

## 1. Solution overview

The deliverable is a **90-day entry plan** the newly-appointed AI Enablement Lead executes in their first quarter in role. The plan is bounded, publishable to the exec sponsor on day 7, reviewable on day 30 / 60 / 90, and leaves behind a set of durable operating artifacts — a ratified scope contract, a ratified operating-model choice, a co-reviewed handoff map, a first-cycle literacy-floor drill — plus a measured baseline the Lead will carry into their first full year.

The plan is **not** a 12-month roadmap compressed, a to-do list, or a reading list. It is the deliberate sequence of listening, ratifying, and baselining that an incoming Lead needs to complete before they can credibly assert they understand the organisation they are now accountable to.

Posture checks this solution encodes:

- **Listening dominates the first 30 days.** A Lead who starts shipping in week two does not have the context to ship well. Listening is the deliverable.
- **Ratification dominates days 30-60.** The scope contract (exercise-01), the operating-model choice (exercise-02), and the handoff map (exercise-03) are the artifacts that bind the next 12 months. They have to be ratified early, before the Lead has accumulated political capital they could lose.
- **Baselining dominates days 60-90.** The first literacy-floor drill (exercise-04), the first scorecard baseline (mod-106), the first tool-portfolio inventory (mod-102), and the first policy-register state (mod-103) are the evidence the Lead carries into their first operating review.
- **The exec sponsor is present throughout.** The sponsor is not a milestone at day 90; the sponsor is a weekly interlock from day 7. Leads who save the sponsor for the "big presentation" find out on day 90 that the sponsor expected something different.
- **No major policy or tool decision in the first 30 days.** Scope drift and premature decisions are the two most common new-Lead failure modes. The plan explicitly forbids both until the baseline is captured.
- **The plan is public to the sponsor and private to the organisation initially.** Shared with the sponsor for ratification; shared more broadly only after day 30 so stakeholders are not responding to plans that the Lead has not yet pressure-tested.
- **Framework-anchored posture from week 1.** NIST AI RMF (govern-map-measure-manage), OWASP ML Top 10, MITRE ATLAS as threat vocabulary, and EU AI Act Article 4 as a floor are named in the plan from day one, not introduced in week eight.
- **The plan has explicit "do not do" rules.** The temptation to hero-ship in the first 90 days is the single biggest failure mode. "Do not" rules are the control.

## 2. Implementation — worked answer (`90-day-entry-plan.md`)

### 2.1 Scope and audience

The plan is a 4-6 page markdown artifact. Authored by the AI Enablement Lead in week 1; delivered to the exec sponsor at the end of week 1; co-reviewed at days 30 / 60 / 90; published to the governance council at day 30.

Audience, in order of importance:

1. The exec sponsor — primary ratifier of the plan and the weekly interlock.
2. The Lead's direct manager if different from the sponsor.
3. Heads-of-function who will be interviewed in the listening phase (CISO, CDO, CIO/CTO, CPO, GC, CRO, Procurement, Head of L&D, Head of Internal Audit, Head of Internal Comms).
4. The CoE team the Lead is joining or forming (hub + spokes per exercise-02).
5. BU heads whose BUs are in scope.
6. The governance council (post day 30).

### 2.2 The 90-day shape

```
Days 1-7         Week 1         Set-up, sponsor-interlock cadence, plan draft
Days 8-30        Phase A        Listening — 1:1s, artifact audit, baseline draft
Days 31-60       Phase B        Ratification — scope contract, operating model, handoffs
Days 61-90       Phase C        Baselining — literacy-floor drill, scorecard, portfolio inventory
Day 90           Quarter close  Exec-level readout + 12-month plan
```

### 2.3 Days 1-7 — set-up

**Day 1-2 — anchor to the sponsor.** First meeting with the exec sponsor is the earliest possible. Confirm: who does the Lead report to; what the sponsor needs the Lead to be accountable for by day 90; what the sponsor's own OKRs are; what the sponsor's inherited concerns are (prior incident, open audit, cultural resistance). The output is a one-pager the Lead sends back to the sponsor by day 3 for ratification: "here is what I heard, here is what I plan to do in 90 days, here is what I am asking of you."

**Day 3-5 — stand up the operating cadence.** Weekly 30-minute sponsor 1:1; standing slot on the sponsor's calendar for the next 12 months. Weekly 30-minute team stand-up with existing CoE or AI function members. Access requests: HR role data, LMS access, tool-inventory systems, policy register, risk register, scorecard tooling, incident-register read access, audit-finding register read access. Communicate the Lead's own working norms (hours, availability, response-time expectations, meeting discipline).

**Day 6-7 — draft the plan.** Write this very artifact (the 90-day entry plan) and send to the sponsor at the end of week 1. Draft is bounded; the plan contains the listening-interview list, the artifact-audit list, the ratification milestones, and the baselining targets. It explicitly names what the Lead will NOT do in the first 30 days.

### 2.4 Days 8-30 — Phase A: listening

**A.1. Named 1:1 round with heads-of-function.** The Lead holds a 30-45 minute 1:1 with each of ten adjacent-role owners: CISO, CDO, CIO/CTO (incl. Applied AI Engineering), GC/Legal (incl. Privacy), CPO + Head of L&D, CRO/Compliance, Head of Procurement, Head of Internal Audit, Head of Internal Comms, plus the exec sponsor's manager where organisationally relevant. For each 1:1:

- First five minutes: the Lead's mandate as understood from the sponsor, inviting correction.
- Core 15-25 minutes: three questions. "What is the enablement question your function has about AI that is not currently answered?" "What has gone wrong in the AI enablement space in the last 12 months that I should know about?" "What would make me useful to you in the next 90 days?"
- Last 5 minutes: specific next steps and the confirmed cadence for the handoff relationship (per exercise-03 handoff map, co-reviewed later in Phase B).

The round is complete when all ten 1:1s are done. The Lead keeps notes in a structured template (role, date, named concerns, named incidents, named gaps, next steps) that becomes the raw input for exercise-01, exercise-02, and exercise-03.

**A.2. BU-head listening round.** 20-minute 1:1 with each BU head (3-6 heads per archetype). Same three questions, tuned to BU context. The listening surfaces BU-specific priorities and the operating-model norms (V3 in exercise-02) specific to each BU.

**A.3. Artifact audit.** The Lead reads, in order:
- The current AI policy (if any) and its revision history.
- The current scorecard (if any) and the last two cycles' outputs.
- The tool inventory and the last 12 months of vendor-vetting records.
- The risk register's AI entries and the last two audit findings (open and closed) touching AI.
- The last two years' incident register entries that touched AI or AI-adjacent tooling.
- The Learning Management System's AI-related curriculum inventory and completion telemetry.
- The champion-network roster (if any) and the last 6 months of champion-network comms.
- Any prior enablement-lead or AI-CoE documentation from the Lead's predecessors.

The audit's output is a dated memo to the sponsor titled "what I found in the artifact audit" — 2 pages, named gaps, named strengths, named anomalies that require follow-up.

**A.4. Ride-along observations.** The Lead attends, as an observer:
- One governance council meeting.
- One incident response rehearsal or active-incident stand-up if one occurs.
- One AI-related training delivery session.
- One champion-network stand-up or community-of-practice meeting.
- One vendor review meeting if one occurs.

Ride-alongs are the lowest-cost, highest-signal activity in Phase A. The Lead takes notes, asks clarifying questions during breaks, and does not try to run the meeting.

**A.5. Draft baselines (not ratifications).** By day 30 the Lead has drafts of:
- The scope contract (exercise-01).
- The operating-model choice memo (exercise-02).
- The handoff map (exercise-03).
- The inputs to the literacy-floor drill (exercise-04 Steps 1-3: scope, role-tier taxonomy, expectation statements).

These are drafts, not ratifications. The drafts' purpose is to force the Lead to commit to a shape they will defend; the ratification happens in Phase B.

**A.6. "Do not" list for days 1-30.**
- Do not re-write the AI policy.
- Do not announce a tool consolidation.
- Do not spin up a new champion network.
- Do not negotiate vendor contracts.
- Do not run a town-hall address.
- Do not change the scorecard measurement definitions.
- Do not propose a new operating model to anyone other than the sponsor.
- Do not accept scope the sponsor has not confirmed.

Day-30 checkpoint: sponsor review of the Phase A outputs; agreement to proceed to Phase B.

### 2.5 Days 31-60 — Phase B: ratification

**B.1. Ratify the scope contract (exercise-01).** The Lead circulates the one-page contract to each adjacent-role owner (co-signers). Co-review meetings are scheduled, each 30 minutes, each surfacing one or two edits. The ratification is complete when all seven co-signers have acknowledged. Target completion: day 45.

**B.2. Ratify the operating-model choice (exercise-02).** The Lead circulates the 4-6 page memo to the sponsor and to the heads-of-function whose scope interlocks. The governance council sees the memo at its day-30-to-day-60 cycle. The ratification is the sponsor's signature plus the council's acknowledgement. Target completion: day 50.

**B.3. Co-review the handoff map (exercise-03).** Starting the day the scope contract ratifies, the Lead schedules co-review sessions on the handoff map with each adjacent-role owner. Each session is 30-45 minutes and produces a few edits. Target completion: day 60.

**B.4. First standing cadences activated.** Weekly sponsor 1:1 (already active); weekly CoE stand-up; monthly operating review with the sponsor; quarterly governance council; standing slot on the risk-committee agenda where risk interlock exists; standing slot on the audit-committee agenda where audit interlock exists.

**B.5. Form or integrate the CoE team.** If the Lead is forming a team, Phase B is where hiring briefs are published, candidates are sourced (in parallel with ratification), and the first hires are made. If the Lead is inheriting a team, Phase B is where the team sees the ratified operating-model memo and understands which roles they are in it.

**B.6. "Do not" list for days 31-60.**
- Do not ship a major policy change until the scope contract is ratified.
- Do not announce the operating model externally (to employees or vendors) until the sponsor ratifies.
- Do not reorganise the team on the first week of being in role with them.
- Do not commit to a scorecard baseline until Phase C.

Day-60 checkpoint: sponsor + governance council review of the ratified artifacts; agreement to proceed to Phase C.

### 2.6 Days 61-90 — Phase C: baselining

**C.1. First literacy-floor drill (exercise-04).** The Lead runs the quarterly drill with the current state of the organisation. Likely verdicts are a mix of at-floor-with-conditions and below-floor; the drill's residual-gap list is the Lead's first explicit remediation plan. Target completion: day 75.

**C.2. First scorecard baseline (mod-106).** The Lead publishes a baseline scorecard at the agreed measurement definitions. Numbers are honest (likely a mix of "measurable" and "not yet measurable"); the baseline is explicitly the first observation, not a target. Target completion: day 80.

**C.3. Tool-portfolio inventory and consolidation candidates (mod-102).** The Lead publishes the current tool inventory, the vetting status of each tool, and a candidate consolidation shortlist. Consolidation decisions are not made in Phase C; the candidate list is a Phase-D (next quarter) decision.

**C.4. Policy-register state (mod-103).** The Lead publishes the current policy inventory, the gap list against the policy roadmap, and the policy co-authoring plan for the next quarter.

**C.5. Champion-network current state (mod-105).** The Lead publishes the current roster (if any), the proposed charter edits (if any), and the recruitment plan for the next quarter.

**C.6. 12-month operating plan.** The Lead delivers a 12-month operating plan to the sponsor and the governance council at day 90. The plan ties the ratified operating model and scope contract to concrete 12-month outcomes, quarterly milestones, and named risks.

**C.7. "Do not" list for days 61-90.**
- Do not launch the consolidation; name the candidates only.
- Do not re-define scorecard metrics; baseline against the definitions in place.
- Do not commit to a policy revision cycle shorter than quarterly.
- Do not hire beyond the headcount the ratified operating-model memo supports.

Day-90 readout: sponsor and governance council see the baselines and the 12-month plan. The Lead closes the entry phase and opens the operating phase.

### 2.7 Weekly rhythm (constant across all three phases)

- **Monday**: 60-minute block for the Lead's own planning / artifact work.
- **Tuesday**: sponsor 1:1 (30 min, standing).
- **Wednesday**: cross-function handoffs (variable).
- **Thursday**: CoE team stand-up (30 min, standing).
- **Friday**: 30-minute reflection and note-cleanup; end-of-week update to the sponsor if material.

### 2.8 Signal patterns to watch for

The Lead watches for specific signals in Phase A and B that indicate the plan needs to change:

- **A sponsor who wants shipped artifacts in week 2.** Signal of mis-alignment on the role's altitude; renegotiate the sponsor's expectations in the next 1:1.
- **Adjacent-role owners who refuse to meet.** Signal of political resistance or over-stretched capacity; raise to the sponsor and reframe the handoff.
- **An incident during Phase A.** Signal to compress listening and move to Phase B elements urgently; the scope contract and operating model may need to be ratified faster.
- **Audit arriving during Phase A or B.** Signal to make the artifact-audit output audit-ready; consult Internal Audit on the drill-pack format.
- **The Lead cannot access critical data.** Signal that the operating model or scope contract has to explicitly name the data interlock with CDO / HR / L&D as a Phase B priority.
- **Previously-committed scope creep.** Signal that the scope contract is about to inherit someone else's commitments; surface explicitly in the Phase B ratification.

### 2.9 Decision rationale — why this shape, not another

- **Why 90 days, not 100 days or 180.** 90 days is the duration most sponsors budget for a new leader's entry phase. Shorter is not enough to listen and baseline; longer invites the sponsor to lose patience and rotate the Lead's remit.
- **Why three phases instead of Sprints.** Entry is a listen-ratify-baseline arc, not a sprint-and-ship arc. Sprint framing in Phase A produces premature shipping and premature decisions; listen-ratify-baseline keeps the Lead's altitude at the right level.
- **Why Phase A is 22 days, not 30.** The first week is set-up; the last day of Phase A is a checkpoint. 22 days of listening is 10 head-of-function 1:1s plus BU heads plus artifact audit plus ride-alongs. Tighter than 3 weeks drops ride-alongs; looser than 3 weeks introduces drift.
- **Why ratification sits before baselining.** Baselines against an unratified scope contract are baselines against a scope the sponsor has not agreed to. Phase B ratifies scope and operating model first so Phase C baselines are against the agreed shape.
- **Why the sponsor is weekly from day 7.** Weekly cadence catches drift and mis-alignment inside a week; monthly cadence catches it on 30-day lag. The cost of weekly is one 30-minute meeting; the cost of mis-alignment is a 30-day cycle wasted.
- **Why explicit "do not" rules.** The temptation to hero-ship in the first 90 days is the single biggest new-Lead failure mode. Named "do not" rules give the Lead a defensible answer to pressure: "the plan the sponsor ratified explicitly says we don't do this in the first 30 days."
- **Why ride-alongs are in Phase A.** Ride-alongs are the single highest-signal, lowest-cost listening activity. An hour in a governance council meeting teaches the Lead more about the organisation's operating norms than four hours of 1:1s.
- **Why the literacy-floor drill is the first Phase C baseline.** Article 4 is the regulatory floor the Lead will own regardless of other outcomes. A first-drill result is the baseline against which every subsequent cycle is scored.
- **Why no major policy or tool decision in Phase A.** Decisions made without context destroy political capital and often need to be reversed. Phase A listening is what gives the Lead the ground to make these decisions in Phase D and beyond.
- **Why Phase C includes "not yet measurable" entries in the baseline.** Honest baselines name what the organisation can and cannot measure today. Pretending to measure what the plumbing does not support creates the conditions for an inflated baseline and a regression in quarter two.
- **Why the 12-month plan is at day 90, not day 60.** The 12-month plan is only as good as the baselines it builds on; publishing a 12-month plan before Phase C baselines is publishing a plan based on the Lead's imagination of the organisation. Day 90 is the earliest the plan can be grounded.
- **Why the plan is private to the sponsor at week 1, public to the council at day 30.** Early-week drafts need pressure-testing with the sponsor before stakeholders respond to them. Day 30 is when the plan is defensible publicly.
- **Why the weekly rhythm is explicit.** New Leads overload their first month with meetings and leave no time for artifact work. The explicit Monday/Friday blocks for planning and reflection are the control.

## 3. Validation steps

1. **Three phases named** (Phase A listening days 8-30, Phase B ratification days 31-60, Phase C baselining days 61-90) with a day-1-7 set-up week.
2. **Sponsor 1:1 cadence weekly from day 7.**
3. **Ten adjacent-role 1:1s named** in Phase A with role names (CISO, CDO, CIO/CTO, GC, CPO, L&D, CRO, Procurement, Audit, Comms).
4. **BU-head listening round named.**
5. **Artifact audit covers at least seven artifacts** (policy, scorecard, tool inventory, risk register, incident register, LMS inventory, champion roster).
6. **Ride-along set covers at least five meeting types** (governance council, incident response, training delivery, champion stand-up, vendor review).
7. **Draft artifacts complete by day 30** — scope contract, operating-model memo, handoff map, literacy-drill Steps 1-3.
8. **Phase A "do not" list has ≥ 7 items.**
9. **Phase B ratifies scope contract, operating-model memo, handoff map** with target days.
10. **Phase B "do not" list has ≥ 4 items.**
11. **Phase C baselines literacy drill, scorecard, tool portfolio, policy register, champion network.**
12. **12-month operating plan delivered at day 90.**
13. **Phase C "do not" list has ≥ 4 items.**
14. **Weekly rhythm named** (Monday planning, Tuesday sponsor, Thursday CoE, Friday reflection).
15. **Signal patterns watched for** (sponsor pressure, resistance, incident, audit, access gaps, scope creep).
16. **Framework posture named from day 1** — NIST AI RMF, OWASP ML Top 10, MITRE ATLAS, EU AI Act Article 4.
17. **`org-specific` tags** on sponsor role name, BU names, headcount, jurisdictional specifics.
18. **Decision rationale** names why 90 days, why 3 phases, why ratification before baselining, why "do not" rules, why ride-alongs, why the weekly rhythm.

## 4. Rubric / review checklist

| # | Criterion | Weight | Fail state |
|---|---|---|---|
| R1 | Three phases named with day ranges and a day-1-7 set-up week | 10 | Phases missing or mis-ordered. |
| R2 | Weekly sponsor cadence from day 7 | 10 | Sponsor cadence absent or sparser than weekly. |
| R3 | 10 adjacent-role 1:1s named by role | 10 | Fewer 1:1s or missing a universal role. |
| R4 | Artifact audit ≥ 7 artifacts | 10 | Audit absent or thin. |
| R5 | Ride-along set ≥ 5 meeting types | 5 | Ride-alongs absent. |
| R6 | Draft artifacts by day 30 (scope, model, handoffs, drill steps 1-3) | 10 | Drafts absent at day-30 checkpoint. |
| R7 | "Do not" lists per phase (≥ 7 / 4 / 4) | 10 | "Do not" rules absent, or Phase A list has fewer than 7 items. |
| R8 | Phase B ratifies scope contract, operating-model memo, handoff map | 15 | Ratifications absent or deferred past Phase B. |
| R9 | Phase C baselines literacy drill, scorecard, tool portfolio, policy register, champions | 15 | Baselines absent or deferred past Phase C. |
| R10 | 12-month operating plan at day 90 | 5 | Plan absent at day 90. |
| R11 | Weekly rhythm named | 3 | Rhythm not named; week overloaded with meetings. |
| R12 | Signal patterns named with mitigation | 3 | Signals absent. |
| R13 | Framework posture (NIST AI RMF, OWASP, ATLAS, Article 4) named from day 1 | 2 | Frameworks introduced late. |
| R14 | `org-specific` tags on scope, BU names, jurisdictions | 2 | Unmarked specifics. |

**Pass threshold:** ≥ 85/100 and no R2 / R7 / R8 / R9 fail. R2 (sponsor cadence) is the drift-catching mechanism; R7 ("do not" rules) is the control against the hero-ship failure mode; R8 (Phase B ratifications) is what makes the next 12 months coherent; R9 (Phase C baselines) is the evidence floor.

## 5. Common mistakes

- **Starting to ship in week 2.** The single most common failure. The Lead's context is not built in a week; artifacts shipped in week 2 are artifacts the Lead will revisit (or regret) by week 12. Listen first.
- **Saving the sponsor for the day-90 "big reveal".** Weekly sponsor cadence catches mis-alignment inside a week. Leads who skip the weekly 1:1 find out on day 90 that the sponsor had a different expectation, and 90 days have been spent on the wrong arc.
- **Listening without a structured template.** Ten 1:1s produce two notebooks of notes and no pattern. The structured template (role, date, named concerns, named incidents, named gaps, next steps) is what lets Phase A listening feed Phase B ratifications.
- **Interviewing only peers; skipping BU heads or skip-level stakeholders.** BU heads carry operating-model norms (V3 in exercise-02) and sponsor-visible political dynamics. A plan that does not consult them produces a plan BUs will resist.
- **Skipping ride-alongs.** Ride-alongs are the highest-signal, lowest-cost activity in Phase A. Leads who skip them because "I know how these meetings go" miss the organisation-specific textures that matter.
- **Ratifying scope without co-signers.** A scope contract (exercise-01) ratified only by the sponsor is a scope contract the first CISO or GC dispute will unravel. Co-signers are the ratification; day-45 is tight for a reason.
- **Baselining without ratifying first.** Scorecards baselined against unratified scope produce the wrong baseline, and the Lead spends quarter two re-baselining. Ratification before baselining.
- **Phase C decisions in Phase A.** Consolidation decisions, policy rewrites, scorecard-definition changes, champion-network reorgs — all of these are tempting to tackle early. The named-candidate approach in Phase C is the discipline.
- **12-month plan published before Phase C baselines.** A 12-month plan based on imagined baselines is a plan the Lead will revisit at the first scorecard cycle. Day 90 is the earliest the plan can be grounded.
- **Over-staffed weeks with no planning or reflection time.** The Monday block and the Friday reflection are the artifact-work time. Leads who over-book Tuesday-through-Thursday produce no artifacts.
- **Sponsor-led agenda for the entry phase.** The sponsor's agenda is one input, not the plan. A Lead who executes the sponsor's agenda uncritically misses the listening work that produces the artifacts the sponsor will need in month four.
- **"Do not" list absent.** The temptation to hero-ship in the first 90 days is the single biggest new-Lead failure mode. Explicit "do not" rules are the control that gives the Lead a defensible answer to internal pressure.
- **Previously-committed scope absorbed silently.** Scope creep inherited from the Lead's predecessor or from pre-start agreements shows up in Phase A 1:1s. Surfacing it in Phase B ratification is the control; silently accepting it is the failure mode.
- **Not naming contractors / outsourced staff in the Phase A artifact audit.** Article 4's "persons on their behalf" scope is often missing from LMS data; the Phase A audit surfaces it, so the Phase C literacy-drill baseline is honest.
- **Phase A longer than 30 days.** Listening is infinite if you let it be. The 22-day Phase A box is the forcing function.
- **Missing follow-ups from 1:1s.** 1:1s produce named next steps. Leads who do not track and close them look flaky to the exact people they are trying to earn trust from.
- **Audit arrives and the Lead is in Phase A.** Shift gears: make the artifact-audit output audit-ready and consult Internal Audit on evidence format. The entry plan accommodates the external cadence; the external cadence does not accommodate the entry plan.

### 5.1 Stretch — the day-7 sponsor conversation script

Leads who have never stepped into the role before find the day-7 sponsor conversation hard. A compressed script that works:

> "I want to send you a one-page plan at the end of this week. Before I do, I want to confirm three things with you.
>
> First — what do you need me to be accountable for by day 90? Not day 365 — day 90.
>
> Second — what is the one thing that has gone wrong in this space in the last 12 months that I should know about on day 1, not learn from the artifact audit on day 20?
>
> Third — what does success for me at day 90 look like from your seat, and what would make you say at day 90 that the first quarter was wasted?
>
> I want a standing weekly 30 minutes on your calendar from day 7 onward. The first few weeks are for listening, not for shipping. If that is not what you expected, I would rather hear it today than at day 30."

The script is ~60 seconds; the rest of the meeting is the sponsor's answers. The day-7 plan is drafted against those answers.

## 6. References

- **Learning material (local):**
  - [mod-101 — Role and the Org-Wide Enablement Operating Model](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-101-role-and-the-org-wide-enablement-operating-model) — the dedicated module this exercise sits inside.
  - [Exercise 01 — The One-Page Role Scope Contract](../exercise-01-the-one-page-role-scope-contract/SOLUTION.md) — the artifact Phase B ratifies on day 45.
  - [Exercise 02 — AI CoE Operating Model Choice & Rationale](../exercise-02-ai-coe-operating-model-choice-rationale/SOLUTION.md) — the memo Phase B ratifies on day 50.
  - [Exercise 03 — Handoff Map with Adjacent Roles](../exercise-03-handoff-map-with-adjacent-roles/SOLUTION.md) — the map Phase B co-reviews on day 60.
  - [Exercise 04 — EU AI Act Article 4 Literacy Floor Drill](../exercise-04-eu-ai-act-article-4-literacy-floor-drill/SOLUTION.md) — the drill Phase C baselines on day 75.
  - [mod-102 — Selecting and Rolling Out AI Tools](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-102-selecting-and-rolling-out-ai-tools) — the tool-portfolio inventory Phase C publishes.
  - [mod-103 — Policy Co-Authoring with Governance](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-103-policy-co-authoring-with-governance) — the policy register Phase C publishes.
  - [mod-104 — Training Programs and AI Literacy Curriculum](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-104-training-programs-and-ai-literacy-curriculum) — the curriculum state Phase C names in the baselines.
  - [mod-105 — Champion Networks and Change Management](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-105-champion-networks-and-change-management) — the champion-network state Phase C publishes.
  - [mod-106 — Outcome Measurement and Executive Reporting](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-106-outcome-measurement-and-executive-reporting) — the scorecard Phase C baselines.
  - [mod-109 — AI Incident Response and Enablement-Side Rollback](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-109-ai-incident-response-and-enablement-side-rollback) — the posture that justifies attending an incident rehearsal in Phase A ride-alongs.
  - [mod-110 — Commissioning Internal AI Tools and Custom Agents](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-110-commissioning-internal-ai-tools-and-custom-agents) — the commissioning posture that feeds the day-90 12-month plan.
  - [mod-111 — AI CoE Operations, Vendor Management, and Cross-Functional Leadership](https://github.com/ai-workforce-curriculum/ai-enablement-lead-learning/tree/main/lessons/mod-111-ai-coe-operations-vendor-management-and-cross-functional-leadership) — the operating ritual the Phase B cadences activate.
- **Official standards and frameworks:**
  - [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — the govern-map-measure-manage posture the plan names from day 1.
  - [OWASP Machine Learning Security Top 10](https://owasp.org/www-project-machine-learning-security-top-10/) — the threat vocabulary the plan names from day 1.
  - [MITRE ATLAS](https://atlas.mitre.org/) — the adversarial-technique vocabulary the plan names from day 1.
