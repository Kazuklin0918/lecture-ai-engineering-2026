# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E2LVEPU60INYLR
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T19:46:19.425000+00:00 2026/12/06/[$LATEST]75b40cc89ced4a6c92a670302e2e939b Using model: us.amazon.nova-lite-v1:0
2026-12-06T19:46:20.852000+00:00 2026/12/06/[$LATEST]75b40cc89ced4a6c92a670302e2e939b Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！私はオープンアシスタントという名前のAIアシスタントです。人間ではありませんが、できる限りお手伝いします。友達のような存在になれるよう努めますので、何か質問や話したいことがあれば、お気軽に教えてくださいね！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 15, "outputTokens": 62, "totalTokens": 77, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T19:46:20.866000+00:00 2026/12/06/[$LATEST]75b40cc89ced4a6c92a670302e2e939b REPORT RequestId: 2281e795-cff9-4555-b378-85bf3be2002e       Duration: 3354.25 ms    Billed Duration: 3754 ms  Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 399.64 ms
```

- 気づき・疑問：
  - 自己紹介を頼んだら、モデルが「オープンアシスタントという名前のAIアシスタント」と名乗った。アプリ側でモデルに名前や役割を渡していないので、モデルがそれらしい名前を作って答えている。人に使ってもらうなら、名前や役割を最初に指示として渡す必要があると思った。
  - 自分のアカウントの Bedrock がそのまま使えた。ログに共有の Bedrock への切り替えの行（`Switching`）は出なかった。
  - ログイン前の API の呼び出しは、Lambda まで届かずに API Gateway で 401 になった。応答のヘッダーに `x-cache: Error from cloudfront` とあり、API の入口も CloudFront を通っていることが分かった。
  - 1 回の質問は入力 15・出力 62 トークンで、実行時間は約 3.4 秒だった。そのうち `Init Duration` の約 0.4 秒は、Lambda が初めて動くときの準備の時間（コールドスタート）だった。
  - Lambda に許した Bedrock の操作は `InvokeModel` と `InvokeModelWithResponseStream` の 2 つに絞ってあるが、`Resource` は `"*"` で、呼べるモデルまでは絞っていない。使うモデルの ARN だけに絞れば、もっと安全になると思った。
  - 疑問：plan の `SHARED_BEDROCK_ROLE_ARN` のアカウント ID も `<ACCOUNT_ID>` に置き換わった。`sed` は 12 桁の数字を全部伏せるので、自分のアカウントか運営のアカウントかは、この表示からは区別できない。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を行い（新しい Codespace を作り直して進めた）、公開した画面でログインから回答までを確かめた。そのうえで、基礎の 4 つ（動作・公開範囲・構成・月額試算）を記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：
    - 時刻：2026-12-06T19:46:19Z（日本時間 12/7 4:46）に、画面から 1 回質問した。
    - 使ったモデル：`us.amazon.nova-lite-v1:0`（ログの `Using model:`）。共有の Bedrock への切り替えの行は出ておらず、自分のアカウントの Bedrock で答えている。
    - トークン数：入力 15、出力 62、合計 77（`Bedrock response:` の `usage`）。
    - 実行時間：3354.25 ms（課金対象は 3754 ms）。そのうち初回起動の準備（`Init Duration`）が 399.64 ms。メモリは 128 MB のうち 90 MB を使った。
  - 公開範囲：
    - 画面の URL（CloudFront）：URL を知っていれば誰でも開ける。ただし見られるのはログイン画面だけで、チャットはできない。画面のファイルを置いた S3 バケットは一般公開を止めてあり（`aws_s3_bucket_public_access_block` が全部 `true`）、CloudFront からしか読めない。
    - API（API Gateway の `/chat` への POST）：Cognito のログインのトークンが必要（`COGNITO_USER_POOLS`）。ログインせずに `curl` で呼ぶと 401（Unauthorized）が返り、Lambda は呼ばれない。
    - サインアップ：画面からはできない（`allow_admin_create_user_only = true`）。使えるのは `terraform.tfvars` の `allowed_emails` に書いたアドレスだけで、そのアドレスに仮のパスワードが届く。
    - ログインしないとできないこと：質問を送って回答を受け取ること。
  - 構成（`terraform state list` から、役割ごとに分けた）：
    - 画面の配信（CDN）：`aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`
    - 画面ファイルの保存：`aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend`（2 つ）
    - 利用者の認証：`aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`
    - API の入口：`aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、ほかに CORS 用の `options` と `gateway_response.cors`
    - アプリの処理：`aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`
    - 回答の生成（Bedrock を呼ぶ権限）：`aws_iam_role_policy.chat_lambda_bedrock`
    - ログ：`aws_cloudwatch_log_group.chat_lambda`（保存は 7 日）
    - `data.` で始まるものは、作ったものではなく、既にある情報を読み取ったもの（アカウント ID、リージョン、ポリシーの文書など）。
  - 月額試算（推論の分だけ）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回（problem.md の例と同じ）。1 回あたり入力 15・出力 62 トークン（STEP 5 の 1 回目の `usage`）。
    - 単価（Nova Lite・us-east-1・オンデマンド）：入力 $0.00006 / 1,000 トークン、出力 $0.00024 / 1,000 トークン（AWS の Price List API の `AmazonBedrock/current/us-east-1` の `USE1-NovaLite-input-tokens` と `USE1-NovaLite-output-tokens`、2026-12-04 発行の版）。
    - 計算：20,000 ×（15 × 0.00006 + 62 × 0.00024）÷ 1,000 = 20,000 × 0.00001578 = 約 $0.32 / 月。
    - 注意：会話を続けると、前のやり取りも入力に入るので、入力トークンは回を追うごとに増える。仮に 1 回あたり入力 500・出力 200 トークンになると、20,000 ×（500 × 0.00006 + 200 × 0.00024）÷ 1,000 = 約 $1.56 / 月。
    - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金と、無料利用枠は、この計算に入れていない。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - AI（Claude）を使った箇所：手順と用語（バケット、ビルド、plan、CloudFront）の説明、plan の中で見るべき所の案内、Nova Lite の単価の取得（AWS の Price List API）、answer.md の文の下書き。
  - 自分で確かめた範囲：コマンドはすべて自分で打った。plan の最後の行が 36 to add・0 to change・0 to destroy であること、apply の結果、画面でのログインと回答、ログイン前の 401、ログのモデル名とトークン数、`terraform state list` の一覧は、自分の画面で確かめた。
- 気づき・疑問：
  - 同じアプリでも、画面の URL は誰でも開けるのに、チャットの API はログインしないと使えない。「見える」と「使える」で守り方が分かれていた。
  - 1 回の推論は 1 円にも満たない。使う人と回数が増えたときや、会話が長くなったときに、どこまで増えるかを先に計算しておく必要があると思った。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
