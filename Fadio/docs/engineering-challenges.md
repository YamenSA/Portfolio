# Engineering Challenges

This document highlights three core engineering challenges solved in Fadio, based on the implemented codebase and verified test suite.

---

## 1. Crash-Safe Local Backup, Restore & Interrupted-Operation Recovery

### Challenge

In an offline-first shared-tablet environment, the local SQLite database (including its Write-Ahead Log files) is the primary system of record. Standard file copies or in-place restores risk leaving a corrupted database if the Android process is killed mid-write, storage runs out mid-operation, or a user attempts a restore while active bookings or background jobs are still writing to SQLite.

### Approach

Fadio implements a coordinated, crash-recoverable backup and restore pipeline rather than direct file replacement:

- **Single-Flight Exclusion & Operation Drain**: `BackupOperationCoordinator` rejects concurrent backup, restore, or migration requests, while `DatabaseOperationGate` blocks new application writes and drains in-flight database operations before closing live Drift connections.
- **Protected Safety Backup & Working Copy**: Before any schema upgrade or restore, `BackupArchiveService` creates a protected safety copy of the live database with a SHA-256 digest after checking available disk space via Android's `StatFs` (`MainActivity.kt`). Validation and migrations run exclusively on a private working copy.
- **5-Phase Disk Journal**: `BackupOperationJournal` writes an atomic JSON journal (`write` → `flush` → `rename`) tracking five explicit phases (`prepared` → `old-retained` → `installed` → `verified` → `completed`). On every app launch, `StartupService` inspects the journal before Drift opens any connection and deterministically rolls back or completes interrupted exchanges using the retained files and SHA-256 checksums.
- **Verified Native SAF Transport**: `BackupDocumentTransport.kt` streams external exports and imports over Android's Storage Access Framework in 64 KB chunks (capped at 1 GiB) with `fsync` and a full SHA-256 read-back verification before confirming an export; failed exports delete the incomplete SAF document.
- **OS Auto-Backup Disabled**: Android's `allowBackup="false"` and explicit exclusion rules (`backup_rules.xml`, `data_extraction_rules.xml`) prevent uncoordinated OS-level file restores.

### Trade-offs

- **Storage Overhead**: Retaining safety backups and temporary working copies requires sufficient free device storage (at least enough headroom for the database copy, enforced prior to execution).
- **Complexity vs. Simplicity**: Maintaining a 5-phase journal and pre-Drift startup gate adds substantial infrastructure code compared to standard `flutter_drift` initialization, and directory-level `fsync` on Windows test hosts is constrained by `dart:io` platform differences.
- **Local Scope**: Backups remain local or user-exported files; automatic off-device cloud backup is not yet active.

### Result

The backup, restore, journal recovery, and transport boundaries are covered by dedicated unit, integration, and on-device Android integration test suites (`backup_roundtrip_test.dart`, `backup_exchange_service_test.dart`, `android_backup_configuration_test.dart`, and platform suites in `integration_test/`).

---

## 2. Backward-Compatible Offline Database Migrations (Schema v2 → v11)

### Challenge

Existing pilot installations run older database schemas while new releases add voiding snapshots, expense templates, revenue corrections, multi-branch defaults, unique constraints, original clock-time preservation, versioned commissions, and daily closings. A naive `ALTER TABLE` sequence fails on populated SQLite tables (for example, adding `NOT NULL` columns without defaults or encountering legacy mixed timestamp units where expenses used Unix seconds while transactions used Unix milliseconds).

### Approach

