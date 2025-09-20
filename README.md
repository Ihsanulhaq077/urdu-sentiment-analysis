# Urdu Sentiment Analysis on Movie Reviews 🎬🇵🇰

This project applies Machine Learning models to classify **Urdu movie reviews** into **Positive** or **Negative** sentiment.

## 🔹 Dataset
- Urdu IMDB-style movie reviews dataset (`imdb_urdu_reviews_train.csv`).
- 
  [IMDB Dataset of 50K Movie (Translated Urdu Reviews) — Kaggle](https://www.kaggle.com/datasets/akkefa/imdb-dataset-of-50k-movie-translated-urdu-reviews)

- Preprocessing includes: Urdu stopword removal, cleaning, tokenization.

## 🔹 Models Used
- Naive Bayes
- Logistic Regression

## 🔹 Evaluation
Metrics compared: **Accuracy, Precision, Recall, F1 Score**
- Achieved ~86% accuracy with Naive Bayes
- Visualized with Confusion Matrix and Bar Charts

## 🔹 Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

## 🔹 Results
Naive Bayes slightly outperformed Logistic Regression.  
📊 Metrics comparison shown in grouped bar chart and confusion matrices.

## 🚀 How to Run
```bash
pip install -r requirements.txt
python urdu_sentiment.py
