# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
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
```

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：E28BHEUGJL9WL3
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
026-12-10T13:47:16.917000+00:00 2026/12/10/[$LATEST]e2c229c248ad479fb9c693d528309aa3 Bedrock response: {"output": {"message": {"content": [{"text": "眠いのは体が休息を必要としているサインです。寝る準備を始めるのもいいでしょう。就寝前にリラックスできる活動、例えば読書や軽いストレッチをしてみるのもいいかもしれません。ゆっくり休んで、明日も元気に過ごせるようにしましょうね。良い夢を！🌙😴"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 37, "outputTokens": 78, "totalTokens": 115, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-10T13:47:16.938000+00:00 2026/12/10/[$LATEST]e2c229c248ad479fb9c693d528309aa3 REPORT RequestId: 0c300f5f-ec1a-4ca8-889c-d0a6167e5755  Duration: 5809.05 ms    Billed Duration: 6175 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 365.89 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
　　初回デプロイを完成させた後、チャットでいくつかやり取りをした。
　　その後、ログで、時刻、モデル、トークン数、実行時間を確認した。
　　また、「演習で作るアプリ」の表に書かれている「定義しているファイル」の記載を参考にしながら、役割ごとにリソース・データを確認した。
　　最後に、想定される月額費用を計算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
　　動作：2026-12-10T13:47, モデル：us.amazon.nova-lite-v1:0, トークン数：3268(入力トークン数2756、出力トークン数512), 実行時間：2.73秒
　　公開範囲：APIやサインアップは、本人のみ
　　構成：
画面の配信
　aws_s3_bucket.website
　aws_s3_bucket_cors_configuration.website
　aws_s3_bucket_public_access_block.website
　aws_s3_bucket_policy.website
　aws_cloudfront_distribution.website
　aws_cloudfront_origin_access_control.website
　data.aws_cloudfront_cache_policy.caching_optimized
　data.aws_cloudfront_response_headers_policy.security_headers
　data.aws_iam_policy_document.website_bucket
画面ファイルの保存
　aws_s3_object.frontend
　aws_s3_object.index_html
　aws_s3_object.config_js
利用者の認証
　aws_cognito_user.allowed
　aws_cognito_user_pool.chatbot
　aws_cognito_user_pool_client.chatbot
APIの入り口
　aws_api_gateway_resource.chat
　aws_api_gateway_rest_api.chatbot
　aws_api_gateway_authorizer.cognito
　aws_api_gateway_method.chat_post
　aws_api_gateway_integration.chat_post
　aws_lambda_permission.api_gateway
　aws_api_gateway_method.options["chat"]
　aws_api_gateway_method.options["root"]
　aws_api_gateway_integration.options["chat"]
　aws_api_gateway_integration.options["root"]
　aws_api_gateway_method_response.options["chat"]
　aws_api_gateway_method_response.options["root"]
　aws_api_gateway_integration_response.options["chat"]
　aws_api_gateway_integration_response.options["root"]
　aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
　aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
　aws_api_gateway_deployment.chatbot
　aws_api_gateway_stage.prod
アプリの処理
　data.aws_iam_policy_document.lambda_assume_role
　aws_iam_role.chat_lambda
　aws_lambda_function.chat
回答の生成
　aws_iam_role_policy.chat_lambda_bedrock
ログ
# ログを書き込む権限
　aws_iam_role_policy_attachment.chat_lambda_basic　
# 保存期間を設定
　aws_cloudwatch_log_group.chat_lambda
　data.archive_file.chat_lambda

　　月額試算：
利用者 100 人 × 1 日 10 回 × 30 日 = 30,000 回
usage: 3268(入力トークン数2756、出力トークン数512)
単価: いずれも100万トークンあたり、入力$0.06, 出力$0.24
月額: 30,000×(2,756×0.06+512×0.24)/1,000,000
     =8.6472  約$8.65(約1,384円) 
- AI ツールを使った箇所と、自分で確かめた範囲：
　Amazon bedrock の単価を調べるに際して、単価のテーブルが少々複雑だったので、Geminiに聞いた。その後、Amazonウェブサイトにて確認。最も、自分が使っているモデルが本当にGeo Fross-region inference なのかはよく分からないまま。
- 気づき・疑問：リソースのファイルがたくさんあり、これを一から作るのはかなり大変そうだ。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-*****-us-east-1 を削除しました。
