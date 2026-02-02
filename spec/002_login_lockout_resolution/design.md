# 設計書 - ログインロックの調査と解除

## 1. 現状分析
- **エラーメッセージ**: `Too many incorrect password attempts. Please try again later.`
- **原因**: Difyのブルートフォース保護機能により、Redis上にログイン失敗回数をカウントするキーが生成され、制限に達していた。
- **ロックの種類**:
    1.  **一時的な制限 (Redis)**: `login_error_rate_limit:email` キーによる制限。デフォルト1時間。
    2.  **永続的なロック (DB)**: `accounts` テーブルの `status` カラムが `locked` になる。

## 2. 解決策
### 調査
- ECS `execute-command` を使用してAPIコンテナ内で `flask shell` を実行。
- Redis内の `login_error_rate_limit:*` キーを検索し、ロックされているユーザーを特定。

### 解除
- Redisキーの削除 (`redis_client.delete`) による即時解除。
- データベースのステータス確認と必要に応じた更新。

## 3. 運用へのフィードバック
- `.tmp/dify_password_lock_manual.md` にワンライナーの運用コマンドを整備。
- 環境変数によるロック設定の調整方法（`LOGIN_LOCK_OUT_LIMIT`, `LOGIN_LOCK_OUT_DURATION`）を提示。
