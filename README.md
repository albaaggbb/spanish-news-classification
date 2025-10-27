# News Classifier in Spanish

## Overview
This project implements a **text classification model** to automatically identify the topic of Spanish-language news articles. The dataset includes articles labeled into categories such as **Macroeconomy, Innovation, Partnerships, Regulations, Sustainability, and Reputation**.  

The project explores various **Natural Language Processing (NLP) techniques** and machine learning models to build an accurate classifier.


## Features

- **Text Preprocessing**  
  - Lowercasing and removal of non-alphabetic characters  
  - Stopword removal (Spanish)  
  - Tokenization  
  - Stemming and Lemmatization  

- **Feature Extraction**  
  - Count Vectorizer (Bag-of-Words)  
  - TF-IDF Vectorizer  

- **Machine Learning Models**  
  - Multinomial Naive Bayes  
  - Logistic Regression (with class balancing)  
  - Linear Support Vector Machine (SVM, with class balancing)  

- **Evaluation**  
  - Accuracy  
  - Weighted F1-score  
  - Confusion matrices for detailed per-class performance  

- **Visualizations**  
  - Label distribution  
  - Word clouds per category  
  - Top words per article (TF-IDF)  
  - Confusion matrices  


## Dataset
The dataset used in this project is publicly available on Kaggle: [Spanish News Classification](https://www.kaggle.com/datasets/kevinmorgado/spanish-news-classification).  
  
- Structure: 1,217 news articles with columns:
  - `url`: Original link to the news article  
  - `news`: Text of the news article  
  - `Type`: Category label  

- Categories:
  - Macroeconomy (`Macroeconomia`)  
  - Innovation (`Innovacion`)  
  - Partnerships (`Alianzas`)  
  - Regulations (`Regulaciones`)  
  - Sustainability (`Sostenibilidad`)  
  - Reputation (`Reputacion`)  
  - Other (`Otra`)  

- Note: There is **class imbalance**, e.g., "Reputacion" has very few samples.


## Preprocessing

- **Lowercasing** and **stopword removal** reduces vocabulary and noise.  
- **Tokenization** splits text into words for further processing.  
- **Stemming** reduces words aggressively to their roots.  
- **Lemmatization** preserves valid words while reducing dimensionality.  
- **Vocabulary sizes**:
  - Original: 49,748  
  - Cleaned: 27,084  
  - Stemmed: 13,086  
  - Lemmatized: 20,011  

Lemmatized text is preferred for feature extraction due to its balance of interpretability and compactness.


## Feature Extraction

- **Count Vectorizer**: Converts text into a sparse matrix of word counts.  
- **TF-IDF Vectorizer**: Captures word importance across the corpus, highlighting informative words.  
- Top words per article can be visualized using TF-IDF scores.


## Model Training

- **Train/Test Split**: 80% training, 20% testing  
- **Input features**: TF-IDF representation of lemmatized text  

### Models Evaluated

| Model                  | Accuracy | F1-score |
|------------------------|---------|----------|
| Naive Bayes            | 0.725   | 0.677    |
| Logistic Regression    | 0.869   | 0.869    |
| Linear SVM             | 0.881   | 0.880    |

- **Linear SVM** achieved the **best performance** and is recommended for deployment.


## Insights

- TF-IDF and lemmatized text provide the best feature representation.  
- Misclassifications mainly occur between **semantically similar categories** or **underrepresented classes**.  
- Weighted metrics and class balancing improve performance on smaller classes.  
- Confusion matrices and word clouds provide useful interpretability.


## Requirements

- Python >= 3.9
- Pandas
- NumPy
- Scikit-learn
- NLTK
- SpaCy (es_core_news_sm)
- Matplotlib
- Seaborn
- WordCloud

### Install SpaCy Spanish model:

```bash
python -m spacy download es_core_news_sm
```


## Conclusion

This project demonstrates an end-to-end Spanish news classification system, highlighting:
- The importance of careful preprocessing and feature extraction
- Comparison of different machine learning models
- Effective handling of class imbalance and semantic similarity
- Linear SVM with lemmatized TF-IDF features provides the best combination of accuracy, robustness, and interpretability.


## Author
This project was developed by Alba Górriz.