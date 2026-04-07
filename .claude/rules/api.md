# API (NestJS) 規約

## モジュール構成
- 機能ごとに `src/modules/{feature}/` にモジュールを作成
- 各モジュールは `{feature}.module.ts`, `{feature}.controller.ts`, `{feature}.service.ts` を含む
- DTOs は `dto/` サブディレクトリに配置

## バリデーション
- class-validator + class-transformer でリクエストバリデーション
- ValidationPipe はグローバルで有効化済み（whitelist: true, transform: true）

## エラーレスポンス
- NestJS 組み込み例外を使用（HttpException, NotFoundException 等）
- 統一フォーマット: `{ statusCode, message, error }`

## ガード・デコレータ
- 認証: `@UseGuards(AuthGuard)`
- パブリックエンドポイント: `@Public()` デコレータ
- カスタムデコレータは `src/common/decorators/` に配置
