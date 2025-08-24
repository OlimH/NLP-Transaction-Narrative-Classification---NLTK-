# NLP Transaction Narratives Classification

## Goal
Classify free-text transaction descriptions into categories such as Salary, Purchase, Suspicious Activity, Transfer, Refund.

## Tech Stack
Python, NLTK, Scikit-learn, Matplotlib, Seaborn

## Features
- Generate synthetic transaction narratives
- Text preprocessing with NLTK (tokenization, stopwords removal, lemmatization)
- TF-IDF vectorization
- Multi-class classification with Multinomial Naive Bayes
- Evaluation using classification report and confusion matrix
- Sample predictions on new narratives

## How to Run
1. Install dependencies:
   pip install -r requirements.txt
2. Open and run notebooks/transaction_nlp_classification.ipynb in Jupyter Notebook
3. The notebook will automatically save synthetic_transactions.csv in the data/ folder.
