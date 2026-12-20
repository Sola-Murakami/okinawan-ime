# Development Log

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
