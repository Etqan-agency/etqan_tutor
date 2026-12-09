# Phase B12 — Mobile app with join tracking and alarms — Design

**Date:** 2026-12-07
**Status:** Approved by the owner 2026-12-07 (decisions in §12). Implementation in progress, slice by slice.
**Reopens:** ledger E4 (2026-10-10, "hold the native mobile app") and slices B11c–B11g of
`2026-10-09-b11-apps-design.md`. Per the owner's instruction in the 2026-12-07 planning session the native app is
reopened and its first release (V1) includes the join alarm and push notifications. **The ledger entry must be
updated by the conductor before B12 slices start** (§12, D-1).
**Amends:** B11-6 (push is not only a delivery of `Notification` rows), B11-10 (the apps may add endpoints when the
rule they serve lives on the server), and the "no new business rules" principle only in the sense of §3 M-2.
**Evidence:** code survey of `etqan_tutor` at meta `125eb177`, backend `298edd0`, dashboard `ea6660c`, 2026-12-07.
Platform behaviour (iOS, Android, store policy) is from public sources and general knowledge, **to be re-verified
in the M0 device spike**; nothing in §7 is a promise until then.

## 1. Goal

A phone app for teachers, students and parents of any Etqan academy, limited to: lessons and schedule, the study
plan (levels and topics), students, homework, notifications. Its headline feature: every time is shown in the
user's own timezone, and **if a teacher or a student has not joined a lesson when it starts, their phone rings like
an alarm; if they still do not join, the system escalates to WhatsApp and then alerts the academy office.** A parent
is rung for their child's lessons. One app serves all academies (B11-4).

## 2. What exists today (surveyed 2026-12-07)

| Area | Today | Consequence |
|---|---|---|
| Joining | "Join" is a plain link to `Session.meeting_url`. Nothing records a join. Zoom's webhook handles `meeting.ended` only. | The system cannot tell who is late. Join tracking is new and is the base of everything else. |
| Lateness | `session.late` (`notifications/finders.py`, `scheduling/services/notices.py`) fires only when **both** attendances are `not_set`, once per session, 5 min after start. | Not per person; not usable. Replaced when `join_alarms` is on. |
| Attendance | Teacher/office mark it by hand; it drives pay and package use. `teacher_in_at`/`student_in_at` exist but students cannot set theirs. | Join must be stored apart from attendance and never write it. |
| Auth | Session cookie + CSRF only; no tokens. Tenant = Host header; no academy lookup. | B11c: bearer tokens per device, 2FA, lookup on the base domain. |
| Push | Web Push (VAPID) only; `devices/push_hosts.py` rejects FCM/APNs hosts. No device tokens. | Native push provider and token storage are new. |
| Jobs | `notifications.scan` every minute, tenants in sequence (`for_each_academy`); `devices.push` fans out one task per academy; one Celery queue; Redis without persistence. | Alarms need their own queue, per-academy fan-out and Postgres as the source of truth. |
| Time | Sessions `starts_at` UTC; slots are the academy's wall clock; `User.timezone` per user. The session payload carries the student's timezone, not the teacher's. | Add the teacher's timezone to the payload. |
| Data for the screens | No "my students" endpoint for teachers (`people/students` is office-only). Homework has no due date or grade; uploads allow `.m4a`, not HEIC/video/raw AAC; 10 MB. Study plan = levels, topics and progress (`learning`); there is no "study plan" entity. Feature switches off by default answer 404. | One new read endpoint; the app converts photos and records M4A; screens follow `me.features`. |
| Schema | OpenAPI exists but scheduling and learning views are hand-built `APIView`s with no `extend_schema`. | No generated client; hand-written client plus contract fixtures. |

## 3. Decisions

