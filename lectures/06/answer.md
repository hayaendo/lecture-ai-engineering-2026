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

- 取り組んだレベル：基礎・実装・発展

### 基礎
- やったこと：mcp_server.pyにserver.tool()(tools.get_lecture_summary)追記し、公開する
- 結果：
  - --list-tools：モデルが見えるツールが7個から8個に増え、glossary_get_lecture_summary が加わった。説明文は app/tools.py の docstring の内容で、引数は {"lecture": {"title": "Lecture", "type": "integer"}} で、エージェント側を変えずにそのまま渡っていた
  - 「第2回では何を学びますか？」の [tool call]：glossary_get_lecture_summary({'lecture': 2}) を1回だけ呼んだ。search_glossary や fetch・aws のツールは呼ばれなかった
  - [tool return]：「# 第2回 ファインチューニングとLoRA」(02.md)が返っていた
  - 回答：テーマ「ファインチューニングとLoRA」と、事前学習とファインチューニングの違い・SFT・PEFTとLoRA・Colab の演習をまとめ、内容とねらいをそれぞれ要約し、最後に「関連する回：第2回」を付けた。02.md の内容と合っていた。しかし要点のうち、QLoRAとの関係（5）と過学習（6）、演習の「FAQにない質問への判断までは保証されない」は、回答に入っていなかった
  - [usage]：入力 5,942 tokens／出力 222 tokens／モデル応答2回
  - uv run pytest -q：36 passed
- 気づき・疑問：
  - 質問の仕方が演習と似ていた（第二回では何を学びますか→第三回では何を学ぶ？）が、ツール（get_lecture_summary）を呼んでいた
    - 指示文に「回の内容を聞かれたら get_lecture_summary を使う」とあるため
  - 指示文に「用語や講座に固有のことを答える前に、必ずsearch_glossaryで用語集を確認する」があるのに、今回はsearch_glossaryを呼ばなかった
  - 今回の入力トークンは5942
    - ツールが増えたため
  - 要点のうちの4つだけを回答に利用した
  - 疑問：
    - 使用していないツールの説明文が入力トークンのどれぐらいを占めるのか
    - 返ってきた要点を、どのような基準で省いたのか
    - 要点のファイルがない回ではどう答えるのか

### 実装
- やったこと：
  - app/mcp_server.pyで、make_quizを公開
  - app/tools.pyのmake_quizで、引数が講義の範囲外の場合のメッセージを変更した。元々の形では「第n回の用語は用語集にはありません。」だけで、どの回であれば対応しているのかが分からず、0や負の値でも同じ出力となった
    - 用語がない回：「第n回の用語は用語集にありません。確認問題を作れる回: 第1回、第2回、第3回、第4回、第6回」
    - 0以下：「回の番号は1以上の整数で指定してください（指定された値：n）。確認問題を作れる回：...」
    - docstringにlectureには回の番号を入れるといった説明を追加
  - テストを3つ追加
  - 回はあるのに用語集がない回も対象に動作確認を行った
- 結果：
  - --list-tools：ツールが8個から9個に増え、glossary_make_quizが加わった。docstringに足した「lectureには回の番号を入れる」も説明文に出ていた
  - どの質問でもモデル応答は2回で、呼び直しはなかった

| 質問 | [tool call] | [tool return] | 回答 | 入力／出力トークン |
|---|---|---|---|---|
| 第2回の確認問題を出して | glossary_make_quiz({'lecture': 2}) | 問題「エポック」の意味と、その答え | 問題だけを出し、答えは書かなかった（「分からないところがあればヒントを出します」） | 5648／70 |
| 第99回の確認問題を出して | glossary_make_quiz({'lecture': 99}) | 「第99回の用語は用語集にありません。確認問題を作れる回: 第1回、…、第6回」 | 登録されていないと伝え、作れる回（第1〜4回・第6回）を並べて、どの回にするか聞き返した | 5648／92 |
| 第5回の確認問題を出して | glossary_make_quiz({'lecture': 5}) | 第99回と同じ形（第5回） | 第5回の用語が登録されていないので作れないと伝え、作れる回を並べて聞き返した | 5644／82 |
| 第0回の確認問題を出して | glossary_make_quiz({'lecture': 0}) | 「回の番号は1以上の整数で指定してください（指定された値：0）。確認問題を作れる回：…」 | 「第0回は対象に含まれていない」と伝え、作れる回を示して聞き返した。「1以上の整数で」という部分は伝えなかった | 5650／97 |

  - 範囲外のどの質問でも[tool return]に足した確認問題を作れる回の一覧を、モデルが案内した
  - メッセージの変更前を比較

**メッセージの変更前と変更後（第99回の確認問題を出して）**

