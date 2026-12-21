# Agent instructions

## Start here

Read [PURPOSE.md](PURPOSE.md), [GOAL.md](docs/GOAL.md), [MILESTONES.md](docs/MILESTONES.md), and [worker instructions](docs/DOT.md). Work only on the unique `Status: ready` item linked from [GOAL.md](docs/GOAL.md) and keep changes within its Acceptance.

The short-term entry point is [ORDER.md](ORDER.md); the durable overall plan is [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md). Work state and acceptance are in [MILESTONES.md](docs/MILESTONES.md). The package's documented install entry is in [README.md](README.md).

## 共通運用の仕組みへの接続

- Shared standard catalog: [tas-repository-standard registry/standards.yaml](https://github.com/jinno0/tas-repository-standard/blob/main/registry/standards.yaml)
- Required shared skill: [repository-standard-maintenance](https://github.com/jinno0/tas-repository-standard/blob/main/skills/repository-standard-maintenance/SKILL.md)

Use those references for shared rules; keep minRLHF-specific purpose, work, and constraints in this repository.

## Change and handoff

Preserve the existing PPO training behavior and public API unless the active Work explicitly changes them. Use verification commands already present in the project; do not download pretrained weights as a routine check. For repository changes, publish a non-draft PR through the configured TAS route and hand it to the existing merge scope; do not merge it from this worker.