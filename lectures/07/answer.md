# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：

  ```text
  Plan: 36 to add, 0 to change, 0 to destroy.
  ```

- STEP 3 の plan に含まれる `aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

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

- STEP 4 の apply の最後の行：

  ```text
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
  ```

- STEP 4 の `cloudfront_distribution_id`： `E22T0GLJV7ZCWS`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：

  ```text
  HTTP/2 401
  ```

- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

  ```text
2026-12-06T01:01:34.264000+00:00 2026/12/06/[$LATEST]3cfa4c836cbe4ec293ed27ed56fe9ede Using model: us.amazon.nova-lite-v1:0
2026-12-06T01:01:36.773000+00:00 2026/12/06/[$LATEST]3cfa4c836cbe4ec293ed27ed56fe9ede Bedrock response: {"output": {"message": {"content": [{"text": "「LLM」は「Large Language Model」の略で、大規模言語モデルのことを指します。これは、自然言語処理（NLP）の分野で使用される人工知能モデルの一種であり、膨大な量のテキストデータを学習することで、自然言語を理解し生成する能力を持っています。\n\n以下にLLMの主な特徴をいくつか挙げます：\n\n1. **大規模なデータセットでの学習**：膨大な量のテキストデータ（例えば書籍、ウェブサイト、論文など）を使用して学習されます。\n   \n2. **自然言語の理解と生成**：会話、文章の要約、翻訳、質問応答、テキストの生成など、多岐にわたる自然言語処理タスクに対応できます。\n\n3. **転移学習と応用可能性**：学習した知識を異なるタスクや用途に転移させることができ、特定のタスクに特化したモデルを作り出すことができます。\n\n4. **高度な文脈理解**：長文や複雑な文脈を理解し、適切な応答や関連する情報を提供することができます。\n\n例えば、Open AssistantやGoogleのBERT、MicrosoftのTuring NLGなどのモデルがLLMに該当します。\n\nこれらのモデルは、チャットボット、自動要約ツール、翻訳ツール、コンテンツ生成ツールなど、さまざまなアプリケーションで使用されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 6, "outputTokens": 324, "totalTokens": 330, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T01:01:36.785000+00:00 2026/12/06/[$LATEST]3cfa4c836cbe4ec293ed27ed56fe9ede REPORT RequestId: 45535a2f-31df-4a8f-86ba-b87b01f1b1fd    Duration: 4342.18 ms    Billed Duration: 4659 ms        Memory Size: 128 MB    Max Memory Used: 90 MB  Init Duration: 316.37 ms
  ```

- 気づき・疑問：

  最後の Lambda ログでは、Memory Size が 128 MB に対して Max Memory Used が 90 MB で、割と多く使用していると感じました。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：実装
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：

  #### 動作

  時刻 2026-12-06T01:01:34.264000+00:00 2026/12/06/
  使ったモデル us.amazon.nova-lite-v1:0
  トークン数 入力 6, 出力 324
  実行時間 4342.18 ms

  #### 公開範囲

  公開URLは開けるが、チャットの利用にはログインが必要。

  未ログインでAPIを呼ぶと401が返る。

  サインアップ、ログインできるのは許可されたアドレスのみ。

  #### 構成

  `grep -R -n --include='*.tf' '^resource "'`
  の出力を確かめながら調べた。

  | AWS のサービス | 役割 | 対応するリソース |
  |---|---|---|
  | Amazon CloudFront | 画面の配信（CDN） | `aws_cloudfront_distribution.website` |
  | Amazon S3 | 画面ファイルの保存 | `aws_s3...` |
  | Amazon Cognito | 利用者の認証 | `aws_cognito...` |
  | Amazon API Gateway | API の入口 | `aws_api_gateway...` |
  | AWS Lambda（Python） | アプリの処理 | `aws_lambda_function.chat` |
  | Amazon Bedrock（Amazon Nova Lite） | 回答の生成 | `aws_lambda_function.chat` |
  | Amazon CloudWatch Logs | ログ | `aws_cloudwatch_log_group.chat_lambda` |

  #### 月額試算

  1 か月の質問数を　利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
  1回あたりのトークン数をログで確認した入力 6、出力 324 とする。
  us.amazon.nova-liteの料金が、
  入力　$0.06/1M token
  出力　$0.24/1M token
  なので、
  入力：20,000 × 6 × $0.06 ÷ 1,000,000 = $0.0072
  出力：20,000 × 324 × $0.24 ÷ 1,000,000 = $1.5552
  合計：約 $1.56／月

- AI ツールを使った箇所と、自分で確かめた範囲：

  文章の整形

  また、構成を調べる際、tfファイルに呼び出すリソースがあることを確かめたので、.tfを含む場所を調べるコマンドを書いてもらった。

- 気づき・疑問：

  基礎について、個人的には意外と少なめだと思った。1か月も使えば、1人当たり500円はありそうだと勝手に思っていた。軽めのモデルなので、このトークン料が可能なのだと思う。

  実装について、nova-microでは桃太郎の話でもかなりのハルシネーションが生まれているように思った。文法は自然なので、おそらく後から知識をつけ足すのが用途になるかなと思う。

### 実装の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：　モデルのnova-liteからnova-microへの変更

  nova-microはnova-liteの約58.3%のトークン料であり、トークン料と精度のトレードオフを実際体験してみたかったから。

- plan の差分（最後の行と、変わるリソース）：

  ```text
  Apply complete! Resources: 0 added, 1 changed, 0 destroyed.

  Changes to Outputs:
    ~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-micro-v1:0"
  ```

- 変更の前後の結果（同じ質問での違い）：

  桃太郎について3行で教えて
  を3回実行。毎回会話はクリア。

  micro

  桃太郎は、`大きな桃の中に霊獣が封印されていることを発見し、その桃を運ぶ旅に出ます`。その旅路で犬、猿、キジの三匹の仲間を`助け`、彼らとともに`悪霊`が支配する鬼の島に挑みます。最後には`悪霊`を倒し、平和を取り戻す勇者として知られています。

  桃太郎は、大きな桃から生まれた勇敢な英雄です。旅路で犬、猿、キジの仲間と出会い、`悪霊`が支配する鬼の島を`征服します`。その勇気と仲間との絆で、桃太郎は平和を取り戻します。

  桃太郎は、`大きな桃の中に入っていた犬、猿、キジの三匹の精霊に導かれながら`鬼の国に旅をする話です。彼らの助けを借りて悪鬼を打ち倒し、無事帰宅する物語で、`孝行`と協力の重要性を教えてくれます。日本の民話の一つとして親しまれています。

  lite

  桃太郎は日本の民話に登場する主人公で、桃の形で流れ着いた少年です。彼は悪い鬼から村人を救うために鬼ヶ島へ向かい、動物たちと協力して悪鬼を退治しました。桃太郎は勇気、正義、友情の象徴として親しまれています。

  桃太郎は日本の民話に登場する英雄で、悪い鬼を退治し平和をもたらしたとされています。彼は桃から生まれ、成長して鬼退治の旅に出発しました。忠実な動物の仲間たち、犬・猿・雉が桃太郎を助け、鬼退治の成功を支えました。

  桃太郎は、日本の民話に登場する英雄で、悪鬼退治の物語が有名です。`彼は桃の形をして生まれ`、老夫婦に拾われ育てられました。桃太郎は、犬、猿、雉の3匹の忠実な仲間と共に、鬼退治に乗り出し、多くの悪鬼を退け、平和を取り戻しました。

- 戻し方と、戻した結果：

  terraform.tfvars、terraform.tfvars.exampleの記述を元に戻した

  ```text
  Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
  ```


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
- `terraform destroy` の最後の行：　Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：　バケット simplechat-tfstate-...-us-east-1 を削除しました。
