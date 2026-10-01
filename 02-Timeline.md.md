# 2. Timeline: How We Got Here

This page explains the high-level story behind modern language models.

## Big picture

```mermaid
flowchart LR
A["2010s<br/>RNNs + task-specific models"] --> B["2017<br/>Transformer<br/>Attention Is All You Need"]
B --> C["Scaling<br/>data + compute + parameters"]
C --> D["2022<br/>ChatGPT<br/>chat interface breakthrough"]
D --> E["2025/2026<br/>LLM agents<br/>coding assistants"]
```

## The 2010s: many models for many tasks

In the 2010s, the field was very task-specific.

You often had:

- One model for sentiment
- One model for translation
- One model for named entity recognition
- One model for another narrow NLP task

The dominant architecture was the recurrent neural network, or RNN.

This worked, but models were usually narrow and not as scalable as they later became.

## 2017: the Transformer

The paper **Attention Is All You Need** introduced the Transformer.

Why it mattered:

- It replaced recurrence with attention
- It was much more parallelizable
- It scaled well with more data, compute, and parameters
- It became the foundation for modern LLMs

This is the turning point from “many task-specific RNNs” to “one scalable architecture that can be trained on huge text corpora.”

## Scaling

After 2017, researchers and engineers scaled Transformers along several axes:

- More parameters
- More training tokens
- More compute
- Better training objectives
- Better inference systems

This is how we moved from machine translation models to general-purpose language models.

## 2022: ChatGPT and the product moment

ChatGPT was a major product-level turning point.

Before it, many people had not directly interacted with conversational language models in a polished way. After it, LLMs became widely visible and widely used.

This shifted the field from “research architecture” to “massive product category.”

## From chat to agents

More recently, the focus expanded from:

- “Can the model answer a question?”

to:

- “Can the model take actions?”
- “Can it use tools?”
- “Can it write and run code?”
- “Can it complete multi-step tasks?”

That is the move from conversational assistants to agentic systems.

## Why this matters

The story is not just history. It explains the design choices we will keep seeing:

- Why attention is central
- Why scaling matters
- Why tokenization matters
- Why context is hard
- Why modern systems often combine LLMs with tools and agents

[← Back to README](Home)