# Autocomplete and Autocorrect Data Analytics

**Track:** Data Analytics · Oasis Infobyte SIP

## Objective
To predict next-word/phrase completions (autocomplete) and detect/fix spelling or typing mistakes (autocorrect) in text input so users can type faster with fewer errors, while balancing recall (catching real typos) against precision (avoiding unwanted rewrites).

## Dataset
Project Gutenberg text corpus — file: `corpus.txt` (not uploaded due to size; download from the source above and place next to the notebook).

## Tech Stack
Python, pandas, NLTK/pyspellchecker, collections, matplotlib, Jupyter Notebook

## What I did
1. Text Normalization & Corpus Prep: Lowercased text, handled punctuation/contractions and tokenization, split data into train/validation/test sets, and built vocabulary counts (plus character/subword mappings where needed).
2. Candidate Generation (Autocorrect): Built typo candidates using edit-distance rules (insertions, deletions, substitutions, transpositions), keyboard-proximity or phonetic cues, and/or subword/neural representations.
3. Language Modeling & Ranking (Autocomplete + Autocorrect):
* Scored candidates using n-gram probabilities (with smoothing/backoff), prefix tries, or neural/transformer sequence models.
* Returned top-k autocomplete suggestions for partial prefixes and replaced out-of-vocabulary/low-probability tokens only when confidence crossed a threshold.
4. Evaluation & Error Analysis: Measured top-k completion accuracy/MRR/perplexity for autocomplete and typo-correction precision, recall, and F1 on synthetic + real noisy text, inspecting false positives (e.g., valid names, slang, domain terms).


## Key findings
* Prefix Length Matters: Autocomplete accuracy rises sharply once a user types the first few characters of a word (narrowing the candidate set), whereas pure next-word prediction stays more ambiguous without strong domain context.
* Edit Distance vs. Context: Distance-1 candidates cover most everyday typos, but context-aware scoring is essential to disambiguate real-word errors (e.g., form vs. from, their vs. there).
* Aggressive Auto-Replace Hurts UX: Low confidence thresholds increase false corrections on proper nouns, abbreviations, and code/mixed-language text; a conservative threshold or user-selectable suggestion bar generally performs better.
* Fill-In Metrics to Paste From Your Notebook:
* Corpus size & vocabulary size: [paste values]
* Autocomplete Top-1 / Top-3 / Top-5 accuracy (or perplexity): [paste values]
* Autocorrect precision, recall, F1 (and false-positive rate on clean text): [paste values]
* Most common failure modes: [e.g., OOV names, punctuation, code-switching]


## How to run
```
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook L2_T5_Autocomplete_Autocorrect.ipynb
```

## Screenshots
Add images from your run to the `screenshots/` folder and reference them here:
`![chart](screenshots/chart1.png)`

## Demo video
https://drive.google.com/file/d/185xRfpCIHIICY8IJ2TB0o8QDpoHMPGdv/view?usp=drivesdk
