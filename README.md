# Simple-Text-to-Speech-Model
A very basic and simple text-to-speech model to showcase how the systems themselves actually work, when changing text into pheonetic sounds.

# Audio Data Month: Classical Formant Speech Synthesis

Part of an ongoing Audio Data Month series. Earlier notebooks in the series
used UrbanSound8K to *classify* environmental sound; this pair of notebooks
flips that around and builds a small system that *generates* speech instead
— a from-scratch, rule-based formant synthesizer, with no training and no
neural networks involved.

## What's here

| Notebook | What it covers |
|---|---|
| `TTS_1_Acoustic_EDA.ipynb` | The acoustic theory: source-filter model, glottal pulse source, resonant filters, and the classic vowel-space (F1/F2) chart from acoustic phonetics. |
| `TTS_2_Build_Synthesizer.ipynb` | The full pipeline: a phoneme database covering the ARPABET inventory, text-to-phoneme conversion, formant-trajectory synthesis, and a `speak(text)` function with audio playback. |

Notebook 1 builds the theory; notebook 2 builds the engine. Each one runs
independently — no shared imports between them.

## Quick start

Both notebooks are self-contained: numpy, scipy, matplotlib, pandas, and
IPython only — all preinstalled in Google Colab, no setup required.

1. Upload both `.ipynb` files to Colab (or open directly from GitHub via
   *File → Open notebook → GitHub*).
2. Run all cells top to bottom.
3. In notebook 2, try the "Try it yourself" cell with your own sentence.

[![Open Notebook 1 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/TTS_1_Acoustic_EDA.ipynb)
[![Open Notebook 2 in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/YOUR_USERNAME/YOUR_REPO/blob/main/TTS_2_Build_Synthesizer.ipynb)

*(Replace `YOUR_USERNAME/YOUR_REPO` above with the actual repo path once pushed.)*

## How it works

Speech is modeled the classical way, as a **source** (the vocal folds) run
through a **filter** (the vocal tract):

- **Source** — a Rosenberg-style glottal pulse train for voiced sounds
  (vowels, nasals, liquids), or filtered noise for unvoiced sounds
  (fricatives, stop bursts).
- **Filter** — a cascade of three digital resonators tuned to each
  phoneme's formant frequencies (F1, F2, F3), drawn from simplified,
  classic acoustic-phonetics vowel measurements.
- **Assembly** — phonemes are crossfaded together at their boundaries to
  avoid clicks, with formants interpolated smoothly across diphthongs.

This is the same general family of approach as early Klatt-style
cascade/parallel formant synthesizers — interpretable, but with an audible
ceiling on naturalness.

## Limitations (by design)

- Coarticulation is a 15ms linear crossfade, not a real articulatory model.
- Prosody is flat — constant pitch, no sentence-level intonation.
- Text-to-phoneme coverage is a small curated dictionary (~50 words) plus a
  crude per-letter fallback for anything else.
- No amount of formant tuning closes the gap to neural TTS naturalness —
  that's a feature, not a bug, for what this project is trying to teach.

## Background

General acoustic-phonetics and synthesis concepts referenced (no text
reproduced): Klatt (1980) on cascade/parallel formant synthesis, Rosenberg
(1971) on glottal pulse modeling, and Peterson & Barney (1952) on American
English vowel formant measurements.
