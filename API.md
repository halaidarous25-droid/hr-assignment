# API Reference - مرجع الـAPIs

النظام يستخدم **tRPC v11** على المسار `/api/trpc/*`. كل النقاط type-safe بالكامل ومُعرّفة في `server/routers.ts`.

---

## الراوتر الرئيسي

```ts
appRouter = router({
  system: systemRouter,
  auth:   { me, login, logout, changePassword, resetPassword },
  users:  { list, create, update, updateRole, toggleActive, delete, resetPassword, bulkImport },
  responsibilities: {
    list, getById, create, update, delete,
    setSteps, setReviewers, setApprovers, setFollowUpMethods,
    bulkImport,
  },
  dashboard: { stats },
  audit:     { list },
});
```

---

## `auth.*` - المصادقة

### `auth.me` — query
- **Auth:** عام
- **Output:** `User | null`
- **الوصف:** يرجع المستخدم الحالي (أو null إذا لم يسجّل دخول).

### `auth.login` — mutation
- **Input:** `{ username: string, password: string }`
- **Output:** `{ success: true, user: { id, name, role } }`
- **الأخطاء:**
  - `UNAUTHORIZED` — اسم المستخدم أو كلمة المرور غير صحيحة.
  - `FORBIDDEN` — الحساب غير مفعّل.
- **يحدث:** يولّد JWT ويضعه في كوكي بمدة سنة.

### `auth.logout` — mutation
- **Input:** لا يوجد
- **Output:** `{ success: true }`
- **يحدث:** يمسح كوكي الجلسة.

### `auth.changePassword` — mutation (Protected)
- **Input:** `{ currentPassword: string, newPassword: string(min 6) }`
- **Output:** `{ success: true }`
- **أخطاء:** `UNAUTHORIZED` لو كلمة المرور الحالية خاطئة.

### `auth.resetPassword` — mutation (Public)
- **Input:** `{ username: string, email: string }`
- **Output:** رسالة عامة (لا تكشف وجود الحساب).
- **يحدث:** إذا تطابقت البيانات، يعيد كلمة المرور إلى `123456`.

---

## `users.*` - إدارة المستخدمين
> جميع النقاط تتطلب `admin` أو `reviewer`.

### `users.list` — query
- **Output:** `User[]`

### `users.create` — mutation
- **Input:** `{ username, name, email?, role: "user"|"reviewer"|"admin" }`
- **Output:** `{ id: number }`
- **يحدث:** ينشئ مستخدم بكلمة مرور افتراضية `123456` (مشفّرة).

### `users.update` — mutation
- **Input:** `{ userId, name?, email?, role? }`
- **Output:** `{ success: true }`

### `users.updateRole` — mutation
- **Input:** `{ userId, role }`

### `users.toggleActive` — mutation
- **Input:** `{ userId, isActive: boolean }`
- **حماية:** لا يمكنك تعطيل حسابك الخاص.

### `users.delete` — mutation
- **Input:** `{ userId }`
- **حماية:** لا يمكنك حذف حسابك الخاص.

### `users.resetPassword` — mutation
- **Input:** `{ userId }`
- **يحدث:** يعيد كلمة المرور إلى `123456`.

### `users.bulkImport` — mutation (admin فقط)
- **Input:** `{ items: Array<{ username, name, email?, role? }> }`
- **Output:** `{ count, total }`

---

## `responsibilities.*` - المسؤوليات

### `responsibilities.list` — query (Protected)
- **Input (optional):**
  ```ts
  {
    ownerName?: string,
    classification?: string,
    requestChannel?: string,
    impact?: string,
    documentationStatus?: string,
    search?: string,
  }
  ```
- **Output:** `Responsibility[]`
- **سلوك حسب الدور:**
  - `user` يرى فقط مسؤولياته (`ownerUserId = ctx.user.id`).
  - `reviewer`/`admin` يرى كل المسؤوليات.

