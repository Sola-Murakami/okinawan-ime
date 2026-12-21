## December 21, 2026 — First browser prototype

The IME now runs in a browser using an embedded conversion
model. I brought the dictionary, conjugation rules, corpus
frequencies, and sentence decoder together into a single HTML
interface.

The interface supports kana input, conversion, segmentation
inspection, and copying the resulting text.

Experiments with conjugation-based frequency estimation helped
identify the challenges of distinguishing lexical stems from
grammatical endings in annotated text.

This completes the first prototype. Future work will focus on
understanding Okinawan morphology more deeply and improving
segmentation and candidate ranking.

## December 20, 2026 — Next steps

The main priority is to fix how word frequencies are calculated. Words commonly used in the blog should generally be preferred over obscure dictionary entries, but the current implementation counts annotated kanji fragments rather than complete words.

For verbs, frequency should be associated with the underlying verb and shared across its conjugations. Partial readings should remain available as fallbacks for words and conjugations not covered by the dictionary, but should not be preferred over complete, valid forms.

I also want to reconsider the scoring system. Many of its current penalties and rewards were introduced to address individual problems, without sufficient consideration of how they interact. It would be better to start with a simpler system and introduce additional adjustments only when their purpose is clear.

For now, I plan to retain the character-level language model. Given the limited amount of Okinawan training data, it may have advantages over a word- or morpheme-based model.

Once the existing approach is working satisfactorily, I can experiment with incorporating grammatical information more explicitly and compare the results.

The eventual goal is to release a browser-based Okinawan IME, similar to Google Input Tools.

## December 20, 2026 — Reassessing lexical representation

### Problem

Removing generated conjugations from the original decoder resulted in essentially unchanged character error rates of 19%. Given the importance of conjugation in Okinawan, I investigated why the decoder was not benefiting from this information.

The main issue appears to originate in the corpus-derived candidate extraction and frequency assignment.

For example, the annotation:

    書（か）ちゃん

currently produces the candidate:

    か → 書

rather than associating the observation with 書ちゃん and its underlying lemma, 書ちゅん.

Since frequencies are assigned to exact reading–writing pairs, the decoder rewards the partial reading while penalizing the complete conjugation for being unobserved.

Furthermore, because kana can pass through unchanged, the decoder can produce both valid and invalid conjugations without consulting the morphological dictionary. This effectively allows it to bypass the linguistic information generated earlier.

### Proposed solution

Frequency evidence should primarily be associated with lexical items rather than isolated orthographic fragments.

For example, observations of 書ちゃん, 書かん, and 書ちゅる should contribute to the frequency of their shared lemma, 書ちゅん.

Generated conjugations should inherit this lemma frequency. Initially, there is no need to estimate separate probabilities for individual conjugations.

Partial readings such as `か → 書` should remain available as higher-cost fallback candidates, since the dictionary does not cover every possible conjugation or lexical item. However, they should not receive the same frequency reward as complete words.

This requires matching corpus annotations against the morphological dictionary using their surrounding kana, rather than treating every annotated kanji span as an independent word. Ambiguous matches must also be handled without artificially inflating lemma frequencies.

### Development direction

For now, I intend to retain the character-level language model and Viterbi decoder.

Character-level models are particularly useful for low-resource languages because they do not require a segmented corpus and can learn patterns involving unknown vocabulary.

The immediate changes will therefore focus on:

- Correcting lexical frequency assignment.
- Prioritizing complete words and valid conjugations over orthographic fragments.
- Preserving morphological metadata during candidate construction and decoding.
- Evaluating these changes independently against the original 19% CER baseline.

Explicit part-of-speech connection costs and morpheme-level language models remain promising extensions, but should be investigated after establishing a stronger character-based baseline.

The objective is to ensure that the decoder meaningfully utilizes existing linguistic knowledge before introducing additional modeling complexity.

## December 20, 2026 — Conjugation scoring experiments

### Motivation

