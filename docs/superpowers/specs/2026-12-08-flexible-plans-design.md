# Flexible plans: a monthly charge worked out from the weekly schedule

**Status:** draft for the owner's approval, 2026-12-08. Not a parallel phase (like the integrations slices).
**Touches:** `catalogue`, `scheduling`, `billing`, the dashboard, the marketing site, `docs/features/`.
**After approval:** invoke `superpowers:writing-plans`. Nothing is built before that.

## 1. Why

Some academies price lessons by the hour, for students and for teachers. Teachers already work this
way: payroll pays `rate × session minutes` (`payroll/services/build.py`). Students do not.

- A package is a fixed bundle: "2 sessions a week for 1 month" is always 8 sessions (a month counts as 4
  weeks), at one flat price. A subscription copies the count and price and counts **sessions** against it.
- Real months differ. Two lessons a week on Monday and Wednesday give 8 sessions in January 2027 and 10 in
  March. Today the extra ones are never priced: they are deducted from the next renewal
  (`carried_over_sessions`), and sessions a student does not use simply expire.
- Nothing charges by itself. An invoice is made only when the office creates or renews a subscription, and
  nothing renews by itself (no auto-renew anywhere in `backend/etqan`).

The owner wants a **flexible plan**: it gives the student a number of sessions per week, and on the 1st of
every month the system charges for that month's sessions, so the charge follows the calendar and the hours.
The TutorHamster audit lists the nearest ideas (hourly price on packages, "calculate" totals, prepaid/postpaid,
normal/monthly: `CATALOG-003`, `SUB-006`, `SUB-007`).

## 2. What the owner decided

Each was confirmed with a worked example on 2026-12-08.

- **D-1** A new kind of plan, **flexible**. It does not exist today.
- **D-2** The plan gives a number of sessions per week (for example 2). On the **1st of every month** the
  system charges the student for that month's sessions, counted from the calendar, and keeps doing so
  **every month until the office stops it**.
- **D-3** **Money way.** After the 1st, the difference between the lessons taught and the lessons charged is
  settled in the next month's charge: extra lessons are added, lessons the academy cancelled are credited.
- **D-4** **One combined invoice per student** on the 1st, with a line per course. (Chosen over one invoice
  per course, knowing it is a new kind of invoice.)
- **D-5** **The hourly rate follows the plan unless the office set a special rate for the student.** (Option 3 of
  three: stays as it started / follows the plan / follows the plan unless special. The owner answered "go ahead"
  to the recommended option 3.)

The worked example (plan: 2 sessions a week, 60 min, 10 per hour; student: Monday + Wednesday):

| When | Charge | Sessions | Amount |
|---|---|---|---|
| Jan 12 (student starts) | rest of January | 5 | 50 |
| Feb 1 | February 8, plus January's difference (+2 extra lessons taught) | 10 | 100 |
| Mar 1 | March 10, plus February's difference (none) | 10 | 100 |

## 3. Calls made while designing

C-1 to C-4, and the lesson rules in C-5 (not its "unmarked" part), were shown to the owner on 2026-12-08 and no
change was asked for. The rest came out of the design and its review. The owner may overrule any of them.

