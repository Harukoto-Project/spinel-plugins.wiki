# plugin.toml リファレンス

プラグインのディレクトリ直下に置く、メタ情報・権限・設定・アプリ機能の宣言ファイルです。未知のキーは無視されます(前方互換)。

## 全体像

```toml
id = "my-plugin"
name = "My Plugin"
version = "0.1.0"
description = "説明"
spinel_api = 1

[server]
entry = "server/index.mjs"

[front]
entry = "front/index.js"

[build]
command = "yarn build"

[permissions]
routes = true
storage = true
notify = true
process = true
build = false
network = ["https://api.example.com"]

[[settings]]
key = "token"
type = "secret"
label = "API トークン"

[source]
repo = "owner/name"

[vars]
name = "value"

[[setup]]
id = "deps"
label = "依存をインストール"
run = ["python", "-m", "pip", "install", "-r", "requirements.txt"]

[[commands]]
id = "run"
label = "実行"
run = ["python", "main.py"]

[[panels]]
id = "main"
title = "実行"
type = "actions"
commands = ["run"]
```

## トップレベル

| キー | 必須 | 内容 |
| --- | --- | --- |
| `id` | ○ | ノード内で一意。`[a-z0-9]` とハイフン(先頭末尾・連続ハイフン不可)、64文字まで。別リポジトリと衝突したら後から追加した方を拒否(409 `plugin_id_conflict`) |
| `name` | ○ | 表示名。128文字まで |
| `version` | ○ | 表示用の文字列。64文字まで |
| `description` | | 512文字まで |
| `spinel_api` | ○ | 対応する Spinel のプラグイン API のバージョン。現在は `1` のみ。非対応だと `unsupported_spinel_api` で拒否 |

`[server]` / `[front]` / `[[commands]]` / `[[panels]]` のどれか(または `[source]` / `[[setup]]`)が必要です。

## `[server]` / `[front]`

| キー | 内容 |
| --- | --- |
| `entry` | エントリーファイル。`server/` または `front/` 配下の `.js` / `.mjs`。`/` 区切りの相対パスのみ(`..` 不可)。ファイルが実在し、リポジトリ外を指さないこと |

- `[server]`: default export は `(ctx: PluginContext) => void | { deactivate?() }` → [server API](Server-API)
- `[front]`: default export は `(host: HostApi) => void | { deactivate?() }` → [front API](Front-API)

## `[build]`

| キー | 内容 |
| --- | --- |
| `command` | ビルドコマンド(1024文字まで)。**`permissions.build = true` が必要** |

現在、ノードは `[build]` を実行しません。ビルド結果をコミットしてください。

## `[permissions]`

有効化の前にユーザーへ表示して同意を取ります。詳細は [権限](Permissions)。

| キー | 型 | 内容 |
| --- | --- | --- |
| `routes` | boolean | `/plugins/<id>/*` にエンドポイントを追加 |
| `storage` | boolean | プラグイン専用の KV 保存 |
| `notify` | boolean | アプリへの通知 |
| `process` | boolean | ノード上で外部プロセスを起動(`[[commands]]` に必要) |
| `build` | boolean | ビルド・セットアップの実行(`[build]` / `[[setup]]` に必要) |
| `network` | 配列 | `fetch` を許可するオリジン。`"*"` は全許可 |

## `[[settings]]`

詳細は [設定](Settings)。

## アプリ機能

`[source]` / `[vars]` / `[[setup]]` / `[[commands]]` / `[[panels]]` は [アプリ機能の概要](Declarative-Apps) を参照してください。

## 検証と上限

検証に失敗すると 400 `invalid_plugin_manifest` になり、リポジトリごと拒否されます。

| 項目 | 上限・形式 |
| --- | --- |
| `[[settings]]` の `key` | `[A-Za-z][A-Za-z0-9_]*`、64文字まで、重複不可 |
| `[[settings]]` の `label` / `description` | 128 / 512文字まで |
| `[[setup]]` | 16個まで |
| `[[commands]]` | 32個まで |
| `[[commands.inputs]]` | 1コマンドあたり16個まで |
| `choice` の `options` | 32個まで、重複不可 |
| `env` | 32個まで |
| `stdin` / `run` の要素 | 64個まで、各1024文字まで |
| `[[panels]]` | 32個まで |
| パネルの `commands` / `settings` | 16個まで、重複不可 |
| `[[panels.widgets]]` | 1〜24個 |
| `table` の列 | 1〜12個 |
| `badge` の `labels` / `tones` | 32個まで |
| `[vars]` | 32個まで |
| `timeout` | 1〜3600 の整数(秒) |
| `interval` | 0〜3600 の整数(秒) |
| コマンド・パネル・セットアップ手順の ID | `[a-z][a-z0-9_-]{0,31}` |
