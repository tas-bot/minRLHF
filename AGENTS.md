# AGENTS.md: minRLHF

Entry point for AI workers in this repository.

## Repository pointers

- Purpose: PURPOSE.md
- Current goal and next work: docs/GOAL.md and docs/MILESTONES.md.
  This repository has no ORDER.md, EVAL.md or LOOP.md; its plan and
  acceptance sources are the canonical docs/GOAL.md + docs/MILESTONES.md
  pair, and its worker procedure is docs/DOT.md.
- Worker guide: docs/DOT.md
- Environment: REPO_ENVIRONMENT.json
- Commit-time rules: COMMIT_GUARD.json, executed by tools/commit_guard.py.

## 共通運用の仕組みへの接続

This repository follows the shared TAS repository standard instead of
copying its rules locally:

- Standard catalog: tas-repository-standard, `registry/standards.yaml`
  (the mechanism and applicability of shared rules).
- Maintenance skill: `repository-standard-maintenance` — changes that
  affect a standard shared across repositories, or this repository's
  application of it, go through that skill.
