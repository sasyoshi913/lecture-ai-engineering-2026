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
- STEP 4 の `cloudfront_distribution_id`：EIGR0YK1MVLN5
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T08:20:21.444000+00:00 2026/12/06/[$LATEST]62bb715a1edd4b51967773d0985e2e10 Using model: us.amazon.nova-lite-v1:0 2026-12-06T08:20:22.222000+00:00 2026/12/06/[$LATEST]62bb715a1edd4b51967773d0985e2e10 Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a specific topic, feel free to ask. Whether it's about science, technology, history, or something else, I'm here to help."}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 50, "totalTokens": 51, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T08:20:22.224000+00:00 2026/12/06/[$LATEST]62bb715a1edd4b51967773d0985e2e10 REPORT RequestId: f07090ed-52c7-4401-85d4-b244752916aa Duration: 2491.49 ms    Billed Duration: 2825 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 333.16 ms
```

- 気づき・疑問：
terraform plan -out=day7.tfplan で実行計画を事前保存し、terraform show と sed でアカウント ID とメールアドレスをマスクしながら作成されるリソースや IAM 権限の最小性を目視確認できる安全性を実感した。

フロントエンドの CloudFront URL 自体は公開されていても、API Gateway 側で Cognito Authorizer がトークンを検証しているため、未ログインのリクエストは Lambda を起動する前に HTTP/2 401 で遮断される設計になっていることが確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->
- どこまで進んだか：基礎 / 実装

- やったこと：
・AWS IAM Identity Center（SSO）でログインして実行先アカウントを確認し、Terraform state 管理用 S3 バケットを作成した。
・フロントエンド（React / Vite）をビルドし、terraform.tfvars にアカウント ID と許可メールアドレスを設定したうえで terraform plan / apply を実行し、全 36 リソースをデプロイした。
・CloudFront の公開 URL に招待メールの仮パスワードでログインしてパスワード変更後、チャット画面から質問を送信して回答を取得し、未ログイン API の 401 応答確認・CloudWatch Logs 取得・月額コスト試算を行った。
・`simplechat/lambda/index.py` の `maxTokens` を `512` から `80` へ 1 か所だけ変更し、`terraform plan` で `aws_lambda_function.chat` のインプレース更新のみであることを確認後に再デプロイした。同一の質問で応答とログ（`stopReason` と出力トークン数）を比較した後、`git restore` と再デプロイで元の設定へ戻した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
・動作：実行日時：2026-12-06T08:20:21Z（UTC）
・使用モデル：us.amazon.nova-lite-v1:0（共有ロールへの切替ログはなく、自アカウントの Bedrock で直接応答）
　　トークン数（"hello" 送信時）：入力 1 トークン / 出力 50 トークン（合計 51 トークン）
　　Lambda 実行時間：Duration: 2491.49 ms（コールドスタート Init Duration: 333.16 ms を含む、Billed Duration: 2825 ms、メモリ使用量 90 MB / 128 MB）
・公開範囲：画面の URL（CloudFront）：インターネット上に公開されており誰でも画面表示自体は可能だが、　　allow_admin_create_user_only = true により画面に新規登録（Create Account）タブはなく、事前に 　　allowed_emails で Cognito ユーザープールに登録された利用者以外はログインできない。
　　API（API Gateway /prod/chat）：COGNITO_USER_POOLS オーソライザによる認証が必須であり、未ログイン（有効な JWT トークンなし）で直接呼び出すと401 Unauthorized が返され、Lambda 関数も実行されない。
・構成（リソースとの対応）：画面の配信（CDN）：Amazon CloudFront（aws_cloudfront_distribution.website、aws_cloudfront_origin_access_control.website）
　　画面ファイルの保存：Amazon S3（aws_s3_bucket.website、aws_s3_bucket_policy.website、aws_s3_object.frontend、aws_s3_object.index_html、aws_s3_object.config_js）
　　利用者の認証：Amazon Cognito（aws_cognito_user_pool.chatbot、aws_cognito_user_pool_client.chatbot、aws_cognito_user.allowed[0]）
　　API の入口：Amazon API Gateway（aws_api_gateway_rest_api.chatbot、aws_api_gateway_authorizer.cognito、aws_api_gateway_resource.chat、aws_api_gateway_method.chat_post、aws_api_gateway_integration.chat_post、aws_api_gateway_deployment.chatbot、aws_api_gateway_stage.prod）
　　アプリの処理・回答の生成：AWS Lambda / Amazon Bedrock（aws_lambda_function.chat、aws_iam_role.chat_lambda、aws_iam_role_policy.chat_lambda_bedrock、aws_lambda_permission.api_gateway）
　　ログ：Amazon CloudWatch Logs（aws_cloudwatch_log_group.chat_lambda）
・月額試算：
　　前提：利用者 100 人 × 1 日 10 回 × 月 20 日 ＝ 月間 20,000 回 の質問を仮定。
　　単価（Amazon Nova Lite us.amazon.nova-lite-v1:0 / US East オンデマンド）：入力 $0.00006 / 1,000 トークン（$0.06 / 100万トークン）、出力 $0.00024 / 1,000 トークン（$0.24 / 100万トークン）。
　　推論コスト（実測値 入力 1 / 出力 50 トークンの場合）：
　　　　1 回あたり：$1 \times \frac{0.06}{1,000,000} + 50 \times \frac{0.24}{1,000,000} = \$0.00001206$
　　　　推論の月額：$20,000 \text{ 回} \times \$0.00001206 = \mathbf{\$0.2412 \text{ / 月}}$（約 36 円、1 ドル 150 円換算）
　　　　（参考：会話履歴を含み 1 回あたり平均 入力 500 トークン・出力 300 トークンと仮定した場合は $20,000 \times (500 \times 0.06 + 300 \times 0.24) / 1,000,000 = \$2.04 \text{ / 月}$）
・その他インフラ費用・無料利用枠：Lambda（月 100 万リクエスト・40 万 GB-秒まで無料枠）、API Gateway（最初の 12 か月は月 100 万コールまで無料枠）、CloudFront（月 1 TB 転送・1,000 万リクエストまで常時無料枠）、S3（数 MB の静的配信のため月額数セント未満）、Cognito（月間アクティブユーザー 50,000 人まで無料枠）、CloudWatch Logs（月 5 GB 取り込みまで無料枠）であり、無料利用枠を引く前でも数ドル以内、無料枠適用後は実質ほぼ推論コストのみで運用可能。

- AI ツールを使った箇所と、自分で確かめた範囲：
・AI ツールを使った箇所：AWS SSO ログイン時のトラブルシューティング、コマンド手順の確認、月額試算の検算と answer.md の整理。
・自分で確かめた範囲：AWS アカウント ID と権限の確認、フロントエンドビルド、terraform.tfvars の編集と plan / apply の実行、ブラウザでのパスワード変更とチャット応答確認、curl による 401 応答確認、CloudWatch Logs の実測値確認。

- 気づき・疑問：
テキスト生成の推論コスト自体は 1 回あたり数マイクロドル〜数十マイクロドルと非常に安価である一方、会話履歴を毎回プロンプトに含めるステートレスなチャット構成では、ターン数が増えるにつれて入力トークン数が線形に増加する点に注意が必要だと分かった。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  - 変更箇所：`simplechat/lambda/index.py` の `inferenceConfig` 内の `"maxTokens"` を `512` から `80` に変更（1 か所のみ）。
  - 理由：インフラ構成（S3・CloudFront・Cognito・API Gateway・IAM）を変更せず、Lambda のアプリケーションコード 1 か所だけを修正した際に、`terraform plan` で破壊的変更（destroy / replace）が起きず `aws_lambda_function.chat` のインプレース更新（`update in-place`）のみで安全に反映できること、および出力トークン上限が実際のモデル応答と `stopReason` にどう影響するかを検証するため。
- plan の差分（最後の行と、変わるリソース）：
  - 最後の行：`Plan: 0 to add, 1 to change, 0 to destroy.`
  - 変わるリソース（`aws_lambda_function.chat` の `source_code_hash` のみ更新）：

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-02T21:39:52.228+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "tRuGbYzZ00ImKQi5ZvnxORPSC//IFqLcTOTSGUJeeTU="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

変更の前後の結果（同じ質問での違い）：
　　共通の質問：「クラウドにおけるIaC（Infrastructure as Code）のメリットを3つ教えてください。」
　　　変更前（maxTokens: 512）：
　　　　　出力内容：1. 自動化されたデプロイメント、2. 一貫性のある環境管理、3. バージョン管理とリバーサビリティの 3 点とまとめまで文章が完結して出力された。
　　　　　ログ実測値：stopReason: "end_turn" / outputTokens: 330（Duration: 2753.25 ms）

　　　変更後（maxTokens: 80）：
　　　　　出力内容：「1. 自動化されたデプロイメント：IaCにより、インフラストラクチャの設定や構成をコードとして管理できるため」の途中で文章が打ち切られた。
　　　　　ログ実測値：stopReason: "max_tokens" / outputTokens: 80（Duration: 2653.45 ms）
　　　　　違いの考察：maxTokens を 80 に制限したことで出力トークン数が 330 → 80（約 4 分の 1）に抑えられ、終了理由も自然終了（end_turn）から上限到達（max_tokens）へ変化した。コスト上限の制御には有効だが、長文回答が途中で途切れるトレードオフがあることを確認できた。

戻し方と、戻した結果：
　　戻し方：git restore simplechat/lambda/index.py でコードを元の maxTokens: 512 に復元し、simplechat/terraform で terraform plan -out=day7.tfplan と terraform apply day7.tfplan を実行した。

　　戻した結果：
　　　復元時の plan 最後の行：Plan: 0 to add, 1 to change, 0 to destroy.（source_code_hash が元の "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" に戻るインプレース更新）
　　　復元時の apply 最後の行：Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
　　　復元確認後の再 plan：No changes. Your infrastructure matches the configuration.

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

- 片付けの状況：後で行う（予定の時期：宿題完了後）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