### `responsibilities.getById` — query (Protected)
- **Input:** `{ id: number }`
- **Output:** `Responsibility & { steps, reviewers, approvers, followUpMethods } | null`
- **حماية:** `user` يستطيع رؤية مسؤولياته فقط.

### `responsibilities.create` — mutation (Reviewer+)
- **Input:** نموذج المسؤولية الكامل (انظر `routers.ts:249-271`).
- **Output:** `{ id: number }`
- **يحدث:**
  1. إدراج في `responsibilities` مع `createdBy`, `updatedBy`.
  2. إنشاء سجل audit بإجراء "إنشاء".
  3. حساب `weight`, `burden`, `finalScore`, `completionPercentage`.

### `responsibilities.update` — mutation (Protected)
- **Input:** `{ id, ...partial }`
- **حماية متعددة الطبقات:**
  - `user` يعدّل مسؤولياته فقط.
  - `user` لا يستطيع تغيير: `ownerName`, `title`, `classification`, `impact`, `documentationStatus`.
- **يحدث:** يحفظ `changedFields` في الـaudit log.

### `responsibilities.delete` — mutation (admin فقط)
- **Input:** `{ id }`

### `responsibilities.setSteps` — mutation (Protected)
- **Input:**
  ```ts
  {
    responsibilityId,
    steps: Array<{
      name: string,
      description?: string,
      channel?: string,
      actionType?: string,
      notes?: string,
      stepOrder: number,
    }>
  }
  ```
- **يحدث:** يحذف الخطوات القديمة ويستبدلها بالجديدة.

### `responsibilities.setReviewers` — mutation (Protected)
- **Input:** `{ responsibilityId, reviewers: Array<{ name, jobTitle? }> }`

### `responsibilities.setApprovers` — mutation (Protected)
- **Input:** `{ responsibilityId, approvers: Array<{ name, jobTitle? }> }`

### `responsibilities.setFollowUpMethods` — mutation (Protected)
- **Input:** `{ responsibilityId, methods: string[] }`

### `responsibilities.bulkImport` — mutation (admin فقط)
- **Input:** `{ items: Array<{ ownerName, title, classification?, impact? }> }`
- **Output:** `{ count }`
- **استخدام:** استيراد جماعي من Excel (4 حقول فقط).

---

## `dashboard.*` - الإحصائيات

### `dashboard.stats` — query (Protected)
- **Output:**
  ```ts
  {
    total: number,
    byClassification: Array<{ name, count }>,
    byImpact: Array<{ name, count }>,
    byStatus: Array<{ name, count }>,
    avgCompletion: number,
    topResponsibilities: Responsibility[],
    recentActivity: AuditLog[],
    // ... إلخ
  }
  ```
- **سلوك:** `user` يحصل على إحصائيات مسؤولياته فقط.

---

## `audit.*` - سجل التدقيق

### `audit.list` — query (Reviewer+)
- **Input (optional):** `{ responsibilityId?: number }`
- **Output:** `AuditLog[]`

---

## استخدام العميل (Client Usage)

في `client/src/lib/trpc.ts`:
```ts
import { trpc } from "@/lib/trpc";

// Query
const { data, isLoading } = trpc.responsibilities.list.useQuery({ search: "..." });

// Mutation
const mutation = trpc.responsibilities.create.useMutation({
  onSuccess: () => toast.success("تم"),
  onError: (err) => toast.error(err.message),
});
mutation.mutate({ ownerName, title, ... });
```

---

## الأنواع المُولّدة

النوع `AppRouter` يُصدَّر من `server/routers.ts` ويُستخدم في العميل:
```ts
export type AppRouter = typeof appRouter;
```

في العميل:
```ts
import type { AppRouter } from "../../server/routers";
import { createTRPCReact } from "@trpc/react-query";

export const trpc = createTRPCReact<AppRouter>();
```

كل النقاط، المدخلات، المخرجات تأتي مع التحقق الكامل عبر TypeScript.
