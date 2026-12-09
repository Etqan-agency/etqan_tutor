# Tutorials site (tutorials.{BASE_DOMAIN}) — design

Status: agreed with the owner on 2026-12-09 (decisions at the end).
Reference: https://tutorial.ds-mate.com/ (structure only; nothing of its look or copy).

## Goal

A public, bilingual (Arabic + English) video course that teaches every Etqan Tutor
user the system one short lesson at a time: academy admins and staff, teachers,
students and parents. Fewer "how do I…?" messages to support, and a page sales can
send to a prospect.

## Non-goals

- No accounts, sign-in, quizzes, certificates or comments. It is not an LMS.
- No backend and no database: a static site. Progress lives in the viewer's browser.
- Video files are not hosted by us: lessons embed YouTube (`youtube-nocookie.com`).
- Not inside the academy dashboard. A later, separate change may add "?" links from
  dashboard screens to the matching lesson.

## Where it lives and how it is served

- Inside the official site repo (`website/`), built and shipped with it: pages under
  `src/pages/tutorials/`, everything else under `src/tutorials/`. No new image,
  compose service or CI job.
- Host `tutorials.{$BASE_DOMAIN}` (production: `tutorials.tutor.etqanpp.com`):
  - infra `caddy/Caddyfile`: an exact-host block like `docs.` (public, no basic_auth)
    that proxies to `website:80`, rewriting page paths to `/tutorials{uri}` and
    passing shared assets (`/_astro/*`, `/brand/*`, `/images/*`, icons) unchanged.
    On the bare base domain, `/tutorials/*` redirects to the subdomain, so each page
    has one address.
  - Links inside the tutorials pages are written for the subdomain (`/ar/…`); in
    `astro dev` they carry the `/tutorials` prefix so the pages work locally at
    `http://127.0.0.1:4322/tutorials/ar/`.
  - backend `tenants.services`: `tutorials` joins `RESERVED_SUBDOMAINS` so no academy
    can take it, and `is_tls_allowed` allows `tutorials.<base>` like `docs.<base>`
    (on-demand TLS under `TLS_MODE=http`). Tests for both.
- Brand: the official site's tokens (emerald `#146B50`, gold `#D9C69D`/`#B79A58`,
  cream `#FAF9F5`, ink `#202522`), fonts IBM Plex Sans Arabic / Inter / Fraunces, the
  Kufic mark. Name spelled "إتقان تيوتر" like the site.

## Pages

| Path | What it shows |
|---|---|
| `/` | Redirects to `/ar/` (Arabic first, like the site) |
| `/ar/`, `/en/` | Home: hero, the four audience tracks, every playlist with its lessons |
| `/ar/lessons/<slug>/`, `/en/…` | One lesson: player, summary, "in this lesson" points, mark-as-done, previous/next, the rest of its playlist |
| `/404.html` | Not found, both languages |

Home, top to bottom:
1. Header: Kufic mark, "Etqan Tutor · Tutorials", language switch, "Open your dashboard".
2. Hero: one line promise, "Start the first lesson", stats (lessons, total minutes,
   free / no signup) and **your progress** `n / N` with a bar.
3. Audience tabs: Academy team · Teacher · Student · Parent. A tab filters the
   playlists to that audience; "All" is the default.
4. Playlists as cards that open in place (accordion): title, lesson count, minutes,
   one-line purpose, then numbered lessons with duration and a done tick.
5. Closing band: "Try it in your own dashboard" (links to the official site's start page).

## Lesson data

One typed file, `src/tutorials/lessons.ts`; the pages are generated from it.

```ts
type Lang = "ar" | "en";
type Audience = "team" | "teacher" | "student" | "parent";

interface Playlist {
  slug: string;                       // "getting-started"
  audience: Audience[];
  title: Record<Lang, string>;
  summary: Record<Lang, string>;
  lessons: Lesson[];
}

interface Lesson {
  slug: string;                       // "roles-and-permissions", stable: it is the URL
  title: Record<Lang, string>;
  summary: Record<Lang, string>;
  points: Record<Lang, string[]>;     // "in this lesson"
  seconds: number | null;             // null until recorded
  video: Partial<Record<Lang, string>>; // YouTube id per language
}
```

A lesson shows the video for the page's language. When that language has none but
the other has, it plays the other with a note ("Arabic video, English version
coming"). When neither has, it is listed as "Recording soon" and is not counted in
the total minutes. So the site can go live before every video is uploaded, and a
new video is one id in this file.

First content: the 11 recorded Arabic lessons (v00–v10), grouped as
- Getting started (team): tour, roles and permissions
- Students and subscriptions (team): students/parents/families, courses/plans/subscriptions
- Teaching (team, teacher): schedules and sessions, levels and supervision, homework
- Money (team, parent): invoices and online payments
- Integrations (team): Zoom, trial session and extras
- Portals (teacher, student, parent): the system as each of them sees it

English titles and summaries are written now; English videos are added when recorded.

## Behaviour

- Player is click-to-play: a branded poster with a play button; the YouTube iframe
  loads only on click (no third-party request before that, fast first paint).
- Progress: `localStorage["etqan-tutorials:done"]` = list of lesson slugs, shared by both
  languages. "Mark as done" toggles it; "Next lesson" marks the current one done.
  Reads and writes are wrapped so a blocked storage still renders the page.
- RTL in Arabic (`dir="rtl"`), logical CSS properties only, mirrored arrows.
- Accessibility: visible focus, 44px targets, tabs and accordions are real buttons
  with `aria-expanded`/`aria-selected`, reduced motion honoured, contrast ≥ 4.5:1.
- SEO: one page per lesson per language with `hreflang` alternates and the lesson
  summary as description.

## Testing

`pnpm check` (types), `pnpm build`, and a vitest unit test (`pnpm test`, new in this repo) on the data helpers
(totals exclude unrecorded lessons, language fallback, every slug unique, every
lesson has both languages' text). The meta CI `website` job adds `pnpm test`.

## Decisions (owner, 2026-12-09)

1. Subdomain: `tutorials.`
2. Location: inside the official site repo, served on the subdomain from the same build.
3. Spelling: "إتقان تيوتر", like the site. The recorded videos say "إتقان توتر"; their
   YouTube titles should be changed to match.
