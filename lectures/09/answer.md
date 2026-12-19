# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->

## 使った環境

- 使った環境：open-quri（Codespaces） / Quri（quri.omnicamp.us）
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）：
LLM_PROVIDER=gemini
ANSWER_AGENT_MODEL_NAME=gemini-3.5-flash-lite


## 質問と判定

<!-- 必要なだけ行を足します。 -->

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 |RAGとは何か？ |〇 | 問題ない|
| 2 |ハルシネーションとは何か？ |〇 |回答が短い。参照先も示されている |
| 3 |ハルシネーションを防ぐ方法を提案してください。| 〇|具体的に述べられている |
| 4 |この講義の最終回はいつですか？|〇 | 問題ない|
| 5 |システムプロンプトの役割を教えてください。 |〇 |参照先が示されている |
| 6 |最終課題の選択方法を教えてください。| ✖|プロジェクト候補（約10程度を予定）と答えている|
| 7 |最終課題の取り組み方をアドバスしてください。|〇 | 具体的で親切|
| 8 |最終課題で一番簡単なテーマを教えてください。 |〇 |教育的配慮のある回答になっている |
| 9 |最終課題の合格基準を教えてください。| 〇|資料に無い内容は無いと答えている |
| 10 |AIの今後の発展の方向性を教えてください。| 〇|資料に基づいて回答されている |

- 原因がありそうなところ（一言）：
- 事務的な内容に関して、検索がうまくいかない場合があるように感じた。
- 
- 失敗の分類と件数：事務的内容　１件

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 変えた 1 か所：
- 比べた質問：
- 変更前の回答（要点）とトレースの `prompt=`：
- 変更後の回答（要点）とトレースの `prompt=`：
- 違い（変わらなかった場合も、そのまま書く）：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎

- 結果（発展は、秒数かトークン数の前後も）：
@Teraoka-Hiroki ➜ /workspaces/open-quri/apps/demo-api (main) $ pnpm dev

> open-quri@0.0.0 dev /workspaces/open-quri
> ./scripts/dev.sh

