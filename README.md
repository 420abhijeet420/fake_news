#  Fake News Detection using Machine Learning

A machine learning project to detect fake news articles using Natural Language Processing (NLP) techniques. Built using Python, Pandas, Matplotlib, Seaborn, and Scikit-learn with TF-IDF Vectorization and Logistic Regression.

---

## Problem Statement

With the rise of misinformation online, it's essential to build systems that can automatically detect fake news. This project classifies news articles as either **REAL** or **FAKE** based on their textual content.

---

## 📂 Dataset

- `True.csv`: Real news articles
- `Fake.csv`: Fake news articles
- Source: [Kaggle - Fake and Real News Dataset](https://www.kaggle.com/clmentbisaillon/fake-and-real-news-dataset)

---

##  Features

- Word count, article length analysis
- WordCloud and distribution plots
- Text preprocessing & vectorization (TF-IDF)
- Classification using Logistic Regression
- Evaluation with precision, recall, F1-score, and confusion matrix
- Custom input prediction support

---

##  Visualization

- Distribution of article lengths by class  
- WordClouds for both REAL and FAKE articles  
- Class balance in the dataset  

---

##  Tech Stack

- **Python**  
- **Pandas, NumPy**  
- **Matplotlib, Seaborn**  
- **Scikit-learn**  
- **TfidfVectorizer for text feature extraction**  

---

##  How to Run

1. Clone the repo  
```bash
git clone https://github.com/yourusername/fake-news-detector.git
cd fake-news-detector