Although the expanded dictionary contains grammatical metadata and thousands of generated conjugations, the baseline decoder does not explicitly favor grammatically derived candidates.

I experimented with modifying the scoring function to give generated conjugations a configurable bonus.

### Results

| Configuration | Character error rate |
|---|---:|
| Original decoder | 19.0% |
| Modified decoder, bonus 0 | 22.7% |
| Modified decoder, bonus 2 | 22.4% |
| Modified decoder, bonus 4 | 24.5% |

The original decoder outperformed every tested bonus configuration.

However, the modified decoder also changed the treatment of unobserved generated candidates, meaning this was not a controlled comparison of the conjugation bonus alone.

### Conclusion

Increasing the preference for generated conjugations did not improve upon the original baseline.

Rather than continuing to introduce scoring adjustments, further development should investigate the underlying linguistic and statistical assumptions of the conversion algorithm.

### Notebook

- [Conjugation experiments](notebooks/07_conjugation_experiments.ipynb)

## December 20, 2026 — Sentence-level Viterbi conversion

### Conversion algorithm

I implemented a sentence-level kana-to-kanji conversion algorithm using Viterbi decoding.

The algorithm constructs a lattice of possible conversions, where each edge consumes a span of input kana and produces a candidate written form.

The state consists of the current input position and the preceding two output characters, allowing the decoder to incorporate the character trigram language model while simultaneously determining segmentation and conversion.

### Candidate scoring

The scoring function combines:

- Character-level language model probabilities
- Corpus-derived candidate frequencies
- Reading normalization penalties
- Candidate-specific conversion costs
- Penalties for single-character conversions
- Output-length adjustments

Unknown kana and punctuation can pass through unchanged.

These scoring weights are preliminary heuristics rather than statistically learned parameters.

### Evaluation

I evaluated the decoder using fully annotated sentences extracted from held-out corpus articles.

The baseline achieved a character error rate of 19.0% in the previously conducted evaluation.

### Personal dictionary

I also implemented support for custom reading–writing pairs with adjustable costs, allowing users to prioritize their preferred spellings without modifying the underlying model or affecting evaluation results.

### Notebook

- [Viterbi decoder](notebooks/06_viterbi.ipynb)

# Development Log

## December 20, 2026 — Candidate extraction and language model training

### Reading normalization

Following the comparison of dictionary and corpus readings, I implemented a normalization system to accommodate differences in Okinawan orthography.

The system expands long vowel marks and generates alternative lookup keys for different kana representations of Okinawan sounds.

For example:

- めー → めえ
- みづぃ → みじ
- がっこう and がっこー share a lookup key.

Original readings are preserved because some normalization rules may collapse meaningful phonological distinctions.

### Corpus-derived candidates

I extracted reading–writing pairs from pronunciation annotations in Higa's blog and incorporated previously unknown pairs into the dictionary.

Rather than requiring a minimum frequency, I retained single observations as potential conversion candidates.

Each candidate is associated with its observed frequency, number of source articles, and normalization keys. Source URLs are also retained as evidence.

### Character language model

I trained a character-level n-gram language model on naturally occurring Okinawan text.

The model uses unigram, bigram, and trigram probabilities with interpolated backoff, allowing less frequently observed sequences to borrow statistical information from shorter contexts.

Candidate ranking incorporates:

- Character sequence probability
- Observed candidate frequency
- Reading match type
- Candidate-specific conversion cost

### Evaluation

After deduplication, I reserved 10% of the corpus articles for evaluation.

The evaluation compares:

- Exact dictionary coverage
- Coverage after long vowel normalization
- Coverage using alternative reading keys
- Coverage after adding corpus-derived candidates
- Language model prediction loss
- First-suggestion accuracy with and without candidate frequency

These results remain exploratory because the normalization rules were developed through earlier inspection of the full corpus.

### Model export

The notebook exports a reusable model containing the candidate dictionary, character n-gram counts, corpus evidence, evaluation results, and source attribution.

### Notebook

- [IME training](notebooks/05_train_ime.ipynb)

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
