# 探索（ゲーム木 / MCTS 系）

← [用語集トップ](Home)

### ゲーム木 / フォワードモデル
ある局面から「手を打つ→次の局面」を辿る木。**フォワードモデル**＝「この手を打ったら次はこうなる」を
計算できる仕組み。本プロジェクトは cabt エンジンの `search` API をフォワードモデルに使う。

### MCTS（Monte Carlo Tree Search・モンテカルロ木探索）
木を「①選択→②展開→③評価→④逆伝播」の4ステップで少しずつ育て、試行を重ねるほど良い手に
探索を集中させる手法。囲碁の AlphaGo で有名。1回の試行を **simulation（プレイアウト）** と呼ぶ。

### rollout / playout（ロールアウト）
MCTS の③評価で、葉（まだ評価していない局面）から**終局まで適当な方策で打ち切ってみて**勝敗を価値にする方法。
速いが雑（"rollout washout"＝雑なロールアウトに探索が引っ張られる問題がある）。NN を使うとロールアウト
不要で価値を直接推定できる（→ PUCT / AlphaZero）。

### UCT（Upper Confidence bounds applied to Trees）
MCTS の①選択で「Q（平均価値）＋探索ボーナス（あまり試していない手を優先）」を最大化して手を選ぶ式。
`Q + c * sqrt(ln(N)/n)`。
**記号**: `Q`＝その手の平均価値（勝率の実績・0〜1）、`n`＝**その手**を試した回数、
`N`＝**親局面**で全ての手を試した合計回数、`c`＝探索の強さ（大きいほど未知の手を試す）。
第2項は「n が小さい手ほど大きくなるボーナス」＝あまり試していない手を押し上げる。

### PUCT（Predictor + UCT）
UCT に **事前確率（priors）** を掛けた版。AlphaZero が使う。`Q + c_puct * P(a) * sqrt(N)/(1+n)`。
**記号**: `Q`/`n`/`N` は UCT と同じ。`P(a)`＝**手 a の事前確率**（NN の policy head が出す「この手は
筋が良さそう」の度合い・合計1）、`c_puct`＝探索の強さ。
priors を掛けるので、**まだ試していない手の中でも NN が推す手から先に探索される**＝少ない試行で強くなる。

### ISMCTS（Information Set MCTS）/ determinized UCT / PIMC
**不完全情報ゲーム**（相手の手札・山札が見えない）向けの MCTS。隠れ情報を1つの仮定に
**determinize（決定化＝サンプリングで仮に確定）** してから普通の木探索を回し、これを複数回違う仮定で
繰り返して集計する。PIMC（Perfect Information Monte Carlo）とも。実装は [ismcts.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/ismcts.py)。

### determinization（決定化）
「相手の山札はこれ、手札はこれ」と隠れ情報を**仮に1つ確定**させること。複数の決定化で平均すると、
特定の仮定に依存しない頑健な評価になる。[determinize.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/determinize.py)。

### 相手デッキ推定（ベイズ重み付け / belief sharpening）
determinize で相手の隠れ札を仮定する前に、**相手デッキそのもの**を実メタ候補群から推定する手法（§26）。
相手の可視札を証拠に候補 d を `weight(d)=exp(-β·misses)` で重み付け比例サンプリングする。
**記号**: `d`＝相手デッキの候補1つ、`misses`＝そのデッキでは**説明できない可視札の枚数**
（相手が実際に使った札のうち d に入っていない数＝矛盾の量）、`β`＝矛盾へのペナルティの強さ。
`exp(-β·misses)` は「矛盾が多い候補ほど重みが指数的に小さくなる」＝
**miss 0 の候補が最も選ばれ、miss が増えるほど急速に見捨てられる**という意味。可視札が増えるほど分布が真アーキタイプへ尖る＝**belief sharpening**。従来のハード整合
フィルタ＋一様抽選の一般化で、完全一致が消えてもミラーへ崩れず最近似デッキへ滑らかに縮退する。訓練ゼロ・
推論時のみのレバーで、候補プールが実 replay で増えるほど当たる。[determinize.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/determinize.py)
`pick_opponent_deck`。

### time_budget / c_puct / iters_per_det / sims / dets
- `time_budget`: ISMCTS の1手あたり思考秒。大きいほど強いが遅い。
- `c_puct` / `c`: 探索ボーナスの係数（探索 vs 活用のバランス）。
- `iters_per_det`: 1つの決定化につき回す simulation 数。
- `sims`: NN-MCTS の1手あたり simulation 数。`dets`: 決定化の数。
