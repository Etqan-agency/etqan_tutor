# Remind student — design

Date: 2026-12-22. Size: small change. Approved in conversation (salary card + remind
button brainstorm).

## Intent

When a student hasn't joined, the teacher can nudge them from the class card: one tap
sends "your teacher is waiting" with the join link to the student and their parents.
Today the only automatic nudge ("running late") stops once anyone marks attendance, and a
teacher can only reach a student by chat (no email) or by asking the office for a broadcast.

## Goals

- A new notice type `session.teacher_waiting` (category sessions, target session, no
  number, roles = student and parents, emails). Admins can turn it off and edit its text
  through the existing notification settings and templates. Placeholders as the other
  session notices (course, teacher, time, join link through the session link).
- Scheduling records the request: `Session.student_reminded_at` (nullable UTC instant),
  set by `scheduling.services.remind_student(session, by)`.
- `POST /api/v1/sessions/<id>/remind-student/`: only the session's teacher. Allowed while:
  - the session is `scheduled` and its start has passed, by less than 60 minutes;
  - the student's attendance is `not_set`;
  - it has not been reminded yet (409 `scheduling.already_reminded`);
  - `auto_notifications` is on (409 `scheduling.reminders_off`).
  Scheduling cannot read the notice type's own switch (the import contract "no app imports
  notifications"), so an admin who turns only `session.teacher_waiting` off silences the
  notice while the button still records the request. Documented, accepted.
  Outside the window: 409 `scheduling.not_remindable`.
- The notifications scan (every minute) picks up sessions reminded since `LOOK_BACK` with a
  new finder; dedupe one per session per recipient. So it arrives within about a minute,
  by bell, email, WhatsApp (if the type's WhatsApp switch is on) and web push (if on).
- The session payloads teachers read carry `student_reminded_at` and `can_remind_student`
  (the window, attendance and switch checks above, minus "already reminded"; only for the
  session's own teacher, false for everyone else).
- Teacher class cards (home "Today's sessions" and Teaching → Sessions) show **Remind
  student** while `can_remind_student` and not yet reminded; after that, "Reminded at
  HH:MM". Copy in en, ar, es.

## Non-goals

- No repeat reminders, no custom message, no reminder to the teacher, no office button.
- No new feature switch: `auto_notifications` and the notice type's own on/off control it.

## Approaches

- **Record on the session, deliver through the scan (picked).** It is how every other
  session notice (postponed, absent) is produced: scheduling records, notifications finds
  and delivers, with dedupe, templates, preferences and channels for free. The one-minute
  delay is acceptable for a "join now" nudge.
- Send immediately from the button through a new notifications service call. Rejected:
  scheduling would call into notifications (today only notifications reads scheduling), a
  second delivery path beside the scan.
- Reuse chat. Rejected: chat does not email or reach parents.

## Left to the builder

- Migration for `student_reminded_at`; finder and audience entries; text templates
  (en/ar) in `notifications/text.py`; where `can_remind_student` is computed (a
  scheduling rule).
- Docs: `docs/features/notifications.md`, `docs/features/sessions.md`.
