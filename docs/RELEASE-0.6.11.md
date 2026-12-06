# Smart Fridge & Chef Planner 0.6.11 — Recipe steps name the specific operations

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.6.11.ru.md) | English

### Fixed: recipe steps name concrete operations

- salads (34): instead of "Boil the add-in, if required" — prep steps
  matching the actual composition, with times ("Boil the potato…
  20–25 minutes", hard-boiled eggs, boiling chicken, legumes, shrimp
  3–4 minutes); the cutting now comes AFTER the boiling, the dressing
  by composition (mayonnaise for the potato ones, sour cream for the
  beet ones, oil for the rest), cheese cutting at the cheese add-in;
- snacks (14): "Prepare the ingredients" replaced step by step — the
  toast is toasted, the avocado is mashed, the eggs are boiled, the
  hummus is whipped from boiled chickpeas, the chocolate is melted,
  the cream is whipped;
- soups (17): peas (a 2–3 hour soak + 40–50 minutes of boiling
  instead of the unrealistic "20–25 minutes"), beans (overnight or
  canned), lentils and buckwheat named; in the beef soups the add-in
  is no longer anonymous (beet, pearl barley with honest 25–30
  minutes, noodles 5–7 minutes), "Serve the borscht and shchi with
  sour cream" is printed only for borscht and shchi; for "meatballs +
  vermicelli" the vermicelli is no longer lost; millet is named in
  the pollock ukha; the shrimp in the Thai soup boil for 3–4 minutes,
  not 10–12;
- main dishes: "Cut the chickpeas into portions" and "Cut the shrimp
  into portions" replaced with correct preparation (the chickpeas —
  boiled/canned); the stewed chickpeas are boiled and then stewed for
  10–15 minutes; realistic timings by protein (the shrimp are fried
  3–4, baked 12–15, stewed 5–6 minutes; fish is baked 20–25, stewed
  15–20) with a minutes recount (101 recipes);
- pasta (14 + "Pasta in a creamy sauce with chicken"): the sauce is no
  longer "sauté the base… add the liquid ingredients" — every sauce
  has its own steps; the carbonara is taken off the heat before the
  egg-and-cheese mixture; the lentils are boiled; the lost
  pasta-boiling step of the creamy pasta with chicken returned;
- breakfast toasts (5): every toast has its own filling, the egg in
  the avocado toast is boiled;
- "Stuffed zucchini": the rice is half-cooked (as in the stuffed
  peppers).

### Infrastructure

- the generator: a new `validate_cooking_coverage` validator —
  grains/legumes must be mentioned in the steps
  (potato/beetroot/egg/shrimp/chicken — in salads and snacks), a
  regression is impossible;
- a typo in the asset's note ("Панtry" → "Pantry"), generated_at →
  2026-11-01;
- aligned with the equipment-test invariants: oven detection is still
  102 recipes (the beet prep without the word "запек"), exactly two
  big oven dishes (r0536, r0539), the word "прогрейте" is absent from
  the database (pasta — "подогрейте"), the toast control r0102 catches
  the toaster.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.6.10...v0.6.11

### Which APK to download
- `SmartFridge-0.6.11-arm64-v8a.apk` — most phones (2016+)
- `SmartFridge-0.6.11-armeabi-v7a.apk` — older devices
- `SmartFridge-0.6.11-x86_64.apk` — emulators and PCs
