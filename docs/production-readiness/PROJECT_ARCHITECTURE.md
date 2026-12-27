# KaizenQ — Project Architecture (Phase 1 Discovery)

> **Audit Date:** 2026-12-27  
> **Source of Truth Backend:** Firebase (`kaizenq-9f2a1`) — Auth, Cloud Firestore, Firebase Storage, Analytics  
> **Status:** Verified directly from codebase inspection (zero assumptions)

---

## 1. High-Level System Architecture

KaizenQ is a multi-service monorepo with a React/Vite SPA deployed on Vercel (with legacy Netlify/Supabase/Java artifacts still present), Vercel serverless Node.js API functions, a production FastAPI AI/ML microservice on Render, and two legacy/auxiliary backend directories.

```mermaid
flowchart LR
    Browser["Student / Admin Browser\n(React 19 + Vite 8 + Tailwind v4)"]
    Vercel["Vercel Hosting & Edge\n(frontend/dist + /__/auth rewrite)"]
    Serverless["Vercel Serverless Functions\n(frontend/api/*)"]
    FirebaseAuth["Firebase Auth\n(Email/Password + GitHub OAuth)"]
    Firestore["Cloud Firestore\n(kaizenq-9f2a1)"]
    Storage["Firebase Storage\n(text-course-images, courses-json)"]
    RenderAI["AI/ML FastAPI Service\n(ai-python -> Render)"]
    JavaLegacy["Legacy Java 21 Spring Boot\n(backend-java -> Supabase!)"]
    PyAssist["Python Code Assist API\n(backend-python-assist -> Jedi)"]
    External["External Services\n(Razorpay, Brevo/Resend, Google Slides,\nJudge0/Piston/Wandbox, Cloudinary)"]

    Browser --> Vercel
    Browser --> Serverless
    Browser --> FirebaseAuth
    Browser --> Firestore
    Browser --> Storage
    Browser --> RenderAI
    Browser -. optional VITE_API_URL .-> JavaLegacy
    Browser -. optional .-> PyAssist
    Serverless --> Firestore
    Serverless --> External
    RenderAI --> Firestore
    RenderAI --> External
    Vercel -. "/__/auth/*" .-> FirebaseAuth
```

---

## 2. Repository Layout & Workspace Structure

Root `package.json` defines npm workspaces `["frontend", "shared"]` requiring `node >=22.x`, `npm >=10.0.0`.

| Directory | Files | Purpose | Current State |
| :--- | ---: | :--- | :--- |
| `frontend/` | 2,031 | Primary React 19 + TypeScript 6 + Vite 8 SPA + Vercel serverless functions (`frontend/api/`) + 1,456 concept SVGs (`frontend/public/assets/concepts/`) | **Active production app** |
| `shared/` | 8 | Shared types (`course.ts`, `firestoreCourse.ts`), adapters (`lessonBlockAdapter.ts`), validators (Zod v4), `contentCleaner` | **Active workspace** |
| `api/` | 5 | Older subset of serverless certificate functions | **Stale duplicate** (missing 8 files present in `frontend/api/`) |
| `ai-python/` | 10 | FastAPI microservice: AI/RAG Tutor, Course Generator, Razorpay signature check, Coupon validation | **Active on Render** (`https://lms-platform-qhkw.onrender.com`) |
| `backend-java/` | 8 | Java 21 / Spring Boot 3.4 REST API + standalone `KaizenQJsonServer.java` | **Legacy / misaligned** — still uses `SupabaseService.java` |
| `backend-python-assist/` | 4 | FastAPI + Jedi Python autocomplete & optional OpenAI inline completion | **Auxiliary** — expects HS256 JWT (`LMS_JWT_SECRET`/`SUPABASE_JWT_SECRET`), not Firebase ID tokens |
| `data/` | 14 | Local JSON catalog: `index.json` (12 courses), 12 course JSONs, `internships.json` | **Seed / fallback data** |
| `public/` | 2,043 | Root public mirror containing **1,901 stale hashed bundles** in `public/assets/`, `KaizenQ.mp4` (2.20 MB), diverged `sitemap.xml` & `robots.txt` | **Polluted by `scripts/build-frontend.js`** |
| `scripts/` | 74 | Build mirror script, RAG ingestion (`scripts/rag/`), GAS scripts (`scripts/gas/`), content formatting & verification scripts | **Mixed active + one-off scripts** |
| `supabase/` | 3 | Legacy SQL migrations (`001_initial_schema.sql`, `002_storage_buckets.sql`) & `setup-and-seed.mjs` | **Legacy artifact** (do NOT reintroduce) |
| `tests/` | 1 | `certificate.test.js` (requires `pdf-lib` and root `api/_lib/certificate.js`) | **Blocked (no `node_modules`)** |
| `docs/` | 11 | Existing architecture, API, DB, brand, RAG, certificate docs | **Partially outdated** (some reference Supabase/old flows) |
| `.github/workflows/` | 4 | `lms-ci.yml`, `vite.yml`, `npm-publish.yml`, `generator-generic-ossf-slsa3-publish.yml` | **Overlapping CI; missing tests/lint/typecheck/security gates** |

