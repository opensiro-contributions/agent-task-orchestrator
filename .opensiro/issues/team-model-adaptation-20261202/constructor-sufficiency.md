# ATO — scoped team-model adaptation constructor

**Human layer:** [issue.md](issue.md).
**Canonical decision receipt:** [roadmap.md](roadmap.md).
**DRAFT — NOT PUBLISHED** · PLAN_ONLY; NOT_RUN.

## 1. Function-specific construction boundary and methodology checks
**Source and mode boundary:** [current original HEAD](https://github.com/Aias00/agent-task-orchestrator/commit/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4), project-facing primary Go service, parent DAG and team workbench; legacy Python compatibility and upstream organization excluded.
**Target transition:** S4=P -> S4=C
Add C while preserving the existing P mode; expected post-implementation state C(P).
**Six-function dependencies (S1/S2/S3/S3*/S4/S5):** Use roadmap.md dispositions: S1=A and S2=C unchanged; S3=C(P) supplies current control; S3*=A supplies independent review; S4 adds future adaptation; S5=P retains human identity/grant authority.
**Function witness:** External/future changes in provider/model capability, availability, cost, security or task requirements create adaptation options. A controller chooses among finite approved TeamAgent refs for later dispatch; the actual later outcome must return to the adaptation decision. No in-run model switch.
**Counterfactual owner test:** Without a composed adaptation actor, TeamResources, TeamPlacement, dispatch freeze and ProjectInsights remain; human manager still owns prospective adaptation. Existing per-dispatch selection is not itself an S4 policy/feedback loop.
**Possible methodological negative control:** Single permitted model supplies no discretionary S4 choice; S5 human grant ownership remains.
**Contributor / maintainer priorities:** NOT_STATED.

## 2. Source-pinned baseline and parallel native Track A / on-top Track B
**Original native workflow:** Human-only [SaveTeamResource](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/application/team_resources.go); ServicePrincipal may be ProjectMember and TeamAgent User; [TeamPlacement](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/application/team_placement.go) accepts explicit TeamRef or deterministic role selection; [QueueIssueDispatch](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/application/project_dispatch.go) freezes Provider/Model/TeamRef/node; [ProjectInsights](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/internal/transport/gateway/insights.go) exposes general run/usage/failure/capacity evidence.
**Closest existing solution:** A developer-composed controller can select a permitted TeamRef for each future dispatch and keep its own adaptation history. Human manager edits to TeamAgent model remain a parent mode. The current qwenpaw-reference-design.md excludes in-run model switching and defers an advisor pending demand.
**Relevant original Issues/PRs:** Authenticated bounded original Issue/PR searches and named archive/fork ledgers found no matching proposal; archive inventory remains incomplete, so no global novelty claim.
| Required C link | Track A | Track B | Falsifier |
| --- | --- | --- | --- |
| Evidence/options | Generic ProjectInsights and task/run evidence | Policy binds external signal, evidence and finite options | Existing APIs already close the loop |
| Decision | ServicePrincipal can choose permitted TeamRef per dispatch | Controller decision is explicit, policy-bound and attributable | No prospective owner |
| Future effect | Frozen dispatch binds TeamRef/model | Immutable receipt binds exact later dispatch | No durable future consumption |
| Feedback | General run/failure/usage and task evidence | Outcome linked to original adaptation decision | Outcome cannot be correlated |
**On-top distinctness:** Per-dispatch TeamAgent selection is task placement; role-only selection is deterministic routing. The proposed delta is a function-specific outside-and-then policy/decision/feedback contract, not resource mutation or runtime fallback.
**Source ambiguity / rights blockers:** No dedicated TeamAdaptationPolicy or S4 decision/outcome receipt found in current Go source. The 15 subsequent commits leave TeamAgent/dispatch/insights/auth seams unchanged; provider quota recovery pins the previous account/provider/model binding. ServicePrincipal resource writes remain forbidden. No empirical demand or native test evidence; ACTIVE/ALLOW and authenticated exact history/payload gates required.

## 3. Minimal complete S4 first-party C construction
**Required property:** Developer composes the autonomous external/future decision owner; ATO exposes and enforces a finite policy/choice/feedback contract that connects the decision to subsequent operation. The policy records evidence/options and the exact later dispatch/outcome without mutating TeamAgent resources.
| Component | Existing source | Proposed delta |
| --- | --- | --- |
| Authority envelope | ProjectAdmin, ProjectMember, TeamAgent.Users, human-only SaveTeamResource | Admin-owned finite TeamAgent ref/model allowlist and opt-in policy revision; no resource mutation |
| External/future evidence | ProjectInsights, task/run/check/review evidence | Policy-scoped signal/evidence references and option snapshot |
| Decision | TeamPlacement.Agent explicit TeamRef | S4 decision receipt with chosen ref/model, rationale, policy revision and evidence digest |
| Future dispatch | QueueIssueDispatch and frozen BoundTeamAgent | Exact decision-to-dispatch link after current grant/revision/qualification recheck |
| Feedback | General ProjectInsights and task evidence | Outcome receipt linked to decision for next adaptation cycle |
**Architectural C-sufficiency argument:** The proposed primitive is S4-specific because it binds external/future distinctions, adaptation options, the decisive choice, a later dispatch and returned outcome. The developer supplies the autonomous actor and adaptation policy. ATO enforces a finite human-approved candidate set and records exact dispatch/outcome evidence. The existing P mode remains separately selectable, yielding C(P) if both modes ship. If existing APIs plus an external controller already provide equivalent durable closure, no new API is justified.
**Explicit non-goals:** No ServicePrincipal SaveTeamResource/write permission; no provider installation, credentials, grant/membership changes, role/protocol/capability changes, sandbox weakening, active/pinned task mutation, in-run switch/fallback, acceptance override or S5 transfer.
**Implementation dependency graph:** Admin-owned allowlist and policy -> external/future signal and options -> composed controller decision receipt -> current-grant/revision/model revalidation -> future dispatch freeze -> linked run/check/review/acceptance outcome -> next adaptation cycle.

## 4. Priorities, optional alternative and stopping rules
**P0 and P1:** P0 policy/decision/outcome contract; P1 allowlist, qualification, stale/revoked checks, future-only binding and attribution, as recorded in roadmap.md.
**P2:** NONE.
**Alternative path:** External controller uses existing TeamResources/TeamPlacement/QueueIssueDispatch/ProjectInsights with its own durable store; documentation/example only if sufficient.
**Stop:** Existing APIs already provide equivalent S4 closure; no external/future demand; only one qualified option; no reliable outcome link; no measured improvement; or any proposal requires expanding S5 or resource-write authority.

## 5. Future source-native acceptance — derive tests, do not copy a matrix
**Native test commands and entry points:** [AGENTS](https://github.com/Aias00/agent-task-orchestrator/blob/c9bbd8263a77c9bb7f14e02f27b96da9329e53c4/AGENTS.md): go vet ./...; ATO_INTEGRATION_GIT=1 sh scripts/run_go_tests.sh -race; use temporary HOME, ATO_HOME and CODEX_HOME with synthetic fixtures. Candidate extensions: internal/application/team_workflow_test.go and internal/integrationtests/team_workflow_test.go. NOT_RUN.
**Positive functional closure:** Two qualified TeamAgent refs; future signal changes; controller chooses within allowlist; policy decision receipt persists; later dispatch consumes exact ref/model; actual task/check/review/acceptance outcome links back.
**Independent alternative (where applicable):** Under the same signal/task evidence, two developer policies may choose different permitted refs; no actor leaves current human/manual selection unchanged.
**Negative authority and compatibility (where applicable):** Missing/revoked User grant, stale policy/resource revision, unqualified model, unavailable node, altered grant, attempted resource write, unsupported scope or already frozen task cannot change authority or active work. No silent fallback.
**Matched native alternative:** Compare with human manager revision, deterministic role-based selection and external controller using existing APIs; measure quality/acceptance, failures, cost, latency, selection accuracy, human interventions and audit overhead.

## 6. Proposal verdict, falsification, evidence ownership and handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Primary falsifier:** Existing APIs already close a durable S4 loop; no meaningful demand; no reliable future dispatch/outcome correlation; or no benefit over the matched native alternative.
**Validation state:** NOT_RUN
**Ownership of truth:** Profile owns semantics, Skills methodology, Index assessment, original implementation/adoption; roadmap.md owns case.
**Cost status:** NOT_MEASURED
**Next permitted action:** Finish authenticated history reconciliation and exact payload validation, then present the complete Issue for separate owner approval. No POST before that approval.
**Human backlink:** [issue.md](issue.md).
**case receipt:** [roadmap.md](roadmap.md).
**AI disclosure:** Prepared with AI assistance; no native tests, runtime/provider validation, independent human review, adoption or measured benefit is claimed.
