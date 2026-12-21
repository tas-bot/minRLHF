# Repository relations
Repository: minRLHF

No evidenced relationships yet.

- Observation: 上流派生元は github.com/thomfoster/minRLHF（git remote origin）だが、本repoから上流への作業上の依存・同期義務は観測されていない（2026-12-22、計画正本整備時に確認）。
- Observation: 依存ライブラリ torch / transformers / torch_discounted_cumsum は外部提供物（minRLHF 各モジュールのimport文）。責務境界は docs/GOAL_LONG_TERM.md「目的と変更してはいけない条件」に記録。
