# Architecture - معمارية النظام

## نظرة عامة على المعمارية

النظام مبني على معمارية **Full-Stack TypeScript** أحادية المستودع (monorepo) مع طبقات واضحة الفصل:

```
┌────────────────────────────────────────────────────────────────┐
│                         المتصفح (Browser)                       │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  React 19 SPA (Vite Dev Server / Static Build)           │  │
│  │  ├─ Wouter Router                                         │  │
│  │  ├─ TanStack Query + tRPC Client                          │  │
│  │  ├─ shadcn/ui + Tailwind 4                                │  │
│  │  └─ React Hook Form + Zod                                 │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
                      │ HTTPS / Cookies (JWT)
                      ▼
┌────────────────────────────────────────────────────────────────┐
│                Express Server (Node.js + tsx)                   │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  /api/trpc/*  → tRPC Express Adapter                     │  │
│  │  /api/oauth/* → OAuth Routes (Manus SSO)                 │  │
│  │  /storage/*   → Storage Proxy (S3)                       │  │
│  │  /*           → Vite Dev Middleware / Static Files       │  │
│  └──────────────────────────────────────────────────────────┘  │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │  Middleware:                                              │  │
│  │  ├─ JSON Body Parser (50mb limit)                         │  │
│  │  ├─ Cookie Parser                                         │  │
│  │  ├─ tRPC Context (user from JWT cookie)                   │  │
│  │  └─ Procedure Guards (public/protected/admin/reviewer)    │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────────────────┘
                      │
                      ▼
┌────────────────────────────────────────────────────────────────┐
│              Drizzle ORM (MySQL Driver: mysql2)                 │
│              ──────────────────────────────────                 │
│  Schema + Typed Queries + Migrations                            │
└────────────────────────────────────────────────────────────────┘
                      │
                      ▼
┌────────────────────────────────────────────────────────────────┐
│                       MySQL 8 Database                          │
│  Tables: users, responsibilities, responsibility_steps,         │
│          reviewers, approvers, follow_up_methods, audit_logs    │
└────────────────────────────────────────────────────────────────┘
```

---

## المبادئ المعمارية

### 1. **Type Safety End-to-End**
- TypeScript صارم (`strict: true`) في كل من العميل والخادم.
- **tRPC** يضمن نوعية موحّدة بين العميل والخادم بدون كتابة OpenAPI أو DTOs.
- **Drizzle ORM** يولّد أنواع من schema تلقائياً (`$inferSelect` / `$inferInsert`).
- **Zod** للتحقق من المدخلات على مستوى الـAPI.

### 2. **Monorepo with Path Aliases**
الملف `vite.config.ts` و `tsconfig.json` يعرّفان:
- `@/*` → `client/src/*`
- `@shared/*` → `shared/*`
- `@assets/*` → `attached_assets/*`

هذا يسمح بمشاركة الكود بين العميل والخادم (`shared/hr-constants.ts` تُستخدم في الـschema والـuI معاً).

### 3. **Authentication: Session Cookie + JWT**
- عند تسجيل الدخول: السيرفر يولّد JWT بـ `JOSE` ويضعه في كوكي HTTP-only.
- كل طلب tRPC: `createContext()` يقرأ الكوكي، يفك التشفير، ويجلب المستخدم من DB.
- يدعم **مسارين**: تسجيل دخول محلي (username/password + bcrypt) و OAuth Manus.

### 4. **Authorization: Procedure-based Guards**
في `server/_core/trpc.ts`:
- `publicProcedure` — متاح للجميع.
- `protectedProcedure` — يتطلب `ctx.user` (مسجّل دخول).
- `adminProcedure` — يتطلب `role === "admin"`.
- داخل `routers.ts`: `reviewerProcedure` و `adminOrReviewerProcedure`.

### 5. **Data Access Layer**
- `server/db.ts` يحتوي على جميع دوال الوصول للقاعدة.
- استدعاءات Drizzle مغلّفة بدوال عالية المستوى مثل `getResponsibilities()` / `createResponsibility()` / `getDashboardStats()`.
- هذا يفصل منطق الـAPI عن تفاصيل الـSQL.

### 6. **Audit Logging**
- كل عملية CRUD على المسؤوليات تنشئ سجل في `audit_logs`.
- يحفظ: المستخدم، الإجراء، الحقول المتغيّرة، القيم السابقة والجديدة.
- صفحة `/audit-log` تعرض السجل مع الفلترة.

