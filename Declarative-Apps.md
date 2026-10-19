# アプリ機能の概要(宣言的)

外部の CLI や自動化ツールを、コードを書かずに `plugin.toml` の宣言だけで Spinel から操作できます。UI は宣言を Spinel 本体が描画します。

有効なプラグインごとに専用ページ(サイドバーの「プラグイン」グループ)が追加され、タブでパネルが並びます。`[source]` か `[[setup]]` があると、先頭に「セットアップ」タブが自動で付きます。

流れ:

```
[source]   ソースを GitHub から取得
[[setup]]  初回セットアップ(venv 作成・依存インストールなど)を上から順に実行
[[commands]] 実行できるコマンド(task = 長時間 / query = 短時間で JSON を返す)
[[panels]] 画面(actions = 実行フォーム / console = ログ / status = 進行状況)
```

## `[source]`

```toml
[source]
repo = "owner/name"
ref = "main"
```

| キー | 必須 | 内容 |
| --- | --- | --- |
| `repo` | ○ | `owner/name`(GitHub のみ) |
| `ref` | | ブランチ・タグ。省略時は default ブランチ |

- 取得先は `DATA_DIR/plugins/sources/<pluginId>/`
- 初回は https で clone し、失敗(`repository_fetch_failed`)したら**ノードの SSH 鍵**で試します。private でも public でも `repo = "owner/name"` だけでよく、成功した方式を記録して更新でも使います
- 更新は入れ替えではなく `git fetch` + `reset --hard`。`.venv` や `data/` など取得物に含まれない作業ファイルは残ります
- `[source]` があると `network` に `https://github.com` が自動で加わります

## `[vars]`

コマンドで `{name}` として使う変数です。OS ごとに上書きできます。

```toml
[vars]
python = "python3"

[vars.windows]
python = "python"
```

- 値の中で参照できるのは `{source}` / `{plugin}` / `{data}` だけ
- OS は `windows` / `linux` / `darwin`。**全 OS で値が揃っている**ことが検証されます
- 変数名は `[A-Za-z][A-Za-z0-9_]*`、32個まで

## プレースホルダー

| 記法 | 内容 |
| --- | --- |
| `{source}` | 取得したソースのディレクトリ。`[source]` が無いと使えない |
| `{plugin}` | リポジトリ内のプラグインのディレクトリ |
| `{data}` | プラグイン専用のデータディレクトリ(自動作成) |
| `{<var名>}` | `[vars]` の値 |
| `{setting.<key>}` | `[[settings]]` の値。未設定は空文字 |
| `{input.<key>}` | そのコマンドの入力(`[[commands]]` のみ) |
| `{{` `}}` | 波括弧そのもの |

- 展開は1パスで、展開後の値は再展開されません
- 未定義のプレースホルダーは検証エラー
- **`secret` 型の設定は、`stdin` と `env` でだけ使えます**(`run` / `cwd` / 設定の他の場所では検証エラー)

## `[[setup]]`

初回セットアップです。上から順に実行し、1手順でも失敗するとそこで止まります。

```toml
[[setup]]
id = "venv"
label = "Python の仮想環境を作成"
run = ["python", "-m", "venv", ".venv"]
skip_if_exists = ".venv"
timeout = 600
```

| キー | 必須 | 内容 |
| --- | --- | --- |
| `id` | ○ | `[a-z][a-z0-9_-]{0,31}`。重複不可 |
| `label` | ○ | 128文字まで |
| `run` | ○ | argv 配列。テンプレート可。シェルは使われない |
| `cwd` | | 相対パス。既定は `[source]` があればソース、無ければプラグインのディレクトリ。外に出る指定は不可 |
| `skip_if_exists` | | **その手順の `cwd` からの相対**パスがあれば飛ばす(`skipped`) |
| `timeout` | | 秒。1〜3600。既定 1800 |

- `[[setup]]` には `permissions.build = true` が必要です
- 完了(`success` / `skipped`)した手順だけ保存され、有効化時に未完了の手順だけ実行されます
- 手順の中身を変えたときは、セットアップタブの「セットアップを再実行」(全手順をやり直す)
- ログは手順ごとに最新2000行(再起動で消える)

### 実行ファイルの注意

シェルを介さず直接起動します(`shell: false`)。Windows では `yarn` などの `.cmd` / `.bat` や、`echo` のようなシェル組み込みは起動できません。`python` / `node` などの実行ファイルを指定してください。

## ホストが提供する画面

- **セットアップタブ**: ソースの状態(リポジトリ・ブランチ・取得方式・コミット・取得日時)、各手順の状態とログ、「ソース更新」「セットアップを再実行」
- セットアップが完了するまで、コマンドは実行できません(409 `setup_required`)

次は [コマンド](Commands) と [パネルとウィジェット](Panels-and-Widgets)。
