# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：



``` # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }


```

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-db8cfd67ee30cae7127ea39932"

- STEP 4 の `cloudfront_distribution_id`："E3P7WE93HI03LD"

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
HTTP/2 401 
content-type: application/json
content-length: 26
date: Fri, 04 Dec 2026 23:46:09 GMT
x-amz-apigw-id: H4mOQEs7IAMEXyw=
x-amzn-requestid: 02c419e5-2dea-4d20-a391-3b13c34e2548
access-control-allow-origin: *
access-control-allow-headers: Content-Type,X-Amz-Date,Authorization,X-Api-Key,X-Amz-Security-Token
x-amzn-errortype: UnauthorizedException
x-cache: Error from cloudfront
via: 1.1 ba27ce03782dde4e1a9edba0c10f6262.cloudfront.net (CloudFront)
x-amz-cf-pop: SIN2-P11
x-amz-cf-id: bJF6JqGnCIDaPQXdJIZAQF17po6fzP19FCJH5dYqtQ3-Bxht9gW5-w==

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-04T23:33:53.324000+00:00 2026/12/04/[$LATEST]963f479865664f44a6db0da0ca6a990d Using model: us.amazon.nova-lite-v1:0
2026-12-04T23:33:54.269000+00:00 2026/12/04/[$LATEST]963f479865664f44a6db0da0ca6a990d Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？何か質問や話したいことがあれば、遠慮なく教えて下さいね。元気に過ごせていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 3, "outputTokens": 39, "totalTokens": 42, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T23:33:54.285000+00:00 2026/12/04/[$LATEST]963f479865664f44a6db0da0ca6a990d REPORT RequestId: 30e8e219-876f-44c1-971d-f7745b9441fc    Duration: 2683.30 ms  Billed Duration: 3035 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 350.87 ms
2026-12-04T23:35:23.201000+00:00 2026/12/04/[$LATEST]963f479865664f44a6db0da0ca6a990d Using model: us.amazon.nova-lite-v1:0
2026-12-04T23:35:26.939000+00:00 2026/12/04/[$LATEST]963f479865664f44a6db0da0ca6a990d Bedrock response: {"output": {"message": {"content": [{"text": "アドラー心理学において、「価値低減傾向」とは、個人が自分の価値や能力を過小評価し、自分の存在意義や価値を過小に見積もる傾向を指します。この傾向は、個人が自分の限界や欠点に過度に焦点を当て、長所や能力を認識しにくい状態につながります。この結果、自信が低下し、自己肯定感が損なわれることがあります。\n\n具体的には、次のような特徴があります：\n\n1. **自己否定的思考**：自分の能力や価値を過小評価し、自分の行動や意見を軽視する傾向があります。\n   \n2. **劣等感**：他人と比較して自分が劣っていると感じ、自分の存在価値が低いと考える傾向があります。\n\n3. **目標設定の低さ**：自分の能力を過小評価するため、目標設定が低くなり、より高い成果や成功を達成する機会を逃してしまいます。\n\n4. **他人からの評価への依存**：自分の価値を他人からの承認や評価に大きく依存し、自分自身の内発的な価値観を軽視しがちです。\n\nこの価値低減傾向は、個人の心理的健康に悪影響を及ぼし、うつ病や不安障害などの精神疾患を引き起こすリスクを高める可能性があります。アドラー心理学では、このような傾向を克服するために、自己肯定的な思考の育成や、より高い目標設定、他者との協力関係の構築などが推奨されます。\n\nアドラー心理学では、個人が自分の価値を認識し、自己肯定感を高めることが、心理的な健康と幸福につながると考えています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 65, "outputTokens": 418, "totalTokens": 483, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T23:35:26.944000+00:00 2026/12/04/[$LATEST]963f479865664f44a6db0da0ca6a990d REPORT RequestId: 3e2cf6a8-31b1-49c0-82cc-88e838d0cf84    Duration: 3743.74 ms  Billed Duration: 3744 ms        Memory Size: 128 MB     Max Memory Used: 90 MB

```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 
- やったこと：
１．準備とAWSへのログイン実行先とモデルの利用を確かめる
２．stateの保存先を用意し、planを読む作成するものと権限を読む
３．applyで初回デプロイ計画を実行環境へ反映する
４．公開URL・認証・ログで動作確認画面とAPIの動作を確かめ

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
初回デプロイ、URL・認証・回答を確認した。
 実行先を確認
１．アカウントID・リージョン・作業ロールを確認した。
２．環境をそろえ、配布コードと依存関係を用意し、設定を確認した。
３．作成するものを読み、 planで、公開範囲・権限・作成資源を見た。
４．初回デプロイ、plan・apply・ログを目で見て記録した。

- AI ツールを使った箇所と、自分で確かめた範囲：
月額試算を、利用量を仮定して積み上げる。

１．1 か月の質問数を仮定（利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回）
２．1 回あたりの入力・出力のトークン数を、STEP 5 のログの usage で確かめた。
"usage": {"inputTokens": 65, "outputTokens": 418, "totalTokens": 483, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
３．使ったモデル（terraform output model_id）の入力・出力の単価を、Amazon Bedrock の料金ページ で調べた。
us.amazon.nova-lite-v1:0
Amazon Nova Lite	USD 0.06	USD 0.24

推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）で計算：
20000×（65/1000000×0.06＋418/1000000×0.24）＝2.03


- 気づき・疑問：
Bedrock LLM チャットボットに、「アドラーが言う「価値低減傾向」とは何か説明してください。」と聞いたが、誤った解答が得られた。



## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
