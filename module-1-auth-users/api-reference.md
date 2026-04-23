# API Reference — Module Auth & Users

> **Base URL:** `https://api.italent.{env}.example.com` (thay `{env}` = `prod` / `stg` / `dev`)
> **Content-Type:** `application/json; charset=utf-8`
> **Auth scheme:** Bearer JWT — header `Authorization: Bearer <accessToken>`
> **Version:** v1 — không có prefix version hiện tại; các endpoint cố định như dưới đây
> **Ngày cập nhật:** 2026-04-14

---

## Mục lục

1. [Authentication & Token](#1-authentication--token)
2. [Convention chung](#2-convention-chung)
3. [Auth Endpoints](#3-auth-endpoints)
4. [Social Login Endpoints](#4-social-login-endpoints)
5. [Users Endpoints (Admin)](#5-users-endpoints-admin)
6. [Profile Endpoints](#6-profile-endpoints)
7. [Error Catalog](#7-error-catalog)
8. [Mobile Integration Guide](#8-mobile-integration-guide)
9. [Sequence Diagrams](#9-sequence-diagrams)

---

## 1. Authentication & Token

### 1.1. Cấu trúc JWT
**Access Token** — signed với `auth.secret` (HS256):
```json
{
  "id": "uuid",
  "role": "TALENT",
  "sessionId": "uuid",
  "iat": 1712000000,
  "exp": 1712000900
}
```

**Refresh Token** — signed với `auth.refreshSecret` (HS256):
```json
{
  "sessionId": "uuid",
  "hash": "sha256-hex",
  "iat": 1712000000,
  "exp": 1712604800
}
```

### 1.2. Token lifetime (mặc định)
| Token | Lifetime | Config key |
|---|---|---|
| Access | 15 phút | `auth.expires` |
| Refresh | 7 ngày | `auth.refreshExpires` |

> Giá trị thực tế lấy từ env — xem `italent-be/src/config/`.

### 1.3. Guards
| Guard | Mô tả |
|---|---|
| `JwtGuard` (default global) | Verify access token |
| `JwtRefreshGuard` | Verify refresh token |
| `RolesGuard` | Kiểm tra `@Roles(...)` decorator |
| `AnonymousGuard` | Cho phép gọi không có token |

---

## 2. Convention chung

### 2.1. Response shape — success
Trả thẳng object/array, **không wrap** `data`.

### 2.2. Response shape — pagination
```json
{
  "data": [ ... ],
  "hasNextPage": true
}
```
Quy ước: `page` bắt đầu từ `1`, `limit` mặc định `10`, tối đa `50`.

### 2.3. Response shape — error
```json
{
  "status": 422,
  "errors": {
    "user": "notFound",
    "describe": "User với email X không tồn tại"
  }
}
```

### 2.4. Mã HTTP
| Code | Ý nghĩa |
|---|---|
| `200 OK` | Thành công, có body |
| `201 Created` | Resource vừa tạo |
| `204 No Content` | Thành công, không body |
| `400 Bad Request` | Payload sai format |
| `401 Unauthorized` | Thiếu/invalid token |
| `403 Forbidden` | Có token nhưng sai role |
| `404 Not Found` | Resource không tồn tại |
| `422 Unprocessable Entity` | Validation fail hoặc business rule vi phạm |
| `500 Internal Server Error` | Lỗi server |

---

## 3. Auth Endpoints

### 3.1. `POST /auth/email/register`
Gửi OTP đăng ký qua email.

- **Guard:** Public
- **Rate limit:** (khuyến nghị bổ sung) 5 req/phút/IP

**Request body**
```json
{
  "email": "user@example.com",
  "password": "Passw0rd!"
}
```

**Response `204 No Content`**

**Errors**
- `422` — email đã tồn tại và active:
```json
{ "status": 422, "errors": { "email": "emailAlreadyExists" } }
```

---

### 3.2. `POST /auth/email/check-otp`
Validate OTP.

**Request**
```json
{ "email": "user@example.com", "otp": "123456" }
```

**Response `200`**
```json
{ "valid": true }
```

---

### 3.3. `POST /auth/email/check-username-unique`
Kiểm tra username khả dụng (realtime form validation).

**Request**
```json
{ "username": "john_doe" }
```

**Response `200`**
```json
{ "unique": true }
```

---

### 3.4. `POST /auth/email/complete-registration`
Hoàn tất đăng ký — tạo Profile, phát hành token.

**Request**
```json
{
  "email": "user@example.com",
  "otp": "123456",
  "username": "john_doe",
  "role": "TALENT",
  "fullName": "Nguyễn Văn A"
}
```
- `role` ∈ `TALENT | RECRUITER | PRODUCER`.

**Response `200` — `LoginResponseDto`**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "tokenExpires": 1712000900000,
  "user": {
    "id": "uuid",
    "email": "user@example.com",
    "username": "john_doe",
    "role": "TALENT",
    "accountStatus": "ACTIVE",
    "authProvider": "EMAIL"
  }
}
```

---

### 3.5. `POST /auth/email/login`
Đăng nhập bằng email hoặc username + password.

- **Guard:** `JwtGuard + AnonymousGuard` (tức nếu đã đăng nhập vẫn cho phép call lại).

**Request** — bắt buộc ít nhất 1 trong `email` hoặc `username`.
```json
{
  "email": "user@example.com",
  "password": "Passw0rd!",
  "onlyAllowAdmin": false
}
```

**Response `200` — `LoginResponseDto`** (giống §3.4)

**Errors**
- `401` — password sai hoặc account không tồn tại
- `403` — `onlyAllowAdmin=true` nhưng user không phải admin
- `422` — user đăng ký bằng SSO:
```json
{ "status": 422, "errors": { "user": "loginViaProvider", "describe": "Vui lòng đăng nhập bằng Google" } }
```

---

### 3.6. `POST /auth/forgot-password`
Gửi email reset password.

**Request**
```json
{ "email": "user@example.com" }
```

**Response `204 No Content`** — luôn trả 204 không phụ thuộc email tồn tại.

---

### 3.7. `POST /auth/reset/password`
Đặt lại password bằng hash từ email.

**Request**
```json
{
  "email": "user@example.com",
  "hash": "jwt-hash-from-email-link",
  "password": "NewPassw0rd!"
}
```

**Response `204`**

**Errors**
- `422` — hash invalid / hết hạn.

---

### 3.8. `POST /auth/sso/complete-registration`
Sau social login mới, hoàn tất chọn role & username.

- **Guard:** `JwtGuard`

**Request**
```json
{ "username": "john_doe", "role": "TALENT" }
```

**Response `200` — `LoginResponseDto`** (đã update role, phát hành token mới).

---

### 3.9. `GET /auth/me`
Lấy thông tin user hiện tại.

- **Guard:** `JwtGuard`

**Response `200` — `UserModel`**
```json
{
  "id": "uuid",
  "email": "user@example.com",
  "username": "john_doe",
  "role": "TALENT",
  "accountStatus": "ACTIVE",
  "authProvider": "EMAIL",
  "profile": { "id": "uuid", "status": "DRAFT", "avatarId": "..." }
}
```

---

### 3.10. `PATCH /auth/me`
Update thông tin cá nhân.

- **Guard:** `JwtGuard`

**Request** (tất cả field optional)
```json
{ "email": "new@example.com", "password": "NewPass!", "fullName": "Tên mới" }
```

**Response `200` — `UserModel`**

---

### 3.11. `POST /auth/refresh`
Refresh token.

- **Guard:** `JwtRefreshGuard` (verify refresh token từ header `Authorization: Bearer <refreshToken>`)

**Request:** không có body.

**Response `200`**
```json
{
  "token": "new-access-token",
  "refreshToken": "new-refresh-token",
  "tokenExpires": 1712002000000
}
```

**Lưu ý:** `hash` trong session được rotate — refresh token cũ **không dùng lại được**.

---

### 3.12. `POST /auth/logout`
Xoá session hiện tại.

- **Guard:** `JwtGuard`

**Response `204`**

---

### 3.13. `DELETE /auth`
Soft delete tài khoản hiện tại.

- **Guard:** `JwtGuard`

**Response `204`**

**Side effect:** `User.deleted = true`, **khuyến nghị** bổ sung xoá toàn bộ Session.

---

## 4. Social Login Endpoints

### 4.1. `POST /auth/google/login`
Google OAuth2 + PKCE (native client).

**Request**
```json
{
  "code": "4/0Ad...",
  "codeVerifier": "random-43-chars"
}
```

**Response `200` — `LoginResponseDto`**

**Logic trả về:**
- User cũ (match `ssoId`) → login bình thường.
- User mới → `role=USER`, client cần tiếp tục gọi `/auth/sso/complete-registration`.
- Email trùng user EMAIL provider → `422` yêu cầu đổi provider.

---

### 4.2. `POST /auth/google/login/with-id-token`
Google Sign-In với ID Token (khi client đã có sẵn ID token).

**Request**
```json
{ "idToken": "eyJhbGciOi..." }
```

**Response:** như §4.1.

---

### 4.3. `POST /auth/facebook/login`
Facebook Login.

**Request**
```json
{ "accessToken": "EAABsb..." }
```

**Response:** như §4.1.

---

## 5. Users Endpoints (Admin)

### 5.1. `POST /users` — `@Roles(ADMIN, SUPER_ADMIN)`
Admin tạo user trực tiếp.

**Request** — `CreateUserDto`
```json
{
  "email": "admin2@example.com",
  "username": "admin2",
  "password": "StrongP@ss",
  "role": "ADMIN",
  "accountStatus": "ACTIVE"
}
```

**Response `201` — `User`**

---

### 5.2. `GET /users` — `@Roles(ADMIN, SUPER_ADMIN)`
Danh sách user có phân trang và filter.

**Query params**
| Param | Type | Default | Mô tả |
|---|---|---|---|
| `page` | int | 1 | |
| `limit` | int | 10 | max 50 |
| `role` | Role | — | filter theo role |
| `status` | AccountStatus | — | filter theo status |
| `search` | string | — | substring trong email/username |

**Response `200`**
```json
{
  "data": [ { "id": "...", "email": "...", "role": "TALENT", "accountStatus": "ACTIVE" } ],
  "hasNextPage": true
}
```

---

### 5.3. `GET /users/:id` — `JwtGuard`
Chi tiết user. Mọi user login đều gọi được.

**Response `200` — `User | null`**

---

### 5.4. `PATCH /users/:id` — `@Roles(ADMIN, SUPER_ADMIN)`
Update user.

**Request** — `UpdateUserDto` (tất cả optional)
```json
{ "accountStatus": "INACTIVE", "role": "TALENT" }
```

**Response `200` — `User`**

---

### 5.5. `DELETE /users/:id` — `@Roles(ADMIN, SUPER_ADMIN)`
**Hard delete** user.

**Response `204`**

---

## 6. Profile Endpoints

### 6.1. `POST /profile/update/avatar` — `JwtGuard`

**Request**
```json
{ "fileId": "uuid-of-uploaded-file" }
```

**Response `200` — `ProfileSummaryResponseDto`**
```json
{
  "id": "uuid",
  "userId": "uuid",
  "name": "Nguyễn Văn A",
  "avatar": { "id": "uuid", "url": "https://cdn.../avatar.jpg" },
  "status": "DRAFT"
}
```

---

### 6.2. `POST /profile/update/bio` — `JwtGuard`
Upsert bio **tuỳ theo role** của user đang login.

**Request (Talent)** — `UpdateBioDto`
```json
{
  "phoneNumber": "+84912345678",
  "description": "Diễn viên tự do...",
  "role": "ACTOR",
  "dob": "1995-06-01",
  "gender": "MALE",
  "province": "HCM",
  "ward": "Thảo Điền",
  "height": 178,
  "weight": 68,
  "hairColor": "BLACK",
  "eyeColor": "BROWN",
  "lang": ["vi", "en"],
  "latitude": 10.802,
  "longitude": 106.729,
  "locationPrivacy": "EXACT"
}
```

**Request (Recruiter)**
```json
{
  "companyName": "Studio ABC",
  "taxcode": "0101234567",
  "recruitmentRole": ["DIRECTOR", "CASTING"],
  "projectTypes": ["TVC", "FILM"],
  "province": "HN"
}
```

**Request (Producer)**
```json
{
  "roles": ["CAMERAMAN"],
  "skill": ["PREMIERE", "DAVINCI"],
  "yoe": 5,
  "available": "FULL_TIME",
  "portfolioLink": "https://vimeo.com/xxx"
}
```

**Response `200`** — object Bio tương ứng.

---

### 6.3. `POST /profile/update/experience` — `JwtGuard`
Upsert mảng kinh nghiệm.

**Request**
```json
{
  "experience": [
    { "position": "Lead Actor", "projectName": "Phim ABC", "startYear": "2022", "endYear": "2023", "description": "..." }
  ]
}
```

**Response `200` — `Experience[]`**

---

### 6.4. `POST /profile/update/project` — `JwtGuard`

**Request**
```json
{
  "project": [
    { "projectName": "MV XYZ", "year": "2024", "position": "Diễn viên chính", "production": "Studio ABC" }
  ]
}
```

**Response `200` — `Project[]`**

---

### 6.5. `POST /profile/update/demo-ids` — `JwtGuard`

**Request**
```json
{
  "demoItems": [
    { "fileId": "file-uuid-1" },
    { "fileId": "file-uuid-2" }
  ]
}
```

**Response `200` — `DemoItem[]`**

---

### 6.6. `GET /profile` — `JwtGuard`
Browse Talent profiles (role-filtered).

**Query params** — `QueryTalentProfileDto`
| Param | Type | Mô tả |
|---|---|---|
| `page`, `limit` | int | Phân trang |
| `province` | string | |
| `role` | JobPosition | |
| `gender` | Gender | |
| `lang` | string[] | |
| `hairColor`, `eyeColor`, `bodyType` | enum | |
| `heightFrom`, `heightTo` | int | |

**Response `200`** — pagination wrapper của `ProfileSummaryResponseDto`.

---

### 6.7. `GET /profile/recruiter` — `JwtGuard`
Tương tự §6.6 nhưng cho `RecruiterBio`. Filter: `companyName`, `province`, `projectTypes`.

### 6.8. `GET /profile/producer` — `JwtGuard`
Tương tự cho `ProducerBio`. Filter: `skill[]`, `available`, `workingRegion[]`, `yoeFrom`.

### 6.9. `GET /profile/:userId` — Public
Lấy profile public của 1 user bất kỳ.

**Response `200` — `ProfileSummaryResponseDto`**
```json
{
  "id": "uuid",
  "userId": "uuid",
  "name": "...",
  "avatar": { "id": "...", "url": "..." },
  "cover": { "id": "...", "url": "..." },
  "bio": { /* hoặc recruiterBio / producerBio */ },
  "experience": [ ... ],
  "project": [ ... ],
  "demos": [ { "id": "...", "file": { "url": "..." } } ],
  "status": "APPROVED"
}
```

---

## 7. Error Catalog

| Code | `errors.user` | `errors.describe` (VI) | Root cause |
|---|---|---|---|
| 422 | `userNotFound` | Không tìm thấy tài khoản | Email/username sai |
| 422 | `notFound` | User không tồn tại | Generic lookup fail |
| 422 | `inactiveAccount` | Tài khoản chưa kích hoạt | Register nhưng chưa complete |
| 422 | `loginViaProvider` | Tài khoản đã đăng ký bằng Google/Facebook | Cross-provider login |
| 422 | `incorrectPassword` | Sai mật khẩu | bcrypt fail |
| 422 | `emailAlreadyExists` | Email đã tồn tại | Duplicate register |
| 422 | `usernameAlreadyExists` | Username đã tồn tại | Duplicate username |
| 422 | `invalidOtp` | OTP không hợp lệ | OTP sai/hết hạn |
| 422 | `invalidHash` | Link reset password sai/hết hạn | Hash JWT fail |
| 401 | — | Unauthorized | Token thiếu/sai |
| 403 | — | Forbidden | Sai role |

---

## 8. Mobile Integration Guide

### 8.1. Token storage
```typescript
// services/token.services.ts
import AsyncStorage from '@react-native-async-storage/async-storage';

export const TokenService = {
  async set(accessToken: string, refreshToken: string) {
    await AsyncStorage.multiSet([
      ['accessToken', accessToken],
      ['refreshToken', refreshToken],
    ]);
  },
  async get() {
    return {
      access: await AsyncStorage.getItem('accessToken'),
      refresh: await AsyncStorage.getItem('refreshToken'),
    };
  },
  async clear() {
    await AsyncStorage.multiRemove(['accessToken', 'refreshToken']);
  },
};
```

> ⚠️ **Khuyến nghị production**: chuyển sang `expo-secure-store` (Keychain/Keystore).

### 8.2. Axios interceptor cho refresh token
```typescript
import axios from 'axios';
import { TokenService } from './token.services';

const api = axios.create({ baseURL: process.env.API_URL });

api.interceptors.request.use(async (config) => {
  const { access } = await TokenService.get();
  if (access) config.headers.Authorization = `Bearer ${access}`;
  return config;
});

let refreshPromise: Promise<string | null> | null = null;

api.interceptors.response.use(
  (r) => r,
  async (error) => {
    const original = error.config;
    if (error.response?.status === 401 && !original._retry) {
      original._retry = true;
      refreshPromise ??= (async () => {
        const { refresh } = await TokenService.get();
        if (!refresh) return null;
        try {
          const { data } = await axios.post(
            `${process.env.API_URL}/auth/refresh`,
            {},
            { headers: { Authorization: `Bearer ${refresh}` } },
          );
          await TokenService.set(data.token, data.refreshToken);
          return data.token as string;
        } catch {
          await TokenService.clear();
          return null;
        } finally {
          refreshPromise = null;
        }
      })();
      const newToken = await refreshPromise;
      if (!newToken) return Promise.reject(error);
      original.headers.Authorization = `Bearer ${newToken}`;
      return api(original);
    }
    return Promise.reject(error);
  },
);

export default api;
```

### 8.3. Google Login (Expo)
```typescript
import * as AuthSession from 'expo-auth-session';
import * as WebBrowser from 'expo-web-browser';

WebBrowser.maybeCompleteAuthSession();

const redirectUri = AuthSession.makeRedirectUri({ scheme: 'italent' });
const discovery = await AuthSession.fetchDiscoveryAsync('https://accounts.google.com');

const authRequest = new AuthSession.AuthRequest({
  clientId: process.env.GOOGLE_CLIENT_ID!,
  scopes: ['openid', 'profile', 'email'],
  redirectUri,
  usePKCE: true,
});
await authRequest.makeAuthUrlAsync(discovery);
const result = await authRequest.promptAsync(discovery);

if (result.type === 'success') {
  const { code } = result.params;
  const codeVerifier = authRequest.codeVerifier!;
  const { data } = await api.post('/auth/google/login', { code, codeVerifier });
  await TokenService.set(data.token, data.refreshToken);
  if (data.user.role === 'USER') {
    // redirect đến màn chọn role
  }
}
```

### 8.4. Auth state (Context API)
Screen tham chiếu: `app/auth/index.tsx`, `AuthProvider.tsx`.

```typescript
const { isAuthenticated, user, currentRole, login, logout } = useAuth();
```

`AuthProvider` rehydrate từ AsyncStorage khi app cold start → gọi `GET /auth/me` verify token còn hợp lệ.

### 8.5. Mapping màn hình ↔ endpoint

| Màn hình (italent-dev) | Endpoint gọi |
|---|---|
| `app/auth/index.tsx` (Login) | `POST /auth/email/login`, `POST /auth/google/login`, `POST /auth/facebook/login` |
| `app/auth/index.tsx` (Register) | `POST /auth/email/register` → check-otp → check-username → complete-registration |
| `app/main/profile/index.tsx` | `GET /auth/me`, `GET /profile/:userId` |
| `app/main/profile-edit/index.tsx` | `POST /profile/update/{avatar,bio,experience,project,demo-ids}` |
| `app/main/setting/index.tsx` | `PATCH /auth/me`, `POST /auth/logout`, `DELETE /auth` |

---

## 9. Sequence Diagrams

### 9.1. Email registration (3-step)

```
Mobile              Backend              MailService             DB
  │                    │                     │                    │
  │ POST /register     │                     │                    │
  ├───────────────────▶│                     │                    │
  │                    │ hash password       │                    │
  │                    │ generate OTP        │                    │
  │                    │ create User(INACTIVE)                    │
  │                    ├─────────────────────────────────────────▶│
  │                    │ sendOtp(email, otp) │                    │
  │                    ├────────────────────▶│                    │
  │◀──── 204 ──────────┤                     │                    │
  │                    │                     │                    │
  │ POST /check-otp    │                     │                    │
  ├───────────────────▶│ find User by email  │                    │
  │                    ├─────────────────────────────────────────▶│
  │◀── {valid:true} ───┤                     │                    │
  │                    │                     │                    │
  │ POST /complete-registration              │                    │
  ├───────────────────▶│ validate OTP again  │                    │
  │                    │ set ACTIVE          │                    │
  │                    │ create Profile+Session                   │
  │                    ├─────────────────────────────────────────▶│
  │                    │ sign JWT access+refresh                  │
  │◀── LoginResponse ──┤                     │                    │
  │                    │ send welcome mail   │                    │
  │                    ├────────────────────▶│                    │
```

### 9.2. Refresh token (automatic rotation)

```
Mobile                Backend                   DB
  │ GET /any-api         │                       │
  ├────────────────────▶│ verify access: EXPIRED │
  │◀──── 401 ──────────┤                         │
  │ POST /auth/refresh  │                        │
  │ (refreshToken)      │                        │
  ├────────────────────▶│ verify refresh JWT     │
  │                     │ find Session by sessionId
  │                     ├──────────────────────▶│
  │                     │ assert session.hash == refreshToken.hash
  │                     │ rotate hash (new SHA256)
  │                     ├──────────────────────▶│
  │                     │ sign new access+refresh
  │◀── {token,refresh}──┤                       │
  │ retry original req  │                       │
```

### 9.3. Google login — new user

```
Mobile              GoogleAuth          Backend              DB
  │ launch PKCE        │                    │                   │
  ├──────────────────▶│                     │                   │
  │                    │ user consents       │                   │
  │◀─ code ───────────┤                     │                   │
  │ POST /auth/google/login                  │                   │
  │ {code, codeVerifier}                     │                   │
  ├──────────────────────────────────────▶│                     │
  │                                        │ exchange for tokens│
  │                                        ├───────────────────▶│ (Google)
  │                                        │ verify id_token    │
  │                                        │ find User by ssoId │
  │                                        ├───────────────────▶│ not found
  │                                        │ create User(role=USER, ssoId)
  │                                        │ create Session     │
  │◀── LoginResponse (role=USER) ─────────┤                    │
  │ navigate to ChooseRole screen            │                   │
  │ POST /auth/sso/complete-registration     │                   │
  │ {username, role=TALENT}                  │                   │
  ├──────────────────────────────────────▶│ update User        │
  │                                        │ create Profile     │
  │◀── LoginResponse (role=TALENT) ───────┤                    │
```

---

## Lịch sử thay đổi

| Version | Ngày | Thay đổi |
|---|---|---|
| 1.0.0 | 2026-04-14 | Baseline — 22 endpoints, mobile integration guide |
