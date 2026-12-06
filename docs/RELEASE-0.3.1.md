# Smart Fridge & Chef Planner 0.3.1 — Localized app name, license change and APK naming

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.3.1.ru.md) | English

### Changed

- **The app name is localized**: "Smart Fridge" when the system language
  is Russian, Smart Fridge in the rest (Android: `@string/app_name` with
  `values` / `values-ru`; iOS: `CFBundleDisplayName` +
  `InfoPlist.strings` en/ru).
- **The APK in releases** is now named `SmartFridge-<version>.apk`
  (was `app-release.apk`).
- **The "Region" line removed from the profile**: it did not affect app
  behavior (seasonality is not implemented); the `region_name` field in
  the DB is kept as a reserve. Along the way, the outdated planner
  placeholder strings ("Steps 2–3") were removed from the localizations.
- **The license replaced**: Apache-2.0 removed (the `LICENSE` file
  deleted), the code — view-only (the "Rights" section in the README,
  NOTICE); the app is provided without warranty, and the author is not
  liable for problems arising from use.
- **All releases are published as pre-releases** (the `--prerelease`
  flag in the workflow; the live v0.3.0 release marked retroactively).

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.3.0...v0.3.1
