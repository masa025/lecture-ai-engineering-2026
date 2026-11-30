# 第6回 解答

## 演習

- `--list-tools` で見えたツール名と、第3回（`--mcp` なし）との違い：
  - `--mcp` なし（関数を直接登録）：3 個。`search_glossary`、`get_lecture_summary`、`make_quiz`（第3回で作ったもの）。
  - `--mcp` あり（演習3の前）：1 個だけ。`glossary_search_glossary`。サーバー名 `glossary` が接頭辞として付き、説明文と引数は `app/tools.py` の docstring・型ヒントそのもの。
  - 演習3で `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行追加した後：2 個。`glossary_search_glossary` と `glossary_get_lecture_summary`（引数 `lecture: integer`）。`uv run pytest -q` は 15 passed。
- `--mcp --trace` で見えたツール呼び出し（ツール名と引数）と、`requests` の回数：
  - 「AIE2026の講座の宿題にある「3レベル」とは何ですか？」→ `glossary_search_glossary`（`{'query': '3レベル'}`）を1回呼び出し。用語集の「宿題の3レベル」の定義をもとに、基礎・実装・発展の説明が返った。`requests` は2。
  - 「第2回では何を学びますか？」（演習3の確認用）→ `glossary_get_lecture_summary`（`{'lecture': 2}`）を1回呼び出し。第2回の要点が返った。`requests` は2。
- MCP サーバーに公開したツールと、その説明文：
  - `search_glossary`（用語集から用語を検索し、定義と、どの回で扱うかを返す）と `get_lecture_summary`（指定した回の講義の要点を返す）。どちらも `app/tools.py` の関数をそのまま公開している。
- fetch サーバーを足したときのツール呼び出し（ツール名と引数）：
  - `app/mcp_servers.json` に `fetch`（`uvx mcp-server-fetch`）を追加し、`--mcp --list-tools` で `fetch_fetch` が増えて合計3個見えることを確認した。
  - 確認用の質問「https://modelcontextprotocol.io/ の冒頭を日本語で3行に要約して」では `fetch_fetch` が呼ばれたが、リダイレクト先（/introduction）への接続エラーで取得は失敗した。
  - 「https://example.com/ の冒頭を日本語で3行に要約して」では `fetch_fetch`（`{'url': 'https://example.com/'}`）を1回呼び出し、内容を取得して3行の要約が返った。`requests` は2。

## 宿題

- 取り組んだレベル：基礎
- やったこと：
  - `uv run python -m app.mcp_server --http` でサーバーを別プロセスとして起動し、設定ファイルの `glossary` を `{"url": "http://127.0.0.1:8000/mcp"}` に替えて `--mcp --list-tools` を試した。
  - あわせて `search_glossary` の docstring の1行目を一時的に書き換え、`--list-tools` の表示がどう変わるか比べた（変更後に元へ戻した）。
- 結果：
  - stdio：エージェントがサーバーをサブプロセスとして起動する。ポートは使わず、エージェントが終わればサーバーも終わる。`--mcp --list-tools` でツール2個（`glossary_search_glossary`、`glossary_get_lecture_summary`）が見えた。
  - Streamable HTTP：サーバーを先に別途起動しておく必要がある。`uv run python -m app.mcp_server --http` で Uvicorn が `127.0.0.1:8000` で待ち受け、エージェント終了後もプロセスは残る。HTTP 経由でも `--mcp --list-tools` で stdio と同じツールが見えることを確認した（fetch を含め3個）。なお、サーバーを止めた状態で実行すると接続エラーになることも実際に確認した。
  - docstring：1行目の文言を変えると `--list-tools` の説明文がそのまま変わった。モデルに見える説明文は docstring そのものなので、書き換えればモデルの呼び方が変わる。
- 気づき・疑問：
  - 同じ関数でも、直接登録と MCP 経由ではモデルに見える名前が変わる（`glossary_` の接頭辞）。複数サーバーの同名ツールを区別するための仕組みだと分かった。
  - HTTP にするとサーバーの起動・停止を自分で管理する必要があり、常駐させる運用になる。stdio は手軽だが、クライアントごとに毎回起動される。
  - 外部ツール（fetch）は設定1つで足せる反面、初回ダウンロードと、モデルが決めた URL へ実際にアクセスすることの把握が必要。どこへ何を送るツールかを確認してから足すのが基本。サイトによってはリダイレクト先への接続が失敗することもある。
