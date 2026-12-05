# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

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
    + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
- STEP 4 の `cloudfront_distribution_id`：`E22G92FZBAJV92`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401 `
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-05T13:36:04.702000+00:00 2026/12/05/[$LATEST]685812c36aa04beab1d59577628b7a27 Using model: us.amazon.nova-lite-v1:0
2026-12-05T13:36:05.314000+00:00 2026/12/05/[$LATEST]685812c36aa04beab1d59577628b7a27 Bedrock response: {"stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 80, "totalTokens": 81, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T13:36:05.323000+00:00 2026/12/05/[$LATEST]685812c36aa04beab1d59577628b7a27 REPORT RequestId: 4503a0aa-747e-4a2a-80a6-0b409a7970c1	Duration: 631.72 ms	Billed Duration: 632 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：講座用AWSアカウントにチャットアプリを初回デプロイし、ログイン、質問への回答、未認証APIの応答を確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-05 22:36:04 JSTにAmazon Nova Lite（`us.amazon.nova-lite-v1:0`）が応答。入力1トークン、出力80トークン、Lambda実行時間631.72 ms。
  - 公開範囲：CloudFront経由でログイン画面を表示できる。Cognitoに登録したメールアドレスだけがログインでき、ユーザー自身のサインアップは無効。チャットAPIはCognitoの認証が必要で、未認証のリクエストには401を返した。
  - 構成：CloudFrontとS3で画面を配信・保存し、Cognitoで利用者を認証する。API Gatewayが認証を検証し、LambdaがBedrockを呼んで回答を生成する。実行ログはCloudWatch Logs、Terraformの状態は別の非公開S3バケットに保存する。
  - 月額試算：教材の例に合わせ、月20,000回（100人×1日10回×20日）、1回につき入力1・出力80トークンと仮定。米国Geo Cross-RegionのStandard単価は100万トークンあたり入力0.06 USD、出力0.24 USD。推論費用は `20,000 × (1 × 0.06 + 80 × 0.24) ÷ 1,000,000` で月0.3852 USD。短い質問1件の実測を使った試算で、無料枠適用前のBedrock推論分。会話履歴を含む長い入力や、他のAWSサービスの費用は別途見積もる。[AWS公式料金](https://aws.amazon.com/bedrock/pricing/)
- AI ツールを使った箇所と、自分で確かめた範囲：AWS SSO認証、BedrockのCLI実行、アプリへのログインと質問送信は自分で実施した。環境準備、Terraform計画の確認・適用、未認証APIの確認、CloudWatchのログ確認と結果の記録にはAIを使った。実装課題では、AIが利用量表示の実装・ローカル検証・再デプロイを行い、自分で公開版に同じ質問を送り、表示されたモデルID、トークン数、費用を確認した。
- 気づき・疑問：

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：回答ごとにモデルID、入力・出力・合計トークン数、Bedrock推論費用の概算を表示するようにした。ログを開かずに、どのモデルでどれくらいのトークンを使ったかを把握できるようにするため。LambdaからモデルIDとBedrockの実測値、公開単価を使った概算を返し、Reactの回答欄に表示する。
- plan の差分（最後の行と、変わるリソース）：`Plan: 2 to add, 2 to change, 2 to destroy.` Lambdaの関数コードとS3上の `index.html` を更新し、JS・CSSをそれぞれ新しいファイルに入れ替えた。適用結果は `Apply complete! Resources: 2 added, 2 changed, 2 destroyed.`。
- 変更の前後の結果（同じ質問での違い）：変更前は `Hello` への回答文が表示され、トークン数はCloudWatchで確認した。変更後も公開版で同じ質問への応答を 2026-12-06 01:05:19 JST に確認した。モデルは `us.amazon.nova-lite-v1:0`、入力1・出力52・合計53トークン、推論費用の概算は 0.00001254 USD、Lambda実行時間は 576.99 ms。公開版の回答欄で、モデルID、入力1・出力52・合計53トークン、推論費用の概算0.00001254 USDが表示され、CloudWatchで確認した値と一致した。
- 戻し方と、戻した結果：LambdaとReactの変更を戻し、画面を再ビルドしてから、`terraform plan` で差分を確認して適用する。切り戻しは未実施。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
