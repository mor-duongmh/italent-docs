# Database Design — Module Auth & Users

> **Phạm vi:** Các collection MongoDB phục vụ xác thực, quản lý người dùng và hồ sơ cá nhân của nền tảng iTalent.
> **DBMS:** MongoDB (replica set) — truy cập qua Prisma (`provider = "mongodb"`).
> **Source of truth:** `italent-be/prisma/schema.prisma`.
> **Ngày cập nhật:** 2026-04-14.

---

## Mục lục

1. [Tổng quan](#1-tổng-quan)
2. [Entity Relationship Diagram](#2-entity-relationship-diagram)
3. [Danh sách Collections](#3-danh-sách-collections)
4. [Chi tiết từng Collection](#4-chi-tiết-từng-collection)
5. [Enums](#5-enums)
6. [Embedded Types](#6-embedded-types)
7. [Indexes khuyến nghị](#7-indexes-khuyến-nghị)
8. [Chiến lược dữ liệu](#8-chiến-lược-dữ-liệu)
9. [Migration & Seeding](#9-migration--seeding)
10. [Data Dictionary (bảng tra cứu)](#10-data-dictionary)

---

## 1. Tổng quan

### 1.1. Nguyên tắc thiết kế
- **Document-oriented**: dữ liệu gắn chặt với user (Bio, Experience, Project) được nhúng (**embedded**) để tối ưu read latency; dữ liệu có FK cross-model (Session, DemoItem) được lưu **collection riêng** do MongoDB không hỗ trợ FK trong embedded document.
- **UUID làm primary key**: mọi collection dùng `@id @default(uuid()) @map("_id")` thay vì ObjectId — thuận tiện cho distributed ID, client-generated ID.
- **Soft delete toàn hệ thống**: dùng `prisma-extension-soft-delete` — field `deleted: Boolean @default(false)` ở `User`, filter tự động ở query.
- **Timestamp chuẩn**: `createdAt`, `updatedAt` với `@default(now())` và `@updatedAt`.

### 1.2. Phạm vi tài liệu này
Tài liệu mô tả **7 collection** và **các embedded type** trực tiếp liên quan tới Auth & Users:

| Type | Tên | Ghi chú |
|---|---|---|
| Collection | `User` | Tài khoản người dùng |
| Collection | `Session` | Phiên đăng nhập |
| Collection | `Profile` | Hồ sơ cá nhân (1-1 với User) |
| Collection | `Bio` | Bio dành cho TALENT |
| Collection | `RecruiterBio` | Bio dành cho RECRUITER |
| Collection | `ProducerBio` | Bio dành cho PRODUCER |
| Collection | `DemoItem` | File demo reel (phải tách do FK) |
| Embedded | `Experience` | Kinh nghiệm làm việc (nhúng trong Profile) |
| Embedded | `Project` | Dự án portfolio (nhúng trong Profile) |

---

## 2. Entity Relationship Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                              User                                   │
│  id (PK) · username · email · password · otp · ssoId                │
│  accountStatus · authProvider · role · deleted · timestamps         │
└────────┬──────────────────────────┬─────────────────────────────────┘
         │ 1                        │ 1
         │                          │ *
         │ 1                        ▼
         ▼                  ┌──────────────┐
┌────────────────┐          │   Session    │
│    Profile     │          │  id · userId │
│   id · userId  │          │  hash        │
│   avatarId     │          │  timestamps  │
│   coverId      │          └──────────────┘
│   status       │
└───┬───┬───┬───┬┘
    │1  │1  │1  │ 1-*
    ▼   ▼   ▼   ▼
  Bio  Recruiter Producer  DemoItem
       Bio       Bio       (tách vì FK → File)

      ┌───────────────┐           ┌──────────────┐
      │ Experience [] │           │   Project [] │
      │  (embedded)   │           │  (embedded)  │
      └───────────────┘           └──────────────┘
```

**Cardinality summary**
- `User 1—1 Profile` (`Profile.userId @unique`)
- `User 1—* Session`
- `Profile 1—0..1 Bio | RecruiterBio | ProducerBio` (polymorphic theo role)
- `Profile 1—* DemoItem`
- `Profile` embeds `Experience[]` và `Project[]`
- `Profile *—1 File` (avatar, cover) — file module (ngoài scope tài liệu này)

---

## 3. Danh sách Collections

| Collection | Mục đích | Est. cardinality (prod) |
|---|---|---|
| `User` | Tài khoản người dùng | 100k — 1M |
| `Session` | Phiên đăng nhập hiện hành | 3x `User` (multi-device) |
| `Profile` | Hồ sơ công khai | ≤ `User` |
| `Bio` | Extension cho Talent | ~60% `User` |
| `RecruiterBio` | Extension cho Recruiter | ~20% `User` |
| `ProducerBio` | Extension cho Producer | ~15% `User` |
| `DemoItem` | File demo reel | ~3x `Profile(TALENT)` |

---

## 4. Chi tiết từng Collection

### 4.1. `User` — `prisma/schema.prisma:17-58`

Đại diện cho một tài khoản người dùng trong hệ thống.

| Field | Type | Nullable | Default | Ràng buộc | Mô tả |
|---|---|---|---|---|---|
| `id` | `String` (UUID) | No | `uuid()` | Primary Key — `@map("_id")` | Định danh user |
| `username` | `String` | Yes | — | Unique (application-level check) | Tên đăng nhập hiển thị |
| `email` | `String` | Yes | — | RFC 5322, **lowercase** (transformer) | Email đăng nhập |
| `password` | `String` | Yes | — | Hash bcryptjs | `null` nếu dùng SSO |
| `otp` | `String` | Yes | — | 6 chữ số khi pending register | OTP xác minh email |
| `accountStatus` | `AccountStatus` | No | `INACTIVE` | Enum | `ACTIVE` \| `INACTIVE` |
| `authProvider` | `AuthProvider?` | Yes | — | Enum | `EMAIL` \| `GOOGLE` \| `FACEBOOK` |
| `ssoId` | `String` | Yes | — | ID từ Google `sub` / FB `id` | Dùng để match social login |
| `role` | `Role` | No | `USER` | Enum (6 giá trị) | RBAC role |
| `affiliateCodeId` | `String` | Yes | — | FK → `AffiliateCode.id` | Code affiliate user đã dùng |
| `deleted` | `Boolean` | No | `false` | Soft delete flag | Mọi query tự filter `deleted=false` |
| `createdAt` | `DateTime` | No | `now()` | — | Timestamp tạo |
| `updatedAt` | `DateTime` | No | `@updatedAt` | — | Timestamp cập nhật |

**Relations (outbound):**
- `profile` ↔ `Profile` (1-1)
- `Session[]` ↔ `Session` (1-*)
- Và nhiều relation với các module khác (Job, Blog, Product, Notification, …) — không thuộc scope module này.

**Ràng buộc nghiệp vụ (application-level):**
- `email` **should be unique khi `accountStatus=ACTIVE`** (logic trong service, chưa có constraint DB).
- `username` **should be unique** (logic check ở `/auth/email/check-username-unique`).
- Khi `authProvider=EMAIL` thì `password` bắt buộc khác `null`.
- Khi `authProvider ∈ {GOOGLE, FACEBOOK}` thì `ssoId` bắt buộc khác `null`.

**⚠️ Gap hiện tại:**
- Không có unique index ở DB cho `email` và `username` — rủi ro race condition trong lúc register.
- OTP không có TTL field → không thể expire tự động.

---

### 4.2. `Session` — `prisma/schema.prisma:802-809`

Lưu phiên đăng nhập để validate refresh token.

| Field | Type | Nullable | Default | Ràng buộc | Mô tả |
|---|---|---|---|---|---|
| `id` | `String` (UUID) | No | `uuid()` | PK | `sessionId` nhúng trong JWT payload |
| `userId` | `String` | No | — | FK → `User.id` | User sở hữu phiên |
| `hash` | `String` | No | — | SHA256 random | Dùng để match `hash` trong refresh token JWT |
| `createdAt` | `DateTime` | No | `now()` | — | Thời điểm login |
| `updatedAt` | `DateTime` | No | `@updatedAt` | — | Thời điểm rotate hash gần nhất |

**Nguyên tắc vận hành:**
- Mỗi lần login (email hoặc SSO) → tạo 1 `Session`.
- Mỗi lần refresh thành công → **rotate** `hash` để invalidate refresh token cũ.
- Logout → xoá Session.
- Session không có `expiresAt` — việc expire dựa vào refresh token JWT `exp`.

**⚠️ Gap:** Khi refresh token hết hạn, record Session vẫn nằm trong DB. Cần **cron job dọn dẹp** định kỳ các Session có `updatedAt` cũ hơn `refreshExpires`.

---

### 4.3. `Profile` — `prisma/schema.prisma:110-128`

Hồ sơ công khai của user.

| Field | Type | Nullable | Default | Ràng buộc | Mô tả |
|---|---|---|---|---|---|
| `id` | `String` (UUID) | No | `uuid()` | PK | |
| `name` | `String` | Yes | — | | Tên hiển thị (thường = `user.username` hoặc `fullName`) |
| `userId` | `String` | No | — | **`@unique`**, FK → `User.id` | Enforces 1-1 |
| `avatarId` | `String` | Yes | — | FK → `File.id` (`@relation("avatar")`) | |
| `coverId` | `String` | Yes | — | FK → `File.id` (`@relation("cover")`) | |
| `status` | `ProfileStatus` | No | `DRAFT` | Enum | `DRAFT` \| `APPROVED` |
| `createdAt` | `DateTime` | No | `now()` | | |
| `updatedAt` | `DateTime` | No | `@updatedAt` | | |

**Relations embed/nested:**
- `bio` ↔ `Bio` (1-0..1) — khi `User.role = TALENT`
- `recruiterBio` ↔ `RecruiterBio` (1-0..1) — khi `User.role = RECRUITER`
- `producerBio` ↔ `ProducerBio` (1-0..1) — khi `User.role = PRODUCER`
- `experience: Experience[]` — embedded
- `project: Project[]` — embedded
- `demos: DemoItem[]` — 1-* collection riêng

**Ràng buộc nghiệp vụ:**
- Một `Profile` **chỉ nên có 1 loại bio** tương ứng với role của user. Không có constraint DB enforce điều này — **trách nhiệm của service layer**.

---

### 4.4. `Bio` (Talent) — `prisma/schema.prisma:131-161`

Thông tin hình thể & định danh cho Talent. Mọi field đều optional (draft profile).

| Nhóm | Field | Type | Giải nghĩa |
|---|---|---|---|
| **Định danh** | `phoneNumber`, `description`, `dob`, `gender` | String / Gender | |
| **Vai trò** | `role` | `JobPosition?` | ACTOR / DIRECTOR / … |
| **Địa chỉ** | `province`, `ward`, `detailAddress` | String | |
| **Geo-search** | `latitude`, `longitude`, `locationPrivacy` | Float / `LocationPrivacy` | Bật để tìm kiếm theo địa lý |
| **Hình thể** | `height`, `weight`, `bust`, `waist`, `hip` | Int | cm/kg |
| **Ngoại hình** | `hairColor`, `eyeColor`, `bodyType`, `mobility`, `appearanceHighlights` | Enum | |
| **Kỹ năng** | `lang: String[]` | String[] | Danh sách ngôn ngữ |
| **Tài chính** | `remuneration` | Float | Mức cát-xê mong muốn |
| Timestamps | `createdAt`, `updatedAt` | DateTime | |

**FK:** `profileId @unique` → `Profile.id`.

---

### 4.5. `RecruiterBio` — `prisma/schema.prisma:164-183`

| Field | Type | Mô tả |
|---|---|---|
| `recruitmentRole` | `RecruitmentRole[]` (default `[DIRECTOR]`) | Ví dụ: DIRECTOR, PRODUCER, CASTING |
| `recruitmentDescription` | `String?` | Mô tả tuyển dụng tiêu biểu |
| `recruitmentFreq` | `RecruitmentFreq[]` | Tần suất tuyển dụng |
| `projectTypes` | `JobType[]` | Loại dự án |
| `companyName` | `String?` | Tên công ty |
| `taxcode` | `String?` | Mã số thuế |
| `phoneNumber`, `email`, `province`, `ward`, `detailAddress` | — | Thông tin liên hệ |

---

### 4.6. `ProducerBio` — `prisma/schema.prisma:186-213`

| Field | Type | Mô tả |
|---|---|---|
| `roles` | `ProductionPosType[]` (default `[CAMERAMAN]`) | Vai trò sản xuất |
| `skill` | `ProducerSkill[]` | PREMIERE, DAVINCI, CANON, SONY_A7S |
| `projectExp` | `JobType[]` | Kinh nghiệm dự án |
| `yoe` | `Int?` | Năm kinh nghiệm |
| `portfolioLink` | `String?` | URL portfolio |
| `paymentAmount` | `Float?` | Mức giá |
| `available` | `AvailableType?` | Tình trạng sẵn sàng |
| `workingRegion` | `WorkingRegion[]` | Vùng làm việc |
| `latitude`, `longitude`, `locationPrivacy` | — | Geo-search |

---

### 4.7. `DemoItem` — `prisma/schema.prisma:303-309`

Vì Prisma (MongoDB) không hỗ trợ FK trong embedded document → tách thành collection riêng.

| Field | Type | Nullable | Mô tả |
|---|---|---|---|
| `id` | `String` | No | PK |
| `fileId` | `String?` | Yes | FK → `File.id` |
| `profileId` | `String?` | Yes | FK → `Profile.id` |

**Lưu ý:** `fileId` nullable để hỗ trợ trường hợp tạo DemoItem trước khi upload xong file (UX 2-step).

---

## 5. Enums

### 5.1. `AuthProvider`
```
EMAIL | GOOGLE | FACEBOOK
```

### 5.2. `Role`
```
TALENT | RECRUITER | PRODUCER | ADMIN | SUPER_ADMIN | USER
```
- `USER`: mặc định cho account chưa chọn role (vd sau SSO signup).

### 5.3. `AccountStatus`
```
ACTIVE | INACTIVE
```

### 5.4. `ProfileStatus`
```
DRAFT | APPROVED
```

### 5.5. `Gender`
```
MALE | FEMALE | OTHER
```

### 5.6. `JobPosition`
```
ACTOR | PRODUCER | PRODUCTION | DIRECTOR | PHOTOGRAPHY | CAMERAMAN | RECRUITER
```

### 5.7. `HairColor`
```
BLACK | BROWN | BLONDE | RED | GRAY | WHITE
```

### 5.8. `EyeColor`
```
BROWN | BLUE | GREEN | HAZEL | GRAY | BLACK
```

### 5.9. `ProducerSkill`
```
PREMIERE | DAVINCI | CANON | SONY_A7S
```

### 5.10. Enums khác liên quan (reference trong schema)
- `BodyType`, `Mobility`, `AppearanceHighlights`, `LocationPrivacy`
- `RecruitmentRole`, `RecruitmentFreq`, `JobType`
- `ProductionPosType`, `AvailableType`, `WorkingRegion`

Chi tiết giá trị cụ thể → xem `schema.prisma`.

---

## 6. Embedded Types

### 6.1. `Experience` — `prisma/schema.prisma:286-292`
```prisma
type Experience {
  position    String?
  projectName String?
  startYear   String?   // Lưu dạng chuỗi "2024" thay vì Int
  endYear     String?
  description String?
}
```

### 6.2. `Project` — `prisma/schema.prisma:294-300`
```prisma
type Project {
  projectName String?
  year        String?
  position    String?
  production  String?
  description String?
}
```

> **Note:** Dùng `String` cho năm vì yêu cầu UX cho phép `"Hiện tại"` / `"Present"`.

---

## 7. Indexes khuyến nghị

MongoDB + Prisma hiện chưa khai báo index tường minh trong schema module này. Dưới đây là tập index production cần **bổ sung**:

| Collection | Index | Type | Lý do |
|---|---|---|---|
| `User` | `{ email: 1 }` | Unique partial (`deleted=false`) | Login + register lookup; unique khi account active |
| `User` | `{ username: 1 }` | Unique partial | Check unique realtime |
| `User` | `{ ssoId: 1, authProvider: 1 }` | Compound | Social login lookup |
| `User` | `{ deleted: 1, role: 1 }` | Compound | Admin list filter |
| `User` | `{ accountStatus: 1 }` | Single | Admin dashboard metric |
| `Session` | `{ userId: 1 }` | Single | Logout all / list sessions |
| `Session` | `{ hash: 1 }` | Single | Refresh token validate |
| `Session` | `{ updatedAt: 1 }` | TTL-like (cron) | Dọn session hết hạn |
| `Profile` | `{ userId: 1 }` | Already unique | — |
| `Profile` | `{ status: 1, updatedAt: -1 }` | Compound | Admin moderation queue |
| `Bio` | `{ province: 1, role: 1 }` | Compound | Search talent theo địa điểm |
| `Bio` | `{ latitude: 1, longitude: 1 }` | 2dsphere (geo) | Geo-search (cần chuyển sang `GeoJSON` point) |
| `DemoItem` | `{ profileId: 1 }` | Single | Fetch demos của 1 profile |

**Cách thêm:** Trong Prisma MongoDB, dùng block `@@index([...])` trong model hoặc tạo qua migration script bằng `mongosh`.

---

## 8. Chiến lược dữ liệu

### 8.1. Soft delete
- Chỉ `User` có field `deleted`. Khi `DELETE /auth` (self-delete) → set `deleted=true`.
- Extension `prisma-extension-soft-delete` tự chèn `where: { deleted: false }` vào mọi `findMany`, `findUnique`.
- **Hard delete** chỉ dành cho ADMIN (`DELETE /users/:id`).

### 8.2. Xử lý orphan khi user soft-deleted
- `Session` không được xoá tự động → **khuyến nghị** hook: khi `User.deleted=true` → xoá toàn bộ Session.
- `Profile`, `Bio`, `DemoItem` giữ nguyên (audit & recovery).

### 8.3. PII protection
| Field | Level | Biện pháp |
|---|---|---|
| `password` | 🔴 Critical | bcrypt hash, không log |
| `otp` | 🔴 Critical | Không log, cần TTL |
| `email`, `phoneNumber` | 🟡 Sensitive | Access audit cho ADMIN queries |
| `latitude`, `longitude` | 🟡 Sensitive | Tôn trọng `locationPrivacy` (EXACT/APPROX/HIDDEN) |
| `taxcode` | 🟡 Sensitive | Chỉ RECRUITER/ADMIN view được |

### 8.4. Backup & retention
- MongoDB replica set snapshot hàng ngày (retention 30 ngày).
- User soft-deleted giữ tối đa 90 ngày → job purge.

---

## 9. Migration & Seeding

### 9.1. Lệnh cơ bản
```bash
# Áp dụng schema
pnpm prisma db push

# Generate Prisma Client
pnpm prisma generate

# Seed dữ liệu mẫu
pnpm prisma db seed
# hoặc
bash seed.sh
```

### 9.2. Seed script
- Thư mục `prisma/seed/` chứa script seed.
- Seed tối thiểu: 1 SUPER_ADMIN, vài TALENT/RECRUITER/PRODUCER sample, category.

### 9.3. Data migration
- Thay đổi enum (thêm role mới) → cần **migration script riêng** vì MongoDB không có `ALTER TYPE`.
- Đổi field name → dùng `mongosh` hoặc script Node.js + Prisma.

---

## 10. Data Dictionary

Bảng tra cứu nhanh các field quan trọng nhất toàn module:

| Collection.Field | Type | Nullable | Index | Nhạy cảm | Ghi chú |
|---|---|---|---|---|---|
| `User.id` | String(UUID) | ❌ | PK | — | |
| `User.email` | String | ✅ | Unique partial (khuyến nghị) | 🟡 | lowercase |
| `User.username` | String | ✅ | Unique (khuyến nghị) | ⚪ | |
| `User.password` | String | ✅ | — | 🔴 | bcrypt hash, null nếu SSO |
| `User.otp` | String | ✅ | — | 🔴 | 6 chữ số, cần TTL |
| `User.accountStatus` | Enum | ❌ | ✅ | ⚪ | |
| `User.authProvider` | Enum | ✅ | Compound với `ssoId` | ⚪ | |
| `User.ssoId` | String | ✅ | Compound | ⚪ | |
| `User.role` | Enum | ❌ | ✅ | ⚪ | |
| `User.deleted` | Boolean | ❌ | ✅ | ⚪ | soft delete |
| `Session.id` | String | ❌ | PK | — | `sessionId` trong JWT |
| `Session.hash` | String | ❌ | ✅ | 🔴 | SHA256 |
| `Session.userId` | String | ❌ | FK + index | ⚪ | |
| `Profile.userId` | String | ❌ | Unique (1-1) | ⚪ | |
| `Profile.status` | Enum | ❌ | ✅ | ⚪ | Moderation |
| `Bio.latitude` | Float | ✅ | 2dsphere (khuyến nghị) | 🟡 | Geo |
| `Bio.longitude` | Float | ✅ | 2dsphere (khuyến nghị) | 🟡 | Geo |
| `DemoItem.fileId` | String | ✅ | FK | ⚪ | |

**Chú thích nhạy cảm:** 🔴 Critical (không log, không response) • 🟡 Sensitive (kiểm soát truy cập) • ⚪ Public/normal.

---

## Lịch sử thay đổi

| Version | Ngày | Thay đổi |
|---|---|---|
| 1.0.0 | 2026-04-14 | Baseline từ schema `895` dòng hiện tại |
