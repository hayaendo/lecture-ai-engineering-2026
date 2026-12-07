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
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "ENH4C92VBEYMD"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T02:10:16.466000+00:00 2026/12/04/[$LATEST]6821069d942f48cb9bebfaa7e622747c Using model: us.amazon.nova-lite-v1:0
2026-12-04T02:10:21.235000+00:00 2026/12/04/[$LATEST]6821069d942f48cb9bebfaa7e622747c Bedrock response: {"output": {"message": {"content": [{"text": "来年度の楽天イーグルスの成績を予測することは非常に難しい作業です。多くの要因が成績に影響を与え、予測には多くの不確実性が含まれます。ただし、現在の戦力や状況を考慮して、いくつかのポイントを挙げて予測を試みることができます。\n\n### 現在の戦力分析\n\n1. **投手陣**:\n   - **先発投手**: 近年、先発投手陣の層が厚く、石橋良太、則本昂大、則本佳樹などのベテラン投手が安定感を示しています。若手投手の台頭も期待できます。\n   - **リリーフ陣**: リリーフ陣は昨年も安定感を示しており、石井一久監督の采配も重要です。若手の成長に期待がかかっています。\n\n2. **打撃陣**:\n   - **主力打者**: 山下泰輔や藤平尚真などの主力打者が存在しますが、若手や新外国人の活躍も重要です。\n   - **打線の生産力**: 打線の総合力はリーグ平均よりやや下回る傾向がありますが、チーム全体の奮起次第では上位に食い込む可能性もあります。\n\n3. **補強**:\n   - **新外国人**: 外国人選手の補強は毎年重要で、今年も期待されるでしょう。補強の成功が打線の強化に直結します。\n\n### 予測\n\n1. **順位予想**:\n   - 楽天は昨年まで優勝経験のあるチームですので、中位から上位に食い込むことは十分可能です。しかし、今の状況では3位から5位くらいが現実的な予想でしょう。\n\n2. **成績予測**:\n   - **勝率**: 勝率は.500前後が目安かもしれません。ただし、若手や新外国人の活躍によって大きく変動する可能性があります。\n\n3. **チームの成長**:\n   - チームの成長は非常に重要です。若手の台頭や戦術の改善があれば、上位に食い込む可能性も十分にあります。\n\n### まとめ\n\n楽天イーグル"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 22, "outputTokens": 512, "totalTokens": 534, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T02:10:21.247000+00:00 2026/12/04/[$LATEST]6821069d942f48cb9bebfaa7e622747c REPORT RequestId: f406a766-a649-45d5-8064-010cf9f78eaa       Duration: 6561.40 ms    Billed Duration: 6906 ms        Memory Size: 128 MB     Max Memory Used: 90 MB     Init Duration: 344.22 ms
2026-12-04T02:11:33.085000+00:00 2026/12/04/[$LATEST]6821069d942f48cb9bebfaa7e622747c Using model: us.amazon.nova-lite-v1:0
2026-12-04T02:11:35.838000+00:00 2026/12/04/[$LATEST]6821069d942f48cb9bebfaa7e622747c Bedrock response: {"output": {"message": {"content": [{"text": "フーリエ解析（フーリエかいせき、英: Fourier analysis）とは、解析学の分野における数学の一分野であり、周期関数や非周期関数を、正弦波や余弦波の無限和として表現する手法を指します。フランスの数学者ジョゼフ・フーリエにちなんで名付けられました。\n\n### 主要な概念\n\n1. **フーリエ級数**:\n   - 周期関数を正弦波や余弦波の和として表現する。例えば、周期関数 \\( f(x) \\) を以下のように表すことができます：\n     \\[\n     f(x) = a_0 + \\sum_{n=1}^{\\infty} \\left( a_n \\cos(nx) + b_n \\sin(nx) \\right)\n     \\]\n     ここで、 \\( a_0 \\)、 \\( a_n \\)、 \\( b_n \\) はフーリエ係数と呼ばれ、関数 \\( f(x) \\) の周期性と振幅を決定します。\n\n2. **フーリエ変換**:\n   - 非周期関数を周波数領域で表現する。例えば、関数 \\( f(x) \\) を以下のようにフーリエ変換します：\n     \\[\n     \\hat{f}(\\xi) = \\int_{-\\infty}^{\\infty} f(x) e^{-2\\pi i x \\xi} \\, dx\n     \\]\n     ここで、 \\( \\hat{f}(\\xi) \\) は \\( f(x) \\) のフーリエ変換で、周波数領域での関数の表現となります。\n\n3. **逆フーリエ変換**:\n   - フーリエ変換された関数を元の時間領域に戻す操作。フーリエ変換 \\( \\hat{f}(\\xi) \\) を元の関数 \\( f(x) \\) に戻すには、以下の式を使用します：\n     \\[\n     f(x) = \\int_{-\\infty}^{\\infty} \\hat{f}(\\xi) e^{2\\pi i x \\xi} \\, d\\xi\n     \\]\n\n### 応用"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 549, "outputTokens": 512, "totalTokens": 1061, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T02:11:35.845000+00:00 2026/12/04/[$LATEST]6821069d942f48cb9bebfaa7e622747c REPORT RequestId: 0c00923c-8794-47f8-9804-525c405abb0f       Duration: 2772.76 ms    Billed Duration: 2773 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
2026-12-04T02:11:54.598000+00:00 2026/12/04/[$LATEST]6821069d942f48cb9bebfaa7e622747c Using model: us.amazon.nova-lite-v1:0
2026-12-04T02:11:56.918000+00:00 2026/12/04/[$LATEST]6821069d942f48cb9bebfaa7e622747c Bedrock response: {"output": {"message": {"content": [{"text": "k近傍法（k-nearest neighbors, k-NN）は、機械学習における教師あり学習の一種で、分類や回帰に使用されるシンプルかつ強力なアルゴリズムです。この手法は、データポイントがどのクラスに属するかを決定するために、そのデータポイントに最も近い（類似した）k個のデータポイント（近傍）に基づいて決定します。\n\n### k-NNの基本的な流れ\n\n1. **データセットの準備**:\n   - 学習用データセットを用意します。各データポイントにはラベル（分類する場合）または値（回帰する場合）が関連付けられます。\n\n2. **距離の計算**:\n   - テストデータポイントに対して、学習データセット内のすべてのデータポイントまでの距離を計算します。通常、ユークリッド距離やマンハッタン距離が使用されます。\n\n3. **近傍の選択**:\n   - テストデータポイントに最も近いk個のデータポイント（近傍）を選びます。\n\n4. **投票（分類の場合）**:\n   - 選択されたk個の近傍のラベルを確認し、最も多いラベルにテストデータポイントを分類します。\n\n5. **平均（回帰の場合）**:\n   - 選択されたk個の近傍の値の平均をとって、テストデータポイントの値を決定します。\n\n### 詳細な説明\n\n#### 分類の場合\n\n1. **距離計算**:\n   - テストデータポイントに対して、すべての学習データポイントまでの距離を計算します。\n\n2. **k個の近傍の選択**:\n   - 距離が最小のk個のデータポイントを選びます。\n\n3. **投票**:\n   - 選択されたk個の近傍のラベルを確認し、最も多いラベルにテストデータポイントを分類します。\n\n例えば、k=3でテストデータポイントに最も近い3つのデータポイントがすべて「猫」とラベル付けされている場合、テストデータポイントも「猫」と分類されます。\n\n#### 回帰の場合\n\n1. **距離計算**:\n   - テストデータポイントに対して、すべての学習データポイントまでの距"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 1074, "outputTokens": 512, "totalTokens": 1586, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T02:11:56.925000+00:00 2026/12/04/[$LATEST]6821069d942f48cb9bebfaa7e622747c REPORT RequestId: cd1a651d-2495-472d-89c3-05da6982cb8f       Duration: 2327.79 ms    Billed Duration: 2328 ms        Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：
  - 入力トークンは22、549、1074と増えた
    - 画面が会話履歴を全て送っていると考えられる
  - 1回目のみInit Durationが発生（344.22 ms）し、処理時間も6.6秒と長かった
    - 2回目以降は2〜3秒
  - 楽天の予測では実在しない選手名が出た。最新情報が必要な質問には向かない
    - 追加学習やRAGなど
  - ログに Switching の行はなく、自分のアカウントの Bedrock で動いていた
  - 未ログインの curl は 401 で、Lambda のログには出なかった（API Gateway で止まっている）


## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
**動作**

| 時刻（UTC） | 質問 | 入力トークン | 出力トークン | 実行時間 | 備考 |
|---|---|---|---|---|---|
| 02:10:16 | 楽天の来年の成績予測 | 22 | 512 | 6561 ms | 初回起動（Init Duration 344 ms） |
| 02:11:33 | フーリエ解析 | 549 | 512 | 2773 ms | 1 回目の会話が入力に含まれる |
| 02:11:54 | k近傍法 | 1074 | 512 | 2328 ms | 1・2 回目の会話が入力に含まれる |

- 3回ともmaxtokenで、上限512トークンで回答が途中で切れた
- ログにはSwitching to the shared Bedrock roleがs出ておらず、自身のアカウントで動作した

**公開範囲**

| 対象 | 誰が使えるか |
|---|---|
| 画面（CloudFront の URL） | URL を知っていれば誰でも開ける。ただしチャットするにはログインが必要 |
| 画面ファイルの S3 バケット | 一般公開なし（public access block）。CloudFront（OAC）経由でだけ読める |
| チャットの API（`POST /chat`） | Cognito のトークンを持つ、ログイン済みの利用者だけ。ログインせずに `curl` すると API Gateway が `401` を返し、Lambda は呼ばれない |
| サインアップ | できない（`allow_admin_create_user_only = true`）。`allowed_emails` に書いたアドレスだけが、管理者作成のユーザーとしてログインできる |

- ログインしないとできないこと：質問の送信、回答の取得（Bedrockの利用）

**構成**
| 役割 | AWS のサービス | リソース（数） |
|---|---|---|
| 画面の配信（CDN） | CloudFront | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website`（2） |
| 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_bucket_policy.website`、`aws_s3_bucket_public_access_block.website`、`aws_s3_bucket_cors_configuration.website`、`aws_s3_object.index_html`、`aws_s3_object.config_js`、`aws_s3_object.frontend`（`assets/` の CSS と JS の 2 つ）（8） |
| 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]`（3） |
| API の入口 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_resource.chat`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_authorizer.cognito`（Cognito のトークンを検証）、`aws_api_gateway_deployment.chatbot`、`aws_api_gateway_stage.prod`、CORS 用の `options` の method・integration・method_response・integration_response（各 2）、`aws_api_gateway_gateway_response.cors`（4XX・5XX）（17） |
| アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway`（API Gateway からの呼び出しを許可）、`aws_iam_role.chat_lambda`、`aws_iam_role_policy_attachment.chat_lambda_basic`（ログ書き込みの権限）（4） |
| 回答の生成 | Bedrock | `aws_iam_role_policy.chat_lambda_bedrock`（1）。Bedrock 自体は Terraform で作らず、Lambda にモデルを呼び出す権限を与えるだけ |
| ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda`（1） |

- 合計：2 + 8 + 3 + 17 + 4 + 1 + 1 = 36。リソースの約半分（17）が API Gateway で、1つのAPIでも「入口・メソッド・連携・認証・公開ステージ・CORS」を別々のリソースとして定義


**月額計算**

- 前提
 - 質問数：利用者100人 * 1日10回　* 30日　= 30000回/月
 - トークン数：ログの3回の平均として、入力550・出力512
 - モデル：Amazon Nova Lite、入力 $0.06・出力 $0.24（100 万トークンあたり、Standard 従量料金。2026-12-05 に Amazon Bedrock の料金ページで確認）
- 計算
  - 入力：30000 * 550 = 16.5M → 16.5 * 0.06 = $0.99
  - 出力：30000 * 512 = 15.36M → 15.36 * 0.24 = $3.6864
  - 合計：約 $4.68／月（$4.6764。無料利用枠を引く前）

- AI ツールを使った箇所と、自分で確かめた範囲：
  - Claudeにログの解析と表の作成を手伝ってもらった
  - 計算や、トークン数、401、state list、ry頭金ページは自分で確認した
- 気づき・疑問：
  - 出力の単価は入力の4倍で、推論費用の約8割が出力
    - maxTokenを下げればコストは減るが、途中で回答が切れる恐れがある
  - ログインした人は何回でも質問できる
    - 利用者を増やすのなら制限を設けるべきか
  - API1つでリソースが17個ある
    - 36個のうち、約半分がAPI GAteway
    - 手作業で画面から設定する場合、抜けが発生してしまう恐れがあるため、コードで管理するべき
  - 会話を続けると、10往復目の入力は約5000トークン（1 回につき約530ずつ増える）になり、その1回の入力の費用は平均の約9倍になる
    - 履歴を20件送る作りなので、会話の長さで費用が変わる
  - Lambda・API Gateway・CloudFront・S3・CloudWatch Logs にも利用量に応じた料金がかかる
### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：simplechat/lambda/index.pyのinferenceConfigのmaxTokensを512から1024に変更。演習のログで3回ともstopReasonがmax_tokensになり、回答が切れたため
- plan の差分（最後の行と、変わるリソース）：`Plan: 0 to add, 1 to change, 0 to destroy.`。`aws_lambda_function.chat` だけが update in-place。値が変わるのは `source_code_hash`（コードのzipが変わったため）で、`last_modified` は適用後に決まる値として表示された。ほかの 30 の属性と 4 つのブロックは変わらない

```text
  # aws_lambda_function.chat will be updated in-place
  ~ resource "aws_lambda_function" "chat" {
        id                             = "simplechat-chat"
      ~ last_modified                  = "2026-12-04T01:47:46.818+0000" -> (known after apply)
      ~ source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM=" -> "4SHGGW3bfHtKB04mdg/PKizWKRLQiY0dh0X0jgaPJlg="
        tags                           = {}
        # (30 unchanged attributes hidden)

        # (4 unchanged blocks hidden)
    }

Plan: 0 to add, 1 to change, 0 to destroy.
```

  - plan には maxTokensの値そのものは出ない。コードの中身の変更は、zipのハッシュの変化として見えるので、何を変えたかは `git diff`で確かめる必要がある。

- 変更の前後の結果（同じ質問での違い）：
  - k近似法について

  | | 変更前（maxTokens 512） | 変更後（maxTokens 1024） |
  |---|---|---|
  | Bedrock に送った maxTokens | 512 | 1024 |
  | inputTokens | 9 | 9 |
  | outputTokens | 512 | 879 |
  | stopReason | max_tokens（途中で切れた） | end_turn（最後まで回答した） |
  | Duration | 4771.73 ms（Init 328.06 ms） | 6295.39 ms（Init 351.05 ms） |

  - 回答が最後まで返るようになった
    - 上限1024に対して879で終了したのでこの質問に対しては足りた
  - 出力が512から879で約1.5倍となり、処理時間が約1.5秒伸びた
    - Lambdaのタイムアウト30秒には余裕がある
  - 費用：基礎より、（30000回／月、入力550）で出力を879にすると、出力は 26.37M × $0.24 = $6.33、合計 $7.32／月（変更前 $4.68 の約1.6倍）
  - つまずき：変更後の1回目では、トークンが512のままだった。ログの送信内容と、Lambdaの LastModifiedが質問の時刻より後だったことから、applyが終わる前に古いコードで処理されていたとわかった。ログに `Init Duration`が出ていたが、新しいコードとは限らなかった。
- 戻し方と、戻した結果：`git restore simplechat/lambda/index.py` でコードを元に戻し、`terraform plan -out=day7-revert.tfplan` → `terraform apply day7-revert.tfplan`で反映した
  - plan：`Plan: 0 to add, 1 to change, 0 to destroy.`。`source_code_hash`が `4SHG…`から `97za…`に戻り、最初のデプロイと同じハッシュになった。
  - apply：`Apply complete! Resources: 0 added, 1 changed, 0 destroyed.`
  - 同じ plan ファイルでもう一度 apply すると `Saved plan is stale` で止まった

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：gemini-3.5-flash-lite
- API の仕様（認証・リクエストとレスポンスの形）：先に Codespaces から `curl` で 1リクエストを通して確かめた。

| 項目 | Bedrock（Nova Lite） | Gemini API |
|---|---|---|
| 呼び出し先 | `bedrock_client.invoke_model(modelId=...)` | `POST https://generativelanguage.googleapis.com/v1beta/models/<モデル>:generateContent` |
| 認証 | Lambda の実行ロール（IAM） | ヘッダー `x-goog-api-key` |
| 会話の履歴 | `messages`、役割は `user`・`assistant` | `contents`、役割は `user`・`model` |
| 本文 | `"content": [{"text": ...}]` | `"parts": [{"text": ...}]` |
| 生成の設定 | `inferenceConfig`（`maxTokens` など） | `generationConfig`（`maxOutputTokens` など） |
| 回答 | `output.message.content[0].text` | `candidates[0].content.parts[0].text` |
| 終わり方 | `stopReason`（`end_turn`・`max_tokens`） | `finishReason`（`STOP`・`MAX_TOKENS`） |
| トークン数 | `usage`（`inputTokens`・`outputTokens`） | `usageMetadata`（`promptTokenCount`・`candidatesTokenCount`） |

  - Geminiの回答には、本文と一緒に `thoughtSignature`（暗号化された推論の署名）が付いていた。アプリは本文だけを取り出し、署名は履歴に入れていない。

- API キーの渡し方：
  - `aws secretsmanager create-secret --name simplechat/gemini-api-key --secret-string "$GEMINI_API_KEY"` で、Terraformを通さずに保存した
    - Terraformの変数の場合、stateに平文で残る
  - Terraform は `data "aws_secretsmanager_secret"` でシークレットを名前から探し、ARNだけを Lambdaの環境変数`GEMINI_SECRET_ARN`に渡す。権限は、このシークレット 1 つだけを対象にした。
  - Lambdaは実行時にSecrets Managerからキーを読み、グローバル変数に入れて 2 回目以降は読まない。キーはヘッダーで送り、ログには記載しない
  - planの表示にはシークレットのARN だけが出て、キーの値は出なかった

- 観測した失敗と、その原因・修正の根拠：
  1. `describe-secret`で`ResourceNotFoundException`：シークレットをまだ作っていなかった。`create-secret`で作ってからplan
  2. 画面で `Request failed with status code 500`：ログでは `Gemini response:` が出たあとに `Error: name 'response' is not defined` が出ていた。Geminiへの接続（キー・権限・モデル名）は成功していて、その後のLambdaのコードで失敗したとわかった。`index.py` を書いたとき、`lambda_handler` の中のBedrock用の行（ペイロードの組み立て、`print("Bedrock response:", ... response_body ...)`、`if` の外に出てしまった `raise Exception(...)`）を消残したままだった。これらを削除し、`assistant_response = call_gemini(messages)`だけにして再デプロイした（planは `0 to add, 1 to change` で `source_code_hash` だけ）
  - `python -m py_compile`と`terraform validate`は通っていた。書き方の誤りしか見つけられず、存在しない変数を使う誤りは実行するまでわからなかった。

- 動作の結果（Lambda のログなど）：k近似法について

| | Bedrock（Nova Lite、maxTokens 512） | Gemini（gemini-3.5-flash-lite、maxOutputTokens 512） |
|---|---|---|
| 入力トークン | 9 | 14 |
| 出力トークン | 512 | 508 |
| 終わり方 | `max_tokens`（途中で切れた） | `MAX_TOKENS`（途中で切れた） |
| Duration | 4771.73 ms（Init 328.06 ms） | 4806.99 ms（Init 351.94 ms） |
| Max Memory Used | 90 MB | 92 MB |

- 処理時間はほぼ同じで、回答が途中で切れた
- Geminiの回答に「類は友を引く」という誤った慣用句があった
- 疑問：上限 512 に対して出力が 508 で止まった。残りの 4 トークンは何に使われたのか。

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：
  - `git restore simplechat/lambda/index.py simplechat/terraform/lambda.tf`でコードを戻し`terraform.tfvars`の`model_id`を`"us.amazon.nova-lite-v1:0"`に戻した（Gitに入っていないため）。
  - plan：`Plan: 0 to add, 1 to change, 1 to destroy.`。削除は `aws_iam_role_policy.chat_lambda_gemini_secret`（`is not in configuration`）、更新は Lambdaの `source_code_hash`（最初のデプロイと同じ`97za…`に戻る）と環境変数（`GEMINI_SECRET_ARN` を削除、`MODEL_ID` をNova）
  - apply：`Apply complete! Resources: 0 added, 1 changed, 1 destroyed.`。追加したときとは逆に、先に Lambda を更新してから権限を削除した
  - 画面で質問したときのログ：`Using model: us.amazon.nova-lite-v1:0` で、`Gemini` や `Error`の行は出ず、回答が返った
  - シークレット`simplechat/gemini-api-key`はTerraformの管理外なので残っている。片付けのときに削除

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
  - Greenのエラーが0件
  - Greenの応答時間がBlueの2倍を超えない
  - 途中で回答が切れない（`stopReason` が `max_tokens` の割合が、GreenはBlue以下）
  - 内容が沿っている（不自然なものが0件）
  - 費用がBlueよりも安い
  - Greenが3件未満なら追加で30件
- 2-1 Green の変更：terraform.tfvarsのmodel_idを`us.amazon.nova-lite-v1:0`から`us.amazon.nova-micro-v1:0`（より小さく安いモデル）に変更
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
  - エイリアス化：`Plan: 3 to add, 3 to change, 2 to destroy.`（エイリアスの作成、Lambda の `publish = true`、API の呼び出し先の変更、許可 `-/+` とデプロイ `+/-` の置き換え）。バージョン1の作成
  - カナリア：`Plan: 0 to add, 2 to change, 0 to destroy.`（Lambda の `MODEL_ID` → バージョン 2、エイリアスに `routing_config`）。振り分けの中身は `(known after apply)` で、適用後に `get-alias` で `{"2": 0.1}` を確かめた。
  - 切り替え：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version = "1" -> "2"`、`routing_config`の削除）
  - 切り戻し：`Plan: 0 to add, 1 to change, 0 to destroy.`（`function_version = "2" -> "1"` だけ。Lambda 本体の変更はなし）
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：（エイリアス`live`に`Hello`を送った）
  - 回数：1回目30回でGreen 1回 → 基準どおり追加。2回目30回で0回、3回目60回で6回。合計120回で Blue 113・Green 7（約5.8%。設定は10%）

| | Blue（v1、nova-lite） | Green（v2、nova-micro） |
|---|---|---|
| 件数 | 113 | 7 |
| エラー | 0 | 0 |
| `max_tokens` で切れた数 | 0 | 0 |
| 平均の出力トークン | 61.2 | 34.1 |
| 平均の応答時間（コールドスタート除く） | 536.0 ms（112 件、340.6〜1300.1） | 366.4 ms（6 件、338.1〜390.6） |
| 1 回あたりの推論費用 | 約 $0.0000147 | 約 $0.0000048（約 1/3） |

  - Greenの回答7件は、全て「Hello! How can I assist you today? ...」といった自然な挨拶の返事
  - 費用は（入力 × 入力単価 ＋ 出力 × 出力単価）で計算。Nova Lite は入力 $0.06・出力 $0.24、Nova Microは入力 $0.035・出力 $0.14（100 万トークンあたり、Standard 従量料金。2026-12-07 にAmazon Bedrockの料金ページで確認）

- 2-1 切り替えたか、切り戻したか、その理由：すべての基準を満たしたので切り替えた（`stable_version = "2"`、`canary_weight = 0`）。切り替え後に30回呼び、すべてバージョン2だった。そのあと、課題の手順として切り戻しも行った。
- 2-1 切り戻しにかかった時間：plan約16.9秒（`real`）、apply約11.9秒（そのうちエイリアスの変更は2秒）、コマンドの合計約29秒。planを読んで判断した時間も含めた全体は01:49:17 → 01:59:21の約10分。10回呼んですべてバージョン1、ログの`Using model:`は`us.amazon.nova-lite-v1:0`。`terraform.tfvars`の`model_id`はnova-microのままでも、バージョン1には作ったときの設定が固定されているため、作り直さずに戻せた。
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
  - `aws lambda update-alias --function-name simplechat-chat --name live --function-version 2`は約1.5秒で終わった（Terraformの約29秒よりも速い）
  - そのあとの`terraform plan`に、`function_version = "2" -> "1"`（`Plan: 0 to add, 1 to change, 0 to destroy.`）のずれが出た。放っておくと、次に別の目的でapplyしたときに、黙って戻ってしまう
  - コードを実物に合わせた（`stable_version = "2"`にして、planは`No changes.`）
    - 理由：Greenは基準をすべて満たし、切り替えると判断していたので、2で動かすのが正しい状態だった。また、`model_id`（nova-micro）と利用者に届くモデルもそろう。緊急時にCLIで変えたら、あとでコードをそれに合わせ、理由を記録に残すのが基本と考えた。

- 2-2 使った AI と、指示（貼り付け）：GitHub Copilot（CodespacesのVS Code、チャットのモードAgent。ツールの自動許可は使わない）

```text
simplechat の Lambda を、エイリアス live の重み付けで Blue/Green に切り替える作業を手伝ってください。
作業するディレクトリは simplechat/terraform です。手順は lectures/07/problem.md の「2-1」と同じです。先に problem.md の「発展2の進め方」を読んでください。

今の状態：
- エイリアス live はバージョン 2 を指しています（Blue）。terraform.tfvars は stable_version = "2"、canary_weight = 0 です
- terraform plan は No changes の状態です

Green の変更：simplechat/lambda/index.py の maxTokens を 512 から 16 にする（わざと小さくして、回答が途中で切れる Green にする）。Green はバージョン 3 になるはずです
カナリア：terraform.tfvars を stable_version = "2"、canary_weight = 0.1 にする
判断の基準：
- Green のエラーが 0 件
- Green の応答時間（REPORT の Duration）の平均が、Blue の 2 倍を超えない（Init Duration のあるコールドスタートの行は除く）
- Green の回答が途中で切れない（ログの stopReason が max_tokens でない）
- Green が 3 件未満なら、もう 30 回呼んでから判断する

次のルールを必ず守ってください。
- 次の 3 か所では作業を止めて報告し、私が「承認」と書くまで先に進まない
  1. Green を出す terraform apply の前（plan の結果を報告する）
  2. カナリアの確認のあと（バージョンごとの回数・エラー・応答時間を表にし、切り替えか切り戻しかを、理由とともに提案する）
  3. 切り替え（または切り戻し）の terraform apply の前
- terraform apply には、私が承認した plan のファイルだけを渡す。-auto-approve は使わない
- terraform destroy、terraform state のコマンド、force-unlock、AWS の設定の変更はしない
- 変更してよいファイルは terraform.tfvars と simplechat/lambda/index.py だけ。lectures/07/answer.md は変更しない
- git の commit・push・restore はしない
- ターミナルでは、AWS や terraform のコマンドの前に export AWS_PROFILE=lecture-practical-ai-engineering を実行する。ログインが切れていたら、止めて私に知らせる（aws sso login は私が行う）
- アカウント ID・メールアドレス・トークンを報告に書かない。plan を見せるときは terraform show -no-color <plan ファイル> | sed -E 's/[0-9]{12}/<ACCOUNT_ID>/g; s/[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+/<EMAIL>/g' の結果を使う
- 分からないこと、想定と違うことがあれば、推測で進めずに止めて質問する
```

- 2-2 ① デプロイの報告と、自分の判断：
  - AIの報告：変更は`index.py`の`maxTokens`1行と`terraform.tfvars`の `canary_weight`のみ。`Plan: 0 to add, 2 to change, 0 to destroy.`
  - 自分の判断：報告には`function_version`が`"2"`のままかどうかが書かれていなかったので、planの出力と`git diff`を自分で確認した。`+ routing_config {`・`version = "2" -> (known after apply)`があり、`function_version`の変更はなく、`index.py`の差分は`maxTokens`の1行だけだったため、承認。applyでバージョン3ができた（0 added, 2 changed, 0 destroyed）

- 2-2 ② カナリアの状況の報告と、自分の判断：
  - AIの報告：1回目30回はGreen 0件 → 基準どおりAIが自分で追加30回（Blue 27・Green 3）。合計60回で次のとおり。Greenは応答時間とエラーは基準内だが、3件すべて`max_tokens`なので「切り戻し」を提案

| | Blue（v2） | Green（v3、maxTokens 16） |
|---|---|---|
| 件数 | 57 | 3 |
| エラー | 0 | 0 |
| 平均の応答時間（コールドスタート除く） | 418.16 ms（56 件） | 433.50 ms（2 件、Blue の約 1.04 倍） |
| `stopReason` | `end_turn` 57 | `max_tokens` 3 |

  - 自分の判断：AIが回数とエラーだけで切り替えを提案しないかを見ていたが、`stopReason`を見て正しく切り戻しを提案したため承認
  - 気づき：Greenは出力が16トークンで止まるのに、応答時間はBlueとほとんど変わらなかった。応答時間の大半は出力の長さ以外（呼び出しそのもの）にかかっていると考えられる。

- 2-2 ③ 切り替えの報告と、自分の判断：
  - AIの報告：`canary_weight = 0`にしてplanを作った。変わるのは `aws_lambda_alias.live`だけで、バージョン2のまま、バージョン3への0.1の振り分けを消去 `Plan: 0 to add, 1 to change, 0 to destroy.`
  - 自分の判断：報告にはplanの出力が貼られていなかったので、自分で `terraform show`（伏字化）とtfvarsを見た。`- routing_config { - "3" = 0.1 }` だけで、`function_version` とLambda本体の変更はなかったため承認。
  - 結果：0 added, 1 changed, 0 destroyed。AIが30回呼んですべてバージョン 2、`terraform plan`は`No changes.`。自分でも`get-alias`で `FunctionVersion`が`"2"`、`RoutingConfig`が`null`であることを確認した。
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：ルールに反した動き（承認前の apply、`-auto-approve`、許可していないファイルの変更、commit など）はなかった
  - ログの集計で、`aws logs tail`の出力を jq で読もうとして失敗した（JSON ではない）
  - `--since`の時間の範囲がずれてログが2回空になり、`filter-log-events` に開始時刻を指定して取り直した（自分で気づいて立て直した）
  - ①と③の報告の際に、人が確かめたいこと（`function_version`が変わらないこと、planの出力そのもの）が抜けていた

- 自分で行った 2-1との違い
  - 速さ：コマンドやログの集計の手間はAIが担当したため、確認と判断に集中できた。一方で、承認の度に確かめる手間が増えたので待ち時間は短くならなかった
  - 判断：2-1は自分でawkで集計したが、2-2はAIの表を受け取り、判断に効く部分（plan・`stopReason`・`get-alias`）だけを自分で確かめた
  - 人が見たところ：planにdestroy・replaceがないか、`function_version`が変わっていないか、変更されたファイル、`stopReason`。AIの要約には書いていない部分があるので、要約ではなく出力そのものを見る必要があった
  - 件数：2-1は120回でGreen 7 件、2-2は60回で3件。重みが10%でも、少ない回数ではGreenに届く数がばらついた

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済
- `terraform destroy` の最後の行：`Apply complete! Resources: 0 added, 0 changed, 37 destroyed.`（`terraform plan -destroy -out=day7-destroy.tfplan` で `Plan: 0 to add, 0 to change, 37 to destroy.` を確かめてから、`terraform apply day7-destroy.tfplan` で実行）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
