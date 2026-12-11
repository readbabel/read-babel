# 0004. Segment-based data model for books and translations

- **Status:** Accepted
- **Date:** 2026-12-03

## Context

Phase 1 only needs whole-book AI translation, but Phase 2 (paragraph-level proofreading, voting, bilingual reading) and Phase 3 (sentence alignment for language learning) all depend on addressing small pieces of text precisely and stably. Retrofitting this later would mean migrating every stored translation.

## Decision

From Phase 1, every book is split on import into stable, addressable units:

- `book` — source language, license, moderation status, metadata.
- `chapter` — belongs to a book, ordered.
- `segment` — one paragraph (or equivalent block) of source text, with a stable ID and an order within its chapter. Segment IDs never change once created.
- `translation` — a segment's translation into one target language; holds many **versions**.
- `translation_version` — the text, its author (a user or a model with prompt version), timestamps and an optional `parent_version_id`. How a version may be changed depends on who wrote it:
  - **Own version:** the author chooses either to **edit it in place** (same version, same ID, `updated_at` changes) or to **create a new version based on it** (new version whose `parent_version_id` points to the old one).
  - **Someone else's version** (another user, or a model): editing in place is not allowed. Changing it always **creates a new version** owned by the editor, with `parent_version_id` pointing to the version it was based on.
  - A version created from scratch has no parent. The `parent_version_id` links form a tree per translation, so every derived version can be traced back to the text it started from and its original author.
  - The API enforces these rules: an update request on a version whose author is not the current user is rejected, and the client must create a new version instead.
  - In-place edits append the previous text to the version's `revisions` column (PostgreSQL `jsonb`): an array of `{ "text": ..., "timestamp": ... }` objects, oldest first, so no text is ever lost. No editor is stored, since only the version's author can edit it in place.
- `vote`, `comment`, `glossary_entry` — attached to translation versions or books.

AI translation runs chapter by chapter with surrounding context, but results are stored per segment.

## Consequences

- Proofreading, voting, history, attribution and side-by-side reading work without changing the model.
- Authors can fix typos in their own version without creating noise in the history, while other people's work is never overwritten and always credited through the parent link.
- Votes and comments stay attached to a version across its in-place edits, so a vote may refer to slightly older text; the revision history shows what changed. New versions start with no votes.
- Revision history lives inside the version row (`revisions` as `jsonb`), so no extra table or join is needed; the column grows with each in-place edit, and individual revisions cannot be queried or referenced on their own. An index on `parent_version_id` walks the version tree.
- Bilingual reading can align source and translation by segment ID.
- More rows than storing whole chapters; acceptable for PostgreSQL at our scale, with indexes on `(chapter_id, position)` and `(segment_id, language)`.
- Re-importing a corrected source file needs a careful matching step to keep segment IDs stable.
