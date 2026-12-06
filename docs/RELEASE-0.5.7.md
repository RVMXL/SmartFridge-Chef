# Smart Fridge & Chef Planner 0.5.7 — Allergens 14 → 24 derived from recipe ingredients

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.5.7.ru.md) | English

### Added

- **An extended allergen list: 14 → 24** in the nutrition profile
  (onboarding and "Settings"). Beyond the EU "big 14", frequent
  allergens per clinical observations (NAOS et al.) are added:
  * a high degree: honey and bee products; chocolate, cocoa, coffee;
    red and orange fruits (citrus, strawberry, raspberry, cherry,
    tomatoes, carrot, beet, pumpkin); mushrooms; spices (garlic,
    cinnamon, pepper); chicken meat and other poultry (incl. turkey);
    beef;
  * a moderate degree: pork; peaches, apricots, grapes (raisins);
    rice, buckwheat, corn; pepper, potato, peas.
  Hypoallergenic products (the "low degree" of the classification —
  green apples, zucchini, lamb and the like) are not included: this is
  the safe part of the list, there is no need to restrict them.
- Dish exclusion works **by the recipes' ingredients, without database
  regeneration**: the derivation by ingredient keys sets the new
  labels right at load (honey — 52 recipes, spices — 416, poultry —
  125, potato/pepper/peas — 154, rice/buckwheat/corn — 111, red and
  orange fruits — 199, beef — 47, pork — 20, chocolate — 9,
  mushrooms — 10).
- Along the way, labeling holes were closed: oat flakes received the
  gluten label (rye, barley and the wheat groats — semolina, bulgur,
  couscous — had been labeled by the generator, but oatmeal had not),
  soy sauce and tofu — the soy label.
- Tests: the invariant "an allergen ingredient must pass on its label"
  extended with the new keys; a new test checking the database's
  coverage by every new allergen.

### Changed

- The dish-exclusion reason in the planner diagnostics names the new
  group ("allergy: red and orange fruits").
- Localization: 11 new allergen captions (RU/EN).

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.5.6...v0.5.7
