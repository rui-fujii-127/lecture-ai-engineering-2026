# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
  app.agent: search_materials
  app.mcp_agent: glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
(参考)　fetch_fetch({'url': 'https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/Versioning.html'})
- 気づき・疑問：step 3 で、fetch_fetch を追加する前に同じコマンドを実行させたところ、search_glossary を実行した上でもっともらしい答えを返してきた。自分はその回答が正しいかどうかわからず、うまく動作しているかどうかの確認はこういう局面でも簡単ではないと感じた。
step 4 では、aws を書き加えるまえに実行させると、fetch を使った上で、Amazon S3の説明ページに辿り着き、正しい答えを生成していた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：MCP サーバーに、get_lecture_summary ツール、make_quiz ツールを追加した。
app/mcp_server.py に、
server.tool()(tools.get_lecture_summary)
server.tool()(tools.make_quiz)
を追記した。
- 結果：
[tool call]:  glossary_get_lecture_summary({'lecture': 2})
[tool call]:  glossary_make_quiz({'lecture': 2})
- 気づき・疑問： MCP サーバーは第三者の環境というイメージがあったが、自分で作って自分で公開することもできるというのが不思議な感覚だった。
