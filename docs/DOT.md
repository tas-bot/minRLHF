# DOT: minRLHF worker guide

Worker guidance for anyone (human or AI) changing this repository.
Derived from README.md, PURPOSE.md and the code under `minRLHF/`.

## Scope

- The library package `minRLHF/` (actor, critic, buffer, environment,
  ppo_trainer, utils, logger) and the examples under `examples/`.
- Educational minimalism wins: keep the code small and readable; do not
  grow it into a framework.

## Available commands

- Setup: `pip install .` (dependencies come from `requirements.txt`).
- Smoke check, no GPU needed: `python3 -m py_compile minRLHF/*.py` and
  `python3 -c "import minRLHF"`.
- Full example: run `examples/huggingface_example.ipynb` (needs a CUDA
  GPU; downloads gpt2 and a distilbert reward model).

## Verification steps

There is no automated test suite. For any change:

1. `python3 -m py_compile minRLHF/*.py` exits 0.
2. `python3 -c "import minRLHF"` exits 0.
3. If trainer behaviour changed, re-run `examples/huggingface_example.ipynb`
   end to end and confirm the reward/KL logging still matches README.md.

## Safety boundaries

- Training writes `actor_<epoch>.model` checkpoints into the worktree;
  never commit them (`*.model/` is gitignored).
- Do not commit real customer or personal data.
- Commit-time rules live in `COMMIT_GUARD.json` and run via
  `tools/commit_guard.py`. Keep the registered entrypoints (README.md,
  PURPOSE.md, REPO_ENVIRONMENT.json, docs/DOT.md, tools/commit_guard.py)
  and one complete canonical GOAL/MILESTONES pair tracked.

## Handoff

- Current goal and next work: docs/GOAL.md points into docs/MILESTONES.md.
- Shared repository standard: AGENTS.md links tas-repository-standard
  (`registry/standards.yaml`, skill `repository-standard-maintenance`).
