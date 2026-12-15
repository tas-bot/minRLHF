# minRLHF — long-term direction review

Plan reviewed: 2026-12-16 (Asia/Tokyo). Base revision: ac03ca0521055bc72ed0b06145bc6705f2cedfd8 (origin/main).
Document role: canonical long-term plan for this repository. The current execution wave lives in [docs/MILESTONES.md](MILESTONES.md); the single next action lives in [docs/GOAL.md](GOAL.md).

## Objective and fixed constraints

- Objective (from [README.md](../README.md)): a minimal educational library for finetuning language models with PPO on human feedback, usable up to ~1B parameter models.
- Target outcomes and scope: the `minRLHF/` package, `setup.py`, `requirements.txt`, and the examples under `examples/`.
- Fixed constraints and authority: educational minimalism wins — keep the code small and readable, do not grow it into a framework. Upstream `origin` (thomfoster/minRLHF) is read-only; publication goes through the existing `tas-bot` fork PR route only. No new external publication, credentials, or permissions are created by this plan. Never commit real customer or personal data.
- Ownership boundary: reward-model environments and GPU training runs are supplied by the user of the library; this repository owns only the library code and examples.

## Business goal ↔ plan ID mapping

Business references: **none** — task packet OI-20261216-56 supplied no business_id / goal_id / business_activity_id, so planning starts from the repository's own purpose (README.md). No business goal is invented.

| Plan ID | Business ID | Goal ID@Revision | Business Activity ID | Task/Receipt Ref | Scope | Plan node |
|---|---|---|---|---|---|---|
| PLAN-LIB-HEALTH | none (no business reference in task packet) | none | none | OI-20261216-56 | setup.py, requirements.txt, minRLHF/*.py | shipped files are valid, importable Python and the package installs with its real dependencies |
| PLAN-EDU-ROADMAP | none (same reason) | none | none | OI-20261216-56 | README.md "Future work" | reachability conditions for the JAX port and the dependency-free minGPT demo |

The plan key is `repo ID + Plan ID`; unprovided business IDs are not part of the key. HEAD, dates, and Work status are never part of the key. Plan IDs are stable across rewording, retries, and continuation of the same outcome.
Re-evaluate a plan node only on: upstream ID/revision/approval change, owner objective or constraint change, acceptance completion or failure, new in-scope evidence that breaks an assumption, common-contract change, or a detected broken/duplicate link.

## Structure and current position

| Path / responsibility | Code | Status | Evidence (observed) | Remaining cause |
|---|---|---|---|---|
| Rollout generation | minRLHF/actor.py | implemented; acceptance evidence limited to README graph | README.md | no automated tests exist |
| Value estimation | minRLHF/critic.py | implemented; same evidence class | README.md | — |
| Replay buffer + advantages | minRLHF/buffer.py | implemented; same evidence class | README.md | — |
| Prompt/reward environment | minRLHF/environment.py | implemented; same evidence class | README.md | — |
| PPO training loop | minRLHF/ppo_trainer.py | implemented; same evidence class | README.md | inline `log()` only; no module-level logger |
| Mask/device utilities | minRLHF/utils.py | implemented | README.md | — |
| Logger module | minRLHF/logger.py | **broken**: 64-byte truncated file, `python3 -m py_compile` exits 1 with SyntaxError (observed 2026-12-16) | observed in this run | not yet fixed; no references import it |
| Packaging | setup.py + requirements.txt | **broken**: requirements.txt is 0 bytes, so `install_requires` resolves empty while the code imports torch, transformers, torch_discounted_cumsum (observed 2026-12-16) | observed in this run | dependency list never written |

## Judgements changed from earlier plans

| Earlier assumption | Current fact | Decision | Reason / affected docs |
|---|---|---|---|
| 2026-12-13 attempt placed GOAL.md/MILESTONES.md/DOT.md at repo root (unpublished branch only) | never landed on any published branch | change | docs/ placement (used by open fork PR #1) keeps TAS entry files together; prior Work-ID lineage is reused, not renumbered |
| 2026-12-15 fork PR #1 (repository-standard-rollout) provisioned docs/GOAL.md + docs/MILESTONES.md with ready Work `fix-logger-module` | PR #1 is still open/unmerged | reuse | same outcome keeps the stable Work ID `fix-logger-module`; this plan adds the missing Plan-ID layer and the Dot self-loop worker instruction that PR #1 does not contain |

## Stages derived from the target state

| Stage | User-visible outcome | Required evidence | Gap / dependency | Entry condition to next wave |
|---|---|---|---|---|
| M1 library health | a clean checkout is valid, importable Python | `python3 -m py_compile minRLHF/*.py` exit 0 and `python3 -c "import minRLHF"` exit 0 | logger.py truncation | M1 accepted |
| M2 installable dependency set | `pip install .` resolves the real runtime dependencies | fresh-venv `pip install .` succeeds and `pip show minRLHF` lists torch / transformers / torch_discounted_cumsum | empty requirements.txt | M2 accepted |
| M3 README future work (JAX port, dependency-free minGPT demo) | runnable demo artifacts | separate acceptance to be defined | owner priority and concrete inputs not yet fixed | inputs and necessity fixed, then split into Works |

The current execution wave is [docs/MILESTONES.md](MILESTONES.md) in units of about 30 minutes. Distant stages are split only when their inputs become concrete; no implementation detail is invented for them here.
