# minRLHF — マイルストーンと小作業

計画基準: 2026-12-22 / commit ac03ca0521055bc72ed0b06145bc6705f2cedfd8。
長期方針: [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)。短期計画: [ORDER.md](ORDER.md)。現行の次アクション: [GOAL.md](GOAL.md)。
専任ワーカー指示書: [DOT.md](DOT.md)。
状態はこの基準時点の観測であり、実行時にmain/PR/runから再確認する。

## 構造と実行する範囲

入力（promptと報酬）→ 環境 `minRLHF/environment.py` → 生成 `minRLHF/actor.py` → 保存・advantage計算 `minRLHF/buffer.py` → 価値推定 `minRLHF/critic.py` → PPO更新 `minRLHF/ppo_trainer.py`。ログ取得 `minRLHF/logger.py` は現在破損し未接続。依存導入は `setup.py` + `requirements.txt`。現行波は S1（W1/W2）と S2（W3）。torch/transformers/モデルは外部提供物であり本repoの責務外。

## Plan ID と Work ID

|Plan ID|計画ノード|Work IDs|
|---|---|---|
|PLAN-MINRLHF-001|導入可能性の修復（S1）— [ORDER.md](ORDER.md) 計画ノード表参照|MINRLHF-W1, MINRLHF-W2|
|PLAN-MINRLHF-002|主要訓練経路の運転確認（S2）|MINRLHF-W3|

## マイルストーン

|ID|利用者が得る能力・成果|対象WP|完了ゲート|標準作業枠|
|---|---|---|---|---|
|M1|`pip install .` で依存ごと導入でき全モジュールがimport可能|MINRLHF-W1, MINRLHF-W2|両WorkのAcceptanceを検証済みこと|約2枠×30分|
|M2|huggingface example相当の小規模訓練が現行依存で1 epoch以上完走|MINRLHF-W3|W3のAcceptanceを検証済みこと|約1〜2枠×30分（実行待ち別計上）|

依存グラフ: `MINRLHF-W1 → (なし)`, `MINRLHF-W2 → (なし)`, `MINRLHF-W3 → MINRLHF-W1, MINRLHF-W2`。

独立して進められる作業: W1 と W2 は互いに独立（書き込みファイルも別）。W3 は両者の受入後のみ ready。
3枠×約30分は標準枠の単純和であり、暦時間の保証や大ゴールの残工数ではない。

## 作業カード

### Work MINRLHF-W1
Status: ready
Task: 途中で切れている minRLHF/logger.py を最小実装で修復する。トレーニングコードのセマンティクスは変更しない。
Acceptance: `python -m py_compile minRLHF/logger.py` が成功し、`python -c "import minRLHF.logger"` が例外なく成功すること。差分が logger.py 以外に及ばないこと。

### Work MINRLHF-W2
Status: ready
Task: requirements.txt に実際の依存（torch, transformers, torch_discounted_cumsum）を正しいPyPI名で記載する。
Acceptance: `pip install --dry-run .` が依存解決に成功し、生成される requires.txt に3依存が含まれること。

### Work MINRLHF-W3
Status: pending
Task: 小規模なCPU訓練smoke（tiny GPT-2等・少ないepoch・短いmax_ep_length）で PPOTrainer.train が例外なく1 epoch以上完了することを確認する。
Acceptance: smoke実行の完了ログ（epoch完了・保存・ログ出力）を成果物として残し、実行条件（モデル・引数・commit）を記録すること。

### Work MINRLHF-W1 補足

- 主旨: 観測済みのSyntaxErrorにより `import minRLHF.logger` が失敗しており、S1「全モジュールimport可能」を阻害しているため。
- ゴール・成果物: import可能な `minRLHF/logger.py`。
- 入力・対象: `minRLHF/logger.py` のみ。
- 作業: 切れた `def ` を含む最小のLogger実装を完成させる（例: `log(self, data: dict)` がkeyごとに整形出力する程度）。`minRLHF/ppo_trainer.py` が保持するrolling average処理と重複しない最小範囲にする。
- 必要検証・証拠: Acceptance の2コマンドの実行結果。
- 依存・着手条件: なし。
- 担当・変更範囲: `minRLHF/logger.py` のみ。他モジュール・訓練挙動は変更禁止。
- 待ち・失敗・再開: 変更は1ファイルなので失敗時はそのまま再着手。checkpointは不要。
- 条件付き不要の判定: 適用なし（破損が観測済み）。

### Work MINRLHF-W2 補足

- 主旨: requirements.txt が0バイトで `pip install .` が依存を導入しないため（setup.pyが requirements.txt を install_requires に読む）。
- ゴール・成果物: 3依存を記載した `requirements.txt`。
- 入力・対象: `requirements.txt`、各モジュールのimport文（`torch`, `transformers`, `torch_discounted_cumsum`）。
- 作業: PyPI上の正規分布名を確認（例: `torch`, `transformers`, `torch-discounted-cumsum`）して記載する。バージョン固定は最小限（教育用repoのため）。
- 必要検証・証拠: Acceptance の dry-run 結果。
- 依存・着手条件: なし（W1と独立）。
- 担当・変更範囲: `requirements.txt` のみ。
- 待ち・失敗・再開: PyPI名が確定しない場合のみ waiting（根拠を記録）。
- 条件付き不要の判定: 適用なし。

### Work MINRLHF-W3 補足

- 主旨: 現行依存・現行コードで主要訓練経路が動くことの運転確認（S2）。
- ゴール・成果物: smoke実行の完了証拠（ログ・保存ファイル・実行条件の記録）。
- 入力・対象: `examples/huggingface_example_script.py` を縮小した構成、`minRLHF/ppo_trainer.py`。
- 作業: tiny モデル・小さい `max_ep_length`/`num_epochs` で `PPOTrainer.train` を実行し、epoch完了・保存・ログ出力を確認。失敗時は原因を観測記録し、訓練セマンティクスを変えない範囲の最小修正のみ別途提案する。
- 必要検証・証拠: 実行ログと保存成果物。
- 依存・着手条件: MINRLHF-W1・W2 の受入済みこと。
- 担当・変更範囲: 検証用の一時スクリプトまたはexampleノートブックの複製。本体コード変更は別Work化。
- 待ち・失敗・再開: 実行リソース不足時は waiting（条件を記録）。
- 条件付き不要の判定: S2の目的が所有者により取り下げられた場合のみ。

## 完了と再計画

- 1WPは1振る舞い・1課題・1境界。設計だけで実装をdoneにしない。
- done には Acceptance の検証証拠が要る。waiting は解除条件とともに記録する。
- 条件付き前段が not_needed になった場合: W3 は前提消失時に pending に戻し、M2を再計画する（永久待機にしない）。
- 同条件比較を必要とするWorkは現行波にない。
- 実行時刻・commit/hash・PR・run等は実行元から取得し、欠測を0で埋めない。
- runtime進捗とraw証拠は実行時のPR/checkpoint領域に置き、本ファイルへ日誌として追記しない。
- 現在の実行波の終了条件: M1・M2 の全Workが done/not_needed になるか、権限・実資源・外部依存に局所化されて独立片もないこと。次の波（S3）は全体計画の条件に従う。
