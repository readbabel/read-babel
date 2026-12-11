# 0001. Record architecture decisions

- **Status:** Accepted
- **Date:** 2026-12-03

## Context

ReadBabel is an open-source project that will be built by volunteers over several years. New contributors need to understand not only how the system is built but why, without having been part of earlier discussions.

## Decision

We will record architecturally significant decisions as Architecture Decision Records in `docs/adr/`, using the format in `template.md`. A decision is significant if it affects the structure, the main technologies, the data model, licensing, or is costly to reverse.

## Consequences

- Contributors can read the history of key choices in the repository itself.
- Proposing a significant change means writing an ADR in the same pull request, which adds a little effort but makes reviews easier.
- Superseded decisions stay in the repository, so the reasoning is never lost.
