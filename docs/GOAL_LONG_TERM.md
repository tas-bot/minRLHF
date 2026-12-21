# minRLHF — 長期方針の見直し

計画確認日: 2026-12-22 (Asia/Tokyo)。基準: repository minRLHF, commit ac03ca0521055bc72ed0b06145bc6705f2cedfd8。
文書の役割: 本ファイルが全体計画（長期計画）の正本。短期計画はルートの `ORDER.md`、実行Workと受入条件はルートの `MILESTONES.md`、現行の次アクションはルートの `GOAL.md`。

## 目的と変更してはいけない条件

- 目的: PPOによる人間フィードバックからのファインチューニングを学ぶための、（比較的）最小の教育用ライブラリを維持・完成させること（README.md 本文より）。最大約1Bパラメータのモデルまで実用訓練可能とする。
- 最終的な成果と判定範囲: `pip install .` で依存ごと導入でき、付属exampleが再現でき、訓練・保存・ログ取得の主要経路が検証済みであること。READMEのFuture work（JAX版、minGPT依存なしデモ）は到達状態として扱い、実装の詳細は入力確定時に分割する。
- 保護制約・資源・権限: 訓練セマンティクス（PPO損失・報酬割引・KLペナルティ）を本計画の範囲で無断に変更しない。最小実装・教育目的という性格を維持する。スキル適用・計画更新はrepoの既存公開状態と権限を維持し、Dot起動・実装・外部公開の新規承認を作らない。
- 他担当/外部システムとの責務境界: 依存ライブラリ（torch, transformers, torch_discounted_cumsum）とモデル/データセットは外部提供物であり、本repoは利用者である。GitHub上流 (thomfoster/minRLHF) は派生元の参照先であり、本repoの作業対象外。

## 事業ゴールと計画IDの対応

|Plan ID|Business ID|Goal ID@Revision|Business Activity ID|許可済みTask/Receipt Ref|対象範囲|計画ノード|
|---|---|---|---|---|---|---|
|PLAN-MINRLHF-001|none（Task Packetに許可済み事業参照の提供なし。リポ既存目的＝README.mdの教育用最小RLHFライブラリを計画の起点とする）|none（同上）|none（同上）|none（OI-20261222-138はスキル適用指示であり事業IDを含まない）|`requirements.txt`, `setup.py`, `minRLHF/logger.py`|[PLAN-MINRLHF-001](../ORDER.md) — 導入可能性の修復。受入は `MILESTONES.md` の MINRLHF-W1/W2|
|PLAN-MINRLHF-002|none（同上）|none（同上）|none（同上）|none（同上）|`examples/`, 訓練の smoke 実行|PLAN-MINRLHF-002 — 主要訓練経路の運転確認。受入は `MILESTONES.md` の MINRLHF-W3|
|PLAN-MINRLHF-003|none（同上）|none（同上）|none（同上）|none（同上）|README Future work（JAX版・minGPTデモ）|PLAN-MINRLHF-003 — 遠い段階。現時点でWorkを発行しない|

IDはTask Packetまたは許可された事業正本の値だけを記す。本事例では許可済み事業参照が提供されなかったため `none` と理由を記し、リポの既存目的（README.md）に接続する。事業定義本文・非公開IDは本文書に複製しない。
Plan IDはリポ内で一意に発行し、文言・commit・再試行で変更しない。この表のID列が計画キー（`repository ID + Business ID + Goal ID@Revision + Business Activity ID + Plan ID`）。HEAD、日付、説明文、Work状態はキーに含めない。
当該計画を再評価する条件: 上流ID/承認状態の変化、所有者による目的・制約変更、受入完了または失敗、計画スコープ内の新証拠が前提を崩す場合、共通契約変更、リンク欠落・重複の検出。

## 全体構造と現在地

|実際の経路/責務|コード・契約|実装/受入/運転の状態|証拠と観測日|残る原因|
|---|---|---|---|---|
|環境定義（prompt生成・報酬評価）|`minRLHF/environment.py`|実装済み・未検証（単体試験なし）|commit ac03ca0 のソース、2026-12-22 観測|検証可能な受入証拠なし|
|Actor（rollout生成・logits）|`minRLHF/actor.py`|実装済み・未検証|同上|同上|
|Critic（価値推定）|`minRLHF/critic.py`|実装済み・未検証|同上|同上|
|Buffer（報酬強化・advantage計算）|`minRLHF/buffer.py`|実装済み・未検証|同上|同上|
|PPO訓練ループ|`minRLHF/ppo_trainer.py`|実装済み・運転確認の記録なし（READMEのgraph.pngは開発時の成果物）|同上|現行依存での動作再確認なし|
|ログ取得|`minRLHF/logger.py`|**破損**: 途中で切れた `def ` のみのファイルでSyntaxError。`ast.parse` 失敗、`import minRLHF.logger` 不可。PPOTrainerは未使用のため訓練自体には影響なし|`python3 -c "import ast; ast.parse(open('minRLHF/logger.py').read())"` が SyntaxError、2026-12-22 観測|logger.pyの最小実装|
|依存宣言|`requirements.txt`（0バイト）, `setup.py`|**不完全**: install_requiresが空。torch/transformers/torch_discounted_cumsum が宣言されず `pip install .` で依存が入らない|`wc -c requirements.txt` = 0、2026-12-22 観測|依存の確定と記載|
|Example|`examples/huggingface_example.ipynb`, `examples/huggingface_example_script.py`, `examples/minGPT_example.ipynb`|実装済み・未検証|commit ac03ca0、2026-12-22 観測|現行依存での再現確認なし|
|自動検証（test/CI）|なし|未着手|repo木に tests/ なし、2026-12-22 観測|検証の最小枠の設計はS2で判断|

## 以前の計画から変える判断

|以前の前提・順序|最新の事実|維持/変更/後回し/終了|理由・影響先|
|---|---|---|---|
|（本リポ初回の全体計画。以前の計画は存在しない）|2026-12-22時点で logger.py 破損・requirements.txt 空を観測|維持（新規作成）|READMEの目的を維持したまま、観測済みの破損を起点にS1→S2の順で進める|

## 到達状態から逆算した段階

|段階|利用者が得る成果|必要な証拠|未達原因・依存|次の実行波に進む条件|
|---|---|---|---|---|
|S1: 導入可能な最小ライブラリ|`pip install .` で依存ごと導入でき、全モジュールがimport可能|依存解決の成功、`import minRLHF.logger` 成功|logger.py破損、requirements.txt空|MINRLHF-W1/W2 の受入|
|S2: 主要訓練経路の運転確認|huggingface example相当の小規模訓練が現行依存で1 epoch以上完了し、結果が記録される|smoke実行の完了ログ・保存成果物|S1、torch/transformersの現行版互換性|MINRLHF-W3 の受入|
|S3: README Future work（JAX版・minGPT依存なしデモ）|README記載の将来項目の実体|各項目の個別受入|目的・入力の確定が必要|所有者による着手指示または上流計画での選定|

現在の実行波は [MILESTONES.md](../MILESTONES.md) に約30分単位で定義する。
遠い段階の実装詳細は、入力・必要性が確定した時に分割する。目的・保護条件以外の計画を変えるときは理由、影響する依存、再検証範囲を残す。
