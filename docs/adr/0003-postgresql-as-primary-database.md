# 0003. PostgreSQL as the primary database

- **Status:** Accepted
- **Date:** 2026-12-03

## Context

The core data is highly relational: books → chapters → segments → translations → versions → votes → users → reputation. Key queries join across these (best-voted version per segment weighted by voter reputation, review progress per chapter, aligned source and translation for bilingual reading). Voting must be consistent: one vote per user per segment, with the vote, the translation score and the author's reputation updated together. MongoDB was considered as an alternative.

## Decision

We will use **PostgreSQL** as the single primary database:

- Accessed from Rust through **SQLx** with compile-time checked queries; migrations managed with `sqlx-cli`.
- `JSONB` columns for genuinely flexible data (source-specific book metadata, model/prompt details of AI translations).
- Built-in full-text search for the library at first; Meilisearch may be added later if needed.
- The translation job queue lives in PostgreSQL (`SELECT … FOR UPDATE SKIP LOCKED`), so no Redis is required.
- Hosted on Neon in the cloud; a plain Postgres container when self-hosted.

## Consequences

- Relations, uniqueness constraints and transactions are enforced by the database rather than application code.
- One fewer service to run and back up.
- PostgreSQL's permissive OSI-approved license fits a 100% open-source, self-hostable project. MongoDB's SSPL is not OSI-approved, which was a further reason against it.
- Schema changes require migrations; this is intended discipline, not a burden.
