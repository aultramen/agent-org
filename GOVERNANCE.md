# Governance Model

## Purpose
Translate the master engineering constitution into runtime-enforceable rules so the system stays fast, accurate, efficient, secure, and production-ready.

Source constitutions:
- CLAUDE.md engineering standards
- internal operating blueprint

---

## Governance Layers

### Layer 1 — Constitution
Long-form standards document(s), e.g. CLAUDE.md.
Used as reference and policy source, not injected in full into every worker run.

### Layer 2 — Runtime Rules
Condensed rules active in normal execution:
- no raw SQL interpolation
- no silent exception swallowing
- no hardcoded secrets/env-specific config
- fail closed on auth/access errors
- structured logs to stdout/stderr
- proof required before closure
- KISS/DRY/YAGNI always applied

### Layer 3 — Role Checklists
Worker-specific operational checklists:
- backend checklist
- frontend checklist
- QA/UAT checklist
- security checklist
- release checklist

### Layer 4 — Gates
Decision gates before close/release:
- verification gate
- security gate
- release-readiness gate
- premortem gate for high-cost decisions

---

## Mandatory Runtime Rules

### Security
- never interpolate untrusted input into SQL, shell, HTML, or file paths
- always fail closed on auth/authorization uncertainty
- never expose internal stack traces or secrets to end users
- always prefer strong password hashing and secure defaults

### Code Quality
- never swallow exceptions silently
- always use named constants for non-trivial literals
- prefer small readable functions
- separate concerns across UI, business, and data layers

### Data
- parameterized queries only
- transactions for multi-step writes
- validate exposure of identifiers in public surfaces

### Operations
- config from env
- structured logs
- stateless-by-default app behavior where practical

### Delivery
- `done` without proof is invalid
- runtime truth beats tracker truth
- regressions must be checked before closure when the change path is risky

---

## Proof Gates

### Verification Gate
Required before closure:
- changed files identified
- runtime/test/browser proof attached as appropriate
- no unsupported claim accepted from worker text alone

### Security Gate
Required when auth, data access, external input, secrets, or multi-tenancy are touched:
- injection risk checked
- access control checked
- secret handling checked
- fail-closed behavior checked

### Release Gate
Required before production or production-like rollout:
- health checks defined
- rollback awareness documented
- critical logs/metrics identified
- config/env assumptions explicit

### Premortem Gate
Required for high-cost launches/strategic decisions:
- likely failure
- dangerous failure
- hidden assumption
- revised plan
- checklist of preventive actions

---

## CLAUDE.md Integration Strategy

Use CLAUDE.md as:
- master policy reference
- audit source
- review constitution

Do NOT inject the full file into every routine coding task.
Instead compile it into:
- runtime rules
- review checklist
- security checklist
- release gate

This preserves speed and reduces context bloat while keeping standards intact.

---

## Operational Rule
The system must optimize for:
- speed without sloppiness
- correctness without bureaucracy
- security without paralysis
- traceability without ceremony overload
