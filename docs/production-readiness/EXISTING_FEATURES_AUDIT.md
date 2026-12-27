# KaizenQ — Existing Features Audit (Phase 1)

> **Audit Date:** 2026-12-27  
> **Scope:** Inventory of all user-facing and admin LMS features observed in routes, pages, components, services, and APIs.  
> **Content Protection Rule:** Zero existing educational content, courses, modules, lessons, IDs, or progress logic were modified.

---

## 1. Public & Marketing Routes

| Route | Component | Status | Notes |
| :--- | :--- | :--- | :--- |
| `/` | `LandingPage` | PRESENT (not runtime-tested) | Lazy-loaded, inline splash screen in `frontend/index.html` |
| `/courses` | `CoursesList` | PRESENT | Catalog of 12 courses in `data/courses/index.json` + Firestore/Storage sync |
| `/course/:slug`, `/courses/:slug` | `CourseView` | PRESENT | Course overview, syllabus, enrollment/checkout trigger |
| `/lms` | `LmsHub` | PRESENT | LMS overview hub |
| `/careers`, `/careers/:slug`, `/internships/*` | `CareersPage` | PRESENT | Virtual/hybrid internship listings & applications |
| `/verify-certificate`, `/verify-certificate/:verificationId` | `VerifyCertificate` | PRESENT | QR/ID verification via `/api/certificates/verify` + Firestore query |
| `/portfolio/:handleOrId` | `PublicPortfolio` | PRESENT | Standalone public student portfolio (no main navbar/footer), honors `showEmail` privacy |
| `/quantum-lab`, `/quantum-lab/3d` | `QuantumLab`, `QuantumLab3DView` | PRESENT | Three.js/R3F 3D Bloch sphere & 5-qubit simulator (note: `quantumEngine.test.mjs` fails under Node v22.5.1 due to `.ts` extension) |
| `/text-courses/demo` | `TextCourseViewerPage` | PRESENT | Markdown text-based courses rendered with `markdown-it` + `DOMPurify` |
| `/about`, `/contact`, `/privacy`, `/terms`, `/refunds` | `LegalPages` | PRESENT | Verified routed by `platform-smoke.test.mjs` |
| `/unauthorized`, `*` | `Unauthorized`, `NotFound` | PRESENT | Fallback error/404 pages |

> **Sitemap vs Router Mismatch:** `frontend/public/sitemap.xml` lists `/pricing` and `/talent`, neither of which exists in `frontend/src/routes/index.tsx` (they will hit `NotFound` 404). Meanwhile, 4 of 12 courses (`javascript`, `nodejs`, `data-structures-and-algorithms`, `web-development`) are missing from `sitemap.xml`.

---

## 2. Authentication & Account Routes

| Route | Component | Status | Notes |
| :--- | :--- | :--- | :--- |
| `/auth/login` (+ aliases `/login`, `/student-login`, `/student/login`) | `Login` | PRESENT | Email/Password + GitHub OAuth |
| `/auth/signup`, `/auth/student-signup` (+ aliases) | `StudentSignup` | PRESENT | Student registration flow |
| `/auth/register` (+ alias `/register`) | `Register` | PRESENT | General registration |
| `/auth/forgot-password` | `ForgotPassword` | PRESENT | Firebase `sendPasswordResetEmail` with backend email fallback |
| `/auth/verify-email` | `VerifyEmail` | PRESENT | Email verification screen |
| `/profile` | `Profile` (`ProtectedRoute`) | PRESENT | Standalone full-page profile editor |
| `/settings` | `SettingsPage` (`ProtectedRoute`) | PRESENT | Includes "Export My Data" privacy download (verified by smoke test) |

---

## 3. Student Protected LMS Features (`StudentRoute`)

