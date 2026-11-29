# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：
[tool call]   glossary_search_glossary({'query': '3レベル'})
[tool return] glossary_search_glossary -> [{"term": "宿題の3レベル", "lecture": 1, "definition": "AIE2026の宿題の構成。「基礎（講義内容の確認）」「実装（自分でコードを書く）」「発展（調査や試行）」の3段階があり、どれか1つに取り組…
[usage] 入力 715 tokens / 出力 146 tokens / モデル応答 2 回
- STEP 3 の [tool call]：
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
[tool return] fetch_fetch -> Contents of https://modelcontextprotocol.io/:
> ## Documentation Index
> Fetch the complete documentation index at: http…
[usage] 入力 2,230 tokens / 出力 104 tokens / モデル応答 2 回
- STEP 4 の [tool call]：
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'querying-aws-s3', 'skill_description': 'Queries S3 object metadata, …
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets overview'})
[tool return] aws_aws___search_documentation -> {'content': {'result': [{'rank_order': 1, 'title': 'What is Amazon S3?', 'context': '### S3 Versioning\n\nYou can use S3…
[tool call]   glossary_search_glossary({'query': 'S3'})
[tool return] glossary_search_glossary -> 用語集に「S3」は見つかりませんでした。…
[usage] 入力 15,959 tokens / 出力 190 tokens / モデル応答 4 回
- 気づき・疑問：外部で動くサーバーに接続する際には、mcp_servers.jsonファイルにリンク等1行書き足すだけで容易に設定できる一方、手元でソースコードを管理しているわけではないため、アクセス先のツールが信頼できるものであるかをよく確かめてから利用すべきだと学んだ。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：server.tool()(tools.get_lecture_summary)を書き足して、「第2回では何を学びますか？」と質問した。
- 結果：適切に公開したツールが呼び出され、正しく回答された。
--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA
[usage] 入力 5,944 tokens / 出力 205 tokens / モデル応答 2 回
- 気づき・疑問：質問したときに、その都度適切なツールを呼び出して回答できており、すごいと思った。使用するツールを適切に判断する仕組みについてより深く知りたいと感じた。
