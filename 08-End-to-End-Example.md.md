# 8. End-to-End Example

This page walks through the full pipeline from input text to generated output.

We will use a simple translation-style setup:

```text
English: a cute teddy bear is reading
```

and imagine we want to generate a translated or continued sequence.

## Full flow

```mermaid
sequenceDiagram
participant Source as Source sentence
participant Tokenizer as Tokenizer
participant Encoder as Encoder
participant Decoder as Decoder

Source->>Tokenizer: English sentence
Tokenizer->>Encoder: token IDs + position embeddings
Encoder-->>Decoder: encoder K/V representations
Decoder->>Decoder: start with BOS + position
Decoder->>Decoder: masked self-attention
Decoder->>Encoder: cross-attention
Decoder->>Decoder: FFN -> logits -> next token
Decoder->>Decoder: append token and repeat until EOS
```

## Step-by-step

### 1. Tokenize the input

First, the source text is split into tokens.

For example:

```text
a | cute | teddy | bear | is | reading
```

The exact tokens depend on the tokenizer.

### 2. Map tokens to embeddings

Each token ID is looked up in an embedding table.

So each token becomes a vector.

At this point, each token has a base representation.

### 3. Add position embeddings

Because self-attention does not know order, we add position information.

The model now represents:

- what the token is
- where it appears

### 4. Pass through encoder blocks

The encoder applies repeated blocks of:

- self-attention
- feed-forward networks
- residuals
- normalization

After the encoder, each token has a rich contextual representation.

These encoder outputs can be used as keys and values in cross-attention.

### 5. Start decoding with BOS

The decoder begins with a special starting token:

```text
BOS
```

This tells the model:

> start generating

### 6. Add position to decoder input

The decoder also adds positional information to its input.

At the first step, the only target token is `BOS`.

### 7. Masked self-attention

The decoder performs self-attention over the target tokens generated so far.

At step 1, that is just `BOS`.

At later steps, it can attend to:

- `BOS`
- previously generated target tokens

It cannot attend to future tokens.

### 8. Cross-attention

Next, the decoder attends to the encoder output.

In this step:

- queries come from the decoder
- keys and values come from the encoder

This lets the decoder use information from the source sentence.

### 9. Feed-forward network

The decoder then applies a feed-forward layer.

This allows the model to transform the representation further.

### 10. Predict the next token

The final representation is projected to the vocabulary:

1. linear layer
2. softmax

This gives a probability distribution over all possible next tokens.

### 11. Choose a token

A decoding strategy chooses the next token.

Common strategies include:

- greedy decoding: pick the highest probability
- sampling: sample from the distribution
- beam search: keep multiple candidate sequences

For simplicity, imagine we pick the most likely token.

### 12. Repeat

The chosen token is appended to the decoder input.

Then the whole decoder process repeats.

This continues until the model produces:

```text
EOS
```

## Why `BOS` is not usually the final output

`BOS` is an input signal.

It tells the model where generation begins.

The final stopping signal is usually:

```text
EOS
```

## Why there are two kinds of softmax

This often confuses people.

| Where | What softmax does |
|---|---|
| inside attention | converts Q-K similarity scores into attention weights |
| at output layer | converts model logits into next-token probabilities |

They both use softmax, but they serve different purposes.

## What makes the Transformer work?

If you want the shortest answer:

- attention lets tokens gather relevant context
- feed-forward layers do a lot of the learning
- scaling and data make the system powerful
- the rest is mostly architectural engineering that helps training and generalization

## Common confusion checklist

| Question | Short answer |
|---|---|
| Does the encoder see the whole source? | Yes |
| Does the decoder see future target tokens? | No |
| Why is decoder self-attention masked? | To prevent cheating during generation |
| Where do position embeddings matter? | Because attention alone does not encode order |
| What stops generation? | Usually `EOS` |
| What is the most important part? | Attention plus feed-forward layers |

[← Back to README](Home)