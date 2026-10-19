# front API(クライアント側のコード)

`[front]` の `entry` に置くビルド済み ESM は、Spinel アプリの WebView 内で動的 `import` され、ホストの React / UI 部品を共有します。

```tsx
import type { HostApi } from '@spinel/front';
import { Button } from '@/components/ui/button';
import { Play } from 'lucide-react';

export default function activate(host: HostApi) {
  host.registerPage({
    id: 'main',
    label: 'My Plugin',
    icon: 'Play',
    group: 'My Group',
    component: () => <Button onClick={() => host.api.request('/run', { method: 'POST' })}><Play />実行</Button>,
  });
}
```

- default export は `(host: HostApi) => void | { deactivate?() } | Promise<…>`
- 読み込みは15秒でタイムアウト。失敗しても他のプラグインには影響せず、「プラグインの管理」のカードに「画面を読み込めませんでした」と表示される
- 型を import するときは必ず `import type`

## HostApi

| メンバー | 内容 |
| --- | --- |
| `pluginId` | プラグインの ID |
| `registerPage({ id, label, icon?, group?, component })` | ナビ項目とページを追加する。**`activate` の実行中だけ**呼べる |
| `api.request(path, { method?, body? })` | **そのプラグイン自身**の `/plugins/<id>` 配下を、操作対象ノードの管理キーつきで呼ぶ |
| `settings.get()` | `secret` を除く有効な設定値(保存値 → 既定値)。呼ぶたびにノードから取得 |
| `onDeactivate(fn)` | 無効化・ノード切替・再読み込み時に呼ばれる(逆順) |

### registerPage

| キー | 内容 |
| --- | --- |
| `id` | 英数字・`-`・`_`、64文字以内。重複不可 |
| `label` | ナビの表示名 |
| `icon` | lucide のアイコン名。`Play` / `play-circle` どちらも可。無ければ `Puzzle` |
| `group` | サイドバーのカテゴリ名。既定はプラグイン名 |
| `component` | React コンポーネント |

ナビ ID は `plugin:<pluginId>:<pageId>` になります。ページの上部には、タイトルと操作対象ノードの選択が付きます。

### api.request

```ts
const result = await host.api.request<{ running: boolean }>('/status');
await host.api.request('/run', { method: 'POST', body: { month: 9 } });
```

- メソッドは `GET` / `POST` / `PUT` / `DELETE`
- 応答は JSON(204 は `null`)。失敗は `Error`
- `path` は `/` 始まり。`..`・`.`・空の区間・`\`・`#`・制御文字・エンコードされた `.` `/` `\` は拒否。先頭区間が `enable` / `disable` / `settings` / `front` / `app` のパスも拒否。クエリは可
- タイムアウト60秒
- 呼ぶ先は server の `ctx.routes` で登録したルート(`permissions.routes` が必要)

## 共有モジュール

ホストと共有され、**ビルドでは external にする**モジュールです。

| モジュール | 備考 |
| --- | --- |
| `react` / `react/jsx-runtime` / `react/jsx-dev-runtime` / `react-dom` | |
| `lucide-react` | |
| `@/lib/utils` | `cn` |
| `@/components/ui/<name>` | Spinel の `src/components/ui/` にある shadcn の部品 |

- 上記以外の `react*` / `lucide-react*` の import はビルドエラー(React の二重読み込み防止)
- 共有されるのは**bare import として残った静的 import** だけ(`import … from "x"` / `export … from "x"` / `import "x"`)
- **動的 `import("x")` は使えない**
- 上記以外の import と相対 import は使えない。1ファイルにバンドルされる(ソース内の相対 import は可)
- `@/components/ui/*` は型が `any`。プロパティは Spinel 側の `src/components/ui/` を見て合わせる

## UI 方針

- ウィンドウサイズを変えても崩れないレスポンシブな設計にする
- 読み込み中は `@/components/ui/skeleton` の Skeleton を使う

## 制限

- バイナリのアセットは未対応(`front/` のファイルはテキストのみ取得できる)
- ESM の Blob は再読み込みのたびに新しく評価される

## ビルド

- esbuild で `src/front/index.tsx` → `front/index.js` にバンドル(`yarn build <plugin-id>`)
- ビルド結果をコミットする

型の定義は `types/front.d.ts`(Spinel 本体 `src/plugins/hostTypes.ts` の写し)を参照してください。
