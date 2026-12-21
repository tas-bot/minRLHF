# Worker instructions

## Work entry

1. Read [PURPOSE.md](../PURPOSE.md) and [GOAL.md](GOAL.md).
2. Follow the single Work linked from [GOAL.md](GOAL.md) only while its status is `ready`.
3. Keep the change within that Work's Acceptance. The durable plan is [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md) and the short-term entry is [../ORDER.md](../ORDER.md); this guide is not a task queue.

## Repository scope

minRLHF is an educational Python library for PPO fine-tuning with human feedback. For the active dependency-boundary work, inspect the README, the existing example, `requirements.txt`, `setup.py`, and the imports along `PPOTrainer`/`Actor`/`Buffer`/`Environment`. The tracked minGPT notebook is empty at the assigned base revision, so do not describe it as a working example. Keep the dependency boundary explicit; do not claim a dependency-free result while runtime imports remain.

The repository is a library, not a training driver. Do not add a daemon, scheduler, or model-download workflow. The Hugging Face example may download models and should not be run as a routine verification step.

## Verification and handoff

The assigned base has no tracked test suite or CI workflow. For a Python behavior change, add focused acceptance coverage with that Work and run its stated command; `python3 -m compileall -q minRLHF` checks syntax only and does not establish training behavior. The documented installation command is `pip install .`; do not run it unless the active Work requires dependency installation.

The tracked [COMMIT_GUARD.json](../COMMIT_GUARD.json) defines index-path checks and runs via [tools/commit_guard.py](../tools/commit_guard.py). Use the installed commit-msg guard when available; when a machine-level `core.hooksPath` disables repository hooks, run the guard manually instead. Commit task changes on the assigned topic branch, publish a non-draft PR through the configured TAS route, and leave merge to the existing TAS scope.