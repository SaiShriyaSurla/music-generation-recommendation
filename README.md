

This is an NLP-powered music recommendation project that suggests similar songs based on lyrical content, emotional tone, and latent topic similarity. The system analyzes song lyrics using a combination of text preprocessing, sentiment analysis, TF-IDF cosine similarity, and LDA topic modeling, then returns songs that are closest to the input song in feature space.

This project was built as a practical application of Natural Language Processing for music discovery. Instead of relying on listening history or collaborative filtering, MeloMatch focuses on the language inside song lyrics to generate recommendations.

## Project Goal

The goal of MeloMatch is to create a recommendation engine that helps users discover new songs using only a song title as input. By analyzing the lyrical meaning and sentiment of songs, the project demonstrates how NLP techniques can be applied to a real-world entertainment use case.

## Key Features

- Recommends songs based on lyrical similarity
- Incorporates sentiment analysis into the recommendation score
- Uses topic modeling to capture broader themes in lyrics
- Combines multiple similarity signals into a final ranking metric
- Includes a Flask-based web interface for user interaction
- Documents the full NLP pipeline from preprocessing to recommendation output

## How It Works

MeloMatch generates recommendations by combining three main signals:

### 1. Sentiment Similarity
The project uses VADER sentiment analysis to calculate a compound sentiment score for song lyrics. Songs with similar emotional tone are treated as stronger matches.

### 2. TF-IDF / Cosine-Based Similarity
Lyrics are vectorized using TF-IDF, and cosine similarity is used to measure word-level overlap and semantic closeness between songs.

### 3. Topic Similarity with LDA
Latent Dirichlet Allocation (LDA) is used to assign topic distributions to songs based on their lyrics. Hellinger distance is then used to compare topic distributions and capture thematic similarity.

### Final Recommendation Score
The system combines the following components into an overall similarity score:

- Sentiment Similarity Factor (`SSF`)
- Content Similarity Factor (`CSF`)
- Hellinger Distance Factor (`HDF`)

Songs with the lowest combined score are treated as the best recommendations.

## Project Pipeline

The project is organized into several stages:

### 1. Dataset Reduction and Preprocessing
The raw lyrics dataset is cleaned and reduced before modeling. This includes removing unnecessary records, standardizing text, and preparing the data for downstream NLP tasks.

Relevant files:
- `ReducedDataset.csv`
- `Pre-Processing.ipynb`

### 2. Lemmatization
Lyrics are normalized by:
- lowercasing text
- removing special characters
- removing stop words
- tokenizing text
- lemmatizing words with spaCy

Relevant files:
- `Lemmatize_Dataset.ipynb`
- `LemmatizedDataset.csv`

### 3. Sentiment Enrichment
Each song lyric is assigned a sentiment score using VADER to quantify emotional tone.

Relevant files:
- `Sentiment-Processing.ipynb`
- `FullyProcessedDataset.csv`

### 4. Topic Modeling and Recommendation
The processed lyrics are used to train an LDA topic model, generate per-song topic distributions, and compute recommendation scores using sentiment and textual similarity.

Relevant files:
- `MM.ipynb`
- `website/MM.py`
- `website/LDAmodel.py`
- `song_topic_distribution.csv`

### 5. Web App Interface
A lightweight Flask application allows a user to enter a song title and receive recommended songs.

Relevant files:
- `MeloMatch/main.py`
- `MeloMatch/website/__init__.py`
- `MeloMatch/website/views.py`
- `MeloMatch/website/templates/index.html`
- `MeloMatch/website/static/style.css`

## Repository Structure

```text
Melo-Match-main/
├── README.md
├── FullyProcessedDataset.csv
├── LemmatizedDataset.csv
├── ReducedDataset.csv
├── MM.ipynb
├── song_topic_distribution.csv
├── MeloMatch - Final Project Part 1.docx
├── MeloMatch/
│   ├── main.py
│   ├── MeloMatch.ipynb
│   ├── Pre-Processing.ipynb
│   ├── Sentiment-Processing.ipynb
│   ├── Lemmatize_Dataset.ipynb
│   └── website/
│       ├── __init__.py
│       ├── views.py
│       ├── MM.py
│       ├── LDAmodel.py
│       ├── models.py
│       ├── auth.py
│       ├── templates/
│       │   └── index.html
│       └── static/
│           ├── style.css
│           └── at.gif
