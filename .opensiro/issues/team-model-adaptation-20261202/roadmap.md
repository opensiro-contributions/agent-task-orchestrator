# ATO — bounded future team-model adaptation

## Identity and pins
- Receipt contract: proposal-gate
- Original repository: Aias00/agent-task-orchestrator
- Original HEAD: ead9e1b1a113c9e48a2446d3d002f2abfde4e664
- Observed at: 2026-12-01
- Accepted Index assessment: https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/at/ato.md
- Accepted assessment blob SHA: 3bae8f3606c80fa170e19bf0dd882b74fd6cae66
- Accepted review ref: 08d7cfa33d8400da2c56406cd1f5f3d93c221bc0
- Accepted reviewed at: 2026-12-01
- Accepted VSM vector: S1=A · S2=C · S3=C(P) · S3*=A · S4=P · S5=P
- System in focus: One project-facing primary Go service, parent DAG and team workbench; not legacy Python compatibility, upstream engineering organization or agent internals.
- Accepted Profile version: 0.2.4
- Accepted Methodology version: 0.3.8
- Profile and Skills: accepted Profile 0.2.4, Methodology 0.3.8; observed Profile main 12c23de53b039bc01fba92c9f837498b0cb1e6f3, Skills main e83aba26f4be61c0a441ec269e7d4a26f9ad4366, Upstream main 6281adbff6ba8303f9b17db55c7166e02ac21bf6 (v0.18.3).
- Freshness: review same UTC day; HEAD one commit ahead, changing parent engine/local, SQLite tasks, check verification and two integration tests, not team adaptation seam. Historical vector not regraded.
- Repository-wide source map: https://github.com/Aias00/agent-task-orchestrator/tree/ead9e1b1a113c9e48a2446d3d002f2abfde4e664 ; primary Go runtime/worker/review, parent engine/control/conflict repair, application team resources/placement/projects/workflow, provider doctor/team/DSH capabilities, ports/transports, SQLite/Postgres and cluster, Go docs, examples, compatibility Python excluded, CI. Static targeted review; no exhaustive runtime execution.
- Target transition: S4=P -> S4=C
- Proposed C construction: opt-in developer-composed adaptation actor with project-admin model-only grant for named existing team agent, qualified option snapshot, CAS-controlled future revision and later dispatch/outcome feedback.
- C sufficiency falsifier: no legitimate choice between supported qualified model aliases, no durable revision reaching later dispatch, or existing equivalent non-human path; never weaken host acceptance.
## Rights and authority
MIT license at pinned HEAD. AGENTS maintenance guidance; no tracked CONTRIBUTING, CLA/DCO or issue/PR template located by filename scan; absence of external policy is not proof. Original Issues enabled, Discussions disabled. Working fork opensiro-contributions/agent-task-orchestrator verified parent/push/admin, initial default matches original; no prior meta ref. Initial DORMANT/PAUSE replaced by explicit owner RESUME, ACTIVE/ALLOW at 3523b856b7ac5f2a286c92b09a20fd1261d09f8f. No code change or public Issue.
## Existing work / overlap
SHIPPED source: internal/application/team_resources.go SaveTeamResource rejects non-Human principal; managers may alter model/instructions/skills but not grants/provider/role/protocol. team_placement.go chooses available node from selected fixed resource revision and binds it to dispatch. internal/provider/doctor.go and dsh_capabilities.go provide diagnostic/fingerprint/host-acceptance facts, not prospective discretionary adaptation; team.go checks capabilities including live-input witness. Original state-all Issue/PR listing returned zero (bounded check); no observed matching request; no interest inferred. Bounded publication discovery on 2026-12-02 verified one fork/case, archive ledgers at 5e641ec9401b40800080791b2e490491522b1734, no prior matching publication or native Issue/PR search hits, no search errors; not global novelty proof.
## Parallel contribution-on-top review
- Evaluation object: prospective model-only adaptation of one existing project team-agent resource, fixed provider/role/protocol and authority envelope.
- Existing-work overlap: manual manager revision, agent preview, fixed dispatch placement, doctor and explicit DSH probes. Deterministic current capacity ranking is not future model choice.
- Our on-top contribution: first-party scoped adaptation port for developer-composed decision actor, approved options, evidence and revision transaction, dispatch consumption and receipt feedback. Advisory-only retains human decisive owner; per-dispatch fallback is current S3, not S4.
- Incremental benefit: HYPOTHETICAL future tasks can use an authorized revised model without a manager selecting every change; no measured cost or demand.
- Decision scope: one project, named resource and qualified model aliases; no provider installation, active task mutation, new authority, credentials or generic S5.
## Function ownership
- S1 disposition: A; runtime worker/executor, already A, no target.
- S2 disposition: C; parent conflict repair/control, already C, no target.
- S3 disposition: C(P); parent engine/control and controller/operator paths, already C(P), no target.
- S3* disposition: A; independent read-only reviewer and checks, already A, no target.
- S4 disposition: P; human manager decides future resource model; previews and versioned dispatch available; rank 1 P0.
- S5 disposition: P; human membership and grant authority in projects/team_resources; PARENT_RESERVED. Falsifier: legitimate separately delegated ultimate authority, outside this scope.
## Capability priority
- Priority rationale: S4 has concrete future-revision/dispatch seam and missing decision bridge. S1/S2/S3/S3* have A/C paths; S5 human authority explicit.
- P0: bounded model adaptation constructor and future dispatch receipt loop.
- P1 dependencies: project-admin opt-in grant, qualified model evidence per provider/node, expected revision/current permission checks, explicit adoption for future dispatch and outcome attribution.
- P2 optional: NONE
## Implementation options
Reuse resource validation and append-only revision semantics; introduce dedicated non-human scoped operation, not bypass of SaveTeamResource human-only check. Preserve all non-model fields; validate allowlist, qualification and stale/revoked grant in one transaction. Explicit opt-in future-dispatch binding resolves recorded accepted revision before freeze, leaves active/pinned tasks alone. Report accepted/rejected decision, actual dispatch binding and independent outcome back to actor. Developer supplies autonomous policy; host owns enforcement. Alternative: manual revision or advisory-only.
## Specification and domain alternatives
No Profile/Skills change indicated. No separate domain fork or implementation. S5 parent ownership remains; if only one qualified model exists retain current behavior.
## Cost experiment
- Cost status: NOT_MEASURED
Match manager-driven and composed choices across same synthetic evidence, model options and task fixtures; measure intervention effort, correctness, validation and maintenance cost later.
## Delivery and publication
- Scenario basis: HYPOTHETICAL
- Proposal-stage decision: GO
- Research disposition: NEEDS_EVIDENCE
- Proposed validation: native Go synthetic fixture for two distinct qualified options, no actor, revoked/stale grant, unqualified model, concurrent revision, future binding and outcome receipt; old frozen task unchanged. Go vet and race tests per AGENTS/CI.
- Validation state: NOT_RUN
- Proposal falsifier: no autonomous alternative choice or later revision consumption/feedback; policy breach or existing equivalent C.
- Result: NEEDS_EVIDENCE
- External issue: DRAFT — NOT PUBLISHED
Public fork Issues disabled; original Issue draft only. Owner RESUME recorded; exact history/payload/native channel gates and separate consent remain required. No native tests, adoption, publication or grade change claimed.

