# Smart Fridge & Chef Planner 0.6.8 — Serving top-up and household ingredient measures

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.6.8.ru.md) | English

### Fixed: the plan's calorie shortfall

- the cause: the plan took exactly ONE serving per slot
  (`PlannedMeal.kcal = recipe.kcal`), and scoring could not pull the
  light dishes up to the target; the database's breakfast median —
  403 kcal, a snack's — 216: with a target of 2750 the day
  systematically fell to a third of the target;
- serving top-up (`PlannedMeal.servings`, v0.6.8): the number of
  servings is fitted to the slot's target calories
  (`plannedServingsFor`, the ceiling `kMaxPlannedServings = 3`), the
  calorie penalty is computed on the servings TOTAL — dense dishes
  beat overly light ones;
- the semantics invariant: the kcal/macros are given PER SERVING
  (× servings), the ingredients — FOR THE WHOLE RECIPE (× servings /
  recipe.servings); mixing them would give a calorie total understated
  exactly twofold (caught by a trial run before the commit);
- actual numbers after the fix (the real database, an empty fridge,
  4 meal schemes × 10 seeds × 7 days): the median day deviation from
  the target −0.1…+0.9%, the 95th percentile −9.2%, the worst day −32%
  (the end of the week, the variety anti-repeats — honestly shown by a
  warning > 15%);
- everything that consumes servings is scaled: the day's kcal/macros,
  the shopping list (the demand from the plan's meals), the stock
  deduction during matching, the "buy ≈N g more" deficits;
- DB schema v11: `planned_meals.servings INTEGER NOT NULL DEFAULT 1` —
  plans saved before v0.6.8 are read as one serving, as before;
- UI: "Lunch · 1056 kcal · ×2 servings" in the meal card; a recipe
  card from the plan opens at the plan's scale (the chips, the
  kcal/macros, the ingredients, "Cooked").

### Added: household measures of ingredients

- `lib/core/household_measures.dart`: a table covering 58 database
  keys (96 in total) — salt/spices by pinches and spoons, sugar by
  spoons and by the cup, eggs by pieces, garlic by cloves, lemon by
  wedges, bread by slices, herbs by bunches, cottage cheese/tofu by
  packs, berries by handfuls, grains by cups, etc.; for the remaining
  keys (meat, fish, cheeses) — grams only, and weighing is exactly
  what they call for;
- the line format: "2 teaspoons / 12 g" — a household measure plus
  exact grams; culinary fractions (¼ ⅓ ½ ⅔ ¾), the countable ones —
  by halves and wholes, from three pieces — by wholes; tails rounded
  to a whole ("5 g of salt" → "1 teaspoon"), smaller than half a
  spoon/piece — honest grams;
- RU declensions (1 чайная ложка / 2 чайные ложки / 5 чайных ложек,
  fractional — genitive singular: "½ стакана", "1½ столовой ложки");
  EN — established household measures: teaspoon/tablespoon/cup, clove,
  slice, pinch, bunch, wedge, and instead of the bland "piece" — the
  product's noun ("2 eggs", "1 onion", "8 leaves");
- the hint "Household measures are approximate — for precision, go by
  the grams" under the ingredient list; l10n: `recipeHouseholdNote`,
  `menuPlannedServings` — ru and en;
- "Cooked" scales the deduction to the planned servings
  (`DeductionPlan.build(gramsScale: …)`), the piece-based items —
  still one at a time with user editing.

### Tests

- household measures (18): the measure selection and the thresholds,
  the RU/EN forms and declensions, the fractions, the fallback to
  grams, the table keys' coverage by the real database (a typo in a
  key = a dead measure);
- planner servings: `plannedServingsFor` (the ceiling/the floor), the
  kcal/macros scale against grams, the regression "2750 → no lower
  than 70% of the target, median ±10%" on the real database, a stub
  "a light recipe is topped up to the slot's target";
- DAO: a servings roundtrip, a record's kcal = the servings total, a
  row without servings (an old version's record) reads as 1;
- the v10 → v11 migration: DEFAULT 1 on the old rows, a servings
  record survives reading;
- deduction: gramsScale multiplies the weighed demand, the piece-based
  is untouched.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.6.7...v0.6.8

### Which APK to download
- `SmartFridge-0.6.8-arm64-v8a.apk` — most phones (2016+)
- `SmartFridge-0.6.8-armeabi-v7a.apk` — older devices
- `SmartFridge-0.6.8-x86_64.apk` — emulators and PCs
