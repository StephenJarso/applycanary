# Release Notes

## v0.4.0

**Opportunities engine, Kenyan & global programmes, Render-focused deployment.**

### Highlights since v0.3.0

- **Opportunities & Programmes:**
  - Dedicated public feeds for **Internships**, **Apprenticeships**, **Hackathons** (including a cash-prize tab, travel/cash badges, and monthly re-check emails), and **Volunteer / Speaking** routes.
  - Opportunity detail page, discovery engine, Statement of Purpose (SOP) generator, tailored resume PDF download, and daily scraping.
  - Database-backed curated programmes with inline admin editing, per-kind counts, closed-programme sorting, opening/closing reminder alerts (push + email fallback), and live `work.ke` internship integration.
- **Job Search & Application Pipeline:**
  - Experience-level and granular filters on the home feed, save/bookmark on Jobs and Discovery, and auto-submit preferences on Profile.
  - Format-preserving CV tailoring, private GitHub repo evidence, base resume viewer/download, PDF CID bullet sanitization, and learning-role tailoring that leads with shipped work.
  - Cover letter verification (`lettercheck`), time-limited company cooldowns, application outcome tracking, and follow-up date reminders.
  - Token-protected external cron poll endpoint, source silence alerts, and on-demand single-board polling.
- **Performance & Mobile:**
  - Per-page code splitting in the React/Vite frontend and GZip compression on SPA assets and JSON responses.
  - Responsive mobile layout, touch optimizations, and Capacitor Android/iOS shell.
- **Deployment:**
  - Standardized on **Render** (`render.yaml`, `docs/DEPLOY_RENDER.md`, `.github/workflows/keepalive.yml`); removed unused AWS ECS/Fargate, Oracle Cloud, and Fly.io hosting configs.

---

## v0.3.0

**Open signup, optional auth-disabled local mode, and alert gating.**

- Allow open signup without an invite code and drop the redundant change-email card.
- Serve the app without login when `AUTH_ENABLED` is disabled.
- Gate job alerts and digests on LLM-assessed scores.
- Personalize dashboard greeting and sidebar name; stop advertising HTTP Basic auth to avoid browser login popups; apply partial updates on `PUT /api/profile`.

---

## v0.2.0

**Desktop packaging, redesigned UI, and per-user LLM & email support.**

- Repackage as a desktop app with `pywebview` native window, app icon, `.deb` packaging, and Windows NSIS `.exe` installer.
- Adopt the `DESIGN.md` design system across Jobs, JobDetail, AI Interview Studio, Memory & Trends, Dashboard, and Auth screens.
- Production email verification, password reset, Resend email backend, and per-user LLM API key & job subscription preferences.
- CockroachDB vector memory timeline, role-driven discovery, and A4 architecture diagram.

---

## v0.1.0

**Initial public release.**

- FastAPI + React dashboard with APScheduler background polling across ATS boards and aggregators, three-layer deduplication, deterministic ATS compatibility rules, two-tier LLM scoring, anti-fabrication `truthcheck` CV tailoring, and AI Interview Studio.
- Multi-user authentication, per-user scoping, CockroachDB `VECTOR(1024)` semantic search, and test suite isolation.
