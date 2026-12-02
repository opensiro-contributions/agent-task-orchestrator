# ATO — scoped team-model adaptation constructor

**Human layer:** [issue.md](issue.md).
**Canonical decision receipt:** [roadmap.md](roadmap.md).
**DRAFT — NOT PUBLISHED** · PLAN_ONLY; NOT_RUN.

## 1. Function-specific construction boundary and methodology checks
**Source and mode boundary:** [original HEAD](https://github.com/Aias00/agent-task-orchestrator/commit/ead9e1b1a113c9e48a2446d3d002f2abfde4e664), project-facing Go orchestration with local/cluster team workbench; Python compatibility and upstream organization excluded.
**Target transition:** S4=P -> S4=C
**Six-function dependencies (S1/S2/S3/S3*/S4/S5):** Use six dispositions in roadmap.md: S3 freeze and S3* checks return operational outcome, S5 admin retains grants, S1/S2 unchanged.
**Function witness:** External model qualification changes or future workload requirements; actor decides model revision for subsequent delivery, not current retry. Human manager currently decides.
**Counterfactual owner test:** Without composed actor, diagnostics/preview and enforcement remain but human still chooses future model.
**Possible methodological negative control:** Single permitted model supplies no discretionary S4 choice; S5 human grant ownership remains.
**Contributor / maintainer priorities:** NOT_STATED.

## 2. Source-pinned baseline and parallel native Track A / on-top Track B
**Original native workflow:** Human manager updates model through [SaveTeamResource](https://github.com/Aias00/agent-task-orchestrator/blob/ead9e1b1a113c9e48a2446d3d002f2abfde4e664/internal/application/team_resources.go); PreviewTeamAgent filters nodes; dispatch uses TeamRef and applyTeamAgent freezes model in [team_placement.go](https://github.com/Aias00/agent-task-orchestrator/blob/ead9e1b1a113c9e48a2446d3d002f2abfde4e664/internal/application/team_placement.go).
**Closest existing solution:** Manual manager revision then explicit future selection; deterministic current placement. provider/team.go, doctor.go and dsh_capabilities.go distinguish diagnosis from qualification.
**Relevant original Issues/PRs:** bounded original state-all listings empty; no competing diff; bounded fork/archive scan and native search found no matching publication or competing Issue/PR.
| Required C link | Track A | Track B | Falsifier |
| --- | --- | --- | --- |
| Evidence/options | DoctorReport, preview, DSH host acceptance | qualified allowed model aliases and outcomes | only current placement |
| Decision | Human-only SaveTeamResource | opt-in model-only grant to composed actor | broad admin or human impersonation |
| Future effect | TeamRef revision, bound dispatch | opt-in revision before freeze and correlated outcome | no actual consumption |
**On-top distinctness:** Advisory-only cannot close choice; per-task fallback is inside-and-now; scoped future revision can close S4.
**Source ambiguity / rights blockers:** No provider tests or measured demand; ACTIVE/ALLOW after owner RESUME; exact approval-time history/payload gates pending.

## 3. Minimal complete S4 first-party C construction
**Required property:** Developer composes autonomous decision owner; host enforces finite options and grant, applies durable later-operation change and returns feedback.
| Component | Existing source | Proposed delta |
| --- | --- | --- |
| evidence | provider/doctor.go, team.go, application/team_placement.go | resource/grant revision, qualified aliases per node and observation epoch, projected outcomes |
| revision | application/team_resources.go, ports/team.go | dedicated scoped operation, validate current principal/grant, allowlist, qualification, expected revision and non-model equality; append revision and receipt atomically |
| future dispatch | application/team_placement.go, docs/go/team-workflow.md | opt-in binding resolves accepted revision before freeze; recheck current grants; persist model and revision with dispatch and outcomes |
**Architectural C-sufficiency argument:** Compose model selection through first-party ports. Reuse validation, placement and product evidence; never impersonate HumanPrincipal. Dedicated operation changes only model field for named resource and rejects stale/revoked/unqualified choices. Explicit opt-in future binding; existing pinned TeamRefs remain immutable. Actor receives outcome of actual later tasks to assess further future options.
**Explicit non-goals:** No provider install, credential handling, new provider/role/protocol, sandbox weakening, acceptance override, S5 transfer or running-task change.
**Implementation dependency graph:** admin envelope and qualified option snapshot -> revision CAS -> future binding and feedback -> native acceptance.

## 4. Priorities, optional alternative and stopping rules
**P0 and P1:** Canonical receipt owns priorities. Bounded model decision plus required authority/evidence/revision/binding closure.
**P2:** NONE.
**Alternative path:** Manual manager revision or advisory-only where admin chooses not to delegate.
**Stop:** No lawful option diversity, no legitimate grant, equivalent C already shipped, or later feedback cannot be correlated.

## 5. Future source-native acceptance — derive tests, do not copy a matrix
**Native test commands and entry points:** [AGENTS](https://github.com/Aias00/agent-task-orchestrator/blob/ead9e1b1a113c9e48a2446d3d002f2abfde4e664/AGENTS.md): go vet ./...; go test -race -count=1 ./...; synthetic temporary ATO_HOME/CODEX_HOME only. Extend application/team_workflow_test.go and integrationtests/team_workflow_test.go. NOT_RUN.
**Positive functional closure:** Two qualified model aliases, composed actor makes prospective evidence-based selection, revision advances, opted-in later task dispatch records model/ref and correlated check outcome.
**Independent alternative (where applicable):** same evidence, different developer policy can lawfully choose alternate alias; absent actor no automatic model update.
**Negative authority and compatibility (where applicable):** missing/revoked grant, stale revision/evidence, unqualified alias, attempted role/provider/sandbox/grant mutation; active and pinned tasks unchanged. Current placement still rejects unavailable node.
**Matched native alternative:** Same synthetic evidence and future tasks with manual SaveTeamResource and explicit TeamRef; compare outcome and human effort.

## 6. Proposal verdict, falsification, evidence ownership and handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Primary falsifier:** no legitimate autonomous model choice, no future consumption or returned evidence, existing equivalent path.
**Validation state:** NOT_RUN
**Ownership of truth:** Profile owns semantics, Skills methodology, Index assessment, original implementation/adoption; roadmap.md owns case.
**Cost status:** NOT_MEASURED.
**Next permitted action:** complete history and exact payload validation before proposing any public Issue.
**Human backlink:** [issue.md](issue.md).
**case receipt:** [roadmap.md](roadmap.md).
**AI disclosure:** Prepared with AI assistance; no native tests or human technical review.
