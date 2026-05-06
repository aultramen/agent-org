# GitHub Operating Model

## Purpose
Define how git, branches, worktrees, commits, pull requests, CI, merges, and cleanup operate inside the Hermes-native autonomous engineering organization.

---

## Core Principle
GitHub is the delivery rail and traceability layer.
Hermes is the execution brain.
CI is the proof engine.

Do not use blind automation.
Use policy-driven automation with proof gates.

---

## Execution Modes

### 1. Direct Branch Mode
Use when:
- bugfix is small
- change is low risk
- one worker is enough
- file surface is narrow

Flow:
1. checkout/update base branch
2. create feature/fix branch
3. implement
4. run local verification
5. commit in meaningful checkpoint(s)
6. push
7. open draft PR
8. monitor CI
9. auto-merge or request approval per policy
10. cleanup branch

### 2. Worktree Swarm Mode
Use when:
- work can be parallelized safely
- backend/frontend/security/QA are separable
- feature spans multiple domains
- one branch would create coordination noise

Flow:
1. orchestrator defines workstreams
2. create one worktree + branch per workstream
3. assign one worker per worktree
4. workers commit independently
5. create PRs per workstream or stacked PRs
6. orchestrator integrates in dependency order
7. run release gate if impact is material
8. cleanup merged branches/worktrees

### 3. No-Git Exploration Mode
Use when:
- running a spike
- evaluating an idea
- validating feasibility
- not yet ready to preserve work

Rule:
- promote to branch mode once worth keeping

---

## Branch Naming Policy

Prefixes:
- feat/
- fix/
- refactor/
- docs/
- chore/
- perf/
- security/
- research/

Pattern:
- `<type>/<scope-or-task>-<short-slug>`

Examples:
- `fix/BATA-125-rate-limit-proof`
- `feat/dbaas-billing-dashboard`
- `security/authz-tenant-boundary-check`
- `research/dbaas-public-cloud-patterns`

---

## Worktree Policy

Use worktrees for true parallelism.
Suggested location:
- `<repo>/../worktrees/<branch-slug>`

Rules:
- one worker per worktree
- no shared branch across multiple workers
- prefer isolated file ownership where possible
- cleanup immediately after merge or abandonment

---

## Commit Policy

Commits must represent meaningful checkpoints, not every file save.

Good auto-commit triggers:
- local tests pass
- one acceptance sub-goal is complete
- CI fix is complete
- one review round is addressed

Commit format:
- conventional commits
- optional task ID in scope/body

Examples:
- `fix(auth): enforce trusted interface bypass toggle`
- `feat(billing): add live plan summary and estimate`
- `fix(BATA-118): remove protected-page seeded placeholders`

---

## Pull Request Policy

### Default
Open PRs as **draft** by default.

Why:
- preserve traceability
- trigger CI early
- avoid premature merge/review claims

PR body should include:
- summary
- why
- proof
- risks
- linked task/issue
- readiness state

### Ready for Review
Mark ready only when:
- local proof exists
- CI is green or only non-material checks remain
- known risks are documented

---

## CI / Proof Loop

CI is a proof engine, not a decoration.

Monitor:
- lint
- tests
- build
- e2e
- security scan

Auto-fix loop:
1. detect failure
2. inspect logs
3. diagnose root cause
4. patch
5. commit
6. push
7. re-check CI
8. repeat up to policy limit

Escalate when:
- 3 repair attempts failed
- failure is flaky/infra-owned
- required secret/service is unavailable

---

## Merge Policy

### Low-risk changes
Auto-merge allowed if:
- branch policy allows it
- CI is green
- proof exists
- no material unresolved risk remains

### Medium-risk changes
Require:
- review gate
- green CI
- explicit proof summary

### High-risk changes
Require:
- premortem if decision/rollout is costly
- security gate if applicable
- release gate
- explicit approval before merge

---

## Cleanup Policy

After merge:
- delete remote branch
- delete local branch
- remove worktree if used
- update task/board status
- preserve final proof summary

After abandonment:
- close PR or mark superseded
- remove worktree
- record reason in task history

---

## Mapping to Org Roles

### Orchestrator
- chooses git mode
- defines branch/worktree strategy
- decides mergeability from proof and gates

### Workers
- implement within assigned branch/worktree
- do not force-push shared branches
- return proof, not just code claims

### QA/UAT
- verifies PR output with browser/runtime evidence

### Security
- checks risky surfaces before high-risk merge

### DevOps/Release
- validates release/readiness/rollback concerns

---

## Non-Negotiables
- no direct merge to protected main for risky changes
- no `done` claim without proof
- no shared mutable branch for multiple workers
- no blind auto-merge for high-risk changes
- runtime truth beats tracker truth
