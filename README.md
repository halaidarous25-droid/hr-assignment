# نظام إدارة المسؤوليات - HR Responsibilities System

نظام متكامل لإدارة وتوثيق مسؤوليات إدارة الموارد البشرية، مع نظام تقييم آلي للوزن والعبء التشغيلي والدرجة النهائية لكل مسؤولية.

> **اللغة:** عربي (RTL) | **النوع:** Web Application | **الإصدار:** 1.0.0

---

## نظرة عامة

يهدف النظام إلى:
- توثيق جميع مسؤوليات إدارة الموارد البشرية بشكل منظم.
- حساب درجة كل مسؤولية تلقائياً (وزن + عبء = درجة نهائية).
- متابعة نسبة اكتمال التوثيق لكل مسؤولية.
- إدارة المستخدمين بصلاحيات متعددة (Admin / Reviewer / User).
- توفير تقارير ولوحات معلومات (Dashboards) وتسجيل تدقيق (Audit Log).

---

## التقنيات المستخدمة (Tech Stack)

| الطبقة | التقنية |
|---|---|
| **Frontend** | React 19 + TypeScript + Vite 7 |
| **UI Library** | shadcn/ui + Radix UI + Tailwind CSS 4 |
| **Routing** | Wouter |
| **State / Data** | TanStack Query + tRPC v11 |
| **Forms** | React Hook Form + Zod |
| **Charts** | Recharts |
| **Backend** | Node.js + Express + tRPC |
| **Database** | MySQL + Drizzle ORM |
| **Auth** | bcryptjs + JOSE (JWT) + OAuth (Manus) |
| **Testing** | Vitest |
| **Build** | esbuild + Vite |

---

## بنية المشروع

```
hr-responsibilities-system/
├── client/                         # تطبيق الواجهة (React)
│   ├── index.html
│   ├── public/
│   └── src/
│       ├── _core/hooks/useAuth.ts  # هوك المصادقة
│       ├── components/             # المكونات
│       │   ├── ui/                 # shadcn/ui components
│       │   ├── AIChatBox.tsx
│       │   ├── DashboardLayout.tsx
│       │   ├── ErrorBoundary.tsx
│       │   ├── ManusDialog.tsx
│       │   └── Map.tsx
│       ├── contexts/ThemeContext.tsx
│       ├── hooks/                  # هوكات مساعدة
│       ├── lib/
│       │   ├── trpc.ts             # عميل tRPC
│       │   └── utils.ts
│       ├── pages/                  # صفحات التطبيق
│       │   ├── Home.tsx            # لوحة المعلومات
│       │   ├── Login.tsx           # تسجيل الدخول
│       │   ├── Responsibilities.tsx
│       │   ├── ResponsibilityForm.tsx
│       │   ├── Users.tsx
│       │   ├── AuditLog.tsx
│       │   ├── AdminReport.tsx
│       │   ├── ChangePassword.tsx
│       │   ├── ComponentShowcase.tsx
│       │   └── NotFound.tsx
│       ├── App.tsx                 # نقطة الدخول للراوتر
│       ├── main.tsx
│       ├── const.ts
│       └── index.css
├── server/                         # الخادم (Node.js + tRPC)
│   ├── _core/                      # نواة الخادم
│   │   ├── index.ts                # نقطة تشغيل Express
│   │   ├── trpc.ts                 # تكوين tRPC
│   │   ├── context.ts              # سياق الطلبات
│   │   ├── cookies.ts              # إدارة الكوكيز
│   │   ├── oauth.ts                # OAuth Manus
│   │   ├── sdk.ts                  # JWT/Session SDK
│   │   ├── env.ts                  # متغيرات البيئة
│   │   ├── llm.ts                  # تكامل LLM
│   │   ├── imageGeneration.ts
│   │   ├── voiceTranscription.ts
│   │   ├── notification.ts
│   │   ├── dataApi.ts
│   │   ├── storageProxy.ts         # وكيل التخزين (S3)
│   │   ├── systemRouter.ts
│   │   ├── map.ts
│   │   ├── heartbeat.ts
│   │   ├── vite.ts                 # دمج Vite للتطوير
│   │   └── types/
│   ├── db.ts                       # دوال الوصول للقاعدة
│   ├── storage.ts
│   ├── routers.ts                  # جميع نقاط tRPC
│   ├── seed.mjs                    # بذر البيانات
│   ├── backfill-scores.mjs         # تعبئة الدرجات للسجلات القديمة
│   ├── auth.logout.test.ts
│   └── responsibilities.test.ts
├── shared/                         # كود مشترك بين العميل والخادم
│   ├── const.ts                    # ثوابت عامة (مثل COOKIE_NAME)
│   ├── types.ts                    # الأنواع المشتركة
│   ├── hr-constants.ts             # ثوابت الـHR + دوال الحساب
│   └── _core/errors.ts
├── drizzle/                        # طبقة قاعدة البيانات
│   ├── schema.ts                   # تعريف الجداول
│   ├── relations.ts                # العلاقات
│   ├── 0000_whole_ghost_rider.sql  # الترحيلات
│   ├── 0001_majestic_lorna_dane.sql
│   ├── 0002_bent_betty_brant.sql
│   ├── 0003_spicy_king_cobra.sql
│   └── meta/                       # ميتاداتا الترحيلات
├── docs/                           # وثائق المشروع
│   ├── ARCHITECTURE.md
│   ├── API.md
│   ├── DATABASE.md
│   ├── SCREENS.md
│   └── SETUP.md
├── patches/                        # تعديلات على المكتبات
│   └── wouter@3.7.1.patch
├── references/
│   └── periodic-updates.md
├── package.json
├── tsconfig.json
├── vite.config.ts
├── vitest.config.ts
├── drizzle.config.ts
├── components.json                 # تكوين shadcn/ui
├── .env.example
├── .gitignore
└── .prettierrc
```

