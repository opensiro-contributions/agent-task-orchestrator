# Proposal: opt-in model revision adaptation for future team dispatches — Opensiro VSM architecture review

## Proposal in the project's own terms

Could ATO support optional model-only adaptation of an existing team-agent resource for future tasks? A developer-composed controller would choose among project-admin-approved, qualified model aliases, record a revision, and receive subsequent dispatch and check outcomes.

**What exists today:** [SaveTeamResource](https://github.com/Aias00/agent-task-orchestrator/blob/8ceb9afa4240168d17e84135dc9e7efa1d369f14/internal/application/team_resources.go) lets human managers update model selection under scoped restrictions; [team placement](https://github.com/Aias00/agent-task-orchestrator/blob/8ceb9afa4240168d17e84135dc9e7efa1d369f14/internal/application/team_placement.go) previews nodes and freezes explicit TeamRefs. Provider diagnostics and DSH host acceptance provide capability evidence.

**What may be missing:** A bounded non-human adaptation decision right and future revision/feedback loop, not a generic provider fallback.

**Closest existing project-native solution:** Manual manager update plus explicit TeamRef selection.

**Existing discussion:** No matching original Issue/PR or prior OpenSiro publication found in the bounded native and archive/fork searches on 2026-12-02. Recent Feishu and REST task-maintenance changes do not provide this future model-revision authority.

## How we reached this proposal — Opensiro VSM assessment

Opensiro uses the Viable System Model (VSM) to generate architectural hypotheses about organizational functions and decision ownership, not to rank product quality or maturity.

**Historical assessment:** [ATO](https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/at/ato.md) · Index 790a0237f4e95e700654a6dd122ea00b7879a599 · assessment blob 3bae8f3606c80fa170e19bf0dd882b74fd6cae66 · reviewed 2026-12-01 at 08d7cfa33d8400da2c56406cd1f5f3d93c221bc0 · Profile 0.2.4 · Skills Methodology 0.3.8.

**Boundary:** One project-facing primary Go runtime and team workbench, including the parent DAG; not legacy Python compatibility or upstream governance.

**Current original HEAD:** [8ceb9afa4240168d17e84135dc9e7efa1d369f14](https://github.com/Aias00/agent-task-orchestrator/commit/8ceb9afa4240168d17e84135dc9e7efa1d369f14), observed 2026-12-02. This is separate from the historical assessment.

| Key | Organizational function | Historical state | Evidence |
| --- | --- | --- | --- |
| **S1 · Operations** | Coding task execution | A | Configured worker |
| **S2 · Coordination** | Inter-unit conflict resolution | C | Parent integration |
| **S3 · Current management** | Current commitments and resources | C(P) | Controller and human parent control |
| **S3* · Independent audit** | Independent review of actual outcomes | A | Read-only reviewer and host checks |
| **S4 · Future adaptation** | Adapt capability for later delivery | P | Human manager selects future model revision |
| **S5 · Identity and policy** | Project authority and membership | P | Human administrator grants |

- `A` — autonomous agent closes the function.
- `C` — first-party function-specific construction path for a developer-composed autonomous owner.
- `P` — supported parent-governed function (S3/S4/S5).
- `A(P)` and `C(P)` — independently evidenced parent mode alongside A or C.
- `—` — no material first-party path evidenced within the assessed boundary.
- `?` — insufficient evidence for a positive path or bounded absence.

These are ownership categories, not quality ranks. Parent governance may be appropriate.

## Why this particular construction?

**Whole-repository prioritization:** S1/S2/S3/S3* have accepted A/C paths; S5 remains parent-reserved. S4 has a concrete native future revision seam.

**Construction hypothesis:** S4=P → S4=C. Proposed only, not a new Index grade.

**Native building blocks:** Team resource revisions, [team workflow](https://github.com/Aias00/agent-task-orchestrator/blob/8ceb9afa4240168d17e84135dc9e7efa1d369f14/docs/go/team-workflow.md), provider doctor, placement and frozen dispatch.

**Minimal proposed addition:** An explicit admin-scoped model-only grant, qualified option snapshot, dedicated revision CAS operation, opted-in future dispatch binding and correlated outcome.

**Scope exclusions:** No provider installation, credential access, role/protocol or membership change, sandbox/qualification bypass, or rewriting active/pinned tasks.

## Proposed approach and validation

1. Keep SaveTeamResource human-only; add a separate scoped service-principal operation that cannot modify other fields.
2. Reuse doctor and placement facts but distinguish model qualification from installation. Reject stale, revoked or unqualified choices; no automatic change when the actor is absent.
3. For opted-in future tasks only, resolve the accepted resource revision before freezing, and return correlated dispatch and check outcomes.
4. Test two synthetic qualified aliases, different policies, revoked/stale grants, rejected unqualified aliases, and unchanged pinned tasks. Native tests NOT_RUN.

**Hypothesized benefit:** A developer-composed actor could adapt future delivery without a manager selecting every model revision. Demand and savings have not been established.

**How to falsify:** An equivalent native autonomous path already exists, or lawful choice, actual future dispatch consumption or correlated feedback cannot be demonstrated.

**Cost status:** NOT_MEASURED. Cost reduction remains a hypothesis.

## Feedback requested

Would this narrow, opt-in model-revision authority fit ATO's team-resource boundaries, or should human-only selection remain unchanged? Is there a simpler native path or a correction to our assessment? Maintainers retain all product decisions.

## Three independent ways to participate

- Improve this harness: discuss the native construction if maintainers want it.
- Challenge the open specification: correct our function or ownership mapping through Profile/Skills.
- Explore a domain-specific fork: independently test a different permitted boundary without requiring ATO to adopt VSM.

## Research attribution and AI disclosure

[Opensiro Upstream](https://github.com/opensiro/upstream) · [VSM Profile](https://github.com/opensiro/vsm-harness-profile) · [VSM Skills](https://github.com/opensiro/vsm-harness-skills) · [VSM Index](https://github.com/opensiro/vsm-harness-index)

**AI involvement:** AI-assisted architectural proposal and source review. No implementation, native test pass, independent human validation, maintainer endorsement, new Index grade or measured benefit is implied.
