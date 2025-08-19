
# CAS Story Generator (MVP)
Generate printable CAS storybooks with custom targets, themes, icons, validation, and syllable-shape controls.

## Local Run
```
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python app.py
# open http://localhost:8000
```

## Deploy to Render
1) Push this folder to a **public GitHub repo**.
2) On Render, create a **Web Service**, connect the repo.
3) Build command: `pip install -r requirements.txt`
4) Start command: `gunicorn app:app`
5) Open your Render URL on your phone.

## Features
- Targets: phoneme, position, reps/page; blocked vs mixed.
- Shapes: choose V, CV, VC, CVC, CCVC, CVCC, CVCV.
- Themes + illustration placeholders + simple vector icons.
- Preview & Validate screen with coverage and checklist.
- PDF export with coverage summary page.


## Build a Bigger Lexicon (recommended)
1. Install tools: `pip install nltk wordfreq pandas` then run Python once to download CMUdict:
   ```python
   import nltk; nltk.download('cmudict')
   ```
2. Build:
   ```bash
   python tools/build_lexicon.py --max_sylls 2 --outfile cas_lexicon_expanded.csv
   ```
   (Adjust `--max_sylls` to 3 if you want more multisyllable words.)
3. Start the app. Or point to a custom path:
   ```bash
   export CAS_LEXICON_PATH=/absolute/path/to/your_big_lexicon.csv
   python app.py
   ```


## Use your own lexicon (no code)
- On the form, click **Lexicon (CSV upload)** and choose a file.
- Required headers: `word, syllable_shape, initial_phonemes, medial_phonemes, final_phonemes`.
- The app will use this file for generation/validation for the current session.
