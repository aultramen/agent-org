# Runbook — Operating the Hermes-Native Autonomous Engineering Organization

## Purpose
This runbook defines how to operate the system day-to-day.

---

## Core Operating Rules
1. Hermes is the primary execution engine.
2. Board/kanban is for visibility, not truth.
3. No `done` without proof.
4. Prefer KISS and direct execution for urgent blockers.
5. Use parallel workers only when the task genuinely benefits from concurrency.
6. Capture skills after hard wins.

---

## Standard Modes

### Mode 1 — Fix This
Use for:
- bugfixes
- hotfixes
- UAT blockers
- service/env issues

Default git behavior:
- direct branch mode
- draft PR by default
- CI/proof loop before closure

Flow:
1. inspect live code/runtime
2. patch minimal solution
3. verify with proof
4. update state
5. capture skill if useful

### Mode 2 — Build This
Use for:
- features
- modules
- new product flows
- multi-domain work

Default git behavior:
- direct branch mode for simple work
- worktree swarm mode for parallel-safe work
- draft PRs by default

Flow:
1. orchestrator writes plan
2. split tasks by role
3. run workers in parallel where safe
4. integrate outputs
5. verify proof
6. close tasks
7. capture learnings

### Mode 2A — Discover This
Use for:
- unclear product ideas
- roadmap exploration
- domain learning before build
- URL-driven or internet-driven research

Flow:
1. product-manager-worker frames the product/problem
2. learning-worker gathers sources and synthesizes them
3. llm-wiki is updated
4. skill candidates are proposed
5. if stakes are high, run premortem before implementation
6. hand off to planning/build mode

### Mode 3 — Operate This
Use for:
- monitoring
- summaries
- regression watch
- release readiness

Flow:
1. cron/monitor runs
2. inspect live state
3. if unchanged -> stay silent
4. if blocked/stalled -> escalate with exact next action
5. if action is mechanical and safe -> fix directly

---

## Agent Roster

### Orchestrator
Use when:
- new project arrives
- large task needs breakdown
- blockers need routing
- closure proof needs review

### Backend Worker
Use when:
- issue touches API/auth/DB/services/rate limits

### Frontend Worker
Use when:
- issue touches UI/state/forms/dashboard UX

### Product Manager Worker
Use when:
- feature ideas are still fuzzy
- roadmap or PRD is needed
- you need capability mapping before engineering

### Learning Worker
Use when:
- user provides source URLs
- user wants internet/domain research first
- knowledge should be ingested into llm-wiki
- research should become reusable skill material

### QA/UAT Worker
Use when:
- browser validation or acceptance proof is required

### Security Worker
Use when:
- auth abuse, XSS, SQLi, SSRF, IDOR, pentest, hardening work is required

### DevOps / Release Worker
Use when:
- deploy/release/env/process behavior matters
- rollback/readiness/health concerns exist
- merge/release risk is material

### GitHub / Delivery Rail Rules
- branch/worktree strategy follows `GITHUB-OPERATING-MODEL.md`
- PRs default to draft
- CI is treated as proof, not ceremony
- auto-merge is only allowed for low-risk green changes per policy
### Research/Product Worker
Use when:
- specs, requirements, comparisons, or acceptance clarity are missing

---

## Execution Decision Matrix

### Choose Direct Path when:
- one repo/workdir
- one clear root cause
- urgent
- can be fixed and verified quickly

### Choose Parallel Swarm when:
- backend/frontend/security/QA can move independently
- integration can wait until artifacts return
- user asked for full delivery, not just hotfix

### Choose Durable/Cron path when:
- problem needs ongoing observation
- system health must be watched
- periodic summaries/escalations are useful

---

## Required Proof by Work Type

### Discovery / research output
- source list or source map
- key findings
- wiki pages or knowledge artifacts created/updated
- explicit recommendation or open questions

### Code fix
- file/path changed
- test output or runtime proof
- exact behavior before/after

### UI fix
- browser evidence
- data semantics verified
- no fake placeholder accepted as full closure unless explicitly allowed

### Security fix
- exploit repro before
- blocked/fixed proof after
- exact HTTP/status/result

### Deploy/release
- service health
- endpoint check
- rollback awareness

---

## Blocker Reporting Format
Always report blockers as:
- **Root cause:**
- **Owner:**
- **Impact:**
- **Exact next action:**
- **Needs human decision?:** yes/no

Never report a blocker as vague status only.

---

## Closure Format
Every closure summary should contain:
- what was wrong
- what changed
- proof
- remaining risk (if any)
- whether a skill was created/updated

---

## Learning Rules
Create or patch a skill when:
- task needed multiple tools and reasoning
- root cause was non-obvious
- there was a recurring environment quirk
- a better workflow was discovered
- user correction revealed a stable rule

Do not save temporary progress as memory.

---

## Daily Operation for Owner
You only need to issue one of these commands:
- **Fix X**
- **Build Y**
- **Operate Z**

System expectation:
- I choose direct vs parallel vs durable path
- I return concise status + proof + next action
- I escalate only when a real decision is needed

---

## Recommended First Pilot
Run one real initiative through this model:
- one SaaS capability or product stream

Suggested flow:
1. create brief
2. create plan
3. split into role-based tasks
4. execute
5. verify
6. close
7. postmortem
8. create skills

---

## Next Operational Expansion
After first pilot, add:
- stalled work monitor
- missing proof monitor
- service health monitor
- daily summary cron

Only add monitors that solve real pain already observed.

---

## Success Definition
The operation is healthy when:
- urgent blockers are solved fast
- large work moves in parallel cleanly
- closures are evidence-based
- blockers escalate with exact actions
- solved work becomes reusable knowledge
