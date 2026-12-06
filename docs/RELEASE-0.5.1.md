# Smart Fridge & Chef Planner 0.5.1 — Deduction after Cooked and a picker for QR sharing

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.5.1.ru.md) | English

### Added

- **Product deduction after "Cooked"** (the "eaten" logic): the recipe
  card gained a "Cooked — subtract from the fridge" button. The app
  itself proposes what to deduct: ingredients are matched by the same
  keys as in the planner; the most perishable is deducted first (FIFO
  by expiry); weighed items — by exact grams (g/kg/ml/l, 1 ml ≈ 1 g),
  countable — one piece by default. Every line has a checkbox and (for
  piece-based items) a stepper — automatic mode by default, manual
  control right beside it: uncheck the box and the item will not be
  touched. An item zeroed out goes to "eaten" (the history is
  preserved). "Cook" deducts nothing — the food has not been spent yet;
  the manual swipe in the fridge works as before. If one product
  covers several ingredients, the deductions are shown as one line,
  and the remainder is computed by the engine — not by subtracting
  from the initial mass. Pantry items (salt, spices) are not deducted.
- **A "what to transfer" picker in the QR exchange**: before the code
  is shown — a list of "All uneaten" (the default, as before),
  "Perishables (≤3 days)" and "Select manually" — a screen with
  checkboxes, "select all / clear all", a counter and a "Transfer: N"
  button. It is convenient for a family to transfer everything except
  what has already been eaten, or only what is about to spoil.
- The QR screen now shows the number of products being transferred.

### Changed

- Tests: 287 (+16: the deduction engine 13 — exact grams, FIFO,
  pieces, demand accumulation, the pantry skipped, integration with
  60 real recipes; the controller 3 — partial/full deduction,
  skipping nonexistent ids).

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.5.0...v0.5.1
