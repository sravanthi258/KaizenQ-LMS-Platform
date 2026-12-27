# KaizenQ — Technical Debt Report (Phase 1)

> **Audit Date:** 2026-12-27  
> **Classification:** Critical (P0), High (P1), Medium (P2), Low (P3)

---

## 1. Critical Technical Debt & Security Risks (P0)

| ID | Area | Location | Evidence / Finding | Impact |
| :--- | :--- | :--- | :--- | :--- |
| TD-01 | Firestore AuthZ Regression | `firestore.rules` (`enrollments`) | Students can self-create `enrollments/{uid}_{courseId}` with `access_type: 'PAID'` and arbitrary `amount`. Directly fails `frontend/tests/platform-smoke.test.mjs` test *"enrollments create must be admin/server only"*. | Free bypass of paid courses; regression of prior security fix C2. |
| TD-02 | Hot Document Bottleneck | `frontend/src/services/analyticsService.ts`, `firestore.rules` (`site_analytics_daily`) | Every page view from every anonymous visitor writes `increment(1)` to a single daily document `site_analytics_daily/{dateKey}`, with unauthenticated `create, update` allowed. | Guaranteed collapse under concurrency (Firestore ~1 write/sec/doc limit); data poisoning & billing abuse. |
| TD-03 | Payment Verification Split-Brain | `backend-java/src/main/java/com/kaizenq/lms/service/SupabaseService.java`, `frontend/src/services/paymentService.ts` | No Firebase-backed payment order creation, verification, or webhook exists. `backend-java` still uses Supabase, has `@CrossOrigin("*")`, and lacks auth on all endpoints (`/api/certificates/register`, `/api/payments/verify`, etc.). | Broken/unverifiable end-to-end paid checkout in Firebase architecture. |
| TD-04 | Plaintext Local Auth & Token Spoofing | `frontend/src/contexts/AuthContext.tsx`, `frontend/src/services/localAccount.ts`, `frontend/src/components/auth/AdminRoute.tsx` | Passwords stored in plaintext in `localStorage` (`kaizenq_local_accounts_v1`). `AdminRoute.tsx` trusts `localStorage.getItem('shaivika_user')` and allows `dev_role='admin'` on localhost. `AuthContext` preserves sessions whose cached token starts with `local_jwt_` or `java_jwt_`. | Account compromise on shared devices; trivial client-side admin UI bypass. |
| TD-05 | Client-Side Credential/Token Storage | `frontend/src/contexts/AuthContext.tsx` (`connectGithubRepos`), `firestore.rules` (`profiles/{uid}/private/{docId}`) | Raw GitHub OAuth `accessToken` with broad `repo` scope stored in Firestore client-side. | High blast radius if token leaks or admin account is compromised. |
| TD-06 | Certificate Completion Spoofing | `firestore.rules` (`learning_progress`), `frontend/api/certificates/complete-and-deliver.js` | Students can write `learning_progress` directly (`completed: true, progress: 100`), and `complete-and-deliver.js` accepts `learning_progress` at 100% even when no `enrollments` doc exists (and auto-backfills an enrollment!). | Any signed-in user can claim a certificate for any course without enrolling or completing it. |

---

## 2. High Technical Debt (P1)

| ID | Area | Location | Evidence / Finding |
| :--- | :--- | :--- | :--- |
| TD-07 | Hardcoded Admin Email Without Verification | `firestore.rules` (`isAdmin()`), `frontend/src/utils/adminAuth.ts` | `request.auth.token.get('email', '').lower() == 'admin@gmail.com'` does not check `email_verified == true`. Prefer custom claims only. |
| TD-08 | Client-Writable XP, Leaderboard & Internship Status | `firestore.rules` | `leaderboard`, `xp_logs`, `xpClaims` allow owner writes without server validation; `internship_applications` and `internship_enrollments` allow owner updates to *any* field (including approval/status). |
| TD-09 | Unbounded Firestore Collection Scans & Listeners | `AdminAssessments.tsx`, `AdminEnrollments.tsx`, `AdminCohorts.tsx`, `internshipService.ts:872`, `paymentService.ts:294`, `couponService.ts:637`, `frontend/api/coupons/validate.js` | Full-collection `getDocs()` and `onSnapshot()` without `limit()` or cursor pagination. Causes escalating read costs and browser memory pressure as data grows. |
| TD-10 | `firebase-admin` in Frontend Dependencies | `frontend/package.json` | Server SDK (`firebase-admin ^13.0.0`) is listed in `frontend/package.json` `dependencies` alongside browser libs (also pulls extra install weight & server advisories into frontend). |
| TD-11 | SEO Canonical Precedence Bug | `frontend/src/components/seo/SEOHead.tsx:25` | `canonicalUrl \|\| typeof window !== 'undefined' ? window.location.href : 'https://www.kaizenq.in'` ignores `canonicalUrl` completely due to `\|\|` binding tighter than `?:`. |
| TD-12 | In-Memory Rate Limiters & Spoofable IP | `ai-python/main.py`, `backend-python-assist/main.py` | Per-process `deque` buckets reset on restart, do not share state across replicas, and trust raw `X-Forwarded-For` first entry. |
| TD-13 | Build Script Pollutes Repository (`public/assets/`) | `scripts/build-frontend.js` | Copies every Vite build into `root/public` without cleaning old hashes — **1,901 stale compiled JS/CSS bundles** currently sit in `public/assets/`, bloating repo size and clone times. |
| TD-14 | Duplicated & Diverged Directories/Configs | `api/` vs `frontend/api/`, `vercel.json` vs `frontend/vercel.json`, `public/` vs `frontend/public/` | `api/` is missing 8 files vs `frontend/api/`. Root `vercel.json` lacks the `crons` block in `frontend/vercel.json`. `public/sitemap.xml` and `public/robots.txt` diverged from `frontend/public/`. `frontend/netlify.toml` still points to an old Render URL. |
| TD-15 | Reminder Cron N+1 & Starvation | `frontend/api/reminders/progress-reminders.js` | Queries `progress >= 1 && <= 99` with `limit(500)` and no cursor/order (rows beyond 500 can starve forever); does N+1 `profiles/{uid}` lookups in loop; uses `kaizenq.in` instead of `www.kaizenq.in`. |
| TD-16 | Rules Drift Between Firestore & Storage | `storage.rules`, `firestore.rules`, `firebase.json` | `storage.rules` checks `role in ['admin', 'instructor']` case-sensitively without custom claims; `firebase.json` omits `firestore.indexes.json` (vector index config not deployed via CLI by default!). |

