# ATO — reconciled existing Roadmap

## Identity and pins
- Receipt contract: proposal-gate
- Original repository: Aias00/agent-task-orchestrator
- Original HEAD: 44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5
- Observed at: 2026-12-08
- Accepted Index assessment: https://github.com/opensiro/vsm-harness-index/blob/ac52a10a90a6a2cecc60ca17ada0c6c9d219a124/assessments/at/ato.md
- Accepted Index commit: ac52a10a90a6a2cecc60ca17ada0c6c9d219a124
- Accepted assessment blob SHA: 4c25a6c4fa414b5eb87b80929ef5d74c073ab0d6
- Accepted review ref: 44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5
- Accepted reviewed at: 2026-12-08
- Accepted Profile version: 0.2.4
- Accepted Methodology version: 0.3.8
- Accepted VSM vector: S1=A · S2=C · S3=C(P) · S3*=A · S4=P · S5=P
- Assessment freshness source HEAD: 44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5
- Assessment source relevance: NO_MATERIAL_DRIFT
- Assessment source evidence: Same pinned assessed source https://github.com/Aias00/agent-task-orchestrator/commit/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5 (current default HEAD 44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5); no intervening source change.
- System in focus: One project-facing primary Go service, parent DAG and team workbench; not legacy Python compatibility, upstream engineering organization or agent internals.
- Repository-wide source map: Scope-preserving synchronization against accepted six-function assessment https://github.com/opensiro/vsm-harness-index/blob/ac52a10a90a6a2cecc60ca17ada0c6c9d219a124/assessments/at/ato.md; source-native targeted recheck of ownership and original feedback, not a fresh exhaustive whole-repository search. Original source at https://github.com/Aias00/agent-task-orchestrator/tree/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5; relevant paths [internal/application/team_resources.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/team_resources.go); [internal/application/team_placement.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/team_placement.go); [internal/application/project_dispatch.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/project_dispatch.go); [internal/runtime/executor.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/runtime/executor.go); [internal/runtime/review.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/runtime/review.go); [internal/application/projects.go](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/internal/application/projects.go); [docs/mcp-controller.md](https://github.com/Aias00/agent-task-orchestrator/blob/44ee7d3ebc858e9e5f286a28fa8de3793e71cbb5/docs/mcp-controller.md). Prior source survey retained via https://github.com/opensiro-contributions/agent-task-orchestrator/blob/b86b5a25e53a0cbd8336f9b78b17c50871da97af/.opensiro/issues/team-model-adaptation-20261202/roadmap.md.

## Rights and authority
MIT per current original repository metadata; exact parent and push permission verified; ACTIVE/ALLOW at meta b86b5a25e53a0cbd8336f9b78b17c50871da97af. Prior contributor/formality review is historical; no current public consent or implementation authorization sought. No change to product branch, original Issue, fork Issue, existing publication receipt or draft.

