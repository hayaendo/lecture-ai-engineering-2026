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
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
