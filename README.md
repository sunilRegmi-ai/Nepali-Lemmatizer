# Nepali Lemmatization with Multilingual Transformers

Neural lemmatization for the under-resourced Nepali language, formulated as a **text-to-text generation** problem and evaluated intrinsically and extrinsically in a low-resource setting. Published at **LREC 2026** (Regmi, Dawadi & Bal, 2026).

## Models

Fine-tuned multilingual transformers:

- `mT5-base`
- `mT5-small`
- `mBART-large-50`

## Data

Trained on a combination of publicly available and human-annotated **word–lemma pairs (8,000 instances)**.

## Intrinsic Results

| Metric | mBART-large-50 | mT5-small | mT5-base |
|--------|----------------|-----------|----------|
| CER | 0.016 | 0.017 | 0.011 |
| Accuracy | 0.960 | 0.952 | 0.961 |
| BLEU (Char) | 0.986 | 0.983 | 0.980 |
| Morph. Coverage | 0.970 | 0.955 | 0.964 |

*Table 2: Comprehensive evaluation of multilingual transformer models for Nepali lemmatization.*

## Extrinsic (Downstream) Results

- **Hindi–Nepali cross-lingual alignment** improved from 12.86% to **41.61%** (mBART).
- **Information retrieval (MAP@1, binary index)** improved from 0.71 to **0.90** (mBART).

## Repository Contents

- `word-based-lemmatizer-gold-data-final.ipynb` &mdash; training/fine-tuning pipeline
- `gold_lemma_final.txt` &mdash; gold-standard word–lemma pairs
- `requirements.txt` &mdash; dependencies
- `HF_README.md` &mdash; Hugging Face model documentation

## Citation

Regmi, Dawadi, S. & Bal, B. K. (2026). Nepali Lemmatization with Multilingual Transformers: Intrinsic and Extrinsic Evaluation in a Low-Resource Setting. *Proceedings of the Fifteenth Language Resources and Evaluation Conference (LREC 2026)*. DOI: [10.63317/2o6euz7qakr5](https://doi.org/10.63317/2o6euz7qakr5)