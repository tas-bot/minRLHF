# minRLHF 全体計画（長期）

計画確認日: 2026-12-21。基準: `ac03ca0521055bc72ed0b06145bc6705f2cedfd8`。
役割分担: このファイルが長期計画の正本。短期入口は [../ORDER.md](../ORDER.md)、実行Workと受入は [MILESTONES.md](MILESTONES.md)、次のready Workは [GOAL.md](GOAL.md)、専任ワーカー手順は [DOT.md](DOT.md)。

## 目的と保護条件

- 目的: [../README.md](../README.md) が示す、PPOによるhuman feedback fine-tuningを教育目的で扱う最小Pythonライブラリ。
- 保護条件: リポジトリの目的を変えない。README将来項目（JAX版、dependency-free minGPTデモ）は計画として保持し、許可された事業ID等の参照は推測しない。

## Plan ID

|Plan ID|対象範囲|計画ノード|状態|
|---|---|---|---|
|`minrlhf-mingpt-dependency-boundary`|`examples/minGPT_example.ipynb`, `minRLHF/`, `requirements.txt`, `setup.py`|[minGPTデモの依存境界](MILESTONES.md#work-mingpt-dependency-scope)|進行中（Work `mingpt-dependency-scope`）|

## 段階と依存

|段階|成果|依存|次へ進む条件|
|---|---|---|---|
|現在|READMEの「dependency free」の意味と残る依存・確認方法が確定する|なし（依存宣言が空でも調査は可能）|`mingpt-dependency-scope` のAcceptanceを満たす|
|後続|依存契約に沿うminGPTデモ実装|現在の波の判定結果|依存契約の受入後に具体化|
|将来|JAX版|README将来項目。現時点でスコープ未確定|所有者の指示による再計画|

## 現在地の根拠（基準commitの観測）

- `requirements.txt` は0 bytesで、[../setup.py](../setup.py) はそれをinstall_requiresとして読む。学習経路は `torch` を使い、`minRLHF/ppo_trainer.py` は `transformers.get_scheduler`、`minRLHF/buffer.py` は `torch_discounted_cumsum` をimportする。
- `examples/minGPT_example.ipynb` は基準commitで空（0 bytes）。
- `minRLHF/logger.py` は基準commitで未完成（構文エラー）で、`python3 -m compileall -q minRLHF` は通らない。対応Workは現時点で未設定。

## 改訂基準

- READMEの目的・将来項目の記述が変わった場合、またはいずれかのPlanの受入証拠が揃った場合に、該当行だけを更新する。IDは目的・依存前提・受入証拠が変わらない限り変更しない。複数ゴールの調整が必要になるまでは一時的なGOAL_PLANを作らない。