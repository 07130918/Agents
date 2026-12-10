# git-diff

現在のブランチとベースブランチの差分を表示し、日本語サマリーを生成する。Codex と Claude Code で共通に使う。

## 手順

1. ベースブランチを global 指示の Git 契約 (明示値、`git symbolic-ref --short refs/remotes/origin/HEAD`、なければ `develop`、`main` の順) で解決する
2. 以下を順に表示する:
   - `git diff --name-status <base>...HEAD` (変更ファイル一覧)
   - `git diff --stat <base>...HEAD` (変更統計)
   - `git log --oneline <base>..HEAD` (コミット履歴)
   - `git diff <base>...HEAD --no-color` (差分詳細)
3. 差分全体を読み、日本語サマリーを生成する

## サマリー項目

1. **主な変更点の概要** — どのような機能や修正か (1〜2行)
2. **追加された機能** — 新しいファイル/機能
3. **修正された内容** — バグ修正・既存機能の改善
4. **削除された内容** — あれば記載 (なければ「なし」)

## 出力ひな型

```
## 差分対象: '<branch>' vs '<base>'

### 変更ファイル
{git diff --name-status}

### 統計
{git diff --stat}

### コミット履歴
{git log --oneline}

### 変更内容のサマリー
1. 主な変更点の概要: ...
2. 追加された機能: ...
3. 修正された内容: ...
4. 削除された内容: なし / ...
```

## 関連

- レビュー: `pr-risk-reviewer` agent (Codex) または `/code-review` (Claude Code) / `principle-of-programming-reviewer` skill
- PR 作成: `create-pr` skill