| # | Decision |
|---|---|
| M-1 | **V1 contains the alarm and push notifications.** Out of V1: pairing a child's device without an account, Zoom `participant_joined`, native Google sign-in, due dates and grades for homework, Spanish. |
| M-2 | **The server decides, the app rings.** Who is late, when to ring, when to escalate and when to stop are server rules (new app `etqan.joinwatch`). The app adds no business rule; it shows state, registers a device, records a join through the server and plays alarms the server planned. |
| M-3 | **"Joined" means "pressed Join (app, web, join page) or someone confirmed presence"**, not proof of presence in the meeting. It never writes attendance, `*_in_at`, pay or consumption. The office UI says so. |
| M-4 | **Per-person lateness.** Teacher and each student are watched separately. A group class has one `Session` row per student with a shared meeting (`scheduling/services/meetings.py`); the teacher's join covers every row of the class (key: teacher, `starts_at`, minutes). |
| M-5 | **Postgres is the source of truth for alarms.** No Celery ETA or countdown tasks. A 30-second beat fans out one task per academy on a dedicated `alarms` queue with its own worker. |
| M-6 | **Alarms are local and pushed (hybrid).** The device schedules the next 72 hours from the server's plan as a safety net; the server also pushes `ring`, `stop` and `resync`. One id, `academy:session:subject:starts_at`, deduplicates the two. |
| M-7 | **No PushKit/CallKit, and no reliance on iOS Critical Alerts.** iOS: AlarmKit (iOS 26+) where it works, otherwise Time-Sensitive notifications with a long sound. Android: high-priority FCM data message, foreground service looping the alarm, full-screen activity, `setAlarmClock` as the local fallback. The app tells the user honestly what their phone can do (§7). |
| M-8 | **Escalation never marks absence.** Absence changes pay and package use and stays a human action. |
| M-9 | **Three switches, all off by default:** `mobile_app` (app sign-in and native push), `join_tracking` (recording joins, the join page, the office board), `join_alarms` (watches, ringing, escalation; requires `join_tracking`, **not** `mobile_app`, so WhatsApp and office escalation work for academies without the app). |
| M-10 | **One app, several accounts.** A person can have accounts in several academies (users are per academy). The app stores a list of `{host, token, user}`; cache keys, alarm ids and push payloads carry an `academy_key`. |
| M-11 | **New endpoints are allowed when the rule they serve is on the server** (amends B11-10): sign-in/devices/lookup (B11c), join/presence/alarms (joinwatch), `my-students`. Everything else calls existing `/api/v1/` endpoints with their permissions, switches and impersonation guards. |
| M-12 | **Shadow mode first.** Each academy runs two weeks with watches computed and nothing sent, to measure false alarms before ringing is enabled. |
| M-13 | **No digital sales in the app** (B11-5 stands). Account deletion is available in the app. |

## 4. Slices

| Slice | Contents | Requires |
|---|---|---|
| **B12a — spike** | Throwaway prototype on real devices: AlarmKit, push-triggered alarm and remote cancel on iOS; full-screen intent, FCM with the app killed, OEM battery killers on Android. Count students who can actually sign in (no email, no login). Output: a written go/no-go per platform. | D-1, D-2 |
| **B12b — join tracking** | `joinwatch` app: `SessionJoin`, join/presence/link endpoints, dashboard `JoinLink`/`HostLink` use them, office "Not joined now" board. Switch `join_tracking`. | B12a go |
| **B12c — alarm engine** | Watches, tick, `Delivery` log, WhatsApp and office escalation through `notifications` kinds, settings, shadow mode, `alarms` queue and worker. Switch `join_alarms`. Useful without the app. | B12b |
| **B12d — app API** | Academy lookup, `AppDevice` and bearer tokens with 2FA, native push provider (`integrations.resolve('push')`), `alarms/` plan endpoint, `my-students`, teacher timezone in the session payload, contract fixtures. Switch `mobile_app`. | B12a; B11c claims |
| **B12e — app shell** | Repo `etqan_tutor_mobile` (Expo, TypeScript, dev builds): academy picker, sign-in, accounts, schedule, join, notifications and preferences, ar/en with RTL, branding, timezones. | B12d; repo created by the owner |
| **B12f — native alarm** | Local module `etqan-alarm` (Swift/Kotlin), readiness screen, plan sync, stop/resync handling, receipts. | B12c, B12e |
| **B12g — study plan, students, homework** | Teacher: my students, progress, topic completion, homework set/review. Student/parent: progress, homework answer with photo/file/M4A. | B12e |
| **B12h — pilot and release** | One academy: two weeks shadow, two weeks live; store listings and review; owner-run submission. | all |

Order is deliberate: B12b and B12c give academies WhatsApp and office escalation before any app exists and measure
false alarms before any phone rings.

## 5. Backend design (`etqan.joinwatch`, plus claims)

### 5.1 App and contracts
- New tenant app `etqan.joinwatch`, under a `── phase B12 ──` marker in `TENANT_APPS`, routed under that marker in
  `config/api_router.py`.
