# 第6回 解答

## 宿題

- **取り組んだレベル**　発展（Codex の MCP 設定）
- **調査日**　2026年11月30日

### やったこと

OpenAI の公式ドキュメントを読み、演習の `app/mcp_servers.json` で使う用語集サーバー（`glossary`）と AWS Knowledge MCP サーバー（`aws`）を例に、Codex での設定方法と適用範囲を比較した。Codex CLI 0.169.1 の `codex mcp add --help` で、コマンド起動と URL 接続の両方の登録構文も確認した。

### 結果

| 比較項目 | 第6回の演習 | Codex |
| --- | --- | --- |
| 設定を書く場所と形式 | リポジトリ内の `app/mcp_servers.json`。JSON の `mcpServers` の下にサーバー名を置く。 | ユーザー用の `~/.codex/config.toml` またはプロジェクト内の `.codex/config.toml`。TOML の `[mcp_servers.<サーバー名>]` に書く。 |
| コマンドで起動（STDIO） | `mcpServers.glossary` の `command` に `uv`、`args` に `run`、`python`、`-m`、`app.mcp_server` を指定する。 | `[mcp_servers.glossary]` に同じ `command` と `args` を指定する。CLI では `codex mcp add glossary -- uv run python -m app.mcp_server` で登録できる。 |
| URL で接続（Streamable HTTP） | `mcpServers.aws` の `url` に、起動済みサーバーのエンドポイントを指定する。 | `[mcp_servers.aws]` の `url` に同じエンドポイントを指定する。CLI では `codex mcp add aws --url https://knowledge-mcp.global.api.aws` で登録できる。 |
| 有効になる範囲 | この設定ファイルを読む演習エージェントの実行に適用される。 | ユーザー用の設定は、そのユーザーの Codex がプロジェクトをまたいで読み込む。プロジェクト内の設定は、信頼済みの当該プロジェクトで読み込まれ、ユーザー用の設定より優先される。 |

演習の2台を Codex の `config.toml` に書き直すと、次のようになる。用語集サーバーの起動例は、演習リポジトリのルートを作業ディレクトリにする前提。

```toml
[mcp_servers.glossary]
command = "uv"
args = ["run", "python", "-m", "app.mcp_server"]

[mcp_servers.aws]
url = "https://knowledge-mcp.global.api.aws"
```

`codex mcp get <サーバー名> --json` に `-c` で各設定を一時的に渡したところ、`glossary` は `transport.type` が `stdio`、`aws` は `streamable_http` と表示された。表示された起動コマンドと URL も設定例と一致した。この確認の範囲は設定の読み取りまで。

### 気づき・疑問

設定形式は JSON と TOML で異なるが、MCP クライアントを替えても、同じ起動コマンドや URL を使えると分かった。用語集サーバーは `app.mcp_server` を読み込める作業ディレクトリが必要なので、別のディレクトリからも起動したい場合は、Codex の `cwd` でリポジトリの場所を指定できる。

### 参照した公式ドキュメント

- [OpenAI — Model Context Protocol](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)
- [OpenAI — Config basics](https://learn.chatgpt.com/docs/config-file/config-basic)
