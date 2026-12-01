# Proposal: opt-in model revision adaptation for future team dispatches — Opensiro VSM architecture review

## Proposal in the project's own terms
Could ATO support optional model-only adaptation of an existing team-agent resource for future tasks? A developer-composed controller would choose among project-admin-approved qualified model aliases, record a revision, and receive subsequent dispatch and check outcomes.

**What exists today:** [SaveTeamResource](https://github.com/Aias00/agent-task-orchestrator/blob/ead9e1b1a113c9e48a2446d3d002f2abfde4e664/internal/application/team_resources.go) lets human managers update model and instructions under scoped restrictions; [team placement](https://github.com/Aias00/agent-task-orchestrator/blob/ead9e1b1a113c9e48a2446d3d002f2abfde4e664/internal/application/team_placement.go) previews nodes and freezes explicit TeamRefs. Doctor and DSH provide capability evidence.
**What may be missing:** a bounded non-human adaptation decision right and future revision/feedback loop, not a generic provider fallback.
**Closest existing project-native solution:** manual manager update plus explicit TeamRef selection.
**Existing discussion:** none found in bounded state-all Issue/PR listing.

## How we reached this proposal — Opensiro VSM assessment
[Opensiro](https://github.com/opensiro/vsm-harness-profile) uses VSM as a design hypothesis for organizational functions and decision ownership, not a product-quality or maturity score.
**Historical assessment:** [ATO](https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/at/ato.md); Index 790a0237f4e95e700654a6dd122ea00b7879a599, assessment blob 3bae8f3606c80fa170e19bf0dd882b74fd6cae66; reviewed 2026-12-01 at 08d7cfa33d8400da2c56406cd1f5f3d93c221bc0; Profile 0.2.4, Methodology 0.3.8.
**Boundary:** project-facing Go runtime and team workbench. **Current original HEAD:** [ead9e1b1a113c9e48a2446d3d002f2abfde4e664](https://github.com/Aias00/agent-task-orchestrator/commit/ead9e1b1a113c9e48a2446d3d002f2abfde4e664), one commit ahead.
| Function | Historical state | Evidence |
| --- | --- | --- |
| S1 · Operations | A | configured coding worker |
| S2 · Coordination | C | parent conflict resolution |
| S3 · Current management | C(P) | controller and human parent control |
| S3* · Independent audit | A | reviewer and host checks |
| S4 · Future adaptation | P | human manager future model revision |
| S5 · Identity and policy | P | project administrator grants |
A = autonomous function owner; C = developer-composed autonomous owner through first-party path; P = parent-governed; C(P) = independent parent mode also supported. Ownership categories, not quality ranks.

## Why this particular construction?
**Whole-repository prioritization:** existing A/C paths in S1/S2/S3/S3*; S5 remains parent-reserved. S4 has concrete future revision seam.
**Construction hypothesis:** S4=P -> S4=C, proposed only, not a new assessment.
**Native building blocks:** SaveTeamResource, team placement, team workflow.
**Minimal proposed addition:** explicit admin-scoped model-only grant, qualified option snapshot, dedicated revision CAS operation, opted-in future dispatch binding and correlated outcome.
**Scope exclusions:** no provider installation, credential access, role/protocol or membership change, sandbox/qualification bypass, or rewriting active/pinned tasks.

## Proposed approach and validation
1. Keep SaveTeamResource human-only; add a separate scoped service-principal operation that cannot modify other fields.
2. Reuse doctor and placement facts but distinguish model qualification from installation. Reject stale, revoked or unqualified choices; no automatic change when actor absent.
3. For opted-in future tasks only, resolve accepted resource revision before freezing, and return correlated dispatch and check outcome.
4. Test two synthetic qualified aliases, different policies, revoked/stale grants, rejected unqualified aliases, and unchanged pinned tasks. Native tests NOT_RUN; cost NOT_MEASURED.
Scenario HYPOTHETICAL; no request to adopt VSM or claim of measured benefit.

## Decision and open question
Would such a narrow, opt-in model-revision authority fit ATO's team-resource boundaries, or is human-only selection an intentional constraint that should remain unchanged? Maintainers retain all product decisions.

AI-assisted architectural proposal; no implementation, tests, independent human review or claim of current C.
