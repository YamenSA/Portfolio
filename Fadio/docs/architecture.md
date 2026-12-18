# System Architecture

Fadio is built as an **offline-first, layered Flutter application** using a strict unidirectional dependency flow: **Presentation → Domain → Data / Core**. All core operational workflows read from and write to a local SQLite database without requiring network connectivity.

## 1. Layered System Architecture

```mermaid
flowchart TB
    subgraph Presentation["Presentation Layer (Flutter Tablet UI)"]
        UI["Shop & Admin Screens\n(Landscape 1280x800+, RTL-ready)"]
        Tokens["Fadio Design System\n(Tokens, Custom Components)"]
        State["Riverpod 3 State\n(Notifier / AsyncNotifier)"]
        Router["GoRouter + AdminIdleGuard\n(Role-gated ShellRoute)"]
    end

    subgraph Domain["Domain Layer (Pure Dart Business Logic)"]
        UseCases["Use Cases\n(Booking, Shifts, Commissions, Closing, Backup)"]
        Policies["Domain Policies\n(PIN Rules, Last-Admin Guard, Money Limits)"]
        RepoIf["Repository Interfaces & Unit of Work"]
    end

    subgraph DataCore["Data & Core Infrastructure"]
        LocalRepos["Local Repositories & DAOs"]
        DriftDB["Drift ORM + SQLite (Schema v11, 19 Tables)"]
        Backup["Backup, Restore & 5-Phase Journal Services"]
        PDF["Offline PDF Renderer\n(Bundled Fonts incl. Arabic)"]
        Android["Native Android (Kotlin MethodChannels)\nSAF File Transport, StatFs, App Info"]
    end

    subgraph Disabled["Experimental / Disabled by Default"]
        Cloud["Cloud Sync Module (Supabase)\nDisabled via Feature Flag (not wired into data flow)"]
    end

    UI --> State
    UI --> Tokens
    Router --> State
    State --> UseCases
    UseCases --> Policies
    UseCases --> RepoIf
    LocalRepos -. implements .-> RepoIf
    LocalRepos --> DriftDB
    Backup --> DriftDB
    Backup --> Android
    State --> PDF
    Cloud -. "Not wired in production" .-> RepoIf
```

### Architectural Boundaries & Design Decisions

1. **Strict Layer Separation**: The Presentation layer communicates exclusively through Riverpod providers and Domain Use Cases / Repository interfaces. Direct imports of Drift, `dart:io`, or backup storage internals inside `lib/presentation/` are blocked by automated architecture tests.
2. **Offline-First Local Persistence**: All active repositories (`Local*Repository`) persist directly to SQLite via Drift DAOs. Bundled TrueType fonts (`Poppins`, `PlayfairDisplay`, `Roboto`, `NotoSansArabic`) ensure both the UI and PDF exports work with zero network access.
3. **Explicitly Disabled Cloud Sync**: Although experimental Supabase sync scaffolding exists behind a compile-time feature flag (`kCloudSyncEnabled`), it is disabled by default and not wired into the repository providers. Multi-tenant server authentication and RLS isolation are deferred to a future SaaS phase.
4. **Native Android Integration (Kotlin)**: Platform-specific operations—Storage Access Framework (`ACTION_CREATE_DOCUMENT` / `ACTION_OPEN_DOCUMENT`) streaming with SHA-256 read-back verification, `StatFs` storage checks, and package version queries—are isolated behind typed `MethodChannel` bridges in `MainActivity.kt` and `BackupDocumentTransport.kt`.

---

## 2. Core Business Workflow

The primary shop workflow is optimized for a shared tablet used by multiple barbers during a shift, transitioning cleanly into administrative reporting and end-of-day closing.

```mermaid
flowchart LR
    A["1. Clock-In & Color Selection\n(PIN + Unique Employee Color)"] --> B["2. Shop Workspace\n(Select Active Barber)"]
    B --> C["3. Service Selection\n(Categorized Service Grid)"]
    C --> D["4. Payment & Tip\n(Cash / Card + Separate Tip)"]
    D --> E["5. Atomic Persistence\n(SQLite Transaction + 10s Undo)"]
    E --> F["6. Reporting & Commissions\n(Multi-Period KPIs, Tiered Models)"]
    F --> G["7. Guided 4-Step Daily Closing\n(Drafts, Open Shifts, Cash Count, Snapshot)"]
    G --> H["8. Offline PDF Export\n(Localized Reports incl. Arabic)"]
```

---

## 3. Crash-Safe Startup, Migration & Restore Pipeline

Because a local tablet database holds irreplaceable operational records, Fadio routes all schema upgrades and backup restores through a pre-database startup gate (`StartupService`) and a 5-phase disk-journaled exchange (`BackupOperationJournal`).

```mermaid
flowchart TD
    Boot["App Launch / Restore Request"] --> Gate["BackupOperationCoordinator\n(Single-Flight Exclusion)"]
    Gate --> Recover{"Pending Journal\nin Operations Dir?"}
    Recover -- "Yes (Interrupted)" --> Resume["Resume or Roll Back\nUsing Retained Files & SHA-256"]
    Recover -- "No" --> Inspect["Inspect Live DB Schema Version"]
    Inspect -- "Current (v11) or Fresh" --> OpenLive["Open Live SQLite + FK Repair"]
    Inspect -- "Legacy (v2 - v10)" --> SpaceCheck["Native StatFs Storage Check"]
    SpaceCheck -- "Sufficient" --> SafetyCopy["Create Protected Safety Backup\n+ SHA-256 Digest"]
    SafetyCopy --> WorkingCopy["Migrate Private Working Copy\n(Never Mutate Live DB Directly)"]
    WorkingCopy --> Exchange["5-Phase Journaled File Exchange\nprepared -> old-retained -> installed -> verified -> completed"]
    Exchange -- "Verified" --> OpenLive
    Exchange -- "Failure" --> Rollback["Restore Protected Safety Copy\n& Block Unsafe Startup"]
```

### Key Reliability Guarantees

- **Drain Before Replace**: During an in-app restore, `DatabaseOperationGate` blocks new writes, drains active database operations, closes live connections, and locks the UI until the exchange and session verification complete.
- **No In-Place Live Migrations**: Schema upgrades (`v2 → v11`) always execute on a private working copy after a protected safety backup is hashed and persisted.
- **Android Auto-Backup Disabled**: Android's OS-level cloud backup and device transfer are explicitly disabled in the manifest (`allowBackup="false"`) and verified by architecture tests so uncoordinated OS restores cannot corrupt SQLite/WAL state.
