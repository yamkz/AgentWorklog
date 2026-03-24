---
name: agent-worklog
description: |
  リポジトリでの開発タスクを構造化して永続管理するワークログシステム。AGENTS.md/CLAUDE.md、WORKLOG.md、task/、plan/ を使い、タスクの要件定義→計画→実装→完了を追跡可能にする。
  トリガー: (1) リポジトリで新規の開発タスクや機能実装を依頼された時、(2) 既存プロジェクトで継続的な開発作業を行う時、(3)「worklog セットアップして」「タスク管理の仕組み入れて」と言われた時、(4) リポジトリにAGENTS.mdやWORKLOG.mdが既に存在する時。
  NOT for: ワンライナーの修正、コードレビューのみ、ファイル閲覧のみなど、実装を伴わない軽微な作業。
---

# Agent Worklog

AIエージェントの開発作業を**長期的に永続運用**するための構造化ワークログシステム。
コンテキストウィンドウの限界・セッション中断・エージェント交代があっても、記録を読み戻せばすぐ再開できる。

## セットアップ

対象リポジトリに以下のファイルが存在しない場合、`assets/` 内のテンプレートをコピーして初期化する。

```
{repo-root}/
├── AGENTS.md        ← assets/AGENTS.md をコピー
├── CLAUDE.md        ← AGENTS.md と同一内容でコピー（Claude Code用）
├── WORKLOG.md       ← assets/WORKLOG.md をコピー
├── task/
│   └── 00-template.md  ← assets/task/00-template.md をコピー
└── plan/
    └── 00-template.md  ← assets/plan/00-template.md をコピー
```

- `AGENTS.md` と `CLAUDE.md` は同一内容。両方置くことで Codex CLI / Claude Code どちらでも自動読み込みされる。
- 既にファイルが存在する場合はスキップし、既存の内容を尊重する。
- テンプレート（`00-template.md`）は絶対に上書きしない。

## ワークフロー

セットアップ完了後、`AGENTS.md` に記載されたルールに従って作業を進める。要約：

### 新規タスク
1. ユーザーと対話して要件を詰める（TASK テンプレートの全項目を埋める）
2. `task/{nn}-{name}.md` を作成 → WORKLOG を `planned` に更新
3. PLAN.md を作成してユーザーに全体像を共有 → WORKLOG の MILESTONE を `planned` に更新
4. ユーザーの承認後に実装開始

### 実装中
- WORKLOG の該当 TASK/MILESTONE を `in-progress` に変更
- MILESTONE 完了ごとに `complete` へ更新
- 判断に迷った点は PLAN.md の DECISION LOG に記録

### ステータス
- `planned` → `in-progress` → `complete`
- 中止時は `rejected`

## テンプレート参照パス

スキルディレクトリからの相対パス:
- `assets/AGENTS.md` — エージェント動作ルール
- `assets/WORKLOG.md` — ワークログ初期状態
- `assets/task/00-template.md` — タスク定義テンプレート
- `assets/plan/00-template.md` — 実行計画テンプレート
