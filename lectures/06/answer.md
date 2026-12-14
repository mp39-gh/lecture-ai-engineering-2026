# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
app/mcp_server.py の TODO の下に server.tool()(tools.get_lecture_summary) を追加した。
- 結果：
uv run python -m app.mcp_agent --list-tools を実行し、glossary_get_lecture_summary が公開されていることを確認した。
uv run python -m app.mcp_agent --trace "第2回では何を学びますか？" を実行し、glossary_get_lecture_summary が呼び出され、第2回の講義の要点が取得できることを確認した。
uv run pytest -q を実行し、全28件のテストがいずれも成功した。
- 気づき・疑問：
MCPサーバー側にツールを追加するだけで、エージェント側のコードを変更せずに新しいツールを利用できることが分かった。