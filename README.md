# NLP with deep learning

| Notebook | Task | Result |
|---|---|---|
| `distilbert_pos_tagging.ipynb` | Fine-tune DistilBERT for part-of-speech tagging | 96.63% accuracy, 95.58% macro F1 |
| `covid_tweet_sentiment.ipynb` | 5-class tweet sentiment with GloVe embeddings | see below |
| `tfidf_from_scratch.ipynb` | TF-IDF with NumPy and pandas | worked example |

## Sentiment results (3,798 test tweets)
| Model | Accuracy | Macro F1 |
|---|---|---|
| Logistic regression | 43.13% | 42.95% |
| Neural network (PyTorch) | 45.68% | 46.86% |

**Limitation:** averaging word vectors loses word order and negation. A fine-tuned transformer would be the next step.

## Run it
Open a notebook in Google Colab and choose **Run all**. Use a GPU runtime for DistilBERT.
