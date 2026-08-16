# ニューラルネット / 強化学習

← [用語集トップ](Home)

### AlphaZero
「**自己対戦**で集めたデータから policy/value ネットを学習し、そのネットで MCTS を誘導する」を
反復して強くなる枠組み。本プロジェクトの NN 操縦はこの型。

### policy head / value head / PVNet
1つのネットが2つの出力を持つ：**policy head**＝各手の良さ（確率 priors）、**value head**＝今の局面の
勝率予測 [0,1]。両方持つネットを **PVNet**（Policy-Value Net）と呼ぶ。[net.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/net.py)。

### features（特徴量） / encoding
局面や合法手を**数値ベクトルに変換**したもの。ネットの入力。HP・タイプ・KO 可能・弱点一致などの
**数値メタ＋効果カテゴリ**（下記）を使う。[features.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/features.py)。
※ 効果文そのものは**読んで数値化に使う**が、生テキストは保持・公開しない（規約: 使用は可・公開は不可）。

### 効果カテゴリ（effect categories）
カードの効果文を**汎用ゲーム機構のキーワード**で分類した数値フラグ（draw / search / heal / energy_accel /
damage_counter / status / switch / prevent など）。効果文は読めるが意味を1つずつ手で読むのは大変なので、
カテゴリのビットマスクにして net に渡す。[cards.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/cards.py) `_effect_bitmask`。

### cardId 埋め込み（embedding）
カードの ID（整数）を**学習可能なベクトル**に変換する仕組み（`nn.Embedding`）。数値メタでは表せない
「そのカード固有の強さ・癖」を学習で捉える。特徴ベクトル末尾に整数 cardId を載せ、net が分離して埋め込む。
[net.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/net.py)。

### 接地 floor（grounded floor / 安全弁）
NN-MCTS の手と heuristic の手が違うとき、両者を**実際に打って heuristic ロールアウトで比較**し、良い方を
採る仕組み（net の評価に頼らない＝接地）。**net が間違っても pilot が heuristic を下回らない**保証。
[ismcts.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/ismcts.py) `evaluate_actions_by_rollout` / [nn_mcts.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/nn_mcts.py) `floor_rollouts`。
**注意（floor 抑圧・§33）**: floor の基準は「我々の heuristic の判断」なので、**分布の違う借り物方策**
（例: 1位のクローン）が学んだ見慣れない良い手を凡手へ差し戻すことがある（実測 floor0=0.681 > floor8=0.588）。
自前系譜の net には守り・クローン系には足枷＝クローン評価/提出時は floor を弱める A/B を添える。

### 蒸留（distillation）/ behavioral cloning（行動クローン）
**強い教師の選択を真似る**ようにネットを教師あり学習すること。教師は2系統:
- **ISMCTS 蒸留**（自前教師・対局を自分で生成）: 安定した土台作り。天井＝教師の強さ。
- **実戦教師のクローン（§33）**: リーダーボード replay から上位チームの (局面→選択) を one-hot で学ぶ。
  教師対局を生成するコストがゼロで、教師は自前 ISMCTS より強い可能性。進捗指標は **top-1 一致率**
  （検証局面で教師と同じ手を最尤にできた率。例: 0.166→0.470）。`make teacher-extract / teacher-tune`。
どちらも欠点は**教師を超えられない**こと（天井＝教師）と、データ外の局面（OOD）で無防備なこと。

### AlphaGo 型 pilot（クローン priors × 接地ロールアウト / leaf_rollouts）
複合誤差（下記）への正対（§38）。クローン net を**操縦そのものにせず「探索の事前分布」に降格**し、
決定化 PUCT（＝ISMCTS の骨格）の手の順序付けだけを任せ、**葉の価値は接地ロールアウト**（終局まで
実地プレイ）で評価する。AlphaGo (2016) の SL policy priors＋rollout evaluation と同構成。
模倣の良い部分（プロらしい候補手）を残し、無案内な局面は探索が矯正する。
`make_nn_mcts_agent(leaf_rollouts=1)`。**「葉を ISMCTS で評価」は入れ子探索＝同じ計算の非効率な重複**
（内側の木は使い捨て・外側が育たない）——MCTS は訪問の多い葉を自動で深く展開するので、
「有望な所だけ深く」は1本の木で構造的に起きる。[nn_mcts.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/nn_mcts.py)。