| Feature / Route | Key Files | Status | Notes |
| :--- | :--- | :--- | :--- |
| Student Dashboard (`/dashboard`) | `Dashboard.tsx` (1,428 lines) | PRESENT | Real-time enrolled/progress listeners (recently fixed in PRs #101–#103), XP, streaks, Quantum Lab tab |
| Course Player (`/dashboard/course/:slug`) | `CourseView.tsx`, `CoursePlayerModal.tsx` (3,357 lines), `LessonViewer.tsx` (1,689 lines) | PRESENT | Video/text/code lessons, Mermaid diagrams (`securityLevel: 'strict'`), completion tracking |
| Practice Lab & IDE (`/dashboard/practice-lab`) | `PracticeLabPage.tsx`, `ProfessionalIDE.tsx` (3,360 lines), `PracticeSandbox.tsx` (1,478 lines), `PracticeLab.tsx` (1,453 lines) | PRESENT | Monaco editor, JS `new Function` runner, Judge0/Piston/Wandbox remote compilation, `sql.js` |
| Text Courses (`/dashboard/text-courses/:courseId?`) | `TextCourseViewerPage.tsx`, `TextCourseMarkdown.tsx` | PRESENT | DOMPurify-sanitized Markdown + Mermaid + highlight.js |
| AI Tutor | `AIAssistantPanel.tsx` (1,466 lines), `aiTutorService.ts`, `ai-python/rag_tutor.py` | PRESENT | RAG tutoring over `ragChunks` (768-dim vector), Tenglish/English modes, daily quota & cache |
| Assessments & Quizzes | `quizService.ts`, `quizEngine.ts`, `quizTrackingService.ts`, `assessmentQuestions.ts` | PRESENT | Client-scored quizzes stored in `quizAttempts` |
| XP, Achievements & Leaderboard | `achievementService.ts` | PRESENT | XP logs/claims/leaderboard in Firestore (currently client-writable — security finding) |
| Certificates | `CertificatePreviewModal.tsx`, `frontend/api/certificates/*` | PRESENT | Transactional `KQ-YYYY-XXXX`, Google Slides PDF export, QR verification, Brevo/Resend email |
| Portfolio Builder | `PortfolioBuilder.tsx` (1,623 lines) | PRESENT | GitHub repo connect (`repo` scope), public handle publishing, `showEmail` toggle |
| Payments & Coupons | `paymentService.ts`, `couponService.ts`, `frontend/api/coupons/validate.js` | PRESENT (degraded verification) | Razorpay Checkout wired; backend `/payments/create-order` & `/payments/verify` depend on `VITE_API_URL` (Java backend currently still uses Supabase) |
| Notifications & Reminders | `notificationService.ts`, `webNotificationService.ts`, `frontend/api/email/enrollment-confirmation.js`, `frontend/api/reminders/progress-reminders.js` | PRESENT | In-app + push + email queue + daily cron reminders |

---

## 4. Admin & Instructor Features (`AdminRoute`)

| Route | Component | Access | Notes |
| :--- | :--- | :--- | :--- |
| `/admin/dashboard` | `AdminDashboard` | Admin + Instructor | Analytics (`site_analytics_daily`), UI copy still says "Supabase" |
| `/admin/courses`, `create`, `:id/edit`, `:courseId`, `bulk-import` | `Courses`, `AdminCourseCreate`, `AdminCourseEdit` (3,087 lines), `AdminCourseDetails` (1,884 lines), `AdminBulkImport` | Admin + Instructor | Full CRUD + bulk import + AI course generation |
| `/admin/text-courses` | `AdminTextCourses` | Admin + Instructor | Markdown course authoring + image upload to Firebase Storage |
| `/admin/content`, `/admin/course-content/:courseId?` | `AdminContentManagement` (1,523 lines), `AdminContentStudio` (2,012 lines) | Admin + Instructor | Full-screen distraction-free content studio |
| `/admin/students`, `/admin/users`, `/admin/users/:id`, `/admin/cohorts` | `AdminStudents`, `AdminUsers`, `AdminUserProfile`, `AdminCohorts` | Admin + Instructor | Unbounded `onSnapshot`/`getDocs` on `profiles` and `cohorts` |
| `/admin/internships`, `new`, `edit/:id` (+ `/admin/careers`) | `AdminInternships` (2,690 lines), `AdminInternshipStudio` | Admin + Instructor | Internship postings, applications, enrollments |
| `/admin/coupons` | `AdminCoupons` | Admin only | Coupon CRUD (validated by Firestore rules) |
| `/admin/transactions` | `AdminTransactions` | Admin + Instructor | Reads server-written `payments` (unbounded query) |
| `/admin/enrollments` | `AdminEnrollments` | Admin only | Real-time `onSnapshot` on entire `enrollments` & `admin_notifications` collections |
| `/admin/assessments` | `AdminAssessments` | Admin + Instructor | Unbounded scans of `courseFollowers` & `enrollments` |
| `/admin/tutor-usage` | `AdminTutorUsage` | Admin + Instructor | Reads `tutorUsage` (today) & top 20 `tutorCache` |

---

## 5. Course Catalog Inventory (`data/courses/index.json`)

12 courses verified in `data/courses/index.json` (plus 1,456 concept SVGs under `frontend/public/assets/concepts/`):
1. `linux-systems-administration-mastery` — ₹399 (`all_levels`)
2. `git-github-mastery` — ₹199 (`all_levels`)
3. `database-management-system` — ₹299 (`all_levels`)
4. `kubernetes-complete-course-beginner-to-advanced` — ₹499 (`all_levels`)
5. `react-js-complete-course` — ₹299 (`all_levels`)
6. `c-programming` — ₹199 (`all_levels`)
7. `python-through-oops` — ₹299 (`all_levels`)
8. `java-through-oops` — ₹299 (`all_levels`)
9. `javascript` — ₹0 (`all_levels`)
10. `nodejs` — ₹0 (`intermediate`)
11. `data-structures-and-algorithms` — ₹0 (`intermediate`)
12. `web-development` — ₹299 (`beginner`)

---

## 6. Features Missing or Incomplete for Enterprise Production

- **Server-side payment verification & Razorpay webhook on Firebase** (no Firebase-backed `/payments/create-order`, `/payments/verify`, or `/payments/webhook` exists; Java backend still targets Supabase).
- **Automated unit/integration/E2E test coverage** across services, components, auth, and user journeys (currently only 3 frontend test files + 1 root test file + 4 Python test files).
- **A/B testing & conversion experimentation framework** (none present).
- **Centralized observability** (no Sentry/OpenTelemetry/structured frontend error reporting/alerting configured).
- **Distributed rate limiting** (in-memory per-process deques only in `ai-python` and `backend-python-assist`).
- **Firestore Emulator Suite & rules unit tests** (not configured in `firebase.json`).
