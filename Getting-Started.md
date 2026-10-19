# はじめに

## リポジトリの構成

```
repository.json            パッケージリスト(載っていないプラグインはインストールされない)
plugins/<plugin-id>/
  plugin.toml              メタ情報・権限・設定・アプリ機能の宣言
  front/index.js           front のビルド結果(任意)
  server/index.mjs         server のビルド結果(任意)
  src/                     ソース(任意。ノードは読まない)
```

- ノードが取得するのは**ファイルだけ**です。`node_modules` は使われません。
- `[build]` は現在ノードでは実行されません。**ビルド結果をコミット**してください。
- 宣言だけのプラグインは `plugin.toml` だけで成立します(`front/` `server/` `src/` は不要)。

## repository.json

リポジトリのルートに置く、一覧表示用の最小情報です。詳細(権限・設定など)の正本は各 `plugin.toml` です。

```json
{
  "schema": 1,
  "name": "Spinel Plugins",
  "plugins": [
    {
      "id": "zen-automation",
      "path": "plugins/zen-automation",
      "name": "ZEN Study Automation",
      "description": "ZenStudy-Automation を操作する",
      "version": "0.2.1"
    }
  ]
}
```

| キー | 必須 | 内容 |
| --- | --- | --- |
| `schema` | ○ | `1` 固定 |
| `name` | ○ | リポジトリの表示名(128文字まで) |
| `plugins[].id` | ○ | `plugin.toml` の `id` と一致させる |
| `plugins[].path` | ○ | リポジトリルートからのディレクトリ。実在し、リポジトリ外を指さないこと(symlink 不可) |
| `plugins[].name` | ○ | 128文字まで |
| `plugins[].description` | | 512文字まで |
| `plugins[].version` | ○ | 64文字まで |

1つでも検証に失敗するプラグインがあると、**リポジトリごと**拒否されます。

## 最小のプラグイン

```toml
id = "hello"
name = "Hello"
version = "0.1.0"
description = "最小の宣言だけのプラグイン"
spinel_api = 1

[permissions]
process = true

[[commands]]
id = "hello"
label = "Hello"
kind = "task"
run = ["node", "-e", "console.log('hello')"]

[[panels]]
id = "main"
title = "実行"
type = "actions"
commands = ["hello"]
```

## 追加から有効化までの流れ

1. Spinel の「プラグインの管理」で、ノードにリポジトリの URL を追加する(`https://github.com/owner/repo`。private は SSH 形式 `git@github.com:owner/repo`)
2. ノードがリポジトリを取得し、`repository.json` と各 `plugin.toml` を検証して**無効のまま**保存する
3. プラグインのカードで有効化する。権限の一覧が表示され、同意すると有効になる
4. `[source]` があれば取得、`[[setup]]` があればセットアップが自動で始まる
5. `[front]` や `[[commands]]` / `[[panels]]` があれば、サイドバーにナビ項目が追加される

private なリポジトリは、ノードの SSH 公開鍵を GitHub に登録すれば取得できます。

## 開発の進め方(このリポジトリ)

- `yarn typecheck` で型チェック、`yarn build [plugin-id]` で esbuild のビルド
- ソースを変えたら `yarn build` してから、ビルド結果も一緒にコミットする
- 型 `types/front.d.ts` / `types/server.d.ts` は Spinel 本体の型の写し

次は [plugin.toml リファレンス](Plugin-Toml-Reference) へ。
