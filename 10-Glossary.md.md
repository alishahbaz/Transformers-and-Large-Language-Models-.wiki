# 10. Glossary

Quick definitions for the most important terms.

| Term | Meaning |
|---|---|
| Attention | A mechanism that lets a token gather information from other tokens based on relevance |
| Autoregressive | Generating output one token at a time and feeding previous outputs back in |
| BPE | Byte Pair Encoding, a common subword tokenization algorithm |
| CBOW | Continuous Bag of Words, a Word2Vec task that predicts a center word from context |
| Cross-attention | Attention where Q, K, and V come from different sequences, often decoder to encoder |
| Decoder | Transformer component that generates the output sequence |
| Dropout | A regularization technique that randomly disables units during training |
| Embedding | A learned numerical vector representing a token or other object |
| Encoder | Transformer component that builds representations of the input sequence |
| FFN | Feed-forward network, usually a small MLP used inside Transformer blocks |
| Hidden state | In RNNs, the evolving vector summarizing the sequence seen so far |
| Label smoothing | Softening target probabilities to improve generalization |
| Layer normalization | Normalizing activations to improve training stability |
| LSTM | Long Short-Term Memory, an RNN variant with a cell state |
| Masked self-attention | Self-attention with future positions blocked, used in decoders |
| Multi-head attention | Running multiple attention operations in parallel with different learned projections |
| One-hot encoding | A sparse vector representation with one 1 and the rest 0 |
| Out-of-vocabulary | A token that is not present in the tokenizer’s vocabulary |
| Padding token | A special token used to make sequences the same length |
| Position embedding | Extra information added so the model knows token order |
| Query | In attention, the representation asking “what should I attend to?” |
| Key | In attention, the representation used to match against a query |
| Value | In attention, the content that gets combined using attention weights |
| Residual connection | Adds the input to the output of a sublayer to improve training |
| RNN | Recurrent neural network, a sequential sequence model |
| Self-attention | Attention where queries, keys, and values all come from the same sequence |
| Softmax | A function that converts scores into weights or probabilities that sum to 1 |
| Skip-gram | A Word2Vec task that predicts surrounding words from a center word |
| Subword tokenization | Splitting text into meaningful chunks smaller than full words |
| Token | A basic unit of text after tokenization |
| Tokenizer | The component that converts text into tokens |
| Transformer | The attention-based architecture introduced in “Attention Is All You Need” |
| Vocabulary | The full set of tokens a model can use |
| Word2Vec | An early method for learning meaningful word vectors |

[← Back to README](Home)