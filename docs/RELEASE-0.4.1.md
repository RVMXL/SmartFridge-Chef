# Smart Fridge & Chef Planner 0.4.1 — Allergen safety: gluten labels and name matching

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.4.1.ru.md) | English

### Fixed (allergy safety + matching accuracy)

- **The "wheat/gluten" allergen no longer lets gluten-containing
  cereals and pasta through**: the database generator under-supplied
  the `wheat` label for 120 recipes — 13 semolina porridges, 22 bulgur
  recipes, 13 couscous, 59 of the 71 pasta recipes, pearl barley and
  barley groats, 8 recipes with classic soy sauce. A user with a wheat
  allergy could get semolina porridge or pasta. The labels were added
  to recipes.json, and the invariant "an allergen ingredient must give
  the recipe its label" is pinned by an automated test (a key →
  allergen map identical to scripts/fix_recipe_allergens.py).
- **Product name matching rewritten at token level**: previously the
  match was searched by substring, so "Creamy butter" was recognized
  as a plum (the stem "слив"), "Oat cookies" — as chicken liver
  ("печень"), "Seaweed" — as white cabbage, "Tomato sauce" — as a
  tomato. Now every alias token must be a prefix of a separate word of
  the name: word order does not matter ("Creamy butter" = "butter
  creamy"), case endings are allowed, and other products' words are no
  longer caught.
- **Stop phrases for the stems' false friends**: seaweed, cod/pollock
  liver, ketchup/tomato sauce/juice, "milk" sausages, Turkish delight,
  cookies — such names go to unrecognized, which is safer than falsely
  "closing" a recipe ingredient.

### Changed

- The bare stem "печень" removed from the dictionary (it caught
  cookies); chicken liver is recognized via "печень кур" in both word
  orders. Tests now 214 (+24): word order, stop phrases, the allergen
  invariant.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.4.0...v0.4.1