---

## قاعدة البيانات (Schema)

### 1. `users` - المستخدمون
| العمود | النوع | الوصف |
|---|---|---|
| `id` | int PK | المعرّف |
| `openId` | varchar(64) UNIQUE | معرّف OAuth |
| `name` | text | الاسم |
| `email` | varchar(320) | البريد |
| `username` | varchar(100) | اسم المستخدم |
| `passwordHash` | varchar(255) | كلمة المرور (bcrypt) |
| `loginMethod` | varchar(64) | طريقة الدخول |
| `role` | enum(`user`, `reviewer`, `admin`) | الصلاحية |
| `isActive` | boolean | مفعّل/معطل |
| `createdAt`, `updatedAt`, `lastSignedIn` | timestamps | التواريخ |

### 2. `responsibilities` - المسؤوليات (الكيان الرئيسي)
يحتوي على بيانات المسؤولية الكاملة: العنوان، التصنيف، الوصف، قناة الطلب، نوع الإجراء، القنوات المستخدمة، معيار الإنجاز، متوسط الطلبات الشهرية، مدة التنفيذ، التأثير، KPI، الوزن `weight`، العبء `burden`، الدرجة النهائية `finalScore`، نسبة الاكتمال `completionPercentage`، حالة التوثيق `documentationStatus`.

### 3. `responsibility_steps` - خطوات العمل (FK ➜ responsibility)
### 4. `reviewers` - المراجعون (FK ➜ responsibility)
### 5. `approvers` - المعتمدون (FK ➜ responsibility)
### 6. `follow_up_methods` - طرق المتابعة (FK ➜ responsibility)
### 7. `audit_logs` - سجل التدقيق (action, changedFields, previousValues, newValues)

---

## معادلات التقييم الذكية

النظام يحسب 3 درجات لكل مسؤولية تلقائياً:

### الوزن (Weight) — من 1 إلى 5
```
weight = round( impactScore × 0.6 + requestScore × 0.4 )
```
- `impactScore`: منخفض=1، متوسط=2، عالي=3، حرج=4
- `requestScore`: حسب متوسط الطلبات الشهرية (≤5 ➜ 1، ≤15 ➜ 2، ≤30 ➜ 3، ≤60 ➜ 4، >60 ➜ 5)

### العبء التشغيلي (Burden) — من 1 إلى 5
```
burden = round( channelScore × 0.3 + stepsScore × 0.4 + durationScore × 0.3 )
```
- `channelScore`: عدد القنوات المستخدمة (max 5)
- `stepsScore`: حسب عدد خطوات العمل (≤2 ➜ 1، ≤4 ➜ 2، ≤6 ➜ 3، ≤9 ➜ 4، >9 ➜ 5)
- `durationScore`: حسب المدة والوحدة (دقيقة/ساعة/يوم)

### الدرجة النهائية (Final Score) — من 1 إلى 5
```
finalScore = round( weight × 0.6 + burden × 0.4 )
```

