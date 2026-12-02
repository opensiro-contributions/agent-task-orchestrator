# ATO — bounded S4 adaptation for future team dispatches

## Identity and pins
- Receipt contract: proposal-gate
- Original repository: Aias00/agent-task-orchestrator
- Original HEAD: c9bbd8263a77c9bb7f14e02f27b96da9329e53c4
- Observed at: 2026-12-02
- Accepted Index assessment: https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/at/ato.md
- Accepted assessment blob SHA: 3bae8f3606c80fa170e19bf0dd882b74fd6cae66
- Accepted review ref: 08d7cfa33d8400da2c56406cd1f5f3d93c221bc0
- Accepted reviewed at: 2026-12-01
- Accepted VSM vector: S1=A · S2=C · S3=C(P) · S3*=A · S4=P · S5=P
- System in focus: One project-facing primary Go service, parent DAG and team workbench; not legacy Python compatibility, upstream engineering organization or agent internals.
- Accepted Profile version: 0.2.4
- Accepted Methodology version: 0.3.8
- Profile and Skills: accepted Profile 0.2.4 / Methodology 0.3.8; current Profile main 12c23de53b039bc01fba92c9f837498b0cb1e6f3 and Skills main e83aba26f4be61c0a441ec269e7d4a26f9ad4366 (assess-vsm-harness 0.3.9, same Profile semantics and positive threshold); current Upstream main 6281adbff6ba8303f9b17db55c7166e02ac21bf6 (v0.18.3).
- Freshness: current original HEAD c9bbd8263a77c9bb7f14e02f27b96da9329e53c4 is 265 commits ahead of accepted review ref 08d7cfa33d8400da2c56406cd1f5f3d93c221bc0. Targeted current-source recheck covers TeamAgent resource ownership, ServicePrincipal reachability, TeamResources visibility, TeamPlacement, QueueIssueDispatch, ProjectInsights and model-routing design. The 15 subsequent commits add acceptance provenance, quota recovery, progress notifications and operational hardening; TeamAgent/dispatch/insights/auth seams are unchanged. Quota recovery preserves account/provider/model binding, not prospective model adaptation. Historical Index vector remains pinned and is not silently regraded.
- Repository-wide source map: https://github.com/Aias00/agent-task-orchestrator/tree/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4 — primary Go runtime/worker/review, parent engine/control, project/team resources and placement, dispatch, insights, provider doctor/capabilities, REST/MCP/CLI auth, SQLite/Postgres, workbench and docs; legacy Python compatibility excluded. Targeted static source review; no provider/runtime execution.
- Target transition: S4=P -> S4=C
- Proposed C construction: Optional first-party S4 policy/decision receipt linking external/future signals, allowed TeamAgent options, composed controller choice, exact future dispatch, and returned outcome. Add C while preserving the existing P mode; expected post-implementation state is C(P).
- C sufficiency falsifier: Existing ServicePrincipal + TeamResources + TeamPlacement + QueueIssueDispatch + ProjectInsights composition already closes a sufficiently durable external/future adaptation loop; or no demand, no reliable outcome correlation, or no improvement over the native alternative.

## Rights and authority
MIT license at current HEAD. Original Issues enabled; Discussions disabled. Current tree scan found no native Issue template, CONTRIBUTING, CLA or DCO file; this does not prove no external policy. Working fork opensiro-contributions/agent-task-orchestrator verified parent/push/admin; metadata writes remain fork-local on opensiro/meta. Fork owner state ACTIVE/ALLOW was recorded at 3523b856b7ac5f2a286c92b09a20fd1261d09f8f and confirmed by readback. No original Issue, comment, PR, product-code change or new authority has been created.

