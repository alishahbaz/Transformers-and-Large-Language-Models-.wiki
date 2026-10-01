# 6. Attention and Self-Attention

Attention is the key idea that makes Transformers work.

## The core motivation

In an RNN, a model sees the past only through the hidden state.

Attention says:

> what if each token can directly look at other tokens?

This gives the model direct access to relevant information instead of relying on a single compressed memory.

## Simple analogy

Imagine you are trying to explain the meaning of one word in a sentence.

Instead of relying only on a summary of everything you read so far, you can point directly to the other words that matter.

That is the spirit of attention.

## Attention in one sentence

Attention lets a token gather information from other tokens based on relevance.

## Q, K, V

The standard attention framework uses three objects:

| Name | Meaning | Simple analogy |
|---|---|---|
| Query | What am I looking for? | Question |
| Key | What do I represent? | Label |
| Value | What information do I carry? | Payload |

## Intuitive example

Suppose we are computing a better representation of:

```text
teddy bear
```

The query for `teddy bear` might effectively ask:

> Which words help me understand what this token is about?

Then it compares that query to the keys of other tokens.

If `cute` is very relevant, the dot product between:

- query for `teddy bear`
- key for `cute`

may be high.

That means the final representation of `teddy bear` will include a lot of information from `cute`.

## Dot-product attention

The most common attention mechanism uses dot products to measure similarity.

High dot product = high relevance.

## The core formula

```text
Attention(Q, K, V) = softmax((Q K^T) / sqrt(d_k)) V
```

## What each part does

| Part | Role |
|---|---|
| `Q K^T` | Compute similarity scores between queries and keys |
| `sqrt(d_k)` | Scaling factor for stability |
| `softmax` | Convert scores into weights that sum to 1 |
| `V` | The actual content being combined |
| final result | Weighted combination of values |

## Why softmax?

Softmax turns raw scores into a probability-like distribution.

That lets us interpret attention weights as:

- how much each token matters
- weights that sum to 1

## Why scale by sqrt(d_k)?

If vectors are high-dimensional, dot products can become large.

Large values can make softmax very peaked and unstable.

Dividing by `sqrt(d_k)` helps keep the values well-behaved.

## Matrix view

```mermaid
flowchart LR
X["Input X<br/>n x d_model"] -->|W_Q| Q["Q<br/>n x d_k"]
X -->|W_K| K["K<br/>n x d_k"]
X -->|W_V| V["V<br/>n x d_v"]
Q --> S["Q K^T / sqrt(d_k)<br/>n x n"]
K --> S
S --> SM["Softmax<br/>n x n"]
SM --> M["Weights x V<br/>n x d_v"]
V --> M
M --> O["Output<br/>n x d_v"]
```

## Shape table

| Object | Shape | Meaning |
|---|---|---|
| `X` | `n x d_model` | sequence of token embeddings |
| `Q` | `n x d_k` | queries for all tokens |
| `K` | `n x d_k` | keys for all tokens |
| `V` | `n x d_v` | values for all tokens |
| `Q K^T` | `n x n` | similarity matrix |
| `softmax` output | `n x n` | attention weights |
| final output | `n x d_v` | context-aware token representations |

Here:

- `n` = sequence length
- `d_model` = main model dimension
- `d_k` = key/query dimension
- `d_v` = value dimension

## How are Q, K, and V created?

They are learned.

You start with token embeddings and project them into different spaces:

```text
Q = X W_Q
K = X W_K
V = X W_V
```

The projection matrices `W_Q`, `W_K`, and `W_V` are learned during training.

## Self-attention

In **self-attention**, the queries, keys, and values all come from the same sequence.

That means:

- every token can look at every other token in the sequence
- each token’s representation is updated as a function of the whole sequence

This is a huge change from RNNs, where information had to be carried step by step through a hidden state.

## Important consequence: order disappears

If tokens can all attend to all other tokens, the model no longer inherently knows their positions.

That is why Transformers add **position information** separately.

This is usually done with position embeddings.

## Attention vs self-attention

| Type | Source of Q, K, V | Example use |
|---|---|---|
| General attention | Can come from different sequences | Encoder-to-decoder interaction |
| Self-attention | Q, K, V all come from the same sequence | Tokens interacting within one sequence |

## Key takeaways

- Attention lets tokens directly access other tokens
- QKV is the standard mechanism
- Dot products measure relevance
- Softmax turns relevance scores into weights
- Values are combined using those weights
- Self-attention computes each token as a function of all tokens
- Position must be added separately

[← Back to README](Home)