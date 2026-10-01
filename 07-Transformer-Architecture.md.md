# 7. Transformer Architecture

This page explains how attention becomes the full Transformer architecture.

## Why is it called “Attention Is All You Need”?

Before Transformers, many sequence models relied on recurrence.

The Transformer says:

> we can drop recurrence and instead let tokens interact directly through attention.

That is why attention became the core building block.

## Original goal: machine translation

The original Transformer was introduced for machine translation.

The setup is:

- input: source sentence
- output: target sentence

Example:

```text
English: a cute teddy bear is reading
French: ...
```

The architecture has two main parts:

- encoder
- decoder

## High-level architecture

```mermaid
flowchart LR
subgraph ENCODER["Encoder"]
IE["Input embedding"] --> PE["+ Position embedding"]
PE --> SA["Self-attention"]
SA --> FF["Feed-forward network"]
FF --> ENC["Contextual representations"]
end

subgraph DECODER["Decoder"]
BOS["BOS token"] --> DPE["+ Position embedding"]
DPE --> MSA["Masked self-attention"]
MSA --> CA["Cross-attention<br/>Q from decoder<br/>K/V from encoder"]
CA --> DFF["Feed-forward network"]
DFF --> LIN["Linear + softmax"]
end

ENC --> CA
LIN --> NEXT["Next token"]
NEXT -->|feed back| DPE
```

## Encoder

The encoder’s job is to understand the input sequence.

It takes the source tokens and produces rich, context-aware representations.

## Decoder

The decoder’s job is to generate the target sequence, one token at a time.

It uses:

- its own generated tokens so far
- the encoder’s representations

## Step 1: input embedding

Each token is mapped to a vector using an embedding lookup table.

This gives each token a base representation.

Important:

- at this stage, the representation is token-level
- it is not yet fully context-aware

## Step 2: position embedding

Because self-attention does not inherently know order, the model adds positional information.

There are two common approaches:

| Approach | Idea | Pros | Cons |
|---|---|---|---|
| Learned positions | Train a separate embedding for each position | Flexible | Limited to positions seen during training |
| Sinusoidal positions | Use sine/cosine functions at different frequencies | Can generalize better, smooth relative position structure | Less directly learned |

### Why different frequencies?

A useful analogy is a clock:

- seconds rotate fast
- minutes rotate slower
- hours rotate slower still

Together, they let you represent time precisely.

Similarly, different sine/cosine frequencies let the model represent position in a structured way.

## Encoder block

A typical encoder block contains:

1. self-attention
2. residual connection
3. normalization
4. feed-forward network
5. residual connection
6. normalization

## What does self-attention do in the encoder?

It lets each token interact with every other token in the input.

After self-attention, each token representation is no longer just about that token alone.

It now includes information from the rest of the sequence.

## Feed-forward network

After attention, each token passes through a feed-forward network.

This is usually a small MLP that:

- projects to a larger dimension
- applies a nonlinearity
- projects back to the model dimension

This helps the model learn more complex transformations.

## Decoder block

A decoder block usually contains:

1. masked self-attention
2. residual connection
3. normalization
4. cross-attention
5. residual connection
6. normalization
7. feed-forward network
8. residual connection
9. normalization

## Masked self-attention in the decoder

The decoder generates one token at a time.

When predicting the next token, it should only look at:

- tokens already generated
- not future tokens that do not exist yet

That is why decoder self-attention is **masked**.

The mask blocks attention to future positions.

### Simple mask idea

For a sequence of 3 tokens, a causal mask allows:

```text
      t1  t2  t3
t1     1   0   0
t2     1   1   0
t3     1   1   1
```

This means:

- `t1` can only look at `t1`
- `t2` can look at `t1` and `t2`
- `t3` can look at `t1`, `t2`, and `t3`

In practice, blocked positions are often assigned very negative values, such as `-inf`, before softmax. After softmax, those positions get effectively zero weight.

## Cross-attention

Cross-attention connects the decoder to the encoder.

In the original Transformer:

- queries come from the decoder
- keys and values come from the encoder

This lets the model ask:

> given what I am currently generating, which parts of the source sentence matter?

## Output layer

After the final decoder block, the model applies:

1. a linear layer
2. a softmax over the vocabulary

This produces probabilities for the next token.

## Autoregressive generation

Generation works step by step:

1. Start with `BOS`
2. Pass through decoder
3. Predict next token
4. Append that token
5. Repeat
6. Stop when `EOS` is produced

This is why it is called **autoregressive**:

> the output so far is fed back as input to generate the next step.

## Multi-head attention

Instead of doing attention once, Transformers usually do it multiple times in parallel.

Each “head” can learn a different kind of relationship.

For example, different heads may learn to focus on:

- nearby words
- syntax
- semantics
- long-distance references

The outputs from all heads are concatenated and then projected back to the model dimension.

## Training tricks used in the original Transformer

| Trick | Purpose |
|---|---|
| Residual connections | Make deep networks easier to train |
| Layer normalization | Stabilize activation scales |
| Dropout | Improve generalization |
| Multi-head attention | Capture multiple relationship types |
| Label smoothing | Avoid overconfident predictions and improve generalization |

## Residual connections

A residual connection adds the input back into the output:

```text
output = x + Sublayer(x)
```

This helps with training deep models and preserves information flow.

## Layer normalization

Layer normalization normalizes activations across features.

This helps the network train more stably.

## Dropout

During training, dropout randomly disables some activations.

This prevents the model from relying too heavily on specific patterns.

## Label smoothing

Instead of forcing the model to put 100% probability on one exact target word, label smoothing spreads a little probability over other words.

This can improve generalization.

## Dimension summary

| Symbol | Meaning |
|---|---|
| `n` | sequence length |
| `d_model` | main embedding dimension |
| `d_k` | query/key dimension |
| `d_v` | value dimension |
| `d_ff` | feed-forward hidden dimension |
| `h` | number of attention heads |

## What matters most?

If you had to boil the Transformer down, the most important parts are:

1. **attention**
2. **feed-forward layers**

Most of the model’s capacity and learning happens in those components. The rest are largely architectural tricks that help the model train better and behave better.

[← Back to README](Home)