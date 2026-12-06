# Smart Fridge & Chef Planner 0.6.2 — Audit wave 3 and Russian receipt OCR

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.6.2.ru.md) | English

Wave 3 of the external audit (38 P4s) + the users' main request:
Russian OCR (OCR-1 — closed for real, not by a limitation). DB schema —
unchanged (v9); tests 425 → 460+.

### Added

- **Russian receipt OCR (OCR-1)**: ML Kit Text Recognition v2 supports
  only latin/chinese/devanagari/japanese/korean — Cyrillic is not in
  the list (the Russian support from Translation/Language ID does not
  extend to OCR). A second engine — **Tesseract** with the
  `tessdata_fast rus` model (3.7 MB, Apache-2.0, on-device):
  `AutoOcrEngine` tries Tesseract first (Cyrillic in the text → the
  result is taken immediately), the fallback — ML Kit latin for Latin
  script; the quality is compared by the number of items the receipt
  parser recognizes. Enabled via the receipt screen, no settings;
  ~+8 MB per ABI in the APK (the Tesseract native libraries).
- **The receipt currency (SCAN-2)**: ₽/руб/р., $/usd, €/eur/евро,
  ₸/тенге, £/gbp are recognized in the receipt text (word boundaries:
  "рубашка" does not yield RUB, "евросеть" — EUR); the currency
  reaches the products from the receipt.
- **Whole prices without kopecks (SCAN-4)**: "МОЛОКО 89" is recognized
  as the price 89; 1 digit and 4+ digits (article numbers) are not
  taken for a price.
- **Plan history pagination (DATA-5)**: `PlanDao.listPlans(offset:)` —
  plans older than 30 are no longer "in the database but unreachable".
- **The QR collector (SHARE-4)**: page receiving is extracted into
  `QrChunkCollector` — a new transfer with the same page count no
  longer "sticks" on the broken one's slots (the same page with
  different content restarts the collection), a shortfall is reset by
  a 45 s timeout.
- **A test counter in CI (TEST-3)**: a `test_count` artifact — the
  actual number of tests is published by CI, the README stores no
  unverifiable number.
- **Positive commitments (LEG-7)**: the "user's personal key" scheme
  of Kroger/Wegmans complies with the terms of their developer
  programs; LEG-10: a note on checking the "Smart Fridge" trademark
  upon commercialization (README).

### Fixed

- **The planner**: the jitter is determined by the pair "dish × slot ×
  seed" (FNV-1a) — previously it depended on the candidate traversal
  order (AI-6); `LocalLlmPlanner` — a live link of the planner chain
  in main.dart, not a dead skeleton (AI-8); "I don't like salt" no
  longer excludes beans — comparison by tokens, not by substring
  (AI-10); has_fish=false for 32 crustacean/mollusc recipes
  (shrimp/squid are not fish; the generator fixed in sync) (REC-4);
  the invariant test "no dead dictionary keys" — 7 "unused" keys live
  in barcode categorization (REC-5).
- **The data**: lazy DB opening under a Future lock — the double open
  at startup is no longer a race (DATA-3); `ProfileDao.save` itself
  preserves created_at of the existing row (DATA-4).
- **The network/price sources**: the values that land in the URL PATH
  (the OFF barcode, the Pyaterochka SAP code, a Wegmans store/sku) are
  validated as digits (NET-4); `throwNetwork` distinguishes network
  and unexpected→unknown instead of the dead identical branch (NET-5);
  Wegmans `wasPrice/promoPrice` → oldPrice — discounts are visible as
  "was/now" (NET-8); Aldi "1.199,00 €" is no longer 1.199 € — the
  German thousands format (NET-9).
- **Receipts**: "0 х Молоко" yields no zero items (SCAN-3).
- **QR/sharing**: a mismatch of the "n" header with the facts = a
  broken transfer (SHARE-3); a broken date is no longer "today" — the
  item is dropped and counted in `invalidCount` (SHARE-2); manual
  navigation turns off QR auto-scroll (UI-14).
- **UI/accessibility**: "g" in the shopping list from ARB (UI-10); the
  calorie-field range = the slider's 1200–3500 (UI-11); the
  manual-entry dialog controller is disposed (UI-12); unchecking the
  last chip of push days explains the refusal instead of staying
  silent (UI-13); TalkBack actions "eaten"/"delete" on the fridge
  cards (UI-15); the Wegmans key is masked (SEC-3).
- **The reminders**: `granted ?? true` → `?? false` — a platform null
  is not counted as granted (NOTIF-5); the dates in pushes are
  localized — `initializeDateFormatting('ru')` at startup, the ISO
  fallback view is no longer permanent (ST-3); `refresh()` with
  unchanged inputs does not do a full push resync — a fingerprint of
  products/settings/locale/day (ST-6).
- **The infrastructure**: gradle 4G/1G instead of the 8G/4G that did
  not fit the runners (PLAT-5); SECURITY.md stopped hardcoding the
  version; poll_gh_runs.py takes the token from GH_TOKEN, not from the
  remote URL (INFRA-7); the adaptive icon (PLAT-3) and the OFF UA with
  kAppVersion (PLAT-4) were closed in waves 1–2 — noted.

### Technical

- `flutter_tesseract_ocr` 0.4.31 (BSD-3) + tesseract4android
  (Apache-2.0) + tessdata_fast rus (Apache-2.0) — NOTICE extended, the
  transitive licenses listed (LEG-8).
- The DB schema unchanged (v9); the receipt parser's public API
  extended (`parseReceiptDetailed`), `parseReceipt` kept.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.6.1...v0.6.2

### Which APK to download
- `SmartFridge-0.6.2-arm64-v8a.apk` — most phones (2016+)
- `SmartFridge-0.6.2-armeabi-v7a.apk` — older devices
- `SmartFridge-0.6.2-x86_64.apk` — emulators and PCs
