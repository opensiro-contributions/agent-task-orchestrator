# ATO — S4=P -> S4=C(P) (Opensiro roadmap)

**PLAN_ONLY · proposal-stage GO · research NEEDS_EVIDENCE · DRAFT — NOT PUBLISHED**

**One-sentence proposal:** Optional native prospective decision receipt with explicit authorized alternatives and future dispatch/result correlation; preserve existing human resource and grant ownership.

**Canonical decision receipt:** [roadmap.md](roadmap.md) — source of truth

**Technical companion:** [constructor-sufficiency.md](constructor-sufficiency.md)

**Working fork:** opensiro-contributions/agent-task-orchestrator

**Case:** .opensiro/issues/team-model-adaptation-20261202/ on opensiro/meta


## 1. Why Opensiro and central accepted VSM assessment

Opensiro researches whether source-native VSM-informed constructors improve engineering and reuse; cost reduction is not proven.

> **ACCEPTED HISTORICAL INDEX — not current-HEAD grades or proposed after-states**
>
> **S1=A · S2=C · S3=C(P) · S3*=A · S4=P · S5=P**
>
> [Accepted assessment](https://github.com/opensiro/vsm-harness-index/blob/ac52a10a90a6a2cecc60ca17ada0c6c9d219a124/assessments/at/ato.md), blob 4c25a6c4fa414b5eb87b80929ef5d74c073ab0d6, source 44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5, reviewed 2026-12-08, Profile 0.2.4 / Methodology 0.3.8.

**Repository-wide audit:** Scope-preserving synchronization against accepted six-function assessment https://github.com/opensiro/vsm-harness-index/blob/ac52a10a90a6a2cecc60ca17ada0c6c9d219a124/assessments/at/ato.md; source-native targeted recheck of ownership and original feedback, not a fresh exhaustive whole-repository search. Original source at https://github.com/Aias00/agent-task-orchestrator/tree/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5; relevant paths [internal/application/team_resources.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/team_resources.go); [internal/application/team_placement.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/team_placement.go); [internal/application/project_dispatch.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/project_dispatch.go); [internal/runtime/executor.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/runtime/executor.go); [internal/runtime/review.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/runtime/review.go); [internal/application/projects.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/projects.go); [docs/mcp-controller.md](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/docs/mcp-controller.md). Prior source survey retained via https://github.com/opensiro-contributions/agent-task-orchestrator/blob/b86b5a25e53a0cbd8336f9b78b17c50871da97af/.opensiro/issues/team-model-adaptation-20261202/roadmap.md.

| Function / role | Historical Index state | Source-backed owner / closure | Priority |
| --- | --- | --- | --- |
| **S1 · Operations** | A | Configured worker executes coding | NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation |
| **S2 · Coordination** | C | Conflict receipt and composable controller resolution | NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation |
| **S3 · Current management** | C(P) | Controller and fenced human parent control | NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation |
| **S3* · Independent review** | A | Independent reviewer receives diff and returns rework | NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation |
| **S4 · Future adaptation** | P | Human manager/admin owns resource revision; deterministic placement | P0 — selected hypothesis |
| **S5 · Identity/policy** | P | Human admin grants and latest dispatch authorization | NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation |

A/C/P/A(P)/C(P)/—/? are ownership categories, not quality ranks. A autonomous, C composable, P legitimate parent mode, composite separately evidenced parent mode, — bounded absence, ? unresolved.

**Priority rationale:** Existing assessed S1/S2/S3/S3* paths and legitimate parent or out-of-scope S5 remain unchanged. S4 has an original-specific prospective choice/return seam distinct from present task routing. Retain only the previously scoped S4 hypothesis; do not infer other missing functions.

**Deliberate exclusions / methodology challenge:** One project-facing primary Go service, parent DAG and team workbench; not legacy Python compatibility, upstream engineering organization or agent internals. No new grading or unsupported intent.

**Contributor / maintainer interests:** [Feedback](https://github.com/Aias00/agent-task-orchestrator/issues/1#issuecomment-7434787373): Maintainer asks for small external-controller pilot and evidence, with narrower grant/revocation as possible future native improvement.


## 2. Selected construction hypothesis and operator outcome

**Target transition:** S4=P -> S4=C(P)

**Function-specific disturbance:** Compare manual/deterministic placement against a pilot reacting to a future provider change; trace chosen revision to dispatched task and outcome, reject stale or revoked grant.

**Proposed C capability (P0):** Optional native prospective decision receipt with explicit authorized alternatives and future dispatch/result correlation; preserve existing human resource and grant ownership.

**Best native operator alternative:** Existing authorized ServicePrincipal can select a permitted TeamRef, freeze provider/model and dispatch. Human-only resource changes and deterministic role selection remain P. Maintainer proposes external controller pilot first and a possible narrow revocable grant; no claim of native autonomous S4.

**Expected user benefit:** Hypothetical only; native reuse preferred where equivalent; no utility claim.

**Architectural sufficiency argument:** Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write. Human manager/admin owns resource revision; deterministic placement. Preserve owner-selected, current native authority and separate mode; no forced delegated adoption.


## 3. Existing native work versus missing construction

**Track A — native coverage:** Existing authorized ServicePrincipal can select a permitted TeamRef, freeze provider/model and dispatch. Human-only resource changes and deterministic role selection remain P. Maintainer proposes external controller pilot first and a possible narrow revocable grant; no claim of native autonomous S4. [internal/application/team_resources.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/team_resources.go); [internal/application/team_placement.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/team_placement.go); [internal/application/project_dispatch.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/project_dispatch.go); [internal/runtime/executor.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/runtime/executor.go); [internal/runtime/review.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/runtime/review.go); [internal/application/projects.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/projects.go); [docs/mcp-controller.md](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/docs/mcp-controller.md)

**Track B — independent on-top C construction:** Optional native prospective decision receipt with explicit authorized alternatives and future dispatch/result correlation; preserve existing human resource and grant ownership. Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write.

**Distinctness and falsifier:** Existing permitted APIs plus external record already close the function equivalently, or native addition cannot preserve scoped grant/receipt and later outcome linkage.

Historical proposal at [prior canonical receipt](https://github.com/opensiro-contributions/agent-task-orchestrator/blob/b86b5a25e53a0cbd8336f9b78b17c50871da97af/.opensiro/issues/team-model-adaptation-20261202/roadmap.md), prior [Human](https://github.com/opensiro-contributions/agent-task-orchestrator/blob/b86b5a25e53a0cbd8336f9b78b17c50871da97af/.opensiro/issues/team-model-adaptation-20261202/issue.md) and [AI](https://github.com/opensiro-contributions/agent-task-orchestrator/blob/b86b5a25e53a0cbd8336f9b78b17c50871da97af/.opensiro/issues/team-model-adaptation-20261202/constructor-sufficiency.md). Existing original [Issue](https://github.com/Aias00/agent-task-orchestrator/issues/1) is open at readback on 2026-12-08. [Maintainer feedback](https://github.com/Aias00/agent-task-orchestrator/issues/1#issuecomment-7434787373): Maintainer asks for small external-controller pilot and evidence, with narrower grant/revocation as possible future native improvement. Historical publication/drafts are immutable evidence, not the current proposal. Current Index re-review https://github.com/opensiro/vsm-harness-index/issues/3912, merged PR https://github.com/opensiro/vsm-harness-index/pull/3915.

## 4. Priorities and minimum sufficient result

- **P0:** Optional native prospective decision receipt with explicit authorized alternatives and future dispatch/result correlation; preserve existing human resource and grant ownership.
- **P1:** Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write.
- **P2:** NONE

**Proposed C-sufficiency verdict:** PROPOSED_C_SUFFICIENT


## 5. Proposed acceptance and stop gates

**Future positive test:** Compare manual/deterministic placement against a pilot reacting to a future provider change; trace chosen revision to dispatched task and outcome, reject stale or revoked grant.

**Future negative test:** Existing permitted APIs plus external record already close the function equivalently, or native addition cannot preserve scoped grant/receipt and later outcome linkage.

**Proposed falsifier:** Existing permitted APIs plus external record already close the function equivalently, or native addition cannot preserve scoped grant/receipt and later outcome linkage.

**Validation state:** NOT_RUN


## 6. Independent paths

**Original-native contribution:** Prepare a bounded native experiment only when separately authorized; no new outreach or code in this synchronization. Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write.

**Profile / Skills:** No additional methodology change identified in this scoped reconciliation.

**Domain fork:** NONE


## 7. Cost hypothesis

Cost status: NOT_MEASURED. Compare equivalent native and composed tasks; no savings asserted.

## 8. Decision / handoff

**Proposal-stage decision:** GO

**Research disposition:** NEEDS_EVIDENCE

**Decision reason / next permitted step:** Existing authorized ServicePrincipal can select a permitted TeamRef, freeze provider/model and dispatch. Human-only resource changes and deterministic role selection remain P. Maintainer proposes external controller pilot first and a possible narrow revocable grant; no claim of native autonomous S4. Prepare a bounded native experiment only when separately authorized; no new outreach or code in this synchronization. Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write.

**Agent/developer handoff:** [constructor-sufficiency.md](constructor-sufficiency.md) and [roadmap.md](roadmap.md)

**Rights and publication:** MIT per current original repository metadata; exact parent and push permission verified; ACTIVE/ALLOW at meta b86b5a25e53a0cbd8336f9b78b17c50871da97af. Prior contributor/formality review is historical; no current public consent or implementation authorization sought. No change to product branch, original Issue, fork Issue, existing publication receipt or draft.

**AI disclosure:** AI-assisted static review; native tests and independent review not claimed.
