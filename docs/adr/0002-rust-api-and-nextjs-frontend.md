# 0002. Rust backend API and Next.js frontend

- **Status:** Accepted; the authentication decision is superseded by [0006](0006-auth0-for-authentication.md)
- **Date:** 2026-12-03

## Context

ReadBabel needs a web frontend (library, reader, proofreading editor) and a backend that handles uploads, EPUB parsing, a translation job queue, voting and authentication. The project runs on a small, donation-funded budget and must be easy to self-host.

Frontend and backend are built by different volunteers, often in parallel. The API between them must be agreed on before either side builds on it, so that the contract is a deliberate design decision reviewed by both sides rather than a side effect of backend code.

## Decision

- The backend is a **Rust API** in `api/`, built with **Axum** on Tokio.
- The frontend is a **Next.js 15 + TypeScript** app in `web/`, using shadcn/ui and Tailwind.
- The two communicate over a **RESTful API described by OpenAPI 3.1**, following a **design-first** process:
  - The OpenAPI spec in `api/openapi.yaml` is the **single source of truth** for the API contract. It is written by hand, before any Rust code for the endpoint exists.
  - Every new endpoint or contract change starts as a pull request that changes **only the spec** (paths, request and response schemas, status codes, error format, examples). Reviewers from both the API and web sides discuss the design there.
  - The Rust implementation of an endpoint is written **only after that spec pull request is approved and merged**. An implementation pull request must not change the contract; if the design turns out wrong, a new spec pull request comes first.
  - The spec is never generated from Rust code (no `utoipa` or similar annotations as the source of the contract).
- The contract is enforced in CI:
  - the spec is linted (`spectral`) against our API style rules (resource naming, plural nouns, HTTP verbs and status codes, a single error schema);
  - breaking changes against `main` are detected (`oasdiff`) and must be called out in the pull request;
  - the running API is tested against the spec (`schemathesis` contract tests), so the Rust code cannot drift from the approved contract.
- The TypeScript client used by the frontend is generated from the spec (`openapi-typescript`). Because the spec exists first, the frontend can start against a mock server (`prism`) while the backend is still being written.
- ~~Authentication (argon2 passwords, OAuth with GitHub/Google, session cookies) is owned by the API.~~ Superseded by [ADR 0006](0006-auth0-for-authentication.md): Auth0 manages user accounts and login, and the API validates the access tokens it issues. Permissions stay in the API.
- The whole stack runs locally with one `docker compose up`.

## Consequences

- Low memory and CPU use keep hosting costs down; memory safety helps for untrusted inputs such as uploaded EPUB files.
- The API is designed deliberately and reviewed as a contract, so naming, error handling and resource modelling stay consistent across endpoints.
- Frontend and backend can work in parallel from the approved spec; the frontend is not blocked waiting for the Rust code.
- The contract is typed end to end and checked in CI, so frontend and backend cannot silently drift apart.
- Every API change takes two pull requests (spec, then implementation), which is slower for small changes. We accept this as the cost of a stable public contract.
- The spec and the Rust types are maintained separately; the contract tests are what keeps them in line, so they must stay in the required CI checks.
- Fewer contributors know Rust than TypeScript, and early development is slower. We mitigate this with clear docs, `good first issue` labels and keeping the API code straightforward.
- Two deployable services instead of one; acceptable since both run in Docker.
