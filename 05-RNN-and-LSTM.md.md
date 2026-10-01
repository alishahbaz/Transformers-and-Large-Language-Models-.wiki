# 5. RNN and LSTM

RNNs were the dominant sequence models before Transformers.

They improved on static embeddings by modeling sequence context.

## Core idea: the hidden state

An RNN processes tokens one at a time.

At each step, it uses:

- the current token
- the hidden state from the previous step

The **hidden state** is meant to summarize what the model has seen so far.

## Simple diagram

```mermaid
flowchart LR
x1["Token 1"] --> h1["Hidden state 1"]
h1 --> h2["Hidden state 2"]
x2["Token 2"] --> h2
h2 --> h3["Hidden state 3"]
x3["Token 3"] --> h3
```

## What the RNN is doing

For a sentence like:

```text
a cute teddy bear is reading
```

the model does something like this:

1. Read `a`
2. Update hidden state
3. Read `cute`
4. Update hidden state
5. Read `teddy`
6. Update hidden state
7. Continue

At each step, the model uses both:

- the current input
- the accumulated history in the hidden state

This allows the model to use word order.

## Uses of RNNs

RNNs were used for many tasks, including:

- sentiment classification
- language modeling
- translation
- sequence labeling

For classification, the model could process the whole sequence and then use the final hidden state to make a prediction.

For generation, the model could repeatedly predict the next token.

## The big limitation: long-range dependency

RNNs compress everything they have seen into one hidden state that keeps changing.

That is powerful, but also fragile.

If something important happened far in the past, the model may forget it.

Example:

```text
My teddy bear is cute. It is three feet tall.
```

The word `It` refers to `teddy bear`.

That may be easy if the reference is close.

But if the reference is many sentences earlier, the hidden state may no longer carry enough information.

This is called the **long-range dependency problem**.

## Vanishing gradients

Another related issue is that training RNNs over long sequences can be difficult because gradients can shrink as they are backpropagated through time.

This is known as the **vanishing gradient problem**.

It makes it harder for the model to learn dependencies far apart.

## Why RNNs are slow

RNNs are inherently sequential.

To compute the hidden state at step `t`, you first need the hidden state from step `t - 1`.

That means:

- you cannot easily process the whole sequence in parallel
- training and inference can be slower than more parallel architectures

## LSTM: a common RNN variation

**LSTM** stands for **Long Short-Term Memory**.

LSTMs added a second memory pathway called the **cell state**.

The idea was to let information persist for longer.

### Simple idea

- hidden state: short-term working information
- cell state: longer-lived information channel

This helped, but it did not fully solve all the problems.

LSTMs were better than basic RNNs, but still had:

- scaling challenges
- sequential processing
- difficulty with very long-range dependencies

## Summary table

| Method | Context? | Word order? | Main weakness |
|---|---|---|---|
| Word2Vec | No | No | Static word vectors only |
| RNN | Yes | Yes | Long-range dependencies, sequential training |
| LSTM | Yes | Yes | Better memory, still sequential and limited |

## Why this leads to attention

The key insight is:

> instead of forcing all past information into one hidden state, let the model look directly at previous tokens.

That is the idea behind attention.

[← Back to README](Home)