- Publication review source HEAD: 8ceb9afa4240168d17e84135dc9e7efa1d369f14
- Publication review action: original_issue
- Publication review destination: https://github.com/Aias00/agent-task-orchestrator
- Publication review title SHA256: 62db1c59481812fc9f55c213531712e137084b53148027f699a7b5efbda2f675
- Publication review history SHA256: 69feb0bd77472c29a54e91463430ead81cc3645d2b615f1d2ed7ee77a479fd5b
- Publication review resolution: NEW_DISTINCT_OUTCOME
- Publication review rationale: Bounded fork/archive/native search yielded no matching publications or Issues/PRs. The [two-commit source delta](https://github.com/Aias00/agent-task-orchestrator/compare/ead9e1b1a113c9e48a2446d3d002f2abfde4e664...8ceb9afa4240168d17e84135dc9e7efa1d369f14) adds explicit signed-user Feishu commands and opt-in REST task maintenance, not prospective model-revision authority. SaveTeamResource blob unchanged (8e1248177aa27f9b1f08e79d6d3706fa05c5a7ee). Manual manager selection and explicit TeamRef remain the closest alternative. Distinct hypothetical outcome: bounded composed model-only revision consumed by opted-in future dispatch with feedback, retaining human S5. No runtime benefit established; promotion reserved to owner.
