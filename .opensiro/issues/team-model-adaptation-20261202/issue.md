# ATO — S4=P -> S4=C (Opensiro roadmap)

**PLAN_ONLY · proposal-stage GO · research NEEDS_EVIDENCE · DRAFT — NOT PUBLISHED**

**One-sentence proposal:** Add an optional first-party S4 policy/decision/outcome receipt so a developer-composed controller can adapt future TeamAgent dispatches from external/future evidence while project admins retain the candidate allowlist and grant boundaries.
**Canonical decision receipt:** [roadmap.md](roadmap.md).
**Technical companion:** [constructor-sufficiency.md](constructor-sufficiency.md).
**Working fork:** opensiro-contributions/agent-task-orchestrator.
**Case:** .opensiro/issues/team-model-adaptation-20261202 on opensiro/meta.

## 1. Why Opensiro and central accepted VSM assessment
Opensiro explores reusable VSM-informed construction paths to reduce total harness engineering cost; a hypothesis, not proven savings.
ACCEPTED HISTORICAL INDEX: [ATO assessment](https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/at/ato.md), reviewed 2026-12-01 at 08d7cfa33d8400da2c56406cd1f5f3d93c221bc0, Profile 0.2.4 / Methodology 0.3.8. S1=A · S2=C · S3=C(P) · S3*=A · S4=P · S5=P. Ownership categories, not quality ranks: A autonomous owner, C developer-composed autonomous owner, P parent-governed, C(P) separate parent mode.
**Repository-wide audit:** [Current HEAD](https://github.com/Aias00/agent-task-orchestrator/commit/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4), primary Go service, parent DAG, team resources/placement, dispatch, insights, auth, provider capabilities, workbench and docs; legacy Python excluded. Current HEAD is 265 commits ahead of accepted review ref. The 15 subsequent commits add acceptance provenance, quota recovery, progress notifications and operational hardening; the S4-relevant Go seams are unchanged. Targeted static S4 source review; no runtime/provider validation.

| Function / plain-language role | Historical Index state | Current owner / closure | Priority |
| --- | --- | --- | --- |
| **S1 · Operations** | A | Configured worker and runtime checks | Already A |
| **S2 · Coordination** | C | Parent sibling conflict repair and controller resolution | Already C |
| **S3 · Current management** | C(P) | Parent engine and composed controller, human mode | Already C(P) |
| **S3* · Independent review** | A | Read-only reviewer and host checks | Already A |
| **S4 · Future adaptation** | P | Human manager owns prospective adaptation; ServicePrincipal can select a permitted TeamAgent per dispatch; no S4 receipt | P0 |
| **S5 · Identity/policy** | P | Human administrator and protected workspace owner | Parent reserved |

**Priority rationale:** S4 can reuse native TeamAgent, dispatch and insights paths, but they do not yet bind external/future evidence to an adaptation decision and its later outcome. S5 remains parent-owned; other functions are not targets.
**Deliberate exclusions / methodology challenge:** No ServicePrincipal resource write, provider installation, credential access, in-run model switch or fallback. Existing APIs may already suffice; if so prefer documentation or no product change. Human grant ownership remains.
**Contributor / maintainer interests (OPTIONAL):** NOT_STATED.

## 2. Selected construction hypothesis and operator outcome
**Target transition:** S4=P -> S4=C
Add the C mode while preserving the existing P mode; if both remain supported, the eventual state should be C(P).
**Function-specific disturbance:** HYPOTHETICAL external changes in provider/model capability, availability, cost, security or future task requirements may make the current TeamAgent choice less suitable for later tasks.
**Proposed C capability (P0):** A project-admin-owned finite TeamAgent allowlist plus an immutable S4 decision receipt. A developer-composed controller observes external/future signals and prior outcomes, chooses one permitted TeamAgent ref for a future dispatch, and receives a linked outcome. It cannot mutate the underlying resource or widen its grant.
**Best native operator alternative:** A human manager edits the versioned TeamAgent model; a configured ServicePrincipal can already choose an allowed TeamAgent ref through TeamPlacement.Agent and QueueIssueDispatch, then inspect ProjectInsights. An external controller can keep its own adaptation history.
**Expected user benefit:** HYPOTHETICAL reduced repeated human intervention; not measured.
**Architectural sufficiency argument:** Existing APIs expose per-dispatch selection and generic run/usage/failure/capacity evidence. They do not expose a first-party S4-specific policy/receipt binding external/future signals, adaptation options, decisive choice, later dispatch and returned outcome. A new contract is justified only if this correlation adds value beyond external composition.

## 3. Existing native work versus missing construction
**Track A — native coverage:** [SaveTeamResource](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/application/team_resources.go) is human-only; a ServicePrincipal may be granted ProjectMember and TeamAgent User access, read its permitted TeamAgent refs, and choose one via [TeamPlacement](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/application/team_placement.go) and [QueueIssueDispatch](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/application/project_dispatch.go). [ProjectInsights](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/transport/gateway/insights.go) exposes general evidence. The current [QwenPaw design note](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/docs/qwenpaw-reference-design.md) excludes in-run model switching and defers an advisor pending demand. Bounded original Issue/PR and archive/fork searches found no matching proposal; not global novelty proof.
**Track B — independent on-top C construction:** Optional TeamAdaptationPolicy and immutable decision/outcome receipt connecting external/future signal, finite approved TeamAgent options, controller choice, exact future dispatch and returned outcome. No resource-write permission.
| C requirement | Native A | Missing B |
| --- | --- | --- |
| Evidence and options | ProjectInsights and task evidence are generic | Policy records external signal, evidence and candidate options |
| Decisive choice | ServicePrincipal can choose a permitted TeamRef per dispatch | Decision is explicit, policy-bound and attributable |
| Future effect | Dispatch freezes selected TeamRef/model | Receipt links decision to exact future dispatch/revision |
| Feedback | General ProjectInsights and task evidence | Outcome is correlated to original adaptation decision |
**Distinctness and falsifier:** This is not a new model-write permission and not a duplicate of TeamPlacement. If existing APIs plus an external controller already provide a sufficiently durable S4 loop, prefer documentation or no product change. If only per-task routing exists, the S4-specific receipt remains distinct.

## 4. Priorities and minimum sufficient result
- **P0:** Optional TeamAdaptationPolicy, decision receipt, future dispatch binding and linked outcome.
- **P1:** Admin-owned finite allowlist, current model/provider qualification, resource/grant revalidation, stale/revoked rejection and immutable correlation.
- **P2:** NONE.
**Proposed C-sufficiency verdict:** PROPOSED_C_SUFFICIENT only if the first-party contract specifically exposes the S4 decision/feedback path and the developer composes the autonomous adaptation actor. Existing P remains available; expected resulting state is C(P).

## 5. Proposed acceptance and stop gates
**Future positive test:** Two distinct qualified TeamAgent refs; a future-relevant signal changes; the controller selects one permitted ref; a later dispatch freezes the exact model/resource revision; the actual run/check/review/acceptance outcome is linked to the decision.
**Future negative test:** No actor/evidence, unqualified model, stale revision, revoked User grant, changed policy, unsupported node, attempted resource/grant mutation or already frozen task must not cause unauthorized change or fallback.
**Proposed falsifier:** Existing TeamResources + TeamPlacement + QueueIssueDispatch + ProjectInsights already close a durable S4 loop; no external/future demand exists; outcome evidence cannot be linked; or the policy does not improve over manual/deterministic alternatives.
**Validation state:** NOT_RUN

## 6. Independent paths
**Original-native contribution:** Discuss the optional policy/decision/outcome contract or ask for a documentation-only example using existing APIs.
**Profile / Skills:** No correction indicated.
**Domain fork:** NONE.

## 7. Cost hypothesis
NOT_MEASURED. Compare manual versus composed choice with matched future tasks; count effort, mistakes and upkeep.

## 8. Decision / handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Decision reason / next permitted step:** Current source shows bounded per-dispatch model choice but no dedicated S4 adaptation receipt. The proposal is narrow and falsifiable; no empirical advantage or demand is claimed. Complete authenticated history and exact payload gates, then show the full Issue for separate owner approval.
**Agent/developer handoff:** [constructor-sufficiency.md](constructor-sufficiency.md) and [roadmap.md](roadmap.md).
**Rights and publication:** MIT; original Issues enabled, Discussions disabled; current tree scan found no native Issue template, CONTRIBUTING, CLA or DCO. Fork state ACTIVE/ALLOW. Original Issue remains DRAFT — NOT PUBLISHED; no comment, PR, code change or new authority.
**AI disclosure:** AI-assisted source review and drafting. No native tests, runtime/provider validation, independent human technical review, maintainer endorsement, measured benefit or Index grade change is claimed.
