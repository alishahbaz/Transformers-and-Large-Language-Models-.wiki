# 3. Tokenization

Tokenization is the first real step in making text usable by a model.

## Why tokenization exists

Models do not understand words. They understand numbers.

So before a model can process text, we need to:

1. Split the text into smaller units
2. Represent those units numerically

The process of splitting text into basic units is called **tokenization**.

The basic units are called **tokens**.

## Example

Take this sentence:

```text
a cute teddy bear is reading
```

One possible tokenization is:

```text
a | cute | teddy | bear | is | reading
```

Each of those pieces is a token.

Another possible tokenization could split some words into subpieces:

```text
a | cute | teddy | bear | is | read | ing
```

Which one you use depends on the tokenizer.

## Vocabulary

A **vocabulary** is the set of all tokens the tokenizer is allowed to use.

If a token is not in the vocabulary, the model cannot represent it directly.

This creates an important tradeoff:

| Larger vocabulary | Smaller vocabulary |
|---|---|
| Text may be split into fewer tokens | Text may need more tokens |
| Can be less efficient to store and learn | Shorter sequence length |
| Better for rare or complex words | Simpler and smaller |
| Higher OOV risk if not trained well | More robust, but slower to process |

Here:

- **sequence length** = number of tokens in the input
- model cost often grows with sequence length

So tokenizer design is a tradeoff between vocabulary size and sequence length.

## Three basic tokenization strategies

```mermaid
flowchart TB
T["Input text:<br/>a cute teddy bear is reading"]
W["Word level<br/>a | cute | teddy | bear | is | reading"]
C["Character level<br/>a | c | u | t | e ..."]
S["Subword level<br/>a | cute | teddy | bear | is | read | ing"]
T --> W
T --> C
T --> S
```

## 1. Word-level tokenization

Each token is a full word.

### Pros

- Simple
- Interpretable
- Easy to understand at first

### Cons

- Vocabulary can become very large
- Word variations create new tokens
- Similar words do not automatically share structure
- Out-of-vocabulary words are a real problem

Example:

```text
bear
bears
```

These are related, but in word-level tokenization they are completely separate tokens.

## 2. Character-level tokenization

Each token is a character.

### Pros

- Very small vocabulary
- No out-of-vocabulary problem for characters
- Robust to misspellings and casing changes

### Cons

- Sequence length becomes much longer
- More computation
- Less interpretable
- More context needed to rebuild meaning

Example:

```text
reading
r e a d i n g
```

This is much longer to process.

## 3. Subword tokenization

Subword tokenization sits between word-level and character-level.

It learns useful chunks from data.

Examples:

```text
reading -> read + ing
unhappy -> un + happy
```

### Pros

- Smaller sequence length than character-level
- Smaller vocabulary than word-level
- Can handle unseen words better
- Captures shared word structure

### Cons

- Requires learning a tokenizer
- Quality depends on training data
- May need domain-specific tuning

## Why subword tokenization is most common

Modern LLMs almost always use subword tokenization because it gives a strong balance:

- Not too long
- Not too large
- Robust to unseen words
- Efficient to process

## BPE: Byte Pair Encoding

One of the most common subword tokenizers is **BPE**, or **Byte Pair Encoding**.

### Core idea

BPE builds a vocabulary by repeatedly merging the most frequent token pairs.

### Simple algorithm

```mermaid
flowchart TB
A["Start with a small vocabulary<br/>for example: characters or bytes"] --> B["Count frequent adjacent token pairs"]
B --> C["Merge the most frequent pair into a new token"]
C --> D["Repeat until desired vocabulary size"]
D --> E["Use the learned tokenizer"]
```

### Example

Suppose the model sees many examples of:

```text
an
```

BPE may eventually create a token for:

```text
an
```

If it sees many examples of:

```text
tion
```

it may create a token for:

```text
tion
```

The important idea is:

> frequent patterns become their own tokens

This makes common text shorter and easier to process.

## Special tokens

Besides normal text tokens, tokenizers also use special tokens.

These are used to signal something about the sequence itself.

| Token | Purpose |
|---|---|
| `UNKNOWN` / `UNK` | Represents text that is not in the vocabulary |
| `BOS` | Beginning of sequence |
| `EOS` | End of sequence |
| `PAD` | Padding token used to make sequences the same length |
| role tokens | Examples: user, assistant, system |

## Examples of special tokens

### Unknown token

If the vocabulary only contains:

```text
teddy, cute, bear, UNKNOWN
```

and the input contains:

```text
teddy d bear
```

then the misspelled word may become:

```text
teddy UNKNOWN bear
```

### Beginning and end of sequence

A decoder may start with:

```text
BOS
```

and stop when it generates:

```text
EOS
```

### Padding

If one sentence has 3 tokens and another has 7, padding can make both the same length for batch processing.

## Vocabulary size in practice

Modern multilingual LLM tokenizers often have vocabularies on the order of:

- hundreds of thousands
- for example, around 100k–200k tokens

Exact size depends on the model and its intended languages.

## Multilingual tokenization

If a tokenizer is trained on many languages, it may:

- Share useful structure across languages
- Increase vocabulary size
- Make some single-language sequences longer than necessary

So there is a tradeoff between:

- multilingual coverage
- per-language efficiency

## Key takeaways

- Tokenization converts text into tokens
- A tokenizer is defined by its vocabulary
- Vocabulary size and sequence length are linked
- Subword tokenization is the most popular modern approach
- BPE learns tokens by merging frequent pairs
- Special tokens add control signals to the sequence

[← Back to README](Home)