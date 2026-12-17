# マイルストーン1: 履歴を取得して表示する（12〜1月）

卒業制作と並行するため、週1回程度の軽いペースを想定しています。

## ゴール

AtCoderの履歴JSONを取得してDBに保存し、レート推移グラフを1枚表示できる。

## タスク

- [ ] .NET SDKの確認（`dotnet --list-sdks`）
- [ ] ASP.NET Coreプロジェクトの作成（`dotnet new` テンプレートから）
- [ ] 履歴JSONを取得する処理（HttpClient、JSONデシリアライズ）
- [ ] DB保存（SQLite + EF Core、`rating_history` テーブル、`fetched_at` 付き）
- [ ] 再取得時の差分更新（再計算で値が変わった場合に追随する）
- [ ] レート推移グラフの表示（画面1枚）

## 学習ポイント

- DI（依存性注入）とミドルウェアの役割
- HttpClientの正しい使い方（IHttpClientFactory）
- EF Core（ORM）とマイグレーション
- 非同期処理（async/await）のWebでの使われ方

## 進め方

実装はHaku、レビューと設計相談はClaude。週1回、進捗確認とレビューを行う。
