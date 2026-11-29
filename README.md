# CodeAlpha 
## Task3: Amazon Customer Review Sentiment Analysis

**Notebook by:** Ranjana Singh

**Notebook:** [codeAlpha-Amazon-sentiment-analysis.ipynb](codeAlpha-Amazon-sentiment-analysis.ipynb)

### Project Overview
This project analyses Amazon customer reviews using Natural Language Processing (NLP) and Machine Learning. The objective is to identify customer sentiment, explore emotions in reviews, and understand customer opinions through text analysis.

### Dataset
- **Source:** [Amazon Product Reviews – Kaggle](https://www.kaggle.com/datasets/srinandanv/amazon-product-reviews)
- **File:** `cleaned_amazon_reviews.csv`
- **Data:** Customer reviews, ratings, and sentiment-related information.
- **License:** MIT (reported by the dataset mirror; verify on the original Kaggle page).

### Tools and Technologies
- Python, Pandas, NumPy
- Matplotlib and Seaborn
- NLTK (VADER)
- Scikit-learn
- TF-IDF and Logistic Regression
- WordCloud

### Work Performed
1. Loaded and explored the dataset.
2. Checked missing values and duplicates and cleaned the data.
3. Classified reviews as Positive, Neutral, or Negative using star ratings.
4. Analysed sentiment distribution and customer ratings.
5. Preprocessed review text for NLP.
6. Performed VADER sentiment analysis.
7. Detected emotion-related words using a custom dictionary.
8. Analysed frequent words and created sentiment-based word clouds.
9. Trained a Logistic Regression model using TF-IDF.
10. Evaluated the model using accuracy, classification reports, and a confusion matrix.
11. Performed error analysis and tested the model on new reviews.

### Key Findings
- Positive reviews were more common than neutral reviews in the dataset.
- Negative reviews help highlight customer dissatisfaction and possible areas for improvement.
- VADER and machine learning provide different approaches to identifying sentiment.
- Word clouds help visualize frequently used words in customer reviews.
- Some reviews are difficult to classify because of mixed opinions, context, and sarcasm.
  
### Model Performance

- **Model:** Logistic Regression
- **Feature Extraction:** TF-IDF
- **Accuracy:** 84.00%
- **Test Samples:** 4,251

**Classification Report:**

| Sentiment | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| Negative | 0.73 | 0.55 | 0.63 |
| Neutral | 0.41 | 0.10 | 0.16 |
| Positive | 0.86 | 0.97 | 0.91 |
| **Weighted Average** | **0.81** | **0.84** | **0.81** |

### Limitations
- Sentiment labels based on star ratings may not always represent the actual meaning of review text.
- Emotion detection uses a custom dictionary-based method. It counts emotion-related words but does not understand context, negation, or sarcasm. NRCLex was not used.
- Product-wise comparison was not performed because a usable product identifier was unavailable.

### Conclusion
This project provided practical experience in NLP, sentiment analysis, text preprocessing, data visualization, and machine learning. The analysis demonstrates how customer reviews can help businesses understand customer opinions, identify concerns, and improve customer satisfaction.
