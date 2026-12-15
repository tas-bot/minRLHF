# Repository relations
Repository: minRLHF

## tas-repository-standard
- Status: confirmed
- Relationship: consumer/provider — this repo consumes the shared repository standard; the standard owns the commit-guard runner and the baseline rule IDs.
- Responsibility: minRLHF owns its code, docs and repository-specific rules; tas-repository-standard owns the content of `tools/commit_guard.py` (copied verbatim at rollout) and the standard rule IDs `registered-entrypoints` and `canonical-goal-and-milestones` in `COMMIT_GUARD.json`.
- Canonical sources: tas-repository-standard commit 1aa386135fb9fc0de84f4c3dc0be733f26af8e83, skills/repository-standard-maintenance
- Change rule: when the standard revises `commit_guard.py` or `commit_guard.baseline.json`, re-run the repository-standard rollout on this repo and refresh the local copy; cite the rollout skill.
- Evidence: minRLHF:tools/commit_guard.py sha256:6500dd9caaecc17fcde89e5e433167c8645f0e13fd98c88f68a4e4da9c2e16ce
- Evidence: minRLHF:AGENTS.md sha256:b341d446c0029c91f09823a1c914b53c047ed82f1afc617a209551f9a33ae7b4
- Follow-up: [ ] tas-repository-standard: next shared-standard revision of commit_guard.py or commit_guard.baseline.json triggers a rollout re-run here; completion when tools/commit_guard.py matches the pinned bundle blob again.
