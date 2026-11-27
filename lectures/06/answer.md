# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：
  - fetch_fetch({'url': 'https://modelcontextprotocol.io'})（robots.txt の取得に失敗してエラー）
  - fetch_fetch({'url': 'https://modelcontextprotocol.io/introduction'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning S3 developer guide'})
  - glossary_search_glossary({'query': 'バージョニング'})

- 気づき・疑問：
  - "https://modelcontextprotocol.io の冒頭を日本語で3行で要約してといった文では1回目の呼び出しでrobots.txtの取得にしておりエラーとなったが、モデルがURLを変更して呼び直し、2回目で取得できた
  - サーバーを足すとツールが増えていった（1→2→7）
  - 入力トークンが初めは715で、最後は7個となった
  - 関係のない用語集まで呼ばれている場合があった
  - awsの質問では、初め日本語での検索語だったが、2回目で英語に変えた探し直していた
  - 疑問：
    - 用語集の検索など、コードに書いて事足りる場合もあるが、どんな際にMCPサーバーに分けるべきか
    - 資料を取りに行ってエラーとなった場合、モデルが再度取りに行った先は推測で決めたのか。もし推測の場合は、推測したURL先に行くのは安全なのか
    - 使わないツールの扱い方
    - 用語集の説明文の「答える前に使うこと」を消せば、関係のない質問で呼ばれる事を防げるか
    - 日本語の検索では目的のページが上位に出なかったのか
    - 外部を参照する場合は英語で探した方がよいのか


## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：
