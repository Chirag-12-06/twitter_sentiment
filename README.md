# Twitter Sentiment Analysis

A machine learning project that performs sentiment analysis on Twitter data using Natural Language Processing (NLP) and Naive Bayes classification.

## Overview

This project analyzes sentiment from tweets using text preprocessing, feature extraction, and machine learning techniques. The model classifies tweets as either positive (label 0) or negative (label 1).

## Dataset

- **File**: `twitter.csv`
- **Size**: 31,962 tweets
- **Features**: 
  - `id`: Tweet identifier
  - `tweet`: Tweet text content
  - `label`: Sentiment label (0 = positive, 1 = negative)

## Features

- **Data Exploration**: Statistical analysis and visualization of tweet distributions
- **Text Visualization**: Word cloud generation to visualize most common words
- **Text Preprocessing**: 
  - Punctuation removal
  - Stopwords removal
  - Tokenization
- **Feature Extraction**: Count Vectorization with custom text cleaning pipeline
- **Machine Learning**: Multinomial Naive Bayes classifier for sentiment prediction
- **Model Evaluation**: Confusion matrix and classification report

## Technologies Used

- **Python 3.13**
- **Libraries**:
  - `pandas` - Data manipulation
  - `numpy` - Numerical operations
  - `scikit-learn` - Machine learning and preprocessing
  - `nltk` - Natural language processing
  - `seaborn` & `matplotlib` - Data visualization
  - `wordcloud` - Word cloud generation

## Installation

```bash
pip install numpy pandas seaborn matplotlib wordcloud nltk scikit-learn