- Import contract: it may import only `etqan.platform`, `etqan.academy.services`, `etqan.identity.services`,
  `etqan.scheduling.services`, `etqan.integrations.services`. Only `etqan.notifications` (and seeds) may import
  `etqan.joinwatch.services`. `etqan.scheduling` never imports it. It does not import `etqan.devices`.
- `etqan.devices` contract is extended with `identity.services` and `integrations.services` so ordinary
  notifications also reach native tokens (amends B11-6, B11-8).
- Migrations are blue/green safe (nullable or `db_default`); everything ships switched off.

### 5.2 Join tracking
- `SessionJoin(session, subject teacher|student, actor, source, first_at, last_at)`, unique on `(session, subject)`.
  `source`: `app`, `web`, `link`, `self`, `teacher_confirm`, `office`. Valid from `starts_at − 15 min` to the end.
- `POST joinwatch/sessions/<id>/join/` records, then returns the meeting URL with `Cache-Control: no-store`; for the
  teacher it calls the existing host-link service (the host link is never stored or logged). Not recorded while
  impersonating.
- `POST joinwatch/sessions/<id>/presence/`: "I'm already in" (self or guardian), "the student is here" (teacher),
  confirmation (office).
- `GET|POST joinwatch/link/<signed token>/`: join page for WhatsApp and email. The token is per session and person,
  expires at the end of the session. **GET never records** (link previewers would fake joins); a CSRF-protected POST
  records and redirects.
- `GET joinwatch/sessions/?ids=` returns join state for lists, so `scheduling` payloads stay untouched.
- Dashboard: `JoinLink`/`HostLink` in `dashboard/src/features/scheduling/bits.tsx` call the join endpoint when
  `join_tracking` is on (open the window synchronously, then set its location, to avoid popup blockers);
  supervision views stay untracked. Strings in `locales/{en,ar}/joinwatch.json`.
- Raw links (typed links, old WhatsApp groups) cannot be prevented. Mitigations: our surfaces hand out only the join
  endpoint or page; "I'm already in" on the alarm screen; teacher confirms students; marking attendance closes the
  watch; M-12 shadow mode.

### 5.3 Alarm engine
Models: `Settings` (one row: offsets, who rings, guardians, shadow), `Watch` (session, subject, person,
`starts_at` snapshot, `class_key`, `stage`, `next_at`, `ring_at`, `messaged_at`, `office_at`, `closed_at`,
`close_reason`; unique on `(session, subject, starts_at)` so a moved lesson gets a fresh watch), `Delivery`
(watch, device, kind `ring|stop`, attempt, provider id, error, receipts; unique on `(watch, device, kind, attempt)`,
both the idempotency key and the audit trail), `DeviceSync` (digest of each device's 72 h plan).

Default offsets after `starts_at` (per academy, validated `ring < whatsapp < office < expire`):

| At | Action |
|---|---|
| −10 min | Ordinary reminder; local alarm already scheduled |
| +2 | Ring the person's devices (a student's guardians too) |
| +4 | Ring again |
| +5 | WhatsApp with the join page link |
| +10 | Office notice (one per class) and board highlight |
| min(minutes, 30) | Close as `expired`; nothing is marked |

Rules: teacher and each student progress independently; a person who cannot ring (no device or permission missing)
gets WhatsApp at +2; if WhatsApp is impossible the office notice says so; "I can't make it" stops ringing and
WhatsApp and alerts the office at once; "dismiss" silences one phone only; a teacher still in a back-to-back lesson
gets a grace period and a non-ringing notice. A watch exists only for a `scheduled`, unarchived session with a
meeting link, an active person, and that person's attendance still `not_set`; an excused or absent mark closes it.

Tick (`joinwatch.tick`, every 30 s, queue `alarms`, one `tick_academy(schema)` task per academy, `expires` set),
under an advisory lock: create watches for sessions in `[now−30 min, now+5 min]`; reconcile every open watch against
the current session and joins (cancel, postpone, bulk edit, substitution, delete — no hooks in `scheduling`);
claim due rows with `select_for_update(skip_locked=True)`, write `Delivery`, send **after** commit, never holding a
lock over an HTTP call; after an outage jump to the current stage and never ring after expiry. A join, presence or
acknowledge sends `stop` at once on commit. A change to a watched session sends a silent `resync`. A heartbeat shows
in `systemstatus` and is alerted from outside if older than 3 minutes. The `alarms` worker is added to both blue and
green compose files and to local compose; Beat must still run exactly once.

