<div align="center">

<img src="assets/logo.svg" alt="BizMind logo" width="112" />

# BizMind

### Business decision intelligence and CRM for Indian SMEs

*Tally records the business. BizMind reads it: what changed, why it likely changed,<br/>what it means for cash, and what to do today.*

![Status](https://img.shields.io/badge/status-live%20at%20bizmind.online-047857)
![Type](https://img.shields.io/badge/type-multi--tenant%20SaaS-025b41)
![Source](https://img.shields.io/badge/source-private%20%2F%20proprietary-475c54)
![Repo](https://img.shields.io/badge/this%20repo-documentation%20only-b7791f)

**[Overview](#overview)** · **[Problem](#the-problem)** · **[Features](#features)** · **[Screenshots](#screenshots)** · **[Architecture](#architecture)** · **[Tech stack](#tech-stack)** · **[My contributions](#my-contributions)** · **[Roadmap](#roadmap)**

</div>

> [!IMPORTANT]
> **This is a showcase repository.** It contains documentation, diagrams and
> screenshots only. BizMind's source code is proprietary and lives in a private
> repository. See the [copyright notice](#copyright-notice).

<p align="center">
  <img src="assets/screenshots/01-landing.jpg" alt="BizMind landing page" width="100%" />
</p>

---

## Overview

**BizMind** is a multi-tenant SaaS platform for small and mid-sized Indian manufacturers and
distributors, most of which keep their books in **Tally**. It reads a company's books and turns
them into explained analytics, forecasts, decisions and day-to-day sales and collections
workflows. It is **live at [bizmind.online](https://bizmind.online)**, deployed on AWS.

The product was called *BizzMind* while it was being built, which is why this repository keeps
that name. It is now **BizMind**, with a new logo and an emerald-and-gold look.

The product has four parts that share one API:

| Client | What it is |
| --- | --- |
| **Web app** | The main product: analytics, intelligence, CRM, collections and the dealer–distributor CRM, in two workspaces (*Insights* and *Sales*) with a section-tab bar on every screen |
| **Mobile app** | A Flutter client for Android and iOS, aimed at field salespeople; it computes nothing itself and shows what the server says |
| **WhatsApp extension** | A Chrome extension (prototype) that shows the customer's account beside a WhatsApp Web chat |
| **Public pages** | The website with demo booking, and pages a customer or distributor opens from a link with no login: a statement with a UPI link, a quote to accept, an approval link |

BizMind is built around a few rules:

- **Every number comes from the database.** No figure is hard-coded in the UI.
- **Every prediction states its method.** Forecasts carry their backtested error. Risk scores
  list their inputs. Root-cause output is phrased as *contributing factors*, never as proven
  causes.
- **The assistant explains numbers; it never queries data.** A question selects one of a fixed
  set of read-only analytics tools, or the assistant declines it. A live language model may
  reword an answer, but any wording that contains a number not already in the result is
  thrown away.
- **When something isn't built, the product says so** instead of showing placeholder numbers.

## The problem

Indian SMEs run on Tally, spreadsheets and WhatsApp:

- **The books record transactions but don't explain them.** An owner can see that sales fell.
  They can't easily see which customers, products or regions caused it, whether it will
  continue, or what it means for cash in the coming weeks.
- **Collections are manual.** Someone has to work out who is overdue, send reminders,
  remember who promised to pay, and handle disputed bills, usually over personal WhatsApp.
- **Sales through distributors runs on spreadsheets.** A manufacturer that sells through
  distributors to dealers has to handle dealer quotes, distributor approvals, monthly
  projections and the factory's production plan. That happens across Excel, email and phone
  calls, with no single view.
- **Field teams have no simple daily tool**, so managers lack visibility into visits, orders
  and follow-ups.

BizMind reads the books a company already keeps. It explains them, predicts what comes next,
and runs the sales, collections and planning workflows on top.

## Features

A summary is below. **[The full feature catalogue](docs/FEATURES.md)** lists every module, and
marks what is complete and what is still in progress.

<table>
<tr>
<td width="50%" valign="top">

**📊 Analytics & dashboards**
- KPI overview with period comparison and drill-down
- Sales, customer, inventory and finance analytics; gap analysis
- Customer 360, a single view of one account
- Dashboard suite: Day, Item, Payment, Gross-profit, Snapshot and Trend views
- **Map View**: an interactive globe drilling down to Indian states and districts, plus sales territories
- Customer movement, cohort matrix, multi-dimensional targets

</td>
<td width="50%" valign="top">

**🧠 Intelligence & decisions**
- Sales forecasting (Holt-Winters) with a seasonal-naive baseline and backtested error
- Customer-decline and stock-out risk, anomaly detection, root-cause analysis
- 13-week cash-flow view as a range, based on each customer's payment history
- Liquidity ratios with the source of every figure
- **Decision Center**, **What-if simulator**, tasks & alerts, outcome tracking
- **Ask BizMind**: plain-language questions answered from an allow-list of analytics tools, worded by a live model whose every number is checked

</td>
</tr>
<tr>
<td valign="top">

**💰 Collections (receivables)**
- Follow-up templates, rules and a WhatsApp queue
- Public statement page with a UPI payment link
- Customers can reply: *paid* / *will pay by* / *bill is wrong*
- Promise-to-pay tracking, dispute register, credit-control approvals
- "Did the money follow the message?" chase-effectiveness view

</td>
<td valign="top">

**🤝 CRM**
- Leads and a drag-and-drop pipeline board
- Enquiry forms (link, QR code, website)
- Quotations with GST worked out
- Sales orders that can be spoken in Hindi, Hinglish or English
- Customer records, tags, custom fields, timeline, tickets, tasks, notifications
- Automation rules, email from the company's own mail server, visit plans and check-in, meeting notes

</td>
</tr>
<tr>
<td valign="top">

**🏭 Dealer–distributor CRM**
- For manufacturers that sell only through distributors
- Dealers and distributors with KYC and GST checks; lead → dealer conversion
- Versioned price lists and a branded dealer price-list PDF
- Dealer quotes approved by the distributor through secure single-use links
- Monthly projections → distributor quotation → **planning lock** → **factory plan** → projection vs actual
- Daily visit sheets, *Today* / *Team today* / *Management* dashboards, ten reports

</td>
<td valign="top">

**🛡️ Platform & security**
- Multi-tenant: company isolation enforced in one central place on the server
- Role-based module access and row-level data scope
- Platform console, consented and expiring support access, audit log
- Login attempt limits, revocable tokens, two-step (TOTP) sign-in with *trust this browser*
- Password reset by single-use link; no password kept in the code, only hashes
- Consent and data rights in line with India's DPDP Act 2023; English and Hindi interface

</td>
</tr>
<tr>
<td valign="top">

**🌐 Website & demo**
- Public website with pricing managed from the platform console
- **Book a demo**: a live calendar of free slots; each booking is emailed to the team
- **Demo access codes**: six-digit codes that open the demo company without a password
- Visitor analytics and contact details, edited in the console

</td>
<td valign="top">

**🎨 Look and feel**
- New BizMind mark, emerald and gold palette, Poppins type
- Workspace switch and section tabs in place of a long sidebar
- Page transitions and count-up figures; reduced-motion respected
- *How does this page work?* guides, and a step road on dealer quotes, orders and visit sheets

</td>
</tr>
</table>

## Screenshots

All screenshots use **generated demo data** for a fictional company. No real customer data is
shown. More are in the **[screenshot gallery](docs/SCREENSHOTS.md)**.

| | |
| :---: | :---: |
| <img src="assets/screenshots/02-overview.jpg" alt="Overview dashboard" /> | <img src="assets/screenshots/03-copilot.jpg" alt="Ask BizMind copilot" /> |
| **Overview**: KPIs against the previous period | **Ask BizMind**: questions answered from the books |
| <img src="assets/screenshots/04-predictions.jpg" alt="Predictive intelligence" /> | <img src="assets/screenshots/05-map-view.jpg" alt="Map View" /> |
| **Predictive intelligence**: the forecast with its backtested error | **Map View**: where revenue comes from, region by region |
| <img src="assets/screenshots/06-pipeline.jpg" alt="Leads pipeline board" /> | <img src="assets/screenshots/07-dealer-quotes.jpg" alt="Dealer quotes" /> |
| **Pipeline**: weighted value per stage, quiet leads flagged | **Dealer quotes**: approved by the distributor before sending |
| <img src="assets/screenshots/08-projections.jpg" alt="Projections" /> | <img src="assets/screenshots/09-factory-plan.jpg" alt="Factory plan" /> |
| **Projections**: each salesperson's dealers, entered and missing | **Factory plan**: distributors' agreed quantities, then the lock |

> 🎬 **See it live:** [bizmind.online](https://bizmind.online) has the website, and a demo
> can be booked from it.

## Architecture

```mermaid
flowchart TB
    subgraph Clients
        WEB["Web app<br/>React · TypeScript"]
        MOB["Mobile app<br/>Flutter"]
        EXT["Chrome extension<br/>WhatsApp Web"]
        PUB["Public pages<br/>website · statement · quote · approval links"]
    end

    WEB & MOB & EXT & PUB -->|"HTTPS · REST /api/v1 · JWT"| API

    subgraph Server["Application server (FastAPI) on AWS"]
        API["API layer<br/>auth · permissions · validation"]
        SVC["Business services<br/>CRM · collections · dealer CRM · planning"]
        INT["Intelligence<br/>analytics · forecasting · risk · root cause"]
        AI["Narration layer<br/>templates, or a live model whose numbers are checked"]
        JOBS["Scheduler<br/>reminders · briefs · sync · outbox"]
        API --> SVC --> INT --> AI
        JOBS --> SVC
    end

    SVC -->|"tenant-scoped data access"| DB[("PostgreSQL<br/>(SQLite in development)")]

    subgraph Sources["Where the books come from"]
        DEMO["Demo data generator"]
        CSV["CSV import with dry run"]
        TALLY["Tally<br/>bridge push or direct pull"]
    end
    Sources --> SVC

    SVC -.->|"outbound"| OUT["Email (company SMTP) · WhatsApp · payment links · push"]
```

Three design choices carry the system:

1. **A pluggable business-data source.** Analytics never read a data source directly, so
   switching from demo data to CSV or Tally doesn't change any analytics code.
2. **A narration layer that can't invent numbers.** It receives figures that have already been
   computed and authorised, and only decides how to word them. With a live model switched on,
   any wording that carries a number not in the input is discarded and the template is used.
3. **Tenant isolation in one central place.** Every query is scoped to the caller's company by
   the data layer. If the scope is missing, the request fails instead of returning another
   company's data.

**[The architecture page](docs/ARCHITECTURE.md)** goes deeper, with diagrams for the request
path, the assistant, the dealer CRM's monthly cycle, the deployment and the engineering
workflow.

## Tech stack

| Layer | Technologies |
| --- | --- |
| **Frontend** | React 19, TypeScript, Vite, Tailwind CSS v4, Radix UI, React Router, TanStack Query & Virtual, React Hook Form + Zod, Recharts, D3 (geo, scales), Three.js / React Three Fiber, GSAP, Framer Motion, dnd-kit, Poppins |
| **Backend** | Python 3.13, FastAPI, SQLAlchemy 2.0, Alembic, Pydantic v2, PyJWT, bcrypt, `cryptography`, PyOTP, httpx |
| **Data & forecasting** | pandas, NumPy, statsmodels (Holt-Winters exponential smoothing) |
| **Language model** | Optional, through Groq's API, for wording only; every figure is checked and the templates are the fallback |
| **Documents** | fpdf2 + HarfBuzz text shaping (PDFs with Devanagari), Segno (UPI QR codes as SVG) |
| **Database** | PostgreSQL (production), SQLite (development), 152 tables, 80 Alembic migrations |
| **Mobile** | Flutter / Dart, Riverpod, go_router, Dio, fl_chart, secure storage, speech-to-text, geolocator, optional Firebase Cloud Messaging |
| **Browser extension** | Chrome Manifest V3 |
| **Testing** | pytest, Vitest + Testing Library, Playwright browser smoke tests, Flutter tests |
| **Ops** | AWS EC2, Docker Compose, nginx, Caddy (HTTPS), GitHub Actions (tests on every push and pull request; deploys by hand through OIDC), nightly backups with off-site copies on S3 |

## By the numbers

<table>
<tr>
<td align="center"><b>600+</b><br/>API endpoints</td>
<td align="center"><b>130</b><br/>service modules</td>
<td align="center"><b>152</b><br/>database tables</td>
<td align="center"><b>80</b><br/>database migrations</td>
</tr>
<tr>
<td align="center"><b>2,650+</b><br/>backend tests</td>
<td align="center"><b>880+</b><br/>frontend tests</td>
<td align="center"><b>212</b><br/>Flutter tests</td>
<td align="center"><b>288</b><br/>recorded design decisions</td>
</tr>
</table>

<sub>Figures from the private codebase, December 2026. Test counts are from the latest CI run
and the test suites' own collection.</sub>

## My contributions

BizMind is built by a small team. This section covers **my own work**: about 120 of the
project's 220 commits, from August to December 2026. **[The detailed breakdown](docs/CONTRIBUTIONS.md)**
lists each area.

- **Dealer–distributor CRM (end to end).** Seventeen milestones covering:
  - channel mode and roles, distributors, dealers, price lists and PDFs
  - dealer quotes with distributor approval through secure links, and dealer orders
  - monthly projections, the distributor quotation, the planning lock and the factory plan
  - daily visit sheets, dashboards, ten reports, Hindi, and the dealer screens in the Android app
  - an end-to-end test that walks the whole story
- **AI Copilot (*Ask BizMind*).** Intent routing to an allow-list of read-only analytics tools,
  with deterministic narration and an explicit refusal path for questions it can't answer.
  Later extended to promises, disputes, collections and cash.
- **Collections suite.** Promises to pay, a dispute register, the public statement page, and
  customer replies from that page. Also collection ownership for salespeople,
  chase-effectiveness analysis, credit control and the morning brief.
- **Flutter mobile app.** The first version of the Android/iOS client (*a client that
  computes nothing*), later extended with meetings, cash and the dealer CRM.
- **Data onboarding.** A per-company data source and scheduled sync, the Tally *bridge* (the
  customer's machine pushes to the server), and CSV import with a dry-run preview.
- **Meetings and the accountant.** Meeting notes with proposed actions that a person confirms,
  pre-meeting briefs checked against the books, and Tally change-request slips that are
  verified once the books show the change.
- **Website, demo access and account security** (November–December). The website's pricing
  editor, visitor analytics and *Book a demo* calendar; six-digit demo access codes;
  password reset by single-use link; the platform password taken out of the code; and
  *trust this browser* at the two-step code.
- **Brand refresh** (December). The BizMind name, the new mark across the web app, extension,
  mobile app and statement PDF, the emerald theme, and page guides that explain each screen.
- **Landing page.** A Three.js "thread figure" with scroll-driven animation, reduced-motion and
  no-WebGL fallbacks, and accessibility and performance checks.
- **WhatsApp Customer 360 extension** and **production readiness**: Docker, a config guard,
  health probes and deployment docs.

**How I work:** I build in milestones, each gated by automated checks (pytest, Vitest, type
checks, lint, a migration round-trip and a browser smoke test), and I record every
non-obvious decision in a numbered decision log. The larger build phases were run as
structured, milestone-by-milestone sessions with an AI coding agent (Claude Code). Each had a
written brief, a plan, quality gates and a review per milestone.

## Project status

BizMind is **live at [bizmind.online](https://bizmind.online)**. These parts are deliberately
marked as unfinished:

| Area | Status |
| --- | --- |
| Web app, CRM, collections, dealer CRM, analytics, intelligence | ✅ Built and tested against generated demo data |
| Multi-tenancy, permissions, security, audit | ✅ Built and tested |
| Deployment | ✅ Live on AWS, with tests on every push and pull request and a manual *Deploy to production* step |
| Ask BizMind wording | ✅ A live model words the answers on the production server; numbers are checked and the templates are the fallback |
| CSV import and Tally bridge ingest | ✅ Built |
| Tally parser | ✅ Built and verified against a recorded capture from a real TallyPrime company |
| Tally live sync with a customer | 🟡 First pilot on a real company's books still to come |
| Mobile app (Flutter) | 🟡 Passes `flutter analyze` and its test suite; not yet released to app stores |
| Hindi translations | 🟡 Machine-drafted, awaiting native-speaker review |
| WhatsApp Business API, payment gateway, push | 🟡 Integration points exist and stay off until configured |
| WhatsApp extension | 🟡 Prototype; can be pointed at the live server |

## Roadmap

- **Tally live sync:** run the first pilots on real company books, through the bridge or a direct connection
- **Mobile release:** store builds, testing on handsets, push notifications, a company and period selector, broader offline reading
- **CI depth:** run the PostgreSQL test suite and the browser smoke tests in CI as well
- **Meeting capture:** a speech-to-text provider for recorded meetings (the integration point and per-company usage metering already exist)
- **WhatsApp Business API** provider, alongside the browser extension
- **Accountant (CA) console:** one view across many client companies for a chartered accountant (design written, not built)
- **Native review of the Hindi** interface, and further Indian languages

## Contact

**Aryan Raj**: [github.com/aryanraj71](https://github.com/aryanraj71)

The source code is private. I'm happy to walk through the architecture, design decisions and
code in an interview.

## Copyright notice

**© 2026 Aryan Raj. All rights reserved. This repository is provided solely for project
demonstration and portfolio purposes. No permission is granted to copy, modify, redistribute,
or commercially use the project materials.**

This repository has no open-source license. "BizMind" and "BizzMind" and the associated logo,
screenshots and documentation are proprietary. See [COPYRIGHT.md](COPYRIGHT.md).
