# Screens - الشاشات الخارجية

دليل تفصيلي بالـ10 شاشات الرئيسية في النظام.

---

## 1. شاشة تسجيل الدخول `/login`
**الملف:** `client/src/pages/Login.tsx`

**العناصر:**
- شعار الـShield الكبير + عنوان "نظام إدارة المسؤوليات".
- وضعان (Tabs الداخلية):
  - **Login**: اسم المستخدم + كلمة المرور + زر إظهار/إخفاء + رابط "نسيت كلمة المرور" + زر OAuth Manus.
  - **Forgot Password**: اسم المستخدم + بريد إلكتروني + زر إعادة التعيين.
- خلفية متدرجة مع دوائر ضبابية مزخرفة.
- Toaster للرسائل (نجاح/فشل).

**سلوك:**
- `trpc.auth.login.useMutation()` ➜ في النجاح يُحوّل إلى `/`.
- `trpc.auth.resetPassword.useMutation()` ➜ يعرض رسالة عامة آمنة.

---

## 2. الصفحة الرئيسية / لوحة المعلومات `/`
**الملف:** `client/src/pages/Home.tsx`

**العناصر:**
- بطاقات إحصائيات (KPIs): العدد الإجمالي، نسبة الاكتمال المتوسطة، المسؤوليات الحرجة، إلخ.
- مخطط شريطي (BarChart) لتوزيع المسؤوليات حسب التصنيف.
- مخطط دائري (PieChart) للتوزيع حسب التأثير.
- قائمة "أهم المسؤوليات" مرتبة حسب `finalScore`.
- آخر النشاطات من الـaudit log.

**المصادر:**
- `trpc.dashboard.stats.useQuery()`.
- يعرض إحصائيات المستخدم فقط لو `role === "user"`.

---

## 3. قائمة المسؤوليات `/responsibilities`
**الملف:** `client/src/pages/Responsibilities.tsx`

**العناصر:**
- شريط بحث + فلاتر متعددة (التصنيف، القناة، التأثير، الحالة، اسم المسؤول).
- زر "مسؤولية جديدة" (للـreviewer/admin فقط).
- زر استيراد/تصدير Excel.
- جدول/بطاقات بالمسؤوليات يعرض:
  - العنوان، التصنيف، المسؤول، الدرجة النهائية، نسبة الاكتمال، الحالة.
  - مؤشرات لونية للدرجة (أحمر/برتقالي/أصفر/أخضر).
  - شريط Progress للاكتمال.
- إجراءات لكل صف: عرض، تعديل، حذف (admin).

**المصادر:**
- `trpc.responsibilities.list.useQuery(filters)`.

---

## 4. نموذج إنشاء/تعديل مسؤولية `/responsibilities/new` و `/responsibilities/:id`
**الملف:** `client/src/pages/ResponsibilityForm.tsx`

**العناصر — نموذج متعدد الخطوات:**

| الخطوة | الحقول |
|---|---|
| **1. المعلومات الأساسية** | اسم المسؤول، العنوان، التصنيف (Dropdown من `CLASSIFICATIONS`)، الوصف |
| **2. القنوات والإجراء** | قناة الطلب (`REQUEST_CHANNELS`)، نوع الإجراء (`ACTION_TYPES`)، القنوات المستخدمة (multiselect) |
| **3. خطوات العمل** | قائمة ديناميكية (إضافة/حذف/إعادة ترتيب): اسم، وصف، قناة، نوع، ملاحظات |
| **4. المراجعون والمعتمدون والمتابعة** | قوائم ديناميكية + checkboxes لـ needsReview/needsApproval/needsFollowUp |
| **5. المدة والتأثير وKPI** | معيار الإنجاز، متوسط الطلبات الشهرية، الوحدة + القيمة، التأثير، KPI |
| **6. الملاحظات** | ملاحظات حرة |

**عناصر إضافية:**
- شريط Progress يوضّح نسبة اكتمال التوثيق المحسوبة لحظياً.
- لوحة جانبية تعرض `weight`/`burden`/`finalScore` المحسوبة + ملخّص نصي.
- التحقق بـ React Hook Form + Zod.
- حقول مقيّدة للـuser (لا يستطيع تعديل العنوان/التصنيف/التأثير/الحالة).

