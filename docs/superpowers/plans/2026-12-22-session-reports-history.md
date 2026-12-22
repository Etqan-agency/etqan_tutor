# Session Reports History Implementation Plan

**Goal:** A list of one student's session reports for the office, the teacher and (behind a switch) the student.

**Architecture:** One read endpoint in scheduling, scoped with `scope_for` and filtered with `filter_sessions`. One dashboard component, `ReportHistory`, used on three screens.

**Spec:** `docs/superpowers/specs/2026-12-22-session-reports-history-design.md`

**Branches:** `feat/session-reports-history` in `backend`, `dashboard` and meta.

- [x] **1. Backend.** Failing tests in `scheduling/tests/test_report_history.py` (roles, scope, switch, filters, order, cancelled, query count), then the switch in `platform/features.py`, `services.report_history()`, `payloads.report_history_row`, `ReportHistoryView` at `reports/`. Add the route to `access/tests/test_routes.py` and the default to `platform/tests/test_features.py`.
- [x] **2. Dashboard.** Failing tests, then `ReportHistory` with api, query and types; the teacher's tabs; the student's route and nav item; the profile card; the form text. Copy in en, ar and es.
- [x] **3. Docs.** `docs/features/sessions.md`, `docs-site/src/data/features.json` (`dump_features`).
- [ ] **4. Verify.** Scheduling, access and platform tests; `lint-imports`; ruff; full dashboard suite, `tsc` and lint; code review; PRs.
