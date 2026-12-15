# チャット機能 詳細設計書（`docs/chat/03_design.md`）

> **前提注記**：本設計書は、入力プレースホルダー（`【01_request.md と 02_requirements.md】`、`【サーバー起動箇所、TODOの構成、DB接続・エラー処理、前段で決めた仕様、package.json、vercel.json（存在する場合）、Vercel設定】`）が実ファイル未添付のまま作成されています。既存TODO・DB接続・サーバー起動・Vercel設定に関する実パス・実実装詳細は **「要確認」** として明示し、前段の `02_requirements.md`（`REQ-CHAT-001`〜`012`）および Express・TypeScript・EJS・PostgreSQL・Socket.IO・Vercel（Fluid compute）の標準設計に基づいて定義しています。

---

## 1. 設計項目と要件の対応一覧（`DES-CHAT-xxx` ↔ `REQ-CHAT-xxx`）

| 設計ID | 対応要件ID | 設計領域 | 設計概要 |
| :--- | :--- | :--- | :--- |
| `DES-CHAT-001` | `REQ-CHAT-001`, `REQ-CHAT-008` | レイヤ構成・ルーティング・EJS | Router / Controller / Service / Model 分割、EJS画面描画、`/chat`・`/api/chat/*`・静的ファイル登録順と404/エラーハンドラー共存 |
| `DES-CHAT-002` | `REQ-CHAT-001`, `REQ-CHAT-002`, `REQ-CHAT-003`, `REQ-CHAT-004`, `REQ-CHAT-005` | HTTP / Socket.IO 契約 | HTTPエンドポイントとSocket.IOイベントの入出力・認可（参加資格検証）・ack・エラー契約、接続とルーム参加の分離 |
| `DES-CHAT-003` | `REQ-CHAT-002`, `REQ-CHAT-003`, `REQ-CHAT-004` | PostgreSQL スキーマ・クエリ | `chat_messages` テーブル設計、パラメータ化SQL、ルーム別最新20件の取得と古い順（昇順）整形 |
| `DES-CHAT-004` | `REQ-CHAT-001`, `REQ-CHAT-002`, `REQ-CHAT-003`, `REQ-CHAT-004`, `REQ-CHAT-005`, `REQ-CHAT-011` | ライフサイクル・同期・リスナー管理 | 入室〜履歴取得〜検証〜DB保存〜配信〜切断〜再入室順序、IDベース新着マージ、再接続時のリスナー重複防止 |
| `DES-CHAT-005` | `REQ-CHAT-005`, `REQ-CHAT-009`, `REQ-CHAT-010`, `REQ-CHAT-011`, `REQ-CHAT-012` | 参加人数管理・マルチインスタンス同期 | 1台/複数台での席管理、共有状態（Redis/DB）による確保・更新・解放・異常終了回収、DB同期時の欠落/重複防止と間隔、2台検証手順 |
| `DES-CHAT-006` | `REQ-CHAT-006`, `REQ-CHAT-007`, `REQ-CHAT-008` | 入力検証・XSS・シークレット・エラー | 型・前後空白・文字数検証、EJS/DOMエスケープ、サーバー専用環境変数、HTTP/Socketエラー処理と回帰観点 |
| `DES-CHAT-007` | `REQ-CHAT-009`, `REQ-CHAT-010`, `REQ-CHAT-011`, `REQ-CHAT-012` | Vercel / Fluid compute / WebSocket運用 | Vercel用HTTPサーバー公開・ローカル起動、WebSocket限定設定、パス設計、環境変数、Fluid compute・`maxDuration`、共有状態障害時拒否 |
| `DES-CHAT-008` | `REQ-CHAT-001`〜`REQ-CHAT-012` | モジュール分割・公式根拠 | Service/Model/ブラウザJS分割、Vercel公式ドキュメント参照と設計判断理由 |

---

## 2. アーキテクチャ責務・ルーティング登録順・既存ハンドラーへの影響（`DES-CHAT-001`）

### 2.1 レイヤ・ファイル責務（既存TODO構成を踏襲・要確認）
既存TODO機能の構成（具体的なファイル名・ディレクトリは **要確認**）に合わせ、チャット機能も以下の責務で分割します。

