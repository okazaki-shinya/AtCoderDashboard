# AtCoderDashboard

AtCoderの成績（レート履歴など）を可視化するWebアプリです。
入社前のWeb開発学習として、ASP.NET Core（C#）で開発し、公開までを目標にしています。

## 目的

- Webアプリの基本形（API設計・DB設計・認証・デプロイ）を一通り経験する
- Unityで使ってきたC#を、業務寄りのWeb開発につなげる

## 技術構成

- ASP.NET Core（C#）
- SQLite + Entity Framework Core（初期段階）
- データ取得元: AtCoder公式の履歴JSON、AtCoder Problems（kenkoooo）

## マイルストーン

1. **12〜1月**: リポジトリ作成、履歴JSONの取得とDB保存、レート推移グラフの表示
2. **2月**: AtCoder Problems連携（AC数、difficulty帯別、提出カレンダー）、画面の作り込み
3. **3月**: 認証（自分のAtCoder ID登録）、デプロイして公開

詳細は [docs/design.md](docs/design.md) と [docs/milestone-1.md](docs/milestone-1.md) を参照してください。
