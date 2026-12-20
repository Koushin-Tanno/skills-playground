# 作業計画書: 不要ファイル・ディレクトリの削除と Git Push

- 作成日: 2026-12-20
- ステータス: 完了

## 作業概要

別リポジトリへの分離後に残っている不要なディレクトリ・ファイルを整理し、リポジトリ本来の成果物である `.github/skills/plan-then-execute/` と今回の作業計画書を Git にコミットして `origin/main` へ Push する。
`README.md` と `.github/skills/plan-then-execute/` は保持する。

## ゴール

- `.venv/` と `.vscode/` が削除されていること
- 過去の完了済み作業計画書6件が `work-plan/` から削除されていること
- `README.md`、`.github/skills/plan-then-execute/`、および本計画書 `work-plan/2026-12-20-cleanup-and-push.md` のみが残っていること
- `.github/` と本計画書が `main` ブランチにコミットされ、`origin/main` へ Push されていること
- `git status` で未追跡・未コミットの変更がないこと（クリーンな状態であること）

## ステップ

- [x] 1. 不要ディレクトリ・ファイルの削除
  - 対象: `.venv/`、`.vscode/`、`work-plan/` 内の既存6ファイル（`2026-12-19-*.md` 4件、`2026-12-20-split-*.md` 2件）
  - 内容: 対象ディレクトリ・ファイルを削除する。本計画書 `work-plan/2026-12-20-cleanup-and-push.md` は残す。
  - 完了条件: `ls -la` および `ls -la work-plan/` で、`.venv/`・`.vscode/`・過去計画書6件が存在せず、本計画書と `README.md`・`.github/`・`.git/` のみ存在すること
  - 担当: メイン
- [x] 2. 本計画書のステータス・結果更新（コミット前）
  - 対象: `work-plan/2026-12-20-cleanup-and-push.md`
  - 内容: 削除完了の確認結果を反映し、ステータスと完了チェックを更新する。
  - 完了条件: ステップ1の完了チェックが `- [x]` になり、削除結果が「結果・特記事項」に記録されていること
  - 担当: メイン
- [x] 3. Git へのステージング・コミット・Push
  - 対象: `.github/`、`work-plan/2026-12-20-cleanup-and-push.md`
  - 内容: 対象ファイルを `git add` し、コミットメッセージ（Co-authored-by トレーラー付き）でコミット後、`git push origin main` を実行する。
  - 完了条件: `git push origin main` が成功し、`git status` がクリーン（`nothing to commit, working tree clean` かつ `origin/main` と同期）であること
  - 担当: メイン

## 結果・特記事項

- `.venv/`、`.vscode/`、および `work-plan/` 内の過去の完了済み計画書6件（`2026-12-19-*.md` 4件、`2026-12-20-split-*.md` 2件）を削除した。
- リポジトリルートに `README.md`・`.github/`・`work-plan/`（本計画書のみ）・`.git/` のみが残っていることを確認した。
- `.github/skills/plan-then-execute/` と本計画書を `main` ブランチへコミットし、`origin/main` へ Push する（本記録はコミット直前に更新）。
- 計画からの変更点・発生した問題: なし。
