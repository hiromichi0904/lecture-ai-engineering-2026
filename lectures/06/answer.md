# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：
  ```text
  [tool call]   glossary_search_glossary({'query': '3レベル'})
  ```
- STEP 3 の [tool call]：
  ```text
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  ```
- STEP 4 の [tool call]：
  ```text
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 Versioningoverview'})
  ```
- 気づき・疑問：`app/mcp_servers.json` に `fetch` を追加すると、モデルに見えるツールが1件から2件に増えた。さらに `aws` を追加すると、AWSのツールが5件加わり、合計7件になった。起動ログから、`fetch` は `uvx` で Codespaces 内に起動し、`aws` は外部のMCPサーバーにURLで接続することを確認した。STEP 2〜4 はいずれもモデル応答が2回で、1回目にモデルがツールと引数を決め、2回目にツールの戻り値を使って回答した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 & 実装
- やったこと：ツール get_lecture_summary を mcp_server に追加（基礎）、make_quiz を追加し範囲外の質問エージェントに答えさせた（実装）
- 結果：二つの関数を mcp_server に登録し読み出すことができた。
- 気づき・疑問：例外処理等を行う際に、terminal 上の出力と LLM が受け取る文章が異なることがあるため、エージェントが受け取った内容を確認することが必要。
