# Changelog

[Русский](CHANGELOG.ru.md) | English

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versions follow [SemVer](https://semver.org/). Development proceeds in stages
per the technical specification: each step = a separate version and a separate
DB schema migration.

## [0.6.11] — 2026-11-01

Owner directive: "the potato salad doesn't say the potatoes need to be boiled.
inaccuracies like this must be fixed" — an audit of the steps across the whole
database and a fix via the generator (161 recipes out of 554; composition,
calories/macros and flags untouched — the plans' calorie totals are unchanged).

### Fixed: recipe steps name specific operations

- salads (34): instead of "Boil the add-in if required" — prep steps matched to
  the actual composition, with times ("Boil the potatoes… 20–25 minutes",
  hard-boiled eggs, boiling the chicken, the legumes; shrimp 3–4 minutes);
  cutting now happens AFTER boiling; the dressing follows the composition
  (mayonnaise for the potato ones, sour cream for the beetroot ones, oil for
  the rest); the cheese gets cut for the cheese add-in;
- snacks (14): "Prepare the ingredients" replaced step by step — the toast is
  toasted, the avocado is mashed, the eggs are boiled, the hummus is whipped
  from cooked chickpeas, the chocolate is melted, the cream is whipped;
- soups (17): split peas (2–3 hours of soaking + 40–50 minutes of boiling
  instead of an unrealistic "20–25 minutes"), beans (overnight or canned),
  lentils and buckwheat now named; in the beef soups the add-in is no longer
  anonymous (beetroot, pearl barley with an honest 25–30 minutes, noodles
  5–7 minutes); "Serve the borscht and shchi with sour cream" is printed only
  for borscht and shchi; in "meatballs + vermicelli" the vermicelli no longer
  disappears; the millet is named in the pollock fish soup; the shrimp in the
  Thai soup boil for 3–4 minutes, not 10–12;
- main dishes: "Cut the chickpeas into portions" and "Cut the shrimp into
  portions" replaced with proper prep (chickpeas — cooked/canned); stewed
  chickpeas are boiled and then stewed for 10–15 minutes; realistic timings
  per protein (shrimp are fried 3–4, baked 12–15, stewed 5–6 minutes; fish is
  baked 20–25, stewed 15–20) with `minutes` recomputed (101 recipes);
- pasta (14 + "Pasta in cream sauce with chicken"): the sauce is no longer
  "sauté the base… add the liquid ingredients" — every sauce gets its own
  steps; the carbonara comes off the heat before the egg-and-cheese mixture;
  the lentils are boiled; the lost pasta-boiling step is back in the creamy
  chicken pasta;
- breakfast toasts (5): each toast has its own topping; the egg in the avocado
  toast is boiled;
- "Stuffed zucchini": the rice is half-cooked (as in the stuffed peppers).

### Infrastructure

- generator: a new validator, `validate_cooking_coverage` — grains/legumes
  must be mentioned in the steps (potato/beetroot/egg/shrimp/chicken — in
  salads and snacks), making regression impossible;
- a typo in the asset note ("Панtry" → "Pantry"), generated_at → 2026-11-01;
- consistent with the equipment-test invariants: oven detection is still 102
  recipes (the beetroot prep contains no "запек" word), the big-oven dishes
  are exactly two (r0536, r0539), the word "прогрейте" ("warm through") is
  absent from the database (pasta uses "подогрейте"), the r0102 toast control
  catches the toaster.

## [0.6.10] — 2026-11-01

Owner directive: "a configurable composition in the profile" — a continuation
of the multi-course meals of v0.6.9: the lunch and dinner course template is
no longer hardcoded; the user decides which dishes a meal is assembled from.

### Added: meal composition is configurable in the profile

- a new profile screen section, "Meal composition": for lunch and dinner,
  filter chips "First course", "Salad", "Dessert" plus a locked "Main course"
  chip (it always closes the meal — it takes the rest of the calorie budget
  and tops up with servings; without it the composition cannot hold the slot
  target) and a "Reset to default" button;
- the course type is `MealCourseType` (`calorie_target.dart`):
  first/salad/dessert; slot-target shares and thresholds live in
  `courseParams`, the default sets in `defaultCourseSides`; assembling the
  template from the profile is `compositionTemplate` (a test pins the match
  with the v0.6.9 reference `composedCourses`);
- the semantics of the setting: null — "never configured" (the v0.6.9
  template); a slot missing from the map — the default template; an EMPTY set
  for a slot — a single-dish meal (composition off, serving top-up from
  v0.6.8); "dinner with all courses" adds the first course and dessert
  (dessert — still behind the `kDessertMinSlotKcal` threshold of 950 kcal);
- storage: the `user_profile.meal_composition` column (DB schema v12, additive
  migration), JSON `{"v":1,"slots":{"lunch":[…],"dinner":[…]}}`; reading is
  resilient to corrupted values (unknown slots/courses are dropped, garbage
  reads as null — same as allergens and equipment).

### Compatibility

- profiles from before v0.6.10 (a NULL column) keep working on the v0.6.9
  template — the behavior does not change; breakfast and snack are still
  assembled from a single dish with serving top-up (the pool there is
  single-category, no composition is assembled for them).

## [0.6.9] — 2026-10-31

Owner directive: "can a single meal, instead of increasing the number of
servings of one dish, simply include several dishes — e.g. a first course, a
main, a dessert, a salad, etc.?"

### Added: multi-course meals

- lunch and dinner with a slot target ≥ 550 kcal (`kComposeMinSlotKcal`) are
  assembled from SEVERAL dishes according to course templates
  (`composedCourses`): lunch — a first course (soup) + a main (main
  dish/side) + a salad, with a target ≥ 950 kcal a dessert is added; dinner —
  a main + a salad;
- side courses are picked to their own shares of the target and are always
  cooked as exactly one serving — variety instead of "×2 salads"; a course is
  skipped when its target is < 100 kcal, the pool is empty after the filters,
  or the meal is too small for the course (`MealCourse.minSlotKcal` on the
  dessert);
- the "main" is the only mandatory course: it takes the entire remaining
  target after the side dishes' fact and tops up the shortfall with servings
  (v0.6.8); a half-share reserve of the "main" keeps the side courses from
  eating into its part;
- the serving order is pinned (`courseServingRank`): first course → main →
  salad → dessert;
- every dish of a meal is a standalone `planned_meals` row with a shared
  `slot_order`: the DB schema did not change; shopping, stock deduction and
  marks are counted dish by dish (the next course sees what is left of the
  fridge after the previous ones and is penalized for overlapping "families"
  with them);
- actual numbers (real database, empty fridge, seed 1): with a target of
  2000 kcal/day — a 3-dish lunch, day median 2009; with 2750 — a 4-dish lunch
  (with soup and dessert), median 2768; with 1200 — slots below the threshold
  stay single, median 1197;
- breakfast and snack have no template: a single dish with serving top-up
  (porridge ×2 is the natural format);
- the fallback is preserved: a low target, a thin pool (narrow therapeutic
  tables), a slot without a template — the previous "one dish × servings"
  scheme;
- the "My menu" UI: the dishes of one meal are grouped under a common slot
  header ("Lunch · 1098 kcal") with dish rows and no repeated slot label;
  servings/marks "urgent"/"substitution"/"contains" live on the dish rows;
- tests: 549 → 560 (course templates, lunch/dinner composition, serving
  order, one serving for the side courses, the composition's calories against
  the slot target, single slots at a low calorie target); the rice-demand
  test (AI-5) moved to scaled grams — in multi-course meals a dish is planned
  not in the recipe's "native" servings.

## [0.6.8] — 2026-10-31

Two owner directives: (1) "the app generates a diet with a calorie shortfall —
on some days as much as 3× (2750 kcal selected, it generated 810)"; (2) "not
every ingredient is convenient to measure by weight — teaspoons/tablespoons
are needed (salt, sugar), pieces (eggs), wedges, cloves; keep grams for
precision — e.g. 'sugar: 2 teaspoons / x g'"; English gets its own
established household names.

### Fixed: the plan's calorie shortfall

- the cause: the plan took exactly ONE serving per slot (`PlannedMeal.kcal =
  recipe.kcal`), and scoring could not pull light dishes up to the target;
  the database's breakfast median is 403 kcal, the snack's — 216: with a
  target of 2750 the day systematically fell to a third of the target;
- serving top-up (`PlannedMeal.servings`, v0.6.8): the number of servings is
  fitted to the slot's calorie target (`plannedServingsFor`, ceiling
  `kMaxPlannedServings = 3`); the calorie-density penalty is counted on the
  TOTAL of the servings — dense dishes win against overly light ones;
- the semantics invariant: calories/macros are PER SERVING (× servings),
  ingredients are FOR THE WHOLE RECIPE (× servings / recipe.servings); mixing
  them up would give a calorie total exactly halved (caught by a smoke run
  before the commit);
- actual numbers after the fix (real database, empty fridge, 4 meal schemes ×
  10 seeds × 7 days): the median deviation of a day from the target
  −0.1…+0.9%, the 95th percentile −9.2%, the worst day −32% (the end of the
  week, the variety anti-repetition — honestly surfaced as a > 15% warning);
- everything that consumes servings is scaled: the day's calories/macros, the
  shopping list (the demand from the planned meals), the stock deduction
  during picking, the "buy ≈N g more" deficits;
- DB schema v11: `planned_meals.servings INTEGER NOT NULL DEFAULT 1` — saved
  plans from before v0.6.8 read as one serving, as before;
- UI: "Lunch · 1056 kcal · ×2 servings" on the meal card; a recipe card opened
  from the plan renders at plan scale (chips, calories/macros, ingredients,
  "Cooked").

### Added: household measures for ingredients

- `lib/core/household_measures.dart`: a table for 58 database keys (96 in
  total) — salt/spices by pinches and spoons, sugar by spoons and by cup,
  eggs by piece, garlic by clove, lemon by wedge, bread by slice, herbs by
  bunch, cottage cheese/tofu by pack, berries by the handful, grains by the
  cup, etc.; for the remaining keys (meat, fish, cheeses) — grams only;
  weighing is what they are due anyway;
- the line format: "2 teaspoons / 12 g" — a household measure plus exact
  grams; fractions are culinary (¼ ⅓ ½ ⅔ ¾); countables go in halves and
  wholes, whole ones from three pieces up; tails round to a whole ("5 g of
  salt" → "1 teaspoon"); below half a spoon/piece — honest grams;
- RU inflections (1 чайная ложка / 2 чайные ложки / 5 чайных ложек; fractions
  take the genitive singular: "½ стакана", "1½ столовой ложки"); EN uses the
  established household measures: teaspoon/tablespoon/cup, clove, slice,
  pinch, bunch, wedge — and instead of the faceless "piece", the product noun
  ("2 eggs", "1 onion", "8 leaves");
- the hint "Household measures are approximate — for precision, go by the
  grams" under the ingredient list; l10n: `recipeHouseholdNote`,
  `menuPlannedServings` — ru and en;
- "Cooked" scales the deduction to the planned servings
  (`DeductionPlan.build(gramsScale: …)`); countable items are still one at a
  time, with user correction.

### Tests

- household measures (18): measure picking and thresholds, RU/EN forms and
  inflections, fractions, the fallback to grams, the table keys covered
  against the real database (a typo in a key = a dead measure);
- planner servings: `plannedServingsFor` (ceiling/floor), the macro scaling
  against grams, the regression "2750 → no lower than 70% of the target,
  median ±10%" on the real database, a stub "a light recipe tops up to the
  slot target";
- DAO: the servings roundtrip, a row's kcal = the servings total, a row
  without servings (an old-version record) reads as 1;
- migration v10 → v11: DEFAULT 1 on old rows; a written servings value
  survives reading;
- deduction: gramsScale multiplies the weight demand; countable items are not
  touched.

## [0.6.7] — 2026-10-31

Grill and steamer join the equipment list + a review of "is everything
replaceable by a pot and a pan". The owner's directive after the question
"what other equipment is used in the recipes?": (1) analyze whether every
recipe with specific equipment can be cooked on a standard pot and pan —
the explicitly unrealizable ones are excluded; (2) grill and steamer go into
the enum, but only as a hint — their absence is always solvable.

### Database review (scan of 2026-10-31, 554 recipes)

- honestly replaceable by pot/pan: all the oven dishes for 1–2 servings
  (cutlets are pan-fried, "in a baking dish" — stewed under a lid, baked
  fruit — gently stewed), all 11 blender recipes (a masher/a sieve), all
  6 toasts (the steps themselves mention a dry pan), all 20 grill and all
  41 steamed recipes (a frying pan / a pot with a lid and water);
- exactly two non-replaceable recipes — "Oat cookies with banana" (4
  servings) and "Apple charlotte" (6): dough is not cooked on a stovetop.
  They were already excluded by the `kOvenBigServings = 4` threshold — the
  rule is confirmed by the review and left unchanged.

### Added

- **grill and steamer in the enum** (`KitchenEquipment.grill/steamer`):
  chips in onboarding, the profile and the "Kitchen equipment" screen
  (5 instead of 3); the step-extraction keys — "грил*" (without the soft
  sign: the database has "на грилЕ" — the key "гриль" would not match a
  single recipe) and "пароварк*" / "на пару" with a lookahead guard against
  "на пару минут" ("for a couple of minutes" — a time, not cooking; no such
  phrases in the database); always replaceable — a "what to use instead"
  hint, the dish is never excluded;
- **the equipment list migration** (format v1 → v2): v0.6.4–0.6.6 wrote a
  bare key array into `user_profile.equipment` — grill/steamer chips did not
  exist back then, their absence did not express a choice, so when reading
  the array both are added conservatively (the shellfish precedent, LEG-2);
  an empty array is left untouched ("nothing selected" — a deliberate
  choice). From v0.6.7 an object is written: `{"v":2,"owned":[…]}` —
  unticked items survive a restart, the migration does not fire twice;
- l10n: `equipmentGrill`/`equipmentSteamer`, `equipmentSubstGrillShort`
  (a frying pan) / `equipmentSubstSteamerShort` (a pot with a lid) — ru
  and en.

### Tests

- extraction: "обжарьте на гриле" → grill, "готовьте на пару" /
  "в пароварке" → steamer, "на пару минут" → nothing (the lookahead),
  "на пару 20 минут" → steamer;
- gaps: grill/steamer are always replaceable (servings 8 does not block);
- the control recipes r0144 (grill), r0272 (steam), r0330 (oven+steamer);
  database invariants: 20 grill and 41 steamed;
- migration: a v1 array gains +grill/+steamer, an empty one is untouched, a
  v2 object reads as is, null stays null.

Previous changes (cumulative since 0.6.3) — in the v0.6.6 release
description: releases 0.6.3–0.6.5 were not built (the tag chain broke off
at v0.6.2).

## [0.6.6] — 2026-10-30

Equipment access repair: the owner's report "can't change the equipment in
the app — there's no tab". The equipment editor has existed since v0.6.4,
but it lived at the very bottom of the long "Nutrition profile" screen
(after the calories, macros, diets, allergens, Pevzner therapeutic diet
tables and disliked foods) and could not be found.

- **Settings → "Kitchen equipment"** — a separate tile in the "Nutrition
  profile" section: the subtitle shows the current list (or "All equipment
  available" for profiles from before v0.6.4, "Nothing selected —
  substitutions apply" for an empty one); a tap opens a compact screen with
  the same chips; only the `equipment` field is saved, the rest of the
  profile fields are untouched.
- **kAppVersion 0.6.4 → 0.6.5** (the hotfix ea77de7): the v0.6.5 release
  commit bumped the version in pubspec but not the constant — VER-1 kept
  CI red for three runs, the built v0.6.5 showed "0.6.4" in the app.

## [0.6.5] — 2026-10-29

Step clarity: the equipment is named explicitly ("on what" and "how"). A
continuation of the owner's reports to v0.6.4: (1) the pancake step "Bake
small pancakes…" named no equipment and read as "oven only" — in fact it is
pan-frying; (2) "warm through" in soups/pastas/sauces was as unclear as it
had been in porridges — nothing said what to heat, on what, and how.

### Fixed

- **Pancakes (r0001)**: "Bake…" → "Fry the small pancakes in a heated,
  oiled frying pan, 1–2 minutes per side". No oven is needed for pancakes —
  the misleading wording is gone;
- **"Warm through" → explicit actions** (41 steps with ru/en mirrors):
  soups (7) — "Simmer for another 3–5 minutes in a pot over low heat"; the
  chicken soup — "Simmer everything together in the pot for another
  5 minutes"; beef stroganoff — "Combine everything in the pan… simmer for
  5 minutes"; navy-style pasta — "Add the pasta to the pan with the ground
  meat…"; pastas (14) — "Sauté the base in a pan… simmer for 3–5 minutes"
  and "Add the pasta to the pan with the sauce… stir over medium heat";
  the creamy chicken pasta — "let the sauce gently simmer in the pan";
  tofu — "cook in a pan for 2 minutes, stirring";
- the en steps are synchronized (heat → fry/simmer/toss, with the
  equipment);
- the generator (`scripts/gen/*`) is synchronized with the new wording so
  that regeneration cannot bring "прогрейте" back; the `count` metadata is
  aligned with the actual number of recipes (554, formerly a stale 541);
- `equipment.dart`: the comment about oven dishes is aligned with the
  database reality — 102 oven dishes, exactly two big ones (the cookies,
  the charlotte), the filter does actually fire;
- tests: the "no 'прогрейте' in the database" guard extended from
  breakfasts to the whole database + a new guard "every step with 'выпек'
  names a pan".

## [0.6.4] — 2026-10-29

Kitchen equipment: onboarding asks what equipment you have (an oven, a
blender, a toaster), and the planner picks dishes to match. Dishes without
the required equipment do not vanish: if a reasonable substitution exists,
they are offered with a "what to use instead" hint (oven → stovetop,
blender → masher, toaster → dry frying pan); only the big oven dishes
(4+ servings) are excluded — there is no way to cook them without an oven.
DB schema — v10 (`user_profile.equipment`). Along the way, the misleading
"warm through" wording in porridges was fixed (the owner's report: the
porridge has just been cooked and is hot).

### Added

- **the onboarding step "What kitchen equipment do you have?"**:
  everything is selected by default — the user unticks what is missing;
  "Skip" = "everything is there". For later tuning: Profile → "Kitchen
  equipment".
- **requirement extraction from recipe steps** (`lib/ai/equipment.dart`,
  runtime, no database regeneration): "духовк*"/"запек*" → oven,
  "блендер*", "тостер*". The traps are handled: "bake the pancakes" is
  pan-frying; equipment is not derived from dish titles.
- **substitution rules**: a replaceable absence — the dish stays in the
  plan with a soft scoring penalty (−12) and a "substitution: oven →
  stovetop" mark in the dish list and on the card in the recipe details;
  an oven for a 4+ serving dish — a hard filter with a human-readable
  reason in the report ("no equipment: oven — the dish is large and cannot
  be substituted").
- **the DB migration v10**: `user_profile.equipment` (a JSON array,
  nullable). null = "unknown/everything available" — profiles from before
  v0.6.4 work without changes; an explicit empty list = "no equipment".
- **the backup formatVersion 2**: the export writes full rows, so the
  equipment column lands in the copy automatically; the old app cleanly
  rejects the new file (newerVersion), the new app reads older copies too.

### Fixed

- for the porridges (r0542, r0544–r0547), "Add … and warm through for N
  minutes" was replaced with "…stir and simmer for another N minutes" — the
  porridge is already hot, "warm through" was misleading. Soups/sauces are
  untouched: there, "warm through" after combining the components is a
  correct culinary term.
## [0.6.3] — 2026-10-29

Data export/import — an offline replacement for the cloud backup: a single
JSON file the user moves themselves (a messenger, a cloud drive, the
downloads folder). DB schema — unchanged (v9); tests 467 → 485. The
previously planned "price historians" (Kroger/Open Prices in History) are
off the agenda — replaced, by the owner's decision, with data portability.

### Added

- **backup export**: Settings → "Data" → "Export data". The
  `formatVersion: 1` envelope carries raw SQLite rows: products (with
  price/currency), the nutrition profile (diets, dislikes, therapeutic
  tables), saved menu plans with their shopping lists (recipe snapshots —
  the plans are self-sufficient), the offline barcode cache, and the
  non-secret settings (theme, language, reminders, the price source's
  store). The `smart_fridge_backup_YYYYMMDD_HHMM.json` file goes to the
  system share sheet (Share Plus) — the user picks the destination.
- **backup import**: Settings → "Data" → "Import data". A .json is picked
  via the system picker (SAF — no storage permissions); the envelope and
  the required columns are validated BEFORE erasing the current data; the
  replacement is a single SQLite transaction with foreign keys respected
  (planned_meals/shopping_items → meal_plans); row identifiers are
  preserved. After the import: settings applied, the fridge/profile/plan
  history refreshed, reminders rescheduled.

### Security

- **no secrets in the backup (KEYS-1)**: the Kroger client id/secret and
  the Wegmans key stay in secure storage only — they have no place in a
  plain JSON; after an import on a new device they are entered again. The
  settings-key allowlist in `SettingsController` rules out secret transfer
  even with a tampered file.
- **failure scenarios before the wipe**: a foreign file, an array instead
  of an object, a `formatVersion` from the future, rows without the
  required columns — the import is rejected with a clear message, the
  current data is untouched.

### Technical

- new dependencies: `file_picker` 13.3.0 (file picking), `share_plus`
  13.3.1 (system sharing), `path_provider` (transitive) — the APK sizes
  barely change.
- `BackupService` (`lib/data/backup_service.dart`) — the core, no UI;
  `DataSection` (`lib/ui/settings/data_section.dart`) — the settings
  section; 18 new tests (`test/data/backup_test.dart`,
  `test/state/settings_backup_test.dart`).

## [0.6.2] — 2026-10-28

Wave 3 of the external audit (38 P4) + the users' main request: Russian OCR
(OCR-1 — closed for real, not as a known limitation). DB schema — unchanged
(v9); tests 425 → 460+.

### Added

- **Russian receipt OCR (OCR-1)**: ML Kit Text Recognition v2 supports only
  latin/chinese/devanagari/japanese/korean — Cyrillic is not on the list
  (the Russian support from Translation/Language ID does not extend to
  OCR). The second engine is **Tesseract** with the `tessdata_fast rus`
  model (3.7 MB, Apache-2.0, on-device): `AutoOcrEngine` tries Tesseract
  first (Cyrillic in the text → the result is taken immediately), with the
  ML Kit latin as the fallback for Latin script; quality is compared by the
  number of items the receipt parser recognizes. Enabled through the
  receipt screen, no settings; the actual APK growth: arm64 39.0 → 48.8 MB,
  armv7 31.1 → 38.8 MB, x86_64 42.0 → 52.1 MB (the Tesseract native
  libraries + the model).
- **receipt currency (SCAN-2)**: ₽/руб/р., $/usd, €/eur/евро, ₸/тенге,
  £/gbp are recognized in the receipt text (word boundaries: "рубашка"
  (shirt) does not yield RUB, "евросеть" does not yield EUR); the currency
  reaches the products from receipts.
- **whole prices without kopecks (SCAN-4)**: "МОЛОКО 89" (milk) is
  recognized as a price of 89; 1 digit and 4+ digits (article numbers) are
  not taken for a price.
- **plan history pagination (DATA-5)**: `PlanDao.listPlans(offset:)` —
  plans beyond the first 30 are no longer "in the database but
  unreachable".
- **the QR collector (SHARE-4)**: page intake moved into
  `QrChunkCollector` — a new transmission with the same number of pages no
  longer "sticks" to the slots of a broken one (the same page with
  different content restarts the collection), a shortfall resets on a 45 s
  timeout.
- **the test counter in CI (TEST-3)**: a `test_count` artifact — CI
  publishes the actual number of tests; README no longer stores an
  unverifiable number.
- **positive attestations (LEG-7)**: the "user's own key" scheme for
  Kroger/Wegmans matches the terms of their developer programs; LEG-10: a
  note on checking the "Умный Холодильник" ("Smart Fridge") trademark upon
  commercialization (README).

### Fixed

- **planner**: the jitter is deterministic per the "dish × slot × seed"
  tuple (FNV-1a) — it used to depend on the candidate traversal order
  (AI-6); `LocalLlmPlanner` is a live link in the planner chain in
  main.dart, not a dead skeleton (AI-8); "I don't like salt" no longer
  excludes beans — the comparison is by tokens, not by substring (AI-10);
  has_fish=false for 32 crustacean/mollusk recipes (shrimp/squid are not
  fish; the generator fixed in sync) (REC-4); the "no dead dictionary
  keys" invariant test — 7 "unused" keys actually live in the barcode
  categorization (REC-5).
- **data**: lazy DB open under a Future lock — the double open at startup
  is no longer a race (DATA-3); `ProfileDao.save` itself preserves the
  created_at of the existing row (DATA-4).
- **network/price sources**: values that reach the URL PATH (the OFF
  barcode, the Pyaterochka SAP code, the Wegmans store/sku) are validated
  as digits (NET-4); `throwNetwork` distinguishes network from
  unexpected→unknown instead of a dead identical branch (NET-5); Wegmans
  `wasPrice/promoPrice` → oldPrice — discounts show as "was/now" (NET-8);
  Aldi's "1.199,00 €" is no longer 1.199 € — the German thousands format
  (NET-9).
- **receipts**: "0 х Молоко" ("0 × Milk") yields no zero-count items
  (SCAN-3).
- **QR/sharing**: a "n" header contradicting the fact = a broken
  transmission (SHARE-3); a corrupted date is no longer "today" — the item
  is dropped and counted in `invalidCount` (SHARE-2); manual navigation
  turns off the QR auto-scroll (UI-14).
- **UI/accessibility**: the "g" unit in shopping comes from the ARB
  (UI-10); the calorie field's range = the slider's range 1200–3500
  (UI-11); the manual-entry dialog's controller is disposed (UI-12);
  unticking the last push-days chip explains the refusal instead of
  staying silent (UI-13); TalkBack "ate"/"delete" actions on the fridge
  cards (UI-15); the Wegmans key is masked (SEC-3).
- **reminders**: `granted ?? true` → `?? false` — a platform null is not a
  permission (NOTIF-5); dates in pushes are localized —
  `initializeDateFormatting('ru')` at startup, the ISO fallback look is no
  longer permanent (ST-3); `refresh()` with unchanged inputs no longer
  performs a full push resync — a fingerprint of products/settings/locale/
  day (ST-6).
- **infra**: gradle 4G/1G instead of 8G/4G, which did not fit the runners
  (PLAT-5); SECURITY.md stopped hardcoding the version; poll_gh_runs.py
  takes the token from GH_TOKEN, not from the remote URL (INFRA-7); the
  adaptive icon (PLAT-3) and UA OFF with kAppVersion (PLAT-4) were closed
  in waves 1–2 — noted.

### Technical

- `flutter_tesseract_ocr` 0.4.31 (BSD-3) + tesseract4android (Apache-2.0)
  + tessdata_fast rus (Apache-2.0) — NOTICE extended, the transitive
  licenses listed (LEG-8).
- the DB schema did not change (v9); the receipt parser's public API is
  extended (`parseReceiptDetailed`), `parseReceipt` preserved.

## [0.6.1] — 2026-10-28

Wave 2 of the external audit (40 P3 in clusters) + the app's branded icon.
394 → 425+ tests. DB schema v8 → v9 (the price currency).

### Added

- **the app icon** — instead of the stock Flutter one: a white fridge with
  groceries and a "№5" sticker on a green gradient, the social-preview
  design; Android legacy mipmaps + adaptive (anydpi-v26, a gradient
  background, a foreground of 108–432 dp), an iOS appiconset with 15 sizes.
- **the Mercadona index build progress (UI-8)**: "N of 152" and a "Stop"
  button in the price form; what has already been downloaded is kept
  (NET-7).
- **the reset of the anonymous Pyaterochka identifier (SEC-4)** — a button
  in the price source settings.
- **honest source labeling (LEG-5/6)**: Pyaterochka/Mercadona/Aldi are
  marked "unofficial source" in the picker.
- **the disclaimer (LEG-4)**: "does not replace consulting a doctor /
  reading the label" — in onboarding (the allergies/diets step) and in the
  profile help.
- **the price currency on the card (UI-6)**: a `currency` column in SQLite
  (schema v9); the fridge card shows ₽/$/€ per the source.
- **the iOS usage descriptions localized (PLAT-1)**: en.lproj/ru.lproj
  InfoPlist.strings for the App Store review.
- **the recipe database generators in the repo (INFRA-2)**:
  gen_recipes.py, pevzner_coverage.py, enrich_recipe_diet_flags.py, gen/ —
  the database is reproducible from the repository.
- **the version check (VER-1)**: scripts/check_version.py compares
  kAppVersion with pubspec; a CI step fails on a mismatch.

### Fixed

- **planner**: side garnishes are reachable at lunch/dinner (AI-2); soups
  are no longer squeezed out of lunch by the calories — the penalty for
  soups/salads in the main slots is ×0.3 (AI-3); expired products no longer
  "close" ingredients + a warning (AI-4); the shopping list honestly counts
  the deficit accumulated across days, without double subtraction (AI-5);
  the allergen derivations are complete at runtime — soy sauce yields both
  soy AND wheat, mayonnaise — eggs (AI-9).
- **recipe data**: "Banana with chocolate" is no longer "vegan" with milk
  in it (REC-2); gluten_free removed from 28 oat and 5 soy-sauce recipes
  (REC-3); 2 mayonnaise salads taken off vegan — all the flags are now
  consistent with the allergens (an invariant test).
- **network**: a timeout cuts off a hung request (closing the client,
  NET-2) in all seven services; the Wegmans key goes into the
  Ocp-Apim-Subscription-Key header instead of the query string (SEC-2, the
  test inverted); the Mercadona build is not all-or-nothing — a partial
  cache every 10 categories, a 60 s budget, one category's failure does not
  invalidate the others (NET-7); the Kroger/Wegmans secrets in
  flutter_secure_storage with migration from prefs (KEYS-1).
- **reminders**: sync serialization under a Future lock (NOTIF-3); a
  fingerprint diff — editing a product without alarm changes does not
  re-fire zonedSchedule (NOTIF-4); a fake scheduler + 8 tests (NOTIF-6).
- **QR intake**: validation of a foreign payload — quantity/macros/name/
  barcode are clamped as in the manual form; 1e999 and giant names do not
  reach the database (SHARE-1, hostile tests SHARE-5).
- **receipts**: stop words by word boundaries — "Картофель" (potatoes),
  "Пакетик чая" (a tea bag), "Cashews", "Cardamom" are no longer discarded
  by service stems (SCAN-1); the categorizer understands EN receipts
  (OCR).
- **UI/l10n**: IndexedStack — the tabs keep their scroll/search/state
  (UI-3); the search mode lives in the controller — no "stale filter"
  (UI-4); the search dialog is cancelable (UI-7); the planner errors and
  the measurement units go through the ARB — an EN user no longer sees
  hardcoded Russian (ST-1/UI-9); the pushes follow the system locale
  (ST-2).

### Technical

- Rule #2: commits only from the repo owner — an identity guard with
  auto-repair in scripts/check_remote.sh; the authors of 5 commits from
  2026-10-28 were mechanically corrected to rvmxl (the content and the
  dates preserved, the v0.6.0 tag re-pointed with a record here —
  INFRA-5).
- Rule #1 (check_remote.sh) — the canonical version carrying both rules.
- ARCHITECTURE.md: the infrastructure rules (INFRA-5, VER-1), the
  generators in the repo. DB schema v9: `products.currency` (ALTER,
  additive).

## [0.6.0] — 2026-10-28

Wave 1 of the external audit (2026-10-28, 91 findings: 13 P2 — fixed,
including the adjacent P3/P4 items touched along the way).

### Fixed

- **a version rollback no longer wrecks the database (DATA-1, P2)**:
  `openDatabase` got `onDowngrade` — when an older APK starts, the schema
  stays at the new version (the migrations are strictly additive) and the
  data is intact; previously sqflite silently deleted the database file.
- **exact alarms without a timezone shift (NOTIF-1, P2)**: the scheduler's
  UTC fallback no longer subtracts `timeZoneOffset` from already-local
  time — alarms used to arrive |offset| hours early/late (10:00 MSK →
  07:00). The conversion is extracted into a pure function with a test.
- **the eternal price spinner (NET-6, P2)**: a TypeError from the malformed
  JSON of the unofficial APIs no longer sends the request into an unhandled
  zone — the price button clears the loading state and shows "price not
  filled in". The parsers of all six sources read the JSON through safe
  `jsonStr`/`jsonNum` instead of `as` casts.
- **the http.Client leak ×7 (NET-1, P2)**: every price service lives on a
  single reused client (the peak of the leak — 153 clients per Mercadona
  index pass).
- **the "Cooked" debug crash (UI-2, P2)**: `Localizations.localeOf` moved
  from `initState` to `didChangeDependencies` — a dependent lookup before
  initState finished gave a FlutterError in debug builds.
- **USE_EXACT_ALARM removed (ALARM-1, P2)**: the Play policy reserves the
  permission for alarm-clock apps; `SCHEDULE_EXACT_ALARM` with a runtime
  exact → inexact fallback (already present) is enough.
- **the default allergen (AI-7, P3)**: a corrupted allergen key in the
  profile is dropped instead of turning into a milk allergy (a sudden loss
  of ~210 recipes without explanation).

### Changed

- **the Pevzner therapeutic diet tables 4/12/13/14 — a gentle
  recalibration (AI-1, P2)**: the bans are aligned with the classic tables
  (boiled beetroot in No. 4, dried bread and moderate pepper in No. 13,
  neutral oil and sour fruits in No. 14, only strong stimulants in No. 12)
  — the degenerate slot pools (3/0/4/1 dishes) are gone; the (table × slot)
  pools are pinned by a matrix in the tests.
- **warnings about degenerate slots**: the planner writes to warnings "only
  N recipes left in slot … — the menu will repeat" when, after the hard
  filters, a slot's pool is smaller than seven dishes (a week's worth).
- **the breakfast pool expanded (REC-1, P2)**: +13 recipes (541 → 554) —
  dairy-free/egg-free/vegan water porridges, tofu scramble, smoothies and
  baked fruit; with milk+eggs there are now ≥ 5 breakfasts instead of one
  (an invariant test pinned).
- **the EU's "Big 14" — now honestly 14 (LEG-2, P2)**: the "mollusks" chip
  is split into "crustaceans" and "mollusks" (24 → 25 allergens); old
  profiles with the `shellfish` chip migrate onto both new ones
  conservatively; deriving `shrimp`/`squid` from the ingredient keys works
  at runtime.
- **receipt OCR — honest labeling (OCR-1, P2)**: ML Kit does not support
  Cyrillic — the receipt screen and README now say outright "Latin script;
  enter Cyrillic items manually".
- **the Mercadona price index moved into SQLite (SCAN-6, P2)**: DB schema
  v8, a `mercadona_index` table; SharedPreferences no longer bloats by
  ≈0.5 MB of XML (startup jank); the old prefs index is imported once and
  deleted.
- **versions in sync (VER-1, P3)**: `kAppVersion` 0.6.0 = pubspec; the Open
  Food Facts UA is built from the constant instead of the eternal "0.4".
- **rights without contradicting the GitHub ToS (LEG-1, P2)**: the README
  "Rights" section reworded (the sources are open for study; forks/PRs —
  per the GitHub ToS; the APK — freeware; the Apache-window history is
  recorded) — the "use/copy/distribute" ban, unenforceable for a public
  repo, is removed.
- **NOTICE extended (NOTICE-1, P3)**: Wegmans, Mercadona, Aldi Süd are
  disclosed on par with the other sources; SECURITY.md — 0.6.0.

### Technical

- the v6 → v8 migration is covered by a test (TEST-1): v0.5.8 data survives
  the upgrade with the products and the profile preserved.
- Mercadona: index persistence to SQLite with a fake ffi database in the
  tests; the legacy prefs import is pinned by a test.
- CI: an actionlint step (insurance against workflow syntax defects; the
  audit's INFRA-1 diagnosis "branches: ain]" did not hold up — git objects
  and run history show a correct `branches: [main]` from the very first
  commit).
- 394 tests (386 + 8 new: the table×slot matrix AI-1, the REC-1 invariant,
  two degenerate-slot warnings, the v6→v8 migration, the Mercadona legacy
  import, two UTC-fallback tests NOTIF-1), analyze with no complaints.

## [0.5.10] — 2026-10-27

### Changed

- **the release APKs are split per architecture** (`--split-per-abi`):
  instead of one universal ~104 MB file there are now three — `arm64-v8a`
  (~39 MB, most phones), `armeabi-v7a` (~31 MB, older devices), `x86_64`
  (~42 MB, emulators and PCs). A phone installs only its own architecture,
  so the download shrinks roughly threefold. The release description
  includes a hint on which file to download. The app itself is unchanged:
  the code, the capabilities and the signing key are the same.

### Technical

- `release.yml`: the build `flutter build apk --release --split-per-abi`,
  a signature check of each of the three APKs, publishing of all three
  `SmartFridge-<version>-<abi>.apk` files to the GitHub Release.

## [0.5.9] — 2026-10-26

### Added

- **therapeutic diets — the Pevzner tables No. 1–15**: the classic system
  of numbered dietary tables added to the nutrition profile as a separate
  section (after the allergies). Each table is a number, a name, the
  conditions it is prescribed for and what it excludes; the "what the
  tables mean" button opens the full reference right on the profile screen.
- **a hard planner filter**: the selected tables work on par with the
  allergies (safety, not scoring) — recipes with forbidden products are
  excluded entirely, and the "why excluded" report gains a reason like
  "table No. 5: champignons". The restrictions combine: a recipe must
  satisfy every selected table; tables 11 (enhanced nutrition) and 15
  (universal) carry no bans in the recipe database.
- **the mechanics — by composition, without regenerating the database**:
  the bans are given by the ingredient keys of the canonical dictionary and
  are checked against the recipe composition at generation time (the
  allergen pattern of v0.5.4/v0.5.7). The lists are calibrated against the
  real database (scripts/pevzner_coverage.py): every table with bans keeps
  between 81 and 457 recipes — enough for the weekly planner; the principle
  is conservative (better to exclude a bit too much). Table 4 is implemented
  in the gentler 4B variant (fresh vegetable salads are excluded; sautéed
  onion and pepper in hot dishes are allowed).
- **DB schema v7**: a `user_profile.medical_diets` column (a JSON array of
  the table1…table15 keys), applied on top of any previous version;
  unknown keys from older versions are safely dropped at read time.

### Notes

- the table is prescribed by a doctor: the selection UI carries a warning
  that the descriptions are reference material and do not replace
  individual medical guidance.
- +19 tests: the catalog (the completeness of No. 1–15, the ban keys exist
  in the database, the pool size of each table pinned by expectations), the
  violation search, the planner filter (including building a weekly plan on
  table 4), the profile round-trip and the dropping of garbage keys.
  386 in total.

## [0.5.8] — 2026-10-26

### Added

- **price sources — Mercadona / Aldi Süd / Wegmans (experimental)**: the
  country list grows from 3 to 6; all the new sources are built into the
  common v0.5.6 contract (`PriceHit`, `pickBestPriceHit`, honest fallbacks)
  — one is selected in settings, and the product form and the card work
  with it identically.
  * **Mercadona (Spain)** — the open tienda.mercadona.es catalog, no keys.
    The catalog has no search endpoint, so the product index (26 top-level
    → 152 first-level categories) is built once right on the device
    (~20–40 s), cached in memory and SharedPreferences, and then answers
    instantly; it refreshes in the background every 3 days. The prices are
    warehouse prices (no store picking), the search is by name.
  * **Aldi Süd (Germany)** — the public api.aldi-sued.de search
    (`/v3/product-search`): shelf prices of the whole chain, no store
    picking, no keys. Akamai blocks VPN and datacenter IPs — on a block the
    price simply is not filled in (the Pyaterochka pattern). No custom
    User-Agent is sent: the API rejects an overridden UA.
  * **Wegmans (USA)** — the official open API (developer.wegmans.io): the
    user obtains a subscription key for free and pastes it into settings
    (stored only on the device), picks a store from a list (~110 stores in
    the US Northeast), the prices are for that concrete store. The search
    is two-step: /products/search → the prices of the first 4 sku.
- fixed the version mismatch in "About" (constants.dart had lagged behind
  pubspec since v0.5.7).

### Technical

- `lib/scan/mercadona_lookup.dart`: a category parser (a recursive walk of
  `categories`/`products`, `price_instructions.unit_price` — the price per
  package, `previous_unit_price` — before the discount), a compact index
  encoding (~7,000 products in SharedPreferences), a build with a 100 ms
  pause between categories, single-flight guaranteeing a single build, a
  3-day TTL with a background refresh (the search answers from the old
  index without waiting for the network).
- `lib/scan/aldi_lookup.dart`: a JSON API parser (prices in whole euro
  cents: `amountRelevant` takes priority over `amount`; `wasPriceDisplay`
  "2,49 €" — the German format into oldPrice; `notForSale` ≠ "not on the
  shelf", `discontinued` — skip), the allowed page limits
  {12,16,24,30,32,48,60}, an error envelope `{"errors":[]}` with HTTP 200
  is treated as "unavailable", not "empty".
- `lib/scan/wegmans_lookup.dart`: api-version=2018-10-18 and the
  subscription key as a query parameter (the official Wegmans.io
  collection); the stores/search/prices parsers tolerate schema drift
  (store/storeNumber, the address as an object or a string); a single
  sku price that fails to load does not invalidate the whole search
  (except 401/403 → auth).
- the DB schema did not change: the `price_source` values are extended
  (`mercadona` / `aldi` / `wegmans`). +28 tests (366 in total): parsers on
  fixtures (Mercadona — a real catalog response, Aldi — a schema from the
  open-source aldiscount, Wegmans — per the official documentation), the
  index build and persistence, the URLs/headers/params (including Aldi's
  missing User-Agent), auth/blocked/network.
## [0.5.7] — 2026-10-26

### Added

- **an extended allergen list: 14 → 24** in the nutrition profile
  (onboarding and "Settings"). Beyond the EU's "Big 14", frequent allergens
  are added per clinical observations (NAOS and others):
  * a high degree: honey and bee products; chocolate, cocoa, coffee; red
    and orange produce (citrus, strawberry, raspberry, cherry, tomatoes,
    carrots, beetroot, pumpkin); mushrooms; spices (garlic, cinnamon,
    pepper); chicken meat and other poultry (incl. turkey); beef;
  * a moderate degree: pork; peaches, apricots, grapes (raisins); rice,
    buckwheat, corn; pepper, potato, peas.
  The hypoallergenic foods (the "low degree" of the classification — green
  apples, zucchini, lamb, etc.) are not included: they are the safe part
  of the list and need no restricting.
- dish exclusion works **by recipe composition, without regenerating the
  database**: derivation over the ingredient keys sets the new marks right
  at load time (honey — 52 recipes, spices — 416, poultry — 125,
  potato/pepper/peas — 154, rice/buckwheat/corn — 111, red and orange
  produce — 199, beef — 47, pork — 20, chocolate — 9, mushrooms — 10).
- labeling holes closed along the way: oat flakes got the gluten mark
  (rye, barley and the wheat groats — semolina, bulgur, couscous — had
  been marked by the generator, but oats had not); soy sauce and tofu got
  the soy mark.
- tests: the "an allergen ingredient must set the mark" invariant extended
  with the new keys; a new test checks the database coverage of each new
  allergen.

### Changed

- the dish-exclusion reason in the planner diagnostics names the new group
  ("allergy: red and orange produce").
- localization: 11 new allergen labels (RU/EN).

## [0.5.6] — 2026-10-26

### Added

- **price sources — Pyaterochka / Kroger / Open Prices (experimental)**.
  The v0.5.5 feature went multi-country: one source is selected in
  settings, and the product form and the fridge card work with it
  identically (the common `PriceHit` contract, a single match picker).
  * **Pyaterochka (Russia)** — as in 0.5.5: search by name, a store SAP
    code, no keys; WAF blocking (VPN) → fallback.
  * **Kroger (USA)** — the official Public API (developer.kroger.com): the
    user creates a free application and pastes Client ID/Client Secret
    (the keys are stored only on the device), a ZIP code → store picking
    from the Locations API list, the prices of that concrete store
    (promos: promo → the current price, regular → the "old" one). The key
    limit is 10,000 requests/day (per user, not shared).
  * **Open Prices (worldwide)** — the open price database of the Open Food
    Facts project: no keys or registration, a query by the scanned
    barcode, the freshest record (for promos — the "old" price). Coverage
    is crowdsourced and uneven.
- the substitution currency: the symbol next to the price field switches
  to the source (₽ / $ / € / …); manual entry — as before, always
  available.
- honest fallbacks kept: no network / a block / empty results / no source
  configured / no barcode (for Open Prices) — the price simply is not
  filled in, with a separate status under the field.

### Technical

- the common sources contract: `lib/scan/price_source.dart` (`PriceHit`,
  `PriceFailReason` — blocked/network/auth, `pickBestPriceHit` — the
  matching against names moved here); `PyaterochkaService` moved onto it,
  `KrogerService` added (client_credentials with an in-memory token cache,
  locations + products) and `OpenPricesService` (barcode → the latest
  prices). The DB schema did not change: the `price_source` values are
  extended (`pyaterochka` / `kroger` / `open_prices` / `manual`).
- settings: a master switch (the same pref key as in 0.5.5) + the source +
  the selected source's configuration; for Kroger — a store-picking dialog
  by ZIP. +20 tests (337 in total): parsers on fixtures (Kroger — per the
  official documentation, Open Prices — a real response for the Coca-Cola
  barcode), the token cache, 401/403, HTML stubs, the request URLs and
  headers.

## [0.5.5] — 2026-10-26

### Added

- **Pyaterochka prices (experimental)** — the second data source after Open
  Food Facts. Enabled in settings: a toggle + a store SAP code (4
  characters, e.g. `35XY`). When a product is added, the price is filled in
  automatically: the search by name goes straight from the device (the
  request to the 5ka.ru catalog goes out from the user's IP — the
  Pyaterochka WAF only lets "home" IPs through; server-side bridges are
  impossible in principle). Below the form, the matched product is shown;
  the price is also visible on the fridge card. Manual price entry is
  always available; the feature is off by default.
- an honest fallback: on a block (a VPN on — Pyaterochka blocks VPN IPs
  too), no network, or empty results, the price simply is not filled in;
  everything else works as before. The price source is saved to the
  database (`pyaterochka` / `manual`) together with the update moment.

### Technical

- the DB migration v5 → v6: the `products.price`, `price_updated_at`,
  `price_source` columns (additions only, the data untouched).
- the new `PyaterochkaService` (`lib/scan/pyaterochka_lookup.dart`): the
  web-front headers (`x-device-id` — an anonymous uuid generated locally;
  `x-app-version`; `x-platform`; `x-tenant-id`), detection of the WAF HTML
  stub and of non-200 as "unavailable", a response parser, and a
  deterministic token-based name match (more popular — ranked higher). The
  tests parse a real catalog response (a fixture captured from a phone,
  Task 14): +14 tests (317 in total).

## [0.5.4] — 2026-10-25

### Added

- **allergies and intolerances brought up to the EU's "Big 14"**: celery,
  mustard, sulfites (vinegar/wine in the composition) and lupin added to
  milk, eggs, fish, mollusks, nuts, peanut, soy, gluten and sesame. The new
  allergens are derived straight from the recipe composition — no database
  regeneration was needed.
- **"disliked foods"** — a new onboarding step, "What do you dislike?", and
  a full section in the profile settings. The threshold logic by share of
  the dish: a product making up 10% of the mass or more makes the dish "not
  this one" — it is excluded from the plan; if the product is merely a
  seasoning (onion in a sauté, garlic in a sauce), the dish stays but is
  honestly marked "contains: onion". An "always exclude" mode — for
  products that are not tolerated at all.
- 36 presets (onion, mushrooms, broccoli, fish, liver, cottage cheese,
  mustard…), groups ("all fish", "citrus") and arbitrary names — they are
  matched against the recipe composition by normalized stem ("зелень"
  (greens) matches both "зелень" and "зелень укропа" (dill greens), but
  "рис" (rice) will not catch "рисовый уксус" (rice vinegar)).
- the "why excluded" reasons are extended with disliked foods.

### Technical

- the DB migration v4 → v5: the `user_profile.dislikes` and
  `planned_meals.minor_dislikes` columns (the marks are saved together with
  the plan snapshot). 16 new unit tests (303 in total).

## [0.5.3] — 2026-10-25

### Fixed

- **a product was not added by the "Save" button** — the bug existed since
  Step 3 itself: the form returned the filled product, but the calling code
  lost it (the form helper was declared as `Future<void>` and did not hand
  back a result). It affected every input path: manual adding, adding after
  a barcode scan (with and without an Open Food Facts lookup), editing the
  card by tap and editing from the "duplicate" dialog. Until now, products
  reached the fridge only via the OCR receipt and the QR transfer — those
  have their own saving.
- now every path saves the product to the database, and the result is
  visible via a snackbar: "Added to the fridge", "Changes saved", a warning
  about a taken barcode or a saving error.

## [0.5.2] — 2026-10-25

### Fixed

- **a stable APK signature — updates install over the old build again**.
  It turned out the `KEYSTORE_BASE64` secret in GitHub Actions was empty:
  Gradle silently signed every release with a random debug key of the
  runner, so Android refused to update the app ("app with a conflicting
  signature"). The releases are now signed with a permanent key (valid
  until 2054); CI gained checks: fail fast without the key and a comparison
  of the built APK's certificate fingerprint against the key — a keyless
  build is impossible.

### Important when upgrading

- one time only: **uninstall the old app** and install 0.5.2 fresh — the
  old installation is signed with the lost random key, and no build can go
  on top of it. The product list is erased on uninstall. All future updates
  (0.5.3 onward) will install over the top without uninstalling.

## [0.5.1] — 2026-10-25

### Added

- **product deduction after "Cooked"** (the "eaten" logic): the recipe card
  gained a "Cooked — subtract from the fridge" button. The app itself
  proposes what to deduct: the ingredients are matched by the same keys as
  in the planner; the most perishable is deducted first (FIFO by expiry);
  weight items — in exact grams (g/kg/ml/l, 1 ml ≈ 1 g), countable items —
  one piece by default. Every line has a checkbox and (for countables) a
  stepper — automatic mode by default, manual control right next to it:
  untick a line and the item stays untouched. An item emptied to zero moves
  to "eaten" (the history is kept). "Cook" deducts nothing — the food has
  not been spent yet; the manual swipe in the fridge works as before. If
  one product covers several ingredients, the deductions are shown as a
  single line, and the remainder is computed by the engine, not by
  subtracting from the original mass. Pantry items (salt, spices) are not
  deducted.
- **a "what to send" picker in the QR exchange**: before showing the code —
  a list with "All uneaten" (the default, as it was), "Perishables (≤3
  days)" and "Select manually" — a screen with checkboxes, "select all /
  clear all", a counter and a "Send: N" button. For a family it is
  convenient to send everything except what is already eaten, or only what
  is about to spoil.
- the QR screen now shows the number of products being sent.

### Changed

- tests: 287 (+16: the deduction engine 13 — exact grams, FIFO, pieces,
  demand accumulation, pantry exempt, an integration over 60 real recipes;
  the controller 3 — partial/full deduction, skipping nonexistent ids).

## [0.5.0] — 2026-10-25

### Added

- **grams are accounted for in recipe picking**: previously "50 g of rice"
  was covered by "rice for pilaf" even when there was clearly too little
  rice. Now the item's mass in the fridge (g/kg/ml/l; 1 ml ≈ 1 g) is
  compared against the recipe's demand: an ingredient is covered only if
  there is enough of the product. Pieces and packages are always considered
  sufficient — a piece's weight cannot be determined without a conversion
  table. Several items of one key are summed, and the nearest expiry is
  taken.
- **a shopping list with a "buy ≈N g more" estimate**: the demand per key
  is summed over all the week's selected recipes, minus what the fridge
  already has. For countable items, no gram estimate is given (honestly).
- **several diets at once** (DB schema v4): the profile stores a list
  ("halal + vegan", "kosher + no beef", etc.), the restrictions combine — a
  recipe must satisfy every selected diet. The picker in onboarding and
  settings is switched to multichips; the old single diet migrates into the
  list.
- **"why recipes are not in the menu" hints**: the plan gains a collapsed
  card with the hard-filter diagnostics — reason → the number of excluded
  recipes + up to three examples ("halal: pork — 20", "kosher: meat with
  dairy — 37", "allergy: milk", "cooking longer than N min"). The report is
  saved together with the plan.
- **a QR exchange of products between phones** (a friend of the project's
  idea): no server, no accounts, no internet. One phone shows a series of
  QR codes with all the active products (auto-scroll), the other scans
  continuously with a progress indicator; duplicate pages and repeated
  codes are harmless, the order does not matter. The page format is like
  AmneziaVPN's (qrCodeUtils.cpp): chunks of 850 bytes, a header
  `int16be 1984 ‖ uint8 total ‖ uint8 no. ‖ uint32be length`, base64url —
  up to 255 pages ≈ 216 KB ≈ 3000 products. Sent: the name, the category,
  the expiry, the quantity, the unit, the barcode and the calories/macros;
  duplicates of barcodes already present are skipped with an honest total
  "added N, skipped M duplicates". The diets are each user's own — only
  the products are sent.

### Fixed

- a QR chunk boundary can fall in the middle of a multi-byte UTF-8
  character: the pages are stored as bytes, and the decoding happens once
  on the assembled payload (caught by the "pages in shuffled order" test).

### Changed

- DB schema v3 → v4 (columns added only; the data untouched).
- RuleBasedPlanner: the diet rules extracted into dietExclusionReason /
  allergenExclusionReason — the filter and the diagnostics share one
  source.
- tests: 271 (+28: the QR codec 11, grams 9, multi-diets 2, diagnostics 5,
  the v3→v4 migration + a DAO roundtrip).

## [0.4.3] — 2026-10-25

### Added (religious diets)

- **three religious diets in onboarding and profile settings** (RU/EN):
  - **Halal (Muslim)** — excludes pork (and its derivatives: bacon, lard,
    ham, salami, gelatin) and alcohol; all seafood is allowed. 20 of 541
    recipes excluded.
  - **Kosher (Jewish)** — excludes pork, alcohol, seafood without fins and
    scales (shrimp, squid, crabs…) and mixing meat with dairy in one dish
    (40 recipes, including beef stroganoff with sour cream and a pot roast
    in butter); fish is "pareve", fish dishes with dairy stay (26 recipes).
    89 of 541 excluded.
  - **No beef (Hinduism)** — excludes beef and veal, including ground beef;
    pork and poultry are untouched. 47 of 541 excluded.
- the religious-diet filter is hard, like the allergies: a recipe with a
  forbidden product is never picked, not merely downscored.
- the new recipe flags `has_pork` / `has_alcohol` / `has_beef` /
  `has_shellfish` / `has_dairy` in recipes.json — computed from the
  ingredient keys by the scripts/enrich_recipe_diet_flags.py script; the
  "an ingredient key must give the recipe its flag" invariant is pinned by
  an automated test. There is no alcohol in the database yet — the flag is
  a safety net for the future.
- the post-filter pools remain large: halal 521, kosher 452, Hinduism 494
  recipes — a 21-dish week is picked without a problem.

### Changed

- RuleBasedPlanner.hardFiltered became public — transparency for the safety
  filters and direct religious-diet tests against the pool.
- tests: 243 (+7: the halal/kosher/Hinduism filters, "pareve fish", pool
  sufficiency, the flags invariant).

## [0.4.2] — 2026-10-25

### Changed (expiry prefill when scanning)

- **the category is guessed from the product name when Open Food Facts
  returned no tags**: previously the form put the generic "other" (+14
  days) in that case — it looked like "the expiry was not prefilled". Now
  "Milk sausages" get the "meat" category (+3 days), "Pelmeni dumplings" —
  frozen (+180), "Orange juice" — drinks (+180), "Milk" — dairy (+7): the
  same dictionary as for recipe picking is used, plus a separate list of
  category stems (sausages, frozen, drinks, confectionery). The stems match
  as word prefixes — "морская капуста" (seaweed) will not turn into "морс"
  (a berry drink), nor "квашеная капуста" (sauerkraut) into "квас" (kvass).
- the guessed category is cached together with the name: re-scanning the
  same barcode works offline, and with the correct expiry right away.

## [0.4.1] — 2026-10-25

### Fixed (allergy safety + picking accuracy)

- **the "wheat/gluten" allergen no longer lets gluten groats and pasta
  through**: the database generator under-supplied the `wheat` mark for 120
  recipes — 13 semolina porridges, 22 bulgur recipes, 13 couscous, 59 of
  the 71 pasta recipes, pearl barley and barley groats, 8 recipes with
  classic soy sauce. A user allergic to wheat could get semolina porridge
  or macaroni. The marks are written into recipes.json; the "an allergen
  ingredient must give the recipe its mark" invariant is pinned by an
  automated test (a key → allergen map identical to
  scripts/fix_recipe_allergens.py).
- **product-name matching rewritten at the token level**: previously a
  match was searched by substring, so "Масло сливочное" (butter) was
  recognized as a plum (the "слив" stem), "Печенье овсяное" (oat cookies)
  as chicken liver ("печень"), "Морская капуста" (seaweed) as white
  cabbage, "Томатный соус" (tomato sauce) as a tomato. Now every token of
  an alias must be a prefix of a separate word of the name: the word order
  does not matter ("Сливочное масло" = "масло сливочное"), case endings
  are allowed, and foreign words are no longer caught.
- **stop phrases for stem false friends**: seaweed, cod/pollock liver,
  ketchup/tomato sauce/juice, "milk" sausages, rahat lokum, cookies — such
  names go to unrecognized, which is safer than a false "covering" of a
  recipe ingredient.

### Changed

- the bare "печень" (liver) stem is removed from the dictionary (it caught
  "печенье", cookies); chicken liver is recognized via "печень кур" in both
  word orders. Tests now 214 (+24): the word order, the stop phrases, the
  allergen invariant.

## [0.4.0] — 2026-10-24

### Added (Step 3.1: barcode auto-lookup)

- **automatic product lookup by barcode**: an unknown code is first checked
  in the local cache, then in the open Open Food Facts database (no keys,
  no accounts, no data sent from the device — only a GET of the code
  itself). If found, the name (with the brand, if it is a "consumer" one)
  and the category are prefilled into the form by themselves, and the
  category sets the typical shelf life; if not found, or there is no
  network — the previous manual entry with an explanation.
- **a local barcode cache (DB schema v3)**: a new `barcode_cache` table —
  a product found once is recognized offline forever; negative results are
  not cached (the open database keeps growing).
- a mapping of ~60 OFF category tags onto the app's categories (dairy,
  meat, fish, vegetables, fruits, bread, groats, frozen, drinks, sweets,
  sauces); corporate brand names ("COCA-COLA SERVICES SA/NV", "ООО …") do
  not reach the card.

### Changed

- the `INTERNET` permission is added to the manifest — the app's only
  network request; the README wording (offline-first, privacy) is adjusted
  accordingly. DB schema v2 → v3, the migration only adds the table; tests
  now 190 (+21).

## [0.3.1] — 2026-10-24

### Changed

- **the app name is localized**: "Умный Холодильник" under a Russian system
  locale, Smart Fridge otherwise (Android: `@string/app_name` with
  `values` / `values-ru`; iOS: `CFBundleDisplayName` + `InfoPlist.strings`
  en/ru).
- **the APK in the releases** is now named `SmartFridge-<version>.apk`
  (was `app-release.apk`).
- **the "Region" row is removed from the profile**: it did not affect the
  app's behavior (seasonality not implemented); the `region_name` DB column
  is kept as a reserve. The obsolete planner placeholder strings ("Steps
  2–3") are removed from the localizations along the way.
- **the license is replaced**: Apache-2.0 removed (the `LICENSE` file
  deleted), the code is view-only (the "Rights" section in README, NOTICE);
  the app is provided without warranty, and the author bears no liability
  for problems arising from use.
- **all releases are published as pre-releases** (the `--prerelease` flag
  in the workflow; the live v0.3.0 release marked retroactively).

## [0.3.0] — 2026-10-24

### Added (Step 3: screens, scanner + OCR, local pushes)

- **the "My fridge" screen** (per the spec): product cards with a colored
  freshness bar (green / yellow ≤ 2 days / red) and a legend; search by
  name; sorting by expiry / name / category; swipe right — "ate", left — a
  choice of "discard / delete"; a tap — editing; pull-to-refresh.
- **quick input by three paths**: a barcode scan, a receipt photo (OCR),
  manual entry. The product form: the category prefills the typical shelf
  life, the "+2 days / +7 days" chips, a quantity with units, a barcode, a
  note.
- **the barcode scanner** (`mobile_scanner` 7 / ML Kit, on-device):
  EAN-13, EAN-8, UPC-A/E, Code 128; a flashlight, a reticle; a repeated
  purchase is recognized via the partially unique index of Step 1 — "+1 pc"
  to the quantity, or a card edit; manual code entry as a fallback when the
  camera is unavailable.
- **receipt OCR** (`image_picker` + `google_mlkit_text_recognition`,
  recognition on the device): a receipt photo or a gallery frame → line
  parsing (a price on its own line attaches to the item; the quantities
  "2 х" / "х2"; the store/total/payment service lines are filtered out;
  duplicates collapse with summation) → a confirmation with name editing
  and unneeded items unticked → a bulk add; the category is guessed by RU
  keywords.
- **local push reminders about expiry** (per the spec, "1–2 days ahead"):
  `flutter_local_notifications` + `timezone`; 2 and/or 1 day ahead
  (configurable) at a chosen hour of day; deterministic identifiers
  `(productId*10 + daysBefore)`, so editing/deleting a product and changing
  the settings instantly cancels the superfluous pushes (a desired ↔
  pending reconciliation); an `expiry_warnings` channel; schedule
  restoration after a reboot (boot receivers); an exact → inexact alarm
  fallback and UTC when the timezone is unavailable; synchronization — at
  startup, after every fridge mutation and on settings changes.
- **the profile onboarding** (per the spec, "configure once"): 4 steps —
  a welcome → the daily calories and the meals → the diet and the
  allergens → the reminders (with the Android 13+/iOS permission
  requests). "Skip" saves the default profile.
- **the settings screen**: the nutrition profile (a calorie slider, macros
  with 30/30/40 auto-calculation, 6 diets, 9 allergens, 2–6 meals, a region
  for seasonality) + a reminders block (on/off, days, hour).
- **the "My menu" screen**: an empty state with a Superplanner button; a
  weekly grid — day cards with macro sums and "eat first" chips (products
  with an expiring date); the recipe details (calories/macros per serving,
  ingredients with gram amounts, step-by-step cooking); save / "another
  variant" (a new seed) / a history with opening and deleting of plans.
- **the "Shopping list" screen**: checkboxes of the plan's missing
  ingredients, a "bought N of M" progress, a "remove bought" button
  (`PlanDao.deleteCheckedShopping`).
- localization: ~120 new RU/EN strings (the screens, the scanner, the
  receipt, shopping, the onboarding, the reminders, the categories, the
  diets, the allergens, the slots).

### Changed

- `UserProfile.copyWith` — a `createdAt` parameter added (the profile
  creation date is preserved across updates).
- `SettingsController` — the reminder settings: enabled, the day set
  {1, 2} (CSV), the hour 0–23 (defaults: on, [2, 1], 9:00).
- iOS: deployment target 15.5 (an ML Kit requirement), Podfile, the
  camera/gallery permission descriptions in Info.plist.
- Android: the `CAMERA`, `POST_NOTIFICATIONS`, `RECEIVE_BOOT_COMPLETED`,
  `SCHEDULE_EXACT_ALARM`/`USE_EXACT_ALARM` permissions; the receivers of
  flutter_local_notifications; `uses-feature camera` is optional.

### Privacy

- the network is still not used at all: barcodes and receipts are
  recognized locally (ML Kit), the product database is filled from the
  user's history and manual entry; the receipt image is not sent anywhere.
- 169 tests (was 129): the reminder plan (the "alarm hour has passed"
  boundary, the cap of 100, the statuses), stability and int32 ids, the
  receipt parser (RU/EN, prices on a separate line, quantities,
  duplicates), ProductController (CRUD, duplicate barcodes, search,
  sorting, push sync with a fake scheduler), the reminder settings, the
  shopping list.

### Release infrastructure

- `.gitignore` hardened: the Android signing keys (`*.jks`, `*.keystore`,
  `.p12`, `key.properties`, `.gradle/`, `local.properties`) and the
  Flutter/iOS service files are guaranteed never to reach the repository.
- release signing in `android/app/build.gradle.kts`: the priority — the
  environment variables (GitHub Secrets), then a local
  `android/key.properties`; without a key — a fallback to debug signing,
  so that `flutter run --release` works for everyone.
- a new `release.yml` workflow: a push of a `v*` tag → gen-l10n + analyze +
  tests → restoring the key from the secrets → a signed APK → an automatic
  GitHub Release. Secrets: `KEYSTORE_BASE64`, `KEYSTORE_PASSWORD`,
  `KEYSTORE_KEY_ALIAS`, `KEYSTORE_KEY_PASSWORD`.
- the Android build: core library desugaring enabled (a
  `flutter_local_notifications` requirement) —
  `coreLibraryDesugaringEnabled`, `multiDexEnabled` and the
  `desugar_jdk_libs:2.1.4` dependency; caught by the first CI release
  build.

## [0.2.0] — 2026-10-24

### Added (Step 2: the AI layer — the "Superplanner")

- **the built-in recipe database** `assets/data/recipes.json`: 541 dishes
  (RU + EN), 108 breakfasts, 34 soups, 331 main dishes, 34 salads, sides,
  snacks, desserts. Calories/macros per serving, allergens, diet flags
  (vegetarian/vegan/gluten_free/low_carb), cooking time, cooking steps. The
  database is assembled by the `scripts/gen_recipes.py` script (a
  combinatorics of vetted templates + a nutrition-value table) and is
  validated by tests.
- **RuleBasedPlanner** — a deterministic menu-generation engine; it works
  offline "out of the box", no network and no model:
  - hard safety filters: the allergies and the diet exclude recipes
    entirely, regardless of any scoring;
  - expiry priority: products with an expiring date (≤ 2 days) get the
    largest bonus and land in the plan's first days, the meal is marked
    "urgent: …";
  - hitting the slot's calorie target (a distribution by mealsPerDay:
    2–6 meals, the breakfast/lunch/dinner/snack shares);
  - variety: anti-repetition of the same recipe, of the dish's "families"
    (the main ingredient) and of the side;
  - a shopping list (the missing ingredients, pantry exempt) and warnings
    (urgent products outside the plan, calorie deviations);
  - determinism: a seed → a reproducible plan, a new seed → a new week.
- **IngredientMatcher** — matching the fridge products against the recipe
  ingredients: normalization (case/ё/punctuation) + a dictionary of ~140
  RU and EN synonyms ("куриное филе" → chicken_breast); unknown products
  do not crash the generation — they land in the warnings.
- **the AI provider architecture** (the `MealPlanner` interface):
  RuleBasedPlanner — the default and the fallback; `LocalLlmPlanner` — a
  local LLM skeleton (Gemma/MediaPipe, wiring at Step 3) with a transparent
  fallback to the recipe engine; a stub `PlatformAiPlanner` interface for
  Android AICore / Apple Foundation Models. Quality and safety are
  guaranteed by the filter layer, not by the model.
- **DB schema v2 + the 1→2 migration**: the `meal_plans`, `planned_meals`
  tables (recipes are stored as full JSON snapshots — the plans are
  self-sufficient), `shopping_items` (the shopping checkboxes). The Step 1
  data survives the migration — pinned by a test.
- **PlanDao** and **PlanController**: generation → saving → history →
  opening → deletion, "bought" ticks; the controller is already wired in
  `main.dart` (the planner screen — Step 3).
- 129 tests (was 24): the matcher, the calories, the integrity of the whole
  recipe database, the planner integration scenarios (allergies/diets/
  expiries/determinism), the plan DAOs, the schema migration,
  PlanController.

### Privacy

- all menu generation is local; the network is still not used.

## [0.1.0] — 2026-10-24

### Added (Step 1: architecture + the data layer)

- the Flutter app skeleton (Material 3, the bottom navigation
  "Fridge / Menu / Settings"), light and dark themes with a
  "system/light/dark" switch.
- RU + EN localization via `flutter gen-l10n`, language switching
  "system / Russian / English" in the settings.
- a local SQLite database (v1): the `products` and `user_profile` tables,
  a partially unique barcode index, indexes for the fridge's main query;
  the migration policy for the subsequent steps (docs/DATABASE.md).
- the `Product` model (categories with typical shelf lives, macros per
  100 g, the "active/eaten/discarded" statuses) and `UserProfile` (the
  calories, the macros, the diets, the allergies, the meals, a region for
  seasonality).
- the DAO layer: the queries "active ordered by expiry ascending",
  "expires within ≤ N days", "expired", a summary statistic; a profile
  upsert with the onboarding mark.
- the freshness logic: green / yellow (≤ 2 days — eligible for the spec's
  "1–2 days ahead" pushes) / red; the dates are compared by calendar day.
- the system's overall architecture and the AI planner contract
  (docs/ARCHITECTURE.md).
- 24 unit tests of the data layer and the freshness logic
  (sqflite_common_ffi, host).
- CI: `flutter analyze --fatal-infos` + `flutter test --coverage`.

### Privacy decisions

- `android:allowBackup="false"` — the data does not go into Google's cloud
  backups; everything is stored only in the app's private folder.
- the network is not used at this stage; future requests — only to the
  open Open Food Facts API, on user action.

[0.1.0]: https://github.com/rvmxl/smart-fridge-chef/releases/tag/v0.1.0