### 行動クローンの複合誤差（compounding errors / covariate shift）
クローンは1手ごとに教師とズレる（一致率0.44）→ 自分のミスが「教師の見たことのない局面」を作る →
そこでは無案内で更にミス、の雪だるま（模倣学習で DAgger が発明された理由）。長い決定連鎖
（エンジンデッキ＝100〜150決定）で最悪化する。実測: 2教師のクローンが同型失敗（§37・本人より
30手短い試合でデッキ切れ14倍＝ペース配分と変換が再現できない）。**対策はクローンを操縦から
「探索の事前分布」へ降格**——候補手の順序付けだけ模倣し、評価と矯正は接地探索に任せる。

### one-hot / soft-π（ソフトターゲット）/ 温度（temperature）
方策の学習ターゲットの作り方。
- **one-hot**: 「選んだ手だけ 1、他は 0」。信号が明確だが、迷う局面の情報（僅差）を捨て**過信**しやすい。
- **soft-π**: MCTS の**訪問回数分布**をそのまま使う（例 `[0.6, 0.3, 0.1]`）。情報が多いが、探索が浅いと
  分布が**平坦**になり無情報になる。
- **温度 `τ`**: `π ∝ visits^(1/τ)` で両者を1本化。
  **記号**: `visits`＝MCTS が各手を訪問した回数、`π`＝学習ターゲットの確率分布、`∝`＝「比例する」
  （計算後に合計1へ正規化する）。`1/τ` 乗するので、**τ が小さいほど訪問数の差が強調され**
  （`τ→0` で最多訪問だけが 1＝one-hot）、`τ=1` なら訪問数そのままの比率になる。
  本プロジェクトは既定 `τ=0`（one-hot・安全）、深い教師にしたとき `τ>0` で soft を解放する。

### cross-entropy（交差エントロピー）/ BCE
- policy の損失＝**交差エントロピー** `-(π * log softmax(logits)).sum()`。
  **記号**: `logits`＝net が出す各手の生スコア、`softmax(logits)`＝それを確率に変換したもの＝**net の予測**、
  `π`＝**正解の分布**（教師の手）、`.sum()`＝全ての手について足す。
  正解の手ほど `π` が大きく、その手の予測確率が低いと `log` が大きな負値になる＝
  **「正解に低い確率を与えたら大きく罰する」**という意味。soft な π もそのまま使える。
- value の損失＝**BCE（二値交差エントロピー）**（勝率予測 vs 実際の勝敗）。

### self-play（自己対戦）/ policy improvement operator（方策改善演算子）
ネット自身（を載せた MCTS）同士を戦わせてデータを作ること。**MCTS(ネット) はネット単体より強い**
（探索で1段良くなる＝方策改善演算子）。その「1段強い手」を学べばネットが上がる→また MCTS が強くなる…
の好循環で、**蒸留と違い教師（ISMCTS）を超えられる**。実装 [selfplay.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/selfplay.py)。

### replay buffer（リプレイバッファ）
直近 N 反復分の学習サンプルを溜めておき、まとめて学習する仕組み。1反復分だけだと偏る・忘れるのを防ぐ。
古いサンプルは押し出される（**サンプルは新陳代謝、重みは蓄積**）。

### warm-start（ウォームスタート）
特徴量を増やして入力次元が変わったとき、**旧モデルの重みを新しい大きい層の先頭にコピーし、増えた列は0**で
埋めて継続学習すること。過去の学習を捨てない。[train.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/train.py) `load_net_warmstart`。

### catastrophic forgetting / continual learning（継続学習）
学習を続けると古い知識を忘れる現象（catastrophic forgetting）。`--resume` で重みを継ぎ足す継続学習では、
容量飽和や分布シフトに注意（→ [decisions.md](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/docs/learning/decisions.md)「蓄積のデメリット」）。

### drift（ドリフト）/ 安全弁
自己対戦で学習が悪い方向へずれていくこと。本プロジェクトは「作業ネットの直近 eval が best を下回ったら
**best から再開**する」安全弁（`--resume-from-best`）で暴走を止める。