---

## 3. Verified Technology Stack

| Layer | Technology | Version / Notes (from manifests) |
| :--- | :--- | :--- |
| Frontend Runtime | React, React DOM | `^19.2.7` |
| Routing | React Router DOM | `^7.18.1` (SPA with `createBrowserRouter`) |
| Language & Build | TypeScript, Vite, Tailwind CSS | TS `~6.0.2`, Vite `^8.1.1` (frontend) / `^8.2.2` (root), Tailwind `^4.3.3` |
| State & Context | React Context (`AuthContext`, `CourseContext`, `ThemeContext`) | LocalStorage caching + Firestore sync |
| Validation & Forms | Zod, React Hook Form | `zod ^4.4.3`, `react-hook-form ^7.82.0` |
| Editors / Viz / 3D | Monaco Editor, Three.js / R3F / Drei, Mermaid, highlight.js, sql.js, Lottie | Code playgrounds, Quantum Lab 3D, diagrams |
| SEO & Head | `react-helmet-async` | `^3.0.0` (client-side SPA rendering) |
| Sanitization | `dompurify` | `^3.4.15` |
| Firebase Client / Admin | `firebase`, `firebase-admin` | `^13.5.1`, `^13.0.0` (**note:** `firebase-admin` is erroneously listed in `frontend/package.json`) |
| PDF / QR | `pdf-lib`, `qrcode` | `^1.17.1`, `^1.5.4` |
| AI Microservice | Python FastAPI, `google-genai`, `firebase-admin`, `httpx`, `pydantic` | `ai-python/requirements.txt` |
| Serverless API | Node.js ESM handlers on Vercel (`frontend/api/`) | Certificate issuance/verify/download, coupons, emails, cron reminders |
| Legacy Backend | Java 21, Spring Boot `3.4.0` | `backend-java/pom.xml` (still wired to Supabase) |
| Linting | `oxlint` | `^1.71.0` |
| Unit Tests | Node built-in test runner (`node --test`) | `frontend/tests/*.test.mjs`, `tests/certificate.test.js` |

---

## 4. Deployment & Infrastructure Configuration

