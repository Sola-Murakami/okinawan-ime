# Okinawan IME (うちなーぐち IME)

An experimental kana-to-kanji input method editor for the
Okinawan language (Uchinaaguchi).

## Motivation

A couple of years ago, I created an
[Okinawan–Japanese parallel corpus](https://www.kaggle.com/datasets/solasky/okinawan-japanese-parallel-corpus-sentence-pairs)
as part of a project exploring machine translation for Okinawan.

One problem I encountered while working with Okinawan text
was the difficulty of actually typing it. Japanese IMEs
generally assume Japanese readings, which makes entering
Okinawan kanji inconvenient.

For example:

| Kanji | Japanese | Okinawan |
|-------|----------|----------|
| 水 | みず | みじ |
| 心 | こころ | くくる |
| 今 | いま | なま |
| 明日 | あした | あちゃ |

The goal of this project is to allow users to type Okinawan
phonetically and convert it into mixed kanji-kana text,
much as they would with a Japanese IME.

## Approach

The current plan is to combine:

- A reading-to-kanji dictionary based on OMOLO
- Rule-based generation of Okinawan conjugations
- Normalization of alternative kana spellings
- A statistical language model trained on Okinawan text
- Viterbi decoding for segmentation and candidate selection
## Progress

- [x] Obtain and extract OMOLO dictionary data
- [x] Build a basic browser-based conversion prototype
- [x] Analyze grammatical and conjugation metadata
- [x] Implement initial verb conjugation generation
- [ ] Expand alternative verb forms
- [ ] Implement adjective conjugation
- [ ] Normalize alternative kana spellings
- [ ] Collect and process an Okinawan text corpus
- [ ] Train a character n-gram language model
- [ ] Implement contextual conversion using Viterbi decoding
- [ ] Evaluate conversion accuracy

### Dictionary Statistics

| Source | Unique reading–writing pairs |
|---|---:|
| Original OMOLO dictionary | 14,317 |
| Generated verb conjugations | 17,504 |
| **Total** | **31,821** |

### Notebooks

- [01 — Dictionary Analysis](notebooks/01_dictionary_analysis.ipynb)
- [02 — Verb Conjugation](notebooks/02_verb_conjugation.ipynb)

## Development Log

See [DEVLOG.md](DEVLOG.md) for experiments, implementation
decisions, and progress.

## Data Sources

- [Open Multilingual Online Lexicon of Okinawan (OMOLO)](https://github.com/somiyagawa/OMOLO)
- [NINJAL Online Okinawan Dictionary](https://ninda.ninjal.ac.jp/s/omolo/jiten)

## License

Source code is licensed under the MIT License.

Dictionary data derived from OMOLO is licensed under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
