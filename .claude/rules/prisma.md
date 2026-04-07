# Prisma / DB 規約

## マイグレーション
- `pnpm db:generate` → `pnpm db:migrate` の順
- シードは `packages/db/prisma/seed.ts`

## 命名
- カラム: camelCase
- テーブル: @@map("snake_case_plural")
- Enum: PascalCase

## インデックス
- よく検索されるカラムにインデックスを付与
- 複合インデックスはクエリパターンに合わせる

## 型安全
- @okanesuki/db パッケージ経由で PrismaClient を import
- Enum は Prisma スキーマで定義
