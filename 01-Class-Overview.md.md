# 1. Class Overview

This page summarizes the purpose, audience, prerequisites, logistics, and exam structure of the course.

## Main goal

The goal of CME 295 is to help you understand:

- How large language models work
- How the Transformer architecture works
- How LLMs are trained
- What they are good at
- What they are not good at
- How they are used in real systems

The class is not just a list of names and acronyms. The goal is to build a mental model of how language models process text.

## Who is this class for?

| Audience | Why it is useful |
|---|---|
| Future researchers | Gives a broad view of LLM techniques, training, and applications |
| Builders / project students | Helps you understand coding agents and LLM tools |
| Anyone wanting AI literacy | Explains how modern AI text tools actually work |

## Prerequisites

You do not need to be an expert, but some background helps.

| Topic | What to know |
|---|---|
| Linear algebra | Vectors, matrices, matrix multiplication |
| Machine learning basics | What a loss function is |
| Neural networks | Basic idea of a neural network |
| Embeddings | Helpful, but the course will explain them |

If you know what a matrix is and what a neural network does, you are ready to begin.

## Logistics

| Item | Details |
|---|---|
| Meeting time | Fridays, 3:30 to 5:20 |
| Units | Two units |
| Grading option | Letter or credit/no credit |
| Recordings | Posted within about two days |
| Homework | None |
| Exams | Midterm and final |
| Slides | Posted one day before lecture |

## Exams

| Exam | Scope | Notes |
|---|---|---|
| Midterm | First four lectures | Example midterm available online |
| Final | Last five lectures | Example final available online |
| Total exam weight | 50% of grade | There are nine lectures total |

The exams include multiple-choice and free-response questions.

## Materials

| Resource | Purpose |
|---|---|
| Lecture recordings | Watch in class or remotely |
| Slides | Main lecture material |
| Textbook | Companion reading |
| Cheat sheet | Concise, up-to-date review |
| Ed / Canvas | Questions and announcements |

## What is different from previous versions?

The field changes quickly. The course is updated to include newer topics such as:

- Post-training techniques
- AI agents
- Coding agents
- New modeling paradigms beyond simple token-by-token generation
- Diffusion-style language modeling and related approaches

If you are preparing for exams, use the current year’s lectures.

## Does the class connect to industry?

Yes.

Especially in the second part of the course, the focus moves toward real applications, including:

- How LLMs are applied
- How agents work
- How models are used in production-like settings
- What practitioners need to understand

## How should I prepare?

Good preparation usually looks like:

1. Attend lectures regularly
2. Read the slides before and after
3. Focus on what is actually covered in class
4. Use the cheat sheet before exams
5. Practice with available exam examples

Anything discussed in class is fair game for the exams.

## Mental map

```mermaid
flowchart TB
A["Understand LLMs"] --> B["Transformer architecture"]
A --> C["Training"]
A --> D["Applications and limits"]
B --> E["Agents and real systems"]
C --> E
D --> E
```

## Key takeaway

This class is designed to turn a confusing pile of acronyms into a connected mental model:

- Text becomes tokens
- Tokens become vectors
- Vectors become context-aware representations
- Attention makes representations stronger
- Transformers scale these ideas
- Scaling plus training leads to modern LLMs

[← Back to README](README)
