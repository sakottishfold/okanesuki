# okanesuki - 株式自動取引アプリ

## Tech Stack

- **Frontend:** Next.js (App Router) + Tailwind CSS
- **Backend:** NestJS + Prisma
- **DB:** PostgreSQL
- **Monorepo:** pnpm workspace
- **Lint/Format:** oxlint + oxfmt (メイン), ESLint (補完)
- **Pre-commit:** lefthook

## Project Structure

apps/web/     → Next.js フロントエンド
apps/api/     → NestJS API
packages/db/  → Prisma スキーマ + クライアント
packages/shared/ → 共通型定義・ユーティリティ

## Commands

| Command | Description |
|---------|-------------|
| `pnpm dev` | フロント + API 同時起動 |
| `pnpm dev:api` | API のみ起動 |
| `pnpm dev:web` | フロントのみ起動 |
| `pnpm setup` | 初回セットアップ |
| `pnpm db:migrate` | マイグレーション実行 |
| `pnpm db:generate` | Prisma Client 生成 |
| `pnpm db:seed` | シードデータ投入 |
| `pnpm docker:up` | PostgreSQL 起動 |
| `pnpm docker:reset` | DB リセット |

## Rules

- 日本語でコミュニケーション
- コミットメッセージは英語 (Conventional Commits)
- 既存パターンに従う
