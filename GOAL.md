# minRLHF — GOAL

全体計画: [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)。短期計画: [ORDER.md](ORDER.md)。

## Active Goal

- S1（導入可能な最小ライブラリ）: `pip install .` で依存ごと導入でき、全モジュールがimport可能であること。現状の阻害要因は `minRLHF/logger.py` のSyntaxErrorと `requirements.txt` の依存未宣言（基準: commit ac03ca0521055bc72ed0b06145bc6705f2cedfd8、2026-12-22観測）。
- 目的の出典: README.md（教育用最小RLHFライブラリ）。許可済み事業参照の提供なし。

## Next Action

Milestone Work: [MINRLHF-W1](MILESTONES.md#work-minrlhf-w1)
