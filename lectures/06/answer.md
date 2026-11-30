# 第6回 解答

## 演習

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
  - aws_aws___search_documentation({'search_phrase': 'What is S3 Versioning', 'topics': ['general']})
- 気づき・疑問：
  - mcp_servers.json に fetch と aws を足しただけで、エージェントのコードを変えずに、モデルに見えるツールが 1 個 → 2 個 → 7 個に増えた。
  - ツールが増えるほど入力トークンも増えた（STEP 2: 715 → STEP 3: 2,230 → STEP 4: 11,301）。ツール定義もコンテキストを消費する。
  - STEP 4 では 1 回目の検索で別トピック（querying-aws-s3）が先頭に返り、モデルが英語の検索語（What is S3 Versioning）で検索し直して回答できた（モデル応答 3 回）。モデルがツールを使って自分で修正する様子を確認できた。

## 宿題

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` を 1 行追加した。
- 結果：
  - `--list-tools` で glossary_get_lecture_summary（引数 lecture: 整数）が増え、ツール数が 7 個 → 8 個になった。
  - `--trace "第2回では何を学びますか？"` で `glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回「ファインチューニングとLoRA」の要点で回答された（モデル応答 2 回、入力 5,942 トークン）。
- 気づき・疑問：
  - 公開に必要なコードは 1 行だけで、エージェント側は無変更だった。ツールの説明はサーバー側の関数の docstring と型ヒントから作られ、モデルはその説明文を見て、「第2回では何を学びますか？」に glossary_search_glossary ではなく get_lecture_summary を選んだ。
  - 疑問：説明文が似たツールが複数あるとき、モデルはどう使い分けるのか。
