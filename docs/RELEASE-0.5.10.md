# Smart Fridge & Chef Planner 0.5.10 — Release APKs split per architecture

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.5.10.ru.md) | English

### Changed

- **Release APKs split by architecture** (`--split-per-abi`): instead
  of one universal ~104 MB file there are now three — `arm64-v8a`
  (~36 MB, most phones), `armeabi-v7a` (~28 MB, older devices),
  `x86_64` (~39 MB, emulators and PCs). A phone installs only its own
  architecture, so the download shrinks roughly threefold. The release
  description carries a hint on which file to download. The app itself
  did not change: the code, the capabilities and the signing key are
  the same.

### Technical

- `release.yml`: the `flutter build apk --release --split-per-abi`
  build, a signature check for each of the three APKs, publishing of
  all three `SmartFridge-<version>-<architecture>.apk` files to the
  GitHub Release.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.5.9...v0.5.10

### Which APK to download
- `SmartFridge-0.5.10-arm64-v8a.apk` — most phones (2016+)
- `SmartFridge-0.5.10-armeabi-v7a.apk` — older devices
- `SmartFridge-0.5.10-x86_64.apk` — emulators and PCs
