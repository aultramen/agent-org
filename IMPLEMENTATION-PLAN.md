# Implementation Plan — Hermes-Native Autonomous Engineering Organization

## Goal
Implement a practical operating system on this server for multi-agent parallel delivery with fast execution, traceability, proactive monitoring, and self-improvement.

## Architecture
Use Hermes as the primary execution and orchestration engine. Keep board/kanban as lightweight task memory. Establish proof gates, role templates, cron monitors, and skill capture as standard operations.

## Workdir
`/home/ubuntu/agent-org/`

---

## Phase 1 — Foundation

### Task 1: Create canonical docs
**Objective:** Establish the source-of-truth docs.

Files:
- `BLUEPRINT.md`
- `IMPLEMENTATION-PLAN.md`
- `RUNBOOK.md`
- `templates/`

Verification:
- all files exist under `/home/ubuntu/agent-org/`

### Task 2: Define the operating model
**Objective:** Freeze the non-negotiable rules.

Rules to adopt:
- Hermes is the primary executor
- board is not source of truth
- every closure requires proof
- direct path for hotfixes/UAT blockers
- swarm path for large initiatives
- cron path for ongoing ops

Verification:
- rules documented in `BLUEPRINT.md`

### Task 3: Define agent roster
**Objective:** Standardize specialist roles.

Roles:
- orchestrator
- backend-worker
- frontend-worker
- qa-uat-worker
- security-worker
- devops-release-worker
- research-product-worker
- product-manager-worker
- learning-worker

Verification:
- roster documented in `RUNBOOK.md`

---

## Phase 2 — Execution Framework

### Task 4: Create templates
**Objective:** Remove ambiguity from new work intake.

Create:
- `templates/project-brief.md`
- `templates/task-brief.md`
- `templates/blocker-report.md`
- `templates/closure-proof.md`
- `templates/postmortem.md`

Verification:
- templates are present and reusable

### Task 4A: Define git and GitHub operating model
**Objective:** Make branch/worktree/PR/CI behavior native to the system.

Define:
- direct branch mode
- worktree swarm mode
- PR draft-by-default rule
- CI auto-fix loop
- merge policy by risk level
- cleanup rules

Verification:
- `GITHUB-OPERATING-MODEL.md` exists and is referenced by runbook

### Task 5: Define project state schema
**Objective:** Keep lightweight traceability.

Create:
- `state/project-state.md`
- optional `state/current-focus.md`

Fields:
- ID
- title
- owner
- status
- blocker
- proof
- next action
- updatedAt

Verification:
- one sample state file exists

### Task 6: Define execution mode selection rules
**Objective:** Decide when to use direct, swarm, or durable modes.

Decision matrix:
- small bug / urgent prod issue -> direct path
- multi-domain feature -> swarm path
- recurring monitor -> cron path

Verification:
- matrix documented in `RUNBOOK.md`

---

## Phase 3 — Self-Improvement Framework

### Task 7: Define skill capture rules
**Objective:** Ensure the system learns from real work.

Create policy:
- any hard task (>5 tool calls, debugging, non-obvious workflow) -> create/patch skill
- postmortem after repeated blocker
- patch stale skills immediately

Verification:
- policy documented in `RUNBOOK.md`

### Task 8: Define memory rules
**Objective:** Keep memory useful and compact.

Rules:
- save durable user/system facts only
- do not store temporary task progress
- use session recall for historical context

Verification:
- memory policy documented

---

## Phase 4 — Proactive Operations

### Task 9: Define cron monitor set
**Objective:** Make the system proactive.

Initial monitors:
- stalled-work monitor
- missing-proof monitor
- service-health monitor
- daily executive summary
- research backlog / source-harvest monitor (optional after pilot)

Verification:
- monitor list documented with trigger conditions

### Task 10: Define escalation contract
**Objective:** Make blocked work actionable.

Escalation output must include:
- issue/task ID
- root cause
- owner
- exact next action
- whether human decision is required

Verification:
- escalation format documented and templated

### Task 11: Add discovery and learning layer
**Objective:** Make the system capable of product discovery and domain learning before build.

Add:
- llm-wiki integration
- product-manager-worker
- learning-worker
- premortem workflow for high-cost decisions

Verification:
- discovery/docs/governance artifacts exist and are referenced by blueprint/runbook

---

## Phase 5 — Pilot Operation

### Task 12: Run one real project using the model
**Objective:** Validate the system on real work.

Suggested pilot:
- DBaaS discovery + implementation pilot
- include product discovery, research-to-wiki, premortem, plan, execution, and GitHub delivery flow

Flow:
1. brief
2. plan
3. parallel execution
4. verification
5. postmortem
6. skill capture

Verification:
- completed pilot with artifacts and proof

### Task 13: Refine the system after pilot
**Objective:** Close design gaps discovered in real use.

Review:
- where workers stalled
- where proof was weak
- which skills were missing
- which monitors should be added

Verification:
- updated docs + new/updated skills

---

## Immediate Next Implementation on This Server
1. use `/home/ubuntu/agent-org/` as the operating root
2. keep Hermes as the primary active executor in Telegram/CLI
3. use todo/board minimally for traceability only
4. create the 4 base templates first
5. start with one pilot project
6. add cron monitors only after the first pilot reveals real failure modes

---

## Success Criteria
The system is successful when:
- small issues are fixed fast via direct path
- large workstreams run in parallel with clear ownership
- every closed task has proof
- blocked work escalates with exact next action
- solved problems become reusable skills
- operations become more reliable over time, not more bureaucratic
