# Phishing URL Detection using Machine Learning

A machine learning system that classifies URLs as **legitimate ("good")** or **phishing ("bad")** using only the URL string itself — no external lookups, domain age checks, or SSL certificate validation required. The system uses classic NLP preprocessing (tokenization + stemming) combined with a bag-of-words representation to train and compare two classifiers: **Logistic Regression** and **Multinomial Naive Bayes**.

## Table of Contents
- [Overview](#overview)
- [Dataset](#dataset)
- [Project Pipeline](#project-pipeline)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Usage](#usage)
- [Results](#results)
- [Project Structure](#project-structure)
- [Limitations](#limitations)
- [Future Work](#future-work)
- [Acknowledgements](#acknowledgements)

## Overview

Phishing websites trick users into revealing sensitive information (passwords, banking details, etc.) by mimicking legitimate sites. This project builds a lightweight, purely text-based classifier that flags suspicious URLs in real time, based solely on lexical patterns in the URL string.

**Key result:** Logistic Regression achieves **96.54% accuracy** on a held-out test set of ~110,000 URLs, with a recall of 0.97 on the phishing class.

## Dataset

- **Source:** [Kaggle — Phishing Site URLs](https://www.kaggle.com/) (`phishing_site_urls.csv`)
- **Size:** 549,346 labelled URLs
- **Classes:**
  | Label | Count | Percentage |
  |---|---|---|
  | Good (legitimate) | 392,924 | 71.5% |
  | Bad (phishing) | 156,422 | 28.5% |

The dataset contains two columns: `URL` (the raw web address) and `Label` (`good` or `bad`).

## Project Pipeline

```
Raw URL
   │
   ▼
Tokenization (RegexpTokenizer, pattern: [A-Za-z]+)
   │  → strips digits, punctuation, symbols; keeps alphabetic word-pieces
   ▼
Stemming (SnowballStemmer, English)
   │  → reduces words to root form (e.g. "logging" → "log")
   ▼
Reconstruction
   │  → stemmed tokens rejoined into a single cleaned string
   ▼
Feature Extraction (CountVectorizer)
   │  → bag-of-words numeric feature matrix
   ▼
Train/Test Split (80/20)
   │
   ▼
Model Training
   ├── Logistic Regression
   └── Multinomial Naive Bayes
   │
   ▼
Evaluation (accuracy, precision, recall, F1, confusion matrix)
   │
   ▼
Persistence (pickle: model + vectorizer)
```

An exploratory **WordCloud** visualization is also generated for the "good" and "bad" subsets to visually sanity-check that pre-processing produces meaningfully different vocabularies per class. This step is for exploration only and does not feed into the trained model.

## Tech Stack

| Purpose | Library |
|---|---|
| Data handling | `pandas` |
| Tokenization & stemming | `nltk` (`RegexpTokenizer`, `SnowballStemmer`) |
| Feature extraction | `scikit-learn` (`CountVectorizer`) |
| Modeling | `scikit-learn` (`LogisticRegression`, `MultinomialNB`) |
| Evaluation | `scikit-learn` (`classification_report`, `confusion_matrix`) |
| Visualization | `matplotlib`, `seaborn`, `wordcloud` |
| Model persistence | `pickle` |

## Installation

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>

pip install pandas nltk scikit-learn matplotlib seaborn wordcloud
```

Download the required NLTK data (only needed once):

```python
import nltk
nltk.download('punkt')
```

Place the dataset (`phishing_site_urls.csv`) inside a `Dataset/` folder in the project root, or update the file path in the notebook accordingly.

## Usage

1. Open the notebook:
   ```bash
   jupyter notebook Phishing_website_detection_system.ipynb
   ```
2. Run all cells sequentially to reproduce preprocessing, training, and evaluation.
3. Trained artifacts are saved as pickle files:
   - `phishing.pkl` — trained Logistic Regression model
   - `phishing_mnb.pkl` — trained Multinomial Naive Bayes model
   - `vectorizer.pkl` — fitted `CountVectorizer`

To classify a new URL after training:

```python
import pickle
from nltk.tokenize import RegexpTokenizer
from nltk.stem.snowball import SnowballStemmer

model = pickle.load(open('phishing.pkl', 'rb'))
vectorizer = pickle.load(open('vectorizer.pkl', 'rb'))
tokenizer = RegexpTokenizer(r'[A-Za-z]+')
stemmer = SnowballStemmer('english')

def predict_url(raw_url: str) -> str:
    tokens = tokenizer.tokenize(raw_url)
    stems = [stemmer.stem(t) for t in tokens]
    text = ' '.join(stems)
    vector = vectorizer.transform([text])
    return model.predict(vector)[0]

print(predict_url("http://example-login.secure-update.com/verify"))
```

## Results

### Model Comparison

| Model | Train Accuracy | Test Accuracy |
|---|---|---|
| Logistic Regression | 97.98% | **96.54%** |
| Multinomial Naive Bayes | — | 95.80% |

### Logistic Regression — Classification Report

| Class | Precision | Recall | F1-score | Support |
|---|---|---|---|---|
| Bad (phishing) | 0.91 | 0.97 | 0.94 | 29,255 |
| Good (legitimate) | 0.99 | 0.96 | 0.98 | 80,615 |
| **Accuracy** | | | **0.97** | 109,870 |

### Confusion Matrix — Logistic Regression

| | Predicted: Bad | Predicted: Good |
|---|---|---|
| **Actual: Bad** | 28,356 | 899 |
| **Actual: Good** | 2,901 | 77,714 |

### Real-world Spot Check

Both models correctly classified all 8 manually curated sample URLs (4 known phishing, 4 known legitimate) that were **not** part of the training/test split — confirming the end-to-end pipeline works outside the notebook environment.

## Project Structure

```
.
├── Phishing_website_detection_system.ipynb   # Main notebook (EDA, preprocessing, training, evaluation)
├── Dataset/
│   └── phishing_site_urls.csv                # Source dataset
├── phishing.pkl                               # Saved Logistic Regression model
├── phishing_mnb.pkl                           # Saved Multinomial Naive Bayes model
├── vectorizer.pkl                              # Saved fitted CountVectorizer
└── README.md
```

## Limitations

- Uses lexical URL-text features only — no domain age, SSL certificate, or WHOIS-based signals.
- Dataset is class-imbalanced (~71.5% good / 28.5% bad).
- Evaluated on a single random train/test split rather than k-fold cross-validation.
- No ROC/AUC analysis included.
- Naive Bayes evaluated on accuracy only (no full classification report).

## Future Work

- Add structural URL features (length, subdomain count, IP-based host, shorteners, special-character counts).
- Incorporate domain-level signals (WHOIS age, SSL/TLS validity).
- Try TF-IDF weighting and character-level n-grams to catch obfuscated brand names (e.g. `paypa1`).
- Benchmark additional models (Random Forest, Gradient Boosting, SVM, MLP).
- Deploy as a lightweight Flask/FastAPI service or browser extension.
- Set up periodic retraining as phishing patterns evolve.

## Acknowledgements

- Dataset provided by [Kaggle](https://www.kaggle.com/) — `phishing_site_urls.csv`.
- Built with `scikit-learn`, `NLTK`, `pandas`, and `WordCloud`.

---

*This project was developed as a minor project for the 3rd Semester MCA program at Amrita Vishwa Vidyapeetham.*
