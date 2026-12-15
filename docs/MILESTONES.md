# minRLHF — milestones and small works

Plan base: 2026-12-16 (Asia/Tokyo) / ac03ca0521055bc72ed0b06145bc6705f2cedfd8.
Long-term plan: [docs/GOAL_PLAN.md](GOAL_PLAN.md). Implementation/acceptance source: [README.md](../README.md) and the code under `minRLHF/`.
Dedicated worker instruction: [docs/DOT.md](DOT.md).
Statuses below are observations at the plan base; re-check main/PRs/runs at execution time.

## Scope to work mapping

The repository is a single educational Python package: `minRLHF/` (actor, critic, buffer, environment, ppo_trainer, utils, logger), packaging via `setup.py` + `requirements.txt`, examples under `examples/`. There is no automated test suite; the minimal verification is `python3 -m py_compile minRLHF/*.py` plus `python3 -c "import minRLHF"`, and a full example run needs a CUDA GPU. External dependencies (torch, transformers, torch_discounted_cumsum) are consumed, not owned.

## Plan IDs and Work IDs

| Plan ID | Plan node | Work IDs |
|---|---|---|
| PLAN-LIB-HEALTH | [GOAL_PLAN.md](GOAL_PLAN.md) — shipped files are valid, importable Python and the package installs with its real dependencies | fix-logger-module, pin-install-requirements |

A Work card's `Plan Ref` points at exactly one Plan ID from this table. Business references live on the plan side (GOAL_PLAN.md), not here.

## Milestones

| ID | User-visible capability / outcome | Works | Completion gate | Standard work unit |
|---|---|---|---|---|
| M1 | a clean checkout is valid, importable Python | fix-logger-module | `py_compile minRLHF/*.py` and `import minRLHF` both exit 0 | ~30 min |
| M2 | `pip install .` resolves the real runtime dependencies | pin-install-requirements | fresh-venv install succeeds and lists torch / transformers / torch_discounted_cumsum | ~30 min |

Dependency graph: `fix-logger-module` and `pin-install-requirements` are independent (no shared files; requirements.txt vs minRLHF/logger.py). `fix-logger-module` goes first as the existing ready lineage referenced by docs/GOAL.md.

Independent works: both Works can proceed in parallel; the only shared-write constraint is the single branch/PR lane per dispatch.
2 work units × ~30 min is the plain sum of standard units — not a calendar-time guarantee and not the remaining effort to the whole goal.

## Work cards

### Work fix-logger-module
Status: ready
Task: `minRLHF/logger.py` is a 64-byte truncated file that ends mid-definition (`def `) and is a Python syntax error. Either complete the sketched Logger class (rolling-metric logging comparable to `PPOTrainer.log`) or remove the dead module and any references to it; keep `PPOTrainer.train()` behaviour unchanged.
Acceptance: `python3 -m py_compile minRLHF/*.py` exits 0 and `python3 -c "import minRLHF"` succeeds, with `minRLHF.logger` either fully implemented and importable or removed together with all references to it.

### Detail — fix-logger-module
- **Why this advances the objective**: the README promises a usable educational library; a module that fails to parse breaks clean-checkout imports and any packaging step that compiles sources.
- **Plan Ref**: PLAN-LIB-HEALTH
- **Inputs / targets**: `minRLHF/logger.py` (64 bytes, verified `py_compile` exit 1 on 2026-12-16); `minRLHF/ppo_trainer.py` inline `log()` as the reference behaviour; no other module imports `minRLHF.logger`.
- **Bounded actions**: choose implement-or-remove (removal is preferred unless a caller needs it — nothing currently imports it); if implementing, keep it minimal (rolling average of scalar metrics); do not refactor `ppo_trainer.py` beyond what the chosen option requires.
- **Preconditions**: none.
- **Minimal verification / evidence**: the acceptance commands above, exit codes recorded in the run report; no GPU needed.
- **Dependencies / start conditions**: none.
- **Owner / write scope**: this repository only (`minRLHF/logger.py`, optionally `minRLHF/ppo_trainer.py`); no external owner.
- **Wait / failure / resume**: nothing to preserve between attempts; resume by re-checking whether an open PR already fixes logger.py.
- **not_needed condition**: an already-merged change that makes `py_compile minRLHF/*.py` pass makes this Work `not_needed` (re-verify before closing).

### Work pin-install-requirements
Status: ready
Task: `requirements.txt` is 0 bytes, so `setup.py` reads an empty list into `install_requires` while the package code imports torch, transformers, and torch_discounted_cumsum. Write the real runtime dependency list into `requirements.txt` (torch, transformers, torch_discounted_cumsum) with minimum versions taken from the actual imports/usage; do not add dev-only tools.
Acceptance: `pip install .` into a fresh virtualenv succeeds and `pip show minRLHF` lists torch, transformers, and torch_discounted_cumsum as Requires; `python3 -c "import minRLHF"` still exits 0 afterwards.

### Detail — pin-install-requirements
- **Why this advances the objective**: README instructs `pip install .`; without the dependency list the install is broken for every new user.
- **Plan Ref**: PLAN-LIB-HEALTH
- **Inputs / targets**: `requirements.txt` (0 bytes, verified 2026-12-16); imports observed in `minRLHF/*.py`: `torch`, `torch.optim.AdamW`, `transformers.get_scheduler`, `torch_discounted_cumsum.discounted_cumsum_right`.
- **Bounded actions**: list the three runtime dependencies with the minimum versions that satisfy the observed usage (check installed versions in the working environment as the floor, do not invent upper bounds); do not touch `setup.py` metadata beyond what the list requires.
- **Preconditions**: none.
- **Minimal verification / evidence**: fresh-venv `pip install .` log + `pip show minRLHF` output recorded in the run report. If no network is available for a fresh venv, fall back to `pip install --no-deps .` plus `pip check` and record that limitation instead of claiming the venv gate.
- **Dependencies / start conditions**: none (independent of fix-logger-module).
- **Owner / write scope**: this repository only (`requirements.txt`).
- **Wait / failure / resume**: resume by re-reading `minRLHF/*.py` imports if the code changed.
- **not_needed condition**: a non-empty `requirements.txt` covering all three runtime dependencies already on main makes this Work `not_needed` (re-verify before closing).

## Completion and re-planning

- One Work = one behaviour change / one defect verdict / one boundary acceptance; a design landing alone never closes an implementation Work.
- Distinguish pending / ready / in_progress / waiting / done / not_needed; `done` requires the acceptance evidence and the delivery gate.
- Long runs are split into launch and result-collection; an uncollected result is `waiting`.
- When a conditional predecessor closes as `not_needed`: both Works above carry their own closure conditions, so no milestone can become permanently un-ready.
- Timestamps, commit hashes, PR and run IDs are taken from the execution environment at run time; unknown values are never recorded as 0 or assumed success.
- Runtime progress and raw evidence go in the dispatch run report, not appended to this file.
- Follow-up fragments are bound to their parent Work; do not grow unrelated backlog here.
- Wave completion rule: this wave ends when M1 and M2 are accepted (or closed with recorded reasons); the next wave re-plans against [docs/GOAL_PLAN.md](GOAL_PLAN.md) stages.