### 7. **Auto-Calculated Fields**
- `weight`, `burden`, `finalScore`, `completionPercentage` تُحسب تلقائياً.
- المعادلات موجودة في `shared/hr-constants.ts` ومتاحة للعميل والخادم.
- عند كل تحديث: السيرفر يعيد الحساب ويحدّث القيم.
- `server/backfill-scores.mjs` يعيد حساب الدرجات للسجلات القديمة.

---

## دورة حياة الطلب (Request Lifecycle)

### مثال: المستخدم ينشئ مسؤولية جديدة

```
1. المستخدم يملأ ResponsibilityForm ويضغط "حفظ"
       │
       ▼
2. React Hook Form يفحص (Zod schema) → Submit
       │
       ▼
3. trpc.responsibilities.create.useMutation() → POST /api/trpc/responsibilities.create
       │  (Cookie: session JWT)
       ▼
4. Express → tRPC Express Middleware
       │
       ▼
5. createContext() يقرأ JWT من الكوكي ويجلب User من DB
       │
       ▼
6. reviewerProcedure middleware: يتحقق أن role ∈ {admin, reviewer}
       │
       ▼
7. Zod input validation
       │
       ▼
8. createResponsibility() في db.ts:
       │  - إدراج في جدول responsibilities
       │  - حساب weight/burden/finalScore/completionPercentage
       │  - إنشاء سجل audit_log
       ▼
9. الاستجابة { id: newId } تعود إلى العميل
       │
       ▼
10. TanStack Query يحدّث الـcache → الـUI يُحدّث تلقائياً
        - Toast نجاح
        - تحويل إلى /responsibilities
```

---

## الإطار العام للملفات

### `server/_core/` - النواة (Generic)
ملفات عامة تخدم البنية الأساسية وغير مرتبطة بمنطق العمل تحديداً:
- `index.ts` — تشغيل Express.
- `trpc.ts` — تكوين tRPC والـmiddleware العامة.
- `context.ts` — بناء سياق الطلب (مع المستخدم).
- `cookies.ts` — إعدادات الكوكيز (secure, httpOnly, sameSite).
- `oauth.ts` — تنفيذ تدفق OAuth Manus.
- `sdk.ts` — توقيع/تحقق JWT.
- `vite.ts` — دمج Vite في Express في وضع التطوير + serveStatic في الإنتاج.
- `storageProxy.ts` — proxy إلى S3 للملفات.

### `server/` - منطق العمل (Domain)
- `db.ts` — جميع استعلامات Drizzle.
- `routers.ts` — جميع نقاط tRPC للنطاق (المسؤوليات، المستخدمون، المصادقة).
- `seed.mjs` — بذر بيانات للتطوير.
- `backfill-scores.mjs` — أداة تشغيلية لإصلاح البيانات.

### `client/src/_core/` - نواة العميل
- `hooks/useAuth.ts` — هوك للوصول للمستخدم الحالي.

### `shared/` - كود مشترك
- `const.ts` — `COOKIE_NAME`, `ONE_YEAR_MS`.
- `types.ts` — أنواع مشتركة.
- `hr-constants.ts` — ثوابت ودوال حساب (مهم جداً: تعمل على العميل والخادم).
- `_core/errors.ts` — أنواع أخطاء مشتركة.

---

## معالجة الأخطاء

- **العميل:** `ErrorBoundary.tsx` يلتقط أخطاء React + Toaster لعرض رسائل المستخدم.
- **الخادم:** `TRPCError` يحمل code + message عربية واضحة:
  - `UNAUTHORIZED` — بيانات اعتماد غير صحيحة.
  - `FORBIDDEN` — لا توجد صلاحية.
  - `NOT_FOUND` — السجل غير موجود.
  - `BAD_REQUEST` — مدخلات غير صالحة.
  - `CONFLICT` — تعارض (مثلاً اسم مستخدم مكرر).

---

## تكامل Vite في الخادم (Dev Mode)

في وضع التطوير، Express يستخدم Vite كـ middleware:
1. الـAPI على `/api/*` يتعامل معها Express مباشرة.
2. باقي المسارات يخدّمها Vite (مع HMR للعميل).

في الإنتاج: `pnpm build` يبني العميل إلى `dist/public/` ثم `serveStatic()` يخدّمها.