- **Incremental Versioned Upgrades**: `AppDatabase` tracks `kFadioDatabaseSchemaVersion = 11` and supports verified upgrade paths from `v2` through `v11` (`kOldestBackupSchemaVersion = 2`).
- **Canonical Table Rebuilds & Backfills**: For legacy upgrades (`from < 5`), `AppDatabase` backfills semantic defaults (`status = 'completed'`, `service_name_snapshot`, `category_name_snapshot`), normalizes legacy millisecond expense timestamps to Unix seconds via an idempotent guard, and rebuilds affected tables using Drift's `TableMigration` followed by `PRAGMA foreign_key_check`.
- **Conflict-Aware Constraint Rollout**: When introducing unique constraints (such as one open shift per employee in `v9` or unique employee numbers per branch in `v8`), migrations either deterministically close duplicate stale shifts while preserving auditability or defer index creation until duplicates are resolved, rather than crashing startup.
- **Generated Schema Verification**: `drift_schemas/` stores historical JSON schema dumps (`v2`–`v11`) and generated test models (`test/generated_migrations/`). Upgrade tests populate realistic historical databases and verify structural equality against freshly created `v11` schemas.

### Trade-offs

- **Maintenance Discipline**: Every schema change requires updating the schema version, upgrade step, schema dump, generated migration models, backup validator profiles, and historical upgrade tests together.
- **Legacy Exception Handling**: Supporting an early pilot schema variant (`Pilot-9p`) required an explicit, isolated import path rather than relaxing general schema validation.

### Result

Schema upgrades from `v2` through `v11` are verified against populated historical fixtures in the automated integration test suite (`schema_v9_upgrade_test.dart`, `schema_v10_upgrade_test.dart`, `schema_v11_upgrade_test.dart`, `backup_historical_migration_test.dart`), confirming preserved records and schema parity with fresh installations.

---

## 3. Financial Data Integrity, Versioned Commissions & Bidirectional RTL Tablet UX

### Challenge

Barbershop operations combine sensitive financial calculations (cash vs. card revenue, separate tips, cash count discrepancies, multi-tier monthly commissions) with a shared-tablet UI used simultaneously by multiple barbers in both LTR languages (German, English, Turkish) and RTL (Arabic). Floating-point rounding errors, mutable catalog names, midnight/DST boundary bugs, or broken RTL mirroring directly impact daily operations.

### Approach

- **Integer-Cent Arithmetic & Overflow Guards**: All monetary values use `int` cents (`MoneyParser.parseCents`, `CurrencyFormatter`), bounded to `999,999,999` cents and `9,999` expense quantities checked prior to multiplication (`money_limits.dart`). Commission rates use basis points (`10,000 = 100.00%`) with commercial half-cent rounding.
- **Versioned Commission Models**: `commission_model_versions`, `commission_tiers`, and `commission_assignments` support `fixed_rate`, `tiered`, and `threshold` models effective by business month and revision, calculating commissions strictly on service revenue excluding tips.
- **Local Timezone Day Boundaries**: `DateTimeUtils` computes half-open `[start, endExclusive)` ranges in local shop time while storing UTC instants, ensuring late-evening bookings and Daylight Saving Time transitions are attributed to the correct business day.
- **Enforced Design Tokens & RTL Guards**: UI colors live exclusively in `FadioColors`, and layout components use Flutter's `Directional` APIs (`EdgeInsetsDirectional`, `AlignmentDirectional`, `BorderDirectional`) with explicit `LtrText` / bidi isolation for numeric amounts and currency values inside Arabic RTL views. Automated guard tests (`no_raw_colors_test.dart`, `no_physical_direction_test.dart`, `arb_files_test.dart`) enforce these rules on every CI run.

### Trade-offs

- **Multi-Currency Scope**: Currency formatting and limits are currently designed around EUR-cent workflows (`€`).
- **Tablet-First Layout**: The split-column workspace and admin shell are optimized for landscape tablets (`1280×800` at text scales `1.0` and `1.3`) rather than narrow portrait smartphones.
- **Translation Review**: All 651 localization keys are synchronized across four languages, though Turkish and Arabic translations have not yet undergone formal native-speaker editorial review.

### Result

Financial invariants, DST/midnight boundaries, commission calculations, and RTL layout/touch-target compliance (`>= 48 dp` across `1.0` and `1.3` text scales) are continuously verified by unit, widget, and guard tests in CI.
