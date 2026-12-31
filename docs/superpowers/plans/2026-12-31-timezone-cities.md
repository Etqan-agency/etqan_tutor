# Pick a Time Zone by City Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** People pick their time zone by searching for their city, everywhere in the dashboard.

**Architecture:** The form control stays the design system's native `<select>` of zone ids, so forms, labels, validation and tests keep working. `Select` learns to open a caller's panel instead of its own list. `TimezoneSelect` gives it a city search over a generated file that loads on first open.

**Tech Stack:** React 19, i18next, Vitest, Playwright; Python only to generate the data.

**Spec:** `docs/superpowers/specs/2026-12-31-timezone-cities-design.md`

**Branches:** `feat/timezone-cities` in `dashboard` and meta.

## Global Constraints

- The stored value stays an IANA zone id that the backend's `clean_timezone` accepts.
- Copy in `src/locales/{ar,en,es}/timezones.json`; `es` must stay in step.
- Coverage: lines and statements ≥ 80, branches and functions ≥ 70. `pnpm lint`, `tsc` clean.
- 44 px touch targets, works in RTL, WCAG 2.1 AA (the combobox pattern: focus in the search box, `aria-activedescendant` on the results).

## Review Focus

1. The city file does not load (offline, or a new version was just deployed): the picker still finds the zones it knows. → Task 2, 3
2. An old zone id is stored (`Asia/Calcutta`, `Etc/GMT+3`): it stays selected and saves unchanged. → Task 3
3. The picker is inside a dialog: Escape closes only the picker, and focus is not lost. → Task 3
4. Someone types while the file is still loading: the results appear by themselves. → Task 3
5. Two cities share a name (Tripoli in Libya and in Lebanon): both show, each with its country. → Task 2

## Tasks

- [x] **1. Data.** `scripts/build-cities.py` writes `src/lib/cities.json`: `{zones: string[], cities: [zone index, country, en, ar?, es?, "other|spellings"?][]}`, biggest first. Test in `src/lib/cities.test.ts`: every zone is valid for `Intl`; Jeddah, Mansoura, Dammam, Nasr City have their Arabic names and zones.
- [x] **2. Search.** `src/lib/cities.ts`: `loadCities(): Promise<City[]>` (once), `searchCities(cities, query, language, limit = 50): City[]`, `normalise(text)`, `interface City { zone; country; name: Record<"en"|"ar"|"es", string>; search }`. Tests first: Arabic letter forms, `ال` and `el-/al-`, accents, a second word, a country name, exact before prefix before inside, bigger first, both Tripolis, no match, an empty query.
- [x] **3. Picker.** `Select` gets `panel?: (api: { close(): void; choose(value: string): void; query: string }) => ReactNode`. `src/components/TimezoneSelect.tsx`: the select plus `CityPanel`. `zoneText(zone, language, t)` in `TimezoneOptions.tsx` gives "Saudi Arabia (Riyadh time)". Tests first: open by click, by key and by typing; pick with mouse and with keys; what the field shows after a pick and after a reload; Review Focus 1 to 4.
- [x] **4. The six screens** use it; `TimezoneOptions` goes. Update the tests that described the old list (ETQAN-QA-154, 1356, 1606).
- [x] **5. Prove it.** Full unit suite, lint, `tsc`, build; one Playwright spec on a real stack in Arabic; look at it on a phone width in both directions. Docs: `docs/features/academy-settings.md`, `people.md`.
