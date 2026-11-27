---
title: 'How RAG works, in plain terms'
description: 'Retrieval-Augmented Generation explained step by step: chunking, embeddings, retrieval and answering.'
pubDate: 'Nov 27 2026'
---

A language model only knows what it was trained on. Ask it about your own documents, such as recipes, company policies or last week's meeting notes, and it will guess. **Retrieval-Augmented Generation (RAG)** fixes this by looking up the relevant text first and handing it to the model along with your question.

## The pipeline

1. **Chunk.** Split your documents into small pieces, usually a few hundred words each. A whole document is too big and too vague to match against a question.
2. **Embed.** Turn each chunk into a vector, a list of numbers that captures its meaning. Chunks about similar things end up close together.
3. **Store.** Save the vectors in a vector database.
4. **Retrieve.** Embed the user's question the same way and find the chunks whose vectors are closest to it.
5. **Generate.** Send the question plus those chunks to the model and tell it to answer using only that context.

## Why it works

The model never has to memorise your data. It reads the right pages at question time, so answers can cite sources and stay current when documents change.

## Where it breaks

- **Bad chunks.** If a chunk cuts an answer in half, retrieval returns half an answer.
- **Wrong retrieval.** The closest vector isn't always the most useful passage.
- **Access control.** If users shouldn't see everything, retrieval must filter by permission *before* anything reaches the model. This is the part most tutorials skip.

I'll go deeper on each of these in later posts.
