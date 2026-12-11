# ReadBabel

**An open library where a community shares books, translates them with AI, and proofreads the translations together.**

*Thư viện sách mở: cộng đồng chia sẻ sách, dịch bằng AI và cùng nhau hiệu đính bản dịch.*

ReadBabel is 100% open source and non-profit. No ads, no paid tiers.

> **Status:** early development (Phase 1). Nothing is usable yet — contributions to shape the foundation are very welcome.

## Why

Great books are locked behind language barriers. Machine translation is now good enough to produce a readable first draft of a whole book, but not good enough to trust on its own. ReadBabel combines the two:

1. **AI drafts** a full translation quickly.
2. **People who know both languages** fix it, paragraph by paragraph.
3. **Readers vote** for the best version of each passage.

Every translated sentence records who (or which model) wrote it and who improved it.

## Roadmap

| Phase | Features |
| --- | --- |
| **1** | Community ebook upload (public domain & openly licensed only) · AI translation · web reader · EPUB export |
| **2** | Community proofreading · voting on translations · bilingual reading |
| **3** | Language learning through books (tap-to-translate, vocabulary, spaced repetition) |

Initial languages: Vietnamese, English, French, Chinese.

## Content policy

ReadBabel only hosts books that are:

- in the **public domain**, or
- under an **open license that allows derivatives** (CC0, CC BY, CC BY-SA), or
- uploaded by **their own author**, who agrees to translation and sharing.

Existing translations of public-domain works may still be under copyright, so we only accept original texts and produce new translations. See the copyright takedown process (coming soon) for complaints.

## Repository layout

```
read_babel/
├── api/          # Backend API — Rust (Axum, SQLx, PostgreSQL)
├── web/          # Frontend — Next.js 15, TypeScript
├── docs/
│   └── adr/      # Architecture Decision Records
├── CONTRIBUTING.md
├── CODE_OF_CONDUCT.md
└── LICENSE       # AGPL-3.0
```

## Tech stack

- **API:** Rust, Axum, SQLx, PostgreSQL, OpenAPI 3.1, design-first (spec written before code)
- **Web:** Next.js 15, TypeScript, shadcn/ui, Tailwind; TypeScript client generated from the OpenAPI spec
- **Storage:** S3-compatible (Cloudflare R2 in the cloud, MinIO when self-hosted)
- **AI translation:** any OpenAI-compatible endpoint — open models via vLLM / Ollama, or a hosted API

The reasoning behind these choices lives in [`docs/adr`](docs/adr).

## Getting started

Setup instructions will land here once the API and web skeletons exist. The goal: one `docker compose up` to run everything locally.

## Contributing

Code, translations, proofreading, design, docs — all welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md). By participating you agree to follow our [Code of Conduct](CODE_OF_CONDUCT.md).

## License

- **Code:** [GNU Affero General Public License v3.0](LICENSE). If you run a modified ReadBabel as a network service, you must share your changes.
- **Community translations:** [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

Copyright © 2026 ReadBabel contributors.
