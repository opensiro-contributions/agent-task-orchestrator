# ATO — source-native C-construction technical contract

**DRAFT — NOT PUBLISHED** · PLAN_ONLY · NOT_RUN

**Canonical decision receipt:** [roadmap.md](roadmap.md) owns all six-function grades and priorities

**Level 1 / Human decision Issue:** [issue.md](issue.md)


## 1. Function-specific construction boundary and methodology checks

**Source and mode boundary:** One project-facing primary Go service, parent DAG and team workbench; not legacy Python compatibility, upstream engineering organization or agent internals. Scope-preserving synchronization against accepted six-function assessment https://github.com/opensiro/vsm-harness-index/blob/ac52a10a90a6a2cecc60ca17ada0c6c9d219a124/assessments/at/ato.md; source-native targeted recheck of ownership and original feedback, not a fresh exhaustive whole-repository search. Original source at https://github.com/Aias00/agent-task-orchestrator/tree/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5; relevant paths [internal/application/team_resources.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/team_resources.go); [internal/application/team_placement.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/team_placement.go); [internal/application/project_dispatch.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/project_dispatch.go); [internal/runtime/executor.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/runtime/executor.go); [internal/runtime/review.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/runtime/review.go); [internal/application/projects.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/projects.go); [docs/mcp-controller.md](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/docs/mcp-controller.md). Prior source survey retained via https://github.com/opensiro-contributions/agent-task-orchestrator/blob/b86b5a25e53a0cbd8336f9b78b17c50871da97af/.opensiro/issues/team-model-adaptation-20261202/roadmap.md.

**Target transition:** S4=P -> S4=C(P)

**Six-function dependencies (S1/S2/S3/S3*/S4/S5):** See canonical dispositions in [roadmap.md](roadmap.md). Existing assessed S1/S2/S3/S3* paths and legitimate parent or out-of-scope S5 remain unchanged. S4 has an original-specific prospective choice/return seam distinct from present task routing. Retain only the previously scoped S4 hypothesis; do not infer other missing functions.

**Function witness:** Compare manual/deterministic placement against a pilot reacting to a future provider change; trace chosen revision to dispatched task and outcome, reject stale or revoked grant. Existing authorized ServicePrincipal can select a permitted TeamRef, freeze provider/model and dispatch. Human-only resource changes and deterministic role selection remain P. Maintainer proposes external controller pilot first and a possible narrow revocable grant; no claim of native autonomous S4.

**Counterfactual owner test:** Existing permitted APIs plus external record already close the function equivalently, or native addition cannot preserve scoped grant/receipt and later outcome linkage.

**Possible methodological negative control:** Do not treat generic event or permission routing as evidence of a discretionary function; Human manager/admin owns resource revision; deterministic placement. Preserve owner-selected, current native authority and separate mode; no forced delegated adoption.

**Contributor / maintainer priorities:** Maintainer asks for small external-controller pilot and evidence, with narrower grant/revocation as possible future native improvement. https://github.com/Aias00/agent-task-orchestrator/issues/1#issuecomment-7434787373


## 2. Source-pinned baseline and parallel native Track A / on-top Track B

**Original native workflow:** Existing authorized ServicePrincipal can select a permitted TeamRef, freeze provider/model and dispatch. Human-only resource changes and deterministic role selection remain P. Maintainer proposes external controller pilot first and a possible narrow revocable grant; no claim of native autonomous S4. [internal/application/team_resources.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/team_resources.go); [internal/application/team_placement.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/team_placement.go); [internal/application/project_dispatch.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/project_dispatch.go); [internal/runtime/executor.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/runtime/executor.go); [internal/runtime/review.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/runtime/review.go); [internal/application/projects.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/projects.go); [docs/mcp-controller.md](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/docs/mcp-controller.md)

**Closest existing solution:** Existing authorized ServicePrincipal can select a permitted TeamRef, freeze provider/model and dispatch. Human-only resource changes and deterministic role selection remain P. Maintainer proposes external controller pilot first and a possible narrow revocable grant; no claim of native autonomous S4.

