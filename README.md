# AI Invoice Extraction System - Case Study

This repository is a public portfolio case study for a private full-stack invoice extraction project.

The production source code is intentionally not included. The goal of this repository is to explain the system design, technical decisions, and engineering work at a level that is useful for interviews without exposing private implementation details, customer data, prompts, templates, trained models, or runtime files.

## What The Project Does

The application processes invoice PDFs and images, extracts structured invoice data, stores extracted results, and provides a review workflow where users can verify and correct fields.

Main capabilities:

- Invoice upload and extraction
- PDF and OCR-based document processing
- Structured field and line-item extraction
- Review and correction workflow
- Vendor-specific learning from corrections
- Template-assisted extraction
- Semantic search over extracted invoice content
- Embedding-based retrieval for improved context selection
- Background training and model management support
- Dashboard, invoice list, search, template, schema, and settings views

## Technology Stack

Backend:

- Python
- Flask
- SQLAlchemy
- PostgreSQL with pgvector
- Redis
- Celery
- Sentence-transformers embeddings
- LLM provider integration

Frontend:

- React
- Vite
- JavaScript
- API client layer for backend communication

Infrastructure:

- Docker Compose
- PostgreSQL
- Redis
- Celery worker
- Flower monitoring

## Documentation

- [Project Overview](docs/PROJECT_OVERVIEW.md)
- [Architecture](docs/ARCHITECTURE.md)
- [Services Reference](docs/SERVICES.md)
- [Security And Privacy](docs/SECURITY_AND_PRIVACY.md)

## Repository Scope

Included:

- High-level project overview
- Architecture diagrams
- Service responsibility descriptions
- Public-safe design notes
- Privacy and publishing notes

Not included:

- Backend or frontend source code
- API keys or environment files
- Prompt files
- Runtime configuration
- Uploaded invoices
- Customer or vendor data
- Local databases
- Trained models
- Vector stores
- Logs

## Why The Source Code Is Private

The project contains original implementation work, extraction logic, prompt design, template behavior, and learning workflows. Keeping the code private protects the work while still allowing the architecture and engineering decisions to be discussed publicly.

## Status

The private project has been cleaned up for presentation, with documentation separated from runtime files and local-only artifacts. This public repository is meant to be a professional overview, not an installable open-source package.
