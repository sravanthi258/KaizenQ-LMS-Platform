# KaizenQ — Initial SEO Audit (Phase 1)

> **Audit Date:** 2026-12-27  
> **Scope:** Complete codebase discovery of SEO, indexing, metadata, structured data, rendering, URL hygiene, media assets, and privacy boundaries.  
> **Constraint:** Firebase backend (`kaizenq-9f2a1`) preserved as source of truth; zero application code, routes, or educational content modified in Phase 1.

---

## 1. Executive Summary

KaizenQ has a solid foundation (`react-helmet-async`, semantic `<H1>` coverage, zero `<img>` tags missing `alt` attributes, `Organization`/`Person`/`Course` schema helpers, and a real 83-course storefront catalog in `frontend/public/courses-json/`). However, **critical technical SEO bugs are currently preventing Google from accurately indexing and ranking the platform**:

| Metric | Current State | Status |
| :--- | :--- | :---: |
| Published storefront courses (`frontend/public/courses-json/index.json`) | **83 published** (0 deleted) | — |
| Courses present in `frontend/public/sitemap.xml` | **8 of 83** (**90.4% missing!**) | FAIL |
| Dead URLs in `sitemap.xml` (`/pricing`, `/talent`) | **2 soft-404 URLs** | FAIL |
| Canonical URL component (`SEOHead.tsx:25`) | **Broken** (ignores `canonicalUrl` prop) | FAIL |
| Static HTML vs JS rendering | Empty SPA shell `<div id="root"></div>` with homepage meta/canonical baked into all routes | FAIL |
| `noindex` on private/auth/404 pages | Missing on `AuthLayout`, `DashboardLayout`, `Profile`, `SettingsPage`, `NotFound`, most admin pages | FAIL |
| Structured data quality | Duplicate `Organization`/`Person` schemas; `Course` uses internal `id` instead of `slug`; missing `WebSite` & `BreadcrumbList` | FAIL |
| `<img>` tags missing `alt` attribute (`.tsx` scan) | **0 missing** | PASS |
| Lighthouse SEO / Performance / LCP / INP / CLS | Pending build + Lighthouse run (`node_modules` not installed yet) | NOT TESTED |
| Google Search Console / GA4 verification | Not configured in codebase (requires owner tokens) | BLOCKED |

---

## 2. Complete Route Classification

### 2.1 Public Marketing Pages (Should be Indexed)
| Route | Component | Has `<SEOHead>` | Has `<h1>` | Current Indexing Risk |
| :--- | :--- | :---: | :---: | :--- |
| `/` | `LandingPage` | Yes | Yes | Duplicate `Organization`/`Person` schema (both in `index.html` & React) |
| `/courses` | `CoursesList` | Yes | Yes | Canonical bug; client-rendered catalog |
| `/lms` | `LmsHub` | Yes | Yes | Canonical bug |
| `/careers` | `CareersPage` | Yes | Yes | Duplicate `Organization`/`Person` schema; multiple route aliases |
| `/careers/:slug` | `CareersPage` | Yes (shared!) | Yes | **Duplicate title/description/canonical** across all internship slugs |
| `/quantum-lab` | `QuantumLab` | Yes | Yes | Canonical bug |
| `/quantum-lab/3d` | `QuantumLab3DView` | Yes | Yes | Canonical bug (WebGL page — add rich fallback text) |
| `/text-courses/demo` | `TextCourseViewerPage` | **No** | Yes | Inherits homepage title/canonical |
| `/about` | `AboutPage` (`LegalPages.tsx`) | **No** | Yes | Inherits homepage title/canonical |
| `/contact` | `ContactPage` (`LegalPages.tsx`) | **No** | Yes | Inherits homepage title/canonical |
| `/privacy` | `PrivacyPage` (`LegalPages.tsx`) | **No** | Yes | Inherits homepage title/canonical |
| `/terms` | `TermsPage` (`LegalPages.tsx`) | **No** | Yes | Inherits homepage title/canonical |
| `/refunds` | `RefundsPage` (`LegalPages.tsx`) | **No** | Yes | Inherits homepage title/canonical |

### 2.2 Course Landing Pages (High-Value Organic Targets — Should be Indexed)
| Route Pattern | Component | Count | Has `<SEOHead>` | Current Issues |
| :--- | :--- | ---: | :---: | :--- |
| `/course/:slug` | `CourseView` | 83 published | Yes | Canonical bug; `CourseSchema` uses `activeCourseData.id` instead of `slug`; missing 75 courses from sitemap; client-rendered only |
| `/courses/:slug` | `CourseView` | 83 aliases | Yes | **Duplicate URL** of `/course/:slug` (no 301 redirect or canonical consolidation!) |