---

## 5. إدارة المستخدمين `/users`
**الملف:** `client/src/pages/Users.tsx`
**الصلاحية:** admin أو reviewer فقط.

**العناصر:**
- جدول المستخدمين: اسم، اسم المستخدم، البريد، الدور، الحالة، آخر دخول.
- زر "مستخدم جديد" (Dialog).
- زر استيراد من Excel (للـadmin).
- لكل صف: تعديل، تغيير الدور، تفعيل/تعطيل، إعادة تعيين كلمة المرور، حذف.
- منع تعطيل/حذف الحساب الذاتي.

---

## 6. سجل التدقيق `/audit-log`
**الملف:** `client/src/pages/AuditLog.tsx`
**الصلاحية:** reviewer+ (admin).

**العناصر:**
- جدول/timeline بكل العمليات: التاريخ، المستخدم، الإجراء، التفاصيل، المسؤولية، الحقول المتغيّرة.
- فلترة حسب نوع الإجراء، حسب المسؤولية، حسب التاريخ.
- إمكانية فتح Dialog لمشاهدة `previousValues` و `newValues` كاملة.

---

## 7. التقرير الإداري `/admin-report`
**الملف:** `client/src/pages/AdminReport.tsx`

**العناصر:**
- تقرير تجميعي شامل بمخططات (Bar, Pie, Line).
- توزيع المسؤوليات حسب التصنيف/القناة/التأثير.
- متوسط الدرجات.
- المسؤولين الأكثر تحميلاً (top owners).
- زر تصدير إلى Excel.

---

## 8. تغيير كلمة المرور `/change-password`
**الملف:** `client/src/pages/ChangePassword.tsx`

**العناصر:**
- نموذج: كلمة المرور الحالية، الجديدة، تأكيدها.
- التحقق من تطابق التأكيد.
- استدعاء `trpc.auth.changePassword`.

---

## 9. عرض المكونات `/component-showcase`
**الملف:** `client/src/pages/ComponentShowcase.tsx`

صفحة عرض داخلية لمكونات shadcn/ui (مفيدة للمطورين).

---

## 10. صفحة 404 `/*`
**الملف:** `client/src/pages/NotFound.tsx`

شاشة الخطأ عند عدم وجود المسار.

---

## التخطيط الموحّد - `DashboardLayout`

**الملف:** `client/src/components/DashboardLayout.tsx`

يحيط جميع الصفحات (عدا `/login`):
- **Sidebar** على اليمين (RTL): قائمة التنقل، بادج بالدور، أيقونات.
- **Header**: اسم المستخدم، أيقونة الثيم، تسجيل خروج، تغيير كلمة المرور.
- **Main**: محتوى الصفحة.
- يستخدم `useAuth()` للتحقق من المستخدم - يحوّل إلى `/login` إذا غير مسجّل.

---

## الثيمات (Themes)

**الملف:** `client/src/contexts/ThemeContext.tsx`

- يدعم Light / Dark / System.
- يستخدم `next-themes`.
- محفوظ في `localStorage`.

---

## المكوّنات المشتركة

| المكوّن | الوصف |
|---|---|
| `AIChatBox` | نافذة دردشة AI (مع LLM API) |
| `Map` | عرض خريطة (Google Maps API) |
| `ManusDialog` | حوار التكامل مع Manus |
| `ErrorBoundary` | التقاط أخطاء React |
| `DashboardLayoutSkeleton` | هيكل أثناء التحميل |

---

## مكوّنات `ui/` (shadcn/ui)

`client/src/components/ui/` يحتوي على 50+ مكوّن جاهز من shadcn:
button, card, dialog, drawer, select, table, tabs, toast (sonner), form, input, textarea, calendar, popover, dropdown-menu, sidebar, breadcrumb, alert, badge, progress, checkbox, switch, slider, tooltip, hover-card, accordion, command, carousel, chart (recharts wrapper)... إلخ.

كلها تستخدم Tailwind CSS و Radix UI primitives.
