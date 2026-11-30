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

- 取り組んだレベル：基礎 + 実装
- やったこと：
  - 基礎：`app/mcp_server.py` の TODO の位置に `server.tool()(tools.get_lecture_summary)` を1行足した。エージェント側（`app/mcp_agent.py`、`app/mcp_servers.json`）は変更していない
  - 実装：`app/tools.py` に `make_quiz(lecture: int)` を新しく作り、`server.tool()(tools.make_quiz)` で公開した。`lecture` が用語集にない回（例：99）のときは、例外ではなく「第99回の用語はありません。lecture には次のいずれかを指定してください: 1, 2, 3, 4, 6」という文を返す。`tests/test_tools.py` に正常系と範囲外のテストを足した
- 結果：
  - `uv run python -m app.mcp_agent --list-tools` に `glossary_search_glossary`・`glossary_get_lecture_summary`・`glossary_make_quiz` が並んだ（エージェント側は無変更）
  - `uv run pytest -q` は 24 件すべて成功
  - LLM を使わず（`FunctionModel` でツール呼び出しを固定して）、MCP 経由で次の流れを確かめた：
    - `[tool call] glossary_get_lecture_summary({'lecture': 2})` → 第2回の要点の本文が戻った
    - `[tool call] glossary_make_quiz({'lecture': 2})` → `{"question": "「過学習」の意味は？", "answer": ...}`
    - `[tool call] glossary_make_quiz({'lecture': 99})` → `第99回の用語はありません。lecture には次のいずれかを指定してください: 1, 2, 3, 4, 6` が、ツール結果（ToolReturnPart）としてそのままモデルに渡った
  - 実際の LLM（ローカルの swift-1.5-27b）でも `--trace` で確認した：
    - 「第2回では何を学びますか？」→ `[tool call] glossary_get_lecture_summary({"lecture":2})` が呼ばれ、要点をまとめて答えた
    - 「第99回の確認問題を出して」→ `[tool call] glossary_make_quiz({"lecture":99})` が呼ばれ、範囲外メッセージを読んだモデルが「第99回はありません。第1・2・3・4・6回なら出題できます。どの回にしますか？」と答えた
- 気づき・疑問：
  - 範囲外の引数は、エラーにせず「次のいずれかを指定してください」と選択肢まで返すと、モデルが次の呼び出しで直せる。結果は文字列としてモデルに届くので、ツールの返り値が事実上モデルへのメッセージになる
  - 用語集の回は 1, 2, 3, 4, 6 で第5回がない。`1〜N` の連続を仮定せず、データから使える回を求めた
  - 範囲外のメッセージを読んだモデルは、勝手に別の回で呼び直さず、使える回を示してユーザーに聞き返した。選択肢を書いておいたことで、この聞き返しができたと思う
