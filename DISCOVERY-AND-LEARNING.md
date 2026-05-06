# Discovery, Learning, and Product Intelligence

## Purpose
Add a front-loaded intelligence layer to the Hermes-native engineering organization so the system can:
- discover what to build
- learn domains from URLs or internet research
- convert research into wiki knowledge and reusable skills
- stress-test plans before execution

---

## New Agents

### product-manager-worker
Responsibilities:
- generate feature ideas from existing products
- analyze gaps in current product surface
- produce PRD/brief/acceptance criteria
- suggest roadmap slices: MVP / V1 / V2
- identify customer/stakeholder assumptions

Outputs:
- product brief
- roadmap proposal
- feature backlog suggestions
- acceptance criteria

### learning-worker
Responsibilities:
- accept goal-only or source URLs
- recursively browse docs/sites/articles
- map menus/submenus and relevant clusters
- synthesize knowledge into wiki pages
- propose reusable skill candidates

Modes:
- source-guided: user provides URLs
- self-discovery: agent finds and ranks sources

Outputs:
- source map
- research summary
- wiki pages
- skill proposal(s)

---

## New Knowledge Flow

### Workflow: research-to-wiki
Input:
- topic/goal or source URLs

Process:
1. collect source set
2. recursively traverse relevant docs/pages
3. extract concepts, workflows, constraints, patterns
4. write into llm-wiki
5. generate summary for orchestrator

Output:
- updated wiki knowledge base
- research digest

### Workflow: wiki-to-skill
Input:
- topic cluster in wiki

Process:
1. identify stable recurring patterns
2. compile a main skill
3. attach deep reference files
4. link back to wiki pages

Output:
- reusable skill
- supporting references

---

## llm-wiki Integration

Use `llm-wiki` as the persistent knowledge layer.

Role in system:
- raw source retention
- interlinked conceptual knowledge
- deep reference store
- source of truth for domain research
- feeder for skill creation

Rules:
1. all major research topics should enter the wiki
2. source-to-skill flows should reference wiki pages
3. official docs and high-quality sources are preferred
4. syntheses should cite source provenance when material

---

## Premortem Capability

Add `premortem` as a mandatory risk-intelligence capability for high-cost decisions.

Use when:
- launching a feature or product
- committing to a major roadmap
- selecting a strategy or architecture path
- planning a pricing or GTM change
- making a critical hire or partnership decision
- preparing a production rollout with meaningful blast radius

Core frame:
- assume the plan failed 6 months from now
- work backward to explain why
- extract failure stories, assumptions, warning signs, and plan revisions

Operational integration:
1. product-manager-worker or orchestrator prepares minimum context
2. raw premortem generates genuine failure reasons
3. one deep-dive subagent per failure reason runs in parallel
4. orchestrator synthesizes:
   - most likely failure
   - most dangerous failure
   - hidden assumption
   - revised plan
   - pre-launch checklist
5. save report/transcript as project artifacts

Artifacts:
- `premortem-report-[timestamp].html`
- `premortem-transcript-[timestamp].md`

Important constraint for this org:
- premortem should be run after basic plan clarity exists, not on vague ideas
- premortem is a gate, not a replacement for planning

---

## Recommended Use Sequence

### If user has only a rough idea
1. product-manager-worker
2. learning-worker
3. llm-wiki update
4. PRD/brief
5. premortem
6. implementation plan
7. execution swarm

### If user already has a detailed plan
1. premortem
2. revise plan
3. implementation plan
4. execution swarm

### If user provides URL corpus
1. learning-worker
2. research-to-wiki
3. wiki-to-skill
4. product-manager-worker synthesizes product implications
5. premortem on chosen direction

---

## Success Condition
The organization should not just build faster. It should:
- learn before building
- remember what it learned
- challenge risky assumptions early
- convert knowledge into reusable execution assets
