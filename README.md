# Smart Fridge & Chef Planner

[Русский](README.ru.md) | English

**Smart Fridge & Chef Planner** — a Flutter app that solves two pain points at
once: food expiry tracking (barcode and receipt scanning + a push notification
1–2 days before the expiry date) and automatic generation of a personal weekly
menu from what is already in the fridge, taking calories, macros
(protein/fat/carbs), allergies, and diets into account. The menu and all data
stay entirely on the device. Android · offline-first · no analytics,
servers, or accounts.

## How it works

| Stage | What happens |
| --- | --- |
| Profile onboarding (once) | Daily calorie target and macros → allergies → diet — several at once is fine (vegan, fasting, vegetarian, low-carb, religious: halal, kosher, no beef/Hindu — restrictions are combined) → number of meals per day → reminders. "Skip" saves sensible defaults |
| Food tracking | Three ways: barcode scanning with the camera (ML Kit, on-device), a receipt photo (on-device OCR — Cyrillic and Latin; names can be edited before adding), or quick manual entry with a typical shelf life per category. A new code is automatically looked up in the open Open Food Facts database: name and category are filled in for you (the category sets the typical shelf life); buying the same code again adds "+1 item" to the quantity. QR sharing: before showing the code you choose what goes in — all uneaten items, only perishables (≤3 days), or manually selected ones; a single QR if the data fits, a series only if there are many products; no server, accounts, or internet (Amnezia page format, up to ~3000 products) |
| Reminders | Local push notifications 2 and/or 1 day before the expiry date, at a chosen hour (they work offline, are restored after a reboot, and are instantly cancelled when a product is eaten/deleted) |
| Super Planner (a once-a-week button) | Eat what is spoiling first → cross-check against calories/macros/allergies/diets → week variety. GRAMS are accounted for: an ingredient counts as covered only if there is enough of the product by weight. Output: a 7-day menu broken down by meals, step-by-step recipes, per-day macro totals, a list of missing ingredients with a "buy ≈N g more" estimate, and a "why some recipes are not in the menu" card. The "Cooked" button deducts the used products from the fridge — perishables first, with a confirmation and quantity editing; items that hit zero go to "eaten" |
| Shopping | Missing plan ingredients are collected into a checklist with checkboxes; bought items are removed with one button |

## Development stages (staged delivery per the spec)

