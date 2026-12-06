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
- STEP 4 の `cloudfront_distribution_id`：E1DTC20R16OT14
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T16:01:43.857000+00:00 2026/12/06/[$LATEST]9d9871aa98494722a4f58536b8b8c3dc Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:01:44.861000+00:00 2026/12/06/[$LATEST]9d9871aa98494722a4f58536b8b8c3dc Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなことをお手伝いできるでしょうか？質問や話したいことがありましたら、どうぞお気軽にお話ください。元気に過ごせていますか？"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 39, "totalTokens": 41, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:01:44.877000+00:00 2026/12/06/[$LATEST]9d9871aa98494722a4f58536b8b8c3dc REPORT RequestId: 0feabc83-2b77-425a-858d-7ecc44e5f164    Duration: 2758.57 ms    Billed Duration: 3108 ms        Memory Size: 128 MB   Max Memory Used: 90 MB  Init Duration: 349.08 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習（STEP 1〜6）を最後まで行い、宿題の基礎（動作・公開範囲・構成・月額試算）を記録した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

#### 動作

- 2026-12-06 16:01（UTC）に「こんにちは」と送信し、回答が返ることを画面で確認した。
- ログから：使用モデルは `us.amazon.nova-lite-v1:0`。トークン数は inputTokens 2 / outputTokens 39（合計 41）。`stopReason` は `end_turn`。
- `REPORT` 行から：実行時間 2758.57 ms（課金 3108 ms）、メモリ 128 MB 中 最大 90 MB 使用、コールドスタート（Init Duration）349.08 ms。

#### 公開範囲

- ページの URL（CloudFront）：開くことは誰でもできるが、ログインしないとチャットは使えない。URL は共有しない。
- ログイン：`terraform.tfvars` の `allowed_emails` に書いたメールアドレスだけ。Terraform が Cognito ユーザーを作り、仮パスワードがメールで届く（7日で期限切れ）。初回ログインで新しいパスワードの設定が必要。
- サインアップ：無効（画面に Create Account がない）。`allowed_emails` 以外のアドレスは登録もログインもできない。ログイン失敗時のメッセージは登録の有無に関係なく同じ。
- API：API Gateway が Cognito のトークンを確認する。トークンなしで呼ぶと 401（STEP 5 で `HTTP/2 401` を確認）。この場合 Lambda は呼ばれず、ログにも出ない。
- ログインしないとできないこと：チャットの送信（Lambda・Bedrock の呼び出し）。

#### 構成（`terraform state list` で確認）

| 役割 | サービス | 主なリソース |
|---|---|---|
| フロントエンドの配信（CDN） | CloudFront | `aws_cloudfront_distribution.website`, `aws_cloudfront_origin_access_control.website` |
| フロントエンドのファイル置き場 | S3 | `aws_s3_bucket.website`, `aws_s3_bucket_policy.website`, `aws_s3_bucket_public_access_block.website`, `aws_s3_object.index_html` ほか |
| ユーザー認証 | Cognito | `aws_cognito_user_pool.chatbot`, `aws_cognito_user_pool_client.chatbot`, `aws_cognito_user.allowed[0]` |
| API の入口 | API Gateway（REST） | `aws_api_gateway_rest_api.chatbot`, `aws_api_gateway_authorizer.cognito`, `aws_api_gateway_method.chat_post`, `aws_api_gateway_stage.prod` ほか |
| アプリの処理 | Lambda（Python） | `aws_lambda_function.chat`, `aws_lambda_permission.api_gateway`, `aws_iam_role.chat_lambda` |
| 回答の生成 | Bedrock（Nova Lite） | `aws_iam_role_policy.chat_lambda_bedrock`（呼び出し権限）、モデル ID は Lambda の環境変数 `MODEL_ID` |
| ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |

#### 月額試算（無料枠を引く前、us-east-1）

- 前提：100人 × 1日10回 × 20日 = 月 20,000 回。
- Bedrock の単価（Nova Lite オンデマンド）：入力 $0.06 / 100万トークン、出力 $0.24 / 100万トークン。
- 計算式：月額 = 回数 ×（入力トークン × 入力単価 + 出力トークン × 出力単価）
- ① ログの実測値（入力 2、出力 39）：20,000 ×（2 × $0.00000006 + 39 × $0.00000024）= 20,000 × $0.00000948 ≒ **$0.19 / 月**
- ② 会話履歴で入力が増える場合（仮に入力 1,000、出力 300）：20,000 ×（1,000 × $0.00000006 + 300 × $0.00000024）= 20,000 × $0.000132 = **$2.64 / 月**
- Bedrock 以外（②の利用量で概算）：
  - Lambda：リクエスト 20,000 × $0.20/100万 ≒ $0.004、実行時間 0.125 GB × 3.108 秒 × 20,000 回 ≒ 7,770 GB秒 × $0.0000166667 ≒ $0.13
  - API Gateway（REST）：20,000 × $3.50/100万 = $0.07
  - CloudFront：ページ表示 2,000 回 × 約 0.5 MB ≒ 1 GB × $0.085 ≒ $0.09（リクエスト料金は 1 セント未満）
  - S3：保存・読み出しとも少量で約 $0.01
  - CloudWatch Logs：1 回約 1.5 KB × 20,000 ≒ 0.03 GB × $0.50 ≒ $0.02
  - （参考）Cognito：100 MAU × $0.015（Essentials）= $1.50。無料枠（月 10,000 MAU）の対象。
- 合計（②、無料枠適用前）：Bedrock $2.64 + その他 約 $0.32 ≒ **約 $3 / 月**（Cognito を含めると約 $4.5 / 月）。この規模では Bedrock の推論費用が大部分を占める。無料枠の条件は別途確認する。

- AI ツールを使った箇所と、自分で確かめた範囲：Claude（AI）に、基礎の記録の下書き、月額試算の計算、料金単価の調査、answer.md への書き込みと PR 作成の操作を手伝ってもらった。アプリへのログインとチャットの回答、curl の 401、ログの内容は自分で実行して確かめた。料金単価は AI が調べた値で、AWS の料金ページでの確認はまだ十分ではない。
- 気づき・疑問：ログインしていない API 呼び出しは API Gateway で止まり、Lambda のログにも出ないことがわかった。1 回あたりの推論費用はとても小さいが、会話履歴が長くなると入力トークンが増える点に注意が必要だと思った。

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

- 片付けの状況：済（AWS CLI で CloudFront・Lambda・API Gateway・Cognito・S3・CloudWatch Logs に simplechat のリソースが残っていないことを確認）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