## Existing work / overlap
Current source-backed native path:
- TeamAgent resources are versioned and contain Provider, Model, Role, Protocol, Users, Managers, repository/node scope, skills and capabilities.
- SaveTeamResource requires HumanPrincipal. A human TeamAgent manager may update model/instructions/skills, but cannot change Users, Managers, repositories, nodes, provider, role, protocol, disabled state or capabilities; project admins own those grant/placement boundaries.
- A configured ServicePrincipal may be a non-guest ProjectMember and a TeamAgent User. TeamResources exposes only its permitted TeamAgent refs and redacts instructions/users/managers. It cannot write TeamAgent resources.
- QueueIssueDispatch accepts an authorized project caller. TeamPlacement.Agent can select an explicit permitted TeamRef; role-only selection is deterministic and sorts available refs by name. Dispatch freeze binds TeamRef, Provider, Model, node, instance, role, required capabilities and selection reason.
- ProjectInsights is available to authorized project members and exposes run, usage, failure and capacity evidence.
- The current path therefore supports per-dispatch selection among pre-authorized models. This is task-level placement, not by itself an outside-and-then S4 loop: no first-party policy/receipt binds external/future signal, adaptation options, chosen option, later dispatch and subsequent outcome.
- The current qwenpaw-reference-design.md explicitly excludes in-run automatic model switching and defers a read-only advisor until demand is demonstrated. This proposal is optional and future-dispatch-only.
- No TeamAdaptationPolicy, S4 decision receipt or model-adaptation outcome-link contract was found in the current Go source.
- Bounded publication discovery on 2026-12-02 found no matching original Issue/PR or prior OpenSiro publication and no search errors. Archive ledgers at 5e641ec9401b40800080791b2e490491522b1734 were CHECKED_BOUNDED; historical inventory is incomplete and this is not global novelty proof.

- The new [provider quota recovery](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/provider/quota.go) requires the same account/provider/model binding for resumption; it is not prospective selection among models for later tasks.

## Parallel contribution-on-top review
- Evaluation object: Optional S4 policy and receipt for evidence-backed adaptation of future TeamAgent dispatches.
- Existing-work overlap: Human-managed versioned resources, ServicePrincipal-scoped per-dispatch TeamRef selection, deterministic role-based placement, frozen model binding, and generic ProjectInsights.
- Our on-top contribution: A first-party S4-specific policy/decision/outcome contract. It does not add ServicePrincipal resource-write access or replace current TeamAgent placement.
- Incremental benefit: HYPOTHETICAL improved traceability and less repeated manager intervention when external model/provider conditions or future task requirements change; no measured benefit.
- Decision scope: One project, finite admin-approved TeamAgent refs/models, future dispatches only, no mutation of TeamAgent resources or S5 grants.

## Function ownership
- S1 disposition: A; runtime worker/executor, no target.
- S2 disposition: C; parent coordination/conflict repair, no target.
- S3 disposition: C(P); current control and parent/operator modes, no target.
- S3* disposition: A; independent read-only review and checks, no target.
- S4 disposition: P; human manager/admin owns future adaptation decisions today. Target is an additive C constructor, not replacement of P.
- S5 disposition: P; human project administrator and protected workspace owner retain identity/grant authority.
- Mode rationale: TeamPlacement can choose an already authorized agent for a task, but it does not supply the prospective external model, adaptation options and linked feedback loop required for S4. If the proposed C mode is added while human adaptation remains, the resulting state should be C(P).

## Capability priority
- Priority rationale: S4 has a concrete future capability seam and a source-backed parent mode. The existing dispatch API is not misrepresented as an S4 adaptation loop; the proposed contribution is limited to policy/decision/outcome correlation.
- P0: Optional TeamAdaptationPolicy, decision receipt, future dispatch binding and outcome link.
- P1 dependencies: Admin-owned finite TeamAgent allowlist; current resource/grant/model qualification checks; immutable policy and decision revisions; stale/revoked rejection; future-only dispatch binding; outcome attribution.
- P2 optional: NONE.