| | 変更前 | 変更後 |
|---|---|---|
| [tool call] | glossary_make_quiz({'lecture': 99}) | glossary_make_quiz({'lecture': 99}) |
| [tool return] | 「第99回の用語は用語集にありません。」 | 「第99回の用語は用語集にありません。確認問題を作れる回: 第1回、第2回、第3回、第4回、第6回」 |
| 回答 | 「第99回は用語集に登録されていません」と伝えて終わり。どの回なら作れるかの案内も、聞き返しもしない | 登録されていないと伝え、作れる回（第1〜4回・第6回）を並べて、どの回にするか聞き返した |
| モデル応答回数 | 2 | 2 |
| 入力／出力トークン | 5623／46 | 5648／92 |

  - 変更前も、モデルは別の回で勝手に呼び直したり、search_glossaryで調べ直したりしなかった。返ってきた文を、そのまま言い換えただけ
  - 入力の増加は25tokens（一覧の分）だけで、回答は「次に何を頼めばよいか」まで分かるものになった
  - 用語がないときを一時的に `raise ValueError(f"第{lecture}回の用語は用語集にありません。確認問題を作れる回: {available}")` にして、return と比べた（試したあと return に戻した）

**return と raise（第99回の確認問題を出して）**

| | return | raise |
|---|---|---|
| trace の行 | [tool return] glossary_make_quiz -> 第99回の用語は用語集にありません。確認問題を作れる回: 第1回、…、第6回 | [tool error] glossary_make_quiz -> Error executing tool make_quiz |
| モデルに渡った内容 | 書いたメッセージ全文 | 「Error executing tool make_quiz」だけで、書いたメッセージ（作れる回の一覧）は渡らなかった |
| サーバー側の表示 | なし | `ERROR Tool 'make_quiz' raised an unexpected exception` と、`ValueError` の Traceback（こちらにはメッセージ全文が出ていた） |
| 呼び直し | なし | なし（モデル応答2回のまま） |
| 回答 | 作れる回（第1〜4回・第6回）を並べて聞き返した | 「存在しないか、登録されていない」と伝え、「第1回〜第N回など」とあいまいに案内した。どの回が作れるかは分からない |
| 入力／出力トークン | 5648／92 | 5624／101 |

  - Traceback を見ると、MCP サーバー（mcp/server/mcpserver/tools/base.py）が、予期しない例外を UnexpectedToolError("Error executing tool make_quiz") に置き換えていた。そこのコメントには、例外の文はサーバーに残す、という趣旨が書かれていた。そのため raise で書いたメッセージは、エージェントにもモデルにも届かなかった

- 気づき・疑問：
  - 返すメッセージに「何でできるか」を入れると、モデルはそれを利用して利用者に聞き返した
    - ツールの返す分が、モデルの答えの材料
  - 第0回は、モデルが質問をそのままlecture=0で呼んだ
    - 1以上の整数で指定してはモデル向けの文で、利用者には第0回は対象外と言い換えた
    - メッセージのうち、利用者に関係ある部分だけを選んでいる
  - 範囲外の場合、別の回で糧に呼び直すことはなかった
  - モデルに答えが返ってきていても、モデルは問題だけを出した
    - 指示文の宿題の答えそのものは出さず...が効いている
  - 回が存在しない99回と用語集がない5回では、ツールの出力は同じであるが、モデルの答え方が異なっていた
    - 5：講義用語は登録されていない
    - 99：講義や確認問題は登録されていません
    - 回が存在しそうかで回答が変化している可能性
  疑問：
    - モデルの回答はツールの出力以上のことを自ら調べないことから、ツールの中身によって返答の親切さが定まるのか
    - raiseは書いたメッセージがモデルまで届かなかったが、サーバーが例外の内容を外部に出さないようにしているのは、内部の情報が漏れないようにするためか
  - raiseでもモデルは呼び直しを行わなかったが、何で失敗しているのかが分からなかったためか
  - raiseでもメッセージを届ける方法があるか
  - 答えも教えてといったら出すか

