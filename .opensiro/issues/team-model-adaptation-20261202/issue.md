# ATO — S4=P -> S4=C (Opensiro roadmap)

**PLAN_ONLY · proposal-stage GO · research NEEDS_EVIDENCE · DRAFT — NOT PUBLISHED**

**One-sentence proposal:** Developer-composed adaptation actor revises the model of an existing team agent for future tasks within a human-admin-defined envelope and receives dispatch feedback.
**Canonical decision receipt:** [roadmap.md](roadmap.md).
**Technical companion:** [constructor-sufficiency.md](constructor-sufficiency.md).
**Working fork:** opensiro-contributions/agent-task-orchestrator.
**Case:** .opensiro/issues/team-model-adaptation-20261202 on opensiro/meta.

## 1. Why Opensiro and central accepted VSM assessment
Opensiro explores reusable VSM-informed construction paths to reduce total harness engineering cost; a hypothesis, not proven savings.
ACCEPTED HISTORICAL INDEX: [ATO assessment](https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/at/ato.md), reviewed 2026-12-01 at 08d7cfa33d8400da2c56406cd1f5f3d93c221bc0, Profile 0.2.4 / Methodology 0.3.8. S1=A · S2=C · S3=C(P) · S3*=A · S4=P · S5=P. Ownership categories, not quality ranks: A autonomous owner, C developer-composed autonomous owner, P parent-governed, C(P) separate parent mode.
**Repository-wide audit:** [Go HEAD](https://github.com/Aias00/agent-task-orchestrator/commit/ead9e1b1a113c9e48a2446d3d002f2abfde4e664), project service, parent DAG, runtime, native workers/reviewers, adapters, project policies, persistence, transports, docs and CI; legacy Python excluded. Static targeted review; historical research pin one commit ahead; publication HEAD 8ceb9afa4240168d17e84135dc9e7efa1d369f14 adds task maintenance/chat commands, no team adaptation seam change.

| Function / plain-language role | Historical Index state | Current owner / closure | Priority |
| --- | --- | --- | --- |
| **S1 · Operations** | A | Configured worker and runtime checks | Already A |
| **S2 · Coordination** | C | Parent sibling conflict repair and controller resolution | Already C |
| **S3 · Current management** | C(P) | Parent engine and composed controller, human mode | Already C(P) |
| **S3* · Independent review** | A | Read-only reviewer and host checks | Already A |
| **S4 · Future adaptation** | P | Human manager selects future model revision | P0 |
| **S5 · Identity/policy** | P | Human administrator and protected workspace owner | Parent reserved |

**Priority rationale:** S4 can reuse native team-agent resource and future task binding; S5 remains parent-owned, others have A/C paths.
**Deliberate exclusions / methodology challenge:** Human-only grant ownership is respected. If no lawful alternative model exists, retain manual selection.
**Contributor / maintainer interests (OPTIONAL):** NOT_STATED.

## 2. Selected construction hypothesis and operator outcome
**Target transition:** S4=P -> S4=C
**Function-specific disturbance:** HYPOTHETICAL changed model qualification or future delivery requirements; manager currently selects replacement.
**Proposed C capability (P0):** Scoped autonomous actor chooses among qualified aliases for one named team resource, records model-only revision and receives later dispatch/result evidence.
**Best native operator alternative:** Existing human manager updates versioned resource and operator selects revision; [team workflow docs](https://github.com/Aias00/agent-task-orchestrator/blob/ead9e1b1a113c9e48a2446d3d002f2abfde4e664/docs/go/team-workflow.md).
**Expected user benefit:** HYPOTHETICAL reduced repeated human intervention; not measured.
**Architectural sufficiency argument:** Versioned resources, doctor diagnostics, preview, permission checks and frozen binding exist. Missing function-specific grant, choice, future revision consumption and feedback.

## 3. Existing native work versus missing construction
**Track A — native coverage:** [SaveTeamResource](https://github.com/Aias00/agent-task-orchestrator/blob/ead9e1b1a113c9e48a2446d3d002f2abfde4e664/internal/application/team_resources.go) requires human principal; team_placement.go freezes selected revision, provider doctor.go supplies diagnostics. Bounded original Issue/PR and archive/fork publication search found no matching discussion; not global novelty proof.
**Track B — independent on-top C construction:** Dedicated model-only operation with explicit admin grant, qualified options, expected revision, actual future-dispatch binding and returned receipt/outcome.
| C requirement | Native A | Missing B |
| --- | --- | --- |
| Evidence and choice | Doctor/preview; human manager | Qualified option snapshot and composed actor |
| Lawful effect and feedback | Resource revision and frozen dispatch | Scoped CAS grant, opt-in future binding and correlated outcome |
**Distinctness and falsifier:** Manual revision or per-dispatch placement does not supply prospective autonomous model revision ownership. Existing equivalent C or no later operation falsifies proposal.

## 4. Priorities and minimum sufficient result
- **P0:** Model-only decision, revision, future dispatch consumption and feedback.
- **P1:** Admin envelope; current qualification and permission checks, CAS and receipt attribution.
- **P2:** NONE.
**Proposed C-sufficiency verdict:** PROPOSED_C_SUFFICIENT, conditional on implementing and witnessing the chain.

## 5. Proposed acceptance and stop gates
**Future positive test:** Two allowed qualified aliases; actor selects one, opted-in later dispatch consumes revision and returns outcome.
**Future negative test:** Missing/revoked grant, stale revision, failed qualification, frozen current task or non-model mutation must not change authority or running tasks.
**Proposed falsifier:** No actual future dispatch consumption or discretionary decision, or equivalent native path.
**Validation state:** NOT_RUN

## 6. Independent paths
**Original-native contribution:** Reuse versioned resource and dispatch; discuss optional scoped adaptation.
**Profile / Skills:** No correction indicated.
**Domain fork:** NONE.

## 7. Cost hypothesis
NOT_MEASURED. Compare manual versus composed choice with matched future tasks; count effort, mistakes and upkeep.

## 8. Decision / handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Decision reason / next permitted step:** Source-grounded optional hypothesis; native tests and demand not established. No implementation or publication before gates.
**Agent/developer handoff:** [constructor-sufficiency.md](constructor-sufficiency.md) and [roadmap.md](roadmap.md).
**Rights and publication:** MIT; no tracked CLA/DCO or native issue template found in filename scan; original Issues enabled, fork Issues disabled. ACTIVE/ALLOW per owner RESUME. No public Issue, comment, PR, code change or new authority.
**AI disclosure:** Prepared with AI assistance; tests and independent human review not performed.
