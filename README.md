# Agents

Codex、Claude Code、Gemini (Antigravity) のユーザーグローバル設定を管理するリポジトリです。

## 管理対象

```text
shared/references/   skill 本体の共通参照
codex/               Codex 用グローバル設定と wrapper
claude/              Claude Code 用グローバル設定と wrapper
gemini/              Gemini (Antigravity) 用グローバル設定
templates/           新規プロジェクト用の AGENTS.md テンプレート
scripts/             同期・検証スクリプト
docs/                運用メモ
```

## 基本運用

ローカルの `~/.codex`、`~/.claude`、`~/.gemini`、`~/.agents` を更新したあと、このリポジトリへ同期します。

```bash
scripts/sync-from-local.sh
scripts/validate.sh
git status
git add .
git commit -m "chore: グローバルAI設定を更新"
git push
```

GitHub 側の変更をローカル設定へ反映する場合は、内容を確認してから実行します。

```bash
scripts/validate.sh
scripts/diff-local.sh
scripts/apply-to-local.sh
```

`scripts/validate.sh` と `scripts/diff-local.sh` で `AGENTS.md` / `CLAUDE.md` / skill wrapper の意味が壊れていないことを確認してから `scripts/apply-to-local.sh` を実行します。ローカルから同期する `scripts/sync-from-local.sh` は本文を自動変換せず、同期後の `scripts/validate.sh` で禁止文字や秘密情報を検出します。

`serena` skillと`serena-dev` agentは廃止し、適用時に旧定義も削除します。Serena MCPはこれらとは独立して利用できます。接続設定を含むローカルの`~/.codex/config.toml`、`~/.claude/settings.json`、`~/.gemini/config/mcp_config.json`は同期対象外のため保持されます。

ローカル適用時 (`scripts/apply-to-local.sh`) は `~/.claude/CLAUDE.md` を実体とし、`~/.codex/AGENTS.md` と `~/.gemini/AGENTS.md` をシンボリックリンクとして配置します。Gemini (Antigravity) のスキル共有設定 (`~/.gemini/config/skills.json`) とフック (`~/.gemini/config/hooks.json`) も合わせて同期します。

Claude Code で有効なユーザーグローバル skill は `claude/skills/` から `~/.claude/skills/` へ同期します。新規skillは作成時にClaude Codeへ反映するかをユーザーへ確認します。退避中のskillとsubagentは `claude/skills.disabled/` と `claude/agents.disabled/` で管理します。判断の背景と復帰条件は [ADR](docs/decisions/2026-07-26-disable-claude-skills-and-subagents-for-claude-5.md) を参照してください。

`scripts/validate.sh` を変更した場合は `scripts/validate.test.sh`、ローカル適用処理を変更した場合は `scripts/apply-to-local.test.sh`、ローカル同期処理を変更した場合は `scripts/sync-from-local.test.sh` で回帰確認します。Global指示またはworkflow移管先を変更した場合は `scripts/global-instructions.test.sh` も実行します。

## ブラウザ操作

Codex / Claude Codeのユーザー指示では、普段使っているBraveの既存プロファイルとログインセッションを優先します。接続できないときはBraveの接続を案内し、Chromeや一時プロファイルへ自動で切り替えて再ログインを求めません。[接続・UI検証の手順](shared/references/chrome-devtools-mcp.md)を参照してください。

ローカルのChrome DevTools MCPは普段のBraveへの接続専用とし、`--autoConnect --userDataDir "$HOME/Library/Application Support/BraveSoftware/Brave-Browser"` で登録します (`--userDataDir` なしの `--autoConnect` や `--isolated`、`--browserUrl http://127.0.0.1:9222` は使いません)。通常操作はBrave拡張で行い、MCP診断には接続先がBraveであることの確認が別途必要です。実際のMCP設定は同期対象外です。

## Issue本文の作成・起票

