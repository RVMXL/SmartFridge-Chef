# Smart Fridge & Chef Planner 0.6.1 — Audit wave 2 and a branded app icon

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.6.1.ru.md) | English

Wave 2 of the external audit (40 P3s in clusters) + a branded app icon.
394 → 425+ tests. DB schema v8 → v9 (the price currency).

### Added

- **The app icon** — instead of the stock Flutter one: a white fridge
  with products and a "№5" sticker on a green gradient, the social
  preview design; Android legacy mipmaps + adaptive (anydpi-v26, a
  gradient background, foreground 108–432 dp), an iOS appiconset of
  15 sizes.
- **The Mercadona index build progress (UI-8)**: "N of 152" and a
  "Stop" button in the price form; what has already been downloaded is
  saved (NET-7).
- **Reset of the anonymous Pyaterochka identifier (SEC-4)** — a button
  in the price source settings.
- **Honest source labeling (LEG-5/6)**: Pyaterochka/Mercadona/Aldi are
  marked "unofficial source" in the picker.
- **A disclaimer (LEG-4)**: "does not replace a doctor's consultation
  / reading the label" — in onboarding (the allergies/diets step) and
  in the profile help.
- **The price currency in the card (UI-6)**: a `currency` column in
  SQLite (schema v9), the fridge card shows ₽/$/€ by the source.
- **iOS usage descriptions localized (PLAT-1)**: en.lproj/ru.lproj
  InfoPlist.strings for the App Store review.
- **The recipe database generators in the repo (INFRA-2)**:
  gen_recipes.py, pevzner_coverage.py, enrich_recipe_diet_flags.py,
  gen/ — the database is reproducible from the repository.
- **A version check (VER-1)**: scripts/check_version.py compares
  kAppVersion with pubspec, the CI step fails on a mismatch.

### Fixed

- **The planner**: side garnishes are reachable at lunch/dinner
  (AI-2); soups are no longer squeezed out of lunch by the calorie
  target — the penalty for soups/salads in the main slots ×0.3 (AI-3);
  expired products do not "cover" ingredients + a warning (AI-4); the
  shopping list honestly counts the accumulated per-day deficit,
  without a double deduction (AI-5); the allergen derivations are
  complete at runtime — soy sauce yields soy AND wheat, mayonnaise —
  eggs (AI-9).
- **The recipe data**: "Banana with chocolate" is no longer "vegan"
  with milk (REC-2); gluten_free removed from 28 oat and 5 soy-sauce
  recipes (REC-3); 2 mayonnaise salads removed from vegan — all the
  flags agree with the allergens (an invariant test).
- **The network**: a timeout cuts off a hung request (closing the
  client, NET-2) in all seven services; the Wegmans key in the
  Ocp-Apim-Subscription-Key header instead of a query string (SEC-2,
  the test flipped); the Mercadona build is not all-or-nothing — a
  partial cache every 10 categories, a 60 s budget, one category's
  failure does not annul the rest (NET-7); the Kroger/Wegmans secrets
  in flutter_secure_storage with a migration from prefs (KEYS-1).
- **The reminders**: the sync serialized by a Future lock (NOTIF-3); a
  diff by fingerprint — editing a product without alarm changes does
  not re-trigger zonedSchedule (NOTIF-4); a fake scheduler + 8 tests
  (NOTIF-6).
- **QR receiving**: the validation of a foreign payload —
  quantity/macros/name/barcode are clamped as in the manual form,
  1e999 and giant names do not reach the database (SHARE-1, the
  hostile tests SHARE-5).
- **Receipts**: stop words at word boundaries — "Картофель",
  "Пакетик чая", "Cashews", "Cardamom" are no longer thrown away by
  the service stems (SCAN-1); the categorizer understands EN receipts
  (OCR).
- **UI/l10n**: IndexedStack — the tabs keep the scroll/search/state
  (UI-3); the search mode lives in the controller — no "stale filter"
  (UI-4); the search dialog is cancelable (UI-7); the planner errors
  and the units via ARB — an EN user sees no Russian hardcodes
  (ST-1/UI-9); the pushes follow the system locale (ST-2).

### Technical

- Rule No. 2: commits only from the repo owner — an identity guard
  with auto-repair in scripts/check_remote.sh; the authors of the 5
  commits of 2026-10-28 mechanically corrected to rvmxl (the content
  and the dates preserved, the v0.6.0 tag moved, recorded here —
  INFRA-5).
- Rule No. 1 (check_remote.sh) — the canonical version with both
  rules.
- ARCHITECTURE.md: the infrastructure rules (INFRA-5, VER-1), the
  generators in the repo. DB schema v9: `products.currency` (ALTER,
  additive).

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.6.0...v0.6.1

### Which APK to download
- `SmartFridge-0.6.1-arm64-v8a.apk` — most phones (2016+)
- `SmartFridge-0.6.1-armeabi-v7a.apk` — older devices
- `SmartFridge-0.6.1-x86_64.apk` — emulators and PCs
