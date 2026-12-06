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

- STEP 4 の apply の最後の行：Apply complete! Resources: 0 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：E33MLAXCETDJSB
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：{"message":"Unauthorized"}
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T12:24:45 Using model: us.amazon.nova-lite-v1:0
2026-12-05T12:24:46 END RequestId: 2a3b85e4-893f-4a6b-a4bb-2d4feba4d0b1
2026-12-05T12:24:46 REPORT RequestId: 2a3b85e4-893f-4a6b-a4bb-2d4feba4d0b1      Duration: 2517.18 ms    Billed Duration: 2854 ms        Memory Size: 128 MB  Max Memory Used: 90 MB   Init Duration: 336.37 ms
```

- 気づき・疑問：
  Terraformのplanは、AWSにリソースを作成する前に、作成・変更・削除の内容を確認するための設計図だと分かった。
  CloudFront、Cognito、API Gateway、Lambda、Bedrockなど複数のAWSサービスが連携して、チャットボットが動いていることに気づいた。
  また、LambdaのログをCloudWatch Logsで確認することで、Bedrockが呼び出されたことや処理時間を確認できた。
  Codespaceを停止するとAWSのログイン状態が切れることがあり、再開後にログインし直す必要がある点が疑問・注意点として残った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 
- やったこと： 基礎として、Terraformを使ってアプリをデプロイし、
  公開されたアプリから質問を送って回答を確認した。
  また、CloudWatch LogsでLambdaの実行ログとBedrockの応答を確認した。

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：
    Lambdaのログから、Amazon Nova Lite（us.amazon.nova-lite-v1:0）が使われたことを確認した。
    入力トークン数は2、出力トークン数は38、合計トークン数は40だった。
    Lambdaの実行時間は2517.18 msだった。

  - 公開範囲：
    CloudFrontの画面はURLを知っている人が開けるが、チャットを利用するにはログインが必要である。
    ログイン前にAPIへアクセスすると、{"message":"Unauthorized"}が返った。
    サインアップできるのは、terraform.tfvarsのallowed_emailsに登録したメールアドレスだけである。
    ログイン後は、チャットで質問を送り、Bedrockから回答を受け取れる。

　- 構成：
    CloudFront（aws_cloudfront_distribution.website）が画面を配信する。
    S3（aws_s3_bucket.website）がHTML・JavaScript・CSSなどの画面ファイルを保存する。
    Cognito（aws_cognito_user_pool.chatbot）が利用者のログインを管理する。
    API Gateway（aws_api_gateway_rest_api.chatbot）がAPIの入口となり、
    Cognitoの認証情報を検証する。
    Lambda（aws_lambda_function.chat）が質問を処理し、
    Amazon Bedrockを呼び出して回答を生成する。
    CloudWatch Logs（aws_cloudwatch_log_group.chat_lambda）がLambdaの実行ログを保存する。
    
- AI ツールを使った箇所と、自分で確かめた範囲：
  AIツールを使って、Codespaceの再開、AWS SSOログイン、Terraformコマンドの意味、
  answer.mdの編集方法、エラーの原因を確認した。
  AIから案内されたコマンドを実際にCodespaceで実行し、AWSへのログイン、
  terraform plan、terraform apply、CloudFrontのID、ログイン前APIのUnauthorized、
  Lambdaのログを自分で確かめた。
  また、terraform state listを実行して、CloudFront、S3、Cognito、API Gateway、
  Lambda、IAM、CloudWatch Logsなどのリソースを確認した。
  月額試算の入力・出力トークン数はLambdaログで確認した。

- 気づき・疑問：
  Terraformのplanは、AWSにリソースを作成する前に、作成・変更・削除の内容を確認するための設計図だと分かった。
  CloudFront、Cognito、API Gateway、Lambda、Bedrockなど複数のAWSサービスが連携して、チャットボットが動いていることに気づいた。
  LambdaのログをCloudWatch Logsで確認することで、使用したモデル、トークン数、実行時間、Bedrockが呼び出されたことを確認できた。
  Codespaceを再開するとAWSのログイン状態や環境変数が消えることがあるため、再開後にAWSへログインし直す必要がある点が注意点だと分かった。
  TerraformのstateをS3に保存する理由と、Lambda・API Gateway・CloudFrontなど各サービスの料金がどのように積み上がるかを、さらに理解したい。

### 実装の記録

- 変更したところと理由：

  `simplechat/terraform/terraform.tfvars` の `model_id` を変更した。

  変更前：
  `us.amazon.nova-lite-v1:0`

  変更後：
  `us.amazon.nova-micro-v1:0`

  LiteとMicroの回答内容、出力トークン数、実行時間を比較するために変更した。

- plan の差分（最後の行と、変わるリソース）：

  最後の行：

  `Plan: 0 to add, 1 to change, 0 to destroy.`

  変わるリソース：

  `aws_lambda_function.chat`

  Lambdaの環境変数 `MODEL_ID` が次のように変更された。

  `us.amazon.nova-lite-v1:0`
  →
  `us.amazon.nova-micro-v1:0`

  Lambdaは削除・再作成ではなく、`update in-place` で更新された。
  S3やCloudFrontの削除・置換はなかった。

- 変更の前後の結果（同じ質問での違い）：

  質問：

  「今日の夜ご飯を3案提案してください。
  各案は『料理名・主な材料・調理方法』を含め、
  全体を400字以内で回答してください。」

### Nova Liteの結果

- モデル: `us.amazon.nova-lite-v1:0`
- 出力トークン: 325
- stopReason: `end_turn`
- 実行時間: 約4.17秒
- 結果: 3案が最後まで出力された

### Nova Microの結果

- モデル: `us.amazon.nova-micro-v1:0`
- 出力トークン: 298
- stopReason: `end_turn`
- 実行時間: 約3.12秒
- 結果: 3案が最後まで出力された

### 比較

今回の実行では、Microの方がLiteよりも出力トークン数が少なく、
実行時間も短かった。

- Lite: 325トークン、約4.17秒
- Micro: 298トークン、約3.12秒

どちらも `stopReason` は `end_turn` であり、
回答は途中で切れなかった。

ただし、入力トークン数はLiteが571、Microが1317で異なった。
会話履歴の長さが異なっていたため、モデル以外の条件は完全には同じではない。

- 戻し方と、戻した結果：
  `terraform.tfvars` の `model_id` を
  `us.amazon.nova-micro-v1:0` から
  `us.amazon.nova-lite-v1:0` に戻した。

  次のコマンドで戻し用のplanを作成した。
  terraform plan -out=day7-restore.tfplan

  planで次の差分を確認した。
  Plan: 0 to add, 1 to change, 0 to destroy.

  aws_lambda_function.chat の環境変数 MODEL_ID がMicroからLiteへ変更されることを確認した。
　その後、次のコマンドで適用した。
　terraform apply day7-restore.tfplan

　Apply complete!と表示され、Liteへ戻った。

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

- 片付けの状況： 後で行う（予定の時期：12月30日）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
