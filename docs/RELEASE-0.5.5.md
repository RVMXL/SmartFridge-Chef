# Smart Fridge & Chef Planner 0.5.5 — Pyaterochka prices (experimental)

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.5.5.ru.md) | English

### Added

- **Pyaterochka prices (an experiment)** — the second data source after
  Open Food Facts. Enabled in settings: a toggle + the store's SAP
  code (4 characters, e.g. `35XY`). When a product is added the price
  is prefilled automatically: a search by name right from the device
  (the request to the 5ka.ru catalog goes from the user's IP —
  Pyaterochka's WAF only lets "home" IPs through, server-side bridges
  are impossible in principle). Under the form it shows which product
  matched; the price is also visible in the fridge card. Manual price
  entry is always available, the feature is off by default.
- An honest fallback: on a block (a VPN enabled — Pyaterochka blocks
  VPN IPs too), no network, or an empty result the price is simply not
  prefilled, everything else works as before. The price source is
  saved to the database (`pyaterochka` / `manual`) together with the
  update moment.

### Technical

- DB migration v5 → v6: the `products.price`, `price_updated_at`,
  `price_source` columns (addition only, the data untouched).
- The new `PyaterochkaService` (`lib/scan/pyaterochka_lookup.dart`):
  web-front headers (`x-device-id` — an anonymous uuid generated
  locally; `x-app-version`; `x-platform`; `x-tenant-id`), detection of
  the WAF HTML stub and non-200 as "unavailable", a result parser and
  a deterministic match selection by name tokens (more popular —
  higher). The tests parse a real catalog response (a fixture from a
  phone, Task 14): +14 tests (317 in total).

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.5.4...v0.5.5
