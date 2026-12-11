# ReadBabel API

Backend API for ReadBabel, written in Rust.

- **Framework:** Axum (Tokio)
- **Database:** PostgreSQL via SQLx (compile-time checked queries, migrations with `sqlx-cli`)
- **API contract:** design-first OpenAPI 3.1 spec in `openapi.yaml`, written and approved before the Rust code; CI checks the implementation against it
- **Auth:** argon2 passwords, OAuth (GitHub, Google), session cookies stored in PostgreSQL
- **Storage:** S3-compatible via `object_store` (Cloudflare R2 / MinIO)
- **AI translation:** OpenAI-compatible endpoints (vLLM, Ollama or hosted APIs) via `reqwest`

See [ADR 0002](../docs/adr/0002-rust-api-and-nextjs-frontend.md), [ADR 0003](../docs/adr/0003-postgresql-as-primary-database.md) and [ADR 0004](../docs/adr/0004-segment-based-data-model.md).

> The Cargo project has not been initialised yet. Next step: `cargo new --name readbabel-api .` in this folder.
