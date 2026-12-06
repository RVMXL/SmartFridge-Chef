# Smart Fridge & Chef Planner 0.6.10 — Meal composition is configurable in the profile

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.6.10.ru.md) | English

### Added: meal composition is configurable in the profile

- a new profile screen section "Meal composition": for lunch and
  dinner, the filter chips "First", "Salad", "Dessert" plus a locked
  chip "Second" (it always closes the meal — takes the calorie
  remainder and tops it up with servings; without it the composition
  does not hold the slot target) and a "Restore default" button;
- the course type — `MealCourseType` (`calorie_target.dart`):
  first/salad/dessert; the slot-target shares and thresholds — in
  `courseParams`, the default sets — `defaultCourseSides`; building
  the template from the profile — `compositionTemplate` (a test pins
  the match against the v0.6.9 `composedCourses` reference);
- the setting's semantics: null — "not configured" (the v0.6.9
  template), a slot missing from the map — the default template, an
  EMPTY set at a slot — a one-dish meal (the composition disabled, the
  v0.6.8 serving top-up); "a dinner with all the courses" adds the
  first course and the dessert (the dessert — by the former
  `kDessertMinSlotKcal` threshold of 950 kcal);
- storage: the `user_profile.meal_composition` column (DB schema v12,
  an additive migration), the JSON
  `{"v":1,"slots":{"lunch":[…],"dinner":[…]}}`; reading is resilient
  to broken values (unknown slots/courses are discarded, junk reads as
  null — as with the allergens and the equipment).

### Compatibility

- profiles older than v0.6.10 (a NULL column) keep working by the
  v0.6.9 template — the behavior is unchanged; breakfast and snack are
  still assembled from a single dish with serving top-up (the database
  pool is single-category, no composition is assembled there).

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.6.9...v0.6.10

### Which APK to download
- `SmartFridge-0.6.10-arm64-v8a.apk` — most phones (2016+)
- `SmartFridge-0.6.10-armeabi-v7a.apk` — older devices
- `SmartFridge-0.6.10-x86_64.apk` — emulators and PCs
