# GitHub Actions 運用

GitHub Actions の調査・復旧の標準フロー。実行環境が CI 用の専用ツールを提供していればそれを優先し、未対応の操作や専用ツールがない環境では以下の `gh` コマンドを使う。

## 失敗調査の標準フロー

```bash
# 1. 直近の失敗 run を見つける
gh run list --status failure --limit 5
gh run list --workflow <workflow-file> --status failure --limit 5

# 2. 失敗ステップのログだけ見る
gh run view <run-id> --log-failed

# 3. 全ログを見る (大きい)
gh run view <run-id> --log

# 4. artifact をダウンロード (logs/, data/csv など)
gh run download <run-id>
gh run download <run-id> -n <artifact-name>

# 5. 修正 PR をマージしたら手動再実行
gh workflow run <workflow-file>
gh run watch <run-id> --exit-status  # 非対話環境では run-id が必須。gh run list --limit 1 で取得
```

## run の確認と再実行

```bash
gh run list --limit 20              # 一覧
gh run watch <run-id> --exit-status  # 指定 run を完了まで follow
gh run rerun <run-id> --failed       # 失敗ジョブのみ再実行
gh run rerun <run-id>                # 全部再実行
```

## actions/cache@v4 のキー戦略

```yaml
- uses: actions/cache@v4
  with:
    path: |
      <state-file>
      <state-file>.backup
    # 毎回ユニークなキー → 毎 run 必ず保存する
    key: <prefix>-${{ github.repository }}-${{ github.run_id }}
    restore-keys: |
      <prefix>-${{ github.repository }}-
```

**ポイント**:
- `key` を `github.run_id` で毎回ユニークにすると、primary key への完全一致が起きないため毎 run 保存される。完全一致した run では post step が保存を省略する
- `restore-keys` は prefix 一致で最新を引く。run 間で状態を引き継ぐとき必須
- cache hit 確認: `gh run view <run-id> --log | grep -i "cache hit\|cache restored"`

## workflow_dispatch のみ運用

cron を停止して手動実行のみにする運用 (検証期間など):

```yaml
on:
  # schedule:
  #   - cron: '0 0,4,8,12,16,20 * * *'   # 検証クリアまで停止
  workflow_dispatch:
```

理由をコメントで残す (停止条件がいつ解除されるか後から分かるように)。

## 失敗時 Issue 自動作成

`actions/github-script@v7` で失敗時に Issue を作るテンプレート:

```yaml
permissions:
  contents: read
  issues: write   # Issue 作成のため
  actions: read   # ログ取得のため

# (jobs.steps の最後に)
- name: Notify on failure
  if: failure()
  uses: actions/github-script@v7
  with:
    script: |
      const runUrl = `${context.serverUrl}/${context.repo.owner}/${context.repo.repo}/actions/runs/${context.runId}`;
      await github.rest.issues.create({
        owner: context.repo.owner,
        repo: context.repo.repo,
        title: `[${context.workflow}] 定期実行が失敗しました (run #${context.runNumber})`,
        body: `Run: ${runUrl}\n\n対処後にクローズしてください。`,
        labels: ['bug', 'ci-failure'],
      });
```

リポジトリの「Issues」を Watch しているユーザーに通知が飛ぶ。

## permissions ブロック (least privilege)

ワークフローで使う最小権限のみ宣言:

```yaml
permissions:
  contents: read       # checkout のため
  issues: write        # Issue を作成する場合のみ
  actions: read        # cache や log を読む場合のみ
  pull-requests: write # PR コメント / レビューする場合のみ
```

省略すると default (read-only or all、リポジトリ設定依存) になる。明示するのが安全。

## Secrets 管理

```bash
gh secret list                                    # 一覧
gh secret set <SECRET_NAME>                    # 対話入力
gh secret set <SECRET_NAME> --body "$VALUE"    # 値直接 (履歴注意)
gh secret set <SECRET_NAME> < /path/to/file    # ファイルから
gh secret delete <SECRET_NAME>
```

ワークフローでの使用:

```yaml
env:
  <SECRET_NAME>: ${{ secrets.<SECRET_NAME> }}
```

❌ secrets を `echo` で出力したり log に残したりしない (Actions が自動マスクするが冗長な変換は通り抜ける)。

## artifact のアップロード

```yaml
- name: Upload logs
  if: always()                                    # 失敗時でも上げる
  uses: actions/upload-artifact@v6
  with:
    name: logs-${{ github.run_number }}
    path: |
      logs/*.log
      data/*.csv
    retention-days: 30
```

`if: always()` を忘れると失敗時に artifact が残らず調査できない (頻出ミス)。

## 良くある詰まりどころ

| 症状 | 原因 | 対処 |
|---|---|---|
| `Resource not accessible by integration` | `permissions:` 不足 | 必要な権限を `write` に |
| `gh run watch` が反応しない | run が queued でまだ start していない | `gh run list` で id 確認後 `gh run view <id> --log` |
| cache が保存されない | primary key に完全一致し、post step が保存を省略した | run 間で状態を引き継ぐなら `key` をユニークにする |
| secrets が空文字 | secret 名のタイポ / repo/env mismatch | `gh secret list` で正確な名前を確認 |
| Issue が作られない | `permissions: issues: write` 漏れ | 追加 |
