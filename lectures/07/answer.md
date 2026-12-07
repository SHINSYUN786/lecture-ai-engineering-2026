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
- STEP 4 の `cloudfront_distribution_id`：`E5J1OO4YU3DN3`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T01:17:46.686000+00:00 2026/12/07/[$LATEST]762a783a167c4c0aac66f590eeeb4b03 Using model: us.amazon.nova-lite-v1:0
2026-12-07T01:17:48.585000+00:00 2026/12/07/[$LATEST]762a783a167c4c0aac66f590eeeb4b03 Bedrock response: {"output": {"message": {"content": [{"text": "2023年10月時点での世界の人口は、約80億人（8億人）と推計されています。この数字は、世界保健機関（WHO）や国連などの機関が定期的に発表しているデータに基づいています。人口は年々増加傾向にあり、特に発展途上国で顕著です。主な要因としては、医療の進歩による平均寿命の延長や、出生率の高さが挙げられます。一方で、一部の先進国では人口減少も見られ、複雑な人口動態が世界各地で見られます。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 9, "outputTokens": 143, "totalTokens": 152, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T01:17:48.604000+00:00 2026/12/07/[$LATEST]762a783a167c4c0aac66f590eeeb4b03 REPORT RequestId: 90e34f08-2c84-409c-abda-c036b361dde6	Duration: 3485.48 ms	Billed Duration: 3760 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 274.33 ms
2026-12-07T01:18:26.722000+00:00 2026/12/07/[$LATEST]762a783a167c4c0aac66f590eeeb4b03 Using model: us.amazon.nova-lite-v1:0
2026-12-07T01:18:28.732000+00:00 2026/12/07/[$LATEST]762a783a167c4c0aac66f590eeeb4b03 Bedrock response: {"output": {"message": {"content": [{"text": "2023年10月現在、世界で最も富んでいる個人は、ベルナルド・アルバレス・キロス（Bernard Arnault）とされています。彼はフランスを拠点とするLVMH（ルイ・ヴィトン・モエ・ヘネシー）の会長兼CEOです。\n\nLVMHは世界最大の财閥の一つで、高級ファッション、時計、ジュエリー、化粧品など幅広い分野で多くのブランドを傘下に持っています。そのため、アルバレス・キロスの個人資産は、これらのブランドの株式や資産価値によって大きく影響を受けています。\n\nなお、富の評価は市場価値や資産の評価額に依存するため、変動する可能性があります。また、他の富裕個人も含め、その時々の経済状況や株価の変動によって順位が変わる可能性があります。具体的な数字については、リアルタイムの情報源や財務データを参照する必要があります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 166, "outputTokens": 218, "totalTokens": 384, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T01:18:28.743000+00:00 2026/12/07/[$LATEST]762a783a167c4c0aac66f590eeeb4b03 REPORT RequestId: 1f26a154-f60c-4b66-8700-582f96984159	Duration: 2021.47 ms	Billed Duration: 2022 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
2026-12-07T01:18:40.223000+00:00 2026/12/07/[$LATEST]762a783a167c4c0aac66f590eeeb4b03 Using model: us.amazon.nova-lite-v1:0
2026-12-07T01:18:41.826000+00:00 2026/12/07/[$LATEST]762a783a167c4c0aac66f590eeeb4b03 Bedrock response: {"output": {"message": {"content": [{"text": "2023年10月現在のベルナルド・アルバレス・キロス（Bernard Arnault）の個人資産は、約890億米ドル（約13兆円）とされています。これは、その時点でのLVMHの株価や、アルバレス・キロスが保有するLVMHの株式数、その他の資産価値に基づく推定値です。\n\nLVMHは世界で最も成功した财閥の一つであり、その株価やブランド価値は世界経済や消費者動向に大きく影響されます。アルバレス・キロスは、LVMHの創業者の一人であり、同社の経営に大きな影響力を持ち続けています。そのため、LVMHの業績や株価は、彼の個人資産に直接的な影響を与えます。\n\n上記の資産額はあくまで推定値であり、実際の資産額は変動する可能性があります。また、世界の富裕層の資産状況は常に変化しており、他の個人や企業も多額の資産を保有している可能性があります。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 394, "outputTokens": 240, "totalTokens": 634, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T01:18:41.843000+00:00 2026/12/07/[$LATEST]762a783a167c4c0aac66f590eeeb4b03 REPORT RequestId: 6cf6e8d3-7739-48b0-904d-2dbfe7661bdc	Duration: 1620.63 ms	Billed Duration: 1621 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
2026-12-07T01:18:55.422000+00:00 2026/12/07/[$LATEST]762a783a167c4c0aac66f590eeeb4b03 Using model: us.amazon.nova-lite-v1:0
2026-12-07T01:18:57.423000+00:00 2026/12/07/[$LATEST]762a783a167c4c0aac66f590eeeb4b03 Bedrock response: {"output": {"message": {"content": [{"text": "東京は日本国の首都です。ただし、日本では「首都」という言葉は公式には使用されず、「首都圏」や「東京」と呼ばれています。東京は日本政府の所在地であり、国会議事堂、皇居、主要な官公庁などが置かれています。\n\n東京は政界、経済、文化、芸術、教育などあらゆる面で日本国内の中心地であり、世界有数の大都市でもあります。東京は、東京都庁と東京都の行政機能を担う自治体であり、日本政府の首都機能も担っています。\n\n東京は「東京23区」と呼ばれる特別区から成り、そのほかにも多数の市町村があり、広大な首都圏を形成しています。東京は、世界で最も人口の多い都市圏の一つであり、その経済力や国際的な影響力は非常に大きいものです。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 645, "outputTokens": 195, "totalTokens": 840, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T01:18:57.443000+00:00 2026/12/07/[$LATEST]762a783a167c4c0aac66f590eeeb4b03 REPORT RequestId: 94a31f8d-c8c9-42aa-be6d-b2fa5e362933	Duration: 2026.87 ms	Billed Duration: 2027 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問：plan は作成だけで、Lambda に許可されるのは `bedrock:InvokeModel`・`bedrock:InvokeModelWithResponseStream` と共有ロールの `sts:AssumeRole` だけだった。自分のアカウントで Bedrock を呼べたので、共有の Bedrock には切り替わらなかった（`Switching` の行は出ていない）。回答は「2023年10月時点」と古い情報で答え、人名も間違えていた（Bernard Arnault を「ベルナルド・アルバレス・キロス」と書いた）。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：演習の STEP 1〜5 を行い、ログイン・質問・401・ログを確かめた。ログの `usage` から月額を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-07 01:17〜01:19（UTC）に 4 回質問した。モデルはすべて `us.amazon.nova-lite-v1:0`。トークン数は入力 9 / 166 / 394 / 645、出力 143 / 218 / 240 / 195。会話を続けると、前の会話も入力に入るので入力が増えた。実行時間は 1.6〜3.5 秒（初回だけ Init 0.27 秒が付いた）。メモリは 128 MB 中 90 MB を使った。
  - 公開範囲：画面の URL は誰でも開ける（ログイン画面が出るだけ）。API は Cognito のトークンがないと 401 になり、Lambda も呼ばれない。サインアップはできず、ログインできるのは `allowed_emails` に書いた 1 アドレスだけ。ログインしないと質問できない。
  - 構成（`terraform state list` で確かめた。リソースは 36 個）：

    | 役割 | リソース |
    |---|---|
    | 画面の配信 | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 画面ファイルの保存 | `aws_s3_bucket.website` と公開ブロック・ポリシー・CORS、`aws_s3_object.index_html`・`config_js`・`frontend[...]` |
    | 利用者の認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API の入口 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method`・`integration`・`stage.prod` など |
    | アプリの処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`、`aws_iam_role.chat_lambda` |
    | 回答の生成 | `aws_iam_role_policy.chat_lambda_bedrock`（Bedrock を呼ぶ権限）、環境変数 `MODEL_ID` |
    | ログ | `aws_cloudwatch_log_group.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic` |

  - 月額試算（推論だけ）：
    - 前提：利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回。1 回あたりは今回の 4 回の平均で、入力 約 300 トークン、出力 約 200 トークン。
    - 単価（Amazon Nova Lite、米国、Standard の従量料金）：入力 $0.06 / 100 万トークン、出力 $0.24 / 100 万トークン。
    - 入力：20,000 × 300 = 600 万トークン → $0.36
    - 出力：20,000 × 200 = 400 万トークン → $0.96
    - 合計：約 $1.3 / 月。会話が長くなると入力が増えるので、実際はこれより高くなる。Lambda・API Gateway・CloudFront・S3・CloudWatch Logs の料金は含めていない。
- AI ツールを使った箇所と、自分で確かめた範囲：コマンドの実行とログの整理に AI ツールを使った。AWS へのログイン、アプリへのログインと質問、plan の内容、401 が返ることは自分で確かめた。
- 気づき・疑問：Codespaces ではなく手元の Mac で行った。Homebrew では AWS CLI のビルドに失敗したので、AWS 公式のインストーラで入れた。片付けでは、`delete-state-bucket.sh` が macOS の bash 3.2 だとバケットの中身を消す部分で止まった（`--query` の文字列が途中で分かれる）。同じ手順を手で行って削除した。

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

- 片付けの状況：済（2026-12-07）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`（先に `terraform plan -destroy` で `Plan: 0 to add, 0 to change, 36 to destroy.` を確かめた）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`（スクリプトが途中で止まったので、同じ手順で全版 10 件と削除マーカー 5 件を消してから削除した）。そのあと CLI で、S3・CloudFront・Lambda・API Gateway・Cognito・CloudWatch Logs に何も残っていないことを確かめた。
