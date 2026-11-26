# 🎬 CineMood: IMDB Review Sentiment Classifier

## 🚀 Live Demo
[Try the app here](https://imdb-sentiment-app-ruvsrhb9xbb4qfn95ifx9j.streamlit.app/)

Binary sentiment classification (positive / negative) on 50,000 IMDB movie reviews,
with a Streamlit web app.

## Results
| Model | Accuracy |
|---|---|
| Rule-based baseline | 67.7% |
| Logistic Regression (TF-IDF, tuned C) | ~90% |

## Pipeline
1. EDA (balance, duplicates, review length, frequent words)
2. Text cleaning (HTML, URLs, lowercase, punctuation, stopwords, lemmatization; negations kept)
3. TF-IDF (unigrams + bigrams, 20,000 features)
4. Logistic Regression, tuned with Grid Search on C
5. Streamlit app

## Dataset
IMDB Dataset of 50K Movie Reviews (not included, download it from Kaggle).

## Authors
- Nourelhouda Kherbachi
- Ikram Graichi
