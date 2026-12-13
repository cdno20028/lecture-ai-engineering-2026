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
- STEP 4 の `cloudfront_distribution_id`：E3M9AVOTI5WYOH
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-13T16:19:14.737000+00:00 2026/12/13/[$LATEST]55c806c3c9564784857f97fb6515bd78 Using model: us.amazon.nova-lite-v1:0
2026-12-13T16:19:15.800000+00:00 2026/12/13/[$LATEST]55c806c3c9564784857f97fb6515bd78 Bedrock response: {"output": {"message": {"content": [{"text": "Terraformは、クラウドサービスやネットワーク機器を自動化するインフラストラクチャ・アズ・コードツールです。コードで定義したインフラを一元管理し、再現性と効率性を向上させることができます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 13, "outputTokens": 53, "totalTokens": 66, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-13T16:19:15.818000+00:00 2026/12/13/[$LATEST]55c806c3c9564784857f97fb6515bd78 REPORT RequestId: 66c37939-540f-4bd1-a939-c53dd94e58ff    Duration: 2850.43 ms    Billed Duration: 3216 ms        Memory Size: 128 MB    Max Memory Used: 90 MB   Init Duration: 364.89 ms
```

- 気づき・疑問：
  Terraformで複数のAWSサービスをまとめて構築できることを確認した。ログインしていない状態ではAPIが401を返すことも確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：
  Terraformを使ってチャットアプリをAWSにデプロイし、ログイン、回答生成、認証、ログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算）：

  - 動作：2026年12月14日01:19 JSTに回答を確認した。
    モデルはAmazon Nova Lite。入力13、出力53トークン。
    Lambda実行時間は2850.43ms、課金時間は3216ms。

  - 公開範囲：画面はURLを知っていれば表示できるが、
    ログインできるのは許可されたユーザーのみ。
    未認証のAPIアクセスは401となる。
    自由なサインアップはできない設定となっている。

  - 構成：
    - CloudFront：aws_cloudfront_distribution.website
    - S3：aws_s3_bucket.website
    - Cognito：aws_cognito_user_pool.chatbot
    - API Gateway：aws_api_gateway_rest_api.chatbot
    - Lambda：aws_lambda_function.chat
    - Bedrock：Amazon Nova Lite（Lambdaから呼び出す）
    - CloudWatch：aws_cloudwatch_log_group.chat_lambda
    - IAM：aws_iam_role_policy.chat_lambda_bedrock

  - 月額試算：
    利用者100人、1日10回、月20日と仮定する。
    月間質問数は20,000回。
    入力単価は1000トークン当たり0.00006ドル、
    出力単価は1000トークン当たり0.00024ドル。
    20,000 × (13 × 0.00006 / 1000
    + 53 × 0.00024 / 1000) = 0.27ドル/月。
    無料利用枠を引く前の推論費用であり、
    他のAWSサービスの料金は含まない。
    会話履歴が増えると入力トークン数も増加する。

    料金参考：https://aws.amazon.com/bedrock/pricing/
    単価参考：https://aws.amazon.com/tw/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/

- AI ツールを使った箇所と、自分で確かめた範囲：
  ChatGPTをコマンドの確認、料金試算、解答の整理に利用した。AWSへのログイン、デプロイ、チャットの動作、401の応答、CloudWatchのログは自分で実行して確認した。
- 気づき・疑問：
  実際のトークン数から利用料金を計算できた。会話が長くなると料金も変わる点に注意したい。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
  simplechat/lambda/index.py の maxTokens を512から32に変更した。
  出力トークン数の制限が回答にどう影響するかを確認するためである。
- plan の差分（最後の行と、変わるリソース）：

```text
  # aws_lambda_function.chat will be updated in-place
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "1DeA0l9SG1QesfFDe+1QFTKA3COBkH3v+eoZsGI4IpQ="
Plan: 0 to add, 1 to change, 0 to destroy.
```

- 変更の前後の結果（同じ質問での違い）：
  質問：Terraformとは何ですか？50字程度で説明してください。

  | 項目 | 変更前 | 変更後 | 復元後 |
  |---|---:|---:|---:|
  | maxTokens | 512 | 32 | 512 |
  | 入力トークン | 13 | 83 | 133 |
  | 出力トークン | 53 | 32 | 56 |
  | Lambda実行時間(ms) | 2850.43 | 2414.70 | 2806.36 |
  | stopReason | end_turn | max_tokens | end_turn |

  32トークンに変更すると回答が文章の途中で終了した。
  ログからも出力上限に達したことを確認できた。
  入力トークン数も異なるため、実行時間だけでの性能比較は行わない。
- 戻し方と、戻した結果：
  git restoreでindex.pyを元に戻し、planとapplyを実行した。
  Plan: 0 to add, 1 to change, 0 to destroy.
  復元後は56トークンの回答が返り、stopReasonもend_turnに戻った。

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

- 片付けの状況：済（2026年12月14日）
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除：
  バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
  AWS CLIで6種類のサービスを確認し、対象リソースが残っていないことを確認した。
