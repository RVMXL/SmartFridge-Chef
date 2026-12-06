# Smart Fridge & Chef Planner 0.4.3 — Religious diets: halal, kosher, beef-free

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.4.3.ru.md) | English

### Added (religious diets)

- **Three religious diets in onboarding and the profile settings**
  (RU/EN):
  - **Halal (Muslim)** — excludes pork (and its derivatives: bacon,
    salo, ham, salami, gelatin) and alcohol; all seafood is allowed.
    20 of 541 recipes excluded.
  - **Kosher (Jewish)** — excludes pork, alcohol, seafood without fins
    and scales (shrimp, squid, crabs...) and mixing meat with dairy in
    one dish (40 recipes, including beef stroganoff with sour cream and
    a roast in butter); fish is "pareve", fish dishes with dairy remain
    (26 recipes). 89 of 541 excluded.
  - **No beef (Hinduism)** — excludes beef and veal, including ground
    beef; pork and poultry are not touched. 47 of 541 excluded.
- The religious-diet filter is hard, like the allergy one: a recipe
  with a forbidden product is never chosen — not merely down-scored.
- New recipe flags `has_pork` / `has_alcohol` / `has_beef` /
  `has_shellfish` / `has_dairy` in recipes.json — computed from the
  ingredient keys by the scripts/enrich_recipe_diet_flags.py script;
  the invariant "an ingredient key must give the recipe its flag" is
  pinned by an automated test. There is no alcohol in the database yet
  — the flag is a safeguard for the future.
- The post-filter pools remain large: halal 521, kosher 452, Hinduism
  494 recipes — a week of 21 dishes is planned without any problems.

### Changed

- RuleBasedPlanner.hardFiltered became public — transparency of the
  safety filters and direct religious-diet tests on the pool.
- Tests: 243 (+7: the halal/kosher/Hinduism filters, "pareve fish",
  pool sufficiency, the flag invariant).

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.4.2...v0.4.3
