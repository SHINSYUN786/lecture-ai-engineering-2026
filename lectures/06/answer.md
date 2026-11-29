# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`（このあと `glossary_search_glossary({'query': 'MCP'})` も呼ばれた）
- STEP 4 の [tool call]：`aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})`、続けて `aws_aws___search_documentation({'search_phrase': 'Using versioning S3 developer guide overview'})`
- 気づき・疑問：aws を足すとツールが一気に5個増え、合計7個になった。STEP 3 は URL の要約なのに用語集も引いていて、関係しそうなツールは使える分だけ使うように見えた。STEP 4 は日本語で1回検索したあと、英語で検索し直していた。fetch と aws を足すと入力が約1万トークンに増えた（STEP 2 は715）。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎・実装・発展（3つとも）

### 基礎

- やったこと：`app/mcp_server.py` の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行足した。エージェント側（`mcp_servers.json`、`mcp_agent.py`）は変えていない。
- 結果：`--list-tools` に `glossary_get_lecture_summary` が増えた（引数は `{"lecture": {"type": "integer"}}`）。「第2回では何を学びますか？」の `[tool call]` は `glossary_get_lecture_summary({'lecture': 2})` で、応答は2回だった。
- `uv run pytest -q` は 24 passed、1 failed。失敗したのは `test_build_rag_index.py` で、手元の Mac の Python の sqlite3 に `enable_load_extension` がないことが原因。変更を戻しても同じように失敗したので、今回の変更とは関係ない。

### 実装

- やったこと：第3回の `make_quiz` を `app/mcp_server.py` で公開した。範囲外の回のメッセージを、作れる回の一覧を付ける形に変えた（`get_lecture_summary` と同じやり方）。
- 結果（「第99回の確認問題を出して」を `--trace` で実行）：

| 返し方 | `[tool return]` / `[tool error]` | モデルの回答 |
|---|---|---|
| 変更前の `return` | 第99回の用語は用語集にありません。 | 「別の回（例えば第1回〜第15回など）を指定して」と、ない回まで勧めた |
| 変更後の `return` | 第99回の用語は用語集にないので、クイズを作れません。クイズを作れる回: 第1回, 第2回, 第3回, 第4回, 第6回 | 作れる回として第1〜4回と第6回をそのまま挙げた |
| `raise ValueError`（試しただけで戻した） | Error executing tool make_quiz | 「存在しない回」とだけ答え、作れる回は示さなかった |

- 気づき：`return` の文はそのままモデルに渡り、回答に使われた。範囲を書かないと、モデルが範囲を勝手に作る。`raise ValueError` は、MCP の SDK が中身を隠し「Error executing tool make_quiz」だけを渡す。SDK のコメントによると、`ToolError` を raise すれば文がモデルに届くらしい（試していない）。
- 疑問：「第99回のクイズを作って」では、ツールを呼ばずに断ることが何度かあった。99回はないとモデルが先に判断しているように見える。毎回呼ばせたいなら、説明文に「回の有無はツールで確かめる」と書く必要があると思う。

### 発展

- 調べたソフトウェア：Claude Code（普段使っている）
- 調べた日：2026-11-29
- 参照した公式ドキュメント：https://code.claude.com/docs/en/mcp

| 調べること | Claude Code | 演習の `app/mcp_servers.json` |
|---|---|---|
| 設定を書く場所 | `claude mcp add` コマンドで登録する。プロジェクト共有ならプロジェクト直下の `.mcp.json`、自分だけなら `~/.claude.json` に保存される | `app/mcp_servers.json` を手で書く |
| コマンドで起動 | `claude mcp add <名前> -- <コマンド> [引数...]`。JSON では `"command"`、`"args"`、`"env"`（`type` を省くと stdio） | `"command"` と `"args"` |
| URL で接続 | `claude mcp add --transport http <名前> <URL>`。JSON では `"type": "http"`、`"url"`、`"headers"`。SSE は非推奨 | `"url"` だけ（`type` は書かない） |
| 有効になる範囲 | local（既定。今のプロジェクトで自分だけ）、project（`.mcp.json` で共有）、user（自分のすべてのプロジェクト）の3つ | このリポジトリの `mcp_agent.py` だけ |

- 気づき：`"mcpServers"` の下にサーバー名を並べ、`command` と `args` を書く形は演習とほぼ同じ。違いは、URL のときに `type` を書くこと、ヘッダーで認証情報を渡せること、`${VAR}` で環境変数を使えることだった。ツール名は `mcp__サーバー名__ツール名` の形で、演習の `glossary_search_glossary` と同じくサーバー名で区別している。
- `.mcp.json` のサーバーは、使う前に承認を求められる。リポジトリを clone しただけで知らないサーバーが動かないようにするためで、演習の補足にあった「信頼できるサーバーか」の確認と同じ考えだと思う。
