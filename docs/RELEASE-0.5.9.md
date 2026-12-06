# Smart Fridge & Chef Planner 0.5.9 — Pevzner therapeutic diet tables No. 1–15

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.5.9.ru.md) | English

### Added

- **Therapeutic diets — the Pevzner therapeutic diet tables No.
  1–15**: the classic system of numbered diet tables added to the
  nutrition profile as a separate section (after the allergies). Each
  table — a number, a name, for which conditions it is prescribed and
  what it excludes; the "what the tables mean" button opens the full
  reference right on the profile screen.
- **A hard planner filter**: the selected tables work on a par with
  the allergies (safety, not scoring) — recipes with forbidden
  products are excluded entirely, and the "why excluded" report gains
  a reason of the form "table No. 5: champignons". The restrictions
  combine: a recipe must comply with every selected table; tables 11
  (enhanced nutrition) and 15 (common) have no bans in the recipe
  database.
- **The mechanics — by ingredients, without database regeneration**:
  the bans are set by ingredient keys of the canonical dictionary and
  checked against the recipes' ingredients at generation time (the
  allergen pattern of v0.5.4/v0.5.7). The lists are calibrated against
  the real database (scripts/pevzner_coverage.py): every table with
  bans keeps from 81 to 457 recipes — enough for the weekly planner;
  the principle is conservative (better to exclude too much). Table 4
  is implemented in the gentle 4B variant (fresh salad vegetables
  excluded, sautéed onion and pepper in hot dishes — allowed).
- **DB schema v7**: the `user_profile.medical_diets` column (a JSON
  array of the keys table1…table15), an upgrade from any previous
  version; unknown keys from older versions are safely discarded on
  read.

### Notes

- A table is prescribed by a doctor: the picker interface carries a
  warning that the descriptions are reference material and do not
  replace individual instructions.
- +19 tests: the catalog (the completeness of No. 1–15, the ban keys
  exist in the database, every table's pool size pinned by
  expectations), violation search, the planner filter (including
  building a weekly plan on table 4), a profile round-trip and
  discarding junk keys. 386 in total.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.5.8...v0.5.9
