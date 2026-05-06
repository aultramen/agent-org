# Release Gate

## Purpose
Production-readiness checklist for any feature, service, or product change with meaningful user or operational impact.

---

## Required Questions

### 1. Functional
- does it meet acceptance criteria?
- is there proof of the core path working?
- are regressions on adjacent paths checked?

### 2. Security
- did the change touch auth, permissions, secrets, external input, HTML rendering, shelling out, file paths, or data access?
- if yes, were security checks run?
- does failure mode deny by default?

### 3. Data
- are writes transactional where needed?
- are migrations backward-safe?
- are identifiers and tenancy boundaries validated?

### 4. Operations
- are env/config assumptions explicit?
- does the app log meaningfully?
- is there a health/readiness check?
- is rollback understood?

### 5. Performance / Scale
- any obvious N+1, unbounded query, or hot path issue?
- any timeout/retry/circuit-breaker need for new external calls?

### 6. User-facing Proof
- browser/API/runtime evidence exists?
- empty states and error states are acceptable?
- no placeholder/demo data leaks remain?

---

## Release Decision

### Ready
Use when:
- all relevant sections above are satisfied
- proof exists
- no material unresolved risk remains

### Ready With Known Risk
Use when:
- acceptable risk is explicitly documented
- mitigation or monitoring is in place
- owner has accepted the risk

### Not Ready
Use when:
- proof is incomplete
- security or tenancy is uncertain
- rollback/ops behavior is unclear
- critical regression risk remains

---

## Required Output
Every release gate review should end with:
- decision: Ready / Ready With Known Risk / Not Ready
- top unresolved risk (if any)
- exact next action
