# SRS — Module Auth & Users

> **Software Requirements Specification**（IEEE 830-1998 の構成をプロダクション向けに簡素化したもの）
> **Module:** Auth & Users (Authentication, Authorization, User & Profile Management)
> **Version:** 1.0.0
> **ステータス:** Baseline — 現行実装から抽出
> **更新日:** 2026-04-14
> **関連リポジトリ:** `italent-be` (NestJS/Prisma/MongoDB), `italent-dev` (React Native Expo)

---

## 目次

1. [はじめに](#1-はじめに)
2. [全体概要](#2-全体概要)
3. [機能要件 (Functional Requirements)](#3-機能要件)
4. [非機能要件 (Non-Functional Requirements)](#4-非機能要件)
5. [ユースケース](#5-ユースケース)
6. [設計上の制約と前提](#6-設計上の制約と前提)
7. [受け入れ基準 (Acceptance Criteria)](#7-受け入れ基準)
8. [付録 — 用語集](#8-付録--用語集)
9. [Screen Mockups — 画面フロー](#9-screen-mockups--画面フロー)

---

## 1. はじめに

### 1.1. 目的
本ドキュメントは、iTalent プラットフォームにおける認証（authentication）、認可（authorization）、ユーザーアカウント管理（user lifecycle）、プロフィール（profile）を担う基盤コンポーネントである **Auth & Users モジュール** に対するソフトウェア要求仕様を規定する。本モジュールは、他のあらゆる業務モジュール（Casting、Community、Commerce 等）の前提（prerequisite）となる。

### 1.2. スコープ
本モジュールが提供する機能は以下の通り。
- メール + OTP 認証によるアカウント登録
- メール／ユーザー名 + パスワードによるログイン
- ソーシャルログイン（Google OAuth2 with PKCE、Facebook Access Token）
- パスワード忘れ／パスワードリセット
- JWT アクセス／リフレッシュトークンの発行とローテーション
- マルチデバイスのログインセッション管理（multi-session）
- 6 つのロール（`TALENT`、`RECRUITER`、`PRODUCER`、`ADMIN`、`SUPER_ADMIN`、`USER`）に基づくロールベースアクセス制御（RBAC）
- ロール別プロフィール管理（Talent Bio / Recruiter Bio / Producer Bio）
- アバター、カバー、デモリール、ポートフォリオプロジェクト、経歴のアップロード
- アカウントの論理削除（soft delete）
- ADMIN/SUPER_ADMIN 向けのユーザー管理 API

### 1.3. 想定読者
| 対象 | 利用目的 |
|---|---|
| Backend Engineer | エンドポイント、サービス、ガードの実装・保守 |
| Mobile Engineer | React Native アプリからの API 統合 |
| QA / Test Engineer | テストケース、E2E シナリオの設計 |
| Product Manager | スコープ・要件変更の追跡 |
| Security Reviewer | 脅威モデル、コンプライアンスのレビュー |
| DevOps / SRE | 環境変数、監視、インシデント対応の構成 |

### 1.4. 定義、略語
[付録 — 用語集](#8-付録--用語集) を参照。

### 1.5. 参考資料
- `database-design.md` — 本モジュールの DB スキーマ詳細
- `api-reference.md` — 各エンドポイントの request/response 詳細
- `prisma/schema.prisma` — データモデルの source of truth
- 構成: `italent-be/src/config/`（auth secrets、expires）

---

## 2. 全体概要

### 2.1. システムコンテキスト
iTalent は、**Talent**（俳優、モデル、KOL）、**Recruiter**（キャスティング採用担当）、**Producer**（プロデューサー／監督）をつなぐプラットフォームである。Auth & Users モジュールは、エコシステム全体のアイデンティティ基盤を提供する。

```
┌────────────────┐         ┌────────────────────────┐         ┌──────────────┐
│ Mobile (RN)    │  HTTPS  │  italent-be (NestJS)   │ Prisma  │  MongoDB     │
│ italent-dev    ├────────▶│  Auth & Users Module   ├────────▶│  Replica Set │
└────────────────┘  JWT    └──────────┬─────────────┘         └──────────────┘
                                      │
                           ┌──────────┼──────────┐
                           ▼          ▼          ▼
                      Google API  Facebook   MailService
                      (OAuth2)    Graph API  (SMTP)
```

### 2.2. 主要機能（high-level）
| # | 機能 | 概要 |
|---|---|---|
| F1 | メール登録 | 3 ステップ: OTP 要求 → OTP 検証 → プロフィール完成 |
| F2 | メールログイン | メール／ユーザー名 + パスワード → JWT トークンペア |
| F3 | Social Login | Google (PKCE/ID Token) または Facebook (access token) |
| F4 | Refresh Token | アクセストークンの期限切れ時に再ログインせず更新 |
| F5 | Logout | 現在のセッションまたは全セッションを取り消し |
| F6 | Forgot/Reset Password | hash と有効期限を含むメールリンク |
| F7 | Profile Management | bio、experience、project、demo、avatar の CRUD |
| F8 | RBAC | 保護エンドポイントに対するロール検証ガード |
| F9 | Admin User Management | ADMIN/SUPER_ADMIN によるユーザー CRUD、フィルタ／ページネーション付きリスト |

### 2.3. ユーザー特性
| Role | 説明 | 代表的な権限 |
|---|---|---|
| `USER` | ソーシャルログイン後、登録未完了時のデフォルト | 公開エンドポイントの閲覧のみ、complete-registration が必須 |
| `TALENT` | 仕事を探す俳優／モデル | Bio 作成・編集、demo アップロード、キャスティング応募 |
| `RECRUITER` | キャスティングを投稿する採用担当 | RecruiterBio 作成、キャスティング投稿、talent プロフィール閲覧 |
| `PRODUCER` | プロデューサー | ProducerBio 作成、project/ekip 管理 |
| `ADMIN` | 運営管理者 | ユーザー CRUD、プロフィール承認、モデレーション |
| `SUPER_ADMIN` | 最上位管理者 | 全権限 + システム構成 |

### 2.4. 外部依存
- **Google Identity Services** — OAuth2 + OpenID Connect
- **Facebook Graph API** — サーバーサイド `fb` SDK
- **内部 MailService** — OTP およびウェルカムメール用 SMTP
- **File Module** — avatar/cover/demo のストレージ（各 update エンドポイントで影響）

---

## 3. 機能要件

> 記号: **FR-AU-xxx**（Functional Requirement — Auth/Users）。

### 3.1. 登録 (Registration)

#### FR-AU-001 — メールで登録 OTP を送信
- **説明:** システムは `email` + `password` を受け取り、6 桁の OTP を生成して `User.otp` に保存し、メールを送信、`accountStatus = INACTIVE` の `User` レコードを作成する。
- **Input:** `email`（RFC 5322 形式で妥当）、`password`（`class-validator` の最小要件を満たす）。
- **Business rules:**
  - メールが既に存在し `accountStatus = ACTIVE` → `422` と `errors.email = 'emailAlreadyExists'` を返す。
  - メールが既に存在し `accountStatus = INACTIVE` → OTP の再送を許可（古い OTP を上書き）。
  - メールは常に `lowerCaseTransformer` で lowercase に正規化される。
- **Output:** `204 No Content`。

#### FR-AU-002 — OTP 検証
- **説明:** ユーザーは `email` + `otp` を送信し、システムは `User.otp` と照合する。
- **Output:** `{ valid: boolean }`。
- **セキュリティ上の注意:** OTP は verify 後に削除されない — complete-registration のステップで削除される（race condition 対策）。

#### FR-AU-003 — ユーザー名の利用可否チェック
- **説明:** `{ unique: boolean }` を返す — フォーム上のリアルタイムバリデーション UX に利用。
- **制約:** `username` は `@IsNotEmpty()`、`@MinLength()`（値は DTO `AuthCheckUsernameUniqueDto` から）。

#### FR-AU-004 — 登録完了
- **説明:** `email, otp, username, role, fullName` を受け取り、OTP を最終検証し、`Profile` を作成、`accountStatus = ACTIVE` に変更、`Session` を作成し、JWT ペアを発行する。
- **副作用:**
  - ウェルカムメール送信（non-blocking、失敗時は warning をログ出力）。
  - `status = DRAFT` の `Profile` レコードを作成。
- **Output:** `LoginResponseDto { token, refreshToken, tokenExpires, user }`。

### 3.2. ログイン (Login)

#### FR-AU-010 — メール／ユーザー名 + パスワードでログイン
- **Input:** `{ email?, username?, password, onlyAllowAdmin? }`。
- **Business rules:**
  - `email` または `username` のいずれか（最低 1 つ）が必須。
  - User は `authProvider = EMAIL` でなければならない — SSO で登録したユーザーは拒否され、正しい provider を案内するメッセージを返す。
  - `accountStatus` は `ACTIVE` でなければならない。
  - パスワードは `bcrypt.compare()` で検証。
  - `onlyAllowAdmin = true` かつ user が admin ロールを持たない場合 → `403`。
- **Output:** `LoginResponseDto`。

#### FR-AU-011 — Authorization Code + PKCE による Google ログイン
- **Input:** `{ code, codeVerifier }`。
- **Flow:**
  1. Google token endpoint で code → `access_token` + `id_token` を交換。
  2. `OAuth2Client.verifyIdToken()` で `id_token` の署名を検証。
  3. `email, sub (ssoId), name` を抽出。
  4. `validateSocialLogin()` — §3.2 FR-AU-013 を参照。

#### FR-AU-012 — ID Token による Google ログイン（native client）
- **Input:** `{ idToken }`。FR-AU-011 と同じだが step 1 を省略。

#### FR-AU-013 — Facebook ログイン
- **Input:** `{ accessToken }`。
- **Flow:** `fb.api('me', { fields: 'id,email,name' })` を呼び出し、`ssoId, email, name` を取得。

#### FR-AU-014 — Social Login 共通のアカウント link/create ロジック
- **アルゴリズム:**
  1. `(ssoId, authProvider)` で user を検索 — 見つかればログイン成功（SSO ID によるリンク）。
  2. `email` で user を検索 — 見つかり、かつ `authProvider` が異なる場合 → 元の provider の使用を要求するメッセージで **拒否**（account takeover 対策）。
  3. 見つからない場合 → `role = USER`、`accountStatus = ACTIVE`、`authProvider = GOOGLE | FACEBOOK`、`ssoId` で、パスワードなしの新規 user を作成。
  4. 新規 user はアプリを使う前に `POST /auth/sso/complete-registration` を呼び出し、`role` と `username` を選択する必要がある。

#### FR-AU-015 — SSO 登録完了
- **Guard:** `JwtGuard`（ソーシャルログイン後に `USER` ロールでログイン済みの user）。
- **Input:** `{ username, role }`。
- **Effects:** `User.username`、`User.role` を更新し、未作成なら `Profile` を作成。

### 3.3. Session & Token

#### FR-AU-020 — トークン発行
- **Access Token**: JWT HS256、payload `{ id, role, sessionId }`、有効期限は `config.auth.expires`（デフォルト想定 `15m`）。
- **Refresh Token**: JWT HS256、専用 secret（`config.auth.refreshSecret`）、payload `{ sessionId, hash }`、有効期限 `config.auth.refreshExpires`（想定 `7d`）。
- **Session record**: リフレッシュトークンと照合するため `hash` = `SHA256(random)` を保存。

#### FR-AU-021 — リフレッシュトークン
- **Guard:** `JwtRefreshGuard` — リフレッシュトークンの署名を検証。
- **ロジック:** `sessionId, hash` を取得 → `Session` を検索 → `Session.hash !== hash` なら `401`。妥当であれば hash をローテート（rotate）し、新しいトークンペアを発行。

#### FR-AU-022 — 現在のセッションをログアウト
- アクセストークンの payload 内の `sessionId` に対応する `Session` を削除。

#### FR-AU-023 — 他の全セッションをログアウト
- Service は `deleteByUserIdWithExclude(userId, exceptSessionId)` をサポートする —「他の全デバイスからログアウト」機能に対応。

### 3.4. Forgot / Reset Password

#### FR-AU-030 — パスワード忘れ
- **Input:** `{ email }`。
- **Effects:** `hash`（email + purpose を含む短期 JWT）を生成し、`{FRONTEND_URL}/reset-password?hash=...` のリンクを送信。
- **Response:** 常に `204`（メール存在有無の情報をリークしない）。

#### FR-AU-031 — パスワードリセット
- **Input:** `{ email, hash, password }`。
- **Effects:** `hash` を検証 → `User.password` を更新（bcrypt） → その user の全 session を無効化。

### 3.5. Profile Management

| FR ID | Endpoint | 説明 |
|---|---|---|
| FR-AU-040 | `POST /profile/update/avatar` | `fileId`（事前にアップロード済みのファイル）で avatar を更新 |
| FR-AU-041 | `POST /profile/update/bio` | ロール別 bio を upsert（Talent/Recruiter/Producer）— polymorphic |
| FR-AU-042 | `POST /profile/update/experience` | 経歴配列の upsert（position、projectName、start/end year） |
| FR-AU-043 | `POST /profile/update/project` | ポートフォリオ project の upsert（projectName、year、position、production） |
| FR-AU-044 | `POST /profile/update/demo-ids` | デモリール（fileId）リストの upsert |
| FR-AU-045 | `GET /profile` | Talent プロフィールの一覧／フィルタ（pagination） |
| FR-AU-046 | `GET /profile/recruiter` | Recruiter プロフィールの一覧／フィルタ |
| FR-AU-047 | `GET /profile/producer` | Producer プロフィールの一覧／フィルタ |
| FR-AU-048 | `GET /profile/:userId` | Public view — userId によるプロフィール閲覧 |

**Profile 共通のビジネスルール:**
- `Profile.status` は 2 値: `DRAFT`（作成時のデフォルト）と `APPROVED`（ADMIN 承認後、または自動承認条件を満たした後 — ロジックは moderation モジュール）。
- ファイルアップロードは **必ず** `files` モジュール経由で行う。profile モジュールは `fileId` のみを受け取る。

### 3.6. 現在のアカウント (Self-service)

| FR ID | Endpoint | Guard | 説明 |
|---|---|---|---|
| FR-AU-050 | `GET /auth/me` | JwtGuard | 現在の `User`（basic profile 付き）を返す |
| FR-AU-051 | `PATCH /auth/me` | JwtGuard | 自身の `email, password, fullName` を更新 |
| FR-AU-052 | `DELETE /auth` | JwtGuard | **Soft delete** — `User.deleted = true` にセットし、session を無効化 |

### 3.7. Admin User Management

| FR ID | Endpoint | Guard | 説明 |
|---|---|---|---|
| FR-AU-060 | `POST /users` | `@Roles(ADMIN, SUPER_ADMIN)` | Admin による user 作成（`USER` 以上のロール付与可能） |
| FR-AU-061 | `GET /users` | `@Roles(ADMIN, SUPER_ADMIN)` | `page, limit, role, status` フィルタ付きリスト |
| FR-AU-062 | `GET /users/:id` | JwtGuard | user の詳細取得（ログイン済みの全 user が基本情報を閲覧可能） |
| FR-AU-063 | `PATCH /users/:id` | `@Roles(ADMIN, SUPER_ADMIN)` | user の任意のフィールドを更新 |
| FR-AU-064 | `DELETE /users/:id` | `@Roles(ADMIN, SUPER_ADMIN)` | **Hard delete**（注: self-delete の soft delete とは異なる） |

---

## 4. 非機能要件

### 4.1. セキュリティ (NFR-SEC)

| ID | 要件 | 現状 |
|---|---|---|
| NFR-SEC-01 | パスワードは **bcryptjs** で salt ≥ 10 rounds でハッシュ化 | ✅ Implemented |
| NFR-SEC-02 | リフレッシュトークンは `Session` 内の `SHA256(hash)` で検証し、token reuse を防ぐ | ✅ Implemented |
| NFR-SEC-03 | OTP は 6 桁、TTL ≤ 10 分 | ⚠️ **推奨:** TTL を追加 — 現状 OTP に expiry フィールドがない |
| NFR-SEC-04 | `/forgot-password` でメール存在情報をリークしない | ✅ Always returns 204 |
| NFR-SEC-05 | SSO 登録ユーザーのメールログインを許可しない（account hijacking 対策） | ✅ Enforced |
| NFR-SEC-06 | JWT secret は access と refresh で別々にする | ✅ `auth.secret` vs `auth.refreshSecret` |
| NFR-SEC-07 | **Gap:** `/auth/email/login`、`/auth/email/register`、`/auth/forgot-password` の rate limiting | ❌ **未実装** — `@Throttle` なし、`@nestjs/throttler` の追加が必要 |
| NFR-SEC-08 | モバイルはトークンをセキュアなストレージに保存 | ⚠️ 現状は `AsyncStorage`（平文）— `expo-secure-store` への移行を推奨 |
| NFR-SEC-09 | 本番は HTTPS 必須 | ✅ (deploy レベルの関心事) |
| NFR-SEC-10 | パスワード／OTP／トークンを stdout にログ出力しない | ✅ Best practice — logger config の監査が必要 |
| NFR-SEC-11 | `class-validator` による入力制御 | ✅ DTO decorators |

### 4.2. パフォーマンス (NFR-PERF)

| ID | 要件 |
|---|---|
| NFR-PERF-01 | `POST /auth/email/login` の p95 は本番負荷下で ≤ 500ms |
| NFR-PERF-02 | `POST /auth/refresh` の p95 ≤ 200ms（DB read + JWT sign のみ） |
| NFR-PERF-03 | `GET /profile` はページあたり ≤ 50 items、p95 ≤ 800ms |
| NFR-PERF-04 | Session lookup にインデックスが必要（MongoDB `{ userId: 1 }` と `{ hash: 1 }`） |

### 4.3. 信頼性・可用性 (NFR-REL)

| ID | 要件 |
|---|---|
| NFR-REL-01 | メールサービス障害は登録フローを **ブロックしない**（キューまたは try/catch + ログ） |
| NFR-REL-02 | user の soft delete が他テーブルからの FK を壊さない（Session は保持または cascade） |
| NFR-REL-03 | Google/Facebook API ダウン時の graceful degradation — 明確な 503 エラーを返す |

### 4.4. スケーラビリティ (NFR-SCALE)
- ステートレス API（session は DB 保存）→ バックエンドインスタンス複数による水平スケール可能。
- MongoDB replica set は `userId` による sharding に対応可能。
- JWT がステートレスなため、sticky session は不要。

### 4.5. 保守性 (NFR-MAINT)
- NestJS のモジュール境界を遵守 — 各 feature は 1 モジュール。
- DTO は `class-validator` + `class-transformer` を使用 → 自動バリデーション。
- Service レイヤのテストカバレッジ最低 70%。

### 4.6. コンプライアンス (NFR-COMPLIANCE)
- GDPR／ベトナム情報セキュリティ法: user が自身を soft-delete できる（FR-AU-052）。
- PII（email、phoneNumber）は ADMIN 照会時にアクセス監査ログが必要（追加推奨）。

### 4.7. UX の可用性 (NFR-UX — mobile)
- `401` 遭遇時、user をログアウトする前にリフレッシュトークンを自動リトライ。
- アプリの cold start をまたいで認証状態を persist（AsyncStorage + AuthProvider rehydration）。
- Social login のリダイレクトフローは **必ず** 30 秒以内に完了、さもなければログイン画面にフォールバック。

---

## 5. ユースケース

### 5.1. UC-AU-001 — メールで登録

| 項目 | 内容 |
|---|---|
| **Actor** | Guest user（未アカウント） |
| **Precondition** | インターネット接続あり、妥当なメールアドレスあり |
| **Main Flow** | 1. User が Register 画面で email + password を入力。<br>2. Mobile が `POST /auth/email/register` を呼び出し。<br>3. BE は OTP を生成、`User(INACTIVE)` を保存、メールを送信。<br>4. User が OTP を入力。<br>5. Mobile が `POST /auth/email/check-otp` を呼び出し → `{ valid: true }`。<br>6. User が username、ロール（Talent/Recruiter/Producer）、fullName を入力。<br>7. Mobile が `POST /auth/email/check-username-unique` を呼び出し（realtime）。<br>8. Mobile が `POST /auth/email/complete-registration` を呼び出し。<br>9. BE が Profile を作成、status を ACTIVE に変更、トークン発行。<br>10. Mobile がトークンを保存、home に遷移。 |
| **Alt Flow A** | OTP 誤り → BE が `{ valid: false }` を返す → OTP 画面がエラーと「再送」ボタンを表示。 |
| **Alt Flow B** | Username が既存 → BE が `{ unique: false }` を返す → 画面は「続ける」ボタンをブロック。 |
| **Exception** | メールサービス失敗 → BE は INACTIVE user を作成し、エラーをログ、「メールを送信できません。再試行してください」のメッセージで 500 を返す。 |
| **Postcondition** | User は `accountStatus=ACTIVE`、Profile は `DRAFT`、Session が 1 つ active。 |

### 5.2. UC-AU-002 — Google ログイン (mobile)

| 項目 | 内容 |
|---|---|
| **Actor** | アカウント保有／未保有の user |
| **Main Flow** | 1. User が "Sign in with Google" をタップ。<br>2. `expo-auth-session` がブラウザを開き、user が Google で認証。<br>3. Google が `code` 付きでアプリにリダイレクト。<br>4. Mobile は `codeVerifier`（PKCE）を保持 → `POST /auth/google/login` を呼び出し。<br>5. BE が code を交換し ID token を検証。<br>6. BE は `validateSocialLogin()` を実行:<br>    - 既存 user（ssoId）あり → トークン発行。<br>    - Email が EMAIL provider の user と一致 → 422「このアカウントはメールで登録済みです。メールログインを使用してください」を返す。<br>    - 完全に新規 → `User(role=USER)` + トークンを作成。<br>7. Mobile がトークンを保存。<br>8. `role=USER` の場合 → ChooseRole 画面に遷移し、`POST /auth/sso/complete-registration` を呼び出し。 |

### 5.3. UC-AU-003 — サイレントなリフレッシュトークン

| 項目 | 内容 |
|---|---|
| **Actor** | Mobile app（自動、user 操作なし） |
| **Trigger** | 任意の API コールが `tokenExpired` で `401` を返す。 |
| **Main Flow** | 1. Axios interceptor が `401` を捕捉。<br>2. refreshToken で `POST /auth/refresh` を呼び出し。<br>3. 成功 → 新しい access token で元のリクエストをリトライ。<br>4. refresh が `401` を返す → AsyncStorage をクリアし、Login 画面に遷移。 |

### 5.4. UC-AU-004 — ADMIN が user を BAN する

| 項目 | 内容 |
|---|---|
| **Actor** | ADMIN または SUPER_ADMIN |
| **Main Flow** | 1. ADMIN がダッシュボードを開き、user を検索。<br>2. `PATCH /users/:id` で `{ accountStatus: 'INACTIVE' }`。<br>3. トークン保持中の user は有効期限までアクセストークンを使用できる。<br>4. トークン期限切れ時 → session が生存しているため refresh は機能する。<br>5. **改善提案:** ADMIN が user を BAN した際 → その user の Session を全削除する必要あり（feature gap）。 |

---

## 6. 設計上の制約と前提

### 6.1. 技術的制約
- **Backend:** Node.js ≥ 18、NestJS v10+、Prisma（MongoDB provider）、bcryptjs、passport-jwt。
- **Database:** MongoDB **replica set**（Prisma transactions に必須）。
- **Mobile:** React Native via Expo、`@react-native-async-storage/async-storage`、`expo-auth-session`。

### 6.2. 前提
- 本番環境はロードバランサで HTTPS terminated が常に有効。
- サーバー時刻は NTP で同期（JWT expiry のため重要）。
- File Module（avatar/demo のアップロード）は profile エンドポイント呼び出し前に利用可能。

### 6.3. 法的制約
- ベトナムのサイバー情報セキュリティ法に準拠: PII 保存前に明示的な告知。
- user の同意なしに PII を第三者へ販売／共有しない。

### 6.4. Out of scope
- MFA (Multi-Factor Authentication) — 将来ロードマップ。
- エンタープライズ向け SAML/LDAP SSO — 将来ロードマップ。
- バックエンド側のパスワード強度メーター — 現状は class-validator のデフォルトに依存。
- 生体認証ログイン (Face ID / Touch ID) — モバイル独自機能、未実装。

---

## 7. 受け入れ基準

各 FR にはテストケースが伴う必要がある。ここではモジュールレベルの acceptance criteria を列挙する。

### 7.1. 登録・ログイン
- [ ] 新規 user が妥当なメールで登録成功 → ≤ 30 秒以内に OTP メールを受信。
- [ ] user が OTP を 5 回誤入力 → 15 分間の OTP 再要求ロックを **推奨**（現状 gap）。
- [ ] パスワードを 5 回誤入力してログイン失敗 → 15 分間ロックを **推奨**（gap）。
- [ ] ログイン成功で `token, refreshToken, tokenExpires, user` を返す。
- [ ] `accountStatus=INACTIVE` の user はログイン不可。

### 7.2. Social Login
- [ ] 新規 Google user → `role=USER` のアカウントを作成し、complete-registration 強制。
- [ ] email 登録 user が同じ email で Google ログインを試行 → 明確に拒否。
- [ ] 期限切れ access token での Facebook ログイン → 401 を返す。

### 7.3. Session & Token
- [ ] Access token 期限切れ → refresh 成功。
- [ ] Logout → session 削除、古い refresh token は使用不可。
- [ ] デバイス B のログインでデバイス A はログアウトされない。

### 7.4. Profile
- [ ] Talent が Bio を upsert → `Profile` の status = `DRAFT`。
- [ ] Admin が承認 → status = `APPROVED`。
- [ ] 不正な avatar アップロード（fileId 不在）→ 422。

### 7.5. RBAC
- [ ] `USER` が `POST /users` を呼ぶ → 403。
- [ ] `TALENT` が `GET /profile/recruiter` を呼ぶ → 200（public-ish）。
- [ ] `ADMIN` が user を soft-delete → 旧 user はログイン不可だが `User` レコードは `deleted=true` で DB に残存。

---

## 9. Screen Mockups — 画面フロー

> **ソース:** ソースコード `italent-dev/app/auth/*`、`app/main/profile/*`、`app/main/setting/*` から再構成 — 実アプリの実行時スクリーンショットでは **ない**。
> **画像:** [`screenshots/`](./screenshots/) に 13 枚の PNG — [`_source.html`](./screenshots/_source.html) から Chrome headless でレンダリングし、`sips` でクロップ。再現: `chrome --headless --screenshot=_full.png --window-size=460,12200 file://_source.html` → `sips --cropToHeightWidth 820 420 --cropOffset $Y 20` でクロップ。
> **目的:** PM/QA/Dev が UI フローを把握し、§3 の FR ID にマッピングできるようにする。

### 9.1. 全体ナビゲーション図

```
                    ┌──────────────────┐
                    │  [1] Login       │
                    │   (LoginForm)    │
                    └───┬───┬────┬─────┘
         "今すぐ登録"     │   │    │ "パスワードを忘れた？"
           ┌────────────┘   │    └─────────────┐
           ▼                │ Google/FB btn    ▼
    ┌──────────────┐        │           ┌──────────────┐
    │ [2] Register │        │           │ [6] Forgot   │
    │    Email     │        │           │   Password   │
    └──────┬───────┘        │           └──────┬───────┘
           ▼                │                  ▼
    ┌──────────────┐        │           ┌──────────────┐
    │ [3] OTP      │        │           │ [7] OTP Pwd  │
    │  Verify      │        │           │   Verify     │
    └──────┬───────┘        │           └──────┬───────┘
           ▼                │                  ▼
    ┌──────────────┐  ┌───────────────┐ ┌──────────────┐
    │ [4] Complete │  │ [5] SSO       │ │ [8] Reset    │
    │   Register   │  │   Complete    │ │   Password   │
    └──────┬───────┘  └───────┬───────┘ └──────┬───────┘
           │                  │                 │
           ▼                  ▼                 ▼
    ┌──────────────────────────────────────────────────┐
    │         [9] Register Success → /main/(tabs)      │
    └──────────────────────────────────────────────────┘
                              │
                              ▼
    ┌──────────────────────────────────────────────────┐
    │  [10] Profile View  ◀─────▶  [13] Setting        │
    │    (avatar, bio,              (change pwd,       │
    │     tabs, portfolio)           logout, delete)   │
    └───────┬──────────────────────────────────────────┘
            │ Edit button
            ▼
    ┌──────────────┬──────────────┬──────────────┐
    │ [10] Edit    │ [11] Edit    │ [12] Edit    │
    │   Talent     │  Recruiter   │   Producer   │
    └──────────────┴──────────────┴──────────────┘
```

---

### 9.2. [Screen 1] Login — `/auth (LoginForm)`

<img src="./screenshots/screen-01.png" alt="iTalent ログイン画面" width="380"/>

**機能要件へのマッピング:**

| UI element | FR ID | Endpoint / Action |
|---|---|---|
| Email + Password 入力 + "ログイン" | `FR-AU-010` | `AuthEmailLoginDto` で `POST /auth/email/login` |
| "パスワードを忘れた？" | `FR-AU-030` | ForgotForm (Screen 6) へ遷移 |
| Google ボタン | `FR-AU-011` | PKCE フロー → `POST /auth/google/login` |
| Facebook ボタン | `FR-AU-013` | `POST /auth/facebook/login` |
| "今すぐ登録" | `FR-AU-001` | RegisterForm (Screen 2) へ遷移 |

**⚠️ 注意すべき NFR Gap:** `NFR-SEC-07`（rate limit 未実装）、`NFR-SEC-08`（`AsyncStorage` 平文保存 — `expo-secure-store` を推奨）。

---

### 9.3. [Screen 2] Register — Step 1 Email — `/auth (RegisterForm)`

<img src="./screenshots/screen-02.png" alt="登録画面 step 1 - メール入力" width="380"/>

| UI element | FR ID | Endpoint |
|---|---|---|
| Email 送信 + "続ける" | `FR-AU-001` | `POST /auth/email/register` → BE が 6 桁 OTP を生成、`User(accountStatus=INACTIVE)` を保存 |
| lowercase バリデーション | `FR-AU-001` | `lowerCaseTransformer` でサーバー変換 |
| Email が ACTIVE → 422 | `FR-AU-001` | エラー `emailAlreadyExists`、INACTIVE なら resend 許可 |

**Gap:** `NFR-SEC-03` OTP TTL フィールド欠落 · `NFR-SEC-07` throttler が必要。

---

### 9.4. [Screen 3] OTP Verify — `/auth (OTPForm type=register)`

<img src="./screenshots/screen-03.png" alt="OTP 認証画面" width="380"/>

| UI element | FR ID | Endpoint |
|---|---|---|
| 6 桁入力 + "続ける" | `FR-AU-002` | `POST /auth/email/check-otp` → `{ valid: boolean }` |
| "コードを再送" | `FR-AU-001` | `/auth/email/register` を再呼び出し、BE が古い OTP を上書き |
| OTP 誤入力時にエラー表示 | `UC-AU-001 Alt A` | Mobile が赤色エラーを表示し Resend ボタンを有効化 |

**備考:** OTP は verify 後に削除されない — race condition を防ぐため complete-registration まで保持。

---

### 9.5. [Screen 4] Complete Registration — `/auth (CompleteRegisterForm)`

<img src="./screenshots/screen-04.png" alt="登録完了画面" width="380"/>

**ロール選択ドロップダウン 3 オプション:**
- `俳優` → `TALENT`
- `採用担当` → `RECRUITER`（phone + companyName を追加表示）
- `Ekip & プロデューサー` → `PRODUCER`（phone + email を追加表示）

| UI element | FR ID | Endpoint |
|---|---|---|
| username リアルタイムチェック | `FR-AU-003` | `POST /auth/email/check-username-unique`（debounce 500ms） |
| "完了" 送信 | `FR-AU-004` | `{ email, otp, username, role, fullName }` で `POST /auth/email/complete-registration` |
| Profile 作成 + ACTIVE | `FR-AU-004` | BE が `Profile(status=DRAFT)` を作成、JWT ペア（access 15m、refresh 7d）を発行 |
| ウェルカムメール | `FR-AU-004` | Non-blocking、失敗時は warning ログ |
| 紹介コード | `FR-CP-021` | complete 後 → `POST /referral/enter-affilate-code` を呼び出し |

---

### 9.6. [Screen 5] SSO Complete — `/auth (ChangeRegisterFormGoogle)`

<img src="./screenshots/screen-05.png" alt="Google/Facebook SSO 登録完了画面" width="380"/>

| UI element | FR ID | Endpoint |
|---|---|---|
| 新規 Google/FB ログイン後に表示 | `FR-AU-014` | `role=USER` の新規 user は必ずこの画面へ |
| 送信 | `FR-AU-015` | `POST /auth/sso/complete-registration`（Guard: `JwtGuard`） |
| role + username 更新、Profile 作成 | `FR-AU-015` | BE が `User` を更新し、未作成なら `Profile` を作成 |

---

### 9.7. [Screen 6] Forgot Password — `/auth (ForgotForm)`

<img src="./screenshots/screen-06.png" alt="パスワード忘れ画面" width="380"/>

| UI element | FR ID | Endpoint |
|---|---|---|
| Email 送信 | `FR-AU-030` | `POST /auth/forgot-password` — **常に 204 を返す** |
| メール存在情報を漏らさない | `NFR-SEC-04` | Enforced —「メール不在」エラーは返さない |
| Email リンク | `FR-AU-030` | `{FRONTEND_URL}/reset-password?hash=<JWT>` |

---

### 9.8. [Screen 7] Reset Password — `/auth (ChangePasswordForm)`

<img src="./screenshots/screen-07.png" alt="パスワードリセット画面" width="380"/>

| UI element | FR ID | Endpoint |
|---|---|---|
| 新パスワード送信 | `FR-AU-031` | `{ email, hash, password }` で `POST /auth/reset/password` |
| 全 session を無効化 | `FR-AU-031` | BE が user の全 Session を削除 |
| Bcrypt hash | `NFR-SEC-01` | salt ≥ 10 rounds |

---

### 9.9. [Screen 8] Register Success — `/auth (RegisterSuccess)`

<img src="./screenshots/screen-08.png" alt="登録成功画面、カウントダウン後リダイレクト" width="380"/>

| UI element | FR ID | Note |
|---|---|---|
| 5 秒カウントダウンで自動リダイレクト | `UC-AU-001` | `FR-AU-004` 成功後 → `/main/(tabs)` に遷移 |
| 認証状態を persist | `NFR-UX-01` | トークンを AsyncStorage に保存、cold start 時に rehydrate |

---

### 9.10. [Screen 9] Profile View — `/main/profile`

<img src="./screenshots/screen-09.png" alt="プロフィール表示画面、アバターヒーロー、ロールバッジ、Portfolio/経歴/プロジェクトタブ" width="380"/>

**ロールバッジの色:** `TALENT` = 緑 `#A6FFAD` · `RECRUITER` = 黄 `#FFC634` · `PRODUCER` = 青 `#518EF8`

**ステータスバッジ:** `下書き` (DRAFT) · `確認中` · `確認済み ✓` (APPROVED) · `却下`

| UI element | FR ID | Endpoint |
|---|---|---|
| 自身のプロフィールをロード | `FR-AU-050` | `GET /auth/me` + `GET /profile/:userId` |
| 公開プロフィールを閲覧 | `FR-AU-048` | `GET /profile/:userId` |
| ✏️ 編集をタップ | `FR-AU-041` | ロールに応じて Edit Talent/Recruiter/Producer 画面へ遷移 |
| "+ 経歴を追加" | `FR-AU-042` | `Experience[]` で `POST /profile/update/experience` |
| "プロジェクト" タブで追加 | `FR-AU-043` | `Project[]` で `POST /profile/update/project` |
| "Portfolio" タブ | `FR-AU-044` | `DemoItem[]` で `POST /profile/update/demo-ids` |
| avatar タップ（編集モード） | `FR-AU-040` | `{ fileId }` で `POST /profile/update/avatar` |

---

### 9.11. [Screen 10] Edit Profile — Talent — `/main/profile-edit`

<img src="./screenshots/screen-10.png" alt="Talent プロフィール編集画面。アバター、bio/role/DOB/身長などのフィールド" width="380"/>

> 注: モックアップは 1 viewport に表示可能な一部のフィールドのみを表示している。実フォームをスクロールすると、体重、3 サイズ、省／区、髪／目の色、mobility、体型、特徴的な外見、希望報酬、言語（複数選択）が追加される。

| UI element | FR ID | Endpoint |
|---|---|---|
| avatar タップ → ChangeAvatar シート | `FR-AU-040` | Files モジュール経由アップロード → `POST /profile/update/avatar` |
| "情報を保存" 送信 | `FR-AU-041` | `UpdateBioDto`（Talent payload）で `POST /profile/update/bio` |
| Talent polymorphic フィールド | `FR-AU-041` | phoneNumber、description、role、dob、gender、province/ward、height/weight、hairColor、eyeColor、lang[]、latitude/longitude |
| DB storage | `DB-Bio` | `Bio` コレクションに保存（ロール別 polymorphic） |
| PENDING 時は無効化 | `FR-AU-041` | `Profile.status = PENDING` の時は "保存" ボタンを disable |

---

### 9.12. [Screen 11] Edit Profile — Recruiter — `/main/profile-edit/recruiter`

<img src="./screenshots/screen-11.png" alt="Recruiter プロフィール編集画面、黄色アバター、companyName、taxcode など" width="380"/>

> モックアップは一部フィールドのみ表示。実フォームには追加で、よく募集するプロジェクト種別、採用頻度、言語、省／区、詳細住所がある。

| UI element | FR ID | Endpoint |
|---|---|---|
| 送信 | `FR-AU-041` | `POST /profile/update/bio` polymorphic payload RECRUITER |
| 専用フィールド | `FR-AU-041` | `companyName, taxcode, recruitmentRole[], recruitmentFreq[], projectTypes[]` |
| DB storage | `DB-RecruiterBio` | `RecruiterBio` コレクションに保存 |
| taxcode PII 🟡 | `NFR-SEC-02` | RECRUITER/ADMIN のみ閲覧可能 |

**備考:** Talent ではないため、身体フィールド（height/weight/…）は存在しない。

---

### 9.13. [Screen 12] Edit Profile — Producer — `/main/profile-edit/producer`

<img src="./screenshots/screen-12.png" alt="Producer プロフィール編集画面、青色アバター、skills、YoE、料金など" width="380"/>

> 実フォームには追加で、プロジェクト経験（JobType の複数選択）、対応可否状況、ポートフォリオリンク、活動地域、言語がある。

| UI element | FR ID | Endpoint |
|---|---|---|
| 送信 | `FR-AU-041` | `POST /profile/update/bio` polymorphic PRODUCER |
| 専用フィールド | `FR-AU-041` | `roles[], skill[] (ProducerSkill enum), yoe, portfolioLink, paymentAmount, available, workingRegion[]` |
| DB storage | `DB-ProducerBio` | `ProducerBio` コレクションに保存 |
| Enum `ProducerSkill` | | `PREMIERE | DAVINCI | CANON | SONY_A7S` |
| Geo-search フィールド | | Talent と同様に `latitude, longitude, locationPrivacy` を保持 |

---

### 9.14. [Screen 13] Setting — `/main/setting`

> ⚠️ **現状:** 実画面は "Coming Feature" プレースホルダを表示中。以下のモックアップは、完全実装後の **想定デザイン**。

<img src="./screenshots/screen-13.png" alt="設定画面の想定: 言語、通知、パスワード変更、ログアウト、アカウント削除" width="380"/>

| UI element | FR ID | Endpoint |
|---|---|---|
| "アカウント編集" | `FR-AU-051` | `PATCH /auth/me` (email、fullName) |
| "パスワード変更" | `FR-AU-051` | `PATCH /auth/me` (password) |
| "ログアウト" | `FR-AU-022` | `POST /auth/logout` → Session 削除 + AsyncStorage クリア |
| "アカウント削除" | `FR-AU-052` | `DELETE /auth` → **soft delete**（`User.deleted=true`） |
| 確認ダイアログ | `NFR-UX-03` | 削除前に必須（irreversible） |

**Gap:** `UC-AU-004` — ADMIN が user を BAN または user 自身が削除しても、現在の session は残る — user の全 Session を削除する処理の追加が必要。

---

### 9.15. [Background] Refresh Token Flow — UI なし

```
Mobile App                Backend                   Session DB
    │                        │                          │
    │ GET /any-endpoint      │                          │
    ├───────────────────────▶│ verify access token     │
    │                        │  → EXPIRED              │
    │◀──── 401 ──────────────┤                          │
    │                        │                          │
    │ POST /auth/refresh     │                          │
    │ Bearer {refreshToken}  │                          │
    ├───────────────────────▶│ verify refresh JWT      │
    │                        │ extract {sessionId,hash} │
    │                        ├─────────────────────────▶│ find Session
    │                        │◀────────────────────────┤ return record
    │                        │ assert session.hash ===  │
    │                        │        token.hash        │
    │                        │ rotate hash (new SHA256) │
    │                        ├─────────────────────────▶│ update hash
    │                        │ sign NEW access + refresh│
    │◀── {token, refresh, tokenExpires} ────────────────┤
    │ save new tokens        │                          │
    │ retry original request │                          │
```

**FR マッピング:**

| Step | FR ID |
|---|---|
| トークン発行 | `FR-AU-020` |
| Refresh フロー + hash ローテーション | `FR-AU-021` |
| SHA256 hash による token reuse 防止 | `NFR-SEC-02` |
| p95 ≤ 200ms | `NFR-PERF-02` |
| モバイルの Axios interceptor パターン | `UC-AU-003` |

---

### 9.16. Coverage Matrix — FR ↔ Screen

| FR ID | 説明 | Screen(s) | Endpoint |
|---|---|---|---|
| `FR-AU-001` | Send OTP register | 2, 3 (resend) | `POST /auth/email/register` |
| `FR-AU-002` | Verify OTP | 3 | `POST /auth/email/check-otp` |
| `FR-AU-003` | Check username unique | 4 | `POST /auth/email/check-username-unique` |
| `FR-AU-004` | Complete registration | 4 → 8 | `POST /auth/email/complete-registration` |
| `FR-AU-010` | Email login | 1 | `POST /auth/email/login` |
| `FR-AU-011/12` | Google login | 1, 2, 5 | `POST /auth/google/login` |
| `FR-AU-013` | Facebook login | 1, 2 | `POST /auth/facebook/login` |
| `FR-AU-014` | Social link/create logic | BE only | (internal) |
| `FR-AU-015` | SSO complete registration | 5 | `POST /auth/sso/complete-registration` |
| `FR-AU-020/21` | Token issue & refresh | Background | `POST /auth/refresh` |
| `FR-AU-022` | Logout | 13 | `POST /auth/logout` |
| `FR-AU-030/31` | Forgot / reset password | 6, 7 | `POST /auth/forgot-password` + `/reset/password` |
| `FR-AU-040` | Upload avatar | 10, 11, 12 | `POST /profile/update/avatar` |
| `FR-AU-041` | Update bio (polymorphic) | 10, 11, 12 | `POST /profile/update/bio` |
| `FR-AU-042` | Experience CRUD | 9 | `POST /profile/update/experience` |
| `FR-AU-043` | Project CRUD | 9 | `POST /profile/update/project` |
| `FR-AU-044` | Demo upload | 9 | `POST /profile/update/demo-ids` |
| `FR-AU-048` | View profile public | 9 | `GET /profile/:userId` |
| `FR-AU-050/51` | Me (view/update) | 9, 13 | `GET /auth/me` + `PATCH /auth/me` |
| `FR-AU-052` | Soft delete account | 13 | `DELETE /auth` |

---

## 8. 付録 — 用語集

| 用語 | 説明 |
|---|---|
| **OTP** | One-Time Password — メール検証用に使い捨ての 6 桁コード |
| **JWT** | JSON Web Token — HS256 署名付きトークン |
| **PKCE** | Proof Key for Code Exchange — モバイル／SPA 向け OAuth2 拡張 |
| **Session hash** | リフレッシュトークン reuse 防止のため DB に保存する SHA256 乱数文字列 |
| **RBAC** | Role-Based Access Control — ロールベースのアクセス制御 |
| **Soft delete** | レコードを削除せず `deleted=true` でマーク |
| **SSO** | Single Sign-On — Google/Facebook 経由のログイン |
| **Talent / Recruiter / Producer** | iTalent プラットフォームの 3 つの主要業務ロール |
| **Profile status** | `DRAFT`（未承認）/ `APPROVED`（承認済み） |

---

## 10. 入力検証ルール（Validation Rules）

本節は Module 1（Auth & Users）の 13 画面における入力 validate ルールを整理したものである。ルールはクライアント（UX）とサーバー（必須、authoritative）の両方に適用される。

| Screen | Field | Rule |
|---|---|---|
| **AU_001_01 — ログイン** | `email_or_username` | 必須 • 空白を trim • 3–100 文字 • RFC 5322 準拠の email、または alphanumeric + `_` の username |
| | `password` | 必須 • 8–64 文字 • 制御文字不可 • 401 → "Email/Username またはパスワードが正しくありません" |
| | `btn_login` | email/password が空のとき disabled • API 呼び出し中は spinner 表示 • Timeout 10s |
| **AU_002_01 — 登録 Step 1** | `email` | 必須 • RFC 5322 • ≤ 100 文字 • 自動 lowercase • ACTIVE な User.email と重複不可（409） |
| **AU_003_01 — OTP 認証** | `otp_input` | 必須 • 6 桁の数字（0–9）ちょうど • 次の入力欄へ auto-focus • 6 桁揃ったら auto-submit • 5 回誤入力で 30 分 lock |
| | `link_resend` | 最初の 60s は disabled • 1 時間あたり最大 3 回 |
| **AU_004_01 — 登録完了** | `role_dropdown` | 必須 • 3 role のうち 1 つ |
| | `username` | 必須 • 4–30 文字 • `[a-z0-9_]` のみ • Unique（realtime、debounce 500ms） |
| | `password` | 必須 • 8–64 文字 • 大文字 1 + 小文字 1 + 数字 1 • bcryptjs salt ≥ 10 |
| | `password_confirm` | 必須 • password と 100% 一致 |
| | `referral_code` | 任意 • 6 文字 `[A-Z0-9]` • AffiliateCode が存在すること • 自己 refer 不可 |
| **AU_005_01 — SSO 登録完了** | `role_dropdown` | 必須 |
| | `display_name` | 必須 • Unicode 2–100 文字 |
| | `phone_number` | 必須（RECRUITER/PRODUCER）• E.164 または VN 10 桁 |
| | `company_name` | 任意 • ≤ 200 文字 |
| **AU_006_01 — パスワード忘れ** | `email` | 必須 • RFC 5322 • 存在有無に関わらず常に 204 を返す [NFR-SEC-04] |
| **AU_007_01 — パスワード変更** | `password_new` | 必須 • 8–64 文字 • 旧 password と異なる • 大文字 1 + 数字 1 |
| | `password_confirm` | 必須 • 100% 一致 |
| | Token URL hash | 15 分以内に有効であること |
| **AU_010_01 — Talent 編集** | `avatar` | ≤ 5MB • JPG/PNG/HEIC • Crop 1:1 |
| | `full_name` | 必須 • 2–100 文字 |
| | `description` | 必須 • 20–500 文字 |
| | `role` / `gender` / `hair_color` / `eye_color` / `mobility` / `body_type` / `appearance_highlights` | 必須（enum） |
| | `dob` | 必須 • DD/MM/YYYY • 年齢 16–80 |
| | `height` | 任意 • 50–250 cm |
| | `weight` | 必須 • 20–300 kg |
| | `body_stat` | 必須 • Regex `^\d{2,3}-\d{2,3}-\d{2,3}$` |
| | `phone_number` | 必須 • E.164 または VN 10 桁 |
| | `province` / `ward` | 必須 • ward は province に依存 |
| | `remuneration` | 必須 • 50,000–100,000,000 VND/時間 |
| | `lang` | 必須 • ≥ 1 |
| **AU_011_01 — Recruiter 編集** | `unit_name` | 必須 • 2–200 |
| | `description` | 必須 • 20–500 |
| | `phone_number` | 必須 |
| | `email` | 任意 |
| | `province` / `ward` | 必須 |
| | `recruitment_role` | 必須（enum） |
| | `project_types` | 必須 • ≥ 1（enum JobType） |
| | `recruitment_freq` | 必須（enum） |
| | `taxcode` | 任意 • Regex `^\d{10}(\d{3})?$` • PII [NFR-SEC-02] |
| | `lang` | 必須 • ≥ 1 |
| **AU_012_01 — Producer 編集** | `full_name` | 必須 • 2–100 |
| | `dob` | 必須 • 年齢 ≥ 18 |
| | `description` | 必須 • 20–1000 |
| | `province` / `ward` | 必須 |
| | `roles` | 必須（enum ProductionPosType） |
| | `skill` | 必須 • ≥ 1（enum ProducerSkill） |
| | `project_exp` | 必須 • ≥ 1（enum JobType） |
| | `yoe` | 任意 • 0–60 |
| | `portfolio_link` | 任意 • 有効な URL |
| | `payment_amount` | 任意 • ≥ 100,000 VND |
| | `available` / `working_region` / `lang` | 必須 |
| **AU_013_01 — 設定** | `btn_logout` | 確認 dialog 必須 |
| | `btn_delete_account` | 2 段階確認: "XOÁ" を入力 + "復元不可" dialog • Soft delete |

---

## 変更履歴

| Version | 日付 | 著者 | 変更内容 |
|---|---|---|---|
| 1.0.0 | 2026-04-14 | BMad Master (auto-extract) | 現行コードベースからの Baseline |
