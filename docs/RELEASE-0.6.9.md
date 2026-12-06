# Smart Fridge & Chef Planner 0.6.9 — Multi-course meals

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.6.9.ru.md) | English

### Added: multi-course meals

- lunch and dinner with a slot target ≥ 550 kcal
  (`kComposeMinSlotKcal`) are assembled from SEVERAL dishes by the
  course templates (`composedCourses`): lunch — a first course (a
  soup) + a second (main/side) + a salad, at a target ≥ 950 kcal a
  dessert is added; dinner — a second + a salad;
- the side courses are fitted to their own shares of the target and
  cooked exactly in one serving — variety instead of "×2 salads"; a
  course is skipped if its target < 100 kcal, its pool is empty after
  the filters, or the meal is too small for the course
  (`MealCourse.minSlotKcal` at the dessert);
- "the second" is the only mandatory course: it takes the whole
  remainder of the target after the side dishes are accounted for and
  tops up the shortfall with servings (v0.6.8); a reserve of half the
  "second"'s share keeps the side courses from eating up its part;
- the serving order is pinned (`courseServingRank`): first → second →
  salad → dessert;
- every dish of a meal is its own `planned_meals` row with a shared
  `slot_order`: the DB schema unchanged — shopping, stock deduction
  and the marks are counted dish by dish (the next course sees the
  fridge remainder left by the previous ones and is penalized for
  overlapping the "families" with them);
- actual numbers (the real database, an empty fridge, seed 1): with a
  target of 2000 kcal/day — a lunch of 3 dishes, the day's median
  2009; with 2750 — a lunch of 4 dishes (with soup and dessert),
  median 2768; with 1200 — the slots below the threshold stay single,
  median 1197;
- breakfast and snack have no template: a single dish with serving
  top-up (porridge ×2 — the natural format);
- the fallback is preserved: a low target, a poor pool (narrow
  therapeutic tables), a slot without a template — the previous
  "one dish × servings" scheme;
- the "My Menu" UI: the dishes of one meal are grouped under the
  slot's common header ("Lunch · 1098 kcal") with dish rows without a
  repeated slot caption; the servings and the
  "urgent"/"substitution"/"contains" marks — on the dish rows;
- tests: 549 → 560 (the course templates, the lunch/dinner
  composition, the serving order, one serving for the side courses,
  the composition's calories at the slot target, single slots at a low
  calorie target); the rice demand test (AI-5) moved to scaled grams —
  in multi-course meals a dish is planned not in the recipe's "native"
  servings.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.6.8...v0.6.9

### Which APK to download
- `SmartFridge-0.6.9-arm64-v8a.apk` — most phones (2016+)
- `SmartFridge-0.6.9-armeabi-v7a.apk` — older devices
- `SmartFridge-0.6.9-x86_64.apk` — emulators and PCs