### نسبة الاكتمال (Completion %)
حساب 100% موزع على 6 خطوات:
1. **المعلومات الأساسية** (25%): ownerName + title + classification + description
2. **القنوات والإجراء** (15%): requestChannel + actionType + usedChannels
3. **خطوات العمل** (15%)
4. **مراجعة/اعتماد/متابعة** (15%)
5. **المدة والتأثير وKPI** (20%)
6. **الملاحظات** (10%)

---

## نظام الأدوار والصلاحيات

| الدور | الصلاحيات |
|---|---|
| **admin** | كل الصلاحيات + إدارة شاملة + استيراد جماعي للمستخدمين |
| **reviewer** | إنشاء/تعديل/حذف المسؤوليات + إدارة المستخدمين (عدا الـadmin) |
| **user** | عرض وتعديل مسؤولياته فقط (المرتبطة بـ `ownerUserId`) |

`reviewerProcedure` و `adminProcedure` و `adminOrReviewerProcedure` يتم فرضها على مستوى tRPC.

---

## الصفحات الخارجية (Screens)

| المسار | الصفحة | الوصف |
|---|---|---|
| `/login` | Login | تسجيل الدخول (محلي + OAuth Manus) + استعادة كلمة المرور |
| `/` | Home | لوحة المعلومات الرئيسية (مخططات، KPIs، إحصائيات) |
| `/responsibilities` | Responsibilities | قائمة المسؤوليات (فلترة، بحث، فرز، استيراد/تصدير Excel) |
| `/responsibilities/new` | ResponsibilityForm | إنشاء مسؤولية جديدة (نموذج متعدد الخطوات) |
| `/responsibilities/:id` | ResponsibilityForm | تعديل مسؤولية |
| `/users` | Users | إدارة المستخدمين (admin/reviewer فقط) |
| `/audit-log` | AuditLog | سجل التدقيق |
| `/admin-report` | AdminReport | تقرير إداري شامل |
| `/change-password` | ChangePassword | تغيير كلمة المرور |
| `/*` | NotFound | 404 |

---

## نقاط الـAPI (tRPC Routers)

تم استخدام **tRPC v11** عبر `/api/trpc/*`. الراوترات الرئيسية:

### `auth.*`
- `me` — query: المستخدم الحالي
- `login` — mutation: تسجيل دخول (username/password)
- `logout` — mutation
- `changePassword` — mutation
- `resetPassword` — mutation (Public: username + email)

### `users.*` (admin/reviewer)
- `list` / `create` / `update` / `updateRole` / `toggleActive` / `delete` / `resetPassword` / `bulkImport`

### `responsibilities.*`
- `list` (filtered by role) / `getById` / `create` (reviewer+) / `update` / `delete`
- `setSteps` / `setReviewers` / `setApprovers` / `setFollowUpMethods`
- `bulkCreate` (admin)
- `dashboardStats` / `dashboardStatsForUser`

### `auditLog.*`
- `list`

---

## بدء التشغيل

### 1. المتطلبات
- Node.js 20+
- pnpm 10+ (يأتي مدمجاً مع المشروع)
- MySQL 8.x

### 2. تثبيت الحزم
```bash
pnpm install
```

### 3. إعداد متغيرات البيئة
انسخ `.env.example` إلى `.env` واملأ القيم:
```bash
cp .env.example .env
```

### 4. تطبيق ترحيلات قاعدة البيانات
```bash
pnpm db:push
```

### 5. (اختياري) بذر بيانات تجريبية
```bash
node server/seed.mjs
```

### 6. تشغيل وضع التطوير
```bash
pnpm dev
```
الخادم سيعمل على `http://localhost:3000/`.

### 7. بناء وتشغيل وضع الإنتاج
```bash
pnpm build
pnpm start
```

---

## الاختبارات

```bash
pnpm test
```
الاختبارات الموجودة:
- `server/auth.logout.test.ts`
- `server/responsibilities.test.ts`

---

## أوامر مفيدة

| الأمر | الوصف |
|---|---|
| `pnpm dev` | تشغيل الخادم في وضع التطوير (مع HMR) |
| `pnpm build` | بناء العميل والخادم للإنتاج |
| `pnpm start` | تشغيل الخادم بعد البناء |
| `pnpm check` | فحص أنواع TypeScript |
| `pnpm format` | تنسيق الكود بـ Prettier |
| `pnpm test` | تشغيل الاختبارات |
| `pnpm db:push` | توليد وتطبيق ترحيلات قاعدة البيانات |

---

## المؤلف والترخيص

- **الترخيص:** MIT
- **الإصدار:** 1.0.0
- **اللغة:** عربي (RTL)
