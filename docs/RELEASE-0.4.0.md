# Smart Fridge & Chef Planner 0.4.0 — Barcode auto-lookup (Open Food Facts)

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.4.0.ru.md) | English

### Added (Step 3.1: barcode auto-lookup)

- **Automatic product lookup by barcode**: an unfamiliar code is first
  checked in the local cache, then in the open Open Food Facts database
  (no keys, no accounts, no data sent from the device — only a GET of
  the code itself). If found — the name (with the brand, if it is
  "consumer-facing") and the category are inserted into the form by
  themselves, and the category sets the typical shelf life; not found or
  no network — the previous manual entry with an explanation.
- **A local barcode cache (DB schema v3)**: a new `barcode_cache` table
  — a product found once is recognized offline forever; negative
  results are not cached (the open database keeps growing).
- A mapping of ~60 OFF category tags to the app's categories (dairy,
  meat, fish, vegetables, fruits, bread, grains, frozen food, drinks,
  sweets, sauces); corporate brand names ("COCA-COLA SERVICES SA/NV",
  "ООО …") do not get into the card.

### Changed

- The `INTERNET` permission added to the manifest — the app's only
  network request; the README wording (offline-first, privacy)
  clarified accordingly. DB schema v2 → v3, the migration only adds the
  table; tests now 190 (+21).

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.3.1...v0.4.0
