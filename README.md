Fake News Detection Pipeline
Project Overview
Complete NLP pipeline for detecting fake news using machine learning. Helps media organizations classify news as real or fake with 99.5% accuracy.

Real-World Use Case: Media Fact-Checking Organizations combat misinformation at scale.

Quick Start
Installation
text
git clone https://github.com/username/fake-news-detection.git
cd fake-news-detection
pip install -r requirements.txt
python -c "import nltk; nltk.download('punkt stopwords wordnet')"
Run Pipeline
Execute fake_news_detection.ipynb or run the complete Python code.

Dataset
Source: Kaggle Fake and Real News Dataset (44,898 articles)

Classes: Real News (1) vs Fake News (0)

Features: Title, Text, Subject, Date

Balance: 50/50 split

Pipeline Architecture
Data Preprocessing

Text cleaning (lowercase, URL removal)

Tokenization & stopword removal

Lemmatization

Result: 30-40% text reduction

Feature Engineering

Bag-of-Words: 5,000 dimensions

TF-IDF: 5,000 dimensions

Word2Vec: 100 dimensions

Models Implemented

Multinomial Naive Bayes (Generative)

Logistic Regression (Discriminative)

Linear SVM (Discriminative)

Results
Performance
Model	Accuracy	F1-Score	Training Time
Logistic Regression (BoW)	99.52%	99.50%	1.71s
Linear SVM (TF-IDF)	99.40%	99.37%	2.03s
Naive Bayes (TF-IDF)	94.09%	93.82%	0.03s
Key Findings
Discriminative models outperform generative (99.5% vs 94%)

Bag-of-Words works best for this task

Naive Bayes is 50x faster but less accurate
