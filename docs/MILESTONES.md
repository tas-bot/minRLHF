# minRLHF — Milestones and Work Items

Plan baseline: 2026-12-19 / `ac03ca0521055bc72ed0b06145bc6705f2cedfd8`.
Long-term plan: [GOAL_PLAN](GOAL_PLAN.md). Active goal: [GOAL](GOAL.md). Worker guidance: [DOT](DOT.md).
The source state below is an observation at the baseline revision; a future worker must recheck current code and acceptance evidence before acting.

## Structure and scope

The example builds an environment with a tokenizer, then `PPOTrainer` creates actor and reference wrappers. `Actor.get_rollouts` generates token IDs and constructs the completion mask. The identified boundary is the flow of the environment tokenizer's EOS/PAD IDs into those wrappers. The repository owns these files and the focused CPU tests; the environment's model generation and external runtime remain outside this work's write scope.

## Plan ID and Work IDs

|Plan ID|Plan node|Work IDs|
|---|---|---|
|minrlhf-tokenizer-eos-boundary|[Tokenizer-aware completion boundary](GOAL_PLAN.md#outcome-stages)|MINRLHF-WP-01|

## Milestones

|ID|User outcome|Work|Completion gate|Active-work estimate|
|---|---|---|---|---|
|M1|PPO completion masks use the environment's tokenizer IDs.|MINRLHF-WP-01|Focused CPU regression tests pass for distinct EOS/PAD IDs, EOS inclusion, trailing padding exclusion, a no-EOS max-length sequence, and the existing GPT-2 path.|30 minutes|

Dependency graph: `MINRLHF-WP-01` has no predecessor. There are no independent parallel tasks in this execution wave. The one-unit estimate includes the focused tests and delivery preparation; external CI time is separate.

## Ready Work

### Work MINRLHF-WP-01
Status: ready
Task: Make the PPO actor and trainer use the environment tokenizer's EOS/PAD IDs for generation and completion masks (Plan Ref: minrlhf-tokenizer-eos-boundary).
Acceptance: Focused CPU tests with EOS `2` and PAD `0` prove EOS is included once, later padding is excluded, a no-EOS sequence stays active through max length, the GPT-2 example behavior is preserved, and missing EOS fails clearly.

## Work Details

- Work ID: `MINRLHF-WP-01`.
- Plan Ref: `minrlhf-tokenizer-eos-boundary`.
- Purpose: make the public tokenizer input affect the same generation and masking behavior that PPO trains on.
- Output: tokenizer-aware IDs passed from `Environment.tokenizer` through `PPOTrainer` to both actor wrappers, plus focused CPU regression tests.
- Inputs and target paths: `minRLHF/environment.py`, `minRLHF/actor.py`, `minRLHF/ppo_trainer.py`, and a focused test under `tests/`. At the baseline, `PPOTrainer` hardcodes `50256` and `Actor` uses that literal as its EOS marker; the example uses GPT-2 where PAD equals EOS.
- Work: propagate the tokenizer's EOS and PAD IDs; make generation and mask construction agree on those IDs; reject a missing EOS with a clear error; test EOS inclusion, post-EOS padding exclusion, max-length completion, and GPT-2 compatibility.
- Precondition: a future task packet names this ready Work ID and the normal repository gates admit execution. Do not infer runtime permission from this plan.
- Ownership: minRLHF owns code and CPU tests; TAS owns its existing dispatch, publication, and merge gates.
- Failure and resume: preserve the failing test and current branch, fix a reproducible same-cause defect up to three attempts, then report the exact blocker. Do not install dependencies, use GPU/model downloads, or broaden the work to unrelated model support without an authorized task.
- Not-needed condition: close this work as not-needed only if current owner-maintained project scope explicitly limits the supported path to GPT-2 and acceptance evidence confirms the current behavior; record that evidence before changing GOAL.

## Completion and replanning

- This is one behavior boundary. The completion evidence is the focused CPU test result at the candidate commit and the normal publication handoff for that task.
- There is no comparison study, long-running model run, or conditional downstream work in this wave.
- Runtime evidence, commit IDs, PR IDs, and execution status belong in the existing task/run records, not in this plan.
- After M1, choose another task only from fresh repository-purpose and implementation evidence; the README's JAX/demo ideas are not ready work by themselves.
