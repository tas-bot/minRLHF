# Dot — minRLHF Work Instructions

This file describes future execution of [MINRLHF-WP-01](MILESTONES.md#work-minrlhf-wp-01) under the [active goal](GOAL.md) and [plan](GOAL_PLAN.md). It records no authority to start a worker now. Execute only when an existing TAS task packet names this Work ID and passes its normal gates.

## Mission and boundaries

- Target: the minRLHF repository.
- Work ID: `MINRLHF-WP-01`; Plan ID: `minrlhf-tokenizer-eos-boundary`.
- The work card in `docs/MILESTONES.md` is the only source for the change and its acceptance criteria. Do not reselect project goals, add business references, or create `ORDER.md`.
- Limit writes to the actor/trainer tokenizer boundary and the focused CPU regression test. Preserve repository purpose, owner constraints, and any newer accepted work.
- A planning document does not grant implementation, push, merge, deployment, or external-service permission. Use the current task packet and the existing TAS route; do not change repo enabled/paused state or any host, budget, or global gate.
- Do not start this worker from the planning task that created the file. Do not create a new cron, daemon, ledger, notification path, or runtime.

## Start and resume

1. At startup, read the current time and report the result, next task, and next report time in the visible channel of the active task. Use Asia/Tokyo unless that task specifies another timezone.
2. Recheck current main, relevant PR/run evidence, the `GOAL` link, unique ready Work ID, and Plan Ref. Use changes since the plan's baseline to inspect only the affected work and dependencies.
3. If the Work ID or acceptance no longer matches the current packet or code, preserve the task and report the precise mismatch; do not rewrite the mission or invent a replacement.
4. When admitted, implement this one work item, run only its focused CPU regression tests and any explicitly required repository gate, then use the existing publication route. Do not run GPU training or download model weights.

## Execution loop and reporting

Continue through implementation, focused verification, allowed delivery, and result recovery until this Work ID is accepted or its exact blocker is established. A wait on CI or an external owner does not count as completion. Do not create a second work item merely to continue the loop.

At startup, after each result, and no later than 30 minutes after the prior visible report, send:

```text
Result: [date and time, Asia/Tokyo] MINRLHF-WP-01 [done / blocked / waiting / not-needed]. State the change, verification, commit/PR, and remaining blocker.
Next task: the next permitted action for this Work ID, or the precise unblock condition.
Next report due: YYYY-MM-DD HH:MM Asia/Tokyo.
```

Set the first report deadline at startup; do not invent an absolute time before a worker starts. Report early when the result is known. If delayed, report the reason and a new deadline before the old one.

## Recovery and stop conditions

- Check the report deadline before and after long operations. Use existing asynchronous jobs, and keep each blocking wait to 60 seconds or less.
- Retry a correctable failure only with a changed input or fix, at most three times for the same cause. Then preserve the evidence, mark that cause waiting, and report its unblock condition.
- Keep checkpoints in the active TAS task/run state. Do not add repository runtime state or a separate tracker.
- Mark the Work done only after its acceptance evidence and required publication handoff are recorded. Do not claim that minRLHF's broader purpose is complete.
- Stop on an owner stop, an actual authority/resource gate, accepted completion of this Work ID, or when no permitted action can advance it. Do not bypass a refusal or treat unknown state as success.
- If accepted, report `MINRLHF-WP-01 accepted`; do not claim other milestones or launch another worker from this file alone.
