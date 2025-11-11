# Text Summarizer

A small Streamlit app that generates an extractive summary from input text using basic NLP preprocessing, TF-IDF vectorization and sentence similarity ranking.

## Screenshot
![App screenshot](screenshots/screenshot.png)

## Features

- Enter or paste a block of text into the app and get a short extractive summary.
- Preprocessing: tokenization, stopword removal, basic punctuation cleanup.
- Uses TF-IDF + cosine similarity to rank sentences and select the most representative ones.

## Requirements

- Python 3.8+
- The app depends on these Python packages (also see `requirements.txt`):

- streamlit
- pandas
- nltk
- scikit-learn
- contractions
- numpy

If you don't have a `requirements.txt` or want to install manually, a suggested set is:

```
streamlit
pandas
nltk
scikit-learn
contractions
numpy
```

## Install and run (macOS / zsh)

1. Create and activate a virtual environment (optional but recommended):

```bash
python3 -m venv .venv
source .venv/bin/activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
# or if you don't have requirements.txt
pip install streamlit pandas nltk scikit-learn contractions numpy
```

3. Run the Streamlit app:

```bash
streamlit run app.py
```

When the app opens in the browser, paste or type text into the input area and view the generated summary.

## NLTK data

The app downloads a couple of NLTK datasets at runtime (`punkt` and `stopwords`). If you run into missing resource errors, run the Python REPL or a short script to download required corpora manually:

```python
import nltk
nltk.download('punkt')
nltk.download('stopwords')
# (optional) nltk.download('wordnet') if you add lemmatization using WordNet
```

## How the summarizer works (brief)

1. Split the input into sentences using NLTK's sentence tokenizer.
2. Tokenize each sentence into words and remove English stopwords.
3. Remove punctuation (simple regex tokenizer) and rebuild sentence strings for vectorization.
4. Vectorize sentences with TF-IDF.
5. Compute pairwise cosine similarity and score sentences by similarity.
6. Select the top-ranked sentences to form the extractive summary. The current summary length is computed as floor(number_of_sentences / 6).

Notes:
- This is a basic extractive approach and may not perform well on very short or very long documents.
- The implementation in `app.py` uses a heuristic to compute summary length; you can tune this.
