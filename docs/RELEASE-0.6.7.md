# Smart Fridge & Chef Planner 0.6.7 — Grill and steamer + a replaceability review

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.6.7.ru.md) | English

Grill and steamer join the equipment + a review of "is everything
replaceable with a pot and a pan". The owner's directive after the
question "what other equipment is used in the recipes?": (1) analyze
whether every recipe with specific equipment can be cooked on a
standard pot and pan — the explicitly unimplementable ones are
excluded; (2) add the grill and the steamer to the enum, but only as a
mark — their absence is always solvable.

### Database review (scan 2026-10-31, 554 recipes)

- Honestly replaceable by a pot/pan: all the oven dishes for 1–2
  servings (the cutlets are pan-fried, "in a mold" — stewed under a
  lid, the baked fruits — simmered), all 11 blender dishes (a masher/a
  sieve), all 6 toasts (their own steps name a dry pan), all 20 grill
  and all 41 steamed recipes (a pan / a pot with a lid and water);
- exactly two non-substitutable recipes — "Oat cookies with banana"
  (4 servings) and "Apple charlotte" (6): dough is not cooked on a
  stovetop. They were already excluded by the `kOvenBigServings = 4`
  threshold — the rule was confirmed by the review and left unchanged.

### Added

- **Grill and steamer in the enum** (`KitchenEquipment.grill/steamer`):
  chips in onboarding, the profile and the "Kitchen equipment" screen
  (5 instead of 3); the step-derivation keys — "грил*" (without the
  soft sign: the database has "на грилЕ" — the key "гриль" would have
  found no recipe) and "пароварк*" / "на пару" with lookahead
  protection against "на пару минут" (a time, not cooking; no such
  phrases in the database); always replaceable — the "what to
  substitute it with" mark, the dish is never excluded;
- **the equipment list migration** (format v1 → v2): v0.6.4–0.6.6
  wrote a bare key array into `user_profile.equipment` —
  grill/steamer chips did not exist back then, so their absence did
  not express a choice; therefore, on reading the array, both are
  added conservatively (the shellfish precedent, LEG-2); an empty
  array is untouched ("nothing selected" — a deliberate choice). From
  v0.6.7 the object `{"v":2,"owned":[…]}` is written — unchecked boxes
  survive a restart, and the migration does not fire again;
- l10n: `equipmentGrill`/`equipmentSteamer`,
  `equipmentSubstGrillShort` (a pan) / `equipmentSubstSteamerShort` (a
  pot with a lid) — ru and en.

### Tests

- derivation: "обжарьте на гриле" → grill, "готовьте на пару" /
  "в пароварке" → steamer, "на пару минут" → empty (lookahead), "на
  пару 20 минут" → steamer;
- gaps: grill/steamer are always replaceable (8 servings does not
  block);
- control recipes r0144 (grill), r0272 (steam), r0330 (oven+steamer);
  database invariants: 20 grill and 41 steamed;
- migration: a v1 array +grill/+steamer, an empty one untouched, a v2
  object read as is, null stays null.

Previous changes (cumulative from 0.6.3) — in the v0.6.6 release
description: the 0.6.3–0.6.5 releases were not built (the tags broke
off at v0.6.2).

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.6.6...v0.6.7

### Which APK to download
- `SmartFridge-0.6.7-arm64-v8a.apk` — most phones (2016+)
- `SmartFridge-0.6.7-armeabi-v7a.apk` — older devices
- `SmartFridge-0.6.7-x86_64.apk` — emulators and PCs
