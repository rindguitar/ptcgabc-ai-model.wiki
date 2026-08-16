# 並列・実行環境

← [用語集トップ](Home)

### ProcessPoolExecutor / fork vs spawn
Python で複数プロセスに仕事を分散する仕組み。**fork**＝親をコピーして子を作る（速いが、親が CUDA を
初期化済みだと子がハングする事故がある）。**spawn**＝子を新規起動（安全だが起動が遅い）。本プロジェクトは
NN を使う並列収集で **spawn** を採用（fork+CUDA ハング回避）。[nn_collect.py](https://github.com/rindguitar/ptcgabc-ai-model/blob/main/src/nn_collect.py)。

### GPU vs CPU / batch=1
GPU は**大きなバッチ**の行列計算が速い。MCTS は1局面ずつ（**batch=1**）小さなネットを呼ぶので、転送
オーバヘッドで GPU はむしろ遅い → **CPU 推論＋複数プロセス並列**が有効。学習（大バッチ）だけ GPU を使う。

### git worktree（作業ツリーの隔離）
同じリポジトリの**別ブランチを別ディレクトリに展開**する git 機能。長時間ジョブ（Docker が作業
ディレクトリを bind-mount して実行中）を壊さずに、互換性を破る変更（特徴次元の変更等）を並行開発
できる。ブランチを切るだけではファイル実体が共有されるため不十分、という落とし穴への対策。
追跡外の資産（エンジン・データ・モデル）は symlink で見せる。
