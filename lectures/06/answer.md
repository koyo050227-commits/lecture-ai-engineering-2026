# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：MCP サーバーのツールは「サーバー名_ツール名」（glossary_search_glossary）という名前でモデルに渡り、名前・説明文・引数の形は第5回までのツールと同じだった

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行追加した。エージェント側（app/mcp_servers.json、app/mcp_agent.py）は変更しておらず、git status で変更が app/mcp_server.py だけであることを確認した
- 結果：
  - `uv run python -m app.mcp_agent --list-tools` で「モデルに見えているツール: 2 個」となり、glossary_get_lecture_summary（引数: {"lecture": {"title": "Lecture", "type": "integer"}}）が増えた
  - 「第2回では何を学びますか？」の trace：`[tool call]   glossary_get_lecture_summary({'lecture': 2})`、`[usage] 入力 1,274 tokens / 出力 203 tokens / モデル応答 2 回`
  - 回答は「ファインチューニングとLoRA」で、講義の要点（SFT、PEFT と LoRA、QLoRA、Colab での演習）に沿った内容だった
  - `uv run pytest -q`：21 passed
- 気づき・疑問：
  - エージェントは起動のたびにサーバーへツール一覧を問い合わせるので、サーバー側を1行変えるだけで、エージェント側を変えずに新しいツールが使えた
  - 質問の「第2回」から、モデルが引数 lecture=2（整数）を自分で決めていた。どのツールを使い、引数をどう決めるかは、説明文と引数の型に頼っていると感じた
  - 疑問：ツールが増えて説明文が似てくると、モデルが間違ったツールを選ぶことはあるのか
