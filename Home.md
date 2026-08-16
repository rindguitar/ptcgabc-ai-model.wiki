# 用語集

ポケモンカード対戦 AI（Kaggle PTCG AI Battle Challenge Strategy）の開発で使った
技術用語を、初学者向けに短く説明する。数式には記号の意味を併記した。

リポジトリ: [ptcgabc-ai-model](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/README.md) ／ 設計判断の記録: [decisions.md](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/docs/learning/decisions.md) ／ コード構造: [architecture.md](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/docs/learning/architecture.md)

> カードの参照は規約に従い **cardId・数値・カテゴリ**までとしている（カード名・ワザ名・効果文は含まない）。

## 目次

### [探索（ゲーム木 / MCTS 系）](01-Search-MCTS)

ゲーム木 / フォワードモデル ・ MCTS（Monte Carlo Tree Search・モンテカルロ木探索） ・ rollout / playout（ロールアウト） ・ UCT（Upper Confidence bounds applied to Trees） ・ PUCT（Predictor + UCT） ・ ISMCTS（Information Set MCTS）/ determinized UCT / PIMC ・ determinization（決定化） ・ 相手デッキ推定（ベイズ重み付け / belief sharpening） ・ time_budget / c_puct / iters_per_det / sims / dets

### [ニューラルネット / 強化学習](02-Neural-Net-and-RL)

AlphaZero ・ policy head / value head / PVNet ・ features（特徴量） / encoding ・ 効果カテゴリ（effect categories） ・ cardId 埋め込み（embedding） ・ 接地 floor（grounded floor / 安全弁） ・ 蒸留（distillation）/ behavioral cloning（行動クローン） ・ AlphaGo 型 pilot（クローン priors × 接地ロールアウト / leaf_rollouts） ・ 行動クローンの複合誤差（compounding errors / covariate shift） ・ one-hot / soft-π（ソフトターゲット）/ 温度（temperature） ・ cross-entropy（交差エントロピー）/ BCE ・ self-play（自己対戦）/ policy improvement operator（方策改善演算子） ・ replay buffer（リプレイバッファ） ・ warm-start（ウォームスタート） ・ catastrophic forgetting / continual learning（継続学習） ・ drift（ドリフト）/ 安全弁 ・ 重み平均（EMA / SWA） ・ Dirichlet 根ノイズ（root exploration noise） ・ 収集深度と評価深度の分離（collect-sims） ・ 自己蒸留の空転 / behavioral cloning の天井 ・ 注入テスト（value への手作り補正による事前検証） ・ 温度スケジュール（self-play の手選択） ・ z ラベル汚染 / credit assignment（貢献の帰属） ・ 偽相関（spurious correlation）の学習 ・ カナリア評価（canary） ・ offline 学習 / replay からの value fine-tune ・ 訓練データの信号濃度 ≠ データ源の品質

### [学習ログ・指標](03-Training-Metrics)

loss（損失 / ロス） ・ value_loss（価値損失） ・ policy_loss（方策損失） ・ iter（反復 / iteration） ・ new_samples（新規サンプル数） ・ buffer（リプレイバッファのサイズ） ・ eval_winrate（評価勝率） ・ epoch（エポック） ・ batch_size / 勾配累積（gradient accumulation） ・ lr（学習率 / learning rate） ・ Adam（オプティマイザ / optimizer） ・ logits / softmax / log_softmax ・ 価値ターゲット z / 方策ターゲット π

### [デッキ最適化（探索 × ゲーム理論）](04-Deck-Optimization)

double-oracle / league（リーグ） ・ worst-case / minimax 目的 ・ incumbent / 非弱化（non-weakening）更新 ・ keep-best ラチェット（ratchet）/ gate（ゲート） ・ 共適応ロック（deck × pilot の近親交配） ・ ネットデッキ（netdecking） ・ エンジン回転数（エンジンループ） ・ 両席操縦交絡（eval-deck の測定限界） ・ ミラー評価の罠（mirror-eval pitfall） ・ 構成射影（composition projection）

### [評価・統計](05-Evaluation-and-Statistics)

過学習（overfitting）/ 汎化（generalization） ・ gauntlet（ガントレット）/ proxy metric（代理指標） ・ 勝率ノイズ / 標準誤差(SE) / min-of-N バイアス ・ 事前登録（pre-registration） ・ フィールドスカウト / 敗因研究モード ・ アーキタイプ（型）と実行度 ・ 行動差分レポート（behavior diff） ・ 用量反応（dose-response） ・ Common Random Numbers（CRN・共通乱数） ・ 確認評価 / ヒステリシス（best 昇格） ・ 教師自己一致率（teacher self-agreement）

### [並列・実行環境](06-Runtime-and-Parallelism)

ProcessPoolExecutor / fork vs spawn ・ GPU vs CPU / batch=1 ・ git worktree（作業ツリーの隔離）

### [このプロジェクト固有](07-Project-Specific)

cabt エンジン ・ search API / search_begin_input ・ episode / replay（kaggle_environments） ・ pilot（操縦） ・ ratchet / distill / improve（運用コマンド） ・ 提出の時間管理（game budget / 時間ガード / 600秒クロック）

### [対戦の基礎用語](08-Game-Basics)

サイド（prize）/ 献上サイド / `prize_value` ・ アクティブ / ベンチ / ベンチ切れ ・ デッキ切れ（deck out） ・ たね / 進化 ・ エネ付与（attach）/ 律速 ・ 引きずり出し（gust） ・ にげる（retreat）/ 入替札 ・ 壁（wall） ・ OHKO / リーサル / `ko_threat` ・ 帯（band） ・ カウンター群 / 相性構造 ・ 型（family / F0・F4 …）

### [実戦 A/B の運用](09-Live-AB-Testing)

提出枠（submission slot）/ 旧側・最新側 / 2連アップロード ・ 単一変数 A/B（§34） ・ 同時対照（simultaneous control）/ paired A/B ・ 配線プローブ（wiring probe） ・ 床（floor・実績帯） ・ 早期中止基準（early stopping criteria）

### [操縦レバーと意思決定の監査](10-Levers-and-Auditing)

レバー（lever） ・ 逸脱（deviation）とマージン族（`select_margin` / `end_margin` / `dev_margin`） ・ 発火量（回/戦）/ 発火 ≠ 実行 ・ サブ選択（sub-select）/ `_generic_select` フォールバック / 先頭取り率 ・ 生存者バイアスを避ける監査の作法（§78）
