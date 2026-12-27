# KaizenQ — Production Readiness Report (Phase 1 Baseline)

> **Audit Date:** 2026-12-27  
> **Phase Completed:** Phase 1 — Project Discovery & Initial Baseline Audit  
> **Overall Verdict:** **NOT PRODUCTION READY** (Critical security, concurrency, and CI/test blockers identified)

---

## 1. Executive Status Dashboard (Honest Baseline)

| Metric | Status | Measured Value / Finding |
| :--- | :---: | :--- |
| **Total Automated Test Cases Found** | — | 19 JS test cases executed (18 in `frontend/tests/*.test.mjs`, 1 root file failing load) + 4 Python test suites (not runnable in sandbox) |
| **Passed Tests** | PASS | 16 (`coupon-validation.test.mjs` 9/9, `platform-smoke.test.mjs` 7/8) |
| **Failed Tests** | FAIL | 2 (`platform-smoke.test.mjs`: `enrollments create must be admin/server only`; `quantumEngine.test.mjs`: `.ts` import error on Node 22.5.1) |
| **Blocked Tests** | BLOCKED | `tests/certificate.test.js` (`pdf-lib` missing — `node_modules` not installed); `ai-python` & `backend-python-assist` pytest suites (`python.exe` inaccessible in sandbox) |
| **Typecheck (`tsc --noEmit`)** | BLOCKED | `node_modules` not installed in workspace |
| **Lint (`oxlint`)** | BLOCKED | `node_modules` not installed in workspace |
| **Production Build (`vite build`)** | BLOCKED | `node_modules` not installed in workspace |
| **Unit Test Coverage** | NOT TESTED | No coverage tooling configured yet (target: 80%+) |
| **Dependency Audit (`npm audit`)** | BLOCKED | Sandbox blocks POST to `registry.npmjs.org` (`403 Forbidden`) |
| **Critical Findings (code audit)** | FAIL | 6 (TD-01 through TD-06: enrollment rule regression, hot analytics doc, payment split-brain, plaintext local auth/AdminRoute bypass, GitHub token in Firestore, cert spoofing via `learning_progress`) |
| **High Findings (code audit)** | FAIL | 10 (TD-07 through TD-16) |
| **API Response Times (P50/P95/P99)** | NOT TESTED | Pending Phase 6–7 against staging/emulator |
| **Max Verified Concurrent Users** | NOT TESTED | **0 verified** — 100K target NOT supported today due to `site_analytics_daily` hot document & unbounded Firestore scans |
| **Lighthouse Scores** | NOT TESTED | Pending Phase 6/8 against built app |
| **SEO Critical Issues** | FAIL | `SEOHead.tsx` canonical precedence bug, 4 courses missing from sitemap, 2 dead URLs (`/pricing`, `/talent`) in sitemap, diverged `public/` vs `frontend/public/` |
| **Outstanding Production Blockers** | FAIL | 6 P0 items + missing `node_modules`/CI gates + no Firebase-native payment verification/webhook |

---

## 2. Baseline Verification Evidence

Commands executed in Phase 1 (2026-12-27):

1. `node --test frontend/tests/*.test.mjs` → **16 pass / 2 fail** (`exit 1`)
   - **PASS:** `coupon-validation.test.mjs` (all 9 tests passed)
   - **FAIL:** `platform-smoke.test.mjs` line 73 — `AssertionError: enrollments create must be admin/server only`
   - **FAIL:** `quantumEngine.test.mjs` — `ERR_UNKNOWN_FILE_EXTENSION: Unknown file extension ".ts"` (environment has Node `v22.5.1`)
2. `node --test tests/certificate.test.js` → **FAIL (BLOCKED)** — `Cannot find module 'pdf-lib'`
3. `npm.cmd run typecheck --workspace=frontend` → **BLOCKED** — `tsc` not found (`node_modules` missing)
4. `npm.cmd run lint --workspace=frontend` → **BLOCKED** — `oxlint` not found (`node_modules` missing)
5. `npm.cmd audit --package-lock-only --json` → **BLOCKED** — `403 Forbidden` (sandbox network policy)
6. `python --version; pytest --version` → **BLOCKED** — `python.exe` inaccessible in sandbox, `pytest` not found

---

## 3. Top Production Blockers

