# Fadio

**Offline-first operations management for modern barbershops.**

![Status: Pre-Launch / Pilot Testing](https://img.shields.io/badge/Status-Pre--Launch%20%2F%20Pilot%20Testing-8A5A2B?style=flat-square)
![Flutter 3.50](https://img.shields.io/badge/Flutter-3.50-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart 3.14](https://img.shields.io/badge/Dart-3.14-0175C2?style=flat-square&logo=dart&logoColor=white)
![SQLite / Drift v11](https://img.shields.io/badge/SQLite%20%2F%20Drift-Schema%20v11-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Tests: 2,600 Passed](https://img.shields.io/badge/Tests-2%2C600%20Passed-2E7D32?style=flat-square)

[![Fadio Hero Banner](assets/branding/hero.png)](assets/branding/hero.png)

## Overview

Fadio is a shared-tablet application designed for daily internal operations in barbershops. It brings together service tracking, color-coded employee workflows, shift and working-time tracking, expense management, tiered commissions, guided daily closings, and offline PDF reporting in a single local-first interface.

> **Important Scope Note:** Fadio is an **internal operations companion app**, not a certified cash register or fiscal POS system. It does not integrate a Technical Security System (TSE) and does not issue customer receipts.

Two barbershops are testing Fadio ahead of launch.

## At a Glance

| Dimension | Verified State |
|---|---|
| **Pilot Status** | 2 barbershop pilot locations *(owner-reported)* |
| **Offline Capability** | 100% local SQLite core (no internet required for daily operations or PDF export) |
| **Data Model** | 19 SQLite tables managed via Drift (backward-compatible schema `v2` → `v11`) |
| **Automated Test Suite** | 2,600 / 2,600 automated tests passed *(verified Dec 18, 2026)* · 13 separate device suites excluded from that run |
| **Localization** | 4 languages (English, German, Turkish, Arabic) with 651 keys and full RTL layout |

## The Problem

Many independent barbershops rely on fragmented tools—paper tally sheets, spreadsheets, and disconnected time clocks—to track which barber performed which services, how tips and cash payments break down, and how monthly commissions are calculated. Shared counter tablets also face unreliable shop Wi-Fi and fast-paced shift handovers where complex logins slow down service.

## The Solution

Fadio replaces manual tracking with a landscape tablet workspace built around **color-coded employee sessions** and **3-tap service recording**:

1. **Clock-In & Color Identity**: Barbers clock in with a numeric PIN and choose one of 12 distinct colors so their active session is immediately recognizable at the shared counter.
2. **Service & Tip Recording**: Selecting a barber opens a categorized service grid and a fixed booking column with cash/card selection, separate tip entry, and a 10-second undo option.
3. **Protected Administration**: Accessing management screens requires selecting an admin and entering a 6+ digit PIN, protected by a 2-minute inactivity auto-lock.
4. **Guided End-of-Day Closing**: A 4-step closing assistant checks open drafts, closes remaining shifts, records counted cash discrepancies, and writes an immutable closing snapshot.

## Product Demo

> *Note: All screenshots and demo recordings use synthetic demo data ("Atlas Cuts") with fictional employees, branches, and transactions.*

[![Fadio Product Walkthrough Preview](assets/demo/preview.gif)](assets/demo/demo.mp4)

[Watch full MP4 walkthrough (1280×800)](assets/demo/demo.mp4) · [View high-resolution demo frame](assets/demo/preview.png)

## Product Gallery

> *All gallery views show synthetic demo data created in an isolated test environment.*

| Main Workspace | Service Recording & Tipping |
| :---: | :---: |
| [![Main Workspace](assets/screenshots/01-main-workspace.png)](assets/screenshots/01-main-workspace.png)<br>*Shared counter workspace with color-coded active barbers and categorized service tiles.* | [![Service Recording](assets/screenshots/02-service-recording.png)](assets/screenshots/02-service-recording.png)<br>*Active booking column with card/cash selection, separate tip tracking, and total summary.* |

| Employee Management | Time & Shift Tracking |
| :---: | :---: |
| [![Employee Management](assets/screenshots/03-employee-management.png)](assets/screenshots/03-employee-management.png)<br>*Split-pane staff directory with roles, status pills, branch assignment, and inline editing.* | [![Time Tracking](assets/screenshots/04-time-tracking.png)](assets/screenshots/04-time-tracking.png)<br>*Monthly clock-in records with running/ended/auto-closed status indicators and logged corrections.* |

| Analytics Dashboard | Commission Management |
| :---: | :---: |
| [![Analytics Dashboard](assets/screenshots/05-analytics-dashboard.png)](assets/screenshots/05-analytics-dashboard.png)<br>*Multi-period revenue KPIs (excluding tips), payment split, and color-coded revenue per barber.* | [![Commission Management](assets/screenshots/06-commission-management.png)](assets/screenshots/06-commission-management.png)<br>*Monthly commission breakdown supporting fixed, threshold, and tiered percentage models.* |

| Guided Daily Closing | Arabic & RTL Support |
| :---: | :---: |
| [![Daily Closing](assets/screenshots/07-daily-closing.png)](assets/screenshots/07-daily-closing.png)<br>*4-step closing summary reconciling cash revenue, tips, expected cash, and counted cash.* | [![Arabic RTL Interface](assets/screenshots/08-arabic-rtl.png)](assets/screenshots/08-arabic-rtl.png)<br>*Full right-to-left (RTL) workspace mirroring with Noto Sans Arabic and isolated numeric display.* |

## Key Features

- **Daily Operations**: Multi-barber session bar, categorized service grid, separate tip tracking, 10-second undo, and per-employee daily booking overview.
- **Workforce Management**: PIN-authenticated clock-in/out, configurable branch auto-clock-out cutoff, single-open-shift DB enforcement, last-admin protection, and persistent PIN lockout tracking.
- **Financial Overview**: Integer-cent accounting, revenue vs. tip separation, one-off and recurring expenses, reusable expense templates, void-and-replace expense history, and guided 4-step daily closings.
- **Reporting**: Period-selectable dashboard (Day / Month / Year / Custom Range), 6 specialized reports (Revenue, Profit & Loss, Working Hours, Employee Performance, Service Statistics, Commissions), and offline PDF export.
- **Data Management**: Multi-branch tablet binding with PIN-gated branch switching, schema validation, local backups, and crash-safe restore.
- **Internationalization**: Live language switching across English, German, Turkish, and Arabic (RTL).

## Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| **UI Framework** | Flutter (3.50) & Dart (3.14) | Cross-platform tablet UI, responsive RTL layouts, and business logic |
| **State & Routing** | Riverpod 3 & GoRouter | Reactive state management (`Notifier`/`AsyncNotifier`) and role-gated navigation |
| **Local Persistence** | Drift ORM & SQLite | Type-safe relational storage (Schema v11, 19 tables) and versioned migrations |
| **Security** | bcrypt | Local PIN hashing with digit/length policies and persistent lockout protection |
| **PDF Generation** | `pdf` & `printing` | Offline report generation using bundled TrueType fonts (including Arabic) |
| **Native Android** | Kotlin (`MethodChannel`) | Storage Access Framework (SAF) file transport, `StatFs` space checks, app info |
| **CI / Automation** | GitHub Actions | Automated code generation checks, static analysis, and test execution |

## System Architecture

Fadio enforces a strict unidirectional dependency flow (**Presentation → Domain → Data / Core**). UI screens never access SQLite or filesystem APIs directly; all operations pass through Riverpod providers, Domain Use Cases, and repository interfaces. Experimental cloud-sync scaffolding (Supabase) is disabled by default via a compile-time feature flag and is not wired into the active data flow.

```mermaid
flowchart TB
    P["Presentation Layer\n(Flutter UI, Design Tokens, Riverpod 3, GoRouter)"] --> D["Domain Layer\n(Use Cases, Policies, Repository Interfaces)"]
    I["Data & Core Layer\n(Local Repositories, Drift / SQLite v11, Backup Journal, Offline PDF, Kotlin SAF)"] -. implements .-> D
    X["Cloud Sync Module (Supabase)\nDisabled by default / not wired"] -. inactive .-> D
```

See [docs/architecture.md](docs/architecture.md) for the full layered architecture, core business workflow, and crash-safe recovery diagrams.

## Engineering Challenges

1. **Crash-Safe Backup, Restore & Interrupted-Operation Recovery**: A 5-phase disk journal (`BackupOperationJournal`), `DatabaseOperationGate` write-drain, protected SHA-256 safety copies, and native Kotlin SAF read-back verification prevent corrupted states if an operation is interrupted mid-flight.
2. **Backward-Compatible Migrations (Schema v2 → v11)**: Populated legacy databases are migrated on private working copies with canonical table rebuilds, timestamp-unit normalization guards, and conflict-aware unique index rollouts verified against historical schema dumps.
3. **Financial Integrity, Versioned Commissions & RTL UX**: Integer-cent arithmetic with pre-multiplication overflow bounds, versioned fixed/threshold/tiered commission models, DST-safe local day boundaries, and automated guard tests for design tokens and RTL directional APIs.

Detailed analysis (`Challenge / Approach / Trade-offs / Result`) is available in [docs/engineering-challenges.md](docs/engineering-challenges.md).

## Data Management

Fadio is built local-first: every booking, shift, expense, and closing is persisted atomically in SQLite with `PRAGMA foreign_keys = ON` and soft-delete / void-status preservation. Before any schema upgrade or restore runs, `StartupService` and `RestoreService` verify available storage, retain a hashed safety backup, and operate on an isolated working copy. Explore the abstracted schema in [docs/data-model.md](docs/data-model.md).

## Testing & Quality Assurance

- **Automated Test Suite (`flutter test`)**: **2,600 / 2,600 tests passed** in an isolated verification run on **December 18, 2026** (covering 343 test files across unit, widget, integration, architecture, and repair-tool suites).
- **Static Analysis (`flutter analyze`)**: **0 issues** verified on the same codebase snapshot.
- **Architectural Guard Tests**: Automated checks enforce design-token usage (`no_raw_colors`), directional RTL APIs (`no_physical_direction`), sanitized UI error messages (`no_raw_error_text`), localization key parity (`arb_files`), and backup layer isolation (`backup_boundaries`, `android_backup_configuration`).
- **Migration Verification**: Historical schema dumps (`v2`–`v11`) are migrated and compared structurally against freshly created `v11` databases.
- **On-Device Platform Suites**: 13 additional platform integration test suites exist in `integration_test/` for Android emulator/device execution (separate from the 2,600 `flutter test` count).
- **CI Pipeline**: GitHub Actions runs `flutter pub get`, `build_runner`, `flutter gen-l10n` diff verification, `flutter analyze`, and `flutter test --coverage` in the `Europe/Berlin` timezone on every push and pull request.

## Internationalization

Fadio supports **4 languages** synchronized across **651 localization keys**:

- **English** (`en`)
- **German** (`de`)
- **Turkish** (`tr`)
- **Arabic** (`ar`) — with full Right-to-Left (RTL) layout mirroring, `NotoSansArabic` bundled font support, and bidirectional isolation for numeric currency/time displays (see [Arabic RTL Screenshot](assets/screenshots/08-arabic-rtl.png)).

*Note: All 651 keys are structurally verified in CI, while Turkish and Arabic translations remain pending formal native-speaker editorial review.*

## My Contribution

I came up with Fadio and worked with two barbershops to understand how staff share a tablet at the counter. I guided the design of the tablet interface, which assigns a separate color to each active team member, so staff can switch between people while recording services and tips.

I turned the shops’ requirements into tasks for AI coding agents, coordinated delivery and worked directly with both shops during the pilot.

## AI-Assisted Development

A substantial portion of Fadio's source code and automated test suite was implemented using AI coding agents under a structured engineering process:

- **Specification-Driven Workflow**: Features were prepared sequentially (`specify → clarify → plan → tasks → analyze`) before implementation.
- **Task Decomposition & Guardrails**: Agents operated within documented project constraints (clean architecture boundaries, integer-cent rules, localization parity) enforced by automated tests.
- **Iterative Verification**: Milestones were gated on passing static analysis (`flutter analyze`), full `flutter test` runs, and emulator UI checks rather than unverified code generation.

## Current Status & Roadmap

- **Implemented**: Core shop workspace, employee/shift management, expenses & recurring expenses, tiered/threshold/fixed commissions, 6 reports + offline PDF export, guided daily closing, multi-branch tablet binding, crash-safe local backup/restore, 4-language & RTL support.
- **Pilot Testing**: Active evaluation in two barbershop locations (owner-reported).
- **In Progress**: Native-speaker review of Turkish/Arabic copy and pilot migration tooling stabilization.
- **Planned**: Multi-tenant server authentication and Row-Level Security (RLS) before enabling cloud sync, encrypted off-device backups, and store release configuration.

## Source Code Availability

Fadio is a proprietary software product. Its source repository remains private, and this repository serves solely as a public engineering case study and portfolio presentation.

## Author

**Yamen Sandakli**  
B.Sc. Artificial Intelligence Student · BTU Cottbus-Senftenberg, Germany  
[GitHub](https://github.com/YamenSA) · [LinkedIn](https://www.linkedin.com/in/yamen-sandakli-2b3401320/)

[← Back to Portfolio](../README.md)
