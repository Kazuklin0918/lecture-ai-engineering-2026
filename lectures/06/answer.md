# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を1行足した。エージェント側のファイルは変えていない。Codespacesの無料枠が切れていたため、Windowsの手元のPC(Python 3.14.5)で確認した。
- 結果：
  - `git status` で、変更が `app/mcp_server.py` だけであることを確認した(answer.mdを書く前)。
  - `--list-tools` でツールが2個表示され、`glossary_get_lecture_summary` が入っていた。
  - `--trace` を付けて「第2回では何を学びますか？」と質問すると、`[tool call] glossary_get_lecture_summary({'lecture': 2})` と表示された。`[tool return]` で第2回の要点が返り、「ファインチューニングとLoRA」を学ぶという回答が出た(モデル応答2回、入力1,264 / 出力216トークン)。
  - 最初の `uv run pytest -q` は 13 passed, 8 errors。8件とも、pytestの一時フォルダを開けない PermissionError だった。`--basetemp` で別の一時フォルダを指定すると 21 passed, 1 warning になった。
- 気づき・疑問：サーバー側に1行足しただけで、エージェント側を変えなくてもツールが増え、質問に合わせて呼ばれた。ツールを足す場所と使う場所が分かれているのが便利だと思った。
