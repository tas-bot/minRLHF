# Milestones

計画基準: 2026-12-21 / `ac03ca0521055bc72ed0b06145bc6705f2cedfd8`。
長期計画: [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)。目的: [../PURPOSE.md](../PURPOSE.md)。実行選択: [GOAL.md](GOAL.md)。専任ワーカー手順: [DOT.md](DOT.md)。
状態は基準時点の観測。実行時に最新default・PR・runから再確認する。

## Plan Ref と Work ID の対応

|Plan ID|計画ノード|Work IDs|
|---|---|---|
|`minrlhf-mingpt-dependency-boundary`|[minGPTデモの依存境界](GOAL_LONG_TERM.md#plan-id)|`mingpt-dependency-scope`|

各WorkのPlan Refはこの表のPlan IDを1つだけ指す。

## Work card

### Work mingpt-dependency-scope
Status: ready
Task: READMEの「dependency free RLHF」が指すminGPTデモの境界を、空の現行notebook・package import・空のrequirements.txt・setup.pyから確認し、根拠に沿う依存契約とモデル取得なしのsmoke checkを定める。
Acceptance: docs/GOAL_LONG_TERM.mdとこのファイルに確認済み依存・選んだ境界と理由・ダウンロードなしで再現できるsmoke checkが記録され、公開API・実装・依存ファイルは変更されていない。

## Work details

### Inputs and bounded actions

- 対象: `README.md`, `examples/minGPT_example.ipynb`, `minRLHF/*.py`, `requirements.txt`, `setup.py`。
- 作業: importと実行経路を追い、「Hugging Face統合なしでPyTorch基盤を使う」境界と「第三者runtime依存なし」を比較評価し、選択と根拠を [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md) へ記録する。

### Verification and dependencies

- 検証: 記録した根拠が実際のpath/import/依存宣言と一致することを読み合わせる。計画作成では製品suiteやmodel downloadを実行しない。
- 後続実装Workは依存契約の受入後にだけ具体化する（[GOAL_LONG_TERM.md](GOAL_LONG_TERM.md) の段階表）。