### 2.3 Blog / Educational Resource Pages
- **Not implemented** as a dedicated blog/articles module. (Per prompt rules: we will propose a separate phased content hub plan in `CONTENT_SEO_STRATEGY.md` rather than building an unnecessary CMS.)

### 2.4 Utility / Credential Pages (Evaluate Indexability)
| Route | Component | Has `<SEOHead>` | Recommended Directive |
| :--- | :--- | :---: | :--- |
| `/verify-certificate` | `VerifyCertificate` | **No** | `index, follow` (public trust/utility page) with unique metadata |
| `/verify-certificate/:verificationId` | `VerifyCertificate` | **No** | `noindex, nofollow` (contains individual student credential lookup) |
| `/portfolio/:handleOrId` | `PublicPortfolio` | **No** | Index only if `isPublished === true`; add dynamic metadata (`showEmail` already respected) |
| `*` (404) | `NotFound` | **No** | `noindex, nofollow` (currently soft-404 HTTP 200 with homepage metadata!) |

### 2.5 Authentication Pages (MUST Be `noindex`)
- `/auth/login`, `/auth/register`, `/auth/signup`, `/auth/student-signup`, `/auth/forgot-password`, `/auth/verify-email` (`AuthLayout`) + aliases (`/login`, `/signup`, `/register`, `/student-login`, `/student/login`, `/student-signup`, `/student/signup`)
- `/unauthorized` (`Unauthorized`)
- **Current Issue:** `AuthLayout` renders `<SEOHead>` **without `noindex={true}`**.

### 2.6 Student Dashboard Pages (MUST Be `noindex` + Auth-Protected)
- `/dashboard`, `/dashboard/practice-lab`, `/dashboard/courses`, `/dashboard/course/:slug`, `/dashboard/text-courses/:courseId?` (`DashboardLayout`)
- `/profile` (`Profile`), `/settings` (`SettingsPage`)
- **Current Issue:** `DashboardLayout`, `Profile`, and `SettingsPage` render `<SEOHead>` **without `noindex={true}`**.

### 2.7 Admin & Instructor Dashboard Pages (MUST Be `noindex` + Auth-Protected)
- All `/admin/*` routes (`DashboardLayout`, `AdminContentStudio`, `AdminInternshipStudio`)
- **Current Issue:** Only `AdminInternshipStudio.tsx` passes `noindex={true}`; `AdminCohorts.tsx` and `DashboardLayout.tsx` do not.

---

## 3. Prioritized SEO Issues (Severity, Impact & Recommended Fix)

