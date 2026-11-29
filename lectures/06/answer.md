# 第6回 解答

## 演習

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：
  - `aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})`
  - `aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Versioning what is Amazon S3 versioning'})`
- 気づき・疑問：
  MCPを利用することで、エージェント本体を変更せず、設定ファイルへの追記だけで外部のツールを利用できることを確認した。また、commandによるローカル起動とURLによるリモート接続の違いを理解した。AWSの検索では、モデルが検索語を変更して再検索する動作も確認できた。

## 宿題

- 取り組んだレベル：基礎
- やったこと：
  `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` の1行を追加した。宿題ではエージェント本体や接続設定を変更せず、新しいツールの認識と呼び出しを確認した。
- 結果：
  モデルに見えているツールが7個から8個に増加した。「第2回では何を学びますか？」という質問に対して、`glossary_get_lecture_summary({'lecture': 2})` が呼び出され、ファインチューニングとLoRAに関する回答が得られた。`uv run pytest -q` の実行結果は `25 passed in 5.60s` であり、すべてのテストに合格した。
- 気づき・疑問：
  MCPサーバー側でツールを公開するだけで、エージェントが新しいツールを認識し、質問に応じて適切なツールを選択できることを確認した。ツールの提供側と利用側を分離することで、機能追加や保守が容易になり、複数のエージェントから共通のツールを利用できる点が有用だと感じた。