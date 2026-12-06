# Smart Fridge & Chef Planner 0.5.4 — Disliked foods and the EU big-14 allergens

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.5.4.ru.md) | English

### Added

- **Allergies and intolerances brought up to the EU "big 14"**: celery,
  mustard, sulphites (vinegar/wine among the ingredients) and lupin
  added to milk, eggs, fish, molluscs, nuts, peanuts, soy, gluten and
  sesame. The new allergens are derived straight from the recipes'
  ingredients — no database regeneration was needed.
- **"Disliked foods"** — a new onboarding step "What don't you like?"
  and a full-fledged section in the profile settings. Threshold logic
  by the share in the dish: a product making up 10% of the mass or
  more makes the dish "disliked" — it is excluded from the plan; if
  the product is merely a seasoning (onion in a sauté, garlic in a
  sauce) — the dish remains but is honestly marked "contains: onion".
  The "always exclude" mode — for products that are not tolerated at
  all.
- 36 presets (onion, mushrooms, broccoli, fish, liver, cottage cheese,
  mustard…), groups ("all fish", "citrus") and arbitrary names — they
  are matched against the recipes' ingredients by a normalized stem
  ("greens" will find both "greens" and "dill greens", but "rice" will
  not catch "rice vinegar").
- The "why excluded" reasons are extended with disliked foods.

### Technical

- DB migration v4 → v5: the `user_profile.dislikes` and
  `planned_meals.minor_dislikes` columns (the marks are saved together
  with the plan snapshot). 16 new unit tests (303 in total).

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.5.3...v0.5.4
