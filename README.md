# Okinawan IME · うちなーぐち IME

A browser-based kana-to-kanji input method editor for Okinawan
(Uchinaaguchi).

## Try it

[Launch the browser IME](https://sola-murakami.github.io/okinawan-ime/)

Enter Okinawan kana and select Convert. The interface displays
the converted text and its segmentation.

## Features

- Browser-based conversion with no installation
- Okinawan dictionary lookup
- Conjugation-aware candidate generation
- Corpus-derived frequency scoring
- Character-based language model
- Viterbi sentence conversion

## How it works

1. Prepare dictionary entries from OMOLO.
2. Generate inflected forms using conjugation patterns.
3. Extract frequency evidence from annotated Okinawan texts.
4. Rank conversion candidates using frequency and character context.
5. Find a conversion path using the Viterbi algorithm.

When typing Japanese, I usually enter the pronunciation of a word and let my computer determine which characters to use. This becomes difficult when writing Okinawan, which shares many characters with Japanese but often pronounces them differently.

For example, 水 (water) is pronounced mizu in Japanese and miji in Okinawan.

I encountered this problem while developing an experimental Okinawan–Japanese translator. This project is my attempt to make typing in Okinawan as straightforward as typing in Japanese.

## Project status

The first browser prototype is complete. Future work includes
improving morphological analysis, word segmentation, and
conversion accuracy.

## Development

The notebooks document dictionary analysis, corpus collection,
conjugation, model training, and conversion experiments.

## Data and credits

- [OMOLO · NINJAL](https://ninda.ninjal.ac.jp/s/omolo/jiten)
- [あま歩っちくま歩っち](https://paipatirooma.seesaa.net/)

