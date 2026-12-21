# Teacher Salary Card and Remind Student Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Two features, each shipped as its own pair of submodule PRs:
- **A.** A teacher-only "My month" card with hours, attendance, earned and expected salary, bonuses and fines.
- **B.** A "Remind student" button that sends a "teacher is waiting" notice.

**Architecture:**
- **A.** `payroll.services.my_month(teacher)` reuses the projection's two `build()` runs plus month counts. It is served at `GET /api/v1/payroll/my-month/` and rendered by `MyMonthCard` on the teacher's home page.
- **B.** Scheduling records `Session.student_reminded_at`. The notifications scan (every minute) finds it with a new `session.teacher_waiting` finder. The teacher's class table shows the button next to Join.

**Tech Stack:** Django + DRF, pytest (backend). React, TanStack Query, i18next, vitest (dashboard).

**Spec:** `docs/superpowers/specs/2026-12-22-teacher-salary-card-design.md`, `docs/superpowers/specs/2026-12-22-remind-student-design.md`

## Global Constraints

- **A switch:** `teacher_salary_card` (group "money", `built=True`, off by default, no `requires`). Labels: en "Teacher salary card", ar "بطاقة راتب المعلم". Doc: `doc="features/payroll"`.
- **B notice type:** `session.teacher_waiting` (category sessions, target session, default `None`, roles student and parents, emails). Endpoint errors: 409 `scheduling.already_reminded`, `scheduling.reminders_off`, `scheduling.not_remindable`. The window is start ≤ now < start + 60 min, while `scheduled` and the student's attendance is `not_set`.
- **Boundaries:** scheduling must not import notifications. Payroll reads sessions only via `scheduling_services`. `lint-imports` stays green.
- **Coverage:** backend ≥ 80%. Dashboard lines/statements ≥ 80, branches/functions ≥ 70. Copy in en, ar, es.
- **Generated file:** regenerate `docs-site/src/data/features.json` after adding the switch, with `dump_features` inside the django container, writing to `features.json` in the backend mount, then moving it.
- **Branches:** A is `feat/teacher-salary-card`, B is `feat/remind-student`, in `backend` and `dashboard`. The meta repo uses `feat/teacher-salary-card` for both, so both features go in one meta PR.
- **Running tests:**
  - backend: `docker compose -f docker-compose.local.yml run --rm -e DATABASE_URL=postgres://etqan:etqan@postgres:5432/etqan -e DJANGO_EMAIL_SUBJECT_PREFIX= django pytest <paths> -p no:cacheprovider -q`
  - dashboard on the host: `NODE_OPTIONS=--no-experimental-webstorage pnpm vitest run <paths>`

## Review Focus

1. **Group class with per-class pay:** the card counts its minutes once. Test: `test_group_class_minutes_count_once`.
2. **Teacher with no rate:** the card shows the "rate not set" text, not 0. Tests: the backend `missing_rate` flag, and the dashboard's `shows rate missing`.
3. **Two clicks on Remind:** the second gets 409 `already_reminded` and only one notice is sent. Tests: `test_second_remind_is_refused` and `test_one_notice_per_reminder`.
4. **Student marked present after the reminder:** the button is gone and nothing more is sent. Test: `test_can_remind_false_once_student_marked`.
5. **Another teacher or the office calling remind:** 404/403, and the payload's `can_remind_student` is false for them. Test: `test_only_own_teacher_can_remind`.

---

## Feature A — Teacher salary card

### Task A1: `my_month` service, endpoint, switch

**Files:**
- Modify: `backend/etqan/platform/features.py` (after `reports_required_for_pay`).
- Modify: `backend/etqan/platform/tests/test_features.py` (`BUILT`).
- Modify: `backend/etqan/payroll/services/projections.py` (add `MyMonth` and `my_month`), and export them from `backend/etqan/payroll/services/__init__.py`.
- Modify: `backend/etqan/payroll/api/views.py` (`MyMonthView`), `api/urls.py` (`path("my-month/", …, name="my-month")`) and `api/payloads.py` (`my_month(result) -> dict`).
- Modify: `docs/features/payroll.md` and `docs-site/src/data/features.json`.
- Test: `backend/etqan/payroll/tests/test_my_month.py` (new).

