---
title: "Official-site content"
---

This page covers the articles and page texts of the official Etqan Tutor site (`website/`, on the bare base
domain): where staff edit them, the API that serves them, and how the site reads it. Spec:
`docs/superpowers/specs/2026-12-25-official-site-content-design.md`.

`etqan.official` lives in the **public schema** (SHARED_APPS). The content is Etqan's own, not an academy's. The
academies' articles are a separate feature: see [Website content](website-content.md).

## Admin

Staff work in Django admin on the base domain (`/admin/`). A published change is on the site within about a
minute, with no deploy. The pages link to the list of claims the site may make.

### Articles

- An article has a language, title, slug, description (170 characters at most), category, keywords, a markdown
  body, an optional translation in the other language, and an optional "updated on" date.
- **Status** is `draft` or `published`. The publish time is entered in Cairo time: empty means now, and a later time
  schedules the article. "Published" is decided when the site asks, so scheduling needs no job.
- Once the article has been public, its language and slug no longer change, and it can only be unpublished, not
  deleted.
- Raw HTML is refused. Links must be `http(s)`, `mailto`, `tel`, `#` or a path on the site.
- **Article images** takes PNG, JPG, WebP or GIF up to 5 MB, checked by `platform.uploads`, and shows the
  markdown to paste. The file is in private storage and served by Django. A stored picture is never replaced; upload a
  new one.

### Page texts

- One entry is one block of the home, pricing or product page in one language. Staff change the words, not the
  layout. Blocks can't be added or deleted.
- Buttons: save as draft, publish, discard the draft, restore the original.
- Every text is required. In a question list, spare rows add questions and an emptied row removes one; at least one
  must stay.
- Everything else (demo, start, contact, tutorials, header, footer) is in the site's code.

**Preview** on either opens the real page with every draft on it. The link lasts one hour.

## API

The routes are in `config/urls_public.py` only, so they answer on the base domain and are `404` on an academy
host. They are public and read-only.

| Method | Path | Answer |
|---|---|---|
| GET | `/api/v1/official/articles/` | `{"articles": [...]}`: the published articles, body included |
| GET | `/api/v1/official/content/` | `{"blocks": {"ar": {...}, "en": {...}}}`: only the blocks that differ from the original |
| GET | `/api/v1/official/images/<id>/` | The picture, cached for good |

- The first two send an `ETag` and answer `304` when nothing changed.
- `?preview=<token>` on either adds the drafts, with `Cache-Control: private, no-store`. A wrong or expired token
  is `404`.
- Throttle: `official_read`, 240/minute per IP.

## The originals

The site's own code holds the original articles and texts. `pnpm export:content <file>` in `website/` writes them
to `backend/etqan/official/site_content.json`, which is committed. After changing an original in `website/`, write
the export again and commit it in `backend/`.

`bootstrap_platform` imports that file on every deploy:

- It adds missing articles and blocks, and never overwrites what staff wrote. An existing article is left alone, so
  a later change to its markdown file in `website/` does not reach the site.
- A page text nobody edited follows its new original. An edited one stays.
- A block no longer in the export is removed.
- If the import fails, it is logged and the deploy goes on with the old content.

## The site

- The home, pricing and product pages, the blog, `sitemap.xml` and `llms.txt` are rendered on request by Astro's
  Node adapter. The other pages are static files.
- `src/middleware.ts` lays the API's answer over the built-in content. Node keeps the last good answer and asks
  again at most every 30 seconds. If the API has never answered, the site shows the built-in content.
- The image runs nginx and Node together (`start.sh`), and stops if either stops. nginx keeps rendered pages for
  30 seconds and serves the old copy when Node fails.
- An unknown slug is a real `404`. An expired preview link is `410`. Preview pages are `noindex` and never cached.

## Configuration

| Env var (`website`) | Effect |
|---|---|
| `OFFICIAL_API_ORIGIN` | Where the API is. Empty: the built-in content only. Production: `http://caddy:8098`, Caddy's internal listener. |
| `OFFICIAL_API_HOST` | The `Host` sent, which must be the base domain. |
| `NODE_OPTIONS` | Production caps Node's heap at 192 MB (`--max-old-space-size=192`). |

## Code map

- `backend/etqan/official/`: `models.py`, `services.py` (rules, previews, import), `text.py` (what markdown may
  hold), `forms.py`, `admin.py`, `api/views.py`.
- `website/src/official/` (`api.ts`, `blocks.ts`, `current.ts`), `src/middleware.ts`, `nginx.conf`, `start.sh`.
- `infra/docker-compose.production.yml` (`website`) and `infra/caddy/Caddyfile` (`:8098`).

## Design history

- [Official-site content spec](../superpowers/specs/2026-12-25-official-site-content-design.md).
