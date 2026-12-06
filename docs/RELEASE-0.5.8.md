# Smart Fridge & Chef Planner 0.5.8 — Price sources: Mercadona / Aldi Süd / Wegmans

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.5.8.ru.md) | English

### Added

- **Price sources — Mercadona / Aldi Süd / Wegmans (an experiment)**:
  the country list extended from 3 to 6; all the new sources are built
  into the shared v0.5.6 contract (`PriceHit`, `pickBestPriceHit`,
  honest fallbacks) — one is selected in settings, and the product
  form and the card work with it identically.
  * **Mercadona (Spain)** — the open tienda.mercadona.es catalog
    without keys. The catalog has no search endpoint, so the product
    index (26 top-level → 152 first-level categories) is assembled
    once right on the device (~20–40 s), cached in memory and
    SharedPreferences, and then answers instantly; refreshed in the
    background every 3 days. The prices are warehouse-level (no store
    selection), the search by name.
  * **Aldi Süd (Germany)** — the public search of api.aldi-sued.de
    (`/v3/product-search`): the shelf prices of the whole chain, no
    store selection, no keys. Akamai blocks VPN and datacenter IPs —
    on a block the price is simply not prefilled (the Pyaterochka
    pattern). No custom User-Agent is sent: the API rejects an
    overridden UA.
  * **Wegmans (USA)** — the official open API (developer.wegmans.io):
    the user themselves gets a subscription-key for free and pastes it
    in settings (stored only on the device), picks a store from the
    list (~110 stores in the US Northeast), the prices — of the
    specific store. The search is two-step: /products/search → the
    prices of the first 4 sku.
- Fixed the version mismatch in "About" (constants.dart had lagged
  behind pubspec since v0.5.7).

### Technical

- `lib/scan/mercadona_lookup.dart`: the category parser (a recursive
  traversal of `categories`/`products`,
  `price_instructions.unit_price` — the price per package,
  `previous_unit_price` — before the discount), a compact index
  encoding (~7 000 products in SharedPreferences), the assembly with a
  100 ms pause between categories, single-flight guaranteeing one
  assembly, a TTL of 3 days with a background refresh (the search
  answers on the old index without waiting for the network).
- `lib/scan/aldi_lookup.dart`: the JSON API parser (the prices in
  whole eurocents: `amountRelevant` takes priority over `amount`;
  `wasPriceDisplay` "2,49 €" — the German format in oldPrice;
  `notForSale` ≠ "not on the shelf", `discontinued` — skip), the
  allowed page limits {12,16,24,30,32,48,60}, an error envelope
  `{"errors":[]}` with HTTP 200 treated as "unavailable", not "empty".
- `lib/scan/wegmans_lookup.dart`: api-version=2018-10-18 and the
  subscription-key as a query parameter (the official Wegmans.io
  collection); the stores/search/prices parsers are resilient to
  schema variance (store/storeNumber, the address as an object or a
  string); a price of an individual sku, when not obtained, does not
  invalidate the whole search (except 401/403 → auth).
- The DB schema unchanged: the `price_source` values extended
  (`mercadona` / `aldi` / `wegmans`). +28 tests (366 in total):
  parsers on fixtures (Mercadona — a real catalog response, Aldi — the
  schema from the open aldiscount sources, Wegmans — per the official
  documentation), the index assembly and persistence,
  URL/headers/parameters (including the absence of a User-Agent for
  Aldi), auth/blocked/network.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.5.7...v0.5.8
