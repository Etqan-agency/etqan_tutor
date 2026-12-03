# Manual browser pass — 2026-12-03

Tester: Claude, by hand in Chrome (extension), local stack `etqan-inv`, academy `demo`.
Code: every submodule at `origin/main`. All features on in `demo`. `GATEWAYS_SIMULATE=True`.

## Coverage

| Role | Screens crawled (load, API errors, JS errors) | Workflows done by hand |
|---|---|---|
| Visitor | 48 academy-site pages + 31 Etqan-site pages/images | Contact/trial form (empty + valid), 4-step "My children" registration (password mismatch, consent required), email verify, sign-in before approval |
| Academy admin | 68 sidebar screens | Wrong password; new student (empty, bad email, duplicate email, valid); new subscription (sessions + invoice generated); partial payment (overpay refused, 500.50 recorded, balance 999.50); approve registration; inquiries; Arabic/RTL scan of all 68 screens |
| Teacher (Bilal) | 14 screens + 8 admin URLs | Attendance (student + teacher), report (validation + save), new homework |
| Student (Yusuf) | 17 screens | Homework answer; bogus discount code; online payment declined, then paid; replayed the paid checkout (no double credit) |
| Parent (Omar) | 16 screens | Sign-in by phone; amount-owed total checked against invoices |
| Supervisor (Sara) | 12 screens + 4 admin URLs | Read-only check (no add/edit actions), admin pages refused |
| Etqan staff (ops) | 67 console pages + first record of each list | — |

Permission and isolation probes (all held):
- The teacher gets 403 on invoices, students and roles.
- The teacher's payslips list shows only their own; another teacher's payslip id returns 404.
- The student and parent see only their own or their children's invoices; another student's invoice returns 404 in the UI.
- Admin URLs redirect the teacher to Home and show "no access" to the supervisor.

Emails (Mailpit), all checked:
- invite and new invoice for the new student;
- confirm, received and welcome for the registration.

## Findings

| # | Sev | Where | What | Repro |
|---|---|---|---|---|
| 1 | P3 | Dashboard, `StudentForm` / `TeacherForm` / `ParentForm` | A not-found person page arms the unsaved-changes guard. Every link (sidebar, "New subscription") then pops "unsaved changes" (`window.confirm`), and closing the tab warns too. | Open `/app/people/students/1`, `/teachers/1`, `/parents/1` or `/students/abc`, then click any link. Valid pages are fine. Likely cause: the form has no `values`, so `isDirty` is true (e.g. `useController(... defaultValue: [])` for tags); the guard should also require that the record loaded. |
| 2 | P4 | Staff home vs admin home | "Today's sessions" shows 7 for the supervisor and 6 for the admin on the same day. The staff card counts every Today-board row, `at_disposal` included; `sessions_today_stats` excludes `at_disposal` and cancelled. | Demo today: 7 sessions, one `at_disposal`. `StaffTodayCard.tsx:71` uses `board.data.rows.length`. |
| 3 | P4 | `/app/register` step 3 | The "Wednesday" label is clipped ("Wednesda") and the Thursday checkbox overlaps it. | Viewport about 1500px wide, "My children" → step 3. |
| 4 | P3 | Dashboard date/time display | Some screens format instants in the **browser's** time zone, not the user's or academy's. The same UTC admin sees a 13:41 UTC registration as "1:41 PM" but a 13:43 UTC inquiry as "3:43 PM" (browser is Africa/Cairo). | `new Intl.DateTimeFormat(i18n.language, {...})` with no `timeZone` in: `website/InquiriesList`, `quicklogin/SecurityLogPage`, `quicklogin/LastSignIn`, `library/LibraryList`, `employment/ContractsList`, `employment/MyContractsCard`, `studentReports/ReportsList`, `curriculum/UpgradesList`, `chat/GroupsPage`, `certificates/CertificateDialog`, `gateways/PublicLinkPage`. Check each one: some may be date-only. |
| 5 | P3 | Etqan console, Etqan invoice lines | Opening any existing line gives **500** (`KeyError: 'invoice'`). | `/admin/etqan_billing/etqaninvoiceline/1/change/`. `has_change_permission` is False, so the view is read-only and `invoice` is not a form field, but `NewLineForm.__init__` (`etqan_billing/admin.py:674`) indexes `self.fields["invoice"]`. Guard with `if "invoice" in self.fields`, or use a separate form for viewing. |

## Fixes (same day, branch `fix/browser-pass-2026-12-03` in `dashboard` and `backend`, uncommitted)

| # | Fix | Proof |
|---|---|---|
| 1 | The guard arms only when there is a form to edit: `(isNew \|\| person !== undefined) && isDirty …` in Student/Teacher/ParentForm. The same root cause sat in `AvailabilityEditor`, which the teacher page renders under a not-found teacher; it now needs `data !== undefined`. | `PersonFormsGuard.test.tsx` and `AvailabilityEditorGuard.test.tsx`. Both force `isDirty` via `src/test/force-dirty.ts`, because jsdom never makes the renders that turn the empty form dirty. They were red before the fix. Browser: not-found student, teacher and parent pages navigate with no prompt; an edited real student still asks. |
| 2 | `StaffTodayCard` counts rows in state `generated` or `completed`, exactly what `sessions_today_stats` counts. | `StaffTodayCard.test.tsx` (7 states → 3). Browser: the supervisor sees 6, the same as the admin. |
| 3 | The preferred-days grid is `repeat(auto-fill, minmax(7.5rem, 1fr))`, so it fits the narrow card at any screen size, instead of 4 columns from `sm:`. | Browser: 2 columns, no label overflows, in English and Arabic. |
| 4 | New `momentIn(instant, zone, language)` in `lib/zoned-time.ts`; the registration `stamp` now reuses it. Ten screens now format on the P5-8 zone. **Academy** zone: Inquiries, Security log, Last sign-in, Library, Contracts, Student reports, Level upgrades, Chat groups, Certificate revocation. **Viewer's own** zone: My contracts. The public payment-link page is left on the browser's clock on purpose: the payer is anonymous and has no stored zone. | One red-then-green test per screen, with the academy in Asia/Tokyo or Kiritimati and the runner in UTC. Browser: the inquiry now reads 1:43 PM (UTC academy), as Registrations does. |
| 5 | `EtqanInvoiceLineAdmin` uses `NewLineForm` only to add a line. An existing line opens read-only (invoice, kind, description, amount as money). | `test_an_existing_line_opens_read_only` covers a manual line and a usage line; it failed with the same `KeyError`. Browser: line 1 shows "5.00 USD"; the add form is unchanged. |

