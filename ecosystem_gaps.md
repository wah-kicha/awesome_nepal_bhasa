# Known Ecosystem Gaps (Open Opportunities)

As of December 2026, live searches show the following resources are still **missing or very sparse** for Nepal Bhasa / Newari (`new`):

- **Dedicated Newari NLP packages (`pip` / `npm`)**: Multilingual packages already support `new` / `Newa` / `Ranjana` / Nepal Sambat (see [scripts_and_tools.md](scripts_and_tools.md): `aksharamukha`, `bpemb`, `pix2text`, `@indic-transliteration/sanscript`, `nepali-calendar-panchang`), **but no standalone Nepal Bhasa–focused tokenizer, normalizer, stemmer, POS tagger, or Devanagari `new`-vs.-`nep` language-ID library exists yet**.
- **Universal Dependencies (UD) treebank**: Neighboring Nepali has official UD treebanks (`UD_Nepali-BK`, `UD_Nepali-NPP`), but no standalone primary Newari UD treebank exists yet.
- **UniMorph**: No curated standalone Newari morphological paradigm table yet.
- **Open-source spellchecker & WordNet**: No mature public Hunspell/`spylls` dictionary or Open English WordNet (`oewn`)–linked Newari/Nepali WordNet table yet *(active work tracked outside this index)*.
- **Large open Devanagari parallel corpus (`new_Deva` ↔ `nep_Deva`)**: Existing public repos are mostly small CSVs or phrase lists rather than large sentence-aligned, POS/condition-tagged translation corpora.
- **Dedicated open TTS voice**: No mature open-source Text-to-Speech voice specifically trained for Nepal Bhasa (`new_Deva`).
