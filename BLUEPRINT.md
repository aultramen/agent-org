# Hermes-Native Autonomous Engineering Organization Blueprint

## Goal
Membangun organisasi agent yang:
- paralel multi-agent
- cepat eksekusi seperti Hermes direct
- traceable seperti board system
- self-improving via skills + memory
- proaktif via cron/monitor loops
- mampu mengerjakan riset, build, QA, UAT, pentest, deploy hingga production-ready

---

## Core Principle
- **Hermes = brain + execution engine**
- **Board/Kanban = visibility + ownership + audit**
- **Proof = source of truth**
- **Skills = compounding intelligence**
- **Cron = proactive operations**

Do not use the board as the primary execution engine.
Do not accept `done` without proof.

---

## System Layers

### 1. Orchestrator Layer
Single primary orchestrator responsible for:
- intake goal
- break into milestones/tasks
- decide parallelization
- assign workers
- verify outputs
- close/reopen/escalate
- create/patch skills after hard tasks

### 2. Execution Swarm Layer
Worker roles:
- backend-worker
- frontend-worker
- qa-uat-worker
- security-worker
- devops-release-worker
- research-product-worker
- product-manager-worker
- learning-worker

Rules:
- workers execute; orchestrator governs
- workers must return artifacts/proof
- workers are not trusted by status text alone

### 3. Learning Layer
Knowledge compounds through:
- persistent memory
- skills
- session recall
- reusable templates
- postmortems
- llm-wiki knowledge base
- research-to-skill synthesis

### 4. Traceability Layer
Use a lightweight board for:
- task ID
- owner
- status
- blocker
- proof summary
- next action
- updatedAt

Keep state minimal.

### 5. Product & Discovery Intelligence
Use dedicated product/discovery capabilities for front-loaded thinking:
- product-manager-worker for roadmap/PRD/feature ideation
- learning-worker for URL-driven or self-directed research
- llm-wiki for persistent interlinked domain knowledge
- premortem for failure-mode forecasting before high-cost commitments

---

## Role Design

### Orchestrator
Responsibilities:
- planning
- decomposition
- routing
- integration
- verification
- escalation
- learning capture

### Backend Worker
Scope:
- API
- auth
- tenancy
- DB
- rate limit
- services

Required outputs:
- patch/files changed
- API/runtime proof
- tests

### Frontend Worker
Scope:
- UI/UX
- forms
- state binding
- empty-state semantics
- dashboard flows

Required outputs:
- patch/files changed
- browser proof
- regression note

### QA/UAT Worker
Scope:
- browser validation
- regression
- acceptance matrix
- closure proof

Required outputs:
- PASS/FAIL
- screenshots/evidence
- exact repro path

### Security Worker
Scope:
- XSS
- SQLi
- auth abuse
- IDOR
- rate limiting
- exploit validation

Required outputs:
- exploit repro
- fixed behavior proof
- severity/remediation

### DevOps/Release Worker
Scope:
- services
- deploy
- env
- health
- release checks
- rollback readiness

Required outputs:
- service/deploy proof
- health checks
- rollback note

### Research/Product Worker
Scope:
- requirement clarification
- spec drafting
- competitor/tech research
- acceptance criteria

Required outputs:
- concise decision memo
- spec update
- open questions

---

## Execution Modes

### Mode A — Direct Fix Path
Use for:
- hotfixes
- bugfixes
- UAT blockers
- env issues

Flow:
1. orchestrator inspects code/runtime directly
2. patch minimal solution
3. verify with proof
4. update board
5. capture skill if needed

### Mode B — Parallel Swarm Path
Use for:
- multi-domain features
- full product buildout
- production readiness waves

Flow:
1. orchestrator writes plan
2. split workstreams
3. run workers in parallel
4. collect artifacts
5. integrate + verify
6. close tasks

### Mode C — Durable Operations Path
Use for:
- monitoring
- periodic verification
- recurring summaries
- health/release oversight

Flow:
1. cron monitor runs
2. inspect live state
3. comment/escalate/fix
4. stay silent when no meaningful change

---

## Proof-Gated Closure Contract

A task is not done unless proof exists.

### Backend proof
- changed file(s)
- curl/API output
- tests pass
- migration note if relevant

### Frontend proof
- changed file(s)
- browser/screenshot/DOM proof
- state semantics verified

### QA/UAT proof
- use case ID
- exact path
- PASS/FAIL
- screenshot/log

### Security proof
- repro before
- blocked/fixed after
- exact status/response behavior

### Release proof
- service status
- health endpoints
- deployment result

---

## Workflow Rules

1. `done` without proof = invalid
2. board status never overrides code/runtime truth
3. small issue -> direct execution path
4. large feature -> orchestrated parallel swarm
5. every hard solved problem -> new/updated skill
6. cron monitors must be active, not passive
7. stale sessions must be reset; do not trust resumed stale context on critical issues

---

## Traceability Model
Minimal fields per task/issue:
- ID
- title
- owner
- status
- acceptance gate
- blocker
- proof summary
- next action
- updatedAt

This is enough for audit without heavy bureaucracy.

---

## Learning Flywheel
After any hard/iterative task:
1. identify root cause
2. record exact fix path
3. save/patch skill
4. update operating rule if needed
5. add monitor if the failure can recur silently

---

## Recommended Stack
- Hermes Agent = core brain/execution
- delegate_task = fast parallel workers
- spawned Hermes sessions/tmux = long-lived specialists if needed
- todo/kanban/board = visible state
- cronjob = monitors and periodic ops
- skills + memory = self-improvement
- browser + terminal + file + patch = direct execution toolkit

---

## Final Design Choice
**Hermes-first, board-backed.**

- Hermes does the work
- board records the work
- proof validates the work
- skills improve future work
