# Smart Fridge & Chef Planner 0.4.2 — Category and shelf life guessed from the product name

[Русский](https://github.com/RVMXL/SmartFridge-Chef/blob/main/docs/RELEASE-0.4.2.ru.md) | English

### Changed (shelf-life prefill on scan)

- **The category is guessed from the product name when Open Food Facts
  returned no tags**: previously the form put in the generic "other" in
  this case (+14 days) — it looked like "the shelf life was not
  prefilled". Now "Milk sausages" get the "meat" category (+3 days),
  "Dumplings" — frozen food (+180), "Orange juice" — drinks (+180),
  "Milk" — dairy (+7): the same dictionary is used as for recipe
  matching, plus a separate list of category stems (sausages, frozen
  food, drinks, confectionery). Stems are matched as word prefixes —
  "seaweed" will not turn into a fruit drink, "sauerkraut" — into
  kvass.
- The guessed category is cached together with the name: a repeat scan
  of the same barcode works offline and immediately with the right
  shelf life.

**Full Changelog**: https://github.com/RVMXL/SmartFridge-Chef/compare/v0.4.1...v0.4.2
