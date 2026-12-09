# Flexible Plans Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** An academy can sell a *flexible* plan (sessions per week, price per hour). The system renews it every month, charges that month's real sessions on one invoice per student, and settles the month's difference in money the next month.

**Architecture:** `Package` and `Subscription` gain a plan type. A flexible subscription is one calendar month. A job in `billing` renews each due one through scheduling's existing renewal, which prices the new month from the weekly slots plus the previous month's settlement. The job then issues one invoice per student and currency whose new `InvoiceLine` rows name each subscription. Fixed plans keep their old code paths.

**Tech Stack:** Django 6, DRF, django-tenants, Celery, pytest (backend); React, TanStack, Vitest (dashboard); Astro, Vitest (marketing).

**Spec:** `docs/superpowers/specs/2026-12-08-flexible-plans-design.md` (read it first; the plan cites it as "spec §").

## Global Constraints

- Money is integer minor units plus currency, never a float. A lesson charge is `hour_amount(rate_minor, minutes) = round_half_away(rate_minor × minutes, 60)`. One invoice per student **and currency**.
- Dates are the academy's local calendar (`billing.clock.today()`, `scheduling.dates.local_today`). Weekday 0 is Monday. A month is the calendar month.
- Import contracts (`cd backend && lint-imports` must stay clean): billing reaches scheduling only through `etqan.scheduling.services` and never imports `etqan.catalogue`; scheduling's core never imports billing (its `api/` may); scheduling reaches catalogue only through its services; `etqan.platform` imports no business module.
- Migrations are additive with `db_default` (the B2-16 pattern: the old release's inserts stay valid). Names are fixed in the tasks.
- The switch is `flexible_plans`, requires `invoices` and `manual_sessions`. `set_features` does not expand `requires`, so every test sets all three: `set_features(flexible_plans=True, invoices=True, manual_sessions=True)`.
- TDD. Backend coverage ≥ 80%. Dashboard lines and statements ≥ 80, branches and functions ≥ 70. Every dashboard string exists in `en` and `ar` (`locales.test.ts` checks parity); `es` falls back to English.
- Backend tests: `cd backend && pytest <path> -v`. Dashboard: `cd dashboard && pnpm vitest run <path>`; typecheck `pnpm exec tsc --noEmit`; lint `pnpm lint`. Marketing: `cd marketing && pnpm vitest run <path>`.
- Branch `feat/flexible-plans` in each repo (`backend`, `dashboard`, `marketing`, the meta repo), created when its first task starts. Commit in the repo that owns the files. In the meta repo use explicit paths, never `-a` (it captures submodule pointers). Commit messages end with the attribution trailer the harness gives.
- Deploy note for the PR: restart `celery_beat` and the Celery workers (new task and beat entry).

## Review Focus

Inputs the spec implies and no obvious test would reach (the test that pins each is named in its task):

1. **Month boundary in a timezone ahead of UTC.** At 22:30 UTC on Jan 31 an Asia/Riyadh academy is already on Feb 1 and must renew and invoice; at 20:30 UTC it must not. Task 7: `test_the_first_is_the_academys_first_not_utcs`.
2. **A month with nothing planned** (whole-month pause, or no slots). It must charge only the difference, or nothing and make no invoice, and never crash. Task 5: `test_a_month_with_nothing_planned_charges_only_the_difference`.
3. **A student who cannot be invoiced** (no resolvable payer). The student's renewals must roll back with the failed invoice, the other students must still be invoiced, and the next run must retry. Task 7: `test_a_student_who_cannot_be_invoiced_is_rolled_back_and_retried`.
4. **A start on the last day of a month, or in a later month.** The first term is one day or the future month, and a zero charge makes no invoice. Task 3: `test_a_start_on_the_last_day_is_a_one_day_term`, `test_a_start_next_month_plans_that_month`.
5. **A special rate of 0** (a free student). The charge is 0, no invoice, no division error, and the settlement is 0. Task 5: `test_a_zero_rate_charges_and_settles_nothing`.

## File Structure

New: `backend/etqan/platform/money.py` (rounding); `backend/etqan/scheduling/services/flexible.py` (all flexible logic in scheduling: planned minutes, charge, taught minutes, settlement, due list, monthly renewal, preview, unsettled); `backend/etqan/billing/services/flexible.py` (the job body and the line text); `backend/etqan/billing/tasks.py`. Changed: catalogue models, services and serializers; scheduling `models.py`, `dates.py`, `services/subscriptions.py`, `rules.py`, `notices.py`, `manual.py` and `api/`; billing `models.py`, `services/invoices.py`, `subscriptions.py`, `rules.py` and `api/`; `vouchers/services/batches.py`; `wallet/services/compensation.py`; `platform/features.py`; `config/settings/base.py`. Dashboard, marketing and docs files are named per task.

---

### Task 1: The switch and the plan type in the catalogue

**Files:**
- Modify: `backend/etqan/platform/features.py` (append to `REGISTRY`), `backend/etqan/platform/tests/test_features.py` (`BUILT`: add `"flexible_plans": False` last, registry order), `backend/etqan/catalogue/models.py`, `services.py`, `api/serializers.py`, `api/views.py` (CSV column)
- Create: `backend/etqan/catalogue/migrations/0003_package_plan_type.py`, `backend/etqan/catalogue/tests/test_flexible_plans.py`
- Modify (meta repo): `docs-site/src/data/features.json` (generated), `docs/features/catalogue.md` (concepts row, rule, switch), `docs/features/feature-toggles.md` (entry count on line 15 = `len(features.REGISTRY)`)

**Interfaces:**
- Produces: `Package.PlanType` (`FIXED = "fixed"`, `FLEXIBLE = "flexible"`) and `Package.plan_type` (`default` and `db_default` `"fixed"`); `features.enabled("flexible_plans")`; the packages API carries `plan_type`, with `sessions_total` null for flexible; `public_packages()` rows carry `"plan_type"`.

- [ ] **Step 1: Write the failing tests** in `test_flexible_plans.py` (`C = "/api/v1/catalogue/"`; `FLEX = {name_ar, name_en, "plan_type": "flexible", "sessions_per_week": 2, "session_minutes": 60, "duration_value": 1, "duration_unit": "month", "freeze_days_allowed": 0, "price_minor": 1000, "currency": "EGP"}`; admin is `api_for("admin")`):
  - `test_a_flexible_plan_needs_the_switch`: POST `FLEX` is 400 and the error names `plan_type`; after `set_features(flexible_plans=True, invoices=True, manual_sessions=True)` it is 201 with `plan_type == "flexible"` and `sessions_total is None`.
  - `test_the_switch_needs_invoices_and_manual_sessions`: with `manual_sessions=False`, `features.enabled("flexible_plans")` is `False`.
  - `test_a_flexible_plan_lasts_one_month_with_no_freeze_days`: `duration_value: 3` is 400 and `freeze_days_allowed: 5` is 400.
  - `test_editing_a_plan_into_flexible_needs_the_switch`: PATCH `{"plan_type": "flexible"}` on a fixed plan (month, 0 freeze) is 400 with the switch off and 200 with it on.
  - `test_a_duplicate_keeps_the_type_and_the_country_prices`.
  - `test_public_packages_carry_the_plan_type`: a fixed package gives `"fixed"`.
  - `test_a_fixed_plan_is_unchanged`: the existing `PACKAGE` body gives `plan_type == "fixed"` and `sessions_total == 8`.
- [ ] **Step 2: Run** `cd backend && pytest etqan/catalogue/tests/test_flexible_plans.py -v`. Expected: FAIL (unknown `plan_type`).
- [ ] **Step 3: Implement.**
  - Registry entry: `Feature("flexible_plans", "Flexible plans", "الباقات المرنة", "money", default=False, built=True, requires=("invoices", "manual_sessions"), doc="features/subscriptions")`.
  - Model field `plan_type = CharField(max_length=8, choices=PlanType.choices, default=PlanType.FIXED, db_default=PlanType.FIXED)`.
  - `catalogue.services._check_plan_type(package)` runs on the package object after `_set_fields` and before `_save`, in both `create_package` and `update_package`. For `flexible` it raises `ValidationError("Flexible plans are switched off.", field="plan_type")` when the switch is off, and refuses a duration other than 1 month (`field="duration_value"` or `"duration_unit"`) and non-zero `freeze_days_allowed` (`field="freeze_days_allowed"`).
  - `PackageSerializer`: add `plan_type` to `fields`; `to_representation` sets `sessions_total` to `None` for flexible. `PackageViewSet.csv_columns` gains `plan_type`. `public_packages()` adds `"plan_type"`.
- [ ] **Step 4: Migrate, regenerate, verify.** `cd backend && python manage.py makemigrations catalogue -n package_plan_type` (check `db_default='fixed'`), then `python manage.py dump_features ../docs-site/src/data/features.json --skip-checks`, then `pytest etqan/catalogue etqan/platform etqan/site -q` (PASS), `lint-imports`, `ruff check etqan`.
- [ ] **Step 5: Commit.** `backend`: `git add etqan/platform etqan/catalogue && git commit -m "feat(catalogue): flexible plan type and the flexible_plans switch"`. Meta repo: `git add docs-site/src/data/features.json docs/features/catalogue.md docs/features/feature-toggles.md && git commit -m "docs: flexible plans switch and catalogue"`.

### Task 2: Month and money arithmetic

**Files:**
- Modify: `backend/etqan/scheduling/dates.py`, `backend/etqan/scheduling/tests/test_dates.py`
- Create: `backend/etqan/platform/money.py`, `backend/etqan/platform/tests/test_money.py`, `backend/etqan/scheduling/services/flexible.py` (pure part), `backend/etqan/scheduling/tests/test_flexible_math.py`

**Interfaces:**
- Produces:
```python
# etqan/platform/money.py
def round_half_away(numerator: int, denominator: int) -> int  # denominator > 0, ties away from zero
def hour_amount(rate_minor: int, minutes: int) -> int         # round_half_away(rate_minor * minutes, 60)
# etqan/scheduling/dates.py
def month_end(day: date) -> date
# etqan/scheduling/services/flexible.py
@dataclass(frozen=True)
class Planned: sessions: int; minutes: int
@dataclass(frozen=True)
class Charge: base_minor: int; charge_minor: int; unused_minor: int
def planned(slots: Iterable[tuple[int, int]], first: date, last: date,
            pauses: Iterable[tuple[date, date]] = ()) -> Planned  # slots are (weekday, minutes)
def charge(rate_minor: int, planned_minutes: int, adjust_minor: int) -> Charge
```

- [ ] **Step 1: Write the failing tests.**
  - `test_money.py`: `round_half_away(5, 2) == 3`, `(-5, 2) == -3`, `(1, 3) == 0`, `(-1, 3) == 0`, `(2, 3) == 1`, `(-2, 3) == -1`; `hour_amount(1000, 300) == 5000`; `hour_amount(1000, 45) == 750`; `hour_amount(1, 10) == 0`.
  - `test_dates.py` (parametrized): `month_end(date(2027, 2, 15)) == date(2027, 2, 28)`, `(2028, 2, 10) → 2028-02-29`, `(2026, 12, 31) → 2026-12-31`, `(2027, 1, 1) → 2027-01-31`.
  - `test_flexible_math.py`, with slots `[(0, 60), (2, 60)]` (Monday and Wednesday): `planned(slots, date(2027,1,12), date(2027,1,31)) == Planned(5, 300)`; `planned(slots, date(2027,2,1), date(2027,2,28)) == Planned(8, 480)`; March 2027 gives `Planned(10, 600)`; a pause `[(date(2027,2,1), date(2027,2,14))]` on February gives `Planned(4, 240)`; no slots gives `Planned(0, 0)`; mixed lengths `[(0, 45), (0, 90)]` on `date(2027,2,1)`–`date(2027,2,7)` gives `Planned(2, 135)`.
  - `charge(1000, 300, 0) == Charge(5000, 5000, 0)`; `charge(1000, 480, 2000) == Charge(8000, 10000, 0)`; `charge(1000, 480, -2000) == Charge(8000, 6000, 0)`; `charge(1000, 480, -9000) == Charge(8000, 0, 1000)`; `charge(0, 480, 0) == Charge(0, 0, 0)`.
- [ ] **Step 2: Run** the three files. Expected: FAIL (missing names).
- [ ] **Step 3: Implement** the signatures above. `planned` loops the days from `first` to `last` (at most 31), counts each slot whose weekday matches and whose date is in no pause. `charge`: `base = hour_amount(rate, planned_minutes)`; `total = base + adjust`; `charge_minor = max(0, total)`; `unused_minor = max(0, -total)`.
- [ ] **Step 4: Run** `pytest etqan/platform/tests/test_money.py etqan/scheduling/tests/test_dates.py etqan/scheduling/tests/test_flexible_math.py -q` (PASS), `ruff check etqan`, `lint-imports`.
- [ ] **Step 5: Commit** `feat(scheduling): month arithmetic and money rounding for flexible plans`.

### Task 3: Flexible subscriptions: fields, creation, edit rules

**Files:**
- Modify: `backend/etqan/scheduling/models.py`, `services/subscriptions.py` (`_copy_package`, `create_subscription`, `update_subscription`, new `_copy_pauses`), `services/flexible.py` (add `plan_term`), `tests/conftest.py`
- Create: `backend/etqan/scheduling/migrations/0015_flexible_subscriptions.py`, `backend/etqan/scheduling/tests/test_flexible_create.py`

**Interfaces:**
- Consumes: Task 1 `Package.plan_type`; Task 2 `planned`, `charge`, `month_end`.
- Produces: `Subscription.PlanType` (`FIXED`, `FLEXIBLE`) and fields `plan_type` (`db_default` `"fixed"`), `hourly_rate_minor` (BigInteger, null), `special_rate_minor` (BigInteger, null), `planned_minutes` (PositiveInteger, `default=0`, `db_default=0`), `adjust_minor` (BigInteger, `default=0`, `db_default=0`).
```python
def create_subscription(..., special_rate_minor: int | None = None, adjust_minor: int = 0,
                        pauses_from: Subscription | None = None) -> Subscription   # added keyword-only params
def update_subscription(..., special_rate_minor: int | None = None, clear_special_rate: bool = False) -> Subscription
# flexible.py
def plan_term(subscription: Subscription) -> None   # sets planned_minutes, sessions_total, price_minor from slots, pauses, rate, adjust_minor; saves them
```
- Test fixtures added to `scheduling/tests/conftest.py`: `flex_on(set_features)`; `flexible_plan(world, flex_on)` = `catalogue_services.create_package(name_ar="مرن", name_en="Flexible", plan_type="flexible", sessions_per_week=2, session_minutes=60, duration_value=1, duration_unit="month", freeze_days_allowed=0, price_minor=1000, currency="EGP")`; `flexible_for(world, flexible_plan)` is a fixture returning `lambda **overrides: subscription_for(world, package_id=flexible_plan.id, **overrides)`, as `subscribe` does.

- [ ] **Step 1: Write the failing tests** (`clock.set(datetime(2027, 1, 12, 8, tzinfo=UTC))` first; slots `two_slots()` = Monday and Wednesday 18:00):
```python
def test_a_flexible_subscription_is_a_calendar_month_charged_by_its_slots(flexible_for, clock):
    clock.set(datetime(2027, 1, 12, 8, tzinfo=UTC))
    sub = flexible_for(starts_on=date(2027, 1, 12), slots=two_slots())
    assert (sub.plan_type, sub.starts_on, sub.term_ends_on) == ("flexible", date(2027, 1, 12), date(2027, 1, 31))
    assert (sub.planned_minutes, sub.sessions_total, sub.price_minor) == (300, 5, 5000)
    assert (sub.hourly_rate_minor, sub.special_rate_minor, sub.adjust_minor) == (1000, None, 0)
```
  - `test_a_special_rate_beats_the_plans_rate`: `special_rate_minor=800` gives `hourly_rate_minor == 800`, `price_minor == 4000`.
  - `test_price_minor_is_refused_on_a_flexible_subscription`: `ValidationError` with `field == "price_minor"`.
  - `test_a_start_on_the_last_day_is_a_one_day_term`: `starts_on=date(2027, 1, 31)` (Sunday) gives `planned_minutes == 0`, `price_minor == 0`, `term_ends_on == date(2027, 1, 31)`.
  - `test_a_start_next_month_plans_that_month`: `starts_on=date(2027, 2, 1)` created on Jan 12 gives `term_ends_on == date(2027, 2, 28)`, `planned_minutes == 480`.
  - `test_no_slots_plans_nothing`: `slots=()` gives `planned_minutes == 0`, `price_minor == 0`.
  - `test_the_count_follows_the_real_slots_not_the_plans_number`: Monday, Wednesday and Friday slots on the 2-a-week plan, `starts_on=date(2027, 2, 1)`, give `planned_minutes == 720` and `sessions_total == 12`.
  - `test_a_flexible_subscription_needs_the_switch`: after `set_features(flexible_plans=False)`, `create_subscription` with the flexible plan raises `ValidationError` on `package`.
  - `test_a_frozen_term_survives_edits`: after `update_subscription(sub, teacher_id=other)` and a slot added, `price_minor` and `planned_minutes` are unchanged; `update_subscription(sub, price_minor=1)` raises `ValidationError` (`price_minor`); `special_rate_minor=700` sets the special rate while `hourly_rate_minor` and `price_minor` stay; `clear_special_rate=True` clears it.
  - `test_the_start_date_moves_only_inside_the_first_month`: `starts_on=date(2027, 1, 19)` is accepted with `term_ends_on` unchanged; `date(2027, 2, 2)` raises `ValidationError` (`starts_on`).
  - Fixed regression: the whole existing `test_subscriptions.py` stays green.
- [ ] **Step 2: Run** `pytest etqan/scheduling/tests/test_flexible_create.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement.**
  - Models and migration (`makemigrations scheduling -n flexible_subscriptions`; check every `db_default`).
  - `_copy_package`: copy `plan_type`; for flexible set `term_ends_on = dates.month_end(starts_on)` and skip `catalogue_services.sessions_total` (set 0).
  - `create_subscription`, flexible only: refuse the package while `features.enabled("flexible_plans")` is off (`field="package"`); refuse `price_minor` (`field="price_minor"`); rate = `special_rate_minor` if given else `package_price(...).price_minor`; store `hourly_rate_minor`, `special_rate_minor`, `adjust_minor`; `price_minor` starts 0. After slots are added, run `_copy_substitutions`, then `_copy_pauses(pauses_from, subscription)` (pauses that overlap the term, `from_date = max(from, starts_on)`), then `flexible.plan_term(subscription)`, then `generate_horizon`.
  - `update_subscription`, flexible only: `price_minor` refused; `special_rate_minor` and `clear_special_rate` change only the special rate (the current term's numbers stay); `starts_on` allowed only when `renewed_from_id is None` and the month is unchanged, and it skips the `dates.term_ends_on` recompute.
- [ ] **Step 4: Run** `pytest etqan/scheduling -q`. Expected: PASS. Then `ruff check etqan`, `lint-imports`.
- [ ] **Step 5: Commit** `feat(scheduling): flexible subscriptions, creation and edit rules`.

### Task 4: Rules that change for flexible subscriptions

**Files:**
- Modify: `backend/etqan/scheduling/services/rules.py` (`term`, `_usage`, `_carried_over`), `services/subscriptions.py` (`add_pause`, `create_subscription` bundle refusal), `services/notices.py`, `services/manual.py` (`claim_session_for_balance`); `backend/etqan/wallet/services/compensation.py`; `backend/etqan/vouchers/services/batches.py` (`_package`)
- Create: `backend/etqan/scheduling/tests/test_flexible_rules.py`, `backend/etqan/wallet/tests/test_flexible_compensation.py`, `backend/etqan/vouchers/tests/test_flexible_codes.py`

**Interfaces:** Consumes Task 3 (`Subscription.plan_type`). Produces: refusal codes `scheduling.flexible_no_balance` (409) and the vouchers `_package` 400 on `package`; `_usage` rows become `(sessions_total, renewed_from_id, used, plan_type)`.

- [ ] **Step 1: Write the failing tests.**
  - `test_a_pause_does_not_move_the_end_and_has_no_freeze_cap`: a flexible subscription (`freeze_days_allowed == 0`) accepts `add_pause(sub, from_date=date(2027,1,20), to_date=date(2027,2,10))`; `derived(sub).ends_on == sub.term_ends_on` and `derived(sub).paused_days == 22`. A fixed subscription still refuses past its cap (existing behaviour).
  - `test_carried_over_sessions_are_off_for_flexible`: `rules._carried_over({1: (5, None, 7, "flexible"), 2: (8, 1, 0, "flexible")}) == {1: 0, 2: 0}`, and for `"fixed"` rows `{1: (8, None, 10, "fixed"), 2: (8, 1, 0, "fixed")}` it is `{1: 0, 2: 2}`.
  - `test_running_low_skips_flexible_subscriptions`: with one fixed and one flexible subscription both nearly used, `subscriptions_running_low(5)` lists only the fixed one.
  - `test_a_flexible_plan_is_refused_in_a_bundle`: `create_subscription(..., bundle=bare_bundle(world))` raises `ValidationError` (`package`).
  - `test_a_flexible_lesson_cannot_be_compensated_with_balance`: `claim_session_for_balance(session.pk)` raises `ConflictError` with `code == "scheduling.flexible_no_balance"`; in the wallet test `compensation_for(session.pk)["compensable"] is False`.
  - `test_system_codes_refuse_a_flexible_plan`: generating a batch with `package_id=flexible.id` raises `ValidationError` on `package` (use the batch helper `vouchers/tests/test_generation.py` uses).
- [ ] **Step 2: Run** the three files. Expected: FAIL.
- [ ] **Step 3: Implement.** `rules.term`: for flexible, `ends_on = term_ends_on` (paused days still reported). `add_pause`: skip the freeze-day cap for flexible. `_usage`/`_carried_over`: flexible rows carry 0 and extra 0. `notices.subscriptions_running_low`: `.exclude(plan_type=Subscription.PlanType.FLEXIBLE)`. `create_subscription`: with `bundle` set and a flexible package, `ValidationError("Choose a fixed package.", field="package")`. `claim_session_for_balance`: refuse flexible with the code above. `compensation_for`: `compensable` also requires `subscription.plan_type == "fixed"`. `vouchers.batches._package`: refuse a non-fixed package (`"Choose a fixed package."`, field `package`).
- [ ] **Step 4: Run** `pytest etqan/scheduling etqan/wallet etqan/vouchers -q` (PASS), `lint-imports`, `ruff check etqan`.
- [ ] **Step 5: Commit** `feat: flexible subscriptions skip freeze caps, carry-over, low notices, balance, bundles and codes`.

### Task 5: Settlement and the monthly renewal

**Files:**
- Modify: `backend/etqan/scheduling/services/flexible.py`, `services/subscriptions.py` (`renew_subscription`), `services/__init__.py`, `tests/conftest.py` (none new); `docs/features/subscriptions.md` (meta repo: "Flexible subscriptions" section)
- Create: `backend/etqan/scheduling/tests/test_flexible_renewal.py`

**Interfaces:**
- Consumes: Tasks 2–4.
- Produces (exported from `etqan.scheduling.services`):
```python
@dataclass(frozen=True)
class Unsettled: minutes: int; amount_minor: int
def taught_minutes(subscription: Subscription) -> int
def settlement(previous: Subscription) -> int                  # signed money: D_prev - U_prev (spec §6.2)
def unsettled(subscription: Subscription) -> Unsettled         # minutes = T - P, amount = settlement(...)
def flexible_due(today: date) -> list[tuple[int, int]]         # (student_profile_id, subscription_id), live, unarchived, no live renewal, term_ends_on < today, ordered by student then id
def renew_flexible(subscription_id: int) -> Subscription | None  # None when already renewed
# renew_subscription(..., special_rate_minor: int | None = None) is flexible-aware
```
`taught_minutes` sums `Session.minutes` of the subscription's sessions that `rules.consuming(academy)` accepts **or** that are scheduled with both attendances `not_set` and kind in `COUNTED_KINDS` and `compensated=False`.

- [ ] **Step 1: Write the failing tests** (helpers: `hand_session(sub, occurs_on=..., minutes=60, **fields)`; `done = {"status": "completed", "student_attendance": "present"}`; academy settings default to the package absence switches):
```python
def test_the_worked_example_january_to_march(flexible_for, clock):
    clock.set(datetime(2027, 1, 12, 8, tzinfo=UTC))
    jan = flexible_for(starts_on=date(2027, 1, 12), slots=two_slots())
    services.generate(date(2027, 1, 12), date(2027, 1, 31), subscription=jan)
    Session.objects.filter(subscription=jan).update(**done)            # the 5 planned lessons
    for day in (date(2027, 1, 14), date(2027, 1, 15)):                  # 2 extra regular lessons taught
        hand_session(jan, occurs_on=day, minutes=60, **done)
    clock.set(datetime(2027, 2, 1, 0, 30, tzinfo=UTC))
    feb = services.renew_flexible(jan.pk)
    assert (feb.starts_on, feb.term_ends_on, feb.planned_minutes) == (date(2027, 2, 1), date(2027, 2, 28), 480)
    assert (feb.adjust_minor, feb.price_minor, feb.hourly_rate_minor) == (2000, 10000, 1000)
```
  Continue the same test with February taught as planned (8 lessons), renew on Mar 1: `(mar.planned_minutes, mar.adjust_minor, mar.price_minor) == (600, 0, 10000)`.
  - `test_an_academy_cancellation_is_credited`: January 5 planned, 3 taught (2 `status="cancelled"`) gives February `adjust_minor == -2000`, `price_minor == 6000`.
  - `test_unmarked_lessons_count_as_taught`: scheduled, unmarked lessons add to `taught_minutes`; a lesson with `teacher_attendance="absent"` does not; `kind="extra"` and `kind="trial"` do not; a make-up (`kind="compensation"`, done) counts and its cancelled original does not.
  - `test_the_absence_switches_decide`: a completed lesson with `student_attendance="absent"` counts by default and stops counting after `academy_services.update_settings(absent_consumes_session=False)`; `excused` counts only with `excused_consumes_session=True`.
  - `test_a_credit_bigger_than_the_charge_carries`: set `planned_minutes=480, adjust_minor=-9000, hourly_rate_minor=1000` on a term with 8 lessons taught; `settlement(sub) == -1000` and the renewal's `adjust_minor == -1000`, `price_minor == 7000`.
  - `test_a_month_with_nothing_planned_charges_only_the_difference`: a renewal whose slots are all inside a pause covering the month has `planned_minutes == 0`; with `adjust_minor == 2000` its `price_minor == 2000`, and with `0` its `price_minor == 0`.
  - `test_a_zero_rate_charges_and_settles_nothing`: `special_rate_minor=0` gives `price_minor == 0`, the renewal's `adjust_minor == 0`, no error.
  - `test_the_rate_follows_the_plan_unless_special`: raise the plan's price (`catalogue_services.update_package(plan, price_minor=1200)`): a subscription with no special rate renews at 1200; one with `special_rate_minor=800` renews at 800 and keeps the special rate; a past difference is priced at the old term's rate.
  - `test_a_currency_change_drops_the_special_rate_and_the_difference`: add a country price in `USD` for the student's country; the renewal has `special_rate_minor is None`, `adjust_minor == 0`, `currency == "USD"`.
  - `test_renewal_refuses_another_plan_type_both_ways`: renewing flexible onto a fixed package, and fixed onto a flexible one, raises `ValidationError` (`package`); a code renewal on a flexible subscription is refused.
  - `test_pauses_that_reach_the_next_month_are_copied`: a pause `2027-01-28` to `2027-02-05` gives the renewal a pause `2027-02-01` to `2027-02-05` and fewer planned minutes.
  - `test_a_pause_added_after_the_charge_is_credited_next_month`: January from Jan 12 (5 planned), then `add_pause(jan, from_date=date(2027,1,25), to_date=date(2027,1,31))` removes two untouched lessons; the 3 left are taught; February's `adjust_minor == -2000` and `price_minor == 6000`.
  - `test_a_manual_mid_month_renewal_is_a_part_month_and_the_job_skips_it`: `renew_subscription(jan, starts_on=date(2027, 2, 10))` plans from Feb 10; `renew_flexible(jan.pk)` then returns `None`.
  - `test_flexible_due_selects_only_live_unrenewed_flexible_subscriptions` (an archived, a cancelled, a fixed and an already renewed one are left out).
  - `test_unsettled_after_a_stop`: cancel a subscription with 2 extra lessons taught; `unsettled(sub) == Unsettled(120, 2000)`.
- [ ] **Step 2: Run** `pytest etqan/scheduling/tests/test_flexible_renewal.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement.** `renew_subscription` for flexible: default start `rules.renewal_starts_on(old)`; refuse a package whose `plan_type` differs from `old.plan_type` (`field="package"`) and a `price_minor`; rate from the old `special_rate_minor` (or the passed one) unless `package_price(...).currency != old.currency`, in which case the special rate and `adjust_minor` are dropped (spec C-20, C-23); otherwise `adjust_minor = flexible.settlement(old)`; pass `pauses_from=old`. `settlement`: `T = taught_minutes(previous)`; `D = round_half_away(rate × (T − P), 60)`; `U = charge(rate, P, previous.adjust_minor).unused_minor`; return `D − U`. `renew_flexible` calls `renew_subscription(old)` and returns `None` on `ConflictError` with code `scheduling.already_renewed`.
- [ ] **Step 4: Run** `pytest etqan/scheduling -q` (PASS), `lint-imports`, `ruff check etqan`.
- [ ] **Step 5: Commit** backend `feat(scheduling): monthly renewal and money settlement for flexible plans`; meta `docs: flexible subscriptions` for `docs/features/subscriptions.md`.

### Task 6: Invoice lines in billing

**Files:**
- Modify: `backend/etqan/billing/models.py` (`InvoiceLine`), `services/invoices.py`, `services/subscriptions.py`, `services/rules.py` (`filter_invoices`), `services/__init__.py`, `api/payloads.py`, `api/views.py` (add `"lines"` to the two prefetches); `docs/features/billing.md` (meta repo)
- Create: `backend/etqan/billing/migrations/0011_invoiceline.py`, `backend/etqan/billing/services/flexible.py` (line text only for now), `backend/etqan/billing/tests/test_invoice_lines.py`; add `from etqan.scheduling.tests.conftest import flex_on, flexible_for, flexible_plan  # noqa: F401` to `billing/tests/conftest.py` (Task 7 uses all three)

**Interfaces:**
- Consumes: Task 3 subscription fields.
- Produces:
```python
# billing/models.py
class InvoiceLine(models.Model):  # invoice FK related_name="lines" CASCADE; subscription_id BigInteger db_index;
    description: TextField; minutes: PositiveIntegerField(default=0); amount_minor: BigIntegerField(>=1, CheckConstraint billing_invoiceline_amount_positive)
# billing/services/invoices.py
@dataclass(frozen=True)
class InvoiceLineInput: subscription_id: int; description: str; minutes: int; amount_minor: int
def issue_lines(*, student, payer, currency: str, issued_on: date, due_on: date, description: str, by,
                lines: Sequence[InvoiceLineInput], notes: str = "") -> Invoice   # amount = sum; one line sets Invoice.subscription_id
# billing/services/flexible.py
def line_for(subscription, language: str) -> InvoiceLineInput
```
  `line_for` description (English, `period = starts_on.strftime("%Y-%m")`): `"{course} — {package} · {period}: {hours} × {rate}"`, plus `" + {amount} difference from last month"` (or `" - "`) when `adjust_minor != 0`; hours read `"8 h"` or `"5 h 30 min"`; money from `etqan.platform.wording.money_text`; Arabic uses the translated words.

- [ ] **Step 1: Write the failing tests** (`test_invoice_lines.py`; use `subscribe()` twice for two subscriptions of one student; `academy_services.update_settings(default_language="en")`):
  - `test_one_line_sets_the_subscription_id_and_two_do_not`; `test_the_amount_is_the_sum_of_the_lines`; a line of 0 raises `ValidationError`.
  - `test_an_invoice_with_lines_refuses_an_amount_edit`: `update_invoice(invoice, amount_minor=1)` raises `ConflictError` with `code == "billing.invoice_has_lines"`; a description edit works; `void_invoice` keeps the lines.
  - `test_payment_status_reads_combined_invoices`: both subscriptions are `("unpaid", False)`; after paying in full both are `("paid", False)`; after voiding both are `("none", False)`; the query count is the same for one id and five (mirror `test_payment_status_costs_the_same_queries_for_one_or_five`).
  - `test_a_subscription_on_a_combined_invoice_cannot_be_deleted`: `refuse_if_invoiced` raises `ConflictError` `billing.subscription_invoiced`.
  - `test_the_invoice_filter_finds_combined_invoices`: `GET /api/v1/billing/invoices/?subscription=<id>` returns the combined invoice once; the detail has `lines` (`subscription_id`, `description`, `minutes`, `amount_minor`).
  - `test_a_scoped_code_cannot_pay_a_combined_invoice` (vouchers helpers): raises the `wrong_package` error; an unscoped code works.
  - `test_invoice_subscription_issues_a_one_line_invoice_for_a_flexible_subscription` (`flexible_for`, Jan 12): amount 5000, one line, `invoice.subscription_id == sub.pk`, description contains `"2027-01"`, `"5 h"`, `"10.00 EGP"`; a zero price returns `None`.
  - `test_the_line_text_shows_the_difference`: a renewal with `adjust_minor=2000` has `"+ 20.00 EGP difference from last month"` in its line; with `-2000` it has `" - 20.00 EGP"`.
- [ ] **Step 2: Run** `pytest etqan/billing/tests/test_invoice_lines.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement.**
  - Model and migration (`makemigrations billing -n invoiceline`).
  - `issue_lines` calls `issue(...)` with `amount_minor=sum`, then `bulk_create` of lines.
  - `rules.refuse_if_lines(invoice)` called from `update_invoice` only when the amount changes.
  - `payment_statuses`: a second constant query over `InvoiceLine` (invoices whose `subscription_id` is null, not void), merged by summing the counts; `refuse_if_invoiced` also checks lines.
  - `filter_invoices(subscription=)` matches `Q(subscription_id=x) | Exists(InvoiceLine… invoice=OuterRef("pk"), subscription_id=x)`.
  - `invoice_subscription`: for a flexible subscription use `line_for` and `issue_lines` (the invoice description equals the line description).
  - `invoice_detail` adds `"lines"`; export `InvoiceLineInput`, `issue_lines`.
- [ ] **Step 4: Run** `pytest etqan/billing etqan/vouchers -q` (PASS), `lint-imports`, `ruff check etqan`.
- [ ] **Step 5: Commit** backend `feat(billing): invoice lines and flexible creation invoices`; meta `docs: invoice lines` (`docs/features/billing.md` concepts row and rule).

### Task 7: The monthly job

**Files:**
- Modify: `backend/etqan/billing/services/flexible.py` (`charge_flexible`), `services/__init__.py`, `backend/config/settings/base.py` (`CELERY_BEAT_SCHEDULE`), `backend/etqan/platform/admin.py` (`JOB_PURPOSES` label); `docs/features/billing.md` (meta repo: background job)
- Create: `backend/etqan/billing/tasks.py`, `backend/etqan/billing/tests/test_flexible_job.py`

**Interfaces:**
- Consumes: Task 5 `flexible_due`, `renew_flexible`; Task 6 `issue_lines`, `line_for`, `InvoiceLineInput`.
- Produces:
```python
# billing/services/flexible.py
def charge_flexible() -> dict[str, int]   # in the current academy; {"renewed": n, "invoices": m, "failed": k}
# billing/tasks.py
CHARGE_FLEXIBLE = "billing.charge_flexible"   # @shared_task(name=..., soft_time_limit=3000, time_limit=3300); for_each_academy(services.charge_flexible, name=..., atomic=False)
```
  Beat entry `"billing.charge_flexible": {"task": "billing.charge_flexible", "schedule": crontab(minute=25)}`.
  `charge_flexible` rules: return zeros unless `features.enabled("flexible_plans")`; `today = clock.today()`; group `flexible_due(today)` by student; per student `transaction.atomic()` outer block; each `renew_flexible` in its own nested `transaction.atomic()` (a failure there is logged and skipped); then per currency one `issue_lines(...)` with `by=None`, `payer=payers.resolve_payer(student.user_id, None)`, `student=invoices.active_student(student.user_id)`, `issued_on=today`, `due_on=today + invoice_due_days`, description `"Monthly charge — {YYYY-MM}"` (Arabic `"الرسوم الشهرية — {YYYY-MM}"`), lines with `amount_minor > 0` only; no lines, no invoice. An exception outside a renewal rolls the whole student back and counts one failure.

- [ ] **Step 1: Write the failing tests** (`flex_on`, `flexible_plan`, `clock`, `admin`; English language; January taught as in Task 5):
  - `test_the_first_charges_one_invoice_per_student_with_a_line_per_course`: two flexible subscriptions of one student (second course via `other_course` and `course_teacher`) renew on Feb 1; one invoice, `subscription_id is None`, two lines, `amount_minor` equals their sum, `issued_on == date(2027, 2, 1)`, payer is the default payer.
  - `test_two_currencies_make_two_invoices`: a USD country price on the second plan gives two invoices.
  - `test_a_total_of_zero_makes_no_invoice_and_zero_lines_are_dropped`.
  - `test_running_twice_changes_nothing`: second `charge_flexible()` returns `{"renewed": 0, "invoices": 0, "failed": 0}` and the invoice count is unchanged.
  - `test_the_first_is_the_academys_first_not_utcs`: `update_settings(timezone="Asia/Riyadh")`; at `datetime(2027, 1, 31, 20, 30, tzinfo=UTC)` nothing renews; at `22:30` it renews and `issued_on == date(2027, 2, 1)`.
  - `test_a_student_who_cannot_be_invoiced_is_rolled_back_and_retried`: monkeypatch `payers.resolve_payer` to raise for one student; that student has no new subscription and no invoice, the other student has both, `failed == 1`; after removing the patch the next run renews and invoices the first student.
  - `test_a_failing_renewal_does_not_block_the_students_other_subscriptions`: deactivate one teacher; the other course still renews and is invoiced; the failed one is retried next run.
  - `test_nothing_runs_with_the_switch_or_invoices_off`: `set_features(flexible_plans=False)` and then `invoices=False` each give zeros and no renewal.
  - `test_an_expired_or_manually_renewed_subscription_is_left_alone`.
  - `test_the_task_runs_in_every_academy` (`tasks.charge_flexible()["pytest_main"] == "ok"`) and `test_the_job_is_scheduled_hourly_at_minute_25_with_its_own_limits` (mirror `scheduling/tests/test_lifecycle.py:142`).
- [ ] **Step 2: Run** `pytest etqan/billing/tests/test_flexible_job.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement** `charge_flexible`, `tasks.py`, the beat entry and the `JOB_PURPOSES` label. Lock order stays: subscriptions in id order (inside `renew_flexible`), then the invoice counter.
- [ ] **Step 4: Run** `pytest etqan/billing etqan/scheduling etqan/platform -q` (PASS), `lint-imports`, `ruff check etqan`.
- [ ] **Step 5: Commit** backend `feat(billing): monthly job that renews and invoices flexible plans`; meta `docs: flexible plans job` (`docs/features/billing.md`).

### Task 8: Scheduling API

**Files:**
- Modify: `backend/etqan/scheduling/api/serializers.py`, `payloads.py` (`STAFF_ONLY_ROW_FIELDS`, `subscription_row`, `subscription_detail`), `views.py`, `urls.py`; `services/flexible.py` (`preview_flexible`), `services/__init__.py`
- Create: `backend/etqan/scheduling/tests/test_api_flexible.py`

**Interfaces:**
- Consumes: Tasks 3, 5, 6.
- Produces: input fields `special_rate_minor` (create, update, renew: integer ≥ 0, optional) and `clear_special_rate` (update: boolean); `POST /api/v1/subscriptions/preview/` (`subscription.create`; body `student`, `package`, `starts_on`, `slots`, optional `special_rate_minor`); payload keys `plan_type`, `planned_minutes` for everyone and `hourly_rate_minor`, `special_rate_minor`, `adjust_minor` for the office only (add the three to `STAFF_ONLY_ROW_FIELDS`); detail keys `taught_minutes` and `unsettled` (`{"minutes", "amount_minor"}`, only for an ended flexible subscription with no renewal) for the office.
```python
@dataclass(frozen=True)
class Preview: sessions: int; minutes: int; rate_minor: int; currency: str; base_minor: int; charge_minor: int; first: date; last: date
def preview_flexible(*, student_id: int, package_id: int, starts_on: date, slots: Iterable[dict],
                     special_rate_minor: int | None = None) -> Preview   # 400 unless the package is flexible
```

- [ ] **Step 1: Write the failing tests** (`api_for("admin")`, `flex_on`, `flexible_plan`):
  - `test_creating_a_flexible_subscription_over_the_api`: POST with the plan, Jan 12, Monday and Wednesday slots is 201 with `plan_type == "flexible"`, `price_minor == 5000`, `planned_minutes == 300`; `GET /api/v1/billing/invoices/?subscription=<id>` returns one invoice of 5000.
  - `test_price_minor_is_refused_for_a_flexible_plan` is 400 on `price_minor`.
  - `test_the_preview_matches_what_creation_charges`: preview gives `sessions == 5`, `minutes == 300`, `rate_minor == 1000`, `currency == "EGP"`, `charge_minor == 5000`; a fixed package is 400.
  - `test_money_fields_are_office_only`: the admin row has `hourly_rate_minor == 1000`; the subscription's own student, logged in as in `test_api_subscriptions.py`'s student-scope tests, sees `plan_type` and `planned_minutes` but none of `hourly_rate_minor`, `special_rate_minor`, `adjust_minor`, `price_minor`, `currency`.
  - `test_patch_sets_and_clears_the_special_rate`.
  - `test_renewing_a_flexible_subscription_over_the_api_invoices_it`: POST `/renew/` with `{"starts_on": "2027-02-01"}` is 201 and the invoice exists.
  - `test_unsettled_shows_on_an_ended_flexible_subscription`: after a cancel with 2 extra lessons, `detail["unsettled"] == {"minutes": 120, "amount_minor": 2000}`.
- [ ] **Step 2: Run** `pytest etqan/scheduling/tests/test_api_flexible.py -v`. Expected: FAIL.
- [ ] **Step 3: Implement.** Serializer fields; `SubscriptionPreviewView` (`permission_codes = {"POST": "subscription.create"}`) with its route `path("subscriptions/preview/", ...)` placed before `subscriptions/<int:pk>/`; payload additions; `detail` adds `taught_minutes` and `unsettled` for the office. `preview_flexible` validates the student and the flexible package, resolves the rate (`special_rate_minor` or `package_price`), counts with `flexible.planned(...)` for `starts_on` to `month_end(starts_on)`, and returns `charge(rate, minutes, 0)` figures.
- [ ] **Step 4: Run** `pytest etqan/scheduling etqan/billing etqan/catalogue etqan/wallet etqan/vouchers -q` (PASS), then the whole suite with coverage `pytest --cov=etqan -q` (backend ≥ 80%), `python manage.py makemigrations --check --dry-run` (no pending migration), `lint-imports`, `ruff check etqan`.
- [ ] **Step 5: Commit** `feat(scheduling): flexible subscription API and the month preview`.

### Task 9: Dashboard: the plan type in the catalogue

**Files (dashboard repo):**
- Modify: `src/features/identity/schemas.ts` (`FeatureCode` add `"flexible_plans"`), `src/features/catalogue/schemas.ts`, `PackageForm.tsx`, `CatalogueList.tsx`, `src/features/scheduling/choices.ts`, `TermFields.tsx`, `src/features/billing/BillingOverview.tsx` (`PackagesStrip`), `src/features/vouchers/GenerateCodesDialog.tsx`, `src/features/scheduling/BundleRowFields.tsx` (package pickers show fixed plans only), `src/locales/{en,ar}/catalogue.json`, `scheduling.json`, `billingStitch.json`, `src/test/catalogue-fixtures.ts`
- Test: `PackageForm.test.tsx`, `CatalogueList.test.tsx`, `choices.test.ts` (new), `GenerateCodesDialog.test.tsx`

**Interfaces:** Produces `type PlanType = "fixed" | "flexible"`; `Package.plan_type`, `Package.sessions_total: number | null`; `packageFormSchema` gains `plan_type`; `useChoices(options?: { planType?: PlanType })` filters `packages`; locale keys `catalogue.packages.planType`, `.planTypeFixed`, `.planTypeFlexible`, `.pricePerHour`, `.perHourShort`, `scheduling.form.flexibleFacts`, `billingStitch.packages.perHour`.

- [ ] **Step 1: Write the failing tests** (`vi.mock("./api")` as `PackageForm.test.tsx` does; wrap in `CanProvider` with `adminWith("flexible_plans")` or `adminWith()` for off):
  - `PackageForm`: the plan-type select shows only when `flexible_plans` is on (or the plan being edited is flexible); choosing flexible hides duration and freeze days and the total line and labels the price "Price per hour"; submitting posts `plan_type: "flexible"`, `duration_value: 1`, `duration_unit: "month"`, `freeze_days_allowed: 0` and `price_minor: toMinor(price, currency)`; a fixed plan posts exactly as before.
  - `CatalogueList`: a flexible package row shows the price with the per-hour text and no sessions total; a fixed row is unchanged.
  - `choices.test.ts`: `useChoices({ planType: "fixed" })` omits flexible plans.
  - `GenerateCodesDialog`: a flexible plan is not offered.
- [ ] **Step 2: Run** `cd dashboard && pnpm vitest run src/features/catalogue src/features/vouchers/GenerateCodesDialog.test.tsx`. Expected: FAIL.
- [ ] **Step 3: Implement** the types, the form branch, the list branch (`"plan_type" in item` replaces `"sessions_total" in item` as the package marker, which `CatalogueList.tsx:134` uses), the `choices.ts` filter and its callers (`BundleRowFields`, `GenerateCodesDialog`: `planType: "fixed"`), `TermFields` facts line for flexible, `PackagesStrip` for flexible, and the `en` and `ar` strings.
- [ ] **Step 4: Run** `pnpm vitest run`, `pnpm exec tsc --noEmit`, `pnpm lint`. Expected: PASS.
- [ ] **Step 5: Commit** (dashboard) `feat(catalogue): flexible plan type in the plan form and list`.

### Task 10: Dashboard: flexible subscriptions

**Files (dashboard repo):**
- Modify: `src/features/scheduling/schemas.ts`, `api.ts`, `queries.ts`, `SubscriptionForm.tsx`, `TermFields.tsx`, `RenewDialog.tsx`, `EditDialog.tsx`, `SubscriptionDetail.tsx`, `PausesPanel.tsx`, `src/locales/{en,ar}/scheduling.json`, `src/test/scheduling-fixtures.ts`
- Test: `SubscriptionForm.test.tsx`, `SubscriptionActions.test.tsx` (the renew and edit dialogs), `SubscriptionDetail.test.tsx`

**Interfaces:**
- Consumes: Task 8 API; Task 9 `PlanType`, `useChoices`.
- Produces: `Subscription` gains `plan_type: PlanType`, `planned_minutes: number`, `hourly_rate_minor?: number | null`, `special_rate_minor?: number | null`, `adjust_minor?: number`; `SubscriptionDetail` gains `taught_minutes?: number`, `unsettled?: { minutes: number; amount_minor: number } | null`; `SubscriptionBody.special_rate_minor?`; `SubscriptionPatch { special_rate_minor?; clear_special_rate? }`; `RenewBody.special_rate_minor?`; `schedulingApi.preview(body)`; hook `useSubscriptionPreview(body | undefined)` (enabled only for a flexible plan, a student, a start date and at least one slot).

- [ ] **Step 1: Write the failing tests.**
  - `SubscriptionForm`: choosing a flexible plan shows the month preview (sessions, hours, charge from the mocked `schedulingApi.preview`), hides the fixed "fewer than the package" warning, and the submit body has **no** `price_minor`; typing a rate different from the plan's price sends `special_rate_minor`, leaving it equal sends none; a fixed plan posts as before.
  - `RenewDialog`: for a flexible subscription the package list holds flexible plans only, the price field is hidden and the body has no `price_minor`; for a fixed one the list excludes flexible plans.
  - `EditDialog`: a flexible subscription offers the special rate field and "use the plan's rate" (sends `clear_special_rate: true`); `starts_on` is hidden when `renewed_from` is set.
  - `SubscriptionDetail`: a flexible subscription shows the rate per hour, planned and taught hours, the adjustment and, when present, the unsettled amount; it does not show freeze days.
- [ ] **Step 2: Run** `cd dashboard && pnpm vitest run src/features/scheduling`. Expected: FAIL.
- [ ] **Step 3: Implement** the types and fixtures, `schedulingApi.preview` (`POST subscriptions/preview/`), `useSubscriptionPreview`, the form and dialog branches (a `perHour` and a `hidePrice` prop on `TermFields`), the detail rows, `PausesPanel` hiding freeze days for flexible, and the `en` and `ar` strings.
- [ ] **Step 4: Run** `pnpm vitest run --coverage` (thresholds hold), `pnpm exec tsc --noEmit`, `pnpm lint`.
- [ ] **Step 5: Commit** (dashboard) `feat(scheduling): flexible subscriptions in the form, dialogs and detail`.

### Task 11: Dashboard: invoices with lines

**Files (dashboard repo):**
- Modify: `src/features/billing/schemas.ts`, `InvoicePage.tsx`, `InvoicePrint.tsx`, `EditInvoiceDialog.tsx`, `src/locales/{en,ar}/billing.json`, billing fixtures
- Test: `InvoicePage.test.tsx`, `InvoicePrint.test.tsx`, `EditInvoiceDialog.test.tsx` (next to each component; create the file if one is missing)

**Interfaces:** Produces `interface InvoiceLine { subscription_id: number; description: string; minutes: number; amount_minor: number }` and `InvoiceDetail.lines?: InvoiceLine[]`.

- [ ] **Step 1: Write the failing tests.** `InvoicePage` with two lines shows both descriptions and amounts under the totals; with no lines it is unchanged. `InvoicePrint` renders one table row per line (and the single description row when there are none). `EditInvoiceDialog` hides the amount field when `lines` is non-empty.
- [ ] **Step 2: Run** `pnpm vitest run src/features/billing`. Expected: FAIL.
- [ ] **Step 3: Implement** the type, the lines table (money through `Money`), the print rows, the dialog guard and the strings.
- [ ] **Step 4: Run** `pnpm vitest run`, `pnpm exec tsc --noEmit`, `pnpm lint`. Expected: PASS.
- [ ] **Step 5: Commit** (dashboard) `feat(billing): invoice lines on the invoice page, print and edit dialog`.

### Task 12: Marketing site

**Files (marketing repo):** Modify `src/lib/site.ts` (`PublicPackage.plan_type: "fixed" | "flexible"`), `src/lib/i18n.ts` (a `perHour` string in both languages), `src/components/LiveCatalogue.astro`; test `test/components.test.ts`.

**Interfaces:** Consumes Task 1's public payload. Produces the card text for a flexible plan: the same weekly line (`packageLineText`) and the price followed by `/ hour` (Arabic `/ ساعة`).

- [ ] **Step 1: Write the failing test** in the `LiveCatalogue` describe: add `plan_type: "fixed"` to the existing package literal; add a flexible package (`sessions_per_week: 2`, `session_minutes: 60`, `price_minor: 1000`, `currency: "EGP"`) and assert the English HTML contains `"2 lessons a week · 60 minutes"`, `"10.00"` and `"/ hour"`, and the Arabic HTML contains `"/ ساعة"`; the fixed card still contains `"1,500.00"` and no `"/ hour"`.
- [ ] **Step 2: Run** `cd marketing && pnpm vitest run test/components.test.ts`. Expected: FAIL.
- [ ] **Step 3: Implement** the type, the strings and the component branch (`p.plan_type === "flexible"` appends the per-hour text after `priceText`).
- [ ] **Step 4: Run** `pnpm vitest run`, `pnpm check`, `pnpm lint`. Expected: PASS.
- [ ] **Step 5: Commit** (marketing) `feat(site): show flexible plans per hour`.

### Task 13: Plan-type hardening and test gaps

Added during execution (controller ruling R8): the reviews of Tasks 1 and 4 found that a plan's type can change under dependents, and the earlier tasks left a few test gaps.

**Files (backend repo):**
- Modify: `backend/etqan/catalogue/services.py` (`update_package` / `_check_plan_type`), `backend/etqan/vouchers/services/redeem.py` (`_activate`, `_renew`), `backend/etqan/scheduling/services/bundles.py` (`_plan_group`)
- Test: `backend/etqan/catalogue/tests/test_flexible_plans.py`, `backend/etqan/vouchers/tests/test_flexible_codes.py`, `backend/etqan/scheduling/tests/test_flexible_rules.py`, `backend/etqan/scheduling/tests/test_flexible_create.py`

**Interfaces:** Consumes Tasks 1, 3, 4. Produces: a flexible plan cannot be edited back to fixed (400 on `plan_type`); redeeming a code whose batch package is not fixed at redemption time is refused like a retired package (`errors.unavailable()`); a group bundle with a flexible package always errors on `rows.N.package`.

- [ ] **Step 1: Write the failing tests.**
  - `test_a_flexible_plan_cannot_be_edited_back_to_fixed`: PATCH `{"plan_type": "fixed", ...fixed fields}` on a flexible plan is 400 on `plan_type` and the stored row is unchanged; editing a fixed plan into flexible with the switch on stays 200.
  - `test_a_code_made_before_its_plan_became_flexible_cannot_be_redeemed`: an activation batch built on a fixed plan, then the plan edited into flexible (switch on): redeeming is refused like a retired package and no subscription is created; the same for a renewal batch.
  - `test_a_group_bundle_with_a_flexible_package_errors_on_package`: a flexible plan with an explicit `price_minor` and students whose countries resolve to different currencies gives the error on `rows.0.package`, not `rows.0.price_minor`.
  - Missing tests the reviews listed (no code change expected; if one fails it found a bug, fix it): a PATCH that re-sends `plan_type: "flexible"` on an already-flexible plan with the switch off is 200; fixed to flexible on a plan with 3 months or 5 freeze days is 400 with the switch on; a flexible pause starting after `term_ends_on` is refused, and one starting on the last day and reaching into next month is accepted; a start-date edit on a flexible term refuses a pause before the new start and accepts one after it with the numbers unchanged; `adjust_minor` of -2000 gives a charge of 3000 and +2000 gives 7000 on a 5000 base.
- [ ] **Step 2: Run** the four test files. Expected: FAIL for the three behaviour tests.
- [ ] **Step 3: Implement.** Catalogue: when the stored plan is flexible and the new type is fixed, `ValidationError("A flexible plan cannot be changed back to fixed. Deactivate it and create a fixed plan.", field="plan_type")`. Vouchers: at the start of `_activate` and `_renew`, refuse a batch whose `package.plan_type` is not fixed with `errors.unavailable()`. Bundles: at the top of `_plan_group`, refuse a flexible package with `ValidationError("Choose a fixed package.")` keyed to `rows.<index>.package` the way `_rekeyed` already does.
- [ ] **Step 4: Run** `pytest etqan/catalogue etqan/vouchers etqan/scheduling -q` (serial), `lint-imports`, `ruff check etqan`, `ruff format --check .`. Expected: PASS.
- [ ] **Step 5: Commit** backend `fix: flexible plan type cannot change under its codes, bundles and renewals`.

---

## Finishing

After Task 13, open one PR per repo (`backend`, `dashboard`, `marketing`), merge each into its `main`, then in the meta repo run `just bump` and open the meta PR (it carries the docs, `docs-site/src/data/features.json` and the pointers). CI fails a pointer that is not on `main`.