---

## 3. Medium Technical Debt (P2)

| ID | Area | Location | Evidence / Finding |
| :--- | :--- | :--- | :--- |
| TD-17 | Monolithic "God" Files | `frontend/src/` | 15 files exceed 1,400 lines; top 4 exceed 3,000 lines: `ProfessionalIDE.tsx` (3,360), `CoursePlayerModal.tsx` (3,357), `courseService.ts` (3,099), `AdminCourseEdit.tsx` (3,087). Hurts maintainability, code review, tree-shaking, and testability. |
| TD-18 | Legacy Supabase Naming & Code | `CourseContext.tsx`, `AdminDashboard.tsx`, `courseService.ts`, `supabase/`, `backend-java/`, `backend-python-assist/` | UI toasts say "synced to Supabase" while writing to Firebase; methods named `syncCourseToSupabase`; SQL migration folder remains. |
| TD-19 | `quantumEngine.test.mjs` Fails on Node 22.5.1 | `frontend/tests/quantumEngine.test.mjs` | Imports `.ts` directly, requiring Node ≥22.6 (`--experimental-strip-types`) or a test runner like Vitest/tsx. |
| TD-20 | Incomplete CI/CD Quality Gates | `.github/workflows/lms-ci.yml`, `vite.yml` | Duplicate workflows only run `npm run build`. No `typecheck`, `oxlint`, unit tests, secret scanning, dependency audit, or Lighthouse checks. |
| TD-21 | CSP Is Report-Only & Client Code Execution | `vercel.json`, `PracticeSandbox.tsx`, `compilerService.ts`, `practiceEngine.ts` | `Content-Security-Policy-Report-Only` is not enforcing; `new Function(...)` executes arbitrary JS directly in the main page origin rather than a sandboxed iframe/Web Worker. |
| TD-22 | Domain Inconsistency (`kaizenq.in` vs `www.kaizenq.in`) | `frontend/api/email/enrollment-confirmation.js`, `reminders/progress-reminders.js`, `sitemap.xml`, `index.html` | Mixed bare domain vs `www` subdomain in canonical URLs, emails, and redirects. |
| TD-23 | `firebaseConfig.ts` Ignores Env Var | `frontend/src/lib/firebaseConfig.ts` | Hardcodes `resolvedAuthDomain = 'kaizenq-9f2a1.firebaseapp.com'`, preventing separate staging/dev Firebase projects cleanly. |
| TD-24 | Misleading Auth Comment / Popup Flow | `frontend/src/contexts/AuthContext.tsx` (`signInWithGithub`) | Comment describes redirect flow while implementation calls `signInWithPopup`. |
| TD-25 | Public `inquiries` & `text_course_progress` Validation | `firestore.rules` | `inquiries` has `allow create: if true` with zero field/size checks. `text_course_progress` create/update does not verify `progressId` starts with `request.auth.uid + '_'`. |

---

## 4. Low Technical Debt (P3)

- `frontend/src/routes/index.tsx` contains unused `PlaceholderPage` helper and duplicate route aliases (`/internships`, `/internship`, `/career`, `/jobs` defined twice: once inside `/` children and once at top-level).
- `public/KaizenQ.mp4` (2.20 MB) and root `Git & GitHub Complete Notes.pdf` (1.34 MB) are checked into git instead of CDN/object storage.
- `frontend/public/sitemap.xml` includes unrouted `/pricing` and `/talent` and omits 4 of 12 courses.
- `frontend/src/components/courses/CoursePlayerModal.tsx` / `MermaidDiagram.tsx` rely on Mermaid `securityLevel: 'strict'`; verify additional DOMPurify wrapping for defense in depth.
- `backend-python-assist` uses `HS256` with legacy `SUPABASE_JWT_SECRET` instead of Firebase RS256 ID token verification.
- `frontend/src/services/authService.ts` imports `firebase/auth` & `@/lib/firebase` eagerly, contradicting `AuthContext`'s lazy-load optimization.