| # | Call | Why |
|---|---|---|
| C-1 | "Charge" is an **invoice** made by itself on the 1st. The family pays it as any invoice (online, wallet, code, or the office records it). | The product has no auto-debit. |
| C-2 | A student who starts mid-month is invoiced **when the subscription is created**, for the sessions from the start date to the end of that month. That invoice has one line. | The existing create path already invoices. |
| C-3 | The plan's price is **per hour** (country prices too). | Owner: academies charge by the hour. |
| C-4 | **Fixed plans stay exactly as they are.** | Limits the blast radius. |
| C-5 | **What counts as taught** is the package rule (`rules.consuming`: the two absence switches `absent_consumes_session`, `excused_consumes_session`; a teacher's absence and a cancelled lesson do not count), **plus lessons still scheduled and unmarked**. A make-up replaces the missed lesson. Trial and "extra" lessons are free. To have a lesson charged, add a **regular** one. | One rule the academy already configures. Unmarked lessons count, or the last day's lessons would be credited every month and added back the next. |
| C-6 | Lessons count in minutes (`Session.minutes`), and a month's base amount is `round_half_away(rate × minutes, 60)`. | Payroll pays scheduled minutes. |
| C-7 | The month's count comes from the student's **real weekly slots**, not from the plan's number. The plan's number is the default the form suggests. | "Flexible": a student who takes a third slot is charged for it. |
| C-8 | Built as **monthly renewals by the system** (approach 1, §5): each month is its own subscription, from the 1st to the last day (the first one from the start date). | Reuses renewal, generation, invoicing and the chain the office already knows. |
| C-9 | A new switch `flexible_plans` (requires `invoices` and `manual_sessions`). It gates creating flexible plans and subscriptions **and** the monthly job; turning it off stops the renewals. | Every part of the product is a per-academy switch set by Etqan. Adding lessons by hand is how more hours happen. |
| C-10 | **Pauses** do not push the month's end and have no freeze-day cap. A pause known on the 1st lowers that month's count. A later pause is credited next month. A pause that reaches into the next month is copied to the renewal. | Calendar months must stay aligned with the 1st. |
| C-11 | "Extras come off next month" (`carried_over_sessions`) is **off** for flexible subscriptions. | The money way settles in money, not lessons. |
| C-12 | One combined invoice per student **and currency**. | Money is never summed across currencies. |
| C-13 | If a month's credit is bigger than its charge, the charge is 0 and the rest **carries** to the next month. | No money is lost or invented. |
| C-14 | A settlement is taken **when the next month is created**. A lesson changed after that is not re-settled. The office fixes it by hand. | Keeps it simple; it is rare. |
| C-15 | When the office **stops** a flexible subscription there is no automatic settlement. The subscription shows the unsettled hours and amount. The office issues an invoice or a wallet credit by hand. | Both tools exist; a refund policy is the academy's. |
| C-16 | No "running low" notice and no wallet "compensate with balance" for flexible subscriptions. A failed renewal shows up through the existing "subscription expired" notice (after grace). | Both would be noise or wrong money. |
| C-17 | Flexible plans cannot be used in bundles or system-code batches. | Limits the blast radius. |
| C-18 | The office can still renew a flexible subscription by hand. The job then finds it already renewed and skips it. | Existing behaviour, no new rule. |
| C-19 | **A renewal cannot change the plan type** (fixed to flexible or back). The renewal refuses it (400 on `package`), the renew dialog lists plans of the same type, and a code cannot renew across types. Switching a student is: end the old subscription, create the new one (no chain link). | A fixed chain settles in lessons and a flexible one in money. A mixed chain leaves the old term's extras and unused lessons unsettled, which is an anti-goal. |
| C-20 | **A difference is settled in money, at the rate of the term it belongs to.** Extras taught in January are charged at January's rate, whatever the rate is later. When a renewal changes the course or the plan, the difference still carries and shows on the new line. When it changes the **currency**, the old term's difference is not carried: it shows as unsettled (C-15). | A later rate change must not reprice past lessons. |
| C-21 | **A term is frozen when it is created.** Later edits to slots, pauses, teacher or start date never recompute its planned minutes, `sessions_total`, `price_minor` or its invoice. The next settlement catches the difference. `price_minor` cannot be edited on a flexible subscription. Its special rate can be set or removed, and that applies **from the next renewal**. `starts_on` can be edited only on the first term and only inside the same month. For another month the office cancels the subscription, voids its invoice and creates a new one. | One rule that keeps invoices, planned minutes and settlements consistent. |
| C-22 | **An invoice with lines has no editable amount** (it is the sum of its lines). To correct one the office voids it (allowed while nothing is paid) and issues a manual invoice. The settlement reads sessions and the stored term numbers, **never invoices**, so voiding or correcting an invoice does not change next month's charge. | Keeps the invoice equal to its lines. |
| C-23 | A **special rate is dropped when the plan's resolved currency changes** at a renewal; the plan's price then applies. | A rate belongs to one currency. It is the rule fixed plans already use when the currency changes (`carried_price`). |

## 4. Goals, non-goals, anti-goals

**Goals**
- An academy with `flexible_plans` on can sell a flexible plan, put a student on it, and have every month charged on
  the 1st with no manual step, one invoice per student.
- Months with more or fewer lessons charge more or less, and later changes settle in the next charge.
- Academies that sell fixed packages see no change.

**Non-goals (this version)**
- Auto-renew for fixed plans, and converting a fixed subscription to flexible by renewal (C-19).
- A refund or final-settlement tool (C-15), and a review step before the invoice goes out.
- Flexible plans in bundles and codes (C-17); a combined invoice for fixed subscriptions.
- Billing the actual in/out minutes, proration, minimum charges, discounts, tax lines.
- Stopping lessons for unpaid invoices; students booking their own hours; any change to teacher pay.

**Anti-goals** (a failure even if it technically works)
- A month charged twice, or a student charged on the 1st with no lessons planned.
- A lesson settled twice, or never settled with no way to see why.
- A fixed academy's subscription, invoice or notice changing in any way.
- A flexible subscription that lapses silently or shows "sessions left" that make no sense.
- The deploy breaking while the old and new releases run side by side.

## 5. Approaches

1. **A new plan type, renewed by the system each month.** *Chosen.* Each month is a subscription (calendar month),
   renewed by a job on the 1st, which also invoices. Reuses renewal (schedule, teacher, supervisor and
   substitutions copy), generation, payments and notices, and the chain the office already runs by hand. Cost:
   one row per student per month; the invoice needs lines (D-4); two rules in shared code branch on the plan
   type (pauses, carried-over sessions), so fixed behaviour needs regression tests.
2. **One subscription for the whole time**, with a monthly job and its own records. Rejected: expiry, pauses,
   renewal and every "sessions left" screen need special cases, and the same invoice change is still needed.
3. **A separate module.** Rejected: it would duplicate slots, generation, pauses, supervision and archive.

The owner handed over the "how" and was told the pick on 2026-12-08 ("I'll go with 1 unless you prefer 2").

## 6. Design

### 6.1 Catalogue: the flexible plan

- `Package` gains a type (`plan_type`): `fixed` (default; every existing row) or `flexible`. Names are the
  builder's.
- A flexible plan: `sessions_per_week` and `session_minutes` as now (the default schedule size and lesson
  length); the duration is fixed at 1 month (validated); `freeze_days_allowed` does not apply (0); `price_minor` +
  `currency` are the price **per hour**. Name, description and `is_active` as now.
- Country prices (`PackageCountryPrice`, `package_price`, the `price/` endpoint) work unchanged, per hour.
  Duplicate keeps them.
- A plan can be created as, or edited into, `flexible` only while `flexible_plans` is on.
- `sessions_total(package)` ("the only implementation") stays for fixed plans. For flexible, the package serializer
  and public payload give the type and the per-hour price instead of a total.
- Public site: `public_packages()` carries the type. The marketing site shows "10 / hour" for a flexible plan.
- A flexible plan is refused for a bundle row and a system-code batch (400, "Choose a fixed package.").

### 6.2 Scheduling: the flexible subscription

**On `Subscription`:** the plan type (copied at creation, like the other package numbers); the **rate per hour**
the term is charged at (`hourly_rate_minor`); an optional **special rate** (`special_rate_minor`, D-5); the
term's **planned minutes** `P`; and the **adjustment** `Adj`, signed money in minor units: the previous term's
settlement (C-20). The existing columns keep their meaning: `sessions_total` is the
term's planned session count, and `price_minor` is the **amount charged for the term** (what the invoice line
carries). Fixed-only columns hold neutral values (`duration` 1 month, `freeze_days_allowed` 0).

