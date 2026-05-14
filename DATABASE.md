# Database Schema - مخطط قاعدة البيانات

النظام يستخدم **MySQL 8** عبر **Drizzle ORM**. الـschema معرّف في `drizzle/schema.ts` والترحيلات تلقائية عبر `drizzle-kit`.

---

## مخطط العلاقات (ERD)

```
┌────────────────────────┐
│        users           │
│────────────────────────│
│ id (PK)                │
│ openId (UNIQUE)        │
│ username               │◄────────────┐
│ passwordHash           │             │
│ role (user/reviewer/   │             │ createdBy
│       admin)           │             │ updatedBy
│ isActive               │             │
└────────────────────────┘             │
                                       │
                                       │ 1
                                       │
                                       │ *
┌────────────────────────┐             │
│   responsibilities     │─────────────┘
│────────────────────────│
│ id (PK)                │
│ ownerName              │
│ ownerUserId  ──────────┼──────► users.id
│ title                  │
│ classification         │
│ description            │
│ requestChannel         │
│ actionType             │
│ usedChannels (JSON)    │
│ avgMonthlyRequests     │
│ durationUnit           │
│ durationValue          │
│ impact                 │
│ kpi                    │
│ weight  (1-5)          │ ◄── auto
│ burden  (1-5)          │ ◄── auto
│ finalScore (1-5)       │ ◄── auto
│ completionPercentage   │ ◄── auto
│ documentationStatus    │
│ needsReview            │
│ needsApproval          │
│ needsFollowUp          │
└────────────────────────┘
        │      │      │      │
        │      │      │      │ 1
        │      │      │      │
        │      │      │      │ *
        │      │      │      ▼
        │      │      │   ┌──────────────────────┐
        │      │      │   │ responsibility_steps │
        │      │      │   │──────────────────────│
        │      │      │   │ id, responsibilityId │
        │      │      │   │ stepOrder, name      │
        │      │      │   │ description, channel │
        │      │      │   │ actionType, notes    │
        │      │      │   └──────────────────────┘
        │      │      │
        │      │      ▼
        │      │   ┌──────────────────────┐
        │      │   │      reviewers       │
        │      │   │──────────────────────│
        │      │   │ id, responsibilityId │
        │      │   │ name, jobTitle       │
        │      │   └──────────────────────┘
        │      │
        │      ▼
        │   ┌──────────────────────┐
        │   │      approvers       │
        │   │──────────────────────│
        │   │ id, responsibilityId │
        │   │ name, jobTitle       │
        │   └──────────────────────┘
        │
        ▼
┌──────────────────────┐
│  follow_up_methods   │
│──────────────────────│
│ id, responsibilityId │
│ method               │
└──────────────────────┘

┌──────────────────────────┐
│       audit_logs         │
│──────────────────────────│
│ id (PK)                  │
│ responsibilityId  ───────┼──► responsibilities.id (nullable)
│ userId            ───────┼──► users.id
│ userName                 │
│ action                   │
│ details                  │
│ changedFields (JSON)     │
│ previousValues (JSON)    │
│ newValues (JSON)         │
│ createdAt                │
└──────────────────────────┘
```

---

## الجداول بالتفصيل

### `users`

| Column | Type | Constraints | Description |
|---|---|---|---|
| `id` | INT | PK, AUTO_INCREMENT | المعرّف |
| `openId` | VARCHAR(64) | UNIQUE, NOT NULL | معرّف OAuth |
| `name` | TEXT | nullable | الاسم الكامل |
| `email` | VARCHAR(320) | nullable | البريد |
| `username` | VARCHAR(100) | nullable | اسم المستخدم |
| `passwordHash` | VARCHAR(255) | nullable | bcrypt hash |
| `loginMethod` | VARCHAR(64) | nullable | "local" / "manus" |
| `role` | ENUM | DEFAULT "user", NOT NULL | user/reviewer/admin |
| `isActive` | BOOLEAN | DEFAULT TRUE, NOT NULL | حالة الحساب |
| `createdAt` | TIMESTAMP | DEFAULT NOW(), NOT NULL | |
| `updatedAt` | TIMESTAMP | DEFAULT NOW(), ON UPDATE NOW() | |
| `lastSignedIn` | TIMESTAMP | DEFAULT NOW(), NOT NULL | آخر دخول |

---

### `responsibilities` (الكيان الرئيسي)

