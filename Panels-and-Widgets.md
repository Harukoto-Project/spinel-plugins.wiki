# パネルとウィジェット

`[[panels]]` は、プラグイン専用ページに表示する画面部品の宣言です。

```toml
[[panels]]
id = "reports"
title = "レポート視聴"
description = "説明"
tab = "実行"
type = "actions"
commands = ["reports"]
```

## 共通の項目

| キー | 必須 | 内容 |
| --- | --- | --- |
| `id` | ○ | `[a-z][a-z0-9_-]{0,31}`。重複不可 |
| `title` | ○ | 64文字まで |
| `description` | | 512文字まで |
| `tab` | | 32文字まで。**同じ `tab` のパネルは1つのタブに縦に並ぶ**。省略時は「メイン」 |
| `type` | ○ | `actions` / `console` / `status` |

## タブ

- `[source]` か `[[setup]]` があると、先頭に「セットアップ」タブが自動で付く
- 続けて `tab` ごとにタブが作られる(宣言順)
- 初期表示は、セットアップ未完了ならセットアップ、完了済みなら最初のパネルのタブ

## actions

コマンドの入力フォーム + 実行 / 停止 + 状態バッジ。

| キー | 必須 | 内容 |
| --- | --- | --- |
| `commands` | ○ | `task` コマンドの ID の配列(16個まで) |
| `settings` | | このパネルに出す設定のキー(`[[settings]]` に存在すること)。保存は通常の設定 API |

セットアップが未完了の間は、実行できません。

## console

`task` のログをリアルタイムに表示します(1秒間隔のポーリング。最新2000行。最下部にいる間だけ最新へ自動追従。ANSI エスケープは除去)。

| キー | 必須 | 内容 |
| --- | --- | --- |
| `commands` | ○ | `task` コマンドの ID の配列。複数ならセレクトで切り替え、実行中のものを優先表示 |

## status

`query` コマンドを定期的に実行し、結果をウィジェットで表示します。

| キー | 必須 | 内容 |
| --- | --- | --- |
| `query` | ○ | `query` コマンドの ID |
| `interval` | | 更新間隔(秒)。0〜3600 の整数。`0` は手動更新(開いたとき1回 + 「更新」ボタン)。省略は `0` |
| `[[panels.widgets]]` | ○ | 1〜24個 |

- セットアップ未完了の間は実行しない
- 取得に失敗しても前回のデータは残る

## ウィジェット

`[[panels.widgets]]` を `status` パネルの直後に書きます。

| 共通 | 内容 |
| --- | --- |
| `type` | `progress` / `stat` / `text` / `badge` / `table` |
| `label` | 表示名(64文字まで。任意) |

`progress` と `table` は全幅、それ以外はグリッドで並びます。

### 値の指定方法

`query` が返した JSON に対して指定します。

| 種類 | 書き方 | 使う項目 |
| --- | --- | --- |
| **パス** | `summary.videos.percent` / `months[0].title` / `months[*].subjects[*]` | `progress.value` / `badge.value` / `table.rows` |
| **テンプレート** | `{path}` または `{path\|format}`、文字列と混在可(`{done} / {total}`) | `stat.value` / `text.value` / `progress.detail` / `table.columns[].value` |

- パスの形式: `[A-Za-z_][\w-]*` を `.` でつなぎ、`[0]` / `[*]` で配列を指す。256文字まで
- テンプレートは512文字まで
- `table.columns[].value` のパスは**行からの相対**
- `rows` が配列1つに解決された場合は展開される
- 値が無いときは「—」を表示

### 書式 `{path|format}`

| format | 意味 | 例 |
| --- | --- | --- |
| `duration` | **秒**を時間表記に | `1時間23分` / `4分5秒` / `5秒` |
| `percent` | パーセント | `12.3%` |
| `number` | 桁区切り | `12,345` |
| `datetime` | 日時。数値は 1e12 未満なら秒・以上ならミリ秒。文字列は `Date` で解釈 | |

### progress

| キー | 必須 | 内容 |
| --- | --- | --- |
| `value` | ○ | パス。0〜100 |
| `detail` | | テンプレート |

### stat / text

| キー | 必須 | 内容 |
| --- | --- | --- |
| `value` | ○ | テンプレート |

### badge

| キー | 必須 | 内容 |
| --- | --- | --- |
| `value` | ○ | パス(値は文字列) |
| `labels` | | 値 → 表示名のテーブル(32個まで) |
| `tones` | | 値 → tone のテーブル。`neutral` / `info` / `success` / `warning` / `danger` |

```toml
[[panels.widgets]]
type = "badge"
label = "状態"
value = "status"
labels = { running = "実行中", finished = "完了" }
tones = { running = "info", finished = "success" }
```

### table

| キー | 必須 | 内容 |
| --- | --- | --- |
| `rows` | ○ | パス(配列) |
| `columns` | ○ | `[{ label, value }]`。1〜12列。`label` は64文字まで、`value` はテンプレート |
| `empty` | | 行が無いときの表示(128文字まで) |
| `max_rows` | | 1〜1000 |

```toml
[[panels.widgets]]
type = "table"
label = "月ごと"
rows = "months"
empty = "履歴がありません"
columns = [
  { label = "月", value = "{title}" },
  { label = "進捗", value = "{stats.percent|percent}" },
]
```

## 検証

- `actions` / `console` が参照するコマンドは `task`、`status` の `query` は `query` であること(実在と種類を検証)
- `settings` のキーは `[[settings]]` に存在すること
- ID の重複・上限超過は `invalid_plugin_manifest`
