# 4. Token Representations and Word2Vec

Once we have tokens, the next question is:

> How do we represent them numerically in a meaningful way?

This page covers one-hot encodings and Word2Vec.

## The naive approach: one-hot encoding

The simplest way to represent a token is a one-hot vector.

If the vocabulary size is `V`, each token is represented by a vector of length `V` with exactly one `1` and the rest `0`.

Example:

```text
a       -> [1, 0, 0, 0, 0, 0]
cute    -> [0, 1, 0, 0, 0, 0]
teddy   -> [0, 0, 1, 0, 0, 0]
bear    -> [0, 0, 0, 1, 0, 0]
is      -> [0, 0, 0, 0, 1, 0]
reading -> [0, 0, 0, 0, 0, 1]
```

## The problem with one-hot encodings

One-hot vectors are:

- very sparse
- very high-dimensional
- uninformative about similarity

For example:

```text
teddy bear
soft
book
```

We would like the model to learn that:

- `teddy bear` and `soft` are related
- `book` is less directly related

But one-hot encodings give no sense of similarity at all.

All one-hot vectors are orthogonal to each other.

That is not useful for language.

## What we really want

We want **meaningful embeddings**.

An embedding is a vector that captures useful structure.

For example:

- similar words should have similar vectors
- related concepts should have related geometry
- vectors should support useful math like similarity

This is what early embedding methods like Word2Vec tried to learn.

## Word2Vec idea

Word2Vec learns word vectors using a **proxy task**.

A proxy task is not the final goal itself, but it forces the model to learn useful representations.

The two classic tasks are:

| Method | Task |
|---|---|
| CBOW | Predict a center word from surrounding context |
| Skip-gram | Predict surrounding words from a center word |

## CBOW

**Continuous Bag of Words** predicts a target word from its context.

Example:

```text
a cute [teddy] bear is reading
```

Given the surrounding words, predict:

```text
teddy
```

## Skip-gram

**Skip-gram** predicts context words from a center word.

Example:

Given:

```text
teddy
```

Predict nearby words such as:

```text
cute, bear, reading
```

## Simple neural network example

```mermaid
flowchart LR
A["One-hot input<br/>size V"] --> B["Hidden state<br/>size d"]
B --> C["Probability over vocabulary<br/>size V"]
C --> D["Cross-entropy loss"]
D -->|update| B
```

Suppose:

- vocabulary size `V = 6`
- hidden dimension `d = 2`

If the input token is `a`, its one-hot vector might be:

```text
[1, 0, 0, 0, 0, 0]
```

The model computes a hidden vector, for example:

```text
[0.2, 0.9]
```

Then it predicts a probability distribution over all vocabulary words, for example:

```text
a:       0.1
cute:    0.4
teddy:   0.2
bear:    0.1
is:      0.1
reading: 0.1
```

If the target word is `cute`, we want its probability to be high.

The model is trained with a loss function such as cross-entropy.

## What gets learned?

After training, the hidden vectors become meaningful.

That means:

- similar words have similar vectors
- related words sit close together in vector space

Classic analogy examples include:

```text
king - man + woman ≈ queen
Paris - France + Germany ≈ Berlin
```

The exact examples vary, but the point is the same:

> the model learns useful geometric structure in vector space

## Limitations of Word2Vec

Word2Vec was important, but it has clear limitations.

| Limitation | Explanation |
|---|---|
| Context-free | The same word gets the same vector in every sentence |
| No word order | It does not naturally model sequence order |
| Out-of-vocabulary | Unseen words may still be a problem |
| Dimension grows with vocabulary | Each token needs a learned vector |

### Context-free example

Consider the word:

```text
bank
```

It can mean:

- river bank
- financial bank

Word2Vec gives the same vector in both cases.

### Word order example

These two sentences use the same words:

```text
The child is hugging the teddy bear.
The teddy bear is hugging the child.
```

Word2Vec, by itself, does not capture that the meaning changes with order.

## Why this matters

Word2Vec showed that:

- tokens can be represented by dense vectors
- those vectors can capture semantic similarity
- simple proxy tasks can teach useful representations

But it did not solve:

- context
- word order
- long-range dependencies

That is where sequence models like RNNs come in.

[← Back to README](Home)