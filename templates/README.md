# AI エージェント設定テンプレート

新規プロジェクト用の AGENTS.md テンプレート。
約 9 ヶ月分の会話ログ (Claude Code 8,587 + Codex 1,172 プロンプト、Codex 2,201 セッション) と
既存約 30 リポジトリの設定ファイルの分析結果 (2026-07-05) をもとに作成。

## 構成と設計判断

- AGENTS.md の 1 ファイルを Codex と Claude Code の共通指示とする。Claude Code は v2.1.277 以降 AGENTS.md を直接読む
- 同じ内容の CLAUDE.md を併置しない。作業ディレクトリかその上位に CLAUDE.md または CLAUDE.local.md があると、Claude Code は既定で AGENTS.md を読まなくなり、2 ファイルの内容がずれる原因にもなる
- Claude Code 固有の指示が必要な場合だけ CLAUDE.md を作り、先頭に `@AGENTS.md` を書いて共通部分を取り込む。シンボリックリンクは Claude Code の Edit / Write が書き込めないため使わない
- 2026-07 の初版は、Claude Code が AGENTS.md を読まなかったため AGENTS.md と CLAUDE.md を同一内容で対称管理していた。Claude Code の AGENTS.md 対応を受けて 2026-12 に 1 ファイルへ統一した

## 使い方

```bash
cp ~/Desktop/Agents/templates/AGENTS.md <プロジェクトルート>/
```

1. {{ }} を埋め、該当しないセクションを削除する
2. 記入基準はファイル冒頭のコメント参照 (200 行以内 / 「消したらエージェントがミスするか?」テスト)
3. 記入が終わったら説明コメントを削除する
4. Claude Code で `/memory` を開き、AGENTS.md が読み込まれていることを確認する

## 書いてはいけないもの

グローバル設定 (~/.claude/CLAUDE.md / ~/.codex/AGENTS.md) が常時ロードされるため、
以下をプロジェクトファイルに再掲しない (ドリフトの原因になる):

- 言語ルール (日本語出力など) / uv / 絵文字 3 種 / 全角カッコ禁止
- コミットメッセージ形式 / Git・PR 運用 / レビュー実行 (/popr)

例外: チームメンバーもエージェントを使うリポジトリでは、メンバー共通で守るべき規約
(成果物の日本語統一など) を「実装規約」セクションに書いてよい。

## メンテナンス

- 旧世代ファイル (企画書型・300 行超) をこの構成へ移行する際は、ロードマップ/ビジネスモデルは
  docs/ へ、条件付きの長い手順は skill へ逃がす
- AGENTS.md と CLAUDE.md を同一内容で持つ既存プロジェクトは、CLAUDE.md を削除するか、Claude Code 固有の行と `@AGENTS.md` だけを残して AGENTS.md へ寄せる
- このテンプレートを更新しても、各プロジェクトへコピー済みのファイルには反映されない
- テンプレートの正本はこのリポジトリ (Agents) で管理する。ローカル同期 (`sync-from-local.sh` / `apply-to-local.sh`) の対象外