| Column | Type | Description |
|---|---|---|
| `id` | INT PK AUTO_INC | |
| `ownerName` | VARCHAR(255) NOT NULL | اسم المسؤول |
| `ownerUserId` | INT nullable | ربط بـ users.id |
| `title` | VARCHAR(500) NOT NULL | عنوان المسؤولية |
| `classification` | VARCHAR(255) | التصنيف الرئيسي |
| `classificationOther` | VARCHAR(500) | تصنيف "أخرى" |
| `description` | TEXT | الوصف |
| `requestChannel` | VARCHAR(255) | قناة الطلب الرئيسية |
| `actionType` | VARCHAR(100) | نوع الإجراء |
| `usedChannels` | JSON `string[]` | القنوات المستخدمة |
| `completionCriteria` | VARCHAR(255) | معيار اعتبار الطلب منجزاً |
| `avgMonthlyRequests` | INT | متوسط الطلبات الشهرية |
| `durationUnit` | VARCHAR(50) | دقيقة/ساعة/يوم |
| `durationValue` | INT | القيمة العددية للمدة |
| `impact` | VARCHAR(50) | منخفض/متوسط/عالي/حرج |
| `kpi` | TEXT | مؤشر الأداء |
| `notes` | TEXT | ملاحظات |
| `needsReview` | BOOLEAN | هل تحتاج مراجعة |
| `needsApproval` | BOOLEAN | هل تحتاج اعتماد |
| `needsFollowUp` | BOOLEAN | هل تحتاج متابعة |
| `weight` | INT | الوزن المحسوب (1-5) |
| `burden` | INT | العبء المحسوب (1-5) |
| `finalScore` | INT | الدرجة النهائية (1-5) |
| `scoreSummary` | TEXT | ملخص نصي للدرجة |
| `completionPercentage` | INT DEFAULT 0 | نسبة الاكتمال (0-100) |
| `documentationStatus` | VARCHAR(50) DEFAULT "draft" | draft/in_progress/completed/approved |
| `createdBy` | INT | userId |
| `updatedBy` | INT | userId |
| `createdAt` / `updatedAt` | TIMESTAMP | |

---

### `responsibility_steps` (خطوات العمل)

| Column | Type |
|---|---|
| `id` | INT PK |
| `responsibilityId` | INT NOT NULL (FK) |
| `stepOrder` | INT NOT NULL |
| `name` | VARCHAR(500) NOT NULL |
| `description` | TEXT |
| `channel` | VARCHAR(255) |
| `actionType` | VARCHAR(100) |
| `notes` | TEXT |
| `createdAt` | TIMESTAMP |

> **ملاحظة:** عند تعديل الخطوات، يتم حذف الكل وإعادة الإدراج (replace strategy).

---

### `reviewers` (المراجعون)

| Column | Type |
|---|---|
| `id` | INT PK |
| `responsibilityId` | INT NOT NULL (FK) |
| `name` | VARCHAR(255) NOT NULL |
| `jobTitle` | VARCHAR(255) |
| `createdAt` | TIMESTAMP |

### `approvers` (المعتمدون)
نفس بنية `reviewers`.

### `follow_up_methods` (طرق المتابعة)

| Column | Type |
|---|---|
| `id` | INT PK |
| `responsibilityId` | INT NOT NULL (FK) |
| `method` | VARCHAR(500) NOT NULL |
| `createdAt` | TIMESTAMP |

---

### `audit_logs` (سجل التدقيق)

| Column | Type | Description |
|---|---|---|
| `id` | INT PK | |
| `responsibilityId` | INT nullable | المسؤولية المتعلقة (nullable للعمليات العامة) |
| `userId` | INT nullable | فاعل العملية |
| `userName` | VARCHAR(255) | للحفظ إذا حُذف المستخدم |
| `action` | VARCHAR(100) NOT NULL | إنشاء/تعديل/حذف/إلخ |
| `details` | TEXT | وصف نصي |
| `changedFields` | JSON `string[]` | الحقول التي تغيّرت |
| `previousValues` | JSON | القيم السابقة |
| `newValues` | JSON | القيم الجديدة |
| `createdAt` | TIMESTAMP | |

---

## الترحيلات (Migrations)

| الملف | الوصف (تقريبي) |
|---|---|
| `0000_whole_ghost_rider.sql` | الإنشاء الأولي للجداول |
| `0001_majestic_lorna_dane.sql` | إضافات وتعديلات |
| `0002_bent_betty_brant.sql` | إضافات وتعديلات |
| `0003_spicy_king_cobra.sql` | إضافات حقول التقييم |

### تطبيق الترحيلات
```bash
pnpm db:push       # توليد + تطبيق
# أو يدوياً:
drizzle-kit generate
drizzle-kit migrate
```

### إنشاء ترحيل جديد
```bash
# 1. عدّل drizzle/schema.ts
# 2. ثم:
drizzle-kit generate
# 3. راجع الـSQL في drizzle/ ثم:
drizzle-kit migrate
```

---

## بذر البيانات (Seeding)

في `server/seed.mjs`:
- ينشئ مستخدم admin افتراضي.
- ينشئ مسؤوليات تجريبية.
- يُشغّل بـ `node server/seed.mjs`.

## إصلاح البيانات (Backfill)

في `server/backfill-scores.mjs`:
- يعيد حساب `weight`, `burden`, `finalScore`, `completionPercentage` لكل السجلات.
- مفيد بعد تغيير المعادلات في `shared/hr-constants.ts`.
