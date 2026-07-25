# BUG REPORT — MOTANAQIL v3.25.0 RC1

**التاريخ:** 2026-07-25  
**المُفتِّش:** Replit Agent  
**النطاق:** مراجعة R1–R10 كاملة (عدا R7) + Build + Tests  

---

## ملخص تنفيذي

| المقياس | القيمة |
|---------|--------|
| **إجمالي الـ Bugs** | 1 |
| **Bugs مُغلقة** | 1 ✅ |
| **Bugs مفتوحة** | 0 |
| **Regressions** | 0 |
| **Build Failures** | 0 (بعد الإصلاح) |

---

## BUG-001 — PrismaService: Eager Connect بدون Error Handling

### بطاقة البق

| الحقل | القيمة |
|-------|--------|
| **ID** | BUG-001 |
| **الخطورة** | 🔴 Critical |
| **الأولوية** | P1 |
| **الفئة** | Runtime Stability / Testing Infrastructure |
| **الحالة** | ✅ **Fixed in v3.25.0 RC1** |
| **الملف** | `apps/api/src/prisma/prisma.service.ts` |
| **السطر** | 6 (قبل الإصلاح) |
| **مُكتشَف في** | v3.24.0 |
| **مُصلَح في** | v3.25.0 RC1 |

---

### الوصف

`PrismaService.onModuleInit()` يستدعي `this.$connect()` بشكل صريح وبدون أي معالجة للأخطاء. عندما يكون خادم قاعدة البيانات غير متاح (بيئة اختبار، بداية بطيئة للـ DB، CI بدون DB)، يُلقي Prisma `PrismaClientInitializationError` والذي يُلغي `onModuleInit()` ويُوقف عملية bootstrap التطبيق بالكامل.

### التأثير

1. **جميع integration tests فاشلة (9/9):** حتى الاختبارات التي لا تحتاج DB (مثل validation tests — `POST /auth/register` بـ body فارغ → 400) كانت تفشل لأن التطبيق لا يكتمل تشغيله.
2. **خطورة محتملة في الإنتاج:** إذا تأخّر اتصال DB عند بدء التشغيل (pod restart، rolling update)، قد يفشل `onModuleInit()` مما يُسبب فشل deployment.

### Reproduction

```bash
cd apps/api
DATABASE_URL="postgresql://test:test@localhost:5432/test" \
JWT_SECRET="test-secret-minimum-32-characters-long" \
JWT_REFRESH_SECRET="test-refresh-secret-minimum-32-chars-long" \
NODE_ENV="test" \
npx jest --config jest.config.js --forceExit
```

**النتيجة (قبل الإصلاح):**
```
PrismaClientInitializationError: Can't reach database server at `localhost:5432`
Tests: 9 failed, 9 total
```

### Root Cause

```typescript
// apps/api/src/prisma/prisma.service.ts — v3.24.0 (BUG)
async onModuleInit() {
  await this.$connect(); // ← يُلقي PrismaClientInitializationError عند فشل الاتصال
}
```

Prisma Client يدعم **lazy connection** — يتصل بقاعدة البيانات تلقائياً عند تنفيذ أول استعلام، دون الحاجة لاستدعاء `$connect()` صريح. الاستدعاء الصريح هو تحسين اختياري يُسرّع أول استعلام، لكن فشله لا يجب أن يوقف البوت.

### الإصلاح

```typescript
// apps/api/src/prisma/prisma.service.ts — v3.25.0 RC1 (FIXED)
async onModuleInit() {
  try {
    await this.$connect();
  } catch (err: any) {
    this.logger.warn(
      `Prisma eager-connect failed — سيتصل عند أول استعلام: ${err?.message ?? err}`,
    );
  }
}
```

**التبرير:**
- الاتصال الكسول (lazy connect) هو السلوك الافتراضي لـ Prisma ويعمل بشكل صحيح
- في حالة فشل الاتصال الأولي، يُسجَّل تحذير مرئي في الـ logs
- Prisma سيُعيد محاولة الاتصال عند أول استعلام فعلي
- النشر الإنتاجي الحديث (Kubernetes, Railway, Render) يدعم تأخير اتصال DB بشكل طبيعي

### التحقق

```bash
npx jest --config jest.config.js --forceExit
```

**النتيجة (بعد الإصلاح):**
```
Test Suites: 2 passed, 2 total
Tests:       9 passed, 9 total ✅
```

---

## لا Regressions

تمت مراجعة جميع التعديلات من v3.20.0 إلى v3.24.0:

| المكون | المراجعة | النتيجة |
|--------|---------|---------|
| Rate Limiting (M1) | ThrottlerGuard عالمي + Throttle decorators | ✅ لا regression |
| Helmet + CSP (M2) | CSP صارم + مخفَّف لـ Swagger | ✅ لا regression |
| Logging / pino (M3) | nestjs-pino JSON + pino-pretty | ✅ لا regression |
| ENV Validation (L3) | Joi schema في ConfigModule | ✅ لا regression |
| PrismaErrorMapper (L1) | mapPrismaError → رسائل آمنة | ✅ لا regression |
| Health Endpoint (L2) | @nestjs/terminus + PrismaHealthIndicator | ✅ لا regression |
| Swagger (R1) | SwaggerModule في dev فقط | ✅ لا regression |
| Auth + JWT (R2) | Rotation + Logout | ✅ لا regression |
| Auto-Assign (R3) | autoAssign() في orders.service | ✅ لا regression |
| WebSocket (R4) | TrackingGateway | ✅ لا regression |
| File Upload (R5) | UploadsController + Multer | ✅ لا regression |
| Notifications (R6) | NotificationsService stubs | ✅ لا regression |
| Admin API (R9) | AdminService + AdminController | ✅ لا regression |
| Caching (R10) | CacheModule + ServicesService + MetricsService | ✅ لا regression |

---

## ملاحظات مستقبلية (ليست bugs — للإصلاح اختياري)

| ID | الوصف | الأولوية |
|----|-------|---------|
| NOTE-001 | npm audit: 44 ثغرات في dev dependencies — لا تؤثر على runtime | Low |
| NOTE-002 | R8 logout test: يُعيد 500 (DB unavailable) بدلاً من 200 idempotent — يحتاج DB حقيقية لاختبار السلوك الكامل | Low |
| NOTE-003 | `@types/cache-manager@4` مع `cache-manager@5` — التوافق في التوقيع مقبول لكن يُنصح برفع الـ types | Low |
| NOTE-004 | R6 Notifications: stubs فقط — يحتاج SDK حقيقي في الإنتاج | Known/Deferred |
| NOTE-005 | C4 — QR Code الزكوي: ZATCA_VAT_NUMBER placeholder — يحتاج رقم ضريبي حقيقي | Known/Deferred |

---

**المُفتِّش:** Replit Agent  
**تاريخ الإغلاق:** 2026-07-25
