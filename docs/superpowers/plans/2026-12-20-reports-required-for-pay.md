# Reports Required for Pay Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add a per-academy switch `reports_required_for_pay`. While it is on, a class that owes a report and has none is left out of the teacher's pay until the report is written.

**Architecture:** There is one pay rule (`payroll/services/rules.py:pay_rule`), and build, generate discovery, the late-session check and the projection all use it. A new `HELD` Q is excluded from that rule when `PaySettings.reports_required` is set. Generate gains a `held_for_report` list with the same shape as `unpaid_sessions`, and the dashboard's generate panel renders it.

**Tech Stack:** Django + DRF (`backend/`, package `etqan`), pytest. React + TanStack + i18next (`dashboard/`), vitest.

**Spec:** `docs/superpowers/specs/2026-12-20-reports-required-for-pay-design.md`

## Global Constraints

- Feature code: exactly `reports_required_for_pay`. Group `"money"`, `built=True`, `requires=("session_reports",)`, `doc="features/payroll"`, off by default. Names: en "Reports required for pay", ar "التقارير شرط للأجر".
- "Owes a report" is exactly `rules.REPORT_OWED` (completed, student `present`, teacher `present`/`not_set`). Do not invent a second definition.
- There is no grace window. Writing the report takes effect on the next build (generate, issue or projection).
- Payroll reads sessions only via `scheduling_services.payroll_sessions` plus field lookups. Add no new cross-app import. `just check-boundaries` stays green.
- Backend coverage stays ≥ 80%. Dashboard lines/statements ≥ 80, branches/functions ≥ 70.
- Work in the `backend` and `dashboard` submodules on a `feat/reports-required-for-pay` branch each. The meta repo is already on `feat/reports-required-for-pay`.
- Leave `docs/features/feature-costs.md` and the other uncommitted meta files alone. They are the user's own work in progress.

## Review Focus

1. **Switch off:** every existing payroll test still passes unchanged, and a reportless class pays as before (Task 1 test `test_switch_off_pays_a_class_without_a_report`).
2. **Absent or excused student:** the class pays at its weight with no report (Task 1 `test_absent_student_needs_no_report`).
3. **Report written after issue:** the class shows up in the next generate's `unpaid_sessions`, not in `held_for_report` (Task 2 `test_report_written_after_issue_is_unpaid_not_held`).
4. **Per-class group pay with the carrier's report missing:** a member with a report carries the class (Task 1 `test_group_class_carried_by_a_member_with_a_report`).
5. **Both switches on (`report_deductions` too):** a held class gets no deduction line, and once its report exists it pays in full (Task 1 `test_with_report_deductions_a_held_class_is_not_also_deducted`).

---

### Task 1: The switch and the pay rule

**Files:**
- Modify: `backend/etqan/platform/features.py`. Add a `Feature(...)` right after `report_deductions`.
- Modify: `backend/etqan/payroll/services/settings.py`. Add the `PaySettings.reports_required: bool = False` field and `_switches()`.
- Modify: `backend/etqan/payroll/services/rules.py`. Add `HELD` and change `pay_rule`.
- Modify, only if they enumerate codes or counts: `backend/etqan/platform/tests/test_features.py`, `backend/etqan/academy/tests/test_features_api.py`, `backend/etqan/tenants/tests/test_admin_features.py`.
- Test: `backend/etqan/payroll/tests/test_reports_required.py` (new).

**Interfaces:**
- Produces: `rules.HELD: Q`, which is `REPORT_OWED & Q(report__isnull=True)`.
- Produces: `PaySettings.reports_required: bool`. It is `features.enabled("reports_required_for_pay")` and is read in `_switches()`, so it applies whether or not `payroll_rules` is on.
- Produces: `rules.pay_rule(pay, *, projected=False) -> Q`, the existing rule `& ~HELD` when `pay.reports_required`.

- [ ] **Step 1: Write the failing tests** in `test_reports_required.py`.

  Reuse the fixtures and helpers from `test_report_deductions.py`: `world`, `clock`, the `sessions` fixture (June sessions, clock at 1 July 09:00), `june()`, `report()`, `kinds()`, `mark`, `set_rate`. Add a fixture `required(set_features)` that runs `set_features(reports_required_for_pay=True)`. Use a rate of 1000/h; each session is 45 min, so a full line is 750.

