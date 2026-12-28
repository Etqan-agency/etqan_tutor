# Staff entry: view an academy as its admin (2026-12-09)

Etqan platform staff (superusers, public schema) can open any active academy's
dashboard as its admin, from the console, without creating a user and without
leaving their console session.

## Behaviour
- Console, Academies list, action **View as the academy's admin** (one academy,
  superusers only, built and active). It records a console log entry and
  redirects to `<academy host>/api/v1/identity/staff-entry/?token=…`.
- The token is signed (`etqan.staff-entry`), names the staff member and the
  academy's schema, lives 60 s and works once (cache). Wrong schema, expired,
  reused, forged, a non-superuser or an inactive staff member: 400, no session.
- On success the academy's first active admin is signed in quietly (no
  `last_login`), the session carries `{"staff": id, "since"}` under the quick
  login key, a `SecurityEvent(impersonate, actor=None)` is written, and the
  browser lands on `/app/`. The console session is on another host and is
  untouched.
- It is a quick-login session: the dashboard banner shows it, credentials,
  money and messaging stay blocked (`NotImpersonating`), it ends after
  `MAX_SECONDS` (1 h) or when the staff member is deactivated or loses
  superuser. Otherwise it is full admin.
- "Return" signs the session out (staff have no account in the academy).

## Non-goals
No new user, no read-only mode, no per-academy switch, no dashboard route.
