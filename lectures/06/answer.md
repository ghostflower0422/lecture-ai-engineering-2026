# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：search_materials
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：glossary_search_glossary({'query': 'MCP'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning'})
- 気づき・疑問：mcp_servers.jsonにサーバーの設定を追加するだけで、自作のMCPサーバーだけでなく、fetchやAWS Knowledge MCPのような外部サーバーもエージェントから利用できることが分かった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：app/mcp_server.py にserver.tool()(tools.get_lecture_summary)を追加し、MCPツールとして公開した。
- 結果：ツール一覧に追加されたことを確認した。
  「第2回では何を学びますか？」という質問でツールが呼ばれ、pytestも成功した。
- 気づき・疑問：エージェント側のファイルを変更しなくても、MCPサーバーにツールを追加すると利用できることが分かった。
