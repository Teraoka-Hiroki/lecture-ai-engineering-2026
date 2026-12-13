# 第8回 解答

## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：

STEP2(不合格):
(aie2026-exercises) @Teraoka-Hiroki ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run --with mlflow==3.18.0 python -m app.gate --name 出典の指示なし
echo $?
[条件] モデル gemini-3.5-flash-lite ／ 指示 f5b3ae3f5037 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット f0b036c（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 4.38s
  ベースラインから変わったもの: 指示（答えが変わりうるので、段階1で測る必要があります）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・2.1 秒）
      回答の冒頭: 第1回講義資料によると、AIエンジニアリングにおける5つの工程は以下の通りです。  1. **問題設定**    - 入力と出力を決める    - 評価方法を決…
  lec02-lora     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・1.7 秒）
      回答の冒頭: 第2回の講義資料によると、LoRAでは以下のようになっています。  * **固定するもの（学習しないもの）**：   * 元の重み $W$ （本体はそのまま固定…
  lec03-loop     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・1.7 秒）
      回答の冒頭: 第3回の講義資料によると、エージェントの「ループ」の仕組みや特徴について以下のように説明されています。  * **ツールの結果を自動的に入力する仕組み（Part…
[集計]
  退行ケースの合格率: 0.00（ベースライン 1.00 ± 0.00）
  出典付与率: 0.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.00（ベースライン 2.33）
  1回の質問の時間: 平均 1.9 秒・中央値 1.7 秒・最大 2.1 秒（ベースライン 平均 2.6 秒）
[判定] 不合格：退行ケースのうち 3 件が不合格です。この変更はゲートで止まります
[run] MLflow に記録しました（experiment: lec08-gate ／ run: 出典の指示なし）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/13 00:34:15 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...
1