* **HTTPサーバー起動箇所**（例：`src/server.ts` / `src/index.ts`・**要確認**）：Express `app` と `http.Server` の生成、Socket.IO `Server` のアタッチ、DB/共有ストア初期化、グレースフルシャットダウン、ローカル `listen()` とVercel向けエクスポートの制御。
* **Router**（例：`src/routes/chat.router.ts`・**要確認**）：`/chat`（HTML/EJS描画）および `/api/chat/*`（履歴取得・状態確認等の補助HTTPエンドポイント）のルート定義とミドルウェア適用。ビジネスロジックは持たない。
* **Controller**（例：`src/controllers/chat.controller.ts`・**要確認**）：HTTPリクエストのパラメータ/ボディ抽出、入力の一次整形・検証呼び出し、Service呼び出し、HTTPステータス・JSON応答またはEJSレンダリングデータの組み立て、例外の `next(err)` 委譲。
* **Service**（例：`src/services/chat-room.service.ts`, `src/services/chat-message.service.ts`, `src/services/chat-presence.service.ts`・**要確認**）：チャット業務ルールの中核。参加資格（ルーム在席）検証、5人定員の確保/更新/解放/回収、前後空白・文字数・型ルール適用、DB保存と最新20件取得・昇順並べ替え、Socket.IOイベント発行のオーケストレーション。
* **Model**（例：`src/models/chat-message.model.ts`, `src/models/chat-presence.model.ts`・**要確認**）：PostgreSQL（`pg` Pool等）および共有状態ストア（Redis/DB）に対するクエリ実行とデータマッピング。業務判断は持たない。
* **EJSテンプレート**（例：`views/chat/index.ejs`・**要確認**）：`/chat` 画面のHTML骨格、初期描画用データ（満席状態やルーム情報などエスケープ済み値）、入力フォーム、メッセージ表示枠、クライアントJS読み込みの描画。
* **ブラウザJS**（例：`public/js/chat/client.js`, `public/js/chat/ui.js`, `public/js/chat/state.js`・**要確認**）：Socket.IOクライアント接続（WebSocket限定）、入室/送信/切断/再接続ハンドリング、初期/再接続履歴取得、IDベースの新着統合、満席表示と再試行、XSS安全なDOM描画。
* **SQL**（例：`sql/001_create_chat_messages.sql` 等・**要確認**）：テーブル・インデックス定義、およびパラメータ化クエリ定義。

### 2.2 実URL・ミドルウェア登録順と既存404・共通エラーハンドラーへの影響
Expressアプリケーションのミドルウェア/ルート登録順を厳守し、既存のTOP・TODO・AI質問・404・共通エラーハンドラーを壊さないようにします。

1. **共通前段ミドルウェア**（既存維持・要確認）：JSON/URLエンコードパーサー、セキュリティ/ロガー等。
2. **静的ファイル配信**（既存維持・要確認）：例 `/public/...` → 配信URL `/js/chat/...` または `/static/chat/...`（実マウントパスは既存構成に合わせる・**要確認**）。静的ファイルは `/chat` や `/api/chat/*` と衝突しない専用サブパスに配置する。
3. **既存ルート**（TOP、TODO、AI質問等・**要確認**）：既存パスの優先度・動作を維持。
4. **チャットルート**：
   * `GET /chat`：チャット画面（EJS）を返却。
   * `GET /api/chat/rooms/:roomId/messages`（またはクエリ指定）：参加資格を検証したうえで最新20件を返却。
   * `GET /api/chat/rooms/:roomId/status`（任意・必要時）：ルーム在席数/満席状態返却。
5. **Socket.IO ハンドラー**：デフォルトパス `/socket.io`（または専用パス `/socket.io/chat` 等・第8章参照）で `http.Server` にアタッチ。Expressの404/エラーミドルウェアとは独立したSocket接続ライフサイクルで処理する。
6. **既存 404 ハンドラー**：上記いずれのExpressルートにも一致しない `/chat/...` や `/api/chat/unknown` 等の未定義パスは既存の404ハンドラーへ自然に到達させ、既存の404応答を返す。
7. **既存 共通エラーハンドラー**（4引数 `(err, req, res, next)`・**要確認**）：チャットルートの Controller / Service / Model から `next(err)` されたエラーは既存の共通エラーハンドラーへ集約し、既存のエラー応答形式・ステータス規約に合わせる。

