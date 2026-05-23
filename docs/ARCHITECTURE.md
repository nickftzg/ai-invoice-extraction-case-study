# Architecture

This document describes the public-safe architecture of the private invoice extraction system.

## System Overview

```mermaid
flowchart TB
    user[User] --> frontend[React Frontend]
    frontend --> api[Flask Backend API]

    api --> upload[Upload And Extraction Routes]
    api --> results[Invoice Results Routes]
    api --> settings[Settings And Templates]
    api --> search[Search API]
    api --> training[Training API]

    upload --> orchestrator[Extraction Orchestrator]
    orchestrator --> pdf[PDF And OCR Processing]
    orchestrator --> chunking[Semantic Chunking]
    orchestrator --> embeddings[Embedding Service]
    orchestrator --> rag[Retrieval Service]
    orchestrator --> ai[AI Extraction Agent]

    pdf --> chunking
    chunking --> embeddings
    embeddings --> vector[(PostgreSQL + pgvector)]
    rag --> vector
    rag --> ai
    ai --> db[(Invoice Database)]

    results --> db
    search --> vector
    search --> db
    settings --> config[(Templates And Config)]
    training --> worker[Celery Worker]
    worker --> redis[(Redis)]
    worker --> models[(Local Model Artifacts)]
```

## Upload And Extraction Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API as Backend API
    participant Pipeline as Extraction Pipeline
    participant Vector as pgvector
    participant AI as AI Provider
    participant DB as Invoice DB

    User->>Frontend: Upload invoice
    Frontend->>API: Send file and job id
    API->>API: Validate and store upload
    API->>Pipeline: Start extraction
    Pipeline->>Pipeline: Parse PDF or OCR text
    Pipeline->>Pipeline: Create semantic chunks
    Pipeline->>Vector: Store embeddings
    Pipeline->>Vector: Retrieve relevant context
    Pipeline->>AI: Request structured extraction
    AI-->>Pipeline: Return invoice fields
    Pipeline-->>API: Return normalized result
    API->>DB: Save invoice
    API-->>Frontend: Return extraction response
    Frontend->>User: Show review screen
```

## Review And Learning Flow

```mermaid
flowchart LR
    extracted[Extracted Invoice] --> review[Review UI]
    review --> corrections[User Corrections]
    corrections --> save[Save Verified Invoice]
    save --> db[(Invoice Database)]
    save --> memory[Vendor Memory]
    save --> queue[Training Queue]

    memory --> future[Future Vendor Hints]
    queue --> training[Embedding Training]
    training --> model[Fine-Tuned Model]
```

## Search Flow

```mermaid
flowchart LR
    query[Search Query] --> api[Search API]
    api --> embed[Query Embedding]
    embed --> vector[(pgvector Chunks)]
    vector --> matches[Relevant Chunks]
    matches --> invoices[(Invoice Records)]
    invoices --> response[Search Results]
```

## Runtime Services

```mermaid
flowchart TB
    compose[Docker Compose] --> postgres[PostgreSQL + pgvector]
    compose --> redis[Redis]
    compose --> backend[Flask Backend]
    compose --> worker[Celery Worker]
    compose --> flower[Flower]
    compose --> frontend[React Frontend]

    frontend --> backend
    backend --> postgres
    backend --> redis
    worker --> postgres
    worker --> redis
    flower --> worker
```

## Key Architectural Decisions

- Use a full-stack app instead of a script-only extraction tool.
- Keep source documents, extracted results, review state, and search chunks connected.
- Use pgvector inside PostgreSQL so invoice data and semantic search data live in one database system.
- Use a review workflow because extraction quality should be verified by users.
- Keep runtime files, local models, databases, invoices, and logs out of version control.
- Keep the public repository documentation-only to protect the private implementation.
