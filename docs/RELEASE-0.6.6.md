# Smart Fridge & Chef Planner 0.6.6 — Data export/import and kitchen equipment (0.6.3–0.6.6)

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.6.6.ru.md) | English

Smart Fridge v0.6.6 — the first release after the pipeline break: the
v0.6.3–v0.6.5 tags were never created, so release builds stopped
shipping at v0.6.2. This APK includes all the new features
cumulatively, from 0.6.3.

## What's new (0.6.3 → 0.6.6)

### 0.6.6 — 2026-10-30

Repairing access to the equipment: the owner's report "I can't change
the equipment in the app — there is no tab". The equipment editor has
existed since v0.6.4 but lived at the very bottom of the long
"Nutrition profile" screen (after the calorie target, the macros, the
diets, the allergens, the Pevzner therapeutic diet tables and the
disliked foods) and could not be found.

- **Settings → "Kitchen equipment"** — a separate tile in the
  "Nutrition profile" section: the subtitle shows the current list (or
  "All equipment present" for profiles older than v0.6.4, "Nothing
  selected — the substitutions apply" for an empty one); a tap opens a
  compact screen with the same chips; only the `equipment` field is
  saved, the rest of the profile fields are untouched.
- **kAppVersion 0.6.4 → 0.6.5** (the hotfix ea77de7): the v0.6.5
  release commit bumped the version in pubspec but not the constant —
  VER-1 kept CI red for three runs, and the built v0.6.5 showed
  "0.6.4" in the app.

### 0.6.5 — 2026-10-29

Step clarity: the equipment is named explicitly ("on what" and "how").
A continuation of the owner's reports on v0.6.4: (1) the pancakes step
"Bake the small pancakes…" did not name the equipment and read as
"oven only" — in reality it is pan-frying; (2) "warm through" in
soups/pastas/sauces was as vague as it had been in the porridges —
nothing is said about what to warm, on what and how.

### Fixed

- **Pancakes (r0001)**: "Bake…" → "Fry the small pancakes in a
  preheated oiled pan, 1–2 minutes per side". No oven is needed for
  pancakes — the misleading wording removed;
- **"Warm through" → explicit actions** (41 steps with ru/en mirrors):
  soups (7) — "Simmer for another 3–5 minutes in a pot over low heat";
  the chicken soup — "Simmer everything together in the pot for
  another 5 minutes"; the beef stroganoff — "Combine everything in the
  pan… simmer for 5 minutes"; the navy-style pasta — "Add the pasta to
  the pan with the mince…"; the pastas (14) — "Sauté the base in a
  pan… simmer for 3–5 minutes" and "Add the pasta to the pan with the
  sauce… stir over medium heat"; the creamy pasta with chicken — "let
  the sauce simmer in the pan"; the tofu — "cook in the pan for
  2 minutes, stirring";
- the en-steps synchronized (heat → fry/simmer/toss with the
  equipment);
- the generator (`scripts/gen/*`) synchronized with the new text so
  that regeneration does not bring "прогрейте" back; the `count`
  metadata aligned with the actual number of recipes (554, previously
  — the outdated 541);
- `equipment.dart`: the comment about the oven dishes brought in line
  with the database's facts — 102 oven dishes, exactly two big ones
  (cookies, charlotte), the filter does indeed trigger;
- tests: the guard "no „прогрейте“ in the database" extended from the
  breakfasts to the whole database + a new guard "every step with
  „выпек“ names a pan".

### 0.6.4 — 2026-10-29

Kitchen equipment: onboarding asks which equipment is present (an
oven, a blender, a toaster) and the planner picks dishes to match it.
Dishes without the needed equipment do not vanish: if a reasonable
substitution exists — they are offered with a "what to substitute it
with" mark (oven → stovetop, blender → masher, toaster → a dry pan);
only big oven dishes (4+ servings) are excluded — they cannot be made
without an oven. DB schema — v10 (`user_profile.equipment`). Along the
way, the misleading "прогрейте" wording in the porridges was fixed
(the owner's report: the porridge has just been cooked and is hot).

### Added

- **The onboarding step "What kitchen equipment do you have?"**:
  everything is checked by default — the user unchecks what is
  missing; "Skip" = "everything is present". Further configuration —
  Profile → "Kitchen equipment".
- **Deriving the requirements from recipe steps**
  (`lib/ai/equipment.dart`, runtime, no database regeneration):
  "духовк*"/"запек*" → oven, "блендер*", "тостер*". The traps are
  accounted for: "bake the pancakes" is pan-frying, the equipment is
  not derived from titles.
- **Substitution rules**: a replaceable absence — the dish stays in
  the plan with a soft scoring penalty (−12) and a "substitution:
  oven → stovetop" mark in the dish list and a card in the recipe
  details; an oven for a 4+ serving dish — a hard filter with a human
  reason in the report ("no equipment: oven — the dish is big, not
  subject to substitution").
- **The DB v10 migration**: `user_profile.equipment` (a JSON array,
  nullable). null = "unknown/everything present" — profiles older
  than v0.6.4 work unchanged; an explicit empty list = "no equipment".
- **Backup formatVersion 2**: the export writes full rows, so the
  equipment column lands in the copy automatically; the old app
  cleanly rejects the new file (newerVersion), the new one reads old
  copies too.

### Fixed

- For the porridges (r0542, r0544–r0547) "Add … and warm through for
  N minutes" was replaced with "…stir and simmer for another
  N minutes" — the porridge is already hot, "warm through" was
  misleading. The soups/sauces untouched: there "warm through" after
  combining the components is a correct culinary term.

### 0.6.3 — 2026-10-29

Data export/import — an offline replacement for a cloud backup: one
JSON file the user transfers themselves (a messenger, Drive, the
downloads folder). DB schema — unchanged (v9); tests 467 → 485. The
previously scheduled "Price historians" (Kroger/Open Prices in
History) were taken off the agenda — instead, by the owner's decision,
data transfer was built.

### Added

- **Backup export**: Settings → "Data" → "Export data". The
  `formatVersion: 1` envelope contains the "raw" SQLite rows:
  products (with the price/currency), the nutrition profile (the
  diets, the dislikes, the therapeutic tables), the saved menu plans
  with shopping lists (recipe snapshots — the plans are
  self-sufficient), the offline barcode cache, and the non-secret
  settings (the theme, the language, the reminders, the price
  source's store). The `smart_fridge_backup_YYYYMMDD_HHMM.json` file
  goes to system sharing (Share Plus) — the user chooses the
  destination themselves.
- **Backup import**: Settings → "Data" → "Import data". A .json is
  picked via the system picker (SAF — no storage permissions); the
  envelope and required-column validation — BEFORE wiping the current
  data; the replacement — a single SQLite transaction that respects
  the foreign keys (planned_meals/shopping_items → meal_plans), the
  row identifiers preserved. After the import: the settings applied,
  a refresh of the fridge/profile/plan history, the reminders
  rescheduled.

### Security

- **Secrets do not get into the backup (KEYS-1)**: the Kroger client
  id/secret and the Wegmans key remain only in secure storage — they
  have no place in a plaintext JSON; after an import on a new device
  they are entered anew. The allowlist of settings keys in
  `SettingsController` rules out secret transfer even with a forged
  file.
- **Rejection scenarios before the wipe**: a foreign file, an array
  instead of an object, a `formatVersion` from the future, rows
  without the required columns — the import is rejected with a clear
  message, the current data untouched.

### Technical

- New dependencies: `file_picker` 13.3.0 (file picking),
  `share_plus` 13.3.1 (system sharing), `path_provider`
  (transitive) — APK sizes almost unchanged.
- `BackupService` (`lib/data/backup_service.dart`) — the core with no
  UI; `DataSection` (`lib/ui/settings/data_section.dart`) — the
  settings section; 18 new tests (`test/data/backup_test.dart`,
  `test/state/settings_backup_test.dart`).

### Which APK to download
- `SmartFridge-0.6.6-arm64-v8a.apk` — most phones (2016+)
- `SmartFridge-0.6.6-armeabi-v7a.apk` — older devices
- `SmartFridge-0.6.6-x86_64.apk` — emulators and PCs

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.6.2...v0.6.6