**Relevant original Issues/PRs:** Historical proposal at [prior canonical receipt](https://github.com/opensiro-contributions/agent-task-orchestrator/blob/b86b5a25e53a0cbd8336f9b78b17c50871da97af/.opensiro/issues/team-model-adaptation-20261202/roadmap.md), prior [Human](https://github.com/opensiro-contributions/agent-task-orchestrator/blob/b86b5a25e53a0cbd8336f9b78b17c50871da97af/.opensiro/issues/team-model-adaptation-20261202/issue.md) and [AI](https://github.com/opensiro-contributions/agent-task-orchestrator/blob/b86b5a25e53a0cbd8336f9b78b17c50871da97af/.opensiro/issues/team-model-adaptation-20261202/constructor-sufficiency.md). Existing original [Issue](https://github.com/Aias00/agent-task-orchestrator/issues/1) is open at readback on 2026-12-08. [Maintainer feedback](https://github.com/Aias00/agent-task-orchestrator/issues/1#issuecomment-7434787373): Maintainer asks for small external-controller pilot and evidence, with narrower grant/revocation as possible future native improvement. Historical publication/drafts are immutable evidence, not the current proposal. Current Index re-review https://github.com/opensiro/vsm-harness-index/issues/3912, merged PR https://github.com/opensiro/vsm-harness-index/pull/3915.

**On-top distinctness:** Optional native prospective decision receipt with explicit authorized alternatives and future dispatch/result correlation; preserve existing human resource and grant ownership. Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write.

**Source ambiguity / rights blockers:** No new publication or implementation approved; native tests not run. MIT per current original repository metadata; exact parent and push permission verified; ACTIVE/ALLOW at meta b86b5a25e53a0cbd8336f9b78b17c50871da97af. Prior contributor/formality review is historical; no current public consent or implementation authorization sought. No change to product branch, original Issue, fork Issue, existing publication receipt or draft.


## 3. Minimal complete S4 first-party C construction

**Required property:** Function-specific lawful decision owner, actual effect and return; Optional native prospective decision receipt with explicit authorized alternatives and future dispatch/result correlation; preserve existing human resource and grant ownership.

**Architectural C-sufficiency argument:** Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write. Human manager/admin owns resource revision; deterministic placement. Preserve owner-selected, current native authority and separate mode; no forced delegated adoption.

**Explicit non-goals:** No widening of parent authority, no unrelated controller or product changes, no external communication.

**Implementation dependency graph:** Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write.


## 4. Priorities, optional alternative and stopping rules

**P0 and P1:** Optional native prospective decision receipt with explicit authorized alternatives and future dispatch/result correlation; preserve existing human resource and grant ownership. Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write.

**P2:** NONE

**Alternative path:** Existing authorized ServicePrincipal can select a permitted TeamRef, freeze provider/model and dispatch. Human-only resource changes and deterministic role selection remain P. Maintainer proposes external controller pilot first and a possible narrow revocable grant; no claim of native autonomous S4.

**Stop:** Existing permitted APIs plus external record already close the function equivalently, or native addition cannot preserve scoped grant/receipt and later outcome linkage.


## 5. Future source-native acceptance — derive tests, do not copy a matrix

**Native test commands and entry points:** NOT_RUN; tests proposed below, no invented command or successful runtime test.

**Positive functional closure:** Compare manual/deterministic placement against a pilot reacting to a future provider change; trace chosen revision to dispatched task and outcome, reject stale or revoked grant.

**Independent alternative (where applicable):** Compare existing owner/native path with proposed scoped decision, no duplicate if equivalent.

**Negative authority and compatibility (where applicable):** Existing permitted APIs plus external record already close the function equivalently, or native addition cannot preserve scoped grant/receipt and later outcome linkage.

**Matched native alternative:** Existing authorized ServicePrincipal can select a permitted TeamRef, freeze provider/model and dispatch. Human-only resource changes and deterministic role selection remain P. Maintainer proposes external controller pilot first and a possible narrow revocable grant; no claim of native autonomous S4.


## 6. Proposal verdict, falsification, evidence ownership and handoff

**Proposal-stage decision:** GO

**Research disposition:** NEEDS_EVIDENCE

**Primary falsifier:** Existing permitted APIs plus external record already close the function equivalently, or native addition cannot preserve scoped grant/receipt and later outcome linkage.

**Validation state:** NOT_RUN

**Ownership of truth:** Profile semantics, Skills method, Index accepted assessment, original project implementation, roadmap.md case decision.

**Cost status:** NOT_MEASURED

**Next permitted action:** Prepare a bounded native experiment only when separately authorized; no new outreach or code in this synchronization. Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write.

**Human backlink:** [issue.md](issue.md)

**case receipt:** [roadmap.md](roadmap.md)

**AI disclosure:** Static AI-assisted reconciliation; no independent review, native test or adoption claim.
