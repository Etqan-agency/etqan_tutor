# Official-site content from the Etqan console (`etqan.official`) — design

Date: 2026-12-25 · Replaces the 2026-12-22 articles draft, which was never committed.

## Why

The official site (`website/`) is a static image. Publishing an article or changing one
sentence takes two pull requests, about 17 minutes of checks and a full deploy. The owner
wants articles and marketing-page content served by an API, linked to the site, and managed
from a dashboard.

The dashboard is Etqan's own console, Django admin on the base domain (`/admin/`). This is
Etqan's content: the academies' article editor (`etqan.site`) is not used or changed.

## Goals

1. **Articles:** write, preview, schedule, publish and unpublish.
2. **Page texts:** edit the words of the home, pricing and product pages, one block at a
   time, with a draft, a preview and "Restore original".
3. A published change is live within about a minute. No code, no deploy.
4. If Django is down, or the API is not configured, the site still answers.
5. Every page keeps its URL, design, structured data and hreflang.

## Non-goals

- Building new pages or changing the layout from the console. Texts change, design does not.
- Demo, start, contact, tutorials, header and footer texts: they stay in code.
- Version history beyond Django admin's own change log. Approval workflow. IndexNow.

## How it works

```
/admin/ ──► etqan.official (public schema) ──► GET /api/v1/official/… ──► website (Node) ──► nginx ──► Caddy
```

**The site's code stays the original.** Its dictionaries and markdown articles are the
fallback. The API sends only what staff changed, and the site lays that over the originals.

### Backend: `etqan.official`, SHARED_APPS only

- `Article`: language, title, slug, description (≤ 170), category, keywords, markdown body,
  translation, status (draft/published), publish time, "updated on". Unique on
  (language, slug). The slug and language lock after the first publication. A published
  article cannot be deleted, only unpublished.
- `ArticleImage`: checked and re-encoded by `platform.uploads`, 5 MB, served by
  `GET /api/v1/official/images/<id>/`. `/api/*` already reaches Django on the base domain, so
  the edge does not change.
- `PageBlock`: one block of one page in one language. `original` is the text in the site's
  code, `live` what the site shows, `draft` an unpublished edit. Each is a flat
  `{"items.0.title": "…"}` map, so the form is built from the data and a block can never lose its
  shape. Question lists can grow and shrink.
- Validation: no raw HTML, and links only `http(s)`, `mailto`, `tel`, `#` or site paths.
- API, base domain only, read-only, throttled per IP, with ETags:
  - `GET /api/v1/official/articles/`
  - `GET /api/v1/official/content/`
  - `?preview=<token>` on either adds drafts. The token is signed and lasts an hour; the
    answer is `no-store`.
- "Published" is decided at request time, so scheduling needs no job.
- The import: the website's `pnpm export:content <file>` writes its articles and texts to
  `etqan/official/site_content.json`, which is committed in the backend. `bootstrap_platform`
  loads it on every deploy, so there is no command to run. It adds missing articles and blocks
  and never overwrites a staff edit; a text nobody edited follows a new original, and a block
  gone from the export is removed. A failed import is logged and does not stop the deploy.

### Website

- Home, pricing, product page, blog, `sitemap.xml` and `llms.txt` render on request through
  Astro's Node adapter. Everything else stays static.
- One image: nginx serves the static files and proxies the rest to Node on loopback, caches it
  for 30 seconds, and serves the stale copy on errors.
- Node keeps the API's last good answer and refreshes it at most every 30 seconds, in the
  background. With no answer yet, it uses the built-in content.
- An unknown slug is a real 404.
- `?preview=` pages are `noindex` and never cached.

### Settings

`website` gets `OFFICIAL_API_ORIGIN` and `OFFICIAL_API_HOST`. Without them it uses the built-in
content only, so each repository can ship on its own. In production the calls go through
Caddy's internal `:8098` listener, with the base domain as the host. Node's heap is capped with
`NODE_OPTIONS=--max-old-space-size=192`, so it cannot grow into the other services' memory.

## Release

1. Backend. `bootstrap_platform` imports the content on the first deploy.
2. Infra and website. Compare all pages with the live site.
3. Rollback: the previous website image, which needs no API.

Once an article is in the console, the console is its home. The markdown copies in `website/`
are the fallback only.

## Risks

| Risk | Answer |
|---|---|
| A bad edit goes live | Draft by default for page texts, preview, restore original |
| An unsupported claim is published | The console links the allowed-claims list; staff permissions are per model |
| The site now has a running process | Built-in fallback, stale cache, container stops if either process dies |
| Ranking loss | Same URLs and markup, checked page by page |