## Existing work / overlap
Historical proposal at [prior canonical receipt](https://github.com/opensiro-contributions/agent-task-orchestrator/blob/b86b5a25e53a0cbd8336f9b78b17c50871da97af/.opensiro/issues/team-model-adaptation-20261202/roadmap.md), prior [Human](https://github.com/opensiro-contributions/agent-task-orchestrator/blob/b86b5a25e53a0cbd8336f9b78b17c50871da97af/.opensiro/issues/team-model-adaptation-20261202/issue.md) and [AI](https://github.com/opensiro-contributions/agent-task-orchestrator/blob/b86b5a25e53a0cbd8336f9b78b17c50871da97af/.opensiro/issues/team-model-adaptation-20261202/constructor-sufficiency.md). Existing original [Issue](https://github.com/Aias00/agent-task-orchestrator/issues/1) is open at readback on 2026-12-08. [Maintainer feedback](https://github.com/Aias00/agent-task-orchestrator/issues/1#issuecomment-7434787373): Maintainer asks for small external-controller pilot and evidence, with narrower grant/revocation as possible future native improvement. Historical publication/drafts are immutable evidence, not the current proposal. Current Index re-review https://github.com/opensiro/vsm-harness-index/issues/3912, merged PR https://github.com/opensiro/vsm-harness-index/pull/3915.

Existing authorized ServicePrincipal can select a permitted TeamRef, freeze provider/model and dispatch. Human-only resource changes and deterministic role selection remain P. Maintainer proposes external controller pilot first and a possible narrow revocable grant; no claim of native autonomous S4.

## Function ownership
- S1 disposition: A; Configured worker executes coding; NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation
- S2 disposition: C; Conflict receipt and composable controller resolution; NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation
- S3 disposition: C(P); Controller and fenced human parent control; NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation
- S3* disposition: A; Independent reviewer receives diff and returns rework; NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation
- S4 disposition: P; Human manager/admin owns resource revision; deterministic placement; P0 — selected hypothesis
- S5 disposition: P; Human admin grants and latest dispatch authorization; NO_TARGET — existing A/C or scoped parent/bounded absence; no new target in this reconciliation

## Parallel contribution-on-top review
- Evaluation object: Compare manual/deterministic placement against a pilot reacting to a future provider change; trace chosen revision to dispatched task and outcome, reject stale or revoked grant.
- Existing-work overlap: Existing authorized ServicePrincipal can select a permitted TeamRef, freeze provider/model and dispatch. Human-only resource changes and deterministic role selection remain P. Maintainer proposes external controller pilot first and a possible narrow revocable grant; no claim of native autonomous S4.
- Our on-top contribution: Optional native prospective decision receipt with explicit authorized alternatives and future dispatch/result correlation; preserve existing human resource and grant ownership.
- Incremental benefit: HYPOTHETICAL: scoped future decision and returned evidence rather than manual transfer; compare native baseline first.
- Decision scope: Existing case only; construction sufficiency, not product adoption or new outreach.

## Capability priority
- Priority rationale: Existing assessed S1/S2/S3/S3* paths and legitimate parent or out-of-scope S5 remain unchanged. S4 has an original-specific prospective choice/return seam distinct from present task routing. Retain only the previously scoped S4 hypothesis; do not infer other missing functions.
- Target transition: S4=P -> S4=C(P)
- Parent mode witness: Human manager/admin owns resource revision; deterministic placement. Preserve owner-selected, current native authority and separate mode; no forced delegated adoption.
- P0: Optional native prospective decision receipt with explicit authorized alternatives and future dispatch/result correlation; preserve existing human resource and grant ownership.
- P1 dependencies: Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write.
- P2 optional: NONE
- Proposed C construction: Optional native prospective decision receipt with explicit authorized alternatives and future dispatch/result correlation; preserve existing human resource and grant ownership. Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write.
- C sufficiency falsifier: Existing permitted APIs plus external record already close the function equivalently, or native addition cannot preserve scoped grant/receipt and later outcome linkage.
- Scenario basis: HYPOTHETICAL
- Proposal-stage decision: GO
- Research disposition: NEEDS_EVIDENCE
- Proposed validation: Compare manual/deterministic placement against a pilot reacting to a future provider change; trace chosen revision to dispatched task and outcome, reject stale or revoked grant.
- Validation state: NOT_RUN
- Proposal falsifier: Existing permitted APIs plus external record already close the function equivalently, or native addition cannot preserve scoped grant/receipt and later outcome linkage.

## Implementation options
Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write.

## Specification and domain alternatives
Reuse current native path before any additional constructor. No new Profile/Skills issue or domain fork warranted by this synchronization.

## Cost experiment
- Cost status: NOT_MEASURED
Native and proposed options must be compared on the same task; no measured cost reduction.

## Delivery and publication
- Result: NEEDS_EVIDENCE
- External issue: DRAFT — NOT PUBLISHED
- Prior published original: https://github.com/Aias00/agent-task-orchestrator/issues/1 (open); earlier exact payload and events unchanged. DRAFT refers only to this new research revision; no new external action.
- Next action: Prepare a bounded native experiment only when separately authorized; no new outreach or code in this synchronization. Pilot external controller first using exact allowed TeamRef, signal/options/rationale, stable request key, accepted dispatch receipt and actual linked outcome. Add only missing native decision and return/authority link if pilot exposes it; do not grant resource write.
