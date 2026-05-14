# دليل التشغيل والإعداد (Setup Guide)

دليل شامل لتشغيل النظام من الصفر على بيئة محلية أو خادم إنتاج.

---

## المتطلبات

| الأداة | الإصدار الأدنى | ملاحظات |
|---|---|---|
| Node.js | 20.x LTS | يُفضّل 22.x |
| pnpm | 10.x | `corepack enable && corepack prepare pnpm@10 --activate` |
| MySQL | 8.x | محلي أو خدمة سحابية |
| Git | أي | اختياري |

---

## التشغيل المحلي خطوة بخطوة

### 1) تنزيل المشروع
```bash
git clone <repo-url> hr-responsibilities-system
cd hr-responsibilities-system
```

### 2) تثبيت الحزم
```bash
pnpm install
```
> هذا سيقوم بتطبيق الـpatch على wouter@3.7.1 تلقائياً (من `patches/`).

### 3) إعداد قاعدة بيانات MySQL
أنشئ قاعدة بيانات جديدة:
```sql
CREATE DATABASE hr_responsibilities CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'hr_user'@'%' IDENTIFIED BY 'StrongPassword!';
GRANT ALL ON hr_responsibilities.* TO 'hr_user'@'%';
FLUSH PRIVILEGES;
```

### 4) إعداد متغيرات البيئة
```bash
cp .env.example .env
```
ثم افتح `.env` وحدّث على الأقل:
```dotenv
NODE_ENV=development
DATABASE_URL=mysql://hr_user:StrongPassword!@localhost:3306/hr_responsibilities
JWT_SECRET=<قم بتوليد سر قوي عشوائي 32+ بايت>
```

> لتوليد سر JWT قوي:
> ```bash
> node -e "console.log(require('crypto').randomBytes(48).toString('base64'))"
> ```

### 5) تطبيق ترحيلات قاعدة البيانات
```bash
pnpm db:push
```
الأمر يُشغّل `drizzle-kit generate && drizzle-kit migrate`.

### 6) (اختياري) بذر بيانات تجريبية
```bash
node server/seed.mjs
```
سيُنشئ:
- مستخدم admin: `admin` / `123456`
- مستخدم reviewer: `reviewer` / `123456`
- مستخدم user: `user1` / `123456`
- مجموعة مسؤوليات تجريبية.

### 7) تشغيل الخادم
```bash
pnpm dev
```
ثم افتح: **http://localhost:3000/**

ستجد:
- HMR مفعّل للعميل.
- Vite middleware يخدم العميل من الذاكرة.
- Express يتعامل مع `/api/*`.

---

## بناء وتشغيل الإنتاج

### بناء
```bash
pnpm build
```
ينتج:
- `dist/index.js` (الخادم مُجمَّع بـesbuild).
- `dist/public/` (العميل مُجمَّع بـVite).

### تشغيل
```bash
NODE_ENV=production pnpm start
```

---

## النشر باستخدام PM2 / Docker (نموذجي)

### PM2
```bash
pm2 start dist/index.js --name hr-system -i 2
pm2 save
pm2 startup
```

### Dockerfile (مقترح)
```dockerfile
FROM node:20-alpine AS build
WORKDIR /app
RUN corepack enable
COPY package.json pnpm-lock.yaml ./
COPY patches ./patches
RUN pnpm install --frozen-lockfile
COPY . .
RUN pnpm build

FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY --from=build /app/dist ./dist
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/package.json ./
COPY --from=build /app/drizzle ./drizzle
EXPOSE 3000
CMD ["node", "dist/index.js"]
```

---

## استكشاف الأخطاء (Troubleshooting)

### `DATABASE_URL is required to run drizzle commands`
تأكد أن ملف `.env` موجود وأن `DATABASE_URL` معبأ. أعد تشغيل الـterminal.

### `Cannot connect to MySQL`
- تأكد أن MySQL يعمل: `sudo service mysql status`.
- تأكد من صحة بيانات الاعتماد.
- إذا كنت تستخدم MySQL 8: تحقق من `caching_sha2_password` plugin أو استبدله بـ`mysql_native_password`.

### `Port 3000 is busy`
الخادم يبحث تلقائياً عن أول port متاح بعد 3000 (حتى 3019). أو غيّر `PORT` في `.env`.

### مشاكل Tailwind CSS 4
- الإصدار 4 يستخدم سياقاً جديداً (`@tailwindcss/vite`).
- لا حاجة لـ`tailwind.config.js` تقليدي.

### مشاكل OAuth
- ثوابت Manus OAuth (`VITE_APP_ID`, `VITE_OAUTH_PORTAL_URL`) اختيارية للتطوير المحلي.
- يمكن تسجيل الدخول دائماً بالحساب المحلي.

---

## الأوامر الكاملة

```bash
pnpm install            # تثبيت الحزم
pnpm dev                # وضع التطوير (HMR + tsx watch)
pnpm build              # بناء للإنتاج
pnpm start              # تشغيل الإنتاج
pnpm check              # فحص TypeScript بدون بناء
pnpm format             # Prettier
pnpm test               # Vitest
pnpm db:push            # ترحيلات DB

# أوامر إضافية مفيدة:
node server/seed.mjs              # بذر بيانات
node server/backfill-scores.mjs   # إعادة حساب الدرجات
npx drizzle-kit studio            # واجهة Drizzle Studio لتصفّح DB
```

---

## بنية المتغيرات الكاملة

| المتغير | إلزامي | الوصف |
|---|---|---|
| `NODE_ENV` | لا | `development` / `production` |
| `PORT` | لا | منفذ الخادم (افتراضي 3000) |
| `DATABASE_URL` | **نعم** | اتصال MySQL |
| `JWT_SECRET` | **نعم** | سر توقيع الجلسات |
| `VITE_APP_ID` | لا | OAuth Manus App ID |
| `VITE_OAUTH_PORTAL_URL` | لا | OAuth Portal |
| `OAUTH_SERVER_URL` | لا | OAuth Server |
| `OWNER_OPEN_ID` | لا | مالك الـapp (admin بدلاً تلقائياً) |
| `BUILT_IN_FORGE_API_URL` | لا | API لميزات الـAI |
| `BUILT_IN_FORGE_API_KEY` | لا | مفتاح Forge API |

---

## أمن المنتج (Production Security Checklist)

- ✅ JWT_SECRET قوي (32+ بايت).
- ✅ HTTPS فقط (Cookies بـ`secure: true`).
- ✅ MySQL خلف جدار حماية، مستخدم بصلاحيات محدودة.
- ✅ تغيير كلمة المرور الافتراضية `123456` فور التسجيل.
- ✅ `NODE_ENV=production` لتعطيل أدوات التطوير.
- ✅ مراجعة `audit_logs` دورياً.
- ✅ نسخ احتياطي يومي لقاعدة البيانات.
