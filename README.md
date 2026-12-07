<div align="center">

<img src="resources/banner.jpg" alt="LeadSift — Autonomous Email Automation & Dynamic URL Screenshot Engine" width="100%" />

# LeadSift

**Autonomous Lead Harvesting, Verification Screenshot Engine, Contact-Recovery Outreach & Live Operations Control Plane**

![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Control%20Plane-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-WAL%20Queue-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-Headless%20Chrome-43B02A?style=flat-square&logo=selenium&logoColor=white)
![Google APIs](https://img.shields.io/badge/Google-Gmail%20%7C%20Drive%20%7C%20Sheets-4285F4?style=flat-square&logo=google&logoColor=white)
![Tests](https://img.shields.io/badge/Tests-~690%20Automated-16A34A?style=flat-square)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-1E293B?style=flat-square)](#license--ownership)

[Overview](#overview) • [Architecture](#architecture-overview) • [UI Showcase](#platform-showcase) • [Phase 3](#phase-3--contactless-lead-recovery) • [Benchmarks](#performance-at-scale) • [Quick Start](#quick-start) • [Security](#security--secret-hygiene)

> **Public Showcase Repository:** This repository hosts the architecture overview and live UI showcase for **LeadSift**. Application source code, credentials templates, and internal runbooks are maintained in the private repository.

</div>

---

## Overview

**LeadSift** turns high-volume Craigslist & property inquiry emails from multiple source inboxes into verified, screenshot-backed, deduplicated leads in **Google Sheets** — managed from a single-binary **FastAPI control dashboard** backed by **SQLite WAL**.

Built for continuous 24/7 VPS operation, the platform ingests raw forwarded leads, extracts NANP phone numbers and contact emails, captures full-page listing screenshots in Google Drive (with instant zero-browser inheritance for duplicate listings and replies), follows up on contactless inquiries via Phase 3, and enforces automated retention across Gmail, Drive, Sheets, and SQLite.

> **Production Snapshot (from live dashboard captures):** **117,348+** leads processed · **51,683+** verified phone contacts · **14+** consolidated source mailboxes · **~26 ms** single-pass dashboard rollup over 50k+ rows.

---

## Architecture Overview

Every worker communicates exclusively through `leads.db` (SQLite WAL with `BEGIN IMMEDIATE` transactions and `30 s` busy timeouts) rather than fragile in-memory queues or direct Excel locks. A crash mid-cycle loses nothing.

```mermaid
flowchart LR
    G[Source & Hub Gmail] --> P1[Phase 1<br/>Harvest & Parse]
    P1 --> DB[(leads.db<br/>SQLite WAL)]
    DB <--> P2[Phase 2<br/>Chrome + Drive]
    DB <--> P3[Phase 3<br/>Contact Recovery]
    DB --> SH[Google Sheets<br/>Sheet1 & Daily Tabs]
    DB <--> UI[Dashboard :8000<br/>Control & Retention]
```

### Core Pipeline Pillars

| Pillar | What It Does | Key Highlights |
| :--- | :--- | :--- |
| **Phase 1 — Harvester** | Polls the consolidated Hub Gmail inbox, attributes source accounts from forwarding headers, extracts phones/emails, and classifies duplicates before marking Gmail read. | Inline-aware NANP parser, `Repeat Apartment` / `Repeat Human` / `Replies` tagging, **Normal** & **Turbo** (batched `messages.get` under a `3,000 units/min` budget). |
| **Phase 2 — Screenshot Engine** | Claims `pending` leads from `leads.db`, renders live listing URLs in headless/visible Chrome, captures verified PNG/JPEG screenshots in RAM, and uploads to Google Drive. | Instant `0.0s` screenshot inheritance for repeat listings/replies, block-page detection with automatic `2 h` Normal fallback, batched **Sheet Publisher** for `Sheet1` & daily tabs. |
| **Phase 3 — Contact Recovery** | Recovers phone numbers from contactless leads (`phone` & `body_email` empty) through controlled outreach and reply matching, feeding answers straight back into `leads.db` & `Sheet1`. | Supports both **2-VPS isolated outreach** (bearer-token feed/intake API + isolated worker) and **PE Workspace Fleet** (Workspace mailboxes + Apps Script). |
| **Control Plane v13 & Retention** | Real-time FastAPI + vanilla JS web console with process lifecycle control, OAuth token countdowns, live terminal streaming, CSV exports, and 5-target cleanup. | Stale-while-revalidate cache, covering-index rollups, live Normal/Turbo switching (`~15 s`, no restart), and scheduled retention across Gmail, Sheets, Drive, daily tabs, and SQLite. |

---

## Platform Showcase

> *All screenshots below are captured from production LeadSift v13 (`117K+` leads, `51K+` contacts) with personal emails, phone numbers, and listing titles redacted.*

### 1. Operations Overview & Hub Health

<p align="center">
  <img src="resources/dashboard~2.jpg" alt="LeadSift Overview and Health Monitor" width="100%" />
</p>
<p align="center">
  <em><b>Overview &amp; Health Monitor</b> — Real-time KPI cards, Today's Fresh vs. Repeat lifecycle, 30-day acquisition trend chart, and live searchable Lead Feed.</em>
</p>

<br />

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="resources/HubEmail~2.jpg" alt="Hub Email and Source Account Health" width="100%" />
      <p align="center"><b>Hub Email &amp; OAuth Monitor</b><br/><sub>Per-slot token health with expiry countdown &amp; 1-click Reconnect, Hub mailbox snapshot, and 14-day source sparklines.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="resources/Contacts~2.jpg" alt="Lead Contacts and Reachability Directory" width="100%" />
      <p align="center"><b>Lead Contacts &amp; Reachability</b><br/><sub>Phone-verified lead directory with reachability rate tracking, date filters, and instant search.</sub></p>
    </td>
  </tr>
</table>

---

### 2. Live Worker Control & Historical Analytics

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="resources/Phase1~2.jpg" alt="Phase 1 Gmail Lead Harvester Live Console" width="100%" />
      <p align="center"><b>Phase 1 — Gmail Lead Harvester</b><br/><sub>PID lock control, live poll metrics, Normal/Turbo toggle, and incremental terminal log streaming.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="resources/Phase2~2.jpg" alt="Phase 2 Selenium Screenshot Worker Live Console" width="100%" />
      <p align="center"><b>Phase 2 — Link Processor &amp; Screenshot Bot</b><br/><sub>Headless Chrome status, batch cadence, daily-tab sync indicator, and real-time browser execution logs.</sub></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="resources/Allrecoreds.png" alt="All Records Historical Archive" width="100%" />
      <p align="center"><b>All Records Archive</b><br/><sub>7 / 30 / 90-day &amp; All-Time volume charts with interactive daily breakdown drill-downs.</sub></p>
    </td>
    <td width="50%" valign="top">
      <img src="resources/Contact%20recoreds~2.jpg" alt="Contact Records Per Source Reachability" width="100%" />
      <p align="center"><b>Contact Records by Source</b><br/><sub>Per-source phone capture conversion rates across Today, Yesterday, 7d, 15d, 30d, and All-Time.</sub></p>
    </td>
  </tr>
</table>

---

### 3. Settings, Retention Engine & Operations Suite

<details open>
<summary><b>Click to collapse / expand all 7 Settings &amp; Data Cleanup panels</b></summary>
<br />

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="resources/Settings_1.png" alt="Settings Speed and Modes" width="100%" />
      <p align="center"><b>Speed &amp; Modes</b> — Live Normal/Turbo switching without restart, headless Chrome toggle, and daily-tab mode.</p>
    </td>
    <td width="50%" valign="top">
      <img src="resources/Settings_5~2.jpg" alt="Settings Tools and CSV Export" width="100%" />
      <p align="center"><b>Tools &amp; CSV Exports</b> — Mother-account auto-discovery, DB snapshots, local cache pruning, and uncapped full/contact CSV exports.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="resources/Stting_2~2.jpg" alt="Settings Phase 1 Tuning" width="100%" />
      <p align="center"><b>Phase 1 Tuning</b> — Poll intervals, email jitter, Turbo batch sizes, and Gmail quota budget limits.</p>
    </td>
    <td width="50%" valign="top">
      <img src="resources/Settings_3~2.jpg" alt="Settings Phase 2 Tuning" width="100%" />
      <p align="center"><b>Phase 2 Tuning</b> — Batch cooldowns, reading pauses, hourly caps, and block-protection thresholds.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="resources/Settings_41~2.jpg" alt="Data Retention Rules and Preview" width="100%" />
      <p align="center"><b>Data Retention (Setup &amp; Preview)</b> — Independent cut-offs for Gmail, Sheet1, daily tabs, Drive, and SQLite with scheduled auto-cleanup.</p>
    </td>
    <td width="50%" valign="top">
      <img src="resources/Settings_42.png" alt="Data Retention Storage Meters and Console" width="100%" />
      <p align="center"><b>Data Retention (Usage &amp; Audit)</b> — Live storage meters (`leads.db`, Drive `16 GB`, Sheet `10M` cell cap), console output, and cleanup history.</p>
    </td>
  </tr>
</table>

<p align="center">
  <img src="resources/Settings_6.png" alt="Settings Advanced Pipeline Internals" width="75%" />
</p>
<p align="center">
  <sub><b>Advanced Internals</b> — DB queue mode, Sheet publisher toggle, OAuth expiry window, log rotation, session TTL, and IANA source timezone (`SOURCE_TZ`).</sub>
</p>

</details>

---

## Phase 3 — Contactless-Lead Recovery

About **55–61%** of incoming property inquiries arrive without a phone number or email in the message body. **Phase 3** closes that loop automatically so answered inquiries flow straight back into `leads.db` and `Sheet1` tagged `Replies`:

- **Isolated 2-VPS Link (`VPS-A` ↔ `VPS-B`):**
  - **VPS-A** exposes three fail-closed bearer-token routes under `/api/link/v1`: `/health`, `/cm` (keyset-paged contactless feed with offset-qualified timestamps), and `/answers` (hydrates parent metadata, extracts canonical phone/email, and upserts idempotently via `message_id = "p3:" + rm_message_id`).
  - **VPS-B** manages outreach drafting/sending, reconciliation, 5-tier reply matching, and delayed matured-cohort circuit breakers in its own `phase3.db`.
- **PE Workspace Fleet (`VPS-A` + Apps Script):**
  - Distributes contactless inquiries across paid Workspace mailboxes (`PE1..PEN`) via Hub routing filters and Google Apps Script, syncing extracted contacts back into `leads.db` and daily Sheet tabs.

---

## Performance at Scale

Measured against production SQLite data (`~50,000+` leads):

| Operation / Optimization | Before | After | Technique |
| :--- | :--- | :--- | :--- |
| **Dashboard KPI Cards** | `2.7 s` | **`70 ms`** | Single-pass covering index (`idx_leads_rollup`) + SWR cache |
| **Records Aggregation (`/api/records`)** | `1,040 ms` | **`3.8 ms`** | Multi-period SQL collapse (`all_totals`) + 30 s TTL cache (`~263x`) |
| **All-Records Table View** | `3.0 s` | **`158 ms`** | Shared rollup + gzip compression (`5–8x` smaller payload) |
| **Deep Pagination (Offset 40,000)** | `188 ms` | **`3.6 ms`** | `is_deleted`-ordered covering index seeks |
| **Duplicate / Reply Verification** | `~90 s` / lead | **`0.0 s`** | Insert-time screenshot inheritance + batched Sheet Publisher |

---

## Quick Start

*(Requires access to the private **LeadSift** source repository.)*

```bash
pip install -r requirements.txt
cp .env.example .env          # Configure Google OAuth paths, Sheet URL, SOURCE_TZ & dashboard password
python run.py --dashboard     # Starts FastAPI UI at http://127.0.0.1:8000 (manage Phase 1 & 2 from UI)
```

<details>
<summary><b>CLI &amp; Maintenance Commands</b></summary>

```bash
python run.py --phase 1               # Run Phase 1 Gmail Lead Harvester in foreground
python run.py --phase 2               # Run Phase 2 Chrome Screenshot Worker in foreground
python run.py --all                   # Run Phase 1 + Phase 2 concurrently
python run.py --publisher --once      # Run a single Sheet1 + daily-tab publish cycle
python run.py --retention             # Preview 5-stage cleanup counts (safe dry-run)
python run.py --retention --apply     # Execute cleanup (add --only gmail,sheet,tabs,drive,db)
python tools/reauth.py                # Re-authorize expired Google OAuth token slots
python tools/create_full_backup.py    # Snapshot DB, tokens, and config safely
python -m pytest tests                # Run full ~690-test suite (isolated from live leads.db)
```

</details>

---

## Security & Secret Hygiene

- **Runtime isolation:** `.env`, `credentials.json`, `leads.db`, OAuth token files (`*token*.json`, `tokens/`), `phase1/accounts.json`, and `croxy_premium_chrome_profile/` are strictly excluded from version control.
- **Fail-closed Link API:** Phase 3 `/api/link/v1/*` routes reject all requests with `503` if `PHASE3_LINK_TOKEN` is unset or shorter than 32 characters.
- **No sensitive PII in showcase:** All screenshots in `resources/` are redacted.

---

## License & Ownership

**Copyright © 2026 Ashraful Anik. All Rights Reserved.**

This software, architecture, UI design, and documentation are proprietary and confidential. Unauthorized copying, redistribution, or commercial use without explicit written permission from the author is prohibited.
