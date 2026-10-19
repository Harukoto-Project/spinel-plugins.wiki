# 設定

`[[settings]]` を宣言すると、「プラグインの管理」に設定フォームが自動生成されます。値はノードに保存されます。

```toml
[[settings]]
key = "projectPath"
type = "path"
label = "プロジェクトのパス"
description = "任意の説明"
default = "~/Documents/project"
required = true
```

## 項目

| キー | 必須 | 内容 |
| --- | --- | --- |
| `key` | ○ | `[A-Za-z][A-Za-z0-9_]*`、64文字まで、重複不可 |
| `type` | ○ | `string` / `number` / `boolean` / `secret` / `path` / `select` |
| `label` | ○ | 128文字まで |
| `description` | | 512文字まで |
| `default` | | 型に合う値。`secret` には指定できない。`select` は `options` 内の値 |
| `required` | | 既定 `false`。未設定だとカードに警告が出る(保存時には検査しない) |
| `options` | `select` で必須 | 文字列の配列。`select` 以外では指定不可 |

## 型

| 型 | 内容 |
| --- | --- |
| `string` | 文字列。空にすると既定値へ戻る |
| `number` | 数値 |
| `boolean` | スイッチ |
| `secret` | ノードにだけ保存し、画面には再表示しない。設定済みなら「削除」で消せる |
| `path` | ファイルパス。`~` は展開される |
| `select` | 選択式 |

## 値の取得

| 場所 | 方法 |
| --- | --- |
| server | `await ctx.settings.get()`(`secret` も含む) |
| front | `await host.settings.get()`(`secret` は含まない) |
| 宣言(コマンドなど) | `{setting.<key>}` プレースホルダー → [アプリ機能の概要](Declarative-Apps) |

値の優先順位は「保存値 → `default`」です。

## secret の扱い

- `secret` はクライアントに返しません(設定済みかどうかだけが分かります)
- 宣言では、`{setting.<secretキー>}` を使えるのは `[[commands]]` の `stdin` と `env` だけです(引数に入れるとプロセス一覧に出るため)
- コンソールのログでは、秘密の値は `***` に置き換えられます
