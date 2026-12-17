# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：

  - [search_materials]
    第1〜3回の本講義資料を検索し、関連ページの本文・タイトル・ページ番号を返す。
  - [glossary_search_glossary]

    講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。

    AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
    答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
    引数: {"query": {"title": "Query", "type": "string"}}
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})
- 気づき・疑問：MCP サーバーをjsonの設定から少し追加するだけで、追加の接続先をモジュールみたいに簡単に追加でき使い道の幅の広さをうかがえた

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：CodexとGoogle DriveのMCPサーバーの接続について
- 結果：
  - codexの場合設定ファイルは.jsonではなく`~/.codex/config.toml`で管理される
  - Google Cloud側でのOAuth設定をする必要がある

    1. Google Cloudプロジェクトを作成
    2. Google Drive APIを有効化
    3. Drive MCP APIを有効化
    4. OAuth 2.0クライアントIDを作成
    5. AIエージェント用のクライアント設定を有効化
    6. OAuthスコープを設定

    (AI草案/公式ドキュメント引用)
  - しかし実際は設定手順が煩雑なため**プラグイン**で接続される
- 気づき・疑問：

MCPはtoolの直接の書き足しよりは簡単であったが実際はさらに使いやすいプラグインが幅広く採用されているとのことでそちらの仕様が疑問点として残った

* [Google Drive MCPサーバーの構成（日本語）](https://developers.google.com/workspace/drive/api/guides/configure-mcp-server?hl=ja&utm_source=chatgpt.com)
* [Google Drive MCPツールリファレンス](https://developers.google.com/workspace/drive/api/reference/mcp?utm_source=chatgpt.com)
* [Codex MCP設定ドキュメント](https://learn.chatgpt.com/docs/extend/mcp?utm_source=chatgpt.com)
