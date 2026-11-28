# SMS Spam Detection

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/KHUBAIB-MEO/sms-spam-detection/blob/main/SMS_Spam_Detection.ipynb)

A machine learning project that classifies SMS messages as **spam** or **ham** (normal), built in Google Colab with scikit-learn.

**Author:** Khubaib | Software Engineering, Air University, Karachi Campus

## Problem statement

Predict whether an SMS message is **spam or ham** for **mobile phone users** using the **text of the message (TF-IDF word features)**, so that a **messaging app or telecom company** can **automatically filter spam and protect users from scams and phishing**.

## Dataset

- **Source:** [SMS Spam Collection (UCI), on Kaggle](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)
- **Size:** 5,572 rows and 5 columns in the raw file. Three columns were almost empty and were dropped, leaving `label` (ham or spam) and `message` (SMS text).
- **Missing values:** none in `label` and `message`.
- **Duplicates:** 403 duplicate rows removed, leaving **5,169 rows** (4,516 ham, 653 spam, about 12.6% spam).
- **Label:** `label` (ham = 0, spam = 1). The classes are imbalanced, so accuracy alone is not enough.

## Approach

1. **EDA:** class balance, message length (spam messages are longer), most common words in each class.
2. **Cleaning:** removed duplicates, lowercase, removed numbers and symbols, removed English stopwords.
3. **Split:** 80% train / 20% test, `random_state=42`, stratified (4,135 train rows, 1,034 test rows).
4. **Baseline:** a `DummyClassifier` that always predicts "ham" (about 87% accuracy, 0% spam recall).
5. **Pipeline:** one scikit-learn `Pipeline` (fill empty text, TF-IDF with 3,000 features, model), so the vectorizer is fitted only on training data and there is no data leakage.
6. **Model comparison:** 5-fold stratified cross-validation on the training set, scored with spam F1.
7. **Evaluation:** the chosen model is scored once on the test set. Then the wrong predictions are read and explained.

## Models compared

| Model | CV F1 (spam), mean ± std |
|---|---|
| Baseline (always ham) | TODO |
| Naive Bayes | TODO |
| Logistic Regression | TODO |
| Linear SVM | TODO |
| Random Forest | TODO |

## Results (test set)

**Chosen model:** Linear SVM (TODO: change this if cross-validation picked a different model)

| Metric | Score |
|---|---|
| Accuracy | 0.9816 |
| Precision (spam) | 0.9828 |
| Recall (spam) | 0.8702 |
| F1 (spam) | 0.9231 |

Confusion matrix (1,034 test messages):

| | Predicted ham | Predicted spam |
|---|---|---|
| **Actual ham** | 901 | 2 |
| **Actual spam** | 17 | 114 |

## What the model gets wrong

- TODO: write 2 or 3 reasons after reading the wrong predictions in the notebook (for example, spam that looks like a normal chat message, and words removed by cleaning).
- The dataset is old (UK, 2000s). A modern phishing message such as "Your account is blocked. Click the link to verify" was classified as ham.

## How to run

1. Click the **Open in Colab** badge above.
2. Choose **Runtime > Run all**. The dataset downloads automatically with `kagglehub`, so no file upload is needed.

## Tech stack

Python, pandas, NumPy, matplotlib, seaborn, NLTK (stopwords), scikit-learn, kagglehub.

## Project files

| File | What it is |
|---|---|
| `SMS_Spam_Detection.ipynb` | Full notebook with outputs and charts |
| `SMS_Spam_Detection.pptx` | 5-minute presentation |
| `README.md` | This file |

## Limitations and future work

- Trained on English messages from the 2000s only. No Roman Urdu or modern phishing examples.
- Next steps: add phishing and Roman Urdu data and retrain on the combined data, try word pairs (`ngram_range=(1, 2)`), keep numbers and symbols, and fine-tune a transformer model such as DistilBERT.

## Credit

Dataset: Almeida, T.A., Gómez Hidalgo, J.M., Yamakami, A. (2011), SMS Spam Collection, UCI Machine Learning Repository.
