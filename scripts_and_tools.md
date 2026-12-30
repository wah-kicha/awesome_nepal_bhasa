# Scripts, Fonts, Keyboards, Converters & Standards

Tools and standards supporting **Devanagari (`Deva`)**, **Prachalit Nepal Lipi (`Newa`)**, and **Ranjana** scripts.

## Fonts & Typography

- [EkType/Nithya-Ranjana](https://github.com/EkType/Nithya-Ranjana) *(GitHub)* — Open-source calligraphic **Ranjana** typeface supporting extensive conjuncts, with *Nithya Ranjana DU* (Devanagari Unicode) and *Nithya Ranjana NU* (Newa Unicode) variants.
- [Google Noto Sans Newa](https://fonts.google.com/noto/specimen/Noto+Sans+Newa) — Open-source sans-serif font covering the Unicode Newa block (`U+11400–U+1147F`) for cross-platform OS and web rendering.
- [Callijatra (`newa-font-switch-widget`)](https://github.com/callijatra) *(GitHub)* — Web widgets and script utilities by the Callijatra Foundation for viewing pages in Ranjana and Nepal Lipi.

## Keyboards & Input Methods

- [Ampixa/nepa-keyboard](https://github.com/Ampixa/nepa-keyboard) *(GitHub)* — Open-source offline keyboard project for languages/scripts of Nepal, including Devanagari ↔ Newa / Prachalit mapping tables and orthography rules.
- Keyman: [Newa Traditional](https://keyman.com/keyboards/newa_traditional) & [Newa Romanized](https://keyman.com/keyboards/newa_romanized) — Cross-platform input methods (Windows, macOS, Linux, Android, iOS, and browser via KeymanWeb) for typing Unicode Newa (`U+11400–U+1147F`).
- Linux IBus / Fcitx (`m17n-db`, `ibus-m17n`, `fcitx-m17n`) — Regional traditional and romanized input layouts integrated via `m17n`.

## Converters & Legacy Font Tools

- [Ampixa/nepal-ttf2utf](https://github.com/Ampixa/nepal-ttf2utf) *(GitHub)* — Legacy ASCII-font (Preeti, Kantipur, specialized Nepali/Newari TTF sets) to Unicode conversion package.
- [nepalbhasa.org](https://nepalbhasa.org/) & [Callijatra Foundation](https://callijatra.org.np/) — Browser-based Devanagari ↔ Nepal Lipi / Ranjana conversion tools.

## PyPI & npm Packages *(Multilingual with `new` / `Newa` / `Ranjana` / Nepal Sambat Support)*

- **PyPI (`pip`)**:
  - [aksharamukha](https://pypi.org/project/aksharamukha/) *(v2.3)* — Script conversion/transliteration across 120+ scripts including **Newa (Nepal Bhasa)** and **Ranjana (Lantsa)**.
  - [indic-transliteration](https://pypi.org/project/indic-transliteration/) *(v2.7.6)* — Transliteration and legacy font conversion toolkit (Rust cores via `sanscript`).
  - [bpemb](https://pypi.org/project/bpemb/) *(v0.3.6)* — Pre-trained Byte-Pair Encoding subword embeddings in 275 languages including **Newari (`new`)**.
  - [pix2text](https://pypi.org/project/pix2text/) *(v1.1.7)* — Open-source layout/formula/text OCR tool listing **Newari (`new`)** support.
- **npm**:
  - [@indic-transliteration/sanscript](https://www.npmjs.com/package/@indic-transliteration/sanscript) *(v2.0.1)* — WebAssembly-backed transliteration library with `newa` and `ranjana` schemes.
  - [nepali-calendar-panchang](https://www.npmjs.com/package/nepali-calendar-panchang) *(v1.0.2)* — Bikram Sambat / Gregorian / Panchang library including **Nepal Sambat** calculations.
  - [@opensourcenepal/nepali-calendar-angular](https://www.npmjs.com/package/@opensourcenepal/nepali-calendar-angular) *(v1.3.0)* — Angular calendar component supporting **Nepal Sambat** display.

## OCR Pipelines

- [anisharyal09/Lipi-Snap](https://github.com/anisharyal09/Lipi-Snap) *(GitHub)* — Deep-learning OCR pipeline for full-word Ranjana script recognition.
- [Pracalit Manuscript OCR Model (Zenodo)](https://doi.org/10.5281/zenodo.6967421) — Transkribus/PyLaia model + ground truth for 16th–19th century manuscripts.

## Unicode, Language Codes & Localization Standards

- **ISO 639-3**: [`new`](https://iso639-3.sil.org/code/new) (Newari / Nepal Bhasa), [`nwc`](https://iso639-3.sil.org/code/nwc) (Classical Newari), [`nwx`](https://iso639-3.sil.org/code/nwx) (Middle Newar)
- **Glottocode**: [`newa1246`](https://glottolog.org/resource/languoid/id/newa1246) (Newar / Kathmandu Valley Newari)
- **Unicode Block**: [Newa (`U+11400–U+1147F`, PDF Code Chart)](https://www.unicode.org/charts/PDF/U11400.pdf) (Supplementary Multilingual Plane)
- **BCP 47 script tags**: `new-Deva` / `new_Deva` (Devanagari), `new-Newa` / `new_Newa` (Prachalit Nepal Lipi)
- **Unicode CLDR**: [unicode-org/cldr](https://github.com/unicode-org/cldr) — Locale data for `new` (sorting, formatting, localization)
- **r12a Newa Orthography Notes**: [r12a.github.io/scripts/newa/new.html](https://r12a.github.io/scripts/newa/new.html) — W3C-linked orthography, shaping, and layout reference for Newa script.
- **ScriptSource — Newa**: [scriptsource.org (`Newa`)](https://scriptsource.org/cms/scripts/page.php?item_id=script_detail&key=Newa) — SIL Global technical reference for the Newa script.
- **Omniglot — Ranjana Script**: [omniglot.com/writing/ranjana.htm](https://www.omniglot.com/writing/ranjana.htm) — Overview of Ranjana writing system glyphs and historical background.
