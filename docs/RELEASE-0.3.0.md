# Smart Fridge & Chef Planner 0.3.0 — Step 3: screens, scanner + OCR, local push reminders

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.3.0.ru.md) | English

### Added (Step 3: screens, scanner + OCR, local pushes)

- **The "My Fridge" screen** (per the spec): product cards with a colored
  freshness strip (green / yellow ≤ 2 days / red) and a legend; search by
  name; sorting by expiry / name / category; swipe right "eaten", left —
  a choice of "discard / delete"; tap — editing; pull-to-refresh.
- **Quick input by three paths**: barcode scan, receipt photo (OCR),
  manual entry. The product form: the category prefills the typical shelf
  life, the "+2 days / +7 days" chips, quantity with units, barcode, note.
- **Barcode scanner** (`mobile_scanner` 7 / ML Kit, on-device): EAN-13,
  EAN-8, UPC-A/E, Code 128; flashlight, reticle; a repeat purchase is
  recognized by the partially-unique index of Step 1 — "+1 pcs" to the
  quantity or the card edited; manual code entry as a fallback when the
  camera is unavailable.
- **Receipt OCR** (`image_picker` + `google_mlkit_text_recognition`,
  recognition on the device): a receipt photo or a gallery frame → line
  parser (a price on its own line is attached to the item; the quantities
  "2 х" / "х2"; store/totals/payment service lines filtered out;
  duplicates collapsed with summation) → confirmation with name editing
  and unchecking the extras → bulk addition; the category is guessed by
  RU keywords.
- **Local push reminders about expiry** (per the spec "1–2 days ahead"):
  `flutter_local_notifications` + `timezone`; 2 and/or 1 day ahead
  (configurable) at the chosen hour of day; deterministic identifiers
  `(productId*10 + daysBefore)`, so editing/deleting a product and
  changing the settings instantly cancel the unneeded pushes (a desired ↔
  pending reconciliation); the `expiry_warnings` channel; schedule
  restoration after a reboot (boot receivers); an exact→inexact alarms
  fallback and UTC when the timezone is unavailable; synchronization —
  at startup, after every fridge mutation and on settings changes.
- **Profile onboarding** (per the spec "configured once"): 4 steps —
  greeting → the daily calorie target and meals → diet and allergens →
  reminders (with Android 13+/iOS permission requests). "Skip" saves the
  default profile.
- **The Settings screen**: the nutrition profile (a calorie-target
  slider, macros with 30/30/40 auto-calculation, 6 diets, 9 allergens,
  2–6 meals, a region for seasonality) + a reminders block (on/off,
  days, time).
- **The "My Menu" screen**: an empty state with a Superplanner button;
  a weekly grid — day cards with macro totals and "eat first" chips
  (products with an expiring shelf life); recipe details (kcal/macros
  per serving, ingredients with gram amounts, step-by-step cooking);
  save / "another variant" (a new seed) / history with opening and
  deleting plans.
- **The "Shopping list" screen**: checkboxes for the plan's missing
  ingredients, "bought N of M" progress, a "remove bought" button
  (`PlanDao.deleteCheckedShopping`).
- Localization: ~120 new RU/EN strings (screens, scanner, receipt,
  shopping, onboarding, reminders, categories, diets, allergens, slots).

### Changed

- `UserProfile.copyWith` — the `createdAt` parameter added (the profile
  creation date preserved across updates).
- `SettingsController` — reminder settings: enabledness, the day set
  {1, 2} (CSV), hour 0–23 (defaults: on, [2, 1], 9:00).
- iOS: deployment target 15.5 (an ML Kit requirement), Podfile, camera/
  gallery permission descriptions in Info.plist.
- Android: the `CAMERA`, `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`,
  `SCHEDULE_EXACT_ALARM`/`USE_EXACT_ALARM` permissions;
  flutter_local_notifications receivers; `uses-feature camera` optional.

### Privacy

- The network is still not used at all: barcodes and receipts are
  recognized locally (ML Kit), the product database is filled from the
  user's history and manual entry; the receipt image is not sent
  anywhere.
- 169 tests (was 129): the reminder planner (the "alarm hour has passed"
  boundary, the cap of 100, statuses), stability and int32 id, the
  receipt parser (RU/EN, prices on a separate line, quantities,
  duplicates), ProductController (CRUD, barcode duplicates, search,
  sorting, push synchronization with a fake scheduler), reminder
  settings, the shopping list.

### Release infrastructure

- `.gitignore` hardened: Android signing keys (`*.jks`, `*.keystore`,
  `.p12`, `key.properties`, `.gradle/`, `local.properties`) and
  Flutter/iOS service files are guaranteed not to get into the
  repository.
- Release signing in `android/app/build.gradle.kts`: the priority —
  environment variables (GitHub Secrets), then the local
  `android/key.properties`; without a key — a fallback to debug signing
  so that `flutter run --release` works for everyone.
- A new `release.yml` workflow: a push of the `v*` tag → gen-l10n +
  analyze + tests → key restoration from secrets → a signed APK →
  an automatic GitHub Release. Secrets: `KEYSTORE_BASE64`,
  `KEYSTORE_PASSWORD`, `KEYSTORE_KEY_ALIAS`, `KEYSTORE_KEY_PASSWORD`.
- The Android build: core library desugaring enabled (a
  `flutter_local_notifications` requirement) —
  `coreLibraryDesugaringEnabled`, `multiDexEnabled` and the
  `desugar_jdk_libs:2.1.4` dependency; caught by the release's first CI
  build.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/commits/v0.3.0
