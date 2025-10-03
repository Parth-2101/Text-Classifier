# BERT + Scratch Transformer: Multi-Class Text Classification

##  Notebook Overview

| Notebook | What it does |
|:--|:--|
| `BERT_Classifier.ipynb` | Fine-tunes a pretrained BERT model for supervised text classification. *Note:* GitHub may not preview it reliably—download or clone to run locally. |
| `Transformer_Text_Classifier.ipynb` | Implements a compact Transformer classifier from scratch using pretrained Word2Vec vectors and custom attention blocks. |

## Heads-Up

If `BERT_Classifier.ipynb` doesn’t render on GitHub, download the file or clone the repo; it runs normally in local environments.

## Aim
Train a high-accuracy model that assigns one of **43** categories to each input text.

---

## 🔩 How It’s Built

### 1) BERT Fine-Tuning
- **Data:** `train.csv` with **Category** and **Text**
- **Preprocessing:**
  - Stop-word removal
  - Lemmatization
  - Text normalization
  - *(Optional)* augmentation
- **Metrics reported:**
  - Training & validation loss curves
  - Accuracy, precision, recall, F1
- **Hyperparameter tuning:**
  - Learning rate
  - Batch size
  - Epoch count  
  Documented with notes on performance impact.

---

### 2) Transformer Classifier (From Scratch)
- **Embeddings:** Pretrained Word2Vec
- **Positioning:** Sinusoidal positional encodings
- **Attention:** Multi-head self-attention
- **Head:** Feed-forward classifier
- **Training:** End-to-end optimization with full evaluation

---