Endpoints: `GET joinwatch/alarms/?hours=72` (plan; never contains meeting URLs), `GET joinwatch/watches/<key>/`
(should it still ring?), `POST joinwatch/watches/<key>/cannot-join/`, `POST joinwatch/deliveries/` (receipts and
actions), `GET joinwatch/board/`, `GET|PATCH joinwatch/settings/` (office; permission codes in `access.registry`),
`POST joinwatch/test-ring/`.

### 5.4 Notifications
- New kinds `session.join_missing` and `session.join_office` in `notifications/kinds.py` with finders reading
  `joinwatch.services` (dedupe key includes the occurrence `starts_at`); duties for teachers; for students and
  parents ringing can be silenced on their device but the WhatsApp duty notice cannot (D-3).
- `session.late` is suppressed for an academy while `join_alarms` is on.
- `notifications.scan` becomes a per-academy fan-out (the sequential loop adds unbounded latency).
- WhatsApp needs `auto_notifications`, `whatsapp`, the per-type setting, a resolved account and opt-in; teachers and
  students default off, so app onboarding asks. **As built:** WhatsApp is optional by construction (D-3): the type is on
  WhatsApp by default but nothing is sent unless the academy connected its own account and the person opted in. The
  message body does not carry a join-page link (the template has no URL variable); the notice opens the person's lessons
  page, where Join records the join. The signed join page (`joinwatch.join_link`) is built for a later template with a URL
  button.
- Students without an email are dropped by `recipients.eligible()`; for them the guardians receive the notice (D-5).

### 5.5 App sign-in, devices and native push (B11c claims)
- `GET /api/v1/app/academies/lookup/?q=` on the base domain (`config/urls_public.py`, implemented in
  `etqan.tenants`): exact match on active academies and domains only, throttled per IP; returns
  `{academy_key, name, api_host}`. Branding comes from the academy's `site/branding/`. The dashboard account page gets
  a "Connect the app" QR for custom domains; the app verifies a scanned host through lookup before sending a password.
- `identity.AppDevice` (user, `token_hash` SHA-256 of a 256-bit secret, platform, app version, push token,
  capabilities, `last_used_at`, `revoked_at`; 180-day idle expiry; revoked on logout, password change/reset,
  deactivation, 2FA reset; listed beside sign-in history).
- `identity/app/login/` (reuses the sign-in identification, refusal rules and login limits), `login/2fa/` (a signed
  5-minute challenge, since the web keeps this state in the session), `logout/`, `devices/`, `devices/current/`
  (push token and capabilities).
- A bearer authentication class placed **after** `SessionAuthentication`, acting only on an `Authorization: Bearer`
  header, applying the sign-in refusal and the `mobile_app` switch on every request. DRF answers 403, not 401, so the
  app keys on error codes such as `auth.token_revoked`. No CSRF for bearer; web behaviour is unchanged. No
  impersonation tokens. Account deletion and a minimum-app-version check are added.
- Native push provider: a `push` service in `integrations` (FCM HTTP v1, Etqan default only, B11-7); native tokens in
  their own model (the web allow-list in `push_hosts.py` stays as it is). High priority and a one-minute TTL for
  alarms; dead tokens are cleared; receipts feed escalation. Ordinary notifications are delivered from the same
  `Notification` rows (B11-6); `ring`, `stop`, `resync` are not notification rows.

### 5.6 Other endpoints
`GET schedule/my-students/` (from live subscriptions; names, courses, timezone, next lesson; no contact details);
teacher timezone added to the session payload (`scheduling/api/payloads.py`); `extend_schema` for the endpoints the
app uses, plus JSON contract fixtures generated by backend tests and validated by the app in CI; deep-link files
(`apple-app-site-association`, `assetlinks.json`) for subdomains.

## 6. Notifications in V1

