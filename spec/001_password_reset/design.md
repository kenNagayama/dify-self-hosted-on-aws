# 設計書 - パスワードリセット機能の有効化

## 1. 現状分析
- **スタック位置**: 東京リージョン (`ap-northeast-1`)。
- **スタック名**: `DifyOnAwsStack`。
- **現在の不整合**:
    - `bin/cdk.ts` のデフォルトリージョンが `us-west-2` になっている。
    - `DifyDeploymentStack` で設定されている一部のパラメータ（IP制限等）がコードに未反映。
- **メール機能**: `EmailService` は定義されているが、環境変数 `PASSWORD_RESET_ENABLED` が未設定。

## 2. 解決策
### フェーズ1: 整合性の確保（コードと現行環境の同期）
既存のリソースを壊さずに変更を加えるため、まずはコードを現在のデプロイ状態に合わせる。
- `bin/cdk.ts` の `awsRegion` を `ap-northeast-1` に変更。
- `DifyDeploymentStack` のパラメータから、`allowedIPv4Cidrs` などのプロパティを `bin/cdk.ts` に転記。
- `cdk diff` を実行し、差分がない（あるいは納得できる最小限の差分のみである）ことを確認する。

### フェーズ2: パスワードリセット機能の追加
- `bin/cdk.ts` の `additionalEnvironmentVariables` を活用し、コアコードを修正せずに設定を注入する。
- **採用した送信方法**: Gmail SMTP
- **ポート**: 465 (SSL/TLS)
- **環境変数**:
    - `MAIL_TYPE: smtp`
    - `SMTP_SERVER: smtp.gmail.com`
    - `SMTP_PORT: 465`
    - `SMTP_USE_TLS: true`
    - `PASSWORD_RESET_ENABLED: true`
    - `APP_WEB_URL`: CloudFrontのドメインを指定（メール内リンク用）

## 3. 影響範囲
- **ECSタスク定義**: 環境変数が更新されるため、新しいタスク定義が作成され、サービスがローリングアップデートされる。
- **ダウンタイム**: サービスのローリングアップデートが行われるが、致命的なダウンタイムは発生しない見込み。

## 4. リスク管理
- **意図しないリソース置換**: `cdk diff` を徹底的に確認し、特に RDS (Postgres) や S3 バケット、VPC などの基盤リソースに影響が出ないようにする。
- **メール不達**: SESがサンドボックスモードの場合、検証済みアドレス以外には送信できない。これは運用上の制約としてユーザーに提示する。
