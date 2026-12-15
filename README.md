# Social Media Content Hub & Automation Toolkit

[![Platform](https://img.shields.io/badge/Platform-Google%20Apps%20Script%20(V8)-4285F4?style=flat-square&logo=google)](https://developers.google.com/apps-script)
[![Framework](https://img.shields.io/badge/UI-Bootstrap%205-7952B3?style=flat-square&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![Stack](https://img.shields.io/badge/Stack-GAS%20%7C%20HTML5%20%7C%20CSS3-orange?style=flat-square)](https://github.com/)
[![Organization](https://img.shields.io/badge/Organization-Triad%20Orchid%20Society-2EA44F?style=flat-square)](https://triadorchidsociety.org)
[![Code License](https://img.shields.io/badge/Code%20License-Apache%202.0-blue.svg?style=flat-square)](https://www.apache.org/licenses/LICENSE-2.0)
[![Content License](https://img.shields.io/badge/Content%20License-CC%20BY--NC%204.0-lightgrey.svg?style=flat-square)](https://creativecommons.org/licenses/by-nc/4.0/)
[![Status](https://img.shields.io/badge/Status-Production%20Active-brightgreen?style=flat-square)](https://github.com/)

**Digital Media Manager & Developer:** Rebecca Short (*The Potted Historian*)  
**Affiliations:** Triad Orchid Society | Mystic Oaks Trading Co.  
**Repository:** `TOS-Social-Media-Dashboard`  

---

## 📋 Project Overview

### What It Does
The **Social Media Content Hub & Automation Toolkit** is a web-based editorial management dashboard and workflow automation suite built on Google Apps Script, Google Sheets, and Bootstrap 5. It turns a structured content planning spreadsheet into a mobile-responsive web application where editors can search posts, preview graphics, route scheduled content across daily tracking tabs, and audit upcoming calendar gaps.

### Why I Built It
Managing recurring digital communications for a non-profit organization involves coordinating weekly post schedules, series themes, graphic assets, and volunteer contributors. Relying solely on raw spreadsheet rows makes it hard to spot missing graphics, track multi-channel post statuses, or review copy on mobile devices. I built this system to give non-technical editors a clean visual dashboard while automating repetitive status updates, tab syncing, and weekly gap alerts behind the scenes.

### Key Features
* **Searchable Web App Dashboard:** Converts spreadsheet rows into a responsive Bootstrap 5 card and modal interface with real-time keyword search and status filtering.
* **Automated Multi-Tab Distribution:** Reads a master editorial planner, parses multi-select category tags, and mirrors posts into dedicated daily tracking tabs with color-coded status indicators.
* **Scheduled Publishing Sweeps:** Runs an hourly time-driven trigger that automatically updates past-due "Scheduled" posts to "Published" across all tracking tabs.
* **Automated Gap & Asset Audits:** Scans the content calendar for unassigned slots or missing graphic attachments and emails diagnostic summaries to the media team.
* **In-Sheet Editor Tools & Built-In Help:** Includes a custom Google Sheets sidebar for quick date-jumping and sorting, plus an embedded documentation modal for volunteer onboarding.
* **Environment-Agnostic Configuration:** Isolates organization branding, tab names, and email recipients inside `PropertiesService` so the codebase can be deployed cleanly for any group.

### My Role
I designed, developed, tested, and maintain the entire platform using a combination of traditional web and script development, editorial workflow design, and AI-assisted coding workflows. My work covers defining the spreadsheet data model, building the Bootstrap 5 frontend and Google Sheets sidebar, writing the Google Apps Script distribution and audit engines, and maintaining the live society deployment.

---

## 📸 Interface & Dashboard Previews

> *Screenshots using sanitized sample data can be added to `docs/images/` and linked here:*
> - **Responsive Web App Dashboard & Search View** (`docs/images/tos-webapp-dashboard.png`)
> - **Post Copy & Graphic Asset Preview Modal** (`docs/images/tos-post-modal.png`)
> - **Master Editorial Planner & Color-Coded Status Sheet** (`docs/images/tos-sheets-planner.png`)
> - **In-Sheet Administrative Sidebar & Editor Guide** (`docs/images/tos-in-app-sidebar.png`)

---

## 🏗️ System Architecture & File Layout

Under the hood, the platform bridges high-level editorial strategy and daily execution by separating operations into isolated frontend UI templates, backend data processors, and static assets:

~~~text
TOS-Social-Media-Dashboard/
│
├── Code.gs                    # Main controller, doGet routing, thumbnail caching, and API handlers
├── Distribution.gs            # Multi-group distribution router, tag unpacker, and sheet mirror engine
├── Strategy.gs                # Strategic campaign brief parser and KPI metrics aggregator
├── Availability Report.gs     # Automated scheduling gap auditor and diagnostic email reporter
├── ChangeLog.gs               # In-script reverse-chronological development and release ledger
│
├── Index.html                 # Responsive Bootstrap 5 web app dashboard, search, and modal frames
├── Sidebar.html               # In-sheet administrative sidebar for rapid date-jumping and sorting
├── ReadMe.html                # In-app interactive documentation modal for editors
│
├── appsscript.json            # Google Apps Script manifest declaring OAuth scopes and V8 runtime
├── TOSMembershipApp2026.pdf   # Integrated campaign collateral asset for distribution workflows
└── README.md                  # Central system documentation and deployment guide
~~~

### Backend Engines (`.gs` files)
- **`Code.gs`**: The primary controller routing the Web App interface (`doGet()`) and compiling custom user interface menus (`onOpen()`). It handles thumbnail caching, serves Base64-encoded binary media streams to bypass CORS, and generates on-demand planning gap and status metrics.
- **`Distribution.gs`**: The workspace router. It processes rows in the master calendar, unpacks comma-separated multi-select tags, and mirrors row records dynamically to their corresponding day tabs while executing custom column dimensions, typography rules, and cell dropdown data validations.
- **`Strategy.gs`**: An isolated lookup engine that maps raw row cells into standardized object arrays to safely populate tactical campaign briefs without hardcoding metrics.
- **`Availability Report.gs`**: An automated diagnostic audit engine. It scans the editorial schedule for unassigned time slots, dead zones, and missing graphic attachments, dispatching structured email summaries directly to the media team.
- **`ChangeLog.gs`**: A strict, reverse-chronological development log documenting the versioning history, UI polish, and feature milestones of the workspace ecosystem.

### Frontend User Interfaces (`.html` files)
- **`Index.html`**: The primary dashboard view. Styled with Bootstrap 5 and custom CSS layouts, it features a real-time client-side search engine, state-driven collection filter buttons, a responsive image-loading pulse skeleton grid, and rich modal expansion frames for deep content review.
- **`Sidebar.html`**: An internal workspace management container providing fast editor operations, including targeted calendar date-jumping and immediate sheet-sorting protocols.
- **`ReadMe.html`**: An in-sheet modal guide rendering markdown-styled help documentation directly within Google Sheets for non-technical volunteers and editors.

### Collateral & Configuration
- **`appsscript.json`**: Project manifest declaring explicit OAuth authorization scopes and locking execution to the modern Chrome V8 runtime.
- **`TOSMembershipApp2026.pdf`**: Integrated membership document asset staged within the repository for fast link verification and campaign distribution.

---

## 🔄 Core Automation & Workflow Data Flow

~~~text
[ Master Planner Sheet ]
          │
          ├──> [ Distribution.gs ] ──> Dynamic Tag Parsing ──> Mirrored Category/Day Tabs
          │
          ├──> [ Web App: Index.html ] ──> Real-Time Filtering & Modal Asset Preview
          │
          └──> [ Hourly Time Trigger ]
                     │
                     ▼
           [ Status Evaluation ]
- Scheduled 🟢 (Time <= Now) ──> Automatically Promoted to Published ✅
- Audit Calendar Gaps ───────> [ Availability Report.gs ] ──> Email Alert
~~~

1. **Strategic Entry**: Content is logged in the Master Planner sheet with standard metadata tags (Status, Series, Date, Body, Media Link).
2. **Distribution Sweeps**: The Steward manual sync reads the master tracking array, dynamically matches categories to target daily sheets, and builds distinct calendar logs complete with color-coded conditional safety states (e.g., Scheduled 🟢, Needs Content 🔴).
3. **Real-Time Visibility**: The Web App pulls this data instantaneously into memory. Editors can query thousands of characters of copy, series designations, or custom calendar dates concurrently using the instantaneous client-side search bar.
4. **Triggered Archiving & Publishing**: A time-driven hourly script trigger continuously evaluates live posts. Any content marked as "Scheduled" with a timestamp matching or older than `now` is automatically promoted to "Published" across all target tracking tabs.

---

## ⚙️ Environment Properties Configuration

To deploy this repository into your Google Workspace project, navigate to **Project Settings > Script Properties** in the Apps Script editor and configure the following Key/Value matrix:

| Property (Key) | Expected Value Format | Purpose / Placement |
| :--- | :--- | :--- |
| `ORGANIZATION_NAME` | `Triad Orchid Society` | Injects global text branding into Web App headers, sidebars, and diagnostic email reports. |
| `MAIN_PLANNER_TAB` | `Weekly Planner` | Defines the master sheet string identifier the system reads during content rendering and routing. |
| `STRATEGY_TAB` | `Campaign Strategy` | Targets the strategy matrix row settings to populate backend marketing brief fields. |
| `TARGET_DAILY_TABS` | `Master,Monday,Tuesday,Wednesday...` | A strict comma-separated string list mapping sheet execution targets for status sweeps and daily distribution. |
| `NOTIFICATION_EMAIL` | `media@example.org` | Primary recipient for automated gap audits and script execution alerts. |

~~~javascript
function setSystemProperties() {
  PropertiesService.getScriptProperties().setProperties({
    'ORGANIZATION_NAME': 'YOUR_ORGANIZATION_NAME',
    'MAIN_PLANNER_TAB': 'YOUR_MASTER_PLANNER_TAB_NAME',
    'STRATEGY_TAB': 'YOUR_STRATEGY_TAB_NAME',
    'TARGET_DAILY_TABS': 'Master,Day1,Day2,Day3,Day4,Day5',
    'NOTIFICATION_EMAIL': 'YOUR_NOTIFICATION_EMAIL@domain.org'
  });
}
~~~

---

## 🚀 Deployment Checklist

1. **Repository Setup**: Clone or copy the sanitized files into your target Google Apps Script project.
2. **Configure Properties**: Initialize your configuration keys inside the project's **Script Properties**.
3. **Automated Triggers**: Set up an **Hourly Time-Driven Trigger** in your Apps Script dashboard pointing to the `autoUpdatePostStatus` function to activate automated publishing sweeps.
4. **Weekly Audit Trigger**: Configure a **Weekly Time-Driven Trigger** (e.g., Monday at 08:00 AM) pointing to `generateAvailabilityReport` to deliver content gap notifications.
5. **Web App Deployment**: Click **Deploy > New Deployment**, select **Web App**, set *Execute as:* **Me** and *Who has access:* **Anyone within organization** (or appropriate access level), and launch your production dashboard.

---

## ⚖️ License & Attribution

~~~text
Copyright (c) 2026 Rebecca Short (The Potted Historian) / Triad Orchid Society
~~~

This repository contains both software automation source code and administrative documentation. Assets are governed to encourage open technical collaboration while protecting original authorship and organizational attribution:

---

### 1. Code Assets (Apache License 2.0)
All Google Apps Script backend files (`.gs`), HTML/CSS interfaces (`.html`), JSON manifests (`appsscript.json`), and client-side automation logic are licensed under the **[Apache License, Version 2.0](https://www.apache.org/licenses/LICENSE-2.0)**.

#### Required Attribution & Compliance Guidelines
If you fork, mirror, adapt, or deploy this code for another organization, non-profit society, or commercial marketing team, you must satisfy the following terms:
- **Preserve File Headers:** You must retain the original copyright notice, author attribution, and disclaimer blocks at the top of all source script files (`Code.gs`, `Distribution.gs`, `Availability Report.gs`, etc.).
- **State Modifications:** Any files modified, altered, or refactored must carry prominent notices and timestamps stating that the files were changed and describing the alterations made.
- **Include License Text:** Any redistribution must include a copy of the Apache 2.0 license or a direct link to the full legal text (`https://www.apache.org/licenses/LICENSE-2.0`).
- **Standard Attribution Notice:** Include credit in your repository `README.md`, script headers, or application UI:
  > *"Based on the Social Media Content Hub & Automation Toolkit originally developed by Rebecca Short for the Triad Orchid Society."*

---

### 2. Documentation & Written Assets (CC BY-NC 4.0)
All operational guides, installation walkthroughs, changelog ledgers, markdown manuals, and setup documentation are licensed under the **[Creative Commons Attribution-NonCommercial 4.0 International License (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)**.

- **Attribution:** When republishing, adapting, or excerpting training materials, manuals, or workflow diagrams, you must give appropriate credit to **Rebecca Short**, provide a link to the license, and indicate if changes were made.
- **Non-Commercial:** Documentation, manuals, and instructional text may not be used, republished, or bundled for commercial or fee-based training purposes.

---

### 3. Institutional Branding & Organizational Notice
Organizational logos, official emblems, membership collateral (`TOSMembershipApp2026.pdf`), and trademarked branch names associated with the **Triad Orchid Society** remain the exclusive property of the organization. 

These elements are utilized within this repository strictly for educational, administrative, and society management operations, and are excluded from open-source software licensing grants.
