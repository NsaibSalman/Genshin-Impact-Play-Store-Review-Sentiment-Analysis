# Genshin Impact App Reviews Sentiment Analysis

## Overview

This project performs sentiment analysis on user reviews of the Genshin Impact mobile application collected from the Google Play Store.

The project explores multiple deep learning and natural language processing (NLP) approaches to classify user sentiments from app reviews into sentiment categories.

Three different modeling schemes were implemented and compared:

* TF-IDF + Multi-Layer Perceptron (MLP)
* Word2Vec + LSTM
* Word2Vec + GRU

The project includes data scraping, text preprocessing, feature extraction, deep learning model training, and performance evaluation.

---

# Objectives

* Scrape and analyze user reviews from Google Play Store.
* Perform text preprocessing for Indonesian-language reviews.
* Build sentiment classification models using machine learning and deep learning approaches.
* Compare model performance across multiple NLP architectures.
* Evaluate sentiment prediction effectiveness using classification metrics.

---

# Dataset

The dataset consists of user reviews from the Genshin Impact application on the Google Play Store.

Data was collected programmatically using the Google Play Scraper library.

Dataset attributes include:

* Review text
* Rating score
* Review metadata
* Sentiment labels

---

# Tools Used

* Python
* TensorFlow / Keras
* Scikit-learn
* Pandas
* NumPy
* NLTK
* Gensim
* Matplotlib
* Seaborn
* Google Play Scraper

---

# Project Workflow

## 1. Dataset Scraping

* Collected user reviews directly from Google Play Store.
* Stored scraped reviews into CSV format for analysis.

## 2. Data Loading and Exploratory Data Analysis

* Loaded and inspected review datasets.
* Checked missing values and duplicated records.
* Visualized score distributions.
* Explored dataset characteristics.

## 3. Text Preprocessing

Several preprocessing techniques were applied to improve text quality:

* Text cleaning
* Slang word conversion
* Case folding
* Tokenization
* Stopword removal
* Stemming
* Sentence reconstruction

## 4. Sentiment Labeling

Reviews were labeled into sentiment classes based on review scores.

---

# Modeling Schemes

## Scheme 1: TF-IDF + MLP

This scheme uses TF-IDF vectorization as feature extraction combined with a Multi-Layer Perceptron (MLP) neural network classifier.

Workflow:

* Additional preprocessing
* Train-test splitting
* TF-IDF feature extraction
* MLP model training
* Model evaluation

---

## Scheme 2: Word2Vec + LSTM

This scheme applies Word2Vec embeddings with an LSTM (Long Short-Term Memory) deep learning architecture for sentiment classification.

Workflow:

* Train-test splitting
* Word2Vec embedding generation
* Sequence preparation
* LSTM model training
* Model evaluation

---

## Scheme 3: Word2Vec + GRU

This scheme combines Word2Vec embeddings with a GRU (Gated Recurrent Unit) architecture to analyze sentiment classification performance.

Workflow:

* Train-test splitting
* Word2Vec embedding generation
* Sequence preparation
* GRU model training
* Model evaluation

---

# Model Evaluation

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-score
* Confusion Matrix
* Prediction Inference

Performance comparisons were conducted to identify the most effective sentiment analysis approach.

---

# Repository Structure

```text
genshin-impact-sentiment-analysis/
│
├── README.md
├── genshin-impact-apps-reviews-sentiment-analysis.ipynb
├── data/
│   └── Scraped_Data.csv
└── requirements.txt
```

---

# How to Run

## Clone Repository

```bash
git clone https://github.com/your-username/genshin-impact-sentiment-analysis.git
cd genshin-impact-sentiment-analysis
```

## Install Dependencies

```bash
pip install -r requirements.txt
```

## Run Notebook

Open the notebook using Jupyter Notebook or Google Colab:

```bash
jupyter notebook
```

---

# Results

<img width="665" height="546" alt="image" src="https://github.com/user-attachments/assets/38e442a2-bae5-4378-bc5d-686528abbdc7" />

The project successfully implemented and compared multiple sentiment analysis approaches for app review classification.

Deep learning architectures such as LSTM and GRU demonstrated strong capability in understanding contextual text representations compared to traditional feature extraction approaches. However there are a problem where the model cannot handle the class imbalance, namely the neutral class because its small sample size and no distinctive feature to the other class that make the model hard to catch the pattern.

---

# Future Improvements

* Change into the more effective labelling process
* Cut the class into just 2, positive and negative
* Build a model that can handle the class imbalance more effective
