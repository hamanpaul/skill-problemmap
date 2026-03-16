# ProblemMap Skill Todo

## Documentation
- [x] Mirror the current session plan into `docs/plan.md`
- [x] Create `docs/todo.md`
- [ ] Review whether `docs/plan.md` should stay as a verbatim mirror or evolve into a maintained project plan

## Skill skeleton review
- [x] Review `SKILL.md` trigger wording and default mode selection
- [ ] Review the dual-lens output contract against the latest upstream ProblemMap docs
- [ ] Confirm the managed knowledge block format stays compatible with `evolve`

## References
- [ ] Fill each curated reference file with the final normalized extracts from upstream docs
- [x] Confirm `upstream-source.json` sparse paths and required files
- [ ] Decide whether `references/upstream/WFGY/` refresh should be automatic or on-demand only

## Scripts
- [x] Harden `ensure_upstream_problemmap.py` for repeatable clone/update workflows
- [ ] Expand `extract_failure_case.py` heuristics for Codex session JSONL variants
- [ ] Replace the heuristic diagnosis in `diagnose_session.py` with full Atlas route-first orchestration
- [ ] Connect `emit_problemmap_event.py` to `.agents/routing/session-topic-routing.json`

## Integration
- [ ] Add controlled `problemmap-*` event naming to routing config
- [ ] Validate `evolve` writeback into `## 自主維護知識（agent-managed）`
- [x] Run one end-to-end smoke postmortem from session log to experience artifact
