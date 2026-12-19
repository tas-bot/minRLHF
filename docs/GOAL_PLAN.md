# minRLHF — Long-Term Direction

Reviewed: 2026-12-19. Basis: repository revision `ac03ca0521055bc72ed0b06145bc6705f2cedfd8`.
Document roles: [GOAL](GOAL.md) selects the current outcome; [MILESTONES](MILESTONES.md) defines bounded work and acceptance; [DOT](DOT.md) gives execution guidance.

## Purpose and fixed conditions

- Purpose: fine-tune language models with PPO on human feedback, primarily for education ([README](../README.md)).
- Outcome in scope: completion masks and padding in the PPO generation path follow the configured tokenizer. This plan does not claim that behavior is implemented or accepted yet.
- Fixed conditions: preserve the repository purpose; use only repository inputs and public model/tokenizer configuration; do not add customer data, alter upstream goals, or change repository execution gates.
- Ownership: minRLHF owns its code, examples, goal, and acceptance evidence. External runtime, repository permissions, and TAS dispatch gates remain with their existing owners.

## Plan IDs and permitted business references

|Plan ID|Business ID|Goal ID@Revision|Business Activity ID|Task/Receipt Ref|Scope|Outcome|
|---|---|---|---|---|---|---|
|minrlhf-tokenizer-eos-boundary|none (not supplied)|none (not supplied)|none (not supplied)|none (not supplied)|`minRLHF/actor.py`, `minRLHF/ppo_trainer.py`, focused CPU tests|Use configured EOS/PAD IDs to form completion masks that include the generated EOS and exclude padding after it.|

No business reference was supplied or authorized, so this plan starts from the repository purpose and does not create an `ORDER.md`. `minrlhf-tokenizer-eos-boundary` is the stable plan ID; its key is the repository ID plus Plan ID. Reuse it while this outcome remains the same. Re-evaluate only if the supported tokenizer contract, repository purpose, relevant implementation evidence, or acceptance result changes.

## Current implementation and evidence

|Path|Observed state at the basis revision|Evidence and remaining gap|
|---|---|---|
|`minRLHF/actor.py`|`Actor.get_rollouts` passes a pad ID to generation and uses literal `50256` as its completion-stop marker.|`minRLHF/actor.py:48-70`; completion masking is tied to the GPT-2 EOS value.|
|`minRLHF/ppo_trainer.py`|`PPOTrainer` sets the actor pad ID to literal `50256`.|`minRLHF/ppo_trainer.py:47-69`; the environment tokenizer's IDs are not used here.|
|`examples/huggingface_example_script.py`|The example uses GPT-2 and sets `tokenizer.pad_token_id = tokenizer.eos_token_id`.|`examples/huggingface_example_script.py:36-42`; the example does not exercise distinct EOS and PAD IDs.|
|Tracked tests|No test files are present in the tracked tree at the basis revision.|`git ls-tree -r --name-only ac03ca0521055bc72ed0b06145bc6705f2cedfd8`; add a focused CPU regression test with the implementation.|

The next work is one bounded behavior change, not a general model-compatibility audit. A non-GPT-2 tokenizer path needs to demonstrate that the generated EOS is included once and post-EOS padding is excluded. Preserve the current GPT-2 example behavior.

## Previous-plan decisions

No canonical plan or milestone file existed at the basis revision. There is no earlier plan state to reinterpret. The README's JAX version and dependency-free demo remain later ideas; this plan does not order or detail them.

## Outcome stages

|Stage|User outcome|Acceptance evidence|Dependency|Next-wave condition|
|---|---|---|---|---|
|M1 — tokenizer-aware completion boundary|PPO uses the tokenizer configured by the environment when generating and masking completions.|Focused CPU tests cover a non-`50256` EOS, distinct PAD, EOS inclusion, post-EOS padding exclusion, a no-EOS max-length sequence, and current GPT-2 behavior.|None beyond the repository's existing Python/PyTorch execution environment.|Complete [MINRLHF-WP-01](MILESTONES.md#work-minrlhf-wp-01), then select any later work only from fresh purpose and implementation evidence.|

The current execution wave is [M1 in MILESTONES](MILESTONES.md), estimated at one 30-minute active-work unit including focused verification and delivery preparation. This is a planning estimate, not a wall-clock guarantee.