| ID | Severity | Issue | Exact Location | SEO Impact | Recommended Fix |
| :--- | :---: | :--- | :--- | :--- | :--- |
| SEO-01 | **CRITICAL** | `canonicalUrl` prop completely ignored due to operator precedence bug (`\|\|` before `?:`) | `frontend/src/components/seo/SEOHead.tsx:25` | Every page outputs `window.location.href` (including `?query`, `#hash`, tracking params) as canonical → duplicate indexing & split authority | Fix to `const url = canonicalUrl \|\| (typeof window !== 'undefined' ? `${window.location.origin}${window.location.pathname}` : 'https://www.kaizenq.in/');` |
| SEO-02 | **CRITICAL** | **75 of 83 published courses (90.4%) missing from `sitemap.xml`**, plus 2 dead URLs (`/pricing`, `/talent`) and diverged root `public/sitemap.xml` | `frontend/public/sitemap.xml`, `public/sitemap.xml`, `frontend/public/courses-json/index.json` | Google misses 90% of course landing pages; wastes crawl budget on 404 URLs | Build automated sitemap generator reading the 83 published courses + real public routes; remove `/pricing`, `/talent`, `/internships` alias; sync/clean root `public/` |
| SEO-03 | **CRITICAL** | SPA empty HTML shell + static homepage canonical/OG tags + HTTP 200 soft-404s | `frontend/index.html`, `vercel.json`, `frontend/public/_redirects` | Crawlers/social scrapers without JS see homepage title/description/canonical on every URL; 404 pages appear indexable | Plan lightweight build-time prerendering or Vercel Edge HTML meta injection for key public routes + courses; remove static `<link rel="canonical">` from `index.html` or replace per-route |
| SEO-04 | **HIGH** | Missing `<SEOHead>` on legal pages, `VerifyCertificate`, `PublicPortfolio`, `TextCourseViewerPage`, and `NotFound` | `LegalPages.tsx`, `VerifyCertificate.tsx`, `PublicPortfolio.tsx`, `NotFound.tsx` | All inherit homepage title, description, and canonical (duplicate metadata) | Add unique `<SEOHead>` to each; add `noindex={true}` to `NotFound` and `/verify-certificate/:id` |
| SEO-05 | **HIGH** | Missing `noindex` on auth, student, and admin layouts | `AuthLayout.tsx`, `DashboardLayout.tsx`, `Profile.tsx`, `SettingsPage.tsx`, `AdminCohorts.tsx`, `Unauthorized.tsx` | Auth/account pages risk accidental indexing if linked | Pass `noindex={true}` to all private/auth layouts and routes |
| SEO-06 | **HIGH** | Duplicate URL routes (`/course/:slug` vs `/courses/:slug`; `/careers` vs `/internships` vs `/career` vs `/jobs`) | `frontend/src/routes/index.tsx` | Splits ranking signals across duplicate URLs | Choose single canonical pattern (`/course/:slug` and `/careers`) and redirect aliases (301/replace) + enforce canonical tag |
| SEO-07 | **HIGH** | `CourseSchema` uses internal `id` instead of canonical `slug`, omits valid `offers`/`hasCourseInstance`/`BreadcrumbList` | `frontend/src/pages/courses/CourseView.tsx:726`, `StructuredData.tsx` | Mismatched schema URL vs page URL; weaker rich-result clarity | Pass `slug` URL, add `BreadcrumbList`, `WebSite`, and real `offers` (`price`, `priceCurrency: 'INR'`) from visible data — no fake ratings/reviews |
| SEO-08 | **HIGH** | Duplicate `Organization` and `Person` JSON-LD across `index.html`, `LandingPage.tsx`, and `CareersPage.tsx` | `frontend/index.html`, `LandingPage.tsx:139-140`, `CareersPage.tsx:165-166` | Conflicting/duplicated entity nodes in Google's Knowledge Graph parser | Keep single authoritative `Organization` + `WebSite` graph in `index.html` (or root) and avoid duplicating on child pages |
| SEO-09 | **MEDIUM** | Dynamic internship detail pages (`/careers/:slug`) share static metadata | `frontend/src/pages/careers/CareersPage.tsx:160` | Duplicate titles/descriptions across career track URLs | Update `<SEOHead>` dynamically when a specific internship slug is selected |
| SEO-10 | **MEDIUM** | Splash screen minimum 900ms hold (`#kq-splash`) delays real content paint / LCP | `frontend/index.html:142-154`, `frontend/src/App.tsx:18-29` | Hurts Core Web Vitals (LCP ≥ 900ms artificial floor) and user perceived speed | Reduce/eliminate blocking splash overlay on public SEO landing routes (or dismiss immediately on mount) |
| SEO-11 | **MEDIUM** | Oversized static media & course JSON payloads | `track_software_engineering.png` (1.09 MB), `track_cloud_architecture.png` (1.00 MB), `assets/images/*.png` (500–814 KB duplicates of `.webp`), `react-js-complete-course.json` (1.64 MB) | Slow LCP/data transfer on mobile 4G networks (India primary audience) | Convert PNGs to WebP/AVIF, drop unreferenced duplicate PNGs, split/compress course metadata vs full lesson body |
| SEO-12 | **MEDIUM** | Brand spelling & domain inconsistency (`Kaizen Q` vs `KaizenQ`; `kaizenq.in` vs `www.kaizenq.in`) | `index.html`, `CourseView.tsx`, `StructuredData.tsx`, `frontend/api/email/*` | Diluted brand entity & split canonical domain | Standardize on `KaizenQ` and `https://www.kaizenq.in` across metadata, emails, sitemap, and redirects |
| SEO-13 | **LOW** | `robots.txt` missing private path hints (`/profile`, `/settings`, `/api/`) & diverged root `public/robots.txt` | `frontend/public/robots.txt`, `public/robots.txt` | Minor crawl-budget leakage & repo confusion | Consolidate single `robots.txt` and add `Disallow` for `/profile`, `/settings`, `/api/` |
| SEO-14 | **LOW** | Favicon uses external Cloudinary PNG; missing `apple-touch-icon` and `manifest.webmanifest` | `frontend/index.html:6` | External DNS latency for favicon; missing mobile home-screen identity | Reference local `/favicon.svg` + PNG fallback + `apple-touch-icon` |
| SEO-15 | **LOW** | Unnecessary `meta name="keywords"` tags | `index.html:10`, `SEOHead.tsx:21` | Ignored by Google since 2009; exposes keyword strategy | Remove or keep minimal/clean |