Ordinary push (existing kinds, now also to native tokens): `session.early_reminder`/`reminder` (student, parent),
`session.teacher_early_reminder`/`teacher_reminder`, `session.ended`, `session.student_absent`/`teacher_absent`,
`homework.set`/`answered`/`completed`, and lesson changes (cancel, postpone, move). Each push carries `type`,
`academy_key` and ids; the app maps `type` to a screen (the row's `link` is a dashboard path). Android channels:
`alarm`, `reminders`, `homework`, `general`. An in-app list with unread count and badge, and a preferences screen
bound to `notifications/preferences/`; permission is requested after first sign-in with an explanation; the device
token is re-registered on each launch and removed on sign-out. Lock-screen text shows first name, course and time
only.

## 7. The device: what we promise (to be verified in B12a)

| Platform | What the user gets |
|---|---|
| Android, permissions granted | Full-screen, looping, call-like screen. |
| iOS 26+ with AlarmKit | A system alarm that breaks through silent mode and Focus: an alarm UI, not an incoming-call screen. |
| Older iOS | Time-Sensitive notifications with a sound up to 30 s, repeated; muted by the silent switch; no full screen. |

- **iOS:** AlarmKit primary (needs authorisation; scheduled locally in advance; remote creation or cancellation from a
  push while the app is killed is **unverified**, B12a tests a Notification Service Extension). Time-Sensitive push is
  always sent as the fallback. Critical Alerts are not planned on (a special entitlement aimed at health and safety
  uses); PushKit/CallKit is not used (Apple restricts it to real calls).
- **Android:** foreground-service type and Play Console justification; Android 14+ full-screen intent is granted by
  default only to calling and alarm apps, so the app checks `canUseFullScreenIntent()`, sends the user to the setting
  and falls back to a heads-up notification with looping sound; local backup via `setAlarmClock` (requires the exact
  alarm permission); reschedule after boot, update and timezone change; a per-maker guide for battery killers
  (Xiaomi, Oppo, Vivo, Huawei, Samsung) with a "test ring"; a force-stopped app gets neither push nor alarms, so
  WhatsApp and the office are the safety net; vibrate only during a phone call.
- **Hybrid rules:** the device schedules from `alarms/` for 72 h and refreshes on foreground, on `resync` and by a
  best-effort background task; join, `stop` and `resync` cancel local alarms; on Android a 3-second server check
  runs before ringing (offline means ring); the app cancels its own alarm immediately after a join from the app;
  several children or lessons at once show one screen with a list.
- **Module:** a local Expo module `etqan-alarm` (`schedule`, `cancel`, `cancelAll`, `ringNow`, `permissions`,
  `openSettings`), written in Swift and Kotlin; the FCM service and the iOS extension must work without the JS
  runtime. No community alarm library is a dependency.
- **Failure modes** and their mitigations (worker down, push dropped, offline, lesson moved while unreachable,
  raw-link join, permissions revoked, dead token, wrong phone clock, duplicate task) are listed in the plan and are
  test cases in §10.

## 8. The app (`etqan_tutor_mobile`)

- Expo + TypeScript, dev builds (not Expo Go), `expo-router`, TanStack Query with persistence, `expo-secure-store`
  (readable after first unlock), `react-i18next`, zod, `@react-native-firebase/messaging`, `expo-audio`,
  `expo-image-manipulator`, `expo-document-picker`, Sentry with PII scrubbing.
- Reuse: dashboard `api.ts`/types/zod per feature (scheduling, homework, curriculum, identity) re-pointed at a bearer
  client; `lib/zoned-time.ts`; locale JSON (ar/en); `etqan_tutor_tokens` through a small emitter to a TS theme
  (tokens v0.4.1); academy colours from `site/branding/`. Fonts: IBM Plex Sans Arabic, Inter.
- Screens: all — academy picker, sign-in with 2FA, today/week schedule, session detail with Join, alarm screen,
  alarm readiness, notifications and preferences, account (language, timezone, devices, delete account); teacher —
  attendance and report, postpone, my students, study plan (progress, mark topic, level-upgrade request), homework
  set/review; student — study plan (read), homework answer; parent — child switcher from `me.children[]`, the
  student's screens, answering homework for the child, per-child ring on/off.
- Gating by `me.features` (`homework`, `levels`, `postponement`, `parents`, …); a switched-off feature answers 404.
- Files: HEIC converted to JPEG on device, voice answers recorded as M4A, 10 MB checked before upload, downloads with
  the bearer token (no presigned URLs).
- Offline: persisted read cache with "last updated"; alarms work offline; only join/presence events are queued (with
  a client timestamp, accepted inside the valid window); attendance, reports and homework need a connection.
- Timezones: alarms are absolute UTC instants; display in `User.timezone` (default `UTC`, so first sign-in offers the
  device zone); the other party's local time on detail screens; always label the zone; DST note (slots are academy
  wall clock, so a family's local time can shift).
- Security and minors: minimal push payloads (no URLs, phones, notes); never log tokens or join/host links; signed
  expiring join links; throttles on lookup, login and the join page; cross-tenant token tests; no ads or tracking
  analytics; children under 13 use the guardian's account; purge `Delivery` after 90 days; wipe cache and alarms on
  sign-out.
- Stores: privacy manifest and Data safety, accurate audience declaration (children), permission explanations, demo
  academy with accounts for all roles, a review video of the alarm, the Play full-screen-intent declaration.

## 9. Non-goals

Chat in the app (B11g stays deferred); invoices, wallet and recorded courses in the app (B11f is narrowed to what is
listed in §8); built-in video; automatic absence marking; telephone calls or SMS as an escalation; white-label store
listings; PushKit/CallKit; proof of presence inside the meeting.

## 10. Testing

- Backend (test-first, ≥ 80 %, `lint-imports`): a `joinwatch.clock` for time travel and table-driven state tests;
  two concurrent workers; outage catch-up; cancel, postpone, substitution and join closing within one tick; query
  counts; two-tenant isolation; every switch off answers 404; notification eligibility and preference cases; a fake
  push provider; bearer-token revocation, 2FA challenge, cross-tenant token rejection; web auth tests unchanged;
  load test of 500 academies × 200 concurrent classes with p95 from due to push accepted under 45 s.
- Dashboard (vitest + Playwright): a join is recorded from the web and the join page; a GET preview records nothing;
  the office board shows "not joined" with the right stage.
- App: Jest and RNTL (timezones, RTL, feature hiding, plan reconciliation), JUnit and XCTest for the native
  scheduler, Maestro flows for sign-in, join and homework.
- **Real-device matrix:** a Pixel (Android 14+), Samsung, Xiaomi, Oppo or Vivo, an Android 10–12 phone, an iPhone on
  iOS 26+ and one on an older iOS. For each: app foreground / background / swiped away / force-stopped; locked and
  idle 8 h; silent, DND or Focus; offline; reboot before the alarm; battery saver; each permission denied; joined on
  the web before `ring_at` (must not ring) and during ringing (must stop); cancelled or postponed one minute before;
  timezone change and DST; two academies, two children, back-to-back lessons; during a phone call or a Zoom meeting;
  Arabic RTL alarm screen. Record rang or not, delay, full screen, sound, stop.
- Release gate: a production smoke on a test academy — schedule a lesson, do not join, confirm ring, WhatsApp and
  office alert with timestamps from `Delivery`.
- Release criteria for the pilot: false alarms < 5 %, ring receipt > 95 % on supported Android, ring within 15 s of
  due time.

## 11. Estimate (one developer with AI help)

B12a 1.5 weeks; B12b 1.5; B12c 2.5; B12d 1.5; B12e 2; B12f 3.5; B12g 2; B12h 3 (two weeks of shadow and two of
live pilot included). About 17.5 weeks, realistically 18–22 with store review and OEM problems. Zoom participant
events and child-device pairing are about one week each, after the pilot.

## 12. Owner decisions (answered 2026-12-07)

| # | Decision |
|---|---|
| D-1 | **Approved.** Ledger E4 is reopened for B12; B11c–B11g are replaced by B12d–B12h. The owner will update the ledger. |
| D-2 | **Owner action.** The owner creates the repo, the Apple and Google organisation accounts, the Firebase project/APNs key and the WhatsApp templates. Code is written meanwhile so that every outside account is read through `integrations.resolve(...)` and the app builds without them. |
| D-3 | **Defaults +2 / +5 / +10 minutes stand. Families may silence ringing on their own device; WhatsApp stays optional:** it is sent only when the academy has connected its own WhatsApp account (`resolve('whatsapp')` succeeds and the usual opt-ins hold); otherwise the step is skipped and the office notice says so. Nothing else changes. |
| D-4 | **Accepted.** iOS gives an alarm, not an incoming-call screen. |
| D-5 | **Engineer's call:** guardians ring for students without a sign-in; pairing a child's device is v1.1. |
| D-6 | **Engineer's call: no.** Teachers do not see student or parent phone numbers or emails in the app. The alarm does not need them (the server sends WhatsApp itself) and the web panel already limits them. |
| D-7 | **Admin and staff** both receive office alerts. |
| D-8 | **Engineer's call:** everything ships switched off and with blue/green-safe migrations (nullable columns or `db_default`, no renames), so merging to `master` is safe whether or not it auto-deploys. Where something needs setup or engineering outside the repo (accounts, keys, the `alarms` worker on the server), it is listed in the PR for the owner. |
