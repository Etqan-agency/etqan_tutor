# Content studio (`content.<base domain>`): design

Date: 2026-12-28 · Status: approved 2026-12-28; slices 1 and 2 built

## Why

Etqan's marketing team edits the official site in Django admin. That console is in English,
is built for operators, and also opens academies, invoices and accounts. Content people need
their own place: Arabic first, in Etqan's identity, with no route to anything else.

## Goals

1. Write, preview, schedule and publish the official site's articles without a release.
2. Edit the home, pricing and product texts the same way.
3. Plan content for every channel in one calendar, from idea to published.
4. A studio account can never read or change academy, student, billing or staff data.
5. Every change is recorded and an earlier version can be restored.

## Non-goals (version 1)

- Posting to social networks. The studio holds the text, picture and date; a person posts.
- Writing with AI, comments, and approval chains longer than writer → publisher.
- Page layout, menus and new page types. Those stay in the site's code.
- Academy sites and academy data.

## Roles

| Role | Can |
|---|---|
| Writer | Write drafts and content cards; preview; upload pictures |
| Publisher | Also publish, schedule, unpublish and restore; edit site texts |
| Owner | Also invite, change roles, remove people, read the full log |

Django admin's Official site section stays as a fallback for superusers.

## Screens

| Screen | Purpose |
|---|---|
| Sign in | Email and password, then a code. First sign-in sets up the code |
| Today | What needs a decision, this week's schedule, last changes |
| Articles | List, search, filters by language and state |
| Editor | Rich text stored as markdown, language pair, Google preview, checks before publishing |
| Calendar | Month and board views; article, reel, carousel, post, email |
| Site texts | The existing page blocks, draft → publish → restore original |
| Pictures | Upload with a required description |
| Team and log | People, roles, sign-ins, changes |

Arabic by default, English available; light and dark; works at 375 px.

## Architecture

```
content.<base>  ── Caddy ──  /api/v1/studio/*            → Django (config/urls_studio.py)
                         ├─  /api/v1/official/images/*  → Django (the pictures, public files)
                         ├─  other Django paths         → 404
                         └─  everything else            → studio build (dashboard image, nginx :8080)
```

- **Frontend:** a second Vite entry in `dashboard/` (`studio/`), served by the same nginx
  container on its own port. It shares tokens, packages and the test setup, has its own small
  stylesheet, and adds no server process.
- **Backend:** new shared app `etqan.studio`. It calls `official.editing` and
  `official.services`, and identity's `staff`, `signin` and `twofactor`; `official` still imports only `platform`.
- **Host:** `content` becomes a reserved subdomain, allowed by `tls-allowed`. A middleware gives
  that host `config.urls_studio`, which holds only studio routes. `/admin/`, webhooks and
  academy APIs do not exist there. The studio routes do not exist on any other host.

### Data (public schema)

| Model | Holds |
|---|---|
| `StudioMember` | user, role, active |
| `Revision` | article or page block, full content, who, when |
| `ContentCard` | title, channel, state, owner, due time, text, picture, link, article |
| `StudioEvent` | who, action, object, time, IP. Append only |

An article's `updated_at` is its version: saving over someone else's newer version is refused,
never silently overwritten.

The editor is visual and stores markdown. An article it could not give back whole opens as raw
text instead, so opening and saving never drops anything.

The first owner is chosen in Django admin (Studio members); owners invite the rest. An invited
person who already has an Etqan account keeps its password, so an invitation can never reset one.

## Security

| Risk | Rule |
|---|---|
| Stolen password | Two-step code required for everyone; no studio route answers before it |
| Guessing | Existing failure limits on password and code, per account and per IP |
| Access to other data | Separate host, URL list and session cookie; studio accounts have `is_staff=False`; membership checked on every request |
| Role bypass | Each endpoint names its role; a test walks every route with every role |
| Script in an article | Markdown only; raw HTML and unsafe links refused on the server |
| Dangerous upload | Existing image check: type by content, size limit, new file name, `nosniff` |
| Cross-site requests | CSRF token, `SameSite=Lax`, host-only cookies, no CORS |
| Injected script in the studio | Strict CSP, no inline script, no third-party origin, `frame-ancestors 'none'` |
| Left-open session | Ends after 12 hours, or 2 hours idle; 30 days when the person ticks "remember this device" (off by default), with team changes still needing a sign-in from the last 12 hours. "Sign out everywhere" ends all of a person's sessions; removing a person ends theirs |
| Leaked draft | Existing signed preview link, one hour, `noindex`, `no-store` |
| Invitation | Single use, 48 hours, stored hashed |
| Search engines | `noindex` header and robots.txt on the whole host |

## Tests before release

- Backend: services, each route × each role, isolation (studio session on `/admin/`, academy
  hosts and other APIs), limits, uploads, conflicts. Coverage ≥ 80%.
- Frontend: unit and accessibility tests; Playwright for sign-in, write → preview → publish,
  restore, Arabic and phone sizes.
- Edge: Caddy tests that `content.` serves only its two routes.
- An independent security review, with its findings fixed, before the owner is asked to release.

## Delivery

| Slice | Contains | Usable alone |
|---|---|---|
| 1 | Host, sign-in with code, roles, log, isolation tests | No |
| 2 | Articles, editor, pictures, revisions | Yes |
| 3 | Site texts, Today | Yes |
| 4 | Calendar and content cards | Yes |

Slices 1 and 2 release together. Each release needs the owner's approval.

## Open for the owner

Who joins the team, and with which role?
