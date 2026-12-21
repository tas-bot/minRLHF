# minRLHF — 短期計画（ORDER）

全体計画（長期計画）: [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)。実行Workと受入条件: [MILESTONES.md](MILESTONES.md)。現行の次アクション: [GOAL.md](GOAL.md)。
基準: 2026-12-22 / commit ac03ca0521055bc72ed0b06145bc6705f2cedfd8。

## 進む到達点

段階S1（導入可能な最小ライブラリ）→ S2（主要訓練経路の運転確認）。詳細と根拠は全体計画の「到達状態から逆算した段階」。

## 直近の成果

- 2026-12-22: 計画正本一式（本ファイル・docs/GOAL_LONG_TERM.md・MILESTONES.md・GOAL.md・DOT.md）を初回整備。実装変更なし。

## 計画ノードと Plan ID

|Plan ID|計画ノード（到達点）|対象Work|順序・制約|
|---|---|---|---|
|PLAN-MINRLHF-001|導入可能性の修復（S1）: 全モジュールimport可能・依存宣言完全|MINRLHF-W1, MINRLHF-W2|W1→W2 の順は不要。両方とも独立に着手可能|
|PLAN-MINRLHF-002|主要訓練経路の運転確認（S2）: 小規模訓練smokeが現行依存で完走|MINRLHF-W3|W1・W2の受入後に着手|
|PLAN-MINRLHF-003|遠い段階（JAX版・minGPTデモ, S3）|（Work発行なし）|目的・入力の確定待ち。現行波では作業しない|

事業参照: Task Packetに許可済み事業参照の提供なし。各Plan IDはリポ既存目的（README.md）に接続する。事業定義本文・非公開IDは本repoのtracked fileへ出さない。

## 順序・制約・補足

- W1 と W2 は独立。まず W1（GOAL の Next Action）へ進む。
- W3 は W1・W2 の受入が前提（依存の詳細は MILESTONES.md の依存グラフ）。
- 制約: 訓練セマンティクスを変更しない。教育用最小実装という性格を維持する。Dot起動・外部公開は別途承認が必要。
- Work の受入条件は [MILESTONES.md](MILESTONES.md) の各Workカードが正本。本ファイルは計画ノードと順序のみを持つ。
