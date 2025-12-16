Arabic Sentiment Analysis using TF-IDF & Logistic Regression

This project performs sentiment analysis on Arabic text reviews using classical NLP techniques.
The pipeline includes Arabic text cleaning, normalization, TF-IDF feature extraction, and Logistic Regression for classification.

The goal is to predict sentiment ratings based on Arabic customer reviews.

🧠 Project Overview

Language: Arabic

Task: Sentiment Classification

Model: Logistic Regression

Features: TF-IDF (unigrams + bigrams)

Evaluation: Precision, Recall, F1-Score

🛠 Features

Handle missing and empty reviews

Filter non-Arabic text

Advanced Arabic text preprocessing:

Letter normalization (أ → ا, ة → ه, etc.)

Diacritics removal

Digit normalization

URL & punctuation removal

Custom Arabic stopwords removal

TF-IDF feature extraction

Class imbalance handling using class_weight='balanced'

Detailed classification report

📂 Dataset

Input file:
Arabic Sentiment Analysis.xlsx - Sheet1.csv

Main columns:

review_description → Arabic text

rating → Sentiment label

⚙️ Installation

Install required libraries:

pip install pandas numpy scikit-learn matplotlib seaborn

🚀 Usage

Clone the repository:

git clone https://github.com/your-username/arabic-sentiment-analysis.git
cd arabic-sentiment-analysis


Run the script:

python arabic_sentiment_analysis.py


The model will:

Clean and preprocess Arabic text

Train a Logistic Regression classifier

Output a full classification report

🔄 Text Preprocessing Pipeline

Remove empty & non-Arabic reviews

Normalize Arabic characters

Remove diacritics & tatweel

Normalize Arabic digits

Remove URLs and symbols

Remove mixed alphanumeric tokens

Remove Arabic stopwords

📊 Feature Engineering

TF-IDF Vectorizer settings:

N-grams: (1, 2)

min_df = 5

max_df = 0.9

max_features = 30000

Sublinear TF scaling enabled

🤖 Model

Logistic Regression

max_iter = 1000

class_weight = balanced

Chosen for:

Simplicity

Strong baseline performance

Interpretability

📈 Evaluation

Model performance is evaluated using:

Precision

Recall

F1-Score

Support per class

Output example:

precision    recall  f1-score   support

📁 Project Structure
arabic-sentiment-analysis/
│
├─ arabic_sentiment_analysis.py
├─ README.md
