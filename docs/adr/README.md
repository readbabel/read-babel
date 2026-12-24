# Architecture Decision Records

We record significant architecture decisions as short Markdown files, following [Michael Nygard's format](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions).

| # | Title | Status |
| --- | --- | --- |
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | Accepted |
| [0002](0002-rust-api-and-nextjs-frontend.md) | Rust backend API and Next.js frontend | Accepted |
| [0003](0003-postgresql-as-primary-database.md) | PostgreSQL as the primary database | Accepted |
| [0004](0004-segment-based-data-model.md) | Segment-based data model for books and translations | Accepted |
| [0005](0005-licensing.md) | AGPL-3.0 for code, CC BY-SA 4.0 for translations | Accepted |
| [0006](0006-auth0-for-authentication.md) | Auth0 for authentication, with Amazon Cognito as the exit path | Accepted |

## Writing a new ADR

1. Copy [`template.md`](template.md) to `NNNN-short-title.md` with the next number.
2. Fill it in and set the status to **Proposed**.
3. Open a pull request; discussion happens there.
4. Once merged, set the status to **Accepted** and add it to the table above.

ADRs are never deleted. If a decision changes, write a new ADR and mark the old one **Superseded by NNNN**.
