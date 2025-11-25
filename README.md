# 📚 Day 66 – LSTM Sentiment Analysis using PyTorch

This project implements sentiment analysis using an **LSTM neural network** in PyTorch. The model is trained on the **IMDb movie reviews dataset** and predicts whether a review expresses **positive** 😊 or **negative** 😞 sentiment.

---

## 🚀 Objective
Build an LSTM model capable of understanding sentence context and classifying the sentiment of a given review.

---

## 🔧 Tech Stack

| Component   | Tool |
|------------|------|
| Framework  | PyTorch |
| Dataset    | IMDb (via `datasets`) |
| Model Type | LSTM |
| Language   | Python |
| Platform   | Google Colab / Jupyter |

---

## 🧠 Model Architecture

Text → Tokenization → Embedding → LSTM → Fully Connected → Sigmoid → Sentiment


---

## ⚙ Configuration

```python
BATCH_SIZE = 64
EMBEDDING_DIM = 128
HIDDEN_DIM = 256
NUM_EPOCHS = 2
LEARNING_RATE = 1e-3


predict_sentiment("This movie was amazing! I loved it.")


Epoch 1/2 → Train Acc: 78.12% | Val Acc: 80.45%
Epoch 2/2 → Train Acc: 83.55% | Val Acc: 84.89%

