# Text Sentiment Analysis — RNN, LSTM and Transformers

Step-by-step implementations of sentiment classification, from the basics of recurrent networks to an LSTM trained on IMDB movie reviews.

| Folder | Contents |
|---|---|
| `01_rnn_from_scratch/` | Tokenization, vocabulary, text-to-sequence, padding, embeddings, hidden-state calculations, and a complete `SimpleRNN` sentiment model (scripts numbered 1–20 in learning order) |
| `02_lstm_imdb_sentiment/` | LSTM sentiment classifier on the Keras IMDB dataset (10,000-word vocabulary, 200-token reviews): loading, decoding and the full model |
| `03_transformer_sentiment/` | Encoder-only Transformer sentiment classifier and a pre-trained BERT sentiment pipeline |

## Run
```bash
pip install -r requirements.txt
python 02_lstm_imdb_sentiment/3_LSTMModel.py
```

## Tech stack
Python · TensorFlow / Keras (Embedding, SimpleRNN, LSTM) · Hugging Face Transformers

## Author

**Aditya Namdeo Parit** · B.Tech CSE (Hons. AI & ML), KIT's College of Engineering, Kolhapur  
GitHub: [Adityaparit02](https://github.com/Adityaparit02) · LinkedIn: [aditya-parit-3702a4232](https://www.linkedin.com/in/aditya-parit-3702a4232)