STEP3(合格):
(aie2026-exercises) @Teraoka-Hiroki ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ uv run --with mlflow==3.18.0 python -m app.gate --name 元に戻した
[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット f0b036c（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 4.67s
  ベースラインから変わったもの: なし（答えを決めるものは同じです。CI なら段階1を省けます）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.4 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.0 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・3.1 秒）
[集計]
  退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.33（ベースライン 2.33）
  1回の質問の時間: 平均 2.5 秒・中央値 2.4 秒・最大 3.1 秒（ベースライン 平均 2.6 秒）
[判定] 合格：退行ケースはすべて合格しました
[run] MLflow に記録しました（experiment: lec08-gate ／ run: 元に戻した）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/13 00:37:50 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...



- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
- 気づき・疑問：
・ゲートが再び合格する
・評価指標がベースラインに戻る
・MLflowに復帰後のrunが記録される


## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎

- やったこと：：予備のモデルで同じゲートを回す

- 結果：
元に戻した状態：
- page_id: lec01-main-p034
  document_id: lec01-main
  lecture: 1
  document_title: AIエンジニアリング概論とAIコーディング
  section: AIエンジニアリングの基礎
  title: AI エンジニアリングは、 5 つの工程の繰り返し
  page: 34
  content: |-
    考え方 ①　モデルの周辺まで理解する
    AI エンジニアリングは、 5 つの工程の繰り返し
    モデルを作るのは一部。問題設定から改善まで、すべての工程を自分で回す
    問題設定
    • 入力と出力を決める
    • 評価方法を決める
    • 実現性・価値を
    見積もる
    本講座 第 4 回
    データ収集
    • 学習・評価データを
    用意
    • データの流れを設計
    本講座 第 5 回
    モデル学習
    • モデルの選択・適応
    • うまくいかない
    原因の切り分け
    本講座 第 2 ・ 3 ・ 6 回
    デプロイ
    • 使える形で公開
    • システム構成・負荷
    対策
    本講座 第 7 回
    改善
    • 運用状況の監視
    • 自動テスト・反映
    • MLOps
    本講座 第 8 〜 10 回
    結果を見て前の工程に戻る（改善サイクル）。各工程を短く回すほど、速く良くなる
    © Matsuo-Iwasawa Lab, The University of Tokyo 34
  distance: 0.16532395780086517
- page_id: lec01-main-p054
  document_id: lec01-main
  lecture: 1
  document_title: AIエンジニアリング概論とAIコーディング
  section: AIエンジニアリングの基礎
  title: AI エンジニアリングの基礎のまとめ
  page: 54
  content: |-
    AI エンジニアリングの基礎
    AI エンジニアリングの基礎のまとめ
    問題設定
    • 入力と出力を決める
    • 評価方法を決める
    • 実現性・価値を
    見積もる
    データ収集
    • 学習・評価データを
    用意
    • データの流れを設計
    モデル学習
    • モデルの選択・適応
    • うまくいかない
    原因の切り分け
    デプロイ
    • 使える形で公開
    • システム構成・負荷
    対策
    改善
    • 運用状況の監視
    • 自動テスト・反映
    • MLOps
    AI エンジニアリングは「総合格闘技」。評価と改善のサイクルを回すことが肝
    ただし、それぞれを支援するツールやパターンは存在する（本講座ではそれを説明します）
    © Matsuo-Iwasawa Lab, The University of Tokyo 54
  distance: 0.1791093945503235
- page_id: lec01-main-p051
  document_id: lec01-main
  lecture: 1
  document_title: AIエンジニアリング概論とAIコーディング
  section: AIエンジニアリングの基礎
  title: '[4] デプロイ：作ったものを、使える状態にする'
  page: 51
  content: |-
    例題で考える
    [4] デプロイ：作ったものを、使える状態にする
    Web での公開、応答速度、利用者が増えたときの負荷への対応など
    問題設定
    • 入力と出力を決める
    • 評価方法を決める
    • 実現性・価値を
    見積もる
    データ収集
    • 学習・評価データを
    用意
    • データの流れを設計
    モデル学習
    • モデルの選択・適応
    • うまくいかない
    原因の切り分け
    デプロイ
    • 使える形で公開
    • システム構成・負荷
    対策
    改善
    • 運用状況の監視
    • 自動テスト・反映
    • MLOps
    第 7 回「クラウド・デプロイ・スケーリング」で詳しく扱います
    © Matsuo-Iwasawa Lab, The University of Tokyo 51
  distance: 0.18591271340847015
- page_id: lec01-main-p053
  document_id: lec01-main
  lecture: 1
  document_title: AIエンジニアリング概論とAIコーディング
  section: AIエンジニアリングの基礎
  title: '[5] 改善：実際は、行ったり来たりしながら前に進む'
  page: 53
  content: |-
    例題で考える（別案）
    [5] 改善：実際は、行ったり来たりしながら前に進む
    時間とともに工程を進み、うまくいかなければ前の工程へ戻る。回すほど 1 周は速くなる
    問題設定
    データ収集
    モデル学習
    デプロイ
    改善
    1 2
    3
    4
    時間
    1 思ったより性能が出ない　→ データを追加・見直す 2 想定外の質問・使われ方が来る　→ 問題設定と評価を見直す
    3 特定の種類の質問が苦手と分かる　→ データや資料を追加する 4 応答が遅い・コストが高い　→ システム構成を見直す
    © Matsuo-Iwasawa Lab, The University of Tokyo 53
  distance: 0.1886862814426422
- page_id: lec01-main-p032
  document_id: lec01-main
  lecture: 1
  document_title: AIエンジニアリング概論とAIコーディング
  section: AIエンジニアリングの基礎
  title: AI エンジニアリングは「総合格闘技」である
  page: 32
  content: |-
    考え方 ①　モデルの周辺まで理解する
    AI エンジニアリングは「総合格闘技」である
    講義で扱う AI はモデル学習が中心。実際の AI エンジニアリングは全工程を扱う
    通常の講義で扱う AI
    問題設定
     データ収集
     モデル学習
     デプロイ
     改善
    実際の AI エンジニアリング
    問題設定
     データ収集
     モデル学習
     デプロイ
     改善
    モデル学習は 5 つの工程の 1 つにすぎない
    問題設定からデータ・デプロイ・改善まで、すべてを扱う必要がある
    © Matsuo-Iwasawa Lab, The University of Tokyo 32
  distance: 0.194235160946846

3回リピート：
(aie2026-exercises) @Teraoka-Hiroki ➜ /workspaces/lecture-ai-engineering-2026 (lec08) $ AIE_MODEL=gemini-3.1-flash-lite uv run --with mlflow==3.18.0 python -m app.gate --repeat 3 --name 予備モデ
[条件] モデル gemini-3.1-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット f0b036c（未コミットの変更あり）
[段階0] テストを実行します（LLM を呼びません）
  28 passed in 4.73s
  ベースラインから変わったもの: モデル（答えが変わりうるので、段階1で測る必要があります）
[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
  --- 1 回目 ---
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.8 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.6 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.2 秒）
  --- 2 回目 ---
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・5.0 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・4.7 秒）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.6 秒）
  --- 3 回目 ---
  lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.3 秒）
  lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.3 秒）
  レート制限に達しました。1分ほど待ってから再実行してください。（30 秒待って再実行します）
  レート制限に達しました。1分ほど待ってから再実行してください。（30 秒待って再実行します）
  lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・3.0 秒）
[集計]
  退行ケースの合格率: 1.00 ± 0.00（ベースライン 1.00 ± 0.00）
  出典付与率: 1.00 ± 0.00（ベースライン 1.00 ± 0.00）
  検索エラーの割合: 0.00（ベースライン 0.00）
  1回の質問のモデル応答: 2.00（ベースライン 2.33）
  1回の質問の時間: 平均 3.1 秒・中央値 2.6 秒・最大 5.0 秒（ベースライン 平均 2.6 秒）
[判定] 合格：退行ケースはすべて合格しました
[run] MLflow に記録しました（experiment: lec08-gate ／ run: 予備モデ）
  画面で見るには、別のターミナルで次を実行します:
  uv run --with mlflow==3.18.0 mlflow server --backend-store-uri sqlite:///.cache/mlflow/mlflow.db --port 5000
2026/12/13 00:48:38 INFO mlflow.tracing.export.async_export_queue: Flushing the async trace logging queue before program exit. This may take a while...

- page_id: lec03-main-p012
  document_id: lec03-main
  lecture: 3
  document_title: AIエージェント
  section: Part 2 エージェントを組み立てる
  title: ループ：ツールの結果を自動的にモデルに入力する
  page: 12
  content: |-
    ループ：ツールの結果を自動的にモデルに入力する
    出典）Willison「tools in a loop」（2025/9/18）、Yao et al.（2022）ReAct を基に作成。
    ©MATSUO-IWASAWA LAB, THE UNIVERSITY OF TOKYO
    モデル
    次の操作を書く
    ハーネス
    モデルを動かすプログラム
    ツール
    テスト・ファイル・検索
    ① 呼び出しを書く ② 実行
    ③ 結果をコンテキストに戻す
  distance: 0.23851658403873444
- page_id: lec03-main-p004
  document_id: lec03-main
  lecture: 3
  document_title: AIエージェント
  section: 冒頭
  title: アジェンダ
  page: 4
  content: |-
    アジェンダ
    ©MATSUO-IWASAWA LAB, THE UNIVERSITY OF TOKYO
    エージェントの構成
    Part 2  エージェントを組み立てる
    ゼロから作る AI エージェント
    部品を設計する
    Part 3  ループ
    誤差の累積と戻れるループ
    Part 4  ツール
    MCP・実行前の承認・並列化
    Part 5  構造化出力とツール呼び出し
    形式に合う出力だけを作る・Jev
    Part 6  メモリ
    長期記録・Skill
    安全性
    Part 7  停止条件
    止める仕組みをループの外側に置く
    Part 8  失敗時の振る舞い
    立ち直る・正直に言う・安全にやり直す
    Part 9  信頼境界とハーネス
    信じるものを分け、サンドボックスで囲う
    Part 10  RSI とエージェント
    オートリサーチ
    • LLM とチャットの仕組み
    • システムプロンプトとキャッシュ
    • ツール・ループ・メモリ
    • モデル＋ハーネス、ハーネスでの差
  distance: 0.27495431900024414
- page_id: lec03-main-p021
  document_id: lec03-main
  lecture: 3
  document_title: AIエージェント
  section: Part 3 ループ
  title: autoresearch
  page: 21
  content: |-
    autoresearch
    Karpathy氏が公開した、AIに実験を回させる仕組み。良くなった実験だけを残し、そこから次を試す。
    出典）karpathy/autoresearch（GitHub）の README と program.md（2026/10/21 取得）。
    ©MATSUO-IWASAWA LAB, THE UNIVERSITY OF TOKYO
    最初のコード
    val_bpb 1.000
    学習率を上げる
    val_bpb 0.985
    層を増やす
    val_bpb 1.010
    バッチを倍に
    val_bpb 0.990
    正規化を変える
    val_bpb 0.962
    活性化関数を変える
    val_bpb 0.970
    学習率の下げ方
    val_bpb 0.951
    …人が止めるまで
    伸び続ける
    スコア向上：残して、そこから次を試す
    低下：結果を捨て、元の地点に戻る
  distance: 0.2835034132003784
- page_id: lec03-main-p008
  document_id: lec03-main
  lecture: 3
  document_title: AIエージェント
  section: Part 2 エージェントを組み立てる
  title: チャット：これまでのやり取りを毎回すべて送り直している
  page: 8
  content: |-
    チャット：これまでのやり取りを毎回すべて送り直している
    会話が続いて見えるのは、毎回これまでの全文を送っているから。
    出典）説明用の模式図。
    ©MATSUO-IWASAWA LAB, THE UNIVERSITY OF TOKYO
    1回目 メッセージ1 LLM 返答1
    2回目 メッセージ1 返答1 メッセージ2 LLM 返答2
    3回目 メッセージ1 返答1 メッセージ2 返答2 メッセージ3 LLM 返答3
    コンテキスト（モデルに渡す入力の全体。毎回これを全部送る）
  distance: 0.28660741448402405
- page_id: lec03-main-p018
  document_id: lec03-main
  lecture: 3
  document_title: AIエージェント
  section: Part 3 ループ
  title: Part 3 ループ
  page: 18
  content: |-
    Part 3
    ループ
    誤差の累積
    ©MATSUO-IWASAWA LAB, THE UNIVERSITY OF TOKYO
  distance: 0.289744108915329




- 気づき・疑問：
予備モデルを障害時の切り替え先として利用できるかを確認した。
特に、応答時間は一部の呼び出しが数十秒になる可能性があるため、平均だけでなく中央値と最大値も見ることがポイントであった。
「予備モデルでもゲートを通るか」だけでなく、品質・速度・コストに大きな問題がなく、実際の代替モデルとして使えるかを総合的に判断が重要であった。