demo-api (http://localhost:8001, LLM_PROVIDER=gemini) と learning-app を起動します...
learning-app は https://ominous-umbrella-94j7vjgqwgr3x4v6-5173.app.github.dev で開きます
INFO:     Will watch for changes in these directories: ['/workspaces/open-quri/apps/demo-api/src', '/workspaces/open-quri/packages/chat-core/src']

> learning-app@0.0.0 dev /workspaces/open-quri/apps/learning-app
> vite --port 5173 --strictPort


  VITE v7.3.5  ready in 2424 ms

  ➜  Local:   http://127.0.0.1:5173/
  ➜  press h + enter to show help
INFO:     Uvicorn running on http://127.0.0.1:8001 (Press CTRL+C to quit)
INFO:     Started reloader process [13912] using WatchFiles
INFO:     Started server process [14003]
INFO:     Waiting for application startup.
INFO:     Application startup complete.
INFO:     156.59.29.200:0 - "PUT /v1/users/me HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "PUT /v1/users/me HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "POST /v1/chat HTTP/1.1" 200 OK
                 pydantic-ai v2.63.0 • Python 3.13.18
      / \
     /   \       model: google:gemini-3.5-flash-lite • tools: 3 • capabilities: 0
   /___.___\
  /    |    \    observability: off — see every model and tool call live, with cost
/      |      \    set it up free with Pydantic Logfire: uvx logfire-cli wizard --task pydantic-ai
`---.._|_..---'    or use any OpenTelemetry backend: https://pydantic.dev/docs/ai/logfire/#otel

                 goes away once observability is on — or PYDANTIC_AI_NO_BANNER=1
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads/4aebdb74-d652-4c43-a631-3e4bf9d3eaf9 HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
--- trace ---
[question]    RAGとは何か？
[tool call]   keyword_search(query="RAG")
[tool return] 5件
              1b0a4825 第8回_講義資料       keyword 1.00  変更の対象：重みから、答えを決めるもの全部へ MLOps では重みが主役だった。 …
              2edadc41 第8回_演習資料       keyword 1.00  STEP 1：run の記録を読む MLflow の画面で、run の条件（Pa …
              d66aa2be 第8回 演習資料_予習用 keyword 1.00  STEP 1 ：run の記録を読む MLflow の画面で、run の条件（P …
              509ab0bf 第7回 講義・演習資料 keyword 1.00  データ基盤の選び方：用途とデータの扱い - 更新・分析・検索・保管の目的から、必 …
              e682b335 第6回　講義資料      keyword 1.00  事例｜ツールを検索で選ばせたら、必要なツールに届いた **Figure: ロボッ …
[tool call]   keyword_search(query="\"RAG\" \"検索\"")
[tool return] 5件
              2edadc41 第8回_演習資料       keyword 1.00  STEP 1：run の記録を読む MLflow の画面で、run の条件（Pa …
              d66aa2be 第8回 演習資料_予習用 keyword 1.00  STEP 1 ：run の記録を読む MLflow の画面で、run の条件（P …
              509ab0bf 第7回 講義・演習資料 keyword 1.00  データ基盤の選び方：用途とデータの扱い - 更新・分析・検索・保管の目的から、必 …
              e682b335 第6回　講義資料      keyword 1.00  事例｜ツールを検索で選ばせたら、必要なツールに届いた **Figure: ロボッ …
              bc1e70bd 第6回 文字起こし資料 keyword 1.00  エージェントが前段でコンテキストとか検索する対象を探して入れるとか、あと最近ディ …
[answer basis] mixed  申告 1 / 採用 0 / 外した 1
              bc1e70bd-eb4d-48e3-888e-eed6b32b5ef1  表示可（visible）でない ID
[citations]   なし
[answer]      639字  3.6秒  入力 16,018 / 出力 428 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
--- end trace ---
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "PUT /v1/users/me HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "PUT /v1/users/me HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "POST /v1/chat HTTP/1.1" 200 OK
--- trace ---
[question]    ハルシネーションとは何か？
[tool call]   vector_search(query="ハルシネーション")
[tool return] 5件
              c895882c 第二回 文字起こし資料 vector 0.76  もう一つは、これも皆さんよくご存知だと思いますし、ただ一方で最近のサービスを使っ …
              4466e586 第5回 文字起こし資料 vector 0.74  その次に、この問題を解決する1つの方法としてRAGというものがあるんですけども、 …
              f6ad48a2 第5回 文字起こし資料 vector 0.74  こちらなんですけども、LLMは自分が学習したデータの中のうちあんまり多くの回数出 …
              c895882c 第二回 文字起こし資料 vector 0.73  もう一つは、これも皆さんよくご存知だと思いますし、ただ一方で最近のサービスを使っ …
              f38582a7 第一回 音声書き起こし vector 0.72  こんな感じでですね、あのGeminiのAPIとかを結構簡単なコードでいつでも使え …
[answer basis] grounded  申告 2 / 採用 0 / 外した 2
              c895882c-63da-4e92-b6bb-9f49ebc6c450  表示可（visible）でない ID
              f6ad48a2-a1dc-4f2c-88c8-8cc7168e8678  表示可（visible）でない ID
[citations]   なし
[answer]      285字  3.8秒  入力 7,955 / 出力 259 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
--- end trace ---
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "POST /v1/chat HTTP/1.1" 200 OK
--- trace ---
[question]    ハルシネーションを防ぐ方法を提案してください。
[tool call]   keyword_search(query="ハルシネーション 防ぐ 対策 RAG")
[tool return] 5件
              7f076223 第5回 講義資料_予習用 keyword 1.00  本講義の構成 - 1 ハルシネーションと重みの限界 - 2 RAG が効く理由： …
              db4034a5 第5回 文字起こし資料 keyword 1.00  日付っていうのは例えば誰々の誕生日が3月1日とか12月23日とかそういうものって …
              1744017c 第5回 文字起こし資料 keyword 1.00  RAGについて話す前にICLについて話したいんですが、ICLは先ほどLLM基盤モ …
              7e39f262 第二回　講義資料     keyword 1.00  性質② 知らないことも、それらしく答えてしまう 確率的に「ありそうな文章」を作る …
              450ce3eb 第5回 文字起こし資料 keyword 1.00  それこそ2023年の頃にはみんなこのプロンプトエンジニアリングということを学んで …
[answer basis] grounded  申告 1 / 採用 1 / 外した 0
[citations]   第二回　講義資料
[answer]      778字  3.5秒  入力 7,444 / 出力 502 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
--- end trace ---
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "POST /v1/chat HTTP/1.1" 200 OK
--- trace ---
[question]    この講義の最終回はいつですか？
[tool call]   keyword_search(query="最終回 いつ")
[tool return] 5件
              9e4c1e46 第8回_講義資料       keyword 1.00  トレースの形式は、OpenTelemetry の規約にそろいつつある 生成AI向 …
              e7e09b1c 第8回_講義資料       keyword 1.00  3/4 変更を、どう自動で止めるか？ 段階化：何を変えたかで、何を測るかを決める …
              505e1d92 第8回 講義資料_予習用 keyword 1.00  トレースの形式は、OpenTelemetry の規約にそろいつつある 生成AI向 …
              d9998f7a 第8回 文字起こし資料 keyword 1.00  皆さんこんばんは。 お時間になりましたので、AIエンジニアリング実践講座第8回、 …
              04e21851 第8回 文字起こし資料 keyword 1.00  演習はCodespacesでいくんですが、レクチャーのリポジトリですね。 これを …
[tool call]   keyword_search(query="最終回")
[tool return] 5件
              1f3bead4 第6回 演習講義資料   keyword 1.00  第5回 宿題のふりかえり 第5回の宿題は、資料の取得のしかたを１つ変え、同じ質問 …
              09e6d842 第5回 演習資料       keyword 1.00  失敗した場所を、検索と回答に分ける 検索で根拠が取れたかと、取れた根拠を正しく使 …
              546fb47b 第5回 演習資料       keyword 1.00  第4回の振り返り：採点器にも確認が必要 前回は、人のラベルとLLMの判定を比べて …
              d08d2f74 第5回 演習講義資料‗予習用 keyword 1.00  失敗した場所を、検索と回答に分ける 検索で根拠が取れたかと、取れた根拠を正しく使 …
              2b31fb80 第5回 演習講義資料‗予習用 keyword 1.00  第4回の振り返り：採点器にも確認が必要 前回は、人のラベルとLLMの判定を比べて …
[tool call]   keyword_search(query="第10回")
[tool return] 5件
              7960be15 第8回_講義資料       keyword 1.00  今日は「［5］改善」の土台を作る 前回の振り返り 思い出してみよう：AIエンジニ …
              b028ac84 第8回 講義資料_予習用 keyword 1.00  前回の振り返り 今日は「［5］改善」の土台を作る 思い出してみよう：AIエンジニ …
              d9998f7a 第8回 文字起こし資料 keyword 1.00  皆さんこんばんは。 お時間になりましたので、AIエンジニアリング実践講座第8回、 …
              7f076223 第5回 講義資料_予習用 keyword 1.00  本講義の構成 - 1 ハルシネーションと重みの限界 - 2 RAG が効く理由： …
              f664d244 第一回　事務アナウンス keyword 1.00  講義予定｜カリキュラム 後半 - 第8回 2026/12/7（月） 19:00～ …
[tool call]   keyword_search(query="第13回")
[tool return] 5件
              c58accfa 第5回 文字起こし資料 keyword 1.00  11月21日土曜日の19時から20時に第5回のオフィスアワーというところで、学び …
              09e9f14a 第一回　講義資料     keyword 1.00  講座の進め方 本講座の地図：AI エンジニアリングの工程と各回の対応 **Fig …
              7d1230cd 第一回　講義資料     keyword 1.00  最終課題のお題例：講義の質問応答を支援するシステム - タイトル - 質問応答の …
              2935fb33 第一回　講義資料     keyword 1.00  最終課題の概要 - 概要 - アプリケーション開発 - 詳細 - プロジェクト候 …
              1cd2c121 第一回　講義資料     keyword 1.00  カリキュラム構成（全13回） ※ 内容は変更の可能性があります。 日程・講師は別 …
[tool call]   keyword_search(query="第13回 日程 2027")
[tool return] 5件
              da55ad63 受講の手引き Student Guide keyword 1.00  ## Lecture Recordings- The lecture recor …
              5c848660 AIE2026_最終課題_全体概要 keyword 1.00  スケジュール - 提出受付は第13回（1月25日）に始まり、締切は2027年3月 …
              1cd2c121 第一回　講義資料     keyword 1.00  カリキュラム構成（全13回） ※ 内容は変更の可能性があります。 日程・講師は別 …
              f664d244 第一回　事務アナウンス keyword 1.00  講義予定｜カリキュラム 後半 - 第8回 2026/12/7（月） 19:00～ …
              1c393197 第8回_講義資料       keyword 1.00  Gemini API は、旧モデルへの要求を新モデルへ転送する 提供元の「非推奨 …
[answer basis] grounded  申告 2 / 採用 2 / 外した 0
[citations]   第一回　事務アナウンス / 受講の手引き Student Guide
[answer]      129字  5.2秒  入力 58,232 / 出力 278 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
--- end trace ---
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "POST /v1/chat HTTP/1.1" 200 OK
--- trace ---
[question]    システムプロンプトの役割を教えてください。
[tool call]   keyword_search(query="システムプロンプト 役割")
[tool return] 5件
              b7d99f3a 第5回 講義資料_予習用 keyword 1.00  ルールは最小限の目次に - システムプロンプトは、細かすぎる指定と曖昧すぎる指示 …
              59d396c7 第5回 講義資料_予習用 keyword 1.00  ハーネスも ICL と見なせる どの構成物も、最後は文字列としてモデルに届く。  …
              7b1efebb 第5回 講義資料_予習用 keyword 1.00  おさらい：ハーネスの構成物 **Figure: ハーネス構成物と基盤モデル入力の …
              330cfe7c 第5回 文字起こし資料 keyword 1.00  左下にあるオーケストレーション機能だったり、真ん中の下にあるメモリだったりコンテ …
              9951f57a 第二回　講義資料     keyword 1.00  登場人物：モデルと、その入力（プロンプト・コンテキスト） モデルが見るのは、毎回 …
[answer basis] grounded  申告 1 / 採用 1 / 外した 0
[citations]   第二回　講義資料
[answer]      508字  2.7秒  入力 9,531 / 出力 339 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
--- end trace ---
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "POST /v1/chat HTTP/1.1" 200 OK
--- trace ---
[question]    最終課題の選択方法を教えてください。
[tool call]   keyword_search(query="最終課題 選択")
[tool return] 5件
              8bf29e1e 第5回 文字起こし資料 keyword 1.00  かなり余裕を持った設定にはしておりますので、万が一提出できなかった回とかがあれば …
              2935fb33 第一回　講義資料     keyword 1.00  最終課題の概要 - 概要 - アプリケーション開発 - 詳細 - プロジェクト候 …
              15d450ad 第一回 音声書き起こし keyword 1.00  修了要件等については、全十三回中八回以上の出欠アンケート、宿題の提出となります。 …
              92b1fc5a 受講の手引き Student Guide keyword 1.00  ### ツール> [! NOTE]> 💡 以下は当研究室講座共通の案内になります …
              7960be15 第8回_講義資料       keyword 1.00  今日は「［5］改善」の土台を作る 前回の振り返り 思い出してみよう：AIエンジニ …
[answer basis] grounded  申告 1 / 採用 1 / 外した 0
[citations]   第一回　講義資料
[answer]      272字  2.7秒  入力 11,161 / 出力 213 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
--- end trace ---
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "POST /v1/chat HTTP/1.1" 200 OK
--- trace ---
[question]    最終課題の取り組み方をアドバスしてください。
[tool call]   keyword_search(query="最終課題 取り組み方 アドバイス")
[tool return] 5件
              ceef4bf8 AIE2026_最終課題_全体概要 keyword 1.00  最終課題の概要 松尾・岩澤研究室の実際の課題に即した5つの発注書から1つ以上を選 …
              bd2b3c64 第8回 文字起こし資料 keyword 1.00  今回のテーマも、基礎から実装へということで、講義の復習に加えて、基礎の課題に取り …
              729921da 第7回 講義・演習資料 keyword 1.00  演習環境：受講生ごとの専用AWSアカウント 他の受講生の環境と分離されています。 …
              f6657b8f 第7回 文字起こし資料 keyword 1.00  演習で作るチャットアプリこんな感じ。 ブラウザCDN、コンテンツデリバリーネット …
              2f7c9534 第7回 文字起こし資料 keyword 1.00  皆さんこんばんは。 お時間になりましたのでAIエンジニアリング実践講座2026オ …
[answer basis] grounded  申告 2 / 採用 1 / 外した 1
              bd2b3c64-34b4-4efa-b7cf-6fbe0ee8f4ef  表示可（visible）でない ID
[citations]   AIE2026_最終課題_全体概要
[answer]      713字  3.6秒  入力 11,420 / 出力 505 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
--- end trace ---
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "POST /v1/chat HTTP/1.1" 200 OK
--- trace ---
[question]    最終課題で一番簡単なテーマを教えてください。
[tool call]   keyword_search(query="最終課題 簡単 テーマ 選択")
[tool return] 5件
              2935fb33 第一回　講義資料     keyword 1.00  最終課題の概要 - 概要 - アプリケーション開発 - 詳細 - プロジェクト候 …
              bd2b3c64 第8回 文字起こし資料 keyword 1.00  今回のテーマも、基礎から実装へということで、講義の復習に加えて、基礎の課題に取り …
              d42ce368 第7回 文字起こし資料 keyword 1.00  アカウントが出来たてほやほやすぎてBedrockの許可がまだ通ってなくて、今ね、 …
              8af02a6b 第7回 文字起こし資料 keyword 1.00  開くとログイン画面が出ますので、事前に今回のAIエンジニアリングで登録した、先ほ …
              2f7c9534 第7回 文字起こし資料 keyword 1.00  皆さんこんばんは。 お時間になりましたのでAIエンジニアリング実践講座2026オ …
[answer basis] grounded  申告 2 / 採用 1 / 外した 1
              bd2b3c64-34b4-4efa-b7cf-6fbe0ee8f4ef  表示可（visible）でない ID
[citations]   第一回　講義資料
[answer]      637字  3.5秒  入力 12,416 / 出力 457 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
--- end trace ---
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "POST /v1/chat HTTP/1.1" 200 OK
--- trace ---
[question]    最終課題の合格基準を教えてください。
[tool call]   keyword_search(query="最終課題 合格基準")
[tool return] 5件
              bd2b3c64 第8回 文字起こし資料 keyword 1.00  今回のテーマも、基礎から実装へということで、講義の復習に加えて、基礎の課題に取り …
              729921da 第7回 講義・演習資料 keyword 1.00  演習環境：受講生ごとの専用AWSアカウント 他の受講生の環境と分離されています。 …
              f6657b8f 第7回 文字起こし資料 keyword 1.00  演習で作るチャットアプリこんな感じ。 ブラウザCDN、コンテンツデリバリーネット …
              2f7c9534 第7回 文字起こし資料 keyword 1.00  皆さんこんばんは。 お時間になりましたのでAIエンジニアリング実践講座2026オ …
              4a080447 AIエンジニアリング実践講座_AWSアクセスポータルへの初回ログイン手順 keyword 1.00  AWS アクセスポータルへの初回ログイン確認のお願い - 演習及び宿題、最終課題 …
[tool call]   keyword_search(query="修了要件 最終課題 合格")
[tool return] 5件
              2f7c9534 第7回 文字起こし資料 keyword 1.00  皆さんこんばんは。 お時間になりましたのでAIエンジニアリング実践講座2026オ …
              d5ab9763 第6回 文字起こし資料 keyword 1.00  もしつけていただける場合は、GitHubのリポジトリの方に動画も含めて入れていた …
              6c6cac28 第一回　事務アナウンス keyword 1.00  【重要】修了要件 - 以下の要件を全て満たす方は修了認定を満たします（十分条件で …
              15d450ad 第一回 音声書き起こし keyword 1.00  修了要件等については、全十三回中八回以上の出欠アンケート、宿題の提出となります。 …
              988dd2aa 受講の手引き Student Guide keyword 1.00  「1回**欠席した・1回宿題提出できなかったが修了可能か？ 」といった**個別の …
[tool call]   keyword_search(query="評価の観点 最終課題")
[tool return] 5件
              d5ab9763 第6回 文字起こし資料 keyword 1.00  もしつけていただける場合は、GitHubのリポジトリの方に動画も含めて入れていた …
              bd2b3c64 第8回 文字起こし資料 keyword 1.00  今回のテーマも、基礎から実装へということで、講義の復習に加えて、基礎の課題に取り …
              729921da 第7回 講義・演習資料 keyword 1.00  演習環境：受講生ごとの専用AWSアカウント 他の受講生の環境と分離されています。 …
              f6657b8f 第7回 文字起こし資料 keyword 1.00  演習で作るチャットアプリこんな感じ。 ブラウザCDN、コンテンツデリバリーネット …
              2f7c9534 第7回 文字起こし資料 keyword 1.00  皆さんこんばんは。 お時間になりましたのでAIエンジニアリング実践講座2026オ …
[answer basis] grounded  申告 2 / 採用 2 / 外した 0
[citations]   第一回　事務アナウンス / 受講の手引き Student Guide
[answer]      498字  4.7秒  入力 33,550 / 出力 409 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
--- end trace ---
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "POST /v1/chat HTTP/1.1" 200 OK
--- trace ---
[question]    AIの今後の発展の方向性を教えてください。
[tool call]   keyword_search(query="AIの今後の発展 方向性 発展")
[tool return] 5件
              12473347 第8回　宿題          keyword 1.00  宿題の提出 演習と同じ lectures/08/answer.md の「宿題」欄 …
              6fdbf756 第8回　宿題          keyword 1.00  宿題の進め方（発展 2／2）：PR でゲートが止まることを確かめる わざと落ちる …
              493fc9f5 第8回　宿題          keyword 1.00  宿題の進め方（発展 1/2）：GitHub Actions を準備する PR を …
              4ee02279 第8回　宿題          keyword 1.00  宿題：どれか 1 つで完了 基礎・実装・発展の 3 つから 1 つを選びます。  …
              11e73a3e 第8回_演習資料       keyword 1.00  宿題の提出 演習と同じ lectures/08/answer.md の「宿題」欄 …
[tool call]   vector_search(query="AIの今後の発展 方向性")
[tool return] 5件
              64b3a679 第一回 音声書き起こし vector 0.76  要は十二時間こなすっていうのが、あの、人間が十二時間ぐらいかかるものを AI が …
              cff83e98 第一回 音声書き起こし vector 0.75  で、問題設定自体そんなに喋ってないので、あの、深く説明してないですけども、簡単に …
              f49a85fd 第3回 文字起こし資料 vector 0.75  最近はClaude Codeとかどんどん、Claude Codeを例に出すんです …
              75955921 第一回 音声書き起こし vector 0.74  あの、今日やった評価の話とかをどう考えますか？ とか、どうやって改善していきます …
              3636c825 第5回 文字起こし資料 vector 0.74  多分ちょっと質問の趣旨を掴みきれてないのはあると思うんですが、それで言うとLLM …
[answer basis] grounded  申告 2 / 採用 0 / 外した 2
              64b3a679-825b-4977-829c-02909297009f  表示可（visible）でない ID
              f49a85fd-8b4a-46b8-8d8c-4717b63c35df  表示可（visible）でない ID
[citations]   なし
[answer]      610字  5.4秒  入力 22,296 / 出力 445 トークン
[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
--- end trace ---
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/courses HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/threads?limit=50 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/instructor-questions HTTP/1.1" 404 Not Found
INFO:     156.59.29.200:0 - "GET /v1/threads/2643e025-fa86-4edb-b85e-43f7fc45c521 HTTP/1.1" 200 OK
INFO:     156.59.29.200:0 - "GET /v1/users/me/settings HTTP/1.1" 200 OK


- 気づき・疑問：自分自身の履歴を学習させた自身のボットが実用化できる時代になったと感じた。
- 