```python
def test_switch_off_pays_a_class_without_a_report(world, sessions):
    set_rate(world.teacher, 1000); mark(sessions[0], world.teacher)
    assert [l.amount_minor for l in june(world.teacher).lines] == [750]

def test_a_class_without_a_report_is_held(world, sessions, required):
    set_rate(world.teacher, 1000)
    mark(sessions[0], world.teacher); mark(sessions[1], world.teacher)
    report(sessions[1], world.teacher)
    built = june(world.teacher)
    assert [l.session_id for l in built.lines] == [sessions[1].pk]
    assert built.gross_minor == 750

def test_writing_the_report_releases_it_before_issue(world, sessions, required, admin):
    set_rate(world.teacher, 1000); mark(sessions[0], world.teacher)
    mark(sessions[1], world.teacher); report(sessions[1], world.teacher)
    services.generate(2026, 6)
    assert Payslip.objects.get().gross_minor == 750
    report(sessions[0], world.teacher)
    assert services.issue(Payslip.objects.get(), by=admin).gross_minor == 1500

def test_no_grace_window(world, sessions, required):
    # The session ended under 24 h ago and is still held. Use hand_session
    # on 30 June at 20:00, as in test_report_deductions.
    ...
    assert june(world.teacher).lines == []

def test_absent_student_needs_no_report(world, sessions, required):
    set_rate(world.teacher, 1000)
    mark(sessions[0], world.teacher, student="absent")
    assert [l.session_id for l in june(world.teacher).lines] == [sessions[0].pk]

def test_with_report_deductions_a_held_class_is_not_also_deducted(world, sessions, required, set_features):
    set_features(payroll_rules=True, report_deductions=True)
    update_settings(by=None, report_deduction_bp=5000)
    set_rate(world.teacher, 1000); mark(sessions[0], world.teacher)
    mark(sessions[1], world.teacher); report(sessions[1], world.teacher)
    assert kinds(june(world.teacher)) == ["session"]
    report(sessions[0], world.teacher)
    built = june(world.teacher)
    assert (kinds(built), built.deductions_minor) == (["session", "session"], 0)

def test_group_class_carried_by_a_member_with_a_report(world, required, bundles_on, ...):
    # Per-class group pay (payroll_rules on, group_pay=per_class). Use
    # june_group(world, other_student); in the first class mark every row
    # present and report only the higher-id row. Expect one carrier line, on
    # that row, at the full class amount.

def test_projection_leaves_held_classes_out_of_so_far_and_projected(world, sessions, required, set_features):
    # salary_projections on, clock inside June (as in test_projections). One
    # completed class without a report, one with, and the rest scheduled.
    # The row's paid_so_far_minor counts only the reported class (750);
    # projected_minor = 750 + 750 × the scheduled rows, without the held one.
```

  Fill the `...` bodies using the existing fixtures from `test_report_deductions.py` and `test_projections.py`/`test_group_pay.py`. The comments give the assertions.

- [ ] **Step 2: Run the tests to verify they fail**

  Run: `docker compose -f docker-compose.local.yml run --rm -e DATABASE_URL=postgres://etqan:etqan@postgres:5432/etqan -e DJANGO_EMAIL_SUBJECT_PREFIX= django pytest etqan/payroll/tests/test_reports_required.py -v`

  Expected: the switch-off and absent-student tests PASS. The rest FAIL, either with an unknown feature `reports_required_for_pay` or because held classes are paid.

- [ ] **Step 3: Implement.** Add the feature entry, `PaySettings.reports_required`, the `"reports_required": features.enabled("reports_required_for_pay")` entry in `_switches()`, `HELD`, and the `pay_rule` change. If the `~HELD` negation across the reverse one-to-one gives wrong SQL, use the equivalent `Q(report__isnull=False) | ~REPORT_OWED`. The tests decide.

- [ ] **Step 4: Run the payroll and feature suites**

  Run: the same command with `etqan/payroll etqan/platform/tests/test_features.py etqan/academy/tests/test_features_api.py etqan/tenants/tests/test_admin_features.py`

  Expected: all PASS. Update any fixed feature lists or counts in those three test files.

- [ ] **Step 5: Commit** in `backend/`: `feat(payroll): reports_required_for_pay holds classes without a report`

### Task 2: The `held_for_report` list on generate

**Files:**
- Modify: `backend/etqan/payroll/services/payslips.py`. Add the `GenerateResult` fields and a `_held_rows` helper, and fill them in `generate`.
- Modify: `backend/etqan/payroll/api/payloads.py:generate_result`.
- Modify: `docs/features/payroll.md` (meta repo). Cover the pay rule bullet, the switches table row, the generate's "four lists" (now five), and the `PaySettings` switch list.
- Test: `backend/etqan/payroll/tests/test_reports_required.py` and `backend/etqan/payroll/tests/test_api.py` (generate payload).

**Interfaces:**
- Consumes: `rules.HELD`, `PaySettings.reports_required` (Task 1).
- Produces: `GenerateResult.held_for_report: list[User]` (by name, via `_by_name`) and `GenerateResult.held_details: dict[int, list[Session]]` (teacher user id → sessions, oldest first).
- Produces: the payload key `"held_for_report"` with the same shape as `"unpaid_sessions"`: `{**person(user), "sessions": [late_session_row(s), ...]}`.

- [ ] **Step 1: Write the failing tests**

