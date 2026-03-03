# Agent Worklog

`Agent Worklog` は、AIエージェント作業を**長期的に永続運用**するためのテンプレートです。

## このテンプレートの本当の目的
この仕組みは、次の問題を解決するために作られています。
- コンテキストウィンドウの限界で、過去の文脈が落ちる
- セッション途中でAIが停止する
- 別のAIエージェントに引き継ぐ必要がある

その時でも、記録を読み戻せば、特定作業をすぐ再開できます。

## 想定するAIエージェント
- Codex CLI
- Claude Code
- その他、`AGENTS.md` を先に読むタイプのAIエージェント

## 仕組みの中核
- `AGENTS.md`:
  - エージェントが最初に読む運用ルール
  - 何をどの順番で更新するかを定義
- `WORKLOG.md`:
  - 全タスクの現在地（planned / in-progress / complete / rejected）
- `task/*.md`:
  - タスクの目的・要件・成果物を定義
- `plan/*.md`:
  - 実装手順・マイルストーン・判断ログを定義

## フォルダ構成
- `AGENTS.md`
- `WORKLOG.md`
- `task/00-template.md`
- `plan/00-template.md`

## 使い方（最短）
1. AIは最初に `AGENTS.md` を読む
2. `WORKLOG.md` を確認して、現在のタスク状態を把握する
3. 新規依頼なら `task/xx-*.md` を作る
4. 次に `plan/xx-*.md` を作る
5. 実装中は `WORKLOG.md` を更新し続ける
6. 迷った判断は `plan` 側の Decision Log に残す

## なぜこれで再開しやすくなるか
- 目的は `task` に残る
- 手順は `plan` に残る
- 進捗は `worklog` に残る
- ルールは `agents` に残る

つまり、AIが変わっても、停止しても、同じ場所から再起動できます。

## ステータス定義
- `planned`: 予定（未着手）
- `in-progress`: 実行中
- `complete`: 完了
- `rejected`: 中止/却下

## 公開時の注意
- 機密情報や個人情報は入れない
- 初期テンプレートはそのまま配布し、利用先でカスタマイズする
