# Development Log

## December 20, 2026 — Reading comparison

### Orthographic variation

I compared the readings extracted from Higa's annotated Okinawan text against the original OMOLO dictionary.

The comparison revealed differences in spelling conventions, including long vowel representation and alternative kana representations of Okinawan sounds.

These differences can prevent otherwise valid dictionary entries from matching the user's input.

I investigated normalization and alternative reading representations while preserving the original spellings.

The goal is to make the IME less dependent on a particular orthographic convention without eliminating meaningful phonological distinctions.

### Notebook

- [Reading comparison](notebooks/04_reading_comparison.ipynb)

## December 20, 2026 — Corpus collection

### Source

To obtain naturally occurring Okinawan text, I selected the blog [あま歩っちくま歩っち](https://paipatirooma.seesaa.net/) by 比嘉清.

The blog contains Okinawan prose, pronunciation annotations, Japanese translations, and vocabulary explanations. This makes it particularly useful for developing an Okinawan IME.

### Collection pipeline

I implemented a corpus collection pipeline that retrieves articles from the website's sitemap and extracts their contents.

The pipeline preserves:

- Article URL, title, and publication date
- Original article text
- Annotated Okinawan text
- Plain Okinawan text with pronunciation annotations removed
- Candidate Okinawan–Japanese translation pairs
- Unmatched text and review flags

The pipeline also identifies duplicate passages and supports incremental downloading through saved checkpoints.

### Design considerations

I retained the original article text alongside the processed text so that extraction errors can be investigated without downloading the articles again.

The separation of Okinawan text, pronunciation annotations, and Japanese translations is heuristic, so potentially ambiguous passages are flagged for review.

Training and evaluation data should be separated by article to reduce data leakage.

### Notebook

- [Corpus collection](notebooks/03_collect_corpus.ipynb)

## December 20, 2026 — Adjective conjugation and grammatical dictionary

### Adjective analysis

Following the expansion of verb conjugations, I examined the adjectives contained in OMOLO.

I identified 342 adjective entries, distributed across the following endings:

| Ending | Count |
|---|---:|
| さん | 263 |
| しゃん | 78 |
| さ●ん | 1 |

Unlike verbs, which exhibit numerous conjugation patterns, almost all adjective entries belong to two principal ending patterns.

### Adjective conjugation

I implemented rule-based generation of adjective forms, including attributive, past, polite, adverbial, and negative forms.

For example, 赤さん generates candidates including 赤さる, 赤さたん, 赤さいびーん, and 赤く.

I also generated alternative さん forms for しゃん adjectives to accommodate potential variation in actual Okinawan writing.

| Metric | Result |
|---|---:|
| Dictionary size before adjective expansion | 31,821 |
| Generated adjective candidate records | 7,811 |
| Net new unique reading–writing pairs | 7,809 |
| Expanded dictionary size | 39,630 |

The generated forms and variants remain to be evaluated against naturally occurring Okinawan text.

### Grammatical dictionary

Previously, the dictionary stored only the reading, written form, and Japanese gloss of each entry.

However, this representation discards grammatical information that could be useful for conversion. I therefore created a unified candidate database that preserves morphological information from both the original dictionary and the conjugation generator.

Each candidate now contains:

- Reading
- Written form
- Lemma
- Japanese gloss
- Part of speech
- Conjugation
- Conjugation pattern
- Source
- Confidence category
- Conversion cost

This allows the conversion algorithm to distinguish between dictionary entries, generated conjugations, and alternative forms, while retaining multiple grammatical interpretations of the same written form.

### Final dictionary statistics

| Metric | Result |
|---|---:|
| Total candidate records | 39,966 |
| Unique reading–writing pairs | 39,630 |
| Unique readings | 37,137 |
| Unique written forms | 38,168 |

The dictionary now contains approximately 2.77 times as many unique reading–writing pairs as the original dictionary.

### Next steps

The next step is to evaluate how well this expanded dictionary covers naturally occurring Okinawan text.

I also plan to investigate how grammatical metadata, word frequencies, and contextual information can be incorporated into the conversion algorithm, rather than treating every dictionary candidate equally.

## December 20, 2026 — Verb conjugation

### Dictionary analysis

I analyzed the grammatical metadata contained in OMOLO's
original JSON data. Of the 14,455 dictionary entries,
1,919 were identified as likely verbs.

The dictionary contains information about the negative
and connective forms of verbs, allowing us to determine
their conjugation patterns mechanically.

I found 34 distinct suffix strings, although several
appear to be formatting inconsistencies. The four most
common patterns account for approximately 86% of verbs.

### Conjugation generation

I implemented a rule-based conjugation generator covering
11 common conjugation patterns.

For example, 書ちゅん (to write) generates forms including
書かん, 書ちゃん, 書ちゅる, and 書ちゃびーん.

| Metric | Result |
|---|---:|
| Original unique dictionary pairs | 14,317 |
| Identified verbs | 1,919 |
| Successfully processed verbs | 1,721 |
| Verb coverage | 89.7% |
| Unique generated pairs | 17,504 |
| Expanded dictionary size | 31,821 |

### Design considerations

Since the purpose of this dictionary is to generate
conversion candidates for an IME, I decided to prioritize
coverage over precision at this stage.

Incorrect candidates can potentially be penalized by a
language model, whereas missing candidates cannot be
selected at all.

The accuracy of these generated conjugations remains
to be evaluated against naturally occurring Okinawan text.

### Notebooks

- [Dictionary analysis](notebooks/01_dictionary_analysis.ipynb)
- [Verb conjugation](notebooks/02_verb_conjugation.ipynb)

## December 19, 2026 — Initial prototype

### Dictionary

I started with OMOLO (Open Multilingual Online Lexicon of
Okinawan), which is based on the Okinawan Dictionary
originally published by NINJAL in 1963.

I extracted 14,455 entries into a simplified dictionary,
each containing an Okinawan reading, written form, and
Japanese gloss.

For example:

    ["あちゃ", "明日", "あした"]

### First conversion algorithm

The initial prototype uses dynamic programming to find
a low-cost segmentation of the input.

The costs are currently assigned as follows:

| Match type | Cost |
|------------|------|
| Dictionary entry | 1.3 |
| Single-character dictionary entry | 2.1 |
| Unknown kana | 3.0 |

This encourages longer dictionary matches and minimizes
the number of unrecognized characters.

### Initial results

Testing the prototype on actual Okinawan writing exposed
several problems.

| Input | Expected | Actual |
|-------|----------|--------|
| また | 又 | 股 |

Longer sentences also frequently produce incorrect word
boundaries and nonsensical combinations of kanji.

The current algorithm has no information about word
frequency, grammatical relationships, or context.

### Next steps

While examining the original OMOLO data, I discovered that
it contains conjugation information that was discarded
during the initial dictionary extraction.

For example, 炊ちゅん and 立ちゅん have the same reading
(たちゅん), but different conjugation patterns.

    炊ちゅん    他 =kaN,=ci
    立ちゅん    自 =taN,=Qci

My next step is to analyze these patterns and determine
how much of the dictionary can be expanded mechanically.

I also plan to experiment with character-level n-gram
language models trained on naturally occurring Okinawan
text to improve segmentation and candidate ranking.
