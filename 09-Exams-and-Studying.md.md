# 9. Exams and Studying

This page helps you focus your study time.

## Exam structure

| Item | Details |
|---|---|
| Midterm | Covers the first four lectures |
| Final | Covers the last five lectures |
| Total exam weight | 50% |
| Question types | Multiple choice and free response |
| Homework | None |

Example past exams are available online.

## General study advice

Because there are no homeworks, the best strategy is usually:

1. understand the material as it is introduced
2. review slides regularly
3. do available practice problems
4. use the cheat sheet before exams
5. focus on concepts actually covered in class

## What is likely to be on the exam?

Usually, anything discussed in lecture is fair game.

Topics not covered in class but present in the textbook may not be expected.

## High-yield concepts

| Topic | What to know |
|---|---|
| Tokenization | word vs character vs subword |
| Vocabulary | tradeoff with sequence length |
| BPE | merges frequent pairs |
| Special tokens | `BOS`, `EOS`, `PAD`, `UNK` |
| One-hot encodings | simple but not meaningful |
| Embeddings | dense, learned, meaningful vectors |
| Word2Vec | CBOW and skip-gram |
| Word2Vec limitations | static, context-free, no word order |
| RNN | hidden state, sequential processing |
| LSTM | cell state improves memory |
| Long-range dependency | difficulty remembering distant context |
| Attention | direct access to other tokens |
| QKV | query, key, value |
| Attention formula | `softmax(QK^T / sqrt(d_k)) V` |
| Softmax | converts scores into weights/probabilities |
| Self-attention | Q, K, V from same sequence |
| Position embeddings | needed because attention loses order |
| Encoder | builds context-aware input representations |
| Decoder | generates output autoregressively |
| Masked self-attention | prevents looking at future tokens |
| Cross-attention | decoder queries encoder keys/values |
| Multi-head attention | multiple learned attention subspaces |
| Residual connections | help deep training |
| Layer normalization | stabilizes activations |
| Dropout | regularization |
| Label smoothing | softens targets |
| Autoregressive generation | predict next token, feed it back |

## Study path

```mermaid
flowchart LR
A["Lecture"] --> B["Slides + notes"]
B --> C["Practice problems"]
C --> D["Cheat sheet review"]
D --> E["Midterm / Final"]
```

## How to make the biggest gain

Do not try to memorize everything at once.

Instead, make sure you can answer these questions clearly:

1. Why do we need tokenization?
2. Why are one-hot encodings not enough?
3. What does Word2Vec learn, and what does it miss?
4. How does an RNN use a hidden state?
5. What is the main weakness of RNNs?
6. What is attention?
7. What do Q, K, and V represent?
8. Why do we use softmax in attention?
9. Why do we need position embeddings?
10. What is the difference between self-attention and cross-attention?
11. Why is decoder self-attention masked?
12. How does autoregressive generation work?

If you can explain those, you are in good shape.

[← Back to README](Home)