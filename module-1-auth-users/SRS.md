# SRS — Module Auth & Users

> **Software Requirements Specification** (theo cấu trúc IEEE 830-1998 đã tinh gọn cho production)
> **Module:** Auth & Users (Authentication, Authorization, User & Profile Management)
> **Version:** 1.0.0
> **Trạng thái:** Baseline — trích xuất từ implementation hiện hành
> **Ngày cập nhật:** 2026-04-14
> **Repositories liên quan:** `italent-be` (NestJS/Prisma/MongoDB), `italent-dev` (React Native Expo)

---

## Mục lục

1. [Giới thiệu](#1-giới-thiệu)
2. [Mô tả tổng thể](#2-mô-tả-tổng-thể)
3. [Yêu cầu chức năng (Functional Requirements)](#3-yêu-cầu-chức-năng)
4. [Yêu cầu phi chức năng (Non-Functional Requirements)](#4-yêu-cầu-phi-chức-năng)
5. [Use Cases](#5-use-cases)
6. [Ràng buộc thiết kế & giả định](#6-ràng-buộc-thiết-kế--giả-định)
7. [Tiêu chí nghiệm thu (Acceptance Criteria)](#7-tiêu-chí-nghiệm-thu)
8. [Phụ lục — Thuật ngữ](#8-phụ-lục--thuật-ngữ)
9. [Screen Mockups — Luồng màn hình](#9-screen-mockups--luồng-màn-hình)

---

## 1. Giới thiệu

### 1.1. Mục đích
Tài liệu này đặc tả yêu cầu phần mềm cho **module Auth & Users** — thành phần nền tảng chịu trách nhiệm xác thực (authentication), phân quyền (authorization), quản lý tài khoản người dùng (user lifecycle) và hồ sơ cá nhân (profile) cho nền tảng iTalent. Đây là module prerequisite cho mọi module nghiệp vụ khác (Casting, Community, Commerce…).

### 1.2. Phạm vi
Module bao gồm các khả năng:
- Đăng ký tài khoản bằng email + OTP xác thực
- Đăng nhập bằng email/username + password
- Đăng nhập qua Social Login (Google OAuth2 với PKCE, Facebook Access Token)
- Quên mật khẩu / đặt lại mật khẩu
- Phát hành và làm mới JWT access/refresh token
- Quản lý phiên đăng nhập đa thiết bị (multi-session)
- Phân quyền dựa trên vai trò (RBAC) với 6 role: `TALENT`, `RECRUITER`, `PRODUCER`, `ADMIN`, `SUPER_ADMIN`, `USER`
- Quản lý profile theo role (Talent Bio / Recruiter Bio / Producer Bio)
- Upload avatar, cover, demo reel, portfolio project, experience
- Xoá mềm (soft delete) tài khoản
- API quản trị người dùng cho ADMIN/SUPER_ADMIN

### 1.3. Đối tượng sử dụng tài liệu
| Đối tượng | Mục đích sử dụng |
|---|---|
| Backend Engineer | Triển khai & bảo trì endpoint, service, guard |
| Mobile Engineer | Tích hợp API từ app React Native |
| QA / Test Engineer | Thiết kế test case, E2E scenarios |
| Product Manager | Theo dõi phạm vi, thay đổi yêu cầu |
| Security Reviewer | Kiểm tra threat model, compliance |
| DevOps / SRE | Cấu hình env, monitoring, incident response |

### 1.4. Định nghĩa, từ viết tắt
Xem [Phụ lục — Thuật ngữ](#8-phụ-lục--thuật-ngữ).

### 1.5. Tài liệu tham khảo
- `database-design.md` — chi tiết schema DB của module
- `api-reference.md` — chi tiết request/response của từng endpoint
- `prisma/schema.prisma` — source of truth cho data model
- Cấu hình: `italent-be/src/config/` (auth secrets, expires)

---

## 2. Mô tả tổng thể

### 2.1. Bối cảnh hệ thống
iTalent là nền tảng kết nối **Talent** (diễn viên, người mẫu, KOL), **Recruiter** (nhà tuyển dụng casting) và **Producer** (nhà sản xuất/đạo diễn). Module Auth & Users cung cấp identity foundation cho toàn bộ ecosystem.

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

### 2.2. Chức năng chính (high-level)
| # | Chức năng | Mô tả ngắn |
|---|---|---|
| F1 | Đăng ký bằng email | 3 bước: request OTP → verify OTP → complete profile |
| F2 | Đăng nhập email | Email/username + password → cặp JWT tokens |
| F3 | Social Login | Google (PKCE/ID Token) hoặc Facebook (access token) |
| F4 | Refresh Token | Làm mới access token khi hết hạn, không cần đăng nhập lại |
| F5 | Logout | Huỷ phiên hiện tại hoặc tất cả phiên |
| F6 | Forgot/Reset Password | Email link chứa hash + thời hạn |
| F7 | Profile Management | CRUD bio, experience, project, demo, avatar |
| F8 | RBAC | Guard kiểm tra role cho endpoint được bảo vệ |
| F9 | Admin User Management | ADMIN/SUPER_ADMIN CRUD user, list có filter/pagination |

### 2.3. Đặc điểm người dùng
| Role | Mô tả | Quyền tiêu biểu |
|---|---|---|
| `USER` | Mặc định sau social login khi chưa hoàn tất đăng ký | Chỉ đọc các endpoint public, bắt buộc complete-registration |
| `TALENT` | Diễn viên/người mẫu đăng ký tìm việc | Tạo/sửa Bio, upload demo, apply casting |
| `RECRUITER` | Nhà tuyển dụng đăng casting | Tạo RecruiterBio, post casting, xem profile talent |
| `PRODUCER` | Nhà sản xuất | Tạo ProducerBio, quản lý project/ekip |
| `ADMIN` | Quản trị vận hành | CRUD user, duyệt profile, moderation |
| `SUPER_ADMIN` | Quản trị tối cao | Toàn quyền + cấu hình hệ thống |

### 2.4. Phụ thuộc ngoài
- **Google Identity Services** — OAuth2 + OpenID Connect
- **Facebook Graph API** — `fb` SDK server-side
- **MailService nội bộ** — SMTP cho OTP và welcome email
- **File Module** — lưu trữ avatar/cover/demo (ảnh hưởng trong các endpoint update)

---

## 3. Yêu cầu chức năng

> Ký hiệu: **FR-AU-xxx** (Functional Requirement — Auth/Users).

### 3.1. Đăng ký (Registration)

#### FR-AU-001 — Gửi OTP đăng ký qua email
- **Mô tả:** Hệ thống nhận `email` + `password`, sinh OTP 6 chữ số, lưu vào `User.otp`, gửi email và tạo bản ghi `User` với `accountStatus = INACTIVE`.
- **Input:** `email` (hợp lệ định dạng RFC 5322), `password` (tối thiểu yêu cầu của `class-validator`).
- **Business rules:**
  - Nếu email đã tồn tại và `accountStatus = ACTIVE` → trả lỗi `422` với `errors.email = 'emailAlreadyExists'`.
  - Nếu email đã tồn tại với `accountStatus = INACTIVE` → cho phép tái gửi OTP (ghi đè OTP cũ).
  - Email luôn được chuẩn hoá lowercase qua `lowerCaseTransformer`.
- **Output:** `204 No Content`.

#### FR-AU-002 — Xác minh OTP
- **Mô tả:** Người dùng gửi `email` + `otp`, hệ thống đối chiếu với `User.otp`.
- **Output:** `{ valid: boolean }`.
- **Lưu ý bảo mật:** OTP không bị xoá sau verify — sẽ bị xoá ở bước complete-registration (chống race condition).

#### FR-AU-003 — Kiểm tra username khả dụng
- **Mô tả:** Trả về `{ unique: boolean }` — dùng cho UX realtime validation trên form.
- **Ràng buộc:** `username` `@IsNotEmpty()`, `@MinLength()` (giá trị từ DTO `AuthCheckUsernameUniqueDto`).

#### FR-AU-004 — Hoàn tất đăng ký
- **Mô tả:** Nhận `email, otp, username, role, fullName` — validate OTP lần cuối, tạo `Profile`, chuyển `accountStatus = ACTIVE`, tạo `Session`, phát hành cặp JWT.
- **Side effects:**
  - Gửi welcome email (non-blocking, log warning nếu fail).
  - Tạo bản ghi `Profile` với `status = DRAFT`.
- **Output:** `LoginResponseDto { token, refreshToken, tokenExpires, user }`.

### 3.2. Đăng nhập (Login)

#### FR-AU-010 — Đăng nhập bằng email/username + password
- **Input:** `{ email?, username?, password, onlyAllowAdmin? }`.
- **Business rules:**
  - Hoặc `email` hoặc `username` bắt buộc (ít nhất 1).
  - User phải có `authProvider = EMAIL` — nếu user đăng ký qua SSO sẽ bị từ chối với message chỉ dẫn đúng provider.
  - `accountStatus` phải là `ACTIVE`.
  - Password verify bằng `bcrypt.compare()`.
  - Nếu `onlyAllowAdmin = true` và user không có role admin → `403`.
- **Output:** `LoginResponseDto`.

#### FR-AU-011 — Đăng nhập Google bằng Authorization Code + PKCE
- **Input:** `{ code, codeVerifier }`.
- **Flow:**
  1. Exchange code → `access_token` + `id_token` tại Google token endpoint.
  2. Verify signature `id_token` qua `OAuth2Client.verifyIdToken()`.
  3. Trích `email, sub (ssoId), name`.
  4. `validateSocialLogin()` — xem §3.2 FR-AU-013.

#### FR-AU-012 — Đăng nhập Google bằng ID Token (native client)
- **Input:** `{ idToken }`. Flow như FR-AU-011 nhưng bỏ step 1.

#### FR-AU-013 — Đăng nhập Facebook
- **Input:** `{ accessToken }`.
- **Flow:** Gọi `fb.api('me', { fields: 'id,email,name' })` → lấy `ssoId, email, name`.

#### FR-AU-014 — Logic link/create tài khoản cho Social Login (dùng chung)
- **Thuật toán:**
  1. Tìm user theo `(ssoId, authProvider)` — nếu có → login thành công (link by SSO ID).
  2. Tìm user theo `email` — nếu có và `authProvider` khác → **từ chối** với message yêu cầu dùng provider gốc (tránh account takeover).
  3. Nếu không tìm thấy → tạo user mới với `role = USER`, `accountStatus = ACTIVE`, `authProvider = GOOGLE | FACEBOOK`, `ssoId`, không có password.
  4. User mới phải gọi `POST /auth/sso/complete-registration` để chọn `role` và `username` trước khi dùng app.

#### FR-AU-015 — Hoàn tất đăng ký SSO
- **Guard:** `JwtGuard` (user đã đăng nhập với role `USER` sau social login).
- **Input:** `{ username, role }`.
- **Effects:** Cập nhật `User.username`, `User.role`, tạo `Profile` nếu chưa có.

### 3.3. Session & Token

#### FR-AU-020 — Phát hành token
- **Access Token**: JWT HS256, payload `{ id, role, sessionId }`, expires theo `config.auth.expires` (mặc định dự kiến `15m`).
- **Refresh Token**: JWT HS256 secret riêng (`config.auth.refreshSecret`), payload `{ sessionId, hash }`, expires `config.auth.refreshExpires` (dự kiến `7d`).
- **Session record**: lưu `hash` = `SHA256(random)` để match với refresh token.

#### FR-AU-021 — Refresh token
- **Guard:** `JwtRefreshGuard` — verify signature refresh token.
- **Logic:** Lấy `sessionId, hash` → tìm `Session` → nếu `Session.hash !== hash` → `401`. Nếu hợp lệ, xoay vòng (rotate) hash mới, phát hành cặp token mới.

#### FR-AU-022 — Logout phiên hiện tại
- Xoá `Session` theo `sessionId` trong payload access token.

#### FR-AU-023 — Logout tất cả phiên khác
- Service hỗ trợ `deleteByUserIdWithExclude(userId, exceptSessionId)` — phục vụ "đăng xuất khỏi tất cả thiết bị khác".

### 3.4. Forgot / Reset Password

#### FR-AU-030 — Forgot password
- **Input:** `{ email }`.
- **Effects:** Sinh `hash` (JWT ngắn hạn chứa email + purpose), gửi link `{FRONTEND_URL}/reset-password?hash=...`.
- **Response:** luôn `204` (không leak thông tin email tồn tại hay không).

#### FR-AU-031 — Reset password
- **Input:** `{ email, hash, password }`.
- **Effects:** Verify `hash` → update `User.password` (bcrypt) → invalidate tất cả session của user.

### 3.5. Profile Management

| FR ID | Endpoint | Mô tả |
|---|---|---|
| FR-AU-040 | `POST /profile/update/avatar` | Cập nhật avatar qua `fileId` (file đã upload trước) |
| FR-AU-041 | `POST /profile/update/bio` | Upsert bio theo role (Talent/Recruiter/Producer) — polymorphic |
| FR-AU-042 | `POST /profile/update/experience` | Upsert mảng kinh nghiệm (position, projectName, start/end year) |
| FR-AU-043 | `POST /profile/update/project` | Upsert portfolio project (projectName, year, position, production) |
| FR-AU-044 | `POST /profile/update/demo-ids` | Upsert danh sách demo reel (fileId) |
| FR-AU-045 | `GET /profile` | List/filter Talent profiles (pagination) |
| FR-AU-046 | `GET /profile/recruiter` | List/filter Recruiter profiles |
| FR-AU-047 | `GET /profile/producer` | List/filter Producer profiles |
| FR-AU-048 | `GET /profile/:userId` | Public view — xem profile theo userId |

**Business rules chung cho Profile:**
- `Profile.status` có 2 giá trị: `DRAFT` (mặc định khi tạo) và `APPROVED` (sau khi ADMIN duyệt hoặc đủ điều kiện auto-approve — logic ở module moderation).
- Upload file **phải** đi qua module `files` trước; module profile chỉ nhận `fileId`.

### 3.6. Tài khoản hiện tại (Self-service)

| FR ID | Endpoint | Guard | Mô tả |
|---|---|---|---|
| FR-AU-050 | `GET /auth/me` | JwtGuard | Trả về `User` hiện tại (kèm basic profile) |
| FR-AU-051 | `PATCH /auth/me` | JwtGuard | Cập nhật `email, password, fullName` của mình |
| FR-AU-052 | `DELETE /auth` | JwtGuard | **Soft delete** — set `User.deleted = true`, invalidate sessions |

### 3.7. Admin User Management

| FR ID | Endpoint | Guard | Mô tả |
|---|---|---|---|
| FR-AU-060 | `POST /users` | `@Roles(ADMIN, SUPER_ADMIN)` | Admin tạo user (có thể set role cao hơn `USER`) |
| FR-AU-061 | `GET /users` | `@Roles(ADMIN, SUPER_ADMIN)` | Danh sách có `page, limit, role, status` filters |
| FR-AU-062 | `GET /users/:id` | JwtGuard | Lấy chi tiết user (mọi user đăng nhập đều xem được cơ bản) |
| FR-AU-063 | `PATCH /users/:id` | `@Roles(ADMIN, SUPER_ADMIN)` | Update bất kỳ field nào của user |
| FR-AU-064 | `DELETE /users/:id` | `@Roles(ADMIN, SUPER_ADMIN)` | **Hard delete** (chú ý: khác với self-delete là soft) |

---

## 4. Yêu cầu phi chức năng

### 4.1. Bảo mật (NFR-SEC)

| ID | Yêu cầu | Trạng thái hiện tại |
|---|---|---|
| NFR-SEC-01 | Password phải hash bằng **bcryptjs** với salt ≥ 10 rounds | ✅ Implemented |
| NFR-SEC-02 | Refresh token phải được validate bằng `SHA256(hash)` trong `Session` để chống token reuse | ✅ Implemented |
| NFR-SEC-03 | OTP 6 chữ số, TTL ≤ 10 phút | ⚠️ **Khuyến nghị:** bổ sung TTL — hiện OTP không có expiry field |
| NFR-SEC-04 | Không được leak thông tin tồn tại email ở `/forgot-password` | ✅ Always returns 204 |
| NFR-SEC-05 | Không cho phép login email nếu user đăng ký bằng SSO (chống account hijacking) | ✅ Enforced |
| NFR-SEC-06 | JWT secrets phải khác nhau cho access và refresh | ✅ `auth.secret` vs `auth.refreshSecret` |
| NFR-SEC-07 | **Gap:** rate limiting cho `/auth/email/login`, `/auth/email/register`, `/auth/forgot-password` | ❌ **Chưa có** `@Throttle` — cần bổ sung `@nestjs/throttler` |
| NFR-SEC-08 | Mobile phải lưu token ở storage bảo mật | ⚠️ Hiện dùng `AsyncStorage` (plain) — khuyến nghị migrate `expo-secure-store` |
| NFR-SEC-09 | HTTPS bắt buộc ở production | ✅ (deploy-level concern) |
| NFR-SEC-10 | Không log password/OTP/token ra stdout | ✅ Best practice — cần audit logger config |
| NFR-SEC-11 | Kiểm soát input via `class-validator` | ✅ DTO decorators |

### 4.2. Hiệu năng (NFR-PERF)

| ID | Yêu cầu |
|---|---|
| NFR-PERF-01 | `POST /auth/email/login` p95 ≤ 500ms trên production load |
| NFR-PERF-02 | `POST /auth/refresh` p95 ≤ 200ms (chỉ DB read + JWT sign) |
| NFR-PERF-03 | `GET /profile` với pagination ≤ 50 items/page, p95 ≤ 800ms |
| NFR-PERF-04 | Session lookup phải có index (MongoDB `{ userId: 1 }` và `{ hash: 1 }`) |

### 4.3. Độ tin cậy & khả dụng (NFR-REL)

| ID | Yêu cầu |
|---|---|
| NFR-REL-01 | Mail service failure **không** được block luồng đăng ký (queue hoặc try/catch + log) |
| NFR-REL-02 | Soft delete user không làm hỏng FK từ các bảng khác (Session giữ lại hoặc cascade) |
| NFR-REL-03 | Graceful degradation khi Google/Facebook API down — trả lỗi 503 rõ ràng |

### 4.4. Khả năng mở rộng (NFR-SCALE)
- Stateless API (session lưu ở DB) → scale horizontal bằng nhiều instance backend.
- MongoDB replica set sẵn sàng cho sharding theo `userId`.
- JWT stateless giúp không cần sticky session.

### 4.5. Khả năng bảo trì (NFR-MAINT)
- Tuân thủ NestJS module boundary — mỗi feature là 1 module.
- DTO dùng `class-validator` + `class-transformer` → validation tự động.
- Test coverage tối thiểu 70% cho service layer.

### 4.6. Tính tuân thủ (NFR-COMPLIANCE)
- GDPR/Luật An toàn thông tin VN: cho phép user soft-delete chính mình (FR-AU-052).
- PII (email, phoneNumber) phải có log access audit khi ADMIN truy vấn (khuyến nghị bổ sung).

### 4.7. Tính khả dụng UX (NFR-UX — mobile)
- Auto-retry refresh token khi gặp `401` trước khi logout user.
- Persist auth state qua cold start app (AsyncStorage + AuthProvider rehydration).
- Social login redirect flow **phải** hoàn tất trong 30 giây hoặc fallback về màn login.

---

## 5. Use Cases

### 5.1. UC-AU-001 — Đăng ký bằng email

| Mục | Nội dung |
|---|---|
| **Actor** | Guest user (chưa có tài khoản) |
| **Precondition** | Có kết nối Internet, có địa chỉ email hợp lệ |
| **Main Flow** | 1. User nhập email + password trên màn Register.<br>2. Mobile gọi `POST /auth/email/register`.<br>3. BE sinh OTP, lưu `User(INACTIVE)`, gửi email.<br>4. User nhập OTP.<br>5. Mobile gọi `POST /auth/email/check-otp` → `{ valid: true }`.<br>6. User nhập username, chọn role (Talent/Recruiter/Producer), nhập fullName.<br>7. Mobile gọi `POST /auth/email/check-username-unique` (realtime).<br>8. Mobile gọi `POST /auth/email/complete-registration`.<br>9. BE tạo Profile, chuyển status ACTIVE, phát hành token.<br>10. Mobile lưu token, navigate vào home. |
| **Alt Flow A** | OTP sai → BE trả `{ valid: false }` → màn OTP hiển thị lỗi + nút "Gửi lại". |
| **Alt Flow B** | Username đã tồn tại → BE trả `{ unique: false }` → màn hình block nút "Tiếp tục". |
| **Exception** | Mail service fail → BE vẫn tạo user INACTIVE, log lỗi, trả 500 với message "Không gửi được email, vui lòng thử lại". |
| **Postcondition** | User có `accountStatus=ACTIVE`, Profile `DRAFT`, 1 Session active. |

### 5.2. UC-AU-002 — Đăng nhập Google (mobile)

| Mục | Nội dung |
|---|---|
| **Actor** | User đã hoặc chưa có tài khoản |
| **Main Flow** | 1. User tap "Sign in with Google".<br>2. `expo-auth-session` mở browser, user authenticate với Google.<br>3. Google redirect về app với `code`.<br>4. Mobile có `codeVerifier` (PKCE) → gọi `POST /auth/google/login`.<br>5. BE exchange code + verify ID token.<br>6. BE `validateSocialLogin()`:<br>    - Nếu đã có user (ssoId) → phát hành token.<br>    - Nếu email trùng user EMAIL provider → trả 422 "Tài khoản đã đăng ký bằng email, vui lòng dùng email login".<br>    - Nếu mới hoàn toàn → tạo `User(role=USER)` + token.<br>7. Mobile lưu token.<br>8. Nếu `role=USER` → navigate vào màn ChooseRole, gọi `POST /auth/sso/complete-registration`. |

### 5.3. UC-AU-003 — Refresh token ngầm

| Mục | Nội dung |
|---|---|
| **Actor** | Mobile app (tự động, không có tương tác user) |
| **Trigger** | Bất kỳ API call nào trả `401` với `tokenExpired`. |
| **Main Flow** | 1. Axios interceptor bắt `401`.<br>2. Gọi `POST /auth/refresh` với refreshToken.<br>3. Nếu thành công → retry original request với access token mới.<br>4. Nếu refresh trả `401` → clear AsyncStorage, navigate về màn Login. |

### 5.4. UC-AU-004 — ADMIN cấm user

| Mục | Nội dung |
|---|---|
| **Actor** | ADMIN hoặc SUPER_ADMIN |
| **Main Flow** | 1. ADMIN mở dashboard, tìm user.<br>2. `PATCH /users/:id` với `{ accountStatus: 'INACTIVE' }`.<br>3. User đang có token vẫn dùng được access token cho tới khi hết hạn.<br>4. Khi token hết hạn → refresh vẫn hoạt động (session còn sống).<br>5. **Khuyến nghị cải tiến:** khi ADMIN ban user → cần xoá hết Session của user đó (feature gap). |

---

## 6. Ràng buộc thiết kế & giả định

### 6.1. Ràng buộc công nghệ
- **Backend:** Node.js ≥ 18, NestJS v10+, Prisma (MongoDB provider), bcryptjs, passport-jwt.
- **Database:** MongoDB **replica set** (bắt buộc cho Prisma transactions).
- **Mobile:** React Native via Expo, `@react-native-async-storage/async-storage`, `expo-auth-session`.

### 6.2. Giả định
- Môi trường production luôn có HTTPS terminated ở load balancer.
- Thời gian server đồng bộ NTP (quan trọng cho JWT expiry).
- File Module (upload avatar/demo) đã có trước khi gọi endpoint profile.

### 6.3. Ràng buộc pháp lý
- Tuân thủ Luật An toàn Thông tin mạng VN: thông báo rõ ràng trước khi lưu PII.
- Không bán / chia sẻ PII cho bên thứ 3 không được user đồng ý.

### 6.4. Out of scope
- MFA (Multi-Factor Authentication) — roadmap tương lai.
- SSO SAML/LDAP cho enterprise — roadmap tương lai.
- Password strength meter phía backend — đang phụ thuộc class-validator mặc định.
- Biometric login (Face ID / Touch ID) — mobile feature riêng, chưa triển khai.

---

## 7. Tiêu chí nghiệm thu

Mỗi FR phải đi kèm test case. Ở đây liệt kê acceptance criteria cấp module:

### 7.1. Đăng ký & đăng nhập
- [ ] User mới đăng ký thành công với email hợp lệ → nhận email OTP trong ≤ 30s.
- [ ] User nhập sai OTP 5 lần → hệ thống **khuyến nghị** lock request thêm OTP trong 15 phút (gap hiện tại).
- [ ] Login với password sai 5 lần → **khuyến nghị** lock 15 phút (gap).
- [ ] Login thành công trả về `token, refreshToken, tokenExpires, user`.
- [ ] User có `accountStatus=INACTIVE` không thể login.

### 7.2. Social Login
- [ ] User Google mới → tạo account `role=USER`, buộc gọi complete-registration.
- [ ] User email cố login Google với cùng email → từ chối rõ ràng.
- [ ] Facebook login với access token hết hạn → trả 401.

### 7.3. Session & Token
- [ ] Access token hết hạn → refresh thành công.
- [ ] Logout → session bị xoá, refresh token cũ không dùng được.
- [ ] Đăng nhập thiết bị B không làm logout thiết bị A.

### 7.4. Profile
- [ ] Talent upsert Bio → status `Profile` = `DRAFT`.
- [ ] Admin duyệt → status `APPROVED`.
- [ ] Upload avatar không hợp lệ (fileId không tồn tại) → 422.

### 7.5. RBAC
- [ ] `USER` gọi `POST /users` → 403.
- [ ] `TALENT` gọi `GET /profile/recruiter` → 200 (public-ish).
- [ ] `ADMIN` soft-delete user → user cũ không login được nhưng `User` record còn trong DB với `deleted=true`.

---

## 9. Screen Mockups — Luồng màn hình

> **Nguồn:** Tái tạo từ source code `italent-dev/app/auth/*`, `app/main/profile/*`, `app/main/setting/*` — **KHÔNG** phải screenshot runtime từ app thật.
> **Hình ảnh:** 13 PNG tại [`screenshots/`](./screenshots/) — render từ file [`_source.html`](./screenshots/_source.html) bằng Chrome headless, crop bằng `sips`. Tái tạo: `chrome --headless --screenshot=_full.png --window-size=460,12200 file://_source.html` → crop với `sips --cropToHeightWidth 820 420 --cropOffset $Y 20`.
> **Mục đích:** Giúp PM/QA/Dev hình dung UI flow và map tới FR IDs trong section §3.

### 9.1. Sơ đồ navigation tổng

```
                    ┌──────────────────┐
                    │  [1] Login       │
                    │   (LoginForm)    │
                    └───┬───┬────┬─────┘
       "Đăng ký ngay"   │   │    │ "Quên mật khẩu?"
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

<img src="./screenshots/screen-01.png" alt="Màn đăng nhập iTalent" width="380"/>

**Mapping sang Functional Requirements:**

| UI element | FR ID | Endpoint / Action |
|---|---|---|
| Input email + Password + "Đăng nhập" | `FR-AU-010` | `POST /auth/email/login` với `AuthEmailLoginDto` |
| "Quên mật khẩu?" | `FR-AU-030` | Chuyển sang ForgotForm (Screen 6) |
| Google button | `FR-AU-011` | PKCE flow → `POST /auth/google/login` |
| Facebook button | `FR-AU-013` | `POST /auth/facebook/login` |
| "Đăng ký ngay" | `FR-AU-001` | Chuyển RegisterForm (Screen 2) |

**⚠️ Gap NFR cần lưu ý:** `NFR-SEC-07` (rate limit chưa có), `NFR-SEC-08` (token lưu `AsyncStorage` plain — khuyến nghị `expo-secure-store`).

---

### 9.3. [Screen 2] Register — Step 1 Email — `/auth (RegisterForm)`

<img src="./screenshots/screen-02.png" alt="Màn đăng ký bước 1 - nhập email" width="380"/>

| UI element | FR ID | Endpoint |
|---|---|---|
| Submit email + "Tiếp tục" | `FR-AU-001` | `POST /auth/email/register` → BE sinh OTP 6 chữ số, lưu `User(accountStatus=INACTIVE)` |
| Validate lowercase | `FR-AU-001` | Server transform qua `lowerCaseTransformer` |
| Email đã ACTIVE → 422 | `FR-AU-001` | Error `emailAlreadyExists`; nếu INACTIVE cho phép resend |

**Gap:** `NFR-SEC-03` OTP TTL field missing · `NFR-SEC-07` cần throttler.

---

### 9.4. [Screen 3] OTP Verify — `/auth (OTPForm type=register)`

<img src="./screenshots/screen-03.png" alt="Màn xác thực OTP" width="380"/>

| UI element | FR ID | Endpoint |
|---|---|---|
| Nhập 6 chữ số + "Tiếp tục" | `FR-AU-002` | `POST /auth/email/check-otp` → `{ valid: boolean }` |
| "Gửi lại mã" | `FR-AU-001` | Re-gọi `/auth/email/register`, BE ghi đè OTP cũ |
| Hiển thị lỗi khi OTP sai | `UC-AU-001 Alt A` | Mobile hiển thị error đỏ + enable Resend button |

**Ghi chú:** OTP không bị xoá sau verify — giữ tới bước complete-registration để chống race condition.

---

### 9.5. [Screen 4] Complete Registration — `/auth (CompleteRegisterForm)`

<img src="./screenshots/screen-04.png" alt="Màn hoàn thành đăng ký" width="380"/>

**Dropdown role 3 options:**
- `Diễn viên` → `TALENT`
- `Nhà tuyển dụng` → `RECRUITER` (hiện thêm phone + companyName)
- `Ekip & Nhà sản xuất` → `PRODUCER` (hiện thêm phone + email)

| UI element | FR ID | Endpoint |
|---|---|---|
| Realtime check username | `FR-AU-003` | `POST /auth/email/check-username-unique` (debounce 500ms) |
| "Hoàn thành" submit | `FR-AU-004` | `POST /auth/email/complete-registration` với `{ email, otp, username, role, fullName }` |
| Tạo Profile + ACTIVE | `FR-AU-004` | BE tạo `Profile(status=DRAFT)` + phát hành JWT cặp (access 15m, refresh 7d) |
| Welcome email | `FR-AU-004` | Non-blocking, log warning nếu fail |
| Mã giới thiệu | `FR-CP-021` | Sau complete → gọi `POST /referral/enter-affilate-code` |

---

### 9.6. [Screen 5] SSO Complete — `/auth (ChangeRegisterFormGoogle)`

<img src="./screenshots/screen-05.png" alt="Màn hoàn thành đăng ký qua SSO Google/Facebook" width="380"/>

| UI element | FR ID | Endpoint |
|---|---|---|
| Hiển thị sau Google/FB login mới | `FR-AU-014` | User mới có `role=USER` → bắt buộc vào màn này |
| Submit | `FR-AU-015` | `POST /auth/sso/complete-registration` (Guard: `JwtGuard`) |
| Update role + username + tạo Profile | `FR-AU-015` | BE cập nhật `User` và tạo `Profile` nếu chưa có |

---

### 9.7. [Screen 6] Forgot Password — `/auth (ForgotForm)`

<img src="./screenshots/screen-06.png" alt="Màn quên mật khẩu" width="380"/>

| UI element | FR ID | Endpoint |
|---|---|---|
| Submit email | `FR-AU-030` | `POST /auth/forgot-password` — **luôn trả 204** |
| Không leak email tồn tại | `NFR-SEC-04` | Enforced — không có error "email không tồn tại" |
| Email link | `FR-AU-030` | `{FRONTEND_URL}/reset-password?hash=<JWT>` |

---

### 9.8. [Screen 7] Reset Password — `/auth (ChangePasswordForm)`

<img src="./screenshots/screen-07.png" alt="Màn đặt lại mật khẩu" width="380"/>

| UI element | FR ID | Endpoint |
|---|---|---|
| Submit new password | `FR-AU-031` | `POST /auth/reset/password` với `{ email, hash, password }` |
| Invalidate all sessions | `FR-AU-031` | BE xoá toàn bộ Session của user |
| Bcrypt hash | `NFR-SEC-01` | salt ≥ 10 rounds |

---

### 9.9. [Screen 8] Register Success — `/auth (RegisterSuccess)`

<img src="./screenshots/screen-08.png" alt="Màn đăng ký thành công với countdown redirect" width="380"/>

| UI element | FR ID | Note |
|---|---|---|
| Countdown 5s auto-redirect | `UC-AU-001` | Sau `FR-AU-004` thành công → navigate `/main/(tabs)` |
| Persist auth state | `NFR-UX-01` | Token lưu AsyncStorage, rehydrate khi cold start |

---

### 9.10. [Screen 9] Profile View — `/main/profile`

<img src="./screenshots/screen-09.png" alt="Màn xem profile với avatar hero, role badge, tabs Portfolio/Kinh nghiệm/Dự án" width="380"/>

**Role badge màu:** `TALENT` = xanh lá `#A6FFAD` · `RECRUITER` = vàng `#FFC634` · `PRODUCER` = xanh dương `#518EF8`

**Status badge:** `Nháp` (DRAFT) · `Đang xác minh` · `Đã xác minh ✓` (APPROVED) · `Đã từ chối`

| UI element | FR ID | Endpoint |
|---|---|---|
| Load profile của mình | `FR-AU-050` | `GET /auth/me` + `GET /profile/:userId` |
| View public profile | `FR-AU-048` | `GET /profile/:userId` |
| Tap ✏️ edit | `FR-AU-041` | Navigate sang Edit Talent/Recruiter/Producer screen (tuỳ role) |
| "+ Thêm kinh nghiệm" | `FR-AU-042` | `POST /profile/update/experience` với `Experience[]` |
| Tab "Dự án" add | `FR-AU-043` | `POST /profile/update/project` với `Project[]` |
| Tab "Portfolio" | `FR-AU-044` | `POST /profile/update/demo-ids` với `DemoItem[]` |
| Tap avatar (edit mode) | `FR-AU-040` | `POST /profile/update/avatar` với `{ fileId }` |

---

### 9.11. [Screen 10] Edit Profile — Talent — `/main/profile-edit`

<img src="./screenshots/screen-10.png" alt="Màn chỉnh sửa profile Talent với avatar, fields bio/role/DOB/height..." width="380"/>

> Lưu ý: mockup chỉ hiển thị một phần fields trên 1 viewport. Form thật scroll xuống có thêm: cân nặng, số đo 3 vòng, tỉnh/phường, màu tóc/mắt, mobility, body type, ngoại hình nổi bật, thù lao mong muốn, ngôn ngữ (multi-select).

| UI element | FR ID | Endpoint |
|---|---|---|
| Tap avatar → ChangeAvatar sheet | `FR-AU-040` | Upload qua module Files → `POST /profile/update/avatar` |
| Submit "Lưu thông tin" | `FR-AU-041` | `POST /profile/update/bio` với `UpdateBioDto` (Talent payload) |
| Fields polymorphic Talent | `FR-AU-041` | phoneNumber, description, role, dob, gender, province/ward, height/weight, hairColor, eyeColor, lang[], latitude/longitude |
| DB storage | `DB-Bio` | Lưu vào collection `Bio` (polymorphic theo role) |
| Disable khi PENDING | `FR-AU-041` | Button "Lưu" disable khi `Profile.status = PENDING` |

---

### 9.12. [Screen 11] Edit Profile — Recruiter — `/main/profile-edit/recruiter`

<img src="./screenshots/screen-11.png" alt="Màn chỉnh sửa profile Recruiter với avatar vàng, companyName, taxcode..." width="380"/>

> Mockup hiển thị một phần fields. Form thật có thêm: loại dự án thường tuyển, tần suất tuyển dụng, ngôn ngữ, tỉnh/phường, địa chỉ chi tiết.

| UI element | FR ID | Endpoint |
|---|---|---|
| Submit | `FR-AU-041` | `POST /profile/update/bio` polymorphic payload RECRUITER |
| Fields riêng | `FR-AU-041` | `companyName, taxcode, recruitmentRole[], recruitmentFreq[], projectTypes[]` |
| DB storage | `DB-RecruiterBio` | Lưu vào collection `RecruiterBio` |
| taxcode PII 🟡 | `NFR-SEC-02` | Chỉ RECRUITER/ADMIN view được |

**Ghi chú:** Không có field hình thể (height/weight/…) vì không phải Talent.

---

### 9.13. [Screen 12] Edit Profile — Producer — `/main/profile-edit/producer`

<img src="./screenshots/screen-12.png" alt="Màn chỉnh sửa profile Producer với avatar xanh, skills, YoE, mức giá..." width="380"/>

> Form thật có thêm: kinh nghiệm dự án (multi-select JobType), tình trạng sẵn sàng, link portfolio, vùng làm việc, ngôn ngữ.

| UI element | FR ID | Endpoint |
|---|---|---|
| Submit | `FR-AU-041` | `POST /profile/update/bio` polymorphic PRODUCER |
| Fields riêng | `FR-AU-041` | `roles[], skill[] (ProducerSkill enum), yoe, portfolioLink, paymentAmount, available, workingRegion[]` |
| DB storage | `DB-ProducerBio` | Lưu vào collection `ProducerBio` |
| Enum `ProducerSkill` | | `PREMIERE | DAVINCI | CANON | SONY_A7S` |
| Geo-search fields | | Có `latitude, longitude, locationPrivacy` giống Talent |

---

### 9.14. [Screen 13] Setting — `/main/setting`

> ⚠️ **Trạng thái hiện tại:** Màn thật đang hiển thị placeholder "Coming Feature". Mockup dưới đây thể hiện **thiết kế dự kiến** sau khi implement đầy đủ.

<img src="./screenshots/screen-13.png" alt="Màn Cài đặt dự kiến: ngôn ngữ, thông báo, đổi mật khẩu, đăng xuất, xoá tài khoản" width="380"/>

| UI element | FR ID | Endpoint |
|---|---|---|
| "Chỉnh sửa tài khoản" | `FR-AU-051` | `PATCH /auth/me` (email, fullName) |
| "Đổi mật khẩu" | `FR-AU-051` | `PATCH /auth/me` (password) |
| "Đăng xuất" | `FR-AU-022` | `POST /auth/logout` → xoá Session + clear AsyncStorage |
| "Xoá tài khoản" | `FR-AU-052` | `DELETE /auth` → **soft delete** (`User.deleted=true`) |
| Confirmation dialog | `NFR-UX-03` | Bắt buộc trước xoá (irreversible) |

**Gap:** `UC-AU-004` — khi ADMIN ban user hoặc user tự xoá, session hiện tại vẫn còn — cần bổ sung xoá toàn bộ Session của user.

---

### 9.15. [Background] Refresh Token Flow — không có UI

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

**Mapping FRs:**

| Step | FR ID |
|---|---|
| Token issue | `FR-AU-020` |
| Refresh flow + hash rotation | `FR-AU-021` |
| SHA256 hash chống token reuse | `NFR-SEC-02` |
| p95 ≤ 200ms | `NFR-PERF-02` |
| Axios interceptor pattern ở mobile | `UC-AU-003` |

---

### 9.16. Coverage Matrix — FR ↔ Screen

| FR ID | Mô tả | Screen(s) | Endpoint |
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

## 8. Phụ lục — Thuật ngữ

| Thuật ngữ | Giải nghĩa |
|---|---|
| **OTP** | One-Time Password — mã 6 chữ số dùng 1 lần để verify email |
| **JWT** | JSON Web Token — token có chữ ký HS256 |
| **PKCE** | Proof Key for Code Exchange — mở rộng OAuth2 cho mobile/SPA |
| **Session hash** | SHA256 random string lưu trong DB để chống reuse refresh token |
| **RBAC** | Role-Based Access Control — phân quyền theo vai trò |
| **Soft delete** | Đánh dấu `deleted=true` thay vì xoá record |
| **SSO** | Single Sign-On — đăng nhập qua Google/Facebook |
| **Talent / Recruiter / Producer** | 3 role nghiệp vụ chính của nền tảng iTalent |
| **Profile status** | `DRAFT` (chưa duyệt) / `APPROVED` (đã duyệt) |

---

## 10. Quy tắc kiểm tra dữ liệu đầu vào (Validation Rules)

Phần này tổng hợp quy tắc validate input cho 13 màn hình của Module 1 (Auth & Users). Các quy tắc được áp dụng ở cả client (UX) và server (bắt buộc, authoritative).

| Screen | Field | Rule |
|---|---|---|
| **AU_001_01 — Đăng nhập** | `email_or_username` | Bắt buộc • Trim khoảng trắng • 3–100 ký tự • Email theo RFC 5322 hoặc username alphanumeric + `_` |
| | `password` | Bắt buộc • 8–64 ký tự • Không ký tự điều khiển • 401 → "Email/Username hoặc mật khẩu không đúng" |
| | `btn_login` | Disabled khi email/mật khẩu rỗng • Spinner khi gọi API • Timeout 10s |
| **AU_002_01 — Đăng ký bước 1** | `email` | Bắt buộc • RFC 5322 • ≤ 100 ký tự • Auto lowercase • Không trùng User.email ACTIVE (409) |
| **AU_003_01 — Xác thực OTP** | `otp_input` | Bắt buộc • Đúng 6 chữ số (0–9) • Auto-focus ô kế • Auto-submit khi đủ 6 • Sai 5 lần → lock 30 phút |
| | `link_resend` | Disabled 60s đầu • Tối đa 3 lần/giờ |
| **AU_004_01 — Hoàn tất đăng ký** | `role_dropdown` | Bắt buộc • 1/3 role |
| | `username` | Bắt buộc • 4–30 ký tự • Chỉ `[a-z0-9_]` • Unique (realtime debounce 500ms) |
| | `password` | Bắt buộc • 8–64 ký tự • 1 hoa + 1 thường + 1 số • bcryptjs salt ≥ 10 |
| | `password_confirm` | Bắt buộc • Khớp 100% với password |
| | `referral_code` | Tùy chọn • 6 ký tự `[A-Z0-9]` • Phải tồn tại AffiliateCode • Không tự refer |
| **AU_005_01 — Hoàn tất SSO** | `role_dropdown` | Bắt buộc |
| | `display_name` | Bắt buộc • 2–100 ký tự Unicode |
| | `phone_number` | Bắt buộc (RECRUITER/PRODUCER) • E.164 hoặc 10 số VN |
| | `company_name` | Tùy chọn • ≤ 200 ký tự |
| **AU_006_01 — Quên mật khẩu** | `email` | Bắt buộc • RFC 5322 • LUÔN trả 204 bất kể tồn tại hay không [NFR-SEC-04] |
| **AU_007_01 — Đổi mật khẩu** | `password_new` | Bắt buộc • 8–64 ký tự • Khác password cũ • 1 hoa + 1 số |
| | `password_confirm` | Bắt buộc • Khớp 100% |
| | Token URL hash | Phải còn hiệu lực < 15 phút |
| **AU_010_01 — Sửa Talent** | `avatar` | ≤ 5MB • JPG/PNG/HEIC • Crop 1:1 |
| | `full_name` | Bắt buộc • 2–100 ký tự |
| | `description` | Bắt buộc • 20–500 ký tự |
| | `role` / `gender` / `hair_color` / `eye_color` / `mobility` / `body_type` / `appearance_highlights` | Bắt buộc (enum) |
| | `dob` | Bắt buộc • DD/MM/YYYY • Tuổi 16–80 |
| | `height` | Tùy chọn • 50–250 cm |
| | `weight` | Bắt buộc • 20–300 kg |
| | `body_stat` | Bắt buộc • Regex `^\d{2,3}-\d{2,3}-\d{2,3}$` |
| | `phone_number` | Bắt buộc • E.164 hoặc 10 số VN |
| | `province` / `ward` | Bắt buộc • ward phụ thuộc province |
| | `remuneration` | Bắt buộc • 50.000–100.000.000 VND/giờ |
| | `lang` | Bắt buộc • ≥ 1 |
| **AU_011_01 — Sửa Recruiter** | `unit_name` | Bắt buộc • 2–200 |
| | `description` | Bắt buộc • 20–500 |
| | `phone_number` | Bắt buộc |
| | `email` | Tùy chọn |
| | `province` / `ward` | Bắt buộc |
| | `recruitment_role` | Bắt buộc (enum) |
| | `project_types` | Bắt buộc • ≥ 1 (enum JobType) |
| | `recruitment_freq` | Bắt buộc (enum) |
| | `taxcode` | Tùy chọn • Regex `^\d{10}(\d{3})?$` • PII [NFR-SEC-02] |
| | `lang` | Bắt buộc • ≥ 1 |
| **AU_012_01 — Sửa Producer** | `full_name` | Bắt buộc • 2–100 |
| | `dob` | Bắt buộc • Tuổi ≥ 18 |
| | `description` | Bắt buộc • 20–1000 |
| | `province` / `ward` | Bắt buộc |
| | `roles` | Bắt buộc (enum ProductionPosType) |
| | `skill` | Bắt buộc • ≥ 1 (enum ProducerSkill) |
| | `project_exp` | Bắt buộc • ≥ 1 (enum JobType) |
| | `yoe` | Tùy chọn • 0–60 |
| | `portfolio_link` | Tùy chọn • URL hợp lệ |
| | `payment_amount` | Tùy chọn • ≥ 100.000 VND |
| | `available` / `working_region` / `lang` | Bắt buộc |
| **AU_013_01 — Cài đặt** | `btn_logout` | Bắt buộc xác nhận dialog |
| | `btn_delete_account` | Xác nhận 2 bước: nhập "XOÁ" + dialog "Không thể khôi phục" • Soft delete |

---

## Lịch sử thay đổi

| Version | Ngày | Tác giả | Thay đổi |
|---|---|---|---|
| 1.0.0 | 2026-04-14 | BMad Master (auto-extract) | Baseline từ codebase hiện tại |