1. **Primary Hosting:** Vercel (`vercel.json` at root and `frontend/vercel.json` inside `frontend/`).
   - Root `vercel.json` runs `node scripts/build-frontend.js` and outputs `frontend/dist`.
   - `frontend/vercel.json` additionally configures a daily Vercel Cron (`/api/reminders/progress-reminders` at `30 3 * * *`). Root `vercel.json` does **not** have the `crons` block.
   - Both configure security headers (`HSTS`, `X-Content-Type-Options`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Permissions-Policy`, `Content-Security-Policy-Report-Only`) and Firebase Auth handler rewrites (`/__/auth/:path*` → `kaizenq-9f2a1.firebaseapp.com`).
2. **Secondary Config:** `frontend/netlify.toml` still exists, proxying `/api/*` to `https://kaizenq-backend.onrender.com/api/:splat`.
3. **Firebase Project:** `.firebaserc` points to `kaizenq-9f2a1`. `firebase.json` declares only `firestore.rules` and `storage.rules` (does **not** declare `firestore.indexes.json` or Firebase Hosting/Emulators config).
4. **AI Service:** Hardcoded fallback default `https://lms-platform-qhkw.onrender.com` in `frontend/src/config/api.ts` (overridable via `VITE_AI_API_URL`).
5. **External Code Execution (CSP `connect-src`):** `ce.judge0.com`, `emkc.org` (Piston), `wandbox.org`.
6. **Payments & Email:** Razorpay Checkout (`checkout.razorpay.com`), Brevo (primary transactional email) + Resend (fallback), Google Slides/Drive certificate export.

---

## 5. Authentication & Authorization Architecture

- **Firebase Auth:** Email/Password + GitHub OAuth (`signInWithPopup` in `frontend/src/contexts/AuthContext.tsx`).
- **Lazy SDK Split:** `firebaseConfig.ts` (zero SDK imports), `firebaseAuth.ts` (auth-only), `firebase.ts` (auth + Firestore + idle Analytics), `firebaseStorage.ts` (storage-only). Note: `firebaseConfig.ts` hardcodes `authDomain = 'kaizenq-9f2a1.firebaseapp.com'`, ignoring `VITE_FIREBASE_AUTH_DOMAIN`.
- **Legacy Local Fallback:** `AuthContext.tsx` and `localAccount.ts` store plaintext passwords in `localStorage` under `kaizenq_local_accounts_v1` and mint fake `local_jwt_<uid>` tokens if Firebase fails or is unconfigured.
- **Role Resolution:**
  - Client: `isAdminUserEmail()` defaults to `['admin@gmail.com']` + `VITE_ADMIN_EMAILS`. `AdminRoute.tsx` reads `localStorage.getItem('shaivika_user')` and allows `localStorage.getItem('dev_role') === 'admin'` on `localhost`/`127.0.0.1` or `import.meta.env.DEV`.
  - Firestore Rules: `isAdmin()` checks custom claims (`token.admin == true`, `token.role == 'admin'`), hardcoded email `'admin@gmail.com'` (without checking `email_verified`), OR `profiles/{uid}.role` (case-insensitive).
  - Storage Rules: `isAdminOrInstructor()` checks `profiles/{uid}.role in ['admin', 'instructor']` (case-sensitive, does not check custom claims).

---

## 6. Cloud Firestore Data Model (Observed from `firestore.rules` & Services)

| Collection | Access Summary (current `firestore.rules`) | Key Concerns |
| :--- | :--- | :--- |
| `profiles/{userId}` | Read: owner/admin; Create: owner (`role == 'student'` or omitted); Update: owner (role locked); Delete: admin | Subcollection `profiles/{uid}/private/{docId}` stores raw GitHub `repo`-scope OAuth token! |
| `courses/{courseId}` | Read: non-deleted or admin; Write: admin | Large embedded docs; catalog also synced to Storage JSON & local `data/courses/` |
| `enrollments/{enrollmentId}` | Read: owner/admin; **Create: owner can self-create `FREE` or `PAID`!**; Update: owner (`progress` 0–100); Delete: admin | **CRITICAL:** Regresses security audit C2 and fails `platform-smoke.test.mjs` |
| `learning_progress/{progressId}` | Read/Create/Update: owner/admin; Delete: admin | No server-side progress validation (`completed: true` can be written directly, bypassing enrollment check in certificate issuance!) |
| `video_progress/{progressId}` | Read/Create/Update: owner/admin; Delete: admin | Owner can spoof completion |
| `xp_logs/{logId}` | Read/Create: owner/admin; Update/Delete: admin | Users can fabricate arbitrary XP logs |
| `leaderboard/{userId}` | **Read: public (`true`)**; Create/Update: owner/admin | Users can overwrite their own score/rank arbitrarily |
| `xpClaims/{claimId}` | Read/Create/Update: owner/admin; Delete: admin | Self-writable XP claims |
| `quizAttempts/{attemptId}` | Read/Create: owner/admin; Update/Delete: admin | No schema/score validation |
| `courseFollowers/{followerId}` | Read/Create/Update/Delete: owner/admin | Scanned unbounded in `AdminAssessments.tsx` |
| `certificates/{certId}` | Read: public; Create/Update/Delete: admin (Admin SDK) | `complete-and-deliver.js` checks `learning_progress` at 100% — spoofable by client! |
| `counters/{counterId}` | Read/Write: admin (Admin SDK) | Single doc `counters/certificates_YYYY` |
| `internships/{internshipId}` | Read: public; Write: admin | Unbounded `getDocs` queries |
| `internship_applications/{appId}` | Read: admin/owner/matching email; Create: owner; **Update: owner (any field!)** | Student can overwrite status/approval fields |
| `internship_enrollments/{id}` | Read: admin/owner/email; **Update: owner (any field!)** | Student can overwrite enrollment status |
| `coupons/{couponId}` | Get: signed-in; List: admin; Write: admin (field-validated) | `frontend/api/coupons/validate.js` falls back to full collection scan `.get()` |
| `payments/{paymentId}` | Read: owner/admin; Create: owner (`verification == 'client_unverified'`); Update/Delete: admin | No server-side webhook verification when Java backend is unconfigured |
| `notifications/{id}` | Read/Update/Delete: owner/admin/`all`; Create: owner (`enrollment_confirmation`) | — |
| `admin_notifications/{id}` | Read/Update/Delete: admin; Create: owner (`enrollment`, `read: false`) | Unbounded `onSnapshot` in `AdminEnrollments.tsx` |
| `email_queue/{id}` | Read/Write: admin (Admin SDK) | Good retry/dedupe design |
| `inquiries/{id}` | **Create: public (`true`)**; Read/Update/Delete: admin | No schema/size validation or rate limit — spam/storage-exhaustion risk |
| `text_courses/{id}` | Read: published or admin/instructor; Write: admin/instructor | — |
| `text_course_progress/{id}` | **Read: `resource == null` or owner or prefix match**; Create/Update: owner | Missing doc ID prefix validation on create/update |
| `site_analytics_daily/{dateKey}` | Read: admin; **Create/Update: unauthenticated public!** | **CRITICAL 100K HOT DOCUMENT:** single doc incremented on every page view (>1 write/sec limit!) |
| `public_portfolios/{handle}` | Read: published/owner/admin; Write: owner/admin | Ownership lock on `studentId` verified |
| `cohorts/{cohortId}` | Read: signed-in; Write: admin | Unbounded `getDocs` in `AdminCohorts.tsx` |
| `tutorSessions/{userId}` | Read/Write: owner/admin | — |
| `ragChunks/{chunkId}` | Read/Write: admin (vector index 768-dim flat) | Declared in `firestore.indexes.json` (not linked in `firebase.json`!) |
| `tutorCache/{cacheId}` | Read/Write: admin | — |
| `tutorUsage/{usageId}` | Read: admin; Write: `false` (Admin SDK only) | — |
| `/{document=**}` | Default deny (`allow read, write: if false`) | Good |

---

## 7. API Surface Summary

### Vercel Serverless Functions (`frontend/api/`)
- `POST /api/certificates/complete-and-deliver` — Firebase Bearer auth, checks Firestore enrollment/progress, transactional `KQ-YYYY-XXXX` ID, Google Slides PDF export, optional email.
- `GET /api/certificates/download` — Certificate PDF download/preview.
- `GET /api/certificates/verify` — Public credential verification with CDN `Cache-Control` (`s-maxage=120`).
- `GET /api/certificates/student/[email]` — Student certificates lookup (needs auth/ownership audit in Phase 5).
- `POST /api/coupons/validate` — Firebase Bearer auth, Admin SDK lookup & validation.
- `POST /api/email/enrollment-confirmation` — Firebase Bearer auth, ownership check, Brevo/Resend email with `email_queue` dedupe.
- `GET/POST /api/reminders/progress-reminders` — Vercel Cron (`CRON_SECRET`, fails closed 503 if unset), Resend email reminders.

### AI/ML Microservice (`ai-python/main.py`)
- `GET /health`
- `POST /ai/recommend` (unauthenticated, no rate limit)
- `POST /ai/tutor` (optional auth via `TUTOR_REQUIRE_AUTH`, in-memory IP rate limit + quota/cache)
- `POST /ai/course-outline` (admin verified, daily quota)
- `POST /ai/course-lesson` (admin verified, daily quota)
- `POST /ai/course-clean` (admin verified)
- `POST /payments/verify-signature` (unauthenticated HMAC signature check only; does not persist payment or enroll)
- `POST /coupons/validate` & `/api/v1/coupons/validate` (in-memory IP rate limit, optional auth)

### Legacy / Auxiliary Backends
- `backend-java/`: `/api/health`, `/api/courses`, `/api/payments/create-order`, `/api/payments/verify`, `/api/certificates/verify/{id}`, `/api/certificates/register`, `/api/inquiries` — **unauthenticated, `@CrossOrigin("*")`, writes to Supabase.**
- `backend-python-assist/`: `/health`, `/complete`, `/ai-complete` — expects HS256 JWT (`LMS_JWT_SECRET` / `SUPABASE_JWT_SECRET`).
