# 03 – Text Mining

Keempat notebook ini disusun mengikuti alur text mining: prapemrosesan → ekstraksi fitur → klasifikasi.

| Notebook | Isi | Dataset | Colab |
|---|---|---|---|
| [`01_preprocessing_teks.ipynb`](01_preprocessing_teks.ipynb) | Tokenisasi, normalisasi, stopwords, stemming, lemmatization (NLTK) | Korpus Alice in Wonderland (NLTK Gutenberg) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabriellaaan/machine-learning-practice-notebooks/blob/main/03-text-mining/01_preprocessing_teks.ipynb) |
| [`02_ekstraksi_fitur.ipynb`](02_ekstraksi_fitur.ipynb) | BoW, TF-IDF, embeddings, n-grams, hashing, LDA, NMF, POS | Teks contoh tentang NLP | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabriellaaan/machine-learning-practice-notebooks/blob/main/03-text-mining/02_ekstraksi_fitur.ipynb) |
| [`03_klasifikasi_teks_us_economic_news.ipynb`](03_klasifikasi_teks_us_economic_news.ipynb) | Naive Bayes, Logistic Regression, SVM, Decision Tree, Voting | US Economic News (8.000 artikel) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabriellaaan/machine-learning-practice-notebooks/blob/main/03-text-mining/03_klasifikasi_teks_us_economic_news.ipynb) |
| [`04_klasifikasi_teks_complaints.ipynb`](04_klasifikasi_teks_complaints.ipynb) | Gaussian dan Multinomial Naive Bayes | Keluhan konsumen (`complaints_processed.csv`) | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gabriellaaan/machine-learning-practice-notebooks/blob/main/03-text-mining/04_klasifikasi_teks_complaints.ipynb) |

**Prasyarat:** `nltk`, `spacy` (model `en_core_web_sm`), `contractions`, dan `scikit-learn`.