### 重み平均（EMA / SWA）
SGD は各 iter でパラメータが小さく揺れる。**単一 iter の net より、直近数 iter の重みを平均した net の方が
安定して強くなりやすい**という経験則を使う手法。
- **EMA（Exponential Moving Average・指数移動平均）**: `θ_ema ← d·θ_ema + (1−d)·θ`（d≈0.99）。
  **記号**: `θ`（シータ）＝net の重み（今回の学習結果）、`θ_ema`＝平均版の重み、
  `d`＝**古い平均をどれだけ残すか**（decay）、`←`＝「左辺を右辺で置き換える」。
  d=0.99 なら「99% は今までの平均・1% だけ今回の重み」＝**新しい値を少しずつ混ぜて滑らかにする**。
  毎 iter 更新し、推論/保存には θ_ema を使う。
- **SWA（Stochastic Weight Averaging）**: 学習後半の複数チェックポイントを**単純平均**する。
- 効いる理由: 平均は損失地形の**平らで広い谷（汎化の良い解）**に寄りやすく、iter ごとの上振れ/下振れを打ち消す。
- 本プロジェクトでの用途: 「最新 iter で eval」のノイズ対策。生の最新でなく **EMA net を保存・eval** すれば、
  たまたま悪い iter を掴むリスクが減る（→ [decisions.md](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/docs/learning/decisions.md) §17）。
- **落とし穴（実測）**: decay は**更新頻度とセット**。per-step 前提の 0.999 を per-iter（1 iter 1回）更新に
  使うと 30 iter でも 97% が初期重みのまま＝**学習が実質凍結**し、eval/best がずっと種を測り続ける。
  per-iter なら 0.9 程度（半減期≈7iter）。

### Dirichlet 根ノイズ（root exploration noise）
AlphaZero 標準の探索多様化。self-play 収集で**根ノードの事前確率に乱数を混ぜる**:
`P(s,a) ← (1−ε)·p + ε·η`、`η〜Dir(α)`（本プロジェクトは ε=0.25・α=10/手数）。
**記号**: `s`＝局面、`a`＝手、`P(s,a)`＝その局面でその手に与える事前確率、`p`＝net が出した元の priors、
`η`（イータ）＝**乱数で作った確率分布**、`η〜Dir(α)` は「η をディリクレ分布から引く」の意味
（α が小さいほど極端に偏った乱数になる）、`ε`（イプシロン）＝**乱数を混ぜる割合**。
ε=0.25 なら「net の予測 75% ＋ 乱数 25%」の配合。ネットの priors が
平坦/偏っていても探索が毎回同じ手に固まらず、**データの多様性＝改善の探索範囲**が保たれる。
**推論/評価では掛けない**（強さを測る/出すときは決定的）。実装 [nn_mcts.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/nn_mcts.py) `_apply_root_noise`。

### 収集深度と評価深度の分離（collect-sims）
self-play の学習信号は「**探索後の π − 素の policy**」の差分。よって**収集時だけ探索を深く**すれば
（`--collect-sims`）、評価/推論の速さ（`--sims`）を変えずに**教師の質＝差分**を太らせられる。ただし
「深くすれば強くなる」曲線が寝ていると（本プロジェクトは sims32≈64 で飽和）割に合わないので、
**深さの限界効用を安い eval 実験で先に測る**のが定石。

