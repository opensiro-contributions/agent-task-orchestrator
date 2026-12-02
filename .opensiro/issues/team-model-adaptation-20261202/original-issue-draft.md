# Proposal: opt-in S4 adaptation policy for future TeamAgent dispatches — Opensiro VSM architecture review

## Proposal in the project's own terms

**What exists today:** ATO has versioned TeamAgent resources with provider/model/role/protocol fields, human-managed revisions, explicit TeamRef selection at dispatch, and frozen model/resource binding. A configured ServicePrincipal can be granted ProjectMember access and listed as a TeamAgent User; it can then read only its permitted TeamAgent resources, select an allowed TeamRef for a future dispatch, and read project insights. It cannot write TeamAgent resources. Project admins retain the grant and placement boundaries.

**What may be missing:** A first-party S4-specific policy and durable decision/feedback receipt that connects an external or future-relevant change to adaptation options, an agent-owned choice among pre-authorized TeamAgent revisions, a later dispatch, and the actual outcome of that dispatch. Existing TeamPlacement selection is task-level placement; role-only automatic selection is deterministic. ProjectInsights provides general run, usage, failure, and capacity evidence, but no adaptation record ties an external signal and chosen option to a later dispatch and its outcome.

**Closest existing project-native solution:** A developer-composed controller can already use a ServicePrincipal, TeamResources, TeamPlacement.Agent, QueueIssueDispatch, and ProjectInsights to choose among allowed TeamAgent refs. It can keep its own adaptation history outside ATO. The proposed Issue asks whether a small native S4 policy/receipt would add enough durable correlation and boundary enforcement to justify inclusion, or whether the existing composition is sufficient.

**Existing discussion:** The current repository design note [QwenPaw capability analysis](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/docs/qwenpaw-reference-design.md) explicitly excludes in-run automatic model switching and defers a read-only advisor until demand is demonstrated. This proposal is different: optional future-dispatch adaptation only, not runtime fallback. The new [provider quota recovery](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/provider/quota.go) requires the same account/provider/model binding for resumption; it is not prospective selection among models for later tasks. Bounded original Issue/PR searches for model/team/adaptation found no matching discussion; this is not a global novelty claim.

## How we reached this proposal — Opensiro VSM assessment

**Historical assessment:** [ATO Index assessment](https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/at/ato.md) · Index commit 790a0237f4e95e700654a6dd122ea00b7879a599 · assessment blob 3bae8f3606c80fa170e19bf0dd882b74fd6cae66 · reviewed 2026-12-01 at 08d7cfa33d8400da2c56406cd1f5f3d93c221bc0 · Profile 0.2.4 · Methodology 0.3.8. Historical vector: S1=A, S2=C, S3=C(P), S3*=A, S4=P, S5=P. These are ownership categories, not quality or maturity ranks.

**Accepted six-function snapshot (historical Index states, not proposed after-states):**

| Function | Label | Accepted state | Current source-backed owner/closure |
| --- | --- | --- | --- |
| **S1 · Operations** | accepted | A | Configured worker and runtime checks |
| **S2 · Coordination** | accepted | C | Parent coordination and conflict repair |
| **S3 · Current management** | accepted | C(P) | Controller and parent/operator modes |
| **S3* · Independent review** | accepted | A | Read-only reviewer and host checks |
| **S4 · Future adaptation** | accepted | P | Human manager owns prospective adaptation; current TeamAgent choice is per-dispatch |
| **S5 · Identity/policy** | accepted | P | Human project administrator and protected workspace owner |

**State interpretation:** `A` means an autonomous agent owns a closed function; `C` means a first-party function-specific construction path for developer-composed autonomous ownership; `P` means a supported parent-governed mode; `A(P)` and `C(P)` mean an independently evidenced additional parent mode; `—` means a bounded absence of a material first-party path; `?` means unresolved evidence. These are ownership categories, not quality ranks. The accepted vector is historical and is not changed by this proposal.

**Boundary:** One project-facing primary Go service, parent DAG, and team workbench; not legacy Python compatibility, upstream engineering, or the internal design of external agents.

