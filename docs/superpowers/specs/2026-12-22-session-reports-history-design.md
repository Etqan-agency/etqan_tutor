# Session reports history — design

Date: 2026-12-22. Size: small change. Approved in conversation.

## Intent

Session reports are saved for every class but can only be read one class at a time. The
academy wants one place that shows a student's reports over time, for the student, the
teacher and the academy's office.

## Decision that changes an earlier rule

P5-2 (2026-09-25) said "Students and parents never see session reports". It is relaxed for
students only, per academy, by a switch that is off by default. When an academy turns it on,
its students read **every** report about them, scores and notes, including notes written
before the switch existed. The owner chose this over hiding old notes and over a second,
private notes field.

## Goals

- Switch `student_session_reports` (group "teaching", built, off by default, requires
  `session_reports`; en "Students see session reports", ar "اطلاع الطلاب على تقارير الحصص").
- `GET /api/v1/reports/`: written reports, newest class first, paginated. Filters `student`
  (user id), `from`, `to` (academy dates), `q` (student name).
- Office: "Session reports" card on the student's profile (`session_report.view_any`).
- Teacher: "History" tab beside "To write" on `/teaching/reports`, searched by student name.
- Student: "Session reports" page at `/learning/reports`, in My learning, while the switch is on.
- Each has a month filter.
- The report form's text follows the switch: "Only the academy team sees reports" or "The
  student can read this report".

## Who sees what

| Role | Rows | Needs |
|---|---|---|
| Admin, staff | every report | `session_report.view_any`; `session_reports` |
| Teacher | classes they taught (a substitute sees the class they covered) | `session_reports` |
| Student | their own | `student_session_reports` |
| Parent | none: 403 | |

A class cancelled after its report was written is left out, as it no longer counts as held.
Archived classes are included. `GET sessions/<id>/report/` and `has_report` stay closed to
students: the history is their only way in.

## Non-goals

Parents, notifications about new reports, versions of an edited report, export, and editing
from the history.

## Approaches

- **A. A list behind a per-academy switch (chosen).** No academy's old notes are exposed by a deploy.
- **B. On for everyone at deploy.** No setting, but no warning or opt-out for other academies.
- **C. Notes inside the sessions lists.** Least work, but not a history.
