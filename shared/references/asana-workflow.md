# asana-workflow

Asanaタスクを起点に実装を進める/実装を起点にAsanaを更新するためのパターン集。Codex と Claude Code で共通に使う。

## MCPツール

- tool 名と引数は、接続中の Asana MCP の tool 定義を正とする。以下の名前は 2026-12 時点の Asana MCP (`mcp__asana__*`) のもの
- claude.ai 連携型 (`mcp__claude_ai_Asana__*`) は Claude Code だけで使える。どちらを使うかは接続状態に従い、呼び出しに失敗する側は使わない

## 標準ワークフロー

### パターン1: ブランチ名/タスクID → タスク詳細取得
ブランチ名のプレフィックスに Asana の task_id(数字)が入っていることが多い。

1. `git branch --show-current` でブランチ名から ID を抽出する
2. `get_task` で詳細を取得する。直近のコメントとサブタスクも含まれる。custom field の値は `opt_fields` で指定する
3. 古いコメントまで遡る場合は `get_task_stories`、添付 (仕様書・Figma) は `get_attachments` で確認する

### パターン2: タスク検索
タスクIDが分からない場合:

1. `search_objects` (`resource_type: task`) で名前から候補を探す
2. 担当者・完了状態・プロジェクトで絞る場合は `search_tasks` (`assignee_any`、`completed`、`projects_any`) を使う。Premium 以外のワークスペースでは `get_tasks` を使う

### パターン3: 実装完了後の更新
PR作成やマージのタイミングで:

1. `add_comment` で進捗コメントを追加する。例: "PR #123 作成: <URL>" / "develop にマージ完了"
2. マージ後に `update_tasks` で `completed: true` にする。ステータスを custom field で管理している場合は `custom_fields` を更新する

### パターン4: 新規タスク作成
バグ発見時・フォローアップ作成時:

1. `search_objects` (`resource_type: project`) で対象プロジェクトを確認する
2. `create_tasks` で作成する (name, notes, project_id, assignee)
3. 依存関係があれば `update_tasks` の `add_dependencies` で設定する

## 注意点・落とし穴

### ⚠️ task_id は数値
- ブランチ名 `[1234567890]_feat_login` の `1234567890` 部分
- URL `https://app.asana.com/0/<project_gid>/<task_gid>` の最後の数値

### ⚠️ コメントの書式
- `add_comment` には `text` (プレーンテキスト) か `html_text` のどちらか1つだけを渡す
- 太字やリンクは `html_text` に `<body>...<strong>...</strong></body>` の形で書く。Markdown は反映されない

### ⚠️ 完了済みタスクへの更新
- 完了済みのタスクにもコメントは追加できる。完了状態を戻すには `update_tasks` で `completed: false` にする

### ⚠️ workspace_gid / project_gid / task_gid の区別
- 全て数値だが階層が違う。作成・検索時にどちらを渡すべきか確認

### ⚠️ セキュリティ: データ送信の確認
- Asanaタスクのコメントや説明に社内機密(APIキー、個人情報)を含めない
- PR URL や Issue 番号の転記は OK
