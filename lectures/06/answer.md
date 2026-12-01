# 第6回 解答

## 演習

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})`
- 気づき・疑問：MCP のツール名にはサーバー名の接頭辞が付くため、サーバーが異なれば同名のツールも区別できることを確認しました。また、説明文や引数スキーマはサーバーが公開した情報がそのままモデルに渡るため、ツールごとの説明を適切に書くことが重要だと分かりました。

## 宿題

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加し、`get_lecture_summary` を MCP のツールとして公開しました。
- 結果：`uv run python -m app.mcp_agent --list-tools` で `glossary_get_lecture_summary` が表示されました。`--trace "第2回では何を学びますか？"` を実行すると、`glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、モデル応答が2回になって要点を回答することを確認しました。`uv run pytest -q` は30件すべて通りました。
- 気づき・疑問：エージェント側の設定やコードを変更せず、サーバー側でツールを公開するだけでエージェントの一覧に追加されたため、MCP サーバーが公開しているツールを起動時に取得する仕組みを確認できました。
