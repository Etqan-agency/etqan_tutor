# Teacher salary card — design

Date: 2026-12-22. Size: small change. Approved in conversation (salary card + remind
button brainstorm).

## Intent

Teachers see their month as it goes, the way the Quran Planet card does: hours taught and
left, absences, attendance, salary so far and the expected salary for the month, bonuses
and fines. Today only the office sees these numbers (Payroll → Projections); a teacher sees
pay only on an issued payslip after the month ends.

## Goals

- New switch `teacher_salary_card` (group "money", `built=True`, off by default, no
  `requires`; en "Teacher salary card", ar "بطاقة راتب المعلم", `doc="features/payroll"`).
- `GET /api/v1/payroll/my-month/`: teacher only (`IsTeacher`, `FeatureOn`), their own
  numbers for the current month on the academy's calendar. Office users get 403.
- A "My month" card on the teacher's home page (above "Today's sessions"), shown only
  while the switch is on.

## The numbers (current month, the teacher's own sessions)

| Field | Meaning |
|---|---|
| `taken_minutes` | the "so far" build's session lines (what pays now), counted once per class (carrier and one-to-one lines; member lines skipped) |
| `remaining_minutes` | the projected build's scheduled session lines, once per class (the projection's `scheduled_minutes`) |
| `absent_minutes` | the month's sessions with `rules.TEACHER_AWAY`, once per class |
| `held_sessions`, `held_minutes` | while `reports_required_for_pay` is on: `rules.HELD` sessions that are not on the "so far" lines; minutes once per class. 0 otherwise |
| `total_minutes` | taken + remaining + absent + held |
| `attended_percent` | taken ÷ (taken + absent) × 100, rounded down; `null` when both are 0 |
| `earned_minor` | the "so far" build's net (= projection "earned so far") |
| `projected_minor` | the projected build's net (= projection "projected") |
| `bonuses_minor`, `deductions_minor` | the "so far" build's bonuses and deductions (deductions include missing-report lines) |
| `currency` | the teacher's `pay_currency` |
| `missing_rate` | the projected build's `missing_rate` |
| `year`, `month` | the month shown |

"Once per class" uses `rules.group_key` (group bundle + start + minutes); a one-to-one
session is its own class. A fixed-salary teacher needs no special case: the build already
puts the fixed line into net.

## Card (dashboard)

The hours as `H:MM`. Earned and Estimated as money in the teacher's currency, with Bonus
and Fines chips. "Waiting for a report: N" links to `/teaching/reports`, shown only when
N > 0. While `missing_rate`: "Your rate is not set yet — ask the office" in place of the
money. "Salary till today" links to `/teaching/payslips`. Copy in en, ar, es.

## Non-goals

- No past months (the issued payslip covers those), no history chart.
- No office view change; no currency conversion.
- No per-session breakdown on the card.

## Approaches

- **Reuse the projection's two builds for one teacher (picked).** It shares one arithmetic
  with payslips and the office projection, so the card can never disagree with them.
- Open the office projection endpoint to teachers, scoped to their row. Rejected: it
  carries other teachers' totals and the office-only CSV, and it lacks the hours breakdown.
- Compute the hours in the dashboard from the sessions list. Rejected: it would duplicate
  the pay rules (weights, holds, group classes) in TypeScript.

## Left to the builder

- Service name and dataclass (in `payroll/services/projections.py`, exported from
  `payroll.services`); the endpoint's payload function; the card component's markup.
- Docs: `docs/features/payroll.md` (API row, switches row, dashboard row) and
  `docs-site/src/data/features.json` (`dump_features`).
