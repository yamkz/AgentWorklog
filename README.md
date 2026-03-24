# Agent Worklog

AIエージェントの開発作業を**長期的に永続運用**するためのワークログシステム。

コンテキストウィンドウの限界、セッション中断、エージェント交代——どんな状況でも、記録を読み戻せばすぐ再開できます。

## 解決する課題

- コンテキストウィンドウの限界で過去の文脈が落ちる
- セッション途中でAIが停止する
- 別のAIエージェントに引き継ぐ必要がある

## 対応エージェント

- Codex CLI（`AGENTS.md` を自動読み込み）
- Claude Code（`CLAUDE.md` を自動読み込み）
- その他、`AGENTS.md` を先に読むタイプのAIエージェント

## フォルダ構成

```
your-project/
├── AGENTS.md          # エージェント動作ルール
├── CLAUDE.md          # AGENTS.md と同一内容（Claude Code用）
├── WORKLOG.md         # タスク進捗の現在地
├── task/
│   └── 00-template.md # タスク定義テンプレート
└── plan/
    └── 00-template.md # 実行計画テンプレート
```

## 使い方

### 手動セットアップ

1. このリポジトリのファイルをプロジェクトルートにコピー
2. `AGENTS.md` の内容で `CLAUDE.md` も作成
3. AIエージェントに開発タスクを依頼すると、自動的にワークログ運用が始まる

### OpenClaw スキルとして使う

[OpenClaw](https://github.com/openclaw/openclaw) ユーザーは `skill/` フォルダ内のスキルをインストールすると、リポジトリで開発タスクを依頼した時点で自動的にセットアップ・運用が始まります。

```bash
# skill/ フォルダ内の agent-worklog.skill を OpenClaw にインストール
```

## ワークフロー

### 1. 新規タスク
- ユーザーと対話して要件を詰める
- `task/{nn}-{name}.md` を作成 → WORKLOG を `planned` に更新
- `plan/{nn}-{name}.md` を作成 → ユーザーに全体像を共有
- 承認後に実装開始

### 2. 実装中
- WORKLOG の TASK/MILESTONE を `in-progress` → `complete` と更新
- 判断に迷った点は PLAN の DECISION LOG に記録

### 3. ステータス
| ステータス | 意味 |
|-----------|------|
| `planned` | 予定（未着手） |
| `in-progress` | 実行中 |
| `complete` | 完了 |
| `rejected` | 中止・却下 |

## なぜ再開しやすいのか

| 何が | どこに残る |
|------|-----------|
| 目的 | `task/` |
| 手順 | `plan/` |
| 進捗 | `WORKLOG.md` |
| ルール | `AGENTS.md` |

AIが変わっても、停止しても、同じ場所から再起動できます。

## ライセンス

MIT
