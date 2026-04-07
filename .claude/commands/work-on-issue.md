---
name: work-on-issue
description: GitHub Issue を読み込み、ブランチ作成から PR 作成まで一気通貫で実施する。
argument-hint: "[issue-number]"
---

GitHub Issue を読み込み、ブランチ作成から PR 作成まで一気通貫で実施する。

引数: Issue番号 (例: `/work-on-issue 42`)

## 手順

1. `gh issue view $ARGUMENTS --json title,body,labels,assignees` で Issue を取得
2. Issue の内容を分析し、関連するドキュメントを特定する
3. `git switch -c feat/issue-{番号}-{slug}` でブランチ作成（slug は Issue タイトルから英語で短く生成）
4. 実装計画を立てる（大きい場合は writing-plans skill を使用）
5. 実装 → テスト → コミット（Conventional Commits、本文に `refs #番号`）
6. `gh pr create` で PR 作成。本文に:
   - Closes #番号
   - 変更サマリ
   - テスト計画
