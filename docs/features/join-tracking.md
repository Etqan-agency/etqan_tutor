---
title: "Join tracking and alarms"
---

Records who joined a lesson, and (with `join_alarms`) rings, messages and alerts the office when a teacher or a
student has not joined on time. Lives in `etqan.joinwatch`. Design: `docs/superpowers/specs/2026-12-07-b12-mobile-app-join-alarms-design.md`.

## Switches

| Switch | Gates |
|---|---|
| `join_tracking` | Recording joins, the join page, join state in lists. Off by default; routes answer 404 while off. |
| `join_alarms` | Watches, ringing, WhatsApp and office escalation. Requires `join_tracking`. |

## What "joined" means

A person pressed **Join** in the dashboard or the app, opened the signed join page and pressed its button, or was
confirmed present (themselves, the teacher for the student, or the office). It is **not** proof of presence in the
meeting and it never writes attendance, `teacher_in_at`/`student_in_at`, pay or package use.

## Model

`SessionJoin(session, subject teacher|student, actor, source, first_at, last_at)`, unique on `(session, subject)`.
`source`: `app`, `web`, `link`, `self`, `teacher_confirm`, `office`. A teacher's join is written to every live
session of the same class (same teacher, start and length), since a group class has one session row per student.

## API (`/api/v1/joinwatch/`)

| Route | Who | Does |
|---|---|---|
| `POST sessions/<id>/join/` `{source: web\|app}` | the session's teacher, student, or a parent of the student | Records the join and returns `{url, subject, recorded}`. The teacher gets the Zoom start link read fresh. Allowed from 15 minutes before the start until the end (409 `joinwatch.outside_window`). While signed in as someone else (quick login) nothing is recorded and the teacher gets the plain join link. |
| `POST sessions/<id>/presence/` `{subject?}` | same, plus the office (code `attendance.update`) | "I'm already in"; a teacher confirms the student with `subject: student`; the office names a `subject`. |
| `GET sessions/?ids=1,2` | same | `{id: {teacher, student}}` join state, only for sessions the caller may see. |
| `GET link/<token>/` | anyone holding the token | Describes the lesson. **Never records** (link previews must not fake a join). |
| `POST link/<token>/` | anyone holding the token | Records the join and returns the URL. Throttled per IP (`join_link`). |

The token is signed, names one session and one person, and stops working when the session ends.

Raw meeting links (typed, shared in a group) cannot be tracked. Everything Etqan sends (messages, buttons) carries the
join page instead.

## Alarms (`join_alarms`)

When someone has not joined on time, the engine rings their phone, then messages them, then tells the office. It never
marks attendance (absence stays a human decision: it changes pay and package use).

### Rules (per academy, `GET|PATCH joinwatch/settings/`)

Minutes after the start; they must rise. Defaults: **ring 2, ring again 4, message 5, office 10, give up 30** (or the
lesson's end, whichever is first). Who is watched: teachers, students, and a student's guardians (they ring for the
child). **Shadow mode is on for a new academy**: watches are computed and nothing is sent, so the office can read the
shadow report (how many would have been rung, how many had joined by then) before turning ringing on.

### What happens

| Step | Does |
|---|---|
| A watch is made | For each person who may be late for a lesson starting within ten minutes or under way, with a meeting link and attendance not marked. A teacher has one per class (the lowest session of the class carries it); each student their own. |
| Ring (+2, again +4) | A high-priority push to each phone of the person that can ring (and, for a student, their guardians' phones, unless that parent silenced this child on that phone). Android is a data message the app draws a call-like full-screen alarm from; iOS is a time-sensitive alert with the alarm sound. A teacher's ring ignores their own mute (a duty). |
| Message (+5) | The notice `session.join_missing` (in-app, email, and WhatsApp only where the academy connected WhatsApp and the person opted in) to the late person, and to a student's guardians. A person nobody can ring is messaged already at +2. |
| Office (+10) | The notice `session.join_office` to admins and staff, and the board "Lessons not joined now". "I can't come" (`POST watches/<key>/cannot-join/`) skips the rings and messages and alerts the office at once. |
| Close | The watch closes when the person joins (a join, "I'm already in", or the office/teacher confirming), the lesson is cancelled, moved or changes teacher, attendance is marked, the link goes, or time runs out. Every phone is sent a silent `alarm.stop` so a local alarm it holds is dropped, at once on a join and by the next tick for the rest. |

A run after an outage jumps to the stage each watch should be in and never rings after its ringing window. A moved
lesson is watched afresh (and announced again). Every push is a `Delivery` row first (idempotent; purged after 90 days).

### Jobs

`joinwatch.tick` every 30 s fans out one `joinwatch.tick_academy` per academy with `join_alarms` on, on the **`alarms`
queue**, which needs its own Celery worker (`celery -A config worker -Q alarms`): without it nothing rings. A missing
worker is visible as `tasks.last_heartbeat()` being fresh while no `Delivery` rows appear.

### API (`/api/v1/joinwatch/`, needs `join_alarms`)

| Route | Who |
|---|---|
| `GET alarms/?hours=72` | the phone's plan: `{server_time, alarms: [{key, session_id, subject, starts_at, ends_at, ring_at, repeat_at, stop_at, person_id, person_name, course, version}]}` (empty in shadow mode) |
| `GET watches/<key>/` | `{ring, reason}`: should this still ring? (`off`, `cancelled`, `moved`, `marked`, `joined`, `no_link`, `too_late`, `too_early`) |
| `POST watches/<key>/cannot-join/ {reason?}` | the person or a guardian |
| `POST deliveries/ {key, action, at}` | receipts: `received`, `rang`, `dismissed`, `opened`, `joined` |
| `POST test-ring/` | rings the caller's own phones |
| `GET board/` | the office (`session.view`) |
| `GET|PATCH settings/` | the office (`notification_settings.view|update`); GET adds the shadow report |

### Push payloads (sent by the engine)

`alarm.ring` (visible title and body on iOS; data-only with the same title/body on Android, plus `key`, `session_id`,
`subject`, `attempt`, `student_user_id`), `alarm.stop` (silent) and `alarm.resync` (silent, when a phone's plan
changed: the engine compares a digest of each phone's plan every five minutes).
