# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前： glossary_search_glossary
- STEP 2 の [tool call]： glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'search_phrase': 'Amazon S3 Versioning overview'})
- 気づき・疑問： ツールの引数に着目すると、元の質問よりかなり簡潔になっていることがわかる。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：発展
- やったこと：VS CodeにおけるMCPサーバーの設定方法を調べ、演習との違いを記述した。
- 結果：

  - 設定を書く場所：Workspace直下  `.mcp.json`
  - コマンドで起動する書き方：`type: "stdio"`

    ```json
    {
      "mcpServers": {
        "playwright": {
          "type": "stdio",
          "command": "npx",
          "args": ["-y", "@playwright/mcp@latest"],
          "tools": ["*"]
        }
      }
    }
    ```

  - URLで接続する書き方：`type: "http"`

    ```json
    {
      "mcpServers": {
        "context7": {
          "type": "http",
          "url": "https://mcp.context7.com/mcp",
          "tools": ["*"]
        }
      }
    }
    ```

  - 有効になる範囲：ワークスペース内

- 参照URL：
  - https://code.visualstudio.com/docs/agent-customization/mcp-servers
  - https://code.visualstudio.com/docs/agents/reference/mcp-configuration#_configuration-file
- 調べた日付**：2026/11/29

- 演習との違い：
  演習の mcp_servers.json ではクライアント側が接続方式を判定する一方、vscodeの `.mcp.json`では、
  `type: "stdio"` または `type: "http"` を指定して接続方式を明示する。

- 気づき・疑問：
  接続方式を設定側で明示することで、クライアント側が接続方式を推定する必要がなくなることがわかった。