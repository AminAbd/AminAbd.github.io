---
title: 'What is RAG?'
description: 'Retrieval-Augmented Generation in two lines.'
pubDate: 'Nov 27 2026'
---

**RAG (Retrieval-Augmented Generation)** is a way to make an AI model answer from your own documents. It first searches for the most relevant passages, then gives them to the model along with the question, so the answer is based on real sources instead of guesses.

## Why do we need it?

AI models only know what they were trained on, so without RAG they guess or make things up about your private or recent data. RAG lets them look things up first, so answers stay accurate, current and traceable to a source.

## How does it work?

RAG runs in two stages:

1. **Prepare.** Your documents are split into small chunks. Each chunk is turned into a vector (a list of numbers that captures its meaning) and stored in a vector database.
2. **Answer.** When you ask a question, it is turned into a vector too. The system finds the chunks closest in meaning, adds them to the prompt, and the model writes an answer from that text.
