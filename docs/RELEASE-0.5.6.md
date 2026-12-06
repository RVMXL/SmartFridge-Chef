# Smart Fridge & Chef Planner 0.5.6 — Price sources: Pyaterochka / Kroger / Open Prices

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.5.6.ru.md) | English

### Added

- **Price sources — Pyaterochka / Kroger / Open Prices (an
  experiment)**. The v0.5.5 feature became multi-country: one source
  is selected in settings, and the product form and the fridge card
  work with it identically (the shared `PriceHit` contract, a single
  match selection).
  * **Pyaterochka (Russia)** — as in 0.5.5: a search by name, the
    store's SAP code, no keys; a WAF block (VPN) → fallback.
  * **Kroger (USA)** — the official Public API (developer.kroger.com):
    the user creates a free app themselves and pastes the Client
    ID/Client Secret (the keys are stored only on the device), a ZIP
    code → a store picked from the Locations API list, the prices of a
    specific store (promotions: promo → the current price, regular →
    the "old" one). The key limit — 10 000 requests/day (per user, not
    for everyone at once).
  * **Open Prices (worldwide)** — the Open Food Facts project's open
    price database: no keys or registration, a request by the scanned
    barcode, the freshest record (for promotional ones — the "old"
    price). The coverage is crowdsourced and uneven.
- The prefill currency: the symbol at the price field switches with
  the source (₽ / $ / € / …), manual entry — as before, always
  available.
- Honest fallbacks preserved: no network / a block / an empty result /
  the source not configured / no barcode (for Open Prices) — the price
  is simply not prefilled, with a separate status under the field.

### Technical

- The shared sources contract: `lib/scan/price_source.dart`
  (`PriceHit`, `PriceFailReason` — blocked/network/auth,
  `pickBestPriceHit` — the name matching moved here);
  `PyaterochkaService` moved onto it, `KrogerService` added
  (client_credentials with an in-memory token cache, locations +
  products) and `OpenPricesService` (a barcode → the latest prices).
  The DB schema unchanged: the `price_source` values extended
  (`pyaterochka` / `kroger` / `open_prices` / `manual`).
- Settings: a master switch (the same pref key as in 0.5.5) + the
  source + the selected source's configuration; for Kroger — a
  store-picking dialog by ZIP. +20 tests (337 in total): parsers on
  fixtures (Kroger — per the official documentation, Open Prices — a
  real barcode response for Coca-Cola), the token cache, 401/403,
  HTML stubs, request URLs and headers.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.5.5...v0.5.6
