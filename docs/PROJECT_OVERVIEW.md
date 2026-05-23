# Project Overview

AI Invoice Extraction System is a private full-stack application for processing invoices and turning unstructured PDF or image documents into structured invoice records.

This public document describes the project at a portfolio level. It does not include source code, prompts, templates, invoice files, databases, trained models, or customer data.

## Problem

Manual invoice processing is slow and error-prone. Invoices vary by vendor, layout, language, currency, and table structure, which makes simple fixed-position extraction unreliable.

The project addresses this by combining:

- PDF text extraction
- OCR support for image-based files
- Layout-aware parsing
- Semantic chunking
- Embedding search
- Retrieval-augmented extraction
- LLM-assisted structured extraction
- Human review and correction
- Vendor-specific learning over time

## User Workflow

1. A user uploads an invoice PDF or image.
2. The backend validates and stores the file.
3. The document is parsed into text and layout-aware blocks.
4. The system creates chunks and embeddings.
5. Relevant context is retrieved for each invoice field.
6. The extraction agent returns structured invoice data.
7. The result is saved and displayed to the user.
8. The user reviews and corrects fields if needed.
9. Corrections improve future extraction through vendor memory, templates, and training support.

## Main Application Areas

### Backend

The backend is responsible for:

- Upload handling
- Extraction orchestration
- PDF and OCR processing
- Embedding generation
- Vector search
- AI provider integration
- Invoice persistence
- Review and correction storage
- Vendor memory
- Template management
- Dynamic schema support
- Background training workflows

### Frontend

The frontend is responsible for:

- Invoice upload
- Extraction progress display
- Invoice list and detail pages
- Review workflow
- Search
- Template management
- Schema management
- AI and embedding settings
- Dashboard and statistics views

### Runtime Services

The project is designed to run with:

- PostgreSQL for invoice data
- pgvector for semantic search
- Redis for job/progress infrastructure
- Celery for background work
- Docker Compose for local orchestration

## Extraction Strategy

The extraction system uses a hybrid approach instead of relying on a single method.

### Deterministic Processing

Rule-based logic is used where invoices are predictable:

- Stable vendor templates
- Known field locations
- Repeated table patterns
- Currency and amount normalization
- Basic line-item parsing

### Retrieval-Augmented Extraction

For less predictable documents, the system chunks the invoice, embeds the chunks, and retrieves relevant context before asking an AI extraction agent to produce structured output.

This helps reduce irrelevant context and makes extraction more focused.

### Human Review Loop

The project includes a review workflow because invoice extraction should be treated as a verification task, not only a prediction task.

Corrections are useful because they can:

- Improve vendor-specific hints
- Help create reusable templates
- Feed training queues
- Reveal missing custom fields

## Data Model Summary

The private implementation stores:

- Invoice header fields
- Invoice line items
- Source PDF references
- Review status
- Extracted and corrected values
- Vendor memory entries
- Template definitions
- Embedding chunks for semantic search

Runtime databases and generated artifacts are intentionally excluded from the public case-study repository.

## Engineering Highlights

- Separated upload routes from extraction business logic.
- Centralized the current extraction pipeline behind an orchestrator service.
- Added a clear documentation layer for architecture and service responsibilities.
- Removed duplicated legacy service folders from the private codebase.
- Consolidated reusable extraction utilities under the backend package.
- Cleaned ignore rules for runtime files, generated artifacts, local models, databases, and user uploads.
- Preserved functionality while improving project organization and presentation quality.

## Current Limitations

The private project still has areas that can be improved:

- Some route groups still live in the main backend application file and could be moved into focused blueprints.
- More automated tests would improve confidence around extraction, persistence, and review behavior.
- Template and prompt configuration can be further separated from runtime-generated state.
- The extraction flow can continue to be simplified as older compatibility paths are retired.

These are normal next steps for a growing full-stack project and are useful talking points in interviews because they show awareness of tradeoffs.