## Implementation options
Reuse existing ServicePrincipal authentication, ProjectMember membership, TeamAgent.Users grants, TeamResources, TeamPlacement, QueueIssueDispatch, frozen BoundTeamAgent and ProjectInsights. Do not add a non-human SaveTeamResource operation.
- Human project admin defines an opt-in policy and finite allowlist of existing TeamAgent refs/models, repository scope and future-dispatch conditions.
- Developer composes the autonomous adaptation actor that observes external/future signals and historical task/run evidence, develops options and chooses only within the allowlist.
- A first-party decision receipt records signal/evidence references, option set, chosen TeamRef/model/revision, policy revision, rationale and intended future dispatch.
- Dispatch revalidates current grants, TeamAgent revision, provider/model support, repository, role and node capability; it freezes the exact selection.
- A later receipt links task/run/check/review/acceptance and available usage/cost/latency evidence to the adaptation decision.
- No actor or no valid evidence means the current human/manual path remains. Stale, revoked, unsupported or out-of-scope choices fail closed. Active and pinned work is unchanged.
- Alternative: external controller uses existing APIs and stores its own decision history; if sufficient, prefer a documentation/example contribution or no product change.

## Specification and domain alternatives
No Profile/Skills change indicated. Preserve the accepted historical assessment and use current Profile 0.2.4 / Skills 0.3.9 semantics for the source-relevance check. No domain fork or implementation requested.

## Cost experiment
- Cost status: NOT_MEASURED
- Compare human manager selection, deterministic role-based selection, and a composed controller across matched synthetic future tasks and qualified model options.
- Measure task acceptance/quality, failure rate, cost, latency, selection accuracy, time to adapt, human interventions, false selections and policy/receipt overhead.

## Delivery and publication
- Scenario basis: HYPOTHETICAL
- Proposal-stage decision: GO
- Research disposition: NEEDS_EVIDENCE
- Proposed validation: Native Go synthetic fixture with two distinct qualified TeamAgent refs; external model/provider/task signal change; controller selection; exact future dispatch freeze; linked run/check/review/acceptance outcome; and a second adaptation cycle. Negative cases: no actor, no signal, single option, unqualified model, stale resource, revoked User grant, changed policy, unsupported node, attempted resource/grant mutation, and already frozen task. Compare against manual and deterministic alternatives. Go tests NOT_RUN.
- Validation state: NOT_RUN
- Proposal falsifier: Existing APIs already provide a durable S4 loop; no demand; outcome linkage is unreliable; no improvement over manual/deterministic alternatives; or the proposed contract requires widening S5 or active-task authority.
- Result: NEEDS_EVIDENCE
- External issue: DRAFT — NOT PUBLISHED
- Next action: Complete authenticated history reconciliation and exact title/body validation; then present the complete Issue for separate owner approval. Do not POST before that approval.

- Publication review source HEAD: c9bbd8263a77c9bb7f14e02f27b96da9329e53c4
- Publication review action: original_issue
- Publication review destination: https://github.com/Aias00/agent-task-orchestrator
- Publication review title SHA256: 9189f078c3bd48592b9ece62af5f2895413aa39c5aa480071fa6a40274b178a4
- Publication review body SHA256: e229d144b817f5cb1aee16cba82dd1628f5d1f6802c96622ed7b06dc4edc05c6
- Publication review history SHA256: a5d5094bcaa344430c412e9844048a382fadaca75ef82fc55d6f55feea533b42
- Publication review resolution: NEW_DISTINCT_OUTCOME
- Publication review rationale: Authenticated bounded fork/archive/native search found no matching Issue/PR or prior publication and no search errors; named archive ledgers were checked but historical inventory is not exhaustive. Current source review distinguishes per-dispatch TeamAgent selection from an S4 external/future adaptation loop; the subsequent 15 commits do not change those seams; quota recovery preserves the existing model binding. Exact title/body and current source HEAD are bound separately. No global novelty or measured-benefit claim.