Codex用の [`issue-authoring`](codex/skills/issue-authoring/SKILL.md) は、調査結果・議事録・レビュー指摘を、初見の担当者が着手できる簡潔なIssueへ整理します。重複確認、受入条件の記述、依頼された起票・更新、保存内容の確認までの手順は [共通reference](shared/references/issue-authoring.md) にあります。

「この調査結果をIssueにして」「ジュニアでも着手できる本文にして」で利用できます。本文案だけの依頼では外部へ書き込まず、「とりあえず起票」では詳細設計を追加しません。Asanaも依頼された場合は `asana-workflow` と連携します。既存Issueの実装は `issue-to-pr` が担当します。

グローバル配置先は `~/.agents/skills/issue-authoring/SKILL.md` と `~/.agents/references/issue-authoring.md` です。Claude Code用wrapperは追加していません。

## セッションの引き継ぎ

Claude Code で `/handoff-prompt` を実行すると、会話の文脈と作業ディレクトリの状態を確認し、次のセッションに貼り付ける Markdown を作成します。Codex では `$handoff-prompt` で呼び出せます。[共通手順](shared/references/handoff-prompt.md)

## Claude Code でのバグ調査と PR 提出

- `/bug-investigation` で、再現から原因調査、修正の検証まで進めます。[共通手順](shared/references/bug-investigation.md)
- `/create-pr` を明示的に呼び出すと、検証、コミット、push、PR 作成へ進みます。ツールの使用許可は Claude Code の権限設定に従います。[共通手順](shared/references/create-pr.md)
- `/sync-docs-code` で、実装差分に対応する文書を確認・更新します。`create-pr` の提出前確認にも使われます。[共通手順](shared/references/sync-docs-code.md)

## 新規プロジェクトのセットアップ

新しいプロジェクトを始めるときは、`templates/` の AGENTS.md をコピーして使うことを推奨します。Review-remediation Harnessはpersonal/global skillとして管理し、projectへcontract全文をコピーしません。

Harnessはrepository instruction、CI、manifest、Issueなど、projectが既に持つ正本から必要な情報を解決します。専用project profileは作らず、仕様や権限の判断が必要な場合はユーザーへ確認します。

初めて仕組みを確認する場合は、[レビュー・修正ハーネスの全体像](docs/design/review-remediation-harness/README.md)から読み始めてください。契約3.0.0では進行を軽量化し、初回実装・文書同期・提出を既存workflowへ委譲します。

新規作業は[Markdownの確認記録](shared/references/review-harness-records.md)を使い、既定で`~/.agents/state/review-harness-work/`へ保存します。旧JSON台帳は新規利用を終了し、切替時に`~/.agents/state/archives/review-harness/2026-09-28/`へ移します。旧toolはread-onlyな`validate`だけを残します。[旧記録の探索・移行・検証の限界](shared/references/review-harness-archive.md)を参照してください。`~/.agents/state/`配下はGit管理と設定同期の対象外です。

```bash
cp templates/AGENTS.md <プロジェクトルート>/
```

- AGENTS.md の 1 ファイルを Codex と Claude Code の共通指示にします。Claude Code は v2.1.277 以降 AGENTS.md を直接読みます。同じ内容の CLAUDE.md は置かず、Claude Code 固有の指示が必要な場合だけ CLAUDE.md の先頭に `@AGENTS.md` を書いて取り込みます
- 記入基準と運用ルールは [templates/README.md](templates/README.md) を参照してください
- `templates/` はローカル同期 (`sync-from-local.sh` / `apply-to-local.sh`) の対象外で、このリポジトリが正本です

## 管理しないもの

- 認証情報
- API key
- セッション履歴
- SQLite state
- cache
- file-history
- archived sessions
- shell snapshots
- Serena の project memory (`.serena/`)
- Review-remediation Harnessのruntime state (`~/.agents/state/`)
- `tp-management-nippo-insight` を含む `tp-*` の skill / agent / reference

`tp-*` は会社に関する情報を含み得るローカル専用設定です。今後 `tp-` から始まる skill や agent が増えても、この GitHub リポジトリには含めません。
