# このプロジェクト固有

← [用語集トップ](Home)

### cabt エンジン
Kaggle/Pokémon が提供する対戦シミュレータ（Competition Data・追跡外）。`battle_*`（対戦進行）と
`search_*`（フォワードモデル）の API を持つ。CPU・標準ライブラリだけで動く。

### search API / search_begin_input
エンジンの**フォワードモデル**（先読みシミュレーション）用 API。観測に入っている
`search_begin_input`（~270字のシリアライズ文字列）を `search_begin()` に渡すと、**今の局面を開始点に
した模擬対戦セッション**が開き、`search_step()` で手を進められる。ISMCTS/NN-MCTS の探索はこれで動く。
**相手の ID などではない**（探索用のチケット）。→ [replay-format.md](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/docs/learning/replay-format.md)

### episode / replay（kaggle_environments）
Kaggle 上の1試合の完全な記録（JSON）。チーム名・勝敗・全ターンの観測/行動・残り持ち時間が入って
おり、**相手の初手 action（60 カード ID）から相手デッキを復元**できる＝実メタ較正の材料。
構造と読み方は [replay-format.md](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/docs/learning/replay-format.md)、抽出は [analyze_replays.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/scripts/analyze_replays.py)。

### pilot（操縦）
デッキを実際に「どう戦わせるか」のエージェント。`heuristic`（速いが特性/効果を使わない）/ `ismcts`
（強いが遅い）/ `nn`（蒸留/improve した NN-MCTS）。**提出物は操縦込み**（デッキだけではない）。

### ratchet / distill / improve（運用コマンド）
- `make ratchet`: デッキ軸。best 起点で探索→ゲートで keep-best。
- `make distill`: NN の床（≈ISMCTS）を蒸留で作る（最初の一度）。
- `make improve`: 蒸留床を種に self-play で ISMCTS 超えを狙う（以後の主軸）。
- `make submission` / `submission-nn`: 提出物を作る（ISMCTS 操縦 / floored NN 操縦）。

### 提出の時間管理（game budget / 時間ガード / 600秒クロック）
本大会は**1プレイヤー 600 秒/試合の累積クロック**（超過＝時間切れ負け）。ISMCTS は 1手あたりの秒
（time_budget）と残り予算（game_budget=540 の安全マージン）で自律的に管理する。NN-MCTS は sims 固定で
自前の時計を持たないため、**時間ガード**（累積消費が game_budget を超えたら heuristic＝瞬時へ退避）を
提出アダプタに入れて時間切れ負けを防ぐ。実測は `make smoke-submission`（[smoke_submission.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/scripts/smoke_submission.py)）。