**Interfaces:**
- Produces: `MyMonth`, a frozen dataclass with these fields:
  - `year`, `month`, `currency`;
  - `taken_minutes`, `remaining_minutes`, `absent_minutes`, `held_sessions`, `held_minutes`, `total_minutes`;
  - `attended_percent: int | None`;
  - `earned_minor`, `projected_minor`, `bonuses_minor`, `deductions_minor`;
  - `missing_rate: bool`.
- Produces: `my_month(teacher: TeacherProfile) -> MyMonth`.
- Produces: JSON with exactly the dataclass field names.

- [ ] **Step 1: Failing tests.** Reuse the payroll conftest helpers (`june_sessions`, `mark`, `set_rate`, `adjust`, `june_group`), with the clock at `MID_JUNE = 2026-06-15 12:00 UTC`. Each class is 45 minutes, and the rate is 1000/h.

```python
def test_month_numbers(world, sessions):   # sessions[0] present+reported, sessions[1] teacher absent
    m = services.my_month(world.teacher.teacher_profile)
    assert (m.year, m.month, m.currency) == (2026, 6, "USD")
    assert (m.taken_minutes, m.absent_minutes, m.remaining_minutes) == (45, 45, 7 * 45)
    assert m.total_minutes == 9 * 45 and m.attended_percent == 50
    assert (m.earned_minor, m.projected_minor) == (750, 750 + 7 * 750)
def test_bonus_and_deduction(...)          # adjust bonus 500 + deduction 200 on 2026-06-10 → bonuses 500, deductions 200, earned 750+500-200
def test_held_counts_while_reports_required(...)  # reports_required_for_pay on, sessions[0] present w/o report → held_sessions 1, held_minutes 45, taken 0
def test_group_class_minutes_count_once(...)      # per_class, june_group 2 students, both present+reported → taken 45
def test_missing_rate(...)                 # no rate, one class marked → missing_rate True
def test_attended_percent_none_when_nothing_taken_or_missed(...)  # nothing marked → None
def test_api_teacher_reads_own_month(...)  # switch on → 200, JSON keys == MyMonth fields
def test_api_office_gets_403_and_switch_off_404_or_403(...)  # admin 403; teacher with switch off → FeatureOn's refusal
```

- [ ] **Step 2: Run the tests.** Expected: FAIL (`AttributeError: my_month`).

- [ ] **Step 3: Implement.**
  - `my_month` builds `so_far = build(teacher, y, m, settings=pay, counters=False)` and `ahead = build(..., projected=True, counters=False)` for `clock.today()`'s month.
  - **Taken** is the sum of `minutes` over `so_far` session lines whose `group_role != MEMBER`.
  - **Remaining** is the scheduled non-member session lines in `ahead`.
  - **Absent** reads `scheduling_services.payroll_sessions(first, last).filter(rules.TEACHER_AWAY, teacher=teacher).annotate(group_bundle_id=GROUP_BUNDLE_ID)` and sums minutes once per `rules.group_key` (a row with no key counts alone).
  - **Held** applies only while `pay.reports_required`. It takes the `rules.HELD` rows of the same month query that are not in `so_far.session_ids`. `held_sessions` counts classes (distinct key, or the row), and `held_minutes` counts each class's minutes once.
  - **Attended %** is `taken * 100 // (taken + absent)`, or `None` when both are 0.
  - **View:** `MyMonthView` uses `permission_classes = [IsTeacher, FeatureOn]` and `feature = "teacher_salary_card"`. Its `get` returns `payloads.my_month(services.my_month(request.user.teacher_profile))`.

- [ ] **Step 4: Run the checks.** Run `etqan/payroll` and the three feature test files, then `ruff`, `lint-imports` and `dump_features --check`. Expected: all green.

- [ ] **Step 5: Commit.** Backend: `feat(payroll): teacher's own month (my-month)`. Meta: `docs` and `features.json`.

### Task A2: `MyMonthCard` on the teacher home

**Files:**
- Modify: `dashboard/src/features/identity/schemas.ts` (`"teacher_salary_card"` in the `FeatureCode` union).
- Modify: `dashboard/src/features/payroll/schemas.ts` (the `MyMonth` interface), `api.ts` (`myMonth()`), `queries.ts` (`useMyMonth()`, key `[...payrollKey, "my-month"]`) and `index.ts` (export `MyMonthCard`).
- Create: `dashboard/src/features/payroll/MyMonthCard.tsx` and `MyMonthCard.test.tsx`.
- Modify: `dashboard/src/routes/_authed/index.tsx`. Render `<MyMonthCard />` before `<TeacherHome />` when `me.role === "teacher" && hasFeature(me, "teacher_salary_card")`.
- Modify: `dashboard/src/locales/{en,ar,es}/payroll.json`. Add the `payroll.myMonth.*` keys:
  - `title` ("My month");
  - `taken`, `remaining`, `total`, `absent`, `attended`;
  - `earned` ("Salary till today"), `estimated` ("Estimated"), `bonus`, `fines`;
  - `waiting` ("Waiting for a report: {{count}}");
  - `rateMissing` ("Your rate is not set yet — ask the office").
