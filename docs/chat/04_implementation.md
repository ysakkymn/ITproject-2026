# チャット機能 実装手順書（`docs/chat/04_implementation.md`）

> **前提注記**：本手順書は、実際のプロジェクト情報（`package.json`、ファイルツリー、起動ファイル、TODO実装例、DB接続・エラー処理、`vercel.json`、Vercel設定）および `02_requirements.md`・`03_design.md` の実ファイル内容がプレースホルダー状態のまま作成しています。既存パス・スクリプト名・環境変数名が未確認の箇所は **「要確認」** とし、確認方法を明記しています。環境変数の実値は記載しません。

---

## 全体の共通ルール・事前確認方法

### 不明な既存情報の調べ方
* **`package.json` のスクリプト・依存関係**：リポジトリルートで `cat package.json` を実行し、`"scripts"`（起動/ビルドコマンド）と `"dependencies"`（`express`, `ejs`, `pg`, `dotenv` 等）を確認します。
* **ファイルツリーと起動ファイル**：`git status` やディレクトリ一覧（例：`ls -la src` / `find src views public -maxdepth 3`）で既存ルート・TODO実装・DB接続・エラーハンドラーの場所を確認します。
* **DB接続・エラー処理**：既存DB接続モジュール（`DATABASE_URL` や `DATABASE_URL_POOLED` 等の環境変数名や `pg.Pool` 設定）と、4引数 `(err, req, res, next)` の共通エラーハンドラーを確認します。
* **Vercel設定・ログ**：`vercel.json` の有無を確認し、Vercel CLI（`vercel`）またはダッシュボードでプロジェクト設定（Fluid compute、環境変数、デプロイ状態、ログ）を確認します。

### セキュリティ・描画・起動の基本原則
* **秘密情報**：DB接続文字列・共有ストア接続情報・シークレット等は**サーバー側コードのみ**で `process.env.*` から読み込み、ブラウザJS・EJS・ログ・クライアント応答へ出力しません。
* **描画エスケープ**：EJSでは `escape` される `<%= ... %>` を使い、ブラウザJSでは DOM 要素への文字列反映に `textContent` を使用します。
* **ポート二重待機防止**：既存の起動処理と Socket.IO をアタッチする `http.Server` が**同じポートで二重に `listen()` しない**よう、サーバー生成・リスン箇所を一元化します。
* **WebSocket限定**：クライアント・サーバーともに `transports: ['websocket']` を指定します。

### 参照する Vercel 公式資料（確認日：2026年12月8日）
* WebSockets：`https://vercel.com/docs/functions/websockets`
* Fluid compute：`https://vercel.com/docs/fluid-compute`
* Configuring Maximum Duration for Vercel Functions：`https://vercel.com/docs/functions/configuring-functions/duration`
* Vercel Functions Limits：`https://vercel.com/docs/functions/limitations`

---

## 工程A：既存アプリ動作確認・ブランチ作成・`socket.io` 追加・`/chat` & WS接続確認・早期Vercelデプロイ

### 1. 目的
既存アプリの正常動作を確認したうえで作業ブランチを切り、`socket.io` を導入し、`/chat` 画面とWebSocket接続の疎通およびVercelへの早期デプロイ・接続確認を完了する。

### 2. 対応する REQ / DES
* `REQ-CHAT-001`, `REQ-CHAT-008`, `REQ-CHAT-010`, `REQ-CHAT-011`, `REQ-CHAT-012`
* `DES-CHAT-001`, `DES-CHAT-002`, `DES-CHAT-007`, `DES-CHAT-008`

### 3. 変更ファイル（既存パスは要確認）
* `package.json`（`socket.io` 追加）
* サーバー起動ファイル（例：`src/server.ts` / `src/app.ts`・**要確認**）
* チャットルーター・コントローラー・EJS（例：`src/routes/chat.router.ts`, `src/controllers/chat.controller.ts`, `views/chat/index.ejs`・**要確認**）
* ブラウザJS（例：`public/js/chat/client.js`・**要確認**）
* `vercel.json`（必要に応じて Fluid compute / `maxDuration` 設定・**要確認**）

### 4. 追加・変更する処理
* 既存DB接続（`DATABASE_URL` / `DATABASE_URL_POOLED` 等の既存利用変数・**要確認**）を再利用しつつ、Express `app` から `http.createServer(app)` を生成し、Socket.IO `Server` をアタッチする。ローカル実行時のみ `listen()` し、Vercel環境ではサーバーエクスポート構成にする。
* Socket.IOサーバー・クライアント双方で `transports: ['websocket']` を指定する。
* `/chat` ルートでEJS（`<%= ... %>` 使用）を返し、ブラウザJSからWebSocket接続して接続ログを確認する。

#### 最小コード例（起動・WS限定接続・EJS）
```ts
// サーバー起動構成の例（既存ファイル名・既存DB接続は要確認）
import http from 'http';
import { Server as SocketIOServer } from 'socket.io';
import app from './app'; // 既存Express app（要確認）

export const httpServer = http.createServer(app);

export const io = new SocketIOServer(httpServer, {
  transports: ['websocket'],
});

io.on('connection', (socket) => {
  console.log('[chat:ws] connected:', socket.id);
  socket.on('disconnect', (reason) => {
    console.log('[chat:ws] disconnected:', socket.id, reason);
  });
});

if (!process.env.VERCEL) {
  const port = Number(process.env.PORT || 3000);
  httpServer.listen(port, () => {
    console.log(`[server] listening on http://localhost:${port}`);
  });
}

export default app;