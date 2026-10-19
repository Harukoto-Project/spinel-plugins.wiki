# server API(ノード側のコード)

`[server]` の `entry` に置くビルド済み ESM は、ノードのプロセス内で動的 `import` されます。本体には `PluginContext`(`ctx`)経由でしか触れません。

```ts
import type { PluginContext } from '@spinel/server';

export default function activate(ctx: PluginContext) {
  ctx.routes.get('/status', async () => ({ ok: true }));

  return {
    deactivate() {},
  };
}
```

- default export は `(ctx: PluginContext) => void | { deactivate?() } | Promise<…>`
- Node.js 22 の ESM(`.mjs`)として**1ファイルにバンドル**する。Node の組み込みモジュール(`node:path` など)は使える
- `activate` は30秒でタイムアウト。失敗するとプラグインは `error` 状態になり、他のプラグインには影響しない
- 宣言していない権限の機能を使うと `PluginPermissionError`(→ [権限](Permissions))

## PluginContext

| メンバー | 必要な権限 | 内容 |
| --- | --- | --- |
| `id` / `version` | | プラグインの ID とバージョン |
| `logger` | | `info` / `warn` / `error(message, error?)` |
| `settings.get()` | | 設定値(`secret` も含む)。`path` 型は `~` 展開済み |
| `storage` | `storage` | KV 保存 |
| `routes` | `routes` | エンドポイントの登録 |
| `notify` | `notify` | アプリへの通知 |
| `http.fetch` | `network` | 許可オリジンへの `fetch` |
| `process` | `process` | 管理下の外部プロセス |
| `onDeactivate(fn)` | | 無効化時の後片付けを登録(逆順に実行) |

## routes

```ts
ctx.routes.get('/items/:id', async (request) => {
  const { id } = request.params as { id: string };
  return { id };
});
ctx.routes.post('/run', async (request, reply) => {
  reply.code(202);
  return { started: true };
});
```

- `get` / `post` / `put` / `delete(path, handler)`
- パスは `/` 始まり。リテラル・`:name`・末尾の `*` が使える(`:name` は `request.params.name`、`*` は `request.params['*']`)
- 最初の区間が `enable` / `disable` / `settings` / `front` / `app` のパスは**ホスト用のため登録できない**
- ハンドラーは Fastify の `request` / `reply`。戻り値が JSON になる。何も送らず `undefined` を返すと 204
- 公開 URL は `/plugins/<id>/<path>`。管理キー(`Authorization: Bearer`)が必須
- ルートが無ければ 404 `plugin_route_not_found`、ハンドラーの例外は 500 `plugin_error`
- プラグインが無効なら 404

## storage

```ts
await ctx.storage.set('lastRun', { at: Date.now() });
const value = await ctx.storage.get<{ at: number }>('lastRun');
await ctx.storage.delete('lastRun');
```

- 値は JSON で保存。キーは190文字、値は1MBまで
- `get` は無ければ `null`、`delete` は削除できたかを返す
- プラグイン削除時に消える

## notify

```ts
ctx.notify.publish({ title: '完了', body: '処理が終わりました', priority: 'urgent' });
```

- `priority`: `normal`(既定)/ `urgent`。戻り値は配信先の数
- タイトルは `[プラグイン名] …` になる。メール内容の秘匿設定の対象外で、「緊急のみ」フィルタは適用される

## http

```ts
const response = await ctx.http.fetch('https://api.example.com/v1/items');
```

- `permissions.network` に含まれるオリジンだけ。リダイレクト先も毎回検査される
- 30秒タイムアウト

## process

```ts
const proc = await ctx.process.spawn('python', ['main.py'], { cwd: '/path', env: { KEY: 'value' } });
proc.onLog((line) => ctx.logger.info(line));
proc.onExit((exit) => ctx.logger.info(`exit ${exit.code}`));
await proc.stop();
```

| メンバー | 内容 |
| --- | --- |
| `spawn(command, args?, { cwd?, env? })` | 起動。1プラグイン8プロセスまで |
| `list()` | 実行中のプロセス |
| `ManagedProcess` | `id` / `pid` / `command` / `args` / `startedAt` / `running` / `exit` / `logs(limit?)`(最新1000行)/ `onLog` / `onExit`(いずれも解除関数を返す)/ `stop()` |

- `stop()` はプロセスツリーごと終了する(Windows は `taskkill /T /F`)
- ノードの停止・プラグインの無効化で、起動したプロセスも終了する
- `shell: false` で起動する。Windows では `.cmd` / `.bat` を直接起動できない
- `PYTHONIOENCODING=utf-8` / `PYTHONUNBUFFERED=1` が既定で付与される

## 型の定義

`types/server.d.ts`(Spinel 本体 `server/src/mod/plugins/context/contextTypes.ts` の写し)を参照してください。

## ビルド

- esbuild で `src/server/index.ts` → `server/index.mjs` にバンドル(`yarn build <plugin-id>`)
- ビルド結果をコミットする
