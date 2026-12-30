# Datasets, Corpora & Multilingual Archives

Curated datasets for **Nepal Bhasa (Newari / `new` / `new_Deva`)** organized by modality and task.

## Dedicated Newari Text Corpora

- [sapradhan/nepalbhasa-corpus](https://github.com/sapradhan/nepalbhasa-corpus) — Scraped Nepal Bhasa Mandal and Nepal Bhasa Times corpus *(needs data updates)*.
- [DOAIxILPRL-KU/newari_test](https://huggingface.co/datasets/DOAIxILPRL-KU/newari_test) *(Hugging Face)* — Compiled Newari text data for LLM pretraining.
- [Literature scraped text corpus for Newari language](https://www.kaggle.com/datasets/prageshshrestha/literature-scraped-text-corpus-for-newari-language) *(Kaggle)* — Text-only corpus combining Nwāchā Munā transcripts (no audio) with digitized older Newari literature.
- [Hugging Face `nepal-bhasa` datasets](https://huggingface.co/datasets?search=nepal-bhasa) & [`new` language tag](https://huggingface.co/datasets?other=new) — Includes community low-resource text/NER uploads (e.g. contributor `SughamKharel`).

## Large Multilingual Corpora Containing `new_Deva` / `new`

- [FineWeb-2](https://huggingface.co/datasets/HuggingFaceFW/fineweb-2) *(Hugging Face)* — Common Crawl–based multilingual corpus with a `new_Deva` split (used for Newari tokenizers and adapted small models).
- [MADLAD-400](https://huggingface.co/datasets/allenai/MADLAD-400) *(Hugging Face / AllenAI & Google)* — Audited 400+ language corpus including `new_Deva`; also leveraged by Wikimedia **MinT** for Newari Wikipedia translation.
- [Glot500](https://huggingface.co/datasets/cis-lmu/Glot500) *(Hugging Face / CIS-LMU)* — 500+ language corpus and model suite covering low-resource `new_Deva` (paired with **GlotLID** language ID).
- [Goldfish (`fish-food`)](https://huggingface.co/datasets/goldfish-models/fish-food) *(Hugging Face)* — Monolingual low-resource dataset/model family pooling sources including Glot500, OSCAR, Wikipedia dumps, and MADLAD-400.
- **Omnilingual ASR** — Speech dataset tagging Newari in Devanagari as `new_Deva`.
- **Newar Wikipedia dumps** (`new.wikipedia.org`) — Wikimedia XML dumps frequently reused across OPUS, WikiMatrix, and low-resource pretraining.
- **OSCAR / CulturaX / HPLT** — Large Common Crawl / Internet Archive web corpora pooled alongside the above for low-resource language modeling.

## Word-Level Data, Dictionaries & Comparative Linguistic Databases

- [Wordlist of Contemporary Kathmandu Newari](https://doi.org/10.5281/zenodo.815581) *(Zenodo)* — Digital wordlist compiled by Ulrike Köhler from *A Dictionary of Contemporary Newari, Newari–English* (Köhler & Shresthacarya, 1994).
- [Wordlist of Dolakha Newar](https://doi.org/10.5281/zenodo.815510) *(Zenodo)* — Electronic wordlist accompanying Carol Genetti's *A Grammar of Dolakha Newar*.
- [lexibank/liunewari](https://github.com/lexibank/liunewari) *(GitHub / CLDF)* — Comparative wordlist across 4 Newari varieties, 180 Concepticon concepts (`Sagart-2019-250`), 800+ lexemes, BIPA/CLTS phonetic transcription *(Romanized/IPA)*.
- [cldf-datasets/wals](https://github.com/cldf-datasets/wals) *(GitHub / CLDF)* & [WALS Online — Newari (Kathmandu)](https://wals.info/languoid/lect/wals_code_new) — World Atlas of Language Structures typological entries for Newar (`newa1246`).
- [PHOIBLE — Newar (`newa1246`)](https://phoible.org/languages/newa1246) — Phonological inventory database detailing Newar consonants and vowels.
- [lexibank/lexibank-analysed](https://github.com/lexibank/lexibank-analysed) *(GitHub / CLDF)* — Cross-linguistic Sino-Tibetan lexical aggregations including Newar.
- [STEDT (Sino-Tibetan Etymological Dictionary and Thesaurus)](https://stedt.berkeley.edu/) — UC Berkeley historical-comparative database covering Classical and Modern Newari lexical items and sound correspondences.
- [Glottolog (`newa1246`)](https://glottolog.org/resource/languoid/id/newa1246) — Genealogical classification, dialect profiles (Kathmandu Valley & Dolakha Newari), and bibliographic index.
- [mdhrsimon/Nepal-Bhasa-Learning (Newari_Dataset)](https://github.com/mdhrsimon/Nepal-Bhasa-Learning/tree/main/backend/newa_bhasa/Newari_Dataset) *(GitHub)* — Basic Newari words with images, app-ready.
- [asis2016/nepalbhasa.io (dictionary.csv)](https://github.com/asis2016/nepalbhasa.io/blob/main/assets/dictionary/dictionary.csv) *(GitHub)* — Sample dictionary CSV.

## Parallel & Phrase Datasets

- [drishyakarki/newari-english-bilingual-Translation](https://github.com/drishyakarki/newari-english-bilingual-Translation/blob/main/data/english-newari.csv) *(GitHub)* — English–Newari bilingual CSV.
- [prajapati-ramesh/flickr8k-NepalBhasa-captions-dataset](https://github.com/prajapati-ramesh/flickr8k-NepalBhasa-captions-dataset) *(GitHub)* — Nepal Bhasa image captions translated from Flickr8k English captions.
- [nepalbhasadev/nepalbhasa](https://github.com/nepalbhasadev/nepalbhasa) *(GitHub)* — Nepal Bhasa dictionary database.
- [Suwarn/paleswan-pukhu](https://github.com/Suwarn/paleswan-pukhu) *(GitHub)* — Repository of documents related to Nepal Bhasa and its script.
- [ilprl-docse/Nwacha_Muna_A_Newari_ASR_Dataset](https://huggingface.co/datasets/ilprl-docse/Nwacha_Muna_A_Newari_ASR_Dataset) *(Hugging Face)* — Direct HF dataset repo for Nwāchā Munā Newari ASR.
- [rishi70612/NEWARI](https://huggingface.co/datasets/rishi70612/NEWARI) *(Hugging Face)* — Community Newari dataset upload.
- [34data/newari-song](https://huggingface.co/datasets/34data/newari-song) *(Hugging Face)* — Newari song audio/text dataset.
- [sujankhatiwada4x/English_to_Newari_translator](https://github.com/sujankhatiwada4x/English_to_Newari_translator/blob/main/big_dataset_clean.txt) *(GitHub)* — Cleaned English-to-Newari parallel text file.
- [prabhashj07/newari_dataset (technology domain)](https://github.com/prabhashj07/newari_dataset/blob/main/data/domains/technology/data_technology.json) *(GitHub)* — Domain-specific technology dataset (JSON).
- [matinasawr/Newari](https://github.com/matinasawr/Newari/tree/main) *(GitHub)* — Community attempt at Wiktionary-derived Newari data.
- [OPUS](https://opus.nlpl.eu/) & [Tatoeba (`new` — Newari)](https://tatoeba.org/en/sentences/show_all_in/new/none) — Community-contributed parallel sentences and Wikimedia-derived bitexts for low-resource languages (`new`).
- [UDHR (`new`) — OHCHR](https://www.ohchr.org/en/human-rights/universal-declaration/translations/newar) — Official UN / OHCHR Universal Declaration of Human Rights translation in Newari (Nepal Bhasa).
- [eBible (`new`)](https://ebible.org/find/details.php?id=new) — Digital Newar/Newari Bible texts (Nepal Bible Society / Wycliffe Bible Translators).
- [Translatewiki.net (`new`)](https://translatewiki.net/wiki/Category:Kathmandu_Valley_Newar) — Open-source software UI localization strings in Nepal Bhasa (`नेपाल भाषा`).

## Speech & ASR

- **Mozilla Common Voice (`new`)** — Open-source community voice collection tracking for Newari (`new`).
- [ilprl/nwacha-muna](https://github.com/ilprl/nwacha-muna) *(GitHub)* & [Nwāchā Munā Collection](https://huggingface.co/collections/ilprl-docse/nwacha-muna) *(Hugging Face)* — **Nwāchā Munā** manually transcribed Devanagari speech corpus (~5.39 hrs, 5,727 utterances across Patan, Banepa, Dhulikhel, Panauti; KU ILPRL). Paper: [arXiv:2603.07554](https://arxiv.org/abs/2603.07554).
- [Diaspora Kathmandu Newar 2019](https://doi.org/10.5281/zenodo.10611827) *(Zenodo)* — Audio/video recordings and transcriptions of Kathmandu Newar in diaspora (London; Nathan Hill & Alexander James O'Neill).
- [PrageshShrestha/newari_dataset (all_sentence.txt)](https://github.com/PrageshShrestha/newari_dataset/blob/main/all_sentence.txt) *(GitHub)* — Sentence list used alongside ASR work.

## OCR, Scripts & Manuscripts

- [OCR Model and Ground Truth for Pracalit (16th–19th c. Manuscripts)](https://doi.org/10.5281/zenodo.6967421) *(Zenodo)* — Ground truth and Transkribus/PyLaia models for historical Sanskrit and Newar manuscripts in Prachalit script.
- [Ranjana script 64×64 (Jen Bati)](https://www.kaggle.com/datasets/jenbati/ranjana-script-64) *(Kaggle)* — Character-recognition image dataset for Ranjana consonants, vowels, and numerals.
- [Ranjana Lipi Dataset (Shyboy123maharjan)](https://www.kaggle.com/datasets/shyboy123maharjan/ranjana-lipi) *(Kaggle)* — Isolated Ranjana Lipi character images covering vowels, consonants, and numerals.
- [Nepal Script Text Dataset (Svarnimn)](https://www.kaggle.com/datasets/svarnimn/nepal-lipi-text-recognition-dataset) *(Kaggle)* — Text/character dataset for traditional Nepal Script recognition.
- **Ranjana Script Handwritten Character Dataset (RHCD)** — Public handwritten character dataset introduced by Bati & Dawadi (2023) for CNN recognition *(see [papers.md](papers.md))*.
- **Nepal Script Ancient Artifacts Dataset** — 5,200+ text lines from stone inscriptions, manuscripts, and copper plates *(see [papers.md](papers.md))*.

## Images & Culture

- [sushanttwayana/Newari_Food_Detection_Classification_YOLO_Resnet](https://github.com/sushanttwayana/Newari_Food_Detection_Classification_YOLO_Resnet/tree/main/app/images) *(GitHub)* — Newari food images for detection/classification.
- [sujatashiwakoti/Foodify](https://github.com/sujatashiwakoti/Foodify/tree/main/foodify/assets/images/products) *(GitHub)* — Newari food/product images.

## Calendar

- [dyo78/Newari-calendr](https://github.com/dyo78/Newari-calendr/blob/main/script.js) *(GitHub)* — Nepal Sambat / Newari calendar reference data and JS logic.
