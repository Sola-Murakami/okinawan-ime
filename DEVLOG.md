# Development Log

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
