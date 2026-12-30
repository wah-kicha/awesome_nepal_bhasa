# AI, NLP, LLM & Speech Projects

Open-source models, pipelines, and research repositories for **Nepal Bhasa (Newari / `new`)**.

## Speech Recognition (ASR)

- [ilprl/nwacha-muna](https://github.com/ilprl/nwacha-muna) *(GitHub)* — Code and training scripts for the **Nwāchā Munā** Devanagari Newari ASR corpus and proximal transfer benchmarks (Kathmandu University ILPRL).
- [ilprl-docse/nwacha-muna](https://huggingface.co/collections/ilprl-docse/nwacha-muna) *(Hugging Face Collection)* — Fine-tuned **NepConformer** checkpoints (including `ilprl-docse/NwachaMuna-NepConformer-FT`, SSL, and augmented variants) trained on Nwāchā Munā.

## Machine Translation, LLMs & Multimodal

- [ampixa/nepa-newa-translator](https://huggingface.co/ampixa/nepa-newa-translator) *(Hugging Face)* — Multi-task hub for Newari–Nepali translation (LoRA-merged Gemma-based models), Newari/Nepali ASR, language identification, and TTS components.
- [Saran-Gangster/nllb-adapted-for-newari-v2](https://huggingface.co/Saran-Gangster/nllb-adapted-for-newari-v2) & [nllb-newari-formal-v1](https://huggingface.co/Saran-Gangster/nllb-newari-formal-v1) *(Hugging Face)* — NLLB models adapted for Newari translation.
- [MKSHRESTHA/Gemma-3-270m_Newari_autocomplete](https://huggingface.co/MKSHRESTHA/Gemma-3-270m_Newari_autocomplete) *(Hugging Face)* — Gemma-3-270M fine-tuned for Newari text autocomplete.
- [SUJITSHRESTHA-CREATOR/image_captioning_Newari_language](https://github.com/SUJITSHRESTHA-CREATOR/image_captioning_Newari_language) *(GitHub)* — Newari image captioning (InceptionV3 + LSTM, BLEU evaluation).
- [AktI-Tech/nepal-multilingual-llm](https://github.com/AktI-Tech/nepal-multilingual-llm) *(GitHub)* — Open-source initiative targeting multilingual LLMs for languages of Nepal including Newari, Nepali, Maithili, Limbu, Gurung, and Tharu.
- [cfsage/bhasa-rakshak](https://github.com/cfsage/bhasa-rakshak) *(GitHub)* — Digital museum preserving endangered languages of Nepal using Gemini 1.5, Qdrant, and Opus.
- [bibeksapkota09/language_converter](https://github.com/bibeksapkota09/language_converter) *(GitHub)* — Python converter experiment targeting English ↔ Nepali/Newari/Bhojpuri.

## OCR & Script Recognition

- [anisharyal09/Lipi-Snap](https://github.com/anisharyal09/Lipi-Snap) *(GitHub)* — Deep-learning OCR pipeline for recognizing and decoding full words in the Ranjana script.
- [SvarnimN/nepal-script-text-recognition-from-ancient-artifacts](https://github.com/SvarnimN/nepal-script-text-recognition-from-ancient-artifacts) *(GitHub)* — Source code and pretrained models for Nepal Script OCR on ancient artifacts.
- [shakyasimha/prachalit-lipi-fastapi](https://github.com/shakyasimha/prachalit-lipi-fastapi) & [prachalit-lipi-flask](https://github.com/shakyasimha/prachalit-lipi-flask) *(GitHub)* — FastAPI and Flask apps for Prachalit Lipi OCR.
- [HordesOfGhost/Newari-OCR](https://github.com/HordesOfGhost/Newari-OCR) *(GitHub)* — OCR notebooks for Prachalit and Ranjana Lipi.
- [ShreeRamKhaitu/DeepLearning-Ranjana-Script---Nepal-Bhasa-](https://github.com/ShreeRamKhaitu/DeepLearning-Ranjana-Script---Nepal-Bhasa-) *(GitHub)* — Deep-learning Ranjana script recognition notebook.
- [sobit-nep/Prachalit-Script-Character-Recognition-using-Deep-CNN](https://github.com/sobit-nep/Prachalit-Script-Character-Recognition-using-Deep-CNN) *(GitHub)* — Deep CNN OCR for Prachalit characters.

## Information Retrieval

- [sujalbajra/IR-System-in-Nepal-Bhasa](https://github.com/sujalbajra/IR-System-in-Nepal-Bhasa) *(GitHub, WIP 2026)* — Newari Information Retrieval system *(contact author for complete manuscript)*.
- **SujalBajra Newari IR Models (Hugging Face)**:
  - [facebook-xlmroberta-large-newari-ir-contrastive-encoder](https://huggingface.co/SujalBajra/facebook-xlmroberta-large-newari-ir-contrastive-encoder)
  - [google-muril-newari-ir-contrastive-encoder](https://huggingface.co/SujalBajra/google-muril-newari-ir-contrastive-encoder)
  - [mlm-pretrained-muril-newari-ir-contrastive-encoder](https://huggingface.co/SujalBajra/mlm-pretrained-muril-newari-ir-contrastive-encoder)
  - [alibaba-gte-newari-contrastive-encoder](https://huggingface.co/SujalBajra/alibaba-gte-newari-contrastive-encoder)
  - [colbert-mbert-newari](https://huggingface.co/SujalBajra/colbert-mbert-newari)
  - [google-multilingual-bert-newari-contrastive-encoder](https://huggingface.co/SujalBajra/google-multilingual-bert-newari-contrastive-encoder)
  - [splade-mbert-newari](https://huggingface.co/SujalBajra/splade-mbert-newari)

## Multilingual Models & Language ID Covering `new` / `new_Deva`

- [cis-lmu/glotlid](https://huggingface.co/cis-lmu/glotlid) *(Hugging Face)* — Multilingual language identification model covering low-resource `new_Deva` alongside 2,000+ language/script labels.
- [cis-lmu/glot500-base](https://huggingface.co/cis-lmu/glot500-base) *(Hugging Face)* — Multilingual encoder pretrained on 500+ languages including `new_Deva`.
- [facebook/nllb-200-distilled-600M](https://huggingface.co/facebook/nllb-200-distilled-600M) *(Hugging Face / Meta)* — Multilingual NMT model suite frequently used as a baseline for low-resource Himalayan/South Asian translation experiments.