### 発展
- 選んだソフトウェア：Claude Code
- 日付：2026-11-27
- 参照先： https://code.claude.com/docs/ja/mcp
- 調べたこと：
  - 設定場所：
    - ファイルに書く場合：
      - project スコープ：プロジェクトのルートの `.mcp.json`（`mcpServers`の下に書いて commit する）
      - local・user スコープ：`~/.claude.json`
    - コマンドで登録する場合：`claude mcp add`を使う。範囲を指定しなければ local に書かれる
      - コマンドで起動するサーバー：`claude mcp add [options] <name> -- <command> [args...]`
      - URL で接続するサーバー：`claude mcp add --transport http <name> <url>`
      - 一覧・確認・削除：`claude mcp list`・`claude mcp get <name>`・`claude mcp remove <name>`。Claude Code の中では`/mcp`
    - コマンドで起動：演習と同じで `command`・`args`・`env`を書く。`type`を書かなければ、コマンドで起動するサーバー（stdio）として読まれる。コマンドで登録するときは、`--`より前が Claude Code のオプション、後ろがサーバーを起動するコマンド（例：`claude mcp add glossary -- uv run python -m app.mcp_server`）
    - URLで接続：`"type": "http"`と`"url"`を書く。`type`は必須で、`url`があって `type`がないとエラーになり、そのサーバーは読み飛ばされる（`MCP server "<name>" has a "url" but no "type"; add "type": "http" (or "sse" / "ws") to this entry`）。`type`には`http`・`sse`（古い方式）・`ws`が書ける。認証が必要なサーバーには、`headers`を書ける（例：`"Authorization": "Bearer ${API_KEY}"`）

      ```json
      {
        "mcpServers": {
          "aws": {
            "type": "http",
            "url": "https://knowledge-mcp.global.api.aws"
          }
        }
      }
      ```
    - 有効範囲：

    | 範囲 | 保存先 | 使えるところ |
    |---|---|---|
    | local（既定） | `~/.claude.json`（プロジェクトごと） | 自分だけ・そのプロジェクトだけ |
    | project | プロジェクトのルートの `.mcp.json` | そのプロジェクトを使う全員（commit して共有） |
    | user | `~/.claude.json` | 自分だけ・すべてのプロジェクト |

    - 同じ名前が複数の範囲にあるときは、local → project → user → プラグインが提供するサーバーの順に優先され、設定は混ぜずに、優先される方を使う
    - project（`.mcp.json`）のサーバーは、使う前に利用者の承認が要る（承認待ちのときは `⏸ Pending approval`と表示される）
  - そのほか：
    - Claude Codeでのツール名は`mcp__<server>__<tool>`
    - 設定の中で `${VAR}`と書くと、環境変数に置き換えられる。`${VAR:-default}`で、環境変数がないときの既定値も書ける。使える場所は `command`・`args`・`env`・`url`・`headers`。API キーなどを `.mcp.json`に直接書かずに済む
    - ページの冒頭に「つなぐ前に、サーバーを信頼できるか確かめる。外部の内容を取得するサーバーは、プロンプトインジェクションの危険がある」という趣旨の注意がある  
    
  - 演習との比較

  | | 演習（`app/mcp_servers.json`） | Claude Code |
  |---|---|---|
  | 設定を書く場所 | `app/mcp_servers.json` の1つだけ（`app/mcp_agent.py` が読むファイルを決めている） | `.mcp.json`・`~/.claude.json`。`claude mcp add` で登録もできる |
  | 全体の形 | `{"mcpServers": {名前: 設定}}` | 同じ `mcpServers` 形式 |
  | コマンドで起動 | `command`・`args`（`env` も読む） | 同じ |
  | URL で接続 | `url` だけ書けばよい（`url` があるかどうかで判断） | `"type": "http"` が必須。`url` だけだとエラー |
  | 有効になる範囲 | このリポジトリの `app.mcp_agent` だけ | local・project・user の3つから選ぶ |
  | ツールの名前 | `サーバー名_ツール名`（`glossary_search_glossary`） | `mcp__サーバー名__ツール名`（`mcp__glossary__search_glossary`） |
  | 使う前の承認 | なし（書けばそのまま起動・接続する） | project の範囲は承認が要る |

  - 形はほぼ同じで、演習の`glossary`と`fetch`の設定は、そのまま Claude Codeの`.mcp.json`に書ける
  - URLの書き方は違いが大きい。演習の`"aws": {"url": "…"}`をそのままClaude Codeに書くと、`type`がないのでエラーになる。演習のエージェントは `url`の有無で判断し、Claude Codeは `type`で判断している
  - Claude Codeには「誰が・どのプロジェクトで使うか」の範囲がある。演習は1つのプログラム専用の設定なので、範囲の考えがない
  - Claude Codeは、共有された設定（`.mcp.json`）のサーバーを、承認するまで動かさない。演習の設定は書けばすぐ起動する
  - ツール名の付け方は違うが、どちらも「サーバー名を前に付けて、同じ名前のツールを区別する」という考えは同じ

- 気づき・疑問：
  - typeが必須なのは何故か
    - urlがあればhttpであると判断できそうなのに、省略を認めていないのはなぜか
      - 書き間違いを見つけやすくする
      - 共有する際の可読性を高める
  - projectスコープの承認は、サーバーの中身が変わった際にも、もう一度求められるのか
  - 同じサーバーを Claude Codeとエージェントの両方で使うとき、設定ファイルを1つにまとめられるか
    - サーバーは標準の MCP に従うので、Claude Desktop・Cursorなどほかのクライアントからも、変更なしで使えるはず
    - ただし、設定ファイルの書き方はクライアント事に少し違う
