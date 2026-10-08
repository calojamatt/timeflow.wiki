# TimeFlow — Project, Implementation & Release Status

**Status date:** 2026-10-08
**Latest source release:** [`v1.4.0`](https://github.com/calojamatt/timeflow/releases/tag/v1.4.0)

**RC:** `v1.4.0-rc.1`

**Integration branch:** `develop`
**Product status:** Phase 5 implementation and source release complete; signed store artifacts and iOS validation remain owner/platform gated. Phase 6 cloud sync is intentionally deferred.

## Product overview

TimeFlow is a local-first Flutter application for Android and iOS. It tracks actual work sessions separately from planned work, supports reminders, reports, portable export, and local backup/restore. The UI is available in English and Spanish. The SQLite database on the device remains the source of truth; the app needs no account or network connection for its core workflows.

## Architecture and data model

```text
presentation → domain ← data
```

- **Presentation:** Flutter screens, GoRouter navigation, Riverpod state/controllers.
- **Domain:** work sessions, planning, reminders, reports, backup validation, and repository contracts.
- **Data:** Drift/SQLite repositories and platform boundaries for notifications, files, and sharing.
- Actual sessions store UTC instants and a device-local start-day bucket. Planned blocks use local day/minute values.
- The timer is calculated from persisted timestamps; it does not depend on a continuously running background counter.
- Database schema is version 3. The portable backup envelope has its own version and accepts database schemas 1–3.

## Phase and release history

| Phase | Release | Status | Main delivery |
|---|---|---|---|
| 0 — Product blueprint | — | Complete | Product scope, architecture, ADRs, roadmap, and definition of done |
| 1 — Work Session Engine + Today | [`v1.0.0`](https://github.com/calojamatt/timeflow/releases/tag/v1.0.0) | Released | Start/stop, local persistence, crash-safe elapsed timer, Today history/totals |
| 2 — Planning & Calendar | [`v1.1.0`](https://github.com/calojamatt/timeflow/releases/tag/v1.1.0) | Released | Planned blocks, weekly templates, calendar, planned-versus-actual daily totals |
| 3 — Reminders | [`v1.2.0`](https://github.com/calojamatt/timeflow/releases/tag/v1.2.0) | Released | Local notification adapter, reminder preferences, shift/forgotten-session scheduling, deep links |
| 4 — Reports & Export | [`v1.3.0`](https://github.com/calojamatt/timeflow/releases/tag/v1.3.0) | Released | Daily/weekly/monthly reports, history correction, CSV export/share |
| 5 — Backup & Release Hardening | [`v1.4.0`](https://github.com/calojamatt/timeflow/releases/tag/v1.4.0) | Source released; distribution gates remain | Versioned backup/restore, privacy deletion, English/Spanish UI, signing safeguards |
| 6 — Optional Cloud Sync | planned `v2.0.0` | Deferred | Requires approved sync requirements, security model, and backend decisions |

### Phase 1 — Work Session Engine + Today

- Work sessions are durable records with UTC start/end instants, optional notes, and a local-day bucket.
- Drift/SQLite persistence, a database invariant allowing at most one open session, and recovery after app restart/backgrounding.
- Today view displays running elapsed time, past sessions, and daily total.
- Tests cover domain behavior, persistence, recovery, screen flows, and start/stop interactions.

### Phase 2 — Planning & Calendar

- `PlannedBlock` and `WeeklyTemplate` are independent from actual sessions.
- Calendar CRUD and weekly template application create date-specific plans.
- Daily planned, actual, and variance values are available without network access.
- Schema migration, repository, domain, widget, and integration coverage were added.

### Phase 3 — Reminders

- Persisted reminder settings and local notifications on Android/iOS.
- Planned shift reminders and forgotten-open-session detection.
- Notification payloads navigate to Today or Calendar; desktop/test platforms use a safe fake service.
- Automated tests and Android build/device validation passed. iOS device validation remains blocked by the lack of macOS/Xcode.

### Phase 4 — Reports & Export

- SQLite period aggregation for actual sessions and planned blocks, including an open session through the injected current time.
- Day/week/month selection, date-range navigation, actual/planned/variance values, and per-day session detail.
- Closed historical sessions can be edited or deleted. Invalid durations and overlaps are rejected transactionally; open sessions cannot be modified through history.
- CSV uses UTF-8, RFC 4180-compatible quoting, CRLF endings, local date/time presentation, duration seconds, and notes. The native share sheet hands the export to a destination selected by the user.
- PRs #93–#97 delivered the phase slices. Release PRs #98/#99 were regular merge commits; `v1.3.0-rc.1` and `v1.3.0` were tagged.

### Phase 5 — Backup & Release Hardening

- Portable `timeflow-backup` JSON format version 1 includes export time, source database schema, sessions, planned blocks, weekly templates, and reminder preferences.
- Imports support source schema versions 1–3; older versions receive compatible empty/default tables. Corrupt, unsupported, overlapping, or multiple-open-session data is rejected before changes.
- Restore validates first and replaces all four data sets in one SQLite transaction, preserving prior data on a write failure.
- Native file picker/share flow, confirmation before destructive restore, and atomic clear-all-local-data action. Clear also cancels scheduled local notifications.
- English and Spanish localization, accessible navigation labels, 1.5× text-scaling coverage, and an idle timer/ticker smoke test.
- Privacy summary and Android signing instructions are documented. Android release packaging refuses to use a debug key.
- PRs #106–#108 delivered backup, deletion, localization, and release safeguards. Release PRs #109/#110 merged to `main`/`develop`; docs PRs #111/#112 synchronized release status. `v1.4.0-rc.1` and source release `v1.4.0` exist.

### Post-release navigation refactor (develop)

- Issue [#115](https://github.com/calojamatt/timeflow/issues/115) and PR [#116](https://github.com/calojamatt/timeflow/pull/116) added a persistent four-destination bottom bar to Time Clock, Calendar, Reports, and Backup.
- The selected route is highlighted in the app's indigo theme. The Today screen is renamed **Time Clock** (compact tab label **Clock**).
- Calendar now has a prominent selected-day button that opens a date picker; daily plans/sessions update for the chosen day.
- This post-`v1.4.0` improvement is merged to `develop`; the `v1.4.0` source tag remains unchanged.
- The approved interactive design is in `docs/proposals/navigation-concept.html` and its preview PNG.
- Issue [#118](https://github.com/calojamatt/timeflow/issues/118) and PR [#119](https://github.com/calojamatt/timeflow/pull/119) added consistent cards to Time Clock (daily timer/total, session entries, empty state) and Calendar (day selector, existing totals, each planned block, empty state).
- PR #119 is merged to `develop`. The combined develop-to-main PR [#120](https://github.com/calojamatt/timeflow/pull/120) has passing CI and is intentionally awaiting the maintainer's manual merge; no new release tag was created for this post-release UI refinement.

## Current validation

- **Flutter automated tests:** 104 pass.
- **Static analysis:** `dart analyze` passes.
- **Android debug APK:** build passes locally and in CI.
- **Android release signing:** verified fail-closed without credentials; `flutter build apk --release` reports the required `android/key.properties` values rather than using the debug key.
- **Pixel 10 Pro AVD:** card UI was visually checked on `Pixel_10_Pro` (Android 17/API 37). Before the card refinement, app navigation, Today start/run/stop, and Calendar/date-picker E2E files passed individually. A rerun after card changes was attempted, but ADB disconnected during APK reinstall; the updated UI/widget suite and CI pass, while post-card device E2E should be repeated after the AVD is stable.
- **iOS:** device/build validation requires macOS/Xcode, which was unavailable on the implementation host.

## Open distribution gates

GitHub issue [#104 — Validate and release v1.4.0](https://github.com/calojamatt/timeflow/issues/104) remains open for external distribution validation:

1. The release owner must securely supply Android upload/release signing material in ignored `app/android/key.properties` and verify a signed AAB/APK. No private key was generated or committed, and the GitHub release has no signed production binary.
2. iOS signing/build/device validation needs a macOS/Xcode host and Apple signing credentials.
3. Repeat screen-reader and text-scale checks on stable physical/emulated devices.

These are deliberately visible blockers, not claims of successful store publication. See [`docs/android-release-signing.md`](https://github.com/calojamatt/timeflow/blob/develop/docs/android-release-signing.md), [`docs/privacy-policy.md`](https://github.com/calojamatt/timeflow/blob/develop/docs/privacy-policy.md), and [`docs/phase-5-implementation.md`](https://github.com/calojamatt/timeflow/blob/develop/docs/phase-5-implementation.md).

## Phase 6 decision

Cloud sync remains optional and deferred. The Phase 6 plan requires approved business requirements and ADRs covering authentication/device identity, backend, conflict resolution, offline queues, encryption, and retention/deletion. Until those decisions are approved, TimeFlow remains offline-first and does not transmit user data except when the user explicitly chooses a destination in the system share sheet.

## GitHub project boards

- [Phase 1](https://github.com/users/calojamatt/projects/3)
- [Phase 2](https://github.com/users/calojamatt/projects/4)
- [Phase 3](https://github.com/users/calojamatt/projects/5)
- [Phase 4](https://github.com/users/calojamatt/projects/6)
- [Phase 5](https://github.com/users/calojamatt/projects/7)

## Project documentation

- [Implementation plan](https://github.com/calojamatt/timeflow/blob/develop/docs/implementation-plan.md)
- [Whole-project roadmap](https://github.com/calojamatt/timeflow/blob/develop/docs/implementation-roadmap.md)
- [Phase 4 — Reports & Export](https://github.com/calojamatt/timeflow/blob/develop/docs/phase-4-implementation.md)
- [Phase 5 — Backup & Release Hardening](https://github.com/calojamatt/timeflow/blob/develop/docs/phase-5-implementation.md)
- [Phase 6 — Optional Cloud Sync](https://github.com/calojamatt/timeflow/blob/develop/docs/phase-6-implementation.md)
- [Architecture overview](https://github.com/calojamatt/timeflow/blob/develop/docs/architecture/overview.md)
