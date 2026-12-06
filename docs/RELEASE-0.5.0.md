# Smart Fridge & Chef Planner 0.5.0 — Grams, multiple diets, QR exchange and plan diagnostics

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.5.0.ru.md) | English

### Added

- **Gram accounting in recipe matching**: previously "50 g of rice" was
  covered by "rice for pilaf" even when there was clearly too little
  rice. Now the mass of an item in the fridge (g/kg/ml/l; 1 ml ≈ 1 g)
  is compared with the recipe's requirement: an ingredient is covered
  only if there is enough of the product. Pieces and packages are
  counted as sufficient — a piece's weight cannot be determined
  without a correspondence table. Several items of one key are summed,
  and the nearest expiry is taken.
- **A shopping list with a "buy ≈N g more" estimate**: the requirement
  per key is summed across all chosen recipes of the week, and what is
  in the fridge is subtracted from it. For countable items no gram
  estimate is given (honestly).
- **Several diets at once** (DB schema v4): the profile stores a list
  ("halal + vegan", "kosher + no beef", and the like), the restrictions
  combine — a recipe must satisfy every chosen diet. The picker in
  onboarding and settings is switched to multichips; the old single
  diet is carried over into the list by the migration.
- **"Why recipes are not in the menu" hints**: the plan gains a
  collapsed card with the hard filters' diagnostics — reason → the
  number of excluded recipes + up to three examples ("halal: pork —
  20", "kosher: meat with dairy — 37", "allergy: milk", "cooking
  longer than N min"). The report is saved together with the plan.
- **QR exchange of products between phones** (a project friend's idea):
  no server, no accounts, no internet. One phone shows a series of QR
  codes with all active products (auto-scrolling), the second one
  scans continuously with a progress indicator; duplicate pages and
  repeated codes are harmless, the order does not matter. The page
  format — as in AmneziaVPN (qrCodeUtils.cpp): chunks of 850 bytes, the
  header `int16be 1984 ‖ uint8 total ‖ uint8 num ‖ uint32be length`,
  base64url — up to 255 pages ≈ 216 KB ≈ 3000 products. Transferred:
  the name, the category, the expiry, the quantity, the unit, the
  barcode and the kcal/macros; duplicates of barcodes of
  already-present products are skipped with the honest summary "added
  N, skipped as duplicates M". Diets are everyone's own — only
  products are transferred.

### Fixed

- A QR chunk boundary can fall in the middle of a multibyte UTF-8
  character: pages are stored as bytes, decoding — once on the
  assembled payload (caught by the "pages in shuffled order" test).

### Changed

- DB schema v3 → v4 (only added columns; the data untouched).
- RuleBasedPlanner: the diet rules extracted into dietExclusionReason /
  allergenExclusionReason — the filter and the diagnostics from one
  source.
- Tests: 271 (+28: the QR codec 11, grams 9, multi-diets 2, diagnostics
  5, the v3→v4 migration + a DAO roundtrip).

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.4.3...v0.5.0
