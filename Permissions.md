# 権限

`[permissions]` に宣言した分だけ、プラグインは機能を使えます。有効化の前にユーザーへ一覧を表示し、同意を取ります。

```toml
[permissions]
routes = true
storage = true
notify = true
process = true
build = false
network = ["https://api.example.com"]
```

## 一覧

| 権限 | できること | 強調表示 |
| --- | --- | --- |
| `routes` | server から `/plugins/<id>/*` にエンドポイントを追加する | |
| `storage` | `ctx.storage` で専用の KV 保存を使う | |
| `notify` | `ctx.notify.publish` でアプリへ通知する | |
| `network` | `ctx.http.fetch` で、列挙したオリジンへ接続する | `"*"`(全許可)のとき |
| `process` | ノード上で外部プロセスを起動する(`ctx.process` と `[[commands]]`) | ○ |
| `build` | `[[setup]]` や `[build]` を実行する | ○ |

`network` は `"*"` か、パスなしのオリジン(`https://api.example.com`)で指定します。

## 宣言から必要になる権限

| 宣言 | 必要な権限 |
| --- | --- |
| `[[commands]]` | `process = true` |
| `[[setup]]` | `build = true` |
| `[build]` | `build = true` |
| `[source]` | `network` に `https://github.com` が**自動で加わる**(書かなくてよい。同意ダイアログに表示される) |

未宣言の機能を使うと `PluginPermissionError` になります。

## 同意と更新

- 有効化では、宣言した権限と**完全一致**した同意だけが受け付けられます(不一致は 400 `permissions_mismatch`)
- バージョンは固定されず、更新で常に最新を取得します。**更新で付与済みの範囲を超える権限が増えたプラグインは、自動的に無効へ戻り、付与も消えます**。再度有効化して同意してください
- 権限が減る・変わらない更新では、有効のまま反映されます
