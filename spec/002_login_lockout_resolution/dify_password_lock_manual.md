# Dify ログインロック・パスワードロック管理マニュアル

Dify Self-Hosted (AWS) 環境において、ログイン失敗によるロックが発生した際の確認および解除手順です。

## 1. ログインロック（一時制限）の確認と解除

Difyにはブルートフォース攻撃を防ぐため、一定回数ログインに失敗すると一時的にアクセスを制限する機能があります。この情報は **Redis** に保存されます。

### ロックされているユーザーの確認

APIコンテナに入り、Redisクライアントを通じて確認します。

1.  **APIコンテナに接続**
    ```bash
    # スタック名やクラスター名は環境に合わせて適宜変更してください
    CLUSTER_NAME=$(aws ecs list-clusters --query 'clusterArns[0]' --output text | cut -d'/' -f2)
    TASK_ARN=$(aws ecs list-tasks --cluster $CLUSTER_NAME --service-name DifyOnAwsStack-ApiServiceFargateServiceE4EA9E4E-uYjSl6tXHr2c --desired-status RUNNING --query 'taskArns[0]' --output text)
    
    aws ecs execute-command --cluster $CLUSTER_NAME --task $TASK_ARN --container Main --interactive --command "bash"
    ```

2.  **確認コマンドの実行**
    コンテナ内のシェルで以下のコマンドをそのまま貼り付けて実行してください。
    ```bash
    echo "from extensions.ext_redis import redis_client; keys = redis_client.keys('login_error_rate_limit:*'); [print(f'Locked User Key: {k.decode()}') for k in keys]" | flask shell
    ```

### ロックの解除

特定のユーザーのロックを即時に解除するには、Redisのキーを削除します。

1.  **解除コマンドの実行**
    以下の「メールアドレス」の部分を書き換えて、コンテナ内のシェルで実行してください。
    ```bash
    # 例: example@example.com のロックを解除する場合
    echo "from extensions.ext_redis import redis_client; redis_client.delete('login_error_rate_limit:example@example.com')" | flask shell
    ```

---

## 2. アカウントロック（ステータス）の確認と解除

アカウント自体のステータスが `locked` になっている場合、データベース（PostgreSQL）を更新する必要があります。

### ユーザーステータスの確認

1.  **確認コマンドの実行**
    コンテナ内のシェルで以下のコマンドを実行してください。
    ```bash
    echo "from extensions.ext_database import db; from models.account import Account; accounts = db.session.query(Account).all(); [print(f'Email: {a.email}, Status: {a.status}') for a in accounts]" | flask shell
    ```

### ステータスの正常化

ステータスが `locked` の場合は、`active` に戻します。

1.  **アクティベーションコマンドの実行**
    以下の「メールアドレス」の部分を書き換えて、コンテナ内のシェルで実行してください。
    ```bash
    echo "from extensions.ext_database import db; from models.account import Account; user = db.session.query(Account).filter(Account.email == 'example@example.com').first(); user.status = 'active'; db.session.commit(); print('Activated successfully')" | flask shell
    ```

---

## 3. 関連する設定（環境変数）

ログイン失敗の許容回数やロック時間は、`bin/cdk.ts` の `additionalEnvironmentVariables` で調整可能です。

- `LOGIN_LOCK_OUT_LIMIT`: ログイン失敗を許容する回数（デフォルト: `5`）
- `LOGIN_LOCK_OUT_DURATION`: ロックされる時間（秒単位。デフォルト: `3600` = 1時間）

例：
```typescript
{ key: 'LOGIN_LOCK_OUT_LIMIT', value: '10' },
{ key: 'LOGIN_LOCK_OUT_DURATION', value: '300' }, // 5分に短縮
```

設定変更後は `cdk deploy` を実行して反映させてください。
