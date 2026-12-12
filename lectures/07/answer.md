# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：E1RLM6X8B4536C
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-12T03:30:32.517000+00:00 2026/12/12/[$LATEST]ae1251022e5c4d6ba658d2f3229451ff Using model: us.amazon.nova-lite-v1:0
2026-12-12T03:30:33.365000+00:00 2026/12/12/[$LATEST]ae1251022e5c4d6ba658d2f3229451ff Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできますか？質問や話したいことがありましたら、遠慮なくどうぞ。日本文化や言語についての質問にもお答えしますよ！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 42, "totalTokens": 44, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-12T03:30:33.377000+00:00 2026/12/12/[$LATEST]ae1251022e5c4d6ba658d2f3229451ff REPORT RequestId: 7a9c9913-8f65-426b-b060-0a3b0ba593df	Duration: 2766.00 ms	Billed Duration: 3151 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 384.95 ms
2026-12-12T03:30:42.414000+00:00 2026/12/12/[$LATEST]ae1251022e5c4d6ba658d2f3229451ff Using model: us.amazon.nova-lite-v1:0
2026-12-12T03:30:43.436000+00:00 2026/12/12/[$LATEST]ae1251022e5c4d6ba658d2f3229451ff Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私のモデルはオープンソースの自然言語処理技術に基づいており、幅広い情報と知識をもとに応答を生成します。具体的には、さまざまな書籍、ウェブサイト、学術論文、さらには日常的な会話や情報など、多様なテキストデータから学習しています。ただし、リアルタイムの情報や最新のデータにアクセスする能力は持っていないので、最新のニュースやイベントについては情報が古い可能性があります。また、特定の個人の意見や立場を反映するものではなく、中立的な立場で情報を提供するよう設計されています。何か他に質問があれば、お気軽にお尋ねください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 52, "outputTokens": 150, "totalTokens": 202, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-12T03:30:43.439000+00:00 2026/12/12/[$LATEST]ae1251022e5c4d6ba658d2f3229451ff REPORT RequestId: fe5384c3-279d-4839-a051-2f34e1ba6e76	Duration: 1025.10 ms	Billed Duration: 1026 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
2026-12-12T03:30:54.957000+00:00 2026/12/12/[$LATEST]ae1251022e5c4d6ba658d2f3229451ff Using model: us.amazon.nova-lite-v1:0
2026-12-12T03:30:56.614000+00:00 2026/12/12/[$LATEST]ae1251022e5c4d6ba658d2f3229451ff Bedrock response: {"output": {"message": {"content": [{"text": "申し訳ありませんが、具体的なモデル名を公開することはできません。これは、モデルの詳細な仕様や技術的な情報が商業機密や知的財産権に関連する場合があるためです。しかし、ご提供している情報とサービスは、最新かつ高品質の自然言語処理技術に基づいており、幅広いトピックについて正確で有用な回答を提供するよう設計されています。\n\nもし、モデルの仕組みや技術的な詳細について知りたい場合は、一般的な情報源や公開されている研究論文などから探索することをお勧めします。多くの場合、これらの情報源は技術的な背景やモデルの設計に関連する興味深い洞察を提供しています。\n\n他にお聞きになりたいことがありましたら、お気軽にお尋ねください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 210, "outputTokens": 173, "totalTokens": 383, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-12T03:30:56.617000+00:00 2026/12/12/[$LATEST]ae1251022e5c4d6ba658d2f3229451ff REPORT RequestId: 09129a58-821a-4c48-bf01-a8bfc0fb314a	Duration: 1660.43 ms	Billed Duration: 1661 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問：apply の前に plan で作られるもの（36 件、作成のみ）を確かめてから適用できた。ログインせずに API を呼ぶと API Gateway が 401 を返し、Lambda は呼ばれないことが分かった。1 回目だけ Init Duration（約 385 ms）が付き、コールドスタートで遅くなっていた。

## 宿題

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を行い、公開 URL でログインから回答までを確かめた。同じ会話で 3 回質問し、ログでモデル・トークン数・実行時間を確認して、月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-12 12:30〜12:31（JST）に、同じ会話で 3 回質問し、すべて回答が返った（stopReason はすべて end_turn）。使ったモデルは `us.amazon.nova-lite-v1:0`。トークン数は、1 回目が入力 2・出力 42、2 回目が入力 52・出力 150、3 回目が入力 210・出力 173。実行時間は、1 回目が 2766 ms（コールドスタートで Init Duration 385 ms を含む）、2 回目が 1025 ms、3 回目が 1660 ms。メモリは 128 MB のうち 90 MB を使った。
  - 公開範囲：画面の URL は誰でも開けるが、ログインできるのは `allowed_emails` に書いた自分のアドレスだけ。画面に Create Account がなく、サインアップはできない。ログインしていないと API は 401 になり、Lambda は呼ばれない。
  - 構成（`terraform state list` より）：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website` と、`aws_s3_object.frontend`・`aws_s3_object.index_html`・`aws_s3_object.config_js`
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`（トークンの確認）、`aws_api_gateway_stage.prod` など
    - アプリの処理：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`
    - 回答の生成（Bedrock の呼び出し権限）：`aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`
    - ログ：`aws_cloudwatch_log_group.chat_lambda`
  - 月額試算（推論のみ）：
    - 質問数：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回／月
    - 1 回あたりのトークン数：ログの 3 回の平均で、入力 88・出力 約 122
    - 単価（Nova Lite）：入力 $0.06・出力 $0.24（100 万トークンあたり）
    - 計算：20,000 ×（88 × 0.06 + 122 × 0.24）÷ 1,000,000 = 20,000 × 34.56 ÷ 1,000,000 = 約 $0.69／月
    - 会話を続けると履歴が入力に加わり、入力トークンが 2 → 52 → 210 と増えていた。長い会話が多いと、これより高くなる。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は別にかかる。
- AI ツールを使った箇所と、自分で確かめた範囲：手順の整理、情報をまとめて表示するコマンド、answer.md の文章の作成に AI を使った。コマンドの実行、ブラウザでのログインと質問、plan・curl・ログの結果の確認は自分で行った。
- 気づき・疑問：会話の履歴がすべて入力に含まれるため、同じ会話を続けるほど 1 回あたりの費用が増える。また、モデルに自分のモデル名を聞くと「オープンソースの技術に基づく」「モデル名は公開できない」と答え、実際の設定（Amazon Nova Lite）とは違う説明をした。モデルの自己申告は当てにならず、使ったモデルはログの `Using model:` で確かめる必要があると感じた。

### 実装 の記録

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：