---

## 4. What Is Already Done Well (Preserve)
- All 35+ checked pages include an `<h1>` heading (zero pages missing `<h1>` in scan).
- **0 `<img>` tags missing `alt` attributes** across all `.tsx` files in `frontend/src/`.
- `robots.txt` already disallows `/admin/`, `/dashboard/`, `/auth/`, `/live-classroom/`, `/student/`.
- Google Fonts load asynchronously with `display=swap` and `<link rel="preconnect">`.
- `vercel.json` serves proper security headers (`HSTS`, `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`) and immutable 1-year caching for `/assets/*`.
- `vite.config.ts` already splits vendor bundles cleanly (React core, Firebase subpackages, Mermaid, KaTeX, highlight.js, markdown, sql.js).
- Zero fake `AggregateRating` or fake reviews found in existing structured data.

---

## 5. Recommended Phase-by-Phase SEO Implementation Plan

- **Phase 2 (Baseline Measurement):** Run `vite build` + Lighthouse audits on `/`, `/courses`, `/course/linux-systems-administration-mastery`, `/careers`, `/quantum-lab` (requires `npm ci` first). Create `CORE_WEB_VITALS_REPORT.md` baseline.
- **Phase 3 (Technical SEO Fixes):** Fix `SEOHead.tsx` canonical bug, add unique `<SEOHead>` to legal/utility/404 pages, add `noindex={true}` to auth/student/admin/404 routes, unify brand & domain (`KaizenQ`, `https://www.kaizenq.in`), fix dynamic `/careers/:slug` metadata, fix local favicon.
- **Phase 4 (Sitemap, Robots & Redirects):** Create automated sitemap generator script covering all **83 published courses** + valid public routes; remove dead `/pricing` & `/talent`; consolidate `robots.txt`; add canonical redirect/alias strategy.
- **Phase 5 (Keyword Research & Course/Page SEO):** Write `KEYWORD_RESEARCH.md`, `KEYWORD_CLUSTER_STRATEGY.md`, `COURSE_PAGE_SEO_STRATEGY.md`, `ON_PAGE_SEO_REPORT.md` targeting India tech learners without inventing search volumes. Optimize course landing page metadata & FAQs using real Firestore/JSON data only.
- **Phase 6 (Structured Data):** Deduplicate `Organization`/`Person`, add `WebSite` + `BreadcrumbList`, fix `Course` URL (use `slug`) & real INR `offers`.
- **Phase 7 (JS Rendering & Core Web Vitals):** Remove 900ms blocking splash delay on public routes, optimize 1 MB career PNGs & duplicate image assets, evaluate build-time prerendering / edge meta injection for crawlers.
- **Phase 8 (Internal Linking & Content SEO):** Strengthen cross-course/career/hub internal links + propose non-invasive Content Hub roadmap.
- **Phase 9 (Search Console & GA4):** Provide exact DNS/HTML verification, sitemap submission, URL inspection, and GA4 organic funnel event setup instructions (no fabricated tokens).
- **Phase 10 (Automated SEO Test Suite & Final Report):** Add repeatable automated SEO validator (`scripts/seo-audit.mjs`) checking titles, descriptions, canonicals, sitemap URLs, robots, headings, alts, structured data, and broken links.

---

## 6. Confirmations Needed Before Proceeding to Phase 2–4
1. **Canonical Domain:** Confirm `https://www.kaizenq.in` (with `www`).
2. **Duplicate Course URL Choice:** Confirm `/course/:slug` as the canonical course URL (redirecting `/courses/:slug` → `/course/:slug`), since existing `sitemap.xml` and `CourseView` already use `/course/:slug`.
3. **Install Dependencies (`npm ci`)?** Needed to run `vite build` and Lighthouse baseline scores in Phase 2.
4. **Proceed with Phase 3 & 4 code fixes now?** (Low-risk, non-breaking SEO metadata, `noindex`, `SEOHead` bugfix, automated 83-course `sitemap.xml`, and `robots.txt`.)