### 自己蒸留の空転 / behavioral cloning の天井
- **behavioral cloning の天井**: 教師を真似るだけ（蒸留）では**教師の強さが上限**。超えるには self-play が要る。
- **自己蒸留の空転**: self-play でも、**探索後の π が素の policy とほぼ同じ**になると「自分を自分に蒸留」する
  だけで改善が止まる（eval が横ばい）。素の policy が平坦＋探索が浅い＋相手も自分（弱い者同士）で起きる。
  対策＝探索を深く/多様に（[Dirichlet 根ノイズ](02-Neural-Net-and-RL#dirichlet-根ノイズroot-exploration-noise)）・強い種から再出発・value の質を上げる。
  兆候は **eval_winrate の横ばい**（loss は下がり続けるので当てにならない・§17）。

### 注入テスト（value への手作り補正による事前検証）
特徴追加＋再訓練（GPU 日単位）に投資する**前に**、狙いの信号を評価器へ外から注入して効果を測る手法。
例: `v' = clamp01(v + α×(自駒数−敵駒数)/5)` を挟んだ floored NN を 40 試合評価。
**記号**: `v`＝net が出した元の勝率予測（0〜1）、`v'`＝補正後の値、`α`＝**補正の強さ**（0 なら無補正）、
`/5` ＝駒数差を 0〜1 程度の大きさに揃えるための割り算、`clamp01`＝はみ出した値を 0〜1 に丸める関数。
つまり「**盤面の駒が相手より多ければ勝率予測を少し上げる**」という手作りの補正。効けば「この信号を
学習させる価値がある」の実証、効かなければ安く撤退できる（decisions.md §21 の「安い代替検証」）。
実装 [nn_eval.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/nn_eval.py) `wrap_board_bonus`。学習版が完成したら注入は撤去する。

### 温度スケジュール（self-play の手選択）
self-play 中の手を「序盤 N 決定だけ π からサンプリング、以降は argmax」に切り替える運用
（AlphaZero 標準・`--opening-samples`）。サンプリングは開幕の多様性のためで、**終盤まで続けると
浅い探索の平坦な π から悪手を引き、対局の質＝z ラベルの質が壊れる**（下記「z ラベル汚染」）。
※「温度 τ」（学習ターゲットの one-hot↔soft）とは別物: あちらは**教師信号**の作り方、こちらは**打つ手**の選び方。

### z ラベル汚染 / credit assignment（貢献の帰属）
value の教師 z は「最終的に勝ったか」だけ。途中まで正しく打っていても**終盤の乱心で負けると、
その試合の全局面に z=負け が付く**（どの手が悪かったかを z は区別できない＝credit assignment 問題）。
乱心が系統的に起きる（全手サンプリング等）と、value は壊れた対局分布の相関を学ぶ。
対策＝対局の質を保つ（温度スケジュール）・独立な観測線で早期検知（カナリア）。

### 偽相関（spurious correlation）の学習
モデルが「間違い」を学ぶのではなく、**データに実在するが因果でない相関**を正しく学ぶこと。
実測例: 乱心試合が混ざった self-play では本当に「盤面が薄い側が（相手の乱心で）勝って」おり、
value は素直に「自分の場が薄い＝価値が高い」を学んだ。**符号を反転しても直らない**＝
直すべきはモデルでなくデータ生成。学習結果が常識と逆のときは、まず教材を疑う。

### カナリア評価（canary）
平滑化・選抜の**背後にある生の状態**を、安価な独立測定で常時可視化する観測線。実測例: eval/best を
EMA net で行っていたら decay 設定ミスで**学習の劣化が3 run 分隠れた**→ eval のたびに生 net を
先頭デッキ 15 試合だけ測って表示する行を追加。「便利な平滑化には必ず素通しの観測を並走させる」。

### offline 学習 / replay からの value fine-tune
環境と対戦せず、**既存の対局記録（replay）から学ぶ**こと（off-policy/offline RL の素朴版）。本プロジェクト
では実戦 replay の (盤面, 最終結果 z) で **value 頭だけ**を回帰する（`policy_weight=0`）。狙いは「学習環境
（ISMCTS 対局）に無い信号（ベンチ切れ）を、信号のある実戦データから value に入れる」こと（§24/§25）。
policy を触らないのは、我々の手のクローン＝自己蒸留・相手の手＝雑音で policy を汚さないため。

### 訓練データの信号濃度 ≠ データ源の品質
「良いデッキ／強いエージェントの対局＝良い訓練データ」とは限らない。学ばせたい現象（例: 薄い盤面で負ける）
が**濃く起きているデータ**が良い教材。実測: エネ過多の弱いデッキ replay（ベンチ切れ負け63%）は、修正済み
デッキ（同25%）より value 学習に濃い。**何を学ばせたいかで教材の良し悪しは反転する**（§25）。