---

## 3. HTTP契約・Socket.IOイベント契約・参加資格検証（`DES-CHAT-002`）

### 3.1 接続（Socket Connection）とルーム参加（Room Join）の分離
* **接続（Connect）**：Socket.IOクライアントがサーバーへWebSocketトランスポートで接続する段階。この時点ではどのチャットルームにも「参加済み（在席枠確保済み）」とはみなさない。
* **ルーム参加（Join Room）**：接続確立後にクライアントが対象ルーム（例：既定ルームまたは指定 `roomId`）への参加要求を送信し、共有状態（1ルーム5人上限）の確認・席確保に成功して初めて「ルーム参加者（参加資格あり）」となる。
* **切断（Disconnect）**：ソケット切断時は該当ルームの席解放/ハートビート失効対象となり、参加資格を失う（再接続時は改めてルーム参加・再同期を行う）。

### 3.2 HTTP エンドポイント一覧

| メソッド | パス | 認可・参加資格検証 | 正常応答 | 主なエラー応答 |
| :--- | :--- | :--- | :--- | :--- |
| `GET` | `/chat` | 既存認証がある場合は既存認証に従う（**要確認**）。ルーム席確保は画面表示時点またはSocket入室時に実施。 | `200 OK`（EJSレンダリング済みHTML） | 既存エラーハンドラーへ委譲（`500` 等） |
| `GET` | `/api/chat/rooms/:roomId/messages` | **必須**：要求元が対象ルームの有効な参加者（在席保持中・期限内）であることを検証。未参加/期限切れ/共有状態確認不可時は拒否。 | `200 OK`（`{ roomId, messages: [...] }` 古い順最大20件） | `400`（不正 `roomId`）、`403`（ルーム未参加/参加資格なし）、`503`（共有状態/DB利用不可）、`500`（その他） |
| `GET` | `/api/chat/rooms/:roomId/status` | 既存認証がある場合は従う（**要確認**）。在席数・満席フラグ・最大定員（5）を返却。 | `200 OK`（`{ roomId, count, capacity: 5, isFull }`） | `400`（不正 `roomId`）、`503`（共有状態利用不可）、`500` |

### 3.3 HTTPで履歴を返す場合の参加資格検証方法
HTTPエンドポイント（`GET /api/chat/rooms/:roomId/messages`）で履歴を返却する際は、**「単にHTTPリクエストが来た」だけでは返さず**、以下の手順で要求元の参加資格を検証します。
1. **参加トークン/セッション識別子の提示**：ルーム参加（`chat:join`）成功時にサーバーが発行した参加トークン（例：署名付きトークンまたはセッション/ソケット紐付けIDを `Authorization` / カスタムヘッダーまたはクッキーで送信・**要確認**）を要求に含める。
2. **共有状態での在席照合**：サーバーは共有状態ストア（Redis/DB）を参照し、提示された参加識別子が指定 `roomId` に紐づく**有効な在席レコード（未期限切れ・未退出・5人枠内）**として登録されているかを確認する。
3. **未検証・不一致・期限切れ・共有状態障害時の扱い**：該当レコードが存在しない場合や共有状態を確認できない場合は、履歴を返さず `403 Forbidden`（または `503 Service Unavailable`）で拒否する。

### 3.4 Socket.IO イベント一覧

