# Smart Fridge & Chef Planner 0.5.3 — Fix: products were not saved via the Save button

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.5.3.ru.md) | English

### Fixed

- **The product was not added by the "Save" button** — the bug existed
  since Step 3 itself: the form returned a filled product, but the
  calling code lost it (the form helper was declared as `Future<void>`
  and did not hand out the result). It affected every input path:
  manual adding, adding after a barcode scan (with the Open Food Facts
  auto-lookup and without), card editing by tap, and editing from the
  "duplicate" dialog. Until now, products reached the fridge only via
  an OCR receipt and a QR transfer — their saving is their own.
- Now every path saves the product to the database, and the result is
  visible via a snackbar: "Added to the fridge", "Changes saved", a
  warning about a busy barcode, or a save error.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.5.2...v0.5.3
