# Tiny_RAG

A tiny Retrieval-Augmented Generation (RAG) pipeline. It answers questions about a small knowledge base of five Acme Robotics documents. It finds the chunks most relevant to the question and gives them to `gpt-4.1-nano`, so each answer comes from the docs and not from the model's memory.

> **Status:** design only. This repo describes the architecture. There is no code yet.

## Architecture

```mermaid
flowchart LR
    A["User question"] --> B["Embed question"]
    B --> C[("In-memory vector store<br/>5 Acme Robotics docs")]
    C -- "top-k chunks" --> D["Augment prompt<br/>with retrieved context"]
    D --> E["gpt-4.1-nano"]
    E --> F["Grounded answer"]
```

## How it works

| # | Stage | What happens |
|---|---|---|
| 1 | **User question** | The user asks a question in plain language. |
| 2 | **Embed question** | The question is converted into an embedding vector. |
| 3 | **In-memory vector store** | Holds the embedded chunks of the 5 Acme Robotics docs and runs a similarity search with the question vector. |
| 4 | **Top-k chunks** | The search returns the *k* chunks closest to the question. |
| 5 | **Augment prompt** | The retrieved chunks go into the prompt as context, together with the question. |
| 6 | **gpt-4.1-nano** | The model writes an answer using that context. |
| 7 | **Grounded answer** | The answer is based on the source docs, so it can be checked against them. |

## Components

- **Knowledge base:** 5 Acme Robotics documents, split into chunks and embedded once.
- **Vector store:** kept in memory, with no external database.
- **Retriever:** similarity search that returns the top-k chunks.
- **Generator:** OpenAI `gpt-4.1-nano`, prompted to answer only from the retrieved context.

## Tags

`rag` · `retrieval-augmented-generation` · `llm` · `embeddings` · `vector-store` · `vector-search` · `semantic-search` · `openai` · `generative-ai` · `prompt-engineering`
