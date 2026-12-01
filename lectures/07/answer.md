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
- STEP 4 の `cloudfront_distribution_id`：`E4CHFCIIDBTBC`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-01T12:46:59.999000+00:00 2026/12/01/[$LATEST]9a92c8f02b054a12bfc4bf17c35bb1c6 Using model: us.amazon.nova-lite-v1:0
2026-12-01T12:47:01.754000+00:00 2026/12/01/[$LATEST]9a92c8f02b054a12bfc4bf17c35bb1c6 Bedrock response: {"output": {"message": {"content": [{"text": "桃太郎は、ある日老夫婦から助けられ、その後お供の動物たちと共に鬼退治へと旅立ちました。鬼退治に成功した桃太郎は、老夫婦の元へ戻り、農業で豊かな生活を送りました。桃太郎の勇敢な姿と、動物たちの友情は、代々語り継がれています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 11, "outputTokens": 88, "totalTokens": 99, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-01T12:47:01.760000+00:00 2026/12/01/[$LATEST]9a92c8f02b054a12bfc4bf17c35bb1c6 REPORT RequestId: e12a6869-7d37-4b94-838f-1c6bec5385e6 Duration: 3740.55 ms Billed Duration: 4225 ms Memory Size: 128 MB Max Memory Used: 90 MB Init Duration: 484.30 ms
```

- 気づき・疑問：ブラウザでのサインイン画面までは確認しなかったが、認証なしの API は 401 を返した。Lambda を直接呼び出して Bedrock の回答とログを確認し、使用モデル・トークン数・実行時間を記録できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を実施し、Terraform の初期化・plan・apply、認証なし API の 401、Lambda／Bedrock のログを確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-01 12:47 頃に `us.amazon.nova-lite-v1:0` を使用し、「桃太郎の話を3行で教えて」に回答した。ログの使用量は入力 11 トークン、出力 88 トークン、合計 99 トークン。Duration は 3740.55 ms、Billed Duration は 4225 ms、最大メモリ使用量は 90 MB だった。
  - 公開範囲：画面配信と CloudFront のエンドポイントはインターネットから到達可能だが、画面で使えるのは登録済みの Cognito ユーザーだけである。API は Cognito トークンが必要で、認証なしでは 401 を返した。画面からのサインアップは無効で、ログインできるアドレスは指定した 1 件に制限される。画面の URL は answer.md に記載しない。
  - 構成：`terraform state list` で、画面配信は CloudFront、画面保存は S3、認証は Cognito、API の入口は API Gateway、処理は Lambda、回答生成は Bedrock、ログは CloudWatch Logs と確認した。state は専用の S3 バケットに保存した。
  - 月額試算：利用量は「利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回」と仮定した。公式の Amazon Nova Lite の想定単価は入力 1 トークン当たり $0.06 / 1M、出力 1 トークン当たり $0.24 / 1M として計算し、1 回あたりは入力 11 トークン × $0.06/1M ＋ 出力 88 トークン × $0.24/1M = 約 $0.00002178 だった。推論のみの月額は 20,000 × $0.00002178 = 約 $0.44 である。対話履歴が増えると入力トークンは増えるため、実値はこの試算より大きくなる可能性がある。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs は別途加算し、無料利用枠は適用前の金額として扱った。
- AI ツールを使った箇所と、自分で確かめた範囲：GitHub Copilot を使って Terraform 設定の準備、実行コマンド、ログ取得を進めた。AWS の実行先と実行結果、plan の件数、apply の結果、401、Bedrock のログはコマンド出力そのもので確認した。
- 気づき・疑問：状態は S3 の Terraform state に保存されているため Codespace を作り直しても管理を続けられる。演習で確認した利用量は短い直接呼び出しのため、ブラウザ経由の対話履歴を含む月額推定には実利用を追加で記録する必要がある。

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
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
