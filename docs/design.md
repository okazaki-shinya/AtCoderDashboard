# 設計メモ

## データ取得元

### レート履歴: AtCoder公式の履歴JSON

- パターン: `https://atcoder.jp/users/{ユーザー名}/history/json?contestType=algo`
  （非公式エンドポイント。認証不要で、Performance / IsRated / ContestScreenName などを含む配列が返る）
- 非公式なので仕様変更の可能性あり。取得はサーバー側でキャッシュし、
  アクセスのたびにAtCoderへ取りに行かない設計にする。

### 提出・問題データ（第2段階）: AtCoder Problems（kenkoooo）

- 静的リソース: `https://kenkoooo.com/atcoder/resources/` 配下
  （merged-problems.json、problem-models.json、contest-problem.json など）
- こちらも非公式APIなので、取得結果は自分のDBに保存して使う前提。

### 設計上の注意: レートは後から変わる

AtCoder側の値は再計算で後日書き換わることがある（例: ABC 488のパフォーマンス・レート）。
DBには `fetched_at`（取得日時）を残し、再取得時に差分があれば更新する。

## DBスキーマ案（最小形）

```sql
users          (id, atcoder_id UNIQUE, display_name, created_at)
contests       (screen_name PK, title, start_at)
rating_history (user_id, contest_screen_name, performance,
                old_rating, new_rating, place, is_rated, fetched_at,
                PRIMARY KEY (user_id, contest_screen_name))
submissions    (id PK, user_id, problem_id, result, language, submitted_at)
problems       (id PK, contest_screen_name, title, point, difficulty)
```

最初は `rating_history` だけでも画面が成立する。残りは第2段階で追加する。
認証（ログイン）は公開段階で入れる。最初から入れると進みが遅くなるため後回し。
