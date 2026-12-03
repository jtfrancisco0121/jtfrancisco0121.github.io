# Jan Terence Francisco — Portfolio

**Full-Stack Developer** · Go · TypeScript/React · Python/FastAPI · Rust · Java/Spring Boot

📧 jtfrancisco21@gmail.com · 🐙 [github.com/jtfrancisco0121](https://github.com/jtfrancisco0121) · 🌐 [Portfolio site](https://jtfrancisco0121.github.io/) · 📄 [Download CV (PDF)](assets/Jan-Terence-Francisco-CV.pdf)

I own systems end to end: I write the spec, build it across the backend, web and desktop, and put tests and release gates around it. Lately I ship production apps for small businesses and local government in the Philippines, and I build my own tooling for AI-assisted development.

**Highlights:** 300+ Playwright E2E tests gating releases (Koneksi) · ~800 Vitest & Playwright tests on an accounting system (TMBooks) · 1,000+ catalog items imported to a live store (Essento) · 4 languages in production (Go, TypeScript, Python, Rust)

---

## Active projects

### 🖥️ DCTerminalv2 — desktop workspace for Claude Code agents · [repo](https://github.com/jtfrancisco0121/DCTerminalv2)
`Rust` `Tauri 2` `React` `xterm.js` `TypeScript` `Shell`

A macOS and Windows terminal app for Claude Code. Its **Eagle-Eye** pipeline plans a change, waits for your approval, builds it in parallel git worktrees, reviews it, and opens PRs only after you approve.
- Tabs and split panes, a command palette, and per-tab "needs you" status with desktop and phone push notifications (ntfy, Pushover, webhook)
- Run panel showing stages, per-PR progress, CI checks, review gates, cost and timeline
- ClickUp integration: paste a ticket or epic link to start a run, then post results back to it
- A bundled Claude Code plugin with role skills (planner, developer, PR reviewer, codebase audit)
- Safety: a guard keeps agents inside their worktree, nothing is pushed without approval, and secrets stay in the OS keychain

<img src="assets/shots/dct-newrun.jpg" alt="DCTerminalv2 New run screen: folder picker, task description, ClickUp tickets, review on GitHub option, BMAD planning and role buttons" width="420">

*Second version of [DCTerminal](https://github.com/jtfrancisco0121/DCTerminal), a role-per-tab agent workspace with hand-offs and autopilot pipelines.*

### 📒 TMBooks — accounting system replacing Zoho Books · *private, client work (Torrecamps Marketing), in progress*
`TypeScript` `React` `Vite` `Fastify` `tRPC` `Drizzle` `PostgreSQL` `Railway`

TM's own books system: sales, purchases, stock, ledger and printing in one web app, built to replace Zoho Books.
- Every invoice posts a **balanced ledger journal** in the same database transaction; corrections are reversals only
- **BIR-exact VAT and EWT**: money in whole centavos, taxes computed on totals and rounded once; Sales Invoice printing on A4
- Zoho history, items and contacts imported under a **shared daily Zoho API budget**; opening balances matched to Zoho's trial balance
- An outbox worker copies invoices to Zoho during the switchover; nightly backups, alerts, and a staging copy that refuses Zoho credentials
- About 800 Vitest and Playwright tests behind a pre-push verify gate

### 📊 TMZohoBooksInteg — finance and operations system · *private, client work (Torrecamps Marketing)*
`Python` `FastAPI` `WeasyPrint` `openpyxl` `Docker` `PyInstaller`

Internal operations system built on the Zoho Books and Inventory APIs.
- A home screen that shows what needs attention today: overdue receivables, stock outs, bills due
- Invoices, bills and stock; Daily Sales; A/R aging; **PH BIR VAT/EWT** reporting; payroll posted as Zoho expenses
- Print layouts with calibration for pre-printed invoices, receipts and cheques; PDF and Excel export
- Runs on Docker/Railway and also as a Windows desktop launcher (PyInstaller)

### 🛍️ Essento — retail online shop · [essentoph.com](https://essentoph.com) · *live, standalone product (private repo)*
`Next.js 15` `TypeScript` `Drizzle` `PostgreSQL` `Playwright` `Railway`

Online shop for everyday supplies for Metro Manila shoppers. It is spec-driven: an approved PRD, architecture and UX spec, split into stories that each have to pass a single `npm run verify` gate. It is built with DCTerminalv2's plan → build → review pipeline.
- Catalog imported from a Zoho CSV export (1,000+ items) with row-level review, re-import and keyword category rules
- Checkout with a private order page; payment by COD or InstaPay QR with proof upload and staff verification
- Admin tools: bulk price changes, price history, margins, publish/unpublish and order status workflow
- Versioned policy pages, an email outbox, and automatic anonymization of personal data after the retention period

<img src="assets/shots/essento.jpg" alt="Essento storefront: search bar, category filters, headline 'Everyday essentials, delivered to your door' and category cards" width="720">

### 🧾 Resibo — invoice and receipt PDFs to a checked spreadsheet · [repo](https://github.com/jtfrancisco0121/ocr-receipts)
`Python` `FastAPI` `Claude API` `Pydantic` `openpyxl` `n8n` `Docker`

Bookkeepers still key Philippine invoices in by hand. Resibo reads a multi-page PDF with Claude, then Python checks every number and flags the rows a person should look at. The model reads; Python decides.
- Finds every document in a PDF (several per page, or one across pages) and returns one row each plus line items
- Schema-valid JSON through structured outputs; `Decimal` money rules for totals, 12% VAT, duplicates, TIN format and dates mark each row OK, REVIEW or ERROR
- 100% of fields correct on an 8-document eval set, about $0.01 a page; a daily budget cap and per-IP limits keep the public demo cheap
- Web page, HTTP API, CLI and an n8n workflow that turns Google Drive uploads into Google Sheet rows

<img src="assets/shots/resibo.jpg" alt="Resibo results for an 8-document sample: 6 rows OK and 2 ERROR, one for a total that does not add up and one for a duplicate invoice number" width="720">

---

## Professional work

### Koneksi Inc. — Fullstack Developer *(Oct 2025 – Oct 2026)*
Owned **DATARK** end to end across a Go backend and TypeScript web and desktop apps.
- **File Disaster Recovery & Compliance:** scoring engine, control matrix, audit ledger, Korean PDF reports, Org Admin dashboard, on-demand recovery testing, retention, and file preview
- **Notification system** on Asynq/AsynqMon with delivery separated by role, plus role-based onboarding
- Storage reliability: S3 gateway and credentials redesign; realtime-backup recovery (CID correctness, retry/backoff, resumable downloads)
- **300+ Playwright desktop E2E tests** in CI as a release gate; promo/billing and timezone fixes; JWT/service-account APIs, OpenAPI

### Torrecamps Marketing — Software Consultant *(May 2026 – present)*
Run TMZohoBooksInteg in production on Railway and now building TMBooks to replace Zoho Books (see above); from May to Oct 2026 this ran alongside the Koneksi role. Wrote specs and agent handoffs for AI-assisted delivery, with human review before every merge.

### Philtech Inc. — Software Engineer I *(Sept 2024 – Oct 2025)*
Resolved production incidents with ESL, scales, SignShop and POS systems (tracked in ServiceNow); automated tag forecasting (Java 17) and ESL monitoring that catches stuck HOST→Aperion batches; built a Python queue/wait-time dashboard.

---

## Skills

| | Tools | Used in |
|---|---|---|
| **Frontend** | TypeScript, React, Next.js, Tailwind, xterm.js | Essento, TMBooks, DCTerminalv2, DATARK web |
| **Backend** | Go, Python/FastAPI, Java/Spring Boot, Rust (Tauri), JWT, OpenAPI, Asynq | DATARK (Go, Asynq), TMBooks (Fastify, tRPC), TMZohoBooksInteg (FastAPI), DCTerminalv2 (Rust), Philtech (Java 17) |
| **Data** | PostgreSQL, SQLite, SQL Server, IBM DB2, MySQL, S3, IPFS | PostgreSQL in Essento and TMBooks; S3 in DATARK |
| **Desktop** | Tauri 2, Electron, PyInstaller | DCTerminalv2, DATARK desktop, TMZohoBooksInteg launcher |
| **Integrations** | Zoho Books/Inventory, Auth.js, OAuth, Web Push, ClickUp, Claude API, n8n | TMZohoBooksInteg, TMBooks, DCTerminalv2, Resibo |
| **Delivery** | Docker, Railway, GitHub Actions, Playwright, Vitest, pytest | 300+ E2E at Koneksi; ~800 tests on TMBooks; Railway for Torrecamps apps |
| **AI-assisted engineering** | Claude Code, Cursor, spec-to-code loops, agent handoffs, review gates | DCTerminalv2, Essento, Torrecamps delivery |

## Certifications
**Claude Certified Developer – Foundations**, Anthropic (issued Nov 2026, valid until Nov 2027) · [verify on Credly](https://www.credly.com/badges/7d83b3b6-f089-4878-b3e2-d27658593a68)

## Education
**BS Information Technology — Mobile and Internet Technologies**, Asia Pacific College (2019–2024)

---
<sub>Private repos are client or personal work; I can walk through the code on request.</sub>
