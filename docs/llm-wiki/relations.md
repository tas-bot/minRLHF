# Repository relations
Repository: minRLHF

## tas-repository-standard
- Status: confirmed
- Relationship: provider/consumer (shared repository standard → this repository's wiring and commit guard)
- Responsibility: tas-repository-standard owns the shared standard catalog, the repository-standard-maintenance skill, and the commit-guard runner; minRLHF owns its purpose, plan, work, and repository-specific rules.
- Canonical sources: tas-repository-standard: `registry/standards.yaml`, `skills/repository-standard-maintenance/SKILL.md`; minRLHF: `AGENTS.md`, `COMMIT_GUARD.json`, `tools/commit_guard.py`
- Change rule: When the shared standard or commit-guard runner changes, rerun `python3 tools/check_agents_wiring.py --plans .` and `python3 tools/commit_guard.py` in this repository and repair only the standard rule IDs. Source: tas-repository-standard `skills/repository-standard-maintenance/SKILL.md`.
- Evidence: minRLHF:AGENTS.md sha256:20fad3c4fd734b9e000bce9fc4fb76747de5c9a359705b96119665484e80e740
- Evidence: minRLHF:COMMIT_GUARD.json sha256:1cec5cdfd129803b67e5e68cdadb16680c859c15e2735f8e5a0931d8b026da23
- Evidence: minRLHF:tools/commit_guard.py sha256:6500dd9caaecc17fcde89e5e433167c8645f0e13fd98c88f68a4e4da9c2e16ce
- Follow-up: [ ] none

## tas_autopilot
- Status: confirmed
- Relationship: operator/operated
- Responsibility: minRLHF owns its code, purpose, plan, and work acceptance; tas_autopilot owns registration, dispatch gates, and the PR/merge route via the tas-bot fork.
- Canonical sources: minRLHF: `AGENTS.md`, `docs/GOAL.md`, `docs/MILESTONES.md`; tas_autopilot: `AUTOMATION.md`; contracts: `registry/principles/tas-fleet-scope.yaml`
- Change rule: When GOAL or MILESTONES changes, validate the linked ready Work at one commit; published PRs go to the configured TAS merge scope, not self-merged. Source: `contracts/registry/principles/tas-fleet-scope.yaml`.
- Evidence: minRLHF:AGENTS.md sha256:20fad3c4fd734b9e000bce9fc4fb76747de5c9a359705b96119665484e80e740
- Evidence: minRLHF:docs/GOAL.md sha256:5a38e1a23d668e0e959016752677c4793e63e7182f5604f812878bae16cd7372
- Evidence: minRLHF:docs/MILESTONES.md sha256:e7cc76e75b3cc6931c664ede6295f9612bfeed9ddeba110e09f2705fe6666dc5
- Follow-up: [ ] none