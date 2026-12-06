# Security Policy

Русский: [SECURITY.ru.md](SECURITY.ru.md)

## App security model

**Smart Fridge & Chef Planner** — an app with no backend, no
authentication, and no analytics:

- All data (products, nutrition profile) is stored only in the local SQLite
  database in the app's private folder on the device.
- Google backups are disabled (`android:allowBackup="false"`):
  data never leaves the device, including cloud backups and transfer.
- Network requests are only optional automatic lookups, all made straight
  from the device with no intermediary servers: (1) the open Open
  Food Facts API — barcode lookup (only the product code is sent);
  (2) the price source selected in Settings: the Pyaterochka catalog (search
  by name; the query text and an app-generated anonymous device identifier
  are sent), Kroger Public API (requests with the user's own personal keys,
  client_id/secret stored only on the device), Open Prices (by barcode,
  no keys), the Mercadona catalog (Spain; the cache is built on the device
  and stored locally in SharedPreferences), Aldi Süd search (Germany; the
  query text is sent), or the Wegmans API (US; requests with the user's
  personal subscription key, stored only on the device).
  No other requests exist; results are cached locally.
- There are and will be no API keys in the repository or in the app: the menu
  planner runs locally; Kroger and Wegmans keys are only the user's own keys,
  entered by them in Settings and stored locally.
- CI secrets live only in the repository's GitHub Secrets and never reach git.
- Static security analysis: GitHub CodeQL (code scanning) checks the project's
  own Actions workflows for script injection and dangerous triggers
  (`.github/workflows/codeql.yaml`, weekly). CodeQL does not support Dart —
  it is statically checked by `flutter analyze --fatal-infos` in CI; DAO SQL
  queries go only through parameterized `whereArgs`.

## What counts as a vulnerability

- Loss or leakage of user data beyond the device.
- SQL injection into DAO queries (all queries go only through parameterized
  `whereArgs`; raw string interpolation in SQL is forbidden).
- Incorrect handling of external data (barcode, the Open Food Facts response,
  the price source response — Pyaterochka/Kroger/Open Prices/Mercadona/Aldi
  Süd/Wegmans, receipt OCR text) leading to code execution or data
  corruption.
- Bypassing the network restriction: any requests not sanctioned in the
  README.

## How to report

- Open a **Security Advisory** via the repository's "Security" tab —
  a private channel, with no public disclosure of details.
- Or file an issue without sensitive details and follow up in the Advisory.

Response within 7 days. Fixes ship as a separate release with a
CHANGELOG.md entry; researcher credit is at the report author's discretion.

## Supported versions

| Version | Support |
| --- | --- |
| 0.6.x | active development; only the latest minor branch is supported (current release — see CHANGELOG.md/README) |