**Current original HEAD:** [c9bbd8263a77c9bb7f14e02f27b96da9329e53c4](https://github.com/Aias00/agent-task-orchestrator/commit/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4), observed 2026-12-02. This is 265 commits ahead of the accepted review ref. Current S4-relevant source was rechecked; the 15 subsequent commits add quota recovery, acceptance provenance, progress notifications and operational hardening without changing TeamAgent/dispatch/insights/auth seams. The accepted historical Index vector was not silently rewritten.

## Why this particular construction?

**Whole-repository prioritization:** The current Go source includes team resources, dispatch placement, project insights, service-principal authentication, provider capability checks, and task/review evidence. The source recheck confirms an existing per-dispatch TeamAgent choice, but no dedicated S4 adaptation policy/receipt. S1/S2/S3/S3*/S5 are not targets in this proposal.

**Construction hypothesis:** Target transition: S4=P -> S4=C. Add a developer-composed S4 mode while preserving the existing human/parent mode. If both remain first-party after implementation, the eventual published state should be S4=C(P), not standalone C.

**Native building blocks:** [TeamAgent resource control](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/application/team_resources.go), [TeamAgent placement and dispatch freeze](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/application/team_placement.go), [QueueIssueDispatch](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/application/project_dispatch.go), [project insights](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/transport/gateway/insights.go), and the current [model-routing design note](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/docs/qwenpaw-reference-design.md).

**Minimal proposed addition:** An optional, project-admin-owned TeamAdaptationPolicy that names permitted TeamAgent refs/models and the future-dispatch scope; a developer-composed controller that records external/future evidence, candidate options, selected TeamRef, policy revision, and rationale; and an immutable adaptation receipt linking that choice to the exact later dispatch and its subsequent run/check/review/acceptance outcome. At dispatch, ATO rechecks the current grant, resource revision, model/provider support, repository, and node constraints. The controller does not mutate TeamAgent resources or expand its own grant.

**Scope exclusions:** No in-run model switching or fallback; no provider installation or credential access; no ServicePrincipal write access to TeamAgent resources; no changes to Users, Managers, repositories, nodes, provider, role, protocol, capabilities, sandbox, or S5 policy; no mutation of active or pinned tasks. Human-managed selection remains available.

## Proposed approach and validation

1. Keep SaveTeamResource human-only. Reuse the existing ServicePrincipal, ProjectMember, TeamAgent.Users, TeamResources, TeamPlacement, QueueIssueDispatch, and ProjectInsights paths.
2. Let a human project admin opt in a finite allowlist of existing TeamAgent refs/models, repository scope, and future-dispatch policy. The composed controller may choose only within that envelope.
3. Persist an S4 decision receipt containing the external/future signal digest, evidence references, candidate set, selected TeamRef/model/revision, policy revision, rationale, and intended future-dispatch scope.
4. At dispatch, revalidate current grants, resource revision, provider/model support, role, repository, and node capability; freeze the exact selection into the dispatch record. Reject stale, revoked, unsupported, or out-of-scope choices without fallback.
5. Link later task/run/check/review/acceptance and available usage/cost/latency evidence back to the decision for the next adaptation cycle. Do not change already frozen work.

**Hypothesized benefit:** Better traceability and potentially less repeated manager intervention when model capability, provider conditions, cost, or future task requirements change. No savings, demand, or quality improvement have been measured.

**How to falsify:** The existing APIs plus an external controller already provide a sufficiently durable and reviewable S4 loop; no meaningful external/future adaptation demand exists; outcome evidence cannot be reliably linked; or the policy does not outperform manual selection and deterministic placement under matched tasks. In those cases, prefer documentation or no product change.

**Cost status:** NOT_MEASURED

Compare manual manager selection, current deterministic role-based placement, and an opt-in controller using matched synthetic tasks and model options.

## Feedback requested

Would a first-party S4 policy/decision receipt add value beyond the existing ServicePrincipal + TeamAgent + dispatch + insights composition? If so, what is the smallest contract that makes the external/future signal, allowed options, decisive choice, later dispatch, and returned outcome auditable without widening authority? If not, should this remain an external controller pattern or documentation example? Maintainers retain all product decisions.

## Three independent ways to participate

- Improve this harness: review the narrow future-dispatch policy/receipt and its authority boundaries.
- Challenge the open specification: correct the S4 function or ownership mapping through the VSM Profile/Skills.
- Explore a domain-specific fork: prototype an external controller using the existing TeamAgent and dispatch APIs without requiring ATO to adopt it.

## Research attribution and AI disclosure

[Opensiro Upstream](https://github.com/opensiro/upstream) · [VSM Profile](https://github.com/opensiro/vsm-harness-profile) · [VSM Skills](https://github.com/opensiro/vsm-harness-skills) · [VSM Index](https://github.com/opensiro/vsm-harness-index)

**AI involvement:** AI-assisted source review and proposal drafting. This is a hypothetical design proposal, not an implementation, runtime test, measured benefit, maintainer endorsement, or new Index grade.
