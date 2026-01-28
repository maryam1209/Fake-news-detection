# Fake News Detection Pipeline

## 📋 Project Overview
This project implements a complete NLP pipeline for detecting fake news articles using machine learning techniques. The system helps media organizations automatically classify news as real or fake.

## 🎯 Real-World Use Case
**Stakeholder**: Media Fact-Checking Organizations & News Publishers  
**Problem**: Manual fact-checking is slow and doesn't scale with online content volume  
**Solution**: Automated classification system with 95-99% accuracy

## 📊 Dataset
- **Source**: [Kaggle Fake and Real News Dataset](https://www.kaggle.com/datasets/clmentbisaillon/fake-and-real-news-dataset)
- **Size**: 44,898 articles
- **Classes**: Real News (1) vs Fake News (0)
- **Features**: Title, Text, Subject, Date

## 🚀 Quick Start

### Installation
```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/fake-news-detection.git
cd fake-news-detection

# Install dependencies
pip install -r requirements.txt

# Download NLTK data
python -c "import nltk; nltk.download('punkt'); nltk.download('stopwords'); nltk.download('wordnet')"
