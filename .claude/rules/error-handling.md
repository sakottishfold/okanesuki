# エラーハンドリング規約

## API (NestJS)
- NestJS 組み込み例外を使用
- HttpExceptionFilter でキャッチ
- 外部依存のエラーはログに記録

## Web (Next.js)
- Server Actions: エラーを返り値で返す
- error.tsx: ルートレベルのエラーバウンダリ
- 意味のあるエラーメッセージをユーザーに表示

## 共通
- 外部 API 呼び出しは必ずエラーハンドリング
- 予期しないエラーは握りつぶさずログに出す
