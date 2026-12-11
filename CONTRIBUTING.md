# Contributing to ReadBabel

Thanks for wanting to help! ReadBabel is a non-profit, community-built project, and every kind of contribution counts: code, translation, proofreading, design, documentation, bug reports and ideas.

By participating, you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to contribute

- **Report a bug or suggest a feature** — open a GitHub issue. Search existing issues first.
- **Write code** — pick an issue labelled `good first issue` or `help wanted` and comment that you're taking it.
- **Improve docs** — README, setup guides, ADRs, translations of the docs themselves.
- **Translate & proofread** — once Phase 2 ships, directly in the app.
- **Suggest books** — public-domain or openly licensed titles worth adding (see the content policy in the README).

## Before you start larger work

For anything bigger than a small fix, open an issue (or a GitHub Discussion) first so we can agree on the approach. Decisions that shape the architecture are recorded as ADRs in [`docs/adr`](docs/adr) — propose a new one in your pull request if your change makes such a decision.

## Repository layout

| Folder | What | Stack |
| --- | --- | --- |
| `api/` | Backend API | Rust, Axum, SQLx, PostgreSQL |
| `web/` | Frontend | Next.js 15, TypeScript |
| `docs/adr/` | Architecture Decision Records | Markdown |

Local setup instructions will be added once the skeletons exist (target: one `docker compose up`).

## Development workflow

1. Fork the repository and create a branch from `main`: `feat/short-description`, `fix/short-description`, `docs/…`.
2. Make focused commits. We follow [Conventional Commits](https://www.conventionalcommits.org/):
   - `feat(api): add EPUB chapter splitting`
   - `fix(web): keep reading position after reload`
   - `docs(adr): add ADR 0005 on translation queue`
3. Make sure checks pass locally:
   - **API:** `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test`
   - **Web:** `npm run lint`, `npm run typecheck`, `npm test`
4. Open a pull request describing **what** changed and **why**, and link the issue it closes.
5. A maintainer will review it. Please be patient — this is a volunteer project.

## Coding guidelines

- **API (Rust):** format with `rustfmt`, no `clippy` warnings, use SQLx compile-time checked queries, add migrations with `sqlx migrate add`. The API is design-first: change `api/openapi.yaml` in its own pull request and get it approved before writing the Rust code for it (see ADR 0002).
- **Web (TypeScript):** strict mode, no `any` without a comment explaining why, use the generated API client rather than hand-written fetch calls.
- **Tests:** new behaviour comes with tests; bug fixes come with a test that would have caught the bug.
- **Accessibility & i18n:** UI text goes through the translation system, never hard-coded; interactive elements must be keyboard-accessible.

## Content and copyright

Never commit or upload copyrighted books or existing copyrighted translations — not even as test fixtures. Use public-domain texts (e.g. from Project Gutenberg or Wikisource) for tests and examples.

## Licensing of contributions

- Code you contribute is licensed under the project's [AGPL-3.0](LICENSE).
- Translations and proofreading contributed through the app are licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

By submitting a pull request, you confirm that you have the right to contribute the work under these licenses.

## Getting help

Ask in GitHub Discussions, or comment on the issue you're working on. No question is too small.