- Modify: `dashboard/src/routes/_authed/index.test.tsx`, only if it lists the teacher home pieces.

**Interfaces:** consumes the JSON from A1.

- [ ] **Step 1: Failing tests.**
  - **Renders the numbers:** `taken_minutes: 210` → "3:30"; `attended_percent: 100` → "100%"; earned and estimated as money in the currency.
  - **Waiting link:** shown only when `held_sessions > 0`, with an href to `/teaching/reports`.
  - **Shows rate missing:** when `missing_rate`, the `rateMissing` text appears and the earned amount doesn't.
  - **Earned link:** "Salary till today" has an href to `/teaching/payslips`.

- [ ] **Step 2: Run the tests.** Expected: FAIL.

- [ ] **Step 3: Implement.** Use the `Card` and `Money` from `@/features/billing`. Hours are `H:MM`. The card returns `null` while the query is pending or errors.

- [ ] **Step 4: Run the checks.** Run `vitest --coverage`, `tsc` and `pnpm lint`. Expected: green.

- [ ] **Step 5: Commit** in the dashboard: `feat(payroll): My month card for teachers`.

## Feature B — Remind student

### Task B1: Record the reminder (scheduling)

**Files:**
- Modify: `backend/etqan/scheduling/models.py` (`Session.student_reminded_at = DateTimeField(null=True, blank=True)`), plus migration `0016_session_student_reminded_at`.
- Modify: `backend/etqan/scheduling/services/notices.py`. Add these functions and export them from `scheduling/services/__init__.py`:
  - `REMIND_WINDOW = timedelta(minutes=60)`;
  - `can_remind_student(session, *, viewer) -> bool`;
  - `remind_student(session, *, by) -> Session`;
  - `students_reminded(*, since) -> QuerySet[Session]`.
- Modify: `backend/etqan/scheduling/api/session_views.py` (`RemindStudentView`, POST), `api/urls.py` (`sessions/<int:pk>/remind-student/`) and `api/payloads.py` (`session_row` gains `student_reminded_at` and `can_remind_student`).
- Test: `backend/etqan/scheduling/tests/test_remind_student.py` (new).

**Interfaces:**
- Produces: `can_remind_student(session, *, viewer) -> bool` is true when all of these hold:
  - the viewer is the session's teacher;
  - `features.enabled("auto_notifications")`;
  - the status is `scheduled`;
  - `starts_at <= now < starts_at + REMIND_WINDOW`;
  - the student's attendance is `not_set`.
- Produces: `remind_student` locks the row. It raises `ConflictError` with code `scheduling.already_reminded` (set before), `scheduling.reminders_off` (the switch is off) or `scheduling.not_remindable` (any other failed check, for the teacher). It sets `student_reminded_at = dates.now()` and saves.
- Produces: `students_reminded(since)` returns sessions with `student_reminded_at >= since`, using `select_related(*NOTICE_RELATED)`.

- [ ] **Step 1: Failing tests.** Use `hand_session` and the clock from the scheduling conftest. For each test, the condition and the expected result:
  - `test_teacher_reminds_within_window`: a POST at start + 6 min returns 200, with `student_reminded_at` set and present in the payload.
  - `test_second_remind_is_refused`: the second POST gets 409 `scheduling.already_reminded`.
  - `test_before_start_and_after_window_refused`: 409 `scheduling.not_remindable`.
  - `test_can_remind_false_once_student_marked`: after marking the student present, `can_remind_student` is false and the POST gets 409.
  - `test_reminders_off`: with `auto_notifications` off, the POST gets 409 `scheduling.reminders_off`.
  - `test_only_own_teacher_can_remind`: another teacher gets 404 (out of scope); an admin gets 403; the admin's payload has `can_remind_student` false.

- [ ] **Step 2: Run the tests.** Expected: FAIL.