Checks run:
- Backend: `pytest etqan/etqan_billing` 166 passed; Ruff clean; `lint-imports` 56 kept, 0 broken.
- Dashboard: Biome clean on changed files; `tsc -b` exit 0.
- Dashboard full Vitest run: 4,466 of 4,468 passed.
  - `routes/_authed/index.test.tsx` failed because its Today-board fixture rows had no `state`. The fixture now gives them real states and the test passes.
  - `AdsManager > edits without a new banner` fails on untouched `main` too. It is pre-existing and not related to these fixes.

Environment only, not product bugs:
- 6 demo media files (logo, hero, recorded-course thumbnails) return 404 because their DB rows point to files that don't exist in this checkout's `backend/etqan/media`. Media serving itself works.
- Chrome-extension typing sometimes added a stray character (homework title "Al-Ikhlasp"); retyping with a direct value set avoided it.

## Observations (by design or worth a look; not filed as bugs)
- Only about 2 weeks of sessions exist at subscription creation (4 of 8). This is the rolling `generation_horizon_days`; the rest appear as time passes.
- Invoice text follows the student's preferred language. New students default to Arabic, so an English-speaking admin sees an Arabic description.
- The contact form says "reaches the academy as a trial-lesson request". It lands in **Website → Inquiries**, not under Trials. Worth aligning the wording or the destination.
- The simulated payment page for an already-paid checkout still offers Pay, Decline and Expire. Pressing Pay is harmless (idempotent).
- "I'm in" check-in stays offered on a session that is already completed.

## Test data created (local only)
- Student "QA Manual Student" (`manual1@qa.etqan.test`, id 20), subscription 32, INV-000029 partly paid (500.50).
- INV-000013 paid online (simulated).
- Session report and attendance on Reg Adult One's 12:00 session.
- Homework for Yusuf, answered.
- Parent "QA Reg Parent" (id 21) and child "QA Reg Child" (id 22), approved.
- Inquiry 4 ("QA Lead Visitor").

## Re-test after the fixes (same day)

Every role was run again on the fixed code in Chrome.

| Role | Screens | Workflows re-run |
|---|---|---|
| Academy admin | 68 sidebar + 12 website tabs + first record of 15 lists | New student → subscription (4 sessions, INV-000030) → full payment (balance 0); approve a registration; confirm a consultation; not-found student/teacher/parent pages navigate with no prompt |
| Staff: Nadia (sessions + attendance) | 6 | Marked attendance; it persisted (session Completed). Other areas refused in the UI and the API (403); student page read-only |
| Staff: pstaff (people + settings, **two-factor**) | 13 | Two-factor sign-in: a wrong code is refused, a valid code signs in. Other areas refused |
| Teacher | 14 | Reviewed and completed Yusuf's homework with a comment; admin pages redirect home |
| Student | 17 | Sees the teacher's comment; online payment of INV-000015 (simulated) → paid, balance 0; amount owed matches the invoices (EGP 2,400) |
| Parent | 16 | Amount owed fell by exactly the 1,500 paid (EGP 4,850 → 3,350; USD 15); other families' invoices 404 |
| Supervisor | 12 | Today's sessions 6, the same as the admin |
| Self-registered parent (approved last round) | 16 | Signs in, sees their account |
| New adult registration | 17 | 4 steps (preferred days layout fine) → email confirm → held for approval (403 `registration.pending`) → approved → signs in as a student |
| Visitor | 48 academy pages, 30 Etqan pages | Booked and paid a consultation (simulated) → manage page shows "Under review" → admin confirmed it. Forgot password: a weak password is refused, the reset works, the old password fails, the used link is refused. Etqan contact form → lead appears in the console |
| Etqan staff console | 67 lists, 31 records, every invoice line | All 200 |

New problems found in the re-test, both fixed:
- **6. P3, backend.** A private file whose row outlived the stored file gave a **500** (`FileNotFoundError`). The Certificate templates page hit it on every visit. Four endpoints shared the same copy-pasted response, so the fix is one helper, `etqan.platform.uploads.private_file_response`, that returns a 404 in that case. Chat attachments, chat group images, employment contracts and learning files now use it.
  - Proof: `test_private_file_response_*` (4) and `test_a_template_whose_image_is_gone_is_a_404`, red before and green after.
  - Proof: 862 passed in platform, learning, chat and employment; Ruff clean; contracts 56/0.
  - Live: the endpoint returns 404, and the page shows "The image could not be loaded."
- **7. Test only, dashboard.** `AdsManager > edits without a new banner` raced the Edit button's next-frame focus: jsdom typed the title into Kind. The real app edits fine (checked live: PATCH 200 with a JSON body). The test now waits for Kind's focus before typing. It passed 3 runs in a row.

Server log for the whole re-test: no other 5xx. Every 4xx was a deliberate probe or an expected refusal.

Full dashboard Vitest after all fixes: **505 files, 4,468 tests, all passed.**
