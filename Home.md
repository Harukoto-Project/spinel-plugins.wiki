# Spinel Plugin リファレンス

Spinel のプラグイン(拡張機能)を作るためのリファレンスです。Spinel のノードが GitHub のリポジトリを取得し、中にあるプラグインをインストールします。クライアントからは有効/無効の切り替えと設定を行います。

## まず読むページ

| ページ | 内容 |
| --- | --- |
| [はじめに](Getting-Started) | リポジトリの構成・`repository.json`・追加から有効化までの流れ |
| [plugin.toml リファレンス](Plugin-Toml-Reference) | `plugin.toml` の全項目と制限 |

## プラグインの作り方は 2 通り

| 方式 | 向いている用途 | 参照 |
| --- | --- | --- |
| 宣言だけ(アプリ機能) | 既存の CLI / スクリプトを Spinel から操作する。コードを書かない | [アプリ機能(宣言的)](Declarative-Apps) → [コマンド](Commands) / [パネルとウィジェット](Panels-and-Widgets) |
| コードあり(server / front) | 独自の API やページを実装する | [server API](Server-API) / [front API](Front-API) |

両方を併用することもできます。`[server]` / `[front]` / `[[commands]]` / `[[panels]]` のいずれか(`[source]` / `[[setup]]` のみでも可)があれば、プラグインとして成立します。

## 共通の仕組み

- [権限](Permissions): 有効化の前に権限を表示し、ユーザーの同意を取る
- [設定](Settings): `[[settings]]` から設定 UI が自動生成される
- [ライフサイクルと更新](Lifecycle-and-Updates): 追加・有効化・更新・削除の挙動

## 参考実装

- [`zen-automation`](https://github.com/Harukoto-Project/spinel-plugins/tree/main/plugins/zen-automation): 宣言だけのプラグイン。`[source]` / `[vars]` / `[[setup]]` / `[[commands]]` / `[[panels]]` をすべて使っています

## 仕様の正本

このリファレンスは、Spinel 本体のパーサー(`server/src/mod/plugins/`)の挙動に合わせています。食い違いがあれば本体の実装が正です。
