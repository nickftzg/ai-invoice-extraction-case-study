# Security And Privacy

This public repository is documentation-only. It is intentionally separated from the private implementation repository.

## What Must Stay Private

Do not publish:

- Backend source code
- Frontend source code
- API keys
- `.env` files
- AI prompts
- Real invoice PDFs or images
- Customer data
- Vendor data
- Database files
- Vector database files
- Local model artifacts
- Fine-tuned models
- Training data
- Runtime logs
- Generated templates from real invoices

## Why This Matters

Invoice extraction projects often contain sensitive business information even when the code itself looks harmless.

Risk areas include:

- Uploaded invoice files
- Extracted invoice records
- Vendor names and addresses
- Customer names and addresses
- Payment details
- Tax identifiers
- Training examples created from reviewed invoices
- Prompt and template logic that represents original project work

## Public Repo Safety Rules

- Keep the repository documentation-only.
- Use diagrams and descriptions instead of source code.
- Use generic examples only.
- Do not include screenshots that show real invoice data.
- Do not include exact prompts or private templates.
- Do not include database dumps.
- Do not publish model artifacts.
- Keep an all-rights-reserved license notice.

## Suggested GitHub Description

Portfolio case study for a private full-stack AI invoice extraction system using Flask, React, PostgreSQL, pgvector, Redis, Celery, OCR, embeddings, RAG, and human review workflows.

## Suggested Visibility Strategy

- Keep the production project private.
- Publish only this case-study repository.
- Use this repository for interviews, CV links, and portfolio discussion.
- Share code privately only when necessary and only with trusted reviewers.