**The rate** (D-5). At creation and at every renewal the term's `hourly_rate_minor` is resolved as: the
subscription's **special rate** if the office set one, else the plan's current per-hour price for the student's
country (`package_price`). The subscription form pre-fills the plan's price; if the office types a different one,
it is saved as the special rate. Removing the special rate returns the student to the plan. A special rate is in
one currency: if the plan's resolved currency for the student changes, the special rate is dropped at that renewal
and the plan's price applies (C-23). A plan price change reaches running students on their next renewal, never
the current, already invoiced term (C-21).

**The term** is the calendar month. The first term runs from `starts_on` to the month's last day, and every later
term from the 1st to the last day. One function in `scheduling/dates.py` owns it.

**The charge for a term** (one function, used by create, renewal, the job and the form's preview):

1. `P` = for each active slot, the minutes of every date of its weekday inside the term, from `max(starts_on, term
   start)`, leaving out dates inside the subscription's pauses. It is read from the **slots**, not from generated
   sessions: on the 1st the horizon (14 to 60 days) has not generated the whole month. A stopped schedule
   (`schedule_status`) plans 0.
2. `Base = round_half_away(rate × P, 60)`.
3. `Adj` = for a renewal, `D_prev − U_prev`. `D_prev = round_half_away(rate_prev × (T − P_prev), 60)` is the previous
   term's difference in money at its own rate, where `T` is the minutes taught-or-pending in that term (C-5: its
   sessions of kinds regular and compensation that `rules.consuming` accepts **or** that are still scheduled and
   unmarked). `U_prev = max(0, −(Base_prev + Adj_prev))` is the credit it could not use (C-13). For a first
   term `Adj = 0`.