1. **P0 — Enrollment & Payment Integrity (`TD-01`, `TD-03`):** Students can self-create `PAID` enrollments in Firestore. There is no Firebase-backed payment order/verify/webhook flow (legacy Java backend still targets Supabase).
2. **P0 — Certificate Forgery Path (`TD-06`):** Students can write `learning_progress` with `progress: 100, completed: true` and claim valid `KQ-YYYY-XXXX` certificates via `/api/certificates/complete-and-deliver` without an enrollment record.
3. **P0 — Hot Document Crash Under Load (`TD-02`):** `site_analytics_daily/{dateKey}` is incremented unauthenticated on every page view — guarantees failure well before 1,000 concurrent users (Firestore ~1 write/sec/doc limit), let alone 100,000.
4. **P0 — Authentication & Authorization Hardening (`TD-04`, `TD-05`, `TD-07`, `TD-08`):** Plaintext passwords in `localStorage`, client-spoofable `AdminRoute`, raw GitHub `repo` token stored in Firestore, unverified email admin check, and client-writable XP/leaderboard/internship statuses.
5. **P1 — Unbounded Firestore Reads & Listeners (`TD-09`):** Multiple admin pages & services scan whole collections without `limit()` or pagination.
6. **P1 — Build/Repo Hygiene & SEO Bugs (`TD-11`, `TD-13`, `TD-14`):** 1,901 stale compiled bundles in `public/assets/`, diverged duplicate configs (`api/`, `vercel.json`, `sitemap.xml`, `robots.txt`), and broken `canonicalUrl` logic in `SEOHead.tsx`.

---

## 4. Prioritized Implementation Plan (Phases 2–10)

> Per project rules, no large-scale refactoring or risky/irreversible changes will be executed without phase-by-phase validation and your approval where required (especially payment logic, database rules affecting live checkout, or external cloud provisioning).

### Phase 2 — Environment & Baseline Gates (Immediate)
- Install workspace dependencies (`npm ci` — requires user approval / outside sandbox) and run `typecheck`, `lint`, `build`, `tests/certificate.test.js`, and `npm audit`.
- Fix `quantumEngine.test.mjs` runner compatibility (Node `--experimental-strip-types` / Vitest / compiled step) without touching source logic.
- Consolidate duplicate GitHub workflows (`lms-ci.yml` + `vite.yml`) to run typecheck, lint, tests, build, and secret/dependency scans on every PR.

### Phase 3 — Critical Bug Fixes & Repo Hygiene
- Fix `SEOHead.tsx` canonical URL operator precedence bug.
- Fix `scripts/build-frontend.js` so builds no longer dump stale hashed bundles into tracked `public/assets/` (requires approval before deleting tracked files in `public/assets/`).
- Consolidate single source of truth for `vercel.json` (include `crons`), `api/` (remove stale root duplicate after verifying Vercel root dir), `sitemap.xml` (all 12 courses, remove dead `/pricing` & `/talent`), and `robots.txt`.
- Link `firestore.indexes.json` in `firebase.json`.
- Remove `firebase-admin` from `frontend/package.json` (verify serverless bundling still resolves it from root or separate package).

### Phase 4 — Quality Engineering & Automated Testing
- Add Vitest (or compatible TS runner) + React Testing Library + Firebase Emulator Suite config.
- Implement unit, integration, white-box, and black-box tests targeting 80%+ coverage on critical utilities/validators/services and 100% on auth/coupon/payment/certificate paths.
- Add Playwright E2E tests covering core user journeys (auth, catalog, enrollment, player, progress, quiz, certificate verify, admin/instructor separation).
- Deliverables: `QA_TEST_STRATEGY.md`, `WHITE_BOX_TEST_REPORT.md`, `BLACK_BOX_TEST_REPORT.md`.

### Phase 5 — Security Hardening (OWASP Top 10 + Firebase)
- **Requires explicit approval before tightening live checkout rules:**
  - Move paid/free enrollment creation, Razorpay order creation, signature verification, and webhook handling to authenticated Firebase Admin SDK serverless endpoints (`frontend/api/payments/*`) — eliminate Supabase dependency.
  - Lock down `firestore.rules`: restore admin-only `enrollments` create, lock down `learning_progress` certificate proof, lock `leaderboard`/`xp_logs`/`xpClaims`/`internship_applications`/`internship_enrollments` status fields, add schema/size checks on `inquiries`, validate `progressId` prefix on `text_course_progress`, require `email_verified` or custom claims in `isAdmin()`, align `storage.rules` with custom claims.
  - Remove plaintext `localStorage` password storage (`kaizenq_local_accounts_v1`) & `dev_role` bypass outside explicit dev builds; harden `AdminRoute.tsx`.
  - Move GitHub `repo` OAuth token exchange to server-side vault or downgrade scope / revoke stored tokens if not strictly required.
  - Replace hardcoded `firebaseConfig.ts` `authDomain` with env-aware staging/prod config.
  - Enforce `TUTOR_REQUIRE_AUTH=true` in production; harden `ai-python` & `backend-python-assist` JWT/rate limiting.
  - Move JS sandbox `new Function` execution into sandboxed `iframe` / Web Worker; test enforcing CSP instead of `Report-Only`.
  - Add Firestore Emulator security rules tests proving zero unauthorized escalation/IDOR.
