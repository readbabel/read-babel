# ReadBabel API

Backend API for ReadBabel, written in Rust.

- **Framework:** Axum (Tokio)
- **Database:** PostgreSQL via SQLx (compile-time checked queries, migrations with `sqlx-cli`)
- **API contract:** design-first OpenAPI 3.1 spec in `openapi.yaml`, written and approved before the Rust code; CI checks the implementation against it
- **Auth:** Auth0 manages accounts and login; the API validates JWT access tokens against the provider's JWKS. Any OpenID Connect provider that issues JWT access tokens can be used when self-hosting
- **Users:** PostgreSQL holds the ReadBabel user ID, its link to the provider identity, a public display name (to credit translations), roles and permissions; no email addresses or passwords
- **Storage:** S3-compatible via `object_store` (Cloudflare R2 / MinIO)
- **AI translation:** OpenAI-compatible endpoints (vLLM, Ollama or hosted APIs) via `reqwest`

See [ADR 0002](../docs/adr/0002-rust-api-and-nextjs-frontend.md), [ADR 0003](../docs/adr/0003-postgresql-as-primary-database.md), [ADR 0004](../docs/adr/0004-segment-based-data-model.md) and [ADR 0006](../docs/adr/0006-auth0-for-authentication.md).

> The Cargo project has not been initialised yet. Next step: `cargo new --name readbabel-api .` in this folder.
