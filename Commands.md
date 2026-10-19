# コマンド

`[[commands]]` は、プラグインが実行できる操作の宣言です。`permissions.process = true` が必要です。

```toml
[[commands]]
id = "reports"
label = "レポートを視聴"
description = "説明"
kind = "task"
run = ["{venvPython}", "zen.py", "reports", "--headless"]
cwd = "."
env = { TOKEN = "{setting.token}" }
stdin = ["{setting.token}"]
exclusive = "browser"
timeout = 3600

[[commands.inputs]]
key = "month"
type = "choice"
label = "対象の月"
options = ["6", "7", "8"]
arg = "--month"
display = "buttons"
```

## 項目

| キー | 必須 | 内容 |
| --- | --- | --- |
| `id` | ○ | `[a-z][a-z0-9_-]{0,31}`。重複不可 |
| `label` | ○ | 128文字まで |
| `description` | | 512文字まで |
| `kind` | | `task`(既定)/ `query` |
| `run` | ○ | argv 配列。先頭が実行ファイル。テンプレート可。シェルは使われない |
| `cwd` | | 相対パス。既定は `[source]` があればソース、無ければプラグインのディレクトリ |
| `stdin` | | 行の配列。順に標準入力へ送って閉じる(各行に改行を付ける)。`secret` を使える |
| `env` | | 環境変数のテーブル。`secret` を使える。32個まで、値は1024文字まで |
| `exclusive` | | 同じ値の `task` は同時に1つだけ実行できる。`task` のみ |
| `timeout` | | 秒(1〜3600)。`query` は既定 60、`task` は無し |

## kind

| kind | 用途 | 動作 |
| --- | --- | --- |
| `task` | 長時間の処理 | バックグラウンドで実行。ログをリアルタイム配信。停止できる。直近1回の状態とログを保持(再起動で消える) |
| `query` | 短時間の取得 | 実行して**標準出力の JSON**を返す。`task` の実行中でも実行できる。進行状況の取得用 |

### task の終了状態

`success` / `failed` / `stopped` / `timeout`(`timeout` は秒数超過で停止)。

- 同じコマンドの二重起動は 409 `command_running`
- 同じ `exclusive` の別コマンドが実行中なら 409 `command_conflict`(例: 同じブラウザプロファイルを使う `login` と `reports`)

### query の出力

- 標準出力全体が JSON であること。そうでなければ最後の空でない行を JSON として試す(最大1MB)
- 失敗(終了コード非0)は 502 `query_failed`、出力が不正なら 502 `query_invalid_output`、時間超過は 504 `query_timeout`
- 同じ `query` の同時実行は 409 `query_running`

## 入力 `[[commands.inputs]]`

実行時にユーザーが指定する値です。UI には入力フォームが生成されます。1コマンド16個まで。

| キー | 必須 | 内容 |
| --- | --- | --- |
| `key` | ○ | `[A-Za-z][A-Za-z0-9_]*`、64文字まで、重複不可 |
| `type` | ○ | `choice` / `string` / `number` / `boolean` |
| `label` | ○ | 128文字まで |
| `description` | | 512文字まで |
| `options` | `choice` で必須 | 文字列の配列(32個まで・重複不可)。`choice` 以外では指定不可 |
| `default` | | 型に合う値。`choice` は `options` 内の値 |
| `required` | | 既定 `false`。必須漏れは 400 `invalid_command_input` |
| `arg` | | 値を引数へ追加する(`--month 9`)。`"-"` で始まり空白なし。`boolean` には使えない |
| `flag` | | `true` のとき引数を追加する(`--dry-run`)。`boolean` のみ |
| `display` | | `choice` のみ。`buttons` / `select`。省略時、選択肢が8個以下ならボタン、超えるとセレクト |

- `arg` も `flag` も無い入力は、`run` などの中で `{input.<key>}` として参照する
- `arg` / `flag` の引数は、`run` の後ろに**入力の宣言順**で追加される
- 未指定の入力は `default` が使われる(`string` は1024文字まで)
- 未知のキー・型違い・選択肢外は 400 `invalid_command_input`

## secret の扱い

- 引数(`run`)・`cwd` では `secret` 設定を使えません
- `stdin` と `env` でだけ使えます
- ログでは秘密の値が `***` に置換されます

## 実行の前提

- セットアップが完了していること(未完了は 409 `setup_required`、実行中は 409 `setup_running`)
- プラグインが有効であること(409 `plugin_disabled`)
- Windows では `.cmd` / `.bat` を直接起動できない。`python` / `node` などの実行ファイルを指定する
- `PYTHONIOENCODING=utf-8` / `PYTHONUNBUFFERED=1` が既定で付与される

## 例: query コマンドと状態パネル

```toml
[[commands]]
id = "progress"
label = "進行状況"
kind = "query"
run = ["{venvPython}", "zen.py", "progress", "--json"]

[[panels]]
id = "progress"
title = "進行状況"
tab = "実行"
type = "status"
query = "progress"
interval = 3
```
