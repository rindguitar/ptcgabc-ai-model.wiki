# 操縦レバーと意思決定の監査

← [用語集トップ](Home)

### レバー（lever）
訓練をやり直さず、**推論時のパラメータ1つで挙動を変える**小さな介入。低スペック環境で
「軍拡でなく推論時の工夫」を優先する本プロジェクトの主戦術。既定 off で入れておき、
単一変数 A/B で採否を決める。実装済み: `end_margin` `dev_margin` `select_margin` `bench_first`
`evacuate_prize` `fix_switch_target` `setup_active_rule` `attach_priors` `fetch_priors` `threat_bonus`。

### 逸脱（deviation）とマージン族（`select_margin` / `end_margin` / `dev_margin`）
**逸脱**＝探索（ISMCTS）が heuristic の提案と**違う手を選ぶ**こと。マージンは
「探索が heuristic を**これだけ上回った時にだけ**乗り換えてよい」という閾値で、
上げるほど heuristic に寄る（＝探索の逸脱を抑える）。
- `select_margin`: 全体の既定マージン（[ismcts.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/ismcts.py)・既定 0.05）。
- `end_margin`: **ターンを終える手（END）へ逸脱する時だけ**要求する非対称マージン（§60）。
- `dev_margin`: **展開手（PLAY/EVOLVE）を蹴って他へ逸脱する時だけ**要求する非対称マージン（§68・不採用）。
- 併用時は**大きい方を採用**（`max`）＝順序非依存で合成できる。
実測: 種別ごと変わる逸脱は **5.9回/戦**で、他の全レバー（0.15〜1.11回/戦）の 5〜40倍の母数（§90）。

### 発火量（回/戦）/ 発火 ≠ 実行
**発火量**＝そのレバーが「選択を実際に変える」回数を1試合あたりで測った値。
投入前に replay で実測し、**効果量の期待値を見積もる**のが本プロジェクトの作法。
ただし**発火（提案）と実行は別物**——MAIN/ATTACK の決定は探索が上書きできるため、
退避レバーは提案 1.06回/戦のうち**採用 30%**しか通らなかった（§83）。
一方**サブ選択は探索に上書きされない**（`_MCTS_SELECT_TYPES` は MAIN と ATTACK のみ）＝発火＝実行。

### サブ選択（sub-select）/ `_generic_select` フォールバック / 先頭取り率
MAIN/ATTACK 以外の細かい選択（何を捨てるか・どれをベンチに出すか・開幕アクティブを誰にするか等）。
[agents.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/agents.py) `_generic_select` に専用分岐が無いものは末尾の
`return list(range(count))`＝**先頭から必要数を取るだけ**に落ちる。
**先頭取り率 1.000 は「一度も選んでいない」の指紋**（§78）。

### 生存者バイアスを避ける監査の作法（§78）
❌ **自分の仮説の条件で母数を絞る**（例:「HP が半分以下で、にげるが合法な局面」）——
現行方策が作る状態しか観測できず、「機会が無い」という誤った結論が出る。
✅ **同じ決定タイプで上位帯（`others/`）と分布を比べる**。帯の先頭取り率も 1.000 なら
「選ぶ余地の無い決定」＝対照群として機能し、本当に無視してよいと言える
（実測の対照: `SKILL_ORDER` と `IS_FIRST` は帯も 1.000）。
この監査で「1試合あたり約10回の決定を決めていない」ことが判明した。
