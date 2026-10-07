# TimeFlow Project Wiki

**Latest production release:** `v1.1.0`  
**Integration branch:** `develop`  
**Current phase:** Phase 3 — Reminders & Notifications  
**Phase 3 status:** foundational implementation merged; lifecycle wiring and release validation pending

## Product

TimeFlow is a local-first Flutter application for Android and iOS that records actual working time, planned working hours, reminders, reports, exports, and optional synchronization.

## Architecture

```text
presentation → domain ← data
```

- Flutter/Dart mobile application
- Riverpod state management and dependency injection
- Drift/SQLite local database
- GoRouter navigation
- UTC timestamps for actual sessions
- Local-day/minute-of-day values for planned schedules
- Local database remains the source of truth
- Cloud sync is optional and deferred

## Releases

| Release | Phase | Status |
|---|---|---|
| `v1.0.0` | Phase 1 — Work sessions and Today | Released |
| `v1.1.0` | Phase 2 — Planning and Calendar | Released |
| `v1.2.0` | Phase 3 — Reminders | Pending |
| `v1.3.0` | Phase 4 — Reports and export | Planned |
| `v1.4.0` | Phase 5 — Backup and hardening | Planned |
| `v2.0.0` | Phase 6 — Optional cloud sync | Planned |

## Completed Phase 1

- Start/stop work sessions
- Drift/SQLite persistence
- UTC timestamps and local-day bucketing
- Crash-safe timer derived from persisted timestamps
- Today history and daily total
- Restart/background/phone-lock recovery
- Single active session enforced at UI and database level
- Unit, repository, widget, and device integration tests

## Completed Phase 2

- `PlannedBlock` and `WeeklyTemplate` domain models
- Database schema version 2 and migration
- Planning repository and CRUD operations
- Weekly template materialization
- `/today` and `/calendar` routes
- Calendar screen with planned-block add/edit/delete
- Planned-versus-actual daily summaries
- Android emulator validation for work and planning flows

Phase 2 project: [TimeFlow — Phase 2](https://github.com/users/calojamatt/projects/4)

Issues: [#54](https://github.com/calojamatt/timeflow/issues/54)–[#60](https://github.com/calojamatt/timeflow/issues/60)

## Phase 3 implementation

Phase 3 project: [TimeFlow — Phase 3](https://github.com/users/calojamatt/projects/5)

### Merged

- [#71](https://github.com/calojamatt/timeflow/issues/71) Reminder service boundary
- [#72](https://github.com/calojamatt/timeflow/issues/72) Persisted reminder preferences
- [#73](https://github.com/calojamatt/timeflow/issues/73) Android/iOS local notification adapter
- [#74](https://github.com/calojamatt/timeflow/issues/74) Planned shift reminder scheduler
- [#77](https://github.com/calojamatt/timeflow/issues/77) Forgotten open-session detection

### Remaining

- Wire scheduling into Calendar and app lifecycle
- Wire forgotten-session checks into launch/resume
- Handle notification response deep links to `/today` and `/calendar`
- Add platform integration tests and permission validation
- Create `v1.2.0-rc.1`, release PRs, and final `v1.2.0` tag

## Phase 4 — Reports and export

1. SQL daily/weekly/monthly aggregation queries
2. Report domain models and variance rules
3. Reports screen and date-range navigation
4. Historical edit/delete with overlap validation
5. CSV export and sharing
6. Android/iOS report validation

Exit gate: reports reconcile with stored data, edits preserve invariants, and CSV export is portable.

## Phase 5 — Backup and release hardening

1. Versioned backup format
2. Local backup creation
3. Restore validation and rollback safety
4. Cross-version migration tests
5. Data deletion and privacy controls
6. Accessibility, localization, performance, and battery review
7. Store signing and release preparation

Exit gate: users can safely recover data and the app is ready for public distribution.

## Phase 6 — Optional cloud synchronization

Cloud synchronization starts only after local backup is stable and the following are approved:

- Backend and hosting model
- Authentication and device identity
- Sync protocol and conflict resolution
- Offline queue and retry policy
- Encryption and key management
- Delete propagation and retention

The app must remain fully useful offline and sync must be disableable without data loss.

## Delivery gate

Every phase follows:

```text
issues → tests → PRs → CI → Android validation → iOS validation →
release branch → RC tag → release PRs → production tag → handoff
```

A phase is complete only when its acceptance criteria, unit/integration/widget/screen tests, CI, device validation, documentation, release candidate, and production tag are complete.

## Documentation

- [Whole-project implementation plan](https://github.com/calojamatt/timeflow/blob/develop/docs/implementation-plan.md)
- [Implementation roadmap](https://github.com/calojamatt/timeflow/blob/develop/docs/implementation-roadmap.md)
- [Phase 2 implementation](https://github.com/calojamatt/timeflow/blob/develop/docs/phase-2-implementation.md)
- [Phase 3 implementation](https://github.com/calojamatt/timeflow/blob/develop/docs/phase-3-implementation.md)
- [Phase 4 implementation](https://github.com/calojamatt/timeflow/blob/develop/docs/phase-4-implementation.md)
- [Phase 5 implementation](https://github.com/calojamatt/timeflow/blob/develop/docs/phase-5-implementation.md)
- [Phase 6 implementation](https://github.com/calojamatt/timeflow/blob/develop/docs/phase-6-implementation.md)
- [Architecture overview](https://github.com/calojamatt/timeflow/blob/develop/docs/architecture/overview.md)

## Validation environment

Development machine: Fedora Linux 44, Lenovo Legion 5, Ryzen 7 5800H, 32 GiB RAM. Android validation uses the Pixel 10 Pro AVD. iOS validation requires macOS/Xcode.
