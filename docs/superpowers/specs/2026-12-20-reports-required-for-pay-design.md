# Reports required for pay — design

Date: 2026-12-20. Size: small change.

## Intent

An academy can stop teachers from skipping session reports: with the switch on, a class
that owes a report counts toward the teacher's pay only once its report is written. Each
academy chooses (off by default). Pairs with a later piece, the teacher's own salary card
(hours and salary so far vs expected), which reuses `payroll.services.projections`.

## Goals

- New feature switch `reports_required_for_pay` (group "money", `requires=("session_reports",)`,
  off by default, `doc="features/payroll"`).
- While on, a session that owes a report and has none is left out of pay: no payslip line,
  not in hours, not in the "so far" or projected totals.
- "Owes a report" is the existing definition (`rules.REPORT_OWED`: completed, student
  present, teacher present or not marked). A class the student missed pays as today
  and needs no report.
- Writing the report brings the class back automatically, no grace window and no 24 h wait:
  drafts and the projection are rebuilt from live data.
- Generate reports a fifth list, `held_for_report` (teacher name, sessions), next to
  `missing_rate` / `unpaid_sessions`, so the office sees what was held back. The payslip
  list's generate result shows it.

## Non-goals

- No "closed" state on reports: a written `SessionReport` is the closed report.
- No change to session status, attendance, package consumption, notifications or the
  student's history (that is why option C was rejected).
- No new teacher screen: teachers already have the missing-reports list
  (`teaching.reports`). The salary card is a separate piece of work.
- No per-academy setting beyond the switch.

## Rules

- **After issue:** issue locks only the sessions it paid. A held session stays unlocked; if
  its report is written after the month is issued, the class shows up in the next
  generate's `unpaid_sessions` and is paid by an adjustment, the same as any class that
  became payable after issue.
- **With `report_deductions` also on:** a held class is not paid, so it gets no deduction.
  Once its report exists it is no longer missing, so it pays in full. The two switches don't
  stack.
- **Group classes (per-class pay):** a class is held whole when it owes a report and none
  of its owed rows has one; otherwise all its rows stay and it pays once, as without the
  switch (with `report_deductions`, its missing reports are deducted as usual). *(Changed
  after review: dropping held rows one by one let a class pay at an absent member's lower
  weight, or vanish after issue unannounced.)*

## Approaches

- **A. New switch, report is a pay condition (picked).** One condition added to the pay
  rule, one generate list. It reads as "not counted", which is what was asked for.
- B. Reuse `report_deductions` at 100 %. Rejected: it has a built-in 24 h grace, and the
  payslip would read "paid, then deducted 100 %", which looks like a fine rather than "not
  counted".
- C. Don't complete a session until its report exists. Rejected: completion uses up the
  student's package sessions and drives notifications and the student's history, so a
  teacher's lapse would corrupt the student's records.

## How (decided)

- Payroll keeps reading sessions only through `scheduling.services.payroll_sessions` and
  filters them by field lookups, as it already does for reports
  (`build.py:_counters` filters `report__isnull=False`). The held condition is one more
  `Q` in `payroll/services/rules.py`. `lint-imports` must stay green.
- The condition joins `rules.pay_rule` via the effective settings
  (`services/settings.py:effective_settings` gains a `reports_required` flag read from the
  switch). That way discovery, build, issue and projection all read it from one place.

## Left to the builder

- Exact shape of the scheduling helper and the generate-result payload.
- Dashboard: render `held_for_report` in the generate result, with strings in
  `locales/<lng>/payroll.json`.
- Docs: `docs/features/payroll.md` (pay rule, switches table, generate lists) and
  `docs/features/feature-toggles.md`.
- Tests: switch off means no change; on means held then released by writing a report;
  absent student is unaffected; issued month goes to `unpaid_sessions`; combined with
  `report_deductions`; group class; projection.