- Deliverables: `SECURITY_AUDIT.md`, `OWASP_CHECKLIST.md`, `FIREBASE_SECURITY_REPORT.md`.

### Phase 6 — Performance & Firebase Optimization
- Replace hot document `site_analytics_daily/{dateKey}` with sharded counters or batched/server-aggregated analytics (or Vercel/GA4 analytics).
- Add cursor-based pagination and `limit()` to all unbounded admin & service queries (`AdminAssessments`, `AdminEnrollments`, `AdminCohorts`, `internshipService`, `paymentService`, `couponService`, `reminders/progress-reminders.js`).
- Remove full-collection fallback scan in `frontend/api/coupons/validate.js` (normalize `code_upper` field or key doc by code).
- Optimize `frontend/public/assets/concepts/` caching & split top monolithic files progressively (starting with `courseService.ts` and `AdminCourseEdit.tsx` only where safe).
- Estimate Firestore/Storage/Functions/Egress/AI costs across 1K / 10K / 50K / 100K users.
- Deliverables: `PERFORMANCE_AUDIT.md`, `FIREBASE_COST_ESTIMATION.md`.

### Phase 7 — Progressive Load Testing & 100K Capacity Plan
- Create k6 load test scripts covering Stages 1–8 (100 → 500 → 1K → 5K → 10K → 25K → 50K → 100K VUs) against staging/approved targets (never unapproved prod load).
- Document measured RPS, P50/P95/P99, error rate, and realistic 100K concurrency architecture/cost plan.
- Deliverables: `LOAD_TEST_REPORT.md`, `100K_CONCURRENT_USER_CAPACITY_PLAN.md`.

### Phase 8 — Technical & On-Page SEO + Accessibility
- Unify canonical domain (`https://www.kaizenq.in`), fix `SEOHead.tsx`, generate dynamic `sitemap.xml` from catalog, add valid `WebSite`, `BreadcrumbList`, and `Course` Schema.org JSON-LD (no fake ratings/reviews).
- Run Lighthouse & WCAG 2.2 AA accessibility audit; fix keyboard nav, contrast, labels, alt text.
- Deliverables: `SEO_AUDIT.md`, `SEO_IMPLEMENTATION_REPORT.md`, `ACCESSIBILITY_AUDIT.md`.

### Phase 9 — A/B Testing & Conversion Strategy
- Implement privacy-respecting deterministic experiment assignment framework (hashed `userId`/anonId + bucket, no variant flicker, consent gate) behind feature flags without changing live UX until approved.
- Deliverable: `AB_TESTING_STRATEGY.md`.

### Phase 10 — Monitoring, Disaster Recovery & Final Release Sign-Off
- Document structured logging, error monitoring, alerting, Firestore backup/PITR verification, proposed RTO/RPO targets, rollback playbook, and final readiness dashboard.
- Deliverables: `DISASTER_RECOVERY_PLAN.md`, `DEPLOYMENT_CHECKLIST.md`, `FINAL_PRODUCTION_READINESS_REPORT.md`.

---

## 5. Required Decisions / Approvals Before Proceeding

1. **Install dependencies (`npm ci`)?** Needed to run `typecheck`, `lint`, `vite build`, `tests/certificate.test.js`, and `npm audit` (requires network access outside the sandbox).
2. **Payment Architecture Confirmation:** Confirm we should build Firebase-native Razorpay endpoints in `frontend/api/payments/` (create-order, verify, webhook) and deprecate `backend-java`'s Supabase integration.
3. **Domain Canonical Choice:** Confirm `https://www.kaizenq.in` (with `www`) as the canonical domain for emails, sitemaps, and redirects.
4. **Cleanup of Stale Artifacts:** Confirm we may clean the 1,901 stale hashed bundles in `public/assets/` and consolidate duplicate `api/` and `vercel.json`.
5. **Staging / Load-Test Target:** Provide approved staging URL (and confirm Firebase Emulator availability) before running Phases 5–7 dynamic/load tests.