4. Charge `= max(0, Base + Adj)`. This is `price_minor`.

Worked check against §2, in minor units (10.00 = 1000): January: `P` 300 min, Base 5000, Adj 0, charge 5000;
taught 420 min, so D = +2000. February: P 480, Base 8000, Adj +2000, charge 10000; taught 480, so D = 0. March: P 600,
Base 10000, charge 10000. Credit case: January taught 360 min against P 480, so D = −2000 and February's charge is
6000.

**Create** (`create_subscription`): copy the plan, add the slots, then compute `P`, `sessions_total` and
`price_minor` (they need the slots), then generate the horizon. It refuses a student or teacher who is not active, as
now.

**Renew** is the existing `renew_subscription` with the term start on the 1st and the price and `Adj` from the
function above. Slots, supervisor, schedule status and overlapping substitutions carry over as now; **pauses that
overlap the new month are copied** (C-10). It refuses a different plan type (C-19).

**Edits** (C-21). `update_subscription` on a flexible subscription refuses `price_minor` and accepts a special rate, set
or removed (from the next renewal). `starts_on` is limited as in C-21. Teacher, notes, slots and pauses change as for any
subscription, and the numbers of the current term stay as invoiced.

**Derived values** (`rules.derive`, `rules.term`, `add_pause`): for flexible, paused days do not extend
`ends_on`, there is no freeze cap, and `carried_over_sessions` is 0 (C-11). `sessions_remaining` and
`extra_sessions` still describe the month. `notices.subscriptions_running_low` skips flexible subscriptions.

**Unsettled difference** (C-15): for a stopped or ended subscription, the read is `D − U` of its last term (hours:
`T − P`), shown on the subscription.

### 6.3 Billing: the monthly invoice

**Invoice lines.** A new `InvoiceLine`: `invoice`, `subscription_id` (a plain id, as `Invoice.subscription_id`),
`description`, `minutes`, `amount_minor`. An invoice for a flexible subscription always has lines. When it has
exactly one, `Invoice.subscription_id` is also set, so every existing reader keeps working. A combined invoice
leaves it null, and `amount_minor` is the sum of the lines. Fixed invoices have no lines. `update_invoice` refuses an
amount edit on an invoice with lines (C-22); void works as now and keeps the lines.

Readers that learn about lines (every one of these reads `subscription_id` today):
- `payment_statuses(ids)` (a subscription's paid/partial/unpaid/overdue is its invoice's, combined or not), and
  `refuse_if_invoiced` (the delete guard);
- the invoice list filter by subscription (`billing/api/views.py`), the invoice payload, the invoice detail and
  the printout, and the dashboard's `SubscriptionInvoices`;
- vouchers' `_in_scope`: a scoped code already treats "no subscription" as a mismatch, so it refuses a combined
  invoice with no change; an unscoped code still works.

