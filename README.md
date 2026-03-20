Fake News Detection Pipeline
📋 Project Overview
Complete NLP pipeline for detecting fake news articles using machine learning. Achieves 99.52% accuracy to help media organizations combat misinformation.

Real-World Use Case: Media organizations need automated tools for fact-checking.

🚀 Quick Start
Installation

bash

git clone https://github.com/username/fake-news-detection.git

cd fake-news-detection

pip install -r requirements.txt

python -c "import nltk; nltk.download('punkt stopwords wordnet')"

Dataset
Download from Kaggle:

text
kaggle datasets download -d clmentbisaillon/fake-and-real-news-dataset
unzip fake-and-real-news-dataset.zip
🔧 Implementation
1. Data Exploration
44,898 articles (50% fake, 50% real)

Features: Title, Text, Subject, Date

2. Preprocessing Pipeline
Text cleaning & lowercasing

Tokenization & stopword removal

Lemmatization

Result: 30-40% text reduction

3. Feature Engineering
Feature	Dimensions	Type
Bag-of-Words	5,000	Sparse
TF-IDF	5,000	Sparse
Word2Vec	100	Dense
4. Models Tested
Model Type	Algorithm	Best Accuracy
Generative	Naive Bayes	94.09%
Discriminative	Logistic Regression	99.52%
Discriminative	Linear SVM	99.40%
📊 Results
Performance Summary
Model	Accuracy	F1-Score	Training Time
Logistic Regression (BoW)	99.52%	99.50%	1.71s
Linear SVM (TF-IDF)	99.40%	99.37%	2.03s
Naive Bayes (TF-IDF)	94.09%	93.82%	0.03s
Key Findings
Discriminative models outperform generative by 5-6% accuracy

Bag-of-Words works best for this task

Trade-off: Naive Bayes is 50x faster but less accurate

🎯 Recommendations
For Media Organizations:
High-accuracy verification: Logistic Regression + BoW (99.52%)

Real-time monitoring: Naive Bayes + TF-IDF (0.03s training)

Memory-constrained: Logistic Regression + Word2Vec (100D)
