# Smart Fridge & Chef Planner 0.5.2 — Stable APK signing: updates install over the old build

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.5.2.ru.md) | English

### Fixed

- **A stable APK signature — updates install on top again**. It turned
  out that the `KEYSTORE_BASE64` secret in GitHub Actions was empty:
  Gradle silently signed every release with the runner's random debug
  key, so Android refused to update the app ("app with a conflicting
  signature"). Releases are now signed with a permanent key (valid
  until 2054); CI got checks: fail fast without a key and a
  verification of the built APK's certificate fingerprint against the
  key — a keyless build is impossible.

### Important upgrade note

- One-time: **uninstall the old app** and install 0.5.2 anew — the old
  install is signed with the lost random key, and no build can install
  on top of it. The product list is erased on uninstall. All future
  updates (0.5.3 onwards) will install on top without an uninstall.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.5.1...v0.5.2
