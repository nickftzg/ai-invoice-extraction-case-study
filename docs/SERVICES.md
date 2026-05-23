# Services Reference

This document describes the main service responsibilities in the private project without exposing source code or implementation-specific prompts.

## API Services

### Upload And Extraction API

Responsible for accepting invoice files and starting extraction.

- Validates uploaded PDFs and images.
- Stores files in a runtime upload area.
- Converts image uploads when needed.
- Creates a progress channel for the frontend.
- Passes the file to the extraction orchestrator.
- Saves successful extraction results.
- Returns structured invoice data to the UI.

### Progress API

Responsible for real-time extraction status.

- Streams extraction progress events.
- Reports current job status.
- Supports Redis-backed progress state.
- Supports local in-memory progress state for development.

### Invoice Results API

Responsible for saved invoice records.

- Lists invoices.
- Loads invoice details.
- Updates reviewed fields.
- Deletes invoices.
- Serves the source PDF when permitted.
- Tracks review counts.
- Sends correction data to vendor memory where appropriate.

### Configuration API

Responsible for user-adjustable extraction behavior.

- Reads extraction prompt settings.
- Saves prompt configuration changes.
- Provides previews of configured extraction instructions.
- Works with template and schema management flows.

### Template API

Responsible for reusable vendor or layout guidance.

- Creates templates.
- Updates templates.
- Deletes templates.
- Looks up templates by vendor.
- Supports deterministic and AI-assisted extraction paths.

### Search API

Responsible for semantic search over processed invoices.

- Embeds user search queries.
- Searches vectorized invoice chunks.
- Maps matching chunks back to invoice records.
- Returns invoice-level search results.

### Training API

Responsible for model training control.

- Reports training queue state.
- Starts training jobs.
- Tracks training status.
- Lists available local models.
- Selects the active embedding model.

## Extraction Services

### Extraction Orchestrator

Coordinates the current main extraction flow.

- Receives a stored invoice file path.
- Calls PDF and OCR processing.
- Calls semantic chunking.
- Calls embedding generation.
- Stores document chunks.
- Retrieves relevant context.
- Calls the AI extraction agent.
- Returns normalized invoice data.

### PDF And OCR Processing

Extracts readable content from uploaded invoices.

- Reads PDF text.
- Handles image-based documents through OCR support.
- Preserves page-level information where available.
- Extracts text blocks and layout hints used by downstream services.

### Chunking Service

Turns document text into meaningful retrieval units.

- Groups text into invoice-related chunks.
- Adds page and type metadata.
- Identifies likely supplier, customer, totals, metadata, and line-item regions.
- Improves retrieval quality compared with simple character splitting.

### Embedding Service

Creates vector representations of invoice chunks and search queries.

- Loads the configured embedding model.
- Supports public base models and private fine-tuned models.
- Creates embeddings for storage and retrieval.
- Works with pgvector-backed storage.

### Retrieval Service

Provides field-specific context to the extraction agent.

- Searches stored chunks by semantic similarity.
- Retrieves likely evidence for invoice fields.
- Applies score thresholds.
- Reduces the amount of irrelevant text sent to the AI provider.

### AI Extraction Agent

Converts retrieved context and invoice text into structured data.

- Builds extraction requests for the configured AI provider.
- Returns invoice fields in a controlled schema.
- Uses template hints when available.
- Uses vendor memory hints when available.
- Normalizes extracted values before returning them to the application.

### Deterministic Extraction Services

Extract predictable values without calling an AI provider.

- Use template fields.
- Read known layout regions.
- Normalize amounts and currencies.
- Parse repeated line-item patterns.
- Fill known vendor fields when the layout is stable.

## Learning And Review Services

### Vendor Detection

Identifies the likely vendor from invoice text.

- Normalizes vendor names.
- Looks for known vendor indicators.
- Enables vendor-specific templates and memory.

### Vendor Memory

Stores lessons from user corrections.

- Tracks fields corrected by users.
- Retrieves hints for future invoices from the same vendor.
- Helps avoid repeated extraction mistakes.
- Supports custom field discovery.

### Auto Template Creation

Uses repeated corrections to suggest reusable templates.

- Looks for stable corrected fields.
- Converts review patterns into extraction guidance.
- Reduces future manual work for recurring vendors.

### Dynamic Schema

Allows the project to support fields beyond the original invoice schema.

- Adds custom fields.
- Updates field definitions.
- Removes fields when no longer needed.
- Keeps review and extraction flows flexible.

## Data Services

### Invoice Database Layer

Persists the business records.

- Invoice header fields
- Line items
- Review status
- Source file references
- Corrected values
- Vendor-specific learning data

### Vector Repository

Persists semantic search data.

- Stores document chunks.
- Stores embeddings.
- Stores page and chunk metadata.
- Deletes stale chunks when documents are reprocessed.
- Searches by vector similarity.

### Training Queue

Tracks verified invoices that can improve future embedding models.

- Adds verified invoices.
- Counts available training examples.
- Clears completed queue entries.
- Supports manual and scheduled training workflows.

## Runtime Services

### PostgreSQL And pgvector

Stores both relational invoice data and semantic vector data.

This avoids running a separate vector database and keeps invoice records and retrieval chunks close together.

### Redis

Supports job state, progress tracking, and background worker coordination.

### Celery Worker

Runs background work that should not block HTTP requests.

- Training jobs
- Scheduled checks
- Long-running processing tasks when enabled

### Flower

Provides worker monitoring during local development and debugging.

## Public Repository Boundary

The public case-study repository should describe these services, but it should not include:

- Source code
- Prompts
- Templates derived from real invoices
- Uploaded invoices
- Customer or vendor data
- Databases
- Vector stores
- Model files
- Environment files
- Logs