- [ ] **Step 3: Implement.** The view follows the attendance view's scoping (a teacher reads only their own sessions), and its permission is the teacher only.

- [ ] **Step 4: Run the checks.** Run `etqan/scheduling`, `ruff` and `lint-imports`. Expected: green, including `makemigrations --check`.

- [ ] **Step 5: Commit** in the backend: `feat(scheduling): a teacher reminds a student who has not joined`.

### Task B2: The notice (notifications)

**Files:**
- Modify: `backend/etqan/notifications/kinds.py`. Add `TEACHER_WAITING = "session.teacher_waiting"` and `Kind(TEACHER_WAITING, SESSION, None, roles=FAMILY_ROLES)`.
- Modify: `finders.py`. Add `AUDIENCES[TEACHER_WAITING] = FAMILY`, a `teacher_waiting` finder over `students_reminded(since=now - LOOK_BACK)`, and its registry entry.
- Modify: `text.py`. Add the en and ar templates, using `{course}` and `{time}`:
  - en: "Your teacher is waiting: {course}" / "Your {course} class started at {time} and your teacher is waiting. Join now."
  - ar: "معلمك في انتظارك: {course}" / "بدأت حصة {course} في {time} ومعلمك في انتظارك. انضم الآن."
- Add: migration `notifications/00xx_teacher_waiting` (the choices `AlterField`s, via `makemigrations`).
- Modify: `docs/features/notifications.md` and `docs/features/sessions.md`.
- Test: `backend/etqan/notifications/tests/test_teacher_waiting.py` (new). Also update any test that counts or lists the types (`test_settings.py`).

- [ ] **Step 1: Failing tests.**
  - `test_one_notice_per_reminder`: a reminded session plus `scan()` gives one notification each for the student and a guardian, with the type `session.teacher_waiting`. A second `scan()` adds none.
  - `test_type_off_sends_nothing`: with the setting disabled, `scan()` sends nothing.
  - `test_teacher_gets_none`: the teacher is not among the recipients.

- [ ] **Step 2: Run the tests.** Expected: FAIL.

- [ ] **Step 3: Implement.**

- [ ] **Step 4: Run the checks.** Run `etqan/notifications etqan/scheduling`, `lint-imports` and `makemigrations --check`. Expected: green.

- [ ] **Step 5: Commit** in the backend: `feat(notifications): teacher-is-waiting notice`.

### Task B3: Button and settings row (dashboard)

**Files:**
- Modify: `dashboard/src/features/scheduling/schemas.ts` (the `Session` type gets `student_reminded_at: string | null` and `can_remind_student: boolean`) and `api.ts` (`remindStudent(id)`).
- Create: `dashboard/src/features/scheduling/RemindStudentButton.tsx` and its test.
- Modify: `TeacherSessionTable.tsx`. Put the button in the Join cell, after `<JoinLink>`.
- Modify: `dashboard/src/features/notifications/schemas.ts` (the type list, plus `"session.teacher_waiting": { key: "teacherWaiting", group: "session" }`) and `NotificationSettingsForm.tsx` (`teacher_waiting: toggle`).
- Modify: `dashboard/src/locales/{en,ar,es}/scheduling.json` (`scheduling.remind.button` "Remind student", `scheduling.remind.done` "Reminded at {{time}}", `scheduling.remind.failed`) and `notifications.json` (`teacherWaiting` "Teacher waiting").
- Modify: `dashboard/src/test/scheduling-fixtures.ts`. The session fixture gets `student_reminded_at: null` and `can_remind_student: false`.

- [ ] **Step 1: Failing tests.**
  - The button is shown when `can_remind_student && !student_reminded_at`.
  - Clicking it calls `remindStudent(id)` and the list refreshes.
  - With `student_reminded_at` set, it shows "Reminded at HH:MM" in the academy zone, and there's no button.
  - With `can_remind_student` false, nothing is shown.

- [ ] **Step 2: Run the tests.** Expected: FAIL.

- [ ] **Step 3: Implement.** Use a mutation that invalidates the sessions query. On an error, show a `toast` (as the attendance controls do).

- [ ] **Step 4: Run the checks.** Run `vitest --coverage`, `tsc` and `lint`. Expected: green.

- [ ] **Step 5: Commit** in the dashboard: `feat(scheduling): Remind student button`.

## Finish

1. Final whole-branch review on both features.
2. Push and open the PRs. Ask the user before merging anything: merging the meta PR deploys.