| Step | What's included | Status |
| --- | --- | --- |
| 1 | System architecture, DB schema v1 (`products`, `user_profile`), models, DAOs, freshness logic, app shell, tests | ✅ done (v0.1.0) |
| 2 | AI layer: a built-in database of 541 recipes (RU+EN), the offline RuleBasedPlanner (scoring: allergies/diet/expiry/calories/variety), IngredientMatcher, DB schema v2 + migration, saving plans and the shopping list, the local Gemma scaffold | ✅ done (v0.2.0) |
| 3 | The "My fridge" screen with color indication and CRUD, the barcode scanner (ML Kit), receipt OCR with item confirmation, the "My menu" screen and shopping, profile onboarding, local pushes 1–2 days ahead, reminder settings | ✅ done (v0.3.0) |
| 3.1 | Automatic barcode lookup: name and category from the open Open Food Facts database + a local cache (DB schema v3) — repeated scans work offline | ✅ done (v0.4.0) |
| 3.2 | Polish after Step 3: grams in the planner, QR sharing of the fridge (no server, Amnezia page format), the "Cooked" deduction with a product breakdown, EU "big 14" allergens and disliked products, religious diets, stable APK signing | ✅ done (v0.4.1–v0.5.4) |
| 3.3 | Pyaterochka prices (experimental, enabled in Settings): the price is filled in automatically by name when adding a product — the search runs straight from the device (5d.5ka.ru), the matched item is shown; under VPN/blocking or without network the price is simply not filled in | ✅ done (v0.5.5) |
| 3.4 | Price sources by country: Pyaterochka (Russia) / Kroger (US — official Public API, the user's own keys, store selection by ZIP) / Open Prices (worldwide — the open Open Food Facts price database, by barcode, no keys); fill-in currency ₽/$/€ | ✅ done (v0.5.6) |
| 3.5 | Extended allergen list in the profile (14 → 24): honey, chocolate/cocoa/coffee, red and orange produce, mushrooms, spices (garlic, cinnamon), chicken and poultry, beef, pork, moderately allergenic fruits/cereals/vegetables; dish exclusion is based on recipe ingredients, without regenerating the database | ✅ done (v0.5.7) |
| 3.6 | Price sources — 6 countries: + Mercadona (Spain — open catalog, local index cache, warehouse prices), Aldi Süd (Germany — public search at api.aldi-sued.de, shelf prices), Wegmans (US — official API, the user's own subscription key, store selection); the shared v0.5.6 contract, honest fallbacks | ✅ done (v0.5.8) |
| 3.7 | Therapeutic diets — Pevzner therapeutic diet tables #1–15: selection in the nutrition profile with a reference guide, a strict menu filter on par with allergies, bans based on recipe ingredients without regenerating the database, DB schema v7 | ✅ done (v0.5.9) |
| 3.8 | Audit 2026-10-28 (91 findings, wave 1 — 13 P2): CI on push (actionlint), database protection on version rollback, per-ABI APKs, pools for tables 4/12/13/14 and 13 new dairy-free breakfasts (554 recipes), warnings about degenerate slots, EU allergens 14/14 (crustaceans and mollusks separate, 25 chips), SQLite instead of prefs for the price index, a UTC fallback for alarms, a reusable HTTP client, honest OCR labeling (Latin script) | ✅ done (v0.6.0) |
| 3.9 | Audit wave 2 (40 P3): a branded icon (adaptive Android + iOS), a timeout cuts off hung requests, Kroger/Wegmans keys in Keystore/Keychain, the Wegmans key in the header, a partial Mercadona build with progress and cancel, QR acceptance validation, word boundaries for receipt stop-words, IndexedStack, currency in the card (schema v9), ARB for units and errors, a disclaimer, an unofficial-sources flag, a deviceId reset, recipe generators in the repo, a version check in CI | ✅ done (v0.6.1) |
| 3.10 | Audit wave 3 (38 P4) + Russian OCR (OCR-1): Tesseract (tessdata_fast rus) as a second engine with automatic selection, currency/quantity/whole-number prices in the receipt parser, deterministic planner jitter, a live LocalLlmPlanner link, word boundaries in dislikes, has_fish for crustaceans, the DB open race, the profile created_at, plan history pagination, URL path validation, Wegmans promo→oldPrice, Aldi thousands of euros, Wegmans key masking, granted push permissions, an ISO date and push resync, a QR collector against "sticking", a QR autoscroll pause, TalkBack actions, a test counter in CI, UA/gradle/SECURITY/NOTICE updated | ✅ done (v0.6.2) |
| 3.11 | Data export/import (Settings → "Data"): a backup as a single JSON file — products, profile, plans with shopping lists, the barcode cache, non-secret settings; system sharing on export, a picker on import, validation before wiping, replace-all in a single transaction preserving ids; Kroger/Wegmans secrets do not get into the copy | ✅ done (v0.6.3) |
| 3.12 | Kitchen appliances (onboarding + profile): oven/blender/toaster selection; requirements are derived from recipe steps at runtime; without the appliance a dish is offered with a replacement note (oven → stovetop, blender → masher, toaster → dry pan), large oven dishes (4+ servings) are hard-excluded; DB migration v10 (`user_profile.equipment`), backup formatVersion 2 | ✅ done (v0.6.4) |
| 3.13 | Appliance access from Settings (a "no tab" report): a separate "Kitchen appliances" tile in the "Nutrition profile" section with a summary of the current list, plus a compact editing screen (the same chips as v0.6.4, only `equipment` is saved); hotfix VER-1 — kAppVersion caught up with pubspec | ✅ done (v0.6.6) |
| 3.14 | Grill and steamer in appliances (5 chips) + an analysis of "is everything replaceable with a pot or pan": grill → pan, steamer → pot with a lid (a note only, they do not exclude); exactly two non-reservable recipes in the database (cookies, charlotte — already cut off by the 4+ servings threshold); appliance list migration v1→v2 (old profiles get grill/steamer, new ones write `{"v":2,"owned":[…]}` — unticked boxes survive a restart) | ✅ done (v0.6.7) |

## Key features

* **Offline-first and privacy** — the SQLite database, scanner, OCR, and menu
  generation run entirely on the device; no analytics, accounts, or servers;
  Google cloud backups are disabled (`allowBackup=false`), moving to a new
  device is done via backup export/import in Settings → "Data" (v0.6.3: a
  single JSON file, no clouds). Network requests are only optional automatic
  lookups: barcodes in the open Open Food Facts database and prices in the
  selected store (Pyaterochka/Kroger/Open Prices/Mercadona/Aldi Süd/Wegmans —
  experimental, off by default; see "Privacy and permissions");
  results are cached, and without network everything works as before.
* **"My fridge" screen** — cards with a colored freshness bar
  (green / yellow ≤ 2 days / red) and a legend; search and sorting
  (by expiry / name / category); swipe right for "ate", left for
  "discard / delete"; what to eat first is visible at a glance.
* **Two scanner types** — barcodes (mobile_scanner + ML Kit: EAN-8/13,
  UPC, Code 128) and receipt OCR (OCR-1, v0.6.2: two on-device engines —
  Tesseract with a Russian model reads Cyrillic, ML Kit latin reads Latin
  script, the engine is picked automatically from the receipt contents;
  the photo is not sent anywhere); buying the same barcode again
  bumps the quantity by "+1 item"; an unknown code triggers an automatic
  name and category lookup in the open Open Food Facts database with an
  offline cache (nothing found — manual entry as before).
* **Local pushes 1–2 days before expiry** — configurable days and time,
  the `expiry_warnings` channel, deterministic identifiers (editing a
  product instantly rebuilds the schedule), restoration after a reboot.
* **Store prices (experimental, v0.5.6–v0.5.8)** — enabled in Settings,
  one source is selected: **Pyaterochka** (Russia — store SAP code, name
  search straight from the device), **Kroger** (US — official
  Public API, the user's own free keys, ZIP → store
  selection), **Open Prices** (worldwide — the open Open Food
  Facts price database by scanned barcode, no keys), **Mercadona**
  (Spain — open catalog without keys; the index is built on
  the device and cached, warehouse prices), **Aldi Süd** (Germany —
  public search across the whole assortment, shelf prices, no keys),
  or **Wegmans** (US — official API, the user's free subscription key,
  store selection from ~110). The price is filled in when adding a product
  (the matched item is shown) and is visible on the fridge card; the
  currency symbol follows the source (₽/$/€…). Manual entry is always
  possible. On failure (VPN/blocking/no network/not configured) the price
  is simply not filled in.
* **Pevzner therapeutic diet tables (v0.5.9)** — in the nutrition profile
  you can mark doctor-prescribed tables #1–15 ("#5 · Liver, gallbladder",
  "#9 · Diabetes"…): the planner excludes dishes with forbidden products
  just as strictly as for allergies, and the on-screen reference shows
  what each table means and what it excludes. Bans work on recipe
  ingredients (no database regeneration), restrictions of several tables
  are combined. The diet is prescribed by a doctor — the app only helps
  you stick to it.
* **Local AI without keys** — the "Super Planner" runs on a deterministic
  offline engine over the built-in database of 554 recipes: first dishes
  with products whose expiry is approaching, then a cross-check against
  calories and macros, with no repeated dishes or sides; the local Gemma
  model scaffold (MediaPipe) and platform AI (AICore / Apple Intelligence)
  are preserved in the provider architecture. Allergies and diets are
  filtered by the validation layer, not by the model — the menu cannot
  be "poisoned" by an incorrect LLM response.
* **Shopping list and warnings** — missing plan ingredients are collected
  into a checklist with checkboxes; urgent products that did not make it
  into the menu are shown in the warnings.
* **RU + EN** — the whole interface in two languages, with a
  "system / русский / english" choice; light, dark, and system
  Material 3 themes.

## Repository structure

| Path | Purpose |
| --- | --- |
| `lib/core/` | Constants (freshness thresholds, push days) and freshness logic |
| `lib/data/models/` | Models: Product, UserProfile, Recipe, GeneratedPlan + category/diet/allergen dictionaries |
| `lib/data/` | DB opening, schema v6 and the migration policy; DAOs for products, the profile, plans, and the barcode cache |
| `lib/ai/` | Menu planner: RuleBasedPlanner, IngredientMatcher, RecipeRepository, the LocalLlmPlanner scaffold |
| `lib/notifications/` | Local pushes: pure reminder logic, a scheduler contract + implementation, desired ↔ pending synchronization |
| `lib/scan/` | Receipt parser for OCR (line heuristics, prices, quantities, duplicates); automatic lookups: barcode_lookup (Open Food Facts) and pyaterochka_lookup (prices, experimental) |
| `lib/state/` | SettingsController (theme/language/reminders), ProductController, ProfileController, PlanController |
| `lib/ui/` | Screens: fridge, scanner, receipt, menu, shopping, settings, profile, onboarding |
| `assets/data/recipes.json` | Built-in recipe database (554 dishes, RU+EN, calories, macros (protein/fat/carbs), and allergens) |
| `lib/l10n/` | ARB sources RU/EN + generated localizations |
| `docs/ARCHITECTURE.md` | System architecture and the design of the AI and notification layers |
| `docs/DATABASE.md` | DB schema v9: tables, indexes, dates, migrations |
| `docs/` | Per-version release notes: `RELEASE-<version>.md` (EN, release body) + `RELEASE-<version>.ru.md` (RU) |
| `test/` | 512 tests: data (incl. backup), planner, reminders, receipt parser, OCR engines, automatic lookups, controllers (real SQLite via sqflite_common_ffi). TEST-3, v0.6.2: the actual count is published by CI — the `test_count` artifact |
| `.github/workflows/ci.yml` | CI: analyze --fatal-infos + test --coverage; the test counter — the `test_count` artifact (TEST-3) |
| `.github/workflows/release.yml` | Release by `v*` tag: analyze + tests → three per-ABI APKs `SmartFridge-<version>-<architecture>.apk` → GitHub Release |
| `.github/workflows/codeql.yaml` | CodeQL (code scanning): security analysis of the Actions workflows, weekly + on push; Dart is not supported by CodeQL and is checked by `flutter analyze` in CI |
| `.github/social_preview.png` | Repository social preview |

## Building from source

Requires [Flutter](https://docs.flutter.dev/get-started/install) stable.

```bash
# 1. Clone
git clone https://github.com/RVMXL/SmartFridge-Chef.git
cd SmartFridge-Chef

# 2. Dependencies and localization
flutter pub get
flutter gen-l10n

# 3. Run on a device/emulator
flutter run

# 4. Unit tests (real SQLite, no emulator needed)
flutter test

# 5. Analyze
flutter analyze --fatal-infos
```

Platforms: Android 7.0+ (API 24). Permissions are requested as the corresponding
steps appear: `CAMERA` — the scanner and receipt photos, `POST_NOTIFICATIONS` —
expiry reminders (Android 13+), exact alarms — with an honest fallback to
inexact ones.

## Releases

New version: building and publishing a release happen automatically
(Actions → Release): analyze and tests, then three APKs by architecture
into the GitHub Release — download the one for your device:

| File | Purpose | Size |
| --- | --- | --- |
| `SmartFridge-<version>-arm64-v8a.apk` | most phones (2016+) | ~49 MB (since v0.6.2: +Tesseract OCR) |
| `SmartFridge-<version>-armeabi-v7a.apk` | older devices | ~39 MB (since v0.6.2: +Tesseract OCR) |
| `SmartFridge-<version>-x86_64.apk` | emulators and PC | ~52 MB (since v0.6.2: +Tesseract OCR) |

Since 0.5.10 the universal APK (~104 MB, all architectures at once) is no
longer built: `--split-per-abi` puts only one architecture into each file.

```bash
git tag v0.5.5
git push origin v0.5.5
```

## Privacy and permissions

The app has no analytics, ads, servers, or accounts: everything is stored
only in the app's private folder; Google cloud backups are disabled
(`allowBackup=false`, data never leaves the device — including transfer
via Google). The network is used only for optional automatic lookups:
a GET request with the barcode to the open Open Food Facts database,
prices in the selected store — by name (Pyaterochka: 5d.5ka.ru straight
from the device; Kroger: api.kroger.com with your personal keys created
at developer.kroger.com and stored only on the device;
Mercadona: tienda.mercadona.es, the catalog is cached on the device;
Aldi Süd: api.aldi-sued.de, no keys), by barcode (Open Prices — the open
database of the Open Food Facts project, no keys), or with a personal
subscription key (Wegmans: api.wegmans.io, the key is created for free
at developer.wegmans.io and stored only on the device). Nothing is sent
out except the query text and an anonymous identifier (Pyaterochka)
generated by the app and stored locally; results are saved to the local
database, and without network or when blocked the price is simply not
filled in. Product not found or no network — the form is filled in
manually, as before. The scanner and OCR run locally (ML Kit), the
receipt photo is not sent anywhere.

| Permission | Why |
| --- | --- |
| `CAMERA` | Barcode scanner and receipt photography; recognition runs on the device (ML Kit) |
| `INTERNET` | Optional automatic lookups: barcode in the open Open Food Facts database; prices in the selected store — Pyaterochka (experimental, off by default; request from the device, no keys), Kroger (with the user's personal keys), or Open Prices (by barcode, no keys); results are stored locally |
| `POST_NOTIFICATIONS` | Local "expiry approaching" notifications 1–2 days ahead (Android 13+) |
| `RECEIVE_BOOT_COMPLETED` | Restoring the reminder schedule after a reboot |
| `SCHEDULE_EXACT_ALARM` / `USE_EXACT_ALARM` | Exact reminder times; if denied — an inexact alarm with no loss of function |

> Receipt photos and OCR results are processed only in the device's memory
> and local database.

## Rights

© 2026 RVMXL. The source code of the public repository is open for study,
review, and audit; rights for commercial use, distribution, and creation
of derivative works outside GitHub functionality are not granted.
The downloadable APKs are freeware for personal use; updates install
on top of previous versions. Forks and pull requests are permitted by the
GitHub ToS (§D.5 — license to use content through service functionality);
any other use — coordinate with the author.
LEG-7 (v0.6.2): the "user's personal key" scheme for Kroger/Wegmans
complies with the terms of their developer programs (the key is created
and entered by the user themselves and stored only on their device).
LEG-10 (v0.6.2): commercializing the "Smart Fridge" name requires a check
against the trademark registry (Rospatent) — Nice Classification classes
9/42 may be taken; for a freeware release there are no restrictions.

The app is provided "as is", with no warranty of any kind; the author is
not liable for any damage or problems arising from the use of the app.

* The local Gemma model (optional, the scaffold is wired into the provider
  architecture) is used under the Google Gemma Terms of Use; the model
  file is not distributed in the repository.
* The app uses third-party libraries and components (all standard
  pub.dev / Flutter SDK packages): sqflite, provider,
  shared_preferences, path, http (MIT / BSD-3-Clause), mobile_scanner,
  google_mlkit_text_recognition, image_picker, flutter_local_notifications,
  qr_flutter, flutter_timezone, intl, flutter_localizations (BSD /
  Apache-2.0, copyright holders — Google LLC, the Flutter team, the Dart
  project authors, AlexTekartik, Remi Rousselet, Luke Freeman, and others).
  The full list with licenses and external data source terms —
  [NOTICE](NOTICE).
* Open Food Facts data — ODbL; Pyaterochka prices are fetched directly
  from the user's device (the feature is optional and off by
  default), the app is not affiliated with X5 Group; the trademarks
  of Android, iOS, Google, and X5 belong to their owners.

This repository is not a fork; the source code was written from scratch
to the project's spec.

## Support

If the project turned out to be useful, you can support the author:

* **USDT (TRC-20):** `TCq2uVAyJXj8nhA9vZuE1PPMCVq7zVKUo6`
* **TON / USDT (TON):** `UQCgJWZwDLIZ9DTHslrPIFtrx1grTxR1I9Hm1hlnnlVtkTnG`
* **Solana (SOL / USDT):** `CGEmjACKaVNMVkSmurbz9eNT2jD7eHyuA8qdwLogN5Zz`
* **Monero (XMR):** `47bFVBzXMreKg4TFyFWrS6DPGG762dDnb23a2brw7pXxAHztfBBh1EKjTbCNDmUe4i6TsiLjBVB46b9NYZhJ4hL8QhP5oRy`
* **Bitcoin (BTC):** `bc1qax6cc08q5p0l944de4kapnangzw69nuzd9f53e`
* **Ethereum (ETH):** `0x72f0d50a7b88cc10D48015135215A2b1BD81AD0E`
