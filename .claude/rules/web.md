# Frontend (Next.js) 規約

## ルーティング
- App Router 使用（pages/ は使わない）
- Server Components をデフォルトに、"use client" は必要最小限

## データフェッチ
- Server Components で BFF パターン（API 直接呼び出し）
- クライアントからは `/api/` プロキシ経由で NestJS API を呼ぶ

## スタイリング
- Tailwind CSS のみ（インラインスタイル禁止）
- shadcn/ui コンポーネントを活用
- cn() ユーティリティでクラス結合

## コンポーネント
- 機能ベースのディレクトリ構成
- 共通 UI は `components/ui/` に配置