| イベント名 | 送信元 | 受信先 | Payload（要旨） | Ack 応答 | 失敗時の挙動 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `chat:join` | Client | Server | `{ roomId, username, participantToken? }` | `{ ok: true, roomId, participantId, participantToken, count, capacity: 5, messages }` または `{ ok: false, code, message }` | 満席（5人到達）時は `FULL` で拒否し画面に満席表示。入力不正は `INVALID_INPUT`。共有状態障害時は `UNAVAILABLE` で拒否。 |
| `chat:leave` | Client | Server | `{ roomId, participantId }` | `{ ok: true }` または `{ ok: false, code, message }` | 席解放を実行し、エラー時はackで通知（切断時も自動回収）。 |
| `chat:heartbeat` | Client | Server | `{ roomId, participantId }` | `{ ok: true, expiresAt }` または `{ ok: false, code }` | 席のTTL/最終生存時刻を更新。失効時は再入室を促す `code` を返却。 |
| `chat:message:send` | Client | Server | `{ roomId, participantId, content }` | `{ ok: true, message }` または `{ ok: false, code, message }` | 未参加/資格なしは `FORBIDDEN`、型/空白/文字数は `INVALID_INPUT`、DB保存失敗は `DB_ERROR`、共有状態不可は `UNAVAILABLE` をackで返し配信しない。 |
| `chat:message:new` | Server | Room Clients（`roomId` ルーム参加者） | `{ id, roomId, username, content, createdAt }` | なし（クライアント側でID重複排除・最新20件反映） | 配信失敗時はサーバーログ記録。クライアントは再接続時に最新20件を再取得して補完。 |
| `chat:presence:update` | Server | Room Clients（`roomId` ルーム参加者） | `{ roomId, count, capacity: 5, isFull }` | なし | 参加・退出・回収時に同一ルームへ現在人数を通知。 |
| `chat:error` | Server | Target Client | `{ code, message }` | なし | 致命的または非同期処理中のエラーを該当クライアントへ通知し画面表示。 |

---

## 4. PostgreSQL スキーマ・クエリ設計（`DES-CHAT-003`）

### 4.1 テーブル定義（`chat_messages`）
既存テーブル命名規則（TODOテーブル名等・**要確認**）に合わせて調整可能ですが、基本構造は以下とします。

| 列名 | 型 | 制約 / Null可否 | 説明 |
| :--- | :--- | :--- | :--- |
| `id` | `BIGSERIAL`（または `BIGINT GENERATED ALWAYS AS IDENTITY`） | `PRIMARY KEY` | メッセージ一意識別子・作成順序の基準 |
| `room_id` | `VARCHAR(64)` | `NOT NULL` | チャットルーム識別子 |
| `username` | `VARCHAR(64)` | `NOT NULL` | 投稿者表示名（前後空白処理・文字数検証済み） |
| `content` | `TEXT` | `NOT NULL` | コメント本文（前後空白処理・文字数検証済み） |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT NOW()` | サーバー側記録の投稿日時（UTC/TZ付き） |

### 4.2 インデックス設計
* ルームごとの最新メッセージ高速取得のため、複合インデックスを作成します。
  * `idx_chat_messages_room_id_id`：`(room_id, id DESC)`（または `(room_id, created_at DESC, id DESC)`）
  * 同一 `created_at` 発生時の決定的な順序保証のため、`id` をタイブレーカーとして含めます。

### 4.3 クエリ方針と「最新20件を選び、古い順に表示する」方法
* **全SQLパラメータ化**：ユーザー入力値・`roomId`・`LIMIT` 値（`20`）は必ずプレースホルダー（`$1`, `$2` 等）でバインドし、文字列連結によるSQLインジェクションを防止します。
* **最新20件の抽出と古い順（昇順）整形**：
  1. SQLサブクエリで対象ルームのレコードを `id DESC`（または `created_at DESC, id DESC`）で並べ替え、`LIMIT $2`（`20`）で**新しい方から20件**を抽出します。
  2. 外側クエリ（または取得後のService/配列処理）で `ORDER BY id ASC`（または `created_at ASC, id ASC`）に並べ替え、**古いもの→新しいもの（昇順）**で返却・表示します。

```sql
-- 例：room_id = $1 の最新20件を抽出し、古い順（昇順）で返すパラメータ化クエリ
SELECT id, room_id, username, content, created_at
FROM (
  SELECT id, room_id, username, content, created_at
  FROM chat_messages
  WHERE room_id = $1
  ORDER BY id DESC
  LIMIT $2
) AS recent_messages
ORDER BY id ASC;