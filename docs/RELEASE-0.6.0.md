# Smart Fridge & Chef Planner 0.6.0 — Audit wave 1: 13 P2 findings fixed

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.6.0.ru.md) | English

Wave 1 of the external audit (2026-10-28, 91 findings: 13 P2 — fixed,
including the adjacent P3/P4s touched along the way).

### Fixed

- **A version rollback no longer wipes the database (DATA-1, P2)**:
  `openDatabase` got `onDowngrade` — when an older APK runs, the
  schema stays new (the migrations are strictly additive) and the data
  is intact; previously sqflite silently deleted the database file.
- **Exact alarms without a timezone shift (NOTIF-1, P2)**: the
  scheduler's UTC fallback does not subtract `timeZoneOffset` from
  already-local time — previously alarms arrived |offset| hours
  earlier/later (10:00 MSK → 07:00). The conversion is extracted into
  a pure function with a test.
- **The eternal price spinner (NET-6, P2)**: a TypeError from the
  broken JSON of unofficial APIs no longer sends the request into an
  unhandled zone — the price button clears the loading and shows "the
  price was not prefilled". The parsers of all six sources read JSON
  via safe `jsonStr`/`jsonNum` instead of `as`-casts.
- **The http.Client leak ×7 (NET-1, P2)**: every price service lives
  on a single reusable client (the leak's peak — 153 clients per
  Mercadona index pass).
- **The "Cooked" debug crash (UI-2, P2)**: `Localizations.localeOf`
  moved from `initState` to `didChangeDependencies` — a dependent
  lookup before initState finished gave a FlutterError in debug
  builds.
- **USE_EXACT_ALARM removed (ALARM-1, P2)**: the Play policy reserves
  the permission for alarm-clock apps; `SCHEDULE_EXACT_ALARM` with a
  runtime exact → inexact fallback (already in place) is enough.
- **The default allergen (AI-7, P3)**: a corrupted allergen key in the
  profile is discarded instead of turning into a milk allergy (a
  sudden loss of ~210 recipes with no explanation).

### Changed

- **Pevzner therapeutic diet tables 4/12/13/14 — a gentle
  recalibration (AI-1, P2)**: the bans aligned with the tables'
  classics (boiled beet in No. 4, dried bread and moderate pepper in
  No. 13, neutral oil and sour fruits in No. 14, only strong
  stimulants in No. 12) — the degenerate slot pools (3/0/4/1 dishes)
  are eliminated; the pools per (table × slot) are pinned by a matrix
  in the tests.
- **Warnings about degenerate slots**: the planner writes to warnings
  "slot … has N recipes left — the menu will repeat" when, after the
  hard filters, a slot's pool is smaller than seven dishes (the weekly
  norm).
- **The breakfast database expanded (REC-1, P2)**: +13 recipes
  (541 → 554) — dairy-free/egg-free/vegan water-based porridges, tofu
  scramble, smoothies and baked fruits; with milk+eggs there are now
  ≥ 5 breakfasts instead of one (an invariant test pinned).
- **The EU "big 14" — now honestly 14 (LEG-2, P2)**: the "molluscs"
  chip split into "crustaceans" and "molluscs" (24 → 25 allergens);
  old profiles with the `shellfish` chip migrate to both new ones
  conservatively; the derivation of `shrimp`/`squid` from ingredient
  keys works at runtime.
- **Receipt OCR — honest labeling (OCR-1, P2)**: ML Kit does not
  support Cyrillic — the receipt screen and the README say outright
  "Latin script; enter the Cyrillic items manually".
- **The Mercadona price index moved to SQLite (SCAN-6, P2)**: DB
  schema v8, the `mercadona_index` table; SharedPreferences no longer
  bloats by ≈0.5 MB of XML (startup jank); the old prefs index is
  imported once and deleted.
- **Versions in sync (VER-1, P3)**: `kAppVersion` 0.6.0 = pubspec; the
  Open Food Facts UA is built from the constant, not the eternal
  "0.4".
- **Rights without contradicting the GitHub ToS (LEG-1, P2)**: the
  README "Rights" section reworded (the sources are open for study;
  forks/PRs — per the GitHub ToS; the APK — freeware; the
  Apache-window history recorded) — the "use/copy/distribute"
  prohibition, unenforceable for a public repo, removed.
- **NOTICE extended (NOTICE-1, P3)**: Wegmans, Mercadona, Aldi Süd
  disclosed on a par with the other sources; SECURITY.md — 0.6.0.

### Technical

- The v6 → v8 migration covered by a test (TEST-1): v0.5.8 data
  survives the upgrade with the products and the profile preserved.
- Mercadona: index persistence in SQLite with a fake ffi database in
  the tests; the legacy import from prefs pinned by a test.
- CI: an actionlint step (insurance against workflow syntax defects;
  the audit's INFRA-1 diagnosis "branches: ain]" was not confirmed —
  git objects and the run history show the correct `branches: [main]`
  from the first commit).
- 394 tests (386 + 8 new: the table×slot matrix AI-1, the REC-1
  invariant, two degenerate-slot warnings, the v6→v8 migration, the
  Mercadona legacy import, two UTC-fallback tests of NOTIF-1), analyze
  with no findings.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.5.10...v0.6.0

### Which APK to download
- `SmartFridge-0.6.0-arm64-v8a.apk` — most phones (2016+)
- `SmartFridge-0.6.0-armeabi-v7a.apk` — older devices
- `SmartFridge-0.6.0-x86_64.apk` — emulators and PCs
