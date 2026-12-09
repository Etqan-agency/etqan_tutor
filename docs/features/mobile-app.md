---
title: "Mobile app"
---

The native Etqan app (iOS and Android) for teachers, students and parents of any academy: schedule, study plan,
students, homework, notifications and the join alarm. Design: `docs/superpowers/specs/2026-12-07-b12-mobile-app-join-alarms-design.md`.
Repo: `mobile/` (`etqan_tutor_mobile`, Expo + TypeScript).

The `mobile_app` switch gates app sign-in (bearer tokens) and native push for an academy. Off by default (routes
answer 404 while off). Join tracking and alarms have their own switches (`join_tracking`, `join_alarms`); see
[join-tracking.md](join-tracking.md).

## The app API contract

All routes are under `https://<academy host>/api/v1/`, except the lookup, which is on the base domain. The app sends
no cookies: it sends `Authorization: Bearer <token>` and `Accept-Language`. JSON everywhere. An unauthenticated or
revoked token answers **403** with a `code` (DRF's behaviour here), not 401: `auth.token_invalid`,
`auth.token_revoked`, `auth.not_authenticated`. A switched-off feature answers 404.

### Academy lookup (base domain)

`GET /api/v1/app/academies/lookup/?q=<text>` — exact match on an active academy's subdomain or domain (the text may
be a bare name like `alnoor`, `alnoor.tutor.example.com` or a full URL). `200 {academy_key, name, api_host}` where
`api_host` is the base URL to use (`https://alnoor.tutor.example.com`), `404` when none. Throttled per IP.
The academy's colours and logo come from `GET /api/v1/site/branding/` on its host (public).

### Sign-in and devices (academy host; needs `mobile_app`)

| Route | Body → Answer |
|---|---|
| `POST identity/app/login/` | `{identifier, password, device: {name, platform: "ios"\|"android", app_version, device_id}, timezone?}` → `{token, device_id, user}` where `user` is the `identity/me/` payload; or `{mfa_required: true, challenge}` when 2FA is on |
| `POST identity/app/login/2fa/` | `{challenge, code}` → `{token, device_id, user}` (the challenge is signed and lives 5 minutes) |
| `POST identity/app/logout/` | revokes the calling device's token |
| `GET identity/app/devices/` | the user's devices `[{id, name, platform, app_version, last_used_at, current}]` |
| `DELETE identity/app/devices/<id>/` | revokes one |
| `PATCH identity/app/devices/current/` | `{push_token?, push_provider?: "fcm", capabilities?: {...}, app_version?, timezone?}` |
| `DELETE identity/app/account/` | self-service account deletion request |

The token is a 256-bit secret shown once and stored hashed; 180-day idle expiry; revoked on logout, password change
or reset, deactivation and 2FA reset. `GET identity/me/` works with the bearer token and returns `role`, `features`,
`timezone`, `effective_language` and, for parents, `children[]`.

`capabilities` is what the device can really do, so the server can escalate sooner for a phone that cannot ring:
`{platform, os_version, can_alarm, full_screen_intent, exact_alarm, notifications, battery_unrestricted}`.

### Alarms (needs `join_alarms`)

| Route | Answer |
|---|---|
| `GET joinwatch/alarms/?hours=72` | `{server_time, alarms: [{key, session_id, subject, ring_at, starts_at, ends_at, person_name, course: {name_ar, name_en}, version}]}`; the plan the device schedules locally. `key` is `academy_key:session_id:subject:starts_at_epoch`. Never contains a meeting URL. |
| `GET joinwatch/watches/<key>/` | `{ring: bool, reason}`: should this still ring? (checked just before ringing on Android, 3 s budget) |
| `POST joinwatch/watches/<key>/cannot-join/` | `{reason?}`; stops ringing and WhatsApp, alerts the office at once |
| `POST joinwatch/deliveries/` | `{key, action: "received"\|"rang"\|"dismissed"\|"opened"\|"joined", at}` receipts |
| `POST joinwatch/test-ring/` | rings the caller's own device (the readiness screen's "test") |

### Push payloads (FCM data messages, high priority)

`{type: "alarm.ring" | "alarm.stop" | "alarm.resync" | "notification", academy_key, key?, session_id?, ring_at?,
attempt?, title?, body?, notification_id?, notification_type?}`. `alarm.*` are not notification rows; `notification` is
an ordinary notice (its title and body are already in the user's language). The lock screen never shows more than
first name, course and time.

### Existing routes the app uses unchanged

`sessions/`, `sessions/<id>/`, `sessions/<id>/attendance/`, `sessions/<id>/report/`, `sessions/<id>/postpone/`,
`subscriptions/…`, `learning/students/<id>/progress/…`, `learning/homework/…` (+ `answer/`, `file/`, `answer-file/`),
`notifications/…` (+ `preferences/`, `unread-count/`, `read-all/`), `identity/me/`, `site/branding/`, and the join
routes of [join-tracking.md](join-tracking.md). New: `schedule/my-students/` (teacher; names, courses, timezone, next
lesson; no contact details).