```python
def test_generate_lists_held_classes(world, sessions, required):
    set_rate(world.teacher, 1000); mark(sessions[0], world.teacher)
    result = services.generate(2026, 6)
    assert result.held_for_report == [world.teacher]
    assert result.held_details[world.teacher.pk] == [sessions[0]]

def test_generate_lists_nothing_held_while_switch_is_off(world, sessions):
    set_rate(world.teacher, 1000); mark(sessions[0], world.teacher)
    assert services.generate(2026, 6).held_for_report == []

def test_report_written_after_issue_is_unpaid_not_held(world, sessions, required, admin):
    set_rate(world.teacher, 1000); mark(sessions[0], world.teacher)
    mark(sessions[1], world.teacher); report(sessions[1], world.teacher)
    services.generate(2026, 6); services.issue(Payslip.objects.get(), by=admin)
    report(sessions[0], world.teacher)
    result = services.generate(2026, 6)
    assert (result.held_for_report, result.unpaid_sessions) == ([], [world.teacher])
```

  In `test_api.py`, extend the existing generate-endpoint test pattern: with the switch on and one held class, `response.json()["held_for_report"] == [{**person, "sessions": [{"id": ..., "occurs_on": "2026-06-01", "minutes": 45, "student": ...}]}]`. With the switch off, the value is `[]`.

- [ ] **Step 2: Run the tests to verify they fail.** Use the same command, targeting the two files. Expected: FAIL with `AttributeError: held_for_report`.

- [ ] **Step 3: Implement.** Add `_held_rows(first, last) -> dict[int, list]`. It runs one query over `scheduling_services.payroll_sessions(first, last).filter(rules.HELD)` and groups rows by `teacher.user_id`. Call it only when `pay.reports_required`. Load users with `identity_services.teacher_profiles_by_id` or `select_related("teacher__user")`; pick whichever keeps it to one query. Add the payload key. Update `payroll.md`.

- [ ] **Step 4: Run the payroll suite.** Expected: all PASS. Then run `just check-boundaries` and `just lint-backend`. Expected: clean.

- [ ] **Step 5: Commit** in `backend/`: `feat(payroll): generate lists classes held for a missing report`. Commit in meta: `docs: payroll reports_required_for_pay`.

### Task 3: Dashboard

**Files:**
- Modify: `dashboard/src/features/identity/schemas.ts`. Add `"reports_required_for_pay"` to the feature-code union next to `"report_deductions"`.
- Modify: `dashboard/src/features/payroll/schemas.ts`. Add `GenerateResult.held_for_report: (Person & { sessions?: LateSession[] })[]`.
- Modify: `dashboard/src/features/payroll/PayslipsList.tsx`. Render the list after the `unpaid_sessions` block, using the same markup (sentence plus per-teacher session list). There is no link, because the fix is the teacher writing the report.
- Modify: `dashboard/src/locales/{en,ar,es}/payroll.json`. Add keys under `payroll.list`.
- Modify: `dashboard/src/test/payroll-fixtures.ts`. Add `held_for_report: []` to the generate-result fixture.
- Modify: `dashboard/src/features/academy/FeaturesPage.test.tsx`, only if it enumerates codes.
- Test: the existing `PayslipsList` test file (find it with `ls dashboard/src/features/payroll/*PayslipsList*.test.tsx`).

**Interfaces:**
- Consumes: the payload key `held_for_report` (Task 2).

- [ ] **Step 1: Write the failing test.** Generating with a result whose `held_for_report` is `[{id: 7, full_name: "Omar Ali", sessions: [{id: 1, occurs_on: "2026-06-01", minutes: 45, student: "Sara"}]}]` shows text containing "Omar Ali" and "waiting for a report", plus a list item for 1 June with Sara and 45 minutes. With `held_for_report: []`, no such text appears.

- [ ] **Step 2: Run it to verify it fails.** Run: `docker compose -f docker-compose.local.yml run --rm dashboard pnpm vitest run src/features/payroll`. Expected: FAIL.

- [ ] **Step 3: Implement.** Use this copy:
  - en `heldForReport`: "Sessions of {{names}} are waiting for a report and are not paid until it is written."
  - en `heldFor`: "Waiting for a report — {{name}}" (with plural forms if `lateFor` has them)
  - ar `heldForReport`: "حصص {{names}} بانتظار التقرير، ولا تُحتسب في الأجر حتى يُكتب."
  - ar `heldFor`: "بانتظار التقرير — {{name}}"
  - es `heldForReport`: "Las sesiones de {{names}} esperan un informe y no se pagan hasta que se escriba."
  - es `heldFor`: "Esperando informe — {{name}}"

  For the session rows, reuse `payroll.list.lateSession`.

- [ ] **Step 4: Run the checks.** Run `pnpm vitest run --coverage`, `pnpm tsc --noEmit` and `pnpm lint` in the dashboard container. Expected: all pass, coverage thresholds held, and `locales.test.ts` (key parity) passes.

- [ ] **Step 5: Commit** in `dashboard/`: `feat(payroll): show classes held for a missing report on generate`

### Finish

Push both submodule branches, then open and merge their PRs to `main`. Then `just bump` in meta on this branch with the spec, plan and docs commits. Open one meta PR with `--repo Etqan-agency/etqan_tutor`. Merging it deploys. Stage the meta repo with explicit paths only, never `commit -a`.
