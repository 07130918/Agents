# discover-skills

# Skill ギャップ発見 & 追加実装

最近のセッションを分析し、不足している skills/agents を発見して実装する。既存ファイルの整理ではなく、**使用パターンからの新規スキル発掘** が目的。Codex と Claude Code で共通に使い、CLI ごとの差は次の表に従う。

| 項目 | Codex | Claude Code |
|---|---|---|
| skill | `~/.agents/skills/*/SKILL.md` | `~/.claude/skills/*/SKILL.md`。`~/.claude/skills.disabled/` の skill は `~/.agents/references/` 経由で使えるため、不足と判定しない |
| subagent | `~/.codex/agents/*.toml` | 退避中 (`~/.claude/agents.disabled/`) のため有効な能力として数えない |
| global 指示 | `~/.codex/AGENTS.md` | `~/.claude/CLAUDE.md` (Workflow 索引を含む) |
| セッションログ | `~/.codex/sessions`、`~/.codex/archived_sessions` の `*.jsonl` | `~/.claude/projects/` の `*.jsonl` |

Codex では `~/.claude/skills.disabled/` と `~/.claude/agents.disabled/` を有効な能力として数えない。共通 reference `~/.agents/references/*.md` はどちらの CLI でも参照する。

---

## Phase 1: 現状棚卸し

既存スキル・エージェント・グローバル設定を読み込み、**何をトリガーに起動するか** を把握する。

- 実行中の CLI の skill、subagent、global 指示を上の表から列挙する
- skill の frontmatter `description` と subagent の `name` / `description` を読み、カバー範囲を一覧化する

---

## Phase 2: セッション分析

### 対象ファイルの特定

```bash
find <セッションログのdirectory> -name "*.jsonl" -mtime -30 | sort | tail -20
```

### パターン抽出

内容走査は使える検索ツール (専用の検索 tool、なければ `rg`) で行う。以下はクエリ例。

**技術キーワードの頻度** - 全プロジェクト横断:

```bash
rg -c -g '*.jsonl' 'Chakra|Next\.js|Flask|FastAPI|MySQL|TypeScript|Supabase|Slack|Figma|Asana' <セッションログのdirectory>
```

**繰り返しのタスク種別** - 計画・修正・バグ・実装の頻出ワード:

```bash
rg -c -g '*.jsonl' 'Chakra UI|マイグレーション|権限|RBAC|ダッシュボード|ログ|API|コードレビュー|PR作成|バグ|テスト' <セッションログのdirectory>
```

**エラーパターン** - 直近2週間のセッションからサンプル:

1. 対象 `.jsonl` を選定する: `find <セッションログのdirectory> -name "*.jsonl" -mtime -14 | sort | tail -5`
2. 各ファイルを `rg -n 'エラー|Error|failed|Cannot|undefined' <file> | head -20` で走査する

キーワードは例示。ユーザーの実際の技術スタックに合わせて調整する。

---

## Phase 3: ギャップ分析

Phase 1 と Phase 2 の結果を比較して以下を評価する:

1. **頻出技術に対応するスキルが存在するか**
   - 月3件以上登場する技術・ワークフローでスキルが未作成のものを特定
2. **繰り返しのワークフローが自動化されているか**
   - 毎セッションで手動実行しているタスクを特定
3. **既存スキル・エージェントが最新の実態と乖離していないか**
   - 説明文のトリガー条件が実態と合っているか確認
   - Codex では skill だけでなく `~/.codex/agents/*.toml` の役割とhandoffも確認する
   - 削除済みskillの責務をactive agentが継承している場合は、skill再作成ではなく参照更新を候補にする
4. **global 指示や既存 skill の肥大・重複**
   - 一次的な違和感レベルで留め、詳細な監査・リファクタは `audit-codex-config` / `audit-claude-config` (本体は `~/.agents/references/audit-ai-cli-config.md`) に委譲する (二重実装を避ける)

### Codexレビュー能力の判定

- 汎用コードレビューはactiveな `pr-risk-reviewer` agentが担当する。
- `codex-review` はCodex用skillの作成候補、呼び出し先、代替案に含めない。
- 文書が `codex-review` を参照している場合は、不足skillとして再作成せず、`pr-risk-reviewer` への参照更新候補として報告する。
- `principle-of-programming-reviewer` は設計原則レビューに限定し、`pr-risk-reviewer` と重複扱いしない。

---

## Phase 4: 作成提案と承認待ち

### 必須ルール (例外なし)

- Phase 3 のギャップ分析が終わった時点では、まだ skill / agent を作成・更新しない
- 新規 skill / agent 作成、または既存 skill / agent 更新が必要だと判断したら、必ず先にユーザーへ提案する
- 提案後はユーザーの返答を待つ。明示承認がない限り、Phase 5 の実装へ進まない
- ユーザーが却下した候補は作成しない。保留理由として最終報告に残す
- ユーザーが一部だけ承認した場合は、承認された候補だけ実装する
- 提案前に同じ責務がactiveなskill、reference経由で使える退避中のskill、またはagentに存在しないことを確認する。reference内の古い名前だけを根拠に、不足skillと判定しない

提案には最低限これを含める:

1. 作成/更新候補の名前
2. 目的とトリガー条件
3. 既存 skill / agent では不足する理由
4. 作成/更新する予定ファイル
5. 作成しない場合のリスク、または既存 skill で代替する方針

提案例:

```markdown
以下の skill 作成を提案します。実装してよいか返答をください。

- `<skill-name>`: <目的とトリガー条件>。<既存 skill では不足する理由>。
  - 作成予定: `~/.agents/references/<skill-name>.md`, `~/.agents/skills/<skill-name>/SKILL.md` (Claude Code wrapper は反映希望を確認してから)
```

---

## Phase 5: 実装

### 必須ルール (例外なし)

- ユーザー承認後、実装前に「**これから作成/更新するもの**: [リスト]」と必ず宣言する
- 既存ファイルは更新前に必ず内容を確認する
- global 指示 (AGENTS.md / CLAUDE.md) は200行以内に収める

### 作り方

**新規スキル**: `create-skill` の手順で、共通 reference と Codex wrapper として作る。Claude Code wrapper は反映希望を確認した場合だけ作る。明示呼び出し用のコマンドも skill として作る (Claude Code は `/<skill-name>`、Codex は `$<skill-name>` で呼び出す)。

**新規エージェント**: Claude Code の subagent は退避中のため作成しない。必要なら Codex 用 `~/.codex/agents/{name}.toml` として提案する。

```toml
name = "{name}"
description = "{役割、使う場面、対象外}"
model_reasoning_effort = "medium"
sandbox_mode = "read-only"
developer_instructions = '''
{エージェントの指示}
'''
```

---

## Phase 6: 実行後の確認

実装完了後に以下を報告する:

1. **作成/更新したファイルの一覧**
2. **保留とした項目** (ユーザーが却下した候補、工数が大きい・要調査など)
3. **次回分析の推奨タイミング** (目安: 1〜2ヶ月後、または新プロジェクト開始時)