**The job** `billing.charge_flexible` is a Celery beat entry, hourly (suggest minute 25, after scheduling's :05),
looping every academy with the switch on through `for_each_academy(atomic=False)`, with one short transaction per
student so one failure never blocks the rest. For each student it selects the flexible subscriptions that are live
(active or paused), not archived, with no live renewal and whose term has ended on the academy's local calendar.
In one transaction:

1. Renew each of them (a savepoint each, in subscription id order; the existing `already_renewed` conflict makes a
   re-run harmless).
2. Group the renewals by currency, drop lines of 0, and for each group issue one invoice with
   `invoices.issue(by=None)`: the student, the default payer (`payers.resolve_payer`), `issued_on` = the
   academy's today, `due_on` = today + `invoice_due_days`, a description in the academy's language ("Monthly
   charge — February 2027"), and one line per renewal ("Quran — February: 8 h × 10.00 = 80.00, plus January's
   difference 20.00 = 100.00"). A total of 0 makes no invoice.

Lock order is the existing one: subscriptions in id order, then the invoice counter, then the invoice. A renewal that
fails (for example the teacher was deactivated) is logged and retried on the next run. If it is not fixed, the
subscription expires after grace and the existing "expired" notice reaches the office (C-16). An *expired*
flexible subscription is not renewed by the job; the office renews it by hand.

A subscription **created** on another day is invoiced by the existing create path (C-2), through the same billing
function, with one line.

### 6.4 What people see

- **Office.** The plan form has a type choice (only while the switch is on); flexible shows price per hour, lesson
  length, sessions per week and country prices, and hides duration and freeze days. The subscription form shows the
  rate (the plan's, or a special one for this student) and a **preview of the month's count and charge** (one backend function, not a second copy in JavaScript).
  The detail shows the rate, planned and taught hours, the adjustment and the unsettled difference. The list shows
  one row per month; old months archive as today.
- **Student and parent.** The month's subscription as now (sessions used and remaining), and the invoice with its
  lines in the existing invoices pages. Subscription payloads keep hiding `price_minor` and `currency` from them
  (`STAFF_ONLY_ROW_FIELDS`); they read amounts on the invoice.
- **Teacher.** No change. **Today board.** No change.
- Labels in Arabic and English in the per-area locale files; RTL as elsewhere.
- `SubscriptionTerms` (prepaid/postpaid, normal/monthly) is untouched.

### 6.5 Switch, rollout, migrations

- New switch `flexible_plans` ("Flexible plans" / "الباقات المرنة"), group `money`, off by default,
  `requires=("invoices", "manual_sessions")`. Etqan sets it per academy.
- Nothing changes for an academy until the switch is on and a flexible plan exists.
- Migrations are additive and safe while the old release still runs: new columns with `db_default` (the B2-16
  pattern), a new `InvoiceLine` table, no constraint the previous release can violate. Run `migrate_schemas`; the
  template schema is rebuilt by `bootstrap_platform` as usual.
- Deploy: the new beat entry and task need `celery_beat` and the workers restarted.

### 6.6 Where it touches

- **Backend.** `catalogue` (models, services, serializers, public payload); `scheduling` (models,
  `services/subscriptions.py`, `rules.py`, `dates.py`, `notices.py`, `bundles.py` refusal, API payloads and
  serializers); `billing` (models, `services/invoices.py`, `services/subscriptions.py`, a new `tasks.py`, the
  invoice API); `vouchers` (batch validation, `redeem._renew`); `wallet/services/compensation.py`;
  `platform/features.py`; `config/settings/base.py` (beat); `tenants` seeds.
- **Dashboard.** `features/catalogue` (`PackageForm`, schemas, list); `features/scheduling` (`SubscriptionForm`,
  `SubscriptionDetail`, lists, `RenewDialog`, bundle forms refuse flexible); `features/billing` (invoice detail with
  lines, `SubscriptionInvoices`, print); locales `ar` and `en`.
- **Marketing site:** `LiveCatalogue.astro`, `lib/site.ts`. **Docs:** `docs/features/` catalogue, subscriptions,
  billing, feature-toggles.

## 7. Constraints

- Tenancy: the new table lives in the academy schema; the job loops academies explicitly; migrate with
  `migrate_schemas`.
- Money is integer minor units plus currency. Stored instants are UTC. "The 1st", "the month" and weekday counts
  use the academy's local calendar (`billing/clock.py`, `scheduling/dates.py`).
- Module boundaries (`lint-imports`): billing reads and renews through `scheduling.services`; scheduling's core
  never imports billing (its API layer already calls it for `payment_statuses`).
- Lock order: subscriptions first, then sessions (Plan 4); in billing, subscription, counter, invoice.
- Production deploys automatically from green `master`; old and new releases overlap.
- TDD. Backend coverage ≥ 80%; dashboard lines and statements ≥ 80, branches and functions ≥ 70.
- Everything translated (Arabic, English); RTL checked.

## 8. Tests (TDD)

- **The month's count.** Month lengths and leap years; a start on the 1st, mid-month and the last day; slots on
  month-boundary weekdays; pauses inside, overlapping and spanning two months; a stopped schedule; a slot added or
  removed after the charge.
- **Settlement.** Extras, academy cancellations, teacher absence, the two absence switches, make-up and original,
  trial and "extra" lessons, unmarked past lessons counting as taught, a lesson postponed across the month end,
  credit bigger than the charge carrying forward, the unsettled difference after a stop, a rate change not
  repricing the previous difference (C-20), a currency change not carrying it.
- **Frozen terms** (C-21). Slot, pause, teacher and start-date edits leave `P`, `sessions_total`, `price_minor` and
  the invoice as created; `price_minor` edit refused; a rate edit applies from the next renewal; `starts_on` only on
  the first term and inside the month.
- **Renewal rules.** A cross-type renewal is refused both ways, and by a code (C-19); a manual renewal is skipped by
  the job (C-18).
- **The rate** (D-5, C-23). A special rate survives a plan price change; a student without one follows the plan
  from the next renewal; the form saves a typed rate as a special rate only when it differs from the plan's;
  removing it returns the student to the plan; a currency change drops it; the current term is never repriced.
- **The job.** One renewal and one invoice per student per currency; two courses give one invoice with two lines;
  two currencies give two invoices; zero lines dropped and a zero total makes no invoice; re-run and two concurrent
  runs are harmless; one failing subscription does not block the others; a deactivated teacher means no renewal and
  later an "expired" notice; local-date edges (a timezone ahead of or behind UTC, the 31st at 23:30); the switch off
  or `invoices` off skips the academy.
- **Invoice lines.** Payment status for every subscription on a combined invoice; the delete guard; the invoice
  list filter by subscription; a scoped code against a combined invoice; an amount edit refused and void allowed
  (C-22), with next month's charge unchanged; print and detail show the lines.
- **Fixed regression.** Fixed create, renew, pause, carried-over sessions, invoice and payment status unchanged.
- **Catalogue and site.** Create, edit, duplicate (country prices kept), validation, refused while the switch is
  off, bundles and codes refuse a flexible plan, the public payload.
- **Dashboard.** Plan form and subscription form with the preview; detail, list and invoice detail; the renew dialog
  lists only same-type plans; fixed screens unchanged; coverage thresholds met.
- **Migrations.** `makemigrations --check`, additive, `db_default`s, the previous release's inserts stay valid.
  `lint-imports` clean.

## 9. Left to the builder, and open for the owner

**Left to the builder.** Field and table names. How `T` is written as a query. Where the rounding helper lives
(`payroll` and `consultations` each have a copy; a shared one in `platform` is the cleaner home), and how a
negative difference rounds (suggest half away from zero, so a credit and the matching extra are equal and
opposite). The job's minute of the hour and its batching. The line and description wording. Screen layouts. Slice
order (suggested: catalogue, scheduling's month function and renewal, invoice lines, the job, screens, site and
docs). Seed data for a demo flexible plan.

**Open for the owner.** Nothing: every question the review raised is answered (D-1 to D-5, C-19 to C